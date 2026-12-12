# CODEX-ESTADO

> Ultima resposta processada: **12/12/2026 13:22** · publicado em **12/12/2026 13:27** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 12/12 13:22 · sessao 4634f6e22fd8 · LIMPEZA-3-DISCO-1212-1318 · verificador · origem=Code

RESUMO: bloqueia 2 | proximo: registrar dry-run por item e preservar volumes Docker | onde: bin/retencao_disco.py:35

O item 1 das 13:18 resolve a autorização de descarte permanente de `wt-*` que faltava às 09:35. Restam dois bloqueios para o `apply` do texto integral: a lei vigente veda apagar volumes Docker, e o anexo não demonstra elegibilidade, ausência de uso e rescaldo recuperável por candidata. O censo pode seguir. (`limpeza_3_disco_1212_1318.txt:1`, `r.md:1`, `CLAUDE.md:184–202`, `bin/retencao_disco.py:32–42,207–237,554–587`)

## 1. O que já roda e o que o ESTADO conta

- **A retenção** remove archives elegíveis de `codex_ws`, comprime logs de suíte elegíveis com mais de 14 dias e, se houver tempo na passada, poda build cache Docker com `until=168h`. A lista de worktrees registradas protege archives. `wt-*`, worktrees e branches estão fora das ações de remoção atuais. O `relato.sh` já chama a retenção com `--aplicar --carimbo --quieto`. (`bin/retencao_disco.py:67–71,196–237,391–413,535–547,569–587,628–642`, `bin/relato.sh:41–50`)
- **Só medidos:** saídas `tasks/*.output` do Code com mais de 24 h, sessões Codex `.jsonl` com mais de sete dias, bytes de `.esteira` e quantidade de volumes `dangling`. O modo seco do cache Docker registra `seco-prune` com zero itens e zero bytes. A lista com tamanho por item pedida no aval ainda falta para Docker. (`bin/retencao_disco.py:330–355,494–503,539–541,569–587`)
- **O ESTADO de disco** lê a fotografia gravada pelo RELATO. Ela agrupa ocupação de diretórios pelo prefixo `wt-`, compara os dispositivos de `/` e do Postgres e publica os totais da última passada, sem caminhos. O Docker entra com tamanho agregado por categoria. Os órfãos entram só em quantidade. **O ESTADO de raias** conta `SEM AGENTE` quando há commit à frente de `main` e falta declaração. Sujas com zero commits à frente e sem declaração aparecem à parte. A idade publicada é `>6 h` desde o último commit em `main..HEAD`. Esses leitores não produzem o censo de 737 pastas, 722 worktrees, 552 branches ou o recorte de 72 h. (`bin/disco_estado.py:107–144,236–264,284–335`, `bin/gerar_estado.py:216–230,321–322`, `bin/raias_estado.py:39,73–135,157–160`)
- **A sonda das 13:15 declara** 737 `wt-*`, 722 worktrees, 552 branches, `codex_ws` 32 G, `~/.codex` 20 G, `/tmp/claude-1001` 16 G, logs 8,6 G, 44 volumes soltos com 2,3 G, 3,1 G de cache recuperável e disco a 74% no mesmo dispositivo do Postgres. São valores do anexo. O total elegível, o ganho líquido, a confirmação do dispositivo e uma leitura estritamente acima de 74% ficam `[nao verificado]`. O vigia arredonda o `df` para cima e usa 75% para AVISO e 85% para `PAREI: ! DISCO`. (`limpeza_3_disco_1212_1318.txt:1`, `bin/disco_estado.py:44–45,63–68,82–102,258–264`)

## 2. Lei vigente e efeito do aval

| Ponto | O que vale |
|---|---|
| **Worktree comum e branch** | O item 1 dá o corte para as candidatas que ele descreve. Os rescaldos anteriores registram censos e um lote de 64 descartes com refs e tars. A rotina manda copiar para `/tmp` antes de remover, e o corte nominal mantém `wt-vigia-tmux-132928` intocada. O novo aval convive com essas guardas. Ref de `HEAD` e patch precisam ser conferidos contra a ponta da branch e todo o material local, incluindo arquivos novos ou ignorados que o patch não represente. (`limpeza_3_disco_1212_1318.txt:1`, `.claude/skills/paradas-e-avais/SKILL.md:47–51`, `app/docs/BACKLOG.md:3317–3319`, `app/docs/CORTES.md:648`, `bin/codex_pergunta.sh:314–329`, `bin/suite.sh:607–633`) |
| **Recusa e lease** | Na recusa de inventário, o Code segue a `.recusa`: `flock -n <wt> git -C <vivo> worktree remove --force <wt>`, sem copiar nem commitar material da worktree. É a trava do diretório que o titular passa ao executor. Em `rc 3 LEASE_PERDIDA`, preserva a worktree e deixa o conteúdo sem uso. O corte do item 1 não substitui nenhum desses ritos. (`.claude/skills/codex-e-agentes/SKILL.md:41–55`, `bin/codex_admissao.py:265–268,289–296`, `bin/codex_pergunta.sh:1122–1138`) |
| **`codex_ws`** | O item 2 confirma a regra existente. Cair uma worktree retira um veto, se já não houver outra com o mesmo `HEAD` ou dentro do archive. Ainda valem as 48 h de uso do hash, das obras associadas e do `mtime`, a cobertura da trilha, o hash conhecido e as guardas de PID e processo. Para o archive normal, o `apply` confere os blobs, renomeia para `.rm.<sha>`, relê a trilha e checa `/proc`. O resto `.rm.<sha>` tem ramo próprio e exige que o conteúdo restante pertença ao mesmo commit. O seco atual só lista candidatos. Para as cópias atingidas por este aval, o veto de ORDEM VIVA precisa ser conferido à parte da janela de uso. (`bin/retencao_disco.py:140–237,240–325,554–563`) |
| **Guarda global e Docker** | O `PROIBIDO` protege reversão, DIFF, HOMOLOGA, prova, dump, sombra, media, symlinks, caminhos fora da raiz do produtor, banco e `app/media`. A exceção do archive se limita ao material reproduzível pelo Git. A regra diz **“Volume docker nunca”**. O item 4 pede uma exceção, mas o texto substitui o aval das 09:35 e identifica como corte o descarte do item 1. Pela lei de escopo, volumes ficam em inventário. O build cache já tem ação própria. O `apply` compartilha `logs/disco/disco.lock` com a gravação da fotografia, sob `flock -n -E 75`. (`CLAUDE.md:31,195–217`, `bin/retencao_disco.py:6–42,569–587,613–642`, `bin/disco_estado.py:461–474`) |
| **Sessões e temporários** | O item 3 pede ação condicionada à conferência dos leitores. `gerar_codex_estado.respostas()` e `codex_limite_estado.ler_semanal()`, `leituras_semanais()` e `tokens_por_papel()` selecionam `.jsonl`. Gzip simples e remoção tiram o arquivo desses leitores. Há também um selo que lê scripts dos scratchpads. O produtor atual declara faltar prova de fim de sessão ou agente do Code. `vercota` é citado no BACKLOG. A implementação de `vercota` e `veraval` fica `[nao verificado]`. O registro anterior `VIGIA-LISTA-ESPACO` usa outro recorte, `>24 h` sem dono vivo, e menciona hardlinks. Nesta fatia valem `/tmp/claude-1001`, `>7 dias` e a regra de archive do item 2. (`bin/retencao_disco.py:19–23,330–355`, `bin/gerar_codex_estado.py:77–104,132–159`, `bin/codex_limite_estado.py:99–124,131–213`, `bin/selo_espera_por_processo.sh:50–65`, `app/docs/BACKLOG.md:2428,2517`) |

## 3. Juízes e lacunas

| Condição | Juiz disponível e limite |
|---|---|
| **Obra pousada ou fechada** | `hook_stop_fila1._item_fechado()` julga a linha de OBRAS. `rc_sem_colher.pousos()` lê `POUSO`/`RE-POUSO` e reversões no Git. `encerradas()` combina esse fato com `_fim_no_proximo()` e considera trabalho posterior. Todos precisam de vínculo com a obra. A declaração da raia, `_obra_do_caminho()` e `_tree_da_obra()` dão vínculos parciais. Falta atribuição confiável para toda cópia. (`bin/hook_stop_fila1.py:60–67,157–176`, `bin/rc_sem_colher.py:413–457`, `bin/raias_estado.py:89–130`, `bin/disjuntor.py:1500–1542,3203–3226`) |
| **Agente e 72 h** | `raias_estado._declaradas()` e `ler()` respondem pela declaração. `disjuntor.agentes_sem_entrega()` reconhece agentes de fundo sem notificação de fim no transcript de uma sessão. Falta um veredito por cópia sobre agente real e ausência contínua de agente, job e commit por mais de 72 h. A idade de `main..HEAD` cobre só o recorte do ESTADO. (`bin/raia_agente.sh:2–15,40–59,70–77`, `bin/raias_estado.py:89–135`, `bin/disjuntor.py:494–510`) |
| **Job de pista** | `rc_sem_colher.jobs_vivos()` identifica processo local ligado a `logs/<OBRA>`. `suite.sh::_rp_estima` lê fila e execução no host, e `_rp_executa` publica host, job e SHA. O SHA pode ser a foto da cópia suja ou um `HEAD` compartilhado. Falta prova de ausência de job nas pistas por cópia. (`bin/rc_sem_colher.py:109–114,465–484`, `bin/suite.sh:496–513,607–637,659–679`) |
| **Codex vivo** | Para construtor, vale o `flock` do kernel no diretório. `_lease_viva()` consulta a vaga por obra, mas também devolve `False` quando a meta-trava está ocupada. Para archive, `ler_chamadas()`, `pid_vivo()`, `argv_e_cwd_vivos()` e `alguem_dentro()` cobrem a trilha e os processos locais legíveis. Falta prova equivalente para toda sessão antiga. (`bin/codex_admissao.py:265–268,289–296`, `bin/rc_sem_colher.py:735–763`, `bin/retencao_disco.py:103–135,152–181,293–318`, `bin/codex_limite_estado.py:92–96`) |
| **ORDEM VIVA** | `_linha_da_ordem_viva()` e `_item_da_ordem_viva()` julgam o topo pelo marcador. `rc_sem_colher.raias()` lê os IDs das raias e `defeito_raias()` confere o bloco. Aplicar o veto a uma cópia ou sessão ainda exige provar o vínculo com o ID. (`.claude/skills/fila-e-dossie/SKILL.md:25–29`, `app/docs/BACKLOG.md:8–9`, `bin/hook_stop_fila1.py:242–285`, `bin/rc_sem_colher.py:679–688,828–872`) |

## 4. Perguntas que só Ronald pode responder

**Zero perguntas em aberto pelo critério pedido.** O corte do item 1 responde pelo descarte permanente das candidatas. Para volumes, a regra escrita já dá a resposta aplicável: preservar. Só haveria decisão exclusiva do Ronald para **mudar** essa regra e autorizar a subclasse de volumes soltos. Falta de prova por item vai para o censo. (`limpeza_3_disco_1212_1318.txt:1`, `bin/retencao_disco.py:32–37`, `CLAUDE.md:184–217`)

A L-117 rege o corte literal. L-105/L-107 e `RAIA-VERDE-POUSA` regem o pouso. L-119 protege a retomada das interrompidas. L-126 e a skill do Codex regem a construção em cópia e a lease. A rotina pré-aprovada rege a cópia antes da remoção. `VIGIA-CONGELA` protege uma worktree nominal, e o BACKLOG registra a retenção e os lotes de rescaldo. Nenhuma dessas regras abre exceção de volume. A prioridade é respondida pelo topo do BACKLOG, e o encaixe por dependência é decisão técnica. (`app/docs/LEIS.md:131,133,138,140,147`, `.claude/skills/codex-e-agentes/SKILL.md:41–55`, `.claude/skills/paradas-e-avais/SKILL.md:40–51`, `app/docs/CORTES.md:389,648`, `app/docs/BACKLOG.md:8–9,1996,2300,3317–3319`)

## 5. ENTRADA-DE-OBRA

- **Já faz?** Em parte. A origem já mede disco, remove archives elegíveis e poda cache de build. O delta é julgar e resguardar worktrees e branches, conferir leitores para a ação sobre sessões e temporários e registrar a prova por item antes do primeiro `apply` da fatia. (`bin/retencao_disco.py:520–587`, `bin/relato.sh:41–50`)
- **Quanto afeta?** A unidade desta fatia de infraestrutura é itens elegíveis, bytes líquidos recuperados e `df` antes/depois. Os totais da sonda são ocupação declarada. Elegibilidade e efeito líquido ficam `[nao verificado]`. (`CLAUDE.md:224–229`, `bin/retencao_disco.py:506–517,554–587`)
- **Cabe na origem?** Sim, como complemento do VIGIA-DISCO em `bin/retencao_disco.py`, com o ESTADO lendo a fotografia e o RELATO publicando o primeiro efeito real. A fila escrita prioriza PAR+INTERVALO e FOLHA-ONLINE até o pouso e destina a primeira vaga liberada à CADEIA-DO-CONTRATO-20. O censo pode começar já. O pouso do instrumento é próprio. (`CLAUDE.md:11–15`, `app/docs/BACKLOG.md:1996,2300`, `app/docs/LEIS.md:131`, `bin/gerar_estado.py:321–322`, `.claude/skills/raias-e-pouso/SKILL.md:67–72`)

## Aval corrigido

> **LIMPEZA-3-DISCO-1212-1318.** Substitui integralmente o aval das 09:35. Complemento do VIGIA-DISCO em `bin/retencao_disco.py`, por produtor. A sonda das 13:15 informa 74%. A passagem acima de 74% fica `[nao verificado]`. Começar o censo e o seco já, respeitar a prioridade da ORDEM VIVA e pousar o instrumento em separado. (`limpeza_3_disco_1212_1318.txt:1`, `app/docs/BACKLOG.md:8–9,1996,2300`, `app/docs/LEIS.md:131`, `bin/disco_estado.py:44–45,63–68`)
>
> **1.** Corte para retirar `wt-*`, worktrees e suas branches vinculadas quando a obra estiver comprovadamente pousada ou fechada, ou quando estiverem comprovadas mais de 72 h sem agente, job e commit. Antes da remoção, copiar para `/tmp`, guardar o `HEAD` em `refs/rescaldo/<data>/<wt>` e o patch em `logs/rescaldo/`, e provar que a ponta da branch e todo o material local são recuperáveis. Respeitar o `flock` da worktree, a `.recusa`, `LEASE_PERDIDA` e a guarda nominal de `wt-vigia-tmux-132928`. Preservar cópia com uso vivo, vínculo com ORDEM VIVA ou prova inconclusiva. (`limpeza_3_disco_1212_1318.txt:1`, `.claude/skills/paradas-e-avais/SKILL.md:47–51`, `.claude/skills/codex-e-agentes/SKILL.md:41–55`, `app/docs/CORTES.md:648`, `bin/codex_pergunta.sh:314–329,1122–1138`)
>
> **2.** Reavaliar pela regra de 48 h os archives de `codex_ws` que perderem a proteção de uma worktree removida. Aplicar todas as guardas do produtor e conferir o veto de ORDEM VIVA. (`bin/retencao_disco.py:152–237,263–325`, `bin/hook_stop_fila1.py:242–285`)
>
> **3.** Em `~/.codex/sessions` e `/tmp/claude-1001`, considerar compressão ou remoção só acima de sete dias, depois de conferir `gerar_codex_estado`, `codex_limite_estado`, `vercota`, `veraval` e os leitores do item. Preservar o que estiver em uso, protegido, vinculado à ORDEM VIVA ou sem prova suficiente de que a ação preserva as leituras. (`limpeza_3_disco_1212_1318.txt:1`, `bin/retencao_disco.py:19–37,330–355`, `bin/gerar_codex_estado.py:77–104`, `bin/codex_limite_estado.py:99–124,131–213`, `bin/selo_espera_por_processo.sh:50–65`)
>
> **4.** Listar build cache e volumes soltos com tamanho por item. Aplicar a poda do build cache no recorte vigente de 168 h. Volumes ficam só em inventário, inclusive os de produção, `sombra_db` e `juliani_db_test`. Respeitar o `PROIBIDO` da retenção. (`bin/retencao_disco.py:32–42,67–71,494–503,569–587`, `bin/sombra_db.sh:45–46`, `bin/db_teste.sh:21–24`)
>
> **Pronto.** Registrar a lista e o tamanho por item do dry-run no RELATO antes do primeiro `apply` da fatia, inclusive pelo chamador automático. Aplicar sob as travas cabíveis e publicar o primeiro efeito real com hora e `df` antes/depois. A fila segue. PAREI só em lei ou `!`. (`bin/relato.sh:41–50`, `bin/retencao_disco.py:520–587,613–642`, `.claude/skills/raias-e-pouso/SKILL.md:67–72`, `CLAUDE.md:184–194,222–223`)

## 12/12 13:21 · sessao e2ca375202f4 · FOLHA-ONLINE-DEFASAGEM-DO-GRAVADO · construtor · origem=Code

RESUMO: bloqueia 1 | proximo: Code roda RED-CERTO no ORM e a suíte, depois opus verifica | onde: app/ponto/tests/test_folha_online_defasagem.py:191

A c86 restaura `publicacao=frota is not None or em_unidade`. A lavra comum grava `False` e continua emitindo o evento no mesmo `atomic` da célula. A consulta de publicações da mesma foto exige `True`. Uma lavra comum esgotada continua no filtro de mortos pelo estado da baixa e pelo teto de tentativas. Registros já gravados com `True` continuam sendo lidos como publicações. A presença desses registros em produção é **[nao verificado]**. [app/ponto/portas/celula.py:1321](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-131012/app/ponto/portas/celula.py:1321) · [app/chamados/reconciliador.py:88](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-131012/app/chamados/reconciliador.py:88) · [app/chamados/reconciliador.py:1596](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-131012/app/chamados/reconciliador.py:1596)

### Testes do item 1 [nao verificado]

| Teste | O que afirmava na c84 | O que afirma na c86 | [nao verificado]
|---|---|---|
| `test_celula_rejulgada_depois_do_recompute_fecha_o_chamado_de_furo` | O evento da lavra após o recompute trazia `True`. | Traz `False`, identifica a foto gravada e a passagem do consumidor fecha o chamado. [app/chamados/tests/test_c20_juiz3_outbox.py:286](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-131012/app/chamados/tests/test_c20_juiz3_outbox.py:286) |
| `test_d1_regenerar_futura_apaga_ata_e_carimbo_com_trilha` | O evento da limpeza do julgamento futuro trazia `True`. | Traz `False`, com a mesma verificação da limpeza, da trilha e da identidade da foto. [app/ponto/tests/test_cadastro_futuro_c5.py:150](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-131012/app/ponto/tests/test_cadastro_futuro_c5.py:150) |
| `test_batida_agrupa_a_lavra_dos_dias_que_seu_mensal_cobre` | As duas emissões sobre células relidas pediam `True`. | Ambas pedem `False`. O mensal continua sendo escrito para as duas competências. [app/ponto/tests/test_razao_sobra_c15n_sem_banco.py:277](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-131012/app/ponto/tests/test_razao_sobra_c15n_sem_banco.py:277) |
| `test_lavra_isolada_agenda_pelo_id_sem_ler_a_fk` | A emissão isolada pedia `True`. | Pede `False` sobre a célula relida e agenda o mensal pelo ID, sem ler a FK. [app/ponto/tests/test_razao_sobra_c15n_sem_banco.py:298](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-131012/app/ponto/tests/test_razao_sobra_c15n_sem_banco.py:298) |
| `test_RED_publicacao_esgotada_mantem_a_mesma_foto_pendente_com_diagnostico` | A origem comum esgotada mantinha o chamado aberto e debitava o próximo evento com `origem=<pk> esgotada`. | Migrou para `test_RED_lavra_comum_esgotada_aparece_no_alarme_sem_reter_a_mesma_foto`. O novo evento da mesma foto baixa sem débito, o chamado resolve, o erro original permanece, `filtro_evento_morto()` encontra a origem e `reconciliar_chamados --alarme` sai com código 2. [app/ponto/tests/test_folha_online_defasagem.py:191](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-131012/app/ponto/tests/test_folha_online_defasagem.py:191) |

A retenção de frota segue coberta pelo caso em que A fica pendente com diagnóstico causal enquanto B entrega sem débito. O caso em memória de publicação esgotada também passou. [app/ponto/tests/test_folha_online_defasagem_c27_fila.py:571](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-131012/app/ponto/tests/test_folha_online_defasagem_c27_fila.py:571) · [app/ponto/tests/test_folha_online_defasagem_c27_fila.py:199](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-131012/app/ponto/tests/test_folha_online_defasagem_c27_fila.py:199) [nao verificado]

### Caminhos dos casos do anexo

O `x_falhas_c84.txt` lista **16 métodos distintos além da catraca**, com duas ordens no mesmo teste de folga. A correspondência exata com o recorte de 14 é **[nao verificado]**, então o mapa cobre os 16. O caminho comum é `_publicacoes_da_foto` excluir a lavra comum com `False`. Fora da unidade, `_origens_admitidas` aceita o conjunto vazio. Os resultados no ORM e as asserções exatas que falharam em F1/F2 são **[nao verificado]**. [app/chamados/reconciliador.py:72](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-131012/app/chamados/reconciliador.py:72) [nao verificado]

