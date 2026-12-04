# CODEX-ESTADO

> Ultima resposta processada: **04/12/2026 14:21** · publicado em **04/12/2026 14:21** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 04/12 14:21 · sessao 73d2e53de89b · RAZAO-DA-SOBRA · leitura · origem=Code

RESUMO: vermelho | bloqueia 4 | proximo: unificar o relógio, registrar B1 no mesmo commit e levar o impasse do SEMSELO5 ao dono do aval | onde: app/relatorios/views.py:565  
leis lidas: LEI-AKITA 1, 2 e 9 (`CLAUDE.md:11`, `CLAUDE.md:14`, `CLAUDE.md:31`), L-073 (`app/docs/LEIS.md:100`), L-095 (`app/docs/LEIS.md:113`) e ESPELHO-ONLINE-0312-1810 (`app/docs/CORTES.md:661`).

Os censos estáticos reproduziram os quatro resultados do anexo em `a183402ad`. Os quatro passaram em `0d867ae71`. Todos os disparos vêm do diff da c13 em `extrato_parcial`. (`app/relatorios/views.py:529–566`, `app/escala/tests/test_selo_grade_pede_o_instante.py:157–161`, `app/escala/tests/test_semselo5_ativo_nao_responde_por_dia.py:365–370,418–423`, `app/core/tests/test_medida_turno_do_par.py:568–572`)

1. **`test_um_relogio_por_ato_em_quem_chama_o_leitor` — da obra.** A base já lia `datetime.date.today()` e `timezone.now()`, mas usava `montar_periodos_de`, fora dos alvos do selo. A chamada nova a `espelho_do_colab(..., agora=agora)` faz o selo contar as duas leituras, nas linhas 511 e 537. A cura é capturar `agora = timezone.now()` antes dos defaults de mês e ano, derivar `hoje = timezone.localdate(agora)` e usar o mesmo `agora` no corte e no espelho. A variante em memória zerou o achado. (`0d867ae71:app/relatorios/views.py:511,536,574–577`, `app/relatorios/views.py:511–514,537–539,565`, `app/escala/tests/test_selo_grade_pede_o_instante.py:25,112–122`)

2. **`test_MORDE_sitio_novo_e_lista_velha_ficam_vermelhos` — da obra.** Na base, `EscalaColaborador.objects.filter(ativa=True)` mantinha o extrato no censo. Ao simular a retirada de `api_me`, o teste obtinha só `api_me` em `velhos`. A c13 removeu o filtro ao adotar o espelho, e o extrato já entra como segunda chave velha. A primeira asserção do mutante, sobre sítio novo, passou nas duas árvores. (`0d867ae71:app/relatorios/views.py:554–559`, `app/relatorios/views.py:554–566`, `app/escala/tests/test_semselo5_ativo_nao_responde_por_dia.py:266–267,358–361,418–423`)

3. **`test_a_arvore_nao_tem_sitio_novo_nem_lista_velha` — da obra.** O mesmo hunk transforma `(novos=[], velhos=[])` na base em `(novos=[], velhos=['relatorios/views.py::extrato_parcial'])`. Nos itens 2 e 3, o selo exige que a dívida declarada em `ABERTO` corresponda ao censo. A migração acertou a leitura de produção e deixou a entrada obsoleta. Os dois testes seguem bloqueantes sob o aval informado. (`0d867ae71:app/relatorios/views.py:558`, `app/relatorios/views.py:554–566`, `app/escala/tests/test_semselo5_ativo_nao_responde_por_dia.py:266–267,358–370,422–423`, `CLAUDE.md:31`)

4. **`test_CATRACA_linhas_reais_congeladas_exigem_registro_no_mesmo_commit` — da obra.** Na base, as ocorrências B1 estavam em `[552, 659]`, exatamente como no registro. O diff da janela e da troca do pareamento pelo espelho deslocou as duas ocorrências para `[554, 645]`. Essa foi a única divergência no mapa de linhas. A cura é registrar no mesmo commit as linhas medidas após a correção do relógio. Na variante conferida em memória, o valor continua `[554, 645]`. (`0d867ae71:app/relatorios/views.py:552,659`, `0d867ae71:app/core/tests/test_medida_turno_do_par.py:350`, `app/relatorios/views.py:529–539,554,562–566,645`, `app/core/tests/test_medida_turno_do_par.py:351,568–572`)

## 04/12 14:21 · sessao 99d38947331b · GRADE-FONTE-EM-DADOS · verificador · origem=Code

RESUMO: bloqueia 3 | proximo: repor as regras do selo, barrar publicacao divergente e preservar as colunas da projecao | onde: bin/tests/test_grade_fonte_em_dados.py:192, bin/relato.sh:112, bin/placar_grade.py:257  
leis lidas: LEI-AKITA 2, 5, 8 e 9 (`CLAUDE.md:14`, `CLAUDE.md:22`, `CLAUDE.md:29`, `CLAUDE.md:31`), L-106 e L-123 (`app/docs/LEIS.md:132`, `app/docs/LEIS.md:144`), cláusula pétrea (`CLAUDE.md:243`), aval da obra (`app/docs/PROMPTS.md:3495`).

## Bloqueios

1. **O selo perdeu regras.** O selo da cópia passou com os quatro testes de placar, a conferência da Grade viva e as verificações textuais de publicação. Mesmo assim, em memória, aceitar `portao='talvez'` deixou os sete testes focados e a conferência da Grade viva verdes. A fixture antiga exigia listar esse caso como recusado. O mapa abaixo identifica as demais perdas. `bin/tests/test_placar_grade.sh:8`, `bin/tests/test_grade_fonte_em_dados.py:188`, base `bin/tests/test_placar_grade.sh:118`.

2. **A publicação aceita Grade velha ou placar inválido.** Removi `OB-DOIS` só do JSON em memória. `--placar` voltou 0 com uma obra, o Markdown ainda tinha duas e `--conferir` voltou 1. Com JSON truncado, `--placar` também voltou 0 e escreveu `obras lidas: 0`, `nao lidas: 1`, `JSON malformado`. O `|| exit 1` da publicação deixa passar os dois casos. O inventário recusa a fonte inválida, mas sua retenção deixa o restante da publicação seguir. `bin/tests/test_grade_fonte_em_dados.py:139`, `bin/placar_grade.py:342`, `bin/placar_grade.py:366`, `bin/placar_grade.py:399`, `bin/placar_grade.py:405`, `bin/gerar_inventario.py:325`, `bin/relato.sh:112`, `bin/relato.sh:160`, `bin/relato.sh:189`.

3. **A projeção pode trocar a posição das células após uma edição válida para o leitor.** Com `entrega="primeira | segunda"` em uma obra sem BO, medi `--cabecalho` e `--conferir` com rc 0. A linha renderizada ganhou uma nona célula sob o cabeçalho de oito. A validação aceita o texto e a projeção concatena o `|` literal. A comparação byte a byte aceita o mesmo resultado. `bin/placar_grade.py:65`, `bin/placar_grade.py:257`, `bin/placar_grade.py:273`, `bin/placar_grade.py:351`.

## 1. Paridade medida

Carreguei `ler` e `placar` dos dois `bin/placar_grade.py`, com o Markdown da base e o JSON da c2. Os dois leitores deram **469 obras, 0 recusas e 67 complementos com BO**. Comparei os registros em ordem por ID e campo, recompondo o sufixo de complementos na célula `fonte`. Houve zero diferenças nas obras e nos complementos com BO. Os placares completos coincidiram após normalizar só o carimbo. Isso inclui resolve **14/469**, BO **2 / 1 / 9 / 0 / 0 / 0** na ordem dos estados do placar, **6 medidas de 308 linhas com coluna**, ranking e casas cheias. Base `bin/placar_grade.py:69`, base `bin/placar_grade.py:244`, `bin/placar_grade.py:139`, `bin/placar_grade.py:265`, `bin/placar_grade.py:366`, `app/docs/GRADE-MESTRA.md:25`.

A saída de `projecao` coincidiu byte a byte com o Markdown da c2. Contra a base, comparei as linhas de tabela em ordem, incluindo **487 complementos sem BO**, **67 com BO**, **141 obsoletas**, **18 linhas de Ausência** em dois blocos de **11 + 7**, e **53 entradas de RESCALDO**. As células coincidiram. A única adição entre as linhas delimitadas por `|` foi o separador do cabeçalho do RESCALDO. `bin/placar_grade.py:282`, `app/docs/GRADE-MESTRA.json:472`, `app/docs/GRADE-MESTRA.json:1026`, `app/docs/GRADE-MESTRA.json:1193`, `app/docs/GRADE-MESTRA.json:1206`, `app/docs/GRADE-MESTRA.json:1280`, `app/docs/GRADE-MESTRA.md:1807`.

Dois problemas históricos vieram intactos. O RESCALDO declara **51**, mas medi **47 PARADA + 6 EM VOO = 53**. O ponteiro `BO-ATESTADO-409-MUDO` diz `GRADE:1327`, mas a entrada está na linha 1334 da c2 e já estava na 1335 da base. `app/docs/GRADE-MESTRA.md:1802`, `app/docs/GRADE-MESTRA.json:1280`, `app/docs/GRADE-MESTRA.md:567`, `app/docs/GRADE-MESTRA.md:1334`, base `app/docs/GRADE-MESTRA.md:568`, base `app/docs/GRADE-MESTRA.md:1335`.

## 2. Mapa das regras do selo

Na primeira coluna, `base` é a cópia de `0a1b59ab1`. **PERDIDA** indica uma asserção sem equivalente no selo da c2. A largura inválida do Markdown tem a substituição indicada na tabela, conforme a troca de fonte exigida pelo aval. `app/docs/PROMPTS.md:3495`.

| Regra e linha no selo da base | Onde vive na c2 |
|---|---|
| Guardas de existência de `raspar_publico.py` e `placar_grade.py`. Base `bin/tests/test_placar_grade.sh:22`, `bin/tests/test_placar_grade.sh:27` | **PERDIDA** a guarda explícita do raspador. O placar tem execução obrigatória em `bin/tests/test_placar_grade.sh:8` e `bin/tests/test_placar_grade.sh:9`. |
| `--placar` tem sucesso nas fixtures e conta válidas e recusadas. Base `bin/tests/test_placar_grade.sh:54`, `bin/tests/test_placar_grade.sh:115`, `bin/tests/test_placar_grade.sh:162`, `bin/tests/test_placar_grade.sh:203` | Sucesso e totais da fixture combinada em `bin/tests/test_grade_fonte_em_dados.py:134`, `bin/tests/test_grade_fonte_em_dados.py:192`. **PERDIDA** a contagem isolada da fixture só com linhas sem BO e uma recusa. Base `bin/tests/test_placar_grade.sh:55`. |
| Resolve todo vazio dá numerador zero. Base `bin/tests/test_placar_grade.sh:57` | **PERDIDA**. A fixture combinada exige `1/7`. `bin/tests/test_grade_fonte_em_dados.py:196`. |
| Grade inválida é listada com ID, motivo e linha. Base `bin/tests/test_placar_grade.sh:58` | ID e motivo em `bin/tests/test_grade_fonte_em_dados.py:178`, `bin/tests/test_grade_fonte_em_dados.py:195`. **PERDIDA** a exigência do prefixo `L<n>` nas recusas do placar. |
| Grade espaçada dá 78%, PARADA com `~` dá 83% e EM VOO aparece nos LEDs. Base `bin/tests/test_placar_grade.sh:59`, `bin/tests/test_placar_grade.sh:60`, `bin/tests/test_placar_grade.sh:61` | 78%, presença de PARADA na lista de travas e LEDs em `bin/tests/test_grade_fonte_em_dados.py:198`, `bin/tests/test_grade_fonte_em_dados.py:199`, `bin/tests/test_grade_fonte_em_dados.py:200`. **PERDIDA** a meia casa `~` no caso de 83%. A PARADA nova usa 100%. |
| Linha do balde no placar e contagem de casas cheias. Base `bin/tests/test_placar_grade.sh:62`, `bin/tests/test_placar_grade.sh:63` | **PERDIDAS**. As asserções de saída passam dos totais gerais para resolve, LEDs, travas e BO. `bin/tests/test_grade_fonte_em_dados.py:192`. |
| Recusa torna `--conferir` vermelho e, retiradas as inválidas, cabeçalho e conferência ficam verdes. Base `bin/tests/test_placar_grade.sh:64`, `bin/tests/test_placar_grade.sh:69`, `bin/tests/test_placar_grade.sh:184` | `bin/tests/test_grade_fonte_em_dados.py:207`, `bin/tests/test_grade_fonte_em_dados.py:211`. O vermelho de `--conferir` usa Markdown já divergente. `bin/tests/test_grade_fonte_em_dados.py:59`. |
| Cabeçalho tem total/faltantes corretos, soma de estados e baldes, normaliza balde com nota e substitui o valor manual. Base `bin/tests/test_placar_grade.sh:6`, `bin/tests/test_placar_grade.sh:70`, `bin/tests/test_placar_grade.sh:71`, `bin/tests/test_placar_grade.sh:72` | Substituição de conteúdo manual em `bin/tests/test_grade_fonte_em_dados.py:144`. **PERDIDAS** as asserções dos totais, dos faltantes, das somas e do agrupamento de `B (nota)` como `B`. |
| Remover uma obra muda o total e torna a conferência vermelha. Base `bin/tests/test_placar_grade.sh:74`, `bin/tests/test_placar_grade.sh:76`, `bin/tests/test_placar_grade.sh:77` | Total menor em `bin/tests/test_grade_fonte_em_dados.py:139`. **PERDIDA** a conferência após remover a obra da fonte e deixar a projeção anterior. A conferência nova altera a descrição no MD. `bin/tests/test_grade_fonte_em_dados.py:156`. |
| Mistura de registros com e sem BO, complemento fora do total de obras e `?` presente sem medida. Base `bin/tests/test_placar_grade.sh:116`, `bin/tests/test_placar_grade.sh:120` | `bin/tests/test_grade_fonte_em_dados.py:166`, `bin/tests/test_grade_fonte_em_dados.py:192`, `bin/tests/test_grade_fonte_em_dados.py:201`. **PERDIDO** o complemento com `?` no denominador de BO. A fixture tem complemento medido e complemento sem coluna. `bin/tests/test_grade_fonte_em_dados.py:169`, `bin/tests/test_grade_fonte_em_dados.py:176`. |
| Portão arbitrário `talvez` é recusado e listado. Base `bin/tests/test_placar_grade.sh:118` | **PERDIDA**. Os portões inválidos da fixture são os prefixos nus e `censo`/`livre` seguidos de texto. `bin/tests/test_grade_fonte_em_dados.py:188`. |
| Soma de BO por estado, incluindo complemento, e exclusão dos rejeitos. Base `bin/tests/test_placar_grade.sh:120`, `bin/tests/test_placar_grade.sh:180` | Soma e exclusão em `bin/tests/test_grade_fonte_em_dados.py:201`. **PERDIDA** a cobertura de BO positivo atribuído a REGISTRADA, INTERROMPIDA e PARADA. |
| Ranking decrescente sem não medidos, células de BO e portão, `(compl.)`, zero medido. Base `bin/tests/test_placar_grade.sh:121`, `bin/tests/test_placar_grade.sh:122`, `bin/tests/test_placar_grade.sh:124`, `bin/tests/test_placar_grade.sh:125` | `bin/tests/test_grade_fonte_em_dados.py:201`, `bin/tests/test_grade_fonte_em_dados.py:203`. A linha com `colisao com` da fixture antiga ficou sem caso válido equivalente. |
| Resolve preenchido usa o denominador de lidas e ignora vazio, `?`, `-`, `n/a`, `N/A` e `[nao verificado]`. Base `bin/tests/test_placar_grade.sh:126`, `bin/tests/test_placar_grade.sh:204`, `bin/tests/test_placar_grade.sh:205` | `bin/tests/test_grade_fonte_em_dados.py:52`, `bin/tests/test_grade_fonte_em_dados.py:172`, `bin/tests/test_grade_fonte_em_dados.py:196`. |
| Quadro dá 7, quadro ausente dá `nao medido`, quadro existente sem `sem obra` também dá `nao medido`. Base `bin/tests/test_placar_grade.sh:127`, `bin/tests/test_placar_grade.sh:130`, `bin/tests/test_placar_grade.sh:133` | 7 e ausência em `bin/tests/test_grade_fonte_em_dados.py:197`, `bin/tests/test_grade_fonte_em_dados.py:217`. **PERDIDOS** o quadro com `sem dono: 3` e a verificação dos sufixos completos do diagnóstico. |
| BO `abc`, `3` nu, `0` nu e fonte só com espaço são recusados e listados. Base `bin/tests/test_placar_grade.sh:166`, `bin/tests/test_placar_grade.sh:176` | `bin/tests/test_grade_fonte_em_dados.py:180`, `bin/tests/test_grade_fonte_em_dados.py:195`. |
| `lei`, `arquivo congelado`, `colisao com` nus e `livre`/`censo` com texto são recusados. Base `bin/tests/test_placar_grade.sh:165`, `bin/tests/test_placar_grade.sh:169` | `bin/tests/test_grade_fonte_em_dados.py:188`, `bin/tests/test_grade_fonte_em_dados.py:195`. |
| `lei` com ID, `arquivo congelado` com ID, `colisao com` com ID, `censo`, `livre` e `?` são aceitos. Base `bin/tests/test_placar_grade.sh:139`, `bin/tests/test_placar_grade.sh:172`, `bin/tests/test_placar_grade.sh:175` | `lei` com ID, `censo`, `livre` e `?` em `bin/tests/test_grade_fonte_em_dados.py:166`, `bin/tests/test_grade_fonte_em_dados.py:201`, `bin/tests/test_grade_fonte_em_dados.py:206`. **PERDIDOS** os casos positivos com identificação para `arquivo congelado` e `colisao com`. |
| Largura 9, estado `REGISTRADAxyz` e estado inválido de complemento com BO. Base `bin/tests/test_placar_grade.sh:177`, `bin/tests/test_placar_grade.sh:178`, `bin/tests/test_placar_grade.sh:179` | A largura de entrada foi substituída pelo esquema JSON com campo obrigatório ausente. Os dois estados inválidos continuam cobertos. `bin/tests/test_grade_fonte_em_dados.py:179`, `bin/tests/test_grade_fonte_em_dados.py:184`, `bin/tests/test_grade_fonte_em_dados.py:187`, `bin/tests/test_grade_fonte_em_dados.py:195`. |
| Cabeçalho contém a soma de BO e o resolve calculados. Base `bin/tests/test_placar_grade.sh:185`, `bin/tests/test_placar_grade.sh:186` | **PERDIDAS** as duas asserções sobre o conteúdo do cabeçalho. O teste exige que geração e conferência concordem. `bin/tests/test_grade_fonte_em_dados.py:211`. |
| Trocar BO medido do complemento por `?` modifica a entrada e torna a conferência vermelha. Base `bin/tests/test_placar_grade.sh:187`, `bin/tests/test_placar_grade.sh:188`, `bin/tests/test_placar_grade.sh:189` | Troca e vermelho em `bin/tests/test_grade_fonte_em_dados.py:214`. **PERDIDA** a checagem independente de que a troca foi aplicada à fixture. |
| Conferir Grade viva e testar a derivação, raspagem, `git add` e commit do PLACAR. Base `bin/tests/test_placar_grade.sh:208`, `bin/tests/test_placar_grade.sh:214`, `bin/tests/test_placar_grade.sh:217` | Continuam no selo shell, com argumento JSON e uma asserção adicional do par de raspagem da Grade. `bin/tests/test_placar_grade.sh:9`, `bin/tests/test_placar_grade.sh:17`, `bin/tests/test_placar_grade.sh:21`. |

