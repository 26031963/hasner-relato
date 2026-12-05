# CODEX-ESTADO

> Ultima resposta processada: **05/12/2026 17:07** · publicado em **05/12/2026 17:09** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 05/12 17:07 · sessao bb81e82b69be · GRADE-FONTE-EM-DADOS · construtor · origem=Code

RESUMO: verde | proximo: Code conferir os REDs e rodar a suite inteira, seguido do opus verificador | onde: bin/gerar_inventario.py:660  
leis lidas: LEI-AKITA e cláusula pétrea (`CLAUDE.md:8`, `:22`, `:58`, `:153`, `:239`), L-123 (`app/docs/PLANO-PADROES.md:61`), L-126 (`app/docs/LEIS.md:147`), BRIEF-SEM-EXCEPT e RED-CERTO (`app/docs/PROMPTS.md:2754`, `:3224`), cura-e-selos (`.claude/skills/cura-e-selos/SKILL.md:31`) e raias-e-pouso (`.claude/skills/raias-e-pouso/SKILL.md:28`).

O reuso avulso com emissão válida e mesmo deploy agora **recusa o pedido de cópia com código 75** e informa que a cópia exige nova emissão. Escolhi a opção mais restritiva. Na c22b, o teste reproduziu código 0 com zero arquivos na cópia, seguido de `--check --copia-da-rodada` com código 75 por falta do manifesto. `bin/gerar_inventario.py:655`, `bin/gerar_inventario.py:660`, `bin/tests/test_grade_fonte_em_dados.py:884`

O teste de `lista.md` força a escrita de `donos ESTRUTURA: 999` após a raspagem e exige código diferente de zero com `inventário divergente após raspagem: lista.md`. Passou na c22b intacta, que já fazia a releitura. O RED aparece ao retirar essa comparação. `bin/tests/test_grade_publicada.py:1159`, `bin/tests/test_grade_publicada.py:1180`, `bin/gerar_inventario.py:524`

Os **109 testes focados passaram**. As cinco âncoras são únicas, e cada mutante fez falhar seu teste em memória: [nao verificado]

| Mutante | Regra retirada e falha observada |
|---|---|
| Média serializada | Exclui `medicao` do SHA-256. A média adulterada passa com código 0 onde o teste exige 1. `app/mut_c23.json:3`, `bin/tests/test_grade_publicada.py:429` |
| Contagem forçada | Usa a medição da projeção pública como referência. A contagem adulterada passa e o teste falha em `SystemExit not raised`. `app/mut_c23.json:9`, `bin/tests/test_grade_publicada.py:943` |
| Reuso sem derivação | Remove o retorno após conferir o manifesto. `dados_da_espinha` é chamado uma vez e `derivar.assert_not_called()` falha. `app/mut_c23.json:15`, `bin/tests/test_grade_fonte_em_dados.py:881` |
| Releitura de `lista.md` | Exclui `lista.md` da comparação dos bytes gravados. O teste falha em `SystemExit not raised`. `app/mut_c23.json:21`, `bin/tests/test_grade_publicada.py:1172` |
| Reuso avulso com cópia | Remove a recusa. A geração volta a retornar 0 com a cópia vazia, e o `--check` retorna 75. `app/mut_c23.json:27`, `bin/tests/test_grade_fonte_em_dados.py:895` |

A reprodução independente dos dois REDs históricos, a suíte inteira e a certificação pelo Code e pelo opus ficam [nao verificado]. [r.md](/home/ronald/wt-codex-grade-fonte-em-dados-131136/app/r.md:16) · [msg_c23.txt](/home/ronald/wt-codex-grade-fonte-em-dados-131136/app/msg_c23.txt) · [mut_c23.json](/home/ronald/wt-codex-grade-fonte-em-dados-131136/app/mut_c23.json) [nao verificado]

## 05/12 17:01 · sessao 950c794093a4 · GRADE-FONTE-EM-DADOS · verificador · origem=Code

RESUMO: bloqueia 3 | proximo: registrar os mutantes dos dois REDs, cobrir a releitura de lista.md e corrigir o reuso com cópia; repetir o verificador | onde: bin/gerar_inventario.py:524
leis lidas: LEI-AKITA e selo de conduta (`CLAUDE.md:14`, `:22`, `:58`), classificação de mão (`CLAUDE.md:153`), L-123 (`app/docs/PLANO-PADROES.md:61`), L-126 (`app/docs/LEIS.md:147`), BRIEF-SEM-EXCEPT e RED-CERTO (`app/docs/PROMPTS.md:2754`, `:3224`), cura-e-selos (`.claude/skills/cura-e-selos/SKILL.md:31`) e raias-e-pouso (`.claude/skills/raias-e-pouso/SKILL.md:28`).

**Bloqueios**

1. **O campo RED foi corrigido. Falta fechar a prova oficial dos dois testes com seus mutantes.** A mensagem agora aponta a contagem forçada e o reuso sem derivação. Ambos constam entre as falhas na base. As curas estão na leitura da medição emitida e na saída antecipada após conferir o manifesto. O único mutante do placar oficial, `tomada_placar_sem_medicao_no_sha256`, morreu no teste da média, que saiu corretamente do campo RED. Reproduzi em memória essa exata separação. Também fiz os dois testes citados morderem, cada um com a retirada da sua própria regra: a contagem forçada falhou em `SystemExit not raised` e o reuso falhou em `derivar.assert_not_called()`. A rodada oficial com esses dois mutantes segue [nao verificado]. O anexo lista outras 15 falhas na base, e a causa individual delas na c22b segue [nao verificado]. `msg_c22b.txt:11`, `placar.txt:6`, `:20`, `:22`, `:24`, `bin/tests/test_grade_publicada.py:429`, `:922`, `bin/tests/test_grade_fonte_em_dados.py:876`, `bin/gerar_inventario.py:550`, `:655`, `app/docs/PROMPTS.md:3225`

