# CODEX-ESTADO

> Ultima resposta processada: **03/12/2026 07:58** · publicado em **03/12/2026 08:03** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 03/12 07:58 · sessao b0618b8382e4 · RAMO2-HERANCA-VAO · leitura · origem=Code

RESUMO: falta inteira de pouso, DIFF limpo 10/11/12, reversão com SHA e lista ao Fernando | proximo: `git worktree add --detach /home/ronald/wt-ramo2-pouso-8cca5719b 8cca5719b` | onde: `/home/ronald/saas-hasner` — [lei:1](/home/ronald/saas-hasner/logs/AVAIS-1515/RAMO2-LEI-A-0303-0755.txt:1) · [recibo da inteira21:7865](/home/ronald/saas-hasner/logs/RAMO2-HERANCA-VAO/inteira21/suite.log:7865)

## 1. Código da c20c

**Para o RED pedido e a remoção do (c), o código já está pronto.** A c20c entrega as batidas da borda ao motor com os dois juízos da virada e já removeu a função `_batidas_na_borda_do_feriado` e sua chamada. O RED põe **240 + 300 min em 20/11**, com vão de 4 h. A volta21 confirmou em memória que restaurar o filtro derruba o resultado para **240 min**. A lei já consta no `CORTES.md` da árvore de trabalho principal. [fechamento.py:390](/home/ronald/wt-codex-ramo2-heranca-vao-000938/app/ponto/services/fechamento.py:390) · [pouso.diff:1086](/home/ronald/saas-hasner/logs/RAMO2-HERANCA-VAO/final/pouso.diff:1086) · [pouso.diff:1214](/home/ronald/saas-hasner/logs/RAMO2-HERANCA-VAO/final/pouso.diff:1214) · [RED:712](/home/ronald/wt-codex-ramo2-heranca-vao-000938/app/ponto/tests/test_ramo2_heranca_vao.py:712) · [volta21:5](/home/ronald/saas-hasner/logs/RAMO2-HERANCA-VAO/volta21/r.md:5) · [CORTES.md:651](/home/ronald/saas-hasner/app/docs/CORTES.md:651)

**Há uma ressalva para a leitura literal da lei.** O motor usa `<= 6` e mantém exceções para cobertura e turnos distintos confirmados pelo juiz. O teste legado preserva herança a 6 h exatas. Se “menor que 6 h” for um limite exclusivo, ou se a lei também alcançar esses turnos já separados pelo juiz, esse comportamento ainda precisa ser julgado. O RED de 4 h fecha com a c20c. [lei:1](/home/ronald/saas-hasner/logs/AVAIS-1515/RAMO2-LEI-A-0303-0755.txt:1) · [motor_calculo_v2.py:2595](/home/ronald/wt-codex-ramo2-heranca-vao-000938/app/ponto/motor_calculo_v2.py:2595) · [motor_calculo_v2.py:2617](/home/ronald/wt-codex-ramo2-heranca-vao-000938/app/ponto/motor_calculo_v2.py:2617) · [teste do limite:746](/home/ronald/wt-codex-ramo2-heranca-vao-000938/app/ponto/tests/test_ramo2_heranca_vao.py:746)

## 2. Inteira e árvore de pouso [nao verificado]

A **`inteira21` ficou verde na c20c `4711b77fc`**, com 18.678 testes e `rc=0` às 00:57. A `inteira20` anterior tinha dois FAILs. **Falta uma inteira de `8cca5719b + 4711b77fc`**. O merge `44d25af20` usado no DIFF anterior tinha `a7c5db259` como base. [inteira21/suite.log:7865](/home/ronald/saas-hasner/logs/RAMO2-HERANCA-VAO/inteira21/suite.log:7865) · [inteira20/suite.log:7905](/home/ronald/saas-hasner/logs/RAMO2-HERANCA-VAO/inteira20/suite.log:7905) · [diff_frota2/r.rc:1](/home/ronald/saas-hasner/logs/RAMO2-HERANCA-VAO/diff_frota2/r.rc:1)

**Merge limpo na checagem somente leitura.** Rodei `git merge-tree --trivial-merge "$(git merge-base 8cca5719b 4711b77fc)" 8cca5719b 4711b77fc`. Retornou `0`, com zero marcas de conflito. `git merge-file --object-id -p` também retornou `0` nos dois arquivos alterados de ambos os lados, `test_medida_turno_do_par.py` e `test_feriado_l097_c11.py`. O SHA da árvore de pouso ficou [nao verificado]. O `merge_tree.txt` gravado é da árvore anterior. [final/merge_tree.txt:1](/home/ronald/saas-hasner/logs/RAMO2-HERANCA-VAO/final/merge_tree.txt:1) · [ver_final19:9](/home/ronald/saas-hasner/logs/RAMO2-HERANCA-VAO/ver_final19/r.md:9)

## 3. DIFF de frota em par limpo

A sonda e o comparador **já cobrem 10, 11 e 12/2026**. O problema estava no `lanca.sh`: eram duas aquisições independentes, e um `--refazer` entrou entre elas. Use duas cópias com SHAs fixos e **uma trava exclusiva para o par inteiro**, depois que o ensaio da C7 soltar. A medida anterior gastou **cerca de 13 min com a trava na mão**, mais a espera. A liberação atual da C7 está [nao verificado]. [sonda:13](/home/ronald/saas-hasner/logs/sombra/diff_ramo2_frota.py:13) · [compara.py:9](/home/ronald/saas-hasner/logs/RAMO2-HERANCA-VAO/diff_frota2/compara.py:9) · [sombra_espera.jsonl:2976](/home/ronald/saas-hasner/logs/sombra_espera.jsonl:2976) · [diff_frota2/r.rc:1](/home/ronald/saas-hasner/logs/RAMO2-HERANCA-VAO/diff_frota2/r.rc:1) · [RELATO.md:2](/home/ronald/saas-hasner/app/docs/RELATO.md:2)

Comandos para uma sessão com escrita autorizada. O primeiro bloco prepara as cópias e roda a inteira de pouso. O segundo substitui o lançamento antigo. [suite.sh:502](/home/ronald/saas-hasner/bin/suite.sh:502) · [sombra.sh:452](/home/ronald/saas-hasner/bin/sombra.sh:452) · [sombra_trava.sh:21](/home/ronald/saas-hasner/bin/sombra_trava.sh:21) [nao verificado]

```bash
cd /home/ronald/saas-hasner
antes=/home/ronald/wt-ramo2-main-8cca5719b
pouso=/home/ronald/wt-ramo2-pouso-8cca5719b

git worktree add --detach "$antes" 8cca5719b &&
git worktree add --detach "$pouso" 8cca5719b &&
git -C "$pouso" merge --no-commit --no-ff 4711b77fc &&
bash bin/suite.sh --dir "$pouso" --motivo 'pouso RAMO2-HERANCA-VAO'
```

```bash
D="$PWD/logs/RAMO2-HERANCA-VAO/diff_frota3"
mkdir -p "$D" "$antes/app"/{logs,media} "$pouso/app"/{logs,media} [nao verificado]

SOMBRA_ARVORE="$antes/app" SOMBRA_TRAVA_TIMEOUT=7200 \
  bash bin/sombra.sh --com-a-sombra RAMO2-HERANCA-VAO-par -- \
  bash -euo pipefail -c '
    carimbo=$(sha256sum .sombra_stamp)
    dia=$(TZ=America/Sao_Paulo date +%F)
    SOMBRA_ARVORE="$1/app" bash bin/sombra.sh --rodar diff_ramo2_frota.py ramo2_8cca_main >"$3/main.wrapper" 2>&1
    SOMBRA_ARVORE="$2/app" bash bin/sombra.sh --rodar diff_ramo2_frota.py ramo2_8cca_pouso >"$3/obra.wrapper" 2>&1
    test "$carimbo" = "$(sha256sum .sombra_stamp)"
    test "$dia" = "$(TZ=America/Sao_Paulo date +%F)"
    grep "^lavra_de_prod=OK " "$3/main.wrapper" | cmp - <(grep "^lavra_de_prod=OK " "$3/obra.wrapper")
  ' bash "$antes" "$pouso" "$D" [nao verificado]
```

No `compara.py`, mantenha o resumo e acrescente um CSV `competencia,colab_id,rubrica,antes,depois,delta`. O laço atual já calcula `depois − antes`, mas só imprime o delta agregado e o par `(antes, depois)` por ID. Emita uma linha para cada rubrica movida, preserve ausências e liste IDs exclusivos com `entrou` ou `saiu`. Exija **um único dump por competência por lado**, ano `2026`, banco `sombra` e campos compatíveis. Na sonda, acrescente `propagar_falha=True` e confira os IDs contra `universo_da_competencia` para impedir que apuração parcial passe por frota. Os dois `--rodar` importam a lavra, por isso o comando exige que as duas assinaturas coincidam. O CSV validado é a lista para o Fernando conferir contra o holerite do Domínio. [compara.py:2](/home/ronald/saas-hasner/logs/RAMO2-HERANCA-VAO/diff_frota2/compara.py:2) · [compara.py:16](/home/ronald/saas-hasner/logs/RAMO2-HERANCA-VAO/diff_frota2/compara.py:16) · [molde de conferência do universo:98](/home/ronald/saas-hasner/logs/sombra/herancadiff_antes.py:98) · [sombra.sh:487](/home/ronald/saas-hasner/bin/sombra.sh:487) · [lei:1](/home/ronald/saas-hasner/logs/AVAIS-1515/RAMO2-LEI-A-0303-0755.txt:1)

## 4. Reversão e competência 11

**Para esta obra, vale a instrução “já paga”, recalcular pela L-113 e preservar o TXT.** Pagamento no Domínio e exportação vigente são fatos distintos. A FUJ encontrou zero exportações da 11 em 28/11, e a sonda de 02/12 ainda mostrou a empresa 2 sem TXT vigente. A situação atual por empresa está [nao verificado]. A guarda do código lista apenas 09/2026. [lei:1](/home/ronald/saas-hasner/logs/AVAIS-1515/RAMO2-LEI-A-0303-0755.txt:1) · [RELATO.md:17355](/home/ronald/saas-hasner/app/docs/RELATO.md:17355) · [causa922/main.out:4](/home/ronald/saas-hasner/logs/RAMO2-HERANCA-VAO/causa922/main.out:4) · [fechamento.py:37](/home/ronald/saas-hasner/app/ponto/services/fechamento.py:37)

- **Molde do arquivo.** A FUJ gravou `logs/FERIADO-UM-JUIZ/pouso/rev/reversao_antes_deploy_1135.out` por colaborador e campo, e comparou os hashes `PRE`/`POS` das exportadas. A S6 gravou JSON com os valores e o SHA-256 do arquivo. Para a RAMO2, use `logs/RAMO2-HERANCA-VAO/reversao/comp11_antes.out`, com a sonda `snap.py` adaptada para **todas** as empresas da 11 e a foto antes do merge. Grave o SHA ao lado e valide-o antes do apply. [FUJ/snap.py:5](/home/ronald/saas-hasner/logs/FERIADO-UM-JUIZ/pouso/rev/snap.py:5) · [FUJ/apply11.sh:10](/home/ronald/saas-hasner/logs/FERIADO-UM-JUIZ/apply11/apply11.sh:10) · [S6/snap.py:49](/home/ronald/saas-hasner/logs/S6-INTERMITENTE-FERIADO-CURA-A/p1p2/snap.py:49)

```bash
R="$PWD/logs/RAMO2-HERANCA-VAO/reversao"
bash bin/sonda_leitura.sh "$R/snap.py" >"$R/comp11_antes.out" &&
grep -qx 'FIM-DA-SONDA' "$R/comp11_antes.out" &&
(cd "$R" && sha256sum comp11_antes.out >comp11_antes.sha256 &&
  sha256sum -c comp11_antes.sha256)
```

- **Porta de recálculo.** O precedente FUJ usou `docker exec saas_core python manage.py tenant_command recalcular_fechamento --schema=juliani --mes 11 --ano 2026 --empresa "$e" --apply --motivo-exportada "RAMO2-LEI-A-0303-0755 — L-113"`, por empresa. Para reverter depois de um apply, o precedente foi restaurar a foto pela porta com aval, ou reverter o merge, fazer deploy e recalcular pela versão anterior. [FUJ/apply11.sh:6](/home/ronald/saas-hasner/logs/FERIADO-UM-JUIZ/apply11/apply11.sh:6) · [RELATO.md:17358](/home/ronald/saas-hasner/app/docs/RELATO.md:17358)
- **Se houver exportação vigente.** Fora da guarda, segue pela porta genérica com DIFF publicado antes, trilha e aviso ao DP com pago e devido. Nesta obra o TXT vigente fica preservado por ordem expressa. Se a competência estiver na guarda, aplica-se a porta `REGEN-EM-EXPORTADA`, com aval e trilha próprios. Para aberta, o rito é foto anterior, hash das exportadas intacto e prova de frota depois. [dinheiro-e-exportacao/SKILL.md:20](/home/ronald/saas-hasner/.claude/skills/dinheiro-e-exportacao/SKILL.md:20) · [dinheiro-e-exportacao/SKILL.md:25](/home/ronald/saas-hasner/.claude/skills/dinheiro-e-exportacao/SKILL.md:25) · [lei:1](/home/ronald/saas-hasner/logs/AVAIS-1515/RAMO2-LEI-A-0303-0755.txt:1)

## 5. B3 e a reprovação

**O `ver_final19` não armou o B3 mecânico.** Li o handback com o próprio parser em modo somente leitura. Ele reconheceu a obra e contou zero reprovações, pois a primeira linha diz `REPROVA:` e o parser exige `REPROVADO`. A obra está sem entrada no estado persistido consultado. O laudo continua sendo uma reprovação de **DESENHO**. [ver_final19:1](/home/ronald/saas-hasner/logs/RAMO2-HERANCA-VAO/ver_final19/r.md:1) · [ver_final19:12](/home/ronald/saas-hasner/logs/RAMO2-HERANCA-VAO/ver_final19/r.md:12) · [disjuntor.py:723](/home/ronald/saas-hasner/bin/disjuntor.py:723) · [disjuntor_estado.json:1](/home/ronald/saas-hasner/logs/sessao/disjuntor_estado.json:1)

A lei nova **responde ao escopo de 82 e 215** ao incluir o (c). O juízo confirmou no feriado **+7,1091 h de HE100** para 82 e **+1,0548 h de saída antecipada** para 215. Para **114, 278 e 468**, seguem os deltas de inconsistência **8→7, 1→0 e 5→3**. A sonda posterior mostrou que os três já tinham os turnos de 20/11 preservados no main. O nexo desses deltas com o escopo autorizado segue [nao verificado]. [lei:1](/home/ronald/saas-hasner/logs/AVAIS-1515/RAMO2-LEI-A-0303-0755.txt:1) · [juizo18:26](/home/ronald/saas-hasner/logs/RAMO2-HERANCA-VAO/juizo18/r.md:26) · [rubrica15/comparacao.txt:3](/home/ronald/saas-hasner/logs/RAMO2-HERANCA-VAO/rubrica15/comparacao.txt:3) · [RELATO.md:67](/home/ronald/saas-hasner/app/docs/RELATO.md:67)

Se houver **B3 armado por DESENHO**, a soltura é `DESENHO RAMO2-HERANCA-VAO` no topo do `RELATO`, pelo Ronald. **`ERRO-BOBO` em novo opus final independente** só solta quando as reprovações registradas são todas `ACHADO`, e só para a árvore curada e aprovada. A lei das 07:55 respondeu ao PAREI sobre qual regra vence. Para o pouso seguem a inteira nova, a prova de frota, a reversão e a revisão final da árvore. [RELATO.md:1](/home/ronald/saas-hasner/app/docs/RELATO.md:1) · [paradas-e-avais/SKILL.md:20](/home/ronald/saas-hasner/.claude/skills/paradas-e-avais/SKILL.md:20) · [disjuntor.py:1481](/home/ronald/saas-hasner/bin/disjuntor.py:1481) · [lei:1](/home/ronald/saas-hasner/logs/AVAIS-1515/RAMO2-LEI-A-0303-0755.txt:1)