## 3. Mutantes executados em memória

| Mutação | Resultado medido |
|---|---|
| **Leitor:** aceitar BO numérico sem fonte. `bin/placar_grade.py:82` | **Vermelho.** O placar passou de 7 para 10 obras na fixture. As duas modalidades do inventário devolveram 1 e 0 em vez de 75. `bin/tests/test_grade_fonte_em_dados.py:192`, `bin/tests/test_grade_fonte_em_dados.py:309`. |
| **Leitor:** aceitar `talvez` como portão avulso. `bin/placar_grade.py:59` | **Verde.** Sete testes passaram e `--conferir` da Grade viva voltou 0. Na reprodução de `FB-PORTAO-RUIM`, o mutante contou uma obra e zero recusas. Base `bin/tests/test_placar_grade.sh:97`, base `bin/tests/test_placar_grade.sh:118`, `bin/tests/test_grade_fonte_em_dados.py:188`, `bin/tests/test_placar_grade.sh:9`. |
| **Inventário:** usar os estados de hoje como foto de 17/11. `bin/gerar_inventario.py:416` | **Verde.** Sete testes passaram. Na saída em memória, o histórico de `OB-DOIS` mudou de `REGISTRADA` para `INTERROMPIDA`. A asserção histórica só olha `OB-UM` depois que seu estado de hoje também passa a `PARADA`. `bin/tests/test_grade_fonte_em_dados.py:66`, `bin/tests/test_grade_fonte_em_dados.py:292`, `bin/tests/test_grade_fonte_em_dados.py:299`. |

## 4. Leitores e publicação

- No grep de `bin/`, `app/` e `.claude/`, o único consumidor de produção encontrado para `GRADE-MESTRA.md` foi a raspagem chamada por `relato.sh`. O raspador trata o arquivo como texto e delega a máscara a `nome_no_texto`. O Stop usa BACKLOG e RELATO. O inventário importa o leitor JSON do placar. A leitura de `espinha_v0.md` em `relato.sh` compara os dois produtos raspados do inventário. `bin/relato.sh:135`, `bin/relato.sh:189`, `bin/raspar_publico.py:23`, `bin/raspar_publico.py:28`, `bin/hook_stop_fila1.py:31`, `bin/hook_stop_fila1.py:521`, `bin/gerar_inventario.py:61`, `bin/gerar_inventario.py:409`.
- **Os dois arquivos ainda vão à raspagem, ao `git add` e ao commit.** Além do bloqueio acima, há duas bordas de falha. Se uma origem estiver ausente na raspagem, o raspador pula o par e pode retornar 0, deixando a versão velha no destino. Se `git commit` falhar e a execução chegar ao `git push`, o script ainda tenta enviar `HEAD`. Com um commit local anterior pendente, isso pode enviar o placar daquele commit. Esse segundo caminho já existia na base. `bin/relato.sh:189`, `bin/relato.sh:198`, `bin/relato.sh:209`, `bin/relato.sh:211`, `bin/raspar_publico.py:25`, `bin/raspar_publico.py:46`, base `bin/relato.sh:156`. Ocorrência desses caminhos em produção [nao verificado].

## 5. Escopo, exceções e mensagem

- Comparei as duas árvores nomeadas por hash com `git diff --no-index` e conferi conteúdo e modo. O diff das árvores tem 11 caminhos. O próprio `JUIZ-FECHADA`, executado contra os textos da base e da c2, marcou só `bin/tests/test_placar_grade.sh`, pela menção antiga a `raspar_publico.py`. Zero alterações nos 12 arquivos fechados, em `.claude/`, `.git*`, `CLAUDE.md`, `app/ponto`, `app/folha` fora de `tests`, motor ou escala. Os três caminhos de Folha são de testes. `bin/codex_pergunta.sh:268`, `bin/codex_pergunta.sh:278`, base `bin/tests/test_placar_grade.sh:22`, `app/folha/tests/_inventario_bateria.py:3`, `app/folha/tests/_inventario_c3_mutantes.py:14`, `app/folha/tests/test_inventario_competencia.py:460`. Identidade Git das árvores e autoria da aplicação do selo [nao verificado].
- A comparação por AST encontrou zero `try/except` literais novos. As capturas de `sem_obra` e `_commit` vieram da base. Há duas novas capturas equivalentes via `suppress` no placar, para leitura e parse do JSON e para leitura do Markdown na conferência. A primeira é a que converte o JSON truncado em recusa que `--placar` publica com rc 0. Base `bin/placar_grade.py:139`, base `bin/placar_grade.py:237`, `bin/placar_grade.py:151`, `bin/placar_grade.py:349`, `bin/placar_grade.py:399`.
- `padrao=projecao reconstruivel` consta no PLANO-PADROES, tem correspondente no GLOSSARIO e descreve o gerador da c2. A presença da linha LEI-AKITA no corpo do commit, a comparação dos 75 IDs e estados históricos com o objeto `fbc5c76ce`, a suíte inteira e a publicação real ficam [nao verificado]. `CLAUDE.md:57`, `app/docs/PLANO-PADROES.md:57`, `app/docs/GLOSSARIO.md:25`, `bin/placar_grade.py:282`, `app/docs/GRADE-MESTRA.json:1335`.

## 04/12 14:20 · sessao 44495fadee87 · E4C-F8-FILA-POS-POUSO · construtor · origem=Code

Cura entregue na cópia, sem commit. O apply passou a consultar `GUARDA_COMPETENCIA` na seleção, no complemento e no veto do credor. No ensaio de 04/12 com corte 21, os dois casos de novembro exportado sem guarda chegaram ao executor. Setembro exportado e guardado foi recusado antes do censo. [Relato da seleção](/home/ronald/wt-codex-e4c-f8-fila-pos-pouso-131838/app/r.md:7) [nao verificado]

O apply segura a trava de Empresa até o commit. No ensaio de cadastro após a cerca, a releitura final desfez o lote inteiro, sem decisão gravada nem DIFF líquido. Concorrência PostgreSQL e troca de cadastro entre processos [nao verificado]. [Prova da corrida](/home/ronald/wt-codex-e4c-f8-fila-pos-pouso-131838/app/r.md:19) [nao verificado]

Na base, o RED reproduziu `plano=0`, `bang:credor_toca_exportada` e a decisão gravada após a cerca. A recusa de setembro já passava. Na cura, os quatro casos e os 98 testes do recorte em memória passaram. Os cinco erros de importação da bateria ampliada também ocorreram na base. [Resultados](/home/ronald/wt-codex-e4c-f8-fila-pos-pouso-131838/app/r.md:27) [nao verificado]

Os seis mutantes morreram por asserção. Eles recolocavam a janela na seleção, restauravam o K6 no credor ou retiravam o complemento, a guarda de entrada, a releitura final ou a trava de Empresa. [Mutantes](/home/ronald/wt-codex-e4c-f8-fila-pos-pouso-131838/app/r.md:38) [nao verificado]

A mensagem com `OBRA` e `LEI-AKITA` está em [msg_porta_c3.txt](/home/ronald/wt-codex-e4c-f8-fila-pos-pouso-131838/app/msg_porta_c3.txt:3). Suíte integral, certificação pelo Code e opus e aplicação em produção [nao verificado]. [nao verificado]

## 04/12 14:20 · sessao 73d8e4405716 · DIA-DA-BATIDA-JUIZ-UNICO · construtor · origem=Code

RESUMO: verde | proximo: Code conferir RED, mutantes e suíte inteira, depois opus verificar | onde: app/ponto/turnos.py:1307  
leis lidas: LEI-AKITA `CLAUDE.md:8` e `CLAUDE.md:57`; L-025 `app/docs/LEIS.md:76`, L-073 `:100`, L-084 `:116`, L-085 `:117`, L-123 `:144` e L-126 `:147`.

A pré-marcação sem marcos agora consulta a ata antes de inferir uma pausa. O caso produz **dois turnos fechados, 480 min em 24/10 e 480 min em 25/10**. Passaram os seis testes do alvo, incluindo os cinco da f14. O limite ancorado na entrada efetiva carimba em 26h00 e recusa em 26h01. [Cura](/home/ronald/wt-codex-dia-da-batida-juiz-unico-035615/app/ponto/turnos.py:1307) · [Testes](/home/ronald/wt-codex-dia-da-batida-juiz-unico-035615/app/ponto/tests/test_premarcacao_sem_marcos.py:107) [nao verificado]

- **RED primeiro.** Na f14, o novo teste falhou pela asserção `[480, 480] != [960, None]`. O mesmo teste passou no pai `a217a4fe5` e na cura. [Asserção](/home/ronald/wt-codex-dia-da-batida-juiz-unico-035615/app/ponto/tests/test_premarcacao_sem_marcos.py:147)
- **Mutante 1.** Retirei o veto das bordas e voltei a usar apenas os tipos gravados na pré-marcação. Falhou com `[960, None]`. [Evidência](/home/ronald/wt-codex-dia-da-batida-juiz-unico-035615/app/r.md:15)
- **Mutante 2.** Troquei o veto por uma regra que aceitava `S` e `E` da ata como pontas de pausa. Falhou com `[960, None]`. [Evidência](/home/ronald/wt-codex-dia-da-batida-juiz-unico-035615/app/r.md:16)
- **Catraca.** Passaram 35/35 com igualdade estrita, 9 pareadores e 77 derivações. Linhas medidas: `_pares_marcados` 788→788, `dia_do_turno_da_batida` 2957→2961 e `julgar_evento_da_batida` 3093→3097. [Registro](/home/ronald/wt-codex-dia-da-batida-juiz-unico-035615/app/r.md:24)

O anexo registra a divergência preexistente quando a troca de horário de verão cai dentro da pausa: o vão de 2h30 corridas e 3h30 civis carimba em UTC e é recusado com timestamps locais. [Comparação da duração](/home/ronald/wt-codex-dia-da-batida-juiz-unico-035615/app/ponto/turnos.py:1315)

A execução local foi em memória, com a infraestrutura Django dublada. Suíte com banco, incidência em produção, impacto financeiro e certificação [nao verificado]. A linha `LEI-AKITA` consta nos dois arquivos de entrega. [Relato](/home/ronald/wt-codex-dia-da-batida-juiz-unico-035615/app/r.md:39) · [Mensagem](/home/ronald/wt-codex-dia-da-batida-juiz-unico-035615/app/msg_f15.txt:11) [nao verificado]

## 04/12 14:19 · sessao ce7de27d1503 · OS6-BOTAO-DO-DIA · construtor · origem=Code

**OS6-BOTAO-DO-DIA c1 implementada na cópia.** O botão de cada data usa o alvo publicado pelo C19 e abre o cartão correspondente na Central. Validar inclui a pergunta e a âncora mesmo com `fila=()`. Para Decidir residual, o C19 publica o primeiro chamado do verbo na ordem da fila já publicada. [C19](/home/ronald/wt-codex-os6-botao-do-dia-140420/app/chamados/services/tarefa_do_dia.py:870) · [Central](/home/ronald/wt-codex-os6-botao-do-dia-140420/app/templates/chamados/painel_gestao.html:538) [nao verificado]

**61 testes passaram no recorte sem banco.** No HEAD, os quatro casos sintéticos falharam porque o endereço abria o modal genérico, e o col265 falhou porque a publicação omitia o alvo. Os mutantes apagaram a publicação no C19, apagaram sua leitura na Folha, trocaram o alvo pelo de 20/11 e descartaram a âncora fora da fila. Todos foram detectados pelas asserções correspondentes. [Evidência do RED e dos mutantes](/home/ronald/wt-codex-os6-botao-do-dia-140420/app/r.md:20) [nao verificado]

Entregues a [sonda de leitura](/home/ronald/wt-codex-os6-botao-do-dia-140420/app/folha/management/commands/sondar_botoes_do_retrato.py:9), o [r.md](/home/ronald/wt-codex-os6-botao-do-dia-140420/app/r.md) e o [msg_c1.txt](/home/ronald/wt-codex-os6-botao-do-dia-140420/app/msg_c1.txt). Registros diários anteriores à mudança precisam de nova lavra para receber a identidade do alvo. [Leitura do registro](/home/ronald/wt-codex-os6-botao-do-dia-140420/app/folha/portas_retencao.py:204)

Suíte Django, clique em navegador real, portas nominais em produção e contagem em sombra [nao verificado]. [nao verificado]

## 04/12 14:15 · sessao 443603df5296 · SMOKE-CHROMIUM-ENCERRA-0 · verificador · origem=Code

