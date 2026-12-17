# CODEX-ESTADO

> Ultima resposta processada: **17/12/2026 14:21** · publicado em **17/12/2026 14:21** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 17/12 14:21 · sessao 4cb51b2449f3 · A4-HISTORICO-UMA-ESPERA · verificador · origem=Code

RESUMO: bloqueia 1 | fila 7 | proximo: refazer o RED da colagem antiga com falha na frase | onde: app/ponto/tests/test_a4_palavra_espera_da_ausencia.py:116

A c2 removeu a frase padrão órfã apontada em x_5. `PENDENTE` sem `espera` agora levanta `ValueError`, e o teste antigo que exigia a frase padrão deu lugar a um teste desse contrato. As duas chamadas de produção que podem montar uma palavra `PENDENTE` passam a espera. O bloqueio desta volta é a prova do RED da colagem antiga. `app/ponto/services/dia_decidido.py:259–267,476–479,669–674` · `app/ponto/tests/test_a4_palavra_espera_da_ausencia.py:58–64`

## BLOQUEIO

**M1 não demonstra a regressão de texto.** O anexo x_9 registra 147 `ERROR` em m1. A colagem da base chamava o compositor sem `espera`, o que, com a guarda da c2, levanta antes de devolver o rótulo. O RED precisa chegar à comparação entre a frase antiga e a nova na matriz, no drawer e na prévia e CSV. O RED de x_5 era da c1. `x_9_red.txt:2` · `app/ponto/services/dia_decidido.py:265–267,669–674` · `app/ponto/tests/test_a4_palavra_espera_da_ausencia.py:116` · `app/ponto/tests/test_drawer_ausencia_no_molde.py:146–149` · `app/relatorios/tests/test_atestados_lote_tela.py:182–192`

## Censo e comportamento

- **Quatro chamadas de produção.** `do_dia` recebe do espelho um pedido filtrado por `ABERTAS` e passa `ESPERA[status]`. O histórico usa `veredito_do_lancamento` e passa o texto de `ESPERA` ou de `get_status_display()`. As outras chamadas, no fim de `do_dia` e em `rotulo_de`, recebem vereditos que excluem `PENDENTE`. O parâmetro continua com um significado, o texto da espera do pedido aberto. O `None` default permite omitir o argumento nos outros vereditos. Nenhum outro órfão apareceu nos pontos tocados. `app/ponto/services/espelho.py:314–332,900–907` · `app/ponto/services/ausencia.py:1030` · `app/ponto/services/dia_decidido.py:217–218,398–431,476–494,498–540,551–556,669–674`
- **Escrita e leitura do rótulo.** `cartao_do_dia` escreve o rótulo inicial e `linha_do_tempo` o substitui para abertos com a mesma composição do dia. O drawer imprime o rótulo na linha e o passa com `escapejs` ao lightbox, que usa `textContent`. A prévia imprime a frase na tabela e em “Documentos faltando”. O CSV escreve a frase em `situacao` e o código em `status`. O PDF do espelho lê `palavra_dia` pronta. A rota de lote oferece HTML, CSV e ZIP. Leitor de e-mail ou consumidor externo do CSV [nao verificado]. `app/ponto/services/dia_decidido.py:571–578,669–674` · `app/ponto/views.py:2103–2125` · `app/templates/ponto/partials/painel_ausencia.html:198,228` · `app/templates/core/_drawer_generico.html:46–67` · `app/templates/relatorios/atestados_lote.html:79–94` · `app/ponto/services/atestados_lote.py:118–131` · `app/relatorios/pdf_espelho.py:625–627` · `app/relatorios/views.py:378–398`
- **Nenhum leitor interno encontrado depende de `Tipo (espera)`.** A busca da lista mira as linhas da tabela de ausências. Os filtros leem datas, tipo e status. Cor e resumo usam o veredito. Filhas são excluídas por `documento_referencia`, e o ZIP resolve colisões pelo nome de arquivo. O selo antigo exigia a presença de `aguardando`, sem depender dos parênteses. As contagens saem das mesmas linhas renderizadas, conforme L1. A c2 usa o compositor existente e mantém separados rótulo, status e veredito. `app/templates/ponto/ausencias.html:97–100` · `app/ponto/services/atestados_lote.py:57–84,145–155` · `app/ponto/services/dia_decidido.py:646–652,669–674,689–703` · `app/ponto/tests/test_linha_do_tempo.py:86–93` · `app/docs/LEIS-UI.md:12–25`
- **Matriz e estados fechados.** São 136 combinações dos 17 tipos do catálogo congelado, dois estados, com e sem anexo, zero e 90 minutos. A frase usa o nome de apresentação seguido de uma espera. O caso cadastrado `Exame (tr.)` preserva o parêntese. Os dois estados abertos reais da árvore constam no mapa. Ao esvaziá-lo, o teste prova que o histórico usa o texto devolvido pelo modelo. Aprovada e rejeitada seguem pelo cartão original, com o mesmo texto e a mesma cor da base. Catálogo vigente e dados reais de produção [nao verificado]. `app/ponto/catalogo/ausencias.py:87–105,161–175` · `app/ponto/services/ausencia.py:1030` · `app/ponto/services/dia_decidido.py:146–149,498–540,669–674` · `app/ponto/tests/test_a4_palavra_espera_da_ausencia.py:110–166`

## Testes e limites da prova [nao verificado]

- **M2 a M5.** As falhas listadas em x_9 atingem as asserções esperadas para mapa copiado, mesma frase nos dois estados, corte no parêntese e alteração da rejeitada. **N02 e N03** falham no teste que exige `ValueError` sem espera. **N04** também registra 147 `ERROR`. Para a mutação que omite `espera`, o erro é coerente com a guarda, mas o anexo resumido não traz o traceback para confirmar a causa de cada erro [nao verificado]. `app/ponto/tests/test_a4_palavra_espera_da_ausencia.py:62–64,110–166` · `app/ponto/services/dia_decidido.py:265–267,673–674`
- **Os dublês limitam o alcance da matriz.** Ela fixa o catálogo, a consulta e `tipo_real`. O drawer usa rota e ORM reais, com storage em memória e um cabeçalho PNG suficiente para a identificação do tipo. Isso cobra o HTML e o título do lightbox. A entrega do arquivo, sua decodificação no navegador e o storage de produção ficam [nao verificado]. O lote usa ORM real e lê o CSV da resposta. As antigas asserções de cardinalidade, veredito, data e resumo têm equivalentes ou cobertura mais forte. A expectativa da frase padrão foi retirada de propósito e substituída pela do erro. `app/ponto/tests/test_a4_palavra_espera_da_ausencia.py:62–64,88–123` · `app/ponto/tests/test_drawer_ausencia_no_molde.py:116–149` · `app/ponto/models.py:859–868` · `app/ponto/views.py:2207–2224` · `app/relatorios/tests/test_atestados_lote_tela.py:155–192`

## FILA

1. O catálogo já encurta nomes e usa `Licença` tanto para maternidade quanto para paternidade. `app/ponto/catalogo/ausencias.py:129–175`
2. O botão do rodapé usa o partial da L9, mas abre um histórico anual em HTML com consulta própria, só de aprovadas. O teste do drawer cobra a URL e `hx-btn`. `app/templates/ponto/partials/painel_ausencia.html:258` · `app/ponto/views.py:3091–3106,3145` · `app/ponto/tests/test_drawer_ausencia_no_molde.py:137–139`
3. O rodapé de decisão ainda escreve “Aguardando o documento” no template, fora do mapa da espera, ponto anterior de L7. `app/templates/ponto/partials/painel_ausencia.html:322,341` · `app/ponto/models.py:736–745` · `app/docs/LEIS-UI.md:77–80`
4. O push ao DP ainda diz “Aguarda validacao do DP.” mesmo quando o chamado recém-criado registra que falta o documento. `app/ponto/services/ausencia.py:923–946` · `app/ponto/views.py:2773–2784`
5. O alerta do histórico anual ainda imprime emoji, ponto anterior de L10. `app/templates/ponto/historico_atestados.html:10–14` · `app/docs/LEIS-UI.md:120–122`
6. O dia exige a chave em `ESPERA`, enquanto o histórico tem fallback. Os dois estados atuais estão no mapa. `app/ponto/services/dia_decidido.py:146–149,479,674` · `app/ponto/services/ausencia.py:1030`
7. O aviso de reversão monta a espera à mão e pode dizer “o anexo ja esta la” ao devolver ao DP uma ausência sem anexo de um tipo que dispensa documento. A confirmação de envio também tem frases próprias. `app/ponto/views.py:2792–2794,2828–2832` · `app/ponto/services/ausencia.py:1055–1062,1499`

Os quatro blobs conferem com o diff anexado. A cópia é um export sem metadados Git, então a identidade do commit completo fica [nao verificado]. O anexo x_9 relata 125 testes verdes na candidata. A execução independente e a contagem de produção ficam [nao verificado]. `bin/codex_pergunta.sh:860–866` · `x_9_red.txt:1`

## 17/12 14:19 · sessao 30b3447400dd · ESMERIL-DA-FABRICA · verificador · origem=Code

RESUMO: bloqueia 5 | fila 5 | proximo: fechar as entradas de sombra e corrigir os vereditos da matriz | onde: bin/codex_runner_compara.py:492

O anexo registra **40 iguais, sete `NAO COBERTO` e 13 controles declarados mortos no RED**. O laudo abaixo é de leitura. A identidade Git da cópia no hash pedido, a execução dos selos e o estado do vivo ficam [nao verificado]. `x_7_matriz.txt:2–4`

## BLOQUEIO

1. **As entradas internas ainda podem executar código real.** No fluxo nominal, o `PATH` da fixture tem o `codex` falso na frente, o comparador comprova a resolução antes de rodar o wrapper e o titular toma vaga no repositório descartável. Na entrada direta, `--runner` carrega o Python indicado e aceita `fakebin/codex` pelo caminho. `rodar()` aceita qualquer executável regular dentro da pasta e o lança com as permissões do processo. Os argumentos de sandbox só têm efeito se o executável os aplicar. A CLI pública do runner, sem estado preparado nem executor, recusa antes desse ponto. `bin/codex_runner_compara.py:200–209`, `:261–275`, `:312–326`, `:492–504`, `bin/codex_runner.py:369–389`, `:409–420`, `bin/codex_pergunta.sh:671–695`

2. **A proteção de caminho ainda deixa uma janela de escrita fora da cópia.** A checagem barra symlink estático para a raiz principal identificada e arquivo regular já com hardlink. Depois dela, o replay reabre a trilha em append pelo nome e o runner abre JSONL e stderr pelos caminhos originais. Um ancestral trocado entre checagem e abertura pode redirecionar a escrita. `limite.log` tem defesa mais forte por descritor, `O_NOFOLLOW` e contagem de links, mas o diretório ainda é aberto pelo caminho. Com `SIGKILL` no comparador, a limpeza da pasta temporária pode ficar pendente. O timeout de `rodar()` também carece da garantia de encerramento do grupo que o titular usa ao receber EOF. O anexo registra que `vagas.log` cresceu duas linhas e que `bin` vivo ficou igual. O caminho do log e a autoria dessas linhas ficam [nao verificado]. `bin/codex_runner.py:120–149`, `:295–311`, `:371–393`, `bin/codex_runner_compara.py:286–306`, `:521`, `bin/codex_admissao.py:139–163`, `x_7_matriz.txt:6`

3. **Fora do Git, `DIVERGENTE rc 1` atribui ao runner uma decisão que ele não tomou.** A recusa `ARVORE_VIVA_INDETERMINADA` é correta. Ela ocorre na preparação do runner, antes das guardas, e chega ao comparador como mero retorno do subprocesso. O resultado certo para os 40 pares é `NAO EXECUTADO`, com rc global `3`. Vale fechar no pré-check. Se o wrapper já rodou os sete casos exclusivos dele, esses sete podem conservar `NAO COBERTO`. `bin/codex_runner.py:105–118`, `:344–351`, `bin/codex_runner_compara.py:446–452`, `:525–559`, `x_7_matriz.txt:12–20`

4. **O RED de isolamento depende do chamador e pode contar a falha errada como morte.** `replay_vivo()` chama o replay no próprio processo. Ao retirar a guarda do destino, o mutante passa a consultar o pai do comparador, que pode ser `timeout`. O RED conta qualquer perda do texto esperado como morte. Se a execução avançar até um erro de fixture, a exceção do controle pode escapar e derrubar o resumo inteiro. Rode o controle com pai e fixture próprios e exija o efeito previsto, com verificação do destino descartável. O controle de `LOGD` também precisa chegar a uma tentativa de escrita com executor preparado. Hoje entrega pergunta ausente e nenhum executor. `bin/codex_runner_compara.py:286–302`, `:705–713`, `:805–832`, `:546–559`, `bin/codex_runner.py:173–179`, `:369–370`

5. **A matriz pode dizer `IGUAL` com artefato indevido.** `ler()` devolve `None` para diretório, FIFO e symlink pendente, assim como para caminho ausente. Um runner que deixe um diretório em `exec.jsonl` após uma recusa ainda satisfaz a checagem de ausência. Compare existência e tipo antes de comparar bytes. Preserve a distinção para o diretório de `limite.log` plantado de propósito no caso de falha de abertura. `bin/codex_runner_compara.py:245–250`, `:329–330`, `:373–376`, `:470–477`

## Os cinco bloqueios da volta 1

| Volta 1 | Situação na r2 |
|---|---|
| 1. Oráculo recortado, topologia e `final/` | **Curado para os casos citados.** A fixture copia o wrapper byte a byte, relê a cópia e roda o arquivo inteiro com Bash. A topologia sem sítio e a saída em `final/` aparecem como `NAO COBERTO`. `bin/codex_runner_compara.py:96–99`, `:218–221`, `:409–437`, `:484–489` |
| 2. Estado, promoção, fecho e marcador | **Curado para os casos citados.** O titular é o real da cópia. Promoção falha, inventário, zero bruto e falha de `.rc` têm veredito próprio do wrapper. O marcador, quando esperado, é único e o último do stderr. A comparação de artefatos ainda tem o bloqueio 5. `bin/codex_runner_compara.py:100–108`, `:222–223`, `:338–346`, `:355–397`, `bin/codex_pergunta.sh:691–704`, `:1071–1085` |
| 3. Locale e NUL | **Curado nos casos exercitados.** A matriz fornece `C` e `C.UTF-8` aos dois lados. O runner corta a mensagem em bytes e retira NUL como a substituição de comando do Bash. `bin/codex_runner_compara.py:93–112`, `:200–202`, `bin/codex_runner.py:275–283`, `bin/codex_pergunta.sh:1148–1154` |
| 4. Temporário no `bin/` vivo | **Curado no caminho nominal.** O comparador confere o próprio caminho antes de criar o temporário sob `--pasta`. A garantia contra troca de caminho e morte no meio segue no bloqueio 2. `bin/codex_runner_compara.py:513–524`, `bin/codex_runner.py:102–149` |
| 5. Entradas injetadas fora da cópia | **Parcial.** `--replay`, `--runner` e `rodar()` ganharam checagens de destino. A identidade do código executado e o vínculo entre checagem e escrita continuam abertos. `bin/codex_runner_compara.py:279–326`, `:492–504`, `bin/codex_runner.py:344–393` |

## FILA

1. **Delimitar a prova da fixture.** O titular, o raspador e o mascarador vêm da cópia. A fixture provisiona vagas livres com `N=1`, força o censo a aceitar, fornece nomes e envelope sintéticos, fixa uma CPU e o relógio e fornece saúde `200`. O `mv` delega ao real, salvo na falha de `.rc` injetada. O vivo pode recusar no censo, na vaga, no portão ou na montagem do dado antes do mesmo executor. O relógio fixo também impede medir o vencimento da espera por slot. O `124` da matriz é injetado, e a execução do runner tem um teto externo de 10 s. `IGUAL` vale para as guardas 1 e 2 sob esse estado. Nos sete casos marcados o runner nem roda e o veredito é `NAO COBERTO`. Nos demais, há subprocesso do runner mesmo nas recusas com zero chamadas ao executor. O prompt copiado do wrapper prova o repasse de stdin. Ele deixa a resolução, raspagem e montagem para a guarda 3. `bin/codex_runner_compara.py:144–164`, `:183–184`, `:217–244`, `:409–458`, `:484–489`, `bin/codex_pergunta.sh:664–735`, `:872–884`, `:933–959`, `bin/codex_runner.py:387–389`

2. **Fechar o contrato de saída do runner.** Com o wrapper atual, a ajuda automática foi retirada, `LIMITE` vale 75 e o zero bruto vira recusa `3` antes de qualquer fecho. A fonte fornecida ainda pode declarar `LIMITE=256`. Com quota, a API devolve `256` e a porta interna pode terminar com status de processo `0`. Valide o intervalo do status na fonte. O stderr do executor também é repassado literalmente e pode conter uma linha com aparência de sucesso. `bin/codex_pergunta.sh:108`, `bin/codex_runner.py:35–37`, `:322–330`, `:394–424`, `bin/codex_runner_compara.py:501–504`, `:865–866`

3. **Selos.** A leitura estática dos selos conferidos não aponta vermelho pela inclusão dos dois `.py`. Os censos `#G` e `#V` leem fontes nomeadas. O `JUIZ-FECHADA` confere 12 caminhos e os selos que os citam. As varreduras de `bin/*.py` procuram cortes no topo do `RELATO` ou uma âncora específica. Resultado executado [nao verificado]. `bin/tests/test_codex_pergunta.sh:1533–1534`, `bin/tests/test_codex_n_vagas.sh:1368–1372`, `bin/tests/test_wrapper2_lista_fechada.sh:25–45`, `bin/tests/test_parei_estaciona_so_a_obra.sh:426–459`, `bin/tests/test_vigia_arvore_delega_no_relato.sh:29`, `:65–72`

4. **Enxugar o comparador.** Grave em `caso.json` só os cinco campos que o replay consome. Concentre as asserções detalhadas de `.id`, `.rc` e vínculo com `ini/fim` nos casos que provam essas fases. Emita o diff unificado sob demanda e preserve os patches na entrega. Preserve também a prova do falso, a contagem de chamadas, o argv, os bytes e tipos dos artefatos, a ordem do marcador e o efeito específico de cada RED. `bin/codex_runner_compara.py:234`, `:292–309`, `:355–397`, `:447–477`, `:678–682`, `:823–861`

5. **Próxima fatia — guarda 3, em cópia e sombra.** Resolver pergunta e anexos uma vez e montar o prompt de cada lado com os mesmos insumos iniciais, nomes sintéticos e envelope local de um argumento. Medir separadamente a pergunta raspada no `ini` e o dado raspado no prompt. `bin/codex_pergunta.sh:123–126`, `:162–165`, `:832–913`  
   **CENSO FECHADO.** Leitores dos insumos: censo, projeção e revalidação da vaga, raspagem do `ini`, agregador e stdin do executor. Escritores: wrapper para `q.txt`, `ini`, bruto, recorte e `CAB`, e raspador para `SESSAO.md`. `bin/codex_pergunta.sh:422–433`, `:669`, `:841–858`, `:873–913`, `:1074–1089`, `bin/raspar_publico.py:19–40`  
   **RED.** Comparar bytes, ordem e argv. Cobrir troca de symlink após resolução, lista inválida, envelope que falha, UTF-8 inválido, NUL e 299.999, 300.000 e 300.001 bytes após raspar, inclusive corte multibyte. Exigir zero chamadas nas recusas e um efeito específico por mutante. Sem pouso. Troca do wrapper só com aval do Ronald. `bin/codex_pergunta.sh:124–126`, `:551`, `:873–913`, `bin/raspar_publico.py:25–40`, `x_6_aval.txt:1`

## 17/12 14:14 · sessao 6731d50b8229 · BO-[nome]-DESTRAVA · construtor · origem=Code

RESUMO: verde | proximo: certificação pelo Code e pelo Opus verificador | onde: app/folha/tests/test_bo_deise_destrava.py:303

A gaveta orienta a definir a folga do mês civil da data. Quem tem acesso recebe o botão do Plano de Folgas. Quem precisa encaminhar recebe a instrução na própria data. `app/folha/retrato_folha.py:1061` `app/folha/tests/test_bo_deise_destrava.py:243` `app/folha/tests/test_bo_deise_destrava.py:268`

| Decisão | Alteração e leitores | O que ficou vermelho na base |
|---|---|---|
| Tranca | A lavra consulta `dias_trancados` em lote e consulta `competencia_entregue`. A gaveta revalida pelo C19 e mostra **Competência trancada** sem botão quando a tranca é posterior. O comando de lavra e a sonda passam por esses caminhos. `app/folha/fora_da_folha.py:224` `app/folha/portas_retencao.py:264` `app/folha/retrato_folha.py:1061` `app/folha/management/commands/lavrar_retrato_folha.py:65` `app/folha/management/commands/sondar_botoes_do_retrato.py:69` | A chave era gravada em dia trancado ou competência exportada. O botão sobrevivia à tranca posterior. `app/folha/tests/test_bo_deise_destrava.py:303` `app/folha/tests/test_bo_deise_destrava.py:309` `app/folha/tests/test_bo_deise_destrava.py:314` |
| Linha mista | O resumo conserva **Validar no fio** uma vez. A data com plano ou encaminhamento sai de **Sem porta**, inclusive ao abrir uma foto antiga que gravou os dois. No caso de duas datas, a sonda contou dois estados. `app/folha/retrato_folha.py:987` `app/folha/retrato_folha.py:1129` `app/folha/fora_da_folha.py:274` `app/templates/folha/_retrato_o_que_fazer.html:47` `app/folha/tests/test_bo_deise_destrava.py:324` | O resumo omitia o rótulo de validação e a foto marcava a data da folga como **Sem porta**. `app/folha/tests/test_bo_deise_destrava.py:277` `app/folha/tests/test_bo_deise_destrava.py:324` |
| LIMBO | A lavra grava a classificação e o destino do Plano. A consulta de pai saiu desse caminho. O Beco continua lendo `pais_limbo_vivos`. `app/escala/services/cadastro_realidade.py:213` `app/folha/portas_retencao.py:249` `app/folha/portas_retencao.py:298` `app/escala/services/cadastro_realidade.py:561` | A lavra consultava o pai e gravava `limbo_id`. `app/folha/tests/test_bo_deise_destrava.py:243` `app/folha/tests/test_bo_deise_destrava.py:358` |
| Consultas | A carga lê `FolgaDia` uma vez por janela de meses civis completos. Na fonte em memória, houve uma chamada ao filtro para uma pessoa e uma para três. A janela iniciada em 30/10 viu a folga de 01/10. O juiz manteve a resposta avulsa e recebeu a carga pelo vínculo da data. Cartório, `supra_juiz` e `emitir_furo_retroativo` continuam usando a interface avulsa. `app/escala/alimentacao.py:83` `app/escala/services/cadastro_realidade.py:202` `app/escala/models.py:1380` `app/ponto/supra_juiz.py:162` `app/ponto/services/cartorio.py:1318` `app/ponto/management/commands/supra_juiz.py:150` `app/ponto/management/commands/emitir_furo_retroativo.py:68` | A base fazia duas consultas para dois pares vínculo/mês e três para três pessoas. O caso de janela parcial esperava o filtro por mês completo, e o juiz avulso ainda não aceitava `folgas`. `app/folha/tests/test_bo_deise_destrava.py:344` `app/folha/tests/test_bo_deise_destrava.py:365` `app/folha/tests/test_bo_deise_destrava.py:372` `app/folha/tests/test_bo_deise_destrava.py:389` |
| Dublê | Os selos OS6 e Retrato por motivo alimentam `_carga_do_cadastro`. O selo de retenção exige a chamada com a pessoa, a janela e `com_folgas=True`. `app/folha/tests/test_os6_botao_do_dia.py:19` `app/folha/tests/test_os6_fio_unico_sem_banco.py:153` `app/folha/tests/test_retrato_porta_pelo_motivo.py:138` | O dublê devolvia a resposta mensal inteira e o teste não via a chamada à carga. `app/folha/tests/test_os6_fio_unico_sem_banco.py:153` |