## 03/12 07:58 · sessao 06c32917d16f · FIM-DE-SEMANA-JA-OS-6-DO-RETRATO · leitura · origem=Code

RESUMO: 1 divergência de autoridade nos 3 casos com botão + 1 caso histórico de pergunta passiva sem rota | proximo: cruzar a lavra do smoke com a tarefa atual e escrever os REDs por causa | onde: `app/folha/fora_da_folha.py:230`, `app/folha/portas_retencao.py:78`, `app/chamados/services/tarefa_do_dia.py:157`

A contraprova registrada é da J.A, empresa 2, competência 11/2026. Ela documenta os quatro sintomas. A lavra exata do smoke de 03/12 e os dois liberados estão [nao verificado]. `app/docs/RELATO.md:15610` · `app/docs/RELATO.md:17284` · `app/docs/RELATO.md:17286`

## 1. Onde nascem o balde e o botão

- **Balde.** O cartório lavra `CelulaDia.veredito` e os protestos. O retentor do export publica os dias que seguram. Para cada um, `fora_da_folha` lê `porta_da_tarefa(carga.tarefa(...))` e extrai o fio. `_grupo` agrega os fios **da pessoa na competência** e `montar_linhas` grava esse fio agregado na chave `dono`. Na abertura, `dono_da_linha` lê essa chave por `fio_da_linha` e aplica `DONO_DO_FIO`, com o corte temporal de `hoje`. O drawer mostra esse rótulo em “Depende de”. Assim, o botão pode ter data própria enquanto o balde exibido pertence à pessoa. `app/ponto/services/cartorio.py:1908` · `app/folha/export.py:1300` · `app/folha/fora_da_folha.py:79` · `app/folha/fora_da_folha.py:103` · `app/folha/fora_da_folha.py:230` · `app/folha/retrato_folha.py:1267` · `app/folha/retrato_folha.py:473` · `app/folha/retrato_folha.py:505` · `app/folha/retrato_folha.py:1137`
- **Botão.** A lista abre `colaboradores.views.painel_colaborador` com `mes` e `ano`. A view lê a mesma linha gravada e chama `portas_da_linha`. O template `_retrato_o_que_fazer.html` imprime `retrato_portas`. O ramo causal vem de `portas_da_retencao`, que renderiza `destinos_retencao` por motivo e data. Esses destinos são produzidos na lavra em paralelo ao fio, por `_destinos_publicados` e `PORTAS_POR_MOTIVO`. Nos dias sem destino causal, `portas_da_linha` também tem os ramos de ação publicada, fio e tipo. `app/templates/folha/_retrato_lista.html:60` · `app/colaboradores/views.py:1012` · `app/templates/folha/_retrato_o_que_fazer.html:66` · `app/folha/fora_da_folha.py:233` · `app/folha/portas_retencao.py:122` · `app/folha/portas_retencao.py:187` · `app/folha/retrato_folha.py:1025`
- **Leitor que não migrou pela LEI-AKITA 2/4.** É o ramo causal `portas_da_linha → portas_da_retencao → destinos_retencao`. A decisão paralela nasce em `_destinos_publicados`, na lavra. O ramo causal pode produzir um botão sem consumir uma rota com dono publicada pela tarefa. `DONO_DO_FIO` já cobre todos os fios gravados, inclusive `chamado → admin`. `CLAUDE.md:14` · `CLAUDE.md:19` · `app/folha/retrato_folha.py:214` · `app/folha/retrato_folha.py:230` · `app/folha/retrato_folha.py:1038` · `app/folha/portas_retencao.py:206`

## 2. Os três “Sem ação disponível” com botão

| Caso | Caminho que explica o par |
|---|---|
| **01/11 · col246 · Conferir chamado** | A contraprova registrou `espelho_cobranca_indevida`, chamado **36424** com verbo `cobrar`, `dono=ninguem` e `acoes=[]`. A tarefa exclui `cobrar` dos residuais que dão rota. `_alvos_cobranca` usa outra saída da mesma carga, `chamados_do_colab`, que inclui chamados com fio **individual** de colaborador mesmo quando a tarefa do **dia** fica sem rota. A lavra grava esse ID como destino do painel do chamado. A classe da causa é **ESTRUTURA**, E4B-SCA-25. `app/docs/RELATO.md:15617` · `app/docs/RELATO.md:16818` · `app/docs/RELATO.md:17284` · `app/chamados/services/tarefa_do_dia.py:739` · `app/chamados/services/tarefa_do_dia.py:816` · `app/folha/portas_retencao.py:17` · `app/chamados/views.py:347` |
| **10/11 · col327 · Conferir ausência** | `espelho_indefinida` com `PARCIAL_SEM_PERIODO`. `_alvos_indefinida` lê o protesto publicado pelo retentor e grava o destino **colaborador + data**. O botão abre a lista de ausências filtrada naquele dia. A lavra histórica tinha `dono=ninguem` e `acoes=[]`. É uma pendência de **CADASTRO** com ação do DP sobre o período da ausência. `app/docs/RELATO.md:17281` · `app/docs/RELATO.md:17284` · `app/ponto/supra_juiz.py:393` · `app/folha/portas_retencao.py:33` · `app/folha/portas_retencao.py:162` · `app/ponto/views.py:2218` |
| **25/10 · col476 · Plano de Folgas** | `espelho_indefinida` por `PREVISTO_COM_DIA_INDEFINIDO`. `_alvos_indefinida` lê a célula, o vínculo do dia e o ciclo pelo DNA ou tipo de escala. Com vínculo e ciclo `12x36`, `24x48` ou `6x1`, publica o Plano por **empresa + mês civil do dia**. A contraprova registra o botão com `sem_acao_disponivel`. O teste do literal reproduz os dois na mesma linha e espera **10/2026** no link. A correção da folga é **CADASTRO**. `app/docs/RELATO.md:17286` · `app/folha/portas_retencao.py:40` · `app/folha/portas_retencao.py:168` · `app/folha/tests/test_raiz_disputa_col476.py:31` · `app/folha/tests/test_raiz_disputa_col476.py:135` |

**Uma classe de divergência no Retrato, três caminhos de origem.** A cobrança usa um chamado da fila, a ausência usa o protesto publicado e a folga usa a subcausa de escala. Em todos, o botão vem de um destino causal que ficou fora do fio agregado. `app/folha/fora_da_folha.py:230` · `app/folha/portas_retencao.py:17` · `app/folha/portas_retencao.py:37`

## 3. O 31/10 com “Sem leitura”

A contraprova do **col265** tinha a célula **135811** lavrada, com `espelho_cobrado`. A pergunta **52184** estava viva no C6 e a tarefa devolveu `passivo_sem_linha`. Esse ramo sinaliza desconhecimento. Sem ação alcançável, a tarefa publica `rota=None` e `nao_sei=True`. `fora_da_folha` lê `nao_sei`, o grupo vira E e o Retrato mostra “Sem leitura (sistema)”. A célula existe. A leitura que faltou foi a da ação alcançável no fio da pergunta. Quando a tarefa conhece o dia e conclui que ele está sem porta, o fio é `nada`, que o Retrato grava como `ninguem`. `app/docs/RELATO.md:15616` · `app/docs/RELATO.md:17286` · `app/chamados/services/tarefa_do_dia.py:157` · `app/chamados/services/tarefa_do_dia.py:350` · `app/chamados/services/tarefa_do_dia.py:816` · `app/folha/fora_da_folha.py:95` · `app/folha/fora_da_folha.py:121` · `app/folha/retrato_folha.py:216` · `app/folha/retrato_folha.py:230`

- **Porta da pergunta.** O chamado **36213** já aparecia com `cobrar`, que por si só não publica rota. A árvore lida já tem a porta **Validar no fio** para o passivo elegível. A tarefa lê a pergunta viva, a resposta legível, a âncora alcançável no modal e a trilha do ato, e publica `admin/validar` quando cabível. O `RELATO` registra que essa obra foi ao ar. Se a sonda devolver `admin/validar` agora e o retrato ainda tiver `nao_sei`, a divergência é entre a lavra e a leitura atual. Se a tarefa ainda devolver `passivo_sem_linha`, o bloqueio continua na origem da pergunta. Qual ramo vale no smoke de 03/12 está [nao verificado]. `app/docs/RELATO.md:15616` · `app/docs/RELATO.md:17636` · `app/chamados/services/tarefa_do_dia.py:157` · `app/chamados/services/tarefa_do_dia.py:462` · `app/chamados/tests/test_raiz_disputa_col265.py:136`
- **Porta do dia.** `espelho_cobrado` tem destino de calendário quando a tarefa publica o dia do turno junto com `resolver_dia`. A oferta normal exige dia anterior à competência corrente, status elegível e ausência de pergunta viva **com resposta**. A contraprova registrou a pergunta como impedimento. “Justificado” fica dentro de “Resolver dia” e usa o tipo de ausência escolhido pelo admin. O ramo de `espelho_cobrado` não publica um botão próprio de ausência, abono ou Plano de Folgas. `app/folha/portas_retencao.py:13` · `app/folha/portas_retencao.py:95` · `app/chamados/services/tarefa_do_dia.py:873` · `app/colaboradores/services/calendario.py:94` · `app/colaboradores/services/calendario.py:117` · `app/colaboradores/services/calendario.py:494` · `app/docs/RELATO.md:15616` · `app/templates/ponto/partials/_veredito_dia.html:23` · `app/ponto/services/veredito_celula.py:336`

## 4. Cura na origem e REDs

**Desenho proposto.** A tarefa do dia publica **um registro por dia com fio, dono da ação e destino autorizado**, alimentado pelo motivo e pelos fatos que o cartório e o retentor já publicam. O escritor da célula fornece o alvo que sustentou a causa quando hoje só grava o código ou a contagem. `fora_da_folha` agrega esses mesmos registros pela `_grupo`. O lavrador grava os registros diários e o fio agregado. O Retrato aplica `DONO_DO_FIO` ao fio agregado e renderiza os destinos dos registros diários. Assim, mudar um destino exige mudar a publicação na origem, e clicar em uma rota só vira ação do dia quando a tarefa a publicou com dono. `app/ponto/services/cartorio.py:1498` · `app/ponto/services/cartorio.py:1908` · `app/chamados/services/tarefa_do_dia.py:778` · `app/folha/fora_da_folha.py:103` · `app/folha/fora_da_folha.py:230` · `app/folha/retrato_folha.py:1263` · `app/folha/portas_retencao.py:187`

- **Arquivos a tocar.** `app/chamados/services/tarefa_do_dia.py` para a publicação única, `app/folha/fora_da_folha.py` para agregar e expor essa publicação também em `o_que_segura`, `app/folha/retrato_folha.py` para gravar e ler, e `app/folha/portas_retencao.py` para traduzir os destinos publicados em links. Onde faltar lastro ou subcausa lavrada, o ajuste pertence a `app/ponto/services/cartorio.py` e à porta existente `app/ponto/portas/celula.py`. Na cobrança indevida confirmada como erro de reconciliação, a cura da causa pertence a `app/chamados/reconciliador.py`, junto com a guarda que hoje lê a célula acusadora. Para ausência e folga, a correção do dado continua sendo o ato do DP pela porta existente. `app/chamados/services/tarefa_do_dia.py:863` · `app/folha/fora_da_folha.py:282` · `app/folha/retrato_folha.py:1230` · `app/folha/portas_retencao.py:148` · `app/escala/models.py:1832` · `app/chamados/reconciliador.py:1158` · `app/docs/RELATO.md:16818` · `app/docs/LEIS.md:122`
- **Quem mais lê.** Lista, barra, Raio-X e PDF do Retrato compartilham o recorte. As pílulas contam pelo mesmo `recortar` que produz a lista. O vigia de retido calado lê o balde da pessoa e `dias_sem_leitura` separadamente. O vigia do fio e a pauta dos discordantes também consomem a tarefa. O TXT e o PDF de retidos do export leem `classificar_export` e o retentor da célula. A presença de um destino no Retrato não deve virar critério de liberação do TXT. Para retratos antigos, a verificação de aceite deve incluir nova lavra e a leitura do legado. `app/folha/views_retrato.py:194` · `app/folha/views_retrato.py:394` · `app/folha/views_retrato.py:415` · `app/folha/views_retrato.py:520` · `app/folha/retrato_folha.py:853` · `app/folha/vigia_retido_calado.py:76` · `app/chamados/services/vigia_fio.py:524` · `app/ponto/services/pautas_dos_discordantes.py:51` · `app/folha/export.py:819` · `app/folha/views.py:867` · `app/folha/models.py:315`

| RED a escrever | O que precisa morder |
|---|---|
| **Chamado** | Com dois chamados no mesmo dia, só o que sustentou a causa pode ser o destino. Um `cobrar` residual sozinho não dá dono ao dia. Se a reconciliação corrigir a causa, balde e botão somem após a nova lavra. `app/ponto/services/cartorio.py:1501` · `app/folha/portas_retencao.py:17` · `app/chamados/services/tarefa_do_dia.py:816` · `app/folha/export.py:1421` |
| **Ausência parcial** | `PARCIAL_SEM_PERIODO` publica destino com dono de ação do DP, e lista e drawer concordam. Uma ausência incidental ou uma mudança lateral na cobertura não troca o destino do protesto lavrado. `app/folha/portas_retencao.py:33` · `app/folha/tests/test_retrato_porta_pelo_motivo.py:174` · `app/folha/tests/test_retrato_porta_pelo_motivo.py:347` |
| **Folga indefinida** | O dia do literal publica Plano com dono de ação e endereço da empresa em outubro. Falta de vínculo vai ao vínculo e ciclo fora do Plano segue a porta de agenda já prevista. Após lançar a folga pela porta existente, a relavra retira a causa e o par balde/botão. O teste atual em `:140` cristaliza justamente o par que precisa mudar. `app/folha/portas_retencao.py:37` · `app/folha/tests/test_raiz_disputa_col476.py:135` · `app/folha/tests/test_raiz_disputa_col476.py:196` |
| **Passivo e linha mista** | Passivo sem âncora elegível conserva `nao_sei` sem botão. Com âncora elegível, publica `admin/validar` e o botão vem dessa publicação. Numa linha mista, o destino de um dia não cobre a falta de leitura de outro. Conferir o mesmo balde na lista, no drawer, no PDF e no número da pílula. `app/chamados/tests/test_raiz_disputa_col265.py:145` · `app/chamados/tests/test_raiz_disputa_col265.py:150` · `app/folha/tests/test_retrato_porta_pelo_motivo.py:259` · `app/folha/views_retrato.py:415` |

## 5. Sonda Django de leitura

Cole numa sessão Django de produção já aberta no schema `juliani` com a role `leitor` em modo somente leitura. Fixei empresa **2** e competência **11/2026** pela contraprova. A sonda compara a foto gravada com a tarefa atual e usa o leitor real dos botões sem abrir os endereços. O calendário usa `NAO_PERGUNTADO` para pular a apuração de dias em aberto, mantendo a leitura de status e da pergunta viva para “Resolver dia”. A sonda não mede uma eventual falha da apuração que foi pulada. A execução em prod está [nao verificado]. `bin/sonda_leitura.sh:38` · `bin/sonda_leitura.sh:140` · `bin/sonda_leitura.sh:239` · `app/docs/RELATO.md:15610` · `app/folha/retrato_folha.py:1025` · `app/colaboradores/services/calendario.py:180` · `app/colaboradores/services/calendario.py:490` · `app/colaboradores/services/calendario.py:600` · `app/colaboradores/services/calendario.py:817`

