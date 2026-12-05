# CODEX-ESTADO

> Ultima resposta processada: **05/12/2026 14:49** · publicado em **05/12/2026 14:51** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 05/12 14:49 · sessao c81c090e85d5 · OS6-BOTAO-DO-DIA · construtor · origem=Code

RESUMO: bloqueia 1 | proximo: Code executar o RED, a cura e os mutantes com Node | onde: app/core/tests/test_smoke_feriado_encerramento.py:83  
leis lidas: L-001, L-002, L-071, L-074, L-123, L-126 e L2 UI. [LEIS.md](/home/ronald/wt-codex-os6-botao-do-dia-123246/app/docs/LEIS.md:59) · [LEIS-UI.md](/home/ronald/wt-codex-os6-botao-do-dia-123246/app/docs/LEIS-UI.md:23)

O driver agora trata as rejeições de `Fetch` com e sem recarga e marca o encerramento antes do `kill()`. Erros de CDP anteriores ao fechamento continuam em `motivo`, inclusive quando chegam na mesma leitura que `pronto`. [Tratamento do pipe](/home/ronald/wt-codex-os6-botao-do-dia-123246/app/core/tests/smoke_feriado_chromium.js:35) · [Veredito e fechamento](/home/ronald/wt-codex-os6-botao-do-dia-123246/app/core/tests/smoke_feriado_chromium.js:129)

**Censo.** O smoke de feriado chama o driver sem `urlRecarga`, inclusive no cenário de exceção. O smoke de ausência usa o mesmo driver com `urlRecarga` nos dois testes de salvar pelo painel. O novo teste usa um pipe simulado. [Feriado](/home/ronald/wt-codex-os6-botao-do-dia-123246/app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:561) · [Ausência](/home/ronald/wt-codex-os6-botao-do-dia-123246/app/core/tests/test_smoke_clique_ausencia_efeito.py:152) · [Teste novo](/home/ronald/wt-codex-os6-botao-do-dia-123246/app/core/tests/test_smoke_feriado_encerramento.py:79) [nao verificado]

**RED e mutantes.** Na simulação em V8, a base falhou em 6 de 8 cenários e a cura passou os 8. Restaurar `if (urlRecarga)` em torno do `catch` deixou a rejeição do `SIGTERM` sem tratamento. Restaurar `encerrando = Boolean(urlRecarga)` permitiu escrita após o início do fechamento. Remover o listener de erro do pipe de leitura derrubou os casos de fechamento com erro no pipe. Descartar `vereditoDeFalha` na saída ou esvaziar o `catch` fez o erro de CDP voltar a `motivo: null`. [Teste de fechamento](/home/ronald/wt-codex-os6-botao-do-dia-123246/app/core/tests/test_smoke_feriado_encerramento.py:91) · [Teste de erro CDP](/home/ronald/wt-codex-os6-botao-do-dia-123246/app/core/tests/test_smoke_feriado_encerramento.py:97) · [Resultados por mutante](/home/ronald/wt-codex-os6-botao-do-dia-123246/app/r.md:10) [nao verificado]

O `unittest` local parou na exigência do binário `node`. O RED-CERTO em subprocesso, a suíte com Chromium e a atribuição da queda da c14 a essa corrida ficam [nao verificado]. O relatório e a mensagem de commit estão na cópia. [Bloqueio local](/home/ronald/wt-codex-os6-botao-do-dia-123246/app/core/tests/test_smoke_feriado_encerramento.py:81) · [r.md](/home/ronald/wt-codex-os6-botao-do-dia-123246/app/r.md:1) · [msg_c15.txt](/home/ronald/wt-codex-os6-botao-do-dia-123246/app/msg_c15.txt:1) [nao verificado]

## 05/12 14:46 · sessao c04acadabf78 · DIA-DA-BATIDA-JUIZ-UNICO · leitura · origem=Code

RESUMO: bloqueia 2 | proximo: corrigir o perimetro do motor e alimentar escalas na chamada direta | onde: app/ponto/motor_calculo_v2.py:628
leis lidas: DIA-F29-LEI-0512-1325 pelo excerto do pedido, íntegra [nao verificado]. L-085 e L-087 em `app/docs/LEIS.md:117` e `app/docs/LEIS.md:119`. Corte do `!` em `app/docs/BACKLOG.md:1968`.

### 1. Testes do diff [nao verificado]

| Teste completo | Regra provada | [nao verificado]
|---|---|
| `ponto.tests.test_flip_auto_relogio.FlipAutoRelogioTest.test_RED_pareador_le_papeis_da_ata_sem_consultar_intervalo_de_hoje` | Publica `08:00 → E` e `17:00 → S` a partir da ata, com zero chamadas a `intervalo_cadastrado`. `app/ponto/tests/test_flip_auto_relogio.py:55–56` |
| `ponto.tests.test_premarcacao_sem_marcos.PremarcacaoSemMarcosTest.test_RED_ata_recusada_nao_devolve_periodo_ao_tipo_gravado` | A ata que perde a reivindicação fica recusada e seu dia fica sem o período e a entrada de intervalo gerados pelo tipo gravado. `app/ponto/tests/test_premarcacao_sem_marcos.py:124–133` |
| `ponto.tests.test_premarcacao_sem_marcos.PremarcacaoSemMarcosTest.test_RED_fechamento_julga_a_recusa_uma_vez_com_a_carga_do_lote` | Na fatia do teste, o fechamento julga cada uma das duas atas uma vez com os vínculos do lote, faz zero chamadas a `_escalas_da_ata` e apura 420 minutos. `app/ponto/tests/test_premarcacao_sem_marcos.py:149–158` |

### 2. RED_base

Para reproduzir `7f556d284` com os testes de `6866c2167`, voltar os cinco arquivos de produção. Reconstruí a base em memória pelo inverso do anexo e conferi os hashes abreviados dos cinco arquivos antes e depois. O módulo do relógio rodou diretamente. Os dois REDs de pré-marcação rodaram em memória com dublês de Django e do ORM, pois a importação direta parou em `django.conf`. A execução na suíte Django e o efeito em produção ficam [nao verificado]. `app/ponto/adaptador_motor.py:47`, `app/ponto/juiz_batida.py:162`, `app/ponto/motor_calculo_v2.py:14,628`, `app/ponto/services/fechamento.py:403`, `app/ponto/turnos.py:1578`.