2. **Mutante novo vivo na releitura de `lista.md`.** Em memória, excluí apenas `lista.md` da comparação após a raspagem. Os **107 testes passaram**. No contraexemplo, a emissão tinha `donos ESTRUTURA: 7` e a escrita simulada gravou `999`. O código intacto reteve a rodada com `inventário divergente após raspagem: lista.md`. O mutante retornou `0` com `999` na saída. A bateria cobre adulteração de cada arquivo **antes** da raspagem e exercita `por_frente.md` **depois** da escrita. `bin/gerar_inventario.py:524`, `:570`, `bin/tests/test_grade_publicada.py:813`, `:1143`, `:1159`

3. **O reuso avulso pode retornar sucesso sem entregar a cópia pedida.** Com emissão válida e o mesmo deploy, `--se-novo-deploy --copia-da-rodada` retornou `0` em memória, com zero arquivos na cópia. Em seguida, `--check --copia-da-rodada` retornou `75` por falta do manifesto, enquanto o `--check` local retornou `0`. A saída antecipada ocorre antes da gravação da cópia. O RELATO passa `--grade-publicada`, que segue pela emissão nova. `bin/gerar_inventario.py:655`, `:679`, `:706`, `:720`, `bin/relato.sh:175`

**Demais conferências**

- **Laudo c21, itens 3 e 4.** Esta é a verificação da c22b. Verificador anterior sobre c21 [nao verificado]. Os quatro motivos constam no anexo da mensagem e ao lado das capturas: fonte ilegível vira recusa, identidade ou tomada ilegível impede validar o vínculo, Markdown ilegível impede a comparação, e falha do Git produz `sem-git` no modo avulso e recusa a emissão privada. Removi em memória as dez linhas de comentário e obtive exatamente o blob anterior `070587299`. O delta fornecido acrescenta apenas esses comentários, sem `try/except` novo e sem remover ou afrouxar asserções. Corpo efetivamente gravado no commit [nao verificado]. `msg_c22b.txt:5`, `:9`, `bin/placar_grade.py:255`, `:367`, `:532`, `:665`, `app/docs/RELATO.md:1080`

- **Testemunha e padrão.** O RELATO passa a mesma rodada, o SHA do produtor e a Grade privada à raspagem do Placar e ao produtor do Inventário. O Placar público usa a medição serializada. A publicação do Inventário lê `lista.md` e o par da ESPINHA-E da emissão privada conferida pelo manifesto, preserva a medição e remonta a apresentação raspada. O `--check` avulso usa o manifesto local por padrão e o da cópia quando explicitado. A afirmação ampla de zero recálculo tem uma ressalva medida: na raspagem da **Grade** do RELATO, `cabecalho()` roda duas vezes, na conferência e na renderização pública. `projecao reconstruivel` é o padrão catalogado e aparece na reconstrução do Markdown a partir do JSON e das saídas a partir da emissão. `bin/relato.sh:125`, `:171`, `:179`, `bin/placar_grade.py:536`, `:649`, `:655`, `bin/gerar_inventario.py:414`, `:541`, `:571`, `:720`, `app/docs/PLANO-PADROES.md:57`

- **Mão e lista pétrea.** Excluindo arquivos de teste, como pedido, o juiz devolveu **mão dupla**. Com o diff literal, devolveu **mão única** pelo caminho `app/folha/tests/_inventario_bateria.py`. Esse auxiliar é carregado pelo gerador do Inventário e lê etiquetas de testes. Os hunks em `app/ponto` e `app/folha` ficam em `tests/`. O toque pétreo é `bin/tests/test_placar_grade.sh`: a versão-base nomeava `raspar_publico.py`, e o wrapper julga também o texto da base. O RELATO atribui a alteração do selo ao opus. `bin/mao_unica.py:199`, `:220`, `bin/gerar_inventario.py:63`, `app/folha/tests/_inventario_bateria.py:19`, `app/ponto/tests/test_inventario_escala.py:475`, `app/folha/tests/test_inventario_competencia.py:475`, `bin/codex_pergunta.sh:297`, `:347`, `app/docs/RELATO.md:20467`, `:20481`

- **Recomposição.** Os 12 blobs da cópia batem com os pós-estado de `obra.diff`. No conflito ESC-15, a etiqueta da main que citava `espelho.py:1197` foi substituída por `espelho.py:968`. A linha 968 define `autoridade_do_periodo`, chamada pelo teste, e a definição de `espelho_do_colab` continua na linha 1197. O hunk fornecido troca apenas a etiqueta. A preservação integral da main, inclusive `app/docs`, e a identidade Git de `2aa1c3722` ficam [nao verificado]. `app/ponto/tests/test_inventario_escala.py:475`, `:489`, `app/ponto/services/espelho.py:968`, `:1197`

Na cópia intacta, rodei os **107 testes focados em memória**, todos verdes. `--conferir` na Grade da cópia deu **469 lidas, zero recusas, Markdown igual à projeção**. A inteira de 19.199 é evidência fornecida e fica [nao verificado] independentemente. `bin/tests/test_grade_publicada.py:922`, `bin/tests/test_grade_fonte_em_dados.py:876`, `bin/placar_grade.py:542`

## 05/12 16:39 · sessao 2455ad998aac · E4B-SCA-25-COBRANCA-INDEVIDA · construtor · origem=Code

RESUMO: verde 0 | proximo: certificação pelo Code e revisão pelo opus final NOVO | onde: app/ponto/tests/test_e4b_c5_sem_banco.py:415  
leis lidas: LEI-AKITA 1, 2, 5, 7, 9 e 11 (CLAUDE.md:8), HX-ADMIN-DECIDE-O-DIA (app/ponto/portas/celula.py:1035), corte CSF (app/docs/CORTES.md:522), escritor único (app/docs/GLOSSARIO.md:12).

A folga editada com `trabalhou` via admin conserva a decisão e o chamado fica aberto, sem nova cobrança. Na folga editada sem decisão humana, a cobrança indevida é lavrada por `lavrar_veredito` e o CSF baixa o chamado. O consumidor consulta a lavra gravada. (app/ponto/tests/test_e4b_c5_sem_banco.py:1003 e :1019, app/chamados/reconciliador.py:1639)