A rodada ampliada executou 181 testes, com 177 aprovados e quatro pulados. Na revisão final, os 43 focais passaram. Os casos selecionados falharam na base, e os 14 mutantes abaixo passaram em `git apply --check` e derrubaram suas asserções quando executados isoladamente em memória. `app/folha/tests/test_bo_deise_destrava.py:277` `app/folha/tests/test_os6_fio_unico_sem_banco.py:243`

O módulo que importa `django.template` ficou sem execução por falta dessa dependência. Suíte completa, SQL em banco e comportamento em produção [nao verificado]. `app/folha/tests/test_retrato_porta_pelo_motivo.py:19`

## Mutantes independentes

**1. Ignorar a tranca só na lavra.** `app/folha/tests/test_bo_deise_destrava.py:303`

```diff
--- a/app/folha/fora_da_folha.py
+++ b/app/folha/fora_da_folha.py
@@ -268,5 +268,5 @@
             dono_folga = donos_folga.get(cid, {}).get(d['data'])
             if com_motivos_por_dia:
-                if dono_folga is not None and (cid, d['data']) not in trancados:
+                if dono_folga is not None:
                     _publicacao['folga_do_mes'] = publicacao_da_folga_do_mes(dono_folga, empresa.pk, _data)
                 _motivos_por_dia.append({'data': _data, 'motivo': d['motivo']})
```

**2. Publicar em competência exportada.** `app/folha/tests/test_bo_deise_destrava.py:309`

```diff
--- a/app/folha/fora_da_folha.py
+++ b/app/folha/fora_da_folha.py
@@ -227,5 +227,5 @@
             from folha.export import competencia_entregue
 
-            if competencia_entregue(empresa.pk, mes, ano):
+            if False and competencia_entregue(empresa.pk, mes, ano):
                 donos_folga = {}
             else:
```

**3. Ignorar a tranca só na gaveta.** `app/folha/tests/test_bo_deise_destrava.py:314`

```diff
--- a/app/folha/portas_retencao.py
+++ b/app/folha/portas_retencao.py
@@ -281,7 +281,5 @@
                                     pode_abrir=pode_abrir, retidos=retidos)
     for dia, plano in planos.items():
-        if (tarefas[dia] or {}).get('razao') == 'competencia_trancada':
-            resultados[dia] = ((), 'sem_acao_exigivel', False)
-        elif pode_abrir(plano['tela']):
+        if pode_abrir(plano['tela']):
             resultados[dia] = ((plano,), 'com_botao', False)
         else:
```

**4. Retirar do resumo as portas das outras datas.** `app/folha/tests/test_bo_deise_destrava.py:277`

```diff
--- a/app/folha/retrato_folha.py
+++ b/app/folha/retrato_folha.py
@@ -1129,6 +1129,4 @@
     if folgas:
         rotulos = [DEFINIR_FOLGA_DO_MES]
-        rotulos.extend(porta['rotulo'] for porta in portas_visiveis or ()
-                       if not (porta['tela'] == 'plano_folgas' and porta.get('data') in folgas))
         if datas_de_resposta_gravadas(linha, folgas):
             rotulos.append(DESTRAVA['colab'])
```

**5. Repetir os rótulos no resumo.** `app/folha/tests/test_bo_deise_destrava.py:277`

```diff
--- a/app/folha/retrato_folha.py
+++ b/app/folha/retrato_folha.py
@@ -1133,5 +1133,5 @@
         if datas_de_resposta_gravadas(linha, folgas):
             rotulos.append(DESTRAVA['colab'])
-        _destrava = ' · '.join(dict.fromkeys(rotulos))
+        _destrava = ' · '.join(rotulos)
     elif portas_visiveis is not None:
         _destrava = texto_das_portas(portas_visiveis)
```

**6. Gravar “Sem porta” junto da orientação de folga.** `app/folha/tests/test_bo_deise_destrava.py:324`

```diff
--- a/app/folha/fora_da_folha.py
+++ b/app/folha/fora_da_folha.py
@@ -274,5 +274,5 @@
             if _f == 'nao_sei' and 'folga_do_mes' not in _publicacao:
                 _sem_leitura.append(_data)
-            if _f == 'nada' and 'folga_do_mes' not in _publicacao:
+            if _f == 'nada':
                 _sem_porta.append(_data)
             if _acao['acao']:
```

**7. Deixar “Sem porta” reaparecer ao ler uma foto antiga.** `app/folha/tests/test_bo_deise_destrava.py:324`

```diff
--- a/app/folha/retrato_folha.py
+++ b/app/folha/retrato_folha.py
@@ -987,11 +987,5 @@
 def linha_do_colab(retrato, colab_id):
     """A linha com os dias do colaborador na leitura do retrato gravado."""
-    from folha.portas_retencao import folgas_do_mes_gravadas
-
-    linha = linhas_por_colab_do_retrato(retrato).get(str(colab_id))
-    if linha is not None and (folgas := folgas_do_mes_gravadas(linha)):
-        return dict(linha, **{campo: [dia for dia in linha.get(campo) or () if dia not in folgas]
-                              for campo in ('dias_sem_porta', 'dias_sem_leitura')})
-    return linha
+    return linhas_por_colab_do_retrato(retrato).get(str(colab_id))
 
 
```

**8. Usar o primeiro vínculo em todas as datas.** `app/folha/tests/test_bo_deise_destrava.py:344`

```diff
--- a/app/ponto/supra_juiz.py
+++ b/app/ponto/supra_juiz.py
@@ -184,5 +184,5 @@
 
     def _f(data):
-        return _insumos_do_vinculo(vinculo_do_dia(colaborador_id, data, escalas, celulas=celulas), data, _cache,
+        return _insumos_do_vinculo(escalas[0] if escalas else None, data, _cache,
                                    celulas.get((colaborador_id, data)), julgar_vinculo, folgas=folgas)
     return _f
```

**9. Reusar a resposta de um mês em outro.** `app/folha/tests/test_bo_deise_destrava.py:344`

```diff
--- a/app/ponto/supra_juiz.py
+++ b/app/ponto/supra_juiz.py
@@ -220,5 +220,5 @@
                 'sem_vinculo_em_dia_de_trabalho': bool(celula is not None and celula.trabalha
                                                        and not julgar_vinculo(data, celula.ata).apos_demissao)}
-    k = (ec.pk, data.year, data.month)
+    k = ec.pk
     if k not in cache:
         argumento = {} if folgas is None else {'folgas': folgas}
```

**10. Voltar a consultar e gravar o pai LIMBO da pessoa.** `app/folha/tests/test_bo_deise_destrava.py:243` `app/folha/tests/test_bo_deise_destrava.py:358`

```diff
--- a/app/folha/fora_da_folha.py
+++ b/app/folha/fora_da_folha.py
@@ -270,4 +270,9 @@
                 if dono_folga is not None and (cid, d['data']) not in trancados:
                     _publicacao['folga_do_mes'] = publicacao_da_folga_do_mes(dono_folga, empresa.pk, _data)
+                    from chamados.services.limbo_folgas import pais_limbo_vivos
+
+                    pai = pais_limbo_vivos([cid]).get(cid)
+                    if pai is not None:
+                        _publicacao['folga_do_mes']['limbo_id'] = pai.pk
                 _motivos_por_dia.append({'data': _data, 'motivo': d['motivo']})
                 _publicacoes.append(_publicacao)
```

**11. Trocar a carga em lote pela consulta por par vínculo/mês.** `app/folha/tests/test_bo_deise_destrava.py:372`

```diff
--- a/app/escala/services/cadastro_realidade.py
+++ b/app/escala/services/cadastro_realidade.py
@@ -222,5 +222,5 @@
     ini = min(map(min, candidatas.values()))
     fim = max(map(max, candidatas.values()))
-    _, cadastro = _carga_do_cadastro({(ini, fim): candidatas.keys()}, colabs, com_folgas=True)
+    _, cadastro = _carga_do_cadastro({(ini, fim): candidatas.keys()}, colabs)
     folgas = {cid: [dia for dia in dias if cadastro[cid, ini](dia)['folga_nao_definida']]
               for cid, dias in candidatas.items()}
```

**12. Cortar da carga as folgas fora das datas candidatas.** `app/folha/tests/test_bo_deise_destrava.py:365`

```diff
--- a/app/escala/services/cadastro_realidade.py
+++ b/app/escala/services/cadastro_realidade.py
@@ -205,5 +205,6 @@
 
             vinculos = sorted({ec.pk for escalas in escs.values() for ec in escalas})
-            insumos['folgas'] = folgas_do_periodo(vinculos, ini, fim)
+            insumos['folgas'] = {pk: frozenset(d for d in dias if ini <= d <= fim)
+                                 for pk, dias in folgas_do_periodo(vinculos, ini, fim).items()}
         for cid in cids:
             cad[(cid, ini)] = cadastro_do_dia(col[cid], escs.get(cid, []), celulas, **insumos)
```

**13. Fazer o juiz aceitar qualquer folga do vínculo, independentemente do mês e ano.** `app/folha/tests/test_bo_deise_destrava.py:389`

```diff
--- a/app/escala/models.py
+++ b/app/escala/models.py
@@ -1390,6 +1390,5 @@
             return False
         if folgas is not None:
-            return not any(d.year == data.year and d.month == data.month
-                           for d in folgas.get(self.pk, ()))
+            return not folgas.get(self.pk)
         return not FolgaDia.objects.filter(
             escala_colaborador=self, data__year=data.year, data__month=data.month).exists()
```

**14. Voltar a dublar a resposta mensal inteira.** `app/folha/tests/test_os6_fio_unico_sem_banco.py:153`

```diff
--- a/app/folha/tests/test_os6_botao_do_dia.py
+++ b/app/folha/tests/test_os6_botao_do_dia.py
@@ -18,11 +18,5 @@
 
 def cadastro_com_folga_definida():
-    def carga(por_jan, colabs, *, com_folgas=False):
-        def ler_dia(data):
-            return {'folga_nao_definida': False}
-
-        return {}, {(cid, ini): ler_dia for (ini, _), cids in por_jan.items() for cid in cids}
-
-    return patch('escala.services.cadastro_realidade._carga_do_cadastro', side_effect=carga)
+    return patch('escala.services.cadastro_realidade.folgas_indefinidas_do_mes', return_value={})
 
 
```

## 17/12 14:12 · sessao 407a3152c2c4 · CAL-RODAPE-E-PDF-SEM-CERTIDAO · verificador · origem=Code

RESUMO: achado | bloqueia 0 | fila 2 | proximo: testar a associação entre data, estado e rótulo no PDF | onde: app/relatorios/tests/test_furos_pdf_vocabulario.py:155

## BLOQUEIO

**O bloqueio da c1 foi curado no ponto em que o rótulo se perdia.** A view agora leva o estado e o `status_rotulo` da mesma data para `semanas_calendario`. O PDF pinta a célula pelo estado e imprime o rótulo inteiro, com escape, uma vez por par distinto. A legenda segue a ordem do vocabulário e depois a ordem alfabética dos rótulos de cada estado. A mudança fica na apresentação. `app/relatorios/views.py:1604` · `app/relatorios/views.py:1613` · `app/relatorios/furos.py:199` · `app/relatorios/furos_pdf.py:60` · `app/relatorios/furos_pdf.py:89` · `app/relatorios/furos_pdf.py:105`

| Caso da c1 | Origem do texto que chega à legenda |
|---|---|
| Isento sem batida | A lavra retorna `ok` com “isento de ponto”. A porta grava o par e o D4 lê o rótulo lavrado. `app/ponto/status_dia.py:52` · `app/ponto/status_dia.py:94` · `app/ponto/status_dia.py:147` · `app/ponto/portas/celula.py:1192` · `app/ponto/portas/celula.py:1199` · `app/ponto/status_dia.py:287` |
| Dia em andamento com saída | O D4 retorna `aberto` com “Dia em andamento: as batidas do dia tem saida, e o dia ainda nao encerrou” quando há batida, o dia segue em curso e o ramo de turno vivo já foi descartado. `app/ponto/status_dia.py:56` · `app/ponto/status_dia.py:280` · `app/ponto/status_dia.py:283` |
| Próprio dia de trabalho, antes do fim e sem batida | O D4 retorna `previsto` com “Dia ainda nao encerrado, sem batida”. A condição `data <= hoje` escolhe essa frase no ramo `previsto`. `app/ponto/status_dia.py:61` · `app/ponto/status_dia.py:314` · `app/ponto/status_dia.py:319` |

Nos três casos, o calendário lê o D4 para a janela inteira e publica `status` e `status_rotulo` no dia. O dataset entrega esse calendário em `card['cal']`, e a view encaminha o par à legenda. `app/colaboradores/services/calendario.py:716` · `app/colaboradores/services/calendario.py:779` · `app/colaboradores/services/calendario.py:841` · `app/relatorios/furos.py:184` · `app/relatorios/views.py:1613` · `app/relatorios/furos_pdf.py:108`

**Dias sem par.** Todo dia retornado pelo calendário tem as duas chaves. O D4 resolve lavra vazia pelos ramos de relógio, natureza ou disponibilidade, e usa o rótulo do vocabulário quando só o rótulo lavrado está vazio. Se uma data faltar no mapa, o PDF imprime o número sem a cor de estado e sem item de legenda. O preenchimento fora do intervalo fica em branco. Se faltar uma chave em um dia entregue à view, a indexação levanta `KeyError` antes do PDF. Dados lavrados fora do contrato em produção [nao verificado]. `app/ponto/status_dia.py:195` · `app/ponto/status_dia.py:287` · `app/ponto/status_dia.py:291` · `app/ponto/status_dia.py:308` · `app/colaboradores/services/calendario.py:841` · `app/relatorios/views.py:1613` · `app/relatorios/furos.py:194` · `app/relatorios/furos_pdf.py:57` · `app/relatorios/furos_pdf.py:94`

**Leitores de `semanas`.** Os dois leitores desse cartão na árvore são a grade e a legenda do PDF. O teste direto já fabrica a nova tupla, e o teste da rota passa pela view. O HTML inclui a grade com `card.cal.dias` e `card.cal.resumo`. O espelho individual e a gestão de HE produzem suas próprias `semanas`. A busca na cópia encontrou a rota de furos como única chamada de produção ao gerador. `app/relatorios/furos_pdf.py:54` · `app/relatorios/furos_pdf.py:92` · `app/relatorios/tests/test_furos_pdf_vocabulario.py:31` · `app/relatorios/tests/test_furos_pdf_vocabulario.py:151` · `app/templates/relatorios/furos.html:44` · `app/ponto/views.py:203` · `app/ponto/services/gestao_he.py:328` · `app/relatorios/views.py:1625`

**Tamanho da legenda.** Os escritores da árvore produzem até **14 pares distintos**, com **743 caracteres** ao juntar todos, incluindo título e separadores. São 11 rótulos do vocabulário e três variantes fixas. Feriado vira `folga`, e o tipo de ausência escolhe entre `falta` e `ausencia`. O calendário guarda o texto do chip de ausência e o indicador de feriado em campos próprios. Esses dados podem variar por dia sem multiplicar os itens da legenda. O D4 também aceita texto já gravado na célula, cujo conteúdo em produção fica [nao verificado]. No anexo, o caso de 11 itens e dois cartões coube em uma página. A legenda usa 7 pt com entrelinha de 9 pt. A legibilidade impressa e a paginação com os 14 itens ficam [nao verificado]. `app/ponto/status_dia.py:30` · `app/ponto/status_dia.py:52` · `app/ponto/status_dia.py:56` · `app/ponto/status_dia.py:61` · `app/ponto/status_dia.py:289` · `app/ponto/status_dia.py:310` · `app/colaboradores/services/calendario.py:783` · `app/colaboradores/services/calendario.py:865` · `app/relatorios/furos_pdf.py:105` · `app/relatorios/tests/test_furos_pdf_vocabulario.py:113` · `x_9_red.txt:1`

## RED e mutantes

O anexo registra **258 testes verdes** na candidata e falha nos cinco mutantes. Os nomes das falhas batem com as asserções abaixo. Os valores dos tracebacks e o RED contra a base inteira ficam [nao verificado]. `x_9_red.txt:1` · `x_9_red.txt:2` · `x_9_red.txt:7` · `x_9_red.txt:9` · `x_9_red.txt:12` · `x_9_red.txt:14` [nao verificado]

| Mutante | O que a falha cobre |
|---|---|
| Rótulo genérico | A rota acusa a troca das três frases. Os testes de ordem e de 11 estados também cobram texto específico. O teste de cor perde os textos de ausência que procura. `x_9_red.txt:2` · `app/relatorios/tests/test_furos_pdf_vocabulario.py:88` · `app/relatorios/tests/test_furos_pdf_vocabulario.py:101` · `app/relatorios/tests/test_furos_pdf_vocabulario.py:121` · `app/relatorios/tests/test_furos_pdf_vocabulario.py:155` |
| Rótulo do dia anterior | A lista ordenada da rota acusa a associação de cada estado ao texto de outro dia. `x_9_red.txt:7` · `app/relatorios/tests/test_furos_pdf_vocabulario.py:130` · `app/relatorios/tests/test_furos_pdf_vocabulario.py:155` |
| Um rótulo por estado | Somem o segundo texto de `ausencia` e seu fundo. `x_9_red.txt:9` · `app/relatorios/tests/test_furos_pdf_vocabulario.py:88` · `app/relatorios/tests/test_furos_pdf_vocabulario.py:103` |
| Legenda sem cor | O teste dedicado cobra tanto a cor dos dois textos quanto os dois fundos. A lacuna apontada na c1 está coberta. `x_9_red.txt:12` · `app/relatorios/tests/test_furos_pdf_vocabulario.py:92` · `app/relatorios/tests/test_furos_pdf_vocabulario.py:103` |
| Estado ausente | Aparecem um item e um fundo a mais. O caso sem cartões também exige ausência de legenda. `x_9_red.txt:14` · `app/relatorios/tests/test_furos_pdf_vocabulario.py:88` · `app/relatorios/tests/test_furos_pdf_vocabulario.py:104` · `app/relatorios/tests/test_furos_pdf_vocabulario.py:111` |

Os dois testes que passam nesses cinco mutantes verificam a igualdade entre as chaves das paletas e do vocabulário, e as cores de fundo e número de cinco células. Nenhum dos cinco mutantes altera diretamente essas regras. `app/relatorios/tests/test_furos_pdf_vocabulario.py:62` · `app/relatorios/tests/test_furos_pdf_vocabulario.py:67` · `x_9_red.txt:2`

## FILA

1. **Faltou girar o par inteiro entre datas na view.** Esse mutante preserva o conjunto ordenado da legenda e troca as cores dos dias. O teste da rota lê só a legenda, enquanto o teste que confere a cor de cada número monta as semanas diretamente. A asserção que falta é conferir também a cor por data no PDF da rota. `app/relatorios/views.py:1613` · `app/relatorios/tests/test_furos_pdf_vocabulario.py:31` · `app/relatorios/tests/test_furos_pdf_vocabulario.py:74` · `app/relatorios/tests/test_furos_pdf_vocabulario.py:155`
2. **Pendência anterior do HTML.** `sem_certidao` e `sem_dados` ainda compartilham o fundo da célula, embora tenham cards distintos no rodapé. `ausencias` e `previstos` já são contados pelo serviço e continuam sem card próprio. `app/templates/colaboradores/partials/_calendario_grade.html:79` · `app/templates/colaboradores/partials/_calendario_grade.html:173` · `app/templates/colaboradores/partials/_calendario_grade.html:208` · `app/colaboradores/services/calendario.py:913`

Os três blobs alterados conferem com o diff fornecido. A identificação Git independente do commit completo fica [nao verificado]. A execução dos testes é a registrada no anexo. Na leitura, duas janelas em `status_dia.py` passaram do limite aproximado de 120 linhas sem justificativa prévia. `x_1_diff.patch:1` · `x_9_red.txt:1` · `app/ponto/status_dia.py:30` · `app/ponto/status_dia.py:195`

## 17/12 14:11 · sessao 32ab96b9dd38 · ESMERIL-DA-FABRICA · construtor · origem=Code

RESUMO: bloqueia 1 | proximo: repetir a volta com fixtures em uma raiz autorizada | onde: .gitignore:53