| Caso do anexo | Caminho esperado |
|---|---|
| C6 da folga sem adesão | O julgamento mantém o estoque. A chamada explícita de `reconciliar_chamados_colab` passa pelo E2, que carimba a pergunta `celula_absolveu` e preserva o chamado-pai do caso. [app/ponto/tests/test_x1_folga_sem_adesao.py:378](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-131012/app/ponto/tests/test_x1_folga_sem_adesao.py:378) |
| F1 em `CoreJanelaDesligadaTest`, `CoreJanelaLigadaTest`, `UiJanelaDesligadaTest` e `UiJanelaLigadaTest` | Os quatro POSTs no dia de trabalho chegam à porta da batida. O `post_save` já lê o julgamento fresco no reconciliador e a publicação comum deixa de barrar E2 e o fecho por CSF quando esses ramos são alcançados. A bateria confere as respostas, o admin e a apuração com a janela de cada classe. [app/ponto/tests/test_bateria_bo0611_05_ferias_desligado.py:715](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-131012/app/ponto/tests/test_bateria_bo0611_05_ferias_desligado.py:715) · [app/ponto/signals.py:233](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-131012/app/ponto/signals.py:233) · [app/chamados/reconciliador.py:2243](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-131012/app/chamados/reconciliador.py:2243) |
| F2 nas mesmas quatro classes | O mesmo fluxo síncrono recebe a foto do dia de folga. A admissão deixa E2 e CSF aplicarem suas guardas; a bateria compara as saídas de folga com a janela de cada classe. [app/ponto/tests/test_bateria_bo0611_05_ferias_desligado.py:725](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-131012/app/ponto/tests/test_bateria_bo0611_05_ferias_desligado.py:725) · [app/ponto/tests/test_bateria_bo0611_05_ferias_desligado.py:782](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-131012/app/ponto/tests/test_bateria_bo0611_05_ferias_desligado.py:782) · [app/chamados/reconciliador.py:2199](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-131012/app/chamados/reconciliador.py:2199) |
| `a_celula_que_ABSOLVE_assina_com_o_PROPRIO_nome` | O orquestrador chama E2 antes da via de órfãs. E2 materializa a pergunta com assinatura `celula_absolveu`. [app/chamados/tests/test_o261_lavra_le_a_lampada.py:172](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-131012/app/chamados/tests/test_o261_lavra_le_a_lampada.py:172) · [app/chamados/reconciliador.py:2199](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-131012/app/chamados/reconciliador.py:2199) |
| `a_IRMA_com_o_turno_VENCIDO_retrata_como_sempre` | O retratador de chamados lê o turno vencido, admite a foto comum e conta uma retratação. [app/chamados/tests/test_o261_e2_absolvicao_exige_fato_encerrado.py:87](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-131012/app/chamados/tests/test_o261_e2_absolvicao_exige_fato_encerrado.py:87) · [app/chamados/reconciliador.py:1292](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-131012/app/chamados/reconciliador.py:1292) |
| `celula_TRABALHOU_do_admin_retrata_o_chamado` | O retratador admite a lavra administrativa `trabalhou` e resolve o chamado com base na célula, com a premissa do núcleo ainda viva na fixture. [app/chamados/tests/test_selo_celula_absolve_o_chamado.py:72](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-131012/app/chamados/tests/test_selo_celula_absolve_o_chamado.py:72) |
| `com_o_turno_VENCIDO_o_carimbo_segue_como_sempre` | A chamada direta do E2 aceita a foto do fato encerrado e grava um `celula_absolveu`. [app/chamados/tests/test_o261_e2_absolvicao_exige_fato_encerrado.py:70](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-131012/app/chamados/tests/test_o261_e2_absolvicao_exige_fato_encerrado.py:70) · [app/chamados/reconciliador.py:845](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-131012/app/chamados/reconciliador.py:845) |
| Folga com pergunta do novo, nas ordens `(1, 2)` e `(2, 1)` | Cartório grava e chama E2 antes dos fechos adiados. O carimbo e o fechamento da disputa habilitam o gate do C8. O novo sobrevive e o dedup fecha o velho nas duas ordens. [app/ponto/tests/test_fechar3_troca_escala_gate.py:233](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-131012/app/ponto/tests/test_fechar3_troca_escala_gate.py:233) · [app/ponto/services/cartorio.py:1054](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-131012/app/ponto/services/cartorio.py:1054) · [app/ponto/services/cartorio.py:2068](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-131012/app/ponto/services/cartorio.py:2068) |
| `o_chamado_diz_por_que_caiu` | A retratação admitida grava a nota `CELULA SOBERANA` com `trabalhou` e a data. [app/chamados/tests/test_selo_celula_absolve_o_chamado.py:83](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-131012/app/chamados/tests/test_selo_celula_absolve_o_chamado.py:83) · [app/chamados/reconciliador.py:1301](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-131012/app/chamados/reconciliador.py:1301) |
| Resposta T2 já validada | A batida aprovada em T3 dá passagem ao E2 síncrono, que carimba antes da validação. A passagem da ausência conserva a resposta, a via e o autor. [app/chamados/tests/test_e4c_f5_a1c_passagem_da_ausencia.py:272](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-131012/app/chamados/tests/test_e4c_f5_a1c_passagem_da_ausencia.py:272) |

A catraca é da c85. Conferida em memória, acusa `?eventos_pendentes` na c84 e retorna zero na c86, onde `eventos_pendentes(travar=True)` ancora a trava em `EventoCelula`. [app/chamados/tests/test_e1_v7_catracas.py:387](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-131012/app/chamados/tests/test_e1_v7_catracas.py:387) · [app/chamados/reconciliador.py:1586](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-131012/app/chamados/reconciliador.py:1586)

### RED e mutantes

**72 testes passaram sem banco.** Três asserções restauradas falharam na base e com M1 porque receberam `True` em vez de `False`. Em memória, M1 também reteve o novo evento, M2 retirou a origem do contador e M3 manteve a contagem impressa com saída 0. Os três blocos passaram em `git apply --check` na raiz. A execução Django/ORM dos REDs e da suíte é **[nao verificado]**. [app/ponto/tests/test_cadastro_futuro_c5.py:162](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-131012/app/ponto/tests/test_cadastro_futuro_c5.py:162) · [app/ponto/tests/test_razao_sobra_c15n_sem_banco.py:295](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-131012/app/ponto/tests/test_razao_sobra_c15n_sem_banco.py:295) · [app/ponto/tests/test_folha_online_defasagem.py:209](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-131012/app/ponto/tests/test_folha_online_defasagem.py:209) [nao verificado]

**M1** restaura o veto da lavra comum. O RED deve falhar na baixa do novo evento, com `origem=<pk> esgotada`. [app/ponto/tests/test_folha_online_defasagem.py:210](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-131012/app/ponto/tests/test_folha_online_defasagem.py:210)

```diff
--- a/app/ponto/portas/celula.py
+++ b/app/ponto/portas/celula.py
@@ -1338,7 +1338,7 @@
             em_unidade = frota is None and unidade_da_lavra(cel.colaborador_id, using) is not None
             # Um save parcial pode deixar na instância campos de uma foto anterior.
             gravada = type(cel).objects.using(using).get(pk=cel.pk)
-            origem = emitir_evento_celula(gravada, publicacao=frota is not None or em_unidade)
+            origem = emitir_evento_celula(gravada, publicacao=True)
         if entrega_mensal:
             if frota is not None:
                 frota.dias.add(cel.data)
```

**M2** restringe os mortos a publicações `True`. O RED deve encontrar `[]` quando espera o PK da origem comum. [app/ponto/tests/test_folha_online_defasagem.py:218](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-131012/app/ponto/tests/test_folha_online_defasagem.py:218)

```diff
--- a/app/chamados/reconciliador.py
+++ b/app/chamados/reconciliador.py
@@ -1596,7 +1596,8 @@
 def filtro_evento_morto():
     """Evento sem baixa que esgotou as tentativas do outbox."""
     from django.db.models import Q
-    return Q(processado_em__isnull=True, tentativas__gte=MAX_TENTATIVAS_EVENTO)
+    return Q(processado_em__isnull=True, tentativas__gte=MAX_TENTATIVAS_EVENTO,
+             pedido_recalculo__politica_lavra__publicacao=True)
 
 
 def eventos_mortos():
```

**M3** retira os mortos da soma do alarme. O RED deve falhar porque o comando deixa de lançar `SystemExit(2)` quando a origem esgotada é o único resíduo. [app/ponto/tests/test_folha_online_defasagem.py:222](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-131012/app/ponto/tests/test_folha_online_defasagem.py:222)

```diff
--- a/app/chamados/management/commands/reconciliar_chamados.py
+++ b/app/chamados/management/commands/reconciliar_chamados.py
@@ -139,7 +139,7 @@
                           f'{orfas}')
         self.stdout.write(f'juiz da premissa falhou: {erros} chamado(s) (esperado 0)')
 
-        soma = len(mortos) + perg + rej + abs_sem_ev + ev_mortos + erros + len(provas_pendentes)
+        soma = len(mortos) + perg + rej + abs_sem_ev + erros + len(provas_pendentes)
         if soma and opts['alarme']:
             self.stderr.write(
                 f'ALARME reconciliar_chamados: {soma} residuo(s) que nenhum evento alcancou (premissa morta '
```

Labels para o Code, a partir de `app/`. O primeiro é o RED dos três mutantes; os demais cobrem as expectativas da lavra comum e a retenção da frota.

```bash
PYTHONDONTWRITEBYTECODE=1 python manage.py test \
  ponto.tests.test_folha_online_defasagem.FolhaOnlineDefasagemTest.test_RED_lavra_comum_esgotada_aparece_no_alarme_sem_reter_a_mesma_foto \
  chamados.tests.test_c20_juiz3_outbox.ConsumidorJulgaAPremissa.test_celula_rejulgada_depois_do_recompute_fecha_o_chamado_de_furo \
  ponto.tests.test_cadastro_futuro_c5.C5Test.test_d1_regenerar_futura_apaga_ata_e_carimbo_com_trilha \
  ponto.tests.test_razao_sobra_c15n_sem_banco.EventoDoMensalTest.test_batida_agrupa_a_lavra_dos_dias_que_seu_mensal_cobre \
  ponto.tests.test_razao_sobra_c15n_sem_banco.EventoDoMensalTest.test_lavra_isolada_agenda_pelo_id_sem_ler_a_fk \
  ponto.tests.test_folha_online_defasagem_c27_fila.TestConsumidorC27.test_RED_origem_esgotada_da_mesma_foto_impede_baixa_sem_efeito \
  ponto.tests.test_folha_online_defasagem_c27_fila.RetryPorLavraORMTest.test_RED_origem_esgotada_de_a_deixa_b_entregar_sem_debito
```

## 12/12 13:21 · sessao 958de0be0ae8 · - · - · origem=Ronald (tmux)

- A retenção remove archives elegíveis de `codex_ws`, comprime logs de suíte elegíveis e poda build cache acima de sete dias no `apply`, se houver tempo. Worktrees, branches e volumes ficam fora dos produtores de remoção. O `dry-run` atual lista candidatos de arquivo com bytes ocupados, mas só registra `seco-prune` para Docker. A contagem de volumes usa `dangling=true` e registra zero no campo de bytes. (`bin/retencao_disco.py:494–503`, `bin/retencao_disco.py:535–587`)
- O ESTADO lê a fotografia do disco. Ela agrupa `wt-*` pelo nome da pasta e agrega os tamanhos por categoria. O censo de raias calcula `SEM AGENTE` pela ausência de declaração entre raias com commits à frente de `main` e conta separadamente idade superior a 6 h do commit mais recente desse intervalo. Os totais de 737 cópias, 722 worktrees e 552 branches são dados declarados no anexo, com confirmação independente `[nao verificado]`. A leitura declarada é 74%, enquanto a justificativa diz que passou de 74%. O arredondamento é para cima e o vigia mantém 75% para AVISO e 85% para `PAREI`. (`bin/disco_estado.py:44–45`, `bin/disco_estado.py:63–68`, `bin/disco_estado.py:92–124`, `bin/disco_estado.py:160–187`, `bin/raias_estado.py:39`, `bin/raias_estado.py:73–135`, `bin/gerar_estado.py:216–230`, `bin/gerar_estado.py:321–322`)
- Em `~/.codex/sessions`, `gerar_codex_estado.respostas()` lê somente `.jsonl`. `montar()` conserva histórico entre as 20 respostas exibidas e rotula as de mais de 24 h. `codex_limite_estado.ler_semanal()` lê os 40 JSONL mais recentes sem piso de idade e os leitores de orçamento e tokens também filtram `.jsonl`. Comprimir ou apagar a fonte pode sumir com dados desses leitores. O vínculo de sessão Codex com obra só existe para chamadas do wrapper com `fim` e `thread_id`. `vercota` aparece em `app/docs/BACKLOG.md:2517`. Implementação e dependências de `vercota` e `veraval` `[nao verificado]`. (`bin/gerar_codex_estado.py:43–45`, `bin/gerar_codex_estado.py:77–104`, `bin/gerar_codex_estado.py:132–159`, `bin/codex_limite_estado.py:92–124`, `bin/codex_limite_estado.py:131–213`)
- Em `/tmp/claude-<uid>`, a retenção mede apenas saídas de tarefa com `mtime` superior a 24 h. O código registra que falta evento de término da sessão ou agente, e o selo de espera também lê arquivos `.sh` dos scratchpads. O BACKLOG tem autorização anterior para >24 h sem dono vivo, mas o recorte desta obra é >7 dias e depende de prova de encerramento e dos leitores. (`bin/retencao_disco.py:19–23`, `bin/retencao_disco.py:330–355`, `bin/retencao_disco.py:539–541`, `bin/selo_espera_por_processo.sh:50–65`, `.claude/settings.json:2–73`, `app/docs/BACKLOG.md:2428`)
- A regra anterior prescreve literalmente `Volume docker nunca`. O rito trata aval de chat sobre escopo como hipótese, salvo `corte Ronald` ou `!`. A indicação de corte no pedido cobre o item 1, e a substituição nominal cobre 09:35. Portanto volumes seguem só medidos. Uma pergunta de lei não cabe aqui porque o escrito já responde. Sombra e teste ainda têm volumes persistentes identificados no código, inclusive se os containers estiverem ausentes. (`CLAUDE.md:184–202`, `bin/retencao_disco.py:32–37`, `bin/retencao_disco.py:494–503`, `app/docs/PROMPTS.md:3051`, `bin/sombra_db.sh:40–46`, `bin/sombra_db.sh:86–94`, `bin/db_teste.sh:21–24`)
- A saída da worktree só permite recandidatar o archive. O plano avalia os sinais da trilha de 48 h, e a igualdade ao Git se prova na ação. A atividade de obra calculada pela trilha e o veto de ORDEM VIVA do novo aval são verificações distintas. O `apply` automático usa `--quieto`, descarta a saída e já guarda `df` antes/depois para `/` na trilha. A lista detalhada e a publicação do primeiro efeito desta alteração ainda exigem o rito pedido. (`bin/retencao_disco.py:152–237`, `bin/retencao_disco.py:301–325`, `bin/retencao_disco.py:506–527`, `bin/retencao_disco.py:584–587`, `bin/relato.sh:41–50`, `.claude/skills/raias-e-pouso/SKILL.md:67–72`)

## 12/12 13:20 · sessao a065a49f4b42 · - · - · origem=Ronald (tmux)

Os juízes atuais respondem por partes. A elegibilidade de cada `wt-*` para descarte automático continua `[nao verificado]`.

- **Obra pousada ou fechada.** `hook_stop_fila1._item_fechado()` julga a linha canônica do bloco OBRAS. `rc_sem_colher.pousos()` lê eventos de pouso e reversão no HEAD. `encerradas()` combina esses eventos com `_fim_no_proximo()` para datar o encerramento. Trabalho posterior a um pouso parcial continua contando. (`bin/hook_stop_fila1.py:60–66,157–176`, `bin/rc_sem_colher.py:101–108,413–457,701–726`)
- **Agente e idade.** `raias_estado._declaradas()` e `ler()` checam declaração por nome de raia, que `raia_agente.sh` abre e baixa. O medidor omite worktrees limpas sem declaração nem commits à frente e mede a idade de `main..HEAD`. Ele não prova ausência de processo ou 72 h sem commit para o universo inteiro. (`bin/raia_agente.sh:2–15,40–59,70–77`, `bin/raias_estado.py:39–48,51–135`)
- **Job de pista.** `rc_sem_colher.jobs_vivos()` vê processos locais que citam a pasta da obra na árvore viva. `suite.sh::_rp_estima` lê a fila remota por host e `_rp_executa` publica host, job e SHA. O SHA pode ser a foto de uma cópia suja ou o mesmo HEAD usado por várias cópias. O conjunto não prova ausência de job por worktree. (`bin/rc_sem_colher.py:65–68,109–114,465–484`, `bin/suite.sh:496–513,551–553,607–637,659–679`)
- **Codex vivo.** O `flock` do inode da worktree é a autoridade do construtor. `_lease_viva()` testa a vaga por obra e também devolve `False` quando a meta-trava está ocupada. `codex_vagas_estado.ler()` publica trilha, sem responder por ocupação. Para o archive de leitura, `ler_chamadas()` cruza `ini`/`fim` e PID, e `argv_e_cwd_vivos()`/`alguem_dentro()` consultam processos legíveis. (`bin/codex_admissao.py:179–208,265–268,289–296`, `bin/rc_sem_colher.py:735–763`, `bin/codex_vagas_estado.py:22–59`, `bin/retencao_disco.py:111–135,152–181,293–318`)
- **ORDEM VIVA e vínculo.** `_linha_da_ordem_viva()` e `_item_da_ordem_viva()` respondem pelo topo. Há vínculos positivos parciais entre obra e cópia na declaração de raia, no JSON de vaga, em `_obra_do_caminho()` para nomes inequívocos da fila 1 viva, e em `_tree_da_obra()` para uma árvore Git com identidade `OBRA:` inequívoca. Nenhuma dessas fontes resolve a atribuição de todas as cópias, em especial as de obra fechada sem declaração. (`app/docs/BACKLOG.md:8–9`, `.claude/skills/fila-e-dossie/SKILL.md:25–29`, `bin/hook_stop_fila1.py:242–285`, `bin/raias_estado.py:89–130`, `bin/codex_pergunta.sh:423,744–750`, `bin/disjuntor.py:1500–1542,3158–3169,3203–3226`)

A fila registrada prioriza PAR+INTERVALO junto de FOLHA-ONLINE até o pouso e reserva a primeira vaga liberada à CADEIA-DO-CONTRATO-20. A VIGIA-LISTA-ESPACO tem recorte anterior de `/tmp/claude-*` acima de 24 h sem dono vivo, `codex_ws` por hardlink e `du` completo. O aval das 13:18 limita sua própria intervenção a `/tmp/claude-1001` acima de sete dias e à regra atual do archive, com substituição expressa do aval das 09:35. (`app/docs/BACKLOG.md:1996,2300,2428`, `bin/retencao_disco.py:6–23,330–355`, anexo `limpeza_3_disco_1212_1318.txt:1`)

## 12/12 13:20 · sessao ffc086e7d9f1 · - · - · origem=Ronald (tmux)

- O item 1 resolve o bloqueio antigo de autorização para descarte permanente, dentro das condições do próprio item. Permanecem a rotina de cópia prévia para `/tmp`, a guarda nominal de `wt-vigia-tmux-132928`, o descarte por `.recusa` com `flock` e a ordem de conservar a worktree em `LEASE_PERDIDA`. O rescaldo deve permitir recuperar todo material local antes da remoção. Ref de `HEAD` e patch, sem conferência, não demonstram cobertura de arquivos novos e ignorados. (`CLAUDE.md:29–34,184–202`, `.claude/skills/paradas-e-avais/SKILL.md:47–51`, `.claude/skills/codex-e-agentes/SKILL.md:41–55`, `app/docs/CORTES.md:648`, `app/docs/BACKLOG.md:3317–3319`, `bin/codex_pergunta.sh:317,1122–1138`)
- O item 2 usa a regra que já existe. Remover uma worktree só elimina um veto. A janela de 48 h, cobertura da trilha, hash conhecido, obras chamadas, PID, demais worktrees, estado da cópia e reconferência continuam valendo. O produtor não consulta ORDEM VIVA. (`bin/retencao_disco.py:152–237,293–325`)
- O item 3 acrescenta ação a dois produtores que hoje apenas medem. `gerar_codex_estado.py` e `codex_limite_estado.py` filtram `.jsonl`, portanto gzip simples faz o histórico sumir feed. `vercota` aparece no BACKLOG, mas sua implementação e a de `veraval` ficam `[nao verificado]`. O BACKLOG já tem a ação aberta `VIGIA-LISTA-ESPACO` para `/tmp/claude-*` acima de 24 h sem dono vivo. O recorte de sete dias vale nesta fatia. Há precedente escrito de perda de logs ao atravessar symlink na pasta do Code. (`bin/retencao_disco.py:19–23,330–354,539–541`, `bin/gerar_codex_estado.py:80`, `bin/codex_limite_estado.py:101–104,140–145,196–203`, `app/docs/BACKLOG.md:2010,2335,2428`)
- O item 4 coincide com o produtor de build cache no recorte de 168 h. Volumes órfãos são apenas contados e a regra vigente diz “Volume docker nunca”. Como o corte identificado é o item 1, a correção é manter os volumes e listar os candidatos, preservando produção, `sombra_db` e `juliani_db_test`. A lei escrita responde ao que fazer agora, então são zero perguntas obrigatórias no aval corrigido. Só Ronald pode abrir uma exceção nova para efetivamente remover essa subclasse. A L-117 determina quem pode fazer o corte, a L-126 rege o construtor, a L-119 rege retomada de obra, L-105/L-107 e o corte RAIA-VERDE-POUSA regem pouso, e os rescaldos do BACKLOG autorizam lotes anteriores. Essas regras não abrem a exceção de volumes. (`bin/retencao_disco.py:32–37,494–503,569–587`, `CLAUDE.md:180–217`, `app/docs/LEIS.md:131,133,138,140,147`, `app/docs/CORTES.md:389`, `app/docs/BACKLOG.md:2300,3317–3319`, `.claude/skills/infra-operacional/SKILL.md:14–16`)
- `JA` comporta dossiê e dry-run. Prioridade vigente na cópia para comboio PAR + INTERVALO e FOLHA-ONLINE até o pouso, mantendo instrumento em pouso próprio. Aferição nova `>74%` e o pouso real não foram provados pelo anexo. O vigia usa `df` arredondado para cima, 75% para aviso e 85% para `! DISCO`. A passada atual já roda automaticamente com `--aplicar`, carimbo e quieto. Dry-run por item registrado antes do primeiro apply e primeiro efeito em produção no RELATO são necessários para a fatia. (`app/docs/BACKLOG.md:8–9,1996`, `app/docs/LEIS.md:131`, `bin/disco_estado.py:44–45,63–68,92–102`, `bin/relato.sh:41–50`, `bin/retencao_disco.py:554–587,628–642`, `.claude/skills/fila-e-dossie/SKILL.md:32–36`, `.claude/skills/raias-e-pouso/SKILL.md:67–72`)
- Entrada de obra. Complemento da retenção VIGIA-DISCO na origem `bin/retencao_disco.py`, com atuação nova nos produtores pertinentes. A unidade de impacto em infra é número de itens elegíveis, bytes recuperáveis e variação de `df`. O anexo dá ocupação, ainda sem censo de elegibilidade ou efeito real `[nao verificado]`. (`CLAUDE.md:11–15,224–229`, `.claude/skills/paradas-e-avais/SKILL.md:40–45`, `app/docs/BACKLOG.md:2300`, `bin/retencao_disco.py:520–587`)

## 12/12 13:19 · sessao ebd54e445eec · FANTASMAS-CRONICOS-1212-1312 · sonda · origem=Code

RESUMO: achado | proximo: apurar por chamado as guardas de fechamento nas duas obras registradas | onde: app/docs/BACKLOG.md:2345, app/docs/BACKLOG.md:1690