```python
from datetime import date
from functools import partial
from unittest.mock import patch

from django.db import connection
from django.utils import timezone

from chamados.services.tarefa_do_dia import porta_da_tarefa
from colaboradores.models import Colaborador
from colaboradores.services import calendario
from folha import fora_da_folha as ff, retrato_folha as rf
from folha.export import motivos_retencao_celula
from folha.models import RetratoFolha
from folha.portas_retencao import _acao_publicada, _destinos_publicados
from ponto.janelas import janela_fechamento

EMPRESA, MES, ANO = 2, 11, 2026
ALVOS = (
    (("Guilherme", "Mendon"), None),
    (("Victor", "Armstrong"), None),
    (("Maria", "Izidinha"), date(ANO, 11, 1)),
    (("Elissandra",), date(ANO, 11, 10)),
    (("Kaique",), date(ANO, 10, 25)),
    (("Aparecida", "Dutra"), date(ANO, 10, 31)),
)


def somente_select(execute, sql, params, many, context):
    primeira = sql.lstrip().split(None, 1)
    if many or not primeira or primeira[0].upper() != "SELECT":
        raise RuntimeError("SQL fora do escopo da sonda")
    return execute(sql, params, many, context)


calendario_sem_motor = partial(
    calendario.contexto_calendario, datas_em_aberto=calendario.NAO_PERGUNTADO
)
with connection.execute_wrapper(somente_select), patch.object(
    calendario, "contexto_calendario", calendario_sem_motor
):
    with connection.cursor() as cursor:
        cursor.execute(
            "SELECT current_database(), current_user, current_schema(), "
            "current_setting('transaction_read_only')"
        )
        if cursor.fetchone() != ("saas_hasner", "leitor", "juliani", "on"):
            raise RuntimeError(
                "Use a sessão de produção juliani com a role leitor em modo read-only"
            )

    agora = timezone.now()
    hoje = timezone.localdate(agora)
    casos = []
    for posicao, (termos, dia) in enumerate(ALVOS, 1):
        qs = Colaborador.objects.filter(empresa_id=EMPRESA)
        for termo in termos:
            qs = qs.filter(nome__icontains=termo)
        ids = list(qs.order_by("pk").values_list("pk", flat=True))
        if len(ids) != 1:
            print("busca_inconclusiva", posicao, ids)
            continue
        cid = ids[0]
        print(cid)
        if dia is not None:
            casos.append((cid, dia))

    if casos:
        retrato = RetratoFolha.objects.filter(empresa_id=EMPRESA, mes=MES, ano=ANO).first()
        colabs = Colaborador.objects.select_related("empresa").in_bulk(cid for cid, _ in casos)
        empresa = next(iter(colabs.values())).empresa
        carga = ff._carga(colabs.values(), *janela_fechamento(MES, ANO, empresa), agora)

        for cid, dia in casos:
            colab, data_iso = colabs[cid], dia.isoformat()
            tarefa = carga.tarefa(colab, dia)
            porta = porta_da_tarefa(tarefa)
            fio = ff._fio_da_porta(porta)
            _, retidos = motivos_retencao_celula(colab, dia, dia, hoje=hoje, com_dias=True)
            retido = next(iter(retidos), None)
            projecao = {
                "status": "fora", "motivo": "furo_espelho", "datas": [data_iso],
                "dono": rf.FIO_DA_LETRA[ff._grupo([fio])],
            }
            linha = rf.linha_do_colab(retrato, cid)
            foto = linha or {}
            botoes = rf.portas_da_linha(foto)
            print({
                "id": cid, "dia": data_iso,
                "retrato": getattr(retrato, "pk", None),
                "lavrado_em": getattr(retrato, "lavrado_em", None),
                "status_foto": foto.get("status"), "fio_gravado_linha": foto.get("dono"),
                "acoes_gravadas_linha": foto.get("acoes"),
                "balde_tela": rf.dono_da_linha(linha, hoje=hoje) if linha else None,
                "dia_na_foto": data_iso in (foto.get("datas") or ()),
                "marcas_da_foto": {
                    k: data_iso in foto[k] if k in foto else None
                    for k in ("dias_sem_leitura", "dias_sem_porta")
                },
                "destinos_gravados_dia": [
                    d for d in foto.get("destinos_retencao") or () if d["data"] == data_iso
                ],
                "botoes_dia": [p for p in botoes if p.get("data") == data_iso],
                "botoes_sem_data": [p for p in botoes if not p.get("data")],
                "celula_id": tarefa["celula_id"], "retencao_agora": retido,
                "fio_dia": fio, "dono_projetado_dia": projecao["dono"],
                "balde_se_reter": rf.dono_da_linha(projecao, hoje=hoje) if retido else None,
                "porta_tarefa": porta, "razao_tarefa": tarefa["razao"],
                "instancias": [(i["pergunta_id"], i["razao"]) for i in tarefa["instancias"]],
                "verbos": tarefa["verbos"], "chamados_do_colab": tarefa["chamados_do_colab"],
                "destinos_causa_agora": (
                    _destinos_publicados(colab, retido, carga, _acao_publicada(porta))
                    if retido else []
                ),
            })
```

## 03/12 07:57 · sessao 2f5873eb8256 · INVENTARIO-PELA-REGRA · construtor · origem=Code

Atualizei as quatro linhas de `app/docs/FILA.md` com os nomes dos testes e as falhas registradas no anexo red9 para o SHA `11ea085da`.

- ESC-12 — `0.0 != 240` na asserção dos minutos trabalhados no repouso. [FILA.md:19](/home/ronald/wt-codex-inventario-pela-regra-192419/app/docs/FILA.md:19)
- CMP-03 — `[800] != []` na etapa `dobra no TXT`. [FILA.md:20](/home/ronald/wt-codex-inventario-pela-regra-192419/app/docs/FILA.md:20)
- FOL-14 — `assertTrue(avisos)` falhou com a lista de avisos ao DP vazia. [FILA.md:22](/home/ronald/wt-codex-inventario-pela-regra-192419/app/docs/FILA.md:22)
- AUS-05 — `assertIs(linha.furo_apurado, True)` falhou no dia com pergunta aberta. [FILA.md:25](/home/ronald/wt-codex-inventario-pela-regra-192419/app/docs/FILA.md:25)

**Mensagem de commit** [nao verificado]

```text
INVENTARIO-PELA-REGRA C10: registrar as quatro falhas do red9 na fila

LEI-AKITA: origem=app/docs/FILA.md, testemunha=red9/placar.txt, RED=n/a (texto; RED dos 4 ja medido no red9), quem-mais-le=opus final, juizes novos=0, padrao=n/a (instrumento)
```

## 03/12 07:56 · sessao 3d852e745a14 · PISTA3-CHROMIUM-SAI · construtor · origem=Code

**RESUMO** A c7 corrige os dois bloqueios na cópia. O filho lê `data-smoke-cdp` pelo nome exato. O lançador espera as respostas CDP em voo antes de publicar `pronto` e marca saída `1` para erros de comando inesperados, inclusive durante o encerramento. [smoke_feriado_chromium_controlado.js:181](/home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/smoke_feriado_chromium_controlado.js:181) · [smoke_feriado_chromium.js:84](/home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/smoke_feriado_chromium.js:84) · [smoke_feriado_chromium.js:197](/home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/smoke_feriado_chromium.js:197)

| Item | Sítio | RED | Mutante | rc do teste em simulação, c6 / c7 / mutante | [nao verificado]
|---|---|---|---|---|
| 1. Documento servido | [Filho:197](/home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/smoke_feriado_chromium_controlado.js:197) | Com o marcador real vazio e só `x-data-smoke-cdp` preenchido, a c6 devolve `pronto: true` e largura `1366`. [Teste:84](/home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/test_smoke_feriado_chromium.py:84) | Restaurar a regex da c6 com `\bdata-smoke-cdp` reproduz o falso verde. | `1 / 0 / 1` | [nao verificado]
| 2. Comando concorrente | [Lançador:177](/home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/smoke_feriado_chromium.js:177) | O `-32603` de `Runtime.evaluate` chega depois da liberação da medição. A c6 publica `pronto` e omite o motivo. [Teste:167](/home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/test_smoke_feriado_chromium.py:167) | Publicar na própria medição, sem esperar os demais comandos, volta a emitir `pronto` antes do erro. | `1 / 0 / 1` | [nao verificado]
| 2. Erro no encerramento | [Lançador:84](/home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/smoke_feriado_chromium.js:84) | O filho entrega o `-32603` após `SIGTERM`. A c6 termina com saída `0`. [Filho:219](/home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/smoke_feriado_chromium_controlado.js:219) · [Teste:175](/home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/test_smoke_feriado_chromium.py:175) | Recolocar `if (!encerrando)` em torno de `falha` e da marcação de saída restaura a saída `0`. | `1 / 0 / 1` | [nao verificado]

A simulação em memória passou 29 cenários com quadros CDP agrupados e separados, incluindo os RED anteriores. Ajustei o teste de encerramento para exigir zero comandos pendentes e mantive as verificações de veredito único, `SIGTERM` e EOF. A suíte nativa com Node e Chromium fica [nao verificado]. [Teste:45](/home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/test_smoke_feriado_chromium.py:45) · [Teste:102](/home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/test_smoke_feriado_chromium.py:102) [nao verificado]

```text
PISTA3-CHROMIUM-SAI c7: lê o marcador exato e aguarda as respostas CDP

OBRA: PISTA3-CHROMIUM-SAI
LEI-AKITA: origem=smoke_feriado_chromium.js e smoke_feriado_chromium_controlado.js, testemunha=documento servido e respostas CDP, RED=test_smoke_feriado_chromium.py, quem-mais-le=smoke do feriado, juizes novos=0, padrao=n/a (instrumento)
```

**FILA** Code para a suíte, o motivo dos RED e os mutantes. Depois, Opus verificador. [CLAUDE.md:387](/home/ronald/wt-codex-pista3-chromium-sai-175520/CLAUDE.md:387) [nao verificado]

## 03/12 07:56 · sessao 702860e24781 · ABONO-X-SAIDA-ANTECIPADA · leitura · origem=Code

RESUMO: o recorte da v17 deixou de fora os dois REDs de comportamento | proximo: rodar a órfã de 23:45 e o C2b contra a v16, a v17 e os dois mutantes | onde: roda.sh:6 (anexo), app/ponto/tests/test_parcial_borda_v2_direcao.py:263 e app/ponto/tests/test_x1_folga_sem_adesao.py:121

**1. Por que os mutantes sobreviveram**

- **`MUT_sem_filtro` — faltou selecionar `OrfaDeOutraLinhaPorTurnoTest.test_RED_a_orfa_S_da_linha_nao_herda_a_direcao_da_E_de_outra_linha`.** O teste chama a grade real com `GRADE_POR_TURNO=True`, que passa `turnos` ao overlay. Já os helpers de `test_abono_parcial_madrugada_com_abono_em_d` e `GradeNoturnaTest` chamam o overlay sem `turnos`, deixando o ramo do filtro fora da execução. Os casos C1/C4, C3 e C5 de madrugada também não põem uma batida pré-meia-noite, ausente da linha, dentro do período declarado. [roda.sh:6 (anexo)] [app/ponto/tests/test_parcial_borda_v2_direcao.py:252] [app/ponto/tests/test_parcial_borda_v2_direcao.py:270] [app/escala/utils.py:1923] [app/ponto/tests/test_abono_parcial_madrugada_com_abono_em_d.py:75] [app/ponto/tests/test_cobparc_marco_no_periodo.py:63] [app/ponto/tests/test_abono_parcial_madrugada_d1.py:121] [app/ponto/tests/test_abono_parcial_madrugada_d1.py:216] [app/ponto/tests/test_abono_parcial_madrugada_d1.py:238] [nao verificado]
- **`MUT_sem_folga` — faltou selecionar o C2b ORM de `test_x1_folga_sem_adesao`.** Ele chama a grade real e exige `tipo_dia='ausencia'`. O C2b em memória injeta esse rótulo pronto. O B08 usa uma célula `trabalha=True` e testa a regra do dia de trabalho. O nome do mutante inverte a leitura da regra: ao retirar `or tipo_dia == 'folga'`, a parcial paga aprovada deixa a grade em `folga`. [roda.sh:6 (anexo)] [app/ponto/tests/test_x1_folga_sem_adesao.py:121] [app/ponto/tests/test_e3_nb_impressao_memoria.py:187] [app/ponto/tests/test_e3_nb_impressao_memoria.py:372] [app/ponto/tests/test_dst_l2_cartorio_pergunta_ao_juiz.py:76] [app/escala/utils.py:1260] [app/escala/utils.py:1295]

**2. Autoridades e casos exatos**

- **Filtro.** A grade fornece as batidas da linha, o pareador fornece o complemento a partir da meia-noite seguinte e `batida_dentro_da_parcial` decide a borda pela direção. Reuse o cadastro 6x1, 00:00–08:00, com declaração aprovada em D, 23:45–23:59, e as sete batidas da fixture. A `S 23:45` de D−1 sobra na linha D e encosta no início, dando `fora`. A `E 23:45:40` de D foi alocada pela grade à linha D+1, mas o pareador a ancora em D com a `S 08:00` de D+1. Sem o filtro, essa E volta aos insumos de D e muda a resposta para `dentro`. [app/ponto/tests/test_parcial_borda_v2_direcao.py:215] [app/ponto/tests/test_parcial_borda_v2_direcao.py:238] [app/ponto/tests/test_parcial_borda_v2_direcao.py:256] [app/ponto/turnos.py:285] [app/ponto/turnos.py:2694] [app/escala/utils.py:1270]
- **Folga.** A2 dá precedência à ausência sobre a folga. Reuse o C2b com escala 5x2, sábado 07/11/2026, `trabalha=False`, zero batidas e declaração aprovada de 240 min, 08:00–12:00. A grade deve devolver `('ausencia', True, id_da_declaracao)` para tipo, cobertura parcial e ID. Sem a cláusula, só o tipo sai `folga`. `preserva_b5s` é falso para essa parcial paga, e a guarda externa barra `falta` sobre folga. Cada guarda tem efeito próprio. Pela LEI-AKITA 2, a ata lê o rótulo da grade. **Nenhuma das duas regras deve sair.** [app/ponto/precedencia.py:46] [app/ponto/precedencia.py:379] [app/ponto/tests/test_x1_folga_sem_adesao.py:49] [app/ponto/tests/test_x1_folga_sem_adesao.py:121] [app/escala/utils.py:1260] [app/escala/utils.py:1286] [app/ponto/services/cartorio.py:756] [CLAUDE.md:14]

**3. O RED_base esperado**

No recorte executado, caiu só a CATRACA, que compara números de linha. Com os dois casos incluídos, a v16 deve falhar em `fora` × `dentro` na órfã e em `ausencia` × `folga` no C2b. O B08 deve passar como controle da jornada preservada e dos dois marcos descobertos. Conferi o pareamento e os resultados do overlay em memória, com a linha e a cobertura fornecidas ao overlay. A execução ORM dos dois casos na matriz ampliada está **[nao verificado]**. [placar.txt:1 (anexo)] [app/core/tests/test_medida_turno_do_par.py:567] [app/escala/utils.py@499876f6e:1270] [app/escala/utils.py@499876f6e:1293] [app/ponto/tests/test_parcial_borda_v2_direcao.py:267] [app/ponto/tests/test_x1_folga_sem_adesao.py:133] [app/ponto/tests/test_dst_l2_cartorio_pergunta_ao_juiz.py:135]

**4. Brief c18**

Partir de `d1d3ac2bf` e incluir no recorte os dois testes existentes, com a grade por turno ativa. Rodar sequencialmente `RED_base` com os dois vermelhos de comportamento, `GREEN` todo verde, `MUT_sem_filtro` derrubando a órfã e `MUT_sem_folga` derrubando o C2b. Registrar teste, campo, esperado e obtido em cada falha. Manter o diff de produção da v17, sem ampliar escopo e sem introduzir `except`. [roda.sh:17 (anexo)] [app/ponto/tests/test_parcial_borda_v2_direcao.py:263] [app/ponto/tests/test_x1_folga_sem_adesao.py:121] [bin/codex_pergunta.sh:811]

## 03/12 07:55 · sessao 2aa1414d7f1e · TURNO-ABERTO-CLASSE · leitura · origem=Code

