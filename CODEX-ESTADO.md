# CODEX-ESTADO

> Ultima resposta processada: **10/12/2026 21:01** · publicado em **10/12/2026 21:05** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 10/12 21:01 · sessao 791315ca7c48 · HOOK-STOP-9G-1012-1335 · leitura · origem=Code

RESUMO: vermelho | bloqueia 2 | proximo: devolver ao chat para fechar o censo e integrar a porta do laudo do main | onde: bin/disjuntor.py:1092

### 1. Os sítios existem

| Sítio | Linha real em `a78af99f9` |
|---|---|
| B3 `_b3_le_arquivo` | `bin/disjuntor.py:964–992`. O `for bl in fh` está em `:974`. |
| B3 `_linhas` | `bin/disjuntor.py:463–471`. O B3 chama em `:796`. |
| `_cache_do_dia` | `bin/disjuntor.py:3926`. Abre em `:3936` e varre em `:3937`. |
| `gerar_sessao.py` | `bin/gerar_sessao.py:45–76`. Abre em `:48` e varre em `:49`. `bin/relato.sh:57` chama o leitor. O timer de cinco minutos está em `bin/hasner-relato.timer:6`. |
| `_cursor_le` | `bin/disjuntor.py:1065–1106`. |
| `_cursor_guarda` | `bin/disjuntor.py:1115–1135`. A condição que conserva a posição maior está em `:1125–1128`. |
| `_cursor_cod` | `bin/disjuntor.py:1039–1062`. |

### 2. Censo de leitores

| Leitor de transcript na cópia | Alcance da leitura |
|---|---|
| B3 `_veredito_e_obra` → `_linhas` | Sem teto. Pode encerrar cedo se o agente sai da regra do B3. `bin/disjuntor.py:463–471,787–799,1561–1565` |
| B3 `_veredito_incremental` → `_b3_le_arquivo` | Retoma posição própria e varre o restante sem teto. `bin/disjuntor.py:964–999,1565` |
| `agentes_sem_entrega` e `medir_b1` com estado | Cursor compartilhado, 128 MiB nominais por chamada. `bin/disjuntor.py:519–537,626–635,679,1035,1144–1156` |
| `medir_b1` sem estado | Mesmo mecanismo, com `1 << 62` e sem persistência. Na prática, leitura integral. `bin/disjuntor.py:617–631` |
| `ultima_fala`, usada também para inferir o modelo da sessão e a ausência do operador | Cauda nominal de 4 MiB, em leitor próprio. O `read()` lê até o EOF após o `seek`, inclusive bytes anexados nesse intervalo. `bin/disjuntor.py:2844–2857,3529–3533`, `bin/orcamento_contexto.py:95–104` |
| `_agentes_24h` | Cabeça de até 4 MiB por agente, em leitor próprio. `bin/disjuntor.py:4217–4241` |
| `_cache_do_dia` | Inteiro em fluxo por arquivo selecionado pelo mtime. Inclui sessões principais e subagentes. O filtro por dia é aplicado aos registros durante a varredura. `bin/disjuntor.py:3926–3957` |
| `gerar_sessao.acoes` | Inteiro em fluxo. A janela de horas filtra registros depois da leitura. `bin/gerar_sessao.py:33–35,45–76,79–99` |
| `orcamento_contexto.medir_contexto` e `inicio_do_transcript` | Cauda nominal de 4 MiB com `read()` até EOF para contexto. Cabeça com teto de 4 MiB para o início. São dois leitores próprios. `bin/orcamento_contexto.py:64–65,114–125,161–180` |
| `piso_do_ciclo` → `_varrer_pisos` | Cursor de 128 MiB nominais. Retorna `None` enquanto a leitura é parcial. `bin/orcamento_contexto.py:346–366` |
| `semear_pisos` → `_varrer_pisos(integral=True)` | CLI que seleciona arquivos por data e usa `1 << 62`, na prática integral. `bin/orcamento_contexto.py:348–352,378–395,487–489` |
| `hook_stop_fila1.py` | Delega conteúdo ao disjuntor e ao orçamento nos caminhos de agentes, piso, contexto, B3 e B4. `bin/hook_stop_fila1.py:1197–1208,1343–1351,1374,1624–1642,1769–1774` |
| Sessões Codex em `codex_limite_estado.py` | `ler_semanal` examina até 40 arquivos, cada um inteiro em fluxo. `leituras_semanais` e `tokens_por_papel` também varrem inteiros os arquivos selecionados. `bin/codex_limite_estado.py:99–124,131–160,185–213` |
| Sessões Codex em `gerar_codex_estado.py` | `respostas` carrega cada arquivo inteiro com `read_text()` antes de selecionar respostas finais. `bin/gerar_codex_estado.py:77–104,162–165` |
| Eventos JSONL do wrapper Codex | `grep -m1` procura o primeiro `thread_id` sem teto de bytes. O leitor de erros também pode varrer o arquivo até EOF. `bin/codex_pergunta.sh:995–1005,1144–1150,1169` |

O próprio cursor tem uma exceção ao teto. Quando a primeira linha do trecho excede o orçamento, `_cursor_le` chama `readline()` sem limite para terminá-la. Logo, encaminhar todos ao cursor atual ainda deixaria uma leitura potencialmente integral em uma chamada. **Divergência do item 2.** `bin/disjuntor.py:1030–1035,1077–1095`

`alarme_sessao_ociosa.py` e `retencao_disco.py` consultam metadados dos JSONL. Em `bin/tests/`, há leituras integrais de fixtures e uma prova que lê o JSONL inteiro da chamada Codex. Um grep que inclua selos precisa levar esses sítios em conta. `bin/alarme_sessao_ociosa.py:48–63`, `bin/retencao_disco.py:344–354`, `bin/tests/test_agente_no_modelo.sh:56–61`, `bin/tests/test_disjuntor.sh:185–190`, `bin/tests/test_orcamento_contexto.sh:83–88,540–543,616–621,690–692`, `bin/tests/test_b3_solta_sozinho.sh:1411–1417,1454–1464`, `bin/tests/prova_codex_pergunta_real.sh:214–230`

Os demais leitores de JSONL encontrados em `bin/` e `app/` leem registros operacionais. São integrais os de CPU, esperas de sombra, corridas de cron, eventos de esteira, histórico do vigia, lotes e registros de reversão de férias e ponto. A esteira inclusive carrega o arquivo inteiro antes de selecionar as últimas 200 linhas. `bin/cpu_prod.sh:49–57`, `bin/sombra_trava.sh:42–57`, `bin/crons_duracao.py:58–73`, `bin/placar_code.sh:518,534`, `app/core/management/commands/pipeline_placar.py:57–70`, `app/core/services/crons_quebrados.py:20–35`, `app/config/esteira.py:22–36`, `app/core/esteira_vigia.py:108–114,710–716`, `app/core/integrador_lote.py:223–239`, `app/ferias/management/commands/realinhar_concedidos_ferias.py:44–60`, `app/ponto/management/commands/rederivar_minutos_h06_comp11.py:220–222`

### 3. Identidade do código

`_b3_codigo` usa o SHA-256 do `disjuntor.py` inteiro, reduzido a 16 hexadecimais. `_cursor_cod` usa bytecode, nomes e constantes das funções recebidas, sem seguir referências como `_b3_registros`, `COPIA_RE` e `_iso`. Dá para usar a mesma regra de SHA do arquivo e manter o juiz `_b3_passo`. Para o piso, a identidade precisa abranger também `orcamento_contexto.py`, onde vivem as funções que interpretam os registros. Essa unificação cabe no código dos leitores. `bin/disjuntor.py:589–608,819–844,900–904,1011–1014,1039–1062`, `bin/orcamento_contexto.py:297–329,346–352`, `app/docs/PROMPTS.md:3604`

### 4. Truncamento e inode

O cursor grava `dev`, `ino`, `tam` e `pos`. `_b3_retoma` rejeita troca de dispositivo/inode, arquivo menor que o tamanho guardado e guarda de prefixo inválida. `_cursor_le` então começa do byte zero. A troca de inode também permite salvar a nova entrada. **No truncamento no mesmo inode, o reinício pode se perder**. `_cursor_guarda` conserva a posição antiga maior quando código, dispositivo e inode coincidem, mesmo que a entrada tenha acabado de ser rejeitada. A chamada seguinte pode reler o mesmo prefixo. `bin/disjuntor.py:935–961,1071–1075,1100–1102,1125–1128`

### 5. Achados 5–8 do laudo

- **Mutante b.** O ponto é `completo = not fh.read(1)` em `bin/disjuntor.py:1079–1081`. A sobrevivência consta no laudo transcrito e a execução é **[nao verificado]**. O selo do cursor cobre avanço, append e B1 com leitura parcial. A métrica dele é `rchar`, medida de leitura, distinta de RSS. `x_laudo_v3.md:7,11`, `bin/tests/test_leitura_transcript_com_teto.sh:45–55,104–154,175–203`
- **Regex.** O sentinela parcial vai na frente da lista. A regex captura `nao-sei` como ID e monta `agent-nao-sei.jsonl` sem conferir se o caminho existe. `bin/disjuntor.py:487,531–537`, `bin/hook_stop_fila1.py:1206–1208,1455–1460`
- **B1 parcial.** A saída `disparo=False`, `nao sei`, está em **`bin/disjuntor.py:634–635`**. `:637–638` é o caso sem cópia. A medição parcial atualiza `checado` e aguarda a janela de reavaliação. Um B1 já disparado é preservado. `bin/disjuntor.py:634–638,672–685`
- **Quem chama `python3 -`.** Na cópia auditada e no anexo, a autoria do processo específico é **[nao verificado]**. No main indicado, o RELATO atribui o processo de 14:03:19 ao Bash da própria sessão, que importou `disjuntor` e chamou `agentes_sem_entrega` sobre o transcript real. É uma atribuição registrada, com a execução **[nao verificado]**. `x_laudo_v3.md:10`, `0cf69a849:app/docs/RELATO.md:1236`

### 6. Contenção

- O Stop global tem `prlimit --as=4294967296`. A cerca do PreToolUse está em `~/cerca_hook.sh`, que aplica 4 GiB e devolve `2` se o Python sair com código diferente de `0` ou `2`. A cerca do slice está documentada no systemd com `MemoryHigh=10G` e `MemoryMax=11G`. `~/.claude/settings.json:14`, `~/cerca_hook.sh:2–6`, `app/docs/INFRA.md:20–24`
- A `.claude/settings.json` versionada, tanto na cópia quanto no main indicado, chama o Stop e o PreToolUse diretamente. O V3 registra os dois Stops sob `prlimit` e o PreToolUse sob `~/cerca_hook.sh`. A configuração efetivamente carregada é **[nao verificado]**. Os itens do V4 podem ser implementados nos leitores sem alterar os comandos de contenção. **Sem divergência no item 6 pelo critério pedido.** `.claude/settings.json:9,68`, `0cf69a849:.claude/settings.json:9,68`, `0cf69a849:app/docs/PROMPTS.md:3663`, `x_aval.txt:1`

### 7. PETREA e construtor

O diff previsto tem arquivos de ambas as classes. `bin/disjuntor.py` e `bin/hook_stop_fila1.py` estão na JUIZ-FECHADA. `bin/gerar_sessao.py` e `bin/orcamento_contexto.py` ficam na alçada do Codex quando tratados isoladamente. A cláusula manda **Opus construtor e Opus final completo** para o diff conjunto, porque ele toca PETREA. A vaga Opus do aval confere. `bin/codex_pergunta.sh:293–302`, `CLAUDE.md:239–249`, `x_aval.txt:1`

### 8. Integração com o main

`git merge-base --is-ancestor` devolveu `1`. A base comum é `0ebeb40bdf68c13957da729e50b2fda964e858aa`. O ensaio de merge em leitura marcou **dois arquivos alterados dos dois lados**, sem marcadores de conflito: `bin/disjuntor.py` e `bin/tests/test_disjuntor.sh`. O main trouxe a porta do laudo e o caso de teste com CWD neutro em `cf96c8a8f`. `0cf69a849:bin/disjuntor.py:2583–2653,3678–3680`, `0cf69a849:bin/tests/test_disjuntor.sh:38–42,1844–1851`

**Divergência do item 8.** Na integração, a porta do laudo traz mais um leitor sem teto, `_final_do_agente` → `_linhas`. Ele procura o primeiro registro `user` e pode varrer até EOF. A integração do V4 precisa incluir esse chamador e preservar a decisão sobre a obra do verificador final. `0cf69a849:bin/disjuntor.py:2583–2599,2649–2653`

**Veredito: DIVERGE nos itens 2 e 8.** O censo excede a lista do aval, o cursor ainda admite uma linha sem teto e o main acrescenta um leitor na porta do laudo. `x_aval.txt:1`, `bin/disjuntor.py:1092`, `bin/gerar_codex_estado.py:77–85`, `0cf69a849:bin/disjuntor.py:2583–2599`

## 10/12 20:50 · sessao eb7bb7c93b48 · FOLHA-ONLINE-DEFASAGEM-DO-GRAVADO · leitura · origem=Code

RESUMO: vermelho | proximo: decidir no chat o alcance do veto a exportadas | onde: app/ponto/tests/test_folha_online_defasagem_c2.py:157

**DIVERGE no item (2) do aval.** A fila assíncrona já existe e já chama o escritor canônico. A divergência é com a proibição literal de tocar competência exportada. O código protege a competência **guardada** e permite relavrar uma exportada fora da guarda. Há um teste que exige exatamente isso na edição de regime. (`app/config/crons.py:394`, `app/chamados/reconciliador.py:1650`, `app/ponto/services/fechamento.py:1909`, `app/ponto/tests/test_folha_online_defasagem_c2.py:157`)

### 1. O que roda dentro do POST e quanto custou

- **Template.** `wizard_salvar` chama `salvar_tipo`, que mede antes do `save` com `_medir_edicao_template` e `incluir_abertas=True`. Depois do `save`, a regeneração de células passadas e futuras entrega as competências tocadas ao mensal via `invalidar_mensal_da_frota`. No Django Admin, `save_model` chama `salvar_tipo_no_admin`, que também mede antes do `save`, com o recorte futuro. (`app/escala/views_wizard.py:95`, `app/escala/services/cadastro_tipo.py:309`, `app/escala/services/cadastro_tipo.py:388`, `app/escala/services/cadastro_tipo.py:401`, `app/escala/services/cadastro_tipo.py:415`, `app/escala/admin.py:11`, `app/escala/services/cadastro_tipo.py:428`, `app/ponto/portas/celula.py:122`)
- **Regime, régua sindical e convenção.** Os POSTs passam por `form_empresa` → `atualizar_empresa`, por `form_sindicato` e por `form_aplicacao` → serviço de convenção. Os três medem antes da escrita e chamam `recalcular_por_cadastro_da_empresa` depois. O serviço percorre os mensais do horizonte e registra o recálculo em `transaction.on_commit`, ainda no processamento do request. (`app/colaboradores/views.py:546`, `app/colaboradores/services/estrutura.py:18`, `app/core/views_config.py:327`, `app/core/views_config.py:408`, `app/core/services/aplicacao_convencao.py:100`, `app/core/services/aplicacao_convencao.py:130`, `app/core/services/aplicacao_convencao.py:169`, `app/ponto/services/fechamento.py:2294`, `app/ponto/services/fechamento.py:2317`)
- **Feriado.** `form_feriado` salva ou cria e `excluir_feriado` apaga. Os sinais `pre_save` e `pre_delete` executam `_medir_feriado`. Os sinais posteriores regeneram células futuras e chamam `recalcular_por_feriado` para hoje e passado. Em `post_save`, esse último passo depende de mudança de data ou abrangência geográfica. O recálculo mensal passa pelo mesmo `on_commit`. (`app/core/views_config.py:39`, `app/core/views_config.py:70`, `app/core/views_config.py:83`, `app/core/views_config.py:185`, `app/core/views_config.py:201`, `app/core/signals.py:38`, `app/core/signals.py:84`, `app/core/signals.py:97`, `app/core/signals.py:121`, `app/ponto/services/fechamento.py:2294`, `app/ponto/services/fechamento.py:2344`)

O laudo cita `sombra_c21/sombra.log` para **132,3 s** no template (N=40, com **120,8 s** em `medir_ato`), **430,2 s** no feriado nacional (N=578) e **252,8 s** no municipal (N=346). O cronômetro da sonda envolve `salvar_tipo` para template e somente o `pre_save` para feriado. A transação do ensaio sofre rollback, então esses tempos não incluem a execução dos callbacks pós-commit nem medem um POST HTTP completo. Log bruto e latência em produção **[nao verificado]**. (`x_laudo_c25.md:6`, anexo colado, `app/scripts/folha_c20_custo_e_diff.py:151`, `app/scripts/folha_c20_custo_e_diff.py:169`, `app/scripts/folha_c20_custo_e_diff.py:206`)

### 2. Fila existente e escritor único

O escritor canônico do gravado é `recalcular_fechamento_mes`. O **O-OUTBOX** já persiste `EventoCelula.pedido_recalculo`. O cron `consumir_eventos_celula`, configurado a cada minuto, consome esse pedido e chama o escritor diretamente. O encaixe existente cobre regeneração com cobrança e célula representativa. Os fluxos de frota auditados ainda chamam `recalcular_por_evento`, e há alvo de feriado sem vínculo reconhecido. Reaproveitar o consumidor preserva o escritor e pode dispensar cron, worker e juiz novos, mas exige ligar os produtores e cobrir os alvos do mensal que não passam pelo emissor de célula. Mover só a lavra deixaria a medição longa no POST. Ativação do cron no host **[nao verificado]**. (`app/ponto/services/fechamento.py:674`, `app/ponto/services/fechamento.py:1411`, `app/escala/models.py:1879`, `app/config/crons.py:394`, `app/chamados/reconciliador.py:1635`, `app/ponto/portas/celula.py:280`, `app/ponto/portas/celula.py:1093`, `app/ponto/services/cadastro_futuro.py:113`, `app/ponto/services/fechamento.py:2338`, `app/core/signals.py:72`)

### 3. Itens 2–4 do laudo

- **DIFF de frota incompleto, confirmado.** O relatório C21 exige exatamente template, nacional e municipal. Regime, régua e convenção têm medição no ato, mas ficam fora desse relatório e dos tempos apresentados. A leitura de frota cobre a janela corrente e a guardada. Os alvos extras só entram na lista de competências fora do relatório. O laudo lista `2/2026-11`, `2/2027-01`, `3/2026-11` e `4/2026-11` para template. Valores dessas competências **[nao verificado]**. (`app/ponto/services/fechamento.py:2329`, `app/scripts/folha_c20_custo_e_diff.py:87`, `app/scripts/folha_c20_juntar_diff.py:121`, `app/scripts/folha_c20_juntar_diff.py:150`, `x_laudo_c25.md:7`, anexo colado)
- **Nulo vira zero, confirmado em `diff_frota.py`.** `num(None)` dá `0.0` e `gravado.setdefault` preenche todos os campos com zero quando falta a linha do colaborador. Havendo HOJE e NOVO, `somar` calcula deriva e apply sobre essa base artificial. O consolidador C21 preserva os pares ausentes em seu próprio relatório. (`app/ponto/services/diff_frota.py:36`, `app/ponto/services/diff_frota.py:66`, `app/ponto/services/diff_frota.py:160`, `app/scripts/folha_c20_juntar_diff.py:50`)
- **LEI-AKITA.** O rótulo `padrao=n/a (medida)`, atribuído pelo laudo a `d3d327786`, é incompatível com o comportamento lido. Os caminhos persistem rubricas pelo escritor mensal. A regra reserva `n/a (medida)` a medição e exige que o commit da cura declare o padrão realizado. O corpo de `d3d327786`, seu diff exato e a ausência da linha em `608330adc` ficam **[nao verificado]**. A cópia é fornecida como arquivo da árvore, sem histórico Git para essa conferência. (`x_laudo_c25.md:9`, anexo colado, `CLAUDE.md:58`, `app/ponto/services/fechamento.py:1411`, `app/ponto/services/fechamento.py:2338`, `bin/codex_pergunta.sh:34`)