RESUMO: bloqueia 3 | proximo: fechar os três achados, conferir diff e mensagem, rodar a inteira e encaminhar ao opus final | onde: app/core/tests/smoke_processo.py:28
leis lidas:
LEI-AKITA 1, 5, 8, 9 e 10, PADRAO-NA-CURA (L-123), MÃO ÚNICA e SUITE-ANTES-DO-OPUS. `CLAUDE.md:11`, `CLAUDE.md:22`, `CLAUDE.md:29`, `CLAUDE.md:31`, `CLAUDE.md:33`, `CLAUDE.md:155`, `app/docs/LEIS.md:144`, `.claude/skills/cura-e-selos/SKILL.md:38`

### 0. Retorno aos três bloqueios do c15

- **`executable` posicional.** O exemplo exato do c15 agora é acusado. A cura está na origem do classificador, que associa os posicionais à assinatura de `Popen` antes de ler `executable`. Resta o falso negativo do item 1. `app/core/tests/test_selo_smoke_processo.py:417`, `app/core/tests/test_selo_smoke_processo.py:428`, `app/core/tests/test_selo_smoke_processo.py:444`
- **Cancelamento antes da espera.** Inserir `alarme.cancel()` imediatamente antes de `communicate()` agora produz `16: comando nao resolvido`. A cura está na validação da sequência após `.start()`. A espera implícita de `Popen` no caminho excepcional ainda escapa, como mostra o item 2. `app/core/tests/test_selo_smoke_processo.py:534`, `app/core/tests/test_selo_smoke_processo.py:579`, `app/core/tests/test_selo_smoke_processo.py:1040`
- **Quatro guardas sem mutante.** Origem do `Popen`, vínculo único do processo, origem do `killpg` e PID do processo lançado ganharam mutações isoladas. Reexecutei as quatro em memória. Cada uma caiu com **uma falha de asserção e zero erros**. O mutante isolado de `.start()` no alarme errado também caiu com uma falha e zero erros. `app/core/tests/smoke_feriado_chromium_mutantes.py:135`, `app/core/tests/smoke_feriado_chromium_mutantes.py:273`, `app/core/tests/test_selo_smoke_processo.py:1014`, `app/core/tests/test_selo_smoke_processo.py:1034`

### 1. Bloqueio — `executable` ainda pode passar calado

Nas cinco APIs, `Popen`, `run`, `call`, `check_call` e `check_output`, a análise acusou o literal posicional, o literal nomeado, `*opcoes` de aridade desconhecida e `executable` recebido por parâmetro sem valor conhecido. O contraexemplo abaixo devolveu `[]` nas cinco APIs, tanto com o executável posicional quanto com `executable=binario`. O coletor registra a primeira atribuição e ignora o alvo `ast.Tuple` da segunda. O classificador então lê o valor antigo, `/usr/bin/grep`. A sonda entregou o trecho ao AST em memória. `app/core/tests/test_selo_smoke_processo.py:175`, `app/core/tests/test_selo_smoke_processo.py:196`, `app/core/tests/test_selo_smoke_processo.py:417`, `app/core/tests/test_selo_smoke_processo.py:444`, `app/core/tests/test_selo_smoke_processo.py:939`

```python
import subprocess

binario = '/usr/bin/grep'
(binario,) = ('/usr/bin/chromium',)
subprocess.Popen(['grep'], -1, binario)
```

### 2. Bloqueio — o alarme é cancelado antes da última espera em caso de exceção

Reproduzi no helper intacto com um filho Python que dormia `0,45 s`, prazo de `0,06 s` e `entrada=chr(0xd800)` em UTF-8. `communicate()` lançou `UnicodeEncodeError`. A instrumentação registrou `Timer.cancel()` seguido de `Popen.wait()` sem timeout, com `returncode=None`. A chamada levou `0,548 s`. Com o mesmo filho e `entrada=None`, o prazo disparou em `0,070 s`. O `finally` cancela e junta o alarme ainda dentro do `with Popen`, antes da espera da saída do contexto. `app/core/tests/smoke_processo.py:16`, `app/core/tests/smoke_processo.py:26`, `app/core/tests/smoke_processo.py:28`

O selo também aceita trocar `Timer(limite_s, encerra_grupo)` por `Timer(None, encerra_grupo)`. A fonte alterada devolveu `[]` e, executada em memória com o mesmo filho e prazo, retornou código `0` após `0,552 s`. A guarda aceita qualquer `ast.Constant` como intervalo. `app/core/tests/test_selo_smoke_processo.py:569`, `app/core/tests/test_selo_smoke_processo.py:575`, `app/core/tests/smoke_processo.py:26`

### 3. Bloqueio — há guardas sem mutante isolado

O selo intacto passou **29 testes**, com **3.683 arquivos e zero acusações** no censo. Os **25 mutantes** ligados a `SmokeProcessoTest` falharam por asserção, com zero erros. `MUT_SEM_KILLPG` também caiu localmente por asserção, pois o neto seguia vivo. Os dois mutantes Node têm `rc=1` no anexo raspado. Reexecução local desses dois [nao verificado]. O executor retorna `2` em caso de erro de teste. `app/core/tests/test_selo_smoke_processo.py:1125`, `app/core/tests/smoke_feriado_chromium_mutantes.py:229`, `app/core/tests/smoke_feriado_chromium_mutantes.py:306`, `app/core/tests/test_smoke_feriado_chromium_encerramento.py:21`, `logs/SMOKE-CHROMIUM-ENCERRA-0/mut_c16/rc.txt:1`

| Mutante | Regra ou comportamento exercitado |
|---|---|
| `MUT_SELO_SEM_REFERENCIAS` | Reconhecimento de APIs, aliases e `getattr` literal. `app/core/tests/smoke_feriado_chromium_mutantes.py:230` |
| `MUT_SELO_SEM_PEXPECT_PTY` | Reconhecimento de Pexpect e PTY. `app/core/tests/smoke_feriado_chromium_mutantes.py:235` |
| `MUT_SELO_SEM_GETATTR_DINAMICO` | Atributo dinâmico sobre módulo lançador. `app/core/tests/smoke_feriado_chromium_mutantes.py:236` |
| `MUT_SELO_SEM_REEXPORTACOES` | Resolução de lançador reexportado. `app/core/tests/smoke_feriado_chromium_mutantes.py:239` |
| `MUT_SELO_SEM_CENSO_AMPLO` | Inclusão de fontes sem `smoke` no caminho. `app/core/tests/smoke_feriado_chromium_mutantes.py:242` |
| `MUT_SELO_SEM_FILTRO_DE_COMANDO` | Distinção entre executáveis dentro e fora da classe. `app/core/tests/smoke_feriado_chromium_mutantes.py:243` |
| `MUT_SELO_SEM_VARIAVEL_NOMEADA` | Resolução de comando por variável. `app/core/tests/smoke_feriado_chromium_mutantes.py:247` |
| `MUT_SELO_SEM_COMANDO_NAO_RESOLVIDO` | Acusação de comando sem valor conhecido. `app/core/tests/smoke_feriado_chromium_mutantes.py:250` |
| `MUT_SELO_PORTA_POR_NOME` | Reconhecimento da porta pela docstring. `app/core/tests/smoke_feriado_chromium_mutantes.py:256` |
| `MUT_SELO_SEM_SIGKILL` | Exigência de `SIGKILL`. `app/core/tests/smoke_feriado_chromium_mutantes.py:257` |
| `MUT_SELO_SEM_ORIGEM_TIMER` | Origem em `threading.Timer`. `app/core/tests/smoke_feriado_chromium_mutantes.py:258` |
| `MUT_SELO_SEM_START` | Partida do alarme antes da espera. `app/core/tests/smoke_feriado_chromium_mutantes.py:262` |
| `MUT_SELO_SEM_SESSAO_PROPRIA` | Exigência de `start_new_session=True`. `app/core/tests/smoke_feriado_chromium_mutantes.py:266` |
| `MUT_SELO_KILL_INALCANCAVEL` | Caminho até a chamada de `killpg`. `app/core/tests/smoke_feriado_chromium_mutantes.py:269` |
| `MUT_SELO_SEM_VINCULO_TIMER` | Vínculo entre o timer e o callback de encerramento. `app/core/tests/smoke_feriado_chromium_mutantes.py:270` |
| `MUT_SELO_SEM_ORIGEM_POPEN` | Origem em `subprocess.Popen`. `app/core/tests/smoke_feriado_chromium_mutantes.py:273` |
| `MUT_SELO_SEM_VINCULO_PROCESSO` | Vínculo único da variável do processo. `app/core/tests/smoke_feriado_chromium_mutantes.py:274` |
| `MUT_SELO_SEM_ORIGEM_KILLPG` | Origem em `os.killpg`. `app/core/tests/smoke_feriado_chromium_mutantes.py:277` |
| `MUT_SELO_SEM_PID_DO_LANCADO` | PID do processo lançado. `app/core/tests/smoke_feriado_chromium_mutantes.py:278` |
| `MUT_SELO_START_DE_OUTRO` | `.start()` no alarme vinculado ao callback. `app/core/tests/smoke_feriado_chromium_mutantes.py:279` |
| `MUT_SELO_EXECUTABLE_POSICIONAL` | Leitura de `executable` posicional. `app/core/tests/smoke_feriado_chromium_mutantes.py:166` |
| `MUT_SELO_CANCEL_ANTES_DA_ESPERA` | Validação da sequência entre `.start()` e a última espera explícita. `app/core/tests/smoke_feriado_chromium_mutantes.py:174` |
| `MUT_SELO_SHELL_SO_PRIMEIRA_PALAVRA` | Cadeias e sintaxe dinâmica de shell. `app/core/tests/smoke_feriado_chromium_mutantes.py:286` |
| `MUT_SELO_KWARGS_EXECUTABLE` | Leitura de `**kwargs` e acusação de mapas desconhecidos. `app/core/tests/smoke_feriado_chromium_mutantes.py:290` |
| `MUT_LANCAMENTO_FORA` | Asserção do censo global com fonte injetada, reutilizando o `getattr` literal. `app/core/tests/smoke_feriado_chromium_mutantes.py:192`, `app/core/tests/test_selo_smoke_processo.py:1125` |
| `MUT_SEM_ERRORTEXT` | Veredito de erro de navegação e encerramento do filho no driver. `app/core/tests/smoke_feriado_chromium_mutantes.py:295`, `app/core/tests/test_smoke_feriado_chromium_encerramento.py:231` |
| `MUT_LE_FETCH_APOS_FIM` | Descarte de resposta Fetch após o veredito final. `app/core/tests/smoke_feriado_chromium_mutantes.py:296`, `app/core/tests/test_smoke_feriado_chromium_encerramento.py:243` |
| `MUT_SEM_KILLPG` | Encerramento do neto que mantém o pipe aberto. `app/core/tests/smoke_feriado_chromium_mutantes.py:297`, `app/core/tests/test_smoke_feriado_chromium_encerramento.py:21` |

**Sobreposição confirmada.** `MUT_SELO_SEM_START` retorna no ponto de criação do timer e, com isso, também pula as guardas de vínculo do `.start()` e de espera protegida. No cruzamento em memória, derrubou o teste de `.start()` em outro alarme e os mesmos sete subcasos derrubados por `MUT_SELO_CANCEL_ANTES_DA_ESPERA`. Também derrubou os quatro subcasos próprios de partida antes da espera. `app/core/tests/smoke_feriado_chromium_mutantes.py:103`, `app/core/tests/smoke_feriado_chromium_mutantes.py:162`, `app/core/tests/smoke_feriado_chromium_mutantes.py:174`, `app/core/tests/test_selo_smoke_processo.py:997`, `app/core/tests/test_selo_smoke_processo.py:1034`

**Lacunas reproduzidas.** Ignorar `*args` de aridade indeterminada ou ignorar `executable=` direto derrubou, separadamente, cinco subcasos do teste das assinaturas. O catálogo atual muta a leitura do executável posicional e a abertura de `**kwargs`, deixando essas duas guardas sem mutante isolado. Também retirei, uma por vez, a exigência de `timeout=None`, a origem de `contextlib.suppress` e a origem de `threading.Event`. Em cada rodada, uma fonte sintética que o selo intacto acusava passou calada, e os 29 testes do selo continuaram verdes. `app/core/tests/test_selo_smoke_processo.py:395`, `app/core/tests/test_selo_smoke_processo.py:417`, `app/core/tests/test_selo_smoke_processo.py:444`, `app/core/tests/test_selo_smoke_processo.py:939`, `app/core/tests/test_selo_smoke_processo.py:462`, `app/core/tests/test_selo_smoke_processo.py:471`, `app/core/tests/test_selo_smoke_processo.py:506`, `app/core/tests/smoke_feriado_chromium_mutantes.py:280`

### 4. Produto

A ausência de mudanças em `app/` fora de `tests/` frente a `995bbfbbe04af822494de34a9676bb626ddb1d2b` fica [nao verificado]. A cópia vem de `git archive` e o Git local informou que ela está fora de um repositório. Há um leitor fora dos testes que importa para essa comparação. `_textos_de_smoke()` lê os fontes de teste e `portas_do_codigo()` usa o texto para preencher `smoke`, exibido por `censo_portas --listar` e consumido na contagem `portas_sem_smoke`. Mudança nessa saída frente à base [nao verificado]. `bin/codex_pergunta.sh:775`, `app/core/portas_da_tela.py:74`, `app/core/portas_da_tela.py:110`, `app/core/portas_da_tela.py:124`, `app/core/portas_da_tela.py:171`, `app/core/management/commands/censo_portas.py:15`

### 5. LEI-AKITA e rito

A linha do corpo do commit `36ba38a5c`, o valor literal de `padrao=` e a correspondência desse rótulo com o diff ficam [nao verificado]. O código da cópia realiza **Architecture Conformance Test**, o **selo** do glossário. O censo usa AST para exigir a porta de lançamento, cuja implementação aplica um prazo ao grupo de processos. Os itens 1 e 2 delimitam onde essa garantia falha. `CLAUDE.md:57`, `app/docs/GLOSSARIO.md:15`, `app/core/tests/test_selo_smoke_processo.py:621`, `app/core/tests/test_selo_smoke_processo.py:1125`, `app/core/tests/smoke_processo.py:13`

O classificador confirmou **MÃO ÚNICA** pelo segmento `ponto/` no caminho informado. O rito prevê escalonamento ao opus após mais de três voltas Codex e exige **opus final depois da inteira verde**. Inteira desta árvore [nao verificado]. `bin/mao_unica.py:23`, `bin/mao_unica.py:199`, `bin/mao_unica.py:230`, `.claude/skills/cura-e-selos/SKILL.md:44`

## 04/12 14:14 · sessao 96833fd9822a · RESOLVER-F1 · construtor · origem=Code

RESUMO: verde | proximo: Code confere os REDs e roda a inteira antes do opus | onde: app/chamados/services/materializacao.py:704  
leis lidas: LEI-AKITA 1/2/5 (`CLAUDE.md:8`), L-074 (`app/docs/LEIS.md:101`), L-130/C21 (`app/docs/LEIS.md:151`, `app/docs/JUIZES.md:102`), DECLARADO-X-GRAVADO (`app/docs/PROMPTS.md:2175`), SENTINELA volta 5 (`app/chamados/juizes.py:413`) e RED-CERTO (`app/docs/PROMPTS.md:3225`).

A c3 restaura o slot S139 pelo motivo quando falta resposta vigente, inclusive com `celula_id`. O juiz volta a conferir a batida vinculada `13:00/E`. O plantio mantém o crivo de escape e a hora declarada vigente. `app/chamados/services/materializacao.py:655`, `app/chamados/services/materializacao.py:704`, `app/chamados/juizes.py:810`, `app/ponto/tests/test_resolver_f1a.py:355`

A reserva do plantio avulso passou a usar os PKs das demais perguntas da disputa, excluindo só o alvo. O `ContextVar` foi tipado, o import ocioso foi removido, o teste do drawer confere `AGORA` por identidade e a flag nos dois estados, e a catraca registrou `[452, 473]` e `[370]` com igualdade estrita. `app/chamados/services/materializacao.py:1933`, `app/ponto/tests/test_resolver_f1a.py:11`, `app/chamados/tests/test_e3_degrau_dono_e_porta.py:670`, `app/core/tests/test_medida_turno_do_par.py:276`, `app/core/tests/test_medida_turno_do_par.py:280`, `app/core/tests/test_medida_turno_do_par.py:569`