**RED-CERTO.** Os quatro testes falharam na base por asserção e voltaram a falhar com os respectivos mutantes. A rodada focada passou 81 testes. (app/ponto/tests/test_e4b_c5_sem_banco.py:415, app/mut_c21.json:1)

| Item | Mutante e motivo do RED |
|---|---|
| 1 | Retira o encaminhamento da cobrança legada a `lavrar_veredito`. O teste deixa de encontrar a lavra na saída do escritor. (app/ponto/services/cartorio.py:1934, app/ponto/tests/test_e4b_c5_sem_banco.py:1003) |
| 2 | Aceita as cobranças legadas sem consultar `classificar_dia`. O cartório passa a retratar com cobertura pendente, previsto positivo ou fora de vínculo. (app/ponto/services/cartorio.py:2190, app/ponto/tests/test_e4b_c5_sem_banco.py:1010) |
| 3 | Remove a precedência do admin na leitura. A ata legada volta a autorizar o consumidor a retratar. (app/ponto/supra_juiz.py:567, app/ponto/tests/test_e4b_c5_sem_banco.py:415) |
| 4 | Remove a guarda do admin no escritor. Surge `lavra_csf` no cenário da folga editada com `trabalhou`. (app/ponto/portas/celula.py:1127, app/ponto/tests/test_e4b_c5_sem_banco.py:1019) |

**Censo de chamadas**

| Função | Chamadores na base e destino |
|---|---|
| `lavrar_cobranca_da_folga` | A chamada em `app/ponto/services/cartorio.py:2188` foi retirada. A lavra entra junto com a ata por `lavrar_veredito`. (app/ponto/services/cartorio.py:1933, app/ponto/portas/celula.py:1097) |
| `relavrar_cobranca_da_folga` | As chamadas em `app/ponto/services/cartorio.py:1952` e `app/chamados/reconciliador.py:1640` foram retiradas. O cartório grava pelo escritor único e o consumidor pergunta ao CSF. (app/ponto/services/cartorio.py:1933, app/chamados/reconciliador.py:1639) |
| `_reescrita_da_folga_cobrada` | A chamada em `app/ponto/services/cartorio.py:1597` migrou para a consulta ao classificador com os insumos correntes. A chamada do relavrador em `app/ponto/services/cartorio.py:2186` saiu com ele. Os ramos normal e `nunca_bateu` consultam a mesma função. (app/ponto/services/cartorio.py:1324 e :1604) |
| `_lavra_da_cobranca` | Permanecem o reconciliador, o texto da retratação e `impedimento_csf`. Os três recebem primeiro a lavra humana. (app/chamados/reconciliador.py:1173, app/ponto/supra_juiz.py:567, :581 e :602) |

Os testes que carregavam os escritores antigos passaram a exercitar a porta canônica ou a preparar uma lavra já gravada. O consumidor conserva um espião para detectar a volta da relavra. As referências antigas dos mutantes c7 estão em literais. (app/ponto/tests/test_e4b_c5_sem_banco.py:310, :343, :795, :972, app/ponto/tests/test_e3_nb_impressao_memoria.py:175, app/ponto/tests/test_os6_turno_aberto_saida.py:298, app/chamados/tests/e4b_c7_mutantes.py:37, :45, :99 e :194)

A rodada ampliada teve 147 de 152 testes aprovados. Os cinco erros de importação também ocorreram na base. (app/chamados/tests/test_e4b_c4_tranca_memoria.py:145, app/chamados/tests/test_e4b_c4v14_memoria.py:51) Suite certificada, aprovação do opus final, produção, dinheiro e hash da exportada [nao verificado].

Entregues [msg_c21.txt](/home/ronald/wt-codex-e4b-sca-25-cobranca-indevida-123246/app/msg_c21.txt:1) e [mut_c21.json](/home/ronald/wt-codex-e4b-sca-25-cobranca-indevida-123246/app/mut_c21.json:1).

## 05/12 16:34 · sessao 3f730831af84 · DIA-DA-BATIDA-JUIZ-UNICO · construtor · origem=Code

RESUMO: verde | proximo: Code certifica RED-CERTO e suite e encaminha ao opus | onde: app/ponto/tests/test_premarcacao_sem_marcos.py:93  
leis lidas: L-085, L-087 e L-126 em `app/docs/LEIS.md:117,119,147`, perímetro em `CLAUDE.md:118–119` e aval DUAS-PARADAS-0512-1630 item 1 pelo brief.

A chamada direta apurou **420 min** com e sem geradora. No caso de seis marcas, houve uma substituição e nenhuma chave de intervalo em 25/10 às 02:00. A carga em lote manteve o período da véspera com **zero chamadas** a `_escalas_da_ata`. `app/ponto/tests/test_premarcacao_sem_marcos.py:93–183`

Os **39 testes** da sonda em memória passaram, com as asserções de f31 preservadas. Os **oito mutantes** falharam por asserção. A suíte Django real, o DIFF de dinheiro, a reversão e o hash da exportada ficam [nao verificado]. `app/ponto/tests/test_flip_auto_relogio.py:24–56`, `app/ponto/tests/test_premarcacao_sem_marcos.py:185–232`, `app/mut_f33.json:2`

Os mutantes novos retiram a recusa da chamada do motor, elevando o resultado a **660 min**. Ignoram a recusa no juiz, recriando a chave de **02:00**. Ou trocam a carga em lote por `_escalas_da_ata`, produzindo **uma chamada**. `app/ponto/motor_calculo_v2.py:664`, `app/ponto/juiz_batida.py:320`, `app/ponto/turnos.py:1600`

[Relatório com o diff integral do motor](/home/ronald/wt-codex-dia-da-batida-juiz-unico-132508/app/r.md) · [Mutantes](/home/ronald/wt-codex-dia-da-batida-juiz-unico-132508/app/mut_f33.json) · [Mensagem](/home/ronald/wt-codex-dia-da-batida-juiz-unico-132508/app/msg_f33.txt)

