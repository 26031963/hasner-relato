# CODEX-ESTADO

> Ultima resposta processada: **10/12/2026 21:12** · publicado em **10/12/2026 21:11** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 10/12 21:12 · sessao 94ff0bd1d40d · - · - · origem=Ronald (tmux)

- **Laudo 2.** A sonda cobre três atos e dois recortes por empresa, a janela atual e 09/2026. O consolidador lista alvos de competências adicionais e só produz o DIFF para grupos já presentes nos retratos. Regime, régua e convenção chamam a medição da empresa, mas essa medição pula alvos sem TXT e o recálculo percorre todos os mensais no horizonte. DIFF e custo desses atos na sombra, além dos valores das quatro chaves extras do template citadas no laudo, **[nao verificado]**. (`app/scripts/folha_c20_custo_e_diff.py:87`, `app/scripts/folha_c20_custo_e_diff.py:206`, `app/scripts/folha_c20_juntar_diff.py:121`, `app/scripts/folha_c20_juntar_diff.py:150`, `app/ponto/services/fechamento.py:2329`, `app/ponto/services/fechamento.py:2338`, `app/ponto/services/diff_frota.py:117`, `app/ponto/services/diff_frota.py:132`)
- **Laudo 3.** `medir` converte rubricas ausentes ou nulas e fabrica uma linha zero se faltar GRAVADO para um ID pedido. `somar` também força HOJE e NOVO a zero. `deltas` já preserva ausências por par, e o consolidador a usa desse modo. A cura em `somar` precisa preservar cada par disponível, inclusive EFEITO quando falta apenas GRAVADO. (`app/ponto/services/diff_frota.py:36`, `app/ponto/services/diff_frota.py:66`, `app/ponto/services/diff_frota.py:72`, `app/ponto/services/diff_frota.py:160`, `app/ponto/services/diff_frota.py:177`, `app/scripts/folha_c20_juntar_diff.py:50`, `app/scripts/folha_c20_juntar_diff.py:62`, `app/scripts/folha_c20_juntar_diff.py:69`)
- **Laudo 4.** A linha no corpo do commit precisa nomear o padrão que o diff realiza. O gravado passa pela lavra canônica, o que sustenta `padrao=escritor unico`. O vocabulário também contém `O-OUTBOX` se a integração o realizar. Corpos dos commits do laudo **[nao verificado]**. (`CLAUDE.md:58`, `app/docs/PLANO-PADROES.md:62`, `app/docs/GLOSSARIO.md:12`, `app/docs/GLOSSARIO.md:17`, `app/ponto/services/fechamento.py:1411`, `app/ponto/services/fechamento.py:2264`)
- **Alcance do aval.** O escritor mensal libera exportada fora da guarda. A porta de regeneração de escala ainda pula dias com TXT vigente via K9, inclusive fora da guarda. Como template informa ao mensal os dias efetivamente tocados pela regeneração, a permissão no escritor não garante o disparo por template nessa competência. O teste de regime confirma a intenção para 11/2026, e a seleção de regime já exclui 09/2026 pelo horizonte. (`app/docs/LEIS.md:155`, `app/ponto/services/fechamento.py:1909`, `app/folha/export.py:704`, `app/ponto/management/commands/gerar_celulas.py:181`, `app/ponto/portas/celula.py:335`, `app/ponto/portas/celula.py:124`, `app/escala/services/cadastro_tipo.py:401`, `app/ponto/tests/test_folha_online_defasagem_c2.py:157`, `app/ponto/services/fechamento.py:2305`, `app/ponto/services/cartorio.py:161`)

## 10/12 21:11 · sessao 656fa2751c20 · - · - · origem=Ronald (tmux)

A fila existente comporta o desenho do aval. O cron chama o comando a cada minuto, o comando usa execução exclusiva e `consumir_eventos_celula` chama diretamente `recalcular_fechamento_mes` para pedidos financeiros. A baixa é atômica com a lavra ou com o veto `competencia_entregue`. Ativação e vazão em produção [nao verificado]. (`app/config/crons.py:394`, `app/chamados/management/commands/consumir_eventos_celula.py:17`, `app/chamados/reconciliador.py:1591`, `app/chamados/reconciliador.py:1643`)