RESUMO: LIBERA `SO_FOTO` quanto a escrita no banco (`ta_apply_v10.py:289`, `:306`, `:484`) | proximo: `docker cp ./ta_apply_v10.py saas_core:/tmp/ta_apply_v10.py` (`bin/relato_nomes.sh:17`) | onde: host de PROD → `saas_core` → `saas_db/saas_hasner`, schema `juliani` (`ta_apply_v10.py:470`)

### 1. Chamadas alcançáveis

| Caminho | Escreve no banco? |
|---|---|
| `envelope` → `DB.get_autocommit`, `sql` | **Não.** Confere a conexão e executa `SELECT current_database(), current_schema()` e `SHOW server_version_num`. `ta_apply_v10.py:447`, `:459–480` |
| `leitura_global` → `transacao_de_leitura`, `competencia_entregue` | **Não.** Define `transaction_timeout` na sessão e abre um `atomic` em `REPEATABLE READ, READ ONLY`. A verificação de entrega consulta a exportação vigente. `ta_apply_v10.py:483–488`, `:736–742`, `app/folha/export.py:693` |
| `preparar` → `provar_chamado`, `assinatura` | **Não.** `dia_do_fato`, `turnos_do_colab`, `batidas_apuraveis`, a busca de `CelulaDia`, `competencia_do_fato`, `vinculo_do_dia_carregado`, `marcos_do_dia` e `pausas_do_dia` leem dados. `hora_nomeada`, `cadeia_do_dia`, `hhmm` e `assinatura` calculam em memória. `ta_apply_v10.py:596–693`, `app/ponto/turnos.py:1850`, `app/escala/alimentacao.py:350`, `app/escala/utils.py:353` |
| `foto_reversao` → `consultas_do_fio`, `fotografar`, `valores`, `tabela`, `get_user_model` | **Não.** `LogAuditoria` entra por `objects.filter`. Os `qs.update()` acrescentam consultas a um dicionário Python. `ta_apply_v10.py:442–444`, `:491–518`, `:531–567` |
| `linhas_do_hash` → `valores`, `serializar`, `digest` | **Não.** Lê `FechamentoMensal` por grupo e calcula os SHA-256 em memória. `ta_apply_v10.py:425`, `:727–749` |
| `ler_folha` → `recalcular_fechamento_mes`, `eventos_do_fechamento_da_competencia`, `montar_linhas_export` | **Não.** O motor é chamado com `somente_leitura=True` e `lavrar_dias_pagos=False`. Essas flags pulam `get_or_create`, `save`, `update`, a lavra de `DiaPago` e a trilha de bloqueio da escrita. As linhas do TXT são montadas em memória. `ta_apply_v10.py:696–724`, `app/ponto/services/fechamento.py:613`, `:1031`, `:1231`, `:1292`, `:1410`, `app/folha/export.py:795` |
| `timezone.now`, `patch.object`, `conferir_base`, `emitir_hashes`, `exigir`, `mkdir`, `gravar_foto`, `emitir`, `print`, `DB.close` e os caminhos de resumo ou erro | **Não.** Tratam relógio, validação, arquivo, saída e encerramento da conexão. `atos` fica `None` também na falha. `ta_apply_v10.py:197–270`, `:279–350`, `:570–582`, `:755–768` |

O ramo `SO_FOTO` pula `executar_lote`, o caminho de `renovar_contexto`, `fecho_do_repasse`, `julgar_celula(apply_=True)`, push/FCM e criação de `LogAuditoria`. Não encontrei `save`, `update`, `create`, `delete`, `bulk_*` ou SQL de escrita alcançável nesse modo. A comparação de delta ainda está no anexo, fora do caminho da foto. `ta_apply_v10.py:297–324`, `:771`, `app/chamados/services/contexto.py:82`, `app/chamados/services/disputa_emissao.py:959`

### 2. Disco e saída

- A foto vai para **`/app/logs/TURNO-ABERTO-CLASSE/reversao_comp11_v5.json`**. Cria o diretório se faltar e abre o arquivo com `O_CREAT | O_EXCL`, modo `0600`. **O destino precisa estar livre.** Se já existir, a rodada falha com `FileExistsError`, depois das leituras e antes de `HASH_RECIBO`. Uma falha após a criação pode deixar o arquivo no caminho. `ta_apply_v10.py:289–310`, `:360`, `:570–582`
- O stdout recebe a foto inteira e `HASH_RECIBO` com seis SHA-256 de `FechamentoMensal`, para as empresas 2, 3 e 4 em setembro e outubro de 2026. Também saem `HASH_FECHAMENTO`, `FORA`, `REVERSAO` e `RESUMO` conforme o fluxo. O modo pula o `.atos.jsonl`. `ta_apply_v10.py:297–310`, `:336`, `:397–398`, `:570–582`, `:755–768`
- A cópia indica o bind mount de `/app/logs` para `app/logs` no host. A configuração SaaS também abre `/app/logs/errors.log` e `/app/logs/ponto.log` para logging. Montagem, permissão de escrita e destino livre no `saas_core` vivo [nao verificado]. `bin/recusa_estado.py:25`, `app/config/settings/saas.py:118`, `:139`, `:163`

### 3. Comando e custo

No host de PROD, a partir do diretório onde o anexo já está salvo. O comando segue o rito de cópia para `/tmp` e seleção explícita do tenant. `bin/relato_nomes.sh:16–19`, `ta_apply_v10.py:359`, `:470–478`

```bash
docker cp ./ta_apply_v10.py saas_core:/tmp/ta_apply_v10.py &&
docker exec -e TURNO_ABERTO_MODO=SO_FOTO saas_core \
  python manage.py tenant_command shell --schema=juliani \
  --command "exec(open('/tmp/ta_apply_v10.py').read())"
```

A rodada prova 25 chamados, fotografa históricos de 20 colaboradores e exportações das empresas 2/3/4, consulta `LogAuditoria` com subconsultas e lê seis grupos inteiros de `FechamentoMensal`. **O motor mensal roda** para novembro nas empresas 2 e 3 e para o colaborador 983 em dezembro na empresa 2. A montagem do TXT de novembro também roda em memória. Isso consome CPU e I/O enquanto a batida atende no mesmo `saas_core`. Tempo total e impacto na latência da batida em PROD [nao verificado]. Os **60 s** são o timeout da transação de leitura. A gravação e a impressão da foto vêm depois. `ta_apply_v10.py:289–310`, `:378–397`, `:484–488`, `:513–518`, `:531–567`, `:683–751`, `app/ponto/services/fechamento.py:344`, `bin/recursos.sh:4–11`

### 4. Guardas de PROD

- **`HASNER_SOMBRA` precisa ser falso ou ausente.** A variável de ambiente escolhe `SO_FOTO`, mas o `envelope` ainda exige essa configuração, autocommit fora de transação externa, host `saas_db`, banco `saas_hasner`, schema real `juliani` e PostgreSQL 17 ou superior. Configuração efetiva de PROD [nao verificado]. `ta_apply_v10.py:357–360`, `:459–480`
- **Recibo anterior é dispensado.** Com `HASH_RECIBO = {}`, os seis `igual_recibo=False` são esperados e a comparação fica desativada. A rodada ainda pode abortar se novembro já tiver exportação vigente para 2 ou 3, se o lote divergir das provas ou se faltar colaborador no retorno da folha. Estado atual desses dados [nao verificado]. `ta_apply_v10.py:398`, `:461–468`, `:683–693`, `:736–768`

## 03/12 07:45 · sessao 78763916eebb · SITUACAO-LEITOR-CRU · construtor · origem=Code

RESUMO: juiz em lote, login, refresh e leitores migrados; batida pendente | proximo: definir o contrato de férias e situação inválida | onde: api/views.py:411 e api/views_core.py:397

`esta_desligado` agora atende QuerySets e lotes de PKs, e a chamada por objeto delega a um lote de um. O login de afastado devolve `403` com “Colaborador inativo.” O refresh usa o mesmo motivo e mantém a exigência de situação `ativo`. O censo por sítio e o texto para o commit estão em `docs/SITUACAO-LEITOR-CRU.commit.txt:1`. Sem commit, conforme a proibição do brief. `colaboradores/services/desligamento.py:25`, `api/login_helpers.py:114`, `api/views.py:119`, `api/views_core.py:175`

**Batida.** A base exige `403` com códigos próprios para `ferias` e situação inválida. Deixar apenas `esta_desligado` elimina essas recusas. Mantive as asserções enquanto essa decisão está pendente. O novo RED confirma que, com situação `desligado` e juiz retornando `False`, os dois kernels ainda devolvem `403 colab_situacao_invalida`. `api/tests/test_l030_batida_pela_porta.py:65`, `api/tests/test_situacao_leitor_cru_pelo_juiz.py:89`, `api/views.py:411`, `api/views_core.py:397`

**RED-CERTO local**

- **Login:** na base, o teste falhou com “Colaborador desligado.” para afastado. Passou com a cura usando autenticação simulada. O mutante que restaura esse rótulo para `colab_inativo` fez o teste falhar novamente. `api/tests/test_login_helpers.py:81`
- **Lote:** a base rejeitou o argumento `lote`. Com a cura, a paridade passou para todas as `CHOICES` usando um substituto do ORM. Esvaziar o conjunto de situações desligadas quebrou a paridade esperada. Trocar a delegação por comparação direta quebrou a asserção de chamada em lote. `api/tests/test_situacao_leitor_cru_pelo_juiz.py:38`
- **Catraca:** o recorte da base acusou `core/busca.py:104`. Na cópia, o selo passou. O mutante que faz o detector devolver zero achados deixou escapar os seis leitores plantados e fez o teste falhar. `core/tests/test_selo_leitores_de_desligamento.py:118`

**Execução:** 7 testes locais passaram. O recorte de `suite.sh --dir … --only … --seco` retornou `0` para os dez módulos tocados. A execução integrada ficou [nao verificado], pois a rota real usa SSH e grava referência Git, com alternativa em Docker e banco. `api/tests/test_l030_selo_porta.py:92`, `core/tests/test_selo_leitores_de_desligamento.py:118`, `bin/suite.sh:302`, `bin/suite.sh:379`, `bin/suite.sh:441`, `bin/suite.sh:564`

## 03/12 07:44 · sessao ffcc54b5833a · PISTA3-CHROMIUM-SAI · verificador · origem=Code

RESUMO: BLOQUEIA 2

1. **Documento servido — falso verde.** A regex do filho aceita `x-data-smoke-cdp` como se fosse `data-smoke-cdp`. Em memória, com o marcador real vazio e `x-data-smoke-cdp` contendo as medidas codificadas, a expressão extraiu `pronto: true` e largura `1366`. O filho transforma esse valor em um binding mesmo sem chamada à sonda. A reprodução ponta a ponta no Chromium fica [nao verificado]. [smoke_feriado_chromium_controlado.js:178](/home/ronald/codex_ws/97ccc16b6a8cb7433a6e35668f626b67ae8c9d52/app/core/tests/smoke_feriado_chromium_controlado.js:178) · [smoke_feriado_chromium_controlado.js:190](/home/ronald/codex_ws/97ccc16b6a8cb7433a6e35668f626b67ae8c9d52/app/core/tests/smoke_feriado_chromium_controlado.js:190)

2. **Erro CDP — ainda pode ficar fora do veredito.** A c6 corrige o caso injetado na c5. Um `-32603` após a destruição do contexto chega a `falha` enquanto o smoke está ativo. A publicação de `pronto`, porém, espera só a liberação e a confirmação da própria medição. Se um erro interno de um comando concorrente chega com `encerrando` ativo, o handler rejeita a promessa sem chamar `falha` nem marcar saída `1`. O teste novo entrega o erro junto da destruição e cobre a ordem anterior ao encerramento. A reprodução ponta a ponta da resposta tardia fica [nao verificado]. [smoke_feriado_chromium.js:74](/home/ronald/codex_ws/97ccc16b6a8cb7433a6e35668f626b67ae8c9d52/app/core/tests/smoke_feriado_chromium.js:74) · [smoke_feriado_chromium.js:162](/home/ronald/codex_ws/97ccc16b6a8cb7433a6e35668f626b67ae8c9d52/app/core/tests/smoke_feriado_chromium.js:162) · [smoke_feriado_chromium_controlado.js:283](/home/ronald/codex_ws/97ccc16b6a8cb7433a6e35668f626b67ae8c9d52/app/core/tests/smoke_feriado_chromium_controlado.js:283)

**Contexto e documento — curado no delta.** A guarda de documento atual passou a valer também para parciais. O filho usa comandos CDP para liberar a resposta antiga depois da nova, sem atraso cronometrado. O RED compara primeiro a largura, `999` contra `1366`, que é a falha observada na c5. O RED de erro interno compara primeiro o motivo que a c5 omitia. A execução dos testes novos contra a c5 fica [nao verificado]. [smoke_feriado_chromium.js:168](/home/ronald/codex_ws/97ccc16b6a8cb7433a6e35668f626b67ae8c9d52/app/core/tests/smoke_feriado_chromium.js:168) · [smoke_feriado_chromium_controlado.js:259](/home/ronald/codex_ws/97ccc16b6a8cb7433a6e35668f626b67ae8c9d52/app/core/tests/smoke_feriado_chromium_controlado.js:259) · [test_smoke_feriado_chromium.py:141](/home/ronald/codex_ws/97ccc16b6a8cb7433a6e35668f626b67ae8c9d52/app/core/tests/test_smoke_feriado_chromium.py:141) · `r.md:5` · `r.md:7`

**RED do documento e mutante nomeado.** O anexo confirma que o HTML inteiro comentado matou o mutante da regex restaurada na c5. Também confirma que `nomodule` devolveu `pronto: true` e `1366` na c5, o que dispara a primeira asserção do RED novo pelo motivo certo. A morte do mutante na c6 e o verde nativo dos dois casos ficam [nao verificado]. `r.md:3` · [test_smoke_feriado_chromium.py:69](/home/ronald/codex_ws/97ccc16b6a8cb7433a6e35668f626b67ae8c9d52/app/core/tests/test_smoke_feriado_chromium.py:69)

## 03/12 07:41 · sessao dd6228c485a7 · PISTA3-CHROMIUM-SAI · construtor · origem=Code

**RESUMO** · c6 trata os três bloqueios na cópia. Os três REDs falharam na c5 e nos mutantes em memória. O verde do `nomodule` no Chromium real segue [nao verificado]. [nao verificado]

| Item | Sítio | RED na c5 | Mutante aplicado em memória | rc do teste c5 / mutante / c6 | [nao verificado]
|---|---|---|---|---|
| 1. Documento servido | [Filho controlado:168](/home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/smoke_feriado_chromium_controlado.js:168) | `<script nomodule>` publicou `pronto: true` e largura `1366`. [Teste:77](/home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/test_smoke_feriado_chromium.py:77) | Restaurar o parser e a execução em VM da c5 no lugar do sinal emitido pelo script no Chromium. | `1 / 1 / [nao verificado]` | [nao verificado]
| 2. Parcial atrasada | [Guarda de publicação:168](/home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/smoke_feriado_chromium.js:168) | A parcial inicial atrasada trocou `1366` por `999`. [Teste:141](/home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/test_smoke_feriado_chromium.py:141) | Voltar a verificar o documento atual só para `pronto: true`. | `1 / 1 / 0` | [nao verificado]
| 3. Erro CDP | [Resposta de comando:73](/home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/smoke_feriado_chromium.js:73) | O erro interno de `Runtime.evaluate` sumiu do veredito, que saiu com `pronto: true` e rc `0`. [Teste:150](/home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/test_smoke_feriado_chromium.py:150) | Restaurar a resolução em `{}` para qualquer erro de comando cujo contexto já saiu do mapa. | `1 / 1 / 0` | [nao verificado]

As 18 verificações de transporte passaram em memória com quadros separados e agrupados. A suíte nativa encontrou `node` e Chromium indisponíveis na cópia. Os três casos de documento servido, incluindo os controles de largura e comentário, seguem [nao verificado]. [Execução da suíte:29](/home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/test_smoke_feriado_chromium.py:29) · [Controles do documento:63](/home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/test_smoke_feriado_chromium.py:63) [nao verificado]

**FILA** · Commit pendente pela proibição de `git commit` no brief e pelo acesso somente leitura a `.git`. Certificação pendente com Code e Opus. [nao verificado]