| Teste | Resultado observado na base reconstruída | [nao verificado]
|---|---|
| Ata recusada | Cai no `assertEqual` da linha 131. Espera só `24/10 22:00 → 25/10 06:00` e recebe também `25/10 10:00 → 11:00`. A recusa de `25/10` já passa na linha 124. A chave `25/10 10:00` também fica no mapa de intervalos, embora a primeira falha interrompa o teste antes da linha 133. `app/ponto/tests/test_premarcacao_sem_marcos.py:124–133` |
| Julgamento com a carga do lote | Cai no `assertEqual` da linha 155. Espera `[24/10, 25/10]` e recebe essa sequência três vezes, com seis chamadas `com_intervalo=False`. Foram duas chamadas a `_escalas_da_ata([1])`, contra zero esperado na linha 157. O resultado continuou em 420 minutos. `app/ponto/tests/test_premarcacao_sem_marcos.py:153–158` |
| Leitura de papéis do relógio | **Passa na base.** O mapa E/S já era publicado sem consultar o intervalo cadastrado. A mudança no teste inclui `_PapeisDaAta` na extração por AST e espiona o juiz real. `app/ponto/tests/test_flip_auto_relogio.py:35–56`, `app/ponto/turnos.py:1634` |

Na base, o fechamento calculava a recusa com as batidas do lote e `_periodos_pelo_marco` voltava a calculá-la com as batidas apuráveis recebidas pelo motor. Havia ainda a chamada que publica os papéis para o pareador. O teste conta as três passagens na sua fatia. Uma divergência de resultado entre universos em múltiplas vigências fica [nao verificado]. `app/ponto/services/fechamento.py:383–405`, `app/ponto/motor_calculo_v2.py:548–550,625–637,2601–2604`.

### 3. Mutantes da regra

Cada `antes` ocorre uma vez na cópia. Os cinco arquivos mutados compilaram e as falhas abaixo foram observadas em memória. `app/ponto/turnos.py:1634,1803`, `app/ponto/adaptador_motor.py:62`, `app/ponto/services/fechamento.py:405,407`.

```json
{
  "mutantes": [
    {
      "nome": "le_pausa_para_publicar_papeis",
      "arquivo": "app/ponto/turnos.py",
      "antes": "r = periodos_do_dia(cel, None, com_intervalo=False, vinculos_por_id=vinculos_por_id)",
      "depois": "r = periodos_do_dia(cel, None, com_intervalo=True, vinculos_por_id=vinculos_por_id)"
    },
    {
      "nome": "omite_recusa_no_mapa",
      "arquivo": "app/ponto/turnos.py",
      "antes": "            out.atas_recusadas.add(_d)\n",
      "depois": ""
    },
    {
      "nome": "omite_entrada_no_indice_de_recusadas",
      "arquivo": "app/ponto/adaptador_motor.py",
      "antes": "periodos.entradas_recusadas.add(e_ts)",
      "depois": "periodos.entradas_recusadas.discard(e_ts)"
    },
    {
      "nome": "omite_ata_do_ato",
      "arquivo": "app/ponto/services/fechamento.py",
      "antes": "ata_do_ato = atas_no_ato(colab.id, papeis, celulas_da_ata)",
      "depois": "ata_do_ato = nullcontext()"
    },
    {
      "nome": "recarrega_escalas_da_ata",
      "arquivo": "app/ponto/services/fechamento.py",
      "antes": "intra_max_s=motor.AUT_INTRA_MAX_S, escalas={colab.id: escalas},",
      "depois": "intra_max_s=motor.AUT_INTRA_MAX_S, escalas=None,"
    }
  ]
}
```

| Mutante | Teste que cai | [nao verificado]
|---|---|
| `le_pausa_para_publicar_papeis` | `test_RED_pareador_le_papeis_da_ata_sem_consultar_intervalo_de_hoje` recebe uma chamada a `intervalo_cadastrado`, contra zero. `app/ponto/tests/test_flip_auto_relogio.py:56` |
| `omite_recusa_no_mapa` | `test_RED_ata_recusada_nao_devolve_periodo_ao_tipo_gravado` recebe o período extra `10:00 → 11:00`. Também cai `test_RED_fechamento_julga_a_recusa_uma_vez_com_a_carga_do_lote`, com 660 minutos contra 420. `app/ponto/tests/test_premarcacao_sem_marcos.py:131,158` |
| `omite_entrada_no_indice_de_recusadas` | `test_RED_ata_recusada_nao_devolve_periodo_ao_tipo_gravado` recebe o período extra `10:00 → 11:00`. `app/ponto/tests/test_premarcacao_sem_marcos.py:131` |
| `omite_ata_do_ato` | `test_RED_fechamento_julga_a_recusa_uma_vez_com_a_carga_do_lote` registra quatro julgamentos, contra dois. `app/ponto/tests/test_premarcacao_sem_marcos.py:155` |
| `recarrega_escalas_da_ata` | `test_RED_fechamento_julga_a_recusa_uma_vez_com_a_carga_do_lote` conserva os dois julgamentos e cai pela chamada extra a `_escalas_da_ata([1])`. `app/ponto/tests/test_premarcacao_sem_marcos.py:155–157` |

### 4. MOD

`--only "ponto.tests.test_flip_auto_relogio ponto.tests.test_premarcacao_sem_marcos"`  
`bin/suite.sh:226`, `app/ponto/tests/test_flip_auto_relogio.py:24`, `app/ponto/tests/test_premarcacao_sem_marcos.py:111,135`.

### 5. Perímetro e `escalas=`

1. **O diff toca o motor fora de 715 e 623.** Na numeração de `6866c2167`, altera o import em `app/ponto/motor_calculo_v2.py:628`, troca o bloco de recusa e filtragem em `app/ponto/motor_calculo_v2.py:631–637` e altera o comentário em `app/ponto/motor_calculo_v2.py:639`. O pulo antigo das linhas 724–725 da base foi removido entre `app/ponto/motor_calculo_v2.py:722` e `app/ponto/motor_calculo_v2.py:723`. As linhas atuais `app/ponto/motor_calculo_v2.py:623,715` ficaram intactas.
2. **A chamada direta do motor segue sem `escalas=`.** O fechamento fornece a carga e publica o contexto, que o motor reaproveita. Fora desse contexto, se houver ata com geradora, a chamada direta ainda alcança `_escalas_da_ata`. Observei uma chamada no subcaso com geradora do teste direto. A incidência de N+1 em produção fica [nao verificado]. `app/ponto/services/fechamento.py:403–409`, `app/ponto/motor_calculo_v2.py:548–550`, `app/ponto/turnos.py:1544–1549,1578–1596`, `app/ponto/tests/test_premarcacao_sem_marcos.py:93–105`.

## 05/12 14:40 · sessao 84fb9027b895 · OS6-BOTAO-DO-DIA · leitura · origem=Code

RESUMO: bloqueia 1 | proximo: obter o diff do merge-base com main até o hash da cópia | onde: app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:574  
leis lidas: L-001 origem, L-002 fonte única, L-071 duas cascas, L-074 veredito pelo rc, L2 UI tela e ação (`app/docs/LEIS.md:59–60,98,101`, `app/docs/LEIS-UI.md:23–25`).

### 1. Atribuição

