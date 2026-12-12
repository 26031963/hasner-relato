# CODEX-ESTADO

> Ultima resposta processada: **12/12/2026 14:25** · publicado em **12/12/2026 14:25** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 12/12 14:25 · sessao 0f783804963a · LIMPEZA-3-DISCO-1212-1318 · construtor · origem=Code

RESUMO: bloqueia 1 | proximo: ajustar o teto de linhas da c2 | onde: bin/retencao_disco.py:520

### r.md

Parei pelo limite de tamanho. A base tem 648 linhas, e avaliei as 220 como teto de linhas novas. Não encontrei um desenho que coubesse nesse teto com prova por cópia, confirmação remota e prazo efetivo nos subprocessos. A cópia ficou sem alterações. `bin/retencao_disco.py:520`, `bin/retencao_disco.py:648`.

**Ficou de fora**

- **Elegibilidade e uso vivo por cópia.** O leitor de vagas lista aberturas sem fecho das últimas 24 h. A projeção registra a worktree e o motivo, e o escritor pode gravar `.recusa` em um diretório canônico sob `logs/`. A prova ainda precisa cruzar essas fontes por cópia, conferir cwd, FD e argv sob o `flock` e tratar as montagens efetivas dos contêineres. `bin/codex_vagas_estado.py:19`, `bin/codex_vagas_estado.py:50`, `bin/codex_pergunta.sh:232`, `bin/codex_pergunta.sh:423`, `bin/codex_pergunta.sh:1115`, `bin/retencao_disco.py:126`, `bin/suite.sh:79`.
- **Plano publicado, remoção e tetos.** O escritor atômico e a trava do RELATO são reutilizáveis. Faltaram o bloco do seco explícito, a confirmação no commit anunciado pelo remoto, a reconferência sob a trava e a baixa com trilha por item. A passada atual verifica o relógio entre itens e ainda chama medições com limites próprios. `app/core/esteira_vigia.py:850`, `app/core/esteira_vigia.py:919`, `bin/relato.sh:262`, `bin/retencao_disco.py:486`, `bin/retencao_disco.py:548`, `bin/retencao_disco.py:581`.
- **Selo novo, RED e mutantes.** Não foram produzidos nem executados. O efeito da c2 sobre as 191 cópias do recorte está [nao verificado].

**Para o opus em `test_disco_estado.sh`**

Preservar F para os tetos dos produtores antigos e G para a trava compartilhada. Em R, preservar a falha intermediária do produtor antigo e acrescentar uma fixture de `wt` com plano publicado num origin bare local. Injetar a falha depois de uma baixa e exigir que o `finally` registre essa baixa com os dois `df`. `bin/tests/test_disco_estado.sh:408`, `bin/tests/test_disco_estado.sh:443`, `bin/tests/test_disco_estado.sh:603`, `bin/retencao_disco.py:584`.

## 12/12 14:24 · sessao 4fd6635d67ef · FOLHA-ONLINE-DEFASAGEM-DO-GRAVADO · verificador · origem=Code

RESUMO: bloqueia 1 | proximo: fechar o recibo MÃO ÚNICA da c86 e passar ao opus final | onde: x_provas.txt:27

Os oito arquivos da cópia batem com os blobs de destino do patch. A associação independente da cópia ao commit `3b8d7a492a6131ce950ed005c44ceb97f6adee39` fica [nao verificado]. `x_diff_c82_c86.patch:2`

## Quatro bloqueios do laudo anterior

| Bloqueio | Veredito |
|---|---|
| **1. Lavra comum esgotada deixa de reter a mesma foto** | **Superado pela decisão c85.** A O261-E-F1 exige `lavrar → E2 → reconciliar` no julgamento da batida que acende os marcos. O O-OUTBOX exige evento no mesmo `atomic` e consumo idempotente. L-060 exige vigia e alarme, L-061 manda ler a lâmpada e L-117 disciplina lacunas. Esses textos sustentam o diagnóstico pelo estoque de mortos. O veto causal da lavra comum era a exigência adicional abandonada pela c85. O teste da c86 exige baixa do despertar, fecho do chamado e alarme com a origem esgotada. `app/docs/PROMPTS.md:1691` · `app/docs/CORTES.md:502` · `app/docs/LEIS.md:94` · `app/docs/LEIS.md:95` · `app/docs/LEIS.md:138` · `app/ponto/tests/test_folha_online_defasagem.py:191` |
| **2. Recusa de admissão gera retenção de competência** | **Curado.** O E2 pula a pergunta recusada antes do carimbo. O teste distingue setembro admitido, com retenção K6, de setembro fora da unidade, com zero retenções. Reintroduzir o ramo derrubou o caso de negócio e o censo. `app/chamados/reconciliador.py:847` · `app/ponto/tests/test_os6_turno_aberto_saida.py:701` · `x_provas.txt:18` |
| **3. Segunda definição de evento pendente** | **Curado no código.** A seleção e a releitura sob trava usam `eventos_pendentes()`. Os PKs da releitura vêm dos eventos prontos do colaborador, das células selecionadas e do corte da rodada. A regra única fica no seletor, em linha com L-002. `app/chamados/reconciliador.py:1585` · `app/chamados/reconciliador.py:1798` · `app/docs/LEIS.md:60` |
| **4. Certificação MÃO ÚNICA** | **Aberto na prova.** O anexo registra 603 testes verdes no recorte e `VOLTA_VERDE` com 20.107 testes. Faltam no material fornecido o recibo vinculado à árvore e às labels efetivas, os REDs de negócio contra c42 e do JV3 por asserção, as medidas C8 e o censo da candidata [nao verificado]. `x_provas.txt:2` · `x_provas.txt:27` · `CLAUDE.md:160` · `app/docs/CORTES.md:638` · `app/ponto/tests/test_selo_chokepoint_escrita.py:218` · `app/ponto/tests/test_selo_chokepoint_escrita.py:254` |

## Efeito do diff c82 → c86

- **Retenção e fecho.** A escrita retirada é a trilha `pergunta_retida_competencia_entregue` provocada pela recusa de admissão. O lastro agora consulta a admissão antes de ler a ata. Assim, uma ata inválida fora da unidade deixa de abortar a entrega da outra célula, que pode efetivar seu carimbo, fecho e baixa naquela rodada. As portas de carimbo e fecho, o `agora` da baixa e a expiração dos eventos já baixados seguem pelos caminhos existentes. `x_diff_c82_c86.patch:1` · `app/chamados/reconciliador.py:847` · `app/chamados/reconciliador.py:2104` · `app/ponto/services/lastro.py:433` · `app/ponto/tests/test_folha_online_defasagem_c27_fila.py:540` · `app/chamados/reconciliador.py:1874` · `app/chamados/reconciliador.py:1769`
- **Gravado e exportada.** A fórmula de `publicacao` citada na entrega é da reversão da c84. Ela já vale no delta fornecido desde c82. O alcance financeiro do delta é indireto, pela entrega de uma unidade que agora consegue concluir e pelo escritor mensal existente. Uma exportada fora da guarda pode recalcular por esse caminho. Para empresa com entrega vigente na 09/2026, o escritor aplica a guarda. Variação de rubrica, gravado ou TXT em produção [nao verificado]. `x_diff_c82_c86.patch:1` · `app/ponto/portas/celula.py:1341` · `app/ponto/portas/celula.py:1245` · `app/chamados/reconciliador.py:2051` · `app/docs/LEIS.md:156` · `app/ponto/services/fechamento.py:39` · `app/ponto/services/fechamento.py:1142`

## FILA

- **`publicacao=True` legado.** A c86 lê o booleano gravado como publicação, inclusive para uma origem comum antiga indistinguível de frota. Uma origem da foto atual, sem baixa e no teto, fica no estoque morto e pode reter o próximo despertar da mesma foto. Uma foto superada aguarda a relavra válida do lote ou prova de baixa posterior e pode então baixar sem repetir o efeito antigo. Uma publicação válida pode baixar sem pedido mensal quando o ato não tocou dias ou quando `despachar=False`. Falha na entrega exigida impede a baixa da unidade. São caminhos herdados. Existência, quantidade e destino de linhas reais [nao verificado]. `app/chamados/reconciliador.py:94` · `app/chamados/reconciliador.py:1596` · `app/chamados/reconciliador.py:1824` · `app/chamados/reconciliador.py:1832` · `app/chamados/reconciliador.py:1860` · `app/chamados/reconciliador.py:1924` · `app/ponto/portas/celula.py:1215` · `app/ponto/portas/celula.py:1231` · `app/ponto/portas/celula.py:1254`

## Assertes e mutantes

- O C20 acrescenta `publicacao is False` e conserva identidade e fecho. O RED da lavra comum troca deliberadamente a expectativa de veto e diagnóstico causal por baixa sem débito, fecho, erro original intacto e alarme `2`. No OS6, a lista final ainda confere as células fabricadas com sucesso. A verificação do PK em **cada tentativa** saiu, inclusive na primeira tentativa que lança erro. `app/chamados/tests/test_c20_juiz3_outbox.py:300` · `app/ponto/tests/test_folha_online_defasagem.py:203` · `app/ponto/tests/test_os6_turno_aberto_saida.py:462` · `app/ponto/tests/test_os6_turno_aberto_saida.py:694`
- Caíram ata antes da admissão, M1–M3 e veto após a recusa. `mut_releitura_local` passou no primeiro recorte. `releitura_sob_trava_local` caiu na c86b, inclusive no teste do relógio. Esse teste substitui `eventos_pendentes` e confere a chamada com `travar=True`. A mordida contra retirar **só** o `select_for_update()` de dentro do seletor real fica [nao verificado]. `x_provas.txt:3` · `x_provas.txt:5` · `x_provas.txt:10` · `x_provas.txt:15` · `x_provas.txt:17` · `x_provas.txt:18` · `x_provas.txt:21` · `x_provas.txt:26` · `app/chamados/tests/test_os6_relogio_memoria.py:639` · `app/chamados/tests/test_os6_relogio_memoria.py:664` · `app/chamados/reconciliador.py:1591`

## Opus final antes do pouso [nao verificado]

1. Vincular inteira, labels, bateria L-114, REDs, mutantes e censo à candidata. `app/docs/CORTES.md:638` · `app/docs/LEIS.md:154`
2. Conferir C8 nos tetos 254 e 318 e a trava real na releitura, com ordem e isolamento por célula, alias e schema. `app/ponto/tests/test_selo_chokepoint_escrita.py:218` · `app/ponto/tests/test_selo_chokepoint_escrita.py:254` · `app/chamados/reconciliador.py:1791` · `app/chamados/reconciliador.py:1869`
3. Rastrear a obra inteira até o escritor mensal, incluindo recuperação de falha, pendências na reversão, hashes da 09 e Pauta DP por rubrica. Provas de produção [nao verificado]. `app/chamados/reconciliador.py:2051` · `app/ponto/services/fechamento.py:39` · `app/docs/CORTES.md:663`
4. Fechar o opus sobre a árvore candidata e conferir a suíte de pouso e o B3 no merge. `app/docs/RELATO.md:47` · `app/docs/CORTES.md:638`

## 12/12 14:22 · sessao 18b8bd61d837 · LIMPEZA-3-DISCO-1212-1318 · construtor · origem=Code

RESUMO: bloqueia 1 | proximo: compartilhar o flock da copia com o lancamento comum da pista | onde: bin/suite.sh:417

## r.md

A pista pode aceitar um job entre a última consulta de `estado` e a remoção da cópia. A rota comum grava `refs/pista/<sha>` e chama `pede` sem adquirir o `flock` da cópia. A trava `lanca.lock` só cobre o ramo ACORDA. Uma nova consulta dentro de `retencao_disco.py` ainda deixa essa janela. Fechá-la exige uma mudança fora dos dois arquivos autorizados. (`bin/suite.sh:417–429`, `bin/suite.sh:505–513`, `bin/suite.sh:633–637`, `bin/suite.sh:659–669`)

A prova de recusa também tem alcance por cópia. A projeção atual registra `wt`, `git_dir` e o motivo quando o fecho conclui. A trilha `ini/fim` traz obra, hash e PID, e o escritor aceita respostas em diretórios canônicos sob `logs/`. Um fecho inconclusivo conserva as cópias compatíveis com essa chamada. A cobertura do histórico legado está [nao verificado]. (`bin/codex_pergunta.sh:232–250`, `bin/codex_pergunta.sh:408–440`, `bin/codex_pergunta.sh:517–525`, `bin/codex_pergunta.sh:796–816`)

Parei antes de alterar o produtor. Ficaram pendentes o plano seco e a porta publicada, a baixa e sua trilha, os quatro grupos de RED e os diffs dos mutantes. A recuperação efetiva dos 14,4 GiB está [nao verificado]. (`bin/retencao_disco.py:520–587`, `bin/retencao_disco.py:628–644`)

**Para o opus.** No selo vigente, manter a prova dos tetos da seção F e do `rc 75` da seção G. Na prova de falha intermediária, usar um plano confirmado no `origin` bare da fixture, provocar a falha depois da porta de publicação e exigir que o `finally` registre `df` antes e depois, além de qualquer baixa já concluída. (`bin/tests/test_disco_estado.sh:408–440`, `bin/tests/test_disco_estado.sh:443–468`, `bin/tests/test_disco_estado.sh:603–616`)

## 12/12 14:18 · sessao 89e88bb5fe0f · RETRATO-CAI-NO-LINK · verificador · origem=Code

RESUMO: vermelho | bloqueia 3 | proximo: fechar a prova do RED, remover a segunda tentativa de reverse e testar o href renderizado | onde: app/core/templatetags/nav_extras.py:94

Os sete blobs dos arquivos alterados na cópia batem com os índices do diff fornecido. A cópia está sem metadados Git, então a identidade do commit inteiro fica [nao verificado]. O placar fornecido registra 26 testes verdes na candidata, falha na base e os quatro mutantes mortos. `x_diff_c2.patch:1`, `x_red_c2.txt:1–6`. [nao verificado]

## Contrato 1 a 8