- O regime, a régua sindical e a aplicação de convenção medem antes da persistência e chamam depois `recalcular_por_cadastro_da_empresa`. O feriado mede em `pre_save` e `pre_delete`, regenera futuras nos sinais posteriores e chama `recalcular_por_feriado` para hoje e passado. Template mede antes do `save` no wizard e no admin. No wizard, a regeneração de frota envia dias tocados ao mensal. Os cálculos registrados em `on_commit` ainda executam na pilha do ato. (`app/colaboradores/services/estrutura.py:18`, `app/core/views_config.py:327`, `app/core/services/aplicacao_convencao.py:100`, `app/core/signals.py:38`, `app/core/signals.py:84`, `app/core/signals.py:97`, `app/core/signals.py:121`, `app/escala/services/cadastro_tipo.py:309`, `app/escala/services/cadastro_tipo.py:401`, `app/escala/services/cadastro_tipo.py:428`, `app/ponto/services/fechamento.py:2294`)
- Reaproveitar a fila dispensa juiz, constante e default novos. O transporte atual exige célula representante para emitir o pedido. Cadastro parte de mensais materializados, e feriado passado parte do universo da competência. O consumidor financeiro precisa cobrir esses alvos e preservar o escopo de empresa do feriado, os efeitos de falha e a autoria. Medição anterior ao ato ainda precisa sair da pilha longa, preservando os três estados do DIFF. (`app/ponto/portas/celula.py:1093`, `app/escala/models.py:1872`, `app/ponto/services/fechamento.py:2244`, `app/ponto/services/fechamento.py:2270`, `app/ponto/services/fechamento.py:2317`, `app/ponto/services/fechamento.py:2352`, `app/ponto/services/diff_frota.py:75`)
- O escritor mensal e o teste de regime conferem com a regra da guarda. A trava de regeneração de células é distinta. O template só entrega competências tocadas e pula dias de TXT vigente ou holerite publicado, de modo que uma exportada fora da guarda pode ficar sem pedido nesse produtor. A mesma lacuna existe no ramo de feriado futuro com vínculo quando a regeneração pula o dia. Isso pede cobertura no encaminhamento, com a guarda mensal intacta. (`app/docs/LEIS.md:155`, `app/docs/LEIS.md:156`, `app/ponto/tests/test_folha_online_defasagem_c2.py:157`, `app/ponto/portas/celula.py:335`, `app/ponto/portas/celula.py:509`, `app/ponto/management/commands/gerar_celulas.py:181`, `app/ponto/services/cadastro_futuro.py:113`)
- A medição de regime, régua e convenção ainda omite abertas porque `medir_cadastro_da_empresa` usa o default `incluir_abertas=False`, embora a propagação percorra todo o horizonte de mensais. O relatório C21 exige só template, nacional e municipal, e consolida só janela corrente e guardada. (`app/ponto/services/fechamento.py:2329`, `app/ponto/services/diff_frota.py:117`, `app/ponto/services/diff_frota.py:132`, `app/scripts/folha_c20_custo_e_diff.py:87`, `app/scripts/folha_c20_juntar_diff.py:121`, `app/scripts/folha_c20_juntar_diff.py:150`)

## 10/12 21:11 · sessao efa0ff0fafb0 · - · - · origem=Ronald (tmux)

**CONFERE no item (3) quanto à regra do gravado.** A única entrada ativa da `GUARDA_COMPETENCIA` é 09/2026. Para barrar a empresa, a entrada deve coincidir com TXT vigente. O escritor consulta a guarda e reconfirma sob a trava. A invalidação do carimbo também respeita o veto. Fora da guarda, vale o recálculo pela L-113, com Pauta DP quando o gravado muda. (`app/ponto/services/fechamento.py:39`, `app/ponto/services/fechamento.py:794`, `app/ponto/services/fechamento.py:1126`, `app/ponto/services/fechamento.py:1527`, `app/ponto/services/fechamento.py:1909`, `app/ponto/services/fechamento.py:2038`, `app/docs/LEIS.md:156`)

- O teste de regime cria TXT para 09 e 11, exige 11 de 8 para 10,29 e preserva a foto mensal da 09. Mantém as mesmas asserções ao migrar, com consumo da fila antes da conferência. Já existe teste do consumidor para 09 guardada, cobrindo hash, DiaPago, auditoria e repetição. Execução **[nao verificado]**. (`app/ponto/tests/test_folha_online_defasagem_c2.py:157`, `app/ponto/tests/test_folha_online_defasagem_c2.py:164`, `app/ponto/tests/test_folha_online_defasagem_c2.py:171`, `app/ponto/tests/test_e4b_c42_recalculo_regen.py:99`)
- O desenho pode preservar a linha da guarda ao manter o escritor. O veto da regeneração de **célula** é outro caminho, que consulta TXT ou holerite e pula dias. O template passado chama essa porta e entrega apenas as competências dos dias tocados ao mensal. Se o construtor ligar só as células emitidas, essa rota não entrega o alvo de uma exportada fora da guarda cujos dias já tenham sido pulados. (`app/ponto/services/fechamento.py:728`, `app/escala/services/cadastro_tipo.py:402`, `app/folha/export.py:704`, `app/ponto/portas/celula.py:115`, `app/ponto/portas/celula.py:254`, `app/ponto/portas/celula.py:335`, `app/ponto/portas/celula.py:509`)
- O produtor de pedidos atual exige célula representativa, e o consumidor deriva a competência do cadastro do colaborador na hora. A migração precisa transportar fielmente o escopo existente, que inclui casos de feriado sem vínculo e o vínculo com a empresa do fato. A medição em `diff_frota` lê HOJE antes de simular a mutação, portanto mover o processamento exige preservar essa ordem para atender a L-113. (`app/ponto/portas/celula.py:1093`, `app/chamados/reconciliador.py:1648`, `app/ponto/services/cadastro_futuro.py:113`, `app/ponto/services/fechamento.py:2244`, `app/ponto/services/diff_frota.py:63`, `app/docs/LEIS.md:155`)