| pergunta | reconciliar_fantasmas | fechar_chamados_ausencia | onde |
|---|---|---|---|
| **O que o vigia encontrou?** | **91** `turno_aberto/saida_pendente`: 35 `aberto`, 56 `em_analise`. Os 91 têm dia estruturado e passaram pelo teste de premissa morta do vigia. Na sonda, 56 têm zero perguntas vivas, 26 têm uma e 9 têm duas. O vigia também contou 228 legítimos e zero `skip`. | **10** `ausencia_colab`: 8 `aberto`, 2 `em_analise`. Subcategorias do chamado: 6 `atestado`, 2 `atestado_inss`, 1 `falta`, 1 `troca_de_plantao`. As Ausências vinculadas estão **7 aprovadas** (4 declarações, 2 atestados, 1 troca) e **3 rejeitadas** (2 atestados, 1 falta). Nove chamados têm zero perguntas vivas e um tem uma. São avisos persistentes ao DP, vinculados por `ausencia_id`. | Sonda fornecida, JSON:1. `app/ponto/management/commands/reconciliar_fantasmas.py:154`, `:168`, `:230`. `app/ponto/services/ausencia.py:783`, `:851`. |
| **Desde quando? Quantos por mês civil?** | **Fato / criação, em 2026:** ago **1/1**, set **1/1**, out **7/6**, nov **47/48**, dez **35/35**. O mais antigo tem fato em **21/08** e criação em **22/08**. Há estoque antigo e entradas recentes, até **11/12**. Dos 91, 75 foram criados no dia do fato e 16 no dia seguinte. | **Fato / criação, em 2026:** out **2/1**, nov **7/8**, dez **1/1**. O mais antigo tem fato e criação em **30/10**. Há estoque de outubro e novembro e uma entrada nova em **03/12**. A data em que cada Ausência foi decidida é [nao verificado]. | Sonda fornecida, JSON:1. São contagens dos chamados ainda vivos na foto. O total de nascimentos de cada mês é [nao verificado]. |
| **O alarme ficou constante?** | A série fornecida vai de **3 a 91**, começa em **4** e termina em **91 → 89 → 91**. Há crescimento com recuos. O enunciado informa `exit 2` em três rodadas de **26/10** e em todas desde **27/10**. A cronologia no `placar.jsonl` é [nao verificado]. | A sequência fornecida é **1 → 3 → 6 → 7 → 9 → 10 → 9 → 10**. O enunciado informa `exit 2` desde **03/11**. A cronologia no `placar.jsonl` é [nao verificado]. | `x_serie_dos_vigias.txt:9` para fantasmas e `:1` para ausências. `x_aval.txt:1` registra a leitura de 91/10. Os comandos retornam 2 com candidatos em `app/ponto/management/commands/reconciliar_fantasmas.py:312` e `app/ponto/management/commands/fechar_chamados_ausencia.py:35`. |
| **Admin — lista, Central, badge e contador** | Os 91 têm módulo e estado elegíveis para a lista padrão da Central. Ela aplica os filtros de busca, urgência, colaborador, empresa e praça, e tira Arquivados e Histórico da lista padrão. **Validar** recebe resposta creditada ainda sem validação, **Cobrar** recebe pergunta creditada à espera do colaborador, **Decidir** recebe o acionável sem esses créditos. O badge principal soma **Validar + Decidir**. O contador de ativos e o secundário de registrados usam a fila `aberto/em_analise`, excluindo `silenciado_ate` no futuro. Contagem efetiva por leitor ou verbo [nao verificado]. | Os 10 passam pelos mesmos filtros de módulo e estado na Central. O aviso pode continuar na fila de chamados mesmo com o fato decidido. Em **Ausências**, o filtro **Pendente** lê `aguardando_documento/aguardando_decisao`, então as dez Ausências da sonda ficam fora desse filtro. Contagem efetiva no badge da Central [nao verificado]. | `app/chamados/views.py:722`, `:902`. `app/chamados/services/painel.py:96`, `:188`, `:212`, `:300`. `app/chamados/services/verbos.py:22`, `:46`. `app/chamados/catalogo/natureza.py:41`. `app/chamados/services/raiox.py:150`. `app/core/context_processors.py:79`, `:131`. `app/core/management/commands/lavrar_badge_navbar.py:63`. `app/ponto/views.py:2327`. |
| **Espelho e painel Turnos Abertos** | O espelho do gestor pode pôr o link do chamado num **marco faltante**, se o chamado vivo estiver ligado pela FK à célula da janela. O resumo de turnos abertos vem da folha ou do juiz do dia. Já **Turnos Abertos** lista quem tem turno aberto pelo juiz naquele instante e só então anexa o `turno_aberto` vivo mais recente por colaborador. Um fantasma pode virar esse link se houver outro turno aberto do mesmo colaborador. Quantos aparecem [nao verificado]. | O espelho do gestor usa a mesma regra de FK, janela, estado vivo e marco faltante, sem filtro de módulo nesse link. O painel **Turnos Abertos** pede `modulo_origem='turno_aberto'`, que exclui `ausencia_colab`. Quantos têm link no espelho [nao verificado]. | `app/ponto/views.py:157`, `:381`. `app/ponto/services/espelho.py:607`, `:697`, `:1342`. `app/escala/utils.py:1147`, `:1193`. `app/templates/ponto/espelho.html:247`. |
| **Colaborador — app, PWA e badge** | O chamado próprio pode aparecer no app/PWA se foi **criado na competência corrente da empresa** ou se recebe pergunta candidata por `q_vivas()`. Nos dois ramos, `silenciado_ate` tem de ser nulo. O módulo passa pelo filtro de internos. O app só exibe perguntas selecionadas pelo C6 e, no cartão, de disputa aberta. Seu badge prioriza perguntas sem resposta e depois conta chamados vivos com nota do DP não lida. O badge da navbar web usa `qs_na_fila` por colaborador. Quantos dos 91 aparecem ou contam [nao verificado]. | O módulo passa pelo mesmo filtro do app/PWA. Uma pergunta contada na sonda ainda passa pelo C6 para ser exibida. O botão **Anexar comprovante** requer Ausência aberta e sem documento, portanto fica fora para as dez Ausências decididas da sonda. Quantos aparecem ou contam nos badges [nao verificado]. | `app/chamados/services/janela_colab.py:30`, `:49`. `app/chamados/views.py:560`. `app/api/views.py:986`, `:1021`. `app/chamados/services/pergunta_no_app.py:45`, `:106`, `:121`. `app/core/context_processors.py:185`. |
| **Segura dinheiro, TXT ou entrada?** | A entrada web consulta **batidas apuráveis sem saída**, de **14 h a menos de 96 h**, e a existência de regularização pendente. O chamado de bloqueio registra o resultado desse teste. Na folha, `turnos_abertos` vem dos períodos apurados. Para o TXT, um `turno_aberto` vivo **pode participar indiretamente** do veredito da célula como cobrança indevida, se ainda protesta. O export usa os vereditos da célula e também pode reter por `sem_celula`. Trava de entrada, retenção e valor por caso [nao verificado]. | A folha lê a **Ausência aprovada** e seu efeito na competência. As três rejeitadas ficam fora da cobertura de folha. `ausencia_colab` fica fora dos módulos de batida que protestam no cartório. O efeito ou aviso de uma Ausência ao bater vem do registro da Ausência. O chamado remanescente não é um bloqueio de entrada. Efeito em dinheiro ou retenção dos dez por caso [nao verificado]. | `app/ponto/services/triagem_batida.py:17`, `:205`. `app/ponto/views.py:294`. `app/ponto/utils_turno_orfao.py:28`. `app/ponto/services/fechamento.py:849`, `:891`, `:1244`. `app/ponto/turnos.py:2614`. `app/ponto/services/aviso_da_batida.py:1`. `app/chamados/catalogo/furo_modulos.py:15`. `app/ponto/services/cartorio.py:133`, `:1713`, `:2181`. `app/folha/export.py:1084`, `:1330`, `:1419`, `:1439`. |
| **Por onde o evento deveria fechar?** | O `post_save` de Batida passa pelo núcleo e pelo cartório antes de `reconciliar_chamados_colab`. Este trata perguntas absolvidas e órfãs antes de testar os chamados vivos do colaborador. A janela do turno é **dia do fato e véspera**, com veto posicional e recorte pela **entrada do chamado**. O limite de **36 h** é da busca de `processar_alertas_turno`. O outbox também consome a premissa morta quando o recompute detecta que um turno aberto desapareceu do recorte e há célula para emitir. | O `post_save` de Ausência ignora `raw`. Depois do cartório, `_consumidor_ausencia` agenda o trabalho em `on_commit`. Devolver respostas absorvidas tem seu próprio bloco. No bloco seguinte, o consumidor primeiro reconcilia o silêncio das cobranças e depois fecha os avisos vivos com aquele `ausencia_id`. O `post_delete` reconcilia o silêncio sem chamar o fecho do aviso. `fechar_chamado_da_ausencia` exige Ausência existente fora de `ABERTAS` e sucesso de `ch.reconciliar()` para passar a `resolvido`. | `app/ponto/signals.py:45`, `:158`, `:233`, `:277`. `app/chamados/reconciliador.py:84`, `:119`, `:284`, `:1680`, `:1739`. `app/ponto/nucleo.py:61`, `:90`. `app/ponto/management/commands/processar_alertas_turno.py:50`. `app/ponto/services/ausencia.py:832`, `:912`. |
| **Por que ficaram vivos? Quantos por motivo?** | Os **91** têm premissa morta pelo vigia na foto. O diagnóstico auxiliar distribui **38 completos, 40 barrados pela morfologia do diagnóstico, 8 sem abertura, 3 incompletos e 2 sem escala ativa**. Esses números descrevem a leitura auxiliar. O fecho real pode recusar por dia ainda furado sem outra cobrança que o assuma, resposta sem veredito, justificativa alheia pendente ou pergunta viva em competência aberta sem destino válido para reatar. Na retratação cercada, se o ato for gravar pergunta em competência entregue ou de dia indecidível, o ato é desfeito. **35** têm pergunta viva na sonda, mas quantos ela de fato segurou, quantos caíram em cada guarda ou quantos ficaram sem evento ou com erro [nao verificado]. O arquivo histórico liga **#28571** a duas entradas que o núcleo pareou como turno fechado. A causa de ele seguir vivo hoje é [nao verificado]. | Os **10** passam pela condição de Ausência decidida. **Zero** estão pendentes ou sem Ausência encontrada. O emissor usa `categoria='ausencia'`, que aciona a guarda de furo pelo mapa legado. As **3 rejeitadas** não ganham cobertura pela própria Ausência, e a guarda ainda precisa ler o dia e eventual outra cobrança. **1** tem pergunta viva na sonda. Quantos foram efetivamente barrados pelo dia ou pela pergunta [nao verificado]. Se a reconciliação do silêncio lançar exceção, o bloco termina antes do fecho. Também há caminho de criação em que o aviso é aberto depois do `save` da Ausência. Quantos ficaram sem callback, chegaram depois do evento ou sofreram exceção [nao verificado]. | Sonda fornecida, JSON:1. `app/ponto/management/commands/reconciliar_fantasmas.py:180`, `:230`. `app/docs/RELATO-ARQUIVO.md:49535`. `app/chamados/reconciliador.py:442`, `:562`, `:1817`. `app/chamados/models.py:401`, `:437`, `:784`, `:1311`, `:4450`. `app/chamados/services/fio.py:1704`. `app/ponto/services/ausencia.py:805`, `:839`, `:856`. `app/ponto/signals.py:286`. `app/api/views.py:1777`, `:1813`. |
| **Qual obra registrada é dona?** | **`FDS-S1-C3-PREMISSA-MORTA`**, registrada como **Estrutura sem vez**. É a linha que já nomeia o resíduo de `turno_aberto` vivo com premissa morta no `recompute_turnos`. Os 48 da medição anterior são de outro recorte. A interseção por ID com os 91 é [nao verificado]. `C20-JUIZ-3` está fechada e pôs o evento no ar. `TURNO-ABERTO-CLASSE-3011-1455` está registrada sem vez para a classe **com saída** e o DIFF/apply de dinheiro da comp. 11. `TURNO-ABERTO-UM-EMISSOR` tem o item 3 no ar, item 4 parado em lei e itens 1/2/5/6 em diagnóstico. `CASA-CHAMADO-C3` registra 4/7 no ar e remete fantasmas a `SETE-CRONS-SEM-LEI-ESCRITA`, cujo plano de 25/10 ainda dizia para manter o juiz e diagnosticar os dois casos. A **`RAIA-DO-CONTRATO-20`** pôs a conversão em vigia no ar em 26/10. | **`VARREDURA-VIRA-EVENTO-24-CRONS`**, classe **B**, fatia **1a**. A obra geral está em curso no BACKLOG. A fatia que moveu `reavaliar_ausencias_lancadas` e `fechar_chamados_ausencia` para o evento está registrada **no ar** desde 23/10, `6f189ffc`. | `app/docs/BACKLOG.md:1690`, `:1698`, `:1868`, `:1948`, `:2172`, `:2241`, `:2345`. `app/docs/CORTES.md:436`. `app/docs/PROMPTS.md:1350`, `:1352`, `:3175`. `app/docs/RELATO-ARQUIVO.md:49930`, `:51191`. |
| **DRY-RUN foi decisão?** | **Sim.** A agenda de 15 em 15 min usa `--alarme`, que desativa a escrita mesmo com `--apply` presente. O corte inicial de 22/10 condicionava retirar o `--apply` a zero na sombra. A ordem de 23/10 passou fantasmas à classe B. A raia de 26/10 registrou o pouso como vigia com `--apply` manual ainda disponível. A prova de zero para esse pouso é [nao verificado]. | **Sim.** A classe B entregou o fecho ao evento da Ausência. A agenda de 30 em 30 min usa `--alarme`, cujo ramo retorna ou sai com 2 antes de `--apply`. O marco registra zero na sombra da cura. | `app/docs/LEIS.md:94`. `app/docs/PROMPTS.md:1320`, `:1350`. `app/docs/RELATO-ARQUIVO.md:49930`, `:51191`, `:51197`. `app/config/crons.py:392`, `:397`, `:2104`, `:2126`. `app/ponto/management/commands/reconciliar_fantasmas.py:141`. `app/ponto/management/commands/fechar_chamados_ausencia.py:35`. |
| **Quantos o `--apply` fecharia? O que a lei impede?** | Com `--alarme`, **zero escritas de fecho**. Em apply manual sobre esta foto, **até 91 candidatos**. Fechamentos efetivos [nao verificado]. O candidato é contado antes das guardas. O fallback pode resolver perguntas ou disputas sem fechar o chamado, e a recusa por competência entregue veta também o fallback. A **L-060** impede repor escrita na rotina do vigia. A cerca do escritor protege as perguntas efetivamente atingidas. Para ato de frota com efeito financeiro, valem o DIFF prévio da **L-113**, a trilha, a preservação do TXT anterior e as condições da **L-009/L-082**. | Com `--alarme`, **zero escritas de fecho**. Em apply manual sobre esta foto, **até 10 candidatos**. Fechamentos efetivos [nao verificado]. O apply chama a mesma porta do evento e só soma quem passou pela transição. **L-060** mantém a agenda em alarme. A decisão da Ausência habilita a tentativa, e a guarda do chamado continua valendo. Qualquer efeito financeiro ou de frota segue as mesmas leis. | `app/ponto/management/commands/reconciliar_fantasmas.py:149`, `:247`, `:266`, `:282`. `app/ponto/management/commands/fechar_chamados_ausencia.py:24`. `app/ponto/services/ausencia.py:832`, `:868`. `app/docs/PROMPTS.md:2465`. `app/docs/LEIS.md:67`, `:94`, `:109`, `:155`, `:156`. |

## 12/12 13:19 · sessao 35f51be507ec · CODEX-ESTADO-VIGIA-CAI · construtor · origem=Code

RESUMO: verde 0 | proximo: Code roda o selo e o opus verifica o RED | onde: bin/codex_estado.sh:62

O diff da cópia altera apenas `bin/codex_estado.sh`. A espera usa `ultima_execucao`, gravado uma vez na saída do evento, inclusive quando o hash bruto é igual. A espera única continua antes do lock compartilhado. O modo `--gerar` sai antes do bloco de evento. `bin/codex_estado.sh:54–75`, `bin/relato.sh:31`

No ensaio em memória, com `MIN_S=30` e dois eventos sem resposta nova separados por 1 segundo, a cura pediu uma única espera de 29 segundos. A base e o mutante pediram zero esperas e falham nesse critério. `bash -n` e `git diff --check` passaram. O selo completo fica com Code e opus. `bin/codex_estado.sh:62–75`, `bin/tests/test_codex_estado_evento.sh:85` [nao verificado]

O mutante volta a ler `ultimo_push` e só grava o horário após um push bem-sucedido. O bloco abaixo passou em `git apply --check` sobre a cópia com a cura. `bin/codex_estado.sh:62`, `bin/codex_estado.sh:69`, `bin/codex_estado.sh:87`

```diff
diff --git a/bin/codex_estado.sh b/bin/codex_estado.sh
--- a/bin/codex_estado.sh
+++ b/bin/codex_estado.sh
@@ -59,14 +59,14 @@
 mkdir -p "$EST" || exit 1
 EST=$(cd "$EST" && pwd) || exit 1
 apontar
-ult=$(cat "$EST/ultima_execucao" 2>/dev/null || echo 0)
+ult=$(cat "$EST/ultimo_push" 2>/dev/null || echo 0)
 falta=$(( ult + MIN_S - $(date +%s) ))
 [ "$falta" -gt 0 ] && sleep "$falta"       # debounce: uma espera, e o que chegou nesse meio tempo entra junto
 
 exec 9>"$EST/relato.lock"
 flock -w 600 9 || { echo "codex_estado: lock ocupado ha mais de 10 min"; exit 1; }
 T=""
-trap '[ -z "$T" ] || rm -rf "${T:?}"; date +%s > "$EST/ultima_execucao"' EXIT
+trap '[ -z "$T" ] || rm -rf "${T:?}"' EXIT
 [ -d "$DEST/.git" ] || { echo "codex_estado: $DEST nao e um repo git"; exit 1; }
 
 T="$(mktemp -d)" || exit 1
@@ -85,5 +85,5 @@
 fi
 git commit -q -m "codex-estado $(date '+%d/%m %H:%M') -- CODEX-ESTADO (evento, sem nome/CPF)" -- CODEX-ESTADO.md || exit 1 [nao verificado]
 git push -q origin HEAD || exit 1 [nao verificado]
-echo "$H" > "$EST/ultimo_bruto"
+date +%s > "$EST/ultimo_push"; echo "$H" > "$EST/ultimo_bruto"
 echo "codex_estado: publicado em $(git log --oneline -1 | cut -c1-9)" [nao verificado]
```

## 12/12 13:13 · sessao cd82a8e024aa · PAR-PELO-TURNO · leitura · origem=Code

RESUMO: achado 1 | proximo: tratar o desconto duplicado do previsto em obra própria | onde: app/ponto/motor_calculo_v2.py:3275

**DECIDIDO PELA LEI L-085 + CLT art. 59 + Lei 605/49 e Súmula 172:** no recorte do teste, são **360 min de HE** (`240 + 240 − 120`) e **6 h de reflexo no DSR** (`6 h ÷ 1 dia trabalhado × 1 repouso`). O previsto se consome **uma vez por jornada**. A L-085 atribui a madrugada ao dia de início, inclusive para o DSR. A regra de excesso compara o total com o previsto do dia. Pelo critério cronológico do corte `V3-HE-ANCORA`, os primeiros 120 min do primeiro par cumprem o previsto. Sobram **120 min de HE no primeiro par e 240 min no último**. [LEIS.md:117](/home/ronald/codex_ws/368259ae1afc18e457573c45de16ef9dd08bf19e/app/docs/LEIS.md:117) · [periodo.py:126](/home/ronald/codex_ws/368259ae1afc18e457573c45de16ef9dd08bf19e/app/ponto/calculador/periodo.py:126) · [RELATO-ARQUIVO.md:48142](/home/ronald/codex_ws/368259ae1afc18e457573c45de16ef9dd08bf19e/app/docs/RELATO-ARQUIVO.md:48142) · [motor_calculo_v2.py:3053](/home/ronald/codex_ws/368259ae1afc18e457573c45de16ef9dd08bf19e/app/ponto/motor_calculo_v2.py:3053)

O corte `RAMO2-LEI-A-0303-0755` confirma a unidade no caso de feriado com dois pares e vão inferior a 6 h. O `RAMO2 (b)` mantém a cauda no trabalhado e deixa sua classificação como HE sujeita à janela da L-097. Os **360 min e 6 h** valem para a base integral do caso apresentado. Autorização, habitualidade e valor efetivamente pago em produção ficam **[nao verificado]**. A L-094 trata das condições para mudança de dinheiro em deploy. [CORTES.md:658](/home/ronald/codex_ws/368259ae1afc18e457573c45de16ef9dd08bf19e/app/docs/CORTES.md:658) · [PROMPTS.md:2846](/home/ronald/codex_ws/368259ae1afc18e457573c45de16ef9dd08bf19e/app/docs/PROMPTS.md:2846) · [LEIS.md:112](/home/ronald/codex_ws/368259ae1afc18e457573c45de16ef9dd08bf19e/app/docs/LEIS.md:112)

**De onde vieram as 2 h.** Na main `6d4b3f393`, o mock respondia pelo instante da entrada: **240 min no primeiro par e 120 min na cauda**. O motor da época chamava `_jornada_do_dia(e)` dentro de cada par. Daí `(240 − 240) + (240 − 120) = 120 min`, que davam **2 h de reflexo**. O teste media se o DSR usava o dia herdado para somar as extras e contar os dias trabalhados, com a HE produzida pelo motor da época. A trilha aponta para o corte `HERANCA-CLASSE-LE-O-JUIZ-2911-2320`, na c11 `ae91c1ff2`. O commit exato que introduziu a asserção fica **[nao verificado]**. [Teste na main:490](/home/ronald/codex_ws/6d4b3f39324760a49e807bc0cf0fb11d814a53e9/app/ponto/tests/test_ramo2_heranca_vao.py:490) · [Motor na main:3146](/home/ronald/codex_ws/6d4b3f39324760a49e807bc0cf0fb11d814a53e9/app/ponto/motor_calculo_v2.py:3146) · [PROMPTS.md:3328](/home/ronald/codex_ws/368259ae1afc18e457573c45de16ef9dd08bf19e/app/docs/PROMPTS.md:3328) · [RELATO-ARQUIVO.md:58104](/home/ronald/codex_ws/368259ae1afc18e457573c45de16ef9dd08bf19e/app/docs/RELATO-ARQUIVO.md:58104)