**O traceback mostra uma falha do processo de medição. A hipótese mais sustentada é instabilidade preexistente do instrumento.** O `rc=1` é do comando `node … smoke_feriado_chromium.js`, que lança o Chromium e encaminha seu `stderr`. A asserção de rc falhou antes da leitura do JSON e antes da asserção esperada do mutante. A cópia registra o mesmo subteste com rc 1 e D-Bus em outra obra e registra uma ocorrência em que o subteste também passou no mesmo SHA. A causa do rc 1 desta rodada, inclusive eventual participação de D-Bus, fica [nao verificado]. `falha.txt:8–18`, `app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:561–586,764–767`, `app/core/tests/smoke_feriado_chromium.js:18–24`, `app/docs/RELATO.md:500,936,1315`.

**O que o subteste mede.** `test_MORDE_excecao_na_medicao` seleciona a ficha real em `base.html`, na página a 1366 px. A sonda espera o calendário HTMX, localiza o formulário do feriado e lança `falha simulada ao medir o gatilho` antes do clique. O controle exige que a exceção chegue no JSON como `Exceção na sonda: …` e faça a conferência falhar com essa mensagem. No cenário normal, a sonda clica no gatilho e confere geometria, foco, visibilidade e o `action` do formulário POST. A view de escrita do feriado fica fora desse percurso. `app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:281–328,348–364,404–435,502–506,619–620,664–673,720–741,764–767`, `app/ponto/urls.py:59`, `app/ponto/views.py:3631–3648`.

**Dependências e encontro com a obra.**

- **View, template e JS do calendário.** O teste faz GET da ficha e de `calendario_ponto`. A ficha carrega `calendario_partial.html` via HTMX, o partial inclui `_calendario_grade.html`, e a grade inclui `_feriado_vira_trabalho.html` quando o calendário oferece a ação e a view concede edição. A casca inclui `popover-acao.js`, e o smoke serve o JS da própria cópia. `app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:545–559,633–639,735–741`, `app/colaboradores/views.py:483–493,2040–2065`, `app/colaboradores/services/calendario.py:901–908`, `app/templates/colaboradores/detalhe.html:207–215`, `app/templates/colaboradores/calendario_partial.html:72`, `app/templates/colaboradores/partials/_calendario_grade.html:97–100`, `app/templates/ponto/partials/_feriado_vira_trabalho.html:6–13`, `app/templates/base.html:409`.
- **Gaveta do Retrato.** O registro da obra identifica `_retrato_o_que_fazer.html` e a publicação de destinos pelo C19. O smoke faz GET de `painel_colaborador` sem `mes` e `ano`, então a condição que chama `portas_e_dias_da_linha` fica fechada e o template do painel omite o bloco do Retrato. No cenário que falhou, `urlPainel` também vai vazio para a sonda, que mede o calendário na ficha. `app/docs/RELATO.md:20314,20414`, `app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:641–644,756–762,281–289`, `app/colaboradores/views.py:1031–1053`, `app/templates/colaboradores/partials/painel_colaborador.html:26`, `app/folha/retrato_folha.py:1022–1039`.
- **C19 pelo calendário.** Há uma dependência condicional de `app/chamados/services/tarefa_do_dia.py`, módulo associado à obra no registro local. A view pode habilitar o Resolver F1a, e o calendário chama `tarefa_do_dia` quando há dia ofertado, destrancado e com pergunta elegível. A fixture não cria essas perguntas explicitamente. A passagem por essa chamada na rodada fica [nao verificado]. `app/docs/RELATO.md:20414,20587`, `app/colaboradores/views.py:2044–2045`, `app/colaboradores/services/calendario.py:140–163,593–612,925–931`, `app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:517–543`.

A cópia é uma exportação por `git archive`, e a leitura de `merge-base main HEAD` retornou que o diretório não é um repositório. A lista exata de arquivos tocados pelo hash e a atribuição causal ao diff ficam [nao verificado]. As referências históricas acima identificam partes de rodadas da obra. `bin/codex_pergunta.sh:853,860–869`, `app/docs/RELATO.md:20314,20414,20587`.

### 2. Cura na origem

Cura de produto para esta falha [nao verificado]. O primeiro ponto de investigação é `app/core/tests/smoke_feriado_chromium.js`. Na cópia, o tratamento da promessa de `Fetch` e a marcação de encerramento dependem de `urlRecarga`, argumento que o cenário de feriado não passa. O relato local já registra um mutante que detecta a marcação de encerramento restrita à recarga. Se a reprodução confirmar essa corrida, a origem da correção é o ciclo de encerramento do driver em ambos os modos, preservando o rc obrigatório e a asserção do mutante, sem novo `try/except`. O vínculo dessa corrida com a `inteira_c14` fica [nao verificado]. `app/core/tests/smoke_feriado_chromium.js:58–65,128–134`, `app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:565–575,764–767`, `app/docs/RELATO.md:1030`.

### 3. Censo

- **Mesmo calendário e popover:** no próprio módulo, o smoke positivo da página e do drawer nas duas cascas e o de histórico HTMX de feriado e de inverter/retratar. Em outro módulo, `test_smoke_retratar_1366.py` usa o mesmo `calendario_ponto` e `popover-acao.js`, abre o `details` programaticamente e mede a geometria do painel de retratar. `app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:588–595`, `app/core/tests/test_smoke_retratar_1366.py:45–58,90–92,144–151,167–182`.
- **Mesmo driver de clique:** `test_smoke_clique_ausencia_efeito.py` usa `CHROMIUM_JS` no fluxo de salvar e recarregar a lista de ausências, com a variante `urlRecarga`. `app/core/tests/test_smoke_clique_ausencia_efeito.py:115–137,148–168`.
- **Leitores próximos:** `test_selo_popover_acao.py` mede o mesmo componente com o partial de Resolver dia. `test_retrato_no_drawer.py` lê o painel com competência, confere o bloco “O que fazer” e verifica pelo HTML que ele fica fora das abas. `app/core/tests/test_selo_popover_acao.py:124–149,173–185`, `app/colaboradores/tests/test_retrato_no_drawer.py:153–166,204–221,293–309`.

## 05/12 14:39 · sessao f8ef6e250a10 · RAZAO-DA-SOBRA · construtor · origem=Code

RESUMO: verde | proximo: Code mede na sombra e certifica o RED-CERTO, depois Opus verifica | onde: ponto/services/fechamento.py:2126  
leis lidas: L-113, L-124, L-126, DINHEIRO 1–3, O48 passo 6 e LEI-AKITA. [r.md](/home/ronald/wt-codex-razao-da-sobra-124016/app/r.md:2)