| Item | Veredito | Código e teste | [nao verificado]
|---|---|---|
| 1. RED da lavra real no core | **Parcial · BLOQUEIO 1** | O teste limpa o URLconf da thread, semeia a foto na mesma chave, confirma a retenção e o cartão com formulário antes de chamar o comando real, e cobra um único registro, avanço de `lavrado_em` e o endereço completo. A c1 relata que escreveu o teste antes da cura, mas a tentativa parou no import. O placar posterior mostra 34 erros na base, sem identificar o traceback desse teste. A falha específica no `reverse` antes da cura fica [nao verificado]. `app/folha/tests/test_retrato_destinos_no_core.py:21,54,63,72,80,82`, `x_c1_r.md:9`, `x_red_c2.txt:1–2`. |
| 2. Publicação estruturada sem `href` | **Cumprido** | `_publicar_endereco` faz `args` virar lista, converte os valores de data e remove `href`. A lavra compara o endereço gravado inteiro. O teste de classe cobra ida e volta em JSON. `app/chamados/services/tarefa_do_dia.py:908–914`, `app/folha/tests/test_retrato_destinos_no_core.py:89,144–151`. |
| 3. Um único formatador | **Parcial · BLOQUEIO 2** | O C19 devolve o `href` antigo ou resolve `rota`, `args` e `consulta`. O teste do prefixo antigo e M2 cobrem a preferência pelo gravado. Na tela da Central, o template passa o `href` pronto a `next_para`, que ainda tenta `reverse` sobre ele e captura `NoReverseMatch`. Esse trecho já existia na base e deixa a exigência de um único ponto de resolução em aberto. `app/chamados/services/tarefa_do_dia.py:1154–1172`, `app/folha/tests/test_retrato_destinos_no_core.py:164`, `app/templates/folha/_retrato_o_que_fazer.html:71–78`, `app/core/templatetags/nav_extras.py:91–107`, `x_red_c2.txt:4`. |
| 4. Chave normalizada | **Cumprido** | A chave combina data civil, rota, args em texto e consulta em pares de texto ordenados. A exceção de férias dispensa a data civil para os dois tipos de calendário. Há teste de equivalência antigo/novo e distinção da consulta, mais o teste existente de um calendário por turno. A execução deste último fica [nao verificado]. `app/chamados/services/tarefa_do_dia.py:1175–1182`, `app/folha/tests/test_retrato_destinos_no_core.py:203–213`, `app/folha/tests/test_retrato_portas_ferias_com_batida.py:86`, `x_red_c2.txt:5`. |
| 5. Sonda no core com a projeção da gaveta | **Cumprido** | A sonda pede `somente_estados=True`. Uma chamada a `destinos_vigentes` alimenta os estados, e o retorno acontece antes dos botões. O teste confirma `com_botao` na gaveta e compara o placar da sonda no core. A sonda ainda classifica como `fora_do_leitor` as datas que a gaveta não devolveu. `app/folha/management/commands/sondar_botoes_do_retrato.py:69–77`, `app/folha/retrato_folha.py:1037–1059`, `app/folha/tests/test_retrato_destinos_no_core.py:94–119`, `x_red_c2.txt:6`. |
| 6. Três formas do acervo | **Cumprido** | Há um teste para `enderecos` com `href`, um para `destino` estruturado e um para `destinos` com `tela/id`. A terceira forma recupera a rota pela tabela do motivo. Outros formatos no banco ficam [nao verificado]. `app/chamados/services/tarefa_do_dia.py:1099–1127`, `app/folha/tests/test_retrato_destinos_no_core.py:164,177,191`. |
| 7. Oito `href`s byte a byte na tela | **Parcial · BLOQUEIO 3** | Os oito literais passam sob `config.urls` no dicionário do botão. O teste para em `portas_e_dias_da_linha`, antes do HTML e do `contexto_volta` dos botões da Central. Também monta o registro em memória, sem formatar os endereços relidos da foto. O teste anterior foi mantido e passou a cobrar `href` na apresentação. `app/folha/tests/test_retrato_destinos_no_core.py:125–135,227–241`, `app/templates/folha/_retrato_o_que_fazer.html:71–78`, `app/folha/tests/test_os6_botao_do_dia_c2.py:336–343`. |
| 8. Classe de destinos no core | **Cumprido** | O teste passa pelas oito ofertas de `_destino_publicado` e por todas as entradas distintas de `PORTAS_POR_MOTIVO` em `destino_antigo_da_retencao`. Cobra estrutura, JSON e ausência de `href`. Os dois produtores convergem no publicador sem resolução. `app/folha/tests/test_retrato_destinos_no_core.py:139–162`, `app/chamados/services/tarefa_do_dia.py:917–950,1067–1096`, `x_red_c2.txt:1,3`. |

## Escritores, leitores e efeito no acervo

| Campo | Quem escreve e quem lê |
|---|---|
| `rota` | O C19 nomeia a rota da Central e das demais ofertas. Para `tela/id`, o leitor a recupera em `PORTAS_POR_MOTIVO`. A publicação também copia a rota da Central para `acao.alvo`. A chave e o formatador leem a rota do endereço. `app/chamados/services/tarefa_do_dia.py:889–894,925–950,1095,1118–1125,1162,1182`, `app/folha/portas_retencao.py:43,304–306`. |
| `args` | Os produtores preenchem os argumentos e `_publicar_endereco` grava uma lista. A publicação lê o primeiro argumento para a referência `tela/id`, a autorização o usa para `chamado`, e a chave e o formatador leem a lista. `app/chamados/services/tarefa_do_dia.py:911,930–944,1071–1095,1130–1134,1162,1180`, `app/folha/portas_retencao.py:300–307`. |
| `consulta` | O C19 monta os parâmetros e o publicador converte os valores de data em texto. A disponibilidade e a autorização da Central leem a consulta. A publicação a copia para `acao.alvo`, a chave ordena seus pares e o formatador usa a ordem do dicionário para `urlencode`. `app/chamados/services/tarefa_do_dia.py:891–894,910,930–947,1039–1042,1130–1133,1163–1164,1181`, `app/folha/portas_retencao.py:302–306`. |
| `data` | O C19 grava a data civil do endereço e `publicacao_da_retencao` grava também a data do registro. O leitor usa a data do registro para reconstruir o legado. A chave e o botão leem a data do endereço, enquanto a gaveta e a sonda projetam os estados por data do acervo. `app/chamados/services/tarefa_do_dia.py:911–912,1103–1125,1167–1182`, `app/folha/portas_retencao.py:309–311`, `app/folha/retrato_folha.py:1038–1048`, `app/folha/management/commands/sondar_botoes_do_retrato.py:69–76`. |
| `href` | O escritor da foto grava `linhas` com os endereços estruturados. O acervo antigo ainda pode trazer `href` pronto. `link_do_endereco` entrega o `href` à gaveta e aos leitores da foto, `link_da_publicacao` o entrega também a `o_que_segura`, e o template o lê. `texto_das_portas_gravadas` usa somente os rótulos. `app/folha/retrato_folha.py:1052–1066,1263`, `app/folha/management/commands/lavrar_retrato_folha.py:77–79`, `app/chamados/services/tarefa_do_dia.py:1154–1172`, `app/folha/portas_retencao.py:317–340,365–372`, `app/folha/fora_da_folha.py:315–323`, `app/templates/folha/_retrato_o_que_fazer.html:71–78`. |

**A chave muda para o acervo antigo.** A base deduplicava por data e `href`. Agora, dois registros com a mesma rota, args e consulta, mas com prefixos de `href` diferentes, ficam com um botão: vence o primeiro registro autorizado. Um `enderecos` com `href`, mas sem `rota`, ainda passa pelo leitor e pelo formatador isolado, porém cai em `KeyError: 'rota'` ao deduplicar. O formato sem rota demonstrado no anexo é `tela/id`, que tem reconstrução. A existência de um `enderecos` com apenas `href` no banco fica [nao verificado]. `base:app/chamados/services/tarefa_do_dia.py:1164–1168`, `app/chamados/services/tarefa_do_dia.py:1101–1102,1118–1125,1154–1156,1175–1182`, `app/folha/portas_retencao.py:321–329`.

**Sob `config.urls`, os oito destinos vivos têm os mesmos `href`s de contexto.** A base e a candidata usam os mesmos nomes de rota, argumentos e `urlencode` para essas ofertas. O template acrescenta o contexto de volta aos links da Central. Na leitura de uma foto nova, há um caminho para bytes diferentes: se a ordem das chaves de `consulta` voltar diferente do `JSONField` em PostgreSQL, `urlencode` segue a ordem relida. Por exemplo, `data_fim` pode sair antes de `data_ini`, enquanto o `href` gravado na base fixava a ordem. O recorte não compara esse caminho, e a ocorrência no acervo fica [nao verificado]. `base:app/chamados/services/tarefa_do_dia.py:908–916`, `app/chamados/services/tarefa_do_dia.py:933–936,1162–1164`, `app/folha/models.py:350`, `app/config/settings/saas.py:85`, `app/folha/tests/test_retrato_destinos_no_core.py:125–135,231–241`, `app/templates/folha/_retrato_o_que_fazer.html:72–78`.

## Core, cadeia e exportação

- **Lavra no core.** O caminho conferido é `montar_linhas → fora_da_folha → publicacoes_dos_dias → destinos_das_datas → _publicar_endereco → update_or_create`. O `reverse` de destino saiu desse caminho. O `reverse` de `href_do_modal_fio` é chamado pela tag da Central. O de `ausencia.py:76` atende à origem e à recusa de alteração de férias. Nenhuma aresta para esses dois foi identificada na lavra conferida. `app/config/urls_core.py:4–7`, `app/folha/management/commands/lavrar_retrato_folha.py:65–79`, `app/folha/retrato_folha.py:1220`, `app/folha/fora_da_folha.py:238–240,284–287`, `app/folha/portas_retencao.py:272–283`, `app/chamados/services/tarefa_do_dia.py:901–914,1005–1009`, `app/chamados/templatetags/chamados_tags.py:18–21`, `app/ponto/services/ausencia.py:73–108`.
- **Oito elos posteriores.** `vigiar_pausa_export` sucede à lavra. Dele saem `vigiar_retido_calado` e a sequência `vigiar_fio_morto → vigiar_carimbo_sem_registro → vigiar_ausencia_x_veredito → vigia_pareador_celula → lavrar_cxr_do_motor → selo_leitores_no_mesmo_numero`. O retido calado lê a foto sem montar botões, e o selo chama `medir` e `concluir`. Nos caminhos conferidos não apareceu chamada ao formatador de destino. A execução transitiva dos oito elos e a rodada nova exigida com `exit 0` ou `2` ficam [nao verificado]. `app/config/crons.py:1711,1718,1774,1812,1819,1825,1836,1846`, `app/folha/vigia_retido_calado.py:41–53`, `app/relatorios/management/commands/selo_leitores_no_mesmo_numero.py:70–85`, `x_brief.md:31–32`.
- **Retenção, valor, TXT, export e competência exportada.** Pelo diff, a classificação já foi feita quando a publicação dos endereços começa. O TXT continua usando os itens de `classificar_export`, os valores do fechamento e a competência `ano/mês` para montar as linhas. A view serializa essas linhas e registra a exportação com o mesmo mês e ano. A competência da foto também continua vindo dos argumentos da lavra ou das janelas da empresa. Efeito medido em produção [nao verificado]. `app/folha/fora_da_folha.py:150–169,208–210,238–240`, `app/folha/export.py:817–848`, `app/folha/views.py:237,249–269`, `app/folha/management/commands/lavrar_retrato_folha.py:54–65`.

## Mutantes, FILA e reversão

- **Mutantes e isolamento.** Nenhum dos quatro aplicados sobreviveu. Por leitura, retirar o tratamento de férias da chave deve sobreviver **ao recorte de 26**: o teste que distingue duas datas civis do mesmo turno está fora dele. A execução desse mutante e o Ruff ficam [nao verificado]. Os testes novos de lavra e sonda usam o resolver real, congelam o relógio no método e limpam/restauram o URLconf da thread. O teste dos oito links dubla `tenant_ask`, a carga e a disponibilidade, mantendo o resolver real. O teste em memória migrado usa dublê de `reverse`. `x_red_c2.txt:1–6`, `app/folha/tests/test_retrato_portas_ferias_com_batida.py:86–96`, `app/chamados/tests/e3_fixtures.py:13`, `app/folha/tests/test_retrato_destinos_no_core.py:21–28,62,93,223–239`, `app/folha/tests/test_os6_botao_do_dia_c2.py:109,336–343`.
- **FILA da base.** Permanecem o `reverse` de férias em `ausencia.py`, o caminho literal `/chamados/painel/` na outra view da folha e o formato do modal da Central. Na gaveta, a releitura da tarefa vigente para os dias gravados também já existia. O diff reaproveita essa projeção e retorna antes da apresentação na sonda. A captura de `NoReverseMatch` de `next_para` está no BLOQUEIO 2 porque a exclusividade é explícita no contrato. `app/ponto/services/ausencia.py:73–82`, `app/folha/views.py:590`, `app/chamados/services/tarefa_do_dia.py:901–905`, `app/folha/portas_retencao.py:247–263`, `app/folha/retrato_folha.py:1037–1050`, `app/core/templatetags/nav_extras.py:94–97`.
- **Revert após gravar uma foto nova.** A foto continua com endereços sem `href`. A base os repassa como vieram, e a leitura que alcançar um desses endereços falha com `KeyError: 'href'` na chave ou na montagem direta do botão. A gaveta diária com contexto vivo pode continuar funcionando porque reconstrói o destino vigente. A próxima lavra revertida no core volta a alcançar o `reverse` de `chamados` antes de gravar, se houver a oferta da Central. Revert executado e efeito em produção [nao verificado]. `app/chamados/services/tarefa_do_dia.py:908–914,1101–1102`, `base:app/chamados/services/tarefa_do_dia.py:913,1157,1164–1168`, `app/folha/portas_retencao.py:247–263`, `app/folha/retrato_folha.py:1037–1059`, `app/folha/management/commands/lavrar_retrato_folha.py:65–79`.

## 12/12 14:13 · sessao 75a8e2e57e96 · LIMPEZA-3-DISCO-1212-1318 · leitura · origem=Code

RESUMO: achado | proximo: conferir o redesenho e despachar a c2 | onde: CLAUDE.md:207

## 1. REDESENHAR

**DECIDIDO PELA LEI MENOS-E-MAIS e ENTRADA-DE-OBRA: REDESENHAR | contestável.** O pedido cabe na retenção por produtor. A base já tem as regras de `codex_ws`, logs de suíte, trava e trilha de disco. A falha medida está no caminho novo da c1: uma leitura de `logs/` derruba a prova de 674 cópias de uma vez. A c2 deve ler as fontes de cada candidata e registrar até onde cada fonte consegue provar. O impacto medido é de **674 cópias e 57,03 GiB sob esse bloqueio**. Impacto em colabs e dias [nao verificado]. `CLAUDE.md:167–171,196–211,225–230`, `app/docs/BACKLOG.md:2300`, `bin/retencao_disco.py:520–587,613–625`, `x_causa.md:2–3`, `x_seco.txt:8–10`.

**Alvo proposto: cerca de 550 linhas adicionadas**, 350 de implementação e 200 de selo. Da c1, ficam `_registros`, `_lease`, a checagem Git de `_estado_git_wt`, o núcleo de `_rescaldo` e `_pos_baixa`, `_item` e `_bloco`, o inventário de `_cache` e `_volumes` e o comando com prazo. O rescaldo permanente guarda HEAD, patches binários do índice e do disco, novos, ignorados e estado local necessário à volta. O rastreado comprovadamente reproduzível vem do Git na restauração em `/tmp`. O custo do rescaldo entra na conta do ganho. `x_aval_corrigido.md:5,11,13`, `x_c1.patch` (`bin/retencao_disco.py:91,423,1217,1645` na c1), `CLAUDE.md:167–171`.

Saem `_autoridades` como pacote global, `_recusas` como varredura de `logs/`, o `completo` global de `_processos`/`_uso`, as releituras da frota a cada baixa, o tar permanente da árvore integral, a quarentena de `_tira_sessao` como tentativa de suprir a falta de prova e a dupla `publicar_relato`/`--confirmar-plano`. Ficam as guardas vigentes de `codex_ws` e dos logs de suíte, a guarda nominal de `wt-vigia-tmux-132928`, `main`, `PROIBIDO`, os JSONL do Codex e os volumes em inventário. `x_causa.md:2–3`, `x_c1.patch` (`bin/relato.sh:28` e `bin/retencao_disco.py:423,1344,1645` na c1), `bin/retencao_disco.py:79–89,196–237,293–325,343–355,535–546`, `app/docs/CORTES.md:648`, `x_aval_corrigido.md:9–11`.

## 2. Prova mínima por candidata