A volta é **descartada, rc 3**, pela regra do brief. Rodei o selo com `TMPDIR` sob `bin/`. O selo criou e removeu diretórios temporários `logs/`, que casam com a regra de arquivos ignorados. O diff restante tem três arquivos: `bin/acorda.py`, `bin/rc_sem_colher.py` e `bin/tests/test_colher_rc.sh`. (`.gitignore:53`, `bin/tests/test_colher_rc.sh:6`, `bin/tests/test_colher_rc.sh:68`)

Na execução local dessa volta, os oito casos falharam na base com rc 1, os 44 casos passaram na candidata com rc 0 e cada um dos 14 mutantes abaixo falhou com rc 1 no caso indicado. A conferência do Code e do Opus, os selos protegidos e o comportamento em produção ficam [nao verificado]. (`bin/tests/test_colher_rc.sh:1363`)

| Decisão | Causa, cura e leitores | Caso |
|---|---|---|
| 1. Verificador | O prazo da fila e `CODEX_RESULTADO` são do construtor. O leitor de `FIM` reconhece a linha exata de `LIMITE`, e o juiz rejeita motivo de vez para o verificador, inclusive em `FIM` já gravado. (`bin/codex_pergunta.sh:828`, `bin/codex_pergunta.sh:938`, `bin/codex_pergunta.sh:940`, `bin/codex_pergunta.sh:955`, `bin/codex_pergunta.sh:1155`, `bin/acorda.py:301`, `bin/rc_sem_colher.py:572`) | `bin/tests/test_colher_rc.sh:1158` |
| 2. Suíte direta | A trava escreve a recusa antes de chamar o teste. Com rc 75, o leitor exige a frase da trava no trecho da chamada e verifica se há sinais de execução de teste nesse trecho. O juiz lê `SUITE_SEM_VEZ` e mantém o gatilho. (`bin/trava_teste.sh:36`, `bin/trava_teste.sh:42`, `bin/suite.sh:888`, `bin/acorda.py:322`, `bin/rc_sem_colher.py:651`) | `bin/tests/test_colher_rc.sh:1170` |
| 3. Republicação | A comparação com a publicação anterior descartava a recusa. O juiz usa o par e a identidade do recibo para manter os 120 s tanto de `RECUSA` quanto de `FIM` sem vez. O lançador consulta esse prazo antes do GO. (`bin/rc_sem_colher.py:651`, `bin/rc_sem_colher.py:798`, `bin/acorda.py:559`) | `bin/tests/test_colher_rc.sh:1194` |
| 4. Diretório | A reconciliação usava a lease da pasta encontrada no caminho. `RESERVADO` agora carrega dispositivo e inode, e a reconciliação exige essa identidade antes de gravar morte. O juiz ainda lê as reservas de três campos. (`bin/acorda.py:436`, `bin/acorda.py:587`, `bin/acorda.py:601`, `bin/rc_sem_colher.py:356`, `bin/rc_sem_colher.py:547`) | `bin/tests/test_colher_rc.sh:1215` |
| 5. Baixa | Uma reserva sem `FIM` bloqueava outros pares e podia omitir o lançador do aviso. O juiz mostra o lançador e o motivo em `OBRA PARADA`. Sob `lanca.lock`, a baixa verifica os processos registrados e a lease da etapa, inclusive a do inode original se a pasta foi movida. O `FIM` manual fecha a reserva e libera os outros pares. O recibo do lançador continua sendo a fonte do resultado. (`bin/rc_sem_colher.py:486`, `bin/rc_sem_colher.py:1057`, `bin/acorda.py:456`, `bin/acorda.py:468`, `bin/rc_sem_colher.py:405`) | `bin/tests/test_colher_rc.sh:1243` |
| 6. Legado | O `LANCADO` antigo com PID único entrava no conjunto de reservas abertas. O parser reconhece o formato, e o juiz conserva a deduplicação do próprio par sem gerar o aviso de reserva órfã. (`bin/rc_sem_colher.py:337`, `bin/rc_sem_colher.py:390`, `bin/rc_sem_colher.py:637`, `bin/rc_sem_colher.py:774`) | `bin/tests/test_colher_rc.sh:1291` |
| 7. rc 1 comum | `_diagnostico` acrescentava `motivo ausente` ao vermelho comum. O diagnóstico vazio agora deixa a linha em `rc=1`. (`bin/rc_sem_colher.py:577`, `bin/rc_sem_colher.py:1374`) | `bin/tests/test_colher_rc.sh:1306` |
| 8. Offset | Um marcador anterior no `.out` compartilhado poderia classificar o 75 atual. O leitor usa o inode e o offset registrados antes do GO e lê até o tamanho observado ao colher o retorno. O caso exige divergência mesmo com um `LIMITE` válido na chamada anterior. (`bin/acorda.py:301`, `bin/acorda.py:311`, `bin/acorda.py:347`, `bin/acorda.py:588`) | `bin/tests/test_colher_rc.sh:1312` |

A porta da sessão é `bin/acorda.py --baixa-manual GATILHO LANCADOR MOTIVO`, com os dois caminhos relativos à raiz. O juiz e `colher_rc.py` compartilham o parser da trilha. (`bin/acorda.py:468`, `bin/acorda.py:617`, `bin/rc_sem_colher.py:356`, `bin/colher_rc.py:113`)

### Patch para o selo protegido

O patch passou em `git apply --check`. A expectativa de `rc=1` sem sufixo já consta de `test_rc_sem_colher.sh`. A execução dos dois selos protegidos fica [nao verificado]. (`bin/tests/test_acorda.sh:168`, `bin/tests/test_acorda.sh:950`, `bin/tests/test_rc_sem_colher.sh:1151`, `bin/tests/test_rc_sem_colher.sh:1163`)

```diff
--- a/bin/tests/test_acorda.sh
+++ b/bin/tests/test_acorda.sh
@@ -167,5 +167,5 @@
 
 # Eventos na ordem (o FIM incluido) e as sete colunas de cada linha: escritor, instante, SHA do plano, reserva
-# (publicacao, identidade do gatilho, tipo), PID, e o FIM com o PID do LANCADO do mesmo par, codigo, instante e recibo.
+# (publicacao, identidade do gatilho, tipo, dev:inode da pasta), PID e o FIM do mesmo par, com codigo, instante e recibo.
 _rastro() {
   local atual='' esperado
@@ -180,5 +180,6 @@
       $2 == "SHA_PLANO" { if ($7 !~ /^[0-9a-f]{40}$/) ruim(); next }
       $2 == "RESERVADO" || $2 == "SEM_GO" {
-        if (n != 3 || d[2] !~ /^[0-9]+:[0-9a-f]{64}$/ || d[3] !~ /^(red|mutantes|inteira|verificador)$/) ruim(); next }
+        if (n != 4 || d[2] !~ /^[0-9]+:[0-9a-f]{64}$/ || d[3] !~ /^(red|mutantes|inteira|verificador)$/ ||
+            d[4] !~ /^[0-9]+:[0-9]+$/) ruim(); next }
       $2 == "RECUSA" {
         if (n != 6 || d[1] !~ /^[0-9a-f]{40}$/ || d[5] !~ /^(SEM_VAGA|META_OCUPADA|PAUSADO)$/ ||
@@ -947,7 +948,5 @@
   _rastro "$andou"
   _orfao "$A/devolvido"
-  local detalhe=''
-  if [[ "$4" == 1 ]]; then detalhe=' (divergencia: motivo ausente)'; fi
-  _igual "devolvido ($1)" "RC SEM COLHER OBRA-SELO $fica/r.rc $(date -r "$O/$fica/r.rc" +%H:%M) rc=$4$detalhe" \
+  _igual "devolvido ($1)" "RC SEM COLHER OBRA-SELO $fica/r.rc $(date -r "$O/$fica/r.rc" +%H:%M) rc=$4" \
     "$(cat "$A/devolvido")"
 }
```

### Mutantes da f3

**1.** Aceitar motivo de vez gravado para o verificador volta a esconder o `75` da sessão. (`bin/tests/test_colher_rc.sh:1158`)

```diff
--- a/bin/rc_sem_colher.py
+++ b/bin/rc_sem_colher.py
@@ -572,4 +572,3 @@
     def _sem_vez(t):
-        return (len(t.fim) >= 3 and t.fim[0] == '75' and t.fim[1].isdigit() and t.motivo in AC.SEM_VEZ
-                and t.reserva[2:3] != ('verificador',))
+        return (len(t.fim) >= 3 and t.fim[0] == '75' and t.fim[1].isdigit() and t.motivo in AC.SEM_VEZ)
 
```

**2.** Aceitar a frase da trava após execução de testes mantém a posição indevidamente. (`bin/tests/test_colher_rc.sh:1170`)

```diff
--- a/bin/acorda.py
+++ b/bin/acorda.py
@@ -323,3 +323,3 @@
                     rodou |= bool(_RODOU_SUITE.match(linha)) [nao verificado]
-            if suite and recusou and not rodou: [nao verificado]
+            if suite and recusou: [nao verificado]
                 provas.add(('75', 'SUITE_SEM_VEZ'))
```

**3.** Voltar a exigir a mesma publicação libera GO aos 60 s. (`bin/tests/test_colher_rc.sh:1194`)

```diff
--- a/bin/rc_sem_colher.py
+++ b/bin/rc_sem_colher.py
@@ -650,3 +650,3 @@
 
-    def _vez(self, rc, lanca, foto, recibo):
+    def _vez(self, rc, lanca, versao, foto, recibo):
         par = self._rel(rc), self._rel(lanca)
@@ -654,3 +654,3 @@
         for t in self.trilha.tentativas.get(par, ()):
-            if not self._mesmo_recibo(t, foto) or not self._sem_vez(t):
+            if not self._mesmo_recibo(t, foto) or t.reserva[0] != versao or not self._sem_vez(t):
                 continue
@@ -662,3 +662,3 @@
         espera = int(tentativa.fim[1]) / 10**9 if tentativa else None
-        if recusa and recusa[2][2] == self._chave_recibo(foto):
+        if recusa and recusa[2][1:3] == (versao, self._chave_recibo(foto)):
             espera = max(espera or 0, recusa[0])
@@ -698,3 +698,3 @@
             recibo = self.le_rc(saida) if existe_saida else None
-            recusa, espera = self._vez(rc, lanca, foto, recibo)
+            recusa, espera = self._vez(rc, lanca, versao, foto, recibo)
             if recusa and recibo:
```

**4.** Tirar a comparação com o inode registrado permite gravar morte com a lease original viva. (`bin/tests/test_colher_rc.sh:1215`)

```diff
--- a/bin/acorda.py
+++ b/bin/acorda.py
@@ -436,3 +436,3 @@
             lease = ADM._abre_wt(etapa)
-            if _inode(os.fstat(lease)) != t.reserva[3] or not ADM._tenta(lease) or not ADM._mesmo_inode(lease, etapa):
+            if not ADM._tenta(lease) or not ADM._mesmo_inode(lease, etapa):
                 continue
```

**5.** Retirar a sondagem da lease original permite baixar uma reserva cuja pasta movida segue travada. (`bin/tests/test_colher_rc.sh:1243`)

```diff
--- a/bin/acorda.py
+++ b/bin/acorda.py
@@ -497,4 +497,2 @@
                     atual = _inode(os.fstat(lease))
-                if len(t.reserva) == 4 and t.reserva[3] != atual and _flock_no_inode(t.reserva[3]):
-                    raise ValueError('lease do diretorio reservado ainda viva')
                 trilha.seek(0, os.SEEK_END)
```

**6.** Tratar o PID legado como reserva aberta expõe a obra. (`bin/tests/test_colher_rc.sh:1291`)

```diff
--- a/bin/rc_sem_colher.py
+++ b/bin/rc_sem_colher.py
@@ -337,3 +337,3 @@
     def aberta(self):
-        return not (self.fim or self.sem_go or self.legado)
+        return not (self.fim or self.sem_go)
 
```

**7.** Retirar o diagnóstico vazio devolve o sufixo ao rc 1 comum. (`bin/tests/test_colher_rc.sh:1306`)

```diff
--- a/bin/rc_sem_colher.py
+++ b/bin/rc_sem_colher.py
@@ -577,4 +577,2 @@
     def _diagnostico(codigo, motivo='', papel=''):
-        if codigo == '1' and not motivo:
-            return ''
         if motivo == 'LIMITE' and codigo == '75':
```

**8.** Ler desde o byte zero reaproveita o `LIMITE` da chamada anterior. (`bin/tests/test_colher_rc.sh:1312`)

```diff
--- a/bin/acorda.py
+++ b/bin/acorda.py
@@ -310,3 +310,3 @@
                 return 'MOTIVO_ILEGIVEL'
-            arquivo.seek(offset)
+            arquivo.seek(0)
             restante = info.st_size - arquivo.tell()
```

### Seis mutantes da f2 contra a candidata

Reconstruí os seis pelos casos do selo, incluindo os dois do contrato. A identidade literal com os patches originais fica [nao verificado]. (`bin/tests/test_colher_rc.sh:974`, `bin/tests/test_colher_rc.sh:1124`)

**1.** Excluir `SEM_VAGA` dos motivos de vez devolve o recibo à sessão antes da retomada. (`bin/tests/test_colher_rc.sh:974`)

```diff
--- a/bin/rc_sem_colher.py
+++ b/bin/rc_sem_colher.py
@@ -573,3 +573,3 @@
         return (len(t.fim) >= 3 and t.fim[0] == '75' and t.fim[1].isdigit() and t.motivo in AC.SEM_VEZ
-                and t.reserva[2:3] != ('verificador',))
+                and t.reserva[2:3] != ('verificador',) and t.motivo != 'SEM_VAGA')
 
```

**2.** Tratar todo 75 como `LIMITE` apaga a divergência do 75 sem prova. (`bin/tests/test_colher_rc.sh:1037`)

```diff
--- a/bin/rc_sem_colher.py
+++ b/bin/rc_sem_colher.py
@@ -579,3 +579,3 @@
             return ''
-        if motivo == 'LIMITE' and codigo == '75':
+        if codigo == '75':
             return f'{papel}: LIMITE'
```

**3.** Descartar a linha exata do wrapper apaga o diagnóstico de limite. (`bin/tests/test_colher_rc.sh:1052`)

```diff
--- a/bin/acorda.py
+++ b/bin/acorda.py
@@ -317,3 +317,3 @@
                     if linha == _LIMITE:
-                        return 'LIMITE' if codigo == '75' else 'MOTIVO_CONTRADITORIO'
+                        continue
                     elif linha.startswith(b'codex: LIMITE'):
```

**4.** Exigir `r.rc` impede o `FIM` de morte sem recibo. (`bin/tests/test_colher_rc.sh:1081`)

```diff
--- a/bin/acorda.py
+++ b/bin/acorda.py
@@ -438,3 +438,3 @@
                 continue
-            if os.path.lexists(recibo) and (not t.saida_anterior or identidade(recibo) != t.saida_anterior):
+            if not os.path.lexists(recibo) or (not t.saida_anterior or identidade(recibo) != t.saida_anterior):
                 continue
```

**5.** Pular o `flock` na reconciliação declara morte com a lease viva. (`bin/tests/test_colher_rc.sh:1096`)

```diff
--- a/bin/acorda.py
+++ b/bin/acorda.py
@@ -436,3 +436,3 @@
             lease = ADM._abre_wt(etapa)
-            if _inode(os.fstat(lease)) != t.reserva[3] or not ADM._tenta(lease) or not ADM._mesmo_inode(lease, etapa):
+            if _inode(os.fstat(lease)) != t.reserva[3] or not ADM._mesmo_inode(lease, etapa):
                 continue
```

**6.** Tratar um PID de outro início como o processo registrado cala o aviso de PID reaproveitado. (`bin/tests/test_colher_rc.sh:1124`)

```diff
--- a/bin/acorda.py
+++ b/bin/acorda.py
@@ -414,3 +414,3 @@
     if inicio.isdigit() and str(atual) != inicio:
-        return 'reaproveitado'
+        return 'vivo'
     return 'morto' if estado in ('Z', 'X') else 'vivo'
```

## 17/12 14:06 · sessao 6333569eef3b · ESMERIL-DA-FABRICA · construtor · origem=Code

RESUMO: achado 7 | proximo: Code rodar a matriz e conferir os REDs, depois Opus verificar | onde: bin/codex_runner_compara.py:492

A execução local de `--red` terminou com **40 iguais, 0 divergentes, 7 não cobertos e 0 não executados**. Os **40 mutantes da matriz** e os **13 mutantes dos controles** foram detectados. A limpeza deixou somente `bin/codex_runner.py` e `bin/codex_runner_compara.py` modificados sobre a base informada. (`bin/codex_runner_compara.py:492`, `bin/codex_runner_compara.py:685`, `bin/codex_runner_compara.py:835`)

| Decisão | Entrega |
|---|---|
| 1 | O comparador copia o wrapper byte a byte e o executa inteiro em um repositório descartável, com configuração, vagas provisionadas e titular da lease. A fixture fornece um veredito local para o censo e um envelope falso. (`bin/codex_runner_compara.py:167`, `bin/codex_runner_compara.py:212`, `bin/codex_runner_compara.py:409`) |
| 2 | Antes de chamar o wrapper, o comparador confere o primeiro diretório do `PATH`, o resultado de `command -v codex` e a resposta do falso. Falha da prova dá rc 3. (`bin/codex_runner_compara.py:261`, `bin/codex_runner_compara.py:409`, `bin/codex_runner_compara.py:492`) |
| 3 | A matriz só conta como igual o resultado das guardas 1 e 2. O runner recebe o prompt já montado na fronteira do executor e recusa o fecho quando o rc bruto é zero. (`bin/codex_runner_compara.py:409`, `bin/codex_runner_compara.py:484`, `bin/codex_runner.py:394`) |
| 4 | O comparador exige marcador único na última linha, com rc e motivo, ou ausência conforme o caso. Uma linha vazia depois do marcador reprova. `stdout` é conferido separadamente. (`bin/codex_runner_compara.py:338`, `bin/codex_runner_compara.py:355`) |
| 5 | Os casos de `LIMITE` rodam em `C` e `C.UTF-8`. `é429é` deu `75 LIMITE` em `C` e `7 FALHA_EXECUCAO` em `C.UTF-8`. O NUL aparece no stderr bruto e é descartado na mensagem gravada, como na substituição de comando do Bash. (`bin/codex_runner_compara.py:56`, `bin/codex_runner_compara.py:110`, `bin/codex_runner.py:275`, `bin/codex_pergunta.sh:1148`) |
| 6 | As duas CLIs exigem `--pasta` existente e vazia. A proteção usa o diretório comum do Git e a raiz da árvore principal. As duas CLIs devolveram rc 3 para um link que apontava para a árvore viva, antes de criar a fixture. (`bin/codex_runner.py:102`, `bin/codex_runner.py:409`, `bin/codex_runner_compara.py:492`) |
| 7 | `--replay`, `--runner` e `rodar()` conferem seus destinos antes de escrever. `rodar()` confina o executor à pasta de trabalho. (`bin/codex_runner_compara.py:279`, `bin/codex_runner_compara.py:312`, `bin/codex_runner.py:344`) |
| 8 | A leitura da fonte recusa `TETO-POR-PAPEL_DUPLICADO` e `LIMITE_ZERO`. Os controles exercitam essas recusas e a precedência com papel sem teto usando texto em memória. (`bin/codex_runner.py:21`, `bin/codex_runner_compara.py:649`) |

Os sete `NAO COBERTO` foram topologia sem sítio de vaga (`2 PRE_CHECK`), saída em `final/` (`2`, sem marcador), cota com falha de promoção (`3 FALHA_TRILHA`), inventário antes da cota (`3 INVENTARIO`), admissão sem meta (`2 PRE_CHECK`), rc bruto zero com publicação (`0 OK`) e falha do `.rc` no fecho (`3 FALHA_TRILHA`). (`bin/codex_runner_compara.py:94`, `bin/codex_runner_compara.py:355`)

O relógio e a CPU são fixados na fixture. A comparação remapeia os caminhos das cópias e o nome do temporário após conferir seu vínculo com a chamada. A fixture confere as relações entre PID, JSONL, `chamadas.log`, `.rc` e `.id`. Os diagnósticos de slot, espera e sessão são conferidos no wrapper antes da comparação da saída da fatia. (`bin/codex_runner_compara.py:142`, `bin/codex_runner_compara.py:350`, `bin/codex_runner_compara.py:409`)

Teto, vocabulário de motivos, padrão e tamanho da mensagem de `LIMITE` vêm da fonte do wrapper. O runner implementa localmente as mensagens de CLI, o argv do executor e a abertura de `limite.log`. Suite do selo, vereditos dos consumidores em produção e certificação pelo Code e pelo Opus ficam [nao verificado]. (`bin/codex_runner.py:21`, `bin/codex_runner.py:152`, `bin/codex_runner.py:252`, `bin/codex_runner.py:286`)

## Mutantes da matriz

Cada patch é independente. Quando dois casos aparecem juntos, o mesmo patch foi executado e detectado nos dois. (`bin/codex_runner_compara.py:573`, `bin/codex_runner_compara.py:835`)

**`flag_sem_valor`**

```diff
--- a/bin/codex_runner.py
+++ b/bin/codex_runner.py
@@ -160 +160 @@
-            raise Recusa(2, f"{flag} pede <{valores[flag]}>")
+            break
```

**`aridade_antes_pergunta`**

```diff
--- a/bin/codex_runner.py
+++ b/bin/codex_runner.py
@@ -165,0 +166,3 @@
+
+    if len(argv) == 2 and not os.access(argv[1], os.R_OK):
+        raise Recusa(2, f"pergunta ilegivel: {argv[1]}")
```

**`pergunta_antes_repo`**

```diff
--- a/bin/codex_runner.py
+++ b/bin/codex_runner.py
@@ -174,6 +173,0 @@
-    if not os.access(pergunta, os.R_OK):
-        raise Recusa(2, f"pergunta ilegivel: {pergunta}")
-    try:
-        Path(pergunta).resolve(strict=True)
-    except (OSError, RuntimeError):
-        raise Recusa(2, f"pergunta sem caminho resolvido: {pergunta}") from None
@@ -188,0 +183,6 @@
+    if not os.access(pergunta, os.R_OK):
+        raise Recusa(2, f"pergunta ilegivel: {pergunta}")
+    try:
+        Path(pergunta).resolve(strict=True)
+    except (OSError, RuntimeError):
+        raise Recusa(2, f"pergunta sem caminho resolvido: {pergunta}") from None
```