### 4. Exportada e decisão antes de executar

A `GUARDA_COMPETENCIA` tem uma entrada para **09/2026** e veta a escrita quando a empresa tem TXT vigente. O veto também protege o carimbo de invalidação. Fora da guarda, o mensal pode mudar sob a L-113 e emitir Pauta DP quando houver diferença. O teste de regime exige mudança em **11/2026 com TXT vigente** e preservação de **09/2026**. O laudo relata hash de 09 idêntico na sombra. Escrita efetiva em exportada em produção **[nao verificado]**. (`app/ponto/services/fechamento.py:39`, `app/ponto/services/fechamento.py:1909`, `app/ponto/services/fechamento.py:2038`, `app/ponto/services/fechamento.py:1527`, `app/ponto/tests/test_folha_online_defasagem_c2.py:157`, `x_laudo_c25.md:15`, anexo colado)

A decisão é se o aval veta **toda competência com TXT vigente** ou **somente a guardada**. Reusar a fila, por si só, conserva o comportamento atual do escritor. A conferência foi somente leitura e o relatório fica no chat. (`app/chamados/reconciliador.py:1650`, `app/ponto/services/fechamento.py:1909`, `bin/codex_pergunta.sh:899`)

## 10/12 20:50 · sessao d88eb912f5d8 · TOLERANCIA-SEM-LEITOR · leitura · origem=Code

RESUMO: bloqueia 1 | proximo: voltar ao chat pelo default civil da CCT | onde: app/ponto/motor_calculo_v2.py:2250

**Veredito: DIVERGE no item (2).** A chamada que parou o c4 pode receber o dia já julgado. A cópia c1+c2 também introduz um caminho em que `aplicar_tolerancia` escolhe a data civil de `referencia` se o dia do juiz faltar. Esse default fica no motor, antes da consulta à CCT, e contraria o aval. No snapshot do main indicado, esse trecho ainda aplicava a tolerância fixa, sem escolher data para a CCT. `x_aval.txt:1` · `app/ponto/motor_calculo_v2.py:2244–2253` · [motor no main 0cf69a849](/home/ronald/codex_ws/0cf69a849a0c799e84fa6b66188422678cc8a67e/app/ponto/motor_calculo_v2.py:2259)

### 1. A parada do c4

A linha **2836** existe exatamente como descrita. `_d_a` vem do dia publicado para o período aberto, e o laço só monta os pares a creditar a partir dos turnos do juiz com `t.data_turno == _d_a`. O juiz declarado é `ponto/turnos.py::turnos_do_colab`. O motor usa sua via para batidas já carregadas, `turnos_de_batidas`, e projeta o `Turno.data_turno` pelo adaptador `MotorBase._dia_do_turno`. O dia publicado também incorpora a resolução de herança e de virada do cálculo mensal. `app/core/juizes.py:216` · `app/ponto/turnos.py:255,325,1526` · `app/ponto/motor_calculo_v2.py:956–984,2661–2689,2740–2742,2795–2836`

### 2. Censo pela regra

As linhas da tabela são de `app/ponto/motor_calculo_v2.py`. O efeito indicado é o que o código permite quando as datas divergem. Ocorrência e valor em produção [nao verificado].

| Ponto no motor | De onde vem o dia | Efeito no cálculo |
|---|---|---|
| `app/ponto/motor_calculo_v2.py:2836` · crédito de par fechado em turno aberto | `_d_a`, já publicado para o aberto e confirmado na seleção dos turnos do juiz. A entrada de uma cauda posicional pode vir do fim da pausa. | **Só acrescentar o argumento hoje não muda o crédito.** Feriado, HE do par e pontualidade do par ficam fora da soma. O aberto recebe trabalhado, fora da janela e base de HE. Passar o mesmo dia também à janela pode mudar esses três valores. `app/ponto/motor_calculo_v2.py:2817–2829,2836–2852,3051–3056,3091–3106,3551–3561` |
| `app/ponto/motor_calculo_v2.py:2255,3601,3859` · assinatura e dois chamadores de `_julgar_pontualidade` | `dia_jornada` já está disponível nas duas subclasses. Vem de `data_jornada` no caminho mensal e pode vir de `_d_a` no crédito do aberto. | Pode mudar atraso e saída antecipada nos períodos fechados. O crédito do aberto não soma esses descontos. `app/ponto/motor_calculo_v2.py:2740–2742,2836–2852,3501,3848–3859,2469–2482` |
| `app/ponto/motor_calculo_v2.py:2296,2336,2440–2458` · célula, marco de entrada e marco de saída | O mesmo dia recebido por `_julgar_pontualidade`. Hoje a célula e a entrada usam `e.date()`, e a saída volta a inferir a data pela batida crua. Para a saída, o dia julgado é a âncora e a autoridade de cruzamento já existe. | Pode trocar os marcos, a classificação da volta e os minutos descontados. `app/ponto/motor_calculo_v2.py:2340–2368,2433–2458,2469–2482` · `app/ponto/janela_he.py:41–61` |
| `app/ponto/motor_calculo_v2.py:2361–2365,2461–2467,2235,2249–2250` · tolerância, pontas e relato L-084 | `dia_jornada` já resolvido pelo chamador. Em `:2361`, o motor relê o mapa pela entrada crua, com degradação civil em `:1040`. Em `:2466`, passa a tolerância calculada, mas omite o dia. Em `:2235`, o relato ignora até o dia explícito que o Partido já passa em `:3371`. | Dia diferente pode trocar a CCT ou os marcos e mudar o desconto. Em `:2466`, passar apenas o dia, mantendo a mesma tolerância e os mesmos marcos, corrige a atribuição do relato se `:2235` o consumir. `app/ponto/motor_calculo_v2.py:2226–2253,3370–3372` · `app/ponto/tolerancia.py:58–78` · `app/core/regua_cct.py:401–411` |
| `app/ponto/motor_calculo_v2.py:3051,3195,3510,3854` → `:1861,1913,1951` → `:1705,1755` · janela de HE | As três implementações e o 12x36 com escala já recebem `dia_jornada`. A janela hoje recupera o dia bruto do mapa por entrada. Com isso, pode perder a herança, a virada de vínculo ou o dia de um fragmento que não tem chave própria. Para a L-084 do dia, os turnos julgados já estão em `_turnos_juiz_calc`. | Pode mudar os limites da janela, o trabalhado, os minutos fora dela e a base de HE. A leitura extra de `:3854` também pode mudar o `e` usado na pontualidade. `app/ponto/motor_calculo_v2.py:1699–1723,1755–1776,1816–1823,1871–1878,1921–1959,2661–2689,3854–3859` |
| `app/ponto/motor_calculo_v2.py:3074,3283,3541` · `_intra_minima` | `dia_jornada` nos dois cálculos por par e `dia` no laço mensal do Partido. Hoje passam a entrada efetiva ou a saída do primeiro bloco, cuja data civil o previsto extrai. | Pode mudar o previsto usado no piso e a intrajornada indenizada. `app/ponto/motor_calculo_v2.py:1385,2044–2070,3074–3090,3248–3256,3282–3289,3541–3550` |
| `app/ponto/motor_calculo_v2.py:3144,3149,3579–3580` · previsto e limite de HE por par | `dia_par` já está disponível no 12x36 e no Comercial. Hoje as chamadas passam `e`, e os leitores extraem a data civil. | Pode mudar o limite do previsto, o intervalo devolvido ao limite e a HE por par. O Comercial recompõe a HE mensal dos períodos normais pelo dia publicado. `app/ponto/motor_calculo_v2.py:1385,1471–1485,2042,3105,3144–3162,3560,3620–3629,3703–3717` |
| `app/ponto/motor_calculo_v2.py:612,645–650,720–721` · escolha da célula da ata e filtro de substituição | O mapa já chega em `_dia_juiz_para_marco`. A escolha da célula ainda parte das datas civis das batidas. Os dois filtros já consultam o mapa, mas caem no civil quando falta a chave. O mapa atual cobre marcações `E`; para as demais, a resposta existente é `Turno.data_turno` quando o juiz vinculou a marca. | Pode mudar a ata lida, os pares e as pausas efetivamente apurados. `app/ponto/motor_calculo_v2.py:612–650,713–726,973–984,2597–2607` · `app/ponto/turnos.py:3112–3121` |

O caminho mensal principal `:2740` e os encaminhamentos `:3836–3837` e `:3849` já passam o argumento. Os leitores de feriado e HE em `:3105–3154` e `:3560–3565` usam esse argumento quando presente. A Zona 5 do Partido, o teto e as agregações do Partido e do Comercial já leem o dia publicado. Em `:2661`, a publicação ainda admite data civil quando falta chave. Essa falta deve ficar visível como ausência de resposta do juiz. `app/ponto/motor_calculo_v2.py:2661–2689,2740–2742,3008–3010,3105–3154,3324–3372,3432–3435,3560–3565,3620–3642,3688–3707,3836–3849`

### 3. Juiz novo ou default

**O repasse no mensal dispensa juiz novo.** Os avulsos dos testes do Comercial e do 12x36 chegam só com os instantes e o cadastro de teste. O próprio `_dia_do_turno_do_par` distingue dia encontrado de ausência de resposta no segundo valor da tupla. Isso importa porque a CCT exige uma `date`. O ponto a devolver ao chat é `:2250`: para esse ramo, a cópia já preenche a ausência com uma data escolhida fora do juiz. `app/ponto/tests/test_o271_pontualidade_no_comercial.py:54–61` · `app/ponto/tests/test_12x36_atraso_pela_autoridade.py:37–56` · `app/ponto/motor_calculo_v2.py:1025–1040,2244–2253` · `app/core/regua_cct.py:318–321,401–411`

### 4. Competência exportada

**O cálculo alcança o devido em memória da 09/2026 guardada.** A correção de folgas usa `calcular_devido` e leva o resultado à Pauta DP. O fluxo padrão da guardada devolve o gravado, e a escrita genérica barra as empresas com exportação vigente. Pelo precedente registrado na própria cópia, a leitura do devido para a Pauta DP cabe na regra de preservar o gravado. Diferença efetiva na Pauta DP ou prova de integridade do gravado após a c5 [nao verificado]. `app/ponto/services/fechamento.py:39–53,413–418,747–783,828–831,965–968,1079–1087` · `app/escala/folgas.py:834–849` · `app/docs/RELATO.md:8357`

### 5. Pouso depois do comboio [nao verificado]

Pelo dado fornecido, `66685c2ad` **não é ancestral** de `0cf69a849`. As duas cópias estão sem metadados Git, então a relação no grafo e os conflitos efetivos ficam [nao verificado].

Para a c5, o rebase é dos commits da TOLERANCIA sobre o **main pós-comboio**. A comparação dos snapshots já mostra sobreposição no motor em pontualidade e HE. Ao reaplicar c1+c2, é preciso reconciliar esses trechos e suas dependências na régua CCT, no alinhamento e no calculador. O censo deve ser refeito nessa base, inclusive no crédito do aberto, que está em `:2836` nesta cópia e em `:2838` no snapshot do main indicado. `x_leis.txt:4` · `x_aval.txt:1` · `app/ponto/motor_calculo_v2.py:2190,2461,2836,3151,3702` · `app/core/regua_cct.py:401` · `app/escala/regua_defesa.py:454` · `app/ponto/calculador/regras.py:276` · [motor no main 0cf69a849](/home/ronald/codex_ws/0cf69a849a0c799e84fa6b66188422678cc8a67e/app/ponto/motor_calculo_v2.py:2838)

## 10/12 20:49 · sessao 6f3e3550b35b · INTERVALO-PRE-ASSINALADO-CONTRATO · leitura · origem=Code

RESUMO: vermelho | proximo: corrigir a referência do 5/10 no aval e localizar os cinco casos V3 antes de executar | onde: app/docs/LEIS.md:111

Conferi o conteúdo da cópia fornecida. A identidade Git da cópia como `2f3ae5bd2` e a comparação com a main `0cf69a849` ficam [nao verificado].

1. **Os dois sítios conferem.** Em B, `_aberto = any(getattr(p, 'turno_aberto', False) for p in ps)` consulta o sinal dos períodos. A guarda zera atraso e saída antecipada quando `_aberto or _nulo`. A saída órfã fica fora dessa leitura porque o motor não a transforma em período. Em C, `if _de is not None and _de > TOLERANCIA_CONFORMIDADE_MIN:` filtra a entrada, e a comparação equivalente filtra a saída. O limiar é **10 min por ponta**. `x_r_c39.md:5–6`, `app/ponto/motor_calculo_v2.py:60,1247,1272–1275,2395–2399`, `app/ponto/turnos.py:241–248`.

2. **DIVERGÊNCIA — L-093.** O texto diz: “`atraso + saida antecipada` do DIA nunca passam de `(previsto do dia - trabalhado do dia)`”. É o teto aritmético do desconto. A referência interna para **5 min por marcação e 10 no dia** é **CLT art. 58, § 1º**. `app/docs/LEIS.md:111`, `app/docs/CORTES.md:529`.

3. **C tem fonte existente.** `REGUA_LEGAL` já contém `'tolerancia_marcacao_min': 5` e `'tolerancia_dia_min': 10`. C pode ler essas chaves diretamente, sem criar constante ou antecipar a leitura do cadastro. O filtro atual recebe um par por vez, e o teto diário soma os valores já filtrados. Aplicar 5/10 exige conservar os desvios brutos até a avaliação diária. `app/core/regua_cct.py:39–51,72–89`, `app/ponto/motor_calculo_v2.py:1332–1350,2340,2359–2365,2395–2399,2595–2606`, `x_r_c39.md:6`.

4. **B pode ler o juiz existente.** `calcular_mes` já guarda os turnos em `self._turnos_juiz_calc`. `datas_saida_orfa` devolve o `data_turno` dos turnos com `entrada is None` e `saida is not None`. A guarda pode consumir essas datas sem novo pareamento ou juiz. O estado de dia aberto já incorpora a mesma lista. `app/ponto/motor_calculo_v2.py:2726–2729,2783–2784,3137–3139`, `app/ponto/turnos.py:241–252`, `app/ponto/services/dia_decidido.py:351–354`.

5. **Dois B, três C e exportação [nao verificado].** O c39 descreve um exemplo B de **98,22 min** e um C de **16,75 min**. O placar anexado lista cinco casos A. A localização dos cinco casos V3 e a competência de cada um ficam [nao verificado]. Na cópia, `GUARDA_COMPETENCIA` lista **09/2026** e barra a escrita para as empresas com exportação vigente nessa competência. `x_r_c39.md:1,5–6`, `x_classifica_c39.md:1,7–11`, `app/ponto/services/fechamento.py:39–53,747–749,828–831,1866–1878`.

6. **`bin/sombra.sh --cobre INI FIM` existe.** O comando confere a cobertura do período pelo carimbo da sombra e retorna `0` se cobre ou `1` se não cobre. Cobertura atual e DIFF desta árvore antes do opus final [nao verificado]. `bin/sombra.sh:9,219–233,596`, `x_laudo_c5p.md:10`.

**Veredito: DIVERGE no item 2.** O aval atribui o 5/10 à L-093. O texto da L-093 trata do teto do desconto. `x_aval.txt:1`, `app/docs/LEIS.md:111`, `app/docs/CORTES.md:529`.

## 10/12 20:48 · sessao 05f6b40af569 · PAR-PELO-TURNO · leitura · origem=Code

RESUMO: bloqueia 2 | proximo: voltar ao chat sem executar | onde: app/ponto/motor_calculo_v2.py:3069

**1. DIVERGE — piso e juiz.** O `piso_sem_lastro` lê `get_default()` fora do juiz. O campo tem default `60`, e o veto descarta `60` como duração declarada mesmo quando o valor foi cadastrado deliberadamente. O motor chama `intervalo_cadastrado` na inicialização, sem passar o dia, e depois reclassifica o resultado no veto. [Motor, inicialização](/home/ronald/codex_ws/dee0fb5ec4b999bed2dc196bdfd1112b8c695f5c/app/ponto/motor_calculo_v2.py:942) · [Motor, veto](/home/ronald/codex_ws/dee0fb5ec4b999bed2dc196bdfd1112b8c695f5c/app/ponto/motor_calculo_v2.py:3062) · [Default do campo](/home/ronald/codex_ws/dee0fb5ec4b999bed2dc196bdfd1112b8c695f5c/app/escala/models.py:110)

A função `intervalo_cadastrado(tipo_escala, dia=None)` existe em `ponto/juiz_batida.py`. O registro em `core/juizes.py` a descreve como **leitor único do cadastro** e a exclui expressamente do rol de juízes. Ela devolve minutos e fonte. Consulta as pausas do dia, mas só usa o resultado diretamente quando há mais de uma pausa. Para uma pausa, volta aos campos gerais da escala. Também devolve `'duracao declarada'` para qualquer duração positiva, inclusive `60`, sem distinguir valor explícito de default. Portanto, a função responde à leitura do cadastro com essas limitações e **não resolve integralmente a pergunta de lastro do veto**. [Registro de juízes](/home/ronald/codex_ws/dee0fb5ec4b999bed2dc196bdfd1112b8c695f5c/app/core/juizes.py:1214) · [Leitor do cadastro](/home/ronald/codex_ws/dee0fb5ec4b999bed2dc196bdfd1112b8c695f5c/app/ponto/juiz_batida.py:109)

**2. O defeito entrou na PAR.** Na cópia local da base `0cf69a849`, o trecho chama `_intra_minima` diretamente quando `duracao > 360`. A árvore c29 acrescenta `piso_sem_lastro` e a comparação com o default. A regra de **fatia separada para defeito preexistente no main não se aplica**. A comparação foi feita entre os arquivos das duas cópias locais. A leitura via `git show` ficou [nao verificado] porque as cópias não têm metadados Git. [Motor da base](/home/ronald/codex_ws/0cf69a849a0c799e84fa6b66188422678cc8a67e/app/ponto/motor_calculo_v2.py:3075) · [Motor c29](/home/ronald/codex_ws/dee0fb5ec4b999bed2dc196bdfd1112b8c695f5c/app/ponto/motor_calculo_v2.py:3062) · `x_leis.txt:4`

**3. DIVERGE — dois escritores de `PeriodoCalculo.c9`.**

- `MotorBase.calcular_mes` passa `c9=` a `calcular_periodo` e grava `periodo.c9` no retorno. [Motor](/home/ronald/codex_ws/dee0fb5ec4b999bed2dc196bdfd1112b8c695f5c/app/ponto/motor_calculo_v2.py:2721)
- `publicar_c9_nos_periodos`, chamado por `fechamento.py`, grava `periodo.c9` nos períodos normais e de folga trabalhada. [Chamada](/home/ronald/codex_ws/dee0fb5ec4b999bed2dc196bdfd1112b8c695f5c/app/ponto/services/fechamento.py:420) · [Atribuição](/home/ronald/codex_ws/dee0fb5ec4b999bed2dc196bdfd1112b8c695f5c/app/ponto/turnos.py:250)

O censo encontrou essas duas atribuições ao campo. `PeriodoCalculo` declara `None` como valor inicial, e `_mk` carimba o sinal em `Turno.c9`. A LEI-DO-C9-1657 nomeia **o juiz do turno como fonte do sinal** e disciplina os leitores. Ela não elege um escritor de `PeriodoCalculo.c9`. [Declaração do campo](/home/ronald/codex_ws/dee0fb5ec4b999bed2dc196bdfd1112b8c695f5c/app/ponto/motor_calculo_v2.py:212) · [Carimbo do turno](/home/ronald/codex_ws/dee0fb5ec4b999bed2dc196bdfd1112b8c695f5c/app/ponto/turnos.py:373) · [QUATRO, item 3](/home/ronald/codex_ws/dee0fb5ec4b999bed2dc196bdfd1112b8c695f5c/app/docs/PROMPTS.md:3658) · `x_leis.txt:2`