| Falha da c1 | Prova exigida na c2 |
|---|---|
| **Processo de outro UID ou de contêiner** | Sob o `flock` do inode da candidata, provar ausência de uso por caminho e identidade `dev:ino` nas visões do host e dos namespaces que podem alcançá-la, incluindo `cwd`, FDs e `argv`. Para uma visão ilegível, provar que ela não consegue alcançar a candidata ou obter leitura confiável daquela visão. A guarda precisa impedir novos acessos até a baixa. O `flock` existente prova isso para chamadores Codex que passam pela admissão. **Montagem declarada basta para vetar** quando expõe a cópia ou uma parte dela. Para liberar, é preciso cobrir as montagens efetivas, inclusive aliases e os demais meios de acesso do contêiner. A exclusão dos UIDs alheios e uma trava comum aos demais leitores estão [nao verificado]. `bin/codex_admissao.py:219–221,265–268,294–306`, `bin/retencao_disco.py:111–137,293–299`, `bin/rc_sem_colher.py:465–482`, `x_causa.md:3–15`. |
| **Pasta ilegível na busca de recusas** | Ler a `.recusa` da candidata e as fontes do escritor vinculadas a ela. Cruzar vaga atual e histórico por identidade e caminho da worktree com a trilha `ini/fim` e o sidecar quando identificado. `INVENTARIO`, `LEASE_PERDIDA` ou fecho inconclusivo no alcance da candidata conservam a cópia. O wrapper aceita resposta em qualquer diretório canônico sob `logs/`. Para excluir `logs/sombra/TURNO-ABERTO-CLASSE` da prova de uma candidata, demonstrar que nenhum escritor relevante podia ter posto ali a sua recusa. Nome e modo `0700` atuais são insuficientes para provar o histórico. Cobertura de escritores legados [nao verificado]. `bin/codex_pergunta.sh:232–250,407–440,517–544,796–822,1115–1139`, `x_causa.md:2,16–18`. |
| **Estado da pista** | Ler `estado` de `pista3` e `pista` uma vez por lote. Job em fila ou rodando com SHA8 veta a união das origens compatíveis. A cópia limpa envia o HEAD. A suja registra caminho e pai no commit da FOTO, que ainda pode identificá-la depois de seu HEAD mudar. Host indisponível ou linha ambígua conserva as candidatas que aquele estado pode atingir. Antes da baixa, reconferir com exclusão de lançamento concorrente para a candidata. O `lanca.lock` de ACORDA tem alcance restrito. Estado real dos dois hosts e cobertura dos lançamentos comuns [nao verificado]. `bin/suite.sh:417–429,505–522,551–553,607–637,665–678`. |
| **Teto para 674 cópias** | Fazer censo leve uma vez, aplicar vetos baratos primeiro e provar rescaldo em lotes com ordem estável e retomada. Registrar `adiada pelo teto` por item pendente. **120/674 = 0,178 s por cópia** no teto do produtor e **300/674 = 0,445 s** se toda a passada fosse dela, antes das outras despesas. O prazo inclui subprocessos. Reservar saldo para os demais produtores e para o `df` final. Uma candidata que não cabe cede a vez às que cabem. `bin/retencao_disco.py:73–76,548–587`, `x_seco.txt:3–4,10–12`, `x_brief.md:11`. |

**Veto local fica local.** Uma lacuna compartilhada conserva somente as candidatas que a fonte pode alcançar. Se o alcance da lacuna inclui toda a frota, o resultado seguro pode ser zero. A ORDEM VIVA vem do marcador e das raias carimbadas do BACKLOG. Para a via de **mais de 72 h**, exigir histórico coberto de agente, job e commit durante a janela. `jobs_vivos` e a declaração de raia mostram o estado atual. Um HEAD antigo, sozinho, é insuficiente. Com histórico incompleto, a candidata ainda pode entrar por pouso ou fechamento comprovado, sujeita a todos os vetos atuais. `app/docs/BACKLOG.md:8–9`, `bin/hook_stop_fila1.py:157–160,247–285`, `bin/rc_sem_colher.py:431–445,465–482,845–871`, `bin/raia_agente.sh:30–31,41–61,68–77`, `x_aval_corrigido.md:5`.

## 3. Publicação pelo caminho existente

**`relato.sh` pode ficar fora do diff.** Um comando explícito da retenção prepara o seco fora do timer, guarda o plano privado e registra no RELATO fonte um bloco com ID opaco, tamanho, decisão, motivo e prova por item. Pode usar a trava e o escritor atômico já usados pelo alarme de disco. O publicador existente confere, raspa, commita e faz push a cada cinco minutos. Como o apply automático vem antes do push, ele só pode consumir um plano publicado em ciclo anterior. A CLI pode agir após a confirmação do push. `bin/disco_estado.py:413–459`, `app/core/esteira_vigia.py:841–867,919–938`, `bin/hasner-relato.timer:5–6`, `bin/relato.sh:41–50,69–76,226–231,243–262`.

Na entrada comum, sob `disco.lock`, conferir o bloco e o digest no blob `RELATO.md` do commit anunciado pelo remoto canônico de `hasner-relato/main`. Um ref local de acompanhamento é insuficiente. Plano ausente, divergente ou com publicação inconclusiva dá zero ações e zero carimbo de execução. A porta inclui os ramos destrutivos preexistentes. O cache só pode ser podado se o alcance efetivo estiver inteiro no plano e respeitar `168h`. Publicar o primeiro efeito real com hora e `df` antes/depois pelo mesmo RELATO. `app/docs/KIT-EMERGENCIA.md:9`, `bin/retencao_disco.py:535–587,613–642`, `x_aval_corrigido.md:11,13`.

## 4. Contrato do construtor da c2

**Diff:** `bin/retencao_disco.py` e `bin/tests/test_retencao_copias.sh`. O selo novo segue a restrição da lista fechada. Em `r.md`, indicar ao opus o ajuste do selo vigente para levar um plano publicado ao teste de falha intermediária e manter a prova da trava e dos tetos. Toda falha esperada aparece com motivo e alcance. Erro inesperado sobe. Apply de teste só em fixture temporária. `CLAUDE.md:22–23,267–275`, `.claude/skills/codex-e-agentes/SKILL.md:22–28`, `bin/tests/test_disco_estado.sh:408–467,603–616`, `x_brief.md:12,19`.

| Ordem RED | Caso que precisa morder |
|---|---|
| **1. Elegibilidade e isolamento** | Duas cópias. Uma fica por recusa ilegível, processo alheio, montagem, job de pista ou falta de prazo. A vizinha com prova segue. Cobrir SHA8 ambíguo, cópia limpa na pista, início concorrente, ORDEM VIVA e o limite de 72 h com histórico incompleto. `x_brief.md:5,11`, `bin/suite.sh:607–637`. |
| **2. Rescaldo e branch** | Restaurar índice, disco, novos e ignorados em `/tmp`. Falha de volta, mudança desde o seco ou erro de gravação impede a baixa. A branch só sai depois da cópia, com a ponta guardada e ausência de outro checkout assegurada até a operação. Archive recém-desprotegido só entra no plano seguinte pela regra de 48 h. `x_aval_corrigido.md:5,7`, `x_brief.md:6–7`, `bin/retencao_disco.py:207–237`. |
| **4. Sessões** | Só sessão individual com arquivo mais novo acima de 168 h e leitores cobertos. Processo por `cwd`, FD ou `argv`, montagem, symlink, scratchpad protegido ou lacuna de prova conserva a sessão. JSONL do Codex fica. `x_brief.md:8`, `bin/gerar_codex_estado.py:77–104`, `bin/codex_limite_estado.py:99–124`, `bin/selo_espera_por_processo.sh:50–65`. |
| **6. Porta publicada** | Origin bare de teste. Antes do push, com push falho, ref local enganoso ou bloco divergente, zero ações na CLI e na chamada automática. Após push real, só entra o item idêntico e reconferido. Cache com alcance divergente e volume ficam. Conferir trilha, `df` antes/depois e prazo com subprocesso lento. `x_brief.md:9–11`, `bin/relato.sh:48–50,254–262`, `bin/retencao_disco.py:569–587,613–642`. |

Entregar um mutante por caso como diff aplicável com `git apply`, com a asserção que falha na base e no mutante e passa na c2. `CLAUDE.md:22–23`, `x_brief.md:19`.

**Aceite no seco real:** no universo medido, `747 = 23 sem registro aplicável + 50 sob guarda nominal/de caminho + 674 a explicar`. Para essas 674, fechar a conta por ID, com um motivo de contagem por item: elegíveis + vetadas + prova insuficiente + adiadas pelo teto. Somar os bytes dos elegíveis e informar o custo do rescaldo. **57,03 GiB é o total bruto do grupo**, e o número recuperável está [nao verificado]. Se der zero, a conta precisa mostrar qual prova faltou e seu alcance. A referência medida para o cache é **25 itens, 3,06 GiB elegíveis no seco**. As **16 sessões / 13,81 GiB** com cobertura desconhecida e a **1 sessão em uso** exigem a mesma explicação por item. Os anexos medem elegibilidade, e o ganho real por apply está [nao verificado]. `x_seco.txt:1–12`, `x_causa.md:2–3`, `x_aval_corrigido.md:13`.

## 12/12 14:12 · sessao 3d6e68d8d93c · - · - · origem=Ronald (tmux)

O `flock` do inode da worktree exclui o construtor admitido pelo titular e seus descendentes enquanto a retenção mantiver a trava. Agentes de sessão têm declaração própria, cuja abertura pode ser posterior ao início do agente. A leitura existente de `/proc` cobre só processos legíveis. Para autorizar uma baixa, a c2 precisa provar ausência de uso por caminho e inode nos contextos que podem atingir a candidata, ou provar que esses contextos estão isolados dela. Também precisa impedir nova admissão entre a reconferência e a baixa. UID alheio ou erro de leitura só pode vetar o conjunto cujo acesso permaneça possível. [bin/codex_admissao.py](/home/ronald/codex_ws/f6b306adc647f089622df62eaee818a5cba07670/bin/codex_admissao.py:265), [bin/raia_agente.sh](/home/ronald/codex_ws/f6b306adc647f089622df62eaee818a5cba07670/bin/raia_agente.sh:41), [bin/retencao_disco.py](/home/ronald/codex_ws/f6b306adc647f089622df62eaee818a5cba07670/bin/retencao_disco.py:111)

Uma montagem efetiva que sobreponha a candidata basta para vetar. A ausência de bind declarado no daemon da c1 deixa abertos aliases de montagem, volumes com origem no host, namespaces e alcance privilegiado. O recorte real desses caminhos e dos UIDs alheios ficou [nao verificado]. O RELATO roda em unit de usuário. [bin/hasner-relato.service](/home/ronald/codex_ws/f6b306adc647f089622df62eaee818a5cba07670/bin/hasner-relato.service:7)

O wrapper aceita sidecar em qualquer subdiretório canônico de `logs/`. As vagas e seu histórico trazem `wt`, `git_dir`, ID e motivo. Use essas fontes quando a cobertura histórica da candidata estiver comprovada. Uma `LEASE_PERDIDA` pode deixar a vaga aberta e intocada. Legado sem cobertura fica, sem propagar o veto a candidatas cobertas. [bin/codex_pergunta.sh](/home/ronald/codex_ws/f6b306adc647f089622df62eaee818a5cba07670/bin/codex_pergunta.sh:223), [bin/codex_pergunta.sh](/home/ronald/codex_ws/f6b306adc647f089622df62eaee818a5cba07670/bin/codex_pergunta.sh:403), [bin/codex_pergunta.sh](/home/ronald/codex_ws/f6b306adc647f089622df62eaee818a5cba07670/bin/codex_pergunta.sh:517)

A pista usa o próprio HEAD para cópia limpa e `FOTO` para alteração em `app/`. Considere todos os candidatos compatíveis quando o prefixo identificar mais de um. O envio ao executor usa SHA e seletores. Para o critério de 72 h, qualquer vínculo de job que permaneça possível conserva as candidatas alcançadas. [bin/suite.sh](/home/ronald/codex_ws/f6b306adc647f089622df62eaee818a5cba07670/bin/suite.sh:607), [bin/suite.sh](/home/ronald/codex_ws/f6b306adc647f089622df62eaee818a5cba07670/bin/suite.sh:659)

O teto de 120 s do produtor dá cerca de 0,178 s por candidata para 674 cópias. Use prova compartilhada com cobertura explícita, lote com cursor e saldo monotônico, e registre cada adiamento. A cardinalidade elegível após as novas provas ficou [nao verificado]. [bin/retencao_disco.py](/home/ronald/codex_ws/f6b306adc647f089622df62eaee818a5cba07670/bin/retencao_disco.py:73)

## 12/12 14:12 · sessao 2d07ce366e4d · - · - · origem=Ronald (tmux)

O veto por recusa pode ser localizado pelo produtor. O wrapper atual só escreve `.recusa` no ramo construtor e limita a worktree a `wt-codex-<obra>-<6 dígitos>`, mas aceita a resposta em qualquer diretório canônico sob `logs/`. Cruze `vaga.*.json` e `historico/<id>.json` com os eventos `ini/fim` por identidade de chamada. Fim `INVENTARIO` ou `LEASE_PERDIDA` veta a candidata. Uma lacuna conserva o conjunto de candidatas que o escritor pode atingir. A cobertura de escritores legados, de `CODEX_LOGD` alternativo e das recusas sem fecho íntegro permanece [nao verificado]. (`bin/codex_pergunta.sh:167,232–249,407–440,517–544,644–646,796–822,1112–1147`)

Na pista, consulte os dois hosts e retenha jobs em fila e rodando. A cópia limpa pede o próprio HEAD, de modo que SHA8 ambíguo veta a união dos matches. A cópia suja pede uma foto cujo commit registra o caminho e o pai, inclusive quando o HEAD atual já mudou. Fonte fora ou ilegível conserva seu alcance possível. `espera` em job concluído fornece horários para a via de 72 h, mediante cobertura histórica. O `lanca.lock` atual é exclusivo de ACORDA e a lease da worktree cobre o construtor Codex. Nenhum dos dois prova exclusão dos demais leitores ou dos lançamentos comuns. (`bin/suite.sh:374–375,417–429,505–522,551–553,607–637,665–678`, `bin/codex_admissao.py:219–220,265–268,295`)

A via de ociosidade exige 72 h de cobertura positiva para atividade de agente, job e commit. O escritor de raia já registra abertura e fechamento no histórico. `jobs_vivos` mede o instante e o leitor das declarações mede o estado atual. Onde o histórico é insuficiente, só a via de pouso ou fechamento pode seguir, ainda sujeita aos vetos de uso corrente. (`bin/raia_agente.sh:30–31,41–61,68–77`, `bin/rc_sem_colher.py:430–442,465–482,799–825`, `bin/raias_estado.py:51–70,89–108`)

## 12/12 14:12 · sessao 4906ef188067 · - · - · origem=Ronald (tmux)

A c2 pode publicar sem mudar `bin/relato.sh`. Um comando explícito prepara o seco fora do timer e registra o bloco no RELATO fonte pela trava e pelo escritor atômico já usados para o alarme de disco. O publicador confere, raspa, commita e faz push do RELATO. O construtor fica em `bin/`, e o plano entra como dado operacional. `bin/disco_estado.py:413–459`, `app/core/esteira_vigia.py:819–867,899–938`, `bin/relato.sh:69–76,226–231,243–262`.

A porta comum de `--aplicar` valida sob `disco.lock` o plano privado e o bloco correspondente no blob que o remoto anunciou para `hasner-relato/main`. `HEAD`, arquivo de checkout e ref local de acompanhamento são insuficientes. Como o apply automático antecede o push, ele só pode usar plano publicado em ciclo anterior. O CLI pode agir após a publicação confirmada. Plano ausente, divergente ou ainda local gera zero ação e evita carimbar como executada a primeira passada. A porta inclui os ramos preexistentes de remoção, compressão e poda. `app/docs/KIT-EMERGENCIA.md:9`, `bin/hasner-relato.timer:5–6`, `bin/relato.sh:31,41–50,254–262`, `bin/retencao_disco.py:535–544,569–584,613–642`.

RED 6 com repos público e origin bare temporários. Antes do push, com push falho ou bloco divergente, zero nos dois argumentos de entrada. Após push real, só o item idêntico entra, com trilha e `df` antes/depois. Inclua alcance divergente do cache e ref local desatualizada. Para o opus, preservar o selo da trava compartilhada e dar um plano publicado válido ao teste de falha intermediária, para que ele chegue ao `finally`. `bin/tests/test_disco_estado.sh:435–467,603–616`, `bin/retencao_disco.py:569–587,613–642`.