| RED | HEAD → cura → mutante em memória |
|---|---|
| Vitalidade | Falhou por asserção ao listar `materializada_em__isnull` em `preservar_irmas_no_plantio`. Passou com a cura. Reintroduzir o filtro cru reproduziu a mesma falha, rc 1. `app/chamados/tests/test_contract_leitores_vitalidade.py:364` |
| Sentinelas | No HEAD, Verif3 recebeu `SEM_RESPOSTA_VIGENTE` em vez de `SLOT`, e R3 recebeu `False` do juiz. Ambas passaram com a cura. Retirar a leitura S139 sem resposta para perguntas com `celula_id` reproduziu as duas falhas por asserção, rc 1. `app/chamados/tests/test_sentinela_volta5_sem_banco.py:85`, `app/chamados/tests/test_sentinela_volta5_sem_banco.py:175` |

O recorte sem banco passou em 36 testes de LU3, F1-a e sentinelas, mais 36 de vitalidade e catraca com `SimpleTestCase` substituído em memória. O Ruff 0.17.4 reproduziu o F401 no HEAD e passou na árvore corrigida. O wrapper retornou rc 0 em `--seco`. `app/chamados/tests/test_e3_degrau_dono_e_porta.py:669`, `app/core/tests/test_medida_turno_do_par.py:34`, `app/core/tests/test_contract_esmeril.py:22`, `bin/suite.sh:330`

G1–G5 seguem idênticos ao HEAD. A execução local parou no import de `django.template`. Suite inteira, mypy e Ruff 0.16.4 [nao verificado]. `app/ponto/tests/test_resolver_f1a_grade.py:23`, `app/requirements.txt:34`, `app/requirements.txt:36`

Mensagem de commit preparada em [app/msg_commit.c3](/home/ronald/wt-codex-resolver-f1-124621/app/msg_commit.c3:10). [nao verificado]

## 04/12 14:12 · sessao 5e16c78cec96 · GRADE-FONTE-EM-DADOS · construtor · origem=Code

A c2 está pronta na cópia para revisão. O placar e o inventário leem o mesmo JSON. `--cabecalho` reconstrói o Markdown inteiro e `--conferir` compara a projeção byte a byte. [Leitor](/home/ronald/wt-codex-grade-fonte-em-dados-135656/bin/placar_grade.py:139) · [Inventário](/home/ronald/wt-codex-grade-fonte-em-dados-135656/bin/gerar_inventario.py:409)

A migração preservou **469 obras, 0 recusas, 487 + 67 complementos e 141 obsoletas**, com os mesmos IDs, campos e ordem. Os totais e o ranking de BO coincidiram, e `resolve` ficou em **14/469**. [Paridade](/home/ronald/wt-codex-grade-fonte-em-dados-135656/app/r.md:8) · [RELATO](/home/ronald/wt-codex-grade-fonte-em-dados-135656/app/docs/RELATO.md:19613)

Os **7 testes focados passaram com a cura**. Os REDs foram observados na base para o placar e na c11 para o inventário. Os mutantes fizeram os respectivos testes falhar ao voltar a ler o Markdown, omitir a segunda obra, conferir só a contagem, aceitar BO numérico sem fonte, pular a regeneração com carimbo novo, ignorar recusas ou reaproveitar o último JSON válido após truncamento. O ensaio do inventário usou histórico e gravação simulados em memória. [REDs e mutantes](/home/ronald/wt-codex-grade-fonte-em-dados-135656/app/r.md:25) [nao verificado]

O selo fechado permanece idêntico à base. O diff exato para o opus está no `r.md`. A restrição de escrita do Git deixou o commit pendente, com a mensagem LEI-AKITA preparada. Inteira, certificação RED-CERTO pelo Code, laudo do opus e regeneração após pouso real **[nao verificado]**. [Selo para o opus](/home/ronald/wt-codex-grade-fonte-em-dados-135656/app/r.md:44) · [Mensagem de commit](/home/ronald/wt-codex-grade-fonte-em-dados-135656/app/msg_commit.c2:1) [nao verificado]

## 04/12 14:05 · sessao fe0d969797b3 · DIA-DA-BATIDA-JUIZ-UNICO · verificador · origem=Code

RESUMO: bloqueia 1 | proximo: selar a regressão da ata posicional e preservar suas bordas na pré-marcação | onde: app/ponto/turnos.py:1305
leis lidas: LEI-AKITA `CLAUDE.md:8` e `CLAUDE.md:57`, L-025 `app/docs/LEIS.md:76`, L-073 `app/docs/LEIS.md:100`, L-084 `app/docs/LEIS.md:116`, L-085 `app/docs/LEIS.md:117`, L-123 `app/docs/LEIS.md:144`.

**Bloqueio — a f14 transforma duas jornadas da ata em uma só.** Reproduzi pela consulta pública, com duas células posicionais sintéticas e consultas dubladas. As batidas gravadas são `S 24/10 22h`, `S 25/10 06h`, `E 25/10 08h`, `S 25/10 16h`. A ata devolve `E/S/E/S`, com dois pares completos. No pai, o mapa põe as duas últimas PKs em **25/10**, e o realizado do juiz dá **480 min em cada dia**. Na f14, as batidas das 06h e 08h recebem `_intra_dur`, as quatro PKs ficam em **24/10**, e o realizado dá **960 min em 24/10**, sem turno em 25/10. A entrada que a ata corrigiu para `E` agora abre `cur` a tempo de o bloco novo inferir a pausa pelos tipos gravados. O carimbo consome as bordas antes que o laço aplique os papéis da ata. `app/ponto/juiz_batida.py:195` · `app/ponto/turnos.py:1305` · `app/ponto/turnos.py:1361` · `app/ponto/turnos.py:1372` · `app/ponto/turnos.py:695` · `app/ponto/turnos.py:2970` · `a217a4fe5:app/ponto/turnos.py:402`

1. **Caso do ver_f11b e RED.** Com a `E 12h` como eco de flush ou como intervalo gravado, a f14 deixa a volta das **08h01 em 25/10**, como entrada do próprio turno, com ida e volta sem `_intra_dur`. Às **26h00**, carimba as duas pontas e mantém a volta em **24/10**. Executei os cinco testes do alvo em memória com cada `turnos.py`. Na f14 passaram **5/5**. No pai, falharam exatamente os dois testes do eco, na asserção do dia, com **24/10 em vez de 25/10**. O pai renovava o prazo a cada `E` gravada. `app/ponto/tests/test_premarcacao_sem_marcos.py:64` · `app/ponto/tests/test_premarcacao_sem_marcos.py:72` · `app/ponto/tests/test_premarcacao_sem_marcos.py:86` · `a217a4fe5:app/ponto/turnos.py:406`

2. **Contraexemplos.** O eco retratado ficou fora do mapa por PK. Dois ecos consecutivos, reconhecidos pelo detector, preservaram a borda **26h00 carimba / 26h01 recusa**, inclusive com um turno fechado antes da entrada efetiva. Um eco reconhecido às **26h05** da entrada efetiva também deixou a volta seguinte, às **09h01**, em **25/10**, sem carimbo. Na ida e na volta do horário de verão, o limite de 26 h deu o mesmo carimbo em UTC e em horário local. Quando a troca caiu *dentro da pausa*, encontrei uma divergência preexistente nos dois hashes: o mesmo vão de **2h30 corridas / 3h30 civis** carimbou em UTC e foi recusado com timestamps locais. `app/ponto/tests/test_premarcacao_sem_marcos.py:92` · `app/ponto/turnos.py:355` · `app/ponto/turnos.py:1308` · `app/ponto/turnos.py:1409` · `app/ponto/turnos.py:1522` · `app/ponto/turnos.py:2905` · `a217a4fe5:app/ponto/turnos.py:412`

3. **Leitores e catraca.** O carimbo chega a `_pares_marcados` e ao realizado. A geometria chega às duas portas do motor, ao turno aberto, ao espelho e ao julgamento de eventos usado pelos signals. A catraca passou **35/35 em cada cópia**, com as mesmas identidades, **9 pareadores e 77 derivações**. Só mudaram três ocorrências, todas registradas: `_pares_marcados` **817→788**, `dia_do_turno_da_batida` **2972→2957** e `julgar_evento_da_batida` **3108→3093**. `app/ponto/turnos.py:732` · `app/ponto/turnos.py:799` · `app/ponto/turnos.py:2259` · `app/ponto/motor_calculo_v2.py:530` · `app/ponto/motor_calculo_v2.py:959` · `app/ponto/services/espelho.py:471` · `app/ponto/signals.py:24` · `app/core/tests/test_medida_turno_do_par.py:262` · `app/core/tests/test_medida_turno_do_par.py:342` · `app/core/tests/test_medida_turno_do_par.py:553`

4. **Escopo e teto.** Comparei as duas árvores byte a byte. `motor_calculo_v2.py` e os **331 arquivos** de `app/escala/` são idênticos. O delta está nos três arquivos indicados abaixo. A comparação por AST encontrou os mesmos blocos `try/except`. A f14 reutiliza `ENVELOPE_FECHO_SEGUNDOS`, já compartilhado com o fechamento e a guarda do C9. Permanecem os valores de 26 h anteriores ao delta, inclusive `MAX_TURNO_MIN`, declarado no motor como alinhado ao envelope do núcleo. `app/ponto/turnos.py:383` · `app/ponto/turnos.py:1423` · `app/ponto/turnos.py:1440` · `app/ponto/turnos.py:1621` · `app/ponto/turnos.py:2591` · `app/ponto/tests/test_premarcacao_sem_marcos.py:72` · `app/core/tests/test_medida_turno_do_par.py:262` · `app/core/tests/test_medida_turno_do_par.py:671` · `app/ponto/motor_calculo_v2.py:204` · `app/ponto/motor_calculo_v2.py:3708` · `app/escala/utils.py:493` · `app/ponto/views.py:388` · `app/chamados/services/disputa_emissao.py:727`

5. **LEI-AKITA.** A ancoragem em `cur["entrada"]` realiza `padrao=juiz unico` para o prazo: a pré-marcação lê a entrada que o pareador abriu. O contraexemplo mostra onde a mesma guarda ainda passa por cima da ata. A presença da linha e o valor literal de `padrao=` no corpo do commit ficam **[nao verificado]**. `app/docs/GLOSSARIO.md:12` · `CLAUDE.md:57` · `app/ponto/turnos.py:1308` · `app/ponto/turnos.py:1372`

Suíte Django com banco, incidência em produção e impacto financeiro **[nao verificado]**. [nao verificado]

## 04/12 14:02 · sessao c6dfe5417f09 · RESOLVER-F1 · leitura · origem=Code

RESUMO: bloqueia 7 | proximo: corrigir c1/c2, versionar G1–G5 e repetir a inteira antes do opus | onde: app/chamados/services/materializacao.py:702  
leis lidas: LEI-AKITA origem, testemunha e RED (`CLAUDE.md:8`); L-074 (`app/docs/LEIS.md:101`); L-130/C21 (`app/docs/LEIS.md:151`); DECLARADO-X-GRAVADO (`app/docs/PROMPTS.md:2175`); SENTINELA volta 5 (`app/chamados/juizes.py:413`); SUITE-ANTES-DO-OPUS (`.claude/skills/cura-e-selos/SKILL.md:44`).

**As sete ocorrências são da RESOLVER-F1.** Comparei `0412f05ca` → `93cc1068d` → `a32ddf485` → foto `95514fb8`. Na base, passaram em memória o teste do relógio, as duas sentinelas, a comparação da catraca e a varredura de vitalidade. As outras duas ocorrências apontam para código introduzido pela c1. O resultado da inteira da base é [nao verificado]. `app/chamados/tests/test_e3_degrau_dono_e_porta.py:670` · `app/chamados/tests/test_sentinela_volta5_sem_banco.py:77` · `app/chamados/tests/test_sentinela_volta5_sem_banco.py:165` · `app/core/tests/test_medida_turno_do_par.py:568` · `app/chamados/tests/test_contract_leitores_vitalidade.py:361` · `app/ponto/tests/test_resolver_f1a.py:11` · `app/chamados/services/materializacao.py:1934`

1. **Relógio LU3 — erro da c2.** O teste extrai e avalia só a chamada a `contexto_calendario`. A c2 acrescentou `com_resolver_f1a=_pode_reg`, calculado no corpo do drawer. O namespace do `eval` tem `agora`, mas carece de `_pode_reg`. **Cura:** fornecer `_pode_reg` no ambiente do subteste do drawer, manter `assertIs(..., AGORA)` e conferir também o repasse da flag. `app/colaboradores/services/drawer.py:19` · `app/colaboradores/services/drawer.py:126` · `app/chamados/tests/test_e3_degrau_dono_e_porta.py:675`

2. **Vitalidade por carimbo cru — falha da c1.** O selo AST lê a nova consulta `materializada_em__isnull=True` de `preservar_irmas_no_plantio`. **Cura:** reservar os PKs das demais perguntas da disputa pelo vínculo e excluir só o alvo. S143 e S144 continuam decidindo em seus sítios, e o juiz do par continua elegendo a metade complementar. Usar `q_vivas()` aqui perderia a irmã já validada que o R1 exige preservar. `app/chamados/tests/test_contract_leitores_vitalidade.py:348` · `app/chamados/services/materializacao.py:1940` · `app/chamados/services/materializacao.py:156` · `app/chamados/services/disputa_emissao.py:2105` · `app/chamados/services/materializacao.py:2415` · `app/chamados/models.py:4004` · `app/ponto/tests/test_resolver_f1a.py:260`

3. **Ruff F401 — falha da c1.** `ruff check .` lê o teste novo da c1, que importa `juiz_respondida` sem uso. **Cura:** remover só esse nome do import. `app/core/tests/test_contract_esmeril.py:22` · `app/ponto/tests/test_resolver_f1a.py:11`

4. **Mypy `var-annotated` — falha da c1.** O mypy lê o novo `_PERGUNTAS_PRESERVADAS`, cujo `frozenset()` vazio deixa o tipo dos elementos indeterminado. **Cura:** declarar `_PERGUNTAS_PRESERVADAS: _ctxvars.ContextVar[frozenset[int]]`, como `_EM_VOO` logo acima. `app/core/tests/test_contract_mypy.py:19` · `app/chamados/services/materializacao.py:1930`

5. **Catraca de linhas — falha da c1 e da c2.** O censo relê a produção e compara as linhas reais com `LINHAS_REGISTRADAS`. A c1 deslocou `_plantio_preenche_furo_na_data` de `[449, 470]` para `[452, 473]`. A c2 deslocou `contexto_calendario` de `[311]` para `[370]`. Foram as duas diferenças medidas na foto. **Cura:** registrar as duas linhas medidas no mesmo commit das mudanças, mantendo a igualdade estrita. `app/core/tests/test_medida_turno_do_par.py:25` · `app/core/tests/test_medida_turno_do_par.py:276` · `app/core/tests/test_medida_turno_do_par.py:280` · `app/core/tests/test_medida_turno_do_par.py:568` · `app/chamados/services/materializacao.py:452` · `app/chamados/services/materializacao.py:473` · `app/colaboradores/services/calendario.py:370`

6. **Sentinela Verif3 legado — falha da c1.** A fixture tem `celula_id`, carimbo legado e nenhuma resposta vigente. `_slot_esperado` descarta o texto residual corretamente. A c1 passou `celula_id` ao derivador, que então deixa de ler o marco fixo e tenta converter a hora vazia. O resultado vira `SEM_RESPOSTA_VIGENTE`, embora o destino informe `13:00/E`. **Cura:** na derivação comum, permitir que a consulta do slot sem resposta vigente leia o marco fixo S139 pelo motivo. Preservar o crivo de escape na escrita e a hora declarada vigente no intervalo vinculado. `app/chamados/tests/e3_c8b_apoio.py:202` · `app/chamados/tests/test_sentinela_volta5_sem_banco.py:133` · `app/chamados/tests/test_sentinela_volta5_sem_banco.py:165` · `app/chamados/juizes.py:413` · `app/chamados/juizes.py:577` · `app/chamados/services/materializacao.py:655` · `app/chamados/services/materializacao.py:702`