**4. A guarda da sombra existe.** `bin/sombra.sh --cobre INI FIM` confere a cobertura pelo carimbo. `bin/simular_folha.sh par` exige cobertura da competência para as duas fotos, salva os JSONs e imprime a comparação. O laudo fornecido registra DIFF só de c2/c3. DIFF de c29 [nao verificado]. [Cobertura](/home/ronald/codex_ws/dee0fb5ec4b999bed2dc196bdfd1112b8c695f5c/bin/sombra.sh:219) · [Guarda e gravação das fotos](/home/ronald/codex_ws/dee0fb5ec4b999bed2dc196bdfd1112b8c695f5c/bin/simular_folha.sh:68) · [Comparação](/home/ronald/codex_ws/dee0fb5ec4b999bed2dc196bdfd1112b8c695f5c/bin/simular_folha.sh:91) · `x_laudo_c29.md:3`

**5. Outra referência e competência exportada.** O trecho `:3062–3082` bate com o laudo. Já `:2836`, citado no item (2) do aval, é o `else` da escrita da base de HE nesta cópia. A leitura do dia em `_julgar_pontualidade` está em `:2308`. Alteração de competência exportada ou guardada pelo c29 [nao verificado]. O laudo registra que o hash não foi conferido. [Veto](/home/ronald/codex_ws/dee0fb5ec4b999bed2dc196bdfd1112b8c695f5c/app/ponto/motor_calculo_v2.py:3062) · [Linha 2836](/home/ronald/codex_ws/dee0fb5ec4b999bed2dc196bdfd1112b8c695f5c/app/ponto/motor_calculo_v2.py:2836) · [Pontualidade](/home/ronald/codex_ws/dee0fb5ec4b999bed2dc196bdfd1112b8c695f5c/app/ponto/motor_calculo_v2.py:2308) · `x_aval.txt:1` · `x_laudo_c29.md:3`

**Veredito: DIVERGE nos itens 1 e 3.** Volta ao chat sem executar a obra, conforme `x_aval.txt:1`.

## 10/12 19:56 · sessao 62dd558069c8 · PAR-PELO-TURNO · construtor · origem=Code

A c29 foi portada. No censo de leitores, `dia_do_turno_da_batida` foi a única função em que os lados divergiram. Ela preserva o corpo executável do main, devolve o dia julgado pela PK e mantém a lista de turnos em `[d−1,d+1]`. O transporte não introduziu escritores persistentes. [ponto/turnos.py:3117](ponto/turnos.py:3117) [ponto/turnos.py:250](ponto/turnos.py:250)

O RED passou com a entrada às 22:00 e a saída às 00:30. O mutante trocou a janela da lista por `[d,d]`. O dia julgado continuou correto, mas a busca pela PK da saída deixou de encontrar o turno da véspera e o teste falhou nessa asserção. [ponto/turnos.py:3138](ponto/turnos.py:3138) [ponto/tests/test_juiz_unico_eventos.py:215](ponto/tests/test_juiz_unico_eventos.py:215)

A catraca mediu **54 derivações, B1=51, 9 pareadores e 103 ocorrências de derivação** na árvore combinada. Os 43 testes da catraca passaram pelo roteiro em memória. [core/tests/test_medida_turno_do_par.py:30](core/tests/test_medida_turno_do_par.py:30) [core/tests/test_medida_turno_do_par.py:45](core/tests/test_medida_turno_do_par.py:45)

`py_compile` passou em memória nos três arquivos. A execução pelo wrapper ficou [nao verificado], pois ele usa Docker. O `ruff` ficou [nao verificado] porque o executável estava indisponível. Na execução adicional do módulo do juiz, 46 testes passaram e um parou na importação de `django.db`. [bin/suite.sh:890](../bin/suite.sh:890) [ponto/tests/test_juiz_unico_eventos.py:481](ponto/tests/test_juiz_unico_eventos.py:481)

RESUMO: c29 portado=sim red=ponto/tests/test_juiz_unico_eventos.py:215 catraca=54/51 contradicoes=1

## 10/12 19:56 · sessao 52f4cf75a002 · INVENTARIO-PELA-REGRA · sonda · origem=Code

Execução de `sonda_item21.py` [nao verificado]. Contagens fornecidas em DADO RASPADO, registros 1–27.

| empresa | criterio | n_cpfs |
|---:|---|---:|
| 2 | empresa_vigencia_destino | 1 |
| 2 | empresa_vigencia_origem | 2 |
| 2 | posto_vigencia_destino | 20 |
| 2 | posto_vigencia_origem | 21 |
| 2 | empresa_historico_destino | 0 |
| 2 | empresa_historico_origem | 0 |
| 2 | posto_historico_destino | 27 |
| 2 | posto_historico_origem | 30 |
| 2 | UNIVERSO | 464 |
| 3 | empresa_vigencia_destino | 2 |
| 3 | empresa_vigencia_origem | 0 |
| 3 | posto_vigencia_destino | 7 |
| 3 | posto_vigencia_origem | 6 |
| 3 | empresa_historico_destino | 0 |
| 3 | empresa_historico_origem | 0 |
| 3 | posto_historico_destino | 10 |
| 3 | posto_historico_origem | 5 |
| 3 | UNIVERSO | 107 |
| 4 | empresa_vigencia_destino | 1 |
| 4 | empresa_vigencia_origem | 1 |
| 4 | posto_vigencia_destino | 1 |
| 4 | posto_vigencia_origem | 1 |
| 4 | empresa_historico_destino | 0 |
| 4 | empresa_historico_origem | 0 |
| 4 | posto_historico_destino | 2 |
| 4 | posto_historico_origem | 3 |
| 4 | UNIVERSO | 21 |

RESUMO: item21 empresa2=[nao verificado] empresa3=[nao verificado] empresa4=[nao verificado] total_cpfs=[nao verificado] criterios=empresa_vigencia_destino,empresa_vigencia_origem,posto_vigencia_destino,posto_vigencia_origem,empresa_historico_destino,empresa_historico_origem,posto_historico_destino,posto_historico_origem,UNIVERSO

## 10/12 19:55 · sessao 978c7cb077a7 · CUSTO-DE-COORDENACAO-OBRA-PRONTA-ACORDA · leitura · origem=Code

**O aval diverge da cópia em 4 pontos.** A recusa por MAO UNICA só existe para `verificador` na cadeia. O primeiro lançador passa sem classificação de tipo, e o rótulo dos demais passos não garante que o comando seja de leitura. [bin/acorda.py:85](/home/ronald/codex_ws/cbb30a9572f3be3f24ed0fc197dd06bd002fe689/bin/acorda.py:85) · [bin/acorda.py:93](/home/ronald/codex_ws/cbb30a9572f3be3f24ed0fc197dd06bd002fe689/bin/acorda.py:93) · [bin/acorda.py:195](/home/ronald/codex_ws/cbb30a9572f3be3f24ed0fc197dd06bd002fe689/bin/acorda.py:195)

**Onde decide e registra.** `Acorda._a_lancar` lê os `PROXIMO.md` armados, chama `_passo` e filtra lançamentos já registrados e reservas recentes. `_passo` procura a primeira etapa sem `r.rc`, exige recibo anterior zero e lançador regular canônico. Nas etapas de `- cadeia`, exige também `LANCADO` do lançador anterior e `_mecanico` verdadeiro. `vai_consumir` exige plano publicado há menos de 180 s. `_passagem` respeita a pausa, consulta o portão de vaga e `/health/`, grava `SHA_PLANO` e `RESERVADO`, e grava `LANCADO` após receber o PID do executor, antes de existir veredito do passo. O código prevê `--uma-vez` e descreve um cron de minuto. [bin/rc_sem_colher.py:146](/home/ronald/codex_ws/cbb30a9572f3be3f24ed0fc197dd06bd002fe689/bin/rc_sem_colher.py:146) · [bin/rc_sem_colher.py:319](/home/ronald/codex_ws/cbb30a9572f3be3f24ed0fc197dd06bd002fe689/bin/rc_sem_colher.py:319) · [bin/rc_sem_colher.py:375](/home/ronald/codex_ws/cbb30a9572f3be3f24ed0fc197dd06bd002fe689/bin/rc_sem_colher.py:375) · [bin/acorda.py:93](/home/ronald/codex_ws/cbb30a9572f3be3f24ed0fc197dd06bd002fe689/bin/acorda.py:93) · [bin/acorda.py:174](/home/ronald/codex_ws/cbb30a9572f3be3f24ed0fc197dd06bd002fe689/bin/acorda.py:174) · [bin/acorda.py:215](/home/ronald/codex_ws/cbb30a9572f3be3f24ed0fc197dd06bd002fe689/bin/acorda.py:215) · [bin/acorda.py:248](/home/ronald/codex_ws/cbb30a9572f3be3f24ed0fc197dd06bd002fe689/bin/acorda.py:248) · [bin/disjuntor.py:3366](/home/ronald/codex_ws/cbb30a9572f3be3f24ed0fc197dd06bd002fe689/bin/disjuntor.py:3366)

**As 4 divergências**

1. **RED, mutantes e inteira já passam em MAO UNICA.** `_mecanico` aceita os tipos `red`, `mutantes` e `inteira` sem consultar o diff. Só `verificador` chama `mao_unica.mao_unica` sobre `git diff --name-status HEAD...<sha>` e exige MAO DUPLA. Diff ilegível entra como MAO UNICA. [bin/acorda.py:85](/home/ronald/codex_ws/cbb30a9572f3be3f24ed0fc197dd06bd002fe689/bin/acorda.py:85) · [bin/mao_unica.py:220](/home/ronald/codex_ws/cbb30a9572f3be3f24ed0fc197dd06bd002fe689/bin/mao_unica.py:220) · [bin/mao_unica.py:240](/home/ronald/codex_ws/cbb30a9572f3be3f24ed0fc197dd06bd002fe689/bin/mao_unica.py:240)
2. **Leitura de triagem não é um tipo aceito.** A cadeia para em `triagem`, assim como em `construtor`, `opus`, `pouso`, `deploy`, `apply`, `export`, `!` e qualquer tipo desconhecido. A porta `--encadeia` exige RED na cabeça e só aceita `mutantes`, `inteira` e `verificador` depois. O comando existente `disjuntor.py --triagem` registra veredito em `logs/codex/triagem.log` e atualiza o estado. [bin/acorda.py:85](/home/ronald/codex_ws/cbb30a9572f3be3f24ed0fc197dd06bd002fe689/bin/acorda.py:85) · [bin/codex_pergunta.sh:576](/home/ronald/codex_ws/cbb30a9572f3be3f24ed0fc197dd06bd002fe689/bin/codex_pergunta.sh:576) · [bin/disjuntor.py:1591](/home/ronald/codex_ws/cbb30a9572f3be3f24ed0fc197dd06bd002fe689/bin/disjuntor.py:1591) · [bin/disjuntor.py:4247](/home/ronald/codex_ws/cbb30a9572f3be3f24ed0fc197dd06bd002fe689/bin/disjuntor.py:4247)
3. **A parada por tipo só vale depois do primeiro `- lanca`.** O primeiro campo contém um caminho sem tipo, e a condição `if i` deixa a cabeça fora de `_mecanico`. Na publicação por `--encadeia`, a porta põe o RED nessa posição. No leitor geral, um plano armado pode apontar a cabeça para outro lançador. [bin/acorda.py:64](/home/ronald/codex_ws/cbb30a9572f3be3f24ed0fc197dd06bd002fe689/bin/acorda.py:64) · [bin/acorda.py:93](/home/ronald/codex_ws/cbb30a9572f3be3f24ed0fc197dd06bd002fe689/bin/acorda.py:93) · [bin/codex_pergunta.sh:590](/home/ronald/codex_ws/cbb30a9572f3be3f24ed0fc197dd06bd002fe689/bin/codex_pergunta.sh:590)
4. **Um passo aceito pode escrever em produção.** A ACORDA entrega `lanca.sh` ao Bash sem validar o comando. Um verificador que use `--sonda` pelo envelope padrão chega ao PostgreSQL de produção antes de o Codex entrar no sandbox de leitura. O envelope executa `ALTER ROLE`, `GRANT` e `ALTER DEFAULT PRIVILEGES`. A suíte canônica pre-opus segue a rota de teste, mas o token `inteira` não obriga o lançador a usar essa rota. Se o shell chamar `deploy.sh`, o deploy pode aplicar migrações e recarregar os serviços. [bin/acorda.py:195](/home/ronald/codex_ws/cbb30a9572f3be3f24ed0fc197dd06bd002fe689/bin/acorda.py:195) · [bin/codex_pergunta.sh:872](/home/ronald/codex_ws/cbb30a9572f3be3f24ed0fc197dd06bd002fe689/bin/codex_pergunta.sh:872) · [bin/codex_pergunta.sh:1087](/home/ronald/codex_ws/cbb30a9572f3be3f24ed0fc197dd06bd002fe689/bin/codex_pergunta.sh:1087) · [bin/sonda_leitura.sh:93](/home/ronald/codex_ws/cbb30a9572f3be3f24ed0fc197dd06bd002fe689/bin/sonda_leitura.sh:93) · [bin/sonda_leitura.sh:140](/home/ronald/codex_ws/cbb30a9572f3be3f24ed0fc197dd06bd002fe689/bin/sonda_leitura.sh:140) · [bin/sonda_leitura.sh:157](/home/ronald/codex_ws/cbb30a9572f3be3f24ed0fc197dd06bd002fe689/bin/sonda_leitura.sh:157) · [bin/suite.sh:821](/home/ronald/codex_ws/cbb30a9572f3be3f24ed0fc197dd06bd002fe689/bin/suite.sh:821) · [bin/deploy.sh:297](/home/ronald/codex_ws/cbb30a9572f3be3f24ed0fc197dd06bd002fe689/bin/deploy.sh:297) · [bin/deploy.sh:341](/home/ronald/codex_ws/cbb30a9572f3be3f24ed0fc197dd06bd002fe689/bin/deploy.sh:341)

**Sítio e construtor.** A cura cabe com `bin/mao_unica.py` como juiz único. O corte é em `_passo`, na seleção compartilhada com `rc_sem_colher`, para aplicar a regra também à cabeça e exigir um comando de execução compatível com o tipo. `_mecanico` já é o ponto de consulta ao juiz do diff. `bin/acorda.py` fica fora da JUIZ-FECHADA e, isolado, é Codex. O selo existente `bin/tests/test_acorda.sh` está dentro porque nomeia `codex_vagas.conf` e `codex_pergunta.sh`. A porta `--encadeia` também está dentro. Para a fatia completa, incluindo o selo e a leitura de triagem pela porta, **opus**. [bin/acorda.py:85](/home/ronald/codex_ws/cbb30a9572f3be3f24ed0fc197dd06bd002fe689/bin/acorda.py:85) · [bin/acorda.py:93](/home/ronald/codex_ws/cbb30a9572f3be3f24ed0fc197dd06bd002fe689/bin/acorda.py:93) · [bin/rc_sem_colher.py:336](/home/ronald/codex_ws/cbb30a9572f3be3f24ed0fc197dd06bd002fe689/bin/rc_sem_colher.py:336) · [bin/codex_pergunta.sh:297](/home/ronald/codex_ws/cbb30a9572f3be3f24ed0fc197dd06bd002fe689/bin/codex_pergunta.sh:297) · [bin/tests/test_acorda.sh:60](/home/ronald/codex_ws/cbb30a9572f3be3f24ed0fc197dd06bd002fe689/bin/tests/test_acorda.sh:60) · [CLAUDE.md:239](/home/ronald/codex_ws/cbb30a9572f3be3f24ed0fc197dd06bd002fe689/CLAUDE.md:239)

**Limite do dado.** O cron instalado, os planos e lançadores armados de fato, os `LANCADO` reais, qualquer escrita em competência e qualquer queda de suíte durante o comboio ficam **[nao verificado]**. [nao verificado]

RESUMO: verif_aval_1953 DIVERGE 4 divergencias sitio=bin/acorda.py:_passo constroi=opus

## 10/12 19:52 · sessao 9a47972b23f1 · INVENTARIO-PELA-REGRA · leitura · origem=Code

**(a) Vínculos e escritores**

- `EscalaColaborador` guarda o vínculo colaborador–posto com `data_inicio` e `data_fim`. A empresa dessa vigência vem de `Posto.empresa_id`, relação que o código também usa para atribuir um fato passado à empresa. `executar_vinculo` cria ou reaproveita o trecho e chama `fechar_vigencia` para encerrar o anterior em D−1. `app/escala/models.py:871-877`, `app/colaboradores/models.py:219-221`, `app/ponto/services/par_relampago_na_lista.py:91-113`, `app/colaboradores/services/vinculo.py:170-176`, `app/colaboradores/services/vinculo.py:213-249`, `app/colaboradores/services/vinculo.py:261-301`.
- `Colaborador` guarda o CPF único, a empresa e o posto cadastrais, além das datas de admissão e demissão. A porta de escrita é `colaboradores.services.colaborador`. `HistoricoVinculo` guarda a data do evento, o posto de destino por FK nas rotas de troca e a origem em texto quando registrada. Seus escritores são `registrar_mudanca` e `registrar_evento_de_vinculo`. `app/colaboradores/models.py:319-325`, `app/colaboradores/services/colaborador.py:126-161`, `app/colaboradores/models.py:548-589`, `app/colaboradores/services/historico_vinculo.py:7-27`, `app/colaboradores/views.py:343-354`, `app/colaboradores/views.py:1467-1484`.

**(b) O que a sonda conta**

- **`empresa_vigencia` e `posto_vigencia`** comparam cada início D dentro da janela com os vínculos do mesmo CPF que cobrem D−1. Conta-se a mudança do ID correspondente. Se houver sobreposição, cada par elegível entra na comparação e o CPF conta uma vez por empresa, critério e sentido. `UNIVERSO` conta, por empresa do posto, os CPFs com ao menos um dia de vigência na janela inclusiva. A empresa do posto é a FK lida na execução e pode ter sido editada. `app/escala/alimentacao.py:197-237`, `app/escala/models.py:1026-1029`, `app/colaboradores/services/vinculo.py:213-221`, `app/colaboradores/views.py:858-888`.
- **`posto_historico`** usa `HistoricoVinculo.data` e exige evidência de um posto anterior distinto em `de`/`para` ou no texto padrão das rotas de transferência e vínculo. Atribui o destino pelo posto gravado e a origem quando o rótulo resolve para um único posto. **`empresa_historico`** usa o sufixo `CNPJ mudou` da transferência cadastral e atribui cada ponta cujo rótulo resolve para uma única empresa. Isso permite que a mesma troca conte de um lado quando só aquele lado é identificável. Observações livres podem omitir a origem, e a edição direta pode sobrescrever a empresa cadastral. A cobertura histórica em produção fica [nao verificado]. `app/colaboradores/models.py:164-165`, `app/colaboradores/models.py:276-277`, `app/colaboradores/views.py:343-354`, `app/colaboradores/views.py:656-679`, `app/colaboradores/views.py:1390-1391`, `app/colaboradores/views.py:1415-1422`, `app/colaboradores/views.py:1460-1484`.

A sintaxe e a agregação foram conferidas em memória com casos sintéticos. A execução pelo envelope e as contagens de produção ficam [nao verificado]. `bin/sonda_leitura.sh:235-240`.