## 05/12 16:33 · sessao 5eafc44f623e · PAREI-ESTACIONA-SO-A-OBRA · censo · origem=Code

RESUMO: achado | proximo: ampliar o RED para cobrir a troca do topo e as travas simultaneas | onde: bin/hook_stop_fila1.py:1655
leis lidas: DUAS-PARADAS-0512-1630 item 3 (app/docs/PROMPTS.md:3540, app/docs/BACKLOG.md:1354), LEI-AKITA (CLAUDE.md:11), PARADA 1–3 (CLAUDE.md:168), PARADA 4–6 (.claude/skills/paradas-e-avais/SKILL.md:19), despacho (.claude/skills/fila-e-dossie/SKILL.md:25), Stop por aviso (app/docs/CORTES.md:634), RAIAS 3 (CLAUDE.md:196).

## LEITORES

- **Stop, `PAREI !` comum.** O ponto exato que devolve o turno pelo `!` é `main`, em `bin/hook_stop_fila1.py:1822–1823`. `_relato_parou` exige que a primeira linha útil do painel trave a obra apontada por `ORDEM-VIVA-TOPO` e que nenhum outro item ande segundo o BACKLOG. `_parei_do_em_curso` procura `!` em qualquer ponto da linha `PAREI:`, compara IDs inteiros e exclui CLEAR, COTA e SONDA. Com outra obra andável, o Stop registra o aviso para seguir a fila e encerra em silêncio. A fila pendente, por si, permite encerrar. `bin/hook_stop_fila1.py:462`, `bin/hook_stop_fila1.py:1655–1738`, `bin/hook_stop_fila1.py:1832–1851`, `bin/hook_stop_fila1.py:1882–1891`.
- **`lei:` só estaciona a obra por conduta.** O sítio exato é **PARADA item 3**, que manda publicar a pergunta e seguir o próximo item que independe dela. A regra de despacho manda pular a obra travada por lei. O Stop rejeita `lei:` na porta do `PAREI` e sua lista de andáveis lê a coluna de estado do BACKLOG. Uma linha `lei:` sozinha no RELATO não retira a obra da lista do hook. `CLAUDE.md:174–179`, `.claude/skills/fila-e-dossie/SKILL.md:25–29`, `bin/hook_stop_fila1.py:102`, `bin/hook_stop_fila1.py:178–187`, `bin/hook_stop_fila1.py:287–309`, `bin/hook_stop_fila1.py:1684–1700`.
- **Stop, outras formas.** `_topo` separa a faixa `censo-` da janela de duas linhas. `_esperando_com_prova` pode liberar o turno por censo literal com wrapper vivo da obra ou por `ESPERANDO:` com as provas declaradas válidas. Sem prova, deixa `NOPROVA` e segue a decisão de fila. `RESPONDIDA por … antes: PAREI:` fica fora da porta genérica pelo prefixo. `PAREI: ! CLEAR` tem porta própria no orçamento, com disparo, handoff e guardas. `_adia_clear` consulta o veredito do `PAREI` comum e, no PreToolUse, a declaração de espera para adiar o gatilho. `bin/hook_stop_fila1.py:516–553`, `bin/hook_stop_fila1.py:856–868`, `bin/hook_stop_fila1.py:914–943`, `bin/hook_stop_fila1.py:1360–1362`, `bin/hook_stop_fila1.py:1425–1478`, `bin/hook_stop_fila1.py:1546–1554`, `bin/hook_stop_fila1.py:1584–1595`, `bin/hook_stop_fila1.py:1687`, `bin/hook_stop_fila1.py:1827–1831`.
- **`disjuntor.py`.** No B3, `_pergunta_b3` lê `PAREI: ! <obra> | …` como trava ou pergunta de desenho, e `lei: <obra>` como pergunta de lei. Ambas abertas para a mesma obra impedem a soltura por desenho respondido. Uma `RESPONDIDA por` de desenho pode instruir essa soltura com aval válido e novo APROVA. O B3 retém o **merge da obra**. `_responde_parei_b3` também lê a forma `PAREI: ! <obra> B3` para reescrevê-la. No B4, `PAREI: ! COTA` com escada ativa e handoff novo libera o Stop. O escritor do censo relê a faixa para conferir a publicação, e o PreToolUse chama o orçamento do hook. `bin/disjuntor.py:840–852`, `bin/disjuntor.py:869`, `bin/disjuntor.py:910–928`, `bin/disjuntor.py:964–981`, `bin/disjuntor.py:997–1037`, `bin/disjuntor.py:1746–1774`, `bin/disjuntor.py:1882–1909`, `bin/disjuntor.py:2353–2359`, `bin/disjuntor.py:2491–2510`, `bin/disjuntor.py:347–351`, `bin/disjuntor.py:3431–3444`.
- **`rc_sem_colher.py`.** Lê a faixa do censo e só a primeira linha da janela. Um `PAREI:` comum, com ou sem `!`, cala `OBRA OCIOSA` apenas para o ID inteiro na trava antes do primeiro `|`, salvo `RESPONDIDA por`. Censo exige prova. `ESPERANDO:` provado cala a obra só quando as identidades medidas apontam uma única obra. `lei:` cru fica fora desse filtro. A lista `OBRA PARADA` vem de `PROXIMO.md` com trava já satisfeita, por outro caminho. `bin/rc_sem_colher.py:453–498`, `bin/rc_sem_colher.py:551–567`, `bin/rc_sem_colher.py:601–656`, `bin/rc_sem_colher.py:733–757`.
- **`handoff_sessao.sh`.** Lista até quatro linhas `PAREI`, `lei:` ou `!:` do bloco antes do primeiro `## `, reconhece citação e negrito e exibe DISCO à parte. Uma linha começada por `RESPONDIDA` fica fora desse recorte. Imprime separadamente se o `PAREI` trava o item em curso e se devolve o turno, pelos dois vereditos do hook. Exibe a prova de censo pela mesma função do Stop e a lista de travas pelo juiz do BACKLOG. `bin/handoff_sessao.sh:94–155`, `bin/handoff_sessao.sh:309–320`.
- **`alarme_sessao_ociosa.py`.** Nas primeiras 40 linhas, `PAREI:` comum com ou sem `!` silencia o alarme **da sessão inteira**, inclusive se outra obra estiver livre. Exclui DISCO e `RESPONDIDA` terminal e exige prova para `censo-`. `lei:` e `ESPERANDO:` puros ficam fora. O alarme não controla o Stop. `bin/alarme_sessao_ociosa.py:33–45`, `bin/alarme_sessao_ociosa.py:119–158`.
- **`disco_estado.py`.** Reconhece a própria linha de máquina `PAREI: ! DISCO-VIGIA` ou `AVISO:` para substituí-la ou removê-la. A inserção fica depois da segunda linha útil da janela do Stop/B3. `lei:` entra apenas na contagem de linhas úteis. `bin/disco_estado.py:378`, `bin/disco_estado.py:389–451`.
- **`.claude/` e consumidores indiretos.** `settings.json` liga Stop, PreToolUse e PreCompact aos leitores acima. SessionStart imprime o handoff gravado. As skills registram a conduta de despachar, baixar `RESPONDIDA` e preparar o handoff. `keepalive.sh` reconhece texto do tmux, e `backlog_estado.py` consulta o juiz do BACKLOG. `.claude/settings.json:3–68`, `.claude/skills/fila-e-dossie/SKILL.md:25–29`, `.claude/skills/paradas-e-avais/SKILL.md:47–49`, `.claude/skills/raias-e-pouso/SKILL.md:33–35`, `bin/keepalive.sh:5–8`, `bin/backlog_estado.py:56–67`.