## 12/12 14:03 · sessao ca9fd50db6c6 · LIMPEZA-3-DISCO-1212-1318 · construtor · origem=Code

RESUMO: achado 1 | proximo: Code certificar o selo e Opus verificar a integracao | onde: bin/tests/test_retencao_copias.sh:379

Implementei o plano seco por item e a porta comum do apply. O RELATO publica o bloco raspado e, após o push, confirma que o commit de `origin` contém o bloco exato. A CLI e a chamada automática exigem essa prova e reconferem o item antes da ação. O primeiro efeito entra no RELATO seguinte com a hora e o `df` antes e depois. `bin/relato.sh:35,242` `bin/retencao_disco.py:1517,1710,1756`

- **Worktrees e archives.** A retenção verifica os vetos, toma a lease da cópia e confere a restauração do HEAD, do índice e do disco, incluindo arquivos novos e ignorados. A baixa Git precede a conferência da branch. O archive que perde seu último vínculo entra no seco seguinte pela regra de 48 h. `bin/retencao_disco.py:872,940,1016,1031,1363`
- **Sessões e Docker.** A sessão individual só entra após 168 h e com prova de ausência de uso. Os `.jsonl` ficam preservados. Os volumes entram só no inventário. Escolhi podar o cache com filtro de ID e de idade no servidor, depois de comparar o recorte atual com o plano publicado. `bin/retencao_disco.py:405,605,1249,1271,1293`
- **Verificação local.** Os quatro casos passaram em temporário. Cada mutante foi aplicado separadamente em uma cópia temporária e fez seu caso sair com `rc 1` no motivo indicado abaixo. Conclusão de baixa e restauração com Git real, integração com pista e Docker, efeito em produção e coordenação com novos checkouts entre a conferência e a baixa da branch: `[nao verificado]`. `bin/tests/test_retencao_copias.sh:49,123,210,265` `bin/retencao_disco.py:1016`

**Texto para o `r.md` do Opus**

Atualizar a seção D do selo antigo para testar sessão individual acima de 168 h, mantendo o caso de `.jsonl` preservado. Na seção F, medir os tetos nos produtores atuais e incluir subprocesso interrompido. Na seção R, montar um recibo publicado válido antes de simular uma falha durante a ação e conferir a trilha parcial com `df`. Reancorar os mutantes que ainda procuram `medir_tmp_code`, a antiga chamada de gzip e o antigo `finally`. `bin/tests/test_disco_estado.sh:389,408,594,696,724,726,731` `bin/tests/test_retencao_copias.sh:210,265`

**Mutantes RED-CERTO**

**1.** Ignora o vínculo com a ORDEM VIVA. O caso falhou porque esperava `FICA` para a obra vinculada. `bin/tests/test_retencao_copias.sh:49` `bin/retencao_disco.py:887`

```diff
--- a/bin/retencao_disco.py
+++ b/bin/retencao_disco.py
@@ -884,7 +884,7 @@
     obra = next(iter(vinculos))
     if obra in a['ambiguas']:
         raise Fica('obra com registro ambiguo')
-    if obra in a['ordem']:
+    if False and obra in a['ordem']:
         raise Fica('componente da ORDEM VIVA')
     if {nome, p, obra} & a['recusas'] or os.path.lexists(os.path.join(p, '.recusa')):
         raise Fica('recusa ou LEASE_PERDIDA')
```

**2.** Aceita a restauração divergente. O caso falhou ao deixar passar o arquivo ignorado com conteúdo diferente na volta. `bin/tests/test_retencao_copias.sh:123` `bin/retencao_disco.py:986`

```diff
--- a/bin/retencao_disco.py
+++ b/bin/retencao_disco.py
@@ -983,7 +983,7 @@
                     raise Fica('tipo no rescaldo divergiu')
             tar.extractall(volta, filter='fully_trusted')
         recuperados, _ = _manifesto(volta, wt=True, restante=restante)
-        if _recuperado(recuperados) != _recuperado(m):
+        if False and _recuperado(recuperados) != _recuperado(m):
             raise Fica('restauracao do disco divergiu')
         objetos = _git(p, 'rev-parse', '--path-format=absolute', '--git-path', 'objects').strip()
         if not _absoluto(objetos) or not os.path.isdir(objetos):
```

**4.** Ignora uso por caminho ou inode. O caso falhou porque a sessão com processo vivo passou pela guarda. `bin/tests/test_retencao_copias.sh:210` `bin/retencao_disco.py:534`

```diff
--- a/bin/retencao_disco.py
+++ b/bin/retencao_disco.py
@@ -531,7 +531,7 @@
     nomes, inodes, montagens, completo = processos
     if any(_abaixo(m, p) for m in montagens):
         raise Fica('montagem na arvore')
-    if any(_abaixo(n, p) for n in nomes) or any(tuple(i[:2]) in inodes for i in identidades):
+    if False and (any(_abaixo(n, p) for n in nomes) or any(tuple(i[:2]) in inodes for i in identidades)):
         raise Fica('processo vivo por cwd fd ou argv')
     if not completo:
         raise Fica('cobertura de processos desconhecida')
```

**6.** Aceita um bloco divergente no commit publicado. O caso falhou na confirmação do recibo. `bin/tests/test_retencao_copias.sh:265` `bin/retencao_disco.py:1718`

```diff
--- a/bin/retencao_disco.py
+++ b/bin/retencao_disco.py
@@ -1715,7 +1715,7 @@
     if _git(dest, 'rev-parse', '--verify', remoto).strip() != commit: [nao verificado]
         raise Fica('commit sem confirmacao no ref de origin') [nao verificado]
     relato = _git(dest, 'show', commit + ':RELATO.md') [nao verificado]
-    if relato.count(PLANO_INICIO) != 1 or relato.count(PLANO_FIM) != 1 or _bloco(plano) not in relato:
+    if False and (relato.count(PLANO_INICIO) != 1 or relato.count(PLANO_FIM) != 1 or _bloco(plano) not in relato):
         raise Fica('bloco do plano diverge do RELATO publicado') [nao verificado]
 
 
```

## 12/12 14:01 · sessao 415217af737a · CRON-NAO-CABE-SOMBRA-87-MIN · leitura · origem=Code

RESUMO: vermelho | bloqueia 1 | proximo: corrigir a chave da dependência no placar e provar o RED antes do pouso | onde: app/core/management/commands/pipeline_placar.py:126

### 1. Já faz?

**O defeito do ponto 3 existe na cópia.** `pipeline_placar.py::placar()` procura a dependência pela empresa do cron consumidor e depois por `-`. Para `detectar_intervalo_ausente/-`, as duas buscas viram `processar_cartorio/-`. O leitor que já conhece a empresa é `pipeline_placar.py::medidos()`, que indexa o JSONL por `(nome, emp)`. `esperados()` também já produz as chaves do cartório em `2`, `3` e `4`. A cópia não contém metadados Git, então a vinculação independente à `main` desse hash fica [nao verificado]. `app/core/management/commands/pipeline_placar.py:39–51,61–81,126–130`, `app/config/crons.py:17,491,616`, `bin/cron_run.sh:5–13`.

**A saída 1 da sonda tem outra causa.** Com os 5.188 s da cópia, `esperados()` pede o horário derivado de `sombra.sh`. O cálculo exige início às 03:56, antes do piso de 04:05, e levanta `CronNaoCabe` antes de `medidos()` e antes de qualquer impressão do A5. A trilha de fazer a sombra caber trata esse bloqueio. A marca CRON-15 cobre somente o caminho de `install` com a linha do host, dentro do prazo. Para a chave do cartório, o anexo da c22 ainda reproduz o defeito. Pouso e instalação [nao verificado]. `app/config/crons_duracao.json:78`, `app/config/crons.py:182–183,219,266–277,350–352`, `app/core/management/commands/pipeline_placar.py:112,147–161`, `app/core/management/commands/crons.py:49–60,91–118`, `app/docs/PROMPTS.md:3531`, `x_confere.md` fornecido, item 3.

### 2. Quanto afeta?

- **Na sonda, 22 disparos diários de 21/11 a 12/12 saíram com 1 e `CronNaoCabe`.** Nesse caminho, ficam sem publicação em `logs/placar.log` a tabela A5, os alarmes de execução e a conferência de `fio_mudo_alvos` e `nunca_bateu_sem_adesao`. O envelope registra o rc no JSONL e pode abrir pauta de TI. Pauta efetivamente aberta, colaboradores afetados e valores [nao verificado]. `app/config/crons.py:747`, `app/core/management/commands/pipeline_placar.py:85–107,112,134–163`, `bin/cron_run.sh:11–35`.
- **O placar é auditoria operacional.** Na cópia, nenhum cron o declara como dependência ou gatilho e a busca não encontrou folha, exportação ou tela de cliente lendo o A5. A corrente do cartório já espera os carimbos das três empresas por `corrente()` e `encadeado.sh`. O Retrato Folha e o selo da porta do export são elos dessa corrente. A tela lê `RetratoFolha` e a porta do TXT lê seu próprio carimbo por empresa e competência. Frescor real desses dados no período [nao verificado]. `app/config/crons.py:747,1564–1565,1687–1689,1846–1848,1853–1864,1910–1917`, `bin/encadeado.sh:84–104`, `app/folha/views_retrato.py:194–205`, `app/folha/porta_export.py:1390–1408`.

### 3. Cabe na origem?

**Basta corrigir a consulta em `placar()`.** Reusar as chaves de `esperados()` e os registros de `medidos()`. Um consumidor global de uma dependência por empresa exige todas as chaves declaradas. Um consumidor por empresa exige sua própria chave quando a dependência é por empresa. Dependência global continua em `-`. Uma corrida ausente ou com erro quebra a dependência. `rc=2` continua contando como corrida com alarme. A mudança cabe no vigia, com a grade e os horários dos crons de dinheiro fora do patch. `app/core/management/commands/pipeline_placar.py:39–51,73–81,126–132`, `bin/cron_run.sh:19–25`.

**RED.** Com a sombra cabendo só na fixture, alimente o comando com o dia encerrado, as corridas dos elos e o carimbo válido do fio. Exija `detectar_intervalo_ausente/- = OK` e saída 0 com as três empresas. Retire a empresa 4 ou dê `rc=1` a ela e exija `DEPENDENCIA_QUEBRADA` no consumidor global e em `reavaliar_ausencias_feriado/4`, com `/2` e `/3` em `OK`. Com `rc=2` na empresa 4, a dependência deve passar. Executei essa prova em memória, com a base do Django dublada. No caso completo, a cópia deu **7 falsos alarmes e saída 2**. A troca local em memória deu **zero e saída 0**. Os **13** do anexo também se reproduziram ao alimentar só os crons do relógio, deixando de fora as corridas dos elos. `app/config/crons.py:491,608,616,1853–1864`, `app/core/management/commands/pipeline_placar.py:73–81,110–163`, `app/chamados/tests/test_contract_crons.py:397–416`.

## 12/12 13:59 · sessao a671d00a319e · PETREA-CODEX-1212-0945 · verificador · origem=Code

RESUMO: bloqueia 1 | proximo: limitar a dispensa ao pouso da mudança do wrapper e do disjuntor | onde: CLAUDE.md:291 [nao verificado]

### 1. Os quatro bloqueios da p4

1. **Gatilho do recibo — curado.** A cobrança automática segue `digest_guardado`. Um diff só de `CLAUDE.md` dá `guardado=nenhum` e ainda exige `APROVA-DIFF` por conduta antes do merge. No diff da p5, o `.ref` em `bin/` aciona a cobrança. `.claude/skills/codex-e-agentes/SKILL.md:28–32`, `CLAUDE.md:293–294`, `bin/disjuntor.py:2460–2483,2542–2544,4813–4817`
2. **Escrita depois do pouso — curado.** A descrição da guarda antiga agora tem prazo. Depois do pouso da mudança, a autorização segue os caminhos e a vigência da cláusula. A reescrita vale já, e DIETA-CODEX e HOOK-STOP-9G terminam no rito antigo. `.claude/skills/codex-e-agentes/SKILL.md:24–25,36–44`, `CLAUDE.md:289–297`, `x_cortes.txt:1–2`
3. **Opus final fora da pétrea — curado.** Mão única, concorrência, schema ou multi-tenant exigem opus final. A homologação por evidência fica para os demais casos de mão dupla. Todo diff da pétrea continua com opus final completo, inclusive quando o juiz retorna falso. `CLAUDE.md:158–166,293–299`, `.claude/skills/cura-e-selos/SKILL.md:44–51`
4. **Despacho dos excluídos — curado quanto à autoria e à dependência do wrapper.** O opus volta a ter atribuição expressa sobre os dois excluídos, os selos que só os nomeiam e `.git*`. A espera pelo instrumento ficou restrita à parte entregue ao Codex. A redação da dispensa introduz o bloqueio abaixo. `CLAUDE.md:289–297`, `x_cortes.txt:1–2`

### 2. Contradição nova

**Um bloqueio.** “Sem esperar pouso nenhum” permite ler que uma obra dos excluídos pode prosseguir mesmo com um pré-requisito próprio pendente. `DEPENDENCIA-PUXA` vale para toda obra do BACKLOG. Limitar a frase a “sem esperar o pouso da mudança do wrapper e do disjuntor” resolve a contradição. `CLAUDE.md:291,295–297`, `.claude/skills/fila-e-dossie/SKILL.md:25–35`, `x_cortes.txt:1–2`

### 3. Regras vivas

**Nenhuma outra perda identificada no diff contra a base.** O despacho foi transferido para a cláusula e os ritos de verificação seguem no PRINCÍPIO e na skill. As 855 entradas do `.ref` coincidem com o texto composto da cópia. A repetição dos 12 nomes e o detalhe dos códigos de retorno ficam como menores. `CLAUDE.md:271–276,285–299`, `.claude/skills/cura-e-selos/SKILL.md:44–51`, `bin/tests/test_claude_md_regras_preservadas.sh:93–98,116–129`, `bin/tests/claude_md_linhas.ref:855`, `.claude/skills/codex-e-agentes/SKILL.md:25–28,36–44`, `bin/codex_pergunta.sh:293–303,736–743,1039–1046,1123–1146`

Emissão do recibo, pouso e efeito em produção: [nao verificado]. [nao verificado]

## 12/12 13:59 · sessao e274f21e7e15 · CODEX-ESTADO-VIGIA-CAI · verificador · origem=Code

RESUMO: verde | bloqueia 0 | proximo: conferir o construtor no host e dar baixa sem pouso | onde: x_vivo.md:59 [nao verificado]

**1. Fatos do aval.** Às 13:56, a `.path` estava `inactive/dead` e `disabled`. A `.service` estava `inactive/dead` e `static`. A autoria do desligamento consta no aval. A sonda confirma o estado das units. `x_vivo.md:3–13` · `codex_estado_aposenta_1212_1355.txt:1`

O passo 2e chama `codex_estado.sh --gerar`, que gera, raspa e só copia se o conteúdo mudou. Esse ramo sai antes do código do evento. O próprio `relato.sh` inclui o arquivo no commit e faz o push. O timer do relato está configurado para **5 minutos**, com `AccuracySec=30s`. Os seis commits do relato listados para o arquivo tiveram intervalos de **5min54s a 8min04s**. O estado vivo do timer e o atraso entre uma resposta final e sua publicação estão [nao verificado]. `bin/relato.sh:163–167,247–262` · `bin/codex_estado.sh:21–38,54–60` · `bin/hasner-relato.timer:4–8` · `bin/hasner-relato.service:12–15` · `x_vivo.md:52–58`