```python
# INVENTARIO-PELA-REGRA, item 21, competência 11/2026 (21/10 a 20/11).
# Vigência e fechamento em D-1: app/escala/alimentacao.py:227 e
# app/colaboradores/services/vinculo.py:213.
# Eventos: app/colaboradores/views.py:343, :668 e :1467.
# Envelope do tenant: bin/sonda_leitura.sh:140 e :239.
import json
import logging
import re
from collections import defaultdict
from datetime import date, timedelta

from django.db import connection, transaction
from django.db.models import F

from colaboradores.models import CPFS_PLACEHOLDER, Empresa, HistoricoVinculo, Posto
from escala.alimentacao import q_vinculo_cobre_a_data
from escala.models import EscalaColaborador


INI, FIM = date(2026, 10, 21), date(2026, 11, 20)
DIA = timedelta(days=1)
EMPRESAS = (2, 3, 4)
CRITERIOS = (
    "empresa_vigencia",
    "posto_vigencia",
    "empresa_historico",
    "posto_historico",
)
SENTIDOS = ("destino", "origem")


def chave_cpf(valor):
    cpf = re.sub(r"\D", "", valor or "")
    return cpf if len(cpf) == 11 and cpf not in CPFS_PLACEHOLDER else ""


def marcar(contagens, empresa, criterio, cpf):
    if empresa in EMPRESAS:
        contagens[empresa, criterio].add(cpf)


def marcar_troca(contagens, criterio, cpf, origem, destino):
    marcar(contagens, destino, f"{criterio}_destino", cpf)
    marcar(contagens, origem, f"{criterio}_origem", cpf)


def apurar_vigencias(contagens):
    linhas = (
        EscalaColaborador.objects
        .filter(q_vinculo_cobre_a_data(INI - DIA, fim=FIM))
        .exclude(data_fim__lt=F("data_inicio"))
        .order_by()
        .values_list("colaborador__cpf", "data_inicio", "data_fim",
                     "posto_id", "posto__empresa_id")
    )
    por_cpf = defaultdict(list)
    for bruto, inicio, fim, posto, empresa in linhas.iterator():
        cpf = chave_cpf(bruto)
        if cpf:
            por_cpf[cpf].append((inicio, fim, posto, empresa))

    for cpf, vinculos in por_cpf.items():
        for inicio, fim, posto, empresa in vinculos:
            if fim is None or fim >= INI:
                marcar(contagens, empresa, "UNIVERSO", cpf)
            if inicio < INI:
                continue
            dia_anterior = inicio - DIA
            for ini_ant, fim_ant, posto_ant, empresa_ant in vinculos:
                if ini_ant > dia_anterior or (fim_ant is not None and fim_ant < dia_anterior):
                    continue
                if empresa_ant != empresa:
                    marcar_troca(contagens, "empresa_vigencia", cpf, empresa_ant, empresa)
                if posto_ant != posto:
                    marcar_troca(contagens, "posto_vigencia", cpf, empresa_ant, empresa)


def entre(texto, prefixo, sufixo):
    if texto.startswith(prefixo) and texto.endswith(sufixo):
        return texto[len(prefixo):-len(sufixo)]
    return ""


def separar_cnpj(obs):
    texto, separador, sufixo = obs.rpartition(" [CNPJ mudou: ")
    if separador and sufixo.endswith("]"):
        return texto, sufixo[:-1].split(" -> ")
    return obs, ()


def id_univoco(indice, rotulo):
    ids = indice.get(rotulo, ())
    return ids[0] if len(ids) == 1 else None


def apurar_historico(contagens):
    postos = {}
    postos_por_rotulo = defaultdict(list)
    for posto in Posto.objects.select_related("empresa").only(
        "nome", "empresa_id", "empresa__nome_fantasia", "empresa__razao_social"
    ).iterator():
        rotulo = str(posto)
        postos[posto.pk] = (rotulo, posto.empresa_id)
        postos_por_rotulo[rotulo].append(posto.pk)

    empresas_por_rotulo = defaultdict(list)
    for empresa in Empresa.objects.only("nome_fantasia", "razao_social").iterator():
        empresas_por_rotulo[str(empresa)].append(empresa.pk)

    eventos = (
        HistoricoVinculo.objects
        .filter(tipo="posto", motivo__in=("transferencia", "vinculo"),
                data__range=(INI, FIM), posto__isnull=False)
        .order_by()
        .values_list("colaborador__cpf", "motivo", "de", "para", "obs", "posto_id")
    )
    for bruto, motivo, de, para, obs, posto_id in eventos.iterator():
        cpf = chave_cpf(bruto)
        if not cpf:
            continue
        rotulo_destino, empresa_destino = postos[posto_id]
        if motivo == "vinculo":
            origem = entre(obs, f"Vinculado ao posto {rotulo_destino}. (antes: ", ")")
        elif de or para:
            if not de or not para or de == para:
                continue
            origem = de
        else:
            texto, nomes = separar_cnpj(obs)
            if len(nomes) == 2 and all(nomes) and nomes[0] != nomes[1]:
                marcar_troca(contagens, "empresa_historico", cpf,
                             id_univoco(empresas_por_rotulo, nomes[0]),
                             id_univoco(empresas_por_rotulo, nomes[1]))
            origem = entre(texto, "Transferido de ", f" para {rotulo_destino}.")

        if origem in ("", "-", "None", rotulo_destino):
            continue
        posto_origem = id_univoco(postos_por_rotulo, origem)
        if posto_origem != posto_id:
            empresa_origem = postos[posto_origem][1] if posto_origem is not None else None
            marcar_troca(contagens, "posto_historico", cpf, empresa_origem, empresa_destino)


def emitir(empresa, criterio, cpfs):
    print(json.dumps({"empresa": empresa, "criterio": criterio, "n_cpfs": len(cpfs)},
                     ensure_ascii=False))


def executar():
    with connection.cursor() as cursor:
        cursor.execute("SELECT current_user, current_database(), current_schema(), "
                       "current_setting('transaction_read_only')")
        if cursor.fetchone() != ("leitor", "saas_hasner", "juliani", "on"):
            raise SystemExit("Guarda: requer leitor, saas_hasner, juliani e sessão de leitura.")

    contagens = defaultdict(set)
    with transaction.atomic():
        with connection.cursor() as cursor:
            cursor.execute("SET TRANSACTION ISOLATION LEVEL REPEATABLE READ, READ ONLY")
        apurar_vigencias(contagens)
        apurar_historico(contagens)

    for empresa in EMPRESAS:
        for criterio in CRITERIOS:
            for sentido in SENTIDOS:
                chave = f"{criterio}_{sentido}"
                emitir(empresa, chave, contagens[empresa, chave])
        emitir(empresa, "UNIVERSO", contagens[empresa, "UNIVERSO"])


logging.disable(logging.CRITICAL)
executar()
```

RESUMO: item21 sonda pronta criterios=4

## 10/12 19:50 · sessao 404ee61b03c5 · - · - · origem=Ronald (tmux)

- O envelope executa a sonda no tenant `juliani` com `tenant_command shell`. A role é `leitor`, com leitura por padrão. O envelope prepara a credencial e grava trilha, então a inspeção ficou restrita ao código. `bin/sonda_leitura.sh:42-46`, `bin/sonda_leitura.sh:126-143`, `bin/sonda_leitura.sh:235-250`.
- `EscalaColaborador` guarda o posto e o intervalo inclusivo. A porta fecha a vigência anterior em D−1, cria ou atualiza a partir de D, e descarta a posterior absorvida sem fim. `app/escala/models.py:871-877`, `app/escala/alimentacao.py:197-237`, `app/colaboradores/services/vinculo.py:199-259`, `app/colaboradores/services/vinculo.py:276-301`. Use a cobertura de D−1 para comparar com cada começo em D, filtrando intervalos invertidos do legado que a migração não validou. `app/escala/models.py:1026-1029`.
- A aplicação já resolve a empresa de um fato passado pela empresa do posto do vínculo vigente. Esse critério mede alocação por vigência, inclusive no universo. A empresa do posto é editável, então o vínculo aponta para a FK que se lê na execução. `app/ponto/services/par_relampago_na_lista.py:68-77`, `app/ponto/services/par_relampago_na_lista.py:91-113`, `app/colaboradores/views.py:858-861`, `app/colaboradores/views.py:886-889`.
- Empresa cadastral, admissão e demissão estão na linha única do CPF. A edição pode sobrescrever a empresa cadastral sem manter a origem nessa linha. A transferência explícita escreve a nova empresa via `salvar_inteiro` e registra origem e destino no sufixo textual `CNPJ mudou`; o posto de destino tem FK. O sufixo imprime fantasia ou razão social, cuja unicidade não é imposta pelo modelo. Uma leitura conservadora do evento resolve somente nomes unívocos de empresas. `app/colaboradores/models.py:40-43`, `app/colaboradores/models.py:164-165`, `app/colaboradores/models.py:319-325`, `app/colaboradores/views.py:1390-1391`, `app/colaboradores/views.py:1415-1419`, `app/colaboradores/views.py:1460-1484`, `app/colaboradores/services/colaborador.py:152-161`.
- Eventos de posto podem ser gravados como transferência ou vínculo pelo painel. O painel pode trocar posto sem alterar empresa cadastral. `vincular_posto` grava origem em `de`; outras portas registram o destino estruturado e a origem por texto, quando disponível. A rota de transferência aceita o mesmo posto, então o motivo sozinho não demonstra troca. Ao comparar com histórico anterior, admissão e reativação estabelecem referência e desvínculo a limpa. `app/colaboradores/views.py:343-354`, `app/colaboradores/views.py:656-702`, `app/colaboradores/views.py:1290-1299`, `app/colaboradores/views.py:1460-1484`, `app/colaboradores/services/desligamento.py:273-296`, `app/colaboradores/services/historico_vinculo.py:7-27`.
- O rótulo `transferido` do holerite resulta da divergência entre empresa do vínculo cadastrado e empresa do documento. Esse comparador não fornece a data da mudança. `app/holerite/matriz.py:164-194`, `app/holerite/matriz.py:409`. Os números de produção, o mapa e o aval literais ficam [nao verificado].

## 10/12 19:49 · sessao 36f87b28df98 · - · - · origem=Ronald (tmux)

O cadastro atual de empresa e posto está em `Colaborador`, com CPF único e normalizado. `Salv ar_inteiro` é a porta usada por `editar_colaborador` e `transferir_posto`. Admissão e demissão são datas do colaborador. [app/colaboradores/models.py:319](/home/ronald/codex_ws/cbb30a9572f3be3f24ed0fc197dd06bd002fe689/app/colaboradores/models.py:319) [app/colaboradores/models.py:415](/home/ronald/codex_ws/cbb30a9572f3be3f24ed0fc197dd06bd002fe689/app/colaboradores/models.py:415) [app/colaboradores/services/colaborador.py:152](/home/ronald/codex_ws/cbb30a9572f3be3f24ed0fc197dd06bd002fe689/app/colaboradores/services/colaborador.py:152)

A vigência é `EscalaColaborador`, com posto, `data_inicio` e `data_fim`. A empresa segue `posto.empresa_id`, relação também usada no produto para localizar a empresa de um fato. `executar_vinculo` grava o vínculo do posto e fecha o anterior no dia imediatamente anterior. A regra compartilhada inclui o fim e reconhece inativos encerrados com fim declarado. [app/escala/models.py:871](/home/ronald/codex_ws/cbb30a9572f3be3f24ed0fc197dd06bd002fe689/app/escala/models.py:871) [app/ponto/services/par_relampago_na_lista.py:68](/home/ronald/codex_ws/cbb30a9572f3be3f24ed0fc197dd06bd002fe689/app/ponto/services/par_relampago_na_lista.py:68) [app/colaboradores/services/vinculo.py:213](/home/ronald/codex_ws/cbb30a9572f3be3f24ed0fc197dd06bd002fe689/app/colaboradores/services/vinculo.py:213) [app/colaboradores/services/vinculo.py:276](/home/ronald/codex_ws/cbb30a9572f3be3f24ed0fc197dd06bd002fe689/app/colaboradores/services/vinculo.py:276) [app/escala/alimentacao.py:197](/home/ronald/codex_ws/cbb30a9572f3be3f24ed0fc197dd06bd002fe689/app/escala/alimentacao.py:197)

Para evento de posto, `vincular_posto` escreve `de` e `para` textuais e o posto de destino. `transferir_posto` aceita observação livre, tem texto padrão que informa o posto anterior e acrescenta sufixo textual quando a empresa cadastral muda. `posto_add_colab` também pode mover a pessoa e registra o anterior no texto padrão sob `motivo='vinculo'`. Atribuição por rótulo deve exigir correspondência inequívoca. `editar_colaborador` altera a empresa diretamente e a tela de posto permite editar a empresa do posto. A empresa cadastral histórica completa permanece [nao verificado]. [app/colaboradores/views.py:343](/home/ronald/codex_ws/cbb30a9572f3be3f24ed0fc197dd06bd002fe689/app/colaboradores/views.py:343) [app/colaboradores/views.py:657](/home/ronald/codex_ws/cbb30a9572f3be3f24ed0fc197dd06bd002fe689/app/colaboradores/views.py:657) [app/colaboradores/views.py:858](/home/ronald/codex_ws/cbb30a9572f3be3f24ed0fc197dd06bd002fe689/app/colaboradores/views.py:858) [app/colaboradores/views.py:1390](/home/ronald/codex_ws/cbb30a9572f3be3f24ed0fc197dd06bd002fe689/app/colaboradores/views.py:1390) [app/colaboradores/views.py:1460](/home/ronald/codex_ws/cbb30a9572f3be3f24ed0fc197dd06bd002fe689/app/colaboradores/views.py:1460)

## 10/12 19:49 · sessao 73f6c125a750 · - · - · origem=Ronald (tmux)

- O vínculo temporal é `EscalaColaborador → Posto`, com `data_inicio` e `data_fim`. A empresa é derivada de `Posto.empresa_id`, que a tela permite editar. O cadastro atual de `Colaborador.empresa` e `Colaborador.posto` é independente. `executar_vinculo` cria ou reaproveita o trecho, e `fechar_vigencia` encerra o anterior em D−1. `app/escala/models.py:871-877`, `app/colaboradores/models.py:219-221`, `app/colaboradores/models.py:319-325`, `app/colaboradores/views.py:858-888`, `app/colaboradores/services/vinculo.py:170-176`, `app/colaboradores/services/vinculo.py:213-249`, `app/colaboradores/services/vinculo.py:261-301`.
- O filtro canônico considera bordas inclusivas e aceita um trecho encerrado que ainda cobria o dia. A sonda deve carregar D−1 para a origem, inclusive para os vínculos que começam em 21/10, e filtrar empresas na agregação. Para o universo, excluir intervalo invertido do legado que poderia passar no filtro de interseção sem cobrir dia algum. `app/escala/alimentacao.py:207-237`, `app/escala/models.py:1026-1031`, `app/colaboradores/services/vinculo.py:213-249`.
- `HistoricoVinculo` recebe as mudanças de `registrar_mudanca` e os eventos de `registrar_evento_de_vinculo`. `vincular_posto` registra os rótulos anterior e novo, com `'-'` para posto inicial. `transferir_posto` grava destino por FK, e sua observação padrão contém a origem por rótulo. `posto_add_colab` pode substituir posto, registra destino por FK e inclui a origem no texto padrão. Observação livre pode omitir a origem. O evento de `posto_remove_colab` registra desvínculo com FK de origem. `app/colaboradores/models.py:548-589`, `app/colaboradores/services/historico_vinculo.py:7-27`, `app/colaboradores/views.py:343-354`, `app/colaboradores/views.py:656-702`, `app/colaboradores/views.py:1460-1484`.
- A transferência acrescenta `[CNPJ mudou: … -> …]` quando o CNPJ cadastral muda. Os valores ali são rótulos `str(Empresa)`. A edição direta de colaborador também muda empresa cadastral, sem registrar esse evento. O volume e a completude dos registros de produção ficam [nao verificado]. `app/colaboradores/views.py:1388-1391`, `app/colaboradores/views.py:1415-1422`, `app/colaboradores/views.py:1467-1484`, `app/colaboradores/models.py:164-165`.

## 10/12 19:48 · sessao 5727458c4752 · TOLERANCIA-SEM-LEITOR · construtor · origem=Code

RESUMO: c4 | grupos_c curados 0/14 | a ajustados 0/14 | linhas_motor nenhuma | testes locais [nao verificado] [nao verificado]

**PAREI no grupo 12.** O cálculo mensal passa `dia_jornada=data_jornada` no caminho principal. No crédito de pares fechados de um turno aberto, chama `self.calcular_periodo(_e_a, _s_a, _itv_a)` sem o keyword. Nesse caminho, Comercial e 12x36 com escala receberiam `dia_jornada=None` e o repassariam a `_julgar_pontualidade` pela alteração autorizada. [Caminho principal](ponto/motor_calculo_v2.py:2740) · [Chamada bloqueante](ponto/motor_calculo_v2.py:2836) · [Comercial](ponto/motor_calculo_v2.py:3501) · [12x36 com escala](ponto/motor_calculo_v2.py:3848)

A origem já tem o dia julgado em `_d_a`. Repassá-lo ali exige aval para a linha **2836**, fora do recorte da c4. Parei antes de editar. [Dia disponível na origem](ponto/motor_calculo_v2.py:2801) · [Linha que precisa de aval](ponto/motor_calculo_v2.py:2836)

O grep encontrou dois chamadores diretos de `_julgar_pontualidade`, Comercial e 12x36 com escala. Entre os chamadores indiretos sem o keyword, a busca também encontrou chamadas diretas de teste aos dois `calcular_periodo`. [Comercial](ponto/motor_calculo_v2.py:3601) · [12x36 com escala](ponto/motor_calculo_v2.py:3859) · [Teste Comercial](ponto/tests/test_o271_pontualidade_no_comercial.py:60) · [Teste 12x36](ponto/tests/test_12x36_atraso_pela_autoridade.py:56)

Runner de arquivo, Ruff e RED-CERTO ficaram pendentes. [nao verificado]

## 10/12 19:46 · sessao 11020b7b8821 · PAR-PELO-TURNO · construtor · origem=Code

Parei a c28 com dois conflitos reproduzidos em memória. O merge exigiria escrita no diretório Git da árvore viva e traria alterações em caminhos protegidos, entre eles `.claude/`, `bin/disjuntor.py` e seu selo. [bin/codex_pergunta.sh:283](/home/ronald/wt-codex-par-pelo-turno-104635/bin/codex_pergunta.sh:283) [bin/codex_pergunta.sh:297](/home/ronald/wt-codex-par-pelo-turno-104635/bin/codex_pergunta.sh:297)

- `app/ponto/turnos.py` tem uma contradição literal. A c27 consulta `[d, d]`. O main consulta `[d−1, d+1]` e pode devolver os turnos junto com o dia. O carregador calcula o dia por PK antes de filtrar a lista de turnos por essa janela. Assim, aplicar `[d, d]` à lista pode preservar o dia correto e excluir o próprio turno que a triagem procura para uma saída após a meia-noite. Deixei a escolha em aberto. [app/ponto/turnos.py:3114](/home/ronald/wt-codex-par-pelo-turno-104635/app/ponto/turnos.py:3114) [app/ponto/turnos.py:3246](/home/ronald/wt-codex-par-pelo-turno-104635/app/ponto/turnos.py:3246) [main `cbb30a957`, app/ponto/turnos.py:3098 e app/ponto/services/triagem_batida.py:542]
- `app/core/tests/test_medida_turno_do_par.py` registra 70 derivações e B1=67 na c27, contra 55 e B1=52 no main. São contagens do código de cada lado. A catraca exige remedição sobre a árvore combinada. [app/core/tests/test_medida_turno_do_par.py:126](/home/ronald/wt-codex-par-pelo-turno-104635/app/core/tests/test_medida_turno_do_par.py:126) [app/core/tests/test_medida_turno_do_par.py:519](/home/ronald/wt-codex-par-pelo-turno-104635/app/core/tests/test_medida_turno_do_par.py:519) [main `cbb30a957`, app/core/tests/test_medida_turno_do_par.py:130]