- Batida e célula voltaram a recalcular a competência do fato, inclusive exportada sem guarda e trancada. O escritor mensal preserva o gravado de 09/2026 sob a `GUARDA_COMPETENCIA`. [fechamento.py](/home/ronald/wt-codex-razao-da-sobra-124016/app/ponto/services/fechamento.py:2126)
- O POST do wizard volta a invalidar o carimbo das competências tocadas e deixa de agendar a lavra mensal em série. A sonda chama a porta real em modo de leitura, com rollback, e imprime N, ms total e ms por colaborador. O tempo na sombra e o custo da escrita estão [nao verificado]. [cadastro_tipo.py](/home/ronald/wt-codex-razao-da-sobra-124016/app/escala/services/cadastro_tipo.py:347) [medir_custo_frota_razao.py](/home/ronald/wt-codex-razao-da-sobra-124016/app/scripts/medir_custo_frota_razao.py:42)
- Na base `b58c73cdd`, as duas asserções de `turnos_abertos` dão `0 != 1` porque o salto impede a gravação mensal após a batida. O terceiro RED mantém os carimbos frescos. Os mutantes restauram os saltos, apagam a guarda de setembro, retiram a invalidação ou restauram a lavra pós-commit. Cada um derrubou a asserção correspondente. [test_razao_sobra_c15n_sem_banco.py](/home/ronald/wt-codex-razao-da-sobra-124016/app/ponto/tests/test_razao_sobra_c15n_sem_banco.py:190) [r.md](/home/ronald/wt-codex-razao-da-sobra-124016/app/r.md:9)

O recorte local passou **123 testes**. Dois casos preexistentes do cadastro futuro deram o mesmo erro de importação de Django na base e na c27. A suíte integral e a certificação estão [nao verificado]. [r.md](/home/ronald/wt-codex-razao-da-sobra-124016/app/r.md:17) [nao verificado]

Mensagem da fatia em [msg_c27.txt](/home/ronald/wt-codex-razao-da-sobra-124016/app/msg_c27.txt:1).

## 05/12 14:36 · sessao ba343bef7f4f · DIA-DA-BATIDA-JUIZ-UNICO · construtor · origem=Code

RESUMO: verde 0 | proximo: Code rodar a suite e conferir o RED e os mutantes antes do opus | onde: app/ponto/tests/test_flip_auto_relogio.py:56  
leis lidas: L-001 (app/docs/LEIS.md:59), L-002 (app/docs/LEIS.md:60), L-084 (app/docs/LEIS.md:116), L-087 (app/docs/LEIS.md:119), L-126 (app/docs/LEIS.md:147), LEI-AKITA 5 (CLAUDE.md:22) e RED-CERTO (.claude/skills/codex-e-agentes/SKILL.md:22).

**Cura.** Reproduzi o `ImportError` na base. O dublê do teste não expunha `_atas_do_ato`. A correção usa o módulo real com `patch.object(..., wraps=...)` em `intervalo_cadastrado` e carrega `_PapeisDaAta` junto das funções do pareador. A entrega altera apenas o teste e acrescenta a mensagem de commit. (base `app/ponto/tests/test_flip_auto_relogio.py:42`, `app/ponto/turnos.py:1578`, `app/ponto/tests/test_flip_auto_relogio.py:35`, `app/ponto/tests/test_flip_auto_relogio.py:51`, [msg_f31.txt](/home/ronald/wt-codex-dia-da-batida-juiz-unico-132508/app/msg_f31.txt:1))

**RED e mutantes.** A linha 55 exige o mapa E/S da ata e a linha 56 exige zero chamadas ao cadastro. Troquei `com_intervalo=False` por `True` em memória. O mapa continuou correto e o teste falhou na linha 56 com uma chamada, `call(None)`. Num segundo mutante, troquei `for p in _acesos` por `for p in ()` na construção de `_reiv`. O mapa veio vazio e o teste falhou na linha 55. (`app/ponto/turnos.py:1634`, `app/ponto/turnos.py:1646`, `app/ponto/tests/test_flip_auto_relogio.py:55`, `app/ponto/tests/test_flip_auto_relogio.py:56`)

**Censo.** A única substituição de módulo encontrada após a correção está em `test_resolver_f1a`. Ela carrega o fonte completo e instala seu namespace, que inclui `_atas_do_ato`. `test_premarcacao_sem_marcos` aplica um espião apenas a `periodos_do_dia`. (`app/ponto/tests/test_resolver_f1a.py:173`, `app/ponto/tests/test_resolver_f1a.py:405`, `app/ponto/tests/test_resolver_f1a.py:407`, `app/ponto/tests/test_resolver_passa_na_frente.py:110`, `app/ponto/juiz_batida.py:162`, `app/ponto/tests/test_premarcacao_sem_marcos.py:149`)

**Validação local.** Passaram 32 testes nos três módulos exercitados. Suite inteira e certificação pelo Code e pelo opus [nao verificado]. (`app/ponto/tests/test_flip_auto_relogio.py:17`, `app/ponto/tests/test_resolver_f1a.py:383`, `app/ponto/tests/test_resolver_passa_na_frente.py:116`, `app/docs/LEIS.md:147`)

## 05/12 14:34 · sessao 5d2dfd0d227b · CRON-NAO-CABE-SOMBRA-87-MIN · construtor · origem=Code

RESUMO: verde 0 | proximo: Code confere o RED e roda a suite para o opus verificador | onde: app/ponto/services/cartorio.py:13  
leis lidas: LEI-AKITA 1/2/5/9/10, L-123, L-126, RED-CERTO e ADR 0001. [app/r.md:2](/home/ronald/wt-codex-cron-nao-cabe-sombra-87-min-135343/app/r.md:2)

Corrigi o `@invariante` na docstring para apontar ao cron do cartório sem horário literal. Regenerei o MAPA inteiro. O texto da antiga linha 28 saiu idêntico na **linha 29**, deslocado por uma inscrição preexistente da porta da célula. Mantive a saída integral do gerador, com 9 páginas atualizadas e 3 adicionais. [cartorio.py:13](/home/ronald/wt-codex-cron-nao-cabe-sombra-87-min-135343/app/ponto/services/cartorio.py:13) · [celula-precedencia.md:29](/home/ronald/wt-codex-cron-nao-cabe-sombra-87-min-135343/app/docs/MAPA/celula-precedencia.md:29) · [app/r.md:6](/home/ronald/wt-codex-cron-nao-cabe-sombra-87-min-135343/app/r.md:6)

`test_crons_na_documentacao` passou os **3 testes**, rc 0. O RED da origem e o mutante que recoloca `sem esperar o cron das 06:28` na docstring e regenera o MAPA falharam pela ausência de `](../CRONS.md)`, com 1 falha e rc 1 em cada rodada. A cura restaurada passou novamente. [test_crons_na_documentacao.py:77](/home/ronald/wt-codex-cron-nao-cabe-sombra-87-min-135343/app/core/tests/test_crons_na_documentacao.py:77) · [app/r.md:7](/home/ronald/wt-codex-cron-nao-cabe-sombra-87-min-135343/app/r.md:7)

Mensagem preparada em [app/msg_c7p.txt](/home/ronald/wt-codex-cron-nao-cabe-sombra-87-min-135343/app/msg_c7p.txt:1). Suíte inteira e certificação da volta c7p [nao verificado]. [nao verificado]