**`repo_antes_ref`**

```diff
--- a/bin/codex_runner.py
+++ b/bin/codex_runner.py
@@ -187,2 +187 @@
-    if comum is None:
-        raise Recusa(2, f"repo vivo ilegivel: {vivo}")
+    comum = comum or "."
```

**`reserva_antes_ref`**

```diff
--- a/bin/codex_runner.py
+++ b/bin/codex_runner.py
@@ -188,0 +189,2 @@
+    if not git(vivo, "rev-parse", "--verify", f"{ref}^{{commit}}", teto=pasta): [nao verificado]
+        raise Recusa(2, f"hash invalido: {ref}")
@@ -199,2 +200,0 @@
-    if not git(vivo, "rev-parse", "--verify", f"{ref}^{{commit}}", teto=pasta): [nao verificado]
-        raise Recusa(2, f"hash invalido: {ref}")
```

**`ref_antes_obra`**

```diff
--- a/bin/codex_runner.py
+++ b/bin/codex_runner.py
@@ -200 +200 @@
-        raise Recusa(2, f"hash invalido: {ref}")
+        pass
```

**`obra_antes_papel`**

```diff
--- a/bin/codex_runner.py
+++ b/bin/codex_runner.py
@@ -204,2 +203,0 @@
-    if not obra:
-        raise Recusa(2, "CODEX_OBRA obrigatoria (id da obra); chamada sem obra e recusada")
@@ -208,0 +207,2 @@
+    if not obra:
+        raise Recusa(2, "CODEX_OBRA obrigatoria (id da obra); chamada sem obra e recusada")
```

**`papel_ausente`**

```diff
--- a/bin/codex_runner.py
+++ b/bin/codex_runner.py
@@ -353 +353 @@
-    papel = env.get("CODEX_PAPEL", "")
+    papel = env.get("CODEX_PAPEL") or "leitura"
```

**`papel_antes_encadeia`**

```diff
--- a/bin/codex_runner.py
+++ b/bin/codex_runner.py
@@ -205,0 +206,3 @@
+    if "--encadeia" in flags and (papel != "construtor" or "--construtor" not in flags):
+        raise Recusa(2, "--encadeia so existe no papel construtor com --construtor <wt> "
+                        f"(veio papel '{papel}'): rc 2, Codex nao chamado")
@@ -209,3 +211,0 @@
-    if "--encadeia" in flags and (papel != "construtor" or "--construtor" not in flags):
-        raise Recusa(2, "--encadeia so existe no papel construtor com --construtor <wt> "
-                        f"(veio papel '{papel}'): rc 2, Codex nao chamado")
```

**`encadeia_antes_timeout`**

```diff
--- a/bin/codex_runner.py
+++ b/bin/codex_runner.py
@@ -209,3 +208,0 @@
-    if "--encadeia" in flags and (papel != "construtor" or "--construtor" not in flags):
-        raise Recusa(2, "--encadeia so existe no papel construtor com --construtor <wt> "
-                        f"(veio papel '{papel}'): rc 2, Codex nao chamado")
@@ -222,0 +220,3 @@
+    if "--encadeia" in flags and (papel != "construtor" or "--construtor" not in flags):
+        raise Recusa(2, "--encadeia so existe no papel construtor com --construtor <wt> "
+                        f"(veio papel '{papel}'): rc 2, Codex nao chamado")
```

**`timeout_antes_sonda`**

```diff
--- a/bin/codex_runner.py
+++ b/bin/codex_runner.py
@@ -363 +362,0 @@
-        timeout = configurar(regras, flags, obra, papel, env.get("CODEX_TIMEOUT"))
@@ -365,0 +365 @@
+        timeout = configurar(regras, flags, obra, papel, env.get("CODEX_TIMEOUT"))
```

**`timeout_zero_inicial`**

```diff
--- a/bin/codex_runner.py
+++ b/bin/codex_runner.py
@@ -217 +217 @@
-    if not re.fullmatch(r"[0-9]+", timeout) or timeout == "0" or zero_inicial:
+    if not re.fullmatch(r"[0-9]+", timeout) or timeout == "0":
```

**`sonda_antes_anexo`**

```diff
--- a/bin/codex_runner.py
+++ b/bin/codex_runner.py
@@ -227,2 +226,0 @@
-    if sonda and not Path(sonda).is_file():
-        raise Recusa(2, f"sonda ilegivel: {sonda}")
@@ -235,0 +234,3 @@
+
+    if sonda and not Path(sonda).is_file():
+        raise Recusa(2, f"sonda ilegivel: {sonda}")
```

**`anexo_antes_ramo`**

```diff
--- a/bin/codex_runner.py
+++ b/bin/codex_runner.py
@@ -365 +364,0 @@
-        conferir_insumos(sonda, anexos)
@@ -368,0 +368 @@
+        conferir_insumos(sonda, anexos)
```

**`papel_antes_sonda_ramo` e `flag_antes_sonda_ramo`**

```diff
--- a/bin/codex_runner.py
+++ b/bin/codex_runner.py
@@ -240 +240,3 @@
-    if papel != "construtor":
+    if sonda:
+        problema = "--sonda nao existe"
+    elif papel != "construtor":
```

**`sonda_antes_obra_ramo`**

```diff
--- a/bin/codex_runner.py
+++ b/bin/codex_runner.py
@@ -244 +244 @@
-    elif sonda:
+    elif False and sonda:
```

**`obra_antes_topologia`**

```diff
--- a/bin/codex_runner.py
+++ b/bin/codex_runner.py
@@ -246 +246 @@
-    elif not re.fullmatch(r"[A-Z0-9-]+", obra):
+    elif False and not re.fullmatch(r"[A-Z0-9-]+", obra):
```

**`timeout_acima_teto`**

```diff
--- a/bin/codex_runner.py
+++ b/bin/codex_runner.py
@@ -220 +220 @@
-    if pedido is None or pedido > teto:
+    if pedido is None:
```

**`sonda_timeout_longo`**

```diff
--- a/bin/codex_runner.py
+++ b/bin/codex_runner.py
@@ -220 +220 @@
-    if pedido is None or pedido > teto:
+    if pedido is not None and pedido > teto:
```

**`rc_124` e `rc_124_UTF8`**

```diff
--- a/bin/codex_runner.py
+++ b/bin/codex_runner.py
@@ -324 +324 @@
-    if rc not in regras.rc_ignora_limite:
+    if rc != 0:
```

**`rc_2`**

```diff
--- a/bin/codex_runner.py
+++ b/bin/codex_runner.py
@@ -331 +331 @@
-    if papel == "construtor" and rc in regras.remapeia:
+    if papel == "construtor" and rc != 2 and rc in regras.remapeia:
```

**`rc_75`**

```diff
--- a/bin/codex_runner.py
+++ b/bin/codex_runner.py
@@ -331 +331 @@
-    if papel == "construtor" and rc in regras.remapeia:
+    if papel == "construtor" and rc != 75 and rc in regras.remapeia:
```

**`rc_3_bruto`**

```diff
--- a/bin/codex_runner.py
+++ b/bin/codex_runner.py
@@ -336 +336 @@
-        return rc, regras.motivos_executor.get(str(rc), regras.motivos_executor["*"])
+        return rc, None
```

**`limite_jsonl` e `limite_jsonl_UTF8`**

```diff
--- a/bin/codex_runner.py
+++ b/bin/codex_runner.py
@@ -277 +277 @@
-    sinais = grep(eventos + resultado.stderr, env, "-i", "-E", regras.padrao_limite)
+    sinais = grep(resultado.stderr, env, "-i", "-E", regras.padrao_limite)
```

**`limite_stderr` e `limite_stderr_UTF8`**

```diff
--- a/bin/codex_runner.py
+++ b/bin/codex_runner.py
@@ -277 +277 @@
-    sinais = grep(eventos + resultado.stderr, env, "-i", "-E", regras.padrao_limite)
+    sinais = grep(eventos, env, "-i", "-E", regras.padrao_limite)
```

**`quota_so_resposta` e `quota_so_resposta_UTF8`**

```diff
--- a/bin/codex_runner.py
+++ b/bin/codex_runner.py
@@ -395,0 +396 @@
+        resultado = Execucao(resultado.rc, resultado.jsonl, resultado.stderr + preparado.nova.read_bytes())
```

**`falha_abre_limite` e `falha_abre_limite_UTF8`**

```diff
--- a/bin/codex_runner.py
+++ b/bin/codex_runner.py
@@ -294 +294 @@
-        falha("nao e arquivo regular (pasta, fifo ou outro)")
+        return
```

**`falha_grava_limite` e `falha_grava_limite_UTF8`**

```diff
--- a/bin/codex_runner.py
+++ b/bin/codex_runner.py
@@ -313,0 +314 @@
+            return
```

**`leitura_rc_75`**

```diff
--- a/bin/codex_runner.py
+++ b/bin/codex_runner.py
@@ -331 +331 @@
-    if papel == "construtor" and rc in regras.remapeia:
+    if rc in regras.remapeia:
```

**`limite_locale_C`**

```diff
--- a/bin/codex_runner.py
+++ b/bin/codex_runner.py
@@ -277 +277 @@
-    sinais = grep(eventos + resultado.stderr, env, "-i", "-E", regras.padrao_limite)
+    sinais = grep(eventos + resultado.stderr, env | {"LC_ALL": "C.UTF-8"}, "-i", "-E", regras.padrao_limite)
```

**`limite_locale_UTF8`**

```diff
--- a/bin/codex_runner.py
+++ b/bin/codex_runner.py
@@ -277 +277 @@
-    sinais = grep(eventos + resultado.stderr, env, "-i", "-E", regras.padrao_limite)
+    sinais = grep(eventos + resultado.stderr, env | {"LC_ALL": "C"}, "-i", "-E", regras.padrao_limite)
```

**`limite_nul` e `limite_nul_UTF8`**

```diff
--- a/bin/codex_runner.py
+++ b/bin/codex_runner.py
@@ -283 +283 @@
-    return msg.replace(b"\0", b"")
+    return msg
```

## Mutantes dos controles

Os controles verificam o motivo da recusa, o contrato do marcador e a classificação dos sete casos fora da fatia. (`bin/codex_runner_compara.py:685`)

**`teto_duplicado`**

```diff
--- a/bin/codex_runner.py
+++ b/bin/codex_runner.py
@@ -29 +29 @@
-                if papel in self.tetos:
+                if False and papel in self.tetos:
```

**`limite_zero`**

```diff
--- a/bin/codex_runner.py
+++ b/bin/codex_runner.py
@@ -36 +36 @@
-        if self.limite == 0:
+        if False:
```

**`encadeia_antes_tabela`**

```diff
--- a/bin/codex_runner.py
+++ b/bin/codex_runner.py
@@ -208,0 +209,2 @@
+    if papel not in regras.tetos:
+        raise Recusa(2, f"papel {papel} sem teto medido na tabela TETO-POR-PAPEL: chamada recusada")
@@ -212,2 +213,0 @@
-    if papel not in regras.tetos:
-        raise Recusa(2, f"papel {papel} sem teto medido na tabela TETO-POR-PAPEL: chamada recusada")
```

**`tabela_antes_timeout`**

```diff
--- a/bin/codex_runner.py
+++ b/bin/codex_runner.py
@@ -212,3 +212 @@
-    if papel not in regras.tetos:
-        raise Recusa(2, f"papel {papel} sem teto medido na tabela TETO-POR-PAPEL: chamada recusada")
-    teto = regras.tetos[papel]
+    teto = regras.tetos.get(papel, 1)
@@ -222,0 +221,2 @@
+    if papel not in regras.tetos:
+        raise Recusa(2, f"papel {papel} sem teto medido na tabela TETO-POR-PAPEL: chamada recusada")
```

**`marcador_fora_ultima`**

```diff
--- a/bin/codex_runner_compara.py
+++ b/bin/codex_runner_compara.py
@@ -343 +343 @@
-    if (len(marcas) != 1 or linhas[-1] != marcas[0]
+    if (len(marcas) != 1
```

**`marcador_ausente`**

```diff
--- a/bin/codex_runner_compara.py
+++ b/bin/codex_runner_compara.py
@@ -342 +342 @@
-        return marcas or None
+        return None
```

**`comparador_na_viva`**

```diff
--- a/bin/codex_runner_compara.py
+++ b/bin/codex_runner_compara.py
@@ -514 +513,0 @@
-    politica.conferir(script_atual)
```

**`replay_saida_viva_por_link`**

```diff
--- a/bin/codex_runner_compara.py
+++ b/bin/codex_runner_compara.py
@@ -286 +286 @@
-    alvo = politica.conferir(argv[argv.index("-o") + 1], pasta)
+    alvo = Path(argv[argv.index("-o") + 1])
```

**`runner_arquivo_vivo_por_link`**

```diff
--- a/bin/codex_runner_compara.py
+++ b/bin/codex_runner_compara.py
@@ -315 +315 @@
-    arquivo = politica.conferir(arquivo, pasta)
+    arquivo = Path(arquivo)
```

**`rodar_logd_vivo_por_link`**

```diff
--- a/bin/codex_runner.py
+++ b/bin/codex_runner.py
@@ -360,2 +360 @@
-        logd = destinos.conferir(env.get("CODEX_LOGD") or raiz / "logs/codex", pasta)
-        destinos.conferir(logd / "limite.log", pasta)
+        logd = Path(env.get("CODEX_LOGD") or raiz / "logs/codex")
```

**`executor_nao_provado`**

```diff
--- a/bin/codex_runner_compara.py
+++ b/bin/codex_runner_compara.py
@@ -266 +266 @@
-        raise ValueError(f"EXECUTOR_NAO_PROVADO: {r.stdout!r} {r.stderr!r}")
+        return
```

**`rc_zero_recusado`**

```diff
--- a/bin/codex_runner.py
+++ b/bin/codex_runner.py
@@ -398 +398 @@
-            raise Recusa(3, "sombra: FORA_ESCOPO fecho da trilha (rc bruto=0)")
+            return 0
```

**`fora_da_fatia`**

```diff
--- a/bin/codex_runner_compara.py
+++ b/bin/codex_runner_compara.py
@@ -488 +488 @@
-        return "NAO COBERTO"
+        return "IGUAL"
```

## 17/12 14:04 · sessao 8049e131ec50 · DESLIGADO-PORTA-DO-CHAMADO · construtor · origem=Code

RESUMO: bloqueia 1 | proximo: Code roda a grade com Django e certifica a suíte, o RED e os mutantes; opus verifica | onde: app/ponto/tests/test_resolver_f1a_grade.py:24

A cura está na cópia. Os 138 testes executados diretamente sem banco passaram, incluindo 15 do dublê compartilhado do Resolver. Também passaram nove catracas extraídas por AST e o trecho do POST da grade exercitado em memória. A renderização da grade, os casos ORM e a inteira ficam [nao verificado]. `app/ponto/tests/test_resolver_passa_na_frente.py:266`, `app/chamados/tests/test_e1_v15e_contrato_de_saida.py:196`, `app/chamados/tests/test_porta_validacao_pergunta.py:90`, `app/ponto/tests/test_resolver_f1a_grade.py:246`.

**Decisões**

1. **Dublês.** `PerguntaComDesligamento` carrega o método real do modelo e lê a `via_resolucao` de cada instância. A fábrica compartilhada do Resolver usa esse dublê, inclusive nos ensaios do fio, da grade e da saída noturna. Em produção, o mesmo método é lido pelo carimbo, pela emissão, pela correção, pela validação e pelo recebimento de foto. `app/chamados/tests/duble_pergunta.py:9`, `app/ponto/tests/test_resolver_passa_na_frente.py:266`, `app/chamados/models.py:3840`, `app/chamados/services/disputa_emissao.py:474`, `app/chamados/services/acoes_disputa.py:328`, `app/chamados/services/validacao.py:768`, `app/api/foto_recebida.py:72`.
2. **Vocabulário.** `ESTADOS` inclui `encerrada_desligamento` com a frase já entregue pela validação, “A pergunta foi encerrada por desligamento.” O leitor direto da tupla é a catraca. A tela de validação e a declaração do colaborador exibem a mensagem do serviço. O cartão histórico já tem o rótulo pela via gravada. O estado de aplicação da materialização tem um campo próprio, `detalhe`. `app/chamados/services/validacao.py:59`, `app/chamados/services/validacao.py:769`, `app/chamados/tests/test_porta_validacao_pergunta.py:140`, `app/chamados/services/acoes_disputa.py:60`, `app/chamados/views.py:1106`, `app/chamados/models.py:3142`, `app/templates/chamados/partials/_card_atendimento.html:195`, `app/chamados/services/materializacao.py:979`.
3. **Dia na saída.** O reuso da pergunta encerrada devolve `_dia_fato` e passa pelo contrato dentro do `atomic`. A única recusa sem linha continua sendo a do dono desligado. A contagem exigida pela catraca continua em uma recusa. O teste novo cobra a mesma instância, o dia do juiz e a ausência de costura. Com os testes novos sobre a base, ele recebeu `(False, None)` onde esperava `(False, DIA)`. `app/chamados/models.py:3470`, `app/chamados/models.py:3506`, `app/chamados/models.py:3583`, `app/chamados/tests/test_e1_v15e_contrato_de_saida.py:129`, `app/chamados/tests/test_raiz_disputa_costura.py:164`.
4. **Vermelhos restantes.** `Consulta.only` faltava no dublê da consulta. Corrigida a projeção, o mesmo teste chegou ao dublê da conversa, que também ganhou o método real. No OS6, reproduzi `[] != [23]` e conferi que o evento já trazia o `AttributeError` de `PerguntaDoTurno` antes do INSERT. Na C48, o anexo mostra `cannot pickle 'module' object` ao reportar o subteste que caiu pelo mesmo `AttributeError`. Os 12 casos da C48 passaram após a correção do dublê. A serialização no runner paralelo fica [nao verificado]. `app/chamados/services/disputa_emissao.py:331`, `app/chamados/tests/test_cef_c1_sem_banco.py:104`, `app/chamados/tests/test_cef_c1_sem_banco.py:218`, `app/ponto/tests/test_os6_turno_aberto_saida.py:203`, `app/ponto/tests/test_os6_turno_aberto_saida.py:627`, `app/ponto/tests/test_saida_noturna_c48_sem_banco.py:308`.

**Contagem por módulo**

| Módulo | Base | Cópia |
|---|---:|---:|
| `chamados/tests/test_carimbo_colisao_d2_sem_banco.py:133` | 12, 11 erros | 12/12 |
| `chamados/tests/test_cef_c1_sem_banco.py:218` | 10, 4 erros | 10/10 |
| `chamados/tests/test_e1_v15e_contrato_de_saida.py:196` | 5, 2 falhas | 5/5 por AST |
| `chamados/tests/test_e4_expand.py:274` | 14, 3 erros | 14/14 |
| `chamados/tests/test_fio_k6_sem_banco.py:59` | 3, 1 erro | 3/3 |
| `chamados/tests/test_porta_validacao_pergunta.py:90` | 4, 1 falha | 4/4 por AST |
| `chamados/tests/test_raiz_disputa_costura.py:164` | 4, 1 erro, mais o RED novo sobre a base | 5/5 |
| `chamados/tests/test_saida_noturna_c45_sem_banco.py:141` | 10, 2 erros | 10/10 |
| `ponto/tests/test_atela_pergunta_sem_par.py:624` | 32, 1 erro | 32/32 |
| `ponto/tests/test_os6_turno_aberto_saida.py:119` | 8, 8 falhas | 8/8 |
| `ponto/tests/test_resolver_f1a.py:261` | 15, 12 erros | 15/15 |
| `ponto/tests/test_resolver_f1a_grade.py:246` | 2 verdes e 1 erro no POST isolado | 2/2 e POST isolado verde |
| `ponto/tests/test_saida_noturna_c48_sem_banco.py:308` | 12, 11 erros | 12/12 |

**Mutantes**

Os três patches passaram em `git apply --check` e foram exercitados em memória nos testes indicados abaixo. [nao verificado]

**Retirar o estado.** A catraca acusa exatamente `encerrada_desligamento` como ausente. `app/chamados/tests/test_porta_validacao_pergunta.py:164`.

```diff
--- a/app/chamados/services/validacao.py
+++ b/app/chamados/services/validacao.py
@@ -56,7 +56,6 @@
 # literais `{'estado': '...'}` do proprio arquivo e cobra que todos morem nesta linha.
 ESTADOS = ('validada', 'ja_validada', 'sem_resposta', 'implausivel',
            'nao_encontrada', 'nao_gravou', 'competencia_trancada', 'bloqueada_competencia', 'ja_no_espelho',
-           'encerrada_desligamento',  # A pergunta foi encerrada por desligamento.
            # c3 F1 (COMPLEMENTO-1 16/11): recusa por competencia ENTREGUE (juiz `competencia_entregue`, K6) -- estado
            # PROPRIO, o unico que tira o Validar; `bloqueada_competencia` (fechada/aprovada, F6) conserva o toque (O44)
            'bloqueada_competencia_entregue',
```

**Devolver o reuso sem o dia.** A catraca acusa a saída sem o dia do ponto e o teste novo recebe a recusa `sem_dia_na_saida`. `app/chamados/tests/test_e1_v15e_contrato_de_saida.py:198`, `app/chamados/tests/test_raiz_disputa_costura.py:169`.

```diff
--- a/app/chamados/models.py
+++ b/app/chamados/models.py
@@ -3580,7 +3580,7 @@
                 ex = _canonica(_linhas_do_fato) if _linhas_do_fato else None
                 if ex is not None:
                     if ex.encerrada_no_desligamento():
-                        return ex, False, _dia_fato
+                        return ex, False, None
                     # Volta 15b (aval E1-RETRATADA-NAO-E-FATO): a canonica que o fecho de X elegeu e sobre episodio
                     # RETRATADO (o fecho a admite sem dia pela ponte) -- reusa-la e reatar pergunta sobre retratada: a
                     # porta recusa DECLARADO antes de qualquer escrita (`BatidaRetratadaNaoEFato`), com ou sem destino.
```