**Selos de `bin/tests/`**

| Selo | Caso que fixa |
|---|---|
| `test_hook_parei_com_andavel.sh:40–61` | O261 em `!` com VARREDURA livre dá veredito de não devolver pelo PAREI. O recado manda seguir e conta uma andável. VARREDURA marcada em `!` no BACKLOG devolve. |
| `test_hook_parei_trava_o_item_em_curso.sh:52–76` | Export em `!` com O261 em curso fica fora da porta. `!` do próprio O261 com o restante travado libera. SONDA não vale como trava. |
| `test_hook_parei_casa_id_inteiro.sh:56–75` | O142 casa inteiro apesar de O1/O14, O1 congelado fica fora e `PAREI: … lei:` sem `!` não libera pela porta. |
| `test_hook_parei_so_lei.sh:42–76`, `test_hook_nao_cobra_congelado.sh:174–191` | Decisão técnica e lei caem no aviso. `!` da obra viva libera. Só registro fica fora da fila. A trava da congelada não cala a obra viva. |
| `test_hook_stop_saida_valida.sh:40–48`, `test_hook_stop_borda.sh:187–212`, `_saida_do_stop.sh:4–18` | Saída silenciosa por PAREI, motivo `o RELATO declara PAREI` e uma leitura do BACKLOG por Stop. O auxiliar expõe o aviso que também sai em silêncio. |
| `test_hook_le_o_marcador.sh:50`, `test_hook_nao_para_por_processo.sh:47–78`, `test_hook_nao_escreve_parei.sh:15–22` | Marcador com RELATO neutro, processo sozinho não serve de PAREI e o hook não sintetiza `PAREI: hook…`. |
| `test_hook_esperando_com_prova.sh:66–191`, `test_hook_esperando_com_prova.sh:192–251`, `test_censo_antes_da_vaga.sh:375–479`, `test_codex_pergunta.sh:420–422` | PID/arquivo provado versus prova ruim, censo com wrapper vivo versus morto ou de outra obra, efeito no alarme e handoff, escrita idempotente na faixa sem deslocar a janela e emissão de `ESPERANDO:` pelo wrapper. |
| `test_rc_sem_colher.sh:519–600`, `test_rc_sem_colher.sh:675–741` | Espera vinculada à obra, censo com e sem prova, ID inteiro antes do `\|`, outra obra, linha histórica ou respondida. |
| `test_handoff_sessao.sh:140–166`, `test_alarme_vigia_a_sessao.sh:23–24`, `test_disco_estado.sh:531–574` | Lei citada após 14 respondidas aparece no handoff. PAREI nomeado cala o alarme. DISCO aparece inteiro no handoff, preserva a janela e sozinho não cala o alarme. |
| `test_b3_solta_sozinho.sh:162–187`, `test_b3_solta_sozinho.sh:507–575`, `test_b3_solta_sozinho.sh:637–648` | Desenho respondido precisa de APROVA posterior. Lei aberta impede essa soltura. Rearme marca só a obra, é idempotente e deixa de calar o alarme. PreToolUse respeita a declaração de espera. |
| `test_disjuntor.sh:123–137`, `test_disjuntor.sh:376–389`, `test_disjuntor.sh:529–534`, `test_disjuntor.sh:1287–1316`, `test_orcamento_contexto.sh:187–245`, `test_orcamento_contexto.sh:346–359` | Pares de CLEAR e COTA com handoff, janela de B3, recusa de merge armado, expiração de CLEAR, exclusão do CLEAR genérico e adiamento do gatilho por espera provada ou PAREI comum que libera. |

## ESCRITORES

- **Sessão.** Publica `PAREI: ! <trava> | espera <quem>` ou `lei:` com a pergunta, marca a linha `RESPONDIDA por <aval/hora>` quando chega a resposta e retoma a obra. O topo mostra a baixa do `!` da DIA e o despacho da f33. A sessão também escreve as linhas de CLEAR/COTA pedidas pelos respectivos recados. `CLAUDE.md:168–179`, `.claude/skills/paradas-e-avais/SKILL.md:47–49`, `app/docs/RELATO.md:2–8`, `bin/hook_stop_fila1.py:1423–1424`, `bin/disjuntor.py:2508–2510`.
- **Scripts.** `disjuntor._parei_censo_no_relato` insere `PAREI: censo-<obra>` por `esteira_vigia.no_topo`, sob trava e sem duplicar. `rearma_b3` reescreve a linha B3 como `RESPONDIDA` após gravar o estado. `disco_estado.no_topo_disco` grava ou remove a linha de DISCO. `codex_pergunta.sh` emite `ESPERANDO:` no stderr, e o handoff grava `HANDOFF-SESSAO.md`. `bin/disjuntor.py:321–351`, `app/core/esteira_vigia.py:865–892`, `bin/disjuntor.py:1882–1909`, `bin/disjuntor.py:1957–1963`, `bin/disco_estado.py:407–451`, `bin/codex_pergunta.sh:1009`, `bin/handoff_sessao.sh:341–352`.