Na cópia, a dependência operacional encontrada é a conferência de host em `recursos.sh`, que cobra a `.path` ativa. O selo de privacidade lê os arquivos do repositório público, qualquer que seja o caminho que os publicou. Outros consumidores no host estão [nao verificado]. `bin/recursos.sh:201–213` · `bin/tests/test_publicacao_sem_nome.sh:58–73` · `x_vivo.md:14–15`

**2. Leis, PROXIMO e c4.** O PROXIMO de 13:41 previa pouso e rearme. O de 13:50 ainda previa `volta_c4`, `verif_c4` e remonte. O aval posterior cancela esses passos. A L-105 exige pouso de raia com suíte verde, condição que os anexos não comprovam para a c4. A L-126 rege a certificação da cura que segue para pouso. L-062 e L-079 tratam de silêncio e pausa, e aqui o publicador periódico continua previsto. A L-106 limita o registro no BACKLOG, portanto a baixa fica sem commit avulso de documentação. `x_vivo.md:70–73` · `codex_estado_aposenta_1212_1355.txt:1` · `x_leis.md:98,108,133–134,149` [nao verificado]

O defeito de limite de partidas motivou a obra no BACKLOG. A espera que, na cópia, ainda conta de `ultimo_push` fica toda no ramo do evento. A rede retorna antes dela. Há um risco compartilhado visível: a cópia final usa `cp` direto no destino, então uma falha durante a cópia pode deixar o arquivo **local** parcial. Ocorrência em produção e conteúdo exato da c4 estão [nao verificado]. `app/docs/BACKLOG.md:2425` (vivo, reproduzido em `x_vivo.md:73`) · `bin/codex_estado.sh:24–38,54–66,83–85`

**3. Selos e rearme.** Pela leitura, desligar as units por si só não torna vermelho o `test_codex_estado_evento.sh` nem o `test_codex_estado.sh`. O primeiro confere arquivos e listas, usa `CODEX_SYSTEMCTL=true` na simulação e, quando disponível, cria uma unit transitória própria no bloco 7. O segundo testa geração, raspagem e isolamento do passo 2e. Já **`bin/recursos.sh --conferir` retorna 1** com a `.path` inativa nas listas padrão. Para a `.service`, ele cobra `CPUAffinity`. Resultado de execução dos selos [nao verificado]. `bin/tests/test_codex_estado_evento.sh:17–36,46–55,99–113` · `bin/tests/test_codex_estado.sh:90–119` · `bin/recursos.sh:42–43,201–213,229–232`

A rotina capaz de reativar a `.path` é `apontar()`, quando o ramo de evento roda e o `dia.conf` mudou. Ela chama `daemon-reload` e `restart`. O timer do relato chama `--gerar` e sai antes disso. Nenhum outro rearme foi identificado na cópia. Chamadores externos estão [nao verificado]. `bin/codex_estado.sh:41–60` · `bin/relato.sh:167` · `bin/hasner-codex-estado.path:9–11` · `bin/hasner-codex-estado.service:6–9`

**4. Execução pela sessão.**

1. Conferir no host se ainda há construtor **desta obra**. O bloco de processos veio vazio e não fornece PID. Se o wrapper estiver vivo, enviar `TERM` ao PID confirmado e aguardar o fecho do executor e dos filhos. Se já saiu, seguir para a baixa. Cancelar a sequência de `volta_c4`, `verif_c4`, remonte e pouso. `x_vivo.md:59–62,70–71` · `bin/codex_pergunta.sh:490–507,544–548` · `bin/codex_admissao.py:139–163` · `codex_estado_aposenta_1212_1355.txt:1`
2. Em `logs/CODEX-ESTADO-VIGIA-CAI/PROXIMO.md`, substituir o plano ativo por **`- estado: ENCERRADA (aposentada)`**. Esse estado fecha a obra para o coletor de RC e impede que a ACORDA leia dali um plano armado. `codex_estado_aposenta_1212_1355.txt:1` · `bin/rc_sem_colher.py:413–428` · `bin/acorda.py:44–67`
3. No `app/docs/BACKLOG.md:2425` vivo, atualizar a célula **ESTADO** da obra. Texto proposto: **FECHADA SEM POUSO** (aposentada) pelo aval CODEX-ESTADO-APOSENTA-1212-1355. c4 `5c002d27a` preservada na wt. O leitor da fila reconhece `FECHADA` no começo da célula. Registrar no RELATO uma linha com o motivo do não pouso e seguir a fila. `x_vivo.md:72–73` · `bin/hook_stop_fila1.py:60–67,174–176` · `x_leis.md:133,137` · `codex_estado_aposenta_1212_1355.txt:1`

**A wt `wt-codex-codex-estado-vigia-cai-133814` fica como está**, em `5c002d27a`, detached. Ficam proibidos relançar a obra, religar as units, pousar a c4 e mexer em `bin/recursos.sh`, `bin/codex_estado.sh` ou nos selos. A faxina e seu commit são do Ronald depois do comboio. Esta conferência foi somente leitura. `x_vivo.md:60–62` · `codex_estado_aposenta_1212_1355.txt:1`

## 12/12 13:56 · sessao 26264fd222b9 · PETREA-CODEX-1212-0945 · verificador · origem=Code

RESUMO: bloqueia 4 | proximo: alinhar recibo, guarda de escrita, despacho dos excluídos e opus final fora da pétrea | onde: .claude/skills/codex-e-agentes/SKILL.md:28

### 1. Quatro bloqueios da p3

| Bloqueio | Veredito na p4 |
|---|---|
| **1. Opus assume toda recusa na transição** | **Curado.** A recusa deixou de transferir a construção ao opus. O texto entra já, a autoria do Codex vale para a parte entregue em obra aberta depois do 0950, e DIETA-CODEX e HOOK-STOP-9G terminam no rito antigo. A guarda muda após o pouso do instrumento. `CLAUDE.md:289–297`, `x_cortes.txt:1–2` | [nao verificado]
| **2. Gatilho do recibo** | **Aberto.** A cláusula conserva corretamente o `APROVA-DIFF` para toda a pétrea. A skill estende a esse universo a cobrança automática e o formato `guardado=<sha256>`. Para um diff só de `CLAUDE.md`, a rotina indicada devolve `guardado=nenhum` e a porta segue sem cobrar. Nesta p4, o `.ref` em `bin/` aciona a cobrança antes da classificação de mão. Na prova em memória, `.claude/migrations/exemplo.py` acionou a porta e `app/docs/migrations/exemplo.py` caiu na exclusão. A skill precisa remeter a cobrança automática ao `digest_guardado` e preservar a exigência do corte também onde a porta atual não alcança. `.claude/skills/codex-e-agentes/SKILL.md:28–35`, `CLAUDE.md:293–294`, `bin/disjuntor.py:2378–2390,2460–2483,2542–2544,4813–4817`, `x_cortes.txt:1` |
| **3. Escrita depois do pouso** | **Parcial, ainda bloqueia.** A ressalva sobre configuração do Code e o parêntese sobre `CLAUDE.md` e `.claude/` corrigem o veto anterior. A mesma skill continua dizendo, sem marco de vigência, que «O VIVO» recusa a lista fechada inteira e tudo fora de `app/` e `bin/`. Essa instrução faria recusar caminhos entregues ao Codex mesmo depois do pouso. `.claude/skills/codex-e-agentes/SKILL.md:35–42`, `CLAUDE.md:289–297`, `x_cortes.txt:1–2` |
| **4. Escolha do verificador** | **Curado para a pétrea.** A skill manda chamar opus final mesmo quando o juiz retorna falso. Na chamada isolada com os quatro caminhos da p4, o juiz deu mão dupla. Para esse diff, o rito escrito exige mão única, opus final completo e recibo. `.claude/skills/cura-e-selos/SKILL.md:48–51`, `CLAUDE.md:293–294`, `bin/mao_unica.py:220–237`, `x_cortes.txt:1` |

### 2. Diferenças frente ao laço e regras vivas

- **Homologação pela evidência.** Preservar RED-CERTO, mutantes, inteira e verificador Codex em mão dupla fora da pétrea conserva a regra da base. O **terceiro bloqueio** é conservar junto a frase «opus final completo só em MÃO ÚNICA». Ela permitiria pular o opus final em concorrência, schema ou multi-tenant classificados como mão dupla, embora o PRINCÍPIO e a skill o exijam. `CLAUDE.md:290–292` (base do diff), `CLAUDE.md:158–166,298–299`, `.claude/skills/cura-e-selos/SKILL.md:44–51`
- **Pré-requisito e despacho dos excluídos.** Esperar o pouso para abrir a construção Codex nos caminhos entregues aplica a guarda vigente e `DEPENDENCIA-PUXA`. O **quarto bloqueio** é estender essa espera a toda obra nova da pétrea. Uma obra só de `bin/deploy.sh`, por exemplo, ficaria esperando uma habilitação que o corte não lhe dá e que a via opus atual não exige. A mesma passagem preserva os vetos ao Codex, mas perde a atribuição expressa da construção dos excluídos ao opus que constava na base. A data de abertura da obra do próprio instrumento é [nao verificado]. `x_cortes.txt:1–2`, `CLAUDE.md:271–273,290–291` (base do diff), `CLAUDE.md:289–297`, `.claude/skills/fila-e-dossie/SKILL.md:15–29,35`, `bin/tests/test_wrapper2_lista_fechada.sh:80–98`
- **Menores.** A skill repete os 12 nomes embora a cláusula declare fonte única. Os nomes conferem com o wrapper da cópia. O `rc 3` da cláusula descreve a recusa no inventário final; pré-check e revalidação recusam com `rc 2`. `CLAUDE.md:286–288,295–297`, `.claude/skills/codex-e-agentes/SKILL.md:25–28`, `bin/codex_pergunta.sh:293–303,736–743,1039–1046,1123–1146`

### 3. Selos

- **Regras preservadas.** O `.ref` coincide exatamente com as **853** entradas recalculadas do texto composto. O índice e os gatilhos das 16 skills passaram pelas funções do selo. Em memória, o controle dos nomes, blocos e ponteiros passou e os oito mutantes foram rejeitados. `bin/tests/claude_md_linhas.ref:853`, `bin/tests/test_claude_md_regras_preservadas.sh:54–129,141–220`
- **Agente no modelo e wrapper.** Os critérios de leitura do texto em `divergencia` e `frequencia` passaram. O bloco E do selo do wrapper passou com 12 itens e 59 selos classificados. Os demais casos do wrapper ainda cobram a guarda antiga, e o ajuste segue para o pouso do instrumento, conforme a cláusula. `bin/tests/test_agente_no_modelo.sh:330–394,397–447`, `bin/tests/test_wrapper2_lista_fechada.sh:18–44,65–98`, `CLAUDE.md:295–297`
- Execução integral dos scripts e da suíte, instalação dos hooks, emissão do recibo, pouso e efeito em produção: [nao verificado]. [nao verificado]

## 12/12 13:54 · sessao 0bd592054742 · INTERVALO-ABAIXO-DO-MINIMO-1112-0912 · construtor · origem=Code

RESUMO: verde 2 | proximo: Code valida o RED e a suíte da cópia, depois segue ao opus | onde: app/core/datas_cravadas.py:39

- **Semana de referência.** Declarei `segunda` como `APOIO`, com o motivo no registro. O censo continua encontrando `07/12/2026`, agora como referência fixa de `0=Seg` a `6=Dom`. Nas chamadas da guarda, `eh_dia_trabalho` e `marcos_do_dia` usam a data apenas pelo dia da semana. `intervalo_cadastrado` com dia explícito lê a duração cadastrada ou as pausas obtidas desses marcos. As três leituras independem do ano e do mês. `app/core/datas_cravadas.py:39` · `app/escala/models.py:604` · `app/escala/models.py:830` · `app/escala/models.py:224` · `app/escala/models.py:304` · `app/ponto/juiz_batida.py:136`
- **Composição.** A execução de `censo()` mediu 55 entradas. Registrei a única inclusão, `ponto/juiz_batida.py::_intervalo_do_template`. A medida segue as chamadas do juiz, e `periodos_do_dia` usa essa função interna para obter os minutos e a fonte da leitura histórica do template. `CONTAGENS_REGISTRADAS` bateu por função e padrão, com 9 ocorrências de pareamento e 109 de derivação de dia. `app/core/medida_turno_do_par.py:380` · `app/ponto/turnos.py:1645` · `app/ponto/juiz_batida.py:159` · `app/ponto/juiz_batida.py:419` · `app/core/tests/test_medida_turno_do_par.py:145` · `app/core/tests/test_medida_turno_do_par.py:562`

**Testes em memória.** `test_selo_sem_data_cravada` passou **5/5** e `test_medida_turno_do_par` passou **43/43**. Usei a receita do cabeçalho para o módulo de turno. No selo de datas, apliquei a mesma troca de `SimpleTestCase` e mantive a fixture temporária em memória, com a data da sonda fixada em `12/12/2026` para reproduzir o anexo. `app/core/tests/test_medida_turno_do_par.py:43` · `app/core/tests/test_selo_sem_data_cravada.py:21` · `app/core/tests/test_selo_sem_data_cravada.py:88`

**RED e mutantes.** A c28 reproduziu as três falhas por asserção. Retirar em memória a declaração `('escala/models.py', 'segunda')` fez a data voltar a `DECIDE`, com duas falhas. Retirar em memória `_intervalo_do_template` de `COMPOSICAO_REGISTRADA` fez a catraca falhar pela entrada ausente. `app/core/tests/test_selo_sem_data_cravada.py:28` · `app/core/tests/test_selo_sem_data_cravada.py:37` · `app/core/tests/test_medida_turno_do_par.py:506`

Suíte completa, certificação do Code e opus final **[nao verificado]**. [nao verificado]

## 12/12 13:51 · sessao 334f6909f20c · PETREA-CODEX-1212-0945 · leitura · origem=Code

RESUMO: bloqueia 4 | proximo: redesenhar a clausula pelos dois cortes e alinhar as skills | onde: CLAUDE.md:285

## 1. Decisão do laço

**(c) Redesenhar a cláusula.** O gatilho está provado: os dois laudos apontam para `CLAUDE.md` e a contagem subiu de 2 para 4. O redesenho mantém a entrega literal dos dois cortes e deixa a cláusula responder por autoria, vigência e rito. A guarda e o gatilho do recibo têm suas próprias fontes. Isso aplica MENOS-E-MAIS e o escopo literal da LEI-AKITA 9. `x_verif_p2.md:1`, `x_verif_p3.md:1`, `CLAUDE.md:31–32,167–171,204–213`, `x_cortes.txt:1–2`

- **(a) Continuar remendando a p3 perde** porque corrigir o parágrafo de transição em detalhe manteria no texto uma cópia dos predicados do instrumento. A p3 já mostra o custo: acertou o caso do `.ref` e introduziu uma generalização incorreta sobre o recibo. `CLAUDE.md:296–303`, `x_verif_p3.md:3`, `bin/disjuntor.py:2460–2461,2471–2483`
- **(b) Reduzir o escopo do corte perde** porque retirar parte da autoria, do rito ou da vigência deixaria uma entrega literal sem cumprir. Cortar a prosa sobre o código faz parte do redesenho e preserva essas três obrigações. `x_cortes.txt:1–2`, `CLAUDE.md:31–32,167–171`

## 2. Os quatro bloqueios