**Responder sempre `False`.** O teste novo detecta a gravação indevida da célula e do chamado-destino na pergunta encerrada. `app/chamados/tests/test_raiz_disputa_costura.py:174`.

```diff
--- a/app/chamados/models.py
+++ b/app/chamados/models.py
@@ -3078,7 +3078,7 @@
     MENSAGEM_ENCERRADA_NO_DESLIGAMENTO = 'A pergunta foi encerrada por desligamento.'
 
     def encerrada_no_desligamento(self):
-        return self.via_resolucao == self.VIA_DESLIGAMENTO
+        return False
 
     VIA_PARIDADE_RECUSADA = 'paridade_recusada'  # HX-PARIDADE-SEM-VIA (20/08): fato de chao ja ocupa o dia; plantar faria par E-E/S-S
     # E1 item 4 (03/09, corte Ronald) — A CELULA ABSOLVEU O DIA.
```

## 17/12 14:01 · sessao d93eadc50c85 · BO-[nome]-DESTRAVA · construtor · origem=Code

RESUMO: bloqueia 1 | proximo: autorizar a carga em lote no juiz cadastral | onde: app/escala/models.py:1380

Parei na decisão 6. A carga de `FolgaDia` por meses civis inteiros já existe, mas o juiz único da folga indefinida recebe só a data e executa seu próprio `.exists()`. A lavra chega a esse juiz pelo leitor cadastral, que guarda o resultado por vínculo e mês. Com três vínculos 6×1 sem folga fixa, esse caminho ainda faz três consultas onde um vínculo faz uma. `app/escala/alimentacao.py:83` `app/escala/models.py:1380` `app/ponto/supra_juiz.py:221` `app/escala/services/cadastro_realidade.py:217`

A mudança precisa de `app/escala/models.py:1380` para o juiz aceitar a carga em lote e de `app/ponto/supra_juiz.py:162` para repassá-la ao juiz depois de selecionar o vínculo da data. Os dois arquivos estão fora da lista do brief. Isso preserva a fonte única exigida pelo selo cadastral. `app/escala/tests/test_f3_beco1_cadastro_entrou.py:3`

Parei antes de editar. Testes RED, mutantes e contagem executada de consultas para 1 e 3 pessoas [nao verificado]. [nao verificado]

## 17/12 13:59 · sessao 4a2d900de87e · WIZARD-FASE-ALCANCA-A-NAO-EXPORTADA · construtor · origem=Code

RESUMO: achado | proximo: Code rodar a suíte Django e os quatro REDs, Opus verificar | onde: app/escala/services/fase_na_tela.py:251

- **Vigência.** A guarda de `dias_que_mudam` chama `vinculo_cobre_a_data(ec_atual, desde)`. O censo apontou `calendario_de_fase` na base e passou nas quatro asserções na cópia, em execução isolada. A view lê a contagem para exibir a frase de que nada muda. `app/escala/services/fase_na_tela.py:251` · `app/escala/alimentacao.py:213` · `app/escala/tests/test_contract_juiz_escala.py:370` · `app/colaboradores/views_fase.py:118`
- **Guarda do zero.** A contagem continua exigindo vínculo ativo, do mesmo tipo e sem fim. Extraí a igualdade que decide a cópia do calendário padrão para `_dispensa_copia_do_calendario_padrao`, pois o censo conta comparações de início e fim feitas na mesma função. Os testes existentes cobram o fim preenchido, a troca de tipo, o zero no vínculo ativo e a cópia do calendário. `app/escala/services/fase_na_tela.py:206` · `app/escala/services/fase_na_tela.py:249` · `app/core/censo_pergunta2.py:86` · `app/colaboradores/tests/test_fase_12x36_tela.py:119` · `app/colaboradores/tests/test_fase_12x36_tela.py:572` · `app/colaboradores/tests/test_fase_12x36_tela.py:579` · `app/colaboradores/tests/test_fase_12x36_tela.py:599`
- **Docstring.** Registra que o vínculo ativo precisa cobrir `desde` e explica por que Salvar pode estender um vínculo com fim. O teste cobra o fim limpo e o plantão de 16/10 gravado. O template renderiza o aviso produzido pela view. `app/escala/services/fase_na_tela.py:219` · `app/colaboradores/tests/test_fase_12x36_tela.py:151` · `app/templates/colaboradores/partials/_fase_12x36.html:52`

A compilação em memória, `git diff --check` e os quatro `git apply --check` passaram. As sondas isoladas reproduziram os quatro REDs. Suíte Django, testes da c7 e REDs de ponta a ponta [nao verificado]. `app/escala/services/fase_na_tela.py:211` · `app/colaboradores/views.py:248` · `app/colaboradores/views.py:287`

### Mutantes independentes

**Sem a guarda do fim.** A sonda devolveu zero com `data_fim` preenchida. O teste cobra que a prévia omita a frase e verifica que Salvar grava o plantão de 16/10. `app/colaboradores/tests/test_fase_12x36_tela.py:153`

```diff
--- a/app/escala/services/fase_na_tela.py
+++ b/app/escala/services/fase_na_tela.py
@@ -247,7 +247,6 @@
         lote = plantoes_atuais if plantoes_atuais is not None else plantoes_do_vinculo_no_mes(ec_atual, mes, ano)
         plantao = {d for d in dias_mes if d in (lote if desde and d < desde else novo_mes)}
         if (ec_atual is not None and ec_atual.ativa and te.pk == ec_atual.tipo_escala_id
-                and ec_atual.data_fim is None
                 and desde is not None and vinculo_cobre_a_data(ec_atual, desde)
                 and not lote.tem_foto
                 and _dispensa_copia_do_calendario_padrao(te, ec_atual, desde)
```

**Salvar folgas volta ao relógio do processo.** A sonda selecionou janeiro e fevereiro. O teste compara as fotos de Salvar folgas com as da cópia, que exige dezembro de 2026 e janeiro de 2027. `app/colaboradores/tests/test_ui_vinculo_mostra_calendario.py:288`

```diff
--- a/app/colaboradores/views.py
+++ b/app/colaboradores/views.py
@@ -245,7 +245,8 @@
     from colaboradores.services.vinculo import trocar_calendario_de_folga
     trocar_calendario_de_folga(ec, cal, autor=request.user, motivo='tela do vinculo (escala-folgas)')
     from colaboradores.services.historico_vinculo import registrar_mudanca  # HX-HISTORICO-ESCALA
-    hoje = timezone.localdate()
+    from datetime import date
+    hoje = date.today()
     registrar_mudanca(ec.colaborador, 'folgas', _folga_antes, str(cal) if cal else 'padrao do template',
                       hoje, autor=request.user)
     prox_ano, prox_mes = (hoje.year + 1, 1) if hoje.month == 12 else (hoje.year, hoje.month + 1)
```

**Painel volta ao relógio do processo.** A sonda projetou janeiro e fevereiro. O teste compara as datas renderizadas com as fotos da cópia. `app/colaboradores/tests/test_ui_vinculo_mostra_calendario.py:290`

```diff
--- a/app/colaboradores/views.py
+++ b/app/colaboradores/views.py
@@ -284,7 +284,7 @@
     # Zero persistencia: eh_dia_trabalho() usa ancora do colab quando disponivel.
     import datetime as _dt
     from escala.models import AgendaDia as _AgendaDia
-    hoje = timezone.localdate()
+    hoje = _dt.date.today()
     agenda_14d = []
     if escala_ativa:
         # AgendaDia tem precedencia. Indexa por data pra evitar N+1.
```

**Sem a chamada da juíza.** A sonda de outubro devolveu `0` para `desde=02/10`, com vínculo ativo a partir de `10/10`. A cópia devolveu `None`. O teste existente cobra a ausência do aviso nessa prévia. `app/colaboradores/tests/test_fase_12x36_tela.py:556` · `app/colaboradores/tests/test_fase_12x36_tela.py:570`

```diff
--- a/app/escala/services/fase_na_tela.py
+++ b/app/escala/services/fase_na_tela.py
@@ -248,7 +248,7 @@
         plantao = {d for d in dias_mes if d in (lote if desde and d < desde else novo_mes)}
         if (ec_atual is not None and ec_atual.ativa and te.pk == ec_atual.tipo_escala_id
                 and ec_atual.data_fim is None
-                and desde is not None and vinculo_cobre_a_data(ec_atual, desde)
+                and desde is not None
                 and not lote.tem_foto
                 and _dispensa_copia_do_calendario_padrao(te, ec_atual, desde)
                 and desde not in lote.outros_inicios):
```

## 17/12 13:57 · sessao d892cf150790 · UI-SETAS-CLASSE · construtor · origem=Code

RESUMO: bloqueia 1 | proximo: obter do Code o Location dos dois 302 na base | onde: app/core/tests/test_setas_voltar_origem.py:105

O anexo registra `302 != 200` na primeira requisição à Folha dos dois testes (`app/core/tests/test_setas_voltar_origem.py:160` e `:216`). A view exige autenticação e o destino configurado para uma sessão inválida é `/login/` (`app/folha/views.py:432`, `app/config/settings/base.py:107`). O `Location` dos 302 reportados está [nao verificado]. A edição ficou pendente dessa confirmação.

- **Cura preparada.** Os dois métodos de dezembro fariam `force_login` antes do primeiro GET, seguindo os dois leitores que já renovam a sessão ao trocar a data (`app/core/tests/test_setas_voltar_origem.py:132`, `:141`, `:149` e `:206`). A proposta passou em `git apply --check`. RED reexecutado, GREEN e execução dos mutantes [nao verificado]. Os testes usam um banco PostgreSQL na configuração de CI (`app/config/settings/ci.py:6`).
- **Outro achado no censo.** `VoltaDoFechamentoTest` faz login só no `setUp` e tem cinco métodos que congelam outra data sem novo login. O efeito depende do relógio da suíte no `setUp` e está [nao verificado] (`app/folha/tests/test_volta_do_fechamento.py:62`, `:100`, `:163`, `:185`, `:193`, `:201`, `app/core/runner_quarentena.py:98`).

**Proposta de cura, pendente de confirmação**

```diff
--- a/app/core/tests/test_setas_voltar_origem.py
+++ b/app/core/tests/test_setas_voltar_origem.py
@@ -147,6 +147,7 @@
 
     @freeze_time('2026-12-25 12:00:00')
     def test_href_sem_js_ignora_o_recorte_da_url_e_volta_a_folha(self):
+        self.client.force_login(self.gestor)
         origem = reverse('folha:index')
         empresa = self.empresa.pk
         for entrada in (
@@ -204,6 +205,7 @@
 
     @freeze_time('2026-12-25 12:00:00')
     def test_clique_em_fechamento_respeita_a_escolha_nos_seletores(self):
+        self.client.force_login(self.gestor)
         origem = reverse('folha:index')
         empresa = str(self.empresa.pk)
         casos = (
```

**Mutante 1.** Remove o login de dezembro do teste sem JS. A asserção que deve derrubá-lo é a do primeiro GET à Folha (`app/core/tests/test_setas_voltar_origem.py:105` e `:160` na base). Aplicável sobre a proposta.

```diff
--- a/app/core/tests/test_setas_voltar_origem.py
+++ b/app/core/tests/test_setas_voltar_origem.py
@@ -147,7 +147,6 @@
 
     @freeze_time('2026-12-25 12:00:00')
     def test_href_sem_js_ignora_o_recorte_da_url_e_volta_a_folha(self):
-        self.client.force_login(self.gestor)
         origem = reverse('folha:index')
         empresa = self.empresa.pk
         for entrada in (
```

**Mutante 2.** Remove o login de dezembro do teste de clique nos seletores. A asserção que deve derrubá-lo é a do primeiro GET à Folha, antes do Chromium (`app/core/tests/test_setas_voltar_origem.py:105` e `:216` na base). Aplicável sobre a proposta.

```diff
--- a/app/core/tests/test_setas_voltar_origem.py
+++ b/app/core/tests/test_setas_voltar_origem.py
@@ -205,7 +205,6 @@
 
     @freeze_time('2026-12-25 12:00:00')
     def test_clique_em_fechamento_respeita_a_escolha_nos_seletores(self):
-        self.client.force_login(self.gestor)
         origem = reverse('folha:index')
         empresa = str(self.empresa.pk)
         casos = (
```

## 17/12 13:56 · sessao b56b12239f9e · ESMERIL-DA-FABRICA · verificador · origem=Code

RESUMO: bloqueia 5 | fila 3 | proximo: corrigir a prova de recusa e dar saída às reservas órfãs antes do pouso | onde: bin/acorda.py:296

## BLOQUEIO

1. **Uma linha de saída pode autorizar um segundo GO para o mesmo recibo.** A `RECUSA` da admissão registra a recusa antes do GO. O retry legítimo exige `FIM 75` com motivo de vez e espera 120 s. O furo está na origem desse motivo. Se o CLI devolver 75 e seu stderr contiver uma linha `CODEX_RESULTADO rc=75 motivo=SEM_VAGA`, o wrapper do verificador repassa esse stderr e pode devolver o 75 bruto. A ACORDA grava `SEM_VAGA`, e o juiz ignora a reserva anterior para entregar outro GO. O `.out` é compartilhado por etapa, e a leitura vai do offset até o EOF, sem conferir o inode nem o fim da saída da chamada. A trava e a reserva serializam as chamadas normais da ACORDA. O laudo `.md` segue para arquivo separado nesse caminho, mas texto vindo pelo stderr já basta. A recusa da própria admissão tem prova direta na meta, na pausa, na lease ou na resposta do titular. (`bin/acorda.py:247`, `bin/acorda.py:271`, `bin/acorda.py:296`, `bin/acorda.py:474`, `bin/acorda.py:502`, `bin/codex_pergunta.sh:1088`, `bin/codex_pergunta.sh:1099`, `bin/codex_pergunta.sh:1142`, `bin/codex_pergunta.sh:1162`, `bin/rc_sem_colher.py:548`, `bin/rc_sem_colher.py:619`, `bin/rc_sem_colher.py:771`)

2. **Uma reserva órfã antiga pode travar todos os pares da obra indefinidamente.** O leitor destacado libera a reserva quando grava `FIM`. Na falta dele, o cron de minuto reconcilia quando consegue provar as duas mortes, tomar as travas e confirmar a ausência de recibo novo. `SEM_GO` permite retry do mesmo par aos 180 s. `RESERVADO` sozinho, `LANCADO` legado sem `FIM`, PID `0`, início `?`, PID reaproveitado e leitor morto depois de o executor publicar um recibo novo podem ficar sem baixa automática. Republicar `PROXIMO` conserva o bloqueio, agora também para os pares independentes. É preciso uma baixa sob `lanca.lock`, com prova do destino da tentativa. A trilha de produção fornecida contém zero linhas de `disparos.tsv`. Quais obras ficariam presas após o pouso [nao verificado]. (`bin/acorda.py:358`, `bin/acorda.py:389`, `bin/acorda.py:410`, `bin/acorda.py:422`, `bin/acorda.py:486`, `bin/rc_sem_colher.py:332`, `bin/rc_sem_colher.py:614`, `bin/rc_sem_colher.py:623`, `app/config/crons.py:346`)

3. **A reconciliação pode gravar morte com um descendente vivo se o diretório da etapa tiver sido substituído.** Com o inode original no caminho, a lease herdada barra a morte. PID `0`, trilha antiga e erro de leitura de `/proc` como `EACCES` ficam incertos. `ENOENT` conta como morte do PID registrado. O contraexemplo é titular, executor e leitor mortos, descendente ainda com os descritores herdados, diretório original movido e etapa recriada no caminho com `lanca.sh` e sem recibo. A reserva guarda PIDs, inícios e recibo anterior. A reconciliação testa o inode que abriu **agora**, e a sondagem de vagas só vê as associadas à obra por JSON, registro que a admissão da ACORDA deixa sem publicar. Assim, ela pode tomar a trava do diretório novo e gravar `MORTE_SEM_RECIBO` enquanto o descendente mantém a original. Ocorrência no host [nao verificado]. (`bin/acorda.py:251`, `bin/acorda.py:259`, `bin/acorda.py:386`, `bin/acorda.py:415`, `bin/acorda.py:429`, `bin/acorda.py:521`, `bin/codex_admissao.py:268`, `bin/codex_admissao.py:294`, `bin/rc_sem_colher.py:332`, `bin/rc_sem_colher.py:1141`)

4. **Há recusas reais de vez que o novo leitor devolve como divergência.** No verificador, `ESPERA_SLOT` sai de `_recusa75` em texto humano. O trap emite `CODEX_RESULTADO` só para construtor, papel que a ACORDA exclui nessa porta. Na suíte direta, a trava também pode devolver 75 com mensagem própria, enquanto `_motivo` só inspeciona saída de verificador ou o par `.log`/`.fim` da volta. Os dois caminhos deixam de preservar a posição. Classificar exige a prova emitida por essas portas, vinculada à própria tentativa. (`bin/acorda.py:157`, `bin/acorda.py:172`, `bin/acorda.py:292`, `bin/codex_pergunta.sh:476`, `bin/codex_pergunta.sh:828`, `bin/codex_pergunta.sh:938`, `bin/trava_teste.sh:35`, `bin/rc_sem_colher.py:548`, `bin/rc_sem_colher.py:567`)

5. **Republicar o plano pode furar os 120 s da recusa de admissão.** Se a admissão gravar `RECUSA` em T, o plano for republicado com o mesmo par e recibo, e a vaga estiver livre no cron de T+60, `_vez` ignora a recusa da publicação anterior e permite o primeiro GO antes dos 120 s. A recusa original não entregou GO. Para uma tentativa sem `FIM`, ou com `FIM` comum e o mesmo par e recibo, a reserva ainda impede o segundo GO mesmo após republicação, morte do leitor ou recuo do relógio. Com a publicação preservada, o recuo adia a tentativa pela comparação de idade. (`bin/acorda.py:502`, `bin/acorda.py:509`, `bin/rc_sem_colher.py:614`, `bin/rc_sem_colher.py:639`, `bin/rc_sem_colher.py:771`, `bin/rc_sem_colher.py:780`)

## FILA

1. **`rc=1` comum, já decidido.** O sufixo `divergencia: motivo ausente` faz parecer que faltou uma prova de máquina para um vermelho comum. A colheita continua listando o recibo. A correção mínima é retornar diagnóstico vazio para `codigo == '1'` com motivo vazio e ajustar a expectativa dos selos. A decisão registrada no anexo já manda retirar o sufixo. (`bin/rc_sem_colher.py:552`, `bin/rc_sem_colher.py:682`, `bin/rc_sem_colher.py:1320`, `bin/tests/test_acorda.sh:949`, `x_9_red.txt:10`)
2. **Cauda sem quebra de linha.** A barreira global do cron já existia. O diff estende a suspensão à previsão de despacho do juiz. Um escritor que ainda esteja completando a linha libera a próxima passagem. Se abandonou a cauda, o próprio leitor de `FIM` e o cron recusam anexar mais eventos. O reparo fica com quem mantém a trilha, sob `lanca.lock`, sem prazo automático. (`bin/acorda.py:358`, `bin/acorda.py:365`, `bin/acorda.py:474`, `bin/acorda.py:484`, `bin/rc_sem_colher.py:359`, `bin/rc_sem_colher.py:711`)
3. **A espera só volta a consultar se o filtro de `.rc` deixar.** A chamada inicial é incondicional. No laço, um `FIM` de morte sozinho não satisfaz o `find` de `.rc` com `ctime` recente. Se nenhum recibo passar pelo filtro, a espera já aberta pode chegar ao teto de 300 s sem ler a morte. Esse filtro é da base. (`bin/disjuntor.py:4019`, `bin/acorda.py:429`)

## Censo, selo e custo

- **Leitores da trilha.** O parser de `rc_sem_colher.py` lê `LANCADO` legado com PID único, os detalhes novos e `FIM` com ou sem motivo. `colher_rc.py` reutiliza esse parser. A ACORDA o usa via `Acorda` e checa separadamente a quebra de linha final. Nos selos, `test_acorda.sh` tem leitores de colunas e prefixos compatíveis, mas `_rastro` exige cinco campos em `LANCADO` e reprova o PID único legado. `test_colher_rc.sh` lê eventos e prefixos e, nas verificações de despacho, exige sequências específicas da fixture. `test_rc_sem_colher.sh` escreve trilhas legadas de fixture e lê o veredito do juiz. Consumidores externos [nao verificado]. (`bin/rc_sem_colher.py:348`, `bin/rc_sem_colher.py:381`, `bin/rc_sem_colher.py:397`, `bin/colher_rc.py:113`, `bin/acorda.py:484`, `bin/tests/test_acorda.sh:162`, `bin/tests/test_acorda.sh:186`, `bin/tests/test_acorda.sh:204`, `bin/tests/test_acorda.sh:247`, `bin/tests/test_acorda.sh:831`, `bin/tests/test_colher_rc.sh:474`, `bin/tests/test_colher_rc.sh:1149`, `bin/tests/test_rc_sem_colher.sh:945`)
- **Caso 5.** O patch mantém a garantia de que o mesmo par não repete sem prova e muda a garantia do independente, que passa a esperar. Isso é coerente com a decisão 5 enquanto houver incerteza. O selo envelhece a reserva por 600 s e confirma que ela continua bloqueando. O controle de `SEM_GO` em outra fixture preserva o teste dos 180 s, mas deixa sem teste a saída do bloqueio na obra original. O caso 4 cobre a liberação com `FIM` normal. (`bin/tests/test_acorda.sh:351`, `bin/tests/test_acorda.sh:368`, `bin/tests/test_acorda.sh:388`, `bin/tests/test_acorda.sh:394`, `bin/tests/test_acorda.sh:409`)
- **Custo por consulta.** Sobre a leitura integral já existente, há parsing dos campos novos, um percurso pelos últimos registros de cada par para indexar mortes e, por elo avaliado, um percurso pelo histórico do par para achar recusas. A checagem entre pares passa a montar caminhos por obra. A foto do recibo de saída agora pode calcular SHA-256 até no elo terminal. Para uma reserva corrente bloqueada, o diagnóstico pode acrescentar até duas leituras de `/proc/*/stat`. A sondagem de leases da reconciliação e a leitura de `.out` rodam fora da consulta da espera. Tempo medido [nao verificado]. (`bin/rc_sem_colher.py:302`, `bin/rc_sem_colher.py:381`, `bin/rc_sem_colher.py:468`, `bin/rc_sem_colher.py:623`, `bin/rc_sem_colher.py:630`, `bin/rc_sem_colher.py:674`, `bin/rc_sem_colher.py:713`, `bin/acorda.py:350`, `bin/acorda.py:486`)
- **Mutante provável sobrevivente.** Trocar `seek(offset)` por `seek(0)` faria aceitar um marcador de chamada anterior. O RED de `LIMITE` usa uma chamada num `.out` novo, e o de `SEM_VAGA` injeta o primeiro `FIM` na trilha. Nenhum dos dois exige ignorar um marcador válido antes do offset. O caso que falta é um `.out` com `LIMITE` antigo seguido de uma chamada que devolve 75 sem prova própria. Sobrevivência por execução [nao verificado]. (`bin/acorda.py:298`, `bin/tests/test_colher_rc.sh:957`, `bin/tests/test_colher_rc.sh:972`, `bin/tests/test_colher_rc.sh:1050`)