**Caminho de produção.** Sim, o ramo é alcançável quando o pareador entrega dois períodos fechados, a cauda herda o dia e ambos entram no cálculo normal do 12x36. O fechamento passa vínculo e colaborador ao motor. O mock atual é fiel à **chave por dia** e fixa os **120 min** sem consultar o cadastro real. O juiz de produção lê e memoriza o previsto do dia. Quem o desconta pela segunda vez é `Motor12x36.calcular_periodo`, chamado uma vez para cada par. Ele faz `(240 − 120) × 2 = 240 min`, e o DSR recebe **4 h** com divisor de um dia. O anexo reproduz o teste. Ocorrência e frequência desse caminho em produção ficam **[nao verificado]**. [fechamento.py:414](/home/ronald/codex_ws/368259ae1afc18e457573c45de16ef9dd08bf19e/app/ponto/services/fechamento.py:414) · [motor_calculo_v2.py:2811](/home/ronald/codex_ws/368259ae1afc18e457573c45de16ef9dd08bf19e/app/ponto/motor_calculo_v2.py:2811) · [Teste atual:509](/home/ronald/codex_ws/368259ae1afc18e457573c45de16ef9dd08bf19e/app/ponto/tests/test_ramo2_heranca_vao.py:509) · [motor_calculo_v2.py:1449](/home/ronald/codex_ws/368259ae1afc18e457573c45de16ef9dd08bf19e/app/ponto/motor_calculo_v2.py:1449) · [motor_calculo_v2.py:3275](/home/ronald/codex_ws/368259ae1afc18e457573c45de16ef9dd08bf19e/app/ponto/motor_calculo_v2.py:3275)

**Escopo.** A asserção de 2 h e o desconto por par já estavam na main `6d4b3f393`. O uso do dia herdado na consulta ao previsto expôs a duplicação. A correção da HE diária do 12x36 cabe em **obra própria**, pois o aval da PAR cobre pareamento, C9 e tratamento da cauda na janela. O teste da herança deve acompanhar a correção da origem do número. [Teste na main:498](/home/ronald/codex_ws/6d4b3f39324760a49e807bc0cf0fb11d814a53e9/app/ponto/tests/test_ramo2_heranca_vao.py:498) · [Motor na main:3151](/home/ronald/codex_ws/6d4b3f39324760a49e807bc0cf0fb11d814a53e9/app/ponto/motor_calculo_v2.py:3151) · [PROMPTS.md:2852](/home/ronald/codex_ws/368259ae1afc18e457573c45de16ef9dd08bf19e/app/docs/PROMPTS.md:2852) · [PROMPTS.md:3667](/home/ronald/codex_ws/368259ae1afc18e457573c45de16ef9dd08bf19e/app/docs/PROMPTS.md:3667)

## 12/12 13:13 · sessao d3ae037265d3 · CODEX-ESTADO-VIGIA-CAI · construtor · origem=Code

RESUMO: verde 1 | proximo: Code rodar o selo completo | onde: bin/tests/test_codex_estado_evento.sh:93

Na cópia, `CODEX_MIN_S` conta do fim da última execução por evento. A espera ocorre uma vez, sob o lock existente. O timestamp é gravado num único ponto, inclusive quando o evento termina sem resposta nova. [bin/codex_estado.sh:62](/home/ronald/wt-codex-codex-estado-vigia-cai-131012/bin/codex_estado.sh:62)

O bloco 6b rodou isolado. Ficou vermelho na base (`rc=1`), verde com a correção (`rc=0`) e vermelho com o mutante (`rc=1`). Com o relógio fixo, as duas execuções retornaram «sem resposta final nova». Na base e no mutante, a segunda pediu zero esperas. Com a correção, pediu uma espera de 3 s. [bin/tests/test_codex_estado_evento.sh:93](/home/ronald/wt-codex-codex-estado-vigia-cai-131012/bin/tests/test_codex_estado_evento.sh:93) [nao verificado]

O selo vizinho passou. A checagem isolada de `--gerar` confirmou que o hash igual preserva o arquivo e que o modo sai antes de criar estado de evento. [bin/tests/test_codex_estado.sh:122](/home/ronald/wt-codex-codex-estado-vigia-cai-131012/bin/tests/test_codex_estado.sh:122) · [bin/codex_estado.sh:33](/home/ronald/wt-codex-codex-estado-vigia-cai-131012/bin/codex_estado.sh:33) · [bin/codex_estado.sh:54](/home/ronald/wt-codex-codex-estado-vigia-cai-131012/bin/codex_estado.sh:54) [nao verificado]

O selo completo ficou [nao verificado]. A preparação executa `git commit` e `git push` no repositório sintético. Este é o comando para o Code rodar a partir da raiz da cópia. [bin/tests/test_codex_estado_evento.sh:49](/home/ronald/wt-codex-codex-estado-vigia-cai-131012/bin/tests/test_codex_estado_evento.sh:49) [nao verificado]

```bash
TMPDIR="$PWD/bin" PYTHONDONTWRITEBYTECODE=1 bash bin/tests/test_codex_estado_evento.sh
```

O mutante volta a ler `ultimo_push` e só atualiza o timestamp após `git push` bem-sucedido. O diff abaixo foi aplicado com `git apply` para o RED e revertido na cópia. [bin/codex_estado.sh:65](/home/ronald/wt-codex-codex-estado-vigia-cai-131012/bin/codex_estado.sh:65) · [bin/codex_estado.sh:91](/home/ronald/wt-codex-codex-estado-vigia-cai-131012/bin/codex_estado.sh:91) [nao verificado]

```diff
--- a/bin/codex_estado.sh
+++ b/bin/codex_estado.sh
@@ -62,13 +62,12 @@
 exec 9>"$EST/relato.lock"
 flock -w 600 9 || { echo "codex_estado: lock ocupado ha mais de 10 min"; exit 1; }
 
-ult=$(cat "$EST/ultima_execucao" 2>/dev/null || echo 0)
+ult=$(cat "$EST/ultimo_push" 2>/dev/null || echo 0)
 falta=$(( ult + MIN_S - $(date +%s) ))
 [ "$falta" -gt 0 ] && sleep "$falta"       # debounce: uma espera, e o que chegou nesse meio tempo entra junto
 
 T=
 trap '
-  date +%s > "$EST/ultima_execucao"
   if [ -n "$T" ]; then rm -rf "${T:?}"; fi
 ' EXIT
 [ -d "$DEST/.git" ] || { echo "codex_estado: $DEST nao e um repo git"; exit 1; }
@@ -89,5 +88,6 @@
 fi
 git commit -q -m "codex-estado $(date '+%d/%m %H:%M') -- CODEX-ESTADO (evento, sem nome/CPF)" -- CODEX-ESTADO.md || exit 1 [nao verificado]
 git push -q origin HEAD || exit 1 [nao verificado]
+date +%s > "$EST/ultimo_push"
 echo "$H" > "$EST/ultimo_bruto"
 echo "codex_estado: publicado em $(git log --oneline -1 | cut -c1-9)" [nao verificado]
```

## 12/12 13:13 · sessao 495aedc5c1f4 · RETRATO-CAI-NO-LINK · construtor · origem=Code

RESUMO: achado | proximo: Code roda o recorte de 26, o Ruff e os quatro mutantes | onde: app/folha/tests/test_retrato_destinos_no_core.py:62

Na c1, `super().setUp()` abria o relógio de `FatosE3` em `AGORA`. Em seguida, `enterContext` abria o relógio de `AGORA + 3 dias` e agendava seu fechamento em `doCleanups`. O `tearDown` da base rodava primeiro e retirava da pilha o relógio interno. Depois, o cleanup tentava restaurar o relógio externo pela instância interna, que não tinha `fake_names`, conforme o traceback fornecido. (`app/chamados/tests/e3_fixtures.py:13`, `74dc9492a:app/folha/tests/test_retrato_destinos_no_core.py:38`)

Na c2, a ordem é **abre base → abre caso → prepara e executa o caso → fecha caso → fecha base**. Cada método usa `@freeze_time(agora)` com `agora = AGORA + timedelta(days=3)`. O lambda também passou a capturar `porta=porta` por iteração. O diff ficou restrito a esse arquivo de teste, com os mesmos oito casos e as mesmas asserções. (`app/folha/tests/test_retrato_destinos_no_core.py:32`, `:62`, `:93`, `:139`, `:230`)

**Labels do recorte**

- `folha.tests.test_retrato_destinos_no_core` — 8 casos. Os dois afetados são `LavraESondaNoCoreTest.test_RED_lavra_atualiza_a_foto_com_o_destino_da_central_no_core` e `LavraESondaNoCoreTest.test_RED_sonda_no_core_mede_o_mesmo_estado_da_gaveta`. (`app/folha/tests/test_retrato_destinos_no_core.py:63`, `:94`, `:139`)
- `folha.tests.test_os6_botao_do_dia_c2` — 18 casos em memória, todos passaram com `unittest`. Sintaxe e `git diff --check` também passaram. Os oito casos Django, o Ruff e a execução dos mutantes ficam **[nao verificado]**. (`app/folha/tests/test_os6_botao_do_dia_c2.py:1`, `app/folha/tests/test_retrato_destinos_no_core.py:31`, `app/ruff.toml:5`)

**Os quatro mutantes seguem válidos por leitura**

1. **Repor `href` na publicação.** `test_RED_lavra_atualiza_a_foto_com_o_destino_da_central_no_core` deve falhar quando o publicador tentar resolver `chamados` no core. O teste de classe também exige a ausência de `href`. (`app/chamados/services/tarefa_do_dia.py:908`, `app/config/urls_core.py:4`, `app/folha/tests/test_retrato_destinos_no_core.py:80`, `:150`)

   ```diff
   --- a/app/chamados/services/tarefa_do_dia.py
   +++ b/app/chamados/services/tarefa_do_dia.py
   @@ -911,4 +911,5 @@
       endereco = dict(destino, args=list(destino.get('args', ())), consulta=consulta,
                       data=str(dia) if dia is not None else None)
       endereco.pop('href', None)
   +    endereco['href'] = _href_do_endereco(endereco)
       return endereco
   ```

2. **Ignorar o `href` antigo.** `test_RED_endereco_com_href_lavrado_e_lido_sem_resolver_a_rota` deve falhar ao tentar resolver a rota no core em vez de devolver o endereço gravado. (`app/chamados/services/tarefa_do_dia.py:1154`, `app/folha/tests/test_retrato_destinos_no_core.py:164`, `:172`)

   ```diff
   --- a/app/chamados/services/tarefa_do_dia.py
   +++ b/app/chamados/services/tarefa_do_dia.py
   @@ -1154,5 +1154,2 @@
    def _href_do_endereco(destino):
   -    if 'href' in destino:
   -        return destino['href']
   -
       from urllib.parse import urlencode
   ```

3. **Retirar a consulta da chave.** `test_RED_chave_iguala_formatos_e_distingue_a_consulta` deve falhar no `assertNotEqual`, pois as duas consultas passam a gerar a mesma chave. (`app/chamados/services/tarefa_do_dia.py:1181`, `app/folha/tests/test_retrato_destinos_no_core.py:213`)

   ```diff
   --- a/app/chamados/services/tarefa_do_dia.py
   +++ b/app/chamados/services/tarefa_do_dia.py
   @@ -1180,3 +1180,2 @@
       args = tuple(str(valor) for valor in destino.get('args', ()))
   -    consulta = tuple(sorted((str(chave), str(valor)) for chave, valor in destino.get('consulta', {}).items()))
   -    return str(data) if data is not None else None, str(destino['rota']), args, consulta
   +    return str(data) if data is not None else None, str(destino['rota']), args
   ```

4. **Fazer a sonda materializar botões.** `test_RED_sonda_no_core_mede_o_mesmo_estado_da_gaveta` deve falhar ao resolver a rota do botão da Central durante a chamada da sonda no core. (`app/folha/management/commands/sondar_botoes_do_retrato.py:69`, `app/folha/retrato_folha.py:1049`, `:1059`, `app/folha/tests/test_retrato_destinos_no_core.py:107`, `:112`)

   ```diff
   --- a/app/folha/management/commands/sondar_botoes_do_retrato.py
   +++ b/app/folha/management/commands/sondar_botoes_do_retrato.py
   @@ -69,3 +69,3 @@
                   _, dias = portas_e_dias_da_linha(linha, colab=colab, agora=agora,
   -                                                 usuario=usuario, pode_abrir=pode_abrir, somente_estados=True)
   +                                                 usuario=usuario, pode_abrir=pode_abrir)
                   dias_lidos.update({(cid, data): dia for data, dia in dias.items()})
   ```

**Reversão da c1 após nova lavra.** Ao processar um destino gravado no formato novo, o leitor anterior pode levantar `KeyError: 'href'` na deduplicação ou na montagem do botão, porque ambos acessavam a chave diretamente. Efeito deduzido do código da cópia. (`app/chamados/services/tarefa_do_dia.py:913`, `74dc9492a^:app/chamados/services/tarefa_do_dia.py:1157`, `:1168`)

## 12/12 13:10 · sessao 58ab4a3f4522 · MAPA-LIGADO-1212-1306 · censo · origem=Code

RESUMO: bloqueia 2 | proximo: validar a inteira com coverage nas duas pistas e conferir o diff da PAR sobre a main | onde: bin/pista_certifica.sh:88, bin/suite_impacto.py:101

Os dois bloqueios do aceite literal são a ligação da inteira instrumentada ao protocolo de pouso, incluindo a entrega do mapa, e o recorte da PAR enquanto seu diff contiver templates. O gerador atual passa uma opção que o certificador recusa. Um mapa fresco resolve a ausência do arquivo, mas a regra de template ainda devolve `INTEIRA`. [bin/suite_impacto_mapa.py:476](/home/ronald/codex_ws/6d4b3f39324760a49e807bc0cf0fb11d814a53e9/bin/suite_impacto_mapa.py:476) · [bin/pista_certifica.sh:88](/home/ronald/codex_ws/6d4b3f39324760a49e807bc0cf0fb11d814a53e9/bin/pista_certifica.sh:88) · [bin/suite_impacto.py:93](/home/ronald/codex_ws/6d4b3f39324760a49e807bc0cf0fb11d814a53e9/bin/suite_impacto.py:93)

### 1. Caminho da inteira de pouso [nao verificado]

- **Pouso de raia.** A sessão chama o `bin/suite.sh` da própria candidata, com `--dir` e `--motivo "pouso <OBRA>"`. A porta exige cópia limpa, publica `refs/pista/<sha>`, pede o job com todas as `LABELS` e colhe `espera` e `log` no host que aceitou. Vaga imediata prioriza `pista3`, depois `pista` (pista 2, srv-glpi). Com ambas cheias, vence a menor estimativa até 1.800 s, ou o `--espera` menor. A conta usa duas vagas por host. `--parallel` aceita 1–8. Vermelho de teste sai 1. A rota do pouso recusa com 71 quando fica sem pista, e só tenta o outro host nas classes de infra previstas. `bin/suite.sh:367–390, :496–547, :551–606, :636–669, :790–827`, `app/docs/PROMPTS.md:2811`.
- **Executor e recursos.** O runner padrão de `config.settings.ci` é `RunnerComQuarentena`. O cliente remoto envia SHA, labels e paralelo explícito quando informado. Cpuset, limite de memória, trava interna, paralelo padrão e teto de execução de cada lançador remoto estão **[nao verificado]**. As duas vagas e o teto de fila são do roteador. Na VM, o caminho comum usa Docker com cpuset `4-7`, quota de 4 CPUs, `2g` por container, paralelo padrão 4 e `flock` em `/tmp/juliani_db_test.lock`, com espera padrão de 3.600 s. Essa espera limita a aquisição da trava. `bin/suite.sh:191–205, :589–606, :665–669, :887–896`, `app/config/settings/ci.py:40`, `bin/recursos.sh:40–41, :61–81`, `bin/trava_teste.sh:21–42`.
- **Integrador, esteira e timers.** O timer do integrador dispara a cada 5 min. O integrador pega `/tmp/integrador.lock`, a trava de raia, `/tmp/cadeia.lock` e `/tmp/regua.lock`. A inteira do lote passa por `regua.sh --force`, no Docker da VM, com CI, paralelo 4 e `trava_teste.sh`. O `pre-push` tem execução própria sob a mesma trava e reaproveita o carimbo quando a árvore confere. `bin/esteira.sh` lê o estado. O timer da esteira chama o vigia de fila, e os timers de teto ajustam as vagas das cadeias. O desligamento do integrador tem unidade separada. Ativação efetiva dessas unidades **[nao verificado]**. `bin/hasner-integrador.timer:6`, `bin/integrador.sh:9–10, :31–52`, `bin/trava.sh:57–70`, `app/core/integrador_lote.py:367–381, :637–640`, `bin/regua.sh:165–179`, `bin/pre-push.sh:52–74, :142–145, :184–198`, `bin/esteira.sh:2–19`, `bin/hasner-esteira.service:15`, `bin/esteira_teto.sh:36–53`, `bin/hasner-integrador-off.service:8–9`.
- **Ponto de ligação.** O gerador entra no comando que o lançador executa dentro do job de pouso, no lugar do `manage.py test` comum. Ele já executa todas as labels com `coverage`, registra o inventário pós-quarentena pelo `RunnerComMapa`, exige `HASNER_SHA` e aceita `--motivo "pre-opus <OBRA>"`. Seu `timeout` de 7.200 s, com 30 s até `KILL`, cobre o subprocesso da suíte. A combinação e a gravação vêm depois. A receita da imagem instala `coverage==7.15.0`. A presença nas imagens efetivamente usadas pelas duas pistas está **[nao verificado]**. A igualdade de camadas dá a prova por job quando a imagem de referência tiver o pacote confirmado. `bin/suite_impacto_mapa.py:449–527`, `bin/suite_impacto_runner.py:5–14`, `app/requirements.txt:12`, `app/Dockerfile:37–38`, `bin/pista_certifica.sh:48–52`.
- **Veredito.** O contrato atual lê log e recibo do mesmo job, camadas, SHA, todas as labels, `Found − QUARENTENA-PODADO = Ran`, rc e `oom=0`. A ligação direta do gerador falha porque o teste imprime o argv real e `--testrunner` fica fora da lista aceita. O menor ajuste é selecionar `RunnerComMapa` no CI pelo ambiente de descoberta que o gerador já fornece e manter o argv aceito. Uma falha de geração após o Django verde precisa aparecer como falha do mapa, com o resultado dos testes identificável. `app/core/tests/test_ambiente_do_run.py:30–56`, `app/config/settings/ci.py:40`, `bin/pista_certifica.sh:48–114`, `bin/suite_impacto_mapa.py:472–505`, `bin/suite.sh:790–805`.

### 2. SHA da candidata e SHA pousado

`decidir()` primeiro valida o TSV `impacto-v6`, a cobertura e a idade de 0 a 86.400 s, inclusive. Depois exige uma candidata Git limpa, resolve o SHA exato do cabeçalho e roda `git diff --name-status -z --find-renames <mapa> <HEAD> --`. **Nesta cópia, ele verifica existência do commit, sem testar ancestralidade.** Um SHA de ramo divergente disponível chega à classificação pelo diff. O aval pede ancestralidade. Para cumprir isso sem alterar o leitor, publique o SHA pousado na `main` e confirme que a candidata seguinte contém esse commit. `x_aval.txt:1` (anexo), `bin/suite_impacto.py:18–71, :187–217`.

A pista mede e registra o SHA da candidata. Se o merge pousado tiver **a mesma árvore**, o publicador pode trocar somente o SHA do cabeçalho pelo SHA do merge, preservando a idade e os registros medidos. A prova de pista continua vinculada ao SHA executado. Com árvore diferente, recomponha a candidata sobre a `main` e certifique a árvore que de fato vai pousar. Se a diferença só for descoberta depois, o artefato fica inelegível para promoção. `bin/suite_impacto_mapa.py:437–445, :449–459, :501–505`, `bin/pista_certifica.sh:54–56`, `.claude/skills/raias-e-pouso/SKILL.md:41–48`.

### 3. Publicação

Hoje, o gerador só grava no destino que recebe, e `suite.sh` só recolhe log e recibo. Um transporte remoto de TSV já disponível está **[nao verificado]**. No desenho proposto, o coletor existente traz o artefato do mesmo `host/job/SHA` certificado para um temporário. O **lançador de pouso existente** promove esse artefato depois do merge e do deploy bem-sucedido, dentro da serialização da árvore. Confere o `HEAD` da `main`, a árvore certificada, o cabeçalho e a idade, grava um temporário no diretório final com leitura para o usuário da volta e faz `os.replace` para `logs/suite_impacto/mapa.tsv`. Isso mantém a sequência merge → commit → deploy. `bin/suite.sh:680–690, :758–797`, `bin/suite_impacto_mapa.py:437–445`, `bin/trava.sh:57–70`, `app/docs/MODO-CHAT-CODEX.md:60–68`.

Uma volta já lendo recebe o arquivo antigo inteiro ou o novo inteiro. A seleção feita vale para aquela volta. Em dois pousos seguidos, cada promoção exige o `HEAD` correspondente, de modo que uma coleta atrasada do primeiro não substitui o mapa do segundo. Em comboio com uma só certificação, só é elegível o commit cuja árvore corresponde àquela prova. Inteira vermelha, deploy revertido ou mapa inválido preservam o último mapa válido, que expira pela regra normal. `bin/suite_impacto.py:34–45, :267–289`, `bin/suite.sh:790–805`, `.claude/skills/raias-e-pouso/SKILL.md:41–48, :62–65`.

### 4. Validade e geração noturna

**Se os pousos bastam para manter 24 h no mês: [nao verificado].** O anexo dá 36 ocorrências de `INTEIRA <-`, mas não traz a série de horários dos pousos verdes. O RELATO registra, por exemplo, dois merges no mesmo pouso às 17:20. Isso prova o agrupamento, não o maior intervalo do mês. Para fechar a conta, cruze os merges `first-parent` com o fim das inteiras verdes e calcule a idade do mapa que estaria disponível no início de cada volta. A idade nasce na geração, antes da publicação. `x_aval.txt:1` (anexo), `app/docs/RELATO.md:628`, `bin/suite_impacto_estado.py:38–44`, `bin/suite_impacto_mapa.py:504`.

Se a série mostrar lacuna, o cron existente é `vigia_arvore.sh`, de hora em hora no `:05`, inclusive às `00:05`. O menor uso é substituir a corrida que ele já faria quando o mapa estiver perto de vencer e o retrato for comprovadamente o `HEAD` da `main`. Hoje ele pode usar `rsync` da árvore viva ou cair no retrato do último commit. Só o retrato com identidade comprovada serve para publicação. Reaproveitado na VM, o custo é o acréscimo de tempo com coverage enquanto ocupa a mesma trava, com paralelo 2 e banco próprio. Pela rota remota, ocupa uma vaga pelo tempo da corrida instrumentada. O orçamento declarado do vigia é de 3.300 s, sujeito à medida versionada. A duração adicional e a instalação efetiva do cron estão **[nao verificado]**. `app/config/crons.py:112–139, :159–160, :292–296`, `bin/vigia_arvore.sh:24–25, :36–59, :71–88`, `bin/suite.sh:514–546`.

### 5. Leitores a partir de uma worktree