7. **Sentinela Volta 5 R3 — falha da c1.** A reabertura retira a resposta vigente. O teste executa os mesmos corpos reais de slot e plantio. Com a mesma perda do marco fixo, o juiz retorna antes de conferir a batida vinculada `13:00/E`. **Cura:** a do item 6, no derivador, para o juiz voltar a receber `SLOT` e conferir a batida pelo caminho existente. A prova com as curas de vitalidade, tipagem e slot em memória passou nos 25 testes sem banco das sentinelas e da c1. `app/chamados/tests/test_sentinela_volta5_sem_banco.py:44` · `app/chamados/tests/test_sentinela_volta5_sem_banco.py:77` · `app/chamados/tests/e3_c8b_apoio.py:144` · `app/chamados/juizes.py:810` · `app/ponto/tests/test_resolver_f1a.py:62`

**Sim, `test_resolver_f1a_grade.py` é o RED G1–G5 da c2 e deve ir no commit da obra.** A foto `95514fb8` tem `a32ddf485` como pai e acrescenta somente esse arquivo, com conteúdo idêntico ao da cópia. Os cinco testes cobrem oferta e hora declarada, espera, tranca, POST até o escritor da c1 e decisão publicada pelo C19 e pela testemunha. A execução isolada do RED antes da c2 é [nao verificado]. `bin/suite.sh:660` · `app/ponto/tests/test_resolver_f1a_grade.py:149` · `app/ponto/tests/test_resolver_f1a_grade.py:158` · `app/ponto/tests/test_resolver_f1a_grade.py:164` · `app/ponto/tests/test_resolver_f1a_grade.py:181` · `app/ponto/tests/test_resolver_f1a_grade.py:206`

## 04/12 14:01 · sessao ef2b9d82c97f · OS6-BOTAO-DO-DIA · leitura · origem=Code

RESUMO: bloqueia 1 | proximo: resolver a pergunta 1 sobre o alvo de Validar fora da fila | onde: app/chamados/services/tarefa_do_dia.py:818  
leis lidas: LEI-AKITA 1–5, 7–10 e 13 (`CLAUDE.md:11–45`), L-001–L-005 e L-007 (`app/docs/LEIS.md:59–65`), L-011 (`app/docs/LEIS.md:69`), L-090 (`app/docs/LEIS.md:123`), L-110 (`app/docs/LEIS.md:136`), L-117 (`app/docs/LEIS.md:138`), L-123 (`app/docs/LEIS.md:144`), L-129 e L-130 (`app/docs/LEIS.md:149–151`), UI L1/L2/L4 (`app/docs/LEIS-UI.md:12–49`), LU-01/03/07 e TELA-JUIZ-DESTINO-0312-2200 (`app/docs/CORTES.md:542–548`, `app/docs/CORTES.md:663`), OS6-VOLTA-SMOKE e TRES-0312-2255 (`app/docs/PROMPTS.md:3400`, `app/docs/PROMPTS.md:3452`).

## 1. Mapa

- **Classificação por dia.** `folha/fora_da_folha.py::_porta` lê `porta_da_tarefa(carga.tarefa(colab, dia))`. O juiz registrado é `tarefa_do_dia` (C19). `_portas_da_tarefa` publica `acao='validar'` quando a validação é a ação alcançável escolhida e `acao='decidir'` quando esse é o verbo residual que dá o dia ao admin. `fora_da_folha` leva a publicação por data para `montar_linhas`, que grava `tarefas_retencao`. `dono_da_linha` apresenta o balde da **pessoa**, a partir do fio agregado. `app/core/juizes.py:311`, `app/chamados/services/tarefa_do_dia.py:818–873`, `app/folha/fora_da_folha.py:70–91`, `app/folha/fora_da_folha.py:231–262`, `app/folha/retrato_folha.py:506–534`, `app/folha/retrato_folha.py:1286–1315`.
- **Gaveta.** O nome na lista abre `painel_colaborador` com `mes` e `ano`. A view localiza a linha gravada, chama `o_que_fazer` para o texto e `portas_da_linha` para os botões. O painel inclui `_retrato_o_que_fazer.html`, que desenha as datas e percorre `retrato_portas`. `app/templates/folha/_retrato_lista.html:60–62`, `app/colaboradores/views.py:1013–1037`, `app/templates/colaboradores/partials/painel_colaborador.html:26`, `app/templates/folha/_retrato_o_que_fazer.html:46`, `app/templates/folha/_retrato_o_que_fazer.html:66–81`.
- **Onde nasce o `href`.** `_destinos_publicados` chama `_link_da_retencao` para destinos causais e `_link_da_tarefa` para os demais. Nos dois verbos deste aval, `_link_da_tarefa` faz `reverse('chamados:modal_fio', args=[colab_id])`. A data chega ao rótulo **depois** da montagem do URL. Na linha 72, o JavaScript recebe esse `p.href` pronto. `app/folha/portas_retencao.py:145–181`, `app/folha/portas_retencao.py:184–214`, `app/folha/retrato_folha.py:1021–1050`, `app/templates/folha/_retrato_o_que_fazer.html:70–80`.

## 2. Juiz da porta do dia

| Classe | O que já existe |
|---|---|
| **Decidir residual** | **Há porta do dia identificável.** O C19 publica `rota`, os PKs da `fila` do dono e seus `verbos`. LU-01 preserva chamado e rota. A Central já focaliza `#fio-ticket-<pk>` quando recebe o PK do chamado. A Folha grava `fila`, mas o ramo comum troca o alvo por `colab.pk` ao montar o botão. `app/docs/CORTES.md:542`, `app/chamados/services/tarefa_do_dia.py:829–873`, `app/templates/chamados/painel_gestao.html:498–549`, `app/folha/portas_retencao.py:125–135`. |
| **Validar** | **Há porta de ação, com lacuna de alvo publicado.** Com âncora na fila, o juiz tem o PK. Fora da fila, uma âncora existente e não terminal ainda pode tornar a pergunta validável. Nesse ramo, a publicação pode sair `porta_acao`, `acao='validar'`, `fila=()`, sem o PK da pergunta ou o da âncora. O teste existente da col265 explicita esse contrato. `app/chamados/services/tarefa_do_dia.py:154–177`, `app/chamados/services/tarefa_do_dia.py:818–823`, `app/chamados/services/tarefa_do_dia.py:845–890`, `app/chamados/tests/test_raiz_disputa_col265.py:142–154`. |

**PAREI 1.** Uma das duas classes tem um caminho comprovado em código no qual a ação é publicada sem a identidade do alvo. `porta_da_tarefa` projeta a resposta do C19 e não publica um `href` para nenhuma das duas classes. A ocorrência nominal e o total de dias afetados estão [nao verificado]. `app/chamados/services/tarefa_do_dia.py:859–891`, `app/chamados/tests/test_raiz_disputa_col265.py:149`.

A Central lê `particionar_verbos` para classificar **chamados**. O C19 lê essa mesma fonte por `alimentar_fila` e publica a resposta para **colaborador + dia do turno**. A âncora de uma pergunta já tem autoridade própria, `chamado_que_lista`, usada também no POST de validação. `chamados:detalhe_local` é uma rota por PK para chamado sem GLPI. `chamados:painel_chamado_turno` é o painel de conferência, com mensagens e resposta rápida. `validar_inline` exige POST. `app/chamados/services/painel.py:227–231`, `app/chamados/juizes.py:1719–1749`, `app/chamados/services/tarefa_do_dia.py:731–741`, `app/chamados/services/fio.py:97–117`, `app/chamados/views.py:341–357`, `app/chamados/views.py:479–499`, `app/templates/chamados/partials/painel_chamado_turno.html:64–87`, `app/chamados/views_cobrar.py:145–155`.

## 3. Censo de escritores, leitores e derivações paralelas

- **Publicação e gravação.** `_portas_da_tarefa` e `CargaDaTarefa.tarefa` produzem a porta em memória. `publicacao_da_retencao` prepara o registro da Folha. `publicacao_do_bloqueio` atende os bloqueios agregados e os turnos de férias com batida. `montar_linhas` reúne as duas vias. O escritor de `RetratoFolha.linhas` é `lavrar_retrato_folha --apply`. `app/chamados/services/tarefa_do_dia.py:776–786`, `app/chamados/services/tarefa_do_dia.py:859–891`, `app/chamados/services/tarefa_do_dia.py:902–925`, `app/folha/portas_retencao.py:94–135`, `app/folha/retrato_folha.py:1286–1315`, `app/folha/models.py:284–296`, `app/folha/management/commands/lavrar_retrato_folha.py:72–79`.
- **Leitores.** A gaveta e o texto “O que destrava” passam por `portas_da_linha`. `o_que_segura` lê os mesmos destinos em uma consulta viva. Pauta dos discordantes, vigia do fio, furo sem canal e Cadastro × Realidade leem a porta ou o fio do C19. O C17 aparece como lado histórico do DIFF. `app/folha/retrato_folha.py:1067–1090`, `app/folha/retrato_folha.py:1158–1165`, `app/folha/fora_da_folha.py:298–306`, `app/ponto/services/pautas_dos_discordantes.py:70–87`, `app/chamados/services/vigia_fio.py:391`, `app/chamados/services/vigia_fio.py:636`, `app/chamados/services/furo_sem_canal.py:98`, `app/escala/services/cadastro_realidade.py:557`, `app/chamados/management/commands/diff_e3_sombra.py:144–145`.
- **Escolhas de destino na Folha.** `PORTAS_POR_MOTIVO` prioriza a porta causal. Em `espelho_cobranca_indevida`, usa `fila ∩ chamados_acusadores` e suprime a saída genérica mesmo se a interseção estiver vazia. No ramo comum, `PORTA_DA_ACAO` aponta os dois verbos para o modal da pessoa. No legado, o leitor remonta portas a partir de `destinos_retencao`, `sem_destino_retencao`, `acoes` e `PORTA_DO_FIO`, com deduplicação por `href`. `PORTA_DO_TIPO` pode acrescentar um botão sem data. `app/folha/portas_retencao.py:41–68`, `app/folha/portas_retencao.py:109–135`, `app/folha/portas_retencao.py:219–246`, `app/folha/retrato_folha.py:999–1025`, `app/folha/retrato_folha.py:1053–1130`.
- **Template, prefixos e volta.** No arquivo atual, a linha 71 escolhe entre `p.href` e `#`. A linha 72 decide página versus `abrirDrawer` por `p.abrir`, com tratamento específico do editor de agenda. Ali não há teste de prefixo do `href`. A montagem literal de `/chamados/modal/` está no JavaScript da Central. `next_para` encadeia o envelope de origem, e `destino_volta` resolve o retorno. Nenhum desses dois publica o alvo de Validar ou Decidir para a data. `app/templates/folha/_retrato_o_que_fazer.html:70–80`, `app/templates/chamados/painel_gestao.html:531–545`, `app/core/templatetags/nav_extras.py:52–70`, `app/core/respostas.py:76–106`.

## 4. Casos RED

A tabela descreve o ramo comum da lavra com `tarefas_retencao`, quando o motivo não ganha uma porta causal própria. A lavra nominal, o HTML atual e os PKs dos chamados dos quatro casos estão [nao verificado]. Se houver motivo causal ou lavra legada, o comportamento de hoje pode ser outro. `app/folha/portas_retencao.py:109–135`, `app/folha/retrato_folha.py:1081–1130`.

| Caso do aval | Hoje, nesse ramo | Asserção RED |
|---|---|---|
| J.A 995, 03/11, **Validar** | Data no rótulo “Validar no fio”, clique em `/chamados/modal/995/`. `app/folha/retrato_folha.py:1022`, `app/chamados/urls.py:42`, `app/templates/folha/_retrato_o_que_fazer.html:80`. | O botão de 03/11 abre o cartão da pergunta validável daquele dia pelo alvo publicado pelo C19. Se for `porta_acao` com `fila=()`, expõe a lacuna da pergunta 1. `app/chamados/services/tarefa_do_dia.py:818–823`, `app/chamados/services/tarefa_do_dia.py:876–891`. |
| J.A 941, 10/11, **Validar** | Data no rótulo “Validar no fio”, clique em `/chamados/modal/941/`. `app/folha/retrato_folha.py:1022`, `app/chamados/urls.py:42`, `app/templates/folha/_retrato_o_que_fazer.html:80`. | O botão de 10/11 abre o cartão da pergunta de 10/11. Uma pergunta validável de outra data da mesma pessoa deve fazer a asserção falhar se o clique parar nela. `app/chamados/services/tarefa_do_dia.py:278–281`, `app/chamados/services/fio.py:97–117`. |
| J.A 1039, 19/11, **Validar** | Data no rótulo “Validar no fio”, clique em `/chamados/modal/1039/`. `app/folha/retrato_folha.py:1022`, `app/chamados/urls.py:42`, `app/templates/folha/_retrato_o_que_fazer.html:80`. | O botão de 19/11 abre o cartão que lista a pergunta de 19/11. Se a âncora e o chamado da disputa forem distintos, a asserção confere o alvo que `chamado_que_lista` devolveu. `app/chamados/services/fio.py:97–117`, `app/chamados/views.py:479–499`. |
| SP 876, 31/10, **Decidir** | Data no rótulo “Decidir no fio”, clique em `/chamados/modal/876/`. `app/folha/retrato_folha.py:1023`, `app/chamados/urls.py:42`, `app/templates/folha/_retrato_o_que_fazer.html:80`. | O botão de 31/10 abre o chamado de decisão publicado para aquele turno. A asserção compara o chamado focalizado com o PK que o C19 publicou para a ação. `app/chamados/services/tarefa_do_dia.py:829–873`, `app/templates/chamados/painel_gestao.html:531–545`. |

## 5. Sonda de leitura proposta

1. Na sombra, com conexão de leitura, fixar um `agora` e rodar `montar_linhas` em memória para **todas** as pessoas das três empresas do aval, IDs 2, 3 e 4. Usar `empresas_visiveis()` e declarar a competência no relatório da sonda. Para reproduzir a rodada automática, usar `competencias_do_retrato(hoje, empresa)`. Para a matriz nominal, declarar comp. 11/2026 e conferir as datas pela `janela_fechamento` de cada empresa. `app/docs/PROMPTS.md:3483`, `app/colaboradores/queries.py:78–87`, `app/folha/management/commands/lavrar_retrato_folha.py:48–68`, `app/folha/retrato_folha.py:1443–1458`, `app/ponto/janelas.py:54–57`.
2. **Denominador:** chaves distintas `(empresa, competência, colaborador, data)` em que o registro diário da função real traz `acao.acao` igual a `validar` ou `decidir`. O laço parte de `tarefas_retencao` da montagem real, que já chama `porta_da_tarefa` no lote, e inclui dias com ação mesmo quando `fila` ou `destinos` vêm vazios. `app/folha/fora_da_folha.py:216–245`, `app/folha/retrato_folha.py:1270–1275`, `app/folha/retrato_folha.py:1302–1315`, `app/docs/LEIS-UI.md:12–15`.
3. **Numerador:** uma ocorrência por chave classificada sem alvo inequívoco na publicação do juiz, ou cujo botão retornado por `portas_da_linha` não chega ao alvo publicado para aquela data. Emitir os dois motivos separadamente e contar a união. Conferir rota e identidade do cartão. Data apenas no rótulo, modal por `colab_id` e botão complementar por tipo deixam a ocorrência aberta. A saída proposta é `N sem destino / N classificados`, por empresa, competência e verbo, mais a lista de chaves e o motivo. Esperado após a cura: **0**. Contagem atual [nao verificado]. `app/chamados/services/tarefa_do_dia.py:876–891`, `app/folha/retrato_folha.py:1029–1090`, `app/templates/folha/_retrato_o_que_fazer.html:70–80`, `CLAUDE.md:29–32`.