Nenhum arquivo ou corpo de função foi alterado nesta volta. `py_compile` e o módulo sobre o resultado do merge ficam [nao verificado]. Nenhum teste novo ou mutante foi criado. [nao verificado]

RESUMO: c28 conflitos_resolvidos=0 contradicoes=1 arquivos=[]

## 10/12 19:39 · sessao 27c6b018acec · FERIADO-TESTE-RELOGIO-SOLTO-1012 · leitura · origem=Code

**Os quatro vizinhos são `SEGURO` para essa virada.** A varredura chega a lavrar com o relógio solto, mas só depois de fechar o chamado, sobre uma célula que a fixture já marcou como folga. `app/chamados/tests/test_varredura_feriado_evento.py:50-70`, `app/chamados/tests/_dia_regularizado.py:5-14`, `app/chamados/models.py:1345-1352`, `app/ponto/services/cartorio.py:2239-2262`. Verificação em execução [nao verificado].

- **`app/chamados/tests/test_varredura_feriado_evento.py` — `SEGURO`.** O arquivo está em `app/chamados/tests`. Usa **10/12/2026**, com controle em **11/12**, e **relógio preso: não**. Ao criar o chamado, o signal chega a `julgar_celula` e retorna porque a célula ainda não existe. `app/chamados/tests/test_varredura_feriado_evento.py:25-29,50-65,72-78` → `app/chamados/signals.py:195-201,222-230` → `app/ponto/services/cartorio.py:2239-2243`. **Depois das 17h e a partir de 11/12: lavra sim, asserts iguais.** A fixture primeiro grava `trabalha=False`. O `on_commit` do feriado chama `reavaliar_dias` → `encerrar` → `reconciliar` → `save` do status → signal → `julgar_celula`. A folga já satisfaz a guarda do fechamento e passa pelo teto no próprio dia a qualquer hora. O chamado de 11/12 fica fora do filtro do evento, e o vigia apenas consulta. `app/chamados/tests/test_varredura_feriado_evento.py:56-94`, `app/chamados/tests/_dia_regularizado.py:5-14`, `app/chamados/signals.py:342-353,222-230`, `app/chamados/services/feriado_reavaliar.py:44-61,64-89`, `app/chamados/models.py:669-684,310-313,1345-1352`, `app/ponto/services/cartorio.py:2244-2262`, `app/ponto/management/commands/reavaliar_ausencias_feriado.py:35-46`.

- **`app/ponto/tests/test_furo_feriado_pelo_juiz.py` — `SEGURO`.** Usa **09 e 10/12/2026**. **Relógio global preso: não.** O funil recebe `agora` fixo às **09h** do dia testado. A fixture grava `nunca_bateu` diretamente, e só o carimbo dessa gravação lê a hora real. **Cartório temporal: não.** `CelulaDia.lavrar_veredito` delega à porta da célula, e `_abrir_chamado` retorna nos vetos de feriado, posto ou célula antes de criar um chamado. **Nos dois cortes, nenhuma lavra adicional e nenhum assert muda.** `app/ponto/tests/test_furo_feriado_pelo_juiz.py:35-42,55-86` → `app/escala/models.py:1832-1842` → `app/ponto/portas/celula.py:1280-1288`; `app/ponto/management/commands/detectar_ausencias.py:618-636,696` → `app/ponto/marcos.py:154-163`.

- **`app/ponto/tests/test_precedencia_vinculo_encerrado.py` — `SEGURO`.** Usa **09, 10, 12, 14, 19, 20, 21, 26 e 31/12/2026**, entre dias consultados e limites dos vínculos. **Relógio preso: não. Cartório temporal: não.** Os asserts chamam `fatos_do_dia` ou `fatos_do_periodo`, que leem a vigência, o feriado e `cel.trabalha`. No caso com célula, o feriado é cadastrado antes de ela existir, e a regeneração do cadastro só seleciona células futuras já existentes. **Nos dois cortes, nenhuma lavra e nenhum assert muda.** `app/ponto/tests/test_precedencia_vinculo_encerrado.py:36-53,74-89,93-110,127-145` → `app/ponto/precedencia.py:242-271,333-387`; `app/core/signals.py:28-36` → `app/ponto/services/cadastro_futuro.py:63-85`.

- **`app/ponto/tests/test_a2_precedencia.py` — `SEGURO`.** A base usa **09, 10 e 12/12/2026** e há casos em **11/12**. **Relógio preso: parcialmente.** Os casos do feriado rodam sem freeze. Quando a ausência aciona `julgar_celula`, ainda não há célula para lavrar. A classe que planta batidas congela a gravação em **06/12** e avança para **20/12** nas leituras. O teste que efetivamente lavra em lote roda com `hoje` e `agora` explícitos em **13/12**. **Nos dois cortes, a lavra do lote ocorre por construção e nenhum assert muda com a hora da máquina.** `app/ponto/tests/test_a2_precedencia.py:74-98,136-157,175-182,200-249,267-272,300-336,480-562` → `app/ponto/signals.py:97-105,158-174` → `app/ponto/services/cartorio.py:2239-2252`; lote → `app/ponto/services/cartorio.py:1035-1049,1431-1459`.

**Censo adicional.** Em `app/ponto/tests`, os outros candidatos têm relógio controlado: `test_lastro_parte2_fecho_no_evento.py` e `test_lastro_parte3_fecho_na_pergunta.py` congelam em 15/12, `test_lote7_fato_de_ausencia_acorda_projecao.py` herda o freeze de 05/11, `test_residuo_alem_da_competencia.py` congela em 18/11 e `test_razao_sobra_c15n_sem_banco.py` usa relógio simulado e lavra simulada nesse cenário. `app/ponto/tests/test_lastro_parte2_fecho_no_evento.py:35-48`, `app/ponto/tests/test_lastro_parte3_fecho_na_pergunta.py:38-53`, `app/ponto/tests/test_lote7_fato_de_ausencia_acorda_projecao.py:56-61,326,419-432`, `app/ponto/tests/test_residuo_alem_da_competencia.py:14-20`, `app/ponto/tests/test_razao_sobra_c15n_sem_banco.py:24-25,66-88,343-375`. A busca estática em `app/escala/tests` retornou zero chamadas literais a `date` ou `datetime` com datas de 10 a 19/12/2026. Datas calculadas indiretamente nessa pasta [nao verificado].

**Caso de referência, fora da contagem dos vizinhos.** No snapshot consultado, o freeze das 10h ainda não aparece no teste que espera `resolvido`. A célula `trabalha=True` já existe quando nasce o chamado. No fim do turno ou em dia passado, o `post_save` pode lavrar antes da reavaliação, e uma lâmpada apagada faz a guarda recusar o fechamento. `app/ponto/tests/test_reavaliar_feriado_pelo_juiz.py:35-42,68-79,94-105` → `app/chamados/signals.py:195-230` → `app/ponto/services/cartorio.py:2239-2262,1431-1459` → `app/chamados/juizes.py:567-575` → `app/chamados/models.py:1366-1373,805-806`.

RESUMO: morde_amanha=0 seguro=4 nao_sei=0

## 10/12 19:31 · sessao c28b42dc5b7d · FERIADO-TESTE-RELOGIO-SOLTO-1012 · construtor · origem=Code

RESUMO: c2 cbb30a9572f3be3f24ed0fc197dd06bd002fe689 | defeito=teste | RED vermelho não | verde não | vizinhos 0/67

Fixei o relógio da classe inteira em **10/12/2026 às 10h de `America/Sao_Paulo`**, a partir de `FERIADO` e antes de `setUpTestData`. Logo após criar o chamado, o teste relê a ata e exige que a chave `lampadas` esteja ausente antes de reavaliar. As quatro asserções originais foram preservadas. [Relógio e fixture](/home/ronald/wt-codex-feriado-teste-relogio-solto-1012-192021/app/ponto/tests/test_reavaliar_feriado_pelo_juiz.py:27) · [Pré-condição e fechamento](/home/ronald/wt-codex-feriado-teste-relogio-solto-1012-192021/app/ponto/tests/test_reavaliar_feriado_pelo_juiz.py:103) [nao verificado]

**RED-CERTO em memória.** Com substitutos para relógio, ORM, lavra e resposta do juiz, a sonda reproduziu às **19h** o `'aberto' != 'resolvido'` do teste original, registrado em `x_falha.txt`. Às **10h**, o caso corrigido passou. Trocar apenas `10` por `19` fez a nova asserção falhar pela presença de `lampadas`. O mutante que substitui `fatos_do_dia` por `CelulaDia.trabalha` em `espurios` deixou o chamado `aberto` às 10h e derrubou a asserção original de fechamento. Os resultados de integração e do mutante no Django ficam [nao verificado]. [Teto do cartório](/home/ronald/wt-codex-feriado-teste-relogio-solto-1012-192021/app/ponto/services/cartorio.py:2251) · [Ponto do mutante](/home/ronald/wt-codex-feriado-teste-relogio-solto-1012-192021/app/chamados/services/feriado_reavaliar.py:34) · [Asserções](/home/ronald/wt-codex-feriado-teste-relogio-solto-1012-192021/app/ponto/tests/test_reavaliar_feriado_pelo_juiz.py:113) [nao verificado]

**Censo de 3 a 17/12/2026.** A leitura do código confirmou `testes_que_mordem=1`. Na mesma classe, os dois casos de troca de escala abrem o chamado sem montar a célula de trabalho, e o chamado de 09/12 fica fora da reavaliação de 10/12. Entre os demais casos com data fixa e relógio solto, `test_varredura_feriado_evento` prepara `trabalha=False` antes do evento, `test_furo_feriado_pelo_juiz` e os vetos de `test_jv1_volta5_posto_do_dia_nos_vetos` passam 09h ao emissor, e `test_precedencia_vinculo_encerrado` consulta o juiz diretamente. [Mesma classe](/home/ronald/wt-codex-feriado-teste-relogio-solto-1012-192021/app/ponto/tests/test_reavaliar_feriado_pelo_juiz.py:86) · [Evento](/home/ronald/wt-codex-feriado-teste-relogio-solto-1012-192021/app/chamados/tests/test_varredura_feriado_evento.py:56) · [Emissor](/home/ronald/wt-codex-feriado-teste-relogio-solto-1012-192021/app/ponto/tests/test_furo_feriado_pelo_juiz.py:55) · [Vetos](/home/ronald/wt-codex-feriado-teste-relogio-solto-1012-192021/app/chamados/tests/test_jv1_volta5_posto_do_dia_nos_vetos.py:49) · [Juiz do dia](/home/ronald/wt-codex-feriado-teste-relogio-solto-1012-192021/app/ponto/tests/test_precedencia_vinculo_encerrado.py:51) [nao verificado]

**Execução Django.** Os dois comandos abaixo saíram com código 1 antes da descoberta dos testes. A contagem estática dos módulos é 4 + 60 + 3. A tentativa adicional com `PYTHONDONTWRITEBYTECODE=1 python3 -m unittest ponto.tests.test_feriado_um_juiz` reportou `Ran 60 tests` e `FAILED (errors=61)`. [Import do runner](/home/ronald/wt-codex-feriado-teste-relogio-solto-1012-192021/app/manage.py:11) · [Primeiro caso sem banco](/home/ronald/wt-codex-feriado-teste-relogio-solto-1012-192021/app/ponto/tests/test_feriado_um_juiz.py:14) · [Guarda C11n](/home/ronald/wt-codex-feriado-teste-relogio-solto-1012-192021/app/ponto/tests/test_feriado_guarda_c11n.py:84) [nao verificado]

```sh
PYTHONDONTWRITEBYTECODE=1 python3 manage.py test ponto.tests.test_reavaliar_feriado_pelo_juiz.ReavaliarFeriadoPerguntaAoJuizTest.test_MORDE_celula_que_nao_leu_o_feriado_nao_decide
PYTHONDONTWRITEBYTECODE=1 python3 manage.py test ponto.tests.test_reavaliar_feriado_pelo_juiz ponto.tests.test_feriado_um_juiz ponto.tests.test_feriado_guarda_c11n
```

```text
ModuleNotFoundError: No module named 'django.core'
ImportError: Couldn't import Django. Are you sure it's installed and available on your PYTHONPATH environment variable? Did you forget to activate a virtual environment?
```

O diff ficou em um único arquivo e passou em `git diff --check`. O commit ficou pendente pela proibição expressa no brief e pela permissão de somente leitura em `.git`. O SHA do resumo é o HEAD da base. [Arquivo alterado](/home/ronald/wt-codex-feriado-teste-relogio-solto-1012-192021/app/ponto/tests/test_reavaliar_feriado_pelo_juiz.py:24) · [Regra do campo `padrao`](/home/ronald/wt-codex-feriado-teste-relogio-solto-1012-192021/app/docs/LEIS.md:144) [nao verificado]

```text
LEI-AKITA 6 | padrao=n/a (instrumento)
OBRA: FERIADO-TESTE-RELOGIO-SOLTO-1012 [nao verificado]
```

## 10/12 19:26 · sessao 20fda8b7e110 · FERIADO-TESTE-RELOGIO-SOLTO-1012 · leitura · origem=Code

RESUMO: defeito=teste origem=app/ponto/services/cartorio.py:2251 testes_que_mordem=1 [nao verificado]

## Origem e regra

O relógio muda **a ata que o fechamento encontra**. Ao criar o chamado, o `post_save` tira o dia do `contexto_json` e chama `julgar_celula`. O cartório lê `_tz.localdate()` na linha 2230. Quando `data == hoje` e a célula indica trabalho, compara `_tz.now()` com o fim do turno na linha 2251. A fixture tem jornada 08h–17h. Às 15h, o cartório retorna antes da lavra. Às 19h, entra na lavra, que grava lâmpadas apagadas para a célula de trabalho sem batidas. `app/chamados/signals.py:195` · `app/chamados/signals.py:227` · `app/chamados/juizes.py:118` · `app/ponto/services/cartorio.py:2230` · `app/ponto/services/cartorio.py:2247` · `app/ponto/services/cartorio.py:1431` · `app/ponto/tests/test_reavaliar_feriado_pelo_juiz.py:35`

`reavaliar_dias` seleciona o chamado nos dois horários. `fatos_do_dia` usa a data do fato, o feriado e o vínculo que cobria o dia. O que muda é `reconciliar()`: sem `lampadas` na ata, `_celula_furada` devolve `None` e `premissa_regularizada` consulta `espurios`. Com uma lâmpada `acesa is False`, `_celula_furada` devolve `True` e a guarda recusa o fechamento antes dessa consulta. Os anexos mostram o efeito na linha 105: `resolvido` às 15h na sonda e `aberto` às 19h. `app/chamados/services/feriado_reavaliar.py:31` · `app/ponto/precedencia.py:341` · `app/ponto/precedencia.py:376` · `app/chamados/juizes.py:571` · `app/chamados/models.py:1366` · `app/chamados/models.py:805` · `app/ponto/tests/test_reavaliar_feriado_pelo_juiz.py:105`

**O defeito é do teste.** O teto temporal permite lavrar no próprio dia após o fim do turno. Para uma data passada, a guarda de entrada exclusiva de `data == hoje` fica fora do caminho. O cartório ainda trata o turno da véspera que continua em curso. A guarda de fechamento dá precedência à ata conclusiva, conforme a regra da célula soberana. O teste cria uma célula sem ata e deixa a hora real decidir se ela chega lavrada à reavaliação. Fixar o relógio no dia seguinte, por si só, também permite a lavra. Os campos `auto_now` e `auto_now_add` são carimbos neste caso. O ramo que muda a partida é o de `localdate()` e `now()`. `app/docs/LEIS.md:71` · `app/docs/LEIS.md:100` · `app/ponto/services/cartorio.py:1542` · `app/ponto/services/cartorio.py:2230` · `app/ponto/services/cartorio.py:2247` · `app/chamados/models.py:80` · `app/escala/models.py:1713`

## Outros testes [nao verificado]

No recorte de **3 a 17/12/2026**, o único teste identificado com a mesma combinação de data fixa, célula de trabalho antes do `post_save` e expectativa de fechamento pela reavaliação é o da linha 94. A falha executada consta do anexo na linha 105. O alcance fora desse recorte e o resultado de uma nova suíte ficam [nao verificado]. `app/ponto/tests/test_reavaliar_feriado_pelo_juiz.py:42` · `app/ponto/tests/test_reavaliar_feriado_pelo_juiz.py:94` · `app/ponto/tests/test_reavaliar_feriado_pelo_juiz.py:105`

- **Mesma classe.** Os dois testes de troca de escala criam o chamado sem montar a célula de trabalho da linha 99. O teste do dia comum grava 09/12, mas `_reavaliar()` envia só 10/12. Esse `aberto` cobre o recorte por data. `app/ponto/tests/test_reavaliar_feriado_pelo_juiz.py:59` · `app/ponto/tests/test_reavaliar_feriado_pelo_juiz.py:75` · `app/ponto/tests/test_reavaliar_feriado_pelo_juiz.py:81` · `app/ponto/tests/test_reavaliar_feriado_pelo_juiz.py:87` · `app/ponto/tests/test_reavaliar_feriado_pelo_juiz.py:107` · `app/chamados/services/feriado_reavaliar.py:81`
- **Mesmo feriado, outras fixtures.** `test_varredura_feriado_evento` usa 10/12 com relógio solto, mas prepara `trabalha=False` antes do evento. `test_furo_feriado_pelo_juiz` passa 09h explicitamente ao emissor e verifica vetos antes da criação do chamado. `test_precedencia_vinculo_encerrado` verifica o veredito do dia diretamente. `app/chamados/tests/test_varredura_feriado_evento.py:26` · `app/chamados/tests/test_varredura_feriado_evento.py:50` · `app/chamados/tests/test_varredura_feriado_evento.py:56` · `app/ponto/tests/test_furo_feriado_pelo_juiz.py:55` · `app/ponto/management/commands/detectar_ausencias.py:618` · `app/ponto/tests/test_precedencia_vinculo_encerrado.py:57`
- **Mesmo serviço, relógios diferentes.** E2 e JV1 já congelam o relógio. `test_paridade_dia_nao_trabalho_fecha` usa `localdate()` em chamadas separadas para criar, regularizar e reavaliar. A virada de meia-noite pode trocar o dia entre essas etapas, uma exposição distinta do caso das 19h. `app/chamados/tests/test_e2_celula_regenerada_reavalia.py:39` · `app/chamados/tests/test_e2_celula_regenerada_reavalia.py:196` · `app/chamados/tests/test_jv1_feriado_vira_vigia.py:38` · `app/ponto/tests/test_reavaliar_catalogo_premissa.py:40` · `app/ponto/tests/test_reavaliar_catalogo_premissa.py:77`

## Cura proposta e RED-CERTO

Congelar `ReavaliarFeriadoPerguntaAoJuizTest` com `freezegun` em **10/12/2026 às 15h de `America/Sao_Paulo`**, desde a preparação até a leitura final. No caso da célula de trabalho, conferir logo após criar o chamado que a ata ainda está sem `lampadas`, depois exigir `resolvido`. Isso fixa a pré-condição que faz o selo consultar o juiz do feriado. O `agora=` de `julgar_celula` só chega ao corpo depois das leituras do teto. `app/ponto/tests/test_reavaliar_feriado_pelo_juiz.py:22` · `app/ponto/tests/test_reavaliar_feriado_pelo_juiz.py:94` · `app/requirements.txt:43` · `app/config/settings/base.py:94` · `app/ponto/services/cartorio.py:2230` · `app/ponto/services/cartorio.py:2260`