## DECISOES

- **Encaixe mínimo.** Mudar `_relato_parou` para consultar se sobrou obra despachável depois de aplicar as travas `!` e `lei:` **por ID de obra** à lista existente. Fazer `_parei_do_em_curso` e o recado consultarem a mesma identificação de travas. O marcador dá a prioridade, e mudar o marcador deixa a trava ligada ao ID original. Reusar `_casa_id_inteiro` e o classificador do topo, ler as declarações vigentes uma vez e excluir as respondidas. Aplicar o filtro ao despacho e ao veredito do Stop, preservando a lista de pertença que o disjuntor usa para exigir censo. Alterar PARADA item 1 no mesmo commit do hook, com o item 2 regendo o que exige `!`. `bin/hook_stop_fila1.py:117–124`, `bin/hook_stop_fila1.py:246–329`, `bin/hook_stop_fila1.py:544–553`, `bin/hook_stop_fila1.py:1655–1738`, `bin/disjuntor.py:2824–2835`, `bin/disjuntor.py:2935–2939`, `CLAUDE.md:168–175`, `app/docs/BACKLOG.md:1354`.
- **RED.** Estender `test_hook_parei_com_andavel.sh`. Com A no topo da fila e `PAREI: ! A`, B livre e C com `lei: C`, o resultado deve ter só B despachável. Mover `ORDEM-VIVA-TOPO` para B e conferir que A continua estacionada. O contra-exemplo põe B também em `!`, mantendo C em `lei:`. Deve devolver pelo caminho da fila toda estacionada, com o motivo na trilha. Ao marcar o `!` de A `RESPONDIDA`, só A volta a ficar despachável. Usar o veredito e a trilha como oráculos, pois o aviso também tem stdout vazio. Na sonda em memória, o código atual manteve A andável após mover o marcador e devolveu `False` para `_relato_parou` quando as demais travas estavam só no RELATO. `bin/tests/test_hook_parei_com_andavel.sh:25–61`, `bin/tests/_saida_do_stop.sh:4–18`, `bin/hook_stop_fila1.py:287–309`, `bin/hook_stop_fila1.py:1655–1669`, `bin/hook_stop_fila1.py:1882–1891`.
- **Alarme de sessão.** O leitor atual pode calar a cobrança global com uma só obra em `!`. Se o alarme tiver de cobrar as demais, o encaixe é consumir o mesmo veredito de andáveis, sem outro predicado. `bin/alarme_sessao_ociosa.py:33–45`, `bin/alarme_sessao_ociosa.py:138–158`, `CLAUDE.md:14–16`.
- **Verificação.** Censo por leitura e sonda em memória. Execução dos selos e correspondência da árvore ao hash informado [nao verificado].

perguntas de lei: 0

## 05/12 15:25 · sessao 114b027ca72e · RAZAO-DA-SOBRA · construtor · origem=Code

A c30 liga o escritor do mensal ao publicador existente de Pautas do DP. Cada campo financeiro alterado leva o pago gravado antes e o devido gravado depois. A reversão com flag registra o ID da Pauta no JSON e na auditoria. [fechamento.py:596](/home/ronald/wt-codex-razao-da-sobra-124016/app/ponto/services/fechamento.py:596) · [aplicar_col900.py:114](/home/ronald/wt-codex-razao-da-sobra-124016/app/ponto/management/commands/aplicar_col900.py:114) [nao verificado]

Escolhi o escritor comum porque batidas, células, tela e comandos passam por ele. A restauração de snapshots usa o mesmo publicador. O passivo validado e o Plano de Folgas já publicavam no próprio ato. [Censo no r.md](/home/ronald/wt-codex-razao-da-sobra-124016/app/r.md:9) [nao verificado]

**42 testes sem banco passaram.** O RED inicial falhou pela falta da Pauta após a mudança do mensal. As cinco trocas em memória caíram por asserção. [r.md:17](/home/ronald/wt-codex-razao-da-sobra-124016/app/r.md:17) [nao verificado]

- Suprimir a publicação após gravar o mensal derruba a asserção que exige uma Pauta. [mut_c30.json:3](/home/ronald/wt-codex-razao-da-sobra-124016/app/mut_c30.json:3)
- Usar o devido nos dois lados produz `pago 0 → devido 0` onde o teste exige `pago 1 → devido 0`. [mut_c30.json:9](/home/ronald/wt-codex-razao-da-sobra-124016/app/mut_c30.json:9) [nao verificado]
- Publicar com o mensal igual derruba a asserção de ausência de aviso. [mut_c30.json:15](/home/ronald/wt-codex-razao-da-sobra-124016/app/mut_c30.json:15)
- Mover a GUARDA de 09 para 08 deixa a lavra alterar o mensal de setembro e derruba a asserção de preservação. [mut_c30.json:21](/home/ronald/wt-codex-razao-da-sobra-124016/app/mut_c30.json:21)
- Omitir o ID da cabeça derruba a asserção que liga o JSON à Pauta publicada. [mut_c30.json:27](/home/ronald/wt-codex-razao-da-sobra-124016/app/mut_c30.json:27) [nao verificado]

A execução dos casos Django, a suíte integral, as permissões do autor automático em produção e a concorrência entre exportação inicial e recálculo direto estão [nao verificado]. A certificação cabe ao Code e ao opus verificador. [r.md:24](/home/ronald/wt-codex-razao-da-sobra-124016/app/r.md:24) · [msg_c30.txt](/home/ronald/wt-codex-razao-da-sobra-124016/app/msg_c30.txt:1) [nao verificado]