## 03/12 07:37 · sessao 0c042fdf61c0 · RAIOX-DIAS-DERIVA · construtor · origem=Code

RESUMO: cura aplicada e dois REDs reproduzidos em memória | proximo: recorte pelo Code e verificação pelo opus | onde: app/folha/views.py:638, app/folha/fora_da_folha.py:186, app/docs/PROMPTS.md:3225

A matriz usa `furos_por_dia` para os horários apagados e a marca de furo total. Se a retenção publicou a data, a célula permanece na matriz. Dias sem âncora ou fora das condições de trabalho aceitas pela função ficam com o rótulo da retenção em âmbar, sem horários faltantes. [app/folha/views.py:633](/home/ronald/wt-codex-raiox-dias-deriva-033939/app/folha/views.py:633) · [app/relatorios/furos.py:190](/home/ronald/wt-codex-raiox-dias-deriva-033939/app/relatorios/furos.py:190)

**RED-CERTO em memória**

- `test_matriz_respeita_as_guardas_dos_marcos_apagados` falhou na base `4ed45201c28dee5dae5be46001c54046393a47cf` porque 05/10 e 06/10 saíram em vermelho com horários faltantes. Retirar isoladamente a guarda `sem_ancora` ou a guarda de dia sem trabalho matou o subcaso correspondente. O dia de trabalho com todos os marcos apagados continuou vermelho na cura. `app/folha/tests/test_raiox_dias_deriva.py:124`, `app/relatorios/furos.py:201`.
- `test_lista_vazia_de_dias_fica_sem_numero_nos_tres_leitores` falhou na base porque o retrato gravou `0` para o furo sem dias. Remover `or None` da autoridade matou a asserção do valor. Restaurar o `len` inline para férias no retrato matou a asserção de chamada à autoridade. `app/folha/tests/test_raiox_dias_deriva.py:151`, `app/folha/fora_da_folha.py:192`, `app/folha/retrato_folha.py:1243`.

**Execução.** Os dois módulos funcionais passaram em memória com dublês de Django, ORM e ReportLab, 8 testes. Os dois selos estruturais passaram com `unittest`, 40 testes. `suite.sh --dir … --only … --seco` aceitou os quatro rótulos, rc 0. A execução efetiva segue `[nao verificado]`: o wrapper usa SSH e pode criar uma ref Git, com fallback para Docker e banco. O commit segue pendente pela proibição expressa no brief. `app/folha/tests/test_raiox_dias_deriva.py:20`, `app/relatorios/tests/test_furos_irmas.py:27`, `app/core/tests/test_medida_turno_do_par.py:28`, `app/folha/tests/test_retrato_folha_um_derivador.py:55`, `bin/suite.sh:302–308,438–446,564–570`.

**Mensagem do commit** [nao verificado]

```text
RAIOX-DIAS-DERIVA c3 (Codex construtor): raiox_export le furos_por_dia e dias retidos tem uma contagem so (laudo final BLOQUEIA 2)

A matriz lê horários e furo total de furos_por_dia e mantém as datas
publicadas por dias_que_seguram (app/folha/views.py:633–644).
quantidade_dias_retidos publica None para lista vazia. O retrato lê
a contagem publicada em colabs para furo de espelho e chama a mesma [nao verificado]
função para os demais itens (app/folha/fora_da_folha.py:186–192,267,
app/folha/retrato_folha.py:1240–1252).

Preview: None e 0 exibem travessão (app/folha/views.py:427–431).
Os templates apenas pedem o fragmento (app/templates/folha/exportar.html:26,
app/templates/folha/index.html:71).
PDF de retidos: None e 0 exibem hífen (app/folha/retidos_pdf.py:89–96).
Retrato lavrado: a lista deixa None em branco e imprime 0. O drawer
omite o sufixo para None e exibe “· 0” para zero. O PDF do retrato
deixa None em branco, imprime 0 e ordena None depois de 0 no mesmo
dono (app/templates/folha/_retrato_lista.html:66,
app/templates/folha/_retrato_raiox.html:74,
app/folha/views_retrato.py:407–409,456).

Assim, furo com lista vazia passa de 0 a vazio em novas lavras.
Pode mudar de posição no PDF entre linhas do mesmo dono. Preview e
PDF de retidos mantêm a apresentação. O saldo trata os dois valores
da mesma forma (app/folha/retrato_folha.py:458–464). A ordenação em
fora_da_folha usa peso zero para ambos (app/folha/fora_da_folha.py:286).
Os testes existentes exigem None para férias vazias e preservam a [nao verificado]
distinção entre 0 e None em retratos já gravados
(app/folha/tests/test_retrato_folha_quadros.py:1409–1418,
app/folha/tests/test_retrato_pdf_pacote.py:386–390).

LEI-AKITA: origem=app/relatorios/furos.py::furos_por_dia, testemunha=furos_por_dia e folha/fora_da_folha.py::quantidade_dias_retidos, RED=test_matriz_respeita_as_guardas_dos_marcos_apagados e test_lista_vazia_de_dias_fica_sem_numero_nos_tres_leitores, quem-mais-le=raiox_export e testes de furos; preview_exportacao, gerar_pdf_retidos_bytes, fora_da_folha e montar_linhas para a contagem, juizes novos=0, padrao=juiz unico
OBRA: RAIOX-DIAS-DERIVA
```

O alias `juiz unico` consta no glossário e é aceito no campo `padrao=`. [app/docs/GLOSSARIO.md:12](/home/ronald/wt-codex-raiox-dias-deriva-033939/app/docs/GLOSSARIO.md:12) · [app/docs/PLANO-PADROES.md:58](/home/ronald/wt-codex-raiox-dias-deriva-033939/app/docs/PLANO-PADROES.md:58)

## 03/12 07:34 · sessao 732337acf7cb · - · - · origem=Ronald (tmux)

Censo entregue ao agente principal. Os leitores diretos adicionais que perguntam pelo desligamento estão em `colaboradores/views.py:1084,2923,2973,2989`, `ponto/services/vinculo_na_lista.py:152`, `colaboradores/management/commands/efetivar_desligamentos_agendados.py:40`, `colaboradores/management/commands/fechar_vinculo_de_desligado.py:35`, `ponto/views.py:1152–1153` e `inteligencia/views.py:83`. A precedência do rótulo também repete a condição via alias em `colaboradores/services/situacao_exibida.py:56–58`.

As guardas de ação dos templates devem ler o juiz. Os badges e filtros selecionados continuam lendo seus próprios valores de exibição e seleção. `templates/colaboradores/editar.html:12,211`, `templates/colaboradores/partials/painel_colaborador.html:90,163`, `templates/colaboradores/partials/_lista_tabela.html:38`, `templates/colaboradores/lista.html:41`, `colaboradores/views.py:1086`.

A batida tem testes existentes que exigem continuar recusando férias e situação desconhecida. O mesmo juiz pode devolver o motivo da política de batida sem deixar guarda crua no consumidor. `api/tests/test_l030_batida_pela_porta.py:65–76`, `api/tests/test_api_bater_ponto.py:81–90`. O diagnóstico do login pode consumir a mesma política e ainda exibir a situação cadastrada. `colaboradores/management/commands/diagnostico_login.py:36`.

A rota de `suite.sh --dir … --only …` aciona SSH e pode criar objeto e ref Git. O caminho alternativo aciona Docker com banco. `bin/suite.sh:322–330,432–446,503–509,564–570`. Suite integral e estado de produção [nao verificado].

## 03/12 07:34 · sessao 5731ed695c63 · TURNO-ABERTO-CLASSE · leitura · origem=Code

RESUMO: O v10 remove o modo `DELTA` e a leitura da pré-imagem histórica (`ta_apply_v9.py:208–217,488–489,765–815`). `SO_FOTO` grava apenas a foto no caminho existente e imprime `HASH_RECIBO` com os seis SHA-256 completos da leitura atual (`ta_apply_v10.py:285–310,333–334,357–360,570–583,727–751`). `APPLY` e `SOMBRA_REAL` continuam recusando recibo vazio e revalidando os hashes e a foto antes do lote (`ta_apply_v10.py:311–323,459–468,761–764`). Execução em PROD [nao verificado].