- `volta_intermediaria.sh` chama o `suite.sh` da **raiz do script invocado** e passa a worktree como candidata. `suite.sh --volta` chama `vizinhos_da_volta.py` dessa mesma raiz. O seletor usa `SUITE_IMPACTO_MAPA` quando fornecido. Por padrão, resolve `logs/suite_impacto/mapa.tsv` ao lado do seu próprio `bin/`. Chamando a porta da `main` com `--dir <wt>`, a PAR acha o mapa da `main`. Chamando a porta de dentro da `wt`, procura nos `logs/` da `wt`. `bin/volta_intermediaria.sh:12–21, :37–49`, `bin/suite.sh:37, :255–277`, `bin/vizinhos_da_volta.py:27–39`.
- `suite_impacto_estado.py` lê `logs/suites.log`, `logs/suite_impacto/janelas.tsv` e os merges de `main`, todos pela raiz recebida. `gerar_estado.py` repassa a raiz que `relato.sh` lhe dá. Esse par mostra a métrica de inteiras por pouso. O mapa é lido pelo seletor da volta. `bin/suite_impacto_estado.py:14–60`, `bin/gerar_estado.py:321–324`, `bin/relato.sh:22, :53`.
- Há uma volta real da PAR registrada com mapa ausente e selo de host vermelho. Mesmo com mapa elegível, o selo pode encerrar a volta antes do Django. O RELATO registra a falha de `crontab -l` dentro do `bwrap`. O resultado desse selo na próxima volta **[nao verificado]**. `app/docs/RELATO.md:345, :1378`, `bin/suite_impacto.py:272–289`, `bin/suite_impacto_host.sh:36–55`, `bin/tests/test_alarme_vigia_a_sessao.sh:31–37`.

### 6. PAR-PELO-TURNO

Com o mapa ausente, a primeira razão é `mapa ausente ou ilegível`. Com mapa válido e commit disponível, **o diff com templates informado no enunciado devolve `INTEIRA` por `template`**, salvo se uma classe impeditiva aparecer antes na ordem do diff. A base informada, `983d7c874b56`, e o inventário exato do delta da `wt` estão **[nao verificado]** por Git nesta cópia. Traga a `main` para a candidata e confira que ela contém o SHA publicado. Isso retira do diff mudanças da `main` já incorporadas. Templates próprios que restarem continuam pedindo inteira, assim como `bin/`, migrations, settings, fixtures, `conftest`, Python novo/apagado/renomeado e alterações sem cobertura rastreável. A próxima volta só pode provar redução se o seu diff real passar por essas guardas. `bin/suite_impacto.py:34–45, :93–124, :187–217, :231–263`, `bin/tests/test_suite_impacto.py:746`.

### 7. Custo de coverage

**Sobrecusto da inteira instrumentada: [nao verificado].** Há registro histórico de **1.471 s** para uma geração vermelha com 12.731 testes. A comum citada no mesmo registro rodou outro SHA e 13.521 testes. Os ~22 min do aval são referência da volta inteira. Para medir o delta, faça um A/B de diagnóstico fora do ato de pouso, no mesmo SHA, host, imagem, banco de teste, labels, paralelo e carga comparável. Compare duração de execução e de fila separadamente, pico de memória, OOM, `Found`, podados, `Ran`, rc e tempo total até o TSV. O gerador já emite `MAPA: tempo_s=`. `app/docs/RELATO-ARQUIVO.md:47926–47928`, `x_aval.txt:1` (anexo), `bin/suite_impacto_mapa.py:453–505`, `bin/suite.sh:374–376`.

### 8. Estado da obra mãe

O seletor, o gerador, os selos e o leitor do ESTADO existem. O efeito que ficou faltando foi o **mapa publicado, o recorte real e a medição operacional antes × depois**. O aval registra três gerações de 30/10, nenhum `mapa.tsv` e 36 voltas `INTEIRA <-`. O RELATO registra a falta de escritor operacional de `logs/suites.log`. O anexo da mãe para no c17, com c16 vermelho pelos 15 `CronNaoCabe`, seis bloqueios do verificador e aceite pendente. O RELATO continua até c22 e registra o congelamento por `CORRIGE-NOITE-0512-1050`. Isso documenta por que a rodada de recibos parou. Um motivo escrito específico para o gerador ter ficado sem chamador está **[nao verificado]**. `x_aval.txt:1` e `x_proximo_mae.txt:1–5` (anexos), `app/docs/RELATO.md:2500–2504, :2741–2749, :2836–2837`, `app/docs/PROMPTS.md:3515, :3529`.

### 9. Colisões e lista fechada

- **CRON-NAO-CABE** tem colisão demonstrada no verde da inteira. O RELATO distingue a prorrogação da marca `CRON-15`, pousada como `9fff11652` com prazo até 12/12 às 23:59, da cura de origem, ainda pendente no registro citado. O estado no ar depois desse registro está **[nao verificado]**. `app/docs/RELATO.md:1357–1358, :2746`.
- **PETREA-CODEX.** `pista_certifica.sh`, `deploy.sh`, `pre-push.sh` e `codex_pergunta.sh` estão entre os 12 da lista fechada. A regra alcança os selos de `bin/tests/` que nomeiam esses arquivos, além das restrições a `CLAUDE.md`, `.claude/` e `.git*`. `suite.sh` e os módulos do mapa são `bin/` comum. `app/config/crons.py` também é barrado pelo inventário do Codex. O desenho cabe no lançador de pouso, no coletor e no gerador existentes, com a alternativa noturna no script que o cron já chama. `CLAUDE.md:284–293`, `bin/codex_pergunta.sh:293–302, :895`.
- **SELO-SO-QUANDO-MUDA, DIETA-CODEX e LIMPEZA-1/2.** Deltas e estado em voo **[nao verificado]**. Os pontos concretos para cruzar são a chamada dos selos de host, a raiz usada pela cópia do Codex e a retenção do TSV e dos temporários por job. A lei de raia pede confronto por arquivo em comum. `bin/suite_impacto.py:275–282`, `bin/codex_pergunta.sh:33–40`, `bin/vizinhos_da_volta.py:27–33`, `.claude/skills/raias-e-pouso/SKILL.md:36–38`.

### 10. Menor desenho e RED

1. Ligue o gerador como a única inteira dentro do job existente. Prove nas duas rotas aceitas que o runner efetivo é `RunnerComMapa`, que a contagem pós-quarentena bate e que o certificador atual dá rc 0. Recolha o TSV pelo mesmo job e promova-o no lançador existente após o pouso confirmado. Reserve o vigia horário para lacuna demonstrada. `bin/suite_impacto_runner.py:5–14`, `bin/suite_impacto_mapa.py:476–505`, `bin/pista_certifica.sh:73–114`, `app/config/crons.py:292–296`.
2. Faça **RED-CERTO por regra** na porta real, com falha pela asserção esperada na base e mutante morto. Cubra execução única, certificação do argv, recusa de job/SHA/árvore trocados, vermelho que preserva o mapa anterior, leitura durante a troca e chegada tardia do primeiro de dois pousos. No leitor existente, prove recorte de uma mudança Python coberta e `INTEIRA` para template e mapa vencido. `app/docs/PROMPTS.md:3224–3225`, `bin/pista_certifica.sh:73–114`, `bin/suite_impacto.py:34–45, :93–124, :199–264`, `bin/tests/test_suite_impacto.py:729–747`.
3. Registre no RELATO o primeiro efeito real com SHA publicado, idade, motivo da seleção, `Ran` e `tempo_s` antes × depois. Para a PAR, o aceite de recorte depende de um delta real elegível. Enquanto houver template no delta, o resultado correto é `INTEIRA`, mesmo com o mapa publicado. `bin/suite_impacto.py:101–102, :263–289`, `bin/volta_intermediaria.sh:53–73`, `x_aval.txt:1` (anexo).

**Perguntas de lei — nenhuma.** O aval e as regras escritas já determinam a árvore que precisa de prova, a validade e a queda para `INTEIRA`. O censo foi só por leitura. A execução nas pistas e o aceite real da PAR seguem **[nao verificado]**. `x_aval.txt:1` (anexo), `.claude/skills/raias-e-pouso/SKILL.md:41–48`, `bin/suite_impacto.py:34–45, :93–124`.

## 12/12 13:09 · sessao 5e636c864527 · RELATO-ENXUTO-1212-1305 · censo · origem=Code

RESUMO: achado 4 | proximo: adaptar leitores e provar a virada antes de mover o diário | onde: bin/rc_sem_colher.py:891

Os quatro achados são marcas históricas que somem do juiz, linhas cujo dia não está gravado, escritores com travas diferentes e um timer que hoje commita no repositório **público**. A cópia tem 8.523 linhas e 2.810.176 bytes no `RELATO.md`. A sonda de 12/12 tem 10.531 linhas e 3.304.725 bytes, com 5.833 linhas de diário e 4.002 com `colhido` ou `superado`. São duas bases de comparação. [bin/rc_sem_colher.py:891] [bin/colher_rc.py:96] [bin/colher_rc.py:146] [app/core/esteira_vigia.py:843] [bin/relato.sh:243] [app/docs/RELATO.md:8523] [x_medida.txt:1–3] [nao verificado]

## 1. Leitores

### Não muda ao mover o diário, preservados o topo e suas âncoras

| Leitor | O que efetivamente lê |
|---|---|
| **`hook_stop_fila1`** | A faixa inicial de censo, as duas primeiras linhas úteis e, para estacionar obras, o bloco inteiro. O bloco termina na primeira `## ` ou num `# RELATO` após uma linha útil. `- HH:MM` **não** termina o bloco. O juiz ignora `RESPONDIDA por` e casa o ID inteiro nas travas de `!` e `lei:`. [bin/hook_stop_fila1.py:518–569] [bin/hook_stop_fila1.py:1755–1777] |
| **`disjuntor`, B3 e censo** | B3 lê o arquivo inteiro duas vezes para conferir bytes, inode, tamanho e mtime, mas decide pela janela e pelo bloco do topo. O censo relê só a faixa. **A exceção são as respostas de desenho ainda elegíveis para soltar o B3**, tratadas abaixo. [bin/disjuntor.py:1224–1245] [bin/disjuntor.py:1121–1139] [bin/disjuntor.py:354–357] |
| **`alarme_sessao_ociosa`, `handoff_sessao`, `disco_estado`** | O alarme delega ao Stop as travas vigentes e o censo. Handoff usa o mesmo bloco, filtra `PAREI`/`lei:`/`!:` e imprime até quatro linhas, mais o disco à parte. Disco procura `AVISO:`/`PAREI: ! DISCO-VIGIA` pelo regex próprio dentro do bloco e preserva a janela de duas linhas. [bin/alarme_sessao_ociosa.py:134–147] [bin/handoff_sessao.sh:94–125] [bin/disco_estado.py:378] [bin/disco_estado.py:413–446] |
| **`esteira_vigia`, `gerar_cortes`, `deploy_agendado`** | Leem para editar. O vigia ancora em `## ALARMES DA ESTEIRA` e recria a seção na primeira `## ` quando preciso. Cortes troca o bloco entre os dois marcadores `SEUS-CORTES`, com aviso e reinserção antes da primeira `## ` se eles sumirem. Deploy agendado usa `## DEPLOYS AGENDADOS`, com alternativa `## NO AR HOJE` ou fim do arquivo. Preservar as âncoras mantém a inserção. A tabela de cortes é registro vivo. [app/core/esteira_vigia.py:899–916] [bin/gerar_cortes.py:114–136] [bin/deploy_agendado.sh:31–46] | [nao verificado]
| **`gerar_estado` e `eval/`** | Para os pontos em questão, `gerar_estado` lê a trilha do disjuntor e a foto de disco. A menção ao RELATO na saída é texto do painel. O `eval/noturno.py` escreve seu próprio `runs/relatorio_<data>.md`. Outro leitor de RELATO em `eval/` **[nao verificado]**. [bin/gerar_estado.py:227] [bin/gerar_estado.py:295–322] [bin/disjuntor.py:4402–4426] [eval/noturno.py:108–115] |
| **`.claude/` e selos de estrutura** | O `Stop`, `PreToolUse` e `PreCompact` chegam aos leitores acima. `SessionStart` imprime o handoff. `test_cortes_registrados` exige o marcador no arquivo vivo. `test_no_relato_tem_secao_pinada`, `test_disco_estado`, `test_handoff_sessao` e `test_parei_estaciona_so_a_obra` exercitam estrutura ou cópias de teste. [‎.claude/settings.json:3–68] [bin/tests/test_cortes_registrados.sh:18] [app/core/tests/test_no_relato_tem_secao_pinada.py:44–89] [bin/tests/test_disco_estado.sh:492–537] [bin/tests/test_handoff_sessao.sh] [bin/tests/test_parei_estaciona_so_a_obra.sh:275–302] | [nao verificado]

### Precisa ler o histórico e perde cobertura se a rotação vier primeiro

| Leitor | Forma e quebra esperada |
|---|---|
| **`rc_sem_colher` e `colher_rc`** | O juiz varre o texto inteiro com regex ancorada em `- HH:MM colhido\|superado OBRA caminho.rc (HH:MM…)`. Para obra, a chave é **obra, caminho, hora do mtime do RC**. Para recibo de aval, o juiz agrega **aval e hora**, inclusive a forma `avais/<AVAL>/`. Sem a marca de ontem, pode emitir `RC SEM COLHER` para um RC ainda vivo, ou deixar de emitir `RC SEM PROXIMA`. `colher_rc` usa as mesmas marcas para evitar repetir a colheita ou aceitar outro tipo para a chave. `OCIOSA` e `ESPERANDO` continuam a usar só o topo vivo. [bin/rc_sem_colher.py:155–215] [bin/rc_sem_colher.py:487–529] [bin/rc_sem_colher.py:576–601] [bin/rc_sem_colher.py:766–808] [bin/colher_rc.py:86–133] |
| **`disjuntor`, despacho e resposta B3** | `_despacho_excecao` varre o arquivo inteiro, sem filtro de data, por `DESPACHO <obra>:` com `sonnet` e `rc 75` ou falha do Codex. Se a linha migrar, a exceção passa a ser negada como se o despacho faltasse. B3 é diferente. Lê respostas **no topo**, casa obra, hash e aval posterior ao disparo e à última reprovação, e exige que a pergunta não siga aberta. Arquivar uma resposta ainda elegível pode manter a obra travada. Reabrir todo o histórico ao B3 pode ressuscitar uma resposta velha. [bin/disjuntor.py:3931–3932] [bin/disjuntor.py:4034–4066] [bin/disjuntor.py:1175–1192] [bin/disjuntor.py:1268–1295] |
| **Prova de ato no Stop, no commit e em `relato.sh`** | O checador percorre cada arquivo fornecido. Busca verbo de ato em título ou negrito e `PROVA:` na própria linha ou nas seis seguintes, com exceções da base histórica. Stop verifica a árvore, `relato_prova_no_commit.sh` extrai só `:app/docs/RELATO.md` do índice, e o publicador verifica o vivo e `RELATORIOS-PLANO.md`. Um arquivo diário novo fica fora dessas entradas e pode passar calado. Separar título e prova também pode criar uma recusa indevida. Instalação do `pre-commit` vivo **[nao verificado]**. [bin/relato_afirma_com_prova.py:30–50] [bin/relato_afirma_com_prova.py:80–118] [bin/hook_stop_fila1.py:1828–1862] [bin/relato_prova_no_commit.sh:3–12] [bin/relato.sh:69–76] | [nao verificado]
| **`relato.sh`, raspador e selo público** | A publicação copia e raspa o `RELATO.md` inteiro. Se retido, raspa a versão já publicada. O diário retirado deixa de aparecer no espelho se os novos caminhos não entrarem na publicação. O selo de privacidade lê tudo que `git ls-files` listar no público, por arquivo. Ele detecta vazamento no que chegou, mas não detecta um dia omitido da publicação. O gist de `deploy_agendado` também recebe apenas o arquivo vivo. [bin/relato.sh:154–156] [bin/relato.sh:226–261] [bin/raspar_publico.py:19–40] [bin/tests/test_publicacao_sem_nome.sh:58–76] [bin/deploy_agendado.sh:46] | [nao verificado]
| **Selos de registro e de data** | `Fatia2RegistroTest` e o teste de contrato vizinho buscam nomes no arquivo inteiro. `test_relato_guarda_pedido_de_patch.sh` descobre leitores por AST e busca os tokens no vivo. A rotação anterior já deixou a Fatia 2 vermelha. Também pode passar pelo motivo errado se os nomes sobrarem em prosa avulsa, como em `RELATO.md:1002`, sem o registro que o selo quer guardar. `test_hora_da_secao_nao_e_futura.sh` usa `git blame`, regex `^## DD/MM HH:M[x0-9]` e `author-time` em São Paulo. Perde os títulos movidos e falha se enxergar zero. [app/ponto/tests/test_tela_gestao_he_fatia2_lote_limite.py:236–261] [bin/tests/test_relato_guarda_pedido_de_patch.sh:261–329] [app/docs/BACKLOG.md:1915] [app/docs/RELATO.md:1002] [bin/tests/test_hora_da_secao_nao_e_futura.sh:19–55] [bin/tests/test_hora_da_secao_nao_e_futura.sh:74–77] | [nao verificado]

**`verordem`, `vercode`, `verpouso`, `vercota`.** A cópia menciona `verordem` como saída de fila, `vercode` como saída operacional, `verpouso` na regra de efeito e `vercota` nas medidas. Essas menções não demonstram abertura do RELATO. Para `vercodex`, `rito estado` prepara a consulta ao juiz e a chamada ao comando, e o próprio juiz documenta a delegação do executável externo. O contrato efetivo dos quatro executáveis, inclusive eventual leitura direta por fora do juiz, fica **[nao verificado]**. [app/docs/RELATO.md:3345] [app/docs/PROMPTS.md:3489] [.claude/skills/raias-e-pouso/SKILL.md:67–72] [app/docs/RELATO.md:3968] [bin/rito.py:86–91] [bin/rc_sem_colher.py:5–7] [nao verificado]

**`RELATO-ARQUIVO.md`.** Há remissão documental para a auditoria das leis e há registros legados de teste nele. A tentativa de helper `registro_relato.py` aparece no diário de uma worktree. Na cópia, os testes efetivos continuam abrindo só o vivo. Leitor executável direto do arquivo legado **[nao verificado]**. [app/docs/LEIS.md:33–39] [app/docs/RELATO-ARQUIVO.md:30890] [app/docs/RELATO.md:737–740] [app/ponto/tests/test_tela_gestao_he_fatia2_lote_limite.py:254–261] [nao verificado]

## 2. Escritores, travas e dia

| Escritor | Escrita, trava e origem do dia | Commits diretos no RELATO privado | [nao verificado]
|---|---|---:|
| **Sessão/edição manual** | Escreve declarações, diário, marcos e arquiva pela regra. A edição manual está fora do `flock` do vigia. Uma linha só com `HH:MM` depende da evidência de quando foi escrita. [CLAUDE.md:265–282] [.claude/skills/relato-e-pendentes/SKILL.md:15–18] [app/core/esteira_vigia.py:838–844] | Quantidade **[nao verificado]** |
| **`esteira_vigia` e delegados** | `no_relato` insere no alto de ALARMES. `no_topo` insere na faixa de censo. Ambos regravam por temporário único e `os.replace`, sob `flock` exclusivo no diretório `app/docs`, até 40 tentativas de 50 ms. Vigia da árvore e esteira passam `DD/MM HH:MM`. O fabricante tem duas chamadas sem carimbo na linha. O escritor comum não acrescenta data. [app/core/esteira_vigia.py:846–931] [app/core/esteira_vigia.py:1576–1588] [bin/vigia_arvore.sh:166–183] [bin/esteira.sh:93–99] [bin/fabricante.sh:43–44] [bin/fabricante.sh:112–113] | **0** nas portas citadas |
| **`disjuntor`** | Negativa insere em ALARMES com `DD/MM HH:MM:SS` do evento. `PAREI: censo-…` vai à faixa, sem data na linha. Rearme B3 substitui a declaração por `RESPONDIDA` com dia/mês e hora **da resposta**, preserva o texto anterior e toma a trava do RELATO antes da do estado. [bin/disjuntor.py:309–328] [bin/disjuntor.py:338–357] [bin/disjuntor.py:2117–2149] [bin/disjuntor.py:2181–2197] | **0** nesses caminhos |
| **`colher_rc` via CLI ou `rito colheita`** | Regrava o arquivo e insere uma marca após a única âncora literal `# RELATO — esteira saas-hasner`, depois de publicar `PROXIMO.md`. Usa `logs/acorda/lanca.lock`, checagem de versão, temporário e `os.replace`. O `HH:MM` externo vem do argumento. O interno casa com o mtime do RC. O dia da colheita fica fora do formato. Essa trava não é o `flock` do diretório, e a checagem de versão não torna atômico o intervalo entre conferir e substituir. [bin/rito.py:41–47] [bin/colher_rc.py:66–83] [bin/colher_rc.py:86–168] | **0** |
| **`disco_estado --gravar`** | Substitui ou retira a linha viva do disco. Usa a trava e a gravação do vigia, sob a trava externa de disco. A foto tem instante da medição, mas o texto do topo não carrega data. [bin/disco_estado.py:345–358] [bin/disco_estado.py:389–446] [bin/disco_estado.py:461–474] | **0** |
| **`gerar_cortes` e `deploy_agendado`** | Ambos leem e regravam por `open(..., 'w')` fora da trava comum. Cortes usa `quando` de cada registro. Deploy insere uma linha por fatia com `date '+%d/%m %H:%M'` e atualiza o gist. O ano não consta nesse carimbo. [bin/gerar_cortes.py:74–94] [bin/gerar_cortes.py:114–152] [bin/deploy_agendado.sh:31–46] [bin/deploy_agendado.sh:68–77] | **0** nessas escritas | [nao verificado]
| **`relato.sh` e `raspar_publico.py`** | Raspam e regravam o espelho, com `logs/codex_estado/relato.lock`. `relato.sh` também aciona o escritor de disco. A data na mensagem de commit é a da publicação. [bin/relato.sh:21–36] [bin/relato.sh:48–53] [bin/raspar_publico.py:23–40] [bin/relato.sh:243–262] | **0** no privado. **0 ou 1** commit público por execução |

Para recuperar o dia antigo, use data explícita com ano comprovado, seção datada quando ela realmente delimita o registro, ou introdução da linha no histórico Git quando a evidência distinguir escrita de publicação tardia. Na cópia, há diário já na linha 191, o cabeçalho `# RELATO` só na 6529 e a primeira `## ` na 6531. Um corte por posição ou por virada de `HH:MM` atribuiria dias sem base. `_instante_da_marca` estima um instante para a régua de 15 minutos a partir do RC. Isso não prova a data da escrita. Para o que continuar indatável, proponho um bloco **SEM DATA COMPROVADA** no arquivo legado, preservando texto, ordem e multiplicidade. Recuperação individual via Git vivo **[nao verificado]**. [app/docs/RELATO.md:191] [app/docs/RELATO.md:6529–6531] [bin/rc_sem_colher.py:533–544] [bin/tests/test_hora_da_secao_nao_e_futura.sh:19–50] [x_medida.txt:2–7]

## 3. Commits e o ponto único [nao verificado]