Conferência estática da cópia, sem executar selos. A identidade Git do hash pedido e o estado da trilha viva ficam [nao verificado].

## 17/12 13:48 · sessao 9588330c3323 · BO-[nome]-DESTRAVA · verificador · origem=Code

RESUMO: bloqueia 5 | fila 2 | proximo: corrigir a oferta em competência trancada e certificar os cinco bloqueios | onde: app/folha/retrato_folha.py:1041

## Bloqueios

1. **A orientação nova contorna a tranca.** O C19 arquiva o dia trancado e deixa de oferecer ação. A lavra pode gravar `folga_do_mes` naquele mesmo dia, pois a seleção olha motivo e cadastro. A gaveta tira a data da revalidação pelo C19 e conta `com_botao` só pelo RBAC. A lavra de competência exportada também pode acrescentar a chave ao JSON do Retrato. O efeito verificado é na projeção e na oferta do botão. `app/chamados/services/tarefa_do_dia.py:239` `app/chamados/services/tarefa_do_dia.py:775` `app/escala/services/cadastro_realidade.py:208` `app/folha/retrato_folha.py:1041` `app/folha/management/commands/lavrar_retrato_folha.py:57`

2. **Em linha mista, o resumo perde ações e a mesma data pode dizer “Sem porta” com botão.** A própria fixture de três datas mantém **Validar no fio** como botão, mas `o_que_fazer` descarta os rótulos das portas visíveis quando encontra uma folga. Em outro caso admitido pelo código, a data chega com fio `nada`, fica em `dias_sem_porta` e ganha o botão do Plano. O HTML imprime “Sem porta” e a sonda conta “com botão da data”. O total de datas retidas continua igual. `app/folha/tests/test_bo_deise_destrava.py:219` `app/folha/retrato_folha.py:1054` `app/folha/retrato_folha.py:1118` `app/folha/fora_da_folha.py:268` `app/templates/folha/_retrato_o_que_fazer.html:47` `app/folha/management/commands/sondar_botoes_do_retrato.py:77`

3. **O `limbo_id` gravado por data pode apontar para outro vínculo.** Com troca de vínculo, o defeito é apurado no vínculo da data, mas o pai escolhido é o último LIMBO vivo da pessoa. Se o chamado foi aberto pelo vínculo novo, o mesmo ID é gravado no dia do vínculo anterior, embora o chamado identifique a escala e o template que o originaram. A gaveta usa o Plano e não usa esse ID. Ocorrências desse cruzamento em produção [nao verificado]. `app/ponto/supra_juiz.py:184` `app/chamados/services/limbo_folgas.py:214` `app/ponto/management/commands/detectar_ausencias.py:224` `app/folha/fora_da_folha.py:260` `app/folha/portas_retencao.py:249`

4. **A lavra acrescenta consultas que crescem com a frota.** Por empresa e competência, são **0** sem candidatas. Com candidatas, são **2 a 3** para células e vínculos, **+1** para LIMBO se houver folga indefinida e **+1 por par vínculo/mês civil 6x1 sem folga semanal** consultado. A rodada soma esses custos. Já existe carga em lote de `FolgaDia` por meses civis inteiros, e a nova chamada ainda usa `.exists()` por par. Isso deixa pendente o pedido da c1 de usar lote onde houver. Total observado na frota [nao verificado]. `app/escala/services/cadastro_realidade.py:193` `app/escala/services/cadastro_realidade.py:217` `app/escala/alimentacao.py:75` `app/escala/alimentacao.py:83` `app/escala/alimentacao.py:150` `app/ponto/supra_juiz.py:221` `app/escala/models.py:1380` `app/chamados/services/limbo_folgas.py:214`

5. **O dublê da c2 substitui a resposta inteira.** A c2 pediu alimentar `_carga_do_cadastro`. Essa borda segue na árvore e é chamada pela função movida na c3. O patch atual devolve `({}, {})` antes da seleção das candidatas e da leitura real por data. A asserção antiga de ausência da chave pega gravação incondicional, mas passa se a seleção ou a carga real estiver defeituosa. O BO cobre parte desse caminho com outras simulações. `app/folha/tests/test_os6_botao_do_dia.py:19` `app/folha/tests/test_os6_fio_unico_sem_banco.py:110` `app/folha/tests/test_os6_fio_unico_sem_banco.py:245` `app/folha/tests/test_retrato_porta_pelo_motivo.py:138` `app/escala/services/cadastro_realidade.py:217` `app/folha/tests/test_bo_deise_destrava.py:78`

## Cadastro, leitores e acervo

- **Juiz e data.** A seleção exige `espelho_indefinida`, exclui `PARCIAL_SEM_PERIODO` e só chama o juiz existente quando `folga_nao_definida` é verdadeira. O leitor em lote e o avulso usam o mesmo seletor de vínculo e `_insumos_do_vinculo`. A geradora válida responde pela data, inclusive na troca de vínculo, e a falta de vínculo devolve folga indefinida falsa. O cache é por vínculo, ano e mês civil. O desligado sai do universo de retenção e o afastado continua sujeito ao veredito gravado do dia. A competência pode cruzar o mês civil e o link usa mês e ano da própria data. `app/escala/services/cadastro_realidade.py:206` `app/ponto/management/commands/e6_oraculo.py:98` `app/ponto/supra_juiz.py:162` `app/ponto/supra_juiz.py:190` `app/escala/alimentacao.py:281` `app/folha/export.py:1337` `app/folha/export.py:1437` `app/ponto/janelas.py:66` `app/chamados/services/tarefa_do_dia.py:1086`
- **Leitores.** Gaveta e sonda consomem a orientação nova. A sonda muda a distribuição dos estados, com o mesmo universo de datas. O PDF do Retrato usa LED, motivos e dias. O PDF de retidos e o vigia do fio usam o universo anterior à publicação. O vigia de retido calado lê o dono mensal. Contador da barra, legenda e app seguem suas fontes atuais. Se “pacote” se refere às fotos de `simular_folha`, elas comparam TXT, motivo, horas e prontidão. Outro pacote [nao verificado]. `app/colaboradores/views.py:1074` `app/folha/management/commands/sondar_botoes_do_retrato.py:54` `app/folha/views_retrato.py:437` `app/folha/views.py:845` `app/chamados/services/vigia_fio.py:584` `app/folha/vigia_retido_calado.py:77` `app/folha/retrato_folha.py:149` `app/folha/retrato_folha.py:1158` `app/chamados/services/pergunta_no_app.py:121` `app/folha/management/commands/simular_folha.py:202`
- **Hash, dinheiro e relavra.** A chave altera o JSON do Retrato. `--apply` substitui a foto da empresa e competência incondicionalmente, mesmo com os demais dados iguais. O placar ontem/hoje conta fotos, e o hash do TXT lê o conteúdo montado pelo exportador. A chave fica fora de status, fio, dono mensal e cálculo financeiro. `app/folha/retrato_folha.py:1263` `app/folha/management/commands/lavrar_retrato_folha.py:72` `app/folha/retrato_folha.py:780` `app/folha/export.py:766`
- **Foto antiga e correção posterior.** Sem a chave, a gaveta segue o leitor anterior. A orientação nova lê a foto, e as outras ações ainda passam pelo C19 vigente. Se a folga for definida depois, a frase e o botão antigos continuam até a próxima lavra bem-sucedida daquela empresa e competência. A rodada automática cobre a janela atual e a anterior. Fora delas, o código não dá prazo para atualização sem lavra explícita. Horário e execução efetiva em produção [nao verificado]. `app/folha/retrato_folha.py:1040` `app/folha/retrato_folha.py:1123` `app/folha/retrato_folha.py:1405` `app/config/crons.py:1769` `app/folha/management/commands/lavrar_retrato_folha.py:54`
- **Permissão e dados.** Na gaveta, o Plano exige `ver_escalas` e `editar_escalas`. O DP padrão recebe encaminhamento na data. Há um link anterior no hub, acessível ao DP por `gerir_usuarios`, para uma página que permite leitura com `ver_escalas`; os POSTs exigem edição. A chave nova persiste data, empresa, classificação e ID interno do chamado. O HTML auditado não expõe o ID nem recebe nome ou CPF pela chave. `app/colaboradores/views.py:991` `app/folha/retrato_folha.py:1054` `app/colaboradores/mixins.py:363` `app/core/views_config.py:12` `app/templates/core/config/hub.html:49` `app/escala/views_plano_folgas.py:35` `app/escala/views_plano_folgas.py:133` `app/escala/views_plano_folgas.py:179` `app/folha/portas_retencao.py:289` `app/templates/folha/_retrato_o_que_fazer.html:71`

## RED e fila

- **RED.** O `x_9` registra 3.032 testes com `rc=0`. Sem gravação ou com todas as folgas dadas como definidas, caem os seis testes novos: admin, DP, linha mista, outras causas, foto antiga seguida de relavra e leitura da orientação. Os mutantes específicos atingem parcial, gravação indevida, portão e releitura. O mutante da c4 dá um erro no caso esperado; o import real está dentro de `if folgas`. Os rastros completos das asserções e dos oito erros adicionais do mutante de releitura [nao verificado]. `x_9_red.txt:1` `app/folha/tests/test_bo_deise_destrava.py:185` `app/folha/tests/test_bo_deise_destrava.py:219` `app/folha/tests/test_bo_deise_destrava.py:243` `app/folha/retrato_folha.py:1061` `app/chamados/tests/test_e3_degrau_dono_e_porta.py:944`
- **Mutantes que faltam.** Ignorar a tranca; retirar o verbo de outro dia só do resumo; renderizar “Sem porta” junto do botão; usar o mesmo vínculo ou mês para duas datas; anexar ao dia antigo o LIMBO do vínculo novo; trocar a carga de folgas em lote por uma consulta por par. O teste novo usa um vínculo simulado, devolve o contexto no lugar do HTML e não confronta o placar da sonda. `app/folha/tests/test_bo_deise_destrava.py:78` `app/folha/tests/test_bo_deise_destrava.py:154` `app/folha/tests/test_bo_deise_destrava.py:219`
- **Fila 2, da base.** `classificar_export` ainda pode ler o próprio dia enquanto o detalhamento recebe o dia da borda. A composição da carga de células, geradoras e vínculos já existia em dois sítios. O diff reaproveita um deles. O juiz cadastral e o significado de `fio` e `dono` seguem os existentes. `app/folha/fora_da_folha.py:141` `app/folha/export.py:1394` `app/escala/services/cadastro_realidade.py:186` `app/escala/alimentacao.py:365` `app/folha/retrato_folha.py:1272`

Os oito arquivos tocados conferem com os blobs finais do diff fornecido. A identidade do commit e a execução independente da suíte ficam [nao verificado]. O alcance em produção fica restrito ao recorte raspado, que relata 398 pessoa-dias de 63 pessoas com a frase de resposta e sem link na gaveta do admin. `x_1_diff.txt:1` `x_2_brief_c1.md:7` [nao verificado]

## 17/12 13:44 · sessao a0b856233c13 · ESMERIL-DA-FABRICA · verificador · origem=Code

RESUMO: bloqueia 5 | fila 4 | proximo: corrigir o oráculo e isolar as escritas em cópia | onde: bin/codex_runner_compara.py:82

## BLOQUEIO

1. **O oráculo deixa o construtor passar por uma origem que o wrapper recusaria.** A fixture cria um repositório bare, simula a resolução da ref e encerra o recorte de validação logo antes de `[ -n "$VAGA" ]`. No wrapper integral, esse common-dir deixa `VAGA` vazia e a chamada sai com `2 PRE_CHECK`, sem executor. Na projeção, casos como `timeout_acima_teto` chegam ao replay e podem sair `IGUAL`. Outro falso verde possível é combinar `--construtor` em papel de leitura com uma saída em `logs/<OBRA>/final/`. O wrapper recusa o destino antes do trap, sem marcador. A projeção e o runner pulam essa fronteira e podem concordar no `2 PRE_CHECK` **com** marcador pela flag. (`bin/codex_runner_compara.py:46`, `bin/codex_runner_compara.py:85-96`, `bin/codex_runner_compara.py:133-155`, `bin/codex_runner.py:288-297`, `bin/codex_pergunta.sh:130-138`, `bin/codex_pergunta.sh:167-189`, `bin/codex_pergunta.sh:253`, `bin/codex_pergunta.sh:547-553`)

2. **A projeção substitui o estado e o fecho que determinam o resultado.** Ela fixa `_CPUSET=0`, usa a pergunta crua como `CAB`, abre JSONL e stderr por nome, roda o replay sem o titular e injeta `RECUSA` com `_PROMO=""`. O wrapper monta `CAB`, lê o cpuset da fonte, usa descritores validados, entrega `GO` ao titular e tenta promover a resposta antes de decidir lease, inventário e `LIMITE`. Com evidência de quota e promoção falha, o wrapper sai `3 FALHA_TRILHA`; a projeção pode concordar com o runner em `75 LIMITE`. O teste de rc bruto zero também faz os dois concordarem em `3 FALHA_OPERACIONAL` por corte de sombra. O wrapper pode publicar `.id` e terminar em `0 OK`, ou terminar em `3 FALHA_TRILHA` se o fecho falhar. O trap de sombra só imprime o marcador, e o observador coleta ocorrências sem exigir que o marcador seja a última linha, como faz o selo. (`bin/codex_runner_compara.py:94-128`, `bin/codex_runner_compara.py:239-243`, `bin/codex_runner.py:256-265`, `bin/codex_runner.py:298-313`, `bin/codex_pergunta.sh:800-831`, `bin/codex_pergunta.sh:888-913`, `bin/codex_pergunta.sh:995-1023`, `bin/codex_pergunta.sh:1070-1090`, `bin/codex_pergunta.sh:1094-1157`, `bin/codex_pergunta.sh:1175-1194`, `bin/tests/test_codex_n_vagas.sh:350-353`)

3. **A matriz fixa o locale que determina se há `LIMITE`.** Com rc `7` e stderr contendo apenas `é429é`, o `\b429\b` pode casar em `LC_ALL=C` e deixar de casar num locale UTF-8 em que `é` seja letra. Os dois lados da matriz recebem `C`; o trecho integral usa o locale da chamada. Há também uma diferença de bytes: a substituição de comando em `MSG="$(…)"` descarta NUL, enquanto o runner preserva esse byte na trilha. Locale efetivo do vivo e ocorrência desses dados em produção [nao verificado]. (`bin/codex_runner_compara.py:158-174`, `bin/codex_pergunta.sh:1148-1157`, `bin/codex_runner.py:210-219`, `bin/codex_runner.py:245-250`)

4. **O comparador pode escrever no `bin/` vivo.** `BIN` é a pasta do arquivo real do comparador. Se esse arquivo estiver no `bin/` vivo, a execução cria ali `sombra-runner-*`, com repositório, logs e as duas cópias da fixture. O gerenciador de contexto limpa na saída normal e nas exceções que desenrolam o contexto. Com `SIGKILL` no processo do comparador, a limpeza não roda e a pasta pode ficar. O diretório corrente e o caminho do wrapper passado por argumento não restringem esse destino. (`bin/codex_runner_compara.py:15-16`, `bin/codex_runner_compara.py:146-155`, `bin/codex_runner_compara.py:250-269`, `bin/codex_runner_compara.py:295-310`)

5. **As entradas com executor injetado aceitam destinos fora da cópia.** No fluxo normal da matriz, `taskset` vira replay, o runner recebe o mesmo executor falso e o trecho de vaga fica de fora. O CLI direto do runner recusa antes da execução por falta do estado e do executor. Já `rodar()` aceita um executor sem verificar que seja falso, grava nos caminhos de `Preparado` e resolve `CODEX_LOGD` sem confiná-lo à raiz. Assim, até um executor falso pode causar escrita em `logs/` vivo se receber esses destinos. O modo interno `--replay` também abre a trilha ao lado de `SOMBRA_CASO` antes de conferir `-o`; o modo interno `--runner` carrega o arquivo indicado e deriva os destinos da fonte recebida. CLI real ou tomada de vaga pelos dois arquivos no fluxo entregue [nao verificado]; a chamada do executor real e a admissão estão nos trechos do wrapper que a matriz pula. (`bin/codex_runner.py:117-125`, `bin/codex_runner.py:232-235`, `bin/codex_runner.py:296-324`, `bin/codex_runner_compara.py:89-98`, `bin/codex_runner_compara.py:178-215`, `bin/codex_runner_compara.py:329-336`, `bin/codex_pergunta.sh:671-710`, `bin/codex_pergunta.sh:1070-1090`)

## FILA

1. **Precedência e RED.** Nas checagens compartilhadas, a ordem coincide: CLI → origem/ref → obra → papel → `--encadeia` → teto por papel → timeout → sonda → anexos → checagens iniciais do construtor. A fronteira de saída e a topologia do construtor quebram a equivalência descrita no bloqueio 1. Com estado injetado, o runner pula essas recusas e pode sair por `LIMITE` ou `INVENTARIO` antes de emitir `FORA_ESCOPO`. A lista nominal do brief aparece na matriz, mas os pares de inválidas cobrem só ref × obra, papel × timeout e `--encadeia` × timeout. Falta, por exemplo, **sonda inexistente + anexo inexistente**. Um mutante que verifica anexos antes da sonda sobreviveria aos 26 casos. O anexo registra 26 iguais e os 26 mutantes fornecidos detectados contra a projeção. (`bin/codex_pergunta.sh:112-189`, `bin/codex_pergunta.sh:253`, `bin/codex_pergunta.sh:547-553`, `bin/codex_runner.py:143-189`, `bin/codex_runner.py:256-265`, `bin/codex_runner.py:288-306`, `bin/codex_runner_compara.py:38-69`, `x_2_brief.md:33-35`, `x_4_mutantes.txt:1-27`)

2. **A regex pode ler um teto errado em silêncio.** Se uma recalibração acrescentar `sonda) TETO_S=900;;` **antes** de `leitura|censo|sonda) TETO_S=1179;;` e esquecer de retirar `sonda` do grupo, o Bash aplica a primeira alternativa, `900`. O dicionário Python sobrescreve a chave com a última, `1179`, e aceita a tabela. A matriz atual não executa o papel `sonda`. (`bin/codex_pergunta.sh:158-161`, `bin/codex_runner.py:23-30`, `bin/codex_runner_compara.py:38-69`)

3. **O zero do runner existe na ajuda.** Com o wrapper desta cópia, rc classificado `0` vira recusa `3`, com `FALHA_OPERACIONAL` quando há marcador. `--help` sai `0` pelo `argparse` antes de `rodar()` e imprime ajuda. Há ainda um zero possível pela API injetada se a fonte fornecida declarar `LIMITE=0`: a extração aceita `0` e a recusa por quota devolve esse valor diretamente. (`bin/codex_pergunta.sh:108`, `bin/codex_runner.py:31`, `bin/codex_runner.py:260-265`, `bin/codex_runner.py:305-324`)

4. **Próxima fatia, guarda 3, em cópia e sombra.** Resolver pergunta e anexos uma vez, preservar a ordem, montar os bytes do prompt e usar lista de nomes e envelope locais de teste. Conferir que o wrapper passa um argumento ao envelope padrão e recusa sonda no construtor. (`bin/codex_pergunta.sh:123-126`, `bin/codex_pergunta.sh:162-166`, `bin/codex_pergunta.sh:551`, `bin/codex_pergunta.sh:832-913`, `bin/sonda_leitura.sh:55-71`, `x_6_aval.txt:1`)  
   **CENSO FECHADO** — leitores: censo do construtor, raspagem da pergunta para `ini`, agregador de anexos e stdin do executor. Escritores: wrapper para bruto, recorte e `CAB`; `raspar_publico.py` para `SESSAO.md`. (`bin/codex_pergunta.sh:669`, `bin/codex_pergunta.sh:841-858`, `bin/codex_pergunta.sh:873-913`, `bin/codex_pergunta.sh:1074-1089`, `bin/raspar_publico.py:19-40`)  
   **RED** — comparar bytes, ordem e argv; cruzar sonda e anexo inválidos; injetar falha de lista e de envelope, UTF-8 inválido e UTF-8 válido com NUL; medir 299.999, 300.000 e 300.001 bytes **após** a raspagem, inclusive corte multibyte. Exigir zero chamadas nos casos recusados e um mutante que cada caso derrube. A troca segue condicionada ao aval do Ronald. (`bin/codex_pergunta.sh:162-166`, `bin/codex_pergunta.sh:873-913`, `bin/raspar_publico.py:25-40`, `bin/tests/test_codex_sonda.sh:105-131`, `x_6_aval.txt:1`)

**Selos.** A leitura estática não mostrou selo que fique vermelho só pela presença dos dois `.py`. Os censos `#G` e `#V` leem o wrapper e as fontes nomeadas; o `JUIZ-FECHADA` enumera os 12 caminhos e os selos de `bin/tests/` que os nomeiam. As varreduras de `bin/*.py` conferidas procuram recortes do topo do `RELATO` ou uma âncora específica, ausentes dos dois arquivos. Execução dos selos, equivalência com o wrapper integral e identidade Git da cópia no hash informado [nao verificado]. (`bin/tests/test_codex_pergunta.sh:1533-1534`, `bin/tests/test_codex_n_vagas.sh:1368-1372`, `bin/tests/test_wrapper2_lista_fechada.sh:18-45`, `bin/tests/test_parei_estaciona_so_a_obra.sh:426-459`, `bin/tests/test_vigia_arvore_delega_no_relato.sh:29`, `bin/tests/test_vigia_arvore_delega_no_relato.sh:62-71`)