## 6. Leis herdadas e arquivos em comum

- **Origem e navegação.** LEI-AKITA 2 / L-002, UI L2 e TRES-0312-2255 fixam o mesmo juiz para ação e botão, sem flag. UI L4 exige botão que permita agir. TELA-JUIZ-DESTINO-0312-2200 fixa `destino_volta` para o retorno e para a ponte WebView. O padrão aplicável é **Single Source of Truth**. Uma cura candidata publica o alvo na autoridade existente e faz a Folha consumir a publicação. `CLAUDE.md:14–16`, `app/docs/LEIS.md:60`, `app/docs/LEIS-UI.md:23–25`, `app/docs/LEIS-UI.md:39–49`, `app/docs/PROMPTS.md:3452`, `app/docs/CORTES.md:663`, `app/docs/GLOSSARIO.md:11`.
- **Construção futura, mão única.** Pontos candidatos: `app/chamados/services/tarefa_do_dia.py:791`, `app/folha/portas_retencao.py:94`, `app/folha/retrato_folha.py:1067` e seus REDs. A gaveta já consome `p.href`, `p.data` e `p.abrir`, de modo que a mudança de origem pode caber no produtor e no leitor Python. O template é arquivo em comum **se** a construção precisar alterar a navegação. `CLAUDE.md:155–164`, `app/templates/folha/_retrato_o_que_fazer.html:70–80`.
- **TELA-LINK-CALENDARIO.** O cruzamento está documentado na linha 72, ligada ao envelope de origem e a `destino_volta`. A última entrada local que conferi registra o recorte c4 verde e a inteira lançada. A reprovação posterior em desenho, informada no pedido, está [nao verificado] nesta cópia. Se a OS6 tocar o template, vale a regra de um construtor por arquivo. A obra-mãe da OS6 consta como pousada. `app/docs/RELATO.md:18930`, `app/docs/RELATO.md:18989`, `app/docs/PROMPTS.md:2863`, `app/docs/RELATO.md:19500`.

## 7. Perguntas de lei

**0 — Abre** quando a pergunta 1 estiver resolvida. Para Decidir residual, **decidido pela LU-01 e L-002**: consumir o chamado e a rota que o C19 já publicou. `app/docs/CORTES.md:542`, `app/docs/LEIS.md:60`, `app/chamados/services/tarefa_do_dia.py:836–873`.

**1 — Validar fora da fila.** Quando o C19 publica Validar com `porta_acao` e `fila=()`, o contrato deve expor, na própria publicação, a pergunta e a âncora que já sustentaram a ação para abrir o cartão existente? Se houver mais de uma pergunta validável na data, o botão deve abrir o cartão da ação que o C19 já escolhe ou mostrar os alvos publicados para a data? O caso estrutural está registrado. Quantos dos quatro nominais passam por ele está [nao verificado]. `app/chamados/services/tarefa_do_dia.py:818–823`, `app/chamados/services/tarefa_do_dia.py:859–891`, `app/chamados/tests/test_raiz_disputa_col265.py:142–154`.

- **LEI-AKITA 2 / L-002, UI L2 e TRES-0312-2255** não respondem porque fixam a autoridade, mas não especificam qual identidade o envelope deve transportar nesse ramo. `CLAUDE.md:14–16`, `app/docs/LEIS.md:60`, `app/docs/LEIS-UI.md:23–25`, `app/docs/PROMPTS.md:3452`.
- **LU-01, LU-03, LU-07 e UI L4** não respondem porque preservam a porta residual, reconhecem a ação direta e exigem que o botão permita agir, mas não especificam o alvo de Validar quando a fila vem vazia. `app/docs/CORTES.md:542–548`, `app/docs/LEIS-UI.md:39–49`.
- **L-129 e L-130** não respondem porque julgam de quem é o dia e quando a pergunta está respondida. A regra de `chamado_que_lista` identifica o cartão de uma pergunta dada, mas não define quais identidades a publicação diária deve expor. `app/docs/LEIS.md:149–151`, `app/chamados/services/fio.py:97–117`.
- **TELA-JUIZ-DESTINO-0312-2200, L-004 e L-011** não respondem porque governam, respectivamente, a volta, o limite do aval e o nascimento de juiz. O alvo de ida precisa sair do C19 existente. `app/docs/CORTES.md:663`, `app/docs/LEIS.md:62`, `app/docs/LEIS.md:69`, `app/core/juizes.py:311`.

A entrega ficou em leitura de fonte, com zero alterações de arquivos, zero `try/except` novos e nenhuma execução da sonda ou dos REDs. Os resultados em sombra e em produção estão [nao verificado].

## 04/12 14:01 · sessao 23536815aa66 · E4C-F8-FILA-POS-POUSO · verificador · origem=Code

RESUMO: bloqueia 3 | proximo: curar a seleção do passivo na origem, fechar a corrida e repetir o RED pela rota real | onde: app/chamados/management/commands/backfill_fio_morto_e4b.py:322
leis lidas: QUATRO-0412-1310 item (2) (`app/docs/PROMPTS.md:3494`), L-113 e DINHEIRO 2 (`app/docs/LEIS.md:155–156`), FOLGA-ALCANCA-O-DIA-0312-0950 (`app/docs/CORTES.md:660`), ESPELHO-VERDADE (`app/docs/CORTES.md:662`), LEI-AKITA (`CLAUDE.md:8–65`).

### 1. A seleção real ainda barra a 11 exportada sem guarda

O veto direto de `bang:exportada` saiu do plano do apply. A entrada consulta `empresas_com_competencia_guardada`, que exige linha no cadastro e exportação vigente na empresa. A 09 exportada na empresa do ensaio foi recusada antes do censo, da reversão e do executor. (`app/chamados/management/commands/backfill_fio_morto_e4b.py:302–317`, `:335–350`, `app/ponto/services/fechamento.py:37–51`, `:1688–1700`, `app/chamados/tests/test_e4_backfill_guarda_competencia.py:164–170`)

**Bloqueio 1.** Rodei o comando com o censo, a janela, o complemento e a avaliação do credor da cópia, simulando os dados em memória. Em 04/12, com corte 21, a 11 exportada sem guarda ficou fora do censo, que consultou só a 12. A pergunta respondida de passivo também ficou fora do complemento, que descarta a resposta composta. Resultado `plano=0`, executor 0, `rc=0`. Com uma pergunta viva sem resposta, o complemento trouxe a linha, mas o K6 da carga do credor produziu `bang:credor_toca_exportada` no plano. Resultado `plano=1 bang=1`, executor 0, `rc=0`. São dois caminhos em que janela e K6 ainda decidem quem chega ao ato. (`app/ponto/services/he_pendente_lavrado.py:328–344`, `app/chamados/services/vigia_fio.py:569–587`, `app/chamados/services/disputa_emissao.py:1943–1977`, `app/chamados/management/commands/backfill_fio_morto_e4b.py:175–202`, `:335–350`, `:516–518`)

### 2. RED-CERTO e os sete arquivos de teste [nao verificado]

**Bloqueio 2.** Os cinco testes com dia passaram na cópia, e a bateria de memória rodou **96 testes, todos verdes**. O teste de novembro injeta a linha no censo, substitui `ato_do_dia` e chama `perguntar`. A rota do F8 identifica `passivo_sem_linha` e despacha `registrar_decisao`. O verde confirma a troca do veto direto, enquanto a rota real continua com o bloqueio acima. (`app/chamados/tests/test_e4_backfill_guarda_competencia.py:89–177`, `app/chamados/tests/test_e4b_classe_e_memoria.py:734–764`, `app/chamados/tests/test_e4b_c4v7_memoria.py:287–320`, `app/chamados/tests/test_e4b_foto_memoria.py:17–46`, `app/chamados/tests/test_e4b_c4_orm_protocolo.py:179–188`, `app/chamados/management/commands/backfill_fio_morto_e4b.py:101–109`, `:161–166`)

- **Base do anexo.** Reverti em memória os dois arquivos produtivos e obtive os blobs antigos `46e19c0a6` e `6fb6b94d6`. Quatro testes falharam, todos por asserção. A 11 caiu pelo `bang:exportada` no plano, pelo mesmo veto após a reversão e pelo `BANG-LINHA` na cerca. A 09 que passou a estar protegida após a foto falhou por aceitar a tentativa antiga. A recusa inicial da 09 já era verde na base e morreu quando retirei a guarda da entrada. A vinculação dos blobs ao commit `d98e352b8` fica **[nao verificado]**. (`app/chamados/tests/test_e4_backfill_guarda_competencia.py:143–177`, `app/chamados/management/commands/backfill_fio_morto_e4b.py:311–317`)
- **Mutantes reproduzidos em memória.** `janela-com-dia`, recolocada no laço do plano, sobreviveu aos três testes de censo vazio e morreu em quatro dos cinco testes com dia. O executor ou a reversão esperada ficou com zero chamadas. `bang:exportada`, restaurado no plano, morreu em um teste, que encontrou o BANG indevido na 11. Restaurar K6 só no ato matou dois testes e só na cerca matou quatro. A implementação literal dos mutantes do ver_c1 fica **[nao verificado]**. (`app/chamados/management/commands/backfill_fio_morto_e4b.py:335–350`, `:392–397`, `:420–432`, `app/chamados/tests/test_e4_backfill_guarda_competencia.py:63–80`, `:143–177`)

Revisei as remoções dos sete arquivos. As asserções existentes foram preservadas, com a expectativa de competência ajustada de 11 para 09 no ensaio de corrida. (`app/chamados/tests/test_e4b_c4v7_memoria.py:300–320`)

| Arquivo e linha | O que substituiu as linhas removidas |
|---|---|
| `app/chamados/tests/e4b_c4_verificar.py:33–37` | O mutante passou a desligar a releitura da guarda no apply. |
| `app/chamados/tests/test_e4_backfill_guarda_competencia.py:23–43` | A extração AST do cadastro foi movida para um helper compartilhado. |
| `app/chamados/tests/test_e4b_c4_orm.py:310–328` | O mutante da foto passou a casar com `adquirido` e move a foto para antes de trava e refresh. |
| `app/chamados/tests/test_e4b_c4_orm_protocolo.py:130–173` | O wrapper encaminha `guardada=` e usa 09. A prova de rollback e a asserção sobre o executor foram preservadas. |
| `app/chamados/tests/test_e4b_c4v7_memoria.py:287–320` | O double trocou entrega por guarda. Ordem, ausência de ato e rollback continuam cobrados. |
| `app/chamados/tests/test_e4b_classe_e_memoria.py:634–640`, `:676–684`, `:760–764` | O double muda a guarda no atomic, a foto usa a competência solicitada e a corrida usa 09. |
| `app/chamados/tests/test_e4b_foto_memoria.py:73–102` | Os dois mutantes da cerca miram `bloqueio` e mantêm as asserções de exportada e indeterminada. |

O preflight ORM dos enxertos passou. Execução ORM **[nao verificado]**. (`app/chamados/tests/e4b_c4_verificar.py:82–113`)

### 3. Corrida fora do golden, com 10/2026

Usei uma linha com dia e o juiz real com cadastro e K6 em memória. Com K6 verdadeiro, cadastrar a 10 após o plano e antes do ato produziu BANG, executor 0 e rollback. Cadastrar após a foto produziu BANG na cerca, executor 1 e rollback do savepoint. Os dois casos terminaram com `rc=0`. Com K6 falso, a linha no cadastro sozinha deixou o ato passar, conforme o juiz. A cerca também preserva a recusa de alcance indeterminado ou fora da competência-alvo. (`app/ponto/services/fechamento.py:1688–1700`, `app/chamados/management/commands/backfill_fio_morto_e4b.py:374–397`, `:415–432`, `:451–459`, `:516–518`, `app/chamados/services/foto_e4b.py:145–164`)

**Bloqueio 3.** Cadastrei a 10 logo depois da última resposta da guarda. O savepoint confirmou a tentativa e a consulta seguinte já retornava proteção para a empresa. A trava do comando cobre colaborador, disputas e chamados. A entrega do TXT usa a trava de Empresa, que o fechamento também usa para serializar sua conferência. As releituras cobrem mudanças visíveis até a cerca, com uma brecha entre essa leitura e o commit. O cadastro real é um dicionário no código. Mudança entre processos e corrida em banco **[nao verificado]**. (`app/chamados/management/commands/backfill_fio_morto_e4b.py:239–257`, `:368–373`, `:420–432`, `app/ponto/services/fechamento.py:37–51`, `:985–997`, `app/folha/views.py:133–136`, `app/folha/export.py:599–611`)

### 4. Commit e padrão [nao verificado]

`OBRA:`, `LEI-AKITA:` e o valor literal de `padrao=` no corpo de `8984630ee` **[nao verificado]**. A cópia veio sem metadados Git, e o anexo traz o delta de arquivos. O padrão que o delta realiza nas três bordas alteradas é **juiz único**, nomeado no glossário como *Single Writer Principle*. Entrada, ato e cerca consultam a mesma autoridade. A seleção de candidatos e o veto do credor ainda conservam as decisões paralelas descritas no item 1. (`CLAUDE.md:57–65`, `app/docs/GLOSSARIO.md:12`, `app/chamados/management/commands/backfill_fio_morto_e4b.py:303–317`, `:392–397`, `:420–421`, `:322–350`)

### 5. Proibições e dado de produção

O delta contém **zero `try`/`except` novos**, zero alteração em `ponto/janelas.py` e zero porta nova. A 09 exportada foi barrada no ensaio antes de qualquer ato. O aval registra o alvo de 42 passivos, incluindo col407/pergunta 51727. Apply desses 42, reversão em produção, DIFF entregue à Pauta DP e integridade da 09 em produção **[nao verificado]**. (`app/chamados/management/commands/backfill_fio_morto_e4b.py:124–126`, `:302–317`, `:366–457`, `app/chamados/tests/test_e4_backfill_guarda_competencia.py:164–170`, `app/docs/PROMPTS.md:3494`)

## 04/12 13:59 · sessao af035cc0a2d3 · DIA-DA-BATIDA-JUIZ-UNICO · construtor · origem=Code

A pré-marcação sem marcos usa a entrada efetiva que o pareador mantém aberta para calcular o prazo de 26 h. Nos casos com eco de flush e com entrada gravada como intervalo, a volta a 26h01 ficou em 25/10, sem carimbo de pausa. [app/ponto/turnos.py:1308](/home/ronald/wt-codex-dia-da-batida-juiz-unico-035615/app/ponto/turnos.py:1308) · [app/ponto/tests/test_premarcacao_sem_marcos.py:72](/home/ronald/wt-codex-dia-da-batida-juiz-unico-035615/app/ponto/tests/test_premarcacao_sem_marcos.py:72)

- **RED e mutante.** Na base `a217a4fe5`, os dois casos falharam porque a volta caiu em 24/10. O mutante que troca a entrada efetiva pela última E apurável reproduziu as duas falhas. Os controles de 26h00, 26h01 e eco retratado passaram na base e na cura. [app/r.md:4](/home/ronald/wt-codex-dia-da-batida-juiz-unico-035615/app/r.md:4)
- **Verificação em memória.** 66/66 testes passaram, incluindo a catraca 35/35 com 9 pareadores e 77 derivações. Só três endereços mudaram na catraca. Os hashes de `app/escala/` e `app/ponto/motor_calculo_v2.py` conferem com a base. [app/r.md:8](/home/ronald/wt-codex-dia-da-batida-juiz-unico-035615/app/r.md:8)

O commit ficou pendente porque os metadados Git da worktree estão fora das raízes graváveis. A mensagem com o rodapé `LEI-AKITA` está em [app/msg_f14.txt:12](/home/ronald/wt-codex-dia-da-batida-juiz-unico-035615/app/msg_f14.txt:12). Suite inteira com Django e banco, produção e certificação independente [nao verificado]. [nao verificado]

## 04/12 13:57 · sessao c24b438ecc8e · SMOKE-CHROMIUM-ENCERRA-0 · construtor · origem=Code