## 05/12 14:33 · sessao 9defe2640ec5 · DIA-DA-BATIDA-JUIZ-UNICO · leitura · origem=Code

RESUMO: vermelho 1 | proximo: ajustar o ambiente do teste e validar o caso isolado | onde: app/ponto/tests/test_flip_auto_relogio.py:42  
leis lidas: L-001 (app/docs/LEIS.md:59), L-002 (app/docs/LEIS.md:60), L-084 (app/docs/LEIS.md:116), L-087 (app/docs/LEIS.md:119), LEI-AKITA 5 (CLAUDE.md:22).

**1. O símbolo existe.** `ponto.juiz_batida` é o módulo `app/ponto/juiz_batida.py`. Nele, `_atas_do_ato` é uma `ContextVar` com padrão `None`, e `periodos_do_dia` está definido com esse nome. Commit de introdução e eventual renomeação ou remoção na f30 [nao verificado]. (`app/ponto/juiz_batida.py:162`, `app/ponto/juiz_batida.py:190`)

**2. O próprio teste causa o erro.** Ele troca `sys.modules['ponto.juiz_batida']` dentro de `with patch.dict` e chama o pareador ainda dentro desse bloco. O dublê é um `ModuleType` sem localização, preenchido só com `periodos_do_dia`. O import encontra esse objeto e falha ao buscar `_atas_do_ato`, o que explica `(unknown location)`. Pela leitura, o caso falha também isolado ao chegar nessa chamada. Execução isolada [nao verificado]. (`app/ponto/tests/test_flip_auto_relogio.py:39`, `app/ponto/tests/test_flip_auto_relogio.py:42`, `app/ponto/tests/test_flip_auto_relogio.py:48`, `app/chamados/tests/test_e3_tarefa_admin_sem_banco.py:49`, `app/ponto/turnos.py:1578`)

As duas substituições localizadas têm restauração. A do teste que falha termina ao sair do `with`. A outra, em `test_resolver_f1a`, usa `enterContext(patch.dict(...))` e copia o namespace do juiz carregado do fonte, incluindo `_atas_do_ato`. Injeção sem restauração [nao verificado]. (`app/ponto/tests/test_flip_auto_relogio.py:39`, `app/ponto/tests/test_resolver_f1a.py:173`, `app/ponto/tests/test_resolver_f1a.py:405`, `app/ponto/tests/test_resolver_passa_na_frente.py:110`, `app/ponto/juiz_batida.py:162`)

**3. Cura na origem.** No teste, usar o módulo real de `juiz_batida` e aplicar `patch.object` apenas a `intervalo_cadastrado`, com `wraps`, para preservar a asserção de que o cadastro ficou sem consulta. O recorte de `turnos.py` também precisa carregar a classe real `_PapeisDaAta`. O extrator carrega só a função, e o ambiente atual omite a classe que o pareador instancia depois do import. Corrigir apenas o dublê do juiz expõe esse segundo `NameError` pela leitura. Validação da cura [nao verificado]. (`app/ponto/tests/test_flip_auto_relogio.py:33`, `app/ponto/tests/test_flip_auto_relogio.py:51`, `app/chamados/tests/e4_apoio.py:14`, `app/ponto/turnos.py:1553`, `app/ponto/turnos.py:1732`)

**Censo de imports na cópia**

- `_atas_do_ato` tem um único import estático, junto com `periodos_do_dia`, em `app/ponto/turnos.py:1578`. O próprio juiz lê a variável em `app/ponto/juiz_batida.py:318`.
- Outros imports diretos de `periodos_do_dia` no código da aplicação — `app/chamados/juizes.py:1074`, `app/escala/services/cadastro_realidade.py:285`, `app/folha/export.py:1273`, `app/ponto/motor_calculo_v2.py:625`.
- Imports diretos de `periodos_do_dia` nos testes: [nao verificado]
  - `app/folha/tests/test_furo_so_intervalo_nao_retem.py:39`
  - `app/ponto/tests/test_e3_completa_o_marco_manda.py:83` e `:197`
  - `app/ponto/tests/test_geradora_da_ata_pela_juiza.py:7`
  - `app/ponto/tests/test_juiz_batida.py:78`, `:110`, `:121`, `:142`, `:152`, `:167`, `:181` e `:195`
  - `app/ponto/tests/test_o119_intra_de_todas_as_pausas.py:102` e `:125`
  - `app/ponto/tests/test_o62_pausa_sem_marco_no_dia.py:60`, `:125` e `:163`
  - `app/ponto/tests/test_o68b_papel_da_ata_no_motor.py:368`, `:378`, `:388`, `:399` e `:407`
  - `app/ponto/tests/test_premarcacao_sem_marcos.py:136`
- Outros acessos de teste a `periodos_do_dia` — `test_flip_auto_relogio` extrai a função do fonte em `app/ponto/tests/test_flip_auto_relogio.py:34`, e `test_resolver_f1a` chama a função pelo módulo carregado em `app/ponto/tests/test_resolver_f1a.py:409`.

## 05/12 14:29 · sessao fadf67766287 · E4B-SCA-25-COBRANCA-INDEVIDA · construtor · origem=Code

RESUMO: bloqueia 2 | proximo: Code rodar os dois módulos e os mutantes na pista | onde: app/ponto/tests/test_dst_l2_jz1_c3_lote_portao.py:20 e app/ponto/tests/test_o_outbox_celula.py:10  
leis lidas: LEI-AKITA (`CLAUDE.md:11–64`), L-061 e L-126 (`app/docs/LEIS.md:95,147`), O-OUTBOX e E4B (`app/docs/CORTES.md:501,522`), LASTRO-PARTE-2 e RED-CERTO (`app/docs/PROMPTS.md:1859,3224–3225,3258,3265`), D5 (`app/ponto/services/cartorio.py:49–57`).

- **D5.** A mesma batida de entrada encerra o chamado. O teste captura os PKs anteriores e exige zero ocorrências D5 e exatamente uma nota nova `BUG 114`, com `07:00` e o dia da jornada. As asserções passaram em memória. Suprimir a chamada de `anexar_nota_de_lastro` fez a contagem falhar com `0 != 1`. Emitir D5 com a lista de rejeições vazia fez a asserção de zero falhar com `1 != 0`. (`app/ponto/tests/test_dst_l2_jz1_c3_lote_portao.py:311–324`, `app/ponto/services/cartorio.py:1026–1034`)
- **RED 7.** O fixture usa uma célula sem batidas, carimba a impressão e lavra `justificado` pela porta admin, com `E 07:00` acesa por dispensa e sem `S 07:00`. O ramo sem adesão mantém a impressão estável quando o chamado nasce. A drenagem e todas as asserções originais ficaram idênticas byte a byte e seguem cobrindo `abrir` e `criar`, nascimento vivo, emissão `1/0` e fecho no consumo. A asserção de emissão passou em memória na linha 443. Suprimir `emitir_evento_celula` no receiver fez essa linha falhar com `0 != 1`. (`app/ponto/tests/test_o_outbox_celula.py:410–452`, `app/ponto/services/cartorio.py:1250–1259,1304–1313`, `app/chamados/signals.py:205–230`)