## 10/12 21:11 · sessao 80d1ebf3a120 · TOLERANCIA-SEM-LEITOR · leitura · origem=Code

RESUMO: bloqueia 1 | proximo: devolver o item (4) ao chat | onde: app/ponto/motor_calculo_v2.py:2250

**DIVERGE no item (4).** A chamada do crédito pode receber `_d_a` diretamente. A cópia ainda usa data civil tanto no fallback de `aplicar_tolerancia` quanto na seleção da régua que `_julgar_pontualidade` entrega pronta ao método. `x_aval.txt:1` · `app/ponto/motor_calculo_v2.py:2250,2361–2362,2466–2467,2801–2806,2836`

### Repasse de `_d_a`

Em `:2801`, `_d_a` é a chave do dia publicado para o período aberto. O laço pula `None` e só monta os pares a partir dos turnos com `t.data_turno == _d_a`. Em `:2836`, `calcular_periodo` já aceita o argumento nomeado `dia_jornada`, então a chamada pode passar `dia_jornada=_d_a` sem nova derivação. `app/ponto/motor_calculo_v2.py:2740–2742,2795–2806,2817–2836,3018,3042,3186,3501,3834–3849`

### Ausência do dia do juiz

- **Hoje.** `aplicar_tolerancia` tenta `dia_jornada` e depois o mapa do juiz pela entrada. Se ambos faltam e a tolerância precisa ser buscada, `:2250` usa `localizar(referencia).date()`. `app/ponto/motor_calculo_v2.py:2244–2253`
- **Se retirar só esse fallback.** Para colaborador em regime CCT, `None` chega a `regua_para`, que levanta `TypeError`. No fechamento, o tratamento registra a falha e pula o colaborador, ou relança com `propagar_falha=True`. Nos demais regimes, o juiz da tolerância usa `REGUA_LEGAL` e a comparação ainda pode gerar desconto. Uma tolerância já fornecida também pula a consulta. A recusa L-084 e o caso sem referência retornam antes desse trecho. `app/ponto/tolerancia.py:24–30` · `app/core/regua_cct.py:318–321,401–411` · `app/ponto/motor_calculo_v2.py:2226–2253` · `app/ponto/services/fechamento.py:1529–1537`
- **Sem lei nova.** Se falta o dia necessário ao julgamento, cabe expor a ausência e deixar a pontualidade sem decisão e sem desconto calculado. O calculador já segue esse precedente, retirando as duas rubricas e registrando o motivo quando recebe pontualidade sem `dia=`. Apagar só o fallback de `:2250` deixa a segunda via civil ativa em `:2361`, que usa a primeira posição da tupla de `:1040`. `x_aval.txt:1` · `app/ponto/calculador/regras.py:963–983` · `app/ponto/motor_calculo_v2.py:1033–1040,2361–2362,2466–2467`

### Todos os chamadores na cópia

| Chamador | Dia fornecido |
|---|---|
| `_julgar_pontualidade`, via Comercial e 12x36 com escala | **Não.** Passa só a tolerância, consultada antes com um dia que pode ser civil. `app/ponto/motor_calculo_v2.py:2361–2362,2466–2467,3601,3859` |
| Zona 5 de `MotorTurnoPartido`, herdada pelo Partido Noturno | **Sim.** Passa o `dia` do mapa publicado. Esse mapa ainda admite data civil se faltar a chave do juiz. `app/ponto/motor_calculo_v2.py:2661,2742,3009,3238–3249,3316–3319,3370–3372,3862–3869` |
| `pontualidade_do_dia` do calculador, pelo método emprestado, chamado por `pontualidade_no_dia` e `do_dia` | **Sim.** Encaminha o `dia` recebido e a tolerância. `app/ponto/calculador/regras.py:114,276–279,965–969` · `app/ponto/calculador/periodo.py:464–466` |
| Dois testes diretos da L-084 | **Não por argumento.** Ambos alimentam o mapa com o dia do juiz. `app/ponto/tests/test_l084_acusa_com_dia.py:22–39` |
| Espião do teste 12x36 | **Não.** Repassa os argumentos do caminho avulso, que fornece a tolerância sem `dia_jornada`. `app/ponto/tests/test_12x36_atraso_pela_autoridade.py:47–58` · `app/ponto/motor_calculo_v2.py:2466–2467` |

Ocorrência, impacto e visibilidade para o operador em produção [nao verificado].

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

_11486 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