## 05/12 15:11 · sessao be6311aafba1 · CRON-NAO-CABE-SOMBRA-87-MIN · construtor · origem=Code

A c7q corrigiu **18 referências de agenda** na origem, incluindo os três achados do laudo. Os textos apontam para `app/docs/CRONS.md`. A janela de backup em `bin/trava.sh` teve apenas os comentários alterados. O censo registra cada ocorrência e por que foi corrigida ou preservada. [Censo em r.md](/home/ronald/wt-codex-cron-nao-cabe-sombra-87-min-135343/app/r.md:4)

**RED-CERTO.** Na base `291b849ed`, o selo do app teve 14 falhas e o do host apontou 5 ocorrências. Na cura, os 4 testes do app e o selo do host passaram. Cada mutante restaurou um dos 18 trechos antigos isoladamente. O 19º removeu a linha de `lavrar_previsto_cego` da consulta. Todos retornaram `rc 1`. [Evidências em r.md](/home/ronald/wt-codex-cron-nao-cabe-sombra-87-min-135343/app/r.md:54)

A mensagem da volta inclui a linha `LEI-AKITA` e a referência corrigida ao laudo c7p. [msg_c7q.txt](/home/ronald/wt-codex-cron-nao-cabe-sombra-87-min-135343/app/msg_c7q.txt:9)

O recorte adicional de testes Django ficou bloqueado pela ausência de `django.conf`. Suite inteira e verificação do opus [nao verificado]. [r.md](/home/ronald/wt-codex-cron-nao-cabe-sombra-87-min-135343/app/r.md:60) [nao verificado]

## 05/12 15:09 · sessao 237e73ac26ca · RAZAO-DA-SOBRA · construtor · origem=Code

RESUMO: achado 1 | proximo: Code rodar suite e RED-CERTO e encaminhar ao opus verificador | onde: app/ponto/services/fechamento.py:697  
leis lidas: LEI-AKITA 13 (CLAUDE.md:39), L-092 (app/docs/LEIS.md:125), L-126 (app/docs/LEIS.md:147), L-113 (app/docs/LEIS.md:155), L-113 x DINHEIRO 2 (app/docs/LEIS.md:156), DINHEIRO 2 (.claude/skills/dinheiro-e-exportacao/SKILL.md:30), DUAS-RESPOSTAS (app/docs/PROMPTS.md:2036), CODEX-FAZ-TUDO (app/docs/PROMPTS.md:3258), WRAPPER-JA (app/docs/PROMPTS.md:3265), CINCO-RESPOSTAS (app/docs/PROMPTS.md:3500).

**Achado 1.** A reversão com flag grava JSON e auditoria. O escritor mensal emite um `WARNING` com escopo e motivo, sem publicar ao DP os valores pago e devido. A publicação dos dois números existe no fluxo do passivo validado. [app/ponto/management/commands/aplicar_col900.py:186] [app/ponto/services/fechamento.py:697] [app/chamados/services/passivo_validado.py:201] [app/chamados/services/passivo_validado.py:505]

Os testes da 11 agora exigem a restauração do DNA de 07/11, `DiaPago` de 480 para 240 min e mudança no hash mensal. O teste do comando confere JSON e auditoria antes da porta e os dois hashes após os callbacks. O teste existente da 09 já exige a restauração da célula e a preservação do gravado. [app/ponto/tests/test_reverter_regen_recalcula_dinheiro.py:132] [app/ponto/tests/test_reverter_regen_recalcula_dinheiro.py:176] [app/ponto/tests/test_reverter_regen_recalcula_dinheiro.py:211] [app/ponto/tests/test_reverter_regen_recalcula_dinheiro.py:229] [nao verificado]

**37 testes sem banco passaram.** O dublê fornece `django.db.models.Q` à porta real. Remover o dublê em memória reproduziu os três erros de importação. Os casos Django e a certificação RED-CERTO estão [nao verificado]. [app/ponto/tests/test_reverter_exportada_sem_banco.py:482] [app/r.md:13] [app/r.md:18] [nao verificado]

Os quatro mutantes falharam por asserção nos ensaios sem banco:

- **Pular a exportada sem GUARDA.** Reintroduz o salto no callback compartilhado. O ensaio observou zero turno aberto em vez de um. [app/mut_c29.json:3] [app/ponto/tests/test_razao_sobra_c15n_sem_banco.py:197]
- **Recalcular a 09 guardada.** Apaga a entrada da GUARDA. O ensaio observou um turno aberto em vez de zero. [app/mut_c29.json:9] [app/ponto/tests/test_razao_sobra_c15n_sem_banco.py:206]
- **Pular a trilha anterior à porta.** Suprime o preparo do JSON e da auditoria. A asserção falhou pela falta do JSON na entrada da porta. [app/mut_c29.json:15] [app/ponto/tests/test_reverter_exportada_sem_banco.py:180]
- **Fotografar antes dos callbacks.** Conclui a trilha imediatamente. A asserção encontrou o JSON concluído quando ainda deveria estar preparado. [app/mut_c29.json:21] [app/ponto/tests/test_reverter_exportada_sem_banco.py:295]

Arquivos da entrega: [r.md](/home/ronald/wt-codex-razao-da-sobra-124016/app/r.md:1), [msg_c29.txt](/home/ronald/wt-codex-razao-da-sobra-124016/app/msg_c29.txt:1) e [mut_c29.json](/home/ronald/wt-codex-razao-da-sobra-124016/app/mut_c29.json:1).

## 05/12 15:05 · sessao 64d50e94cd27 · GRADE-FONTE-EM-DADOS · construtor · origem=Code

RESUMO: verde | proximo: Code conferir suite, RED e mutante, seguido do opus verificador | onde: bin/placar_grade.py:255  
leis lidas: LEI-AKITA 5, 9, 10 e 11 (`CLAUDE.md:22`, `CLAUDE.md:31`), L-126 (`app/docs/LEIS.md:147`), RED-CERTO (`.claude/skills/codex-e-agentes/SKILL.md:22`).