```python
"""TURNO-ABERTO-CLASSE — apply_v10 para o shell Django do tenant juliani.

SO_FOTO gera a foto e os seis SHA-256 da leitura atual.
Copie a atribuição HASH_RECIBO emitida antes de rodar APPLY ou SOMBRA_REAL.
A criação da foto exige destino livre (ta_apply_v9.py:599–612).
"""

import json
import os
import re
import sys
from collections import Counter, defaultdict
from contextlib import ExitStack, contextmanager
from datetime import date, datetime, timedelta
from fcntl import LOCK_EX, LOCK_NB, flock
from hashlib import sha256
from pathlib import Path
from time import monotonic
from unittest.mock import patch

from django.conf import settings
from django.contrib.auth import get_user_model
from django.db import DatabaseError, transaction
from django.db.models import Q
from django.utils import timezone

from chamados import fcm_utils, push_utils [nao verificado]
from chamados.catalogo.motor import ENCERRADOS, VIVOS
from chamados.juizes import dia_do_fato, pergunta_viva
from chamados.models import (
    ChamadoColaborador as CH,
    DecisaoPergunta,
    DisputaSupervisao,
    FollowupChamado,
    PerguntaDisputa as PG,
    RegularizacaoExterna,
    RegularizacaoItemBatida,
)
from chamados.services.contexto import renovar_contexto
from chamados.services.disputa_emissao import fecho_do_repasse, push_disputa_silenciado [nao verificado]
from chamados.services.foto_e4b import capturar_escritas, medir_callbacks
from chamados.services.trava_do_colaborador import _TravaDoColaborador
from colaboradores.models import Colaborador
from core.models import LogAuditoria
from escala.alimentacao import vinculo_do_dia_carregado
from escala.models import CelulaDia, EventoCelula
from escala.utils import cadeia_do_dia
from folha.export import (
    _TravaDaEntrega,
    competencia_entregue,
    conteudo_do_txt,
    eventos_do_fechamento_da_competencia,
    montar_linhas_export,
    travar_entrega,
)
from folha.models import ExportacaoDominio
from folha.services.vigia_txt import diff_de_linhas
from pautas.models import ContadorPauta, Pauta
from ponto.management.commands.detectar_ausencias import Command as Emissor
from ponto.models import (
    Ausencia, Batida, DecisaoHE, DiaPago, FechamentoMensal, FotoBatida,
    Justificativa, TurnoMaterializado,
)
from ponto.services.cartorio import chamados_que_falam_de_batida, julgar_celula
from ponto.services.fechamento import competencia_do_fato, recalcular_fechamento_mes
from ponto.services.lastro import marcos_acesos
from ponto.turnos import batidas_apuraveis, turnos_do_colab


COMMITES_REGISTRADOS = {"COMMITADO", "COMMITADO_RECONCILIADO"} [nao verificado]
ABORTOS_REGISTRADOS = {"ABORTADO", "ABORTADO_RECONCILIADO"}
DESFECHOS_LOTE = {"LOTE_OK", "LOTE_PARADO"}


@contextmanager
def preservar_erro(etapa):
    original = sys.exception()
    try:
        yield
    finally:
        secundaria = sys.exception()
        if original is not None and secundaria is not None and secundaria is not original:
            original.add_note(f"{etapa}: {secundaria!r}")
            raise original from secundaria


@contextmanager
def abrir_atos(foto):
    caminho = foto.with_name(f"{foto.name}.atos.jsonl")
    fd = os.open(caminho, os.O_RDWR | os.O_CREAT | os.O_APPEND, 0o600)
    atos = os.fdopen(fd, "a+b", buffering=0)
    try:
        flock(atos.fileno(), LOCK_EX | LOCK_NB)
        yield atos
    finally:
        with preservar_erro("fechar JSONL"):
            atos.close()


def sincronizar_diretorio_dos_atos(foto):
    fd = os.open(foto.parent, os.O_RDONLY | os.O_DIRECTORY)
    try:
        os.fsync(fd)
    finally:
        with preservar_erro("fechar diretorio do JSONL"):
            os.close(fd)


def gravar_ato(atos, estado, pk, **campos):
    linha = (serializar(dict(estado=estado, pk=pk, **campos)) + "\n").encode("utf-8")
    fd = atos.fileno()
    inicio = os.fstat(fd).st_size
    sincronizado = False
    try:
        if os.write(fd, linha) != len(linha):
            raise OSError(f"escrita_parcial_no_jsonl:{pk}:{estado}")
        os.fsync(fd)
        sincronizado = True
    finally:
        if not sincronizado:
            with preservar_erro("restaurar JSONL apos falha de gravacao"):
                os.ftruncate(fd, inicio)
                os.fsync(fd)


def gravar_desfecho_lote(atos, estado, resumo, **campos):
    contagens = {k: len(v) for k, v in resumo.items() if isinstance(v, list)}
    gravar_ato(atos, estado, None, **resumo, contagens=contagens, **campos)


def ler_atos(atos, ja_commitados_antes, incertos):
    atos.seek(0)
    em_aberto = None
    for numero, linha in enumerate(atos, 1):
        exigir(linha.endswith(b"\n"), f"linha_incompleta_no_jsonl:{numero}")
        ato = json.loads(linha)
        exigir(isinstance(ato, dict), f"ato_invalido:{numero}")
        pk, estado = ato.get("pk"), ato.get("estado")
        exigir(isinstance(estado, str), f"estado_invalido_no_jsonl:{numero}")
        if estado in DESFECHOS_LOTE:
            exigir("pk" in ato and pk is None and ato.get("concluiu") is (estado == "LOTE_OK"),
                   f"desfecho_de_lote_invalido:{numero}")
            continue
        exigir(type(pk) is int and pk in FECHAM, f"pk_invalido_no_jsonl:{numero}")
        if estado == "INTENCAO":
            exigir(em_aberto is None and not incertos and pk not in ja_commitados_antes
                   and isinstance(ato.get("recibo"), dict), f"intencao_invalida:{numero}")
            em_aberto = ato
            incertos.append(pk)
        else:
            exigir(em_aberto is not None and pk == em_aberto["pk"]
                   and estado in COMMITES_REGISTRADOS | ABORTOS_REGISTRADOS | {"INDETERMINADO"}, [nao verificado]
                   f"desfecho_invalido:{numero}")
            if estado in COMMITES_REGISTRADOS: [nao verificado]
                ja_commitados_antes.append(pk)
            if estado != "INDETERMINADO":
                incertos.remove(pk)
            em_aberto = None
    return em_aberto


def reconciliar_intencao(atos, intencao, ja_commitados_antes, incertos):
    pk = intencao["pk"]
    mudancas = intencao["recibo"].get("mudancas")
    imagens = [
        (m[2], m[3]) for m in mudancas
        if isinstance(m, list) and len(m) == 4 and m[:2] == [tabela(CH), pk]
    ] if isinstance(mudancas, list) else []
    antes, depois = imagens[0] if len(imagens) == 1 else (None, None)
    chaves = {"pk", *(c.attname for c in CH._meta.concrete_fields if not c.primary_key)}
    comparaveis = all(
        isinstance(imagem, dict) and imagem.keys() == chaves and imagem["pk"] == pk
        for imagem in (antes, depois)
    )
    campos = sorted(chaves) if comparaveis else []
    classe = "INDETERMINADO"
    try:
        with transacao_de_leitura():
            linhas = valores(CH.objects.filter(pk=pk))
        if comparaveis and linhas:
            a, b, atual = map(serializar, (antes, depois, linhas[0]))
            if a != b:
                if atual == b:
                    classe = "COMMITADO_RECONCILIADO" [nao verificado]
                elif atual == a:
                    classe = "ABORTADO_RECONCILIADO"
        if classe != "INDETERMINADO":
            gravar_ato(atos, classe, pk, campos=campos)
            if classe == "COMMITADO_RECONCILIADO": [nao verificado]
                ja_commitados_antes.append(pk)
            incertos.remove(pk)
    finally:
        with preservar_erro("emitir RECONCILIA"):
            emitir_encerramento("RECONCILIA", pk=pk, classe=classe, campos=campos)


def main():
    commitados, adiados, incertos = [], [], [] [nao verificado]
    ja_commitados_antes = []
    contexto_pos = {}
    arquivo = atos = None
    erro_incompleto = None
    dps_iniciados = encerrou = incompleto = parada_iniciada = False

    def conferir_pos(esperado, inseridos, ch, fase):
        pos_check_ok = False
        try:
            pos_check(banco, agora, base, esperado, inseridos, ch, fase)
            pos_check_ok = True
        finally:
            if not pos_check_ok:
                contexto_pos.update(ch=ch, fase=fase)

    def resumir(concluiu):
        feitos = [recibo["dp"]["ch"] for recibo in commitados] [nao verificado]
        pendentes = [] if MODO == "SO_FOTO" else sorted(
            FECHAM - set(feitos) - set(ja_commitados_antes) - set(incertos)
        )
        incompleto = bool(adiados or incertos or pendentes)
        return dict(
            modo=MODO, concluiu=concluiu and not incompleto,
            commitados=feitos, ja_commitados_antes=ja_commitados_antes, [nao verificado]
            adiados=adiados, commit_indeterminado=incertos, pendentes=pendentes, [nao verificado]
        ), incompleto

    def emitir_dps():
        for recibo in commitados: [nao verificado]
            emitir_encerramento("DP", **recibo["dp"])

    def emitir_resumo(resumo, incompleto):
        if incompleto:
            emitir_encerramento("LOTE_INCOMPLETO", **resumo)
        emitir_encerramento("RESUMO", **resumo)

    def parar(saida_atos, erro):
        nonlocal incompleto, parada_iniciada
        parada_iniciada = True
        resumo, incompleto = resumir(False)
        campos = {}
        if contexto_pos:
            motivo = f"pos_check:{type(erro).__name__}"
            campos = contexto_pos
        elif erro is erro_incompleto and erro is not None:
            motivo = "lote_incompleto"
        elif isinstance(erro, Fora):
            motivo = str(erro)
        elif isinstance(erro, DatabaseError):
            motivo = "erro_banco"
            campos = dict(sqlstate=estado_sql(erro), tipo=type(erro).__name__)
        else:
            motivo = type(erro).__name__
        try:
            if saida_atos is not None:
                with preservar_erro("gravar LOTE_PARADO"):
                    gravar_desfecho_lote(saida_atos, "LOTE_PARADO", resumo, motivo=motivo, **campos)
        finally:
            with preservar_erro("emitir encerramento de falha"):
                try:
                    if erro is not erro_incompleto or erro is None:
                        emitir_encerramento(
                            "LOTE_PARADO", modo=MODO, motivo=motivo, concluiu=False,
                            commitados=resumo["commitados"], ja_commitados_antes=ja_commitados_antes, [nao verificado]
                            commit_indeterminado=incertos, **campos, [nao verificado]
                        )
                finally:
                    try:
                        if not dps_iniciados:
                            with preservar_erro("emitir DP"):
                                emitir_dps()
                    finally:
                        with preservar_erro("emitir RESUMO"):
                            emitir_resumo(resumo, incompleto)

    try:
        try:
            with ExitStack() as recursos:
                try:
                    try:
                        banco = envelope()
                        agora = timezone.now()
                        with patch.object(timezone, "now", new=lambda: agora):
                            arquivo = REVERSAO_PROD
                            if MODO == "SOMBRA_REAL":
                                carimbo = agora.strftime("%Y%m%dT%H%M%S%f")
                                arquivo = (
                                    Path("/sombra/TURNO-ABERTO-CLASSE")
                                    / f"reversao_comp11_v5_{carimbo}.json"
                                )
                            if MODO == "SO_FOTO":
                                base = leitura_global(banco, agora, pre=True)
                                conferir_base(base)
                            if MODO in {"SOMBRA_REAL", "SO_FOTO"}:
                                arquivo.parent.mkdir(parents=True, mode=0o700, exist_ok=True)
                            else:
                                guardada = json.loads(arquivo.read_text(encoding="utf-8"))

                            if MODO != "SO_FOTO":
                                atos = recursos.enter_context(abrir_atos(arquivo))
                                sincronizar_diretorio_dos_atos(arquivo)
                            if MODO == "SOMBRA_REAL":
                                with transacao_de_leitura():
                                    foto_sombra = foto_reversao(banco)
                                gravar_foto(arquivo, foto_sombra)
                                guardada = json.loads(arquivo.read_text(encoding="utf-8"))

                            if MODO == "SO_FOTO":
                                gravar_foto(arquivo, base["foto"])
                                emitir("FOTO", **base["foto"])
                                hashes = {k: v[1] for k, v in base["hashes"].items()}
                                print(f"HASH_RECIBO = {hashes!r}", flush=True)
                            else:
                                orfa = ler_atos(atos, ja_commitados_antes, incertos)
                                if orfa is not None:
                                    reconciliar_intencao(atos, orfa, ja_commitados_antes, incertos)
                                exigir(not ja_commitados_antes and not incertos, "foto_com_atos_anteriores")
                                base = leitura_global(banco, agora, pre=True)
                                conferir_base(base)
                                conferir_foto_guardada(guardada, base["foto"])
                                emitir("FOTO_REVALIDADA", arquivo=arquivo, modo=MODO)
                                executar_lote(
                                    agora, arquivo, atos, base, commitados, adiados, incertos, conferir_pos, [nao verificado]
                                )
                    finally:
                        with preservar_erro("fechar conexao Django"):
                            DB.close()

                    resumo, incompleto = resumir(True)
                    dps_iniciados = True
                    emitir_dps()
                    if incompleto:
                        erro_incompleto = SystemExit(1)
                        raise erro_incompleto
                    if atos is not None:
                        gravar_desfecho_lote(atos, "LOTE_OK", resumo)
                    emitir_resumo(resumo, incompleto)
                    encerrou = True
                finally:
                    erro = sys.exception()
                    if not encerrou or erro is not None:
                        with preservar_erro("encerrar lote"):
                            parar(atos, erro)
        finally:
            erro = sys.exception()
            if erro is not None and atos is not None and not parada_iniciada:
                with preservar_erro("registrar parada na saida do JSONL"):
                    if atos.closed:
                        with abrir_atos(arquivo) as reabertos:
                            parar(reabertos, erro)
                    else:
                        parar(atos, erro)
    except SystemExit as erro:
        if incompleto or erro.code is None or isinstance(erro.code, int) and erro.code % 256 == 0:
            erro.code = 1
        raise


DB = transaction.get_connection()
SOMBRA = bool(getattr(settings, "HASNER_SOMBRA", False))
MODO = os.environ.get("TURNO_ABERTO_MODO", "SOMBRA_REAL" if SOMBRA else "SO_FOTO")
REVERSAO_PROD = Path("/app/logs/TURNO-ABERTO-CLASSE/reversao_comp11_v5.json")
COMP11 = (11, 2026)
COMP12 = (12, 2026)
EMPRESAS = (2, 3)
EMPRESAS_PROTEGIDAS = (2, 3, 4)
LIMITE_S = 5.0
UM_DIA = timedelta(days=1)
VINTE_HORAS = timedelta(hours=20)
POUSO_C20 = date(2026, 11, 5)
BORDA = date(2026, 11, 20)
TIPOS = ("turno_aberto", "saida_pendente")
CLASSE = (
    Q(modulo_origem__in=TIPOS) | Q(categoria__in=TIPOS)
    | Q(subcategoria="saida_pendente")
)
HORA_VALIDA = re.compile(r"(?:[01]\d|2[0-3]):[0-5]\d")

# Recibo raspado do anexo. ch -> empresa, colaborador, célula, batida S.
LOTE = {
    36171: (2, 826, 124826, 142541), 36213: (2, 265, 135811, 142974),
    36612: (3, 171, 140339, 143937), 36824: (2, 788, 129211, 145274),
    37274: (3, 165, 128345, 147476), 37387: (2, 941, 130040, 154093),
    37586: (2, 833, 129545, 148489), 37589: (2, 869, 129483, 148500),
    38278: (2, 670, 138363, 150949), 38289: (2, 877, 129951, 151471),
    38343: (2, 296, 137154, 151774), 38536: (2, 340, 132928, 152740),
    38675: (2, 1003, 142995, 152912), 38693: (2, 428, 134428, 152940),
    38947: (2, 1038, 144142, 154805), 39041: (2, 833, 129552, 154852),
    39044: (2, 869, 129490, 154917), 39045: (2, 985, 127393, 154859),
    39078: (2, 947, 129831, 163479), 39085: (2, 877, 129955, 155369),
    39679: (2, 934, 130423, 158366), 39755: (2, 55, 136821, 158438),
    39759: (2, 670, 138371, 158929), 39760: (2, 947, 129835, 159568),
    40131: (2, 983, 127895, 160838),
}
FORA_ESPERADO = {36171, 36213, 36612, 36824}
FECHAM = set(LOTE) - FORA_ESPERADO
COLABS = sorted({cid for _, cid, _, _ in LOTE.values()})

GRUPOS_HASH = ((2, 9), (2, 10), (3, 9), (3, 10), (4, 9), (4, 10))
HASH_RECIBO = {}


class Fora(RuntimeError):
    pass


def exigir(condicao, motivo):
    if not condicao:
        raise Fora(motivo)


def serializar(objeto):
    return json.dumps(objeto, default=str, ensure_ascii=False, sort_keys=True)


def emitir(tag, **campos):
    print(f"{tag} {serializar(campos)}", flush=True)


def emitir_encerramento(tag, **campos):
    try:
        emitir(tag, **campos)
    except (OSError, ValueError):
        print(f"{tag} {serializar(campos)}", file=sys.stderr, flush=True)


def digest(texto):
    return sha256(texto.encode("utf-8")).hexdigest()


def tabela(modelo):
    return modelo._meta.db_table


INSERCAO = {tabela(m) for m in (DecisaoPergunta, FollowupChamado, EventoCelula, LogAuditoria)}
ATUALIZACAO = {tabela(m) for m in (CH, PG, DisputaSupervisao, CelulaDia, Justificativa)}
VOLATEIS = {tabela(EventoCelula), tabela(LogAuditoria)}

# Campos que o consumidor do outbox escreve após o commit. [nao verificado]
# app/chamados/reconciliador.py:1549, app/chamados/reconciliador.py:1557
CAMPOS_CONSUMIDOR = {"processado_em", "tentativas", "erro"}


def valores(qs):
    campos = [campo.attname for campo in qs.model._meta.concrete_fields if not campo.primary_key]
    return list(qs.order_by("pk").values("pk", *campos))


def sql(comando):
    with DB.cursor() as cursor:
        cursor.execute(comando)
        if cursor.description is not None:
            return cursor.fetchone()
    return None


def estado_sql(erro):
    return getattr(erro.__cause__, "sqlstate", None) or getattr(erro, "sqlstate", None)


def envelope():
    exigir(MODO in {"SOMBRA_REAL", "SO_FOTO", "APPLY"}, "modo_invalido")
    if MODO in {"SOMBRA_REAL", "APPLY"}:
        exigir(HASH_RECIBO, "hash_recibo_vazio")
        exigir(
            isinstance(HASH_RECIBO, dict) and HASH_RECIBO.keys() == set(GRUPOS_HASH)
            and all(isinstance(sha, str) and re.fullmatch(r"[0-9a-f]{64}", sha)
                    for sha in HASH_RECIBO.values()),
            "hash_recibo_invalido",
        )
    exigir(not DB.in_atomic_block and DB.get_autocommit(), "transacao_externa")
    exigir(DB.vendor == "postgresql" and DB.schema_name == "juliani", "tenant_invalido")
    usar_sombra = MODO == "SOMBRA_REAL"
    host, banco = ("sombra_db", "sombra") if usar_sombra else ("saas_db", "saas_hasner")
    cfg = DB.settings_dict
    exigir(SOMBRA == usar_sombra and (cfg["HOST"], cfg["NAME"]) == (host, banco),
           "configuracao_fora_do_envelope")
    exigir(sql("SELECT current_database(), current_schema()") == (banco, "juliani"),
           "banco_ou_schema_real")
    exigir

[truncado em 20000 de 50121 caracteres]

## 03/12 07:34 · sessao fa264584bed5 · - · - · origem=Ronald (tmux)

A contagem existente em `app/folha/fora_da_folha.py:186-191` pode ser a autoridade. Preserve `None` para férias com lista vazia ou ausência de leitura e preserve `0` para a lista publicada de furo vazia. O retrato já distingue esses casos, e `fora_da_folha` também deve chamar a autoridade ao publicar `dias`. A ordenação de `fora_da_folha` usa a contagem numérica da linha de furo. `app/folha/retrato_folha.py:1246-1255`, `app/folha/fora_da_folha.py:234,263-265,284`, `app/folha/tests/test_retrato_folha_quadros.py:1409-1418`.

- Preview escreve travessão para `None` ou `0`. PDF de retidos escreve hífen para ambos. `app/folha/views.py:427-431`, `app/folha/retidos_pdf.py:89-97`.
- Lista do retrato deixa `None` em branco e imprime `0`. Drawer omite o sufixo para `None` e imprime `· 0`. PDF do retrato deixa `None` em branco, imprime `0` e o ordena antes de `None` no mesmo dono. `app/templates/folha/_retrato_lista.html:66`, `app/templates/folha/_retrato_raiox.html:74`, `app/folha/views_retrato.py:407-409,450-456`, `app/folha/tests/test_retrato_pdf_pacote.py:386-390`.
- Saldo trata os dois valores igualmente e mantém a faixa Cadastro. O recorte sem janela preserva o valor publicado. `app/folha/retrato_folha.py:459-465,1368-1379`.
- O RED das férias vazias deve testar o valor antes da formatação além das apresentações. Remover a conversão para `None` faz a autoridade voltar a devolver `0`, embora as duas saídas formatadas permaneçam idênticas. `app/folha/fora_da_folha.py:186-191`, `app/folha/views.py:427-431`, `app/folha/retidos_pdf.py:89-97`.
- As guardas de `furos_por_dia` limitam os detalhes de marcos e a severidade. A ausência de data no retorno também ocorre quando todos os marcos foram batidos. A matriz precisa manter a retenção publicada por discordância, conforme o teste existente. `app/relatorios/furos.py:198-208`, `app/folha/tests/test_raiox_dias_deriva.py:118-119`.
- `fonte unica` e `juiz unico` estão no glossário. `app/docs/GLOSSARIO.md:11-12`.
- O wrapper efetivo requer SSH e pode criar um commit e uma ref da cópia suja. O fallback usa Docker e rede. `--seco` termina antes das rotas. `bin/suite.sh:302-308,321-329,385-386,427-446,552-566`.

## 03/12 07:33 · sessao 6c2218f9ac51 · - · - · origem=Ronald (tmux)

O login e o refresh recusam toda situação diferente de `ativo`. A batida aceita `ativo` e `afastado` e tem códigos próprios para `desligado`, `ferias` e valores inválidos. A migração pode preservar os três contratos fazendo `esta_desligado` devolver o motivo de recusa conforme a operação e mantendo a chamada padrão como predicado booleano de desligamento. [api/login_helpers.py](/home/ronald/wt-codex-situacao-leitor-cru-050637/app/api/login_helpers.py:141), [api/views.py](/home/ronald/wt-codex-situacao-leitor-cru-050637/app/api/views.py:117), [api/tests/test_l030_batida_pela_porta.py](/home/ronald/wt-codex-situacao-leitor-cru-050637/app/api/tests/test_l030_batida_pela_porta.py:65)

O RED focal executado com a função da base e autenticação simulada confirmou 403 e `colab_inativo` para afastado. A asserção da mensagem falhou com `Colaborador desligado.` O diagnóstico de login também calcula a recusa pela situação crua e pode consumir a mesma decisão. [api/login_helpers.py](/home/ronald/wt-codex-situacao-leitor-cru-050637/app/api/login_helpers.py:38), [diagnostico_login.py](/home/ronald/wt-codex-situacao-leitor-cru-050637/app/colaboradores/management/commands/diagnostico_login.py:36)

A execução integral do recorte ficou [nao verificado]. A rota do wrapper usa SSH e grava referência Git, com fallback para Docker. `--seco` permite conferir os argumentos dentro das restrições. [suite.sh](/home/ronald/wt-codex-situacao-leitor-cru-050637/bin/suite.sh:302), [rota SSH](/home/ronald/wt-codex-situacao-leitor-cru-050637/bin/suite.sh:379), [referência Git](/home/ronald/wt-codex-situacao-leitor-cru-050637/bin/suite.sh:441), [fallback Docker](/home/ronald/wt-codex-situacao-leitor-cru-050637/bin/suite.sh:564) [nao verificado]

## 03/12 07:33 · sessao df5d2c3c773f · E4C-F5-82-FALTA · construtor · origem=Code

RESUMO: teste AST passou sobre o fonte da base e falhou nas duas mutações esperadas | proximo: Code rodar o `--only` e certificar | onde: app/chamados/tests/test_c2_endpoints_janela.py:59–84

A única alteração da cópia está no teste. Ele verifica a chamada a `chamados_visiveis_colab` por `Name` ou `Attribute`, aceita apelido de import e rejeita fatias com limite superior literal `30`, inclusive em funções aninhadas. `git diff --check` passou. (app/chamados/tests/test_c2_endpoints_janela.py:4,59–84)

**RED-CERTO em memória**, com o método isolado e o fonte de `api/views.py` lido do hash `ba3dec0ba58f8490e1eeb1c0d181229e259877ad`:

- **Base:** a versão antiga falhou na busca pelo nome no recorte. A versão AST passou as duas asserções. (app/chamados/tests/test_c2_endpoints_janela.py:59–84, app/api/views.py:965,1006–1007)
- **Cópia inline:** mantive o import e troquei a chamada pela cópia da consulta do juiz no próprio GET. Falhou na asserção que exige a chamada. (app/api/views.py:1006–1007, app/chamados/services/janela_colab.py:49–74, app/chamados/tests/test_c2_endpoints_janela.py:73–79)
- **Teto de 30:** mantive a chamada e inseri `chamados = chamados[:30]` após a ordenação. Falhou na asserção da fatia. (app/api/views.py:1007–1015, app/chamados/tests/test_c2_endpoints_janela.py:80–84)

**`--only chamados.tests.test_c2_endpoints_janela`: [nao verificado].** O recorte oficial exige pista remota ou Docker com banco, operações vedadas nesta volta. (bin/suite.sh:320–329,561–566)

Mensagem do commit único para o Code. `HEAD` segue em `ba3dec0ba58f8490e1eeb1c0d181229e259877ad`. (app/docs/LEIS.md:147)

```text
E4C-F5-82-FALTA c15 (Codex construtor): test_api_v2_usa_o_juiz_unico pergunta por AST, sem recorte de 2.200 caracteres (tri14 item 1)