Os dois módulos foram chamados separadamente por `unittest` e pararam nos imports de `django.contrib` e `django.test`. O resultado integrado das asserções e dos mutantes fica **[nao verificado]**. O módulo auxiliar `test_e4b_c5_sem_banco` passou com 41 testes. (`app/ponto/tests/test_dst_l2_jz1_c3_lote_portao.py:20`, `app/ponto/tests/test_o_outbox_celula.py:10`, `app/ponto/tests/test_e4b_c5_sem_banco.py:1,996,1107`)

O diff contém os dois testes e a mensagem da volta. [msg_c20.txt](/home/ronald/wt-codex-e4b-sca-25-cobranca-indevida-123246/app/msg_c20.txt:1) [nao verificado]

## 05/12 14:22 · sessao 674b81c9d6ef · GRADE-FONTE-EM-DADOS · construtor · origem=Code

A c21 está na cópia. Entreguei o [relato da volta](/home/ronald/wt-codex-grade-fonte-em-dados-131136/app/r.md:1) e a [mensagem com LEI-AKITA](/home/ronald/wt-codex-grade-fonte-em-dados-131136/app/msg_c21.txt:1).

1. **ESPINHA-E.** Na c20, forçar `campos sem prova: id 7` só na raspagem retornava 0, e o reuso derivava a ESPINHA-E antes de conferir a emissão. A c21 lê a medição privada gravada, retém a divergência com código 1 e confere o manifesto antes de derivar no mesmo deploy. Os testes reprovaram os mutantes que removem a comparação, recalculam na projeção pública ou antecipam a derivação no reuso. [Conferência](/home/ronald/wt-codex-grade-fonte-em-dados-131136/bin/gerar_inventario.py:517) · [RED da raspagem](/home/ronald/wt-codex-grade-fonte-em-dados-131136/bin/tests/test_grade_publicada.py:922) · [RED do reuso](/home/ronald/wt-codex-grade-fonte-em-dados-131136/bin/tests/test_grade_fonte_em_dados.py:876) [nao verificado]
2. **Placar.** A c20 já incluía `medicao` no SHA. O novo teste troca só `100.0` por `7.0` no JSON, preservando a identidade e o SHA entregue. O mutante que exclui `medicao` do SHA publicou `7.0` com `100.0` no privado e falhou na asserção do código de saída. [SHA da tomada](/home/ronald/wt-codex-grade-fonte-em-dados-131136/bin/placar_grade.py:350) · [RED da medição](/home/ronald/wt-codex-grade-fonte-em-dados-131136/bin/tests/test_grade_publicada.py:429) [nao verificado]
3. **Asserções restauradas.** O teste exige o separador após os cinco argumentos, `assertRaises(SystemExit)` e código 0 no caso nominal. Remover o separador, retirar `sys.exit` ou retornar 1 fez falhar a asserção correspondente. [Separador](/home/ronald/wt-codex-grade-fonte-em-dados-131136/bin/tests/test_grade_publicada.py:801) · [Saída do publicador](/home/ronald/wt-codex-grade-fonte-em-dados-131136/bin/tests/test_grade_publicada.py:843) [nao verificado]

Os **107 testes** dos dois módulos e o selo do Placar passaram com Git simulado nas provas Python. Suíte inteira, certificação pelo Code, verificação opus e efeito em produção [nao verificado]. [Execução local](/home/ronald/wt-codex-grade-fonte-em-dados-131136/app/r.md:19) [nao verificado]

## 05/12 14:21 · sessao de3176f93d72 · E4B-SCA-25-COBRANCA-INDEVIDA · verificador · origem=Code

RESUMO: vermelho | bloqueia 5 | proximo: corrigir o selo D5 e o cenário do RED 7, depois repetir a inteira | onde: app/ponto/tests/test_dst_l2_jz1_c3_lote_portao.py:317 e app/ponto/tests/test_o_outbox_celula.py:432  
leis lidas: LEI-AKITA 1, 2, 5, 7 e 9 (`CLAUDE.md:11–32`), L-061 (`app/docs/LEIS.md:95`), O-OUTBOX (`app/docs/CORTES.md:501`), E4B-DESENHO-0412-2120 (`app/docs/CORTES.md:522`), LASTRO-PARTE-2 (`app/docs/PROMPTS.md:1859`) e D5 (`app/ponto/services/cartorio.py:49–57`).