O aval registra **1.640 commits em 12 dias** e **86% dos commits do mês só de docs**. Os oito pares da sonda somam **1.642 commits que tocam `RELATO.md`**. Autoria, divisão por escritor, diferença de dois commits e classificação dos dias ausentes **[nao verificado]**. Um `git commit` visto no handoff prova um exemplo da sessão, não uma série por autor. [x_aval.txt:1] [x_medida.txt:8] [app/docs/HANDOFF-SESSAO.md:5–7] [nao verificado]

O ponto existente para fechar o lote é **`bin/relato.sh`**, já chamado a cada cinco minutos. Para cumprir o item 3 também no privado, a escolha proposta é apurar o lote do RELATO nesse ponto, **antes** de `cd "$DEST"`, depois de fechar e conferir a foto sob a trava de escrita. Um marco/pouso pode absorver o lote primeiro. O timer commita apenas o delta restante dos caminhos declarados do relato e deixa o lote pendente se houver merge em curso. Os produtores só gravam. O ponto público existente continua com seu próprio diff e commit. A L-106 e a instrução genérica de “commit na hora” precisam registrar a exceção estrita do lote RELATO autorizada neste aval. [bin/hasner-relato.timer:4–8] [bin/hasner-relato.service:12–19] [bin/relato.sh:243–262] [app/docs/LEIS.md:132] [CLAUDE.md:281–282] [x_aval.txt:1]

## 4. Regra e arquivo legado

Trocar a frase dos **três dias** tanto na skill quanto na **L-109**. O texto novo deve dizer que o `RELATO.md` guarda o topo vivo e o dia civil corrente. Dias anteriores e registros respondidos vão para `app/docs/relato/AAAA-MM-DD.md` quando o dia estiver comprovado. `PAREI`/`lei:`/`PERGUNTA` sem resposta há mais de sete dias entram **uma vez** numa lista numerada para Ronald, com identidade estável e preservação das travas ainda vigentes. Marcos mantêm o teto de 25 linhas e a prova junto do ato. O `RELATO-ARQUIVO.md` permanece como acervo legado, inclusive a auditoria das leis e a guarda excepcional do material indatável. [‎.claude/skills/relato-e-pendentes/SKILL.md:15–18] [app/docs/LEIS.md:33–39] [app/docs/LEIS.md:135] [app/docs/LEIS.md:152] [x_aval.txt:1]

## 5. Colisões e despacho

| Obra | Colisão apurável |
|---|---|
| **DIETA-CODEX** | O aval a inclui na espera dos pousos. Há precedente de dieta cruzando `RELATO.md`, `RELATO-ARQUIVO.md` e selos. O diff em voo dessa obra **[nao verificado]**. [x_aval.txt:1] [app/docs/BACKLOG.md:1915] |
| **SELO-SO-QUANDO-MUDA** | Está na espera do aval. O diff exato **[nao verificado]**. A obra documentada `SELO-LE-O-RELATO-ROTACIONADO` tem sobreposição demonstrada com o teste da Fatia 2, a guarda de patch e o helper pretendido. [x_aval.txt:1] [app/docs/BACKLOG.md:1915] [app/docs/RELATO.md:737–740] | [nao verificado]
| **PETREA-CODEX** | O aval manda aguardar PETREA. A regra disponível aponta para `CLAUDE.md`, `codex_pergunta.sh` e `disjuntor.py`. O diff em voo sob o nome PETREA-CODEX **[nao verificado]**. [x_aval.txt:1] [CLAUDE.md:284–294] [bin/disjuntor.py:3990–4003] |
| **CRON-NAO-CABE** | Há trilha de `app/config/crons.py` para Opus e de `bin/crons_duracao.py` e selos para Codex. O timer do relato já tem unidade própria. Colisão no publicador ou na unidade desse timer **[nao verificado]**. [app/docs/BACKLOG.md:875–878] [app/docs/RELATO.md:8060–8066] [bin/hasner-relato.service:12–19] |
| **HOOK-STOP-9G** | Sobreposição em `bin/hook_stop_fila1.py` e `bin/disjuntor.py`, além do registro de configuração duplicada de Stop. A cura em voo tem escopo de leitura de transcript. O encaixe do RELATO deve partir da árvore pousada. [app/docs/PROMPTS.md:3661–3663] [app/docs/RELATO.md:1236–1238] [.claude/skills/raias-e-pouso/SKILL.md:36–48] |
| **CRON-MORTO-APARECE**, **LIMPEZA-1**, **LIMPEZA-2** | Arquivos em voo, respectivos diffs e estado de pouso **[nao verificado]**. | [nao verificado]

**Opus** constrói alterações em `hook_stop_fila1.py`, `disjuntor.py`, `raspar_publico.py` se tocado, `.claude/`, `.git*`, `CLAUDE.md` e nos selos de `bin/tests/` cujo texto nomeia arquivo ou módulo da lista fechada. A regra é aplicada ao texto da base e da worktree. `app/config/crons.py` também é barrado ao Codex e segue com Opus. **Codex construtor** pega o restante permitido, incluindo `rc_sem_colher.py`, `colher_rc.py`, `relato.sh`, `relato_afirma_com_prova.py`, `relato_prova_no_commit.sh`, `esteira_vigia.py` e testes fora da guarda. Aplicar o teste de arquivo em comum após os pousos do aval, com `PROMPTS` e `BACKLOG` fora do diff desta fatia. [bin/codex_pergunta.sh:273–303] [bin/codex_pergunta.sh:347–357] [CLAUDE.md:284–294] [.claude/skills/raias-e-pouso/SKILL.md:36–48] [x_aval.txt:1]

## 6. Menor desenho e prova

1. **Pousar primeiro a leitura compatível.** Na cópia, `linhas_do_topo` centraliza o **topo** e `marcas_datadas` centraliza o **parse das marcas**. O ponto único de **leitura do histórico** ainda não está ligado. Reaproveitar o desenho de `registro_relato.py` num módulo existente e acessível aos leitores, com três entradas físicas conhecidas pelo mesmo leitor: vivo, dias e legado. Cada consumidor conserva seu recorte. RC usa `mtime`, caminho, hora e o dia comprovado quando houver. B3 consulta só a resposta elegível da obra, mantendo fotografia, consumo e ordem temporal. Topo, censo, `PAREI` e `ESPERANDO` continuam vindo do vivo. [bin/hook_stop_fila1.py:518–569] [bin/rc_sem_colher.py:190–215] [bin/rc_sem_colher.py:891–907] [bin/disjuntor.py:1175–1192] [app/docs/RELATO.md:737–740]
2. **Unificar a escrita antes da virada.** Reusar o `flock` de `app/docs` nos caminhos hoje laterais, inclusive colheita, cortes, deploy agendado e a escrita da sessão. Manter a ordem de travas já exigida pelo B3 e definir ordem única para a composição com `lanca.lock`. Gravar o dia civil de São Paulo no momento da escrita, pelos cabeçalhos/arquivos datados, preservando o `HH:MM` e a gramática V6. Em cada rotação, preparar e validar a foto de origem e os destinos sob a mesma trava. Repetir após falha sem duplicar linhas. Só depois ativar rotação e lote pelo timer existente. [app/core/esteira_vigia.py:850–866] [bin/colher_rc.py:146–168] [bin/disjuntor.py:2138–2149] [bin/tests/test_hora_da_secao_nao_e_futura.sh:19–29] [bin/hasner-relato.service:12–19] [x_aval.txt:1] [nao verificado]
3. **Rodar os REDs por consumidor antes de mover o vivo.**
   - **RC, recibos e colheita.** Às `00:10`, RC de ontem `23:50`, marca `colhido` às `23:55` só no arquivo de ontem, sem arquivo posterior que esconda o defeito. Exigir ausência de `RC SEM COLHER`. Tirar a marca deve fazê-lo reaparecer. Exercitar `superado`, recibo de aval, `SEM PROXIMA`, repetição de `colher_rc` e RC refeito com mesmo caminho e hora em outro dia. Erro de leitura da pasta deve aparecer como erro de evidência. [bin/rc_sem_colher.py:487–544] [bin/rc_sem_colher.py:576–601] [bin/colher_rc.py:96–133]
   - **Despacho e B3.** Despacho válido só no dia anterior mantém o resultado. Obra ou causa errada continua negada. Resposta B3 elegível movida mantém o resultado e resposta já fotografada, consumida ou anterior à reprovação continua sem soltar. [bin/disjuntor.py:1175–1192] [bin/disjuntor.py:4034–4066]
   - **Prova, registro, data e publicação.** Ato novo sem `PROVA` só num dia movido precisa morder no Stop, no índice e na publicação. O par íntegro precisa passar. Pedido da Fatia 2 só no histórico passa, e os mesmos tokens em seção alheia falham. Título futuro só no dia movido continua sendo acusado pela dat

[truncado em 20000 de 21475 caracteres]

## 12/12 13:04 · sessao 01a5e7edb38a · INTERVALO-ABAIXO-DO-MINIMO-1112-0912 · construtor · origem=Code

RESUMO: bloqueia 1 | proximo: Code valida RED, mutantes e suíte da cópia e encaminha ao opus | onde: app/docs/LEIS.md:147

Implementei a c28 nos seis arquivos autorizados. Com dia explícito, o juiz soma as pausas daquele dia, inclusive na virada. Fixo sem pausa vale zero e modo duração lê `intervalo_duracao_min`. A guarda usa esse juiz e mede a jornada bruta pelas pontas de `marcos_do_dia`. Julga os dias trabalháveis e inclui `Padrão` uma vez quando usado. Em 12x36 e 24x48, considera que qualquer dia da semana pode receber um plantão. `app/ponto/juiz_batida.py:136` · `app/escala/models.py:599`

O quadro exibe o cadastro semanal ilegível como erro do tipo. A dispensa por `intervalo_indenizavel` continua restrita ao piso de 60, com o corte `INTERVALO-ABAIXO-SIMPLES-1112-1615` citado na guarda. As fixtures da c14 ficaram nos valores da base da volta. `app/escala/models.py:584` · `app/escala/models.py:610` · `app/relatorios/pendencias.py:143` · `app/escala/tests/test_hpd_art71.py:23` · `app/escala/tests/test_intervalo_modo_hpd.py:19` · `app/ponto/tests/test_motor_escala_marcos_do_dia.py:16`

### Leitores com dia

- **Guarda de `TipoEscala`** é a única chamada de produção que agora passa dia ao juiz público. Na segunda fixa do teste, ela recebe 15 min do HPD, o save recusa e o quadro exibe `Seg, 15, 60`. `app/escala/models.py:633` · `app/escala/tests/test_hpd_art71.py:28` · `app/escala/tests/test_hpd_art71.py:38`
- **`periodos_do_dia`, no DNA livre**, passa `celula.data` à leitura histórica do template, extraída do corpo da base. O teste mantém 90 min na sexta e 60 min no sábado, mesmo com HPD de 15 min no sábado. A chamada pública sem dia também usa esse corpo histórico, com a mesma consulta, valor e fonte. `app/ponto/juiz_batida.py:143` · `app/ponto/juiz_batida.py:159` · `app/ponto/juiz_batida.py:419` · `app/ponto/tests/test_o62_pausa_sem_marco_no_dia.py:157` · `app/ponto/tests/test_o62_pausa_sem_marco_no_dia.py:231`

A sonda em memória passou nos **33 casos** com a cura. Contra a base, a matriz datada falhou nas respostas esperadas e a regressão sem dia passou. A sonda usou os corpos do código com substitutos para Django e persistência. A suíte Django da cópia, a certificação do Code, o opus final e o efeito em produção ficam **[nao verificado]**. O Python local falhou ao importar `django.core`. `app/ponto/tests/test_o62_pausa_sem_marco_no_dia.py:188` · `app/ponto/tests/test_o62_pausa_sem_marco_no_dia.py:231` · `app/manage.py:10` · `app/docs/LEIS.md:147`

### Mutantes

Os quatro patches passaram em `git apply --check` na raiz da cópia. Cada um derrubou os testes indicados na sonda em memória. `app/ponto/juiz_batida.py:151` · `app/escala/models.py:599` · `app/escala/models.py:633`

**1. Aceitar a lista datada só quando há mais de um par.** Morre `test_save_recusa_override_de_9h_com_15min_de_pausa`. A segunda volta a receber 60 min e o save deixa de levantar `ValidationError`. O RED contra a base aparece no teste direto do juiz, pois a guarda antiga já recusava esse caso com a própria conta. `app/escala/tests/test_hpd_art71.py:28` · `app/ponto/tests/test_o62_pausa_sem_marco_no_dia.py:188`

```diff
diff --git a/app/ponto/juiz_batida.py b/app/ponto/juiz_batida.py
--- a/app/ponto/juiz_batida.py
+++ b/app/ponto/juiz_batida.py
@@ -151,6 +151,8 @@
     pausas = tipo_escala.pausas_do_dia(dia) or ()
     total = sum(((fim.hour * 60 + fim.minute) - (inicio.hour * 60 + inicio.minute)) % 1440
                 for inicio, fim in pausas)
+    if len(pausas) <= 1:
+        return _intervalo_do_template(tipo_escala, dia)
     if total:
         return total, 'janela declarada'
     return 0, 'sem intervalo declarado'
```

**2. Omitir o dia na guarda.** Morre `test_guarda_julga_a_segunda_em_dois_weekdays_do_relogio`. Com o relógio na segunda, o quadro mostra `Seg, 30, 60` e um `Padrão` indevido. Na quinta, a linha some. `app/escala/tests/test_hpd_art71.py:118`

```diff
diff --git a/app/escala/models.py b/app/escala/models.py
--- a/app/escala/models.py
+++ b/app/escala/models.py
@@ -630,7 +630,7 @@
             jornada = ((hf.hour * 60 + hf.minute) - (hi.hour * 60 + hi.minute)) % (24 * 60)
             if hi == hf:
                 jornada = 24 * 60
-            declarado, fonte = intervalo_cadastrado(self, data)
+            declarado, fonte = intervalo_cadastrado(self)
             if dia is None:
                 origem = 'duracao' if self._intervalo_livre() else fonte
                 onde = 'Intervalo (%s): ' % origem
```

**3. Julgar todos os HPDs e sempre incluir `Padrão`.** Morrem `test_save_personalizada_usa_duracao_ou_janela_do_hpd`, pela recusa indevida do padrão de 13 h, e `test_guarda_valida_a_forma_e_so_julga_o_piso_do_hpd_trabalhavel`, pela ocorrência indevida na folga de terça. `app/escala/tests/test_hpd_art71.py:47` · `app/escala/tests/test_hpd_art71.py:132`

```diff
diff --git a/app/escala/models.py b/app/escala/models.py
--- a/app/escala/models.py
+++ b/app/escala/models.py
@@ -597,40 +597,31 @@
             raise ValidationError(mensagem)
 
     def _intervalos_para_validar(self, incluir_padrao):
-        from django.core.exceptions import ValidationError
+        from copy import copy
         from ponto.juiz_batida import intervalo_cadastrado
 
         self._validar_forma_horarios_por_dia()
         segunda = datetime.date(2026, 12, 7)
         datas = []
-        data_padrao = None
         for dia in range(7):
             data = segunda + datetime.timedelta(days=dia)
-            try:
-                trabalha = self.eh_dia_trabalho(data)
-            except ValueError as erro:
-                raise ValidationError(
-                    'Escala semanal: dias_trabalho_semana inválido (%r). Use 0=Seg..6=Dom.'
-                    % self.dias_trabalho_semana
-                ) from erro
-            # Em 12x36/24x48 a fase é do vínculo. Qualquer weekday pode receber um plantão.
-            if trabalha is False or (trabalha is None and self.tipo_ciclo not in self.CICLICOS):
-                continue
             if self._override_do_dia(data):
                 datas.append((str(dia), data))
-            elif incluir_padrao and data_padrao is None:
-                data_padrao = data
-        if data_padrao is not None:
-            datas.append((None, data_padrao))
+        if incluir_padrao:
+            datas.append((None, segunda))
 
         for dia, data in datas:
-            hi, hf, _, _ = self.marcos_do_dia(data)
+            tipo = self
+            if dia is None:
+                tipo = copy(self)
+                tipo.horarios_por_dia = None
+            hi, hf, _, _ = tipo.marcos_do_dia(data)
             if not (hi and hf):
                 continue
             jornada = ((hf.hour * 60 + hf.minute) - (hi.hour * 60 + hi.minute)) % (24 * 60)
             if hi == hf:
                 jornada = 24 * 60
-            declarado, fonte = intervalo_cadastrado(self, data)
+            declarado, fonte = intervalo_cadastrado(tipo, data)
             if dia is None:
                 origem = 'duracao' if self._intervalo_livre() else fonte
                 onde = 'Intervalo (%s): ' % origem
```

**4. Herdar a janela escalar quando o override fixo fica vazio.** Morre `test_save_fixo_sem_pausa_aceita_4h_e_recusa_5h_mesmo_se_indenizavel`. O turno de 5 h herda 60 min e passa indevidamente no save. `app/escala/tests/test_intervalo_piso_art71_cadastro.py:75`

```diff
diff --git a/app/ponto/juiz_batida.py b/app/ponto/juiz_batida.py
--- a/app/ponto/juiz_batida.py
+++ b/app/ponto/juiz_batida.py
@@ -153,6 +153,8 @@
                 for inicio, fim in pausas)
     if total:
         return total, 'janela declarada'
+    if not pausas:
+        return _intervalo_do_template(tipo_escala, dia)
     return 0, 'sem intervalo declarado'
 
 
```

## 12/12 13:00 · sessao a53ca349b0a8 · FOLHA-ONLINE-DEFASAGEM-DO-GRAVADO · leitura · origem=Code

RESUMO: bloqueia 1 | proximo: decidir se a origem comum esgotada deve impedir a entrega da mesma foto | onde: app/chamados/reconciliador.py:1824

### 1. Quando a absolvição é síncrona

**Há um corte para a batida que acende todos os marcos da cobrança.** O **O261-E-F1-LAMPADA-COBRADO** manda `lavrar → E2 → reconciliar` no próprio julgamento. O teste `F1EventoLampadaTest.test_RED_evento_marcos_acendem_e_o_chamado_fecha_sem_terminal_com_viva` cita esse corte e exige que `registrar_batida` já devolva o chamado fechado, sem escrita terminal com pergunta viva. O teste verifica a vitalidade pelo C6. A asserção literal de `celula_absolveu` no retorno da batida está no teste da batida aprovada, antes de `validar_pergunta`. `app/docs/PROMPTS.md:1691` · `app/chamados/tests/test_o261e_f1_porta_encerramento.py:434` · `app/chamados/tests/test_o261e_f1_porta_encerramento.py:486` · `app/chamados/tests/test_e4c_f5_a1c_passagem_da_ausencia.py:283`

**Para toda lavra comum, nenhuma regra localizada fixa os dois efeitos no mesmo ato.** A O261 e a LEI-AKITA 2 fixam a autoridade e a precedência da célula. O teste `test_MORDE_a_celula_que_ABSOLVE_assina_com_o_PROPRIO_nome` cita essa lei e chama o reconciliador depois de montar a célula já lavrada. O selo do item 6c também chama o retratador separadamente. Já o selo JUIZ-VARREDURA-3 cita a seção 4a e o O-OUTBOX e exige `celula_absolveu` depois do consumo. Assim, o “na hora” da 4a tem um caso síncrono explícito e um caminho pelo consumidor igualmente explícito. `app/docs/PROMPTS.md:1184` · `app/docs/LEIS.md:60` · `.claude/skills/crons-e-tabuleiro/SKILL.md:11` · `app/chamados/tests/test_o261_lavra_le_a_lampada.py:172` · `app/chamados/tests/test_selo_celula_absolve_o_chamado.py:1` · `app/chamados/tests/test_selo_celula_absolve_o_chamado.py:68` · `app/chamados/tests/test_jv3_reconciliar_vira_vigia.py:3` · `app/chamados/tests/test_jv3_reconciliar_vira_vigia.py:158`

### 2. O que a lei exige do diagnóstico

**Nenhuma lei localizada exige identificar a origem esgotada da lavra comum no erro do evento seguinte ou submetê-la à unidade.** O O-OUTBOX exige o `INSERT` no mesmo `atomic` da lavra e consumo idempotente. A L-060 exige vigia e alarme, e a L-061 manda o consumidor ler a célula. A exigência específica vem do **item 1 da c84**. Seu RED vai além de visibilidade. Ele exige que o evento seguinte da mesma foto fique pendente, receba `origem=<pk> esgotada` e deixe o chamado aberto. O C20 cita 4a e O-OUTBOX, mas verifica o fecho após `_consumir()`. O `True` literal é a asserção acrescentada no diff da c84. `app/docs/CORTES.md:491` · `app/docs/CORTES.md:502` · `app/docs/LEIS.md:94` · `app/ponto/tests/test_folha_online_defasagem.py:189` · `app/chamados/tests/test_c20_juiz3_outbox.py:3` · `app/chamados/tests/test_c20_juiz3_outbox.py:286`

### 3. Menor desenho

**Para reação síncrona e visibilidade operacional, os dados atuais bastam.** Restaurar `publicacao=frota is not None or em_unidade` na porta e usar `filtro_evento_morto()` para o diagnóstico da fila. O comando já mostra o total. Se precisar identificar a linha, o mesmo comando pode mostrar ID, célula, dia e erro como **evento esgotado**. A admissão e a retenção causal da fila seguem lendo `True`. Ampliar esse filtro de retenção para todo evento da mesma foto daria poder de veto também aos despertares do recompute e das perguntas. `app/ponto/portas/celula.py:1332` · `app/chamados/reconciliador.py:88` · `app/chamados/reconciliador.py:1596` · `app/chamados/reconciliador.py:1824` · `app/chamados/management/commands/consumir_eventos_celula.py:74` · `app/ponto/nucleo.py:97` · `app/chamados/models.py:3897`

**Para preservar também o veto causal da c84, os valores já gravados são insuficientes.** A lavra comum e a frota padrão podem gravar o mesmo JSON para a mesma foto, com `True`, `estrito=False` e `despachar=True`. O hash identifica a foto, e `origem_lavra` só aparece num pedido financeiro derivado. Liberar todo `True` fora da unidade alcançaria a frota e poderia encaminhar o efeito à entrega financeira que exige unidade. `app/escala/models.py:1872` · `app/ponto/portas/celula.py:135` · `app/ponto/portas/celula.py:1152` · `app/ponto/portas/celula.py:1184` · `app/ponto/portas/celula.py:1225` · `app/ponto/portas/celula.py:1245` · `app/chamados/reconciliador.py:106` · `app/chamados/reconciliador.py:127`

Se o veto causal for escolhido, o menor desenho exato **para eventos novos** é um terceiro valor na chave existente `politica_lavra.publicacao`. A porta já conhece `frota` e `em_unidade` ao escrever. Fora da unidade, `_origens_da_celula` leria só `True`. Dentro dela, a admissão e o diagnóstico do lote leriam `True` e o valor da lavra comum. `_vinculo_da_lavra` passaria a aceitar o novo valor. O custo é alterar o contrato do JSON, conferir a passagem das origens para o efeito financeiro e tratar conservadoramente os `True` antigos, cuja proveniência é ambígua. `app/ponto/portas/celula.py:1184` · `app/ponto/portas/celula.py:1338` · `app/chamados/reconciliador.py:72` · `app/chamados/reconciliador.py:127` · `app/chamados/reconciliador.py:1824` · `app/chamados/reconciliador.py:1924`