Verifica no corpo de api_chamados_v2 a chamada ao juiz e a ausência de fatia
com limite superior 30. Os mutantes em memória falham nas respectivas
asserções em app/chamados/tests/test_c2_endpoints_janela.py:73–84.

LEI-AKITA: origem=app/chamados/tests/test_c2_endpoints_janela.py, testemunha=chamados_visiveis_colab, RED=mutantes da copia inline e do [:30], quem-mais-le=so o proprio teste, juizes novos=0, padrao=n/a (instrumento) [nao verificado]
OBRA: E4C-F5-82-FALTA
```

## 03/12 07:33 · sessao f43c26773fe5 · - · - · origem=Ronald (tmux)

A suíte real depende de SSH e, na rota local, de Docker e PostgreSQL. O `--seco` valida os rótulos e imprime o comando, com saída antes dessas rotas. [bin/suite.sh:302](/home/ronald/wt-codex-situacao-leitor-cru-050637/bin/suite.sh:302), [bin/suite.sh:377](/home/ronald/wt-codex-situacao-leitor-cru-050637/bin/suite.sh:377), [bin/suite.sh:564](/home/ronald/wt-codex-situacao-leitor-cru-050637/bin/suite.sh:564) [nao verificado]

Na base, o selo de batida executável via `unittest` passou em 6 de 6 testes. Os módulos `django.core`, `django.db` e `rest_framework` estão indisponíveis no Python local [nao verificado por arquivo:linha]. [api/tests/test_l030_selo_porta.py:1](/home/ronald/wt-codex-situacao-leitor-cru-050637/app/api/tests/test_l030_selo_porta.py:1) [nao verificado]

Para o RED local, a fonte da base pode ser lida em memória com `git show`. As situações do teste de lote devem vir das `CHOICES`. A catraca pode receber diretamente uma fonte com `return colab.situacao == 'desligado'`, seguindo o padrão de mutantes do selo de posto. [colaboradores/models.py:295](/home/ronald/wt-codex-situacao-leitor-cru-050637/app/colaboradores/models.py:295), [colaboradores/tests/test_selo_marca_do_posto_um_escritor.py:240](/home/ronald/wt-codex-situacao-leitor-cru-050637/app/colaboradores/tests/test_selo_marca_do_posto_um_escritor.py:240) [nao verificado]

A forma por objeto precisa aceitar `SimpleNamespace` sem PK, pois a porta avalia uma situação proposta antes de gravá-la. Os testes existentes também cobram 403 sem batida para férias e situação inválida, 401 no refresh de situação legada `inativo` e o bloco de recusa por desligamento nos dois kernels. [colaboradores/services/colaborador.py:55](/home/ronald/wt-codex-situacao-leitor-cru-050637/app/colaboradores/services/colaborador.py:55), [api/tests/test_l030_batida_pela_porta.py:65](/home/ronald/wt-codex-situacao-leitor-cru-050637/app/api/tests/test_l030_batida_pela_porta.py:65), [api/tests/test_api_login.py:238](/home/ronald/wt-codex-situacao-leitor-cru-050637/app/api/tests/test_api_login.py:238), [ponto/tests/test_afastado_nunca_bloqueia.py:33](/home/ronald/wt-codex-situacao-leitor-cru-050637/app/ponto/tests/test_afastado_nunca_bloqueia.py:33) [nao verificado]

## 03/12 07:33 · sessao 14f706698723 · - · - · origem=Ronald (tmux)

`padrao=juiz unico` consta no glossário e é aceito no campo da LEI-AKITA. [GLOSSARIO.md](/home/ronald/wt-codex-raiox-dias-deriva-033939/app/docs/GLOSSARIO.md:12) [PLANO-PADROES.md](/home/ronald/wt-codex-raiox-dias-deriva-033939/app/docs/PLANO-PADROES.md:58)

O recorte real usa SSH para `pista3`, pode gerar um `commit-tree` e atualiza a ref da pista. O fallback executa Docker com rede e banco. `--seco` retorna após validar e imprimir a seleção. [suite.sh](/home/ronald/wt-codex-raiox-dias-deriva-033939/bin/suite.sh:302) [suite.sh](/home/ronald/wt-codex-raiox-dias-deriva-033939/bin/suite.sh:379) [suite.sh](/home/ronald/wt-codex-raiox-dias-deriva-033939/bin/suite.sh:438) [suite.sh](/home/ronald/wt-codex-raiox-dias-deriva-033939/bin/suite.sh:564) [nao verificado]

Os dois selos estruturais podem rodar em memória com `unittest.TestCase` no lugar de `SimpleTestCase`, conforme receita do próprio selo de turno. A sessão verifica cada RED na base e no mutante. [test_medida_turno_do_par.py](/home/ronald/wt-codex-raiox-dias-deriva-033939/app/core/tests/test_medida_turno_do_par.py:28) [test_retrato_folha_um_derivador.py](/home/ronald/wt-codex-raiox-dias-deriva-033939/app/folha/tests/test_retrato_folha_um_derivador.py:28) [PROMPTS.md](/home/ronald/wt-codex-raiox-dias-deriva-033939/app/docs/PROMPTS.md:3225)

## 03/12 07:32 · sessao a5a5939ed34f · - · - · origem=Ronald (tmux)

A matriz pode indexar os horários e a marca de furo total devolvidos por `furos_por_dia` e manter a lista de retenções para as colunas, o total por data e o rótulo dos demais dias retidos. Isso preserva a discordância que retém mesmo com todos os marcos batidos. `app/folha/views.py:634-653,692-710`, `app/relatorios/furos.py:190-214`, `app/folha/tests/test_raiox_dias_deriva.py:118-122`.

O RED usa um dia retido com `sem_ancora=True` e todos os marcos apagados. A matriz deve exibir “Furo no espelho” na célula âmbar. A base mostra os horários faltantes na célula vermelha. O mutante apaga a guarda `or d.get('sem_ancora')`, restaurando esse resultado. `app/folha/views.py:642-648,692-696`, `app/folha/export.py:1355-1358`, `app/relatorios/furos.py:199`.

`padrao=juiz unico` consta em `app/docs/GLOSSARIO.md:12` e `app/docs/PLANO-PADROES.md:58`. O recorte efetivo da suíte aciona SSH e atualização de referência Git, com rota alternativa em Docker. O `--seco` apenas imprime o comando. `bin/suite.sh:302-308,426-446,503-508,564-570`. Nenhuma execução de teste nesta exploração.

## 03/12 07:21 · sessao a82145400c04 · TURNO-ABERTO-CLASSE · leitura · origem=Code

RESUMO: DELTA compara as seis pré-imagens validadas pelo recibo v8 e bloqueia qualquer alteração fora de `previsto_em`, `derivado_em` e `atualizado_em` (`ta_apply_v8.py:404–420,723–727`, `app/ponto/models.py:456–467,481–482`). SO_FOTO roda o DELTA na mesma leitura, grava e imprime a foto e emite os seis hashes para preenchimento manual. APPLY e SOMBRA_REAL recusam `HASH_RECIBO` vazio (`ta_apply_v8.py:297–311,556–557,733–741`). A pré-imagem histórica e o delta efetivo em PROD estão [nao verificado].

```python
"""TURNO-ABERTO-CLASSE — apply_v9 para o shell Django do tenant juliani.

DELTA e SO_FOTO leem TURNO_ABERTO_PREIMAGEM_RECIBO. Aponte a variável
para um JSON histórico com as chaves "2:9", "2:10", "3:9", "3:10",
"4:9" e "4:10". Cada valor é a lista integral das linhas da respectiva
empresa e competência à época do recibo v8, no formato de valores() e
em ordem de PK. Os seis hashes antigos validam essa entrada
(ta_apply_v8.py:404–420,723–727). Disponibilidade do JSON histórico:
[nao verificado].

O DELTA compara os estados persistidos. Escritor e toques sem diferença
entre esses estados: [nao verificado].

Copie a atribuição HASH_RECIBO emitida por SO_FOTO para a constante
deste script antes de APPLY ou SOMBRA_REAL. O caminho da foto é fixo
e a criação exige destino livre (ta_apply_v8.py:348–349,385–392).
"""

import json
import os
import re
import sys
from collections import Counter, defaultdict
from contextlib import ExitStack, contextmanager
from datetime import date, datetime, timedelta
from fcntl import LOCK_EX, LOCK_NB, flock
from hashlib import sha256
from pathlib import Path
from time import monotonic
from unittest.mock import patch

from django.conf import settings
from django.contrib.auth import get_user_model
from django.db import DatabaseError, transaction
from django.db.models import Q
from django.utils import timezone

from chamados import fcm_utils, push_utils [nao verificado]
from chamados.catalogo.motor import ENCERRADOS, VIVOS
from chamados.juizes import dia_do_fato, pergunta_viva
from chamados.models import (
    ChamadoColaborador as CH,
    DecisaoPergunta,
    DisputaSupervisao,
    FollowupChamado,
    PerguntaDisputa as PG,
    RegularizacaoExterna,
    RegularizacaoItemBatida,
)
from chamados.services.contexto import renovar_contexto
from chamados.services.disputa_emissao import fecho_do_repasse, push_disputa_silenciado [nao verificado]
from chamados.services.foto_e4b import capturar_escritas, medir_callbacks
from chamados.services.trava_do_colaborador import _TravaDoColaborador
from colaboradores.models import Colaborador
from core.models import LogAuditoria
from escala.alimentacao import vinculo_do_dia_carregado
from escala.models import CelulaDia, EventoCelula
from escala.utils import cadeia_do_dia
from folha.export import (
    _TravaDaEntrega,
    competencia_entregue,
    conteudo_do_txt,
    eventos_do_fechamento_da_competencia,
    montar_linhas_export,
    travar_entrega,
)
from folha.models import ExportacaoDominio
from folha.services.vigia_txt import diff_de_linhas
from pautas.models import ContadorPauta, Pauta
from ponto.management.commands.detectar_ausencias import Command as Emissor
from ponto.models import (
    Ausencia, Batida, DecisaoHE, DiaPago, FechamentoMensal, FotoBatida,
    Justificativa, TurnoMaterializado,
)
from ponto.services.cartorio import chamados_que_falam_de_batida, julgar_celula
from ponto.services.fechamento import competencia_do_fato, recalcular_fechamento_mes
from ponto.services.lastro import marcos_acesos
from ponto.turnos import batidas_apuraveis, turnos_do_colab


COMMITES_REGISTRADOS = {"COMMITADO", "COMMITADO_RECONCILIADO"} [nao verificado]
ABORTOS_REGISTRADOS = {"ABORTADO", "ABORTADO_RECONCILIADO"}
DESFECHOS_LOTE = {"LOTE_OK", "LOTE_PARADO"}


@contextmanager
def preservar_erro(etapa):
    original = sys.exception()
    try:
        yield
    finally:
        secundaria = sys.exception()
        if original is not None and secundaria is not None and secundaria is not original:
            original.add_note(f"{etapa}: {secundaria!r}")
            raise original from secundaria


@contextmanager
def abrir_atos(foto):
    caminho = foto.with_name(f"{foto.name}.atos.jsonl")
    fd = os.open(caminho, os.O_RDWR | os.O_CREAT | os.O_APPEND, 0o600)
    atos = os.fdopen(fd, "a+b", buffering=0)
    try:
        flock(atos.fileno(), LOCK_EX | LOCK_NB)
        yield atos
    finally:
        with preservar_erro("fechar JSONL"):
            atos.close()


def sincronizar_diretorio_dos_atos(foto):
    fd = os.open(foto.parent, os.O_RDONLY | os.O_DIRECTORY)
    try:
        os.fsync(fd)
    finally:
        with preservar_erro("fechar diretorio do JSONL"):
            os.close(fd)


def gravar_ato(atos, estado, pk, **campos):
    linha = (serializar(dict(estado=estado, pk=pk, **campos)) + "\n").encode("utf-8")
    fd = atos.fileno()
    inicio = os.fstat(fd).st_size
    sincronizado = False
    try:
        if os.write(fd, linha) != len(linha):
            raise OSError(f"escrita_parcial_no_jsonl:{pk}:{estado}")
        os.fsync(fd)
        sincronizado = True
    finally:
        if not sincronizado:
            with preservar_erro("restaurar JSONL apos falha de gravacao"):
                os.ftruncate(fd, inicio)
                os.fsync(fd)


def gravar_desfecho_lote(atos, estado, resumo, **campos):
    contagens = {k: len(v) for k, v in resumo.items() if isinstance(v, list)}
    gravar_ato(atos, estado, None, **resumo, contagens=contagens, **campos)