| Bloqueio | Classificação e cura |
|---|---|
| **1. Opus assume toda recusa na transição** | **Erro contra o corte.** Retirar “e o item da petrea assim recusado o opus constroi” elimina a atribuição indevida. A recusa comprova que a via Codex está fechada. A autoria das obras novas vem do 0950. Qualquer transferência temporária ao opus exigiria corte. `CLAUDE.md:289–301`, `x_cortes.txt:1–2`, `bin/codex_pergunta.sh:1123–1146` |
| **2. Gatilho do recibo** | **Descrição do código dispensável na cláusula.** Retirar o item 3(a) e sua remissão em 302–303 resolve o erro. O `.ref` em `bin/` aciona a porta. O filtro também alcança `.claude/migrations/exemplo.py` e exclui `app/docs/` antes de procurar `migrations/`. A obrigação de `APROVA-DIFF` para toda a pétrea continua no texto por força do 0945. `CLAUDE.md:294–303`, `diff.patch:1`, `bin/commit_msg.sh:29–42`, `bin/disjuntor.py:2378–2390,2460–2483`, `x_cortes.txt:1` |
| **3. Escrita em `CLAUDE.md` e `.claude/`** | **Conflito com skill.** A cláusula entrega esses caminhos, mas a skill veta a configuração do Code e restringe a escrita a `app/` e `bin/`. Exige alinhar a skill à entrega já autorizada e descrever o limite de escrita da cópia como vigente até o pouso da mudança. `CLAUDE.md:289–290,304–306`, `.claude/skills/codex-e-agentes/SKILL.md:23–43`, `bin/codex_pergunta.sh:1068–1079`, `x_cortes.txt:1–2` |
| **4. Escolha do verificador** | **Conflito com skill.** A regra de final pelo Codex quando o juiz retorna falso precisa ceder à regra expressa da pétrea. A correção é uma remissão na skill ao opus final obrigatório do 0945. O retorno atual do juiz explica a divergência operacional. `CLAUDE.md:294–299`, `.claude/skills/cura-e-selos/SKILL.md:44–51`, `bin/mao_unica.py:199–237`, `x_cortes.txt:1` |

Há um limite concreto no bloqueio 2. Para um diff só de `CLAUDE.md`, a cópia devolve `guardado=nenhum` e a porta segue sem cobrar o recibo. A obrigação escrita do 0945 é mais ampla que a cobertura do instrumento. `bin/disjuntor.py:2460–2461,2471–2483,2542–2544,4813–4817`, `x_cortes.txt:1`

## 3. Entre o 0950 e o pouso do wrapper [nao verificado]

**Os cortes respondem quem tem a autoria.** Para os caminhos transferidos, obra aberta depois do 0950 é do Codex, com opus na conferência. DIETA-CODEX e HOOK-STOP-9G terminam no rito antigo. O 0945 adia o efeito da mudança do wrapper e do disjuntor até o pouso. A cópia comprova que a guarda antiga ainda recusa esses caminhos. `x_cortes.txt:1–2`, `bin/codex_pergunta.sh:283–303,347–357,1123–1146`

- **Codex é o titular e a construção espera a guarda.** Custo: o passo de escrita aguarda o pouso. A lei da fila já permite preparar o dossiê, puxar o pré-requisito e seguir com as obras independentes. `.claude/skills/fila-e-dossie/SKILL.md:15–29,31–35`, `CLAUDE.md:203–224`, `x_cortes.txt:1–2`
- **Opus constrói até a guarda mudar.** Essa leitura toma a guarda vigente como continuação do despacho antigo. O ganho seria adiantar os caminhos que o opus consegue assumir. O custo é estender o rito antigo a obras novas, contra o marco do 0950. A própria abertura antiga do subagente também não cobre `CLAUDE.md` isolado. `CLAUDE.md:234–241,271–276`, `app/docs/BACKLOG.md:2236`, `bin/disjuntor.py:3900,4087–4099`, `bin/tests/test_agente_no_modelo.sh:171–175`, `x_cortes.txt:2`

**O despacho é por dependência do pouso.** `LEIS.md` exige corte literal para regra nova, `CORTES.md` dá o princípio de simplificação e o `BACKLOG.md` registra o despacho anterior. Nenhum desses registros concede autoria temporária ao opus. Há lacuna de autorização se for preciso construir **antes** do pouso, inclusive se a própria obra que habilita o wrapper depender de si mesma. A data de abertura dessa obra de instrumento é [nao verificado]. Para uma obra dependente comum, a lei da fila já resolve o encaminhamento. `app/docs/LEIS.md:138`, `app/docs/CORTES.md:628`, `app/docs/BACKLOG.md:2236`, `CLAUDE.md:185–195`, `.claude/skills/fila-e-dossie/SKILL.md:35`, `x_cortes.txt:1–2`

## 4. Texto integral proposto

A fonte única e o ponteiro histórico vêm da cláusula anterior. A entrega, a vigência e o rito vêm dos dois cortes. Selos mistos entram porque também são selos de um item entregue. `CLAUDE.md:115,285–295`, `app/docs/LAPIDES.md:922–949`, `bin/codex_pergunta.sh:283–303,347–350`, `x_cortes.txt:1–2`

```md
## CLAUSULA PETREA (PETREA-CODEX-1212-0945 e PETREA-CODEX-JA-1212-0950; LAPIDES.md#lap-78)

A PETREA tem fonte unica em `bin/codex_pergunta.sh`, no `JUIZ-FECHADA`
e nas tags `p_claudemd`, `p_claude` e `p_git` do `_INVENTARIO_PY`.

Esta reescrita entra JA, sem esperar o comboio. Em obra de petrea aberta depois
do 0950, o Codex constroi `CLAUDE.md`, `.claude/` e os itens de `FECHADA`,
exceto `bin/deploy.sh` e `bin/raspar_publico.py`. Constroi tambem os selos dos
itens entregues, inclusive os mistos. Selos exclusivos dos dois excluidos e
`.git*` ficam fora do Codex. Na parte entregue ao Codex, o opus so confere.
Obras abertas antes do aval, inclusive DIETA-CODEX e HOOK-STOP-9G, terminam
no rito antigo, com opus na construcao.

Todo diff que toca a petrea e MAO UNICA, com opus final completo e `APROVA-DIFF`
antes do merge. O Codex so altera `JUIZ-FECHADA` ou `PROIBIDOS` do
`_INVENTARIO_PY` com esse rito.

A mudanca do wrapper e do disjuntor, com o ajuste de
`bin/tests/test_wrapper2_lista_fechada.sh`, entra depois do pouso do comboio
e so vale apos o proprio pouso. [nao verificado]
```

## 5. Trechos a trocar no mesmo diff de texto

**Sim, as duas skills precisam mudar.** Elas compõem a mesma lei que o `CLAUDE.md`. A remissão da p3 cobre apenas autoria e deixa de pé as instruções sobre escrita e verificação final. `CLAUDE.md:75–78,304–314`

| Trecho | Antes | Depois |
|---|---|---|
| **`codex-e-agentes`, autoria** — `.claude/skills/codex-e-agentes/SKILL.md:21–28` | “MENOS a LISTA FECHADA, que fica SO com o opus”, seguido da lista. | “A escrita de codigo e testes e do papel construtor. `bin/` comum e migrations seguem com o Codex. Migrations seguem MAO UNICA, e o Codex nunca roda migrate nem HUP. Autoria e vigencia na petrea seguem a CLAUSULA PETREA. `app/config/crons.py` segue o CODEX item 2.” |
| **`codex-e-agentes`, recibo** — `.claude/skills/codex-e-agentes/SKILL.md:28–35` | “MERGE que toca `bin/` ou migrations so commita com `APROVA-DIFF`…” | “A porta do commit de merge cobra `APROVA-DIFF` de cada obra quando `bin/disjuntor.py::digest_guardado` identifica caminho guardado. Na petrea vale a exigencia da CLAUSULA PETREA.” O restante do parágrafo descreve formato, escritor e validação do recibo. `bin/disjuntor.py:2471–2483,2532–2558` |
| **`codex-e-agentes`, guarda e configuração** — `.claude/skills/codex-e-agentes/SKILL.md:35–40` | “O VIVO […] recusa […] CLAUDE.md, `.claude/`” e “mexer em config do Code” como veto geral. | “A guarda anterior ao pouso da mudanca do wrapper e do disjuntor recusa a petrea. A escrita na configuracao do Code segue a entrega e a vigencia da CLAUSULA PETREA.” A troca incide no alcance pétreo dessas frases. `bin/codex_pergunta.sh:283–303,355–357`, `x_cortes.txt:1–2` |
| **`codex-e-agentes`, limite de escrita** — `.claude/skills/codex-e-agentes/SKILL.md:41–43` | “escrita so em `<wt>/app` e `<wt>/bin` (`-C <wt>/app --add-dir <wt>/bin`)”. | “Escrita na copia propria, em `<wt>/app` e `<wt>/bin` nos caminhos admitidos pelo wrapper. Apos o pouso da mudanca, a escrita alcanca tambem `CLAUDE.md` e `.claude/` nos termos da CLAUSULA PETREA.” `bin/codex_pergunta.sh:1068–1079`, `x_cortes.txt:1–2` |
| **`cura-e-selos`, verificação final** — `.claude/skills/cura-e-selos/SKILL.md:48–51` | “MAO DUPLA (`bin/mao_unica.py::mao_unica` = falso) tem a verificacao FINAL pelo Codex” e “`bin/` da lista fechada e kernel do Code seguem com o opus”. | “Todo diff que toca a petrea segue a CLAUSULA PETREA para verificacao final. Mao unica, concorrencia, schema ou multi-tenant exigem opus final. Nos demais casos de mao dupla, a final e do Codex verificador (`CODEX_PAPEL=verificador`), e o Code confere o laudo e pousa.” `CLAUDE.md:163–166,294–295`, `x_cortes.txt:1` |

No **CODEX item 2**, trocar a atribuição direta da pétrea ao opus por “Na petrea, a autoria segue a CLAUSULA PETREA”, preservando as atribuições de `app/config/crons.py` e de caminhos com segmento `models/`. O mesmo diff textual precisa atualizar o `.ref` do texto composto, que inclui as duas skills. O ajuste do selo do wrapper acompanha o pouso do instrumento. `CLAUDE.md:267–276`, `bin/tests/test_claude_md_regras_preservadas.sh:93–97,116–138`, `x_cortes.txt:1–2`

**Verificação desta leitura.** As 860 linhas do `.ref` da p3 conferem com o texto composto da cópia. O texto acima é proposta. Execução dos selos, recibo, instalação dos hooks e efeito em produção: [nao verificado]. `bin/tests/claude_md_linhas.ref:860`, `bin/tests/test_claude_md_regras_preservadas.sh:116–129`

## 12/12 13:47 · sessao 7e03a0a5213e · CODEX-ESTADO-VIGIA-CAI · construtor · origem=Code

RESUMO: verde | proximo: Code rodar RED-CERTO e suíte, depois opus verificar | onde: bin/r.md:5

A c4 decide a espera sob `relato.lock`, libera a trava antes de dormir e relê `ultima_execucao` a cada retomada, dentro do orçamento total de 600 s. [bin/codex_estado.sh:62](/home/ronald/wt-codex-codex-estado-vigia-cai-133814/bin/codex_estado.sh:62)

Falha no `git add` encerra com erro. O evento confere o `HEAD` no `origin` mesmo com bruto igual, tenta enviar a pendência e só grava `ultimo_bruto` após confirmação remota. Falhas do vigia ou do carimbo aparecem no stderr e no `rc` final sem impedir a publicação. O reapontamento pendente é repetido na próxima execução. [Publicação](/home/ronald/wt-codex-codex-estado-vigia-cai-133814/bin/codex_estado.sh:125), [Vigia](/home/ronald/wt-codex-codex-estado-vigia-cai-133814/bin/codex_estado.sh:43), [Carimbo](/home/ronald/wt-codex-codex-estado-vigia-cai-133814/bin/codex_estado.sh:81)

Os casos RED e os cinco mutantes estão em `bin/r.md`:

1. Lê o carimbo antes da trava e reaproveita o valor na retomada. [bin/r.md:19](/home/ronald/wt-codex-codex-estado-vigia-cai-133814/bin/r.md:19)
2. Descarta o erro do `git add`. [bin/r.md:44](/home/ronald/wt-codex-codex-estado-vigia-cai-133814/bin/r.md:44)
3. Só tenta push quando cria commit na própria execução. [bin/r.md:67](/home/ronald/wt-codex-codex-estado-vigia-cai-133814/bin/r.md:67) [nao verificado]
4. Descarta as falhas do vigia e do carimbo e pula a retomada com `dia.conf` igual. [bin/r.md:91](/home/ronald/wt-codex-codex-estado-vigia-cai-133814/bin/r.md:91)
5. Volta a ler o bruto duas vezes, duplica o sleep e a gravação do carimbo e remove a saída antecipada de `--gerar`. [bin/r.md:136](/home/ronald/wt-codex-codex-estado-vigia-cai-133814/bin/r.md:136)

`bash -n`, `git diff --check`, as sondas com stubs e `git apply --check` dos cinco blocos passaram. Suíte, RED-CERTO e comportamento em produção [nao verificado]. [Script](/home/ronald/wt-codex-codex-estado-vigia-cai-133814/bin/codex_estado.sh:1), [Casos RED](/home/ronald/wt-codex-codex-estado-vigia-cai-133814/bin/r.md:5) [nao verificado]

## 12/12 13:45 · sessao 409be743fe50 · CRON-NAO-CABE-SOMBRA-87-MIN · verificador · origem=Code

RESUMO: vermelho | bloqueia 3 | proximo: devolver o aval ao chat antes do pouso e do install | onde: app/config/crons.py:757

**Três bloqueios**

1. **O diff muda o horário de um cron que dispara recálculo de folha.** `flip_automatico --competencia --apply` passa de 07:12 para 07:49. A seção 5 descreve a correção da batida, a trilha e o push. Falta o efeito financeiro: a mudança de tipo chama `recalcular_por_evento`, que chega a `recalcular_fechamento_mes`. O aval proíbe mexer em cron de dinheiro e a LEI-AKITA 9 exige escopo literal. O efeito em valores reais fica [nao verificado]. `app/config/crons.py:757`, `app/ponto/management/commands/flip_automatico.py:64–91`, `app/ponto/services/flip_batida.py:49–54`, `app/ponto/registro_batida.py:254–262,358–373`, `app/ponto/services/fechamento.py:2188–2195`, `CLAUDE.md:31–32`.
2. **O medidor ainda aceita ensaio da sombra que terminou em `FALHOU`.** A c22 corrigiu a distinção que o c19b apontava em `crons.sh`: render falho sai com `1`, diff válido sai com `2`. Mas `sombra.sh --bloco` pode carimbar `FALHOU` e sair com `0` pelo `echo` final. Esse `0` passa no filtro da c22 e pode substituir a medida anterior. O filtro de hora também continua aceitando um disparo semanal na mesma hora de outro dia. A LEI-AKITA 6 manda curar bug provado no caminho. A ocorrência desses casos no host fica [nao verificado]. `bin/crons.sh:18–23`, `bin/sombra.sh:526–539,583`, `bin/crons_duracao.py:31–36,92–118`, `app/config/crons.py:2464–2480`, `CLAUDE.md:24–25`.
3. **O placar da c22 ainda acusa dependência quebrada com o cartório completo.** Em memória, alimentei a lógica da cópia com todas as execuções esperadas de uma segunda-feira, sem erros, e com o carimbo do fio válido. O placar emitiu 13 `DEPENDENCIA_QUEBRADA`. Por exemplo, `detectar_intervalo_ausente/-` procura `processar_cartorio/-`, embora a grade registre o cartório em `2`, `3` e `4`. As “91 entradas sem erro” do `PROXIMO` não demonstram esse contrato. A LEI-AKITA 6 também se aplica aqui. Alarmes efetivos em produção ficam [nao verificado]. `app/core/management/commands/pipeline_placar.py:40–53,112–139,160–163`, `app/config/crons.py:534,672`, `logs/CRON-NAO-CABE-SOMBRA-87-MIN/PROXIMO.md:2` (anexo), `CLAUDE.md:24–25`.