### 4. Desfazer só o item 1

Perde-se o nexo `origem=<pk> esgotada` no próximo evento da mesma foto e o veto que impedia esse evento de produzir efeitos. A origem continua gravada com seu erro próprio, entra no contador de mortos e pode disparar o alarme. A publicação de frota mantém a retenção já coberta por teste. Essa redução abandona a exigência local da c84 e é compatível com o contrato escrito do O-OUTBOX. Frequência, pessoas afetadas e efeito no gravado em produção **[nao verificado]**. `app/ponto/portas/celula.py:1321` · `app/chamados/reconciliador.py:1596` · `app/chamados/reconciliador.py:1824` · `app/chamados/management/commands/reconciliar_chamados.py:130` · `app/ponto/tests/test_folha_online_defasagem_c27_fila.py:571` · `app/docs/CORTES.md:502`

### 5. Veredito

**LACUNA REAL** sobre dar à origem comum esgotada poder de veto sobre a mesma foto. A **O261, a 4a e o Teto Temporal** fixam quem decide, a ordem no caso da batida e quando o fato está apto. O **O-OUTBOX** fixa a gravação e a entrega do evento. O **E4B-RECALCULO-FORA-DA-TRAVA**, substituído pelo **PACOTE-0612-1205**, trata do recálculo da regeneração. O desenho da **FOLHA** fixa guarda de competência e horizonte. **MENOS E MAIS** orienta o escopo, e a **L-117** disciplina a decisão em aberto. Nenhum deles prescreve esse veto. `app/docs/PROMPTS.md:1184` · `app/docs/PROMPTS.md:1691` · `.claude/skills/ponto-e-escala/SKILL.md:12` · `app/docs/CORTES.md:502` · `app/docs/PROMPTS.md:3572` · `app/docs/PROMPTS.md:3574` · `app/docs/PROMPTS.md:3630` · `app/docs/BACKLOG.md:2589` · `app/docs/CORTES.md:628` · `app/docs/LEIS.md:138`

- **Visibilidade pela fila.** Desfazer o item 1 é a menor opção. O custo é perder o diagnóstico causal e a retenção específica da lavra comum. `app/ponto/portas/celula.py:1338` · `app/chamados/reconciliador.py:1596` · `app/chamados/reconciliador.py:1824`
- **Visibilidade com retenção causal.** Distinguir as novas lavras comuns na chave existente preserva o veto no consumo e permite a reação síncrona fora dele. O custo é revisar os leitores do JSON e conviver com a ambiguidade dos eventos antigos. `app/ponto/portas/celula.py:1184` · `app/chamados/reconciliador.py:72` · `app/chamados/reconciliador.py:1824` · `app/chamados/reconciliador.py:1924`

Execução da suíte e comportamento das opções no ORM **[nao verificado]**. [nao verificado]

## 12/12 13:00 · sessao 9eb3a08aaada · - · - · origem=Ronald (tmux)

O corte **O261-E-F1-LAMPADA-COBRADO** fixa a sincronia no julgamento em que a batida acende o último marco da cobrança. Ele manda `lavrar → E2 → reconciliar`. O teste `F1EventoLampadaTest.test_RED_evento_marcos_acendem_e_o_chamado_fecha_sem_terminal_com_viva` cita esse corte e exige chamado terminal ao retornar de `registrar_batida`, sem pergunta viva numa escrita terminal. A asserção usa C6 para a vitalidade. O carimbo literal `celula_absolveu` imediatamente após a batida é coberto em outro teste, antes da validação. O corte foi estendido a `cobranca_indevida` com os marcos acesos no próprio julgamento. `app/docs/PROMPTS.md:1691` · `app/docs/PROMPTS.md:1696` · `app/chamados/tests/test_o261e_f1_porta_encerramento.py:434` · `app/chamados/tests/test_o261e_f1_porta_encerramento.py:486` · `app/chamados/tests/test_e4c_f5_a1c_passagem_da_ausencia.py:283`

A regra geral da O261 fixa a autoridade da célula e a precedência da sua assinatura dentro do reconciliador. O TETO TEMPORAL exige fato encerrado. Os respectivos testes chamam o reconciliador ou cada retratador separadamente da lavra. O teste do JUIZ-VARREDURA-3, sob 4a e O-OUTBOX, cobre expressamente o carimbo pelo consumidor e o C20 verifica o fecho após `_consumir()`. O corte geral do outbox manda que a transação grave o evento para o consumidor fora da pilha. Esses textos sustentam a exigência pontual acima, sem fixar sincronia para toda lavra comum nem a admissão de uma publicação pendente. `app/docs/CORTES.md:404` · `app/docs/CORTES.md:491` · `app/docs/CORTES.md:502` · `app/chamados/tests/test_o261_lavra_le_a_lampada.py:172` · `.claude/skills/ponto-e-escala/SKILL.md:12` · `app/chamados/tests/test_o261_e2_absolvicao_exige_fato_encerrado.py:70` · `app/chamados/tests/test_jv3_reconciliar_vira_vigia.py:3` · `app/chamados/tests/test_jv3_reconciliar_vira_vigia.py:158` · `app/chamados/tests/test_c20_juiz3_outbox.py:286`

Para visibilidade, a menor mudança usa o vigia dos eventos mortos e restitui a condição anterior de `publicacao` na escrita. O contador atual já inclui qualquer evento sem baixa que esgotou as tentativas. A ampliação pode exibir a origem e o erro da própria linha morta. Como os despertares auxiliares também gravam `False`, interpretar todos os mortos da mesma foto como veto ampliaria a guarda. A perda do recuo é o diagnóstico causal no novo evento da mesma foto e a retenção dessa segunda entrega, ambos exigidos pelo RED da c84. `app/ponto/portas/celula.py:1172` · `app/ponto/portas/celula.py:1338` · `app/chamados/reconciliador.py:1596` · `app/chamados/reconciliador.py:1824` · `app/chamados/management/commands/consumir_eventos_celula.py:74` · `app/ponto/tests/test_folha_online_defasagem.py:189`

A política da lavra comum c84 coincide com a da frota padrão para a mesma foto. Abrir a guarda usando `estrito=False`, `despachar=True` ou ausência de pedido financeiro alcançaria as duas. Admitir o conjunto como está também muda o efeito mensal, porque `_efeito_da_lavra` recebe todas as origens. O corte de recálculo da regeneração de `PROMPTS.md:3572` foi substituído expressamente em `:3574`. O sucessor trata da entrega financeira e da trava de empresa, sem decidir a retenção do fio da lavra comum. `app/ponto/portas/celula.py:1182` · `app/ponto/portas/celula.py:1318` · `app/ponto/portas/celula.py:1341` · `app/escala/models.py:1872` · `app/chamados/reconciliador.py:106` · `app/chamados/reconciliador.py:126` · `app/chamados/reconciliador.py:1934` · `app/docs/PROMPTS.md:3572` · `app/docs/PROMPTS.md:3574`

## 12/12 12:59 · sessao 8e95f492aa0f · - · - · origem=Ronald (tmux)

**Menor desenho com os dados atuais.** Restaurar `publicacao=frota is not None or em_unidade` em `app/ponto/portas/celula.py:1341`. A guarda e o efeito financeiro continuam lendo `True` em `app/chamados/reconciliador.py:72`, `:102`, `:106` e `:127`. A fila conserva o erro original de cada evento e o contador de mortos já lê todos os eventos esgotados, inclusive `False`. Se for preciso detalhar a saída, o comando existente pode mostrar ID, célula, dia e erro usando `filtro_evento_morto()`, com o rótulo **evento esgotado**. Isso dá visibilidade sem atribuir causalidade ao evento errado. `app/chamados/reconciliador.py:1596` · `app/chamados/reconciliador.py:1895` · `app/chamados/management/commands/consumir_eventos_celula.py:74` · `app/ponto/tests/test_o_outbox_celula.py:580`

**Limite dessa opção.** A origem da lavra comum deixa de bloquear a entrega por outro evento da mesma foto e de aparecer no erro do outro evento como `origem=N esgotada`. Isso é exatamente o que o selo alterado na c84 exige. O guardião do lote deve seguir discriminando `True`, pois remover o predicado incluiria também despertares esgotados que compartilham a identidade da foto e poderia bloquear indevidamente a entrega. `app/chamados/reconciliador.py:94` · `app/chamados/reconciliador.py:1820` · `app/ponto/tests/test_folha_online_defasagem.py:189` · `app/chamados/models.py:3897` · `app/ponto/nucleo.py:97`

**Colisão demonstrável do dado.** A frota e a unidade existem em memória no momento da escrita. Na c84 uma lavra comum e uma lavra em frota com opções padrão gravam o mesmo JSON para a mesma foto, inclusive `estrito=False`, `despachar=True` e `publicacao=True`. O hash é da foto, os relógios são do fato/da fila e não codificam o chamador. O `tipo='relavra'` com `origem_lavra` aparece apenas em pedido financeiro derivado e eventual. Aceitar todos os `True` fora da unidade libera a frota e pode alcançar a entrega financeira que exige unidade. `app/ponto/portas/celula.py:113` · `app/ponto/portas/celula.py:128` · `app/ponto/portas/celula.py:1152` · `app/ponto/portas/celula.py:1184` · `app/ponto/portas/celula.py:1225` · `app/ponto/portas/celula.py:1245` · `app/ponto/portas/celula.py:1332` · `app/escala/models.py:1872` · `app/chamados/reconciliador.py:106` · `app/chamados/reconciliador.py:127`

**Se a retenção causal da lavra comum for obrigatória.** Um terceiro valor explícito na chave existente `politica_lavra.publicacao` distinguiria, para eventos futuros, lavra comum, publicação de frota/unidade e despertar. A admissão leria `True`, a retenção da fila leria as duas classes de lavra e `_vinculo_da_lavra` validaria os valores aceitos. Isso altera o contrato da chave e exige decidir o tratamento de eventos legados ambíguos, que a cópia não permite reclassificar. Incidência em produção [nao verificado]. `app/ponto/portas/celula.py:1184` · `app/chamados/reconciliador.py:88` · `app/chamados/reconciliador.py:1824` · `app/chamados/reconciliador.py:1924`

O selo C20 declara 4a e O-OUTBOX, faz a lavra, confirma a foto e só então manda consumir antes de verificar o fechamento. A linha da c84 que exige o literal `True` cobre uma representação, enquanto a obrigação descrita no corte é salvar o evento junto ao veredito e consumi-lo de modo idempotente. `app/chamados/tests/test_c20_juiz3_outbox.py:1` · `app/chamados/tests/test_c20_juiz3_outbox.py:286` · `app/chamados/tests/test_c20_juiz3_outbox.py:301` · `app/chamados/tests/test_c20_juiz3_outbox.py:303` · `app/docs/CORTES.md:502`

## 12/12 12:59 · sessao 59b31ad438b7 · - · - · origem=Ronald (tmux)

A exigência específica de identificar a origem esgotada da lavra comum vem do item 1 do brief c84 e do RED que usa `salvar_e_emitir` diretamente. O RED exige que a origem conserve o erro original e que o novo evento da mesma foto fique pendente com o PK da origem no diagnóstico, sem fechar o chamado nem emitir pedido financeiro. O teste anterior da frota também verifica que a foto A retida deixa a foto B entregar sem débito. `app/ponto/tests/test_folha_online_defasagem.py:189-212` · `app/ponto/tests/test_folha_online_defasagem_c27_fila.py:571-613`

Nenhuma lei escrita localizada exige essa atribuição por origem para a lavra comum ou sua admissão pela unidade. O **O-OUTBOX-CONTRATO-DE-ENTRADA** exige gravar o evento no mesmo `atomic` da lavra e prevê consumidor idempotente. A **L-060** exige vigia, a **L-061** manda ler a lâmpada e a **L-007** exige trilha dos atos críticos. O **DESENHO-FOLHA-E-DIA** trata de competência, horizonte e prova da frota. O **E4B-RECALCULO-FORA-DA-TRAVA** está expressamente substituído pelo **PACOTE-0612-1205**, que exige que o recálculo da regeneração nunca seja barrado em silêncio. O aval posterior libera a árvore que usa outbox para esse recálculo. `app/docs/CORTES.md:502` · `app/docs/LEIS.md:65` · `app/docs/LEIS.md:94-95` · `app/docs/PROMPTS.md:3572-3575` · `app/docs/PROMPTS.md:3591` · `app/docs/PROMPTS.md:3630`

A 4a diz que o evento carimba e julga na hora. O selo de ordem da batida cita a regra e verifica cartório antes do reconciliador. Nos selos de lastro que também citam a 4a, “no ato” inclui emitir evento pendente e conferir o fecho após o consumidor. O teste de retratação pela célula soberana cita o item 6c de Ronald, mas salva a lavra na fixture e chama o retratador separadamente. Esses testes fixam precedência, autoria e efeito, sem fixar os dois efeitos dentro do save comum. `.claude/skills/crons-e-tabuleiro/SKILL.md:11-15` · `app/ponto/tests/test_c3_ordem_dos_receivers_da_batida.py:83-91` · `app/ponto/tests/test_lastro_parte2_fecho_no_evento.py:1-6` · `app/ponto/tests/test_lastro_parte2_fecho_no_evento.py:79-83` · `app/ponto/tests/test_lastro_parte3_fecho_na_pergunta.py:24-26` · `app/ponto/tests/test_lastro_parte3_fecho_na_pergunta.py:111-121` · `app/chamados/tests/test_selo_celula_absolve_o_chamado.py:1-5` · `app/chamados/tests/test_selo_celula_absolve_o_chamado.py:68-81`

O menor encaixe que mantém a reação síncrona e dá visibilidade é restaurar a expressão c82 baseada em `frota`/`em_unidade` e ler foto, identidade, ausência de baixa e teto no diagnóstico da fila, independentemente de `publicacao`. A admissão continua usando `True`. Aceitar qualquer evento vinculado como **retenção** também daria poder de veto a despertares que gravam `False`, inclusive recompute e abertura de chamado. Liberar `True` fora da unidade pega a frota de opções padrão e ainda pode chegar à entrega financeira que exige unidade. `app/ponto/portas/celula.py:1184-1192` · `app/ponto/portas/celula.py:1332-1341` · `app/chamados/reconciliador.py:88-141` · `app/chamados/reconciliador.py:1596-1605` · `app/chamados/reconciliador.py:1814-1829` · `app/ponto/nucleo.py:97` · `app/chamados/models.py:1047` · `app/ponto/portas/celula.py:1225-1249`

Desfazer só o item 1 conserva a emissão atômica, o erro próprio do evento morto, o contador e o alarme. A perda é o nexo da origem comum esgotada com o próximo evento da mesma foto e o bloqueio desse próximo evento pela origem. Isso abandona a exigência local da c84 e não fere as leis escritas localizadas. Frequência, colaboradores e efeito no gravado em produção [nao verificado]. `app/ponto/portas/celula.py:1321-1341` · `app/chamados/reconciliador.py:94-103` · `app/chamados/reconciliador.py:1596-1605` · `app/chamados/reconciliador.py:1814-1829` · `app/chamados/management/commands/reconciliar_chamados.py:129-147` · `app/docs/CORTES.md:502` · `app/docs/CORTES.md:628`

**Lacuna real** quanto a fazer da origem comum esgotada um veto à entrega da mesma foto, e quanto à exigência de que os efeitos síncronos sejam do mesmo `atomic` da lavra comum. Como encaixe técnico, preservar a reação da c82 com diagnóstico independente custa revisar o universo de eventos do diagnóstico e provar que despertares não ganham veto. Retirar o item 1 custa a perda do nexo e da retenção específica da c84. A regra de conduta diferencia encaixe técnico da escolha de comportamento. `CLAUDE.md:174-184` · `.claude/skills/paradas-e-avais/SKILL.md:40-46` · `app/chamados/reconciliador.py:94-116` · `app/chamados/reconciliador.py:1814-1829`

## 12/12 12:57 · sessao 417aeb6d5abb · PAR-PELO-TURNO · construtor · origem=Code

RESUMO: vermelho | proximo: juntar a peça de produção, acertar o DSR por jornada e conferir suite e mutantes no Code | onde: app/ponto/tests/test_ramo2_heranca_vao.py:515

Gravei a peça p36 em nove arquivos de teste. Os asserts de P30 ainda reproduzem a perda da previsão de 20/11 no recorte estreito e o C9 indevido na folga. O teste de pausa batida com `False` ainda recebe zero de indenização. Suite com banco e certificação pelo Code e pelo opus ficam [nao verificado]. [P30](/home/ronald/wt-codex-par-pelo-turno-124324/app/ponto/tests/test_par_pelo_turno_p30.py:67) · [Pausa batida](/home/ronald/wt-codex-par-pelo-turno-124324/app/ponto/tests/test_intra_tolerancia.py:45) [nao verificado]

**DSR da herança.** Pela L-085, os dois pares de 240 min pertencem à mesma jornada. O previsto de 120 min é consumido uma vez. A HE é `240 + 240 − 120 = 360 min`, e o reflexo é `6 h ÷ 1 dia trabalhado × 1 repouso = 6 h`. A produção desconta o previsto por par e soma `(240 − 120) × 2 = 240 min`, dando as **4 h** reproduzidas nos dois subcasos. O defeito de cálculo está no motor, antes da soma do DSR. As **2 h** do teste também divergem da regra e corresponderiam a apenas 120 min de HE. Mantive a asserção original conforme a instrução para contas divergentes. [L-085](/home/ronald/wt-codex-par-pelo-turno-124324/app/docs/LEIS.md:117) · [Previsto por par](/home/ronald/wt-codex-par-pelo-turno-124324/app/ponto/motor_calculo_v2.py:3231) · [Reflexo semanal](/home/ronald/wt-codex-par-pelo-turno-124324/app/ponto/motor_calculo_v2.py:3014) · [Selo aberto](/home/ronald/wt-codex-par-pelo-turno-124324/app/ponto/tests/test_ramo2_heranca_vao.py:501) [nao verificado]

| Arquivo | Asserts e conta | Mutante que o selo cobre |
|---|---|---|
| [test_bateria_bo0611_05_ferias_desligado.py:165](/home/ronald/wt-codex-par-pelo-turno-124324/app/ponto/tests/test_bateria_bo0611_05_ferias_desligado.py:165) | F1 e F1s usam `[('depois', 120)]` nas duas cascas com janela ligada. `19:00 − 17:00 = 120 min`, com 8 h pagas e zero HE50/HE100. F1s conserva o 403 antes de plantar as marcas. | Suprimir no espelho a ponta julgada pelo motor, ou aceitar F1s pela API. [Espelho](/home/ronald/wt-codex-par-pelo-turno-124324/app/ponto/services/espelho.py:788) · [403](/home/ronald/wt-codex-par-pelo-turno-124324/app/ponto/tests/test_bateria_bo0611_05_ferias_desligado.py:572) |
| [test_par_pelo_turno_p30.py:67](/home/ronald/wt-codex-par-pelo-turno-124324/app/ponto/tests/test_par_pelo_turno_p30.py:67) | `00:30–07:00 = 390 min` em **20/11** nos dois recortes. Na folga de 21/11, `07:00–00:00 = 1.020 min` fecha sem C9. O controle do dia previsto conserva o teto de `720 + 240 = 960 min`. | Filtrar a previsão a partir de `data_ini` perde a véspera. Usar os marcos gerais para o C9 da folga reaplica o teto de 960 min. Esses asserts dependem das duas correções da outra peça. [Motor](/home/ronald/wt-codex-par-pelo-turno-124324/app/ponto/motor_calculo_v2.py:1002) · [Turnos](/home/ronald/wt-codex-par-pelo-turno-124324/app/ponto/turnos.py:1543) |
| [test_par_pelo_turno_p1.py:394](/home/ronald/wt-codex-par-pelo-turno-124324/app/ponto/tests/test_par_pelo_turno_p1.py:394) | Declara 20/11 com célula sem bordas. `22:00–02:00 = 240 min` em 20/11 e `06:00–11:00 = 300 min` em 21/11, no juiz e na apuração. | Fazer `_vespera` usar o template apesar da célula sem bordas move os 300 min para 20/11. [Turnos](/home/ronald/wt-codex-par-pelo-turno-124324/app/ponto/turnos.py:1275) |
| [test_col129_teto_vira_lista.py:209](/home/ronald/wt-codex-par-pelo-turno-124324/app/ponto/tests/test_col129_teto_vira_lista.py:209) | Os dois C9 exigem par fechado, `['ESTRUTURA']` e URL `None`. O vão é de 600 min e o teto é `240 + 240 = 480 min`. O caso novo acrescenta duas entradas sem saída, mantém a contagem par e exige `BATIDA` com URL de regularização. | Retirar o carimbo do par fechado derruba os C9. Retirar a decisão por batida solta devolve `ESTRUTURA` no caso novo. Retirar a rota `BATIDA` devolve URL `None`. [C9](/home/ronald/wt-codex-par-pelo-turno-124324/app/ponto/turnos.py:1574) · [Dono](/home/ronald/wt-codex-par-pelo-turno-124324/app/ponto/management/commands/e6_oraculo.py:104) · [Rota](/home/ronald/wt-codex-par-pelo-turno-124324/app/escala/services/cadastro_realidade.py:821) |
| [test_o280_bateria_da_lei.py:4841](/home/ronald/wt-codex-par-pelo-turno-124324/app/ponto/tests/test_o280_bateria_da_lei.py:4841) | B-P4c exige `18:30–18:30`, zero minutos e zero inversões. A releitura recebe `19:00–18:30` já publicado e exige 1 inversão, 0 relidos e os dois instantes no censo. | Retirar o limite pela saída no motor volta a entregar `19:00–18:30`. Retirar a guarda em `reler` produz 0 inversões e 1 relido. [Motor](/home/ronald/wt-codex-par-pelo-turno-124324/app/ponto/motor_calculo_v2.py:1891) · [Releitura](/home/ronald/wt-codex-par-pelo-turno-124324/app/ponto/calculador/periodo.py:701) | [nao verificado]
| [test_o10b_editar_dia_troca.py:170](/home/ronald/wt-codex-par-pelo-turno-124324/app/ponto/tests/test_o10b_editar_dia_troca.py:170) | G03 exige `(420 − 60) ÷ 52,5 = 6,857142857 h` de AN no `DiaPago` do dia assumido, com zero HE100 e zero folga trabalhada. Na folga de controle, `420 ÷ 52,5 = 8 h`. | Ignorar a pausa do DNA no cálculo do AN devolve 8 h no dia assumido. [Motor](/home/ronald/wt-codex-par-pelo-turno-124324/app/ponto/motor_calculo_v2.py:1121) |
| [test_par_pelo_turno_p5.py:73](/home/ronald/wt-codex-par-pelo-turno-124324/app/ponto/tests/test_par_pelo_turno_p5.py:73) | Ambos os motores exigem `840 − 60 = 780 min` trabalhados, com zero HE e zero intra indenizada. O C9 conserva vão 840 e teto `540 + 240 = 780 min`. | Suprimir a pré-assinalação volta a 840 min trabalhados nos dois motores. O C9 depende do juiz de turnos, e os 780 trabalhados dependem do motor de INTERVALO. [Turnos](/home/ronald/wt-codex-par-pelo-turno-124324/app/ponto/turnos.py:1567) · [Intervalo](/home/ronald/wt-codex-par-pelo-turno-124324/app/ponto/motor_calculo_v2.py:2098) |
| [test_feriado_um_juiz.py:507](/home/ronald/wt-codex-par-pelo-turno-124324/app/ponto/tests/test_feriado_um_juiz.py:507) | R3 exige `(0, 7.5)` e `(DIA, 0, 7.5)`. A janela deixa zero pagável, e o teto desconta os 30 min reais do previsto: `(480 − 30) ÷ 60 = 7,5 h`. A prova de recusa sem dono continua no teste. | Tirar do teto os minutos reais bloqueados pela janela devolve 8 h. [Motor](/home/ronald/wt-codex-par-pelo-turno-124324/app/ponto/motor_calculo_v2.py:1352) | [nao verificado]
| [test_intra_tolerancia.py:45](/home/ronald/wt-codex-par-pelo-turno-124324/app/ponto/tests/test_intra_tolerancia.py:45) | Com `False` e pausa batida, exige `(60, 15, 15)`. `60 − 45 = 15 min`, acima da tolerância de 10 min. | Condicionar a indenização da pausa batida a `indenizavel is True` devolve `(60, 15, 0)`. O assert depende da peça de INTERVALO. [Regra V2](/home/ronald/wt-codex-par-pelo-turno-124324/app/docs/BACKLOG.md:2863) · [Guarda atual](/home/ronald/wt-codex-par-pelo-turno-124324/app/ponto/motor_calculo_v2.py:2114) |