def ler_atos(atos, ja_commitados_antes, incertos):
    atos.seek(0)
    em_aberto = None
    for numero, linha in enumerate(atos, 1):
        exigir(linha.endswith(b"\n"), f"linha_incompleta_no_jsonl:{numero}")
        ato = json.loads(linha)
        exigir(isinstance(ato, dict), f"ato_invalido:{numero}")
        pk, estado = ato.get("pk"), ato.get("estado")
        exigir(isinstance(estado, str), f"estado_invalido_no_jsonl:{numero}")
        if estado in DESFECHOS_LOTE:
            exigir("pk" in ato and pk is None and ato.get("concluiu") is (estado == "LOTE_OK"),
                   f"desfecho_de_lote_invalido:{numero}")
            continue
        exigir(type(pk) is int and pk in FECHAM, f"pk_invalido_no_jsonl:{numero}")
        if estado == "INTENCAO":
            exigir(em_aberto is None and not incertos and pk not in ja_commitados_antes
                   and isinstance(ato.get("recibo"), dict), f"intencao_invalida:{numero}")
            em_aberto = ato
            incertos.append(pk)
        else:
            exigir(em_aberto is not None and pk == em_aberto["pk"]
                   and estado in COMMITES_REGISTRADOS | ABORTOS_REGISTRADOS | {"INDETERMINADO"}, [nao verificado]
                   f"desfecho_invalido:{numero}")
            if estado in COMMITES_REGISTRADOS: [nao verificado]
                ja_commitados_antes.append(pk)
            if estado != "INDETERMINADO":
                incertos.remove(pk)
            em_aberto = None
    return em_aberto


def reconciliar_intencao(atos, intencao, ja_commitados_antes, incertos):
    pk = intencao["pk"]
    mudancas = intencao["recibo"].get("mudancas")
    imagens = [
        (m[2], m[3]) for m in mudancas
        if isinstance(m, list) and len(m) == 4 and m[:2] == [tabela(CH), pk]
    ] if isinstance(mudancas, list) else []
    antes, depois = imagens[0] if len(imagens) == 1 else (None, None)
    chaves = {"pk", *(c.attname for c in CH._meta.concrete_fields if not c.primary_key)}
    comparaveis = all(
        isinstance(imagem, dict) and imagem.keys() == chaves and imagem["pk"] == pk
        for imagem in (antes, depois)
    )
    campos = sorted(chaves) if comparaveis else []
    classe = "INDETERMINADO"
    try:
        with transacao_de_leitura():
            linhas = valores(CH.objects.filter(pk=pk))
        if comparaveis and linhas:
            a, b, atual = map(serializar, (antes, depois, linhas[0]))
            if a != b:
                if atual == b:
                    classe = "COMMITADO_RECONCILIADO" [nao verificado]
                elif atual == a:
                    classe = "ABORTADO_RECONCILIADO"
        if classe != "INDETERMINADO":
            gravar_ato(atos, classe, pk, campos=campos)
            if classe == "COMMITADO_RECONCILIADO": [nao verificado]
                ja_commitados_antes.append(pk)
            incertos.remove(pk)
    finally:
        with preservar_erro("emitir RECONCILIA"):
            emitir_encerramento("RECONCILIA", pk=pk, classe=classe, campos=campos)


def main():
    if MODO == "DELTA":
        try:
            envelope()
            with transacao_de_leitura():
                conferir_delta_recibo(linhas_do_hash())
        finally:
            with preservar_erro("fechar conexao Django"):
                DB.close()
        return

    commitados, adiados, incertos = [], [], [] [nao verificado]
    ja_commitados_antes = []
    contexto_pos = {}
    arquivo = atos = None
    erro_incompleto = None
    dps_iniciados = encerrou = incompleto = parada_iniciada = False

    def conferir_pos(esperado, inseridos, ch, fase):
        pos_check_ok = False
        try:
            pos_check(banco, agora, base, esperado, inseridos, ch, fase)
            pos_check_ok = True
        finally:
            if not pos_check_ok:
                contexto_pos.update(ch=ch, fase=fase)

    def resumir(concluiu):
        feitos = [recibo["dp"]["ch"] for recibo in commitados] [nao verificado]
        pendentes = [] if MODO == "SO_FOTO" else sorted(
            FECHAM - set(feitos) - set(ja_commitados_antes) - set(incertos)
        )
        incompleto = bool(adiados or incertos or pendentes)
        return dict(
            modo=MODO, concluiu=concluiu and not incompleto,
            commitados=feitos, ja_commitados_antes=ja_commitados_antes, [nao verificado]
            adiados=adiados, commit_indeterminado=incertos, pendentes=pendentes, [nao verificado]
        ), incompleto

    def emitir_dps():
        for recibo in commitados: [nao verificado]
            emitir_encerramento("DP", **recibo["dp"])

    def emitir_resumo(resumo, incompleto):
        if incompleto:
            emitir_encerramento("LOTE_INCOMPLETO", **resumo)
        emitir_encerramento("RESUMO", **resumo)

    def parar(saida_atos, erro):
        nonlocal incompleto, parada_iniciada
        parada_iniciada = True
        resumo, incompleto = resumir(False)
        campos = {}
        if contexto_pos:
            motivo = f"pos_check:{type(erro).__name__}"
            campos = contexto_pos
        elif erro is erro_incompleto and erro is not None:
            motivo = "lote_incompleto"
        elif isinstance(erro, Fora):
            motivo = str(erro)
        elif isinstance(erro, DatabaseError):
            motivo = "erro_banco"
            campos = dict(sqlstate=estado_sql(erro), tipo=type(erro).__name__)
        else:
            motivo = type(erro).__name__
        try:
            if saida_atos is not None:
                with preservar_erro("gravar LOTE_PARADO"):
                    gravar_desfecho_lote(saida_atos, "LOTE_PARADO", resumo, motivo=motivo, **campos)
        finally:
            with preservar_erro("emitir encerramento de falha"):
                try:
                    if erro is not erro_incompleto or erro is None:
                        emitir_encerramento(
                            "LOTE_PARADO", modo=MODO, motivo=motivo, concluiu=False,
                            commitados=resumo["commitados"], ja_commitados_antes=ja_commitados_antes, [nao verificado]
                            commit_indeterminado=incertos, **campos, [nao verificado]
                        )
                finally:
                    try:
                        if not dps_iniciados:
                            with preservar_erro("emitir DP"):
                                emitir_dps()
                    finally:
                        with preservar_erro("emitir RESUMO"):
                            emitir_resumo(resumo, incompleto)

    try:
        try:
            with ExitStack() as recursos:
                try:
                    try:
                        banco = envelope()
                        agora = timezone.now()
                        with patch.object(timezone, "now", new=lambda: agora):
                            arquivo = REVERSAO_PROD
                            if MODO == "SOMBRA_REAL":
                                carimbo = agora.strftime("%Y%m%dT%H%M%S%f")
                                arquivo = (
                                    Path("/sombra/TURNO-ABERTO-CLASSE")
                                    / f"reversao_comp11_v5_{carimbo}.json"
                                )
                            if MODO == "SO_FOTO":
                                base = leitura_global(banco, agora, pre=True)
                                conferir_base(base)
                            if MODO in {"SOMBRA_REAL", "SO_FOTO"}:
                                arquivo.parent.mkdir(parents=True, mode=0o700, exist_ok=True)
                            else:
                                guardada = json.loads(arquivo.read_text(encoding="utf-8"))

                            atos = recursos.enter_context(abrir_atos(arquivo))
                            sincronizar_diretorio_dos_atos(arquivo)
                            if MODO == "SOMBRA_REAL":
                                with transacao_de_leitura():
                                    foto_sombra = foto_reversao(banco)
                                gravar_foto(arquivo, foto_sombra)
                                guardada = json.loads(arquivo.read_text(encoding="utf-8"))

                            if MODO == "SO_FOTO":
                                gravar_foto(arquivo, base["foto"])
                                emitir("FOTO", **base["foto"])
                                hashes = {k: v[1] for k, v in base["hashes"].items()}
                                print(f"HASH_RECIBO = {hashes!r}", flush=True)
                            else:
                                orfa = ler_atos(atos, ja_commitados_antes, incertos)
                                if orfa is not None:
                                    reconciliar_intencao(atos, orfa, ja_commitados_antes, incertos)
                                exigir(not ja_commitados_antes and not incertos, "foto_com_atos_anteriores")
                                base = leitura_global(banco, agora, pre=True)
                                conferir_base(base)
                                conferir_foto_guardada(guardada, base["foto"])
                                emitir("FOTO_REVALIDADA", arquivo=arquivo, modo=MODO)
                                executar_lote(
                                    agora, arquivo, atos, base, commitados, adiados, incertos, conferir_pos, [nao verificado]
                                )
                    finally:
                        with preservar_erro("fechar conexao Django"):
                            DB.close()

                    resumo, incompleto = resumir(True)
                    dps_iniciados = True
                    emitir_dps()
                    if incompleto:
                        erro_incompleto = SystemExit(1)
                        raise erro_incompleto
                    gravar_desfecho_lote(atos, "LOTE_OK", resumo)
                    emitir_resumo(resumo, incompleto)
                    encerrou = True
                finally:
                    erro = sys.exception()
                    if not encerrou or erro is not None:
                        with preservar_erro("encerrar lote"):
                            parar(atos, erro)
        finally:
            erro = sys.exception()
            if erro is not None and atos is not None and not parada_iniciada:
                with preservar_erro("registrar parada na saida do JSONL"):
                    if atos.closed:
                        with abrir_atos(arquivo) as reabertos:
                            parar(reabertos, erro)
                    else:
                        parar(atos, erro)
    except SystemExit as erro:
        if incompleto or erro.code is None or isinstance(erro.code, int) and erro.code % 256 == 0:
            erro.code = 1
        raise


DB = transaction.get_connection()
SOMBRA = bool(getattr(settings, "HASNER_SOMBRA", False))
MODO = os.environ.get("TURNO_ABERTO_MODO", "SOMBRA_REAL" if SOMBRA else "SO_FOTO")
REVERSAO_PROD = Path("/app/logs/TURNO-ABERTO-CLASSE/reversao_comp11_v5.json")
COMP11 = (11, 2026)
COMP12 = (12, 2026)
EMPRESAS = (2, 3)
EMPRESAS_PROTEGIDAS = (2, 3, 4)
LIMITE_S = 5.0
UM_DIA = timedelta(days=1)
VINTE_HORAS = timedelta(hours=20)
POUSO_C20 = date(2026, 11, 5)
BORDA = date(2026, 11, 20)
TIPOS = ("turno_aberto", "saida_pendente")
CLASSE = (
    Q(modulo_origem__in=TIPOS) | Q(categoria__in=TIPOS)
    | Q(subcategoria="saida_pendente")
)
HORA_VALIDA = re.compile(r"(?:[01]\d|2[0-3]):[0-5]\d")

# Recibo raspado do anexo. ch -> empresa, colaborador, célula, batida S.
LOTE = {
    36171: (2, 826, 124826, 142541), 36213: (2, 265, 135811, 142974),
    36612: (3, 171, 140339, 143937), 36824: (2, 788, 129211, 145274),
    37274: (3, 165, 128345, 147476), 37387: (2, 941, 130040, 154093),
    37586: (2, 833, 129545, 148489), 37589: (2, 869, 129483, 148500),
    38278: (2, 670, 138363, 150949), 38289: (2, 877, 129951, 151471),
    38343: (2, 296, 137154, 151774), 38536: (2, 340, 132928, 152740),
    38675: (2, 1003, 142995, 152912), 38693: (2, 428, 134428, 152940),
    38947: (2, 1038, 144142, 154805), 39041: (2, 833, 129552, 154852),
    39044: (2, 869, 129490, 154917), 39045: (2, 985, 127393, 154859),
    39078: (2, 947, 129831, 163479), 39085: (2, 877, 129955, 155369),
    39679: (2, 934, 130423, 158366), 39755: (2, 55, 136821, 158438),
    39759: (2, 670, 138371, 158929), 39760: (2, 947, 129835, 159568),
    40131: (2, 983, 127895, 160838),
}
FORA_ESPERADO = {36171, 36213, 36612, 36824}
FECHAM = set(LOTE) - FORA_ESPERADO
COLABS = sorted({cid for _, cid, _, _ in LOTE.values()})

HASH_RECIBO_V8 = {
    (2, 9): "f59f45f0929fcf2ad826c40d5e3cfc62f4fbfd27fd74d3c0f4dbad4b340256d0",
    (2, 10): "14aaf408f4b01807d841db08e683e61952f864678102ad6ad2697f1df2984579",
    (3, 9): "49235d96bbea93b2eb6fcf0c4671ba04a3dd5c2d8b15f6bc1f0216be90fd872c",
    (3, 10): "99407f8af06485f41961713fee8a62fdea608af44679f2d51bca0f9d1316ec79",
    (4, 9): "e5b9fe7172f6f8c6314e75e4a72776ef155c21f25ffe57156ad815ccf3a66e81",
    (4, 10): "41cfba0fa5898e7bf4b96a017ec7953b7f552fc6f8cd5a801af7fa478d254fb4",
}
HASH_RECIBO = {}

# app/ponto/models.py:456–467,481–482
CAMPOS_DELTA_RECIBO = {"previsto_em", "derivado_em", "atualizado_em"}


class Fora(RuntimeError):
    pass


def exigir(condicao, motivo):
    if not condicao:
        raise Fora(motivo)


def serializar(objeto):
    return json.dumps(objeto, default=str, ensure_ascii=False, sort_keys=True)


def emitir(tag, **campos):
    print(f"{tag} {serializar(campos)}", flush=True)


def emitir_encerramento(tag, **campos):
    try:
        emitir(tag, **campos)
    except (OSError, ValueError):
        print(f"{tag} {serializar(campos)}", file=sys.stderr, flush=True)


def digest(texto):
    return sha256(texto.encode("utf-8")).hexdigest()


def tabela(modelo):
    return modelo._meta.db_table


INSERCAO = {tabela(m) for m in (DecisaoPergunta, FollowupChamado, EventoCelula, LogAuditoria)}
ATUALIZACAO = {tabela(m) for m in (CH, PG, DisputaSupervisao, CelulaDia, Justificativa)}
VOLATEIS = {tabela(EventoCelula), tabela(LogAuditoria)}

# Campos que o consumidor do outbox escreve após o commit. [nao verificado]
# app/chamados/reconciliador.py:1549, app/chamados/reconciliador.py:1557
CAMPOS_CONSUMIDOR = {"processado_em", "tentativas", "erro"}


def valores(qs):
    campos = [campo.attname for campo in qs.model._meta.concrete_fields if not campo.primary_key]
    return list(qs.order_by("pk").values("pk", *campos))


def sql(comando):
    with DB.cursor() as cursor:

[truncado em 20000 de 53456 caracteres]

## 03/12 07:18 · sessao 7c3fc494f771 · FERIADO-POR-POSTO · sonda · origem=Code

RESUMO 20/11 — HE100 / saída antecipada, em minutos, na sonda fornecida: **114: 418,45 / 0,00 · 278: 414,02 / 0,00 · 468: 0,00 / 0,00.** A borda preservou os turnos de 20/11 nos três casos na reprodução local. [fechamento.py:155](/home/ronald/codex_ws/dc4b9867d3dc83ce1b44637f0c2c1bdef7e7f362/app/ponto/services/fechamento.py:155)

- **114** teve 24,74 min de saída antecipada no período de folga trabalhada. O total soma apenas `periodos` e ficou em 0,00 min. [motor_calculo_v2.py:351](/home/ronald/codex_ws/dc4b9867d3dc83ce1b44637f0c2c1bdef7e7f362/app/ponto/motor_calculo_v2.py:351)
- **468** teve 140 min bloqueados pela L-097 na sonda. O bloqueio zera os minutos trabalhados e a HE100 do período. [motor_calculo_v2.py:1649](/home/ronald/codex_ws/dc4b9867d3dc83ce1b44637f0c2c1bdef7e7f362/app/ponto/motor_calculo_v2.py:1649)

Na comparação em memória, usei os marcos fornecidos dos dias de trabalho como horários do modelo de escala. O filtro retirou apenas batidas de turnos fechados de 21/11. [motor_calculo_v2.py:944](/home/ronald/codex_ws/dc4b9867d3dc83ce1b44637f0c2c1bdef7e7f362/app/ponto/motor_calculo_v2.py:944) [fechamento.py:167](/home/ronald/codex_ws/dc4b9867d3dc83ce1b44637f0c2c1bdef7e7f362/app/ponto/services/fechamento.py:167)

Reexecução da `sonda.py` original e efeito da borda em produção [nao verificado].

_9791 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