**Aval, contrato e rito**

- A palavra de pouso atende ao pedido do `CRON-DECIDE` para a grade refeita. Inteira verde, integral dos três selos, Opus final e `APROVA-DIFF` cabem no rito. A remontagem exige certificação e recibo do diff da árvore que efetivamente pousar. O recorte registra a inteira em andamento e a composição sobre SELO-SO, DIETA e PETREA. Inteira verde, integral, recibo final e vez de pouso consumada ficam [nao verificado]. `app/docs/RELATO.md:103–104` (recorte vivo), `logs/CRON-NAO-CABE-SOMBRA-87-MIN/PROXIMO.md:2`, `CLAUDE.md:285–301`, `.claude/skills/codex-e-agentes/SKILL.md:28–34`, `.claude/skills/raias-e-pouso/SKILL.md:41–49`.
- Guardar `crontab -l` na pasta da obra, rodar `install --seco`, colher um dry do detector no RELATO e depois fazer `install` + `check` cabem no `PROXIMO`. O backup automático do `install` vai para outro caminho. Pela L-105/L-107, o instrumento tem pouso próprio e o merge e `bin/deploy.sh` são um ato só, sem intercalar a prévia ou a instalação. Pela L-126, a execução em produção é do Code. A fila segue para as demais obras. `logs/CRON-NAO-CABE-SOMBRA-87-MIN/PROXIMO.md:11,19` (anexo), `bin/crons.sh:18–30`, `app/docs/LEIS.md:131–133,147`, `app/docs/CORTES.md:50`, `CLAUDE.md:179–190`.
- A marca CRON-15 sai com a cura, como manda a trilha A do `CRON-15-FIM-0512-1102`. A prorrogação até 14/12 às 23:59 é o ato separado do `CRON-DECIDE` enquanto a cura aguarda. Sua execução fica [nao verificado]. O retroativo de 27/11 a 10/12 está registrado para decisão futura e fica fora da execução. O registro do aval no `CORTES.md` vivo fica [nao verificado]. `app/docs/PROMPTS.md:3530–3531`, `app/docs/RELATO.md:103–104` e `app/docs/BACKLOG.md:879` (recorte vivo), `app/core/management/commands/crons.py:35–55`, `app/docs/CORTES.md:3–7`.

**O que o install muda**

- A seção 5 do c19b ainda descreve os horários e os principais efeitos da grade, com a lacuna financeira e o problema do placar acima. O render da cópia deu **107 linhas ativas**. Entram na grade `acorda_code.sh` a cada cinco minutos e `acorda.py --uma-vez` a cada minuto, com as cadências que a cópia atribui ao host e agora com o envelope que grava placar e carimbo. O diff apresentado não exclui um job nominal da grade. Como o `install` **substitui o crontab inteiro**, qualquer linha exclusiva do host que não estiver no render será removida. A lista efetiva de inclusões e remoções do host fica [nao verificado]. `app/config/crons.py:342–348,2012–2042,2092–2093`, `bin/cron_run.sh:5–25`, `bin/crons.sh:18–30`.
- Entre as mudanças de hora, a sombra vai de 04:11 para **00:13**, com dump próprio. Métricas, scores, reload, eval, pré-fechamento e health passam a **04:07, 04:09, 04:16, 05:02, 05:35 e 05:38**. O cartório passa de 06:27/06:29/06:31 para **06:27/07:10/07:22**. O placar vai de 07:40 para **08:40**, `gerar_alertas` de 08:00/18:00 para **08:47/18:47** e disputas de 08:00 para **08:50**. A grade completa está na consulta de horários. A menção a 03:30 na L-083 cede à fonte única de horários da skill de crons. `app/docs/CRONS.md:32–50,72–112,118–135`, `app/docs/LEIS.md:110`, `.claude/skills/crons-e-tabuleiro/SKILL.md:21–26`.
- `pre_fechamento --apply` grava pauta do DP. Também mudam os prazos dos elos que vigiam o TXT, gravam o Retrato Folha e carimbam a porta do export. O recálculo agendado como consequência do `flip_automatico` é o conflito concreto com a restrição de dinheiro. `app/folha/management/commands/pre_fechamento.py:7–14`, `app/docs/CRONS.md:56–66`, `app/config/orcamento_cron.py:40–50`, `app/ponto/registro_batida.py:254–262,358–373`.

**Conta da duração e dry do par relâmpago**

- **A fórmula estatística fica, o conjunto de amostras e o orçamento mudam.** Continuam p95, janela de sete dias, fator 1,5 e piso de 30 s. A c22 separa nome e empresa, filtra pela agenda instalada e pelo rc, e deriva o prazo da corrente pela grade. A separação por empresa e o prazo derivado já têm aval escrito. A sombra usar o piso das 00:13 com dump próprio também tem corte escrito. O defeito de classificação das amostras é o que sobra nessa conta. `bin/crons_duracao.py:31–36,43–74,92–101`, `app/config/orcamento_cron.py:11–50`, `app/config/crons.py:241–242,284–305,386–388`, `app/docs/PROMPTS.md:3467,3527,3560`.
- **O dry autorizado é uma leitura de negócio, com possibilidade de escrita em log.** O comando exato é `docker exec saas_core python manage.py tenant_command detectar_par_relampago --schema=juliani --dias 2`. O padrão já é dry. O comando imprime candidatos, recusas e exportadas, e termina com `DRY: N candidato(s) a sinal`. Só `--apply` chama a lavra de `MetricaSnapshot`. O caminho dry não altera batidas, chamados ou folha e não envia push. Uma recusa de guarda pode gravar em `/app/logs/ponto.log`, portanto não há garantia de zero escrita em arquivo. O aval manda levar só a contagem ao RELATO. A autorização específica cobre esse único dry, e a proibição continua valendo para `--apply` fora do cron. A contagem real fica [nao verificado]. `cron_pousa_1212_1338.txt:1`, `app/config/crons.py:17–21`, `app/ponto/management/commands/detectar_par_relampago.py:130–137,211–278`, `app/ponto/services/par_relampago_na_lista.py:219–254`, `app/config/settings/saas.py:160–181`.
- **Sim, no render da c22 fica diariamente às 06:26 com `--dias 2 --apply`.** A linha aparece como contexto inalterado no diff. A linha que está instalada no host fica [nao verificado]. `app/config/crons.py:657,2020–2029`, `app/docs/CRONS.md:50`.

## 12/12 13:43 · sessao 8219fbde6f2f · PETREA-CODEX-1212-0945 · verificador · origem=Code

RESUMO: bloqueia 4 | proximo: acertar autoria na transição, gatilho do recibo e remissões às skills | onde: CLAUDE.md:296–306

**P2 e 0950.** A p3 corrigiu os dois exemplos de autoria da p2. `crons.py` e `models/` ficam expressamente com o opus, e a frase sobre recusa agora se limita à pétrea. Corrigiu também o caso central da porta: este diff já exige `APROVA-DIFF` por causa do `.ref` em `bin/`, mesmo com o juiz retornando mão dupla. A generalização do gatilho ainda precisa de ajuste. **“Entra JA” responde ao 0950**: a reescrita entra sem esperar o comboio, a abertura da obra define a vigência, e DIETA-CODEX e HOOK-STOP-9G terminam no rito antigo. `x_verif_p2.md:5`, `x_cortes.txt:2`, `CLAUDE.md:289–303`, `bin/disjuntor.py:2378–2390,2460–2483`

### Cláusula, frase a frase

| Trecho | Comparação com os cortes |
|---|---|
| `CLAUDE.md:115,285–288` | **Acrescenta contexto.** Atualiza o índice e preserva a fonte única da definição anterior. Os 12 caminhos, o predicado dos selos e as três tags conferem. `x_cortes.txt:1–2`, `bin/codex_pergunta.sh:285–303`, `bin/disjuntor.py:3990–4004` |
| `CLAUDE.md:289–293` | **Equivale no despacho.** Entrega os dez itens, seus selos, `CLAUDE.md` e `.claude/`. Mantém fora `deploy.sh`, `raspar_publico.py`, `.git*` e os selos exclusivos dos dois scripts. A regra do selo misto explicita “os selos deles”. As duas obras anteriores e as exceções de `crons.py` e `models/` ficam expressas. `x_cortes.txt:1–2`, `CLAUDE.md:271–276`, `bin/codex_pergunta.sh:283–302` |
| `CLAUDE.md:294–295` | **Equivale à porta do 0945.** Todo diff da pétrea exige mão única, opus final completo e recibo antes do merge. Mexer na própria lista ou em `PROIBIDOS` exige o mesmo rito. `x_cortes.txt:1` |
| `CLAUDE.md:296–301` | **Equivale nos marcos e acrescenta a transição.** A reescrita entra já e o instrumento vale após seu pouso. Nomear “o pouso da mudança do wrapper e do disjuntor” no lugar de “pouso dela” é melhoria menor. Já atribuir ao opus toda recusa da pétrea na transição amplia o corte. `x_cortes.txt:1–2`, `CLAUDE.md:296–301` | [nao verificado]
| `CLAUDE.md:302–306` | **Preserva o rito externo e acrescenta remissões.** Mantém a homologação por evidência e ressalva o recibo. As remissões ao CODEX 2 e às skills só substituem frases de autoria. A formulação “opus final completo só em mão única” já existia e segue em tensão com a exigência de opus final também em concorrência, schema e multi-tenant. `diff.patch:1`, `CLAUDE.md:163–166,302–306`, `.claude/skills/cura-e-selos/SKILL.md:44–51` |

### Quatro bloqueios

1. **Autoria durante a transição.** O item 3(c) manda o opus construir qualquer item da pétrea recusado até o pouso do instrumento. Isso alcança uma obra aberta depois do 0950, que o item 1 atribui ao Codex com opus na conferência. A recusa do wrapper comprova que a via Codex ainda está fechada. O corte reserva expressamente o rito antigo às obras anteriores. `CLAUDE.md:289–301`, `x_cortes.txt:1–2`, `bin/codex_pergunta.sh:355–366,1123–1146`
2. **Gatilho do recibo.** O caso do `.ref` está correto. A dispensa para merge só de `.claude/` ou `.git*` é ampla demais: um caminho como `.claude/migrations/exemplo.py` aciona o recibo. No outro sentido, o digest exclui `app/docs/` antes de procurar `migrations/`. A regra aplicável é o gatilho no diff `HEAD → árvore do commit de merge`, depois dessa exclusão. `CLAUDE.md:297–298`, `diff.patch:1`, `bin/commit_msg.sh:29–42`, `bin/disjuntor.py:2447–2461,2471–2483,2532–2558`
3. **Escrita depois do pouso.** A cláusula entrega `CLAUDE.md` e `.claude/` ao Codex, mas a skill ainda proíbe mexer na configuração do Code e limita a escrita a `<wt>/app` e `<wt>/bin`. A remissão final deixa essas instruções de pé. O conflito alcança, por exemplo, `.claude/settings.json`, que configura o `PreToolUse`. `CLAUDE.md:289–290,304–306`, `.claude/skills/codex-e-agentes/SKILL.md:35–43`, `.claude/settings.json:62–70`
4. **Escolha do verificador durante a transição.** A skill define mão dupla pelo retorno falso de `mao_unica.py` e encaminha a final ao Codex. O item 2 exige opus final para a pétrea mesmo enquanto o juiz retorna falso. A divergência já afeta os dois caminhos deste diff, que deram mão dupla na chamada isolada ao juiz. A remissão de autoria deixa essa regra de verificação de pé. `CLAUDE.md:294–299,304–306`, `.claude/skills/cura-e-selos/SKILL.md:48–51`, `bin/mao_unica.py:199–237`, `diff.patch:1`

### O que a cópia confirma

- **`codex_pergunta.sh`** aplica o inventário no pré-check, na revalidação e no fim. O wrapper sai com `rc 2` nas duas primeiras recusas e `rc 3` na final. Para selos, lê o texto da cópia e o da base. O selo citado ainda cobra a guarda antiga. `bin/codex_pergunta.sh:189,347–357,736–743,1039–1046,1123–1146`, `bin/tests/test_wrapper2_lista_fechada.sh:65–98`
- **`disjuntor.py`** executa o `JUIZ-FECHADA` do wrapper. `RAIAS 3` e a parte instrumental do CODEX 2 descrevem a abertura atual: cópia `wt-*` e ao menos um caminho elegível em `ARQUIVOS:`. `CLAUDE.md` isolado é recusado pelo wrapper e fica fora da abertura do **subagente** opus. O relato anexado na p2 registra a sessão opus na cópia para esse caso. `CLAUDE.md:234–240,273–276`, `bin/disjuntor.py:3893–3900,3990–4013,4078–4099`, `bin/tests/test_agente_no_modelo.sh:171–175`, `x_verif_p2.md:17`
- **`mao_unica.py`** confirma o “em geral”: os dois caminhos da p3 deram mão dupla, enquanto `.claude/skills/dinheiro-e-exportacao/SKILL.md` deu mão única pelo termo `export`. Apagar caminho classificado como usado em produção também pode acionar mão única. `bin/mao_unica.py:22–30,190–237`
- **`commit_msg.sh`** delega ao disjuntor com a árvore do índice quando há `MERGE_HEAD`. O recibo é conferido por obra declarada antes da classificação de mão. `bin/commit_msg.sh:19–24,29–42`, `bin/disjuntor.py:2375–2390,2532–2558`

Além dos bloqueios acima, a comparação com a base fornecida não mostrou outra regra viva retirada sem corte. O veto absoluto à alteração da lista virou veto sem o rito, e o marco por volta de 04/12 cedeu ao marco de abertura da obra. Recalculei o `.ref` em memória: **860 entradas, correspondência exata**, com 12 retiradas e 23 acrescentadas em relação à base. O ajuste do selo do wrapper segue como entrega do 0945. O texto integral da lápide 78 fica no commit de docs informado. `diff.patch:1`, `x_cortes.txt:1–2`, `CLAUDE.md:285–306`, `bin/tests/test_claude_md_regras_preservadas.sh:116–129`, `bin/tests/claude_md_linhas.ref:860`, `app/docs/LAPIDES.md:922–950`

Instalação dos hooks, execução dos selos e da suíte, recibo emitido, pouso da lápide e efeito em produção: [nao verificado]. [nao verificado]

## 12/12 13:40 · sessao 4b52f17194b1 · LIMPEZA-3-DISCO-1212-1318 · verificador · origem=Code

RESUMO: verde | proximo: construir o censo e o seco por item na vez da ORDEM VIVA | onde: aval_corrigido.md:13 [nao verificado]

**1. Os dois bloqueios de redação estão resolvidos.** Volumes Docker ficam só em inventário, conforme o veto vigente. As recusas ficam fora do rescaldo e da remoção desta fatia. Recusa por inventário segue o comando da própria `.recusa` sob `flock`. Em `LEASE_PERDIDA`, a worktree é preservada e seu conteúdo fica fora de uso. A prova por candidata será produzida pelo instrumento no seco e reconferida antes do `apply`. A sonda traz totais e a prova por candidata está `[nao verificado]`. (`r.md:1,3,7`, `aval_corrigido.md:5,11,13`, `bin/retencao_disco.py:32–37`, `bin/codex_pergunta.sh:1127–1138`)

**2. O corrigido preserva o escopo autorizado.** Mantém a remoção de cópias e branches vinculadas com rescaldo, a regra vigente de 48 h para os archives de `codex_ws` liberados pela remoção da worktree, e a ação sobre sessões e temporários com mais de sete dias após conferir os leitores. Os volumes ficam por vedação escrita. Os `.jsonl` ficam porque leitores comprovados dependem desse formato. A implementação de `vercota` e `veraval` está `[nao verificado]`. (`limpeza_3_disco_1212_1318.txt:1`, `aval_corrigido.md:5–11`, `bin/retencao_disco.py:19–37,207–237`, `bin/gerar_codex_estado.py:77–104`, `bin/codex_limite_estado.py:99–106,140–148,198–204`)