O **RED do incidente** é a mesma fixture às 19h, com a asserção original falhando em `aberto != resolvido`. O **RED do selo corrigido** é rodar às 15h com o mutante que troca a consulta a `fatos_do_dia` por `CelulaDia.trabalha`. A célula diz trabalho, o chamado fica aberto e a asserção precisa falhar. O verde com o congelamento e a execução do mutante ficam [nao verificado]. O hash da cópia também fica [nao verificado], pois ela veio sem metadados Git. `app/ponto/tests/test_reavaliar_feriado_pelo_juiz.py:99` · `app/ponto/tests/test_reavaliar_feriado_pelo_juiz.py:105` · `app/chamados/services/feriado_reavaliar.py:34`

## CENSO

escritores:

- `app/ponto/tests/test_reavaliar_feriado_pelo_juiz.py:42` -- fixa o feriado da fixture, cria a célula de trabalho na linha 99 e abre o chamado com a data do fato na linha 70.
- `app/ponto/portas/celula.py:1280` -- grava a ata com as lâmpadas e o veredito. `app/ponto/portas/celula.py:1373` persiste a lavra e `app/ponto/portas/celula.py:1397` carimba a chave `ata.precedencia`.
- `app/chamados/models.py:242` -- grava `status_local` pela porta de estado. `app/chamados/services/feriado_reavaliar.py:54` aciona a nota e a trilha após o fechamento.

leitores:

- `app/chamados/signals.py:230` -- chama o cartório na criação e na mudança de estado do chamado. Batida e ausência chegam ao mesmo cartório por `app/ponto/signals.py:105`, e o vigia de hora por `app/ponto/services/vigia_de_hora.py:183`.
- `app/chamados/signals.py:352` -- reavalia o dia do feriado após o commit. `app/ponto/portas/celula.py:606` reavalia os dias tocados da célula, inclusive pelas portas de mudança da regra do vínculo e do município do posto em `app/colaboradores/services/vinculo.py:913` e `app/colaboradores/services/vinculo.py:962`.
- `app/ponto/management/commands/reavaliar_ausencias_feriado.py:38` -- o vigia lê `universo` e `espurios`. O emissor lê `fatos_do_dia` em `app/ponto/management/commands/detectar_ausencias.py:619` e o cartório lê o mesmo veredito para carimbar a precedência em `app/ponto/services/cartorio.py:2213`.
- `app/chamados/models.py:1366` -- lê a ata e consulta `espurios` quando a célula fica sem resposta. O coletor é lido pelo fecho humano em `app/chamados/models.py:196`, pelo fecho automático em `app/chamados/models.py:805` e pela guarda de reabertura em `app/chamados/models.py:1416`.

DECISOES:

- Prender o relógio na classe de teste, antes da criação do chamado, e conferir que a célula chega sem lâmpadas à reavaliação. A regra temporal e a autoridade da ata sustentam esse recorte. `app/ponto/tests/test_reavaliar_feriado_pelo_juiz.py:22` · `app/ponto/services/cartorio.py:2247` · `app/chamados/juizes.py:571`

perguntas de lei: 0

## 10/12 19:26 · sessao b178e20b461f · TOLERANCIA-SEM-LEITOR · leitura · origem=Code

RESUMO: DIVERGE itens_divergentes=1

| item | vivo (arquivo:linha) | confere? |
|---|---|---|
| (a) Quatro linhas do motor | **`:2255`** registra `delta_entrada_min` no diagnóstico de cadastro. A assinatura de `_julgar_pontualidade` está em **`:2265`**. `app/ponto/motor_calculo_v2.py:2255`, `app/ponto/motor_calculo_v2.py:2265`<br>**`:2296`** devolve `periodo` quando não há escala. A leitura dos marcos com `_md(e.date())` está em **`:2306`**. `app/ponto/motor_calculo_v2.py:2295`, `app/ponto/motor_calculo_v2.py:2306`<br>**`:3601`** está em branco. A chamada do Comercial a `_julgar_pontualidade` está em **`:3600`**. `app/ponto/motor_calculo_v2.py:3600`, `app/ponto/motor_calculo_v2.py:3601`<br>**`:3859`** declara `MotorTurnoPartidoNoturno`. A chamada do 12x36 com escala está em **`:3856`**. `app/ponto/motor_calculo_v2.py:3856`, `app/ponto/motor_calculo_v2.py:3859` | **DIVERGE.** Os quatro endereços do aval apontam para outros trechos na cópia. `x_aval.txt:1`, `x_c3.md:3`, `x_c3.md:5` |
| (b) Juiz e assinatura | O motor consulta `turnos_de_batidas` por `_turnos_do_juiz` e mapeia as entradas para `data_turno` em `_dia_do_turno`. O cálculo mensal já passa `dia_jornada=data_jornada`. Comercial e 12x36 com escala já recebem `*, dia_jornada=None`. Nas chamadas reais, `:3600` e `:3856`, o repasse seria `dia_jornada=dia_jornada`, com a assinatura `_julgar_pontualidade(self, periodo, entrada, saida, e, *, dia_jornada=None)`. Para cálculo avulso, o leitor existente é `_dia_do_turno_do_par(entrada)`. `app/ponto/turnos.py:1526`, `app/ponto/motor_calculo_v2.py:970`, `app/ponto/motor_calculo_v2.py:987`, `app/ponto/motor_calculo_v2.py:1039`, `app/ponto/motor_calculo_v2.py:2743`, `app/ponto/motor_calculo_v2.py:3500`, `app/ponto/motor_calculo_v2.py:3600`, `app/ponto/motor_calculo_v2.py:3845`, `app/ponto/motor_calculo_v2.py:3856` | **Confere.** |
| (c) Escopo literal do `!` | O aval repete exatamente os quatro números pedidos pelo c3, `:2255 :2296 :3601 :3859`. A divergência desses números com o código está em (a). `x_aval.txt:1`, `x_c3.md:3`, `x_c3.md:5`, `x_parei.txt:3` | **Confere no texto.** |
| (d) Seis comportamentos do núcleo | 1. Marco anterior ao pouso do núcleo.<br>2. Negativa sem aval vinculado à obra.<br>3. Cabeçalho citado vira aval exigível.<br>4. Exigência além do aval mais recente.<br>5. Restrição de posição da dispensa.<br>6. Citação do rito vira veredicto vermelho.<br>Os seis estão nomeados no laudo, e o aval manda congelar o núcleo até depois da homologação da comp 11. `x_nucleo.md:43–48`, `x_aval.txt:1` | **Confere.** | [nao verificado]
| (e) PAR e INTERVALO | `PAR-PELO-TURNO` e `INTERVALO-PRE-ASSINALADO-CONTRATO` constam como obras vivas no recorte. O aval das 17:45 põe o pouso da tolerância depois do comboio PAR+INTERVALO. `x_vivo.txt` (`PROMPTS.md:3677`, `PROMPTS.md:3651`, `BACKLOG.md:2867`, `PROMPTS.md:3676`) | **Confere.** | [nao verificado]

A conferência usou a cópia fornecida. A identidade do objeto Git do `HEAD` é [nao verificado].

## 10/12 19:23 · sessao 46965ed70e88 · INVENTARIO-PELA-REGRA · leitura · origem=Code

RESUMO: CONFERE bug=1 cadastro=0 dp=0 unidade=0 igual=0 nao_sei=9

O aval V2 corresponde ao registro de 19:05 no PROMPTS vivo, e o BACKLOG vivo registra a rodada V2 às 19:06. O V2 substitui o aval de 18:45. A classificação conta um caso por ID. O único `bug` confirmado neste recorte é a perda da pausa de 16/11 no ID 868. `x_aval.txt:1`, `x_vivo.txt:3686`, `x_vivo.txt:2860`, `x_saida_sonda.jsonl:29`, `x_contraprova_independente.md:35`, `app/docs/BACKLOG.md:2510`

Usei em J o `fechamento_em_memoria_h` da linha `tipo=total`. Os dez totais coincidem com `hasner_aberto_h` e têm status `aberto`. A versão definitiva da folha, a janela efetiva do Domínio e a unidade dos valores da rubrica 243 no Domínio estão [nao verificado]. O hash Git da cópia está [nao verificado]. Os deltas abaixo são Hasner menos a referência indicada, com a duração arredondada ao minuto. Para a rubrica 243, o delta contra F é aritmético e a duração indicada só se aplica se F estiver em horas. Onde a contraprova mostra `—` no Domínio, o zero de F é apenas o valor histórico exibido na planilha. `x_saida_sonda.jsonl:34,66,98,130,162,194,226,258,290,322`, `x_planilha.txt:3-12,41-43,47`, `x_contraprova_independente.md:15-16,22-30,40-50`

### Confronto dos dez casos

| Caso / ID / rubrica | Hasner pós-pouso | Domínio F e delta | Contraprova independente e classe | [nao verificado]
|---|---:|---|---|
| **1 / 868 / 25** | **112,29 h** | 109,76 h. **+2h32 (+2,53 h)**. | **`bug` — `MOTOR-LE-O-TURNO`** pela pausa perdida em 16/11. Contra o cenário de 103,2089 h, ainda sem 14/11, **+9h05 (+9,0811 h)**. Contra 102,0661 h, com mais 60 min de pausa em 18/11, **+10h13 (+10,2239 h)**. O total independente definitivo está [nao verificado]. `x_planilha.txt:3`, `x_saida_sonda.jsonl:27-34`, `x_contraprova_independente.md:26,34-38`, `app/docs/BACKLOG.md:2510` |
| **6 / 252 / 243** | **8,32 h** | 64,00. **−55,68** (−55h41 se F estiver em horas). | **`nao_sei`**. Contra a supressão aritmética de 6,6983 h com mínimo de 60 min, **+1h37 (+1,6217 h)**. Contra 2,1983 h com 30 min, **+6h07 (+6,1217 h)**. O corte de 15 min explica a diferença no cálculo. Faltam a regra aplicável às pausas curtas e a composição e unidade dos 64 do DP [nao verificado]. Obra da rubrica `INTERVALO-PRE-ASSINALADO-CONTRATO`. `x_planilha.txt:8,42`, `x_saida_sonda.jsonl:182-194`, `x_contraprova_independente.md:46,56-67`, `app/ponto/turnos.py:478-482,525-529`, `app/docs/BACKLOG.md:2863` |
| **10 / 263 / 243** | **8,00 h** | 0,00. **+8,00** (+8h00 se F estiver em horas). | **`nao_sei`**. Nos 15 dias com quatro marcas alternadas, o motor dá 0 h. Contra os 7,4697 min brutos do cenário de 60 min, **−0h07 (−0,1245 h)** no mesmo subconjunto. No cenário de 30 min, **0h00 (0,00 h)** nesse subconjunto. Falta resolver as marcas irregulares e confirmar o intervalo dos oito dias que geraram a rubrica [nao verificado]. Obra da rubrica `INTERVALO-PRE-ASSINALADO-CONTRATO`. `x_planilha.txt:12,42`, `x_saida_sonda.jsonl:291-322`, `x_contraprova_independente.md:50,74`, `app/docs/BACKLOG.md:2863` |
| **8 / 835 / 243** | **15,00 h** | 0,00. **+15,00** (+15h00 se F estiver em horas). | **`nao_sei`**. Contra supressão integral nos 15 plantões previstos, **0h00 (0,00 h)**. Incluindo também 15/11, se comprovados trabalho e supressão, **−1h00 (−1,00 h)**. Faltam o gozo efetivo dos intervalos e a confirmação do plantão em folga [nao verificado]. Obra da rubrica `INTERVALO-PRE-ASSINALADO-CONTRATO`. `x_planilha.txt:10,42`, `x_saida_sonda.jsonl:227-258`, `x_contraprova_independente.md:48,73`, `app/docs/BACKLOG.md:2863` |
| **9 / 190 / 243** | **14,00 h** | 0,00. **+14,00** (+14h00 se F estiver em horas). | **`nao_sei`**. Contra o cenário de 14 pausas integralmente suprimidas e indenizáveis, **0h00 (0,00 h)**. Em 05/11 a sonda mostra ausência, sem batidas e com 0 h. Faltam os espelhos ou outra evidência do gozo e da condição de indenização nos 14 plantões [nao verificado]. Obra da rubrica `INTERVALO-PRE-ASSINALADO-CONTRATO`. `x_planilha.txt:11,42`, `x_saida_sonda.jsonl:259-290`, `x_contraprova_independente.md:49,73`, `app/docs/BACKLOG.md:2863` |
| **2 / 982 / 25** | **105,00 h** | 0,00 h. **+105h00 (+105,00 h)**. | **`nao_sei`**. Contra 15 × 7 h em hora cheia, **0h00 (0,00 h)**, condicionado à aplicação da CCT e à ausência de pausa noturna usufruída. Faltam o gozo da pausa, a confirmação do vínculo e a origem do zero no Domínio [nao verificado]. `x_planilha.txt:4`, `x_saida_sonda.jsonl:35-66`, `x_contraprova_independente.md:18,27,71`, `x_classe_c1.md:6` |
| **3 / 980 / 25** | **0,00 h** | 102,90 h. **−102h54 (−102,90 h)**. | **`nao_sei`**. A V2 entrega o total do ID 980 e 31 dias sem marcas na base consultada. A contraprova também encontrou zero marcas e 16 dias previstos. O total independente de trabalho e a origem dos 102,90 h estão [nao verificado]. `x_planilha.txt:5`, `x_saida_sonda.jsonl:67-98`, `x_contraprova_independente.md:28,75`, `x_classe_c1.md:7` |
| **4 / 499 / 25** | **0,00 h** | 96,00 h. **−96h00 (−96,00 h)**. | **`nao_sei`**. As duas fontes mostram 16 dias previstos e nenhuma marca. As 96 h equivalem aritmeticamente a 16 plantões de 6 h noturnas de relógio com pausa de 1 h. O trabalho nesses plantões e a origem do lançamento estão [nao verificado]. `x_planilha.txt:6`, `x_saida_sonda.jsonl:99-130`, `x_contraprova_independente.md:18,29,75`, `x_classe_c1.md:16` |
| **5 / 85 / 25** | **81,44 h** | 0,00 h. **+81h26 (+81,44 h)**. | **`nao_sei`**. Contra 81,79 h com extensão integral e sem pausa noturna, **−0h21 (−0,35 h)**. Contra 64,00 h reduzidas sem extensão e sem pausa, **+17h26 (+17,44 h)**. A diferença de cerca de 21 min no primeiro cenário coincide com o recorte das saídas efetivas para 07:00 em 21/10 e 06/11, aplicado o fator 8/7. Faltam a regra aplicável ao vínculo intermitente, as pausas e a origem do zero no Domínio [nao verificado]. `x_planilha.txt:7`, `x_saida_sonda.jsonl:131,147,161-162`, `x_contraprova_independente.md:30,76` | [nao verificado]
| **7 / 186 / 243** | **0,00 h** | 18,00. **−18,00** (−18h00 se F estiver em horas). | **`nao_sei`**. As duas fontes mostram 18 dias previstos e nenhuma marca na base. Faltam o espelho ou documento de indenização e a natureza e unidade das 18 referências [nao verificado]. `x_planilha.txt:9,42`, `x_saida_sonda.jsonl:195-226`, `x_contraprova_independente.md:47,75` |

### Evidência dos quatro sinais de excesso

- **868, noturno.** Nos nove `E/E/E/S`, o motor aceitou a janela entre as duas marcas internas e somou **60,9470 h**, o mesmo subtotal do cenário condicional independente. Em **14/11**, `E/S/S`, o motor tomou as pontas externas, registrou 420 min e pagou **8,0000 h**. O papel da saída à 01:00 e o retorno estão [nao verificado]. Em **16/11**, `E/S/E/S`, a pausa de **56min36s** ficou fora de `pausas_aceitas`. O motor apurou **8,0000 h**, contra **6,9219 h** com o desconto, excesso localizado de **+1h05 (+1,0781 h)**. O desvio mensal de cerca de 9 h combina as **8 h sem contraprova conclusiva de 14/11** e a **pausa perdida em 16/11**. O ponto exato do pareamento em que a pausa se perdeu está [nao verificado]. `x_saida_sonda.jsonl:3-19,27-34`, `x_contraprova_independente.md:34-38`, `app/ponto/motor_calculo_v2.py:2167-2181`, `app/docs/BACKLOG.md:2510`
- **252, intrajornada.** O motor aceitou **22,7625 min em 12/11** e **18,3186 min em 16/11**. Nos outros sete dias, as pausas entre **12,8141 e 14,6437 min** somaram **97,0202 min** e entraram como zero gozado. Essa soma explica integralmente o desvio entre **8,315315 h** do motor antes do arredondamento e **6,698312 h** do cenário independente de 60 min. O código aplica piso de 15 min ao reconhecimento da pausa. O BACKLOG da obra registra o tratamento do intervalo pré-assinalado sem batida e preserva o tratamento atual da batida curta. `x_saida_sonda.jsonl:182-194`, `x_contraprova_independente.md:56-67`, `app/ponto/turnos.py:478-482,525-529`, `app/docs/BACKLOG.md:2863`
- **263, intrajornada.** As **8 h** vieram de **21–23 e 26–29/10 e 03/11**, 1 h por dia com zero gozado na conta. Em **30 e 31/10**, também houve marca extra, mas o motor reconheceu pausas de **63,0021** e **78,9561 min**, com rubrica zero. Os **7,4697 min** da contraprova pertencem ao grupo com quatro marcas alternadas. Nesse grupo, o código zera a supressão diária de até 10 min e a sonda registra zero. A aplicação correta da tolerância ao caso permanece [nao verificado]. `x_saida_sonda.jsonl:291-322`, `x_contraprova_independente.md:50`, `app/ponto/motor_calculo_v2.py:66-69,3080-3086,3538-3543`
- **835 e 190, intrajornada.** Nos dias que somaram a rubrica, a sonda mostra só as batidas externas e **60 min devidos, 0 min gozados na conta e 60 min indenizados** por dia. No 835, o template atual aponta intervalo indenizável. Em **15/11**, a sonda marcou folga trabalhada e usou a entrada como ambas as pontas do período efetivo, com rubrica zero. No 190, **05/11** aparece como ausência e a contraprova registra atestado aprovado. O código da cópia não consulta `intervalo_indenizavel` nessa decisão. O gozo histórico e os requisitos para enquadrar esses dias no contrato da obra estão [nao verificado]. `x_saida_sonda.jsonl:227-290`, `x_contraprova_independente.md:48-49`, `app/ponto/motor_calculo_v2.py:925-935,3064-3092`, `app/docs/BACKLOG.md:2863`

### Memória diária e células para gravação

O CSV usa vírgula decimal. Na aba `Memoria`, cada célula de caso traz `batidas locais | célula de escala | motor_h`. O sinal `+` marca batida no dia seguinte e `∅` indica lista de batidas vazia na sonda. As horas diárias aparecem com até seis casas decimais. Para rastrear cada célula diária, a linha do anexo é **linha da aba + 1 + 32 × (caso − 1)**. A legenda usa `tipo_ata/tipo` e os horários dos marcos em ordem. `x_saida_sonda.jsonl:3-322`, `x_planilha.txt:2,43-44`