| falha | classe (a/b/c) | evidência | conserto |
|---|---|---|---|
| Smoke `test_salvar_atestado_como_falta_retira_linha_do_filtro_abona` | **(c) Chromium/CDP** | O traceback chega à asserção do instrumento com `pronto=False`, etapa “aguardando o GET após o clique” e `Invalid InterceptionId.`. Antes de lançar o navegador, o cliente Django já confirmou o POST 204, o toast de sucesso e a gravação de `falta` aprovada. No navegador, a sonda simula o POST e o template chama `location.reload()`. O helper intercepta requisições via CDP e propaga o erro de `Fetch.fulfillRequest` ou `Fetch.failRequest` para `motivo`. A falha observada é no transporte da recarga. O pedido exato que perdeu o ID e o resultado após a recarga estão **[nao verificado]**. `app/core/tests/test_smoke_clique_ausencia_efeito.py:68–81,138–168,184–192`, `app/templates/ponto/ausencias.html:261–272`, `app/core/tests/smoke_feriado_chromium.js:34–64,78–97,108–110`. | Reexecutar o módulo isolado na mesma árvore com as asserções intactas. O reparo do instrumento é servir as respostas e os estáticos por HTTP local efêmero, eliminando as interceptações `Fetch` da recarga. `app/core/tests/smoke_feriado_chromium.js:78–110`, `app/docs/RELATO.md:20260`. |
| D5 `test_D5_controle_fech_sem_justificativa_fecho_cru` | **(a) 1 falha, expectativa do teste ficou ampla demais** | O fixture bate às 07:00 e acende o marco cobrado. O chamado encerra e `_sistema(ch)` conta **todas** as notas de sistema, daí o `2 != 1`. O delta adiciona `anexar_nota_de_lastro` após o fecho bem-sucedido nos hunks `@@ -1019,21 +1014,20` e `@@ -1584,9 +1607,12` de `cartorio.py`. Essa nota é `lastro_encontrado`. A ocorrência D5 continua condicionada ao retorno do escritor de rejeições. A E4B sela a nota de lastro nos fechos síncronos com e sem fio. `app/ponto/tests/test_dst_l2_jz1_c3_lote_portao.py:41–48,311–317`, `app/ponto/tests/test_dst_l2_jz1_rejeita_justificativa.py:225–242`, `app/ponto/services/cartorio.py:1025–1034,1610–1619`, `app/ponto/services/lastro.py:382–386`, `app/ponto/tests/test_e4b_c5_sem_banco.py:996–1006`. | Em `:311–317`, manter a asserção de encerramento e capturar as notas de sistema anteriores por PK. Após a batida, exigir **exatamente uma** nota nova, com texto `BUG 114` identificando a batida das `07:00` e o dia do fixture, e **zero** ocorrências D5. O vizinho segue exigindo uma ocorrência D5 quando há rejeição. `app/ponto/tests/test_dst_l2_jz1_c3_lote_portao.py:41–48,275–283,311–317`, `app/ponto/services/lastro.py:361–386`. |
| RED 7 `test_red_7_nascimento_com_marco_aceso_entrega_ate_com_impressao_estavel`, `abrir` e `criar` × `aceso=True` e `False` | **(a) 4 falhas, cenário do teste perdeu a impressão estável** | Os quatro subtestes já leem `resolvido` em `:432`, antes do consumo em `:439`. O contexto só contém `marcos_faltantes`. A leitura antiga do hunk `@@ -140,19 +140,14` de `cartorio.py` buscava `data_turno` no contexto. A leitura nova usa `dia_do_fato(..., fortes=True)` e inclui o chamado pela FK. O `post_save` síncrono já existia, e agora a impressão inclui o PK e o estado do recém-nascido, levando ao julgamento. Com `True`, a entrada `E 07:00` acesa alcança `_porm`. Com `False`, o fixture pede `S 07:00`, mas a saída do turno é `S 19:00`. Isso aciona o fecho por **marco inexistente** em `_velhos`. O novo INSERT do receiver só enfileira o evento. `app/ponto/tests/test_o_outbox_celula.py:31–33,323–336,410–447`, `app/chamados/catalogo/modulos.py:105,219–225`, `app/chamados/juizes.py:89–103`, `app/chamados/signals.py:205–230`, `app/ponto/services/cartorio.py:147–152,495–499,1451–1468,1517–1520,1607–1641`, `app/ponto/services/lastro.py:98–115,170–181`. | Trocar **só o fixture em `:414`**. Criar a célula com `_cel(c)` sem batidas, rodar `julgar_celula` para carimbar a impressão e lavrar pela porta `via='admin', veredito='justificado'` com uma ata de teste que tenha `E 07:00` acesa por dispensa e nenhum `S 07:00`. Manter a drenagem inicial e **todas** as asserções de `:415–447`. O ramo sem adesão calcula a impressão com lista vazia de chamados, permitindo testar o pulo real do cartório, o nascimento vivo, a emissão exata `1/0` e o fecho só no consumo. Os selos síncronos da FK continuam cobrindo a regra nova. `app/ponto/services/cartorio.py:1250–1259,1304–1313,1369–1370`, `app/ponto/portas/celula.py:1117–1126,1175–1183`, `app/chamados/reconciliador.py:1602–1606`, `app/ponto/tests/test_e4b_c5_sem_banco.py:987–1006`. |

**Classe (b):** nenhuma demonstrada. Os dois caminhos funcionais que falharam passam por linhas alteradas pelo delta. A ocorrência desses mesmos vermelhos numa execução isolada da CATRACA ou da main está **[nao verificado]**. `app/ponto/services/cartorio.py:147–152,1025–1034,1610–1619`.

A análise foi estática, em somente leitura. O resultado dos consertos propostos e da reexecução do smoke está **[nao verificado]**.

## 05/12 14:19 · sessao 9cc08e281cc0 · PAR-PELO-TURNO · verificador · origem=Code

RESUMO: verde 22 | proximo: aceitar a matriz RED da c2r3 | onde: app/ponto/tests/test_par_pelo_turno_matriz.py:657  
leis lidas: V6 e Lei 1 da órfã (`app/docs/PROMPTS.md:2852,3025`), L-025, L-073, L-084, L-085, L-087, L-088, L-092, L-095, L-097 e L-115 (`app/docs/LEIS.md:76,100,113,115–117,119–120,125,153`), Madrugada 4b/4c e arbitragem C9/C12 (`app/docs/RELATO.md:17002–17003,19745`), B13/B14, O68b e O95 (`app/ponto/turnos.py:85–103,1029–1036,1106–1128`).