**3. Nenhuma contradição nova com a lei viva foi encontrada.** O texto respeita a guarda nominal de `wt-vigia-tmux-132928`, o `PROIBIDO` global, a prioridade da ORDEM VIVA e o pouso separado do instrumento. Conserva os 168 h do build cache. A sonda informa 74% às 13:15. A passagem acima de 74% está `[nao verificado]`. Os limiares do vigia seguem em 75% para aviso e 85% para parada. (`aval_corrigido.md:3,5,11,13`, `app/docs/CORTES.md:389,648`, `app/docs/LEIS.md:131`, `app/docs/BACKLOG.md:8–9`, `bin/retencao_disco.py:32–42,71`, `limpeza_3_disco_1212_1318.txt:1`, `bin/disco_estado.py:44–45`)

**4. Dá para construir com o corrigido e a lei escrita.** (`aval_corrigido.md:3–13`, `CLAUDE.md:184–194`)

- **Decisão técnica do Code.** Vincular cópia, branch e sessão à obra, usar os juízes de fechamento, pouso e ORDEM VIVA e provar a janela inteira na via das 72 h. O rescaldo precisa cobrir a ponta da branch e todo o material local, inclusive arquivos novos e ignorados. O Code também confere os leitores, prova fim de uso e escolhe compressão ou remoção onde a prova permitir. Candidata inconclusiva fica. (`aval_corrigido.md:5–9`, `bin/hook_stop_fila1.py:157–176,242–285`, `bin/rc_sem_colher.py:431–477`, `bin/codex_pergunta.sh:314–329`, `bin/selo_espera_por_processo.sh:50–65`, `.claude/skills/paradas-e-avais/SKILL.md:40–46`)
- **Decisão técnica do Code.** Publicar o plano seco por item, com tamanho e prova, e fazer a CLI e o chamador automático conferirem esse plano sob as travas. Hoje o seco do cache retorna zero itens e bytes, os volumes entram só em contagem e o `prune` seleciona por idade. A poda só pode seguir se o instrumento comprovar que todos os itens atingidos constam no plano reconferido. O primeiro efeito real exige hora e `df` antes/depois no RELATO. (`aval_corrigido.md:11–13`, `bin/retencao_disco.py:494–503,569–587,613–642`, `bin/relato.sh:41–50`, `.claude/skills/raias-e-pouso/SKILL.md:67–72`)
- **Lei escrita e Ronald.** A lei já decide os vetos e o rito das recusas. Ronald decide mudança de lei ou ato que exija `!`. O dossiê de entrada segue o rito da fila. Se o AVAL-CONFERIDO incidir, a abertura do construtor exige reconferência verde com recibo do wrapper ou dispensa literal. Incidência e recibo desta obra, identidade Git da cópia e efeito real em disco estão `[nao verificado]`. (`CLAUDE.md:180–217`, `app/docs/LEIS.md:138`, `.claude/skills/fila-e-dossie/SKILL.md:15–34`, `bin/disjuntor.py:3273–3292`, `bin/codex_pergunta.sh:1127–1138`)

## 12/12 13:38 · sessao c822cffff601 · PAR-PELO-TURNO · construtor · origem=Code

RESUMO: vermelho | proximo: Code conferir a suíte e os REDs, depois opus verificar | onde: app/ponto/tests/test_ramo2_heranca_vao.py:515

A cura da p37 está gravada na cópia. Passaram 61 testes em memória no recorte P1, P14, P17, P18, P30, P36 e escopo da cauda. Na bateria de eventos, passaram 46 de 47. O caso restante exige `django.db.transaction`, indisponível nesta cópia. A suíte de 910 testes, a lavra com banco e o DIFF em sombra estão [nao verificado]. `app/ponto/tests/test_par_pelo_turno_p36.py:12` · `app/ponto/tests/test_ramo2b_c2u_escopo.py:32` · `app/ponto/tests/test_juiz_unico_eventos.py:465`

### 1. `FolgaDia` na bateria de eventos

**Regra.** A L-085 atribui a madrugada à jornada de início. Sem célula, o vínculo do dia consulta a previsão com as folgas carregadas. A carga cobre o mês inteiro para preservar a informação de que existe foto de folgas naquele mês. `app/docs/LEIS.md:117` · `app/escala/models.py:1080` · `app/escala/alimentacao.py:83`

**Causa de teste.** O `setUp` instala em `sys.modules` um `escala.models` sem `FolgaDia`. O import tardio encontra esse módulo quando o histórico tem vínculo e precisa carregar folgas. Reproduzi o erro com a bateria isolada. A porta real importa a classe publicada pelo modelo. `app/ponto/tests/test_juiz_unico_eventos.py:145` · `app/ponto/tests/test_juiz_unico_eventos.py:154` · `app/ponto/turnos.py:3343` · `app/escala/alimentacao.py:93` · `app/escala/models.py:1593`

**Cura e leitores.** Completei o dublê de ORM com `FolgaDia`. O juiz continua usando a carga real de folgas sobre esse dublê. A mesma carga histórica atende a consulta singular, a carga em lote e o painel. `app/ponto/tests/test_juiz_unico_eventos.py:145` · `app/ponto/turnos.py:1959` · `app/ponto/turnos.py:3473` · `app/core/services/painel_op.py:285`

### 2. Vigência nos dublês de P1 e P14

**Regra.** Para declarar a previsão da véspera, o vínculo precisa cobrir o dia e responder que há trabalho. A L-085 atribui o par à jornada assim declarada. `app/docs/LEIS.md:117` · `app/escala/alimentacao.py:213` · `app/ponto/motor_calculo_v2.py:1003`

**Causa de teste e cura.** `vinculo_janela` fornecia o predicado de trabalho sem os campos de vigência exigidos pela porta. O dublê agora declara `data_inicio`, `data_fim` e `ativa`, com início configurável para os casos de borda. A fixture é lida pelo C9 de P1, pelo feriado e pela extra declarada de P14 e pelas três portas de P17. `app/ponto/tests/test_par_pelo_turno_p1.py:42` · `app/ponto/tests/test_par_pelo_turno_p1.py:312` · `app/ponto/tests/test_par_pelo_turno_p14.py:164` · `app/ponto/tests/test_par_pelo_turno_p14.py:201` · `app/ponto/tests/test_par_pelo_turno_p17.py:42`

### 3. Pausa de 60 minutos

**Regra.** L-031, L-032 e art. 71, com o aval do comboio, dão ao cadastro a pré-assinalação e reservam à flag a indenização do suprimido. A tabela usa um par de **720 min brutos**, intervalo devido de **60 min**, janela inteira dentro do par quando declarada e pausa batida de **45 min** quando presente. `app/docs/LEIS.md:79` · `app/docs/LEIS.md:80` · `x_comboio.txt:1` · `app/ponto/juiz_batida.py:152` · `app/ponto/motor_calculo_v2.py:2128`

| Cadastro | Pausa batida | Flag | Trabalhado | Desconto | Indenização | Janela publicada | [nao verificado]
|---|---|---|---:|---:|---:|---|
| Janela ou só duração | 45 min | Desligada | 675 | 45 | 0 | Pausa batida |
| Janela ou só duração | 45 min | Ligada | 675 | 45 | 15 | Pausa batida |
| Janela | Ausente | Desligada | 660 | 60 | 0 | Janela cadastrada, recortada ao par |
| Só duração | Ausente | Desligada | 660 | 60 | 0 | Vazia |
| Janela ou só duração | Ausente | Ligada | 720 | 0 | 60 | Vazia |

No Partido em dois blocos, os 45 min já estão entre os períodos. A soma trabalhada é 675, com zero de desconto adicional nos períodos. `app/ponto/motor_calculo_v2.py:3419` · `app/ponto/tests/test_par_pelo_turno_p36.py:93`

**Causa e cura.** A produção da p36 tratava a própria batida como permissão para indenizar. `_publicar_intervalo` agora lê a flag uma vez para decidir a indenização. P18 preserva os 30 min batidos e exige indenização de 0 ou 30 pela flag. P30 agora exige **660 trabalhados, 60 descontados, janela vazia e zero indenizado** no cadastro só por duração. A releitura, o oráculo e a lavra leem os valores publicados. `app/ponto/motor_calculo_v2.py:2135` · `app/ponto/tests/test_par_pelo_turno_p18.py:15` · `app/ponto/tests/test_par_pelo_turno_p30.py:37` · `app/ponto/calculador/periodo.py:746` · `app/ponto/calculador/alimentacao.py:631` · `app/ponto/services/dia_pago.py:217`

**O280.** Em D12F, declarei 60 min e liguei a flag para preservar a prova do art. 58 §1 e da L-093 com presença integral. A1 dá **680/40** de trabalhado/atraso. A4 dá **600/120** de trabalhado/antecipada. A6 e A7 dão **730/0** e **731/11** de trabalhado/HE, com 60 min na intra. No B-I27f, a flag desligada dá **1.440 − 60 = 1.380** e **1.440 − 30 − 60 = 1.350** trabalhados. A saída permanece ancorada no dia seguinte, com antecipada zero. Reproduzi essas contas em memória pelo motor e pela releitura. `app/ponto/tests/test_o280_bateria_da_lei.py:1199` · `app/ponto/tests/test_o280_bateria_da_lei.py:4110` · `app/ponto/tests/test_o280_bateria_da_lei.py:5392` · `app/ponto/tests/test_o280_bateria_da_lei.py:5430` · `app/ponto/tests/test_o280_bateria_da_lei.py:5450`

### 4. P17 e C9 nas três portas

**Regra.** A L-020 preserva a célula sem bordas. O C9 confronta o vão com o teto do dia julgado. `None` na porta direta consulta o template. `{}` e mapa que só declara o dia seguinte deixam o dia julgado sem bordas. Com vínculo e dia previsto sem célula, as três portas recebem os marcos desse dia. `app/docs/LEIS.md:71` · `app/docs/LEIS.md:116` · `app/ponto/turnos.py:1220` · `app/ponto/turnos.py:1580`

**Causa de teste e cura.** Atualizei os gabaritos de P17. O par mantém **540 min**. O C9 de **540 contra 480** aparece quando há bordas do próprio dia. Conferi mensal, motor e lista, incluindo o mapa das PKs. A lista de teto lê o carimbo do turno. `app/ponto/tests/test_par_pelo_turno_p17.py:26` · `app/ponto/tests/test_par_pelo_turno_p17.py:42` · `app/ponto/tests/test_par_pelo_turno_p17.py:79` · `app/ponto/services/teto_na_lista.py:53`

### 5. Retratação, mudança de dono, feriado e selo do Partido

- **Retratação e mudança de dono.** A leitura do evento usa os dias julgados e agenda a união das competências. Em `f4p_retratar_duas_copias`, o `ImportError` era absorvido antes do `on_commit`. Completar `FolgaDia` restaurou a prova de um agendamento e do primeiro carimbo. Em `r5b_mudanca_do_dono`, os marcos e a previsão ausentes do dublê também impediam julgar a véspera. O dublê completo fez voltar a prova das duas competências. `app/docs/LEIS.md:117` · `app/ponto/registro_batida.py:244` · `app/ponto/registro_batida.py:254` · `app/ponto/tests/test_juiz_unico_eventos.py:279` · `app/ponto/tests/test_juiz_unico_eventos.py:803` · `app/ponto/tests/test_juiz_unico_eventos.py:874`
- **Virada de vínculo.** Com dublês fiéis, apareceu a causa de produção. O mapa compartilhado fazia o pareamento de um vínculo usar a previsão gerada pelo vizinho. A cura entrega os marcos previstos sem célula somente ao segmento que os declarou. O DNA histórico segue compartilhado. O histórico singular, o lote e o julgamento anterior/posterior do evento leem esse pareamento. `app/ponto/turnos.py:2028` · `app/ponto/turnos.py:2070` · `app/ponto/turnos.py:3353` · `app/ponto/turnos.py:3378`
- **Feriado 6x1.** Pela L-032 e L-097, **600 − 60 = 540 min**, ou **9 h de HE100 de feriado**. A duração sem horário deixa a faixa noturna de **22:00–07:00** com **9 h de HE100 noturna** e **540 ÷ 52,5 = 10,29 h noturnas legais** pela L-035. A divergência era do gabarito de 10 h. Reproduzi os números pela partição e pela dobra em memória. O teste cobra o mensal e as duas lavras. `app/docs/LEIS.md:80` · `app/docs/LEIS.md:83` · `app/docs/LEIS.md:115` · `app/ponto/calculador/regras.py:410` · `app/ponto/services/fechamento.py:1214` · `app/ponto/tests/test_feriado_um_juiz_porta.py:363`
- **Selo do Partido.** Pela L-032 e L-085, a p36 levou ao publicador o par de pausa reconhecido pelo juiz, o vão sem gozo e o dia julgado, inclusive após a meia-noite. No C9, passou a aplicar o desconto devolvido pelo publicador. Revisei esse delta antes de regravar o hash de `MotorTurnoPartido` de `b13937c0…` para `d4fa6907…`. O hash de `MotorTurnoPartidoNoturno` conferiu com o anterior. Os consumidores são a releitura e a lavra do período publicado. `app/ponto/motor_calculo_v2.py:3330` · `app/ponto/motor_calculo_v2.py:3419` · `app/ponto/tests/test_ramo2b_c2u_escopo.py:73` · `app/ponto/calculador/periodo.py:746` · `app/ponto/services/dia_pago.py:217`

### Mutantes aplicáveis na raiz da cópia

Os dois patches passaram em `git apply --check`. O primeiro reproduziu cinco falhas de asserção de eventos, incluindo perda da dupla reivindicação e de uma competência na exclusão. O segundo fez os quatro subcasos com flag desligada receberem **15** em vez de **0**. O corpo da p36 também reproduziu os quatro REDs de P18, com **30** em vez de **0**. `app/ponto/tests/test_juiz_unico_eventos.py:296` · `app/ponto/tests/test_juiz_unico_eventos.py:439` · `app/ponto/tests/test_par_pelo_turno_p36.py:93` · `app/ponto/tests/test_par_pelo_turno_p18.py:15`

**Previsão atravessa a vigência vizinha.** `app/ponto/turnos.py:2070`

```diff
--- a/app/ponto/turnos.py
+++ b/app/ponto/turnos.py
@@ -2069,3 +2069,4 @@
             # O DNA histórico é compartilhado. A previsão sem célula pertence a este segmento.
-            _mpd_seg = marcos | previstos
+            _mpd_seg = marcos | {dia: bordas for *_, previsao in segmentos
+                                 for dia, bordas in previsao.items()}
         # o segmento recebe a mesma alimentacao do caminho de antes: papel meio-alimentado seria
```

**Batida passa a autorizar indenização.** `app/ponto/motor_calculo_v2.py:2157`

```diff
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -2155,5 +2155,5 @@
             if suprimido > TOLERANCIA_INTRA_MIN:
                 periodo.intra_suprimida = suprimido
-                if indenizavel is True:
+                if indenizavel is True or pausa_batida:
                     periodo.minutos_intrajornada_indenizada = suprimido
                     periodo.alertas.append(
```

O vermelho reservado é o do DSR. Pelo anexo p36, o teste cobra **2 h**, a implementação entrega **4 h**, e o previsto consumido uma vez por jornada daria **6 h**. Conferi que a asserção e o corpo de `Motor12x36.calcular_periodo` são idênticos aos da base. `app/ponto/tests/test_ramo2_heranca_vao.py:515` · `app/ponto/motor_calculo_v2.py:3274` · `app/docs/LEIS.md:117`

_12756 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