Adicionei quatro comentários junto às capturas, com a falha, o motivo da recusa e o código recebido pelo leitor. O diff contém apenas comentários e a AST é idêntica à do HEAD. (`bin/placar_grade.py:255`, `bin/placar_grade.py:367`, `bin/placar_grade.py:532`, `bin/placar_grade.py:665`)

A mensagem c22b aponta para os quatro sítios e preserva a linha LEI-AKITA, inclusive o RED. Os três testes locais citados passaram. (`bin/tests/test_grade_publicada.py:429`, `bin/tests/test_grade_publicada.py:922`, `bin/tests/test_grade_fonte_em_dados.py:876`) [app/msg_c22b.txt](/home/ronald/wt-codex-grade-fonte-em-dados-131136/app/msg_c22b.txt:9)

A âncora do anexo continua única e literal, então `mut_c22b.json` é dispensável. O mutante remove `medicao` dos dados serializados para o SHA-256 da tomada. O teste de referência exige recusa quando só a média muda. (`bin/placar_grade.py:353`, `bin/tests/test_grade_publicada.py:429`) A execução do mutante, o RED histórico e a suíte de certificação ficam [nao verificado].

## 05/12 15:01 · sessao 148f677424c0 · GRADE-FONTE-EM-DADOS · construtor · origem=Code

Escolhi o **caminho (a)**. O teste da média passou na c20 e na c21, então ficou em **preservação**. O campo `RED` lista os dois testes do Inventário que falharam na c20 e passaram na c21. [r.md](/home/ronald/wt-codex-grade-fonte-em-dados-131136/app/r.md:4) · [msg_c22.txt](/home/ronald/wt-codex-grade-fonte-em-dados-131136/app/msg_c22.txt:10) [nao verificado]

O mutante retira `medicao` do SHA-256 na emissão e na conferência da tomada, mantendo o campo no JSON privado. Na execução em memória, a média adulterada passou pela raspagem com código 0 e o teste falhou em `0 != 1`. O mesmo JSON está nos dois arquivos. [mut_c22.json](/home/ronald/wt-codex-grade-fonte-em-dados-131136/app/mut_c22.json:1) · [r.md](/home/ronald/wt-codex-grade-fonte-em-dados-131136/app/r.md:8) [nao verificado]

A mensagem documenta o motivo e o diagnóstico dos três `suppress` e de `_commit`. As quatro proteções barram a emissão ou publicação quando falta a prova exigida. A entrega se limita aos três arquivos solicitados. [msg_c22.txt](/home/ronald/wt-codex-grade-fonte-em-dados-131136/app/msg_c22.txt:5)

RED-CERTO oficial, suíte inteira, verificador Codex e opus final [nao verificado]. [r.md](/home/ronald/wt-codex-grade-fonte-em-dados-131136/app/r.md:23) [nao verificado]

## 05/12 14:56 · sessao ef60aac225cb · RAZAO-DA-SOBRA · construtor · origem=Code

**bloqueia 1.** A fixture exporta 11/2026, e a `GUARDA_COMPETENCIA` contém só 09/2026. Para a 11, a L-113 prevê recálculo pelo caminho genérico. DINHEIRO 2 reserva o rito REGEN-EM-EXPORTADA à competência guardada. A decisão para Ronald é se a reversão com flag deve ter uma exceção que preserve o gravado da 11. [Triagem](/home/ronald/wt-codex-razao-da-sobra-124016/app/r.md:6) · [Decisão](/home/ronald/wt-codex-razao-da-sobra-124016/app/r.md:17)

Na fixture, o previsto de 07/11 vai de **480 para 240 minutos (−4 h)** pela regra de recálculo. O GREEN c27 registra a mudança do hash mensal de `f59f7f55e76f` para `ae9a6082ef02`. Totais mensais, rubricas e valores em reais estão [nao verificado]. [Evidência](/home/ronald/wt-codex-razao-da-sobra-124016/app/r.md:12)

O recorte sem banco da c27 passou **11/11**. A execução conjunta teve três erros por falta de `django.db.models` no dublê da reversão. A certificação RED-CERTO está [nao verificado]. [Verificação](/home/ronald/wt-codex-razao-da-sobra-124016/app/r.md:23) [nao verificado]

A entrega contém [r.md](/home/ronald/wt-codex-razao-da-sobra-124016/app/r.md:1) e [msg_c28.txt](/home/ronald/wt-codex-razao-da-sobra-124016/app/msg_c28.txt:1), com código, testes e sítios de mutação preservados. [nao verificado]

## 05/12 14:55 · sessao a0e75859f166 · DIA-DA-BATIDA-JUIZ-UNICO · construtor · origem=Code

RESUMO: bloqueia 1 | proximo: aval para passar a recusa publicada ao juiz | onde: app/ponto/motor_calculo_v2.py:663

A sonda em memória confirmou que, mesmo com o dia recusado excluído pelo adaptador, a chamada direta volta a consultar a ata e apura **660 minutos, contra 420 esperados**. Suprimir apenas o `append` deixou um intervalo do dia recusado. Passar a recusa ao juiz na linha 663 evitou os dois efeitos. [Motor:663](/home/ronald/wt-codex-dia-da-batida-juiz-unico-132508/app/ponto/motor_calculo_v2.py:663) · [Sonda no r.md](/home/ronald/wt-codex-dia-da-batida-juiz-unico-132508/app/r.md:6)

A volta ficou nos dois documentos. O `r.md` inclui o diff herdado contra `d0e08cb76`, a falha de **uma chamada a `_escalas_da_ata` contra zero** e a descrição do mutante proposto. Os três testes de f31 passaram e os cinco mutantes falharam por asserção em memória, com dublês na pré-marcação. Suíte Django e certificação RED-CERTO [nao verificado]. [r.md](/home/ronald/wt-codex-dia-da-batida-juiz-unico-132508/app/r.md) · [msg_f32.txt](/home/ronald/wt-codex-dia-da-batida-juiz-unico-132508/app/msg_f32.txt)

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

_10699 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