## 12/12 12:54 · sessao a6f76d34c1bf · FOLHA-ONLINE-DEFASAGEM-DO-GRAVADO · construtor · origem=Code

RESUMO: bloqueia 1 | proximo: Ronald decidir a admissão da lavra comum fora do outbox, Code conferir o RED da catraca | onde: chamados/reconciliador.py:106

Corrigi a família 4 na cópia. As famílias 1 a 3 ficam no mesmo ponto de decisão do item 1 da c84. O recorte em memória passou com **138 testes**. A suíte Django e o ORM ficam **[nao verificado]** porque `manage.py` parou no import de `django.core.management`. `chamados/reconciliador.py:1585` · `chamados/tests/test_os6_relogio_memoria.py:664` · `manage.py:11`

### Causas apuradas antes da edição

1. **Família 1 — item 1.** A lavra comum passou a gravar `publicacao=True`. O seletor passou a encontrar sua foto pendente, e a guarda exige uma unidade para qualquer publicação encontrada. Isso faz a pergunta pular o carimbo `celula_absolveu` e faz o chamado pular a retratação. No caminho que segue para as órfãs, a via mais fraca pode chegar primeiro. `ponto/portas/celula.py:1341` · `chamados/reconciliador.py:94` · `chamados/reconciliador.py:106` · `chamados/reconciliador.py:847` · `chamados/reconciliador.py:1296` · `chamados/reconciliador.py:2199`
2. **Família 2 — item 1.** A batida aprovada aciona o reconciliador sincronicamente e encontra a mesma guarda. O teste para em `(None, '')` no carimbo da batida, antes de chamar `validar_pergunta`. A perda de uma assinatura já gravada fica **[nao verificado]**. `ponto/signals.py:233` · `chamados/reconciliador.py:847` · `chamados/tests/test_e4c_f5_a1c_passagem_da_ausencia.py:283` · `chamados/tests/test_e4c_f5_a1c_passagem_da_ausencia.py:293`
3. **Família 3 — item 1.** Os quatro POSTs passam pelo mesmo reconciliador antes de emitir a disputa. Quando E2 carimba o último fio e C7 permite o fecho, a emissão seguinte pode abrir uma nova disputa e um novo chamado. Quando a admissão pula E2, a emissão reaproveita a disputa aberta, mas continua gerando perguntas por episódio. Isso explica a queda nas contagens de disputas e chamados com a contagem de perguntas preservada. O teste mede o estado ao fim dos quatro POSTs. A batida exata de cada fechamento em F1/F2 fica **[nao verificado]**. `ponto/tests/test_bateria_bo0611_05_ferias_desligado.py:546` · `api/views.py:757` · `api/views_core.py:746` · `chamados/reconciliador.py:847` · `chamados/reconciliador.py:871` · `chamados/services/disputa_emissao.py:541` · `chamados/services/disputa_emissao.py:689`
4. **Família 4 — item 3.** A troca da consulta direta por `eventos_pendentes()` ocultou a raiz `EventoCelula` para a análise AST. A catraca passou a registrar `?eventos_pendentes`. Mantive o seletor comum e coloquei `select_for_update()` nele, sobre a consulta de `EventoCelula`. O consumidor pede a trava depois de identificar os eventos prontos. `chamados/tests/test_e1_v7_catracas.py:111` · `chamados/tests/test_e1_v7_catracas.py:390` · `chamados/reconciliador.py:1585` · `chamados/reconciliador.py:1796`

### Decisão pendente

Isolei o item 1 em memória com a porta e a guarda reais. Antes do item 1, a lavra comum era admitida fora da unidade e sua origem esgotada ficava invisível ao diagnóstico. Na c84, a mesma lavra é barrada fora da unidade e aparece no diagnóstico no teto. A publicação comum e uma publicação de frota com opções padrão gravam a mesma política para a mesma foto. Voltar a `False` perde a proteção no teto. Liberar publicações pendentes indistintamente alcança também a frota. `ponto/portas/celula.py:1184` · `ponto/portas/celula.py:1341` · `chamados/reconciliador.py:94` · `chamados/reconciliador.py:106` · `ponto/tests/test_folha_online_defasagem.py:189`

A **O261** dá precedência à célula no carimbo. O **O-OUTBOX-CONTRATO-DE-ENTRADA** exige a publicação atômica, e **E4B-RECALCULO-FORA-DA-TRAVA-0612-1200** manda a entrega financeira da regeneração pelo outbox. Esses cortes deixam em aberto se a lavra comum pendente pode produzir o efeito sincrônico enquanto a fila conserva a prova e o diagnóstico. Pela **L-117** e pelo corte **MENOS E MAIS** do brief, essa distinção pede decisão do Ronald. Mantive o item 1 como está. `docs/PROMPTS.md:1184` · `docs/CORTES.md:502` · `docs/PROMPTS.md:3572` · `docs/LEIS.md:138` · `chamados/reconciliador.py:106`

### RED da catraca

O mutante abaixo passou em `git apply --check` a partir da raiz do repositório. Em memória, a catraca voltou a apontar `?eventos_pendentes`, e o selo do relógio acusou a ausência da releitura com `travar=True`. Os dois labels para o Code são estes. `chamados/tests/test_e1_v7_catracas.py:390` · `chamados/tests/test_os6_relogio_memoria.py:664`

```text
chamados.tests.test_e1_v7_catracas.CatracaTravaTest.test_zero_trava_fora_de_trava_na_ordem
chamados.tests.test_os6_relogio_memoria.OutboxRelogioTest.test_RED_evento_chegado_na_primeira_consulta_entra_no_lote_com_seu_instante
```

```diff
diff --git a/app/chamados/reconciliador.py b/app/chamados/reconciliador.py
--- a/app/chamados/reconciliador.py
+++ b/app/chamados/reconciliador.py
@@ -1582,14 +1582,10 @@ def consumidor_exclusivo():
     return _cm()
 
 
-def eventos_pendentes(*, using=None, travar=False):
+def eventos_pendentes(*, using=None):
     """Os eventos VIVOS na fila: nao processados e com tentativas sobrando."""
     from escala.models import EventoCelula
-    eventos = EventoCelula.objects
-    if using is not None:
-        eventos = eventos.using(using)
-    if travar:
-        eventos = eventos.select_for_update()
+    eventos = EventoCelula.objects if using is None else EventoCelula.objects.using(using)
     return eventos.filter(processado_em__isnull=True, tentativas__lt=MAX_TENTATIVAS_EVENTO)
 
 
@@ -1800,7 +1796,7 @@ def _consumir_unidade_celula(colab_id, selecionados, agora, out, using, lidos):
                 # O financeiro preserva a ordem de travas do mensal. A unidade de chamados só trava eventos prontos.
                 prontos = [e.pk for e in fila.exclude(pk__in=lidos - selecionados_ids)
                            if e.recalculado_em is not None or _pedido_financeiro(e) is None]
-                lote = list(eventos_pendentes(using=using, travar=True).filter(pk__in=prontos).order_by('pk'))
+                lote = list(fila.filter(pk__in=prontos).order_by('pk').select_for_update())
                 if not lote:
                     return False
                 ids_da_unidade = [e.pk for e in lote]
```

O seletor também atende à leitura inicial e ao diagnóstico do consumidor, aos comandos de consumo e reconciliação, e aos vigias de idade, absolvição, órfãs e lastro. Esses leitores usam o padrão `travar=False`. `chamados/reconciliador.py:1611` · `chamados/reconciliador.py:1623` · `chamados/reconciliador.py:1645` · `chamados/reconciliador.py:1693` · `chamados/reconciliador.py:1895` · `chamados/management/commands/consumir_eventos_celula.py:73` · `chamados/management/commands/reconciliar_chamados.py:70` · `ponto/services/lastro.py:471`

## 12/12 12:54 · sessao d61f094adb19 · PAR-PELO-TURNO · construtor · origem=Code

RESUMO: verde | proximo: Code conferir a suíte, os REDs e os mutantes, seguido do opus verificador | onde: app/ponto/tests/test_par_pelo_turno_p36.py:12

Os **6 testes novos e 6 controles passaram em memória**, com dublês de infraestrutura Django. Na base, os 6 testes novos falharam por asserção, em 11 casos contando os subtestes. Os 7 mutantes abaixo passaram em `git apply --check` na raiz da cópia e falharam nas asserções indicadas quando executados em memória. O diff tem os dois arquivos de produção e um arquivo de teste novo. Suíte completa, DIFF em sombra e efeito em folha real **[nao verificado]**. `app/ponto/turnos.py:1220` · `app/ponto/motor_calculo_v2.py:991` · `app/ponto/tests/test_par_pelo_turno_p36.py:12`

### Curas e REDs

| Cura | Cadastro, batidas e resultado medido |
|---|---|
| **1. Bordas do dia** | Cadastro **07:00–19:00**, com mapa que declara só **20/11**. Na folga de **21/11**, o par **07:00–00:00** permanece fechado com **1.020 min** e perde o C9 de **1.020 contra 960**. O par **00:00–08:00** conserva **480 min** e perde o aviso L-084. Com `None`, o pareador consulta as bordas gerais. A mesma consulta de bordas alimenta o fecho posicional. `app/ponto/tests/test_par_pelo_turno_p36.py:13` · `app/ponto/turnos.py:1220` · `app/ponto/turnos.py:1499` · `app/ponto/turnos.py:1542` |
| **2. Véspera prevista** | Cadastro **19:00–07:00** em **20/11**, sem célula. As batidas **00:30 E / 07:00 S** de **21/11** dão **390 min brutos em 20/11** nas duas consultas. Na base, a consulta iniciada em 21/11 atribuía os 390 min a 21/11. O mensal usa o dia julgado para aplicar o corte da competência, e o fechamento também consulta essa porta na virada de vínculo. `app/ponto/tests/test_par_pelo_turno_p36.py:27` · `app/ponto/motor_calculo_v2.py:1035` · `app/ponto/motor_calculo_v2.py:2839` · `app/ponto/services/fechamento.py:373` |
| **3. Entrada efetiva** | Cadastro **07:00–19:00**, janela com teto de **60 min**, batidas **05:00 / 06:00 / 06:30 / 19:00**. O primeiro fragmento termina às **06:00**, com **60 min fora da janela e zero efetivos**. O aviso passa de **60 para 120 min**. O ensaio fecha com **720 min trabalhados, zero de pausa descontada, 60 de intra indenizada e zero HE**. `_janela_do_par` lê o recorte. O espelho e Cadastro x Realidade leem o relato publicado. `app/ponto/tests/test_par_pelo_turno_p36.py:67` · `app/ponto/motor_calculo_v2.py:1916` · `app/ponto/motor_calculo_v2.py:2003` · `app/ponto/services/espelho.py:1302` · `app/escala/services/cadastro_realidade.py:446` |
| **4. Intervalo** | Com flag `False`, cadastro de **60 min** e batidas **07:00 / 11:00 / 11:45 / 19:00**, são **45 min de pausa, 15 suprimidos e 15 indenizados**, ante zero indenizado na base. O ensaio cobre 12x36, Comercial e Partido com e sem C9. Com apenas **07:00 / 19:00** e cadastro de **60 min por duração**, `False` dá **660 trabalhados, 60 descontados e zero indenizado**. `True` dá **720 trabalhados, zero descontado e 60 indenizados**. A duração declarada entra na conta sem atribuir horário à pausa. O calculador lê o desconto publicado, e o fechamento lê a rubrica de intra indenizada. `app/ponto/tests/test_par_pelo_turno_p36.py:93` · `app/ponto/tests/test_par_pelo_turno_p36.py:114` · `app/ponto/motor_calculo_v2.py:2128` · `app/ponto/calculador/periodo.py:746` · `app/ponto/services/fechamento.py:1254` |

### Chamadores com mapa

- **`_turnos_do_colab_puro`** recebia só o DNA histórico. Agora, para uma data sem célula, usa os marcos do vínculo escolhido por `vinculo_do_dia` quando `eh_dia_trabalho` confirma a previsão. A carga histórica fornece as folgas em lote. O ensaio conserva o C9 de **1.020 contra 960** e atribui os **390 min** noturnos à véspera prevista. `turnos_do_colab`, `dia_das_batidas` e a lista de teto leem esse histórico. `app/ponto/turnos.py:1959` · `app/ponto/turnos.py:2032` · `app/ponto/turnos.py:3145` · `app/ponto/turnos.py:3335` · `app/ponto/services/teto_na_lista.py:53` · `app/ponto/tests/test_par_pelo_turno_p36.py:39`
- **`turnos_via_autoridade`** também passava só DNA. Agora inclui os dias previstos do motor e, quando a lista de previsões está ausente, consulta o vínculo vigente para as datas candidatas. O ensaio confirma os mesmos valores de C9 e véspera nessa porta. A montagem de períodos, o vigia e o comando de corte leem seu resultado. `app/ponto/motor_calculo_v2.py:546` · `app/ponto/motor_calculo_v2.py:991` · `app/ponto/motor_calculo_v2.py:606` · `app/ponto/management/commands/vigiar_motor_autoridade.py:65` · `app/ponto/management/commands/aplicar_09_corte_b.py:143` · `app/ponto/tests/test_par_pelo_turno_p36.py:39`
- **`_turnos_do_juiz`** já alimentava os previstos do recorte. Agora inclui `data_ini - 1`. **`turnos_de_batidas`** repassa o mapa recebido. As chamadas de produção do propositor usam a porta sem mapa, com as bordas gerais. `app/ponto/motor_calculo_v2.py:1035` · `app/ponto/turnos.py:1580` · `app/ponto/turnos.py:1638` · `app/escala/services/propositor.py:117` · `app/escala/services/propositor.py:152` · `app/escala/services/propositor.py:522`

### Como os chamadores reconhecem pausa batida

A cópia tem **seis sítios de chamada em quatro métodos**. O gozo é medido à parte da existência da batida. `app/ponto/turnos.py:447` · `app/ponto/turnos.py:762` · `app/ponto/motor_calculo_v2.py:2128`

| Sítio | Evidência de pausa |
|---|---|
| 12x36, ramo sem intervalo no par | O publicador consulta o registro do dia julgado, preenchido pelo fecho posicional ou pelos pares marcados pelo pareador. `app/ponto/motor_calculo_v2.py:2134` · `app/ponto/motor_calculo_v2.py:2691` · `app/ponto/motor_calculo_v2.py:3213` |
| 12x36, ramo com intervalo no par | A lista de intervalos recebida antes do recorte prova a marcação. `app/ponto/motor_calculo_v2.py:3194` · `app/ponto/motor_calculo_v2.py:3218` |
| Partido, par único com C9 | `intervalos` e `vaos_sem_gozo` trazem os pares reconhecidos pelo juiz, inclusive abaixo do piso. O publicador também dispõe do registro do dia. `app/ponto/motor_calculo_v2.py:2697` · `app/ponto/motor_calculo_v2.py:3331` |
| Partido, entre períodos | As duas pontas pertencem ao mesmo turno e o par consta em `_pares_marcados`. `intervalos_do_turno` fornece os minutos de gozo. `app/ponto/motor_calculo_v2.py:3427` |
| Comercial, ramo sem intervalo no par | O publicador consulta o mesmo registro do dia julgado. `app/ponto/motor_calculo_v2.py:2134` · `app/ponto/motor_calculo_v2.py:3686` |
| Comercial, ramo com intervalo no par | A lista de intervalos anterior ao recorte prova a marcação. `app/ponto/motor_calculo_v2.py:3668` · `app/ponto/motor_calculo_v2.py:3690` |

### Mutantes

**M1 — devolver a borda geral para a chave ausente.** Morre `test_mapa_parcial_so_acusa_contra_bordas_do_dia_julgado`, com o C9 indevido no primeiro subteste e a L-084 indevida no segundo. `app/ponto/tests/test_par_pelo_turno_p36.py:13`

```diff
--- a/app/ponto/turnos.py
+++ b/app/ponto/turnos.py
@@ -1220,3 +1220,3 @@
     def _bordas_do_dia(dia):
-        return _bm_all if marcos_por_dia is None else marcos_por_dia.get(dia, ())
+        return _bm_all if marcos_por_dia is None else marcos_por_dia.get(dia, _bm_all)
 
```

**M1 histórico e M1 motor — retirar a alimentação dos previstos em cada porta.** Cada mutante mata os dois subtestes da respectiva porta em `test_portas_com_vinculo_alimentam_c9_e_vespera_previstos_sem_celula`. O par de 1.020 min perde o C9 e o de 390 min cai em 21/11. `app/ponto/tests/test_par_pelo_turno_p36.py:39`

```diff
--- a/app/ponto/turnos.py
+++ b/app/ponto/turnos.py
@@ -2032,7 +2032,2 @@
         _dono = _vinculo_do_dia(_cid, _d, escalas, celulas=_cel_por_chave)
-        tipo = getattr(_dono, 'tipo_escala', None)
-        marcos_do_dia = getattr(tipo, 'marcos_do_dia', None)
-        if (_d in candidatos and _d not in marcos and marcos_do_dia is not None
-                and _dono.eh_dia_trabalho(_d, celulas=_cel_por_chave, folgas=folgas) is True):
-            marcos[_d] = marcos_do_dia(_d)
         _dono_id = getattr(_dono, 'pk', None)
```

```diff
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -548,3 +548,3 @@
             _cid, min(_dias) - datetime.timedelta(days=1), max(_dias) + datetime.timedelta(days=1),
-            motor.escala, _vinculo, batidas,
+            None, _vinculo, batidas,
         )
```

**M2 — excluir a véspera do recorte de previsão.** Morre `test_vespera_prevista_sem_celula_entrega_390_min_nos_dois_recortes` na consulta iniciada em 21/11. `app/ponto/tests/test_par_pelo_turno_p36.py:27`

```diff
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -1034,3 +1034,3 @@
             fim = data_fim + datetime.timedelta(days=1)
-            vespera = data_ini - datetime.timedelta(days=1)
+            vespera = data_ini
             mpd = self._marcos_do_pareamento(
```

**M3 — publicar o aviso depois de limitar o recorte.** Morre `test_janela_recorta_60_min_e_avisa_120_min` porque o aviso volta a 60. `app/ponto/tests/test_par_pelo_turno_p36.py:90`

```diff
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -1922,2 +1922,5 @@
             return entrada, 0.0                             # dentro do piso: variacao normal de chegada
+        if saida is not None and marco > saida:
+            marco = saida
+            fora = (marco - entrada).total_seconds() / 60
         if _passou_teto:
@@ -1925,5 +1928,2 @@
                 j.dia, 'chegada fora da janela de HE', entrada, j.hi, fora)
-        if saida is not None and marco > saida:
-            marco = saida
-            fora = (marco - entrada).total_seconds() / 60
         return marco, fora
```

**M4 — condicionar também a pausa batida à flag.** Morrem os quatro subtestes de `test_pausa_batida_de_45_min_indeniza_15_com_flag_false`. A indenização cai de 15 para zero. `app/ponto/tests/test_par_pelo_turno_p36.py:93`

```diff
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -2134,3 +2134,4 @@
             pausa_batida |= dia in getattr(self, '_dias_com_pausa_batida', ())
-        indenizavel = pausa_batida
+        indenizavel = (pausa_batida and self._escala_do_calculo is not None
+                       and self._escala_do_calculo.intervalo_indenizavel)
         if not pausa_batida and self._escala_do_calculo is not None:
```

**M4 duração — retirar o desconto da pausa cadastrada só em minutos.** Morre `test_pausa_cadastrada_so_por_duracao_desconta_60_sem_batida` com `False`, que volta a 720 trabalhados e zero descontado. `app/ponto/tests/test_par_pelo_turno_p36.py:114`

```diff
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -2141,12 +2141,2 @@
                 desconto_base = self._intra_real(self._intervalos_na_janela(entrada, saida_base, pausas))
-                if devido is not None and not pausas:
-                    from ponto.juiz_batida import intervalo_cadastrado
-
-                    minutos, fonte = intervalo_cadastrado(
-                        self._escala_do_calculo, dia, vinculo=getattr(self, '_ec', None),
-                        celulas=self.celulas_alimentadas)
-                    if fonte == 'duracao declarada':
-                        # O cadastro informa minutos, sem localizar a pausa no relógio.
-                        desconto = min(minutos, max(0, (saida - entrada).total_seconds() / 60))
-                        desconto_base = min(desconto, max(0, (saida_base - entrada).total_seconds() / 60))
                 gozado = desconto if fim_do_gozo == saida else desconto_base
```

Os gabaritos antigos da peça de testes ainda esperam C9 com mapa que só declara o dia seguinte, 21/11 no recorte estreito, desconto zero para pausa cadastrada só por duração e indenização zero para 45 min batidos com `False`. Esses testes existentes ficaram intactos. `app/ponto/tests/test_par_pelo_turno_p17.py:26` · `app/ponto/tests/test_par_pelo_turno_p30.py:37` · `app/ponto/tests/test_par_pelo_turno_p30.py:73` · `app/ponto/tests/test_intra_tolerancia.py:45`

_12731 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