## 17/12 13:42 · sessao 546ac8368f5a · ESMERIL-DA-FABRICA · construtor · origem=Code

RESUMO: verde | proximo: Code conferir o RED-CERTO e Opus aplicar o patch do selo fechado | onde: bin/tests/test_colher_rc.sh:972

O selo `test_colher_rc.sh` saiu com `rc=0` usando repositório, relógio e lançadores fictícios. Os seis REDs falharam na base e cada mutante abaixo fez seu caso sair com `rc=1` pela asserção esperada. A certificação do Code, o laudo do Opus, os selos fechados e o efeito em produção ficam [nao verificado]. (`bin/tests/test_colher_rc.sh:972`, `bin/tests/test_colher_rc.sh:1173`)

| Decisão | Causa, cura e leitores |
|---|---|
| Motivo | O juiz recebia o código sem a prova da causa. O leitor do executor agora vincula o marcador da chamada ou o fim do log da volta ao `FIM`. O juiz confronta o código com o recibo e indica motivo ausente, ilegível ou contraditório. A colheita V6 reaproveita o diagnóstico. (`bin/acorda.py:292`, `bin/acorda.py:333`, `bin/rc_sem_colher.py:552`, `bin/rc_sem_colher.py:657`, `bin/colher_rc.py:121`) |
| Vez | A recusa encerrava a oportunidade do elo. A recusa provada preserva o gatilho, mantém a etapa e reabre a janela a partir do registro. O disparo espera 120 s e a recusa da própria admissão usa o mesmo relógio. A espera e a colheita consultam o juiz. (`bin/acorda.py:234`, `bin/acorda.py:502`, `bin/rc_sem_colher.py:627`, `bin/rc_sem_colher.py:771`, `bin/rc_sem_colher.py:947`) |
| Limite e falha | O motivo se perdia na devolução. `LIMITE` inclui o papel e encerra a rota automática. Os códigos 3, 71 e 124 devolvem a etapa com diagnóstico. O juiz mostra a pendência na trilha de colheita, e a marca V6 encerra a cobrança do recibo. (`bin/rc_sem_colher.py:552`, `bin/rc_sem_colher.py:657`, `bin/rc_sem_colher.py:1321`, `bin/tests/test_colher_rc.sh:1035`, `bin/tests/test_colher_rc.sh:1050`) |
| Morte e incerteza | A morte dependia do `FIM` do leitor. A reconciliação confere os dois PIDs e seus instantes de início, a meta, a lease e o recibo antes de gravar um único `FIM` de supervisão. O juiz expõe a etapa em `OBRA PARADA`. A autoria de `r.rc` continua no lançador. A reserva incerta segura outro GO da mesma obra, inclusive quando o plano troca de par. (`bin/acorda.py:386`, `bin/acorda.py:402`, `bin/rc_sem_colher.py:610`, `bin/rc_sem_colher.py:1030`) |
| Disparo | O julgamento do lançador continua na porta tipada. `RESERVADO` precede o GO e o juiz reaplica a prova do par antes da execução. (`bin/acorda.py:96`, `bin/acorda.py:497`, `bin/acorda.py:509`, `bin/rc_sem_colher.py:799`) |

### Mutantes contra a candidata

**SEM_VAGA perde a posição.** Apaga o reconhecimento da recusa provada. O selo volta a cobrar a sessão. (`bin/tests/test_colher_rc.sh:972`)

```diff
--- a/bin/rc_sem_colher.py
+++ b/bin/rc_sem_colher.py
@@ -547,5 +547,5 @@
     @staticmethod
     def _sem_vez(t):
-        return len(t.fim) >= 3 and t.fim[0] == '75' and t.fim[1].isdigit() and t.motivo in AC.SEM_VEZ
+        return False
 
     @staticmethod
```

**Todo 75 vira LIMITE.** Apaga a exigência da prova do motivo. O 75 sem marcador sai como limite. (`bin/tests/test_colher_rc.sh:1035`)

```diff
--- a/bin/rc_sem_colher.py
+++ b/bin/rc_sem_colher.py
@@ -551,5 +551,5 @@
     @staticmethod
     def _diagnostico(codigo, motivo='', papel=''):
-        if motivo == 'LIMITE' and codigo == '75':
+        if codigo == '75':
             return f'{papel}: LIMITE'
         divergencia = {
```

**LIMITE perde a prova do verificador.** Descarta o marcador válido. A devolução perde o papel e o motivo esperados. (`bin/tests/test_colher_rc.sh:1050`)

```diff
--- a/bin/acorda.py
+++ b/bin/acorda.py
@@ -303,5 +303,6 @@
                 elif linha.startswith(b'codex: LIMITE'):
                     m = re.fullmatch(rb'codex: LIMITE \(rc=75\)(?: -- [^\r\n]+)?\n', linha)
-                    provas.add(('75', 'LIMITE') if m else ('', 'MOTIVO_ILEGIVEL'))
+                    if not m:
+                        provas.add(('', 'MOTIVO_ILEGIVEL'))
     fim_volta = volta.with_suffix('.fim') if volta else None
     if (volta and _arquivo(volta) and _arquivo(fim_volta)
```

**Morte exige `r.rc`.** Faz a ausência do recibo impedir a reconciliação. As duas passagens ficam sem `FIM`. (`bin/tests/test_colher_rc.sh:1079`)

```diff
--- a/bin/acorda.py
+++ b/bin/acorda.py
@@ -420,5 +420,5 @@
             if not ADM._tenta(lease) or not ADM._mesmo_inode(lease, etapa):
                 continue
-            if os.path.lexists(recibo) and (not t.saida_anterior or identidade(recibo) != t.saida_anterior):
+            if not os.path.lexists(recibo) or (not t.saida_anterior or identidade(recibo) != t.saida_anterior):
                 continue
             if t.estados() != ('morto', 'morto'):
```

**Lease viva vira morte.** Remove a prova de disponibilidade da trava da etapa. A reconciliação grava `FIM` com a lease presa. (`bin/tests/test_colher_rc.sh:1094`)

```diff
--- a/bin/acorda.py
+++ b/bin/acorda.py
@@ -418,5 +418,5 @@
                 continue
             lease = ADM._abre_wt(etapa)
-            if not ADM._tenta(lease) or not ADM._mesmo_inode(lease, etapa):
+            if not ADM._mesmo_inode(lease, etapa):
                 continue
             if os.path.lexists(recibo) and (not t.saida_anterior or identidade(recibo) != t.saida_anterior):
```

**PID reaproveitado vira execução viva.** Remove a comparação do instante de início. O juiz perde a indicação de reaproveitamento. (`bin/tests/test_colher_rc.sh:1122`)

```diff
--- a/bin/acorda.py
+++ b/bin/acorda.py
@@ -395,6 +395,4 @@
     except (OSError, ValueError, IndexError):
         return 'incerto'
-    if str(atual) != inicio:
-        return 'reaproveitado'
     return 'morto' if estado in ('Z', 'X') else 'vivo'
 
 
```

### Patch para o Opus

O selo fechado precisa ler o detalhe novo da trilha, exercer a espera do novo par da mesma obra e esperar o diagnóstico no recibo vermelho. O controle de `SEM_GO` roda em fixture própria para isolar a reserva sem prova. Aplicação e execução deste patch [nao verificado]. (`bin/tests/test_acorda.sh:182`, `bin/tests/test_acorda.sh:328`, `bin/tests/test_acorda.sh:376`, `bin/tests/test_acorda.sh:938`)

```diff
--- a/bin/tests/test_acorda.sh
+++ b/bin/tests/test_acorda.sh
@@ -182,5 +182,12 @@
         if (n != 3 || d[2] !~ /^[0-9]+:[0-9a-f]{64}$/ || d[3] !~ /^(red|mutantes|inteira|verificador)$/) ruim(); next }
-      $2 == "LANCADO" { if ($7 !~ /^[0-9]+$/) ruim(); pid[par] = $7; next }
+      $2 == "RECUSA" {
+        if (n != 6 || d[1] !~ /^[0-9a-f]{40}$/ || d[5] !~ /^(SEM_VAGA|META_OCUPADA|PAUSADO)$/ ||
+            d[6] !~ /^[0-9]+[.][0-9]+$/) ruim(); next }
+      $2 == "LANCADO" {
+        if (n != 5 || d[1] !~ /^[0-9]+$/ || d[2] !~ /^([0-9]+|[?])$/ || d[3] !~ /^[0-9]+$/ ||
+            d[4] !~ /^([0-9]+|[?])$/ || d[5] !~ /^(-|[0-9]+:[0-9a-f]{64})$/) ruim()
+        pid[par] = d[1]; next }
       $2 == "FIM" {
-        if ((n != 4 && n != 7) || d[1] != pid[par] || d[2] !~ /^[0-9]+$/ || d[3] !~ /^[0-9]{19}$/ ||
+        if (d[n] ~ /^motivo=[A-Z0-9_]+$/) --n
+        if ((n != 4 && n != 7) || d[1] != pid[par] || d[2] !~ /^([0-9]+|[?])$/ || d[3] !~ /^[0-9]{19}$/ ||
             d[4] !~ /^(-|[0-9]+:[0-9a-f]{64})$/) ruim(); next }
@@ -328,3 +335,3 @@
   _rastro "$aberto"
-  # Sem FIM, o par que divide o gatilho ou o lancador espera. O par independente anda.
+  # A lease do elo sem FIM segura o novo GO da mesma obra, inclusive com outro par.
   mkdir -p "$O/red2"
@@ -341,11 +348,13 @@
   _passa
-  _espera_contador 2
-  _rastro "$aberto" "$(_par red2 inteira2)"
-  # Com o FIM e o alvo livre, o par distinto anda. O mesmo par, com o mesmo gatilho, nao repete.
+  _rastro "$aberto"
+  _igual contador 1 "$(_linhas "$C")"
   : > "$A/ctl/inteira.libera"
   fim=$(_evento FIM red inteira)
-  _rastro "$aberto" "$(_par red2 inteira2)" "$fim"
-  _plano red inteira
-  _passa
-  _rastro "$aberto" "$(_par red2 inteira2)" "$fim"
+  _rastro "$aberto" "$fim"
+  _passa
+  _espera_contador 2
+  _rastro "$aberto" "$fim" "$(_par red2 inteira2)"
+  _plano red inteira
+  _passa
+  _rastro "$aberto" "$fim" "$(_par red2 inteira2)"
   _quieto 2
@@ -354,3 +363,3 @@
   _espera_contador 3
-  _rastro "$aberto" "$(_par red2 inteira2)" "$fim" "$(_par red2 inteira)"
+  _rastro "$aberto" "$fim" "$(_par red2 inteira2)" "$(_par red2 inteira)"
   _quieto 3
@@ -376,4 +385,4 @@
   _passa
-  _espera_contador 1
-  _rastro "$(_evento RESERVADO red inteira)" "$(_par red2 inteira2)"
+  _rastro "$(_evento RESERVADO red inteira)"
+  _quieto 0
   # Vencida e republicada, a reserva sem LANCADO nem SEM_GO continua sem prova de que o GO nao saiu.
@@ -382,5 +391,6 @@
   _passa
-  _rastro "$(_evento RESERVADO red inteira)" "$(_par red2 inteira2)"
-  _quieto 1
-  # SEM_GO: o titular responde que o executor nao subiu (a saida dele e um diretorio). So essa prova libera, aos 180 s.
+  _rastro "$(_evento RESERVADO red inteira)"
+  _quieto 0
+  # Controle em outra fixture. SEM_GO comprova que o executor nao subiu.
+  _arvore 5-sem-go
   mkdir -p "$O/red3" "$A/logs/acorda/OBRA-SELO.inteira3.out"
@@ -391,3 +401,3 @@
   sem_go=$(_evento RESERVADO red3 inteira3; _evento SEM_GO red3 inteira3)
-  _rastro "$(_evento RESERVADO red inteira)" "$(_par red2 inteira2)" "$sem_go"
+  _rastro "$sem_go"
   rmdir "$A/logs/acorda/OBRA-SELO.inteira3.out"
@@ -396,8 +406,8 @@
   _passa
-  _rastro "$(_evento RESERVADO red inteira)" "$(_par red2 inteira2)" "$sem_go"
-  _quieto 1
+  _rastro "$sem_go"
+  _quieto 0
   _envelhece inteira3 180
   _passa
-  _espera_contador 2
-  _rastro "$(_evento RESERVADO red inteira)" "$(_par red2 inteira2)" "$sem_go" "$(_par red3 inteira3)"
+  _espera_contador 1
+  _rastro "$sem_go" "$(_par red3 inteira3)"
 )
@@ -938,3 +948,5 @@
   _orfao "$A/devolvido"
-  _igual "devolvido ($1)" "RC SEM COLHER OBRA-SELO $fica/r.rc $(date -r "$O/$fica/r.rc" +%H:%M) rc=$4" \
+  local detalhe=''
+  if [[ "$4" == 1 ]]; then detalhe=' (divergencia: motivo ausente)'; fi
+  _igual "devolvido ($1)" "RC SEM COLHER OBRA-SELO $fica/r.rc $(date -r "$O/$fica/r.rc" +%H:%M) rc=$4$detalhe" \
     "$(cat "$A/devolvido")"
```

## 17/12 13:38 · sessao b0421a8cd7e4 · ESMERIL-DA-FABRICA · construtor · origem=Code

RESUMO: verde 26 | proximo: Code conferir a matriz e os mutantes na copia | onde: bin/codex_runner_compara.py:38

A matriz em sombra saiu com **26 iguais, 0 divergentes e 0 sem execução**. Cada um dos **26 mutantes** foi executado isoladamente no caso correspondente e produziu **0 iguais, 1 divergente e 0 sem execução**, com rc `1`. Uma entrada sem trechos reconhecíveis do wrapper produziu zero casos executados e rc `3`. A certificação fica com o Code e o Opus. [bin/codex_runner_compara.py:38](/home/ronald/wt-codex-esmeril-da-fabrica-132819/bin/codex_runner_compara.py:38) [bin/codex_runner_compara.py:288](/home/ronald/wt-codex-esmeril-da-fabrica-132819/bin/codex_runner_compara.py:288)

| Decisão | Entrega |
|---|---|
| 1 | O runner valida CLI, origem, obrigatórias, papel e timeout. Ao alcançar a fatia seguinte, emite `FORA_ESCOPO`. Um `0` classificado sai com rc `3` e motivo `FALHA_OPERACIONAL`. [bin/codex_runner.py:90](/home/ronald/wt-codex-esmeril-da-fabrica-132819/bin/codex_runner.py:90) [bin/codex_runner.py:280](/home/ronald/wt-codex-esmeril-da-fabrica-132819/bin/codex_runner.py:280) |
| 2 | O comparador passa o executor falso como argumento do runner. A chamada direta sem executor e estado preparado recusa com `FORA_ESCOPO`. [bin/codex_runner.py:296](/home/ronald/wt-codex-esmeril-da-fabrica-132819/bin/codex_runner.py:296) [bin/codex_runner_compara.py:178](/home/ronald/wt-codex-esmeril-da-fabrica-132819/bin/codex_runner_compara.py:178) |
| 3 | O comparador recebe os dois caminhos e cria duas cópias independentes do mesmo estado inicial, com repositório local, logs, temporários e relógio fixo. O oráculo executa trechos Bash do wrapper com a resolução da ref, o prompt e o veredito de inventário fornecidos pela fixture. A execução integral do wrapper e das fases intercaladas fica [nao verificado]. [bin/codex_runner_compara.py:82](/home/ronald/wt-codex-esmeril-da-fabrica-132819/bin/codex_runner_compara.py:82) [bin/codex_runner_compara.py:146](/home/ronald/wt-codex-esmeril-da-fabrica-132819/bin/codex_runner_compara.py:146) [bin/codex_runner_compara.py:250](/home/ronald/wt-codex-esmeril-da-fabrica-132819/bin/codex_runner_compara.py:250) |
| 4 | A comparação inclui rc, stderr, stdout, marcador, argv, stdin, contagem de execuções, presença e conteúdo dos arquivos e linhas de `limite.log`. A única normalização troca o prefixo de cada cópia por `<COPIA>`. [bin/codex_runner_compara.py:219](/home/ronald/wt-codex-esmeril-da-fabrica-132819/bin/codex_runner_compara.py:219) |
| 5 | Divergência imprime caso, campo e os dois valores, com rc `1`. Caso sem execução ou matriz sem casos executados sai com rc `3`. [bin/codex_runner_compara.py:274](/home/ronald/wt-codex-esmeril-da-fabrica-132819/bin/codex_runner_compara.py:274) [bin/codex_runner_compara.py:309](/home/ronald/wt-codex-esmeril-da-fabrica-132819/bin/codex_runner_compara.py:309) |
| 6 | Tetos, motivos, padrão de `LIMITE` e remapeamento vêm do texto recebido. As mensagens de diagnóstico e a montagem do argv foram traduzidas para Python e são comparadas com o Bash. [bin/codex_runner.py:21](/home/ronald/wt-codex-esmeril-da-fabrica-132819/bin/codex_runner.py:21) [bin/codex_runner.py:143](/home/ronald/wt-codex-esmeril-da-fabrica-132819/bin/codex_runner.py:143) [bin/codex_runner.py:192](/home/ronald/wt-codex-esmeril-da-fabrica-132819/bin/codex_runner.py:192) |
| 7 | A primeira rodada teve duas divergências em `limite.log`. O wrapper transforma a quebra de linha da evidência em um espaço. O runner passou a preservar esse byte. [bin/codex_pergunta.sh:1150](/home/ronald/wt-codex-esmeril-da-fabrica-132819/bin/codex_pergunta.sh:1150) [bin/codex_runner.py:215](/home/ronald/wt-codex-esmeril-da-fabrica-132819/bin/codex_runner.py:215) | [nao verificado]

### Mutantes RED

Cada patch parte da mesma versão entregue de `bin/codex_runner.py`. Os nomes correspondem às entradas da matriz e podem ser selecionados com `--caso`. [bin/codex_runner_compara.py:38](/home/ronald/wt-codex-esmeril-da-fabrica-132819/bin/codex_runner_compara.py:38) [bin/codex_runner_compara.py:292](/home/ronald/wt-codex-esmeril-da-fabrica-132819/bin/codex_runner_compara.py:292)

**`flag_sem_valor`**

```diff
--- a/bin/codex_runner.py
+++ b/bin/codex_runner.py
@@ -98 +98 @@
-            raise Recusa(2, f"{flag} pede <{valores[flag]}>")
+            break
```

**`obra_ausente`**

```diff
--- a/bin/codex_runner.py
+++ b/bin/codex_runner.py
@@ -144 +144 @@
-    if not obra:
+    if False:
```

**`papel_ausente`**

```diff
--- a/bin/codex_runner.py
+++ b/bin/codex_runner.py
@@ -146 +146 @@
-    if papel not in regras.papeis:
+    if papel and papel not in regras.papeis:
```

**`papel_desconhecido`**

```diff
--- a/bin/codex_runner.py
+++ b/bin/codex_runner.py
@@ -146 +146 @@
-    if papel not in regras.papeis:
+    if not papel:
```

**`ref_invalida`**

```diff
--- a/bin/codex_runner.py
+++ b/bin/codex_runner.py
@@ -139 +139 @@
-    if not git(vivo, "rev-parse", "--verify", f"{ref}^{{commit}}"): [nao verificado]
+    if False:
```

**`timeout_zero`**

```diff
--- a/bin/codex_runner.py
+++ b/bin/codex_runner.py
@@ -157 +157 @@
-    if not re.fullmatch(r"[0-9]+", timeout) or timeout == "0" or zero_inicial:
+    if not re.fullmatch(r"[0-9]+", timeout) or zero_inicial:
```

**`timeout_zero_inicial`**

```diff
--- a/bin/codex_runner.py
+++ b/bin/codex_runner.py
@@ -157 +157 @@
-    if not re.fullmatch(r"[0-9]+", timeout) or timeout == "0" or zero_inicial:
+    if not re.fullmatch(r"[0-9]+", timeout) or timeout == "0":
```

**`timeout_acima_teto`**

```diff
--- a/bin/codex_runner.py
+++ b/bin/codex_runner.py
@@ -160 +160 @@
-    if pedido is None or pedido > teto:
+    if pedido is None:
```

**`timeout_sete_digitos`**

```diff
--- a/bin/codex_runner.py
+++ b/bin/codex_runner.py
@@ -160 +160 @@
-    if pedido is None or pedido > teto:
+    if pedido is not None and pedido > teto:
```

**`ref_antes_obra`**

```diff
--- a/bin/codex_runner.py
+++ b/bin/codex_runner.py
@@ -288,0 +289 @@
+        timeout = configurar(regras, flags, obra, papel, env.get("CODEX_TIMEOUT"))
@@ -290 +290,0 @@
-        timeout = configurar(regras, flags, obra, papel, env.get("CODEX_TIMEOUT"))
```

**`papel_antes_timeout`**

```diff
--- a/bin/codex_runner.py
+++ b/bin/codex_runner.py
@@ -145,0 +146,4 @@
+    timeout = override or "1"
+    zero_inicial = timeout.startswith("0") and len(timeout) > 1
+    if not re.fullmatch(r"[0-9]+", timeout) or timeout == "0" or zero_inicial:
+        raise Recusa(2, f"CODEX_TIMEOUT tem de ser inteiro positivo de segundos (veio: '{timeout}')")
@@ -156,3 +159,0 @@
-    zero_inicial = timeout.startswith("0") and len(timeout) > 1
-    if not re.fullmatch(r"[0-9]+", timeout) or timeout == "0" or zero_inicial:
-        raise Recusa(2, f"CODEX_TIMEOUT tem de ser inteiro positivo de segundos (veio: '{timeout}')")
```

**`flags_antes_timeout`**