Corrigi o selo para ler `executable` posicional e nomeado nas cinco APIs de `subprocess`, acusar argumentos posicionais cuja posição não pode ser determinada e exigir que o alarme permaneça ativo até o fim da espera. **Os 29 testes do selo passaram. O censo leu 3.683 fontes e registrou zero acusações.** [Selo](/home/ronald/wt-codex-smoke-chromium-encerra-0-224732/app/core/tests/test_selo_smoke_processo.py:417) · [Espera](/home/ronald/wt-codex-smoke-chromium-encerra-0-224732/app/core/tests/test_selo_smoke_processo.py:534) · [Censo](/home/ronald/wt-codex-smoke-chromium-encerra-0-224732/app/core/tests/test_selo_smoke_processo.py:1125) [nao verificado]

As duas regressões falharam na base. Os cinco testes das guardas que já existiam passaram na base intacta e falharam quando retirei cada guarda isoladamente. Os sete mutantes novos retornaram `rc=1` por assert. [RED antes e depois](/home/ronald/wt-codex-smoke-chromium-encerra-0-224732/app/r.md:4) [nao verificado]

| Mutante | Regra retirada |
|---|---|
| `MUT_SELO_SEM_ORIGEM_POPEN` | Exigir que o lançador venha de `subprocess.Popen`. |
| `MUT_SELO_SEM_VINCULO_PROCESSO` | Exigir vínculo único da variável do processo. |
| `MUT_SELO_SEM_ORIGEM_KILLPG` | Exigir que a chamada venha de `os.killpg`. |
| `MUT_SELO_SEM_PID_DO_LANCADO` | Exigir o PID do processo lançado. |
| `MUT_SELO_START_DE_OUTRO` | Exigir a partida do alarme vinculado ao callback. |
| `MUT_SELO_EXECUTABLE_POSICIONAL` | Ler `executable` quando passado por posição. |
| `MUT_SELO_CANCEL_ANTES_DA_ESPERA` | Verificar a espera depois da partida do alarme. |

[Definições dos sete mutantes](/home/ronald/wt-codex-smoke-chromium-encerra-0-224732/app/core/tests/smoke_feriado_chromium_mutantes.py:135)

Rodei o catálogo inteiro. **26 mutantes deram `rc=1`**. O controle intacto, `MUT_SEM_ERRORTEXT` e `MUT_LE_FETCH_APOS_FIM` deram `rc=2` por ausência de `node`. O RED local dos dois mutantes JS, a suíte inteira e o opus final ficam [nao verificado]. [RC por mutante](/home/ronald/wt-codex-smoke-chromium-encerra-0-224732/app/r.md:60) [nao verificado]

O diretório Git fica fora das raízes graváveis. A mensagem do commit novo, com a linha `LEI-AKITA`, está em [msg_c16.txt](/home/ronald/wt-codex-smoke-chromium-encerra-0-224732/app/msg_c16.txt:1). [nao verificado]

## 04/12 13:53 · sessao a7a472052e9d · GRADE-FONTE-EM-DADOS · construtor · origem=Code

**GRADE-FONTE-EM-DADOS c1 entregue na cópia.** O JSON é a fonte do placar e do inventário. `--cabecalho` reconstrói o Markdown inteiro, e `--conferir` compara a projeção byte a byte. [GRADE-MESTRA.json](/home/ronald/wt-codex-grade-fonte-em-dados-133346/app/docs/GRADE-MESTRA.json:2) · [placar_grade.py](/home/ronald/wt-codex-grade-fonte-em-dados-133346/bin/placar_grade.py:356) · [gerar_inventario.py](/home/ronald/wt-codex-grade-fonte-em-dados-133346/bin/gerar_inventario.py:405)

A comparação com uma leitura da base confirmou **469 obras, 0 recusas, mesmos IDs, campos e ordem**, 487 complementos sem BO, 67 com BO e 141 obsoletas. Os totais e o ranking de BO coincidiram, e `resolve` ficou em **14/469**. [r.md](/home/ronald/wt-codex-grade-fonte-em-dados-133346/app/r.md:8) · [RELATO.md](/home/ronald/wt-codex-grade-fonte-em-dados-133346/app/docs/RELATO.md:19613)

Os quatro casos falharam pelas asserções esperadas na base, e os dois selos passaram na cópia. O inventário regenerou com histórico sintético e reteve a saída com fonte inválida. Para rodá-lo sobre a bateria da cópia, acrescentei a etiqueta CMP-16 a um teste existente da OS6. [REDs](/home/ronald/wt-codex-grade-fonte-em-dados-133346/app/r.md:25) · [Selo do inventário](/home/ronald/wt-codex-grade-fonte-em-dados-133346/bin/tests/test_inventario_gerador.sh:201) · [Etiqueta CMP-16](/home/ronald/wt-codex-grade-fonte-em-dados-133346/app/folha/tests/test_inventario_competencia.py:460) [nao verificado]

- **Mutante A** fez `ler()` voltar ao Markdown. Ao apagar a segunda obra só no JSON, a asserção que exige `obras lidas: 1` encontrou 2. [test_placar_grade.sh](/home/ronald/wt-codex-grade-fonte-em-dados-133346/bin/tests/test_placar_grade.sh:82)
- **Mutante B** retirou a segunda obra da geração do Markdown. A asserção falhou com `o gerador perdeu OB-DOIS da fonte`. [test_placar_grade.sh](/home/ronald/wt-codex-grade-fonte-em-dados-133346/bin/tests/test_placar_grade.sh:96)

A mensagem de commit e o relatório estão na cópia. Suíte inteira, certificação RED-CERTO pelo Code, laudo do opus e regeneração após pouso real **[nao verificado]**. [msg_commit.c1](/home/ronald/wt-codex-grade-fonte-em-dados-133346/app/msg_commit.c1:1) · [r.md](/home/ronald/wt-codex-grade-fonte-em-dados-133346/app/r.md:40) [nao verificado]

## 04/12 13:53 · sessao a6224295ea3e · E4C-F8-FILA-POS-POUSO · construtor · origem=Code

A porta c2 usa a decisão da `GUARDA_COMPETENCIA` no plano e relê a mesma guarda sob trava e na cerca de efeitos. Em memória, o dia de 11/2026 exportada sem guarda chegou ao executor. A 09/2026 guardada foi recusada antes do censo, com um dia disponível no lote. [Censo das decisões](/home/ronald/wt-codex-e4c-f8-fila-pos-pouso-131838/app/r.md:4) · [Testes com dia](/home/ronald/wt-codex-e4c-f8-fila-pos-pouso-131838/app/chamados/tests/test_e4_backfill_guarda_competencia.py:143) [nao verificado]

No HEAD, quatro casos falharam pelas asserções esperadas, e a recusa de setembro na entrada já passou. Após a cura, a bateria selecionada passou **104/104**. Os testes derrubaram os mutantes que reinstalam a recusa por janela só quando há dia no alvo, devolvem o veto de entrega ao plano ou à revalidação, usam a entrega fotografada na cerca ou pulam a guarda na entrada. [RED e mutantes](/home/ronald/wt-codex-e4c-f8-fila-pos-pouso-131838/app/r.md:15) [nao verificado]

O `plano=0` de 01/2027 e 10/2026 é o resultado esperado do recorte do vigia em 04/12 com corte 21, para o lote apresentado. [Recorte e lei](/home/ronald/wt-codex-e4c-f8-fila-pos-pouso-131838/app/r.md:33) [nao verificado]

A mensagem de commit está em [msg_porta_c2.txt](/home/ronald/wt-codex-e4c-f8-fila-pos-pouso-131838/app/msg_porta_c2.txt:1). A bateria ampliada teve cinco erros reproduzidos no HEAD. Suíte ORM, produção e certificação pelo Code e pelo opus [nao verificado]. [Limites da verificação](/home/ronald/wt-codex-e4c-f8-fila-pos-pouso-131838/app/r.md:29) [nao verificado]

## 04/12 13:49 · sessao 28a0497a9c23 · DIA-DA-BATIDA-JUIZ-UNICO · verificador · origem=Code

RESUMO: bloqueia 1 | proximo: ancorar o prazo na entrada efetiva e selar o caso do eco a 26h01 | onde: app/ponto/turnos.py:407
leis lidas: L-025 app/docs/LEIS.md:76, L-073 app/docs/LEIS.md:100, L-084 app/docs/LEIS.md:116, L-085 app/docs/LEIS.md:117

1. **Bloqueio — um eco apurável reinicia o prazo sem abrir turno.** Reproduzi em memória `E 24/10 06h`, `E 24/10 12h` marcada como eco de flush, `S 25/10 07h30`, `E 25/10 08h01`, `S 25/10 16h`. O pareador mantém a entrada das 06h, mas a pré-marcação conta a partir das 12h. A volta, a **26h01 da entrada efetiva**, é carimbada como pausa e cai em **24/10**. Reproduzi o mesmo desvio com a `E 12h` gravada como intervalo. `app/ponto/turnos.py:370` · `app/ponto/turnos.py:407` · `app/ponto/turnos.py:417` · `app/ponto/turnos.py:1331` · `app/ponto/turnos.py:1403`

   No caso simples, **26h00 carimba e 26h01 recusa**. A pré-marcação deu o mesmo resultado em UTC e em horário local ao atravessar a mudança de horário de verão. O par de 24h10 ficou no dia da entrada. Na carga em memória com dublê de consulta, retratar o eco o retirou do universo apurável e devolveu a volta das 08h01 a **25/10**. `app/ponto/turnos.py:407` · `app/ponto/turnos.py:417` · `app/ponto/tests/test_premarcacao_sem_marcos.py:37` · `app/ponto/turnos.py:2920` · `app/ponto/turnos.py:3006`

2. **Um dono para o envelope de fechamento do pareador.** `ENVELOPE_FECHO_SEGUNDOS` substitui o literal do pai. A pré-marcação, o fallback sem bordas, a devolução ao envelope pela L-084 e a guarda do carimbo C9 usam a mesma constante. A lista C9 lê o carimbo. Já existiam limites numéricos de 26 h em disputa, painel, alinhamento de escala e motor, inclusive `MAX_TURNO_MIN`, sem leitor encontrado na cópia. `f1af41984:app/ponto/turnos.py:1433` · `app/ponto/turnos.py:383` · `app/ponto/turnos.py:407` · `app/ponto/turnos.py:1438` · `app/ponto/turnos.py:1449` · `app/ponto/turnos.py:1455` · `app/ponto/services/teto_na_lista.py:68` · `app/chamados/services/disputa_emissao.py:727` · `app/ponto/views.py:388` · `app/escala/utils.py:493` · `app/ponto/motor_calculo_v2.py:94` · `app/ponto/motor_calculo_v2.py:204` · `app/ponto/motor_calculo_v2.py:3708`

3. **Catraca verde.** Passaram **35/35** testes em cada cópia pelo runner em memória. O censo confirmou as mesmas identidades e os mesmos totais, **9 pareadores e 77 derivações**. Só mudaram os endereços **812→817**, **2968→2972** e **3104→3108**, todos registrados no alvo. `app/core/tests/test_medida_turno_do_par.py:31` · `app/core/tests/test_medida_turno_do_par.py:262` · `app/core/tests/test_medida_turno_do_par.py:342` · `app/core/tests/test_medida_turno_do_par.py:343` · `app/core/tests/test_medida_turno_do_par.py:563` · `app/core/tests/test_medida_turno_do_par.py:570`

4. **RED confirmado.** Executei o teste do alvo com `turnos.py` do pai carregado em memória. `self.assertEqual(com_remota, sem_remota)` falhou nos dois subcasos. Com a remota, a `E 08h` foi atribuída a **25/09** e **24/10**, respectivamente. Sem a remota, ficou em **25/10** nos dois. O teste passou com o código do alvo. `app/ponto/tests/test_premarcacao_sem_marcos.py:25` · `app/ponto/tests/test_premarcacao_sem_marcos.py:35` · `f1af41984:app/ponto/turnos.py:415`

5. **Escopo conferido.** A comparação integral das duas cópias encontrou apenas `turnos.py` e os dois arquivos de teste no delta. `app/ponto/motor_calculo_v2.py` e `app/escala/` conferiram byte a byte. `app/ponto/turnos.py:383` · `app/ponto/tests/test_premarcacao_sem_marcos.py:21` · `app/core/tests/test_medida_turno_do_par.py:262`

Django com banco, produção e metadados dos commits [nao verificado]. [nao verificado]

## 04/12 13:47 · sessao 489603fa4ed4 · SMOKE-CHROMIUM-ENCERRA-0 · verificador · origem=Code

RESUMO: bloqueia 3 | proximo: fechar as brechas do selo, cobrir as regras sem mutante e conferir o diff e a mensagem antes da inteira e do opus final | onde: app/core/tests/test_selo_smoke_processo.py:410

leis lidas: LEI-AKITA 1, 5, 8, 9 e 10, PADRAO-NA-CURA (L-123), MÃO ÚNICA e SUITE-ANTES-DO-OPUS. `CLAUDE.md:11`, `CLAUDE.md:22`, `CLAUDE.md:29`, `CLAUDE.md:31`, `CLAUDE.md:33`, `CLAUDE.md:155`, `app/docs/LEIS.md:144`, `.claude/skills/cura-e-selos/SKILL.md:38`.

### 0–1. Bloqueios do c14 e contraprovas no c15

1. **Comando — os casos do c14 foram curados na origem, mas resta um falso negativo.** Rodei o selo em memória. Ele acusa parâmetro, ambiente, import sem origem e f-string dinâmica como `comando nao resolvido`. Também acusa os três exemplos do c14: `$CHROMIUM_BIN` em shell, `true && chromium --headless` e `executable` em `**kwargs` literal. Em contrapartida, `subprocess.Popen(['grep'], -1, '/usr/bin/chromium')` retorna `[]`. O selo lê `executable` nas opções nomeadas e classifica `['grep']`, ignorando o terceiro argumento posicional. `app/core/tests/test_selo_smoke_processo.py:148`, `app/core/tests/test_selo_smoke_processo.py:410`, `app/core/tests/test_selo_smoke_processo.py:728`, `app/core/tests/test_selo_smoke_processo.py:738`, `app/core/tests/test_selo_smoke_processo.py:754`, `app/core/tests/test_selo_smoke_processo.py:763`, `app/core/tests/test_selo_smoke_processo.py:779`, `app/core/tests/test_selo_smoke_processo.py:792`, `app/core/tests/test_selo_smoke_processo.py:811`.
2. **Porta — o `return` do c14 foi curado na origem, mas ainda dá para neutralizar o alarme.** Renomeei a função em memória e a isenção permaneceu. Removi a docstring e o selo acusou o `Popen`. Um `return` imediatamente antes de `killpg` também foi acusado. Já inserir `alarme.cancel()` imediatamente antes de `communicate()` passou calado. A verificação termina em `.start()`, embora o processo ainda possa ficar esperando com o alarme cancelado. `app/core/tests/smoke_processo.py:14`, `app/core/tests/smoke_processo.py:24`, `app/core/tests/smoke_processo.py:27`, `app/core/tests/test_selo_smoke_processo.py:452`, `app/core/tests/test_selo_smoke_processo.py:488`, `app/core/tests/test_selo_smoke_processo.py:502`.
3. **Mutantes — as lacunas nomeadas no c14 ganharam casos, mas ainda há regras estruturais sem mutante.** Sessão própria, `SIGKILL`, origem do `Timer`, vínculo do callback e `.start()` agora têm mutantes registrados. Removi separadamente quatro guardas em memória: origem de `Popen`, vínculo único da variável do processo, origem de `os.killpg` e PID do processo lançado. Em cada rodada, os 22 testes do selo ficaram verdes. Uma quinta remoção, a exigência de que `.start()` seja chamado no alarme vinculado, fez o teste `start_de_outro` falhar. Essa regra tem teste e segue sem mutante isolado no catálogo. `app/core/tests/test_selo_smoke_processo.py:425`, `app/core/tests/test_selo_smoke_processo.py:488`, `app/core/tests/test_selo_smoke_processo.py:511`, `app/core/tests/test_selo_smoke_processo.py:860`, `app/core/tests/smoke_feriado_chromium_mutantes.py:210`.