| Classe | Estado | Motivo certo? | Evidência | Conserto |
|---|---|---|---|---|
| 01 | FALHA | Sim | V6 G1. Nos três casos de extensão noturna, o juiz devolve E aberta e S órfã. A asserção exige um par fechado com as duas PKs no dia da E. `test_par_pelo_turno_matriz.py:89–99` · `AssertionError` em `suite_c2r3.log:29,54,79`. | — |
| 02 | FALHA | Sim | V6 G3. O juiz separa as duas pontas nos três excessos curtos. A asserção exige preservar o par legítimo. `test_par_pelo_turno_matriz.py:110–121` · `AssertionError` em `suite_c2r3.log:104,129,154`. | — |
| 03 | PASSA | Legítimo | A ata marca as PKs 102 e 103 como `Xi`. O juiz mantém um só turno, identifica o miolo como pausa e desconta seus 60 min, deixando 660 min realizados. `test_par_pelo_turno_matriz.py:123–132`. | — |
| 04 | FALHA | Sim | V6 G2/G3. A PK 102, julgada S às 07:56 pela ata, fica órfã em vez de fechar a noite. A asserção exige que a E das 09:06 continue em seu próprio turno, com ou sem S diurna. `test_par_pelo_turno_matriz.py:138–147` · `AssertionError` em `suite_c2r3.log:179,204`. | — |
| 05 | FALHA | Sim | L-087 G3. O juiz junta as quatro PKs em `101→104`. A S e a nova E declaradas na ata exigem dois pares, `101→102` e `103→104`. `test_par_pelo_turno_matriz.py:153–159` · `AssertionError` em `suite_c2r3.log:233`. | — |
| 06 | PASSA | Legítimo | A marca das 19h que a ata julga E abre a jornada noturna própria. O teste confere as PKs e o realizado com o diurno fechado e com o diurno ainda aberto. `test_par_pelo_turno_matriz.py:168–181`. | — | [nao verificado]
| 07 | PASSA | Legítimo | Para pausa inferida, Base junta a 180 min e separa a 181, Plantão junta a 480 e separa a 481, e Partido separa até com vão zero. Duas marcas `Xi` mantêm a pausa declarada nos casos exercitados. O teste confere pontas, miolo e realizado. `test_par_pelo_turno_matriz.py:183–215`. | — | [nao verificado]
| 08 | PASSA | Legítimo para a regra exercitada | O vão de 6 h preserva dois pares, com 540 e 840 min nos respectivos dias. Um mutante que só omitisse o alerta de interjornada passaria por este teste, que verifica pareamento e minutos. `test_par_pelo_turno_matriz.py:217–227` · `app/docs/PROMPTS.md:2852`. | — |
| 09 | FALHA | Sim | V6/O68b. Na volta a `26 h + 1 s`, o juiz absorve a nova E no turno aberto e deixa a S final órfã. A regra exige dois pares fechados. `test_par_pelo_turno_matriz.py:229–248` · `AssertionError` em `suite_c2r3.log:258`. | — |
| 10 | FALHA | Sim | V6. O juiz separa `12 h + 1 s` e `26 h` exatas, que deveriam fechar. Também fecha `27 h`, que deveria separar. A asserção distingue o teto diário, que sinaliza C9, do limite absoluto inclusivo de 26 h. `test_par_pelo_turno_matriz.py:250–266` · `AssertionError` em `suite_c2r3.log:284,309,334`. | — |
| 11 | FALHA | Sim | V6/O68b. Com DNA, a candidata posicional PK 104 fica como E de outro turno aberto, quando deveria fechar o primeiro acima do teto diário. Sem DNA, o juiz fecha a 27 h com limite do chamador de 30 h, violando o máximo de 26 h. `test_par_pelo_turno_matriz.py:268–302` · `AssertionError` em `suite_c2r3.log:359,387`. | — |
| 12 | FALHA | Sim | V6/O95. Com fato posterior, a PK 102 fica interna e o turno segue aberto, embora a S seja elegível para fechar. Sem DNA, a rota inversa fecha indevidamente a 27 h com limite do chamador de 30 h. `test_par_pelo_turno_matriz.py:304–337` · `AssertionError` em `suite_c2r3.log:412,436`. | — |
| 13 | PASSA | Legítimo | B13/B14. E sozinha preserva o furo, S sozinha conserva a condição de órfã, e pares de 0 e 60 s ficam sem fecho. Os casos O68b e O95 verificam que essas rotas também rejeitam o fecho degenerado. `test_par_pelo_turno_matriz.py:339–362`. | — |
| 14 | FALHA | Sim | Lei 1. Sem par na véspera, a S órfã PK 103 fica no dia civil 21/10. A asserção exige a mesma PK, ainda órfã, em 20/10. `test_par_pelo_turno_matriz.py:364–374` · `AssertionError` em `suite_c2r3.log:460`. | — |
| 15 | FALHA | Sim | L-085. A consulta por PK atribui a S a 23/10 em vez de 21/10. Avulso, competência e lote deixam o turno de 21/10 aberto, sem a quarta PK. A jornada de 25 h 40 min deveria fechar toda no dia da E. `test_par_pelo_turno_matriz.py:497–525` · `AssertionError` em `suite_c2r3.log:534,565,589,614`. | — |
| 16 | PASSA | Legítimo | Madrugada 4b. A E de contexto fica aberta na véspera, o par `02:00→10:00` conserva as duas PKs em 21/10 e as 8 h aparecem tanto no fechamento quanto em `DiaPago`. `test_par_pelo_turno_matriz.py:531–558`. | — |
| 17 | FALHA | Sim | Madrugada 4c. O fechamento devolve `(0.0, 0, 0)` onde a referência sem contexto é `(0, 0, 1)`. As horas e o saldo seguem zerados, mas a batida de contexto apaga o sinal de sem movimento. O fechamento lê `batidas` da janela ampliada para decidir esse sinal. `test_par_pelo_turno_matriz.py:568–596` · `app/ponto/services/fechamento.py:778–787,1264–1270` · `AssertionError` em `suite_c2r3.log:642,674,706`. | — |
| 18 | FALHA | Sim, nas duas asserções | No fato bruto, `:619` recebe E 12 aberta e S 13 órfã onde deveria receber o par fechado. Na lista, `:657` recebe um `C9` extra quando o `C12/l084_do_dia` está publicado para o mesmo colaborador em 09/11. `test_par_pelo_turno_matriz.py:619,639–658` · `AssertionError` em `suite_c2r3.log:735,757`. | — | [nao verificado]
| 19 | FALHA | Sim | V6/L-097. O juiz devolve a E das 07h aberta em vez do par fechado com a S da 01h. A Gestão devolve `[]` tanto onde deveria publicar `('sem_decisao', 300)` quanto onde deveria publicar `('nao', 300)` com a recusa vigente. `test_par_pelo_turno_matriz.py:674–709` · `AssertionError` em `suite_c2r3.log:780,807,839`. | — |
| 20 | FALHA | Sim | L-087. O juiz absorve a S das 09:05 e a E das 09:15 num único turno. A ata exige fechar o primeiro bloco e abrir o segundo, que só fecha quando tem sua própria S. `test_par_pelo_turno_matriz.py:401–410` · `AssertionError` em `suite_c2r3.log:484,509`. | — |
| 21 | FALHA | Sim | L-073. Às `06:59:59`, com relógio fixado no mesmo fuso, a API publica `[False]` para o estado aberto. API, tela e PDF já incluem a PK 21 da S que só bate às `07:00:00`. A asserção do juiz para o mesmo instante passa. `test_par_pelo_turno_matriz.py:720–749` · `AssertionError` em `suite_c2r3.log:871,903,937,971`. | — |
| 22 | PASSA | Legítimo | L-025/L-092. A retratada segue visível no bruto, a S pendente fecha o par apurável, e a Pauta DP registra pago 7 → devido 8 com o hash do gravado preservado. `test_par_pelo_turno_matriz.py:774–806`. | — |

Na **classe 18**, o subteste “fábrica real” passa. Em 11/11, a primeira S às 16h fica exatamente a 3 h do marco das 19h. Isso permite que o primeiro par chegue ao julgamento pelas pontas do dia, `03:59:59` e `22:01`, ambas a mais de 3 h dos respectivos marcos. A asserção conta uma ocorrência de `l084_do_dia`. A falha na linha 657 é outro cenário, em 09/11. O teste grava o C12 desse dia, a lista publica o C12 esperado e a única diferença do `assertCountEqual` é o `C9` que sobrou. A lista da cópia acrescenta as duas lavras ao mesmo conjunto de assinaturas. `app/ponto/tests/test_par_pelo_turno_matriz.py:603–630,631–658` · `app/ponto/motor_calculo_v2.py:1746–1758,1769–1812,2199–2202` · `app/escala/services/cadastro_realidade.py:1006–1009,1027–1030` · `suite_c2r3.log:735,757`.

O recorte tem **15 classes com falhas pelo motivo certo e 7 que passam legitimamente**, somando 36 falhas de asserção em 22 testes. Frente aos **21/22** da triagem anterior relatada no brief, só a **18** muda de classificação RED-CERTO. Continua em **FALHA**, agora pela regra de pareamento e pela arbitragem. O diff anexo altera somente essa classe. A comparação nominal com o `r_tri.md` anterior é [nao verificado]. `suite_c2r3.log:983,985` · `q_c2r3.md:1,3` · `wt_c2r3.diff:5`. [nao verificado]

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

_10687 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