```diff
--- a/bin/codex_runner.py
+++ b/bin/codex_runner.py
@@ -149,3 +148,0 @@
-    if "--encadeia" in flags and (papel != "construtor" or "--construtor" not in flags):
-        raise Recusa(2, "--encadeia so existe no papel construtor com --construtor <wt> "
-                        f"(veio papel '{papel}'): rc 2, Codex nao chamado")
@@ -158,0 +156,3 @@
+    if "--encadeia" in flags and (papel != "construtor" or "--construtor" not in flags):
+        raise Recusa(2, "--encadeia so existe no papel construtor com --construtor <wt> "
+                        f"(veio papel '{papel}'): rc 2, Codex nao chamado")
```

**`construtor_sem_flag`**

```diff
--- a/bin/codex_runner.py
+++ b/bin/codex_runner.py
@@ -182 +182 @@
-    elif "--construtor" not in flags:
+    elif False:
```

**`rc_0`**

```diff
--- a/bin/codex_runner.py
+++ b/bin/codex_runner.py
@@ -260 +260 @@
-    if rc not in regras.rc_ignora_limite:
+    if rc not in regras.rc_ignora_limite - {0}:
```

**`rc_0_corte`**

```diff
--- a/bin/codex_runner.py
+++ b/bin/codex_runner.py
@@ -306 +306 @@
-        raise Recusa(rc or 3, f"sombra: FORA_ESCOPO depois do classificador (rc classificado={rc})", motivo)
+        raise Recusa(rc, f"sombra: FORA_ESCOPO depois do classificador (rc classificado={rc})", motivo)
```

**`rc_124`**

```diff
--- a/bin/codex_runner.py
+++ b/bin/codex_runner.py
@@ -260 +260 @@
-    if rc not in regras.rc_ignora_limite:
+    if rc not in regras.rc_ignora_limite - {124}:
```

**`rc_2`**

```diff
--- a/bin/codex_runner.py
+++ b/bin/codex_runner.py
@@ -267 +267 @@
-    if papel == "construtor" and rc in regras.remapeia:
+    if papel == "construtor" and rc in regras.remapeia - {2}:
```

**`rc_75`**

```diff
--- a/bin/codex_runner.py
+++ b/bin/codex_runner.py
@@ -267 +267 @@
-    if papel == "construtor" and rc in regras.remapeia:
+    if papel == "construtor" and rc in regras.remapeia - {75}:
```

**`rc_generico`**

```diff
--- a/bin/codex_runner.py
+++ b/bin/codex_runner.py
@@ -272 +272 @@
-        return rc, regras.motivos_executor.get(str(rc), regras.motivos_executor["*"])
+        return 1, regras.motivos_executor.get(str(rc), regras.motivos_executor["*"])
```

**`rc_3_bruto`**

```diff
--- a/bin/codex_runner.py
+++ b/bin/codex_runner.py
@@ -272 +272 @@
-        return rc, regras.motivos_executor.get(str(rc), regras.motivos_executor["*"])
+        return rc, None
```

**`limite_jsonl`**

```diff
--- a/bin/codex_runner.py
+++ b/bin/codex_runner.py
@@ -217 +217 @@
-    sinais = grep(eventos + resultado.stderr, "-i", "-E", regras.padrao_limite)
+    sinais = grep(resultado.stderr, "-i", "-E", regras.padrao_limite)
```

**`limite_stderr`**

```diff
--- a/bin/codex_runner.py
+++ b/bin/codex_runner.py
@@ -217 +217 @@
-    sinais = grep(eventos + resultado.stderr, "-i", "-E", regras.padrao_limite)
+    sinais = grep(eventos, "-i", "-E", regras.padrao_limite)
```

**`quota_so_resposta`**

```diff
--- a/bin/codex_runner.py
+++ b/bin/codex_runner.py
@@ -261 +261 @@
-        msg = evidencia(regras, resultado)
+        msg = evidencia(regras, Execucao(rc, resultado.jsonl, resultado.stderr + preparado.nova.read_bytes()))
```

**`falha_grava_limite`**

```diff
--- a/bin/codex_runner.py
+++ b/bin/codex_runner.py
@@ -250,2 +250 @@
-            raise Recusa(3, "codex: limite.log nao gravado (a falha nao vira LIMITE) (rc 3)",
-                         regras.trilha) from None
+            pass
```

**`inventario_antes_limite`**

```diff
--- a/bin/codex_runner.py
+++ b/bin/codex_runner.py
@@ -258,2 +257,0 @@
-    if preparado.inventario_recusado:
-        raise Recusa(3, motivo=regras.inventario)
```

**`leitura_rc_75`**

```diff
--- a/bin/codex_runner.py
+++ b/bin/codex_runner.py
@@ -267 +267 @@
-    if papel == "construtor" and rc in regras.remapeia:
+    if rc in regras.remapeia:
```

## 17/12 13:28 · sessao c883d05d398d · ESMERIL-DA-FABRICA · verificador · origem=Code

RESUMO: verde | proximo: registrar os despachos e seguir as voltas autorizadas | onde: x_texto_corrigido.md:5 [nao verificado]

1. **O item 4 resolve a divergência da conferência 3 e preserva o escopo do literal.** A ORDEM-VIVA-1212-1925 segue valendo até o commit que publica juntos a linha em `OBRAS`, o marcador e o bloco `RAIAS` com o mesmo carimbo. Antes disso, as voltas e os construtores andam por força do corte direto do Ronald, com a primeira vaga da PAR. `x_conferencia_3.md:5`, `x_texto_corrigido.md:5`, `x_aval.txt:1`, `app/docs/BACKLOG.md:8–9`, `CLAUDE.md:208–211`, `bin/rc_sem_colher.py:828–858`

2. **Nenhum item contraria a regra viva.** A serialização se aplica ao commit na `main`: o roteiro fornecido recusa com `rc=9` uma mudança na árvore certificada ou um avanço do `HEAD` antes do passo seguinte. As frentes autorizadas seguem em cópia. A ordem de pouso da ESMERIL e da PETREA, o rito dos selos pétreos, o runner em sombra e a subida ao Ronald só por lacuna real cabem no corte e nas regras vigentes. `x_pouso_j17.txt:4–5`, `x_texto_corrigido.md:2–6`, `x_aval.txt:1`, `app/docs/PROMPTS.md:3940`, `CLAUDE.md:187–192`, `CLAUDE.md:218–225`, `CLAUDE.md:293–307`, `.claude/skills/raias-e-pouso/SKILL.md:36`, `app/docs/LEIS.md:139`

**Nota de execução.** Registre os despachos no `RELATO` e publique a ordem no commit do marco, conforme a L-106. A prontidão do texto em cópia, o estado atual do pouso da O10-D, os dois `PROXIMO` posteriores às 13:20 e os três jobs vivos ficam [nao verificado]. `CLAUDE.md:275–276`, `app/docs/LEIS.md:134`, `app/docs/CORTES.md:51`, `x_texto_corrigido.md:5–7`, `x_vivo.txt:1`

## 17/12 13:25 · sessao 339183bfcd66 · ESMERIL-DA-FABRICA · verificador · origem=Code

RESUMO: vermelho | proximo: corrigir o item 4 e reconferir | onde: x_texto_corrigido.md:5

**1. A divergência da conferência 2 foi resolvida em parte.** O item 4 põe a preparação da ordem e as demais frentes em andamento. O roteiro fornecido justifica serializar o commit na `main` enquanto ele puder derrubar o pouso: a linha 36 compara a árvore inteira, inclusive `app/docs/`, e a linha 38 recusa avanço do `HEAD` antes do passo seguinte. A exclusão de `app/docs/` do `APROVA-DIFF` vale em outra checagem. O estado atual, a autorização e o desfecho do pouso ficam [nao verificado]. (`x_conferencia_2.md:3–5`, `x_texto_corrigido.md:5`, `logs/O10-D-PERMUTA-RECIPROCA/pouso_j17/lanca.sh:36–38`, `bin/disjuntor.py:2567–2589`, `.claude/skills/fila-e-dossie/SKILL.md:15–21`)

**2. O item 4 antecipa a vigência da ORDEM VIVA ao declará-la válida para puxar vagas pelo registro no RELATO.** A regra de vagas aponta para o marcador do BACKLOG, e o juiz exige que o marcador e o bloco `RAIAS` coincidam com o `HEAD`. O literal manda publicar a reescrita inteira com o marcador no mesmo commit. A correção é registrar no RELATO os despachos autorizados pelo corte, inclusive a primeira vaga da PAR, e fazer a nova ORDEM VIVA valer no commit único do marco, com linha em `OBRAS`, marcador e `RAIAS` juntos. (`x_texto_corrigido.md:5`, `x_aval.txt:1`, `CLAUDE.md:208–211`, `.claude/skills/fila-e-dossie/SKILL.md:15–29`, `bin/rc_sem_colher.py:828–858`, `app/docs/LEIS.md:134`, `app/docs/CORTES.md:51`)

Os demais itens cabem no literal e no rito vigente, incluindo a correção do retorno ao chat. O pronto posterior às 13:20 e os três jobs vivos ficam [nao verificado]. (`x_texto_corrigido.md:2–4`, `x_texto_corrigido.md:6–7`, `x_aval.txt:1`, `x_aval_3b_v3.txt:1`, `CLAUDE.md:218–225`, `CLAUDE.md:293–307`, `app/docs/LEIS.md:139`, `x_vivo.txt:1`)

## 17/12 13:23 · sessao b7740c4b6189 · ESMERIL-DA-FABRICA · verificador · origem=Code

RESUMO: vermelho | proximo: retirar do item 4 a espera pelo pouso da O10-D e reconferir | onde: x_texto_corrigido.md:6 [nao verificado]

1. **A divergência da conferência 1 foi corrigida.** O item 5 manda corrigir e registrar `DECIDIDO PELA LEI` quando a lei escrita responde. Ao Ronald sobe a lacuna real, com números, duas opções e seus custos. O texto, porém, restringe o literal ao condicionar o commit da ORDEM VIVA ao pouso da O10-D. `x_conferencia_1.md:3`, `x_texto_corrigido.md:6–7`, `x_aval.txt:1`, `CLAUDE.md:218–225` [nao verificado]

2. **A nova espera contraria a regra de que o `!` estaciona a própria obra e a fila independente segue.** A cópia registra a O10-D à espera do `!` de escala. O juiz da ORDEM VIVA verifica o marcador e o bloco RAIAS no `HEAD`, e o `APROVA-DIFF` exclui `app/docs/` do cálculo. A alegada exigência operacional de manter a `main` parada fica [nao verificado]. `CLAUDE.md:188–193`, `app/docs/RELATO.md:2`, `bin/rc_sem_colher.py:828–856`, `bin/disjuntor.py:2568–2589`

**Nota.** Linha em `OBRAS`, marcador e bloco RAIAS podem entrar juntos no commit do marco, conforme a L-106. O pronto posterior às 13:20 e os três jobs vivos ficam [nao verificado]. `app/docs/LEIS.md:134`, `app/docs/CORTES.md:51`, `x_texto_corrigido.md:8`, `x_vivo.txt:1`

## 17/12 13:21 · sessao a175322f8401 · ESMERIL-DA-FABRICA · verificador · origem=Code

RESUMO: vermelho | proximo: corrigir a cláusula de retorno ao chat e reconferir o aval | onde: CLAUDE.md:218

**Divergência do literal.** A frase “divergencia volta ao chat” é ampla demais. Quando a lei escrita resolve a divergência, o Code corrige, registra `DECIDIDO PELA LEI … | contestavel` e segue. Ao Ronald sobe a lacuna real, com duas opções e seus custos. A conferência do corte da PETREA aplicou essa mesma regra à mesma frase. Se `AVAL-CONFERIDO` for exigível, o texto corrigido precisa de reconferência verde e recibo válido antes do construtor. `x_aval.txt:1`, `CLAUDE.md:218–225`, `app/docs/RELATO.md:8174–8177`

1. **A trava `medida_h1` venceu.** Os dois `PROXIMO` de 05:57 apontam para o mesmo recibo, que saiu às 06:53:19 com `rc=0`, 140 selos medidos e 9 vermelhos. A coleta informa `77853afbf` no ar e registra o primeiro disparo às 12:55:01. Isso libera **voltas novas sobre a main**. A ordem de pouso é **ESMERIL fatia 1 → PETREA wrapper → fatias seguintes**, com inteira verde, Opus final e `APROVA-DIFF` da árvore de cada pouso. O RELATO identifica `d05ecd889` como a cura dos selos. O conteúdo das junções, o verde das novas voltas e os recibos finais ficam [nao verificado]. `x_vivo.txt:10–28`, `x_vivo.txt:30–35`, `app/docs/RELATO.md:8171–8172`, `app/docs/PROMPTS.md:3940`, `CLAUDE.md:301–307`, `.claude/skills/raias-e-pouso/SKILL.md:41–49`

2. **A fatia 2 da 3b pode ser construída sobre `main + fatia 1`.** A fatia 1 da ESMERIL ocupa o primeiro degrau do V3. A próxima é **vez, falha e morte**, em vaga livre depois de atender a prioridade da PAR. A espera pelo pouso da ACORDA na última coluna deve sair no mesmo ato. Na cópia ela está em `3367` e na coleta em `3370`, mero deslocamento. O Codex pode escrever `bin/acorda.py` e `bin/rc_sem_colher.py`. A guarda atual recusa `bin/tests/test_rc_sem_colher.sh` porque ele nomeia o disjuntor e o wrapper. O juiz lê o texto da candidata **e** da base, então retirar a menção da candidata sozinho não libera o selo. Ele segue pelo rito pétreo, com Opus enquanto vigorar a guarda atual. `x_aval.txt:1`, `x_aval_3b_v3.txt:1`, `x_vivo.txt:3`, `app/docs/BACKLOG.md:3367`, `app/docs/PROMPTS.md:3933–3934`, `bin/tests/test_rc_sem_colher.sh:2–14`, `bin/codex_pergunta.sh:293–302`, `bin/codex_pergunta.sh:347–357`, `CLAUDE.md:297–305`

3. **O runner cabe no corte em cópia.** O item 3 substitui a restrição de **só leitura em sombra** do item 5 do 1825 pela construção em sombra. O arquivo novo e o comparador que recebe o caminho do wrapper ficam em cópias isoladas, com insumos controlados e sem chamador vivo. O corte autoriza esse ensaio dentro da moratória. A proteção da L-111 exige que o runner fique fora da árvore viva, mesmo sem chamador de produção. Wrapper, disjuntor e `bin/` vivo ficam intocados. A troca depende de novo aval do Ronald. `x_aval_1825.txt:1`, `x_aval.txt:1`, `app/docs/PROMPTS.md:3502`, `app/docs/PROMPTS.md:3553`, `app/docs/LEIS.md:139`, `bin/codex_pergunta.sh:293–302`

4. **A ORDEM VIVA precisa fechar num único commit.** A reescrita inteira deve trazer uma linha aberta `| <ID da nova ordem> | … |` dentro de `OBRAS`, mover `<!-- ORDEM-VIVA-TOPO: <ID> -->` para esse ID e publicar `<!-- RAIAS <ID>: PRODUTO=…;SOBRA=…;INSTRUMENTO=…;PAREI=… -->` com o mesmo carimbo. Use IDs separados por vírgulas, com ESMERIL e PETREA em `INSTRUMENTO` na ordem de pouso e PAR com a primeira vaga. As fichas atuais das duas obras estão depois de `OBRAS:FIM`. O hook exige que o **alvo do marcador** esteja dentro do bloco e andável. O juiz das raias exige marcador válido na árvore e no `HEAD` e compara o comentário RAIAS inteiro com o do `HEAD`. Cada raia toma o primeiro ID que ainda conta como cabeça, inclusive um ID sem ficha no bloco. `x_aval.txt:1`, `app/docs/BACKLOG.md:8–9`, `app/docs/BACKLOG.md:2958`, `app/docs/BACKLOG.md:3355`, `app/docs/BACKLOG.md:3367`, `bin/hook_stop_fila1.py:266–285`, `bin/rc_sem_colher.py:679–698`, `bin/rc_sem_colher.py:717–725`, `bin/rc_sem_colher.py:828–871`

5. **O pronto do aval fica [nao verificado].** A coleta é de 13:18. O corte pede `PROXIMO` das duas obras com passo posterior às 13:20 e job vivo de cada uma das três fatias no `vercode`. O disparo da ACORDA é evidência para a retomada, e o pronto do V3 ainda pede `LANCADO > 0` da própria volta, inclusive em mão única, mais a medida antes/depois. Fora da cláusula de retorno ao chat, os itens 1 a 4 cabem na lei escrita com os limites acima. `x_vivo.txt:1`, `x_vivo.txt:22–24`, `x_aval.txt:1`, `x_aval_3b_v3.txt:1`, `.claude/skills/raias-e-pouso/SKILL.md:67–72`

## 17/12 13:20 · sessao b2e371a4626c · FOLHA-ONLINE-DEFASAGEM-DO-GRAVADO · construtor · origem=Code

RESUMO: achado | proximo: Code roda os 11 casos ORM e o Ruff para certificação com o opus | onde: chamados/tests/test_saida_noturna_c56_ancora.py:210

| Casos | Defeito | Causa | Cura |
|---|---|---|---|
| Ausência, decisão seguida de edição | Teste | O teste observava `invalidar_fechamento`. O ato agora chama `recalcular_por_evento`. `ponto/services/ausencia.py:232` | Exige uma chamada por ato, com o colaborador, a competência e o modo de invalidação esperados. `ponto/tests/test_lost_update_ausencia.py:140` |
| Ausência, edição seguida de decisão | Teste | A porta recebe os fins das competências tocadas pelo intervalo relido. `ponto/services/ausencia.py:221` | O intervalo cruza o corte. O teste exige a derivação nos dois dias e uma chamada que leve as duas competências do colaborador. `ponto/tests/test_lost_update_ausencia.py:175` |
| Falha no teto, porta genérica, INSS e anexo homônimo — 3 casos | Teste | O seletor exigia um filtro por `derivado_em` que saiu da leitura do teto. `ponto/services/ausencia.py:180` | A injeção intercepta o `SELECT` atual depois de confirmar o INSERT e o upload. Os três casos continuam exigindo SQLSTATE `22012` e conferindo o rollback. `ponto/tests/test_lost_update_ausencia_c10.py:35` |
| Trava do mensal exportado | Teste | A trava é adquirida no `atomic` externo da escrita. Nesse nível, a pilha de savepoints é vazia. `ponto/services/fechamento.py:1133`, `ponto/services/fechamento.py:1219` | Semeia um mensal existente e exige a releitura travada antes da escrita, dentro do mesmo bloco atômico. `ponto/tests/test_regen_previsto_exato_orm.py:114` |
| Geração e sincronização da foto de folgas — 2 casos | Teste | A ordem adotada é Empresa → Colaborador → Vínculo. `folha/export.py:601`, `ponto/services/fechamento.py:2647`, `escala/folgas.py:185` | Os dois testes cobram essa ordem no SQL. A sincronização também continua cobrando a trava da célula antes da relavra. `escala/tests/test_gerador_folgas.py:65`, `escala/tests/test_gerador_folgas.py:102` |
| A4 da âncora | Teste | O mensal da fixture tinha somente o carimbo de aprovação. O44 permite o toque nesse estado. O registro administrativo aplica a guarda às competências do recorte com TXT vigente. `chamados/services/validacao.py:213`, `ponto/registro_batida.py:205`, `ponto/services/fechamento.py:1990` | A fixture grava um TXT vigente e põe a competência do teste sob guarda. Continua exigindo `COMPETENCIA_APROVADA`, validação preservada e pergunta corrigível, e passa a conferir a ausência da batida. `chamados/tests/test_saida_noturna_c56_ancora.py:112`, `chamados/tests/test_saida_noturna_c56_ancora.py:210` |
| Enxerto do backfill — 2 casos | Teste | `_executar_dia` passou para um `atomic` interno ao bloco que contém o veto. `chamados/management/commands/backfill_fio_morto_e4b.py:504`, `chamados/management/commands/backfill_fio_morto_e4b.py:531` | O localizador reconhece a chamada aninhada e continua exigindo exatamente um ponto de enxerto. `chamados/tests/e4b_c4_verificar.py:46` |
| Ajuda do intervalo e smoke do sábado — 2 casos | Teste | A edição exige o dia do ato. `escala/services/cadastro_tipo.py:307` | As duas edições passam o dia explicitamente. `escala/tests/test_o235_ajuda_do_intervalo.py:39`, `escala/tests/test_smoke_clique_wizard_preview.py:220` |
| `test_ruff_zero` — 6 apontamentos | Teste/sonda | A função da sonda capturava variáveis do laço, e o teste de cadastro tinha um import ocioso. `ponto/tests/folha_c89_sonda.py:402`, `ponto/tests/test_cadastro_futuro_sem_banco.py:24` | Cada ato captura os dados do próprio feriado. O import saiu. `ponto/tests/folha_c89_sonda.py:402`, `ponto/tests/test_cadastro_futuro_sem_banco.py:24` |

**RED-CERTO.** Reproduzi os dois vermelhos do localizador em memória. Com a cura, o mutante que troca `if guardada` por `if False` chega à asserção `dia de competencia entregue entrou no ato`. Duplicar o par consulta/veto aciona a exigência de ponto único. Os 61 ensaios focados sem banco, os 48 selos e o preflight passaram. Quatro ensaios adicionais do C7 pararam no import de `django.db`. Os 11 casos ORM do anexo e o Ruff ficam [nao verificado]. `chamados/tests/e4b_c4_verificar.py:65`, `chamados/tests/e4b_c4_verificar.py:135`, `chamados/tests/e4b_c4_verificar.py:266`, `chamados/tests/test_e4b_c4_orm_protocolo.py:182`, `ponto/tests/test_cadastro_futuro_sem_banco.py:336`, `chamados/tests/test_e4b_c4v14_memoria.py:51`

**Quem mais lê.** O ensaio ORM de backfill usa o mesmo enxerto. O A2 da âncora compartilha a fixture de entrega com o A4. O executor da sonda consome os atos de feriado, e o contrato do esmeril lê os arquivos ajustados para Ruff. `chamados/tests/test_e4_backfill.py:239`, `chamados/tests/test_saida_noturna_c56_ancora.py:159`, `ponto/tests/folha_c89_sonda.py:469`, `core/tests/test_contract_esmeril.py:22`

_3785 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