```csv
aba;celula;valor
Amostra 10 casos;J2;112,29
Amostra 10 casos;M2;bug | MOTOR-LE-O-TURNO | 16/11 pausa de 56min36s sem desconto (+1,0781 h). Papel das marcas de 14/11 [nao verificado]. x_saida_sonda.jsonl:27-34
Amostra 10 casos;J3;105,00
Amostra 10 casos;M3;nao_sei | 105 h no cenário de hora cheia e sem pausa noturna. Pausas, vínculo e origem do zero no DP [nao verificado]. x_contraprova_independente.md:27
Amostra 10 casos;J4;0,00
Amostra 10 casos;M4;nao_sei | ID apurado na V2, sem marcas na base. Espelho alternativo e origem das 102,90 h [nao verificado]. x_saida_sonda.jsonl:67-98 x_contraprova_independente.md:28
Amostra 10 casos;J5;0,00
Amostra 10 casos;M5;nao_sei | 16 previstos sem marcas na base. Espelho e origem das 96 h [nao verificado]. x_contraprova_independente.md:29
Amostra 10 casos;J6;81,44
Amostra 10 casos;M6;nao_sei | Diferença de −0,35 h frente à extensão bruta. Regra do vínculo, pausas e origem do zero no DP [nao verificado]. x_saida_sonda.jsonl:131-162 x_contraprova_independente.md:30
Amostra 10 casos;J7;8,32
Amostra 10 casos;M7;nao_sei | INTERVALO-PRE-ASSINALADO-CONTRATO | Corte de 15 min excluiu sete pausas (97,0202 min). Regra aplicável e composição e unidade dos 64 do DP [nao verificado]. x_saida_sonda.jsonl:182-194 app/ponto/turnos.py:478-482,525-529
Amostra 10 casos;J8;0,00
Amostra 10 casos;M8;nao_sei | 18 previstos sem marcas na base. Espelho, fundamento e unidade das 18 referências [nao verificado]. x_contraprova_independente.md:47
Amostra 10 casos;J9;15,00
Amostra 10 casos;M9;nao_sei | INTERVALO-PRE-ASSINALADO-CONTRATO | 15 × 1 h em dias previstos. Gozo e plantão de 15/11 [nao verificado]. x_saida_sonda.jsonl:227-258 x_contraprova_independente.md:48
Amostra 10 casos;J10;14,00
Amostra 10 casos;M10;nao_sei | INTERVALO-PRE-ASSINALADO-CONTRATO | 14 × 1 h com pares externos. Gozo e condição de indenização [nao verificado]. x_saida_sonda.jsonl:259-290 x_contraprova_independente.md:49
Amostra 10 casos;J11;8,00
Amostra 10 casos;M11;nao_sei | INTERVALO-PRE-ASSINALADO-CONTRATO | 8 × 1 h em dias de sequência irregular. Papéis das marcas e gozo [nao verificado]. x_saida_sonda.jsonl:291-322
Memoria;A1;Dia da jornada
Memoria;B1;Caso 1 | ID 868 | rubrica 25
Memoria;C1;Caso 2 | ID 982 | rubrica 25
Memoria;D1;Caso 3 | ID 980 | rubrica 25
Memoria;E1;Caso 4 | ID 499 | rubrica 25
Memoria;F1;Caso 5 | ID 85 | rubrica 25
Memoria;G1;Caso 6 | ID 252 | rubrica 243
Memoria;H1;Caso 7 | ID 186 | rubrica 243
Memoria;J1;Caso 8 | ID 835 | rubrica 243
Memoria;K1;Caso 9 | ID 190 | rubrica 243
Memoria;L1;Caso 10 | ID 263 | rubrica 243
Memoria;A2;2026-10-21
Memoria;A3;2026-10-22
Memoria;A4;2026-10-23
Memoria;A5;2026-10-24
Memoria;A6;2026-10-25
Memoria;A7;2026-10-26
Memoria;A8;2026-10-27
Memoria;A9;2026-10-28
Memoria;A10;2026-10-29
Memoria;A11;2026-10-30
Memoria;A12;2026-10-31
Memoria;A13;2026-11-01
Memoria;A14;2026-11-02
Memoria;A15;2026-11-03
Memoria;A16;2026-11-04
Memoria;A17;2026-11-05
Memoria;A18;2026-11-06
Memoria;A19;2026-11-07
Memoria;A20;2026-11-08
Memoria;A21;2026-11-09
Memoria;A22;2026-11-10
Memoria;A23;2026-11-11
Memoria;A24;2026-11-12
Memoria;A25;2026-11-13
Memoria;A26;2026-11-14
Memoria;A27;2026-11-15
Memoria;A28;2026-11-16
Memoria;A29;2026-11-17
Memoria;A30;2026-11-18
Memoria;A31;2026-11-19
Memoria;A32;2026-11-20
Memoria;B2;E18:57:46.584 E+02:03:03.137 E+02:56:06.433 S+06:56:30.828 | T1 | 6,989430
Memoria;B3;∅ | F | 0
Memoria;B4;E18:58:57.480 E+01:46:43.224 E+02:45:19.024 S+06:53:46.993 | T1 | 6,883873
Memoria;B5;∅ | F | 0
Memoria;B6;E18:58:20.600 E+01:45:07.829 E+02:37:24.070 S+06:53:11.062 | T1 | 7,004368
Memoria;B7;∅ | F | 0
Memoria;B8;E18:59:46.223 E+01:47:22.944 E+02:49:33.190 S+06:51:44.696 | T1 | 6,815795
Memoria;B9;∅ | F | 0
Memoria;B10;E18:45:42.547 E+01:50:53.666 E+03:25:19.651 S+07:00:28.996 | T1 | 6,201275
Memoria;B11;∅ | F | 0
Memoria;B12;E18:54:38.662 E+02:11:53.919 E+03:25:56.003 S+06:55:21.024 | T1 | 6,589815
Memoria;B13;∅ | F | 0
Memoria;B14;E18:58:59.062 E+01:46:38.814 E+02:49:08.215 S+06:51:11.910 | T1 | 6,809714
Memoria;B15;∅ | F | 0
Memoria;B16;E19:14:45.947 E+01:55:06.241 E+02:53:15.611 S+06:59:02.386 | T1 | 6,892263
Memoria;B17;∅ | F | 0
Memoria;B18;E18:45:32.283 E+02:00:05.923 E+03:05:10.416 S+06:53:05.567 | T1 | 6,760478
Memoria;B19;∅ | F | 0
Memoria;B20;E18:57:56.596122 S+03:00:00 E+04:00:00 S+07:00:00 | T2 | 6,857143
Memoria;B21;∅ | F | 0
Memoria;B22;E19:02:41.698 S+01:45:55.764 E+02:40:57.033 S+06:51:36.943 | T2 | 6,951978
Memoria;B23;∅ | F | 0
Memoria;B24;E18:57:15.612976 S+02:43:07.753764 E+03:52:45.460641 S+06:45:07.125765 | T2 | 6,673744
Memoria;B25;∅ | F | 0
Memoria;B26;E18:42:28.063 S+01:00:00 S+07:03:40.659 | T2 | 8
Memoria;B27;∅ | F | 0
Memoria;B28;E19:16:15.037 S+03:39:16.930367 E+04:35:52.976216 S+06:49:36.116763 | T2 | 8
Memoria;B29;∅ | F | 0
Memoria;B30;E19:03:41.300 S+06:46:55.948 | T2 | 8
Memoria;B31;∅ | F | 0
Memoria;B32;E19:00:00 S+01:00:00 E+02:00:00 S+07:00:00 | T2 | 6,857143
Memoria;C2;∅ | F | 0
Memoria;C3;E18:01:18.975 S+06:00:49.736 | T3 | 7
Memoria;C4;∅ | F | 0
Memoria;C5;E18:14:46.695778 S+06:03:21.366340 | T3 | 7
Memoria;C6;∅ | F | 0
Memoria;C7;E18:02:47.694 S+06:00:17.269 | T3 | 7
Memoria;C8;∅ | F | 0
Memoria;C9;E17:10:02.955 S+06:00:33.384 | T3 | 7
Memoria;C10;∅ | F | 0
Memoria;C11;E17:57:56.166 S+06:00:05 | T3 | 7
Memoria;C12;∅ | F | 0
Memoria;C13;E17:52:42.013 S+06:01:06.898 | T3 | 7
Memoria;C14;∅ | F | 0
Memoria;C15;E17:56:25.644 S+06:00:24.514 | T3 | 7
Memoria;C16;∅ | F | 0
Memoria;C17;E17:45:32.613 S+05:56:23.321 | T3 | 7
Memoria;C18;∅ | F | 0
Memoria;C19;E17:55:24.432 S+06:00:30.279 | T3 | 7
Memoria;C20;∅ | F | 0
Memoria;C21;E17:55:50.280 S+06:00:27.423 | T3 | 7
Memoria;C22;∅ | F | 0
Memoria;C23;E17:55:08.605 S+06:03:31.477 | T3 | 7
Memoria;C24;∅ | F | 0
Memoria;C25;E17:54:04.611 S+06:00:16.714 | T3 | 7
Memoria;C26;∅ | F | 0
Memoria;C27;E17:51:48.139 S+06:00:44.836 | T3 | 7
Memoria;C28;∅ | F | 0
Memoria;C29;E17:55:51.074 S+06:00:37.819 | T3 | 7
Memoria;C30;∅ | F | 0
Memoria;C31;E17:49:04.929 S+06:00:10.764 | T3 | 7
Memoria;C32;∅ | F | 0
Memoria;D2;∅ | T4 | 0
Memoria;D3;∅ | T2 | 0
Memoria;D4;∅ | F | 0
Memoria;D5;∅ | T2 | 0
Memoria;D6;∅ | F | 0
Memoria;D7;∅ | T2 | 0
Memoria;D8;∅ | F | 0
Memoria;D9;∅ | T2 | 0
Memoria;D10;∅ | F | 0
Memoria;D11;∅ | T2 | 0
Memoria;D12;∅ | F | 0
Memoria;D13;∅ | T2 | 0
Memoria;D14;∅ | F | 0
Memoria;D15;∅ | T2 | 0
Memoria;D16;∅ | F | 0
Memoria;D17;∅ | T2 | 0
Memoria;D18;∅ | F | 0
Memoria;D19;∅ | T2 | 0
Memoria;D20;∅ | F | 0
Memoria;D21;∅ | T2 | 0
Memoria;D22;∅ | F | 0
Memoria;D23;∅ | T2 | 0
Memoria;D24;∅ | F | 0
Memoria;D25;∅ | T2 | 0
Memoria;D26;∅ | F | 0
Memoria;D27;∅ | T2 | 0
Memoria;D28;∅ | F | 0
Memoria;D29;∅ | T2 | 0
Memoria;D30;∅ | F | 0
Memoria;D31;∅ | T2 | 0
Memoria;D32;∅ | F | 0
Memoria;E2;∅ | T5 | 0
Memoria;E3;∅ | F | 0
Memoria;E4;∅ | T5 | 0
Memoria;E5;∅ | F | 0
Memoria;E6;∅ | T5 | 0
Memoria;E7;∅ | F | 0
Memoria;E8;∅ | T5 | 0
Memoria;E9;∅ | F | 0
Memoria;E10;∅ | T5 | 0
Memoria;E11;∅ | F | 0
Memoria;E12;∅ | T5 | 0
Memoria;E13;∅ | F | 0
Memoria;E14;∅ | T5 | 0
Memoria;E15;∅ | F | 0
Memoria;E16;∅ | T5 | 0
Memoria;E17;∅ | F | 0
Memoria;E18;∅ | T5 | 0
Memoria;E19;∅ | F | 0
Memoria;E20;∅ | T5 | 0
Memoria;E21;∅ | F | 0
Memoria;E22;∅ | T5 | 0
Memoria;E23;∅ | F | 0
Memoria;E24;∅ | T5 | 0
Memoria;E25;∅ | F | 0
Memoria;E26;∅ | T5 | 0
Memoria;E27;∅ | F | 0
Memoria;E28;∅ | T5 | 0
Memoria;E29;∅ | F | 0
Memoria;E30;∅ | T5 | 0
Memoria;E31;∅ | F | 0
Memoria;E32;∅ | T5 | 0
Memoria;F2;E18:51:38.797 S+07:17:39.235 | TF | 10,285714
Memoria;F3;∅ | F | 0
Memoria;F4;E18:53:26.300 S+06:57:25.232 | TF | 10,236582
Memoria;F5;∅ | F | 0
Memoria;F6;∅ | F | 0
Memoria;F7;∅ | F | 0
Memoria;F8;∅ | F | 0
Memoria;F9;∅ | F | 0
Memoria;F10;E18:50:36.311 S+06:55:05.920 | TF | 10,192356
Memoria;F11;∅ | F | 0
Memoria;F12;∅ | F | 0
Memoria;F13;∅ | F | 0
Memoria;F14;E18:51:11.057 S+06:53:51.476 | TF | 10,168723
Memoria;F15;∅ | F | 0
Memoria;F16;∅ | F | 0
Memoria;F17;∅ | F | 0
Memoria;F18;E20:50:11.092 S+07:00:45.659 | TF | 10,285714
Memoria;F19;∅ | F | 0
Memoria;F20;∅ | F | 0
Memoria;F21;∅ | F | 0
Memoria;F22;E20:50:07.871 S+06:57:09.956 | TF | 10,231732
Memoria;F23;∅ | F | 0
Memoria;F24;E20:50:50.449 S+06:59:24.271 | TF | 10,274372
Memoria;F25;∅ | F | 0
Memoria;F26;∅ | F | 0
Memoria;F27;∅ | F | 0
Memoria;F28;∅ | F | 0
Memoria;F29;∅ | F | 0
Memoria;F30;∅ | F | 0
Memoria;F31;∅ | F | 0
Memoria;F32;E17:25:04.136 S+06:32:42.005 | TF | 9,765716
Memoria;G2;∅ | A6 | 0
Memoria;G3;∅ | A6 | 0
Memoria;G4;∅ | A6 | 0
Memoria;G5;∅ | AF | 0
Memoria;G6;∅ | AF | 0
Memoria;G7;∅ | A6 | 0
Memoria;G8;∅ | A6 | 0
Memoria;G9;∅ | A6 | 0
Memoria;G10;∅ | A6 | 0
Memoria;G11;∅ | A6 | 0
Memoria;G12;∅ | AF | 0
Memoria;G13;∅ | AF | 0
Memoria;G14;∅ | AF | 0
Memoria;G15;∅ | A6 | 0
Memoria;G16;∅ | A6 | 0
Memoria;G17;∅ | A6 | 0
Memoria;G18;∅ | A6 | 0
Memoria;G19;∅ | AF | 0
Memoria;G20;∅ | F | 0
Memoria;G21;E06:53:57.190 S12:38:57.361 E12:52:30.695 S17:04:04.027 | T6 | 1
Memoria;G22;E06:56:29.306 S12:39:15.756 E12:52:43.532 S17:07:30.572 | T6 | 1
Memoria;G23;E06:54:01.943 S12:39:59.039 E12:52:47.886 S17:04:51.953 | T6 | 1
Memoria;G24;E06:53:17.257 S12:37:42.666 E13:00:28.415 S17:04:04.605 | T6 | 0,620625
Memoria;G25;E06:52:35.558 S12:35:52.884 E12:49:49.424 S17:03:14.197 | T6 | 1
Memoria;G26;∅ | F | 0
Memoria;G27;∅ | F | 0
Memoria;G28;E06:51:57.631 S12:47:25.038 E13:05:44.154 S17:05:35.821 | T6 | 0,694690
Memoria;G29;E06:52:58.291 S12:50:38.567 E13:05:17.190 S17:05:21.791 | T6 | 1
Memoria;G30;E06:51:08.344 S12:37:14.842 E12:51:21.893 S17:01:03.662 | T6 | 1
Memoria;G31;E06:53:57.430 S12:35:45.352 E12:50:14.392 S17:07:21.630 | T6 | 1
Memoria;G32;∅ | F | 0
Memoria;H2;∅ | T7 | 0
Memoria;H3;∅ | T7 | 0
Memoria;H4;∅ | F | 0
Memoria;H5;∅ | F | 0
Memoria;H6;∅ | F | 0
Memoria;H7;∅ | T7 | 0
Memoria;H8;∅ | T7 | 0
Memoria;H9;∅ | T7 | 0
Memoria;H10;∅ | T7 | 0
Memoria;H11;∅ | F | 0
Memoria;H12;∅ | F | 0
Memoria;H13;∅ | F | 0
Memoria;H14;∅ | T7 | 0
Memoria;H15;∅ | T7 | 0
Memoria;H16;∅ | T7 | 0
Memoria;H17;∅ | T7 | 0
Memoria;H18;∅ | F | 0
Memoria;H19;∅ | F | 0
Memoria;H20;∅ | F | 0
Memoria;H21;∅ | T7 | 0
Memoria;H22;∅ | T7 | 0
Memoria;H23;∅ | T7 | 0
Memoria;H24;∅ | T7 | 0
Memoria;H25;∅ | F | 0
Memoria;H26;∅ | F | 0
Memoria;H27;∅ | F | 0
Memoria;H28;∅ | T7 | 0
Memoria;H29;∅ | T7 | 0
Memoria;H30;∅ | T7 | 0
Memoria

[truncado em 20000 de 25539 caracteres]

## 10/12 19:21 · sessao c84f26210ffe · INVENTARIO-PELA-REGRA · leitura · origem=Code

RESUMO: CONFERE escritores=19 eventos=29 portas=11 coberto=37 obra=18 sem_dono=4

**Passo 0.** O escopo do aval confere com a cópia. A ordem viva inclui `FOLHA-ONLINE-DEFASAGEM-DO-GRAVADO`, cuja linha registra a relavra de controle da competência 11. A L-095 põe a lavra no evento, e a exceção da L-113 corresponde à guarda de 09/2026 no código. O mapa e a contagem ficam no chat pela regra de só leitura. `x_aval.txt:1` · `app/docs/BACKLOG.md:1996` · `app/docs/BACKLOG.md:2589` · `app/docs/LEIS.md:113` · `app/docs/LEIS.md:156` · `app/ponto/services/fechamento.py:39`

A conferência usou a cópia no diretório com o hash informado. A identidade do commit pelo Git e o estado atual da produção ficam **[nao verificado]**. O dado anexado registra **417 de 602 fechamentos alterados (69,3%)** na relavra de controle de 24/11. O resultado atual dos dois medidores fica **[nao verificado]**. `x_backlog_folha.txt:2589` · `app/docs/BACKLOG.md:2589`

## Escritores do gravado

A contagem usa uma linha por função ou script responsável pela mutação e inclui os dois efeitos indiretos declarados nas chaves estrangeiras. Os chamadores do recálculo aparecem na linha do escritor e no mapa de eventos. `app/core/portas.py:503` · `app/ponto/models.py:318` · `app/ponto/models.py:475`

| Item | Sítio, causa e chamador | Dono |
|---|---|---|
| 1 | **Mensal — `recalcular_fechamento_mes`.** Cria com `get_or_create`, salva o aberto e atualiza os demais estados em lote. Chamam a view Recalcular, o comando `recalcular_fechamento --apply`, `simular_folha --recalcular`, a porta de evento, o consumidor do cron e a regeneração em exportada. `app/ponto/services/fechamento.py:1166` · `app/ponto/services/fechamento.py:1369` · `app/ponto/services/fechamento.py:1385` · `app/ponto/views.py:1276` · `app/ponto/management/commands/recalcular_fechamento.py:130` · `app/folha/management/commands/simular_folha.py:123` · `app/ponto/services/fechamento.py:2194` · `app/chamados/reconciliador.py:1650` · `app/ponto/portas/regen_exportada.py:274` | coberto |
| 2 | **DiaPago — `lavrar`.** Apaga e recria por colaborador, competência e versão, incluindo o ajuste mensal. O recálculo mensal é o chamador das versões `motor` e `oraculo`. O comando `lavrar_dias_pagos` pode pedir escrita diária com `somente_leitura=True, lavrar_dias_pagos=True`. `app/ponto/services/dia_pago.py:377` · `app/ponto/services/dia_pago.py:394` · `app/ponto/services/fechamento.py:1416` · `app/ponto/services/fechamento.py:1425` · `app/ponto/services/fechamento.py:1488` · `app/ponto/management/commands/lavrar_dias_pagos.py:108` | coberto |
| 3 | **DiaPago — `retratar_exportada`.** Atualiza minutos da grade e ajuste mensal, e cria linhas faltantes a partir do mensal gravado. Chamam `lavrar_dias_pagos` e a porta de regeneração em exportada. `app/ponto/services/dia_pago.py:440` · `app/ponto/services/dia_pago.py:571` · `app/ponto/services/dia_pago.py:575` · `app/ponto/services/dia_pago.py:578` · `app/ponto/management/commands/lavrar_dias_pagos.py:125` · `app/ponto/portas/regen_exportada.py:283` | obra `GUARDA-09-TODO-ESCRITOR` · `app/docs/BACKLOG.md:2663` |
| 4 | **DiaPago — `apurar_furo_da_exportada`.** Atualiza `furo_apurado` e o carimbo nas linhas existentes. Chama o comando homônimo. `app/ponto/services/dia_pago.py:631` · `app/ponto/services/dia_pago.py:710` · `app/ponto/services/dia_pago.py:712` · `app/ponto/management/commands/apurar_furo_da_exportada.py:131` | obra `GUARDA-09-TODO-ESCRITOR` · `app/docs/BACKLOG.md:2663` |
| 5 | **Mensal — `aprovar_lote`.** Atualiza aprovação em lote. Chamam o botão Aprovar e a view Gerar TXT, que carimba automaticamente as linhas elegíveis. `app/ponto/services/fechamento.py:1589` · `app/ponto/views.py:1386` · `app/folha/views.py:215` · `app/folha/views.py:221` | coberto |
| 6 | **Mensal — `aprovar`.** Salva a aprovação individual. Chama `aprovar_colaborador`. `app/ponto/services/fechamento.py:1601` · `app/ponto/views.py:1539` | coberto |
| 7 | **Mensal — `reabrir_lote`.** Limpa a aprovação em lote. Chama a view `reavaliar_vazios`. `app/ponto/services/fechamento.py:1610` · `app/ponto/views.py:1447` | coberto |
| 8 | **Mensal — `reabrir`.** Limpa a aprovação individual. Chama `reabrir_colaborador`. `app/ponto/services/fechamento.py:1615` · `app/ponto/views.py:1476` | coberto |
| 9 | **Mensal — `reabrir_periodo`.** Reabre os mensais aprovados da empresa e competência. Chama a view de mesmo nome. `app/ponto/services/fechamento.py:1737` · `app/ponto/services/fechamento.py:1754` · `app/ponto/views.py:1567` | coberto |
| 10 | **Mensal — `_repor_previsto_da_regen`.** Repõe o carimbo exato no recorte autorizado. O escritor exige chamada por `restaurar_previsto_exato`. `app/ponto/services/fechamento.py:1632` · `app/ponto/services/fechamento.py:1641` · `app/ponto/portas/regen_exportada.py:111` · `app/docs/BACKLOG.md:1522` | coberto |
| 11 | **Mensal — `restaurar_fechamento`.** Restaura campos de uma foto, vence `derivado_em` por padrão e veta a competência listada na guarda. Chamam comandos de correção e reversão, entre eles `aplicar_09_corte_b`, `aplicar_09_he_intra`, `desvio_o68b` e `diff_reclassificar_partido`. `app/ponto/services/fechamento.py:1644` · `app/ponto/services/fechamento.py:1674` · `app/ponto/services/fechamento.py:1695` · `app/ponto/management/commands/aplicar_09_corte_b.py:249` · `app/ponto/management/commands/aplicar_09_he_intra.py:147` · `app/ponto/management/commands/desvio_o68b.py:197` · `app/ponto/management/commands/diff_reclassificar_partido.py:285` | coberto |
| 12 | **Mensal — `invalidar_previsto`.** O `post_save` de `EscalaColaborador` zera `previsto_em` e atualiza o carimbo de toque em todas as competências do colaborador com previsto materializado. A consulta não aplica a guarda. `app/escala/signals.py:137` · `app/ponto/services/fechamento.py:1953` | obra `PREVISTO-ZERADO-SEM-GUARDA` · `app/docs/BACKLOG.md:1521` |
| 13 | **Mensal — `invalidar_fechamento`.** Vence `derivado_em`; os valores permanecem gravados. Chamam ausência, justificativa, lote da view e regeneração de cadastro em frota. `app/ponto/services/fechamento.py:1996` · `app/ponto/services/ausencia.py:195` · `app/ponto/services/justificativa.py:236` · `app/ponto/services/justificativa.py:531` · `app/ponto/views.py:1884` · `app/ponto/portas/celula.py:129` | obra `O325` · `app/docs/BACKLOG.md:1845` |
| 14 | **Mensal — `apagar_em_ensaio`.** Apaga em lote; exige banco de ensaio. Chama `zerar_dados_operacionais`. `app/ponto/services/fechamento.py:2114` · `app/ponto/management/commands/zerar_dados_operacionais.py:93` | coberto |
| 15 | **DiaPago — `restore_badge_linha_09_10.py`.** O script de reversão apaga e reinsere linhas pela foto, direto no ORM. `bin/restore_badge_linha_09_10.py:61` · `bin/restore_badge_linha_09_10.py:63` | obra `GUARDA-09-TODO-ESCRITOR` · `app/docs/BACKLOG.md:2663` |
| 16 | **Mensal e DiaPago — `restore_o263_comp10.py`.** O script salva mensais, apaga os criados pelo apply e substitui as linhas diárias do recorte, direto no ORM. `bin/restore_o263_comp10.py:50` · `bin/restore_o263_comp10.py:52` · `bin/restore_o263_comp10.py:54` · `bin/restore_o263_comp10.py:56` | sem dono |
| 17 | **Mensal e DiaPago — `restore_relavratura_10_2026.py`.** O script salva os mensais da foto, apaga excedentes e substitui as linhas `motor` da competência, direto no ORM. `bin/restore_relavratura_10_2026.py:81` · `bin/restore_relavratura_10_2026.py:83` · `bin/restore_relavratura_10_2026.py:85` · `bin/restore_relavratura_10_2026.py:86` | sem dono |
| 18 | **DiaPago — cascata do ORM.** Uma exclusão efetiva de `Colaborador` pode apagar as linhas diárias; o FK do mensal protege o colaborador quando há mensal associado. Porta que efetivamente exclui em produção **[nao verificado]**. `app/ponto/models.py:318` · `app/ponto/models.py:408` | coberto |
| 19 | **Mensal — `SET_NULL` do ORM.** Excluir o usuário aprovador limpa a referência `aprovado_por`. Porta que efetivamente exclui em produção **[nao verificado]**. `app/ponto/models.py:474` | coberto |

O cron `pre_fechamento --apply` escreve a Pauta DP. O recálculo automático acima vem dos eventos, inclusive do cron `consumir_eventos_celula`; o comando `recalcular_fechamento` é sob demanda. `app/config/crons.py:394` · `app/config/crons.py:406` · `app/config/crons.py:1178` · `app/folha/management/commands/pre_fechamento.py:7`

## Eventos que afetam o gravado

**Sim** indica que há caminho de recálculo para o fato aceito. O caminho normal calcula a competência do fato, agenda após o commit e fica sujeito à guarda no escritor. O fato pode ficar gravado se o callback falhar. `app/ponto/services/fechamento.py:1925` · `app/ponto/services/fechamento.py:2194` · `app/ponto/services/fechamento.py:2204` · `app/ponto/services/fechamento.py:2210` · `app/ponto/services/fechamento.py:1085`

| Item | Dispara recálculo do gravado? Causa e caminho | Dono |
|---|---|---|
| 1. Batida nova | **Sim.** API/app e portas de plantio entram por `registrar_batida`; a criação agenda o mensal com os dias apurados. `app/api/views.py:660` · `app/chamados/services/materializacao.py:1701` · `app/ponto/registro_batida.py:221` · `app/ponto/registro_batida.py:254` | coberto |
| 2. Batida retratada ou com tipo/origem corrigidos | **Sim.** `retratar_batida` entra por `anotar`, que agenda se a mudança afeta a apuração. `app/ponto/registro_batida.py:358` · `app/ponto/registro_batida.py:371` · `app/ponto/registro_batida.py:377` · `app/docs/BACKLOG.md:1889` | coberto |
| 3. Restauração de batida em revisão | **Sim, no atomic do ato.** `restaurar_batida` chama `recalcular_na_revisao`, inclusive nas competências dos dias afetados. `app/ponto/registro_batida.py:389` · `app/ponto/registro_batida.py:404` · `app/ponto/services/fechamento.py:2265` · `app/ponto/services/fechamento.py:2288` | coberto |
| 4. Exclusão pela porta de batida | **Sim.** `apagar` calcula os dias afetados e agenda o recálculo serializado. `app/ponto/registro_batida.py:424` · `app/ponto/registro_batida.py:431` | coberto |
| 5. Abono ou justificativa, individual e em lote | **Condicional.** As portas invalidam o mensal. Signal de justificativa rejulga a célula; lavra relevante ou batida materializada pode acionar recálculo. A invalidação por si só não repõe os números. `app/ponto/services/justificativa.py:209` · `app/ponto/services/justificativa.py:236` · `app/ponto/services/justificativa.py:531` · `app/ponto/views.py:1884` · `app/ponto/signals.py:188` · `app/ponto/portas/celula.py:1120` | obra `FOLHA-ONLINE-DEFASAGEM-DO-GRAVADO` · `app/docs/BACKLOG.md:2589` |
| 6. Atestado ou outra ausência | **Condicional.** Criação, edição ou decisão que muda o insumo chama `_acordar_projecao`, que invalida as competências afetadas. `post_save` e `post_delete` rejulgam células e podem provocar lavra relevante. `app/ponto/services/ausencia.py:154` · `app/ponto/services/ausencia.py:597` · `app/ponto/services/ausencia.py:669` · `app/ponto/services/ausencia.py:1123` · `app/ponto/signals.py:170` · `app/ponto/portas/celula.py:1130` | obra `FOLHA-ONLINE-DEFASAGEM-DO-GRAVADO` · `app/docs/BACKLOG.md:2589` |
| 7. Férias espelhadas ou removidas | **Condicional.** A alteração das ausências derivadas invalida a projeção; a lavra da célula pode acionar o recálculo. `app/ponto/services/ausencia.py:1339` · `app/ponto/services/ausencia.py:1403` · `app/ponto/services/ausencia.py:1463` · `app/ponto/signals.py:177` · `app/ponto/portas/celula.py:1130` | obra `FOLHA-ONLINE-DEFASAGEM-DO-GRAVADO` · `app/docs/BACKLOG.md:2589` |
| 8. Decisão humana de HE | **Sim.** `decidir_he` agenda pela data da decisão. A recusa em lote chama a mesma porta por dia. `app/ponto/portas/he.py:250` · `app/ponto/portas/he.py:285` | coberto |
| 9. Recusa automática de ponta pequena | **Não.** A porta grava `NAO` para a ponta já excluída da HE automática e retorna. `app/ponto/portas/he.py:317` · `app/ponto/portas/he.py:409` | coberto |
| 10. Revogação da recusa automática de HE | **Sim, no atomic do ato.** A revogação chama a porta de evento com propagação de falha. `app/ponto/portas/he.py:542` · `app/ponto/portas/he.py:549` · `app/ponto/services/fechamento.py:2161` | coberto |
| 11. Edição humana de célula | **Sim.** `editar_dia` aciona `_o_chao_do_dia_mudou`; a porta agenda por competência tocada. `app/ponto/portas/celula.py:639` · `app/ponto/portas/celula.py:755` · `app/ponto/portas/celula.py:550` · `app/ponto/portas/celula.py:971` | coberto |
| 12. Lavra de veredito ou ata | **Sim, se muda campo que acorda a folha.** `salvar_e_emitir` agenda, aproveita o recálculo já agendado pela batida ou coleta o dia no contexto de frota. `app/ponto/portas/celula.py:1110` · `app/ponto/portas/celula.py:1120` · `app/ponto/portas/celula.py:1130` | coberto |
| 13. Regeneração de vínculo | **Sim.** A porta agenda diretamente ou emite pedido durável. O consumidor do cron recompõe a competência; veto transitório pode ser tentado de novo. `app/ponto/portas/celula.py:399` · `app/ponto/portas/celula.py:561` · `app/chamados/reconciliador.py:1635` · `app/config/crons.py:394` | coberto |
| 14. Reversão de regeneração do dia | **Sim.** `reverter_regeneracao_dia` devolve o dia ao caminho de efeito mensal. `app/ponto/portas/celula.py:874` · `app/ponto/portas/celula.py:966` · `app/docs/BACKLOG.md:2726` | coberto |
| 15. Geração de células pelo cron/comando | **Sim, nos dias que a geração toca.** A porta agrupa os dias e agenda o mensal. `app/config/crons.py:426` · `app/ponto/portas/celula.py:1061` | coberto |
| 16. Regeneração pela porta de exportada | **Sim, até a guarda do escritor.** A porta chama o recálculo e, separadamente, o retrato diário a partir do gravado. `app/ponto/portas/regen_exportada.py:269` · `app/ponto/portas/regen_exportada.py:274` · `app/ponto/portas/regen_exportada.py:283` · `app/ponto/services/fechamento.py:1085` | coberto |
| 17. Cadastro individual de escala, vigência ou âncora | **Sim, pelas rotas que regeneram dias.** O cadastro de vínculo e os signals de vigência e âncora passam pela regeneração. Há também invalidação de previsto no `post_save`. `app/colaboradores/services/vinculo.py:324` · `app/colaboradores/services/vinculo.py:336` · `app/escala/signals.py:73` · `app/escala/signals.py:125` · `app/escala/signals.py:146` | coberto |
| 18. Alteração de template em frota | **Não por essa rota.** A propagação roda no contexto `invalidar_mensal_da_frota`, que vence a projeção das competências tocadas fora da guarda. `app/escala/services/cadastro_tipo.py:338` · `app/escala/services/cadastro_tipo.py:353` · `app/escala/services/cadastro_tipo.py:370` · `app/ponto/portas/celula.py:127` · `app/ponto/portas/celula.py:561` | obra `FOLHA-ONLINE-DEFASAGEM-DO-GRAVADO` · `app/docs/BACKLOG.md:2589` |
| 19. Mudança do município do posto | **Sim, havendo dias tocados.** A porta regenera hoje e o futuro; o callback agenda a lavra mesmo no ramo com `recalculo=False` fora do contexto de frota. `app/colaboradores/services/vinculo.py:932` · `app/colaboradores/services/vinculo.py:962` · `app/ponto/portas/celula.py:590` | coberto |
| 20. Encerramento de vínculo ou desligamento | **Parcial.** `encerrar_vinculo` passa pelo `save` e pelos signals, inclusive o que zera previsto sem recorte. O desligamento chama `fechar_vigencia`, cujo `update` tem suplemento de regeneração futura e deixa o passado fora desse caminho. `app/colaboradores/services/vinculo.py:650` · `app/colaboradores/services/vinculo.py:843` · `app/colaboradores/services/vinculo.py:860` · `app/colaboradores/services/desligamento.py:185` | obra `ENCERRAR-VINCULO-INVALIDA-PREVISTO-SEM-FILTRO` · `app/docs/BACKLOG.md:1503` |
| 21. Transferência de empresa/posto ou edição da empresa no cadastro | **Sem chamada direta.** As views salvam o cadastro. O dia continua associado ao posto do vínculo vigente, enquanto a seleção do TXT consulta a empresa do colaborador. Ensaio de mudança do gravado nesse ato **[nao verificado]**. `app/colaboradores/views.py:1390` · `app/colaboradores/views.py:1470` · `app/colaboradores/services/colaborador.py:118` · `app/colaboradores/services/colaborador.py:152` · `app/folha/views.py:156` | sem dono |
| 22. Reativação de colaborador | **Sem chamada direta.** A porta desfaz o desligamento no cadastro e deixa a escala para o ato de revincular. `app/colaboradores/services/desligamento.py:273` · `app/colaboradores/services/desligamento.py:285` · `app/colaboradores/services/desligamento.py:289` | sem dono |
| 23. Folga aceita ou corrigida | **Sim.** Aceite chama o evento; alteração do desenho passa pela relavra da foto e pelas portas de célula/regeneração. `app/chamados/services/validacao.py:642` · `app/escala/folgas.py:263` · `app/escala/folgas.py:308` · `app/escala/folgas.py:399` | coberto |
| 24. Decisão de disputa | **Sim.** A validação chama `recalcular_por_evento` com a data do fato. `app/chamados/services/validacao.py:822` | coberto |
| 25. Calendário de feriado | **Sim para futuras tocadas.** Signals de criação, alteração e exclusão regeneram o recorte futuro; o callback agenda o mensal. A alteração da flag do vínculo tem porta própria. `app/core/signals.py:28` · `app/core/signals.py:39` · `app/ponto/services/cadastro_futuro.py:71` · `app/ponto/services/cadastro_futuro.py:88` · `app/ponto/portas/celula.py:595` · `app/colaboradores/services/vinculo.py:867` | coberto |
| 26. Mudança de CCT | **Sem chamada direta na porta de cadastro.** Cadastro e desativação gravam a aplicação e a trilha. `regua_para` responde pela convenção na próxima apuração. Propagação do gravado na frota após esse ato **[nao verificado]**. `app/core/services/aplicacao_convencao.py:101` · `app/core/services/aplicacao_convencao.py:138` · `app/core/regua_cct.py:232` · `app/core/regua_cct.py:297` | obra `CADASTRO-DE-CCT-SEM-CARTORIO` · `app/docs/BACKLOG.md:1816` |
| 27. Plantio de passivo validado | **Sim, pelas portas do ato.** O plantio usa a porta de batida; para exportada com plantio efetivo, o lote chama também `regenerar_em_exportada`. `app/chamados/services/materializacao.py:1701` · `app/chamados/services/passivo_validado.py:526` · `app/chamados/services/passivo_validado.py:534` | coberto |
| 28. Mudança de versão de regra | **Condicional ao processamento do cartório.** A versão declarada entra na impressão pelo horizonte; se o julgamento mudar a lavra relevante, a célula agenda o mensal. `app/ponto/services/cartorio.py:284` · `app/ponto/services/cartorio.py:498` · `app/ponto/services/cartorio.py:1326` · `app/ponto/services/cartorio.py:1545` · `app/ponto/portas/celula.py:1120` · `app/docs/LEIS.md:145` | coberto |
| 29. Troca de plantão | **Sim.** A operação passa por `editar_dia` para os dois lados; os dias alterados entram na agenda mensal da célula. `app/ponto/portas/celula.py:759` · `app/ponto/portas/celula.py:808` · `app/ponto/portas/celula.py:755` | coberto |

## Portas do export

| Porta | Fonte, causa e passo manual | Dono |
|---|---|---|
| 1. **Gerar TXT do Domínio** | O POST deriva as rubricas em memória fora da guarda. Exige ao menos um mensal gravado aberto/aprovado, usa `turnos_abertos` gravados para o carimbo e aprova elegíveis no próprio ato. Se a consulta mensal estiver vazia, a resposta manda recalcular a competência. `app/folha/views.py:155` · `app/folha/views.py:171` · `app/folha/views.py:181` · `app/folha/views.py:215` · `app/folha/views.py:237` | obra `O48` · `app/docs/BACKLOG.md:1498` |
| 2. **Portão de conferência do TXT** | `medir` consulta `DiaPago`, mensal e testemunhas dos leitores. `abrir_a_porta` libera com carimbo verde; sem medida válida, o clique agenda o job. O teste da rota exige outro clique para baixar depois do job. `app/folha/porta_export.py:374` · `app/folha/porta_export.py:391` · `app/folha/porta_export.py:847` · `app/folha/porta_export.py:1453` · `app/folha/tests/test_porta_sem_beco.py:343` | obra `PORTA-MEDE-A-QUE-VAI-SAIR` · `app/docs/BACKLOG.md:2487` |
| 3. **Montador, classificação, prévia e validação PDF** | `montar_linhas_export` e `classificar_export` recebem o mensal em memória quando o chamador o fornece. O padrão lê o mensa

[truncado em 20000 de 26356 caracteres]

_11482 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