**Os dois mutantes Node estão no `mut_c15`.** A transcrição registra `MUT_SEM_ERRORTEXT=1` e `MUT_LE_FETCH_APOS_FIM=1`, com `INTACTO=0`. O catálogo liga os dois aos testes do driver com filho dublê. Reexecução local dos dois [nao verificado]. `logs/SMOKE-CHROMIUM-ENCERRA-0/mut_c15/r.rc:1` (transcrição), `app/core/tests/smoke_feriado_chromium_mutantes.py:236`, `app/core/tests/test_smoke_feriado_chromium_encerramento.py:182`.

### 2. Quem mais lança

O censo leu **3.683 fontes e acusou zero**. Os seis chamadores com executável explícito usam `[sys.executable, ...]`, que o selo classifica como Python. `app/core/tests/test_selo_smoke_processo.py:283`, `app/core/tests/test_selo_smoke_processo.py:966`.

| Chamador | Executa |
|---|---|
| `app/chamados/services/competencia_trancada.py:326` | `manage.py tenant_command encerrar_por_competencia_trancada` |
| `app/chamados/tests/e4b_c4_verificar.py:129` | `manage.py test` |
| `app/chamados/tests/e4b_c6_verificar.py:301` | `manage.py test` |
| `app/chamados/tests/e4b_c6_verificar.py:315` | O verificador via `python -m` |
| `app/core/integrador_lote.py:472` | `ticket_rows.py` |
| `app/core/tests/test_esteira_status_verdade.py:21` | A leitura da quarentena via `python -c` |

Na busca independente da cópia por Chromium, Pexpect, PTY e `child_process`, não encontrei outro chamador real de Chromium ou Pexpect sem caminho de encerramento. `abre()` delega ao helper. O driver JS fica fora do AST Python, chama `navegador.kill()` no evento `fim` e roda sob o prazo por grupo nos smokes de feriado e ausência e no teste com dublê. O censo automático cobre os `.py` elegíveis em `app/`. `app/core/tests/test_selo_smoke_processo.py:621`, `app/core/tests/test_selo_smoke_processo.py:909`, `app/core/tests/test_smoke_chromium.py:115`, `app/core/tests/smoke_feriado_chromium.js:18`, `app/core/tests/smoke_feriado_chromium.js:37`, `app/core/tests/smoke_processo.py:24`, `app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:571`, `app/core/tests/test_smoke_clique_ausencia_efeito.py:161`, `app/core/tests/test_smoke_feriado_chromium_encerramento.py:182`.

### 3. Correspondência dos 21 mutantes

Em memória, os 22 testes do selo passaram intactos e as 18 entradas ligadas ao selo falharam por assert, sem erro de execução. Também reproduzi o teste Python do neto: passou intacto e falhou com `MUT_SEM_KILLPG` porque o neto seguia vivo. A transcrição registra `rc=1` para os 21 mutantes. `app/core/tests/smoke_feriado_chromium_mutantes.py:183`, `app/core/tests/smoke_feriado_chromium_mutantes.py:251`, `app/core/tests/test_smoke_feriado_chromium_encerramento.py:40`, `logs/SMOKE-CHROMIUM-ENCERRA-0/mut_c15/r.rc:1` (transcrição).

| Mutante | Regra ou comportamento exercitado |
|---|---|
| `MUT_SELO_SEM_REFERENCIAS` | Reconhecimento de APIs lançadoras, aliases e `getattr` literal. `app/core/tests/smoke_feriado_chromium_mutantes.py:184` |
| `MUT_SELO_SEM_PEXPECT_PTY` | Inclusão de Pexpect e PTY. `app/core/tests/smoke_feriado_chromium_mutantes.py:189` |
| `MUT_SELO_SEM_GETATTR_DINAMICO` | Atributo dinâmico em módulo lançador. `app/core/tests/smoke_feriado_chromium_mutantes.py:190` |
| `MUT_SELO_SEM_REEXPORTACOES` | Resolução de lançador reexportado. `app/core/tests/smoke_feriado_chromium_mutantes.py:193` |
| `MUT_SELO_SEM_CENSO_AMPLO` | Inclusão de fontes sem `smoke` no caminho. `app/core/tests/smoke_feriado_chromium_mutantes.py:196` |
| `MUT_SELO_SEM_FILTRO_DE_COMANDO` | Distinção entre executáveis dentro e fora da classe. `app/core/tests/smoke_feriado_chromium_mutantes.py:197` |
| `MUT_SELO_SEM_VARIAVEL_NOMEADA` | Resolução de comando por variável. `app/core/tests/smoke_feriado_chromium_mutantes.py:201` |
| `MUT_SELO_SEM_COMANDO_NAO_RESOLVIDO` | Acusação quando o valor do comando é desconhecido. `app/core/tests/smoke_feriado_chromium_mutantes.py:204` |
| `MUT_SELO_PORTA_POR_NOME` | Identificação da porta pela docstring. `app/core/tests/smoke_feriado_chromium_mutantes.py:210` |
| `MUT_SELO_SEM_SIGKILL` | Exigência de `SIGKILL`. `app/core/tests/smoke_feriado_chromium_mutantes.py:211` |
| `MUT_SELO_SEM_ORIGEM_TIMER` | Origem em `threading.Timer`. `app/core/tests/smoke_feriado_chromium_mutantes.py:212` |
| `MUT_SELO_SEM_START` | Partida do alarme antes da espera. `app/core/tests/smoke_feriado_chromium_mutantes.py:216` |
| `MUT_SELO_SEM_SESSAO_PROPRIA` | Exigência de `start_new_session=True`. `app/core/tests/smoke_feriado_chromium_mutantes.py:220` |
| `MUT_SELO_KILL_INALCANCAVEL` | Rejeição de interrupção antes de `killpg`. `app/core/tests/smoke_feriado_chromium_mutantes.py:223` |
| `MUT_SELO_SEM_VINCULO_TIMER` | Vínculo do `Timer` com o callback de encerramento. `app/core/tests/smoke_feriado_chromium_mutantes.py:224` |
| `MUT_SELO_SHELL_SO_PRIMEIRA_PALAVRA` | Cadeias de comandos e sintaxe dinâmica de shell. `app/core/tests/smoke_feriado_chromium_mutantes.py:227` |
| `MUT_SELO_KWARGS_EXECUTABLE` | Leitura de `**kwargs` e acusação de mapas não resolvidos. `app/core/tests/smoke_feriado_chromium_mutantes.py:231` |
| `MUT_LANCAMENTO_FORA` | Controle do assert global com fonte injetada. Repete o caso de reconhecimento por `getattr` literal de `SEM_REFERENCIAS` e exercita o ponto de entrada do censo. `app/core/tests/smoke_feriado_chromium_mutantes.py:146`, `app/core/tests/smoke_feriado_chromium_mutantes.py:235`, `app/core/tests/test_selo_smoke_processo.py:683` |
| `MUT_SEM_ERRORTEXT` | Erro de navegação vira veredito e encerra o filho. `app/core/tests/smoke_feriado_chromium_mutantes.py:236`, `app/core/tests/test_smoke_feriado_chromium_encerramento.py:231` |
| `MUT_LE_FETCH_APOS_FIM` | O driver descarta Fetch entregue depois do fim. `app/core/tests/smoke_feriado_chromium_mutantes.py:237`, `app/core/tests/test_smoke_feriado_chromium_encerramento.py:243` |
| `MUT_SEM_KILLPG` | O prazo encerra também o neto que mantém o pipe aberto. `app/core/tests/smoke_feriado_chromium_mutantes.py:238`, `app/core/tests/test_smoke_feriado_chromium_encerramento.py:21` |

### 4–5. Produto, LEI-AKITA e rito

- **Produto.** O diff contra `995bbfbbe04af822494de34a9676bb626ddb1d2b`, a contagem de 45 arquivos e a ausência de mudança de comportamento fora de `tests/` ficam [nao verificado]. A cópia veio pelo mecanismo de `git archive`, sem histórico para a comparação. O leitor fora de `tests/` identificado no c14 continua relevante: `portas_do_codigo()` lê o texto dos smokes para calcular a flag `smoke`, que chega à listagem e ao contador de `censo_portas`. Mudança de valor dessa flag frente à base [nao verificado]. `bin/codex_pergunta.sh:775`, `app/core/portas_da_tela.py:74`, `app/core/portas_da_tela.py:124`, `app/core/portas_da_tela.py:171`, `app/core/management/commands/censo_portas.py:15`.
- **LEI-AKITA.** A linha do corpo de `7c69dfd11` e o valor literal de `padrao=` ficam [nao verificado]. O código da cópia realiza **Architecture Conformance Test**: o censo usa AST para exigir a porta de lançamento, e a porta aplica prazo ao grupo de processos. A correspondência entre o rótulo do commit e o diff segue [nao verificado]. `CLAUDE.md:57`, `app/docs/GLOSSARIO.md:15`, `app/core/tests/test_selo_smoke_processo.py:530`, `app/core/tests/smoke_processo.py:13`.
- **MÃO ÚNICA.** O caminho informado, `app/ponto/tests/test_smoke_clique_tipo_ausencia.py`, aciona a regra pelo segmento `ponto`. A inteira da árvore fica [nao verificado]. O rito exige a inteira verde antes do **opus final obrigatório**. `bin/mao_unica.py:23`, `bin/mao_unica.py:205`, `.claude/skills/cura-e-selos/SKILL.md:44`.

## 04/12 13:44 · sessao 8f06d4069e95 · DIA-DA-BATIDA-JUIZ-UNICO · construtor · origem=Code

RESUMO: verde | proximo: Code incorporar ao mesmo commit da f11 e encaminhar à verificação do opus | onde: app/core/tests/test_medida_turno_do_par.py:570  
leis lidas: L-073 app/docs/LEIS.md:100, L-126 app/docs/LEIS.md:147

O diff contém só as três trocas em `LINHAS_REGISTRADAS`, após conferir as expressões na cópia.

- `_pares_marcados` (A1), `812 → 817`. O `zip` tem duas fatias de passo 2. `app/core/tests/test_medida_turno_do_par.py:262`, `app/ponto/turnos.py:817`.
- `dia_do_turno_da_batida` (B1), `2968 → 2972`, para `data_local(batida.timestamp)`. `app/core/tests/test_medida_turno_do_par.py:342`, `app/ponto/turnos.py:2972`.
- `julgar_evento_da_batida` (B1), `3104 → 3108`, para `data_local(anterior.timestamp)`. `app/core/tests/test_medida_turno_do_par.py:343`, `app/ponto/turnos.py:3108`.

**Runner em memória, 4/4, rc 0.** Passaram linhas, números e identidades (9 pareadores e 77 derivações), composição e classificação. `app/core/tests/test_medida_turno_do_par.py:31`, `:114`, `:527`, `:553`, `:570`, `:575`.

**RED e mutante.** O mutante desfaz as três trocas, restaurando `[812]`, `[2968]` e `[3104]`. Esse era o estado executado antes da edição. Só a igualdade das linhas falhou, com a mensagem `linhas mudaram: registrar no MESMO commit` e rc 1. `app/core/tests/test_medida_turno_do_par.py:262`, `:342`, `:343`, `:570`.

## 04/12 13:43 · sessao 1f6f93bf7b5d · E4C-F8-FILA-POS-POUSO · verificador · origem=Code

RESUMO: bloqueia 2 | proximo: devolver porta_c1 para corrigir o veto fora da guarda e testar lote com dias | onde: app/chamados/management/commands/backfill_fio_morto_e4b.py:338
leis lidas: QUATRO-0412-1310 item (2) `app/docs/PROMPTS.md:3494`, L-113 e DINHEIRO 2 `app/docs/LEIS.md:155-156`, FOLGA-ALCANCA-O-DIA e ESPELHO-VERDADE `app/docs/CORTES.md:660-662`, L-123 e LEI-AKITA `app/docs/LEIS.md:144` e `CLAUDE.md:8-65`.

**1. Bloqueia — a guarda é única na entrada, mas o apply ainda tem um veto autônomo por exportação.** O comando consulta `empresas_com_competencia_guardada` para as empresas visíveis pedidas, antes do censo e sem fallback para a janela corrente. A 09/2026 exportada pela empresa pedida é recusada ali, inclusive com lote vazio. Já uma 11/2026 exportada passa pela entrada, pois não tem linha na guarda, mas um dia elegível que chega ao plano sai em `bang:exportada`, sem ato ou reversão e com `rc=0`. Reproduzi esse caso em memória. O veto por entrega já existia e continua também na revalidação sob trava e na cerca de efeitos. Isso fere a exclusividade pedida para o apply efetivo. `app/ponto/services/fechamento.py:37-51,1688-1700` · `app/chamados/management/commands/backfill_fio_morto_e4b.py:302-346,384-392,510` · `app/chamados/services/foto_e4b.py:145-163`.

**2. Bloqueia — RED certo na entrada, cobertura afrouxada no lote.** Os três testes novos passaram na cópia. Reverti em memória o delta do comando, conferi o blob anterior `8eea22f30` e obtive três falhas pela comparação antiga com `corrente=12/2026`. Nas duas permissões, ela impediu chegar ao censo. Na 09 exportada, ela recusou pelo motivo errado. A bateria selecionada de memória passou **77/77**. A execução no `HEAD~1` Git e a suíte ORM ficam **[nao verificado]**. `app/chamados/tests/test_e4_backfill_guarda_competencia.py:60-77` · `app/chamados/management/commands/backfill_fio_morto_e4b.py:309` no blob anterior.

As nove linhas retiraram o teste de 10/2026, 12/2026 futura e 11/2025, sua asserção de que a porta de escrita não foi chamada e o mutante correspondente. A recusa por janela antiga deixou de ser a regra. O afrouxamento está na cobertura que a substitui: todos os casos novos usam censo vazio. Um mutante que recoloca a recusa por janela **só quando há dia no alvo** passou nos três testes novos e derrubou o apply sintético de novembro com um dia. O selo de `--hoje` para o recorte continua presente. `app/chamados/tests/test_e4b_c4v7_memoria.py:136,441` e remoções do delta nessas regiões · `app/chamados/tests/test_e4_backfill_guarda_competencia.py:42-49` · `app/chamados/tests/test_e4b_c11_memoria.py:41-53`.

**3. Janela e contraexemplos.** A comparação retirada era local a `handle`. A janela ainda alimenta o censo do vigia via `competencias_a_lavrar`, a lavra de HE, a lista do colaborador e a fila de fechamento. Com corte 21 em 04/12, uma futura `01/2027` e a `10/2026` passam na entrada, mas ficam fora do alvo do censo. Em memória, ambas deram `plano=0`, sem ato ou reversão, mesmo com linhas de outras competências. Em 11/11, a 10 não entregue é a anterior e um dia sintético chegou ao executor após a reversão. `app/ponto/services/he_pendente_lavrado.py:328-344` · `app/chamados/services/vigia_fio.py:573-583` · `app/ponto/management/commands/lavrar_he_pendente.py:34-38` · `app/chamados/services/janela_colab.py:40-54` · `app/chamados/services/fila_por_causa.py:375-378` · `app/chamados/management/commands/backfill_fio_morto_e4b.py:319-346,358-407`.

**4. Commit e escopo.** `OBRA:` e `LEI-AKITA:` com `padrao=` no corpo de `d98e352b8` **[nao verificado]**. A cópia não trouxe os metadados Git. O padrão realizado na entrada é *Single Source of Truth / um juiz por pergunta*: o comando delega a decisão ao cadastro existente. Pelo delta anexado, a mudança usa o comando existente, sem porta nova, sem alteração em `ponto/janelas.py` ou no cadastro da 09, e sem `try/except` novo. `CLAUDE.md:57-65` · `app/docs/PLANO-PADROES.md:53-62` · `app/chamados/management/commands/backfill_fio_morto_e4b.py:271-314,427,451` · `app/ponto/services/fechamento.py:37-51`.

Apply dos 42 da comp 11, saída da col407 da retenção, reversão em produção e entrega do DIFF à Pauta DP **[nao verificado]**. O aval registra esses resultados como condição de pronto. `app/docs/PROMPTS.md:3483,3494`.

_10308 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
