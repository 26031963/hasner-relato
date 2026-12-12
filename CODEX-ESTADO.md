# CODEX-ESTADO

> Ultima resposta processada: **12/12/2026 20:05** · publicado em **12/12/2026 20:05** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 12/12 20:05 · sessao bf20a9a589f1 · HOOK-STOP-9G-1012-1335 · verificador · origem=Code

RESUMO: vermelho | bloqueia 1 | proximo: completar o censo da LEI-AKITA e corrigir a descrição da leitura no commit | onde: CLAUDE.md:59, bin/orcamento_contexto.py:104

## 1. Bloqueios da v14

- **BLOQUEIO 1 — texto e censo. Parcial.** A docstring de agentes agora promete a **tentativa** de gravar o aviso e delimita o efeito de `None` à guarda por agente e ao candidato B1. A de `_ler_cauda` agora deixa a decisão com o chamador. C confirma os efeitos sobre guarda e B1. F confirma a escrita na trilha da amostra. `compact_dentro=120000` confirma que descartar a primeira linha ainda pode deixar prova suficiente. O censo passou a incluir `_prova_arquivo`, mas o commit ainda omite consumidores do estado e da trilha do orçamento e descreve a fatia como se ela limitasse o pedido de leitura. O produtor da omissão é a mensagem v15. O dano é certificar um limite físico inexistente e deixar consumidores do piso fora da revisão. `x_laudo_preverif_v14.md:3–13` `x_msg_commit.txt:1–19` `bin/disjuntor.py:220–231,494–527` `bin/orcamento_contexto.py:99–108,320–330` `bin/hook_stop_fila1.py:795–813,1275–1285` `x_green.txt:4–6`
- **Bloqueio 2 — teto de `2N`. Fechado.** A v15 faz `read()` sem tamanho, como `medir_contexto`, e elimina a recusa de bloco cheio. A condição de leitura curta continua. O mesmo append de `cresce_alem` dá `OSError` na v14 e entrega bytes e offset corretos na v15. A v15 removeu o teto que gerava a recusa. `x_aval_corrigido.txt:3` `bin/orcamento_contexto.py:99–108,153–161` `bin/tests/test_disjuntor_agentes_em_fluxo.sh:250–253` `x_red_contra_v14.txt:6–10` `x_green.txt:6`

## 2. Respostas que mudam da v14 para a v15

| Corrida | Mudança e efeito |
|---|---|
| Após o seek, o `read` alcança menos de `2N` e completa o trecho observado no `tell` | Com os mesmos bytes, agentes e piso dão as mesmas respostas. Os appends pequenos completam o ID e o segundo marco. Ao cruzar `N`, o recorte passa a impedir a decisão nas três amostras correspondentes. `x_delta_v14_v15.patch` `bin/orcamento_contexto.py:99–108` `bin/tests/test_disjuntor_agentes_em_fluxo.sh:233–249` `x_red_contra_v14.txt:6` `x_green.txt:6` |
| Append deixa `2N` ou mais bytes após o seek, inclusive EOF exato em `2N` | Na v14, o helper recusava. Na v15, devolve a última janela e o offset positivo. **Agentes continua `None`**, agora com aviso de prefixo fora. **Clear continua `None`. Compact pode passar de `None` para um piso positivo**, se o último marco válido e o primeiro turno elegível com soma positiva ficaram na fatia. Esse resultado atende ao contrato da cauda. F prova o helper e agentes nessa corrida. Um compact positivo com esse volume de append fica [nao verificado] por execução. `x_aval_corrigido.txt:5–6` `x_laudo_preverif_v14.md:13` `bin/disjuntor.py:509–519` `bin/orcamento_contexto.py:99–108,333–387` `bin/tests/test_disjuntor_agentes_em_fluxo.sh:250–265` |
| Truncamento deixa menos bytes que `tam − ini` | O helper continua lançando `OSError`, inclusive com seek positivo. Agentes e piso continuam devolvendo `None`. O aviso de agentes passa a dizer `read curto`, com bytes lidos, início e tamanho observado. `bin/orcamento_contexto.py:99–106,375–387` `bin/disjuntor.py:509–515` `bin/tests/test_disjuntor_agentes_em_fluxo.sh:265–280` `x_red_contra_v14.txt:6` `x_green.txt:6` |

**FILA — memória durante append.** A v15 reabre em relação à v14 a alocação sem limite físico nessa corrida. O append de F prova o produtor em amostra, e o código guarda todos os bytes alcançados em `cru` antes de cortar. Um append grande pode aumentar o pico ou causar falha de leitura, com perda de resposta. A base já lia o arquivo integralmente e o padrão exigido também lê até EOF. O recibo A mede o arquivo grande estável. Volume de append real, RSS nessa corrida e efeito no Stop [nao verificado]. `x_diff_inteiro_v15.patch:1` `x_aval_corrigido.txt:3` `bin/orcamento_contexto.py:99–108,153–161` `bin/tests/test_disjuntor_agentes_em_fluxo.sh:75–108,221–226,250–253` `x_green.txt:1–2`

**FILA — troca de ciclo entre as leituras.** O hook lê o marco externo e depois pede ao transcript o último compact por origem. Um compact novo entre as duas leituras pode fornecer o piso de outro ciclo para a referência que o hook já tinha lido. A base já fazia essa seleção. A recusa da v14 só impedia essa resposta quando a leitura enchia `2N`. O escritor do marco existe na cópia. A ocorrência dessa sobreposição em produção [nao verificado]. `bin/marco_de_clear.py:2–8` `bin/hook_stop_fila1.py:1381–1382,1411–1426` `bin/orcamento_contexto.py:333–342,375–387` `x_diff_inteiro_v15.patch:1`

## 3. Docstrings, cabeçalho e mensagem

| Trecho | Veredito |
|---|---|
| `agentes_sem_entrega`, frases de retorno, recorte e trilha | **Verdadeiras.** Os IDs vêm das marcas que as regex reconhecem. Recorte e falha ao obter a fatia dão `None` e tentam gravar o motivo. `bin/disjuntor.py:220–231,494–527` |
| `agentes_sem_entrega`, frases sobre texto integral, ordem, dedup e `[]` | **Verdadeiras.** “Nenhum ID corresponder” significa nenhum ID sobrevivente ao filtro de fim. `bin/disjuntor.py:501–503,520–527` |
| `agentes_sem_entrega`, frases sobre guarda, B1 e DIFF/apply | **Verdadeiras.** A guarda consulta DIFF/apply primeiro. O consumidor B1 converte `None` em conjunto vazio. `bin/hook_stop_fila1.py:1275–1285,1715–1719` |
| `_ler_cauda`, frases sobre tupla, offset, descarte, ordem e decisão | **Verdadeiras.** Em caso de sucesso, entrega os dicionários em ordem e o indicador de offset positivo. O descarte ocorre mesmo se a primeira linha estiver inteira. O chamador decide se há prova. `bin/orcamento_contexto.py:111–118,302–330,375–387` |
| Demais docstrings alteradas | **Verdadeiras no domínio descrito.** `le_cauda` descreve a fatia de até `nbytes`, o fim observado, a recusa por comprimento e a possibilidade de aceitar uma reescrita longa o suficiente. `linhas_da_cauda` descreve a normalização e a última entrada quando retida. `_ler_transcript` descreve a leitura integral usada pelo CLI. `piso_do_ciclo` descreve o último compact válido retido, o primeiro `/clear` reconhecido entre os 15 primeiros dicionários ou o início, os casos de `None`, o tratamento de JSON e a pendência. `bin/orcamento_contexto.py:84–118,297–387,390–410,496–505` `bin/hook_stop_fila1.py:1419–1426` |
| Cabeçalho, identificação, saídas explícitas e chamadas | **Verdadeiras.** O código tem as saídas controladas descritas e os dois leitores compartilham a janela de 4 MiB. `bin/tests/test_disjuntor_agentes_em_fluxo.sh:1–30,284–285` `bin/disjuntor.py:509–512` `bin/orcamento_contexto.py:65,320–330` `bin/hook_stop_fila1.py:1280–1285,1419–1426,1645–1654,1715–1719,1885–1887` |
| Cabeçalho A e B | **Verdadeiras.** A subtrai dois picos de RSS por chamada e checa `49152 KiB` antes de `None` e do aviso em agentes. B exige só `a2222222`. `bin/tests/test_disjuntor_agentes_em_fluxo.sh:75–120` |
| Cabeçalho C | **Verdadeiro para as amostras.** O teste fixa o candidato `a2222222` e B3. A asserção do caso grande verifica a ausência de `TaskStop a2222222` no primeiro recado B1. A exclusão de **todo** candidato decorre do código do consumidor. `bin/tests/test_disjuntor_agentes_em_fluxo.sh:122–140` `bin/hook_stop_fila1.py:1715–1719` |
| Cabeçalho D, E e F | **Verdadeiros como descrição do código e das amostras.** D mede o retorno, e o chamador prova que `None` mantém a pendência. E chama `semear_pisos` diretamente. F cobre bytes, offset, leitura curta e os dois avisos descritos. `bin/tests/test_disjuntor_agentes_em_fluxo.sh:141–159,185–281` `bin/hook_stop_fila1.py:1419–1426` |
| Commit, título, obra e parágrafo da leitura | Obra e janela compartilhada **verdadeiras**. Título **impreciso** sobre a leitura física. O corpo descreve corretamente o seek, o `read()` e a retirada de `2N`. “Ficam os últimos 4 MiB lidos” é **impreciso** para append que ainda deixa menos de 4 MiB. “Até 4 MiB, após ler até o fim observado” corresponde ao código. `x_msg_commit.txt:1–8` `x_aval_corrigido.txt:3` `bin/orcamento_contexto.py:65,99–108,153–161` |
| Commit, parágrafos de agentes e piso | Em geral **verdadeiros**. “Compact usa o último marco retido e o primeiro turno elegível posterior” é **impreciso como condição suficiente**. Esse turno precisa ter soma positiva de `usage`. A asserção `compact_sem_usage=None` prova a diferença. Autoria do trailer e vínculo do texto ao objeto Git [nao verificado]. `x_msg_commit.txt:10–21` `bin/disjuntor.py:509–527` `bin/orcamento_contexto.py:345–387,496–505` `bin/tests/test_disjuntor_agentes_em_fluxo.sh:67,148–159` |

## 4. Mordida do selo e mutantes sobreviventes

| Caso novo ou reforçado | O que morde |
|---|---|
| `sem_quebra_no_fim` | Exige uma ocorrência de cada ID, na ordem `a2222222,a1111111`. M9 morre. Fecha a lacuna de ordenação da v14. `bin/tests/test_disjuntor_agentes_em_fluxo.sh:194–199,276–281` `x_mutantes.txt:9` |
| `cresce_alem` | Exige os bytes exatos e o offset após ler mais de `2N`. Derruba a v14 e M2, M5, M6 e M11. `bin/tests/test_disjuntor_agentes_em_fluxo.sh:250–253,279–281` `x_red_contra_v14.txt:7` `x_mutantes.txt:2,5–6,11` |
| `prefixo_fora` | Exige `None` e um aviso novo com o tamanho observado e a janela. A v14 já dava `None`, com outro motivo. Derruba M2, M5, M6 e M11. `bin/tests/test_disjuntor_agentes_em_fluxo.sh:254–264,279–281` `x_red_contra_v14.txt:6–8` `x_mutantes.txt:2,5–6,11` |
| `curto_recortado` | Exige `OSError` do helper. O seek inicial é 18 e ficam só 2 bytes disponíveis a partir dele depois do truncate. A v14 já passa. M3 e M4 morrem. Fecha a lacuna de seek positivo da v14. `bin/tests/test_disjuntor_agentes_em_fluxo.sh:227–229,239–246,265,279–281` `x_red_contra_v14.txt:6` `x_mutantes.txt:3–4` |
| `truncado`, com aviso atualizado | Exige `None`, exatamente um `AVISO` novo e o motivo com os três números. Derruba a v14 no texto do aviso e M3, M7 e M8. `piso_truncado` segue exigindo `None` e também derruba M3. `bin/tests/test_disjuntor_agentes_em_fluxo.sh:254–272,279–281` `x_red_contra_v14.txt:6–9` `x_mutantes.txt:3,7–8` |

**O dublê de F preserva o caminho de produção dos leitores.** Ele altera somente o arquivo do caso, delega `tell`, `seek`, `read` e iteração ao arquivo real e deixa a trilha na porta real. C chama os consumidores reais com B3 e o candidato B1 fixados. D/E chama piso e semeadura diretamente, sem exercitar a gravação de `piso_pendente`. `bin/tests/test_disjuntor_agentes_em_fluxo.sh:122–159,200–229,254–272` `bin/disjuntor.py:214–231`

**FILA — dois mutantes sobrevivem por inspeção.** Trocar `read()` por `read(3 * nbytes)` passa pelos apêndices do selo, pois o maior bloco exercitado é `2N + len(um_so)`, menor que `3N`. Um append além de `3N` faria o mutante calcular a fatia a partir de um fim prematuro, podendo medir o compact errado. Essa lacuna acompanha a nova promessa de ler até EOF. Já consumir `piso_pendente` mesmo com `None` também sobreviveria, pois nenhum caso de piso chama `_orcamento_travado`. Essa lacuna já existia. O produtor seria uma leitura inicial sem turno elegível, e o dano seria perder a tentativa seguinte no mesmo ciclo. Execução desses dois mutantes [nao verificado]. `bin/orcamento_contexto.py:99–108,375–387` `bin/tests/test_disjuntor_agentes_em_fluxo.sh:122–159,233–281` `bin/hook_stop_fila1.py:1419–1426`

## 5. Arquivo que cabe inteiro frente à base

- **Estável, com leitura concluída.** A normalização recompõe para agentes o mesmo texto sobre o qual rodavam as regex. Para piso, o separador de linha retirado é whitespace do JSON e os dicionários seguem na mesma ordem. Os recibos coincidem em LF, CRLF, CR, JSON aberto, arquivo vazio, ordem e dedup. O diff acrescenta alocações de bytes, texto e lista de linhas. Um arquivo denso em linhas curtas pode pressionar mais a memória mesmo dentro de `N`. Diferença de resposta por essa pressão [nao verificado]. `x_diff_inteiro_v15.patch:1` `bin/disjuntor.py:520–527` `bin/orcamento_contexto.py:99–118,302–330` `x_red_contra_base.txt:13` `x_green.txt:6`
- **Truncamento ainda abaixo de `N`.** A base responde `a1111111` e piso `5` após sumirem, respectivamente, a entrega e o segundo compact. A v15 responde `None` nos dois. Nesses exemplos a base oferece uma decisão mais fraca. Se o truncamento remover só whitespace final, a base pode conservar uma resposta útil que a v15 recusa. A recusa já existia na v14. O produtor do selo é `os.truncate`, e o custo é a perda conservadora de resposta. Truncamento real [nao verificado]. `bin/tests/test_disjuntor_agentes_em_fluxo.sh:227–229,265–272` `bin/orcamento_contexto.py:99–108` `x_red_contra_base.txt:13` `x_red_contra_v14.txt:6` `x_green.txt:6`
- **Cabia no `tell` e cruzou `N` com append.** A base vê o prefixo e devolve `a2222222` ou piso clear `9` nas amostras. A v15 devolve `None`. A base dá mais informação nesse caso sintético. O recorte com perda de disponibilidade é o comportamento pedido pelo aval e já estava na v14. `x_aval_corrigido.txt:5–6` `bin/tests/test_disjuntor_agentes_em_fluxo.sh:238–249` `x_red_contra_base.txt:13–16` `x_red_contra_v14.txt:6` `x_green.txt:6`

## 6. Aval corrigido, linha por linha

| Linha | Entrega |
|---|---|
| 1. Rito do aval | **Parcial.** O texto fornecido trata ordem e escopo como hipótese, conforme o rito. Conferência e registro no RELATO [nao verificado]. `x_aval_corrigido.txt:1` `CLAUDE.md:196–218` |
| 2. Obra, substituição e pouso próprio | **Parcial.** Obra identificada. O 1615 retira o 1540 e mantém a ordem do 1032. Aplicação da ordem viva e pouso próprio [nao verificado]. `x_aval_corrigido.txt:2` `x_aval_hook_9g_destrava_1212_1032.txt:1` `x_aval_hook_9g_retoma_1212_1615.txt:1` `bin/tests/test_disjuntor_agentes_em_fluxo.sh:2` |
| 3. MANTIDO | **Entregue no diff.** Dois caminhos de cauda, janela existente, seek seguido de leitura até EOF e três arquivos no escopo. Equivalência histórica à v6, composição do pouso, trava livre e deploy `--sem-migrate` [nao verificado]. `x_aval_corrigido.txt:3,8` `x_diff_inteiro_v15.patch:1` `bin/orcamento_contexto.py:65,99–108,153–161` `bin/deploy.sh:31,64` |
| 4. Corrigido 1 | **Parcial.** Recibo do selo ajustado verde e pré-verificação entregue. Host, inteira na pista3 no SHA de pouso, opus final, `APROVA-DIFF`, RSS real e registro no RELATO [nao verificado]. Os resultados externos de host e suite ficam fora da contagem deste laudo. `x_aval_corrigido.txt:4` `x_aval_hook_9g_destrava_1212_1032.txt:1` `x_aval_hook_9g_retoma_1212_1615.txt:1` `x_green.txt:1–8` `CLAUDE.md:285–294` | [nao verificado]
| 5. Corrigido 2 | **Entregue.** Recorte devolve `None` e tenta gravar o motivo pela porta existente. A fatia integral conserva regex, ordem, dedup e `[]`. `x_aval_corrigido.txt:5` `bin/disjuntor.py:220–231,509–527` `x_green.txt:3–6` |
| 6. Corrigido 3 | **Entregue.** Cauda no hook, `None` quando falta prova, pendência conservada nessa resposta e semeadura integral. `x_aval_corrigido.txt:6` `bin/orcamento_contexto.py:314–330,345–410,496–505` `bin/hook_stop_fila1.py:1419–1426` `x_green.txt:5` |
| 7. Corrigido 4 | **Entregue nos recibos.** A checa RSS antes da semântica. Base → v15, em acréscimo de pico, agentes `152448 → 4096 KiB` e piso `79616 → 13184 KiB`. B exige só `a2222222`. Proveniência histórica em `a78af99f9` [nao verificado]. `x_aval_corrigido.txt:7` `bin/tests/test_disjuntor_agentes_em_fluxo.sh:75–120` `x_red_contra_base.txt:1–7` `x_green.txt:1–3` |
| 8. Arquivos | **Entregue no diff fornecido.** Os três caminhos previstos são os três que aparecem no diff. `x_aval_corrigido.txt:8` `x_diff_inteiro_v15.patch:1` |
| 9. Commit | **Parcial.** Os seis campos estão presentes, e o censo segue incompleto. `x_aval_corrigido.txt:9` `x_msg_commit.txt:19` `CLAUDE.md:58–66` | [nao verificado]

**Mecanismos.** Zero segundo juiz, fallback novo, `except` adicional ou cursor persistido novo. O diff compartilha o I/O e o parser, valida tamanho, recusa clear recortado e reaproveita o `except` de agentes para o aviso. O `-1` de clear e o tratamento por linha de JSON já existiam. `x_diff_inteiro_v15.patch:1` `bin/disjuntor.py:509–527` `bin/orcamento_contexto.py:99–118,302–387`

## 7. LEI-AKITA

**Completa na forma, parcial no conteúdo.** `origem`, `juizes novos=0` e `padrao=n/a (instrumento)` conferem. `testemunha` precisa de **até** `_CAUDA_BYTES` e da condição de leitura aceita. `RED` tem recibos de 16 falhas contra a base, 7 contra v11 e 3 contra v14. O GREEN dá `rc=0` e M1–M11 dão `rc=2`. O script pega a base por `merge-base HEAD main` e o GREEN da cópia de trabalho. A identidade dos objetos, a anterioridade histórica do RED e o vínculo dos recibos ao SHA pedido ficam [nao verificado]. `x_msg_commit.txt:19` `x_prova.sh:1–13` `x_red_contra_base.txt:23–24` `x_red_contra_v11.txt:13–14` `x_red_contra_v14.txt:10–11` `x_green.txt:7–8` `x_mutantes.txt:1–11` `bin/tests/test_lei_akita.sh:151–153,337–351`

**O que falta no censo do bloqueio 1.** O commit acertou os leitores diretos dos avisos de agentes, inclusive `_prova_arquivo` por metadados. Ficaram de fora `_orc_salva` e `_orc_trilha`, produtores do estado e do evento `PISO`, e os leitores correspondentes no hook, em `orcamento_contexto.ler`, `disjuntor.ler`, `gerar_estado` e `_prova_arquivo`. O censo do mesmo insumo também precisa localizar `medir_contexto`, `inicio_do_transcript`, `ultima_fala`, o cache diário, `gerar_sessao` e a consulta de mtime do alarme. Esses produtores e leitores já existiam. A omissão é do texto entregue e deixa sem exame onde um piso medido ou pendente repercute. O escritor do JSONL real [nao verificado]. `x_msg_commit.txt:19` `bin/hook_stop_fila1.py:795–813,1203–1259,1365–1371,1419–1426` `bin/orcamento_contexto.py:132–161,198–211,416–435,447–469` `bin/disjuntor.py:2758–2768,4385–4416,4428–4436,4471–4474` `bin/gerar_estado.py:289–301` `bin/gerar_sessao.py:33–55` `bin/alarme_sessao_ociosa.py:49–64`

**FILA do laço.** O descarte de um marco inteiro na borda permanece desde antes da v15. Um seek alinhado no início desse marco pode perder um piso que a leitura integral obteria. A recusa por EOF exato em `2N` saiu, e as lacunas de ordem e leitura curta com seek positivo ganharam casos que mordem. Os outros leitores do Stop seguem o 1615. Abaixo de 100 MB no Stop real, vão ao BACKLOG. Acima disso, a cura continua nesta obra. Medição e destino efetivo [nao verificado]. `x_decisao_laco_v14.md:9–16` `x_aval_hook_9g_retoma_1212_1615.txt:1` `bin/orcamento_contexto.py:99–118,320–330` `bin/disjuntor.py:909–937,2758–2768` `x_mutantes.txt:4,9`

`bash -n` passou. Os resultados funcionais e de RSS citados são dos anexos. Reexecução integral do selo [nao verificado]. O selo cria e remove temporários. `bin/tests/test_disjuntor_agentes_em_fluxo.sh:22–28` `x_green.txt:1–8`

## 12/12 19:59 · sessao a7e9ee4a7863 · INTERVALO-ABAIXO-DO-MINIMO-1112-0912 · verificador · origem=Code

RESUMO: bloqueia 3 | proximo: corrigir o piso do plantão integral, restaurar o diagnóstico do DP e registrar os REDs nas portas | onde: app/escala/models.py:637

Os 12 blobs da cópia conferem com os prefixos do diff anexado. O recorte registra 160 testes verdes para `1de80bb3ccd6d3ae7e9bb77decfd0daaf4607b6a`. A cópia veio sem `.git`, `app/r.md` e `app/mutantes_35/`. Identidade integral dos commits, reposição byte a byte das fixtures e resultado dos 34 mutantes [nao verificado]. Usei sondagens em memória sobre os corpos da cópia, sem ORM e sem escrever arquivos. `x_diff_base_c35.patch:1` · `x_red_recorte.txt:1` · `x_entrega_c35.md:24`

## BLOQUEIO

1. **D1/D4 — o padrão integral de 59 min escapa quando o HPD cobre a semana.** Em 24x48, padrão `07:00–07:00`, pausas `11:00–11:30` e `15:00–15:29`, flag desligada e sete HPDs válidos de `07:00–19:00` com 60 min, `clean()` aceita e o quadro fica vazio. Confirmei em memória. O piso antigo calcula zero de jornada pelas pontas iguais. A passagem nova reconhece 24 h, mas só chega ao padrão se sobrar um dia sem HPD. Sem os sete HPDs, a mesma passagem recusa pelos 59 min. A base já deixava passar o padrão integral nesse caso. A c35 deixou de cumprir a correção exigida em D4. Admin, POST do wizard e derivação conseguem fornecer os campos. A lacuna permite gravar o cadastro abaixo do piso em silêncio. Com os sete HPDs do exemplo, os marcos operacionais vêm deles. Dinheiro errado, alteração de exportada e ocorrência no estoque [nao verificado]. `app/escala/models.py:637` · `app/escala/models.py:774` · `app/escala/models.py:822` · `app/escala/models.py:847` · `app/escala/models.py:337` · `app/escala/admin.py:20` · `app/escala/views_wizard.py:53` · `app/escala/services/cadastro_tipo.py:425`

2. **D7 — semanal curta ilegível some da lista do DP.** Com `08:00–13:00`, pausa de 15 min e CSV `'0,1,'`, a escrita conserva o aceite da base e o leitor direto lança `ValueError`. O quadro devolve lista vazia, pois corta em 360 antes do trecho que detecta o CSV ilegível. Confirmei em memória. A exigência de exibir código e motivo vem do contrato do quadro. O teste de GET só cobre a semanal ilegível longa. O CSV defeituoso é herdado e o wizard tem teste que prova sua gravação. A omissão é da projeção da c35. O GET só lê, portanto a omissão por si não grava dinheiro, célula ou exportação. Ocorrência na sonda [nao verificado]. `app/escala/models.py:826` · `app/escala/models.py:844` · `app/escala/models.py:997` · `app/relatorios/pendencias.py:143` · `app/escala/tests/test_intervalo_piso_art71_cadastro.py:435` · `app/relatorios/tests/test_intervalo_piso_art71_cadastro.py:242`

3. **RED-CERTO — faltou a prova nas portas contra as versões que falham.** A entrega registra sondagens de `clean()` e a matriz dos alvos. O anexo Django registra só a c35 verde. Continuam sem registro os cinco REDs executados contra a c34 nas portas pedidas e, em particular, o primeiro escalar inválido contra a base pelo POST do wizard e pelo `full_clean()` fixo. A lacuna é da entrega c35. É de prova, sem produtor de dados e sem efeito de gravação ou exportação. A suíte inteira, o Opus final e o retorno dos 34 mutantes seguem pendentes conforme o pedido. `x_contrato_brief_c35.md:32` · `x_entrega_c35.md:34` · `x_red_recorte.txt:1` · `app/escala/tests/test_intervalo_piso_art71_cadastro.py:460`

## D1 a D11

| Decisão | Estado e prova |
|---|---|
| **D1** | **Parcial.** Semanal → entradas do HPD na ordem do mapa → piso do padrão → geometria original → tipo base/hierarquia → colisão → segundo par → piso novo. O piso da chave `'01'`, o par explícito em folga e o padrão explícito por baixo de HPD válido foram preservados. A exceção do padrão integral está no bloqueio 1. `app/escala/models.py:349` · `app/escala/models.py:721` · `app/escala/tests/test_hpd_art71.py:47` · `app/escala/tests/test_hpd_art71.py:169` · `app/escala/tests/test_hpd_art71.py:191` |
| **D2** | **Entregue na passagem dos casos descobertos.** Seleciona a jornada longa antes de ler o calendário, considera qualquer weekday em 12x36/24x48, mede zero no fixo sem janela e usa a duração aplicável no modo duração. O caso do padrão integral **explícito** fica no bloqueio 1. `app/escala/models.py:810` · `app/escala/tests/test_intervalo_piso_art71_cadastro.py:92` · `app/escala/tests/test_intervalo_piso_art71_cadastro.py:529` · `app/escala/tests/test_hpd_art71.py:150` · `app/relatorios/tests/test_intervalo_piso_art71_cadastro.py:53` |
| **D3** | **Entregue.** A flag dispensa o piso 60. O teste de 360 mantém a recusa por 14 e aceita 15, e os testes de 59 cobrem padrão e HPD. `app/escala/models.py:616` · `app/escala/tests/test_intervalo_piso_art71_cadastro.py:32` · `app/escala/tests/test_intervalo_piso_art71_cadastro.py:178` · `app/escala/tests/test_hpd_art71.py:133` |
| **D4** | **Parcial.** Soma 30+29 e 30+30 no padrão longo comum, conserva o primeiro par na faixa curta, aceita contiguidade e recusa sobreposição, inversão e saída do turno. O retorno à entrada continua recusado. Falta julgar sempre a soma explícita do integral, conforme o bloqueio 1. `app/escala/models.py:647` · `app/escala/models.py:693` · `app/escala/models.py:788` · `app/escala/tests/test_intervalo_piso_art71_cadastro.py:213` · `app/escala/tests/test_intervalo_piso_art71_cadastro.py:243` · `app/escala/tests/test_intervalo_piso_art71_cadastro.py:276` · `app/escala/tests/test_intervalo_piso_art71_cadastro.py:419` |
| **D5** | **Entregue na candidata para valores que chegam à validação.** O tipo dos escalares protege a leitura, e o HPD devolve erro de forma antes de medir o item. O POST Admin confere erro do formulário. A edição no wizard e o `full_clean()` conferem o erro do campo para as quatro pontas, com e sem flag. A prova histórica segue no bloqueio 3. `app/escala/models.py:355` · `app/escala/models.py:379` · `app/escala/models.py:730` · `app/escala/models.py:780` · `app/escala/tests/test_intervalo_piso_art71_cadastro.py:372` · `app/escala/tests/test_intervalo_piso_art71_cadastro.py:460` · `app/escala/tests/test_hpd_art71.py:210` |
| **D6** | **Entregue.** Há um derivador para o Admin antes da validação do modelo e para `save()`. O POST diferencia o modo enviado do derivado e confere o motivo para 59, duração zero e a gravação de `fixo`. `app/escala/admin.py:8` · `app/escala/models.py:234` · `app/escala/models.py:959` · `app/escala/tests/test_intervalo_piso_art71_cadastro.py:336` |
| **D7** | **Parcial.** O GET usa modo gravado, data local, ambas as pontas inclusivas, uma linha por PK e todas as ocorrências encontradas. Os testes cobrem deduplicação, início e fim hoje, exclusão do supervisor e isolamento de HPD ilegível. Faltam o diagnóstico do bloqueio 2 e a ocorrência do bloqueio 1. `app/escala/views.py:121` · `app/escala/alimentacao.py:227` · `app/relatorios/pendencias.py:135` · `app/relatorios/tests/test_intervalo_piso_art71_cadastro.py:191` · `app/relatorios/tests/test_intervalo_piso_art71_cadastro.py:202` · `app/relatorios/tests/test_intervalo_piso_art71_cadastro.py:217` · `app/relatorios/tests/test_intervalo_piso_art71_cadastro.py:235` · `app/relatorios/tests/test_intervalo_piso_art71_cadastro.py:261` · `app/relatorios/tests/test_intervalo_piso_art71_cadastro.py:298` |
| **D8** | **Entregue.** O novo ramo do leitor só tem chamadores no cadastro/quadro. O ramo histórico e `eh_dia_trabalho()` preservam o comportamento da base. O62 continua passando `celula.data`. As provas com e sem data conferem número e fonte. `app/ponto/juiz_batida.py:136` · `app/ponto/juiz_batida.py:375` · `app/ponto/juiz_batida.py:417` · `app/escala/models.py:983` · `app/ponto/tests/test_o62_pausa_sem_marco_no_dia.py:157` · `app/ponto/tests/test_o62_pausa_sem_marco_no_dia.py:188` · `app/ponto/tests/test_o62_pausa_sem_marco_no_dia.py:231` |
| **D9** | **Entregue como recorte.** Escrita parcial, saneamento de chaves legadas, SDF, CCT, motor e células ficam na fila. A colisão canônica tem a exceção expressa de D10. `x_contrato_brief_c35.md:30` · `x_contrato_laco_c34.md:48` · `x_diff_base_c35.patch:1` |
| **D10** | **Entregue.** A colisão é recusada depois das checagens antigas. Os testes cobrem ambas as ordens, pares iguais, prioridade do piso de 59, dispensa da flag seguida da recusa de forma e inteiros isolados na segunda e no sábado. `{'0': None}` ainda significa presença na leitura e erro de forma na escrita. `app/escala/models.py:762` · `app/escala/tests/test_intervalo_piso_art71_cadastro.py:126` · `app/escala/tests/test_intervalo_piso_art71_cadastro.py:154` · `app/escala/tests/test_intervalo_piso_art71_cadastro.py:504` |
| **D11** | **Entregue.** O teste relê tipo e valor de `None`, `{}`, `[]`, `False`, `0` e `''`. O nulo interno segue recusado. `app/escala/models.py:716` · `app/escala/models.py:728` · `app/escala/tests/test_hpd_art71.py:226` · `app/relatorios/tests/test_intervalo_piso_art71_cadastro.py:319` |

## Laudo da c34 e FILA

Os cinco bloqueios funcionais específicos estão **fechados na c35**. A origem, a porta e o efeito de cada um eram estes. `x_laudo_c34.md:7` · `x_contrato_laco_c34.md:7`

| Caso | Fecho e efeito |
|---|---|
| Retorno às 07h do plantão integral | A c34 abriu o aceite e expôs um defeito herdado da geração. O POST volta a recusar pela geometria. O gerador ainda usa `t < hi`, que colocaria o retorno em D se recebesse esse cadastro. Efeito em pagamento ou exportada [nao verificado]. `app/escala/models.py:693` · `app/escala/tests/test_intervalo_piso_art71_cadastro.py:419` · `app/ponto/management/commands/gerar_celulas.py:67` |
| Segundo escalar isolado na personalizada curta | A c34 criou a recusa. O Admin volta a gravar o HPD de 15 e conserva o segundo par isolado. O leitor operacional só acrescenta o segundo quando há primeiro par aplicável. `app/escala/models.py:306` · `app/escala/models.py:783` · `app/escala/tests/test_intervalo_piso_art71_cadastro.py:385` |
| `'01'` com 59 | A c34 retirou a recusa. A c35 volta a barrar 59 e a gravar 60 pelo modelo usado por Admin e derivação. A chave continua fora da seleção operacional canônica. `app/escala/models.py:224` · `app/escala/models.py:758` · `app/escala/tests/test_hpd_art71.py:169` |
| CSV curto com vírgula final | A c34 levou o defeito herdado do leitor para a escrita. O wizard volta a gravar e reler o CSV. O leitor direto segue na fila. A falta de aviso no quadro é o bloqueio 2. `app/escala/models.py:826` · `app/escala/models.py:997` · `app/escala/tests/test_intervalo_piso_art71_cadastro.py:435` |
| Segundo horário inválido | A c34 abriu o caminho de exceção antes de gravar. O POST de edição devolve o erro do campo e relê a linha intacta. A c35 também protege o primeiro par, cujo caminho de exceção já existia na base. HTTP 500 histórico observado [nao verificado]. `app/escala/models.py:355` · `app/escala/models.py:780` · `app/escala/views_wizard.py:108` · `app/escala/tests/test_intervalo_piso_art71_cadastro.py:460` |

- **Escrita parcial e legado.** `save(update_fields=...)`, `update`/`bulk_create`, SQL, sincronização externa, chaves legadas, CSV/folgas, meio par, ampliação do piso 15, SDF/CCT e edição de célula ficaram na fila. A porta de reclassificação grava só `tipo_base`. O CSV `'0,7'` ainda pode derrubar a lista antiga ao indexar o rótulo, e a mensagem ainda trunca 361 min para “6h”. São caminhos herdados. Produtor real desses contraexemplos, dinheiro errado e exportada [nao verificado]. `x_contrato_laco_c34.md:48` · `app/escala/services/cadastro_tipo.py:136` · `app/escala/models.py:438` · `app/escala/models.py:625` · `app/templates/escala/tipos_lista.html:116`
- **Geometria de HPD exposta pela dispensa autorizada.** Um Admin pode gravar, com flag ligada, HPD `08:00–17:00` com pausa `06:00–06:30`. A base barrava esses 30 min pelo piso e já deixava passar uma janela igualmente fora do turno com 60 min. A c35 aplica D3 e o gerador pode gravar a saída para a pausa antes da entrada, sem erro de escrita. O defeito de geometria é herdado e o aceite desse exemplo é novo por contrato. Dinheiro, exportada e ocorrência na sonda [nao verificado]. `app/escala/admin.py:20` · `app/escala/models.py:619` · `app/escala/models.py:659` · `app/escala/models.py:750` · `app/ponto/management/commands/gerar_celulas.py:62` · `app/ponto/portas/celula.py:337`

## Chamadores, campos e efeitos

| Caminho | Escrita, leitura e efeito |
|---|---|
| **`clean()`, `save()` e derivação de modo** | Wizard de criação/edição, Admin, cópia, derivação e aceite de folga chegam ao modelo. Wizard e Admin recebem pontas em hora civil, HPD por weekday, ciclo, CSV semanal e folgas. O Admin recebe a flag booleana. A cópia leva escalares, ciclo e CSVs e usa os defaults para os campos omitidos. A derivação clona o tipo e pode ajustar pontas, duração e folga. `save()` deriva e grava o modo. Uma recusa nova barra a gravação em vez de trocar o dia de um vínculo existente. `app/escala/services/cadastro_tipo.py:219` · `app/escala/services/cadastro_tipo.py:263` · `app/escala/services/cadastro_tipo.py:376` · `app/escala/services/cadastro_tipo.py:391` · `app/escala/services/cadastro_tipo.py:425` · `app/escala/services/escala_auto_executor.py:61` · `app/chamados/services/limbo_folgas.py:92` · `app/escala/models.py:959` |
| **Piso, forma, geometria e quadro** | Os auxiliares novos de forma, hierarquia, geometria e seleção têm chamadas internas no modelo. O teste W6x1 já chamava `_validar_horarios_por_dia()` diretamente. O GET chama `escalas_intervalo_abaixo_do_minimo()` → `_intervalos_a_conferir()` → `violacoes_intervalo_piso_legal()`. Jornada bruta, duração declarada e piso são minutos. O weekday seleciona HPD ou padrão. A data civil local seleciona os vínculos que cobrem hoje, pelos campos `tipo_escala`, `data_inicio`, `data_fim` e `ativa`, escritos pela porta de vínculos. O único resultado novo desse caminho é o quadro. `app/escala/models.py:378` · `app/escala/models.py:810` · `app/escala/models.py:861` · `app/escala/tests/test_w6x1_horario_por_dia.py:36` · `app/escala/urls.py:12` · `app/escala/views.py:121` · `app/relatorios/pendencias.py:135` · `app/colaboradores/services/vinculo.py:276` · `app/colaboradores/services/vinculo.py:841` |
| **Dia, célula e ata** | Vínculo com e sem foto, propositor e comando de comparação continuam chamando `eh_dia_trabalho()` da base. A geração usa a data da célula para marcos e pausas, congela `intervalo_livre` e copia `minutos_jornada`, que o wizard deriva na criação quando aplicável. A ata lê a flag e o intervalo em minutos. Sobre o mesmo cadastro já gravado, esses leitores retornam os mesmos valores da base. Uma edição aceita ainda pode regenerar células pelo caminho existente. `app/escala/models.py:1497` · `app/escala/models.py:1544` · `app/escala/services/propositor.py:225` · `app/escala/management/commands/celulas_contra_o_template.py:36` · `app/escala/services/cadastro_tipo.py:281` · `app/escala/services/cadastro_tipo.py:334` · `app/ponto/management/commands/gerar_celulas.py:88` · `app/ponto/juiz_batida.py:434` |
| **`intervalo_cadastrado()`, folha, espelho e exportada** | Motor, régua do calculador, alimentação, `diff_calculador` e a leitura inicial da ata continuam usando a chamada histórica sem dia. O62 usa a data da célula. Cadastro × realidade, motor e retenção de folha continuam consumindo a ata, esta última com tipo `None`. Não encontrei alteração numérica direta para o mesmo dado gravado. O efeito indireto possível passa por um cadastro recém-aceito ou recusado e pela geração que o seguiria. A porta barra regeneração em data exportada e o download lê o TXT gravado. Diferença efetiva de folha, espelho ou competência exportada [nao verificado]. `app/ponto/motor_calculo_v2.py:664` · `app/ponto/motor_calculo_v2.py:935` · `app/ponto/calculador/periodo.py:514` · `app/ponto/calculador/alimentacao.py:471` · `app/ponto/calculador/alimentacao.py:579` · `app/ponto/management/commands/diff_calculador.py:170` · `app/ponto/juiz_batida.py:375` · `app/ponto/juiz_batida.py:417` · `app/escala/services/cadastro_realidade.py:300` · `app/folha/export.py:1276` · `app/ponto/portas/celula.py:331` · `app/folha/views.py:549` |

**Sonda e 500.** A sonda traz 407 tipos, 48 HPDs sem abrir valores, um tipo com dois pares, `548`, nenhum par sobreposto e `590` com modo `fixo`, duração zero e flag desligada. As pontas atuais do 548, o vínculo entre 590 e 157 e um cadastro válido da sonda que passe a ser recusado estão [nao verificado]. A recusa por piso vira mensagem no wizard, na cópia e no aceite de folga. A derivação aborta antes de trocar o vínculo. O Admin valida no formulário e chama `save()` novamente sem captura local. Uma exceção exclusiva dessa segunda validação escaparia como 500, mas um POST concreto novo com esse efeito está [nao verificado]. Na criação pelo wizard, um escalar malformado que quebre o cálculo de jornada antes do modelo ainda pode escapar do `except ValidationError`. Esse caminho é herdado. `x_sonda_prod_1606.txt:2` · `x_sonda_prod_1606.txt:8` · `x_sonda_prod_1606.txt:33` · `app/escala/tests/test_intervalo_piso_art71_cadastro.py:336` · `app/escala/admin.py:24` · `app/escala/views_wizard.py:108` · `app/escala/services/cadastro_tipo.py:285` · `app/escala/views.py:162` · `app/chamados/services/limbo_folgas.py:92` · `app/escala/services/escala_auto_executor.py:101`

**Mecanismos.** Há uma tabela de pisos e um derivador de modo. O novo ramo de `intervalo_cadastrado()` repete a aritmética de minutos dentro da função histórica, e a medição inline antiga do padrão/HPD ainda é calculada antes de ser substituída na faixa longa. O resultado longo usado no piso vem do juiz existente. A seleção semanal tem dois caminhos: a escrita usa o conjunto tolerante ao CSV e o quadro usa o leitor histórico para diagnosticar `ValueError`. Contra a base, o `except` novo está em `pendencias.py`, previsto para o quadro. O `except Exception` e o fallback do leitor histórico são herdados. O aviso SDF é texto e a segunda fixa serve à consulta por weekday. `app/escala/models.py:6` · `app/escala/models.py:234` · `app/escala/models.py:637` · `app/escala/models.py:749` · `app/escala/models.py:820` · `app/escala/models.py:842` · `app/ponto/juiz_batida.py:153` · `app/ponto/juiz_batida.py:165` · `app/relatorios/pendencias.py:151` · `app/templates/escala/tipos_lista.html:35` · `app/core/datas_cravadas.py:39`

## Mutantes e asserções

- **Sobrevivente por inspeção do recorte:** trocar só o corte da guarda nova de `<= 360` para `<= 361`. Em memória, a mutação conservou a recusa do teste de 361 com par explícito e passou a aceitar um HPD de 361 sem par que a c35 recusa. O teste de fronteira usa pares explícitos, e o outro caso de 361 usa a flag ligada. Isso demonstra a lacuna na guarda nova. O conteúdo do `M6.patch` e o resultado da execução Django desse mutante estão [nao verificado]. `app/escala/models.py:826` · `app/escala/tests/test_intervalo_piso_art71_cadastro.py:178` · `app/escala/tests/test_intervalo_piso_art71_cadastro.py:460`
- **Cobertura declarada de M1–M12:** M1 retorno à entrada, M2 segundo isolado, M3 `'01'`, M4 CSV curto, M5 escalares inválidos, M6/M7 fronteira explícita e piso 15, M8 domingo de 24x48, M9 soma longa, M10 Admin, M11 fim inclusivo e M12 colisão. As asserções estão na cópia. Mortes Django [nao verificado]. `app/escala/tests/test_intervalo_piso_art71_cadastro.py:126` · `app/escala/tests/test_intervalo_piso_art71_cadastro.py:178` · `app/escala/tests/test_intervalo_piso_art71_cadastro.py:213` · `app/escala/tests/test_intervalo_piso_art71_cadastro.py:336` · `app/escala/tests/test_intervalo_piso_art71_cadastro.py:385` · `app/escala/tests/test_intervalo_piso_art71_cadastro.py:419` · `app/escala/tests/test_intervalo_piso_art71_cadastro.py:435` · `app/escala/tests/test_intervalo_piso_art71_cadastro.py:460` · `app/escala/tests/test_hpd_art71.py:150` · `app/escala/tests/test_hpd_art71.py:169` · `app/relatorios/tests/test_intervalo_piso_art71_cadastro.py:221`
- **Asserções da base.** O teste de `'00'` caracteriza o aceite e também fica verde se a regra ignorar essa entrada. A

[truncado em 20000 de 20664 caracteres]

## 12/12 19:58 · sessao 59295676bec9 · DIA-DA-BATIDA-JUIZ-UNICO · leitura · origem=Code

RESUMO: bloqueia 4 | proximo: REDUZIR ESCOPO: pousar só a reclassificação do par-relâmpago, com selo próprio | onde: app/ponto/services/cartorio.py:1683

**DECIDIDO PELA LEI L-001, L-002, L-004, L-073 e L-124 — REDUZIR ESCOPO | contestável.** A29 e A31 deram quatro bloqueios no mesmo arquivo, disparando a PARADA 3(c). A próxima volta pode baixar um J sem alterar código de produção. Cartório e P13 voltam à construção como recortes separados da mesma obra, cada qual com os bloqueios do seu caminho como condições de entrada. A mãe segue viva até **zero J e 20/20 no mesmo commit**. `x_laudo_a29.md:1` · `x_laudo_a31.md:1` · `CLAUDE.md:185` · `CLAUDE.md:193` · `app/docs/BACKLOG.md:1913` · `x_aval_1750.txt:1`

## 1. Os quatro bloqueios da A31

| Bloqueio | Origem, entrada de produção e efeito |
|---|---|
| **1 · D5 usa compatibilidade parcial como prova** | **O diff cria o filtro e o novo falso negativo para decisão humana.** A base já autorizava o complemento por igualdade nominal, portanto já podia aceitar foto técnica vencida com hash igual. A31 acrescenta a leitura da ponta antiga. Com `ata.batida_sem_par`, o predicado pode responder `(None, None)` e aceitar `FURO_PARCIAL` antigo quando a lavra do ato, sem ponta, acusaria `FURO_PRE_ADOCAO` ou `FURO_SEM_COBRANCA`. No sentido inverso, um protesto técnico conservado pode mandar o veredito humano válido à fila. A entrada é `lavrar_status_competencia`, lote manual sob ordem. Dry conta completável ou fila. Em apply, o falso aceite grava `status_dia` e `status_rotulo` ao lado da lavra antiga. A falsa recusa deixa os dois campos vazios. `app/ponto/management/commands/lavrar_status_competencia.py:56` · `app/config/crons.py:1454` · `app/ponto/services/cartorio.py:995` · `app/ponto/services/cartorio.py:1640` · `app/ponto/services/cartorio.py:1683` · `app/ponto/portas/celula.py:1179` · `app/ponto/portas/celula.py:1251` |
| **2 · Piso e grade de fotos diferentes** | **A grade sem teto é da base. A combinação de piso cortado e grade aberta, e a substituição da primeira PK por outra, são do diff.** Chega pelo cron `processar_cartorio --apply`, pelo lote D5 e pela unidade `julgar_celula`, inclusive a chamada pelo signal. A marca futura pode entrar em `bs` e na impressão, ou alterar marco e par na grade, enquanto piso e encerramento a excluem. Na lavra há caminho para gravar impressão, `julgada_em`, ata e veredito diferentes. A A31 ainda descreve a folga com a única viva futura fora da janela local do hash. A mudança para `sem_adesao:1` pode recarimbar o mesmo `concorde`. `app/config/crons.py:616` · `app/ponto/services/cartorio.py:1325` · `app/ponto/services/cartorio.py:1366` · `app/ponto/services/cartorio.py:1463` · `app/ponto/services/cartorio.py:2487` · `app/ponto/signals.py:159` · `app/escala/utils.py:1584` · `app/ponto/services/adesao.py:39` · `app/ponto/portas/celula.py:1374` |
| **3 · P13 deixa a falha avulsa calar a trilha** | **A consulta avulsa já podia falhar. A avaliação das candidatas `hora` e o mapa por PK são falhas novas nesse caminho.** A A31 recolocou a vinculada no `try`. A avulsa fica depois dele e antes da trilha. A validação entra no materializador dentro do `atomic`. A exceção pode desfazer a batida ou o vínculo do ato, impedir `materializada_em` e registrar a recusa pela porta existente. Para pergunta já carimbada, o C6 devolve `False` para vitalidade se a exceção escapar. A porta de veredito pode gravar `indeterminado`. `app/chamados/juizes.py:833` · `app/chamados/juizes.py:895` · `app/chamados/juizes.py:1685` · `app/chamados/services/validacao.py:864` · `app/chamados/services/materializacao.py:2174` · `app/chamados/services/materializacao.py:2240` · `app/chamados/services/tarefa_do_dia.py:677` · `app/chamados/veredito_lavrado.py:263` |
| **4 · Testemunha depende da porta e do relógio** | **A chamada sem relógio e a consulta suplementar já existiam. O diff põe um novo julgamento por PK nesses caminhos. A paridade pedida segue por provar.** O materializador e o fio do Cartório chegam sem passar o instante. O C6 entrega `carga.agora`, mas usa mapa com margem de período e vínculos carregados. O avulso pede o histórico sem janela. Uma segunda marca futura pode mudar a atribuição da primeira e, pelo materializador, mudar se ficam gravados batida, vínculo e carimbo. No TSV, a releitura pode levantar depois de o juiz já ter devolvido avulsa ou trilha. Como o comando monta todas as linhas antes de imprimir, uma exceção pode perder a saída inteira daquele lote de leitura. `app/chamados/services/materializacao.py:2187` · `app/ponto/services/cartorio.py:1614` · `app/chamados/juizes.py:292` · `app/ponto/turnos.py:3237` · `app/ponto/turnos.py:3352` · `app/chamados/management/commands/medir_ramo_slot_celula.py:123` · `app/chamados/management/commands/medir_ramo_slot_celula.py:268` |

O recorte anexado relata **342 testes verdes e nove mutantes mortos**. Os danos acima são contraprovas dos laudos ou consequências das portas no código. Incidência real, quantidade de gravações, rubricas, bytes de TXT, resultado em 09/2026 e suíte inteira [nao verificado]. A comparação byte a byte com `7f73a7391` vem da A31. A identidade Git é [nao verificado]. `x_red_recorte.txt:1` · `x_laudo_a31.md:3` · `app/folha/export.py:1368` · `app/ponto/portas/celula.py:1374`

## 2. Peças do diff

Os números `−` são os inícios dos hunks no lado base do anexo. B1–B4 são os bloqueios A31. Uma baixa pertence à peça que muda o leitor, mesmo quando vários hunks a sustentam. `app/ponto/tests/test_contract_no_batida_date.py:415` · `app/ponto/tests/test_contract_no_batida_date.py:431`

| Peça e hunks | J, dependência e bloqueios |
|---|---|
| `chamados/juizes.py` −243, −814, −847, −901 | **1 J**, `_plantio_na_hora_do_slot`. −243 troca a prova por PK e acrescenta a seleção avulsa de candidatas. −814 troca a explicação do ramo. −847 mantém a vinculada sob recuperação. −901 decide a avulsa e acrescenta teto em `data_hora`. Depende da alimentação por PK e da paridade C6. **B3, B4.** `app/chamados/juizes.py:245` · `app/chamados/juizes.py:824` · `app/chamados/juizes.py:833` · `app/chamados/juizes.py:895` |
| `medir_ramo_slot_celula.py` −83, −102, −122, −157, −188, −197, −208 | **0 J. Só TSV.** −83 e −157 tratam a observação das janelas. Os outros cinco propagam o terceiro retorno até a coluna. O terceiro retorno já existia e pode ser publicado separadamente da migração P13. A releitura de vinculada visada pelo **B4** sobrevive no contexto do patch. `app/chamados/management/commands/medir_ramo_slot_celula.py:86` · `app/chamados/management/commands/medir_ramo_slot_celula.py:109` · `app/chamados/management/commands/medir_ramo_slot_celula.py:123` · `app/chamados/management/commands/medir_ramo_slot_celula.py:199` |
| `carga_pergunta_viva.py` −74, −121, −164 | **0 J.** Import e limites retiram D/D+1 da busca sem origem, preservando a busca das vinculadas pela origem. `todas=` serve à avulsa P13 em lote. Dependem do teste de paridade da alimentação real. **B3, B4.** `app/chamados/services/carga_pergunta_viva.py:74` · `app/chamados/services/carga_pergunta_viva.py:110` · `app/chamados/services/carga_pergunta_viva.py:152` |
| `escala/utils.py` −1628 | **0 J.** Âncora intermitente lê as batidas da carga. Sustenta a mesma foto de `reconciliar_grade` e seria necessária no Cartório que passasse a usar essa carga. **B2.** `app/escala/utils.py:1584` · `app/escala/utils.py:1639` |
| `emitir_furo_retroativo.py` −30, −67 e comando `supra_juiz.py` −66, −113 | **1 J cada**, os dois pisos em `Command.handle`. Cada par de hunks troca import e leitor. Independentes entre si, dependentes de adesão por primeira PK estrita. Entram na família **B2** pelo fallback compartilhado. `app/ponto/management/commands/emitir_furo_retroativo.py:33` · `app/ponto/management/commands/emitir_furo_retroativo.py:70` · `app/ponto/management/commands/supra_juiz.py:69` · `app/ponto/management/commands/supra_juiz.py:118` |
| `marcar_abandono_provisorio.py` −43 | **1 J.** Lê `aberto.data_turno`, conserva o limite de 72 horas pelo instante da entrada e, no mesmo hunk, passa a cortar os turnos. Independe das demais peças e dos quatro contraexemplos, mas altera a seleção e as datas de faltas provisórias. O segundo relógio de `hoje` já era da base. `app/ponto/management/commands/marcar_abandono_provisorio.py:24` · `app/ponto/management/commands/marcar_abandono_provisorio.py:46` · `app/ponto/management/commands/marcar_abandono_provisorio.py:72` |
| `reconciliar_grade.py` −34, −81, −110 | **1 J**, piso do comando. −34 ajusta imports. −81 migra universo e piso e encapsula a consulta de chamados. −110 alimenta a montagem com o histórico do plano. Depende de `adesao`, `turnos` e da âncora em `escala/utils.py`. Fecha a futura do comando na A29. **B2** é a mesma família, mas a grade que ainda vaza na A31 é a do Cartório. `app/ponto/management/commands/reconciliar_grade.py:83` · `app/ponto/management/commands/reconciliar_grade.py:103` · `app/ponto/management/commands/reconciliar_grade.py:130` |
| `adesao.py` −21 e `turnos.py` −3033, −3058 | **0 J próprios.** API do piso e passagem de `ate` ao juiz. Sustentam os quatro leitores de adesão. **B2**, inclusive a primeira PK faltante e o mapa recebido sem prova de origem. `app/ponto/services/adesao.py:28` · `app/ponto/turnos.py:3036` |
| `turnos.py` −3148, −3164, −3310, −3332, −3349, −3372 | **0 J.** `ids_da_carga`, cache de batidas, teto padrão da carga e recorte para a grade. Sustentam a montagem de `reconciliar_grade`. A janela e a alimentação de vínculos usadas pelo C6 precisam de prova própria antes de servir ao P13. **B2, B4.** `app/ponto/turnos.py:3149` · `app/ponto/turnos.py:3314` · `app/ponto/turnos.py:3352` · `app/ponto/turnos.py:3375` |
| `cartorio.py` −1033, −1096, −1268, −1407 | **1 J**, piso de `_julgar_colab_corpo`. Os três primeiros retiram a passagem do modelo. O último liga a autoridade de adesão. Precisa do corte comum aos demais leitores do ato. **B2.** `app/ponto/services/cartorio.py:1095` · `app/ponto/services/cartorio.py:1270` · `app/ponto/services/cartorio.py:1366` · `app/ponto/services/cartorio.py:1410` |
| `cartorio.py` −985, −1476, −1640, −1678, −1719 e `ponto/supra_juiz.py` −224, −302, −355, −443, −499 | **0 J. Só a expansão do D5 motiva esse conjunto.** Os hunks documentam e alteram o complemento, movem seus portões e insumos, extraem `efeito_do_piso`, religam a lavra e simplificam guardas da classificação. **B1.** Reverter em conjunto permite devolver a classificação à forma da base. `app/ponto/services/cartorio.py:987` · `app/ponto/services/cartorio.py:1473` · `app/ponto/services/cartorio.py:1634` · `app/ponto/services/cartorio.py:1683` · `app/ponto/supra_juiz.py:227` · `app/ponto/supra_juiz.py:412` · `app/ponto/supra_juiz.py:442` |
| Registro e selo do par-relâmpago | **1 J → P.** Esta é a peça pronta para certificação isolada. A data civil delimita o recorte da simulação. `par_completo` dá o dia usado para simular, agrupar e entregar a candidatura à lavra. O contador B1 continua incluindo a ocorrência civil. **Nenhum dos quatro bloqueios entra na peça.** `app/ponto/management/commands/detectar_par_relampago.py:178` · `app/ponto/management/commands/detectar_par_relampago.py:260` · `app/ponto/tests/test_contract_no_batida_date.py:286` · `app/ponto/tests/test_contract_no_batida_date.py:556` · `app/core/tests/test_medida_turno_do_par.py:221` |

## 3. D5 e a foto do Cartório

**O complemento D5 existe por contrato. A expansão da A31 é dispensável para trocar o leitor do dia.** Voltar o complemento à forma da base preserva o lote manual, inclusive para entregue, e a lavra ordinária continua escrevendo status no ato do veredito. O status já lavrado continua disponível a calendário, espelho e app. Para células ainda sem status, volta a decisão por carimbo nominal. Isso perde a recusa específica do nominal vencido, do cadastro que deixou de acusar e da pré-adoção vencida com hash igual. Também retira a recusa nova por protesto técnico residual em decisão humana. Quando a célula segue sem status, o D4 pode mostrar `sem_certidao` no ramo pertinente. A folha decide retenção por veredito e protestos. `app/docs/ADR/0002-celula-e-o-dia.md:69` · `app/ponto/services/cartorio.py:995` · `app/ponto/services/cartorio.py:1683` · `app/ponto/portas/celula.py:1179` · `app/ponto/status_dia.py:287` · `app/colaboradores/services/calendario.py:726` · `app/ponto/services/espelho.py:168` · `app/api/views.py:1455` · `app/folha/export.py:1428`

**Se mantiver a expansão**, o aceite `test_D5_prova_a_lavra_do_mesmo_ato_e_respeita_o_admin` deve tirar da **mesma autoridade da lavra**, com os mesmos insumos, a prova de validade técnica. Deve incluir a ponta efetiva, as lâmpadas, o fio, o teto, a cobertura e a precedência do ato, sem usar a ponta antiga como veto. Insuficiência de prova técnica dá fila. Uma decisão humana válida usa a resposta da porta para o veredito humano e conserva seu protesto técnico histórico. Comparar com a lavra disparada em outra cópia da célula é prova do teste. Em execução, o D5 faz zero chamadas a `classificar_dia`, zero relavras e, se autorizado, escreve só os dois campos de status. O teste precisa cruzar ponta antiga removida e ponta atual surgida, nominal e pré-adoção nos dois sentidos, cadastro com e sem fato, parciais e integral, entregue, dry/apply e repetição. Matar a aceitação de códigos extras ou ponta antiga como prova, e a aplicação do filtro técnico ao admin. `app/ponto/services/cartorio.py:833` · `app/ponto/services/cartorio.py:1683` · `app/ponto/services/cartorio.py:1730` · `app/ponto/portas/celula.py:1179` · `app/ponto/portas/celula.py:1267` · `app/ponto/tests/test_e3_status_lavrado.py:287` · `x_contrato_laco_a29.md:1`

**O menor corte coerente do B2 fica no corpo comum do Cartório.** Por passada, carregar uma vez o histórico apurável em `(timestamp, pk)` com `timestamp <= agora`. Usar dali a primeira PK e seu mapa **completo**, os turnos para encerramento, o recorte civil de `bs` para impressão e a grade, inclusive a âncora intermitente. A janela da grade pode recortar a apresentação. Ela não pode recortar o mapa usado para provar a primeira viva. Reutilizar a carga existente e renovar a alimentação em conjunto se uma passada intermediária produzir fato novo. São **cinco chamadores diretos de `julgar_colab`**, atendidos pelo mesmo corpo, sem exigir nova assinatura de nenhum deles. São **quatro chamadores de `data_de_adesao`** no delta inteiro. `app/ponto/services/cartorio.py:1112` · `app/ponto/services/cartorio.py:1147` · `app/ponto/services/cartorio.py:1204` · `app/ponto/services/cartorio.py:1325` · `app/ponto/management/commands/processar_cartorio.py:68` · `app/ponto/management/commands/lavrar_status_competencia.py:56` · `app/ponto/management/commands/celula_veredito_velho.py:172` · `app/escala/regua_defesa.py:690` · `app/ponto/services/cartorio.py:2487` · `app/ponto/management/commands/reconciliar_grade.py:103` · `app/ponto/management/commands/supra_juiz.py:118` · `app/ponto/management/commands/emitir_furo_retroativo.py:70`

**Sem viva, `None`. Com viva e primeira PK sem resposta, falha explícita antes de escrever aquele julgamento.** O dia de outra marca, o mínimo das datas e a data civil não provam o piso. O teste `test_cartorio_mesma_foto_inclusive_primeira_pk_obrigatoria` deve rodar pela porta inteira, com futura que mudaria a PK, marca no limite, mapa incompleto com segunda PK presente e âncora intermitente. Separar os mutantes que tiram o teto de cada leitor, reconsultam batidas e substituem a primeira PK. Na unidade, provar também a escolha real dos dias afetados pelo save e o callback com o mesmo relógio. Hoje a lista de dias do save vem de histórico sem corte, e o teste substitui essa seleção. Antes de pousar o piso, provar a folga já lavrada que manteria `concorde` com `sem_adesao:1` diferente, além do controle com fato novo. **Piso cortado sozinho deixa a mistura da A31.** `app/ponto/services/adesao.py:28` · `app/ponto/turnos.py:3114` · `app/ponto/turnos.py:3256` · `app/ponto/signals.py:120` · `app/ponto/services/cartorio.py:1463` · `app/ponto/services/cartorio.py:2433` · `app/ponto/tests/test_dia_da_batida_resto35a8.py:900` · `app/docs/LEIS.md:145`

## 4. P13 e TSV

Para o próximo recorte funcional do P13, limitar a migração ao **slot `hora`**. As janelas físicas carregam candidatas e o mesmo juiz confirma o dia por PK. Vinculada conserva a ordem por PK, avulsa usa `(timestamp, pk)`. C6 e avulso precisam da mesma alimentação canônica do histórico até o ato, com prova sem mapas injetados. Reaproveitar o `try` existente por tentativa de leitura. Vinculada indisponível segue para avulsa. Falha nova na avulsa ainda consulta a trilha pela via existente. Se a trilha também não prova, preservar a indisponibilidade na porta que já a trata, em vez de publicar uma negativa técnica por falta de leitura. Verificar também erro de consulta real sob o `atomic` do materializador, no qual a recuperação precisa de transação utilizável. A seleção bruta do plantio, `data_hora`, os demais ramos e suas decisões podem voltar à forma da base. `app/chamados/juizes.py:245` · `app/chamados/juizes.py:261` · `app/chamados/juizes.py:759` · `app/chamados/juizes.py:833` · `app/chamados/juizes.py:895` · `app/chamados/services/materializacao.py:2174` · `app/chamados/veredito_lavrado.py:263`

No materializador, capturar um instante na prova depois do plantio e reutilizá-lo para o carimbo. No Cartório, encaminhar o relógio que o ato já tem. Restringir o novo corte à prova por batida `hora` se passar `agora` ao juiz inteiro alterar vigência, ramo sem slot ou outro lastro. Para o TSV, basta projetar o terceiro retorno do próprio julgamento. A releitura do seletor e as consultas suplementares de vinculada que podem derrubar uma decisão já obtida saem da linha de prova. Candidata bruta disponível pode aparecer como diagnóstico, com fonte explícita. `app/chamados/juizes.py:382` · `app/chamados/juizes.py:753` · `app/chamados/juizes.py:1708` · `app/chamados/services/materializacao.py:2187` · `app/chamados/services/materializacao.py:2198` · `app/ponto/services/cartorio.py:1614` · `app/chamados/management/commands/medir_ramo_slot_celula.py:109` · `app/chamados/management/commands/medir_ramo_slot_celula.py:173`

Os aceites desse recorte são `test_P13_hora_mesma_PK_com_carga_avulso_e_materializador` e `test_P13_falha_avulsa_preserva_trilha_e_TSV`. Cobrir saída pareada em D+1 atribuída a D, isolada julgada em D+1, legado com dia no contexto, empate de instante, futura que mudaria o par e a borda inclusiva. Injetar falha de consulta e de mapa em cada tentativa, com e sem trilha, e testar as portas de gravação. No TSV, a PK aceita acompanha o ramo real mesmo quando a vinculada falha. No caso do anexo, `sim / slot_janela / 2`, com PK 1 retratada como sonda se publicada, e testemunha vazia quando o juiz responde sem prova. Mutantes específicos: data civil, desempate instável, teto removido só do mapa, carga que dá outro dia, exceção avulsa que corta trilha e sonda que substitui a testemunha ou derruba a linha. `app/chamados/tests/test_selo_batida_com_origem.py:99` · `app/chamados/tests/test_c6_p13_sem_banco.py:88` · `app/ponto/tests/test_dia_da_batida_resto35a8.py:423` · `app/ponto/tests/test_dia_da_batida_resto35a8.py:459`

## 5. Contrato da próxima volta e conferência dos laudos

- **Arquivo do próximo pouso parcial:** `app/ponto/tests/test_contract_no_batida_date.py`. Ficam a linha `J → P` do par-relâmpago e seu selo. Saem todos os hunks de produção, as seis remoções J correspondentes, os testes e dublês dessas peças e as alterações de censo em `app/core/tests/test_medida_turno_do_par.py`. O registro da A31 tem **42 J, 14 do motor e 28 fora**. A próxima volta fica em **49 → 48, 14 do motor e 34 fora**, com a célula vermelha. A baixa é reclassificação de um sítio, sem reivindicar uma migração operacional. `app/ponto/tests/test_contract_no_batida_date.py:286` · `app/ponto/tests/test_contract_no_batida_date.py:316` · `app/ponto/t

[truncado em 20000 de 26499 caracteres]

## 12/12 19:58 · sessao 24315ee2c542 · EMENDA-V3-1212-1950 · verificador · origem=Code

RESUMO: verde | proximo: registrar os ajustes de redacao e puxar a habilitacao petrea | onde: x_aval.txt:1 [nao verificado]

## DIVERGÊNCIA DE MÉRITO

**Nenhuma.** A frase sobre reprodução só em memória **define a prova para esse portão e reduz o alcance do texto anterior da LEI-AKITA 6**. A regra viva manda curar na hora todo bug provado no caminho da fatia, sem limitar a forma da prova. O próprio Ronald fez o recorte no aval das 19:50, com a expressão `corte Ronald`. A redação precisa atribuir a redução ao corte e circunscrevê-la à triagem de pouso. `x_aval.txt:1` · `x_proposta_texto.txt:2` · `CLAUDE.md:24` · `CLAUDE.md:199–203` [nao verificado]

**Produtor `[nao verificado]` bloqueia** quando a existência dele decide a classe do achado. Reprodução em memória só pode ir à fila por essa exceção quando a ausência de produtor nas portas pertinentes estiver demonstrada. Uma reprodução pela porta em banco de teste pode cumprir o critério, e dado real também pode demonstrar o bug. O RED, a bateria obrigatória e os demais motivos de bloqueio continuam valendo por si. A existência ou ausência de produtor para um caso concreto das cinco obras fica `[nao verificado]`. `x_aval.txt:1` · `CLAUDE.md:22–25` · `CLAUDE.md:150–154` · `app/docs/LEIS.md:159`

## DIVERGÊNCIA DE REDAÇÃO

| Item do laudo das 18:50 | Situação às 19:50 |
|---|---|
| **1. LEI-AKITA 6** | **Resolvida pelo corte.** O bug provado no caminho entra expressamente no bloqueio. Na gravação, explicitar que a fila exige ausência demonstrada de produtor e que produtor incerto cai em `duvida = bloqueia`. `x_laudo_confere_1850.md:5` · `x_aval.txt:1` · `CLAUDE.md:24–25` |
| **2. CODEX 5(b)** | **Resolvida.** O aval nomeia a fonte, exige conferência e motivo por achado e dá ao opus final a revisão da fila. A redação deve preservar o escopo do 5(e), a reconferência depois da cura e o destino quando o rito dispensa opus. `x_laudo_confere_1850.md:7` · `x_aval.txt:1` · `.claude/skills/cura-e-selos/SKILL.md:38–51` |
| **3. Entrega obrigatória e PRONTO** | **Resolvida.** Entrega contratada e PRONTO entram no bloqueio. A L-096 exige troca inteira onde aplicável. A L-114 dá à bateria pela regra o papel de certificado. A inteira verde segue como portão próprio. `x_laudo_confere_1850.md:9` · `x_aval.txt:1` · `app/docs/LEIS.md:116` · `app/docs/LEIS.md:159` · `.claude/skills/cura-e-selos/SKILL.md:44–45` |
| **4. ESMERIL e L-111** | **Resolvida.** Achado fora do marco segue o ESMERIL. Órfão deixado pela volta sai no mesmo commit, com zero chamador de produção provado, lapidação no sítio, retirada dos testes que o sustentavam e do pendente. A prova de zero chamador é própria da L-111. `x_laudo_confere_1850.md:11` · `x_aval.txt:1` · `.claude/skills/cura-e-selos/SKILL.md:14` · `.claude/skills/cura-e-selos/SKILL.md:23–28` · `app/docs/LEIS.md:139` |
| **5. L-099** | **Resolvida.** CADASTRO e BATIDA vão à lista do admin. Só saldo elegível de ESTRUTURA vira fatia da obra. Escrever `fatia k/N` fora do campo de identidade, como já manda o corte das 16:40. `x_laudo_confere_1850.md:13` · `x_aval.txt:1` · `app/docs/LEIS.md:124` · `app/docs/PROMPTS.md:3847` · `app/docs/RELATO.md:3858` |
| **6. Precedência do aval das 18:40** | **Deixou de se aplicar.** A RETIRA-1212-1851 retirou expressamente os avais das 18:40 e 18:45 sem execução. O das 19:50 substitui o das 18:50. O literal da RETIRA em `logs/` está `[nao verificado]`. `x_laudo_confere_1850.md:15` · `app/docs/PROMPTS.md:3857` · `app/docs/RELATO.md:3712–3713` · `x_aval.txt:1` |
| **7. Formato de saída** | **Continua em parte, como redação.** `proximo:` e `onde:` voltaram, e conferência de aval e opus final ganharam formatos próprios. Falta explicitar `vermelho` na verificação de obra quando outro portão reprova. O contrato vivo já prevê esse estado e o aval preserva os portões. `x_laudo_confere_1850.md:17` · `x_aval.txt:1` · `.claude/skills/codex-e-agentes/SKILL.md:61` |
| **8. “Só por N > 0” e classificação por caminho** | **Continua em parte, como redação.** Escrever “volta de cura **por achado**” e “pousa **com os demais portões satisfeitos**”. A ressalva expressa ao B3 preserva o uso de `mao_unica` no merge. Nomear esse uso junto do rito proporcional resolve o “só” sem mudar a porta. `x_laudo_confere_1850.md:19` · `x_aval.txt:1` · `bin/disjuntor.py:2383–2402` · `.claude/skills/paradas-e-avais/SKILL.md:20–34` |

## OBSERVAÇÃO

**Citações e alcance.** A LÁPIDE 73 existe. O item (1) da linha 817 institui a classificação por caminho. `CLAUDE.md:158–162` contém também a frase antiga sobre bloqueio de mão única e pouso de mão dupla, que a emenda substitui. `bin/mao_unica.py::mao_unica` existe e continua sendo a fonte da classe por caminho. O aval das 19:50 incorpora os pontos da proposta e acrescenta o recorte da prova de produção. O anexo `x_proposta_texto.txt` permite conferir o conteúdo incorporado. A igualdade com o arquivo em `logs/` e o literal do V3 nesse diretório ficam `[nao verificado]`. `x_aval.txt:1` · `x_aval_1850_substituido.txt:1` · `x_proposta_texto.txt:1–2` · `app/docs/LAPIDES.md:807–819` · `app/docs/CORTES.md:646` · `bin/mao_unica.py:220–237`

**O que muda na regra.** Os quatro danos materiais coincidem com o PRINCÍPIO antigo. Julgar o bloqueio por achado, incluir a regressão criada pela volta e aplicar `duvida = bloqueia` são mudanças expressas de rito. L-096, L-114, L-111, ESMERIL e L-099 dão os limites e destinos já escritos. DINHEIRO 1 e 2 valem pela skill, incluindo ESPELHO-ONLINE e a distinção entre exportada guardada e fora da guarda. PARADA 2–4, LAÇO, inteira verde e B3 mantêm suas condições próprias. O corte autoriza mudar a conduta e manda corrigir e registrar redação antes da execução. `x_aval.txt:1` · `CLAUDE.md:158–166` · `CLAUDE.md:181–218` · `app/docs/LEIS.md:116` · `app/docs/LEIS.md:124` · `app/docs/LEIS.md:139–140` · `app/docs/LEIS.md:159–161` · `.claude/skills/dinheiro-e-exportacao/SKILL.md:20–39`

### Quem lê `RESUMO`

- **`grava_confere`.** A conferência conserva `RESUMO: verde` ou `RESUMO: vermelho` na primeira linha. O código também reconhece `confere` e só grava verde com prova da chamada real pelo wrapper e hash da resposta. `achado` ou `bloqueia 0` na primeira linha da conferência resultam em `rc=1`. `bin/disjuntor.py:3314` · `bin/disjuntor.py:3564–3574` · `bin/disjuntor.py:3597–3618`
- **Colheita.** Com `N=0` e `M>0`, usar `RESUMO: achado | bloqueia 0 | fila M | proximo: ... | onde: ...`. `achado` faz a sessão abrir o corpo, conferir e registrar os destinos. Com outro portão vermelho, usar `RESUMO: vermelho | bloqueia 0 | fila M | proximo: ... | onde: ...` quando houver zero bloqueio por achado. Nomear o portão no corpo e indicar o próximo passo no cabeçalho. A linha continua legível pelos leitores identificados. Outros leitores ficam `[nao verificado]`. `.claude/skills/codex-e-agentes/SKILL.md:61` · `.claude/skills/relato-e-pendentes/SKILL.md:28–38` · `x_aval.txt:1`
- **LAÇO.** Compara o arquivo em `onde:` e a contagem de bloqueios da mesma obra. Dois zeros comprovados com o mesmo arquivo satisfazem o literal “não tiver caído”. Sem prova de arquivo ou contagem, esse ramo fica `[nao verificado]`. A repetição dos mesmos testes vermelhos em duas inteiras é gatilho independente. Exigir `N>0` para o LAÇO mudaria o corte vigente. `CLAUDE.md:204–213` [nao verificado]
- **B3.** O handback do opus final começa com `APROVADO` ou `REPROVADO`. Se começar com `RESUMO`, o leitor ignora o veredito. O B3 conta uma reprovação final ou três **voltas Codex triadas como procedentes**, conforme a triagem existente. `N` e `M` não são esse contador. A liberação segue o rito próprio, inclusive `ERRO-BOBO` do opus independente na árvore aprovada quando couber. No merge, mão dupla recebe aviso e mão única passa pela decisão do B3. `bin/disjuntor.py:151–154` · `bin/disjuntor.py:688–711` · `bin/disjuntor.py:772–788` · `bin/disjuntor.py:1563–1566` · `bin/disjuntor.py:1843–1853` · `bin/disjuntor.py:2383–2402` · `.claude/skills/paradas-e-avais/SKILL.md:20–34`

### Texto proposto para gravar

**(a) `CLAUDE.md`, PRINCÍPIO 7b.** Substituir o trecho de bloqueio e manter a definição da classificação por caminho e os parágrafos FICA e PROPORCIONAL. `CLAUDE.md:158–166` · `x_aval.txt:1` · `bin/disjuntor.py:2383–2402`

> PRINCIPIO (SIMPLIFICA-V3-2211-1726, emendado pelo corte Ronald EMENDA-V3-1212-1950; historia: LAPIDES.md#lap-73). A CLASSIFICACAO PADRAO por caminho rege o rito proporcional e a aplicacao do B3 no merge. Bloqueia o achado que grava dinheiro errado, mexe em competencia exportada, corrompe ou mistura dado em silencio, nao tem volta, e a regressao criada pela volta. Bloqueiam tambem bug provado no caminho da fatia e entrega obrigatoria ou PRONTO da fatia faltante (L-096 e L-114 quando couberem). Para este portao, o corte define a prova da LEI-AKITA 6: reproducao por porta de producao ou dado real. Reproducao so em memoria, com ausencia de produtor nas portas pertinentes demonstrada, segue o destino do saldo. Duvida bloqueia. L-111, ESMERIL e L-099 regem o destino. So saldo elegivel de ESTRUTURA vira fatia da obra. Satisfeitos os portoes, a obra pousa com a lista do que falta. A rede e `bin/deploy.sh` + `git revert`.

**(b) `cura-e-selos`, CODEX 5(b).** Substituir só o inciso (b). `.claude/skills/cura-e-selos/SKILL.md:41–48` · `.claude/skills/cura-e-selos/SKILL.md:23–28` · `x_aval.txt:1` · `app/docs/PROMPTS.md:3847`

> (b) A sessao confere cada achado no escopo do (e), aplica o PRINCIPIO e registra classe, motivo e arquivo:linha. Bloqueio confirmado volta para cura e nova verificacao. Registre no mesmo ato os itens de fila com seu destino e anexe a resposta e a triagem ao opus final, quando exigido. O opus pode devolver item de fila a bloqueio. Sem opus, a sessao registra a lista. `fatia k/N` fica fora da identidade canonica. Por achado, abra nova volta de cura so com N > 0. PARADA 2–4, LACO, inteira verde e B3 valem nos proprios termos. [nao verificado]

**(c) `.claude/agents/verificador.md`.** Acrescentar à instrução de saída. `.claude/agents/verificador.md:8–11` · `.claude/agents/verificador.md:17–22` · `x_aval.txt:1`

> Aplique o PRINCIPIO 7b a cada achado. Registre classe, prova, arquivo:linha e destino. Quando o produtor decidir a classe, cite a porta, o dado ou a prova de ausencia. Produtor incerto: `[nao verificado]`, bloqueia. Confira DINHEIRO 1 e 2 pela skill `dinheiro-e-exportacao`. Na leitura final, revise a fila anexada e diga quais itens voltam a bloqueio. Primeira linha do handback: APROVADO ou REPROVADO. A triagem fica no corpo e os selos B3 e APROVA-DIFF seguem o rito proprio.

**(d) `codex-e-agentes`, CODEX-FECHA-A-VOLTA-VIVA.** Completar o contrato existente aqui. O 5(b) e a colheita remetem a esta fonte. `.claude/skills/codex-e-agentes/SKILL.md:61` · `.claude/skills/relato-e-pendentes/SKILL.md:33–38` · `x_aval.txt:1`

> Na verificacao de obra, a primeira linha do `r.md` usa um destes estados: `verde | fila 0`, `achado | bloqueia 0 | fila M` para M > 0 sem portao vermelho, `bloqueia N | fila M` para N > 0, ou `vermelho | bloqueia N | fila M` quando outro portao reprova. Anteponha `RESUMO: ` e feche com ` | proximo: <passo> | onde: arquivo:linha`. N conta bloqueios por achado e M conta itens de fila. A conferencia de aval conserva `verde|vermelho`. O opus final conserva `APROVADO|REPROVADO` na primeira linha. A colheita abre o corpo em achado, bloqueia, vermelho ou decisao de lei, `!` ou pouso. [nao verificado]

**(e) `app/docs/LAPIDES.md`, LÁPIDE 73.** Acrescentar sob o registro do V3. `app/docs/LAPIDES.md:817–819` · `CLAUDE.md:159–162` · `x_aval.txt:1`

> **Item (1) do V3, texto anterior à EMENDA-V3-1212-1950:** CLASSIFICACAO PADRAO -- diff que toca `ponto/`, `folha/`, fechamento, celula, export ou holerite e MAO UNICA, mao dupla so fora desses caminhos.

Arquivar junto, em citação literal, as duas frases antigas de bloqueio e pouso de `CLAUDE.md:159–160`. Elas também são substituídas pela emenda. `x_aval.txt:1` · `CLAUDE.md:304–307` [nao verificado]

### Selo, autoria e vigência

- **Selo.** Atualizar `bin/tests/claude_md_linhas.ref` no mesmo commit. Com o identificador novo da redação proposta, acrescentá-lo também a `bin/tests/claude_md_regras.ref`. O selo `bin/tests/test_claude_md_regras_preservadas.sh` prova a preservação do texto congelado. Um caso que morde a emenda é retirar `Duvida bloqueia` com a referência da emenda mantida e exigir vermelho. Para provar a triagem, usar o mesmo achado em memória em duas voltas: ausência de produtor demonstrada dá `achado | bloqueia 0 | fila 1`, produtor `[nao verificado]` dá `bloqueia 1`. O mutante que manda ambos à fila deve falhar. A escolha do arquivo do caso funcional fica para a execução. Execução dos selos `[nao verificado]`. `bin/tests/test_claude_md_regras_preservadas.sh:8–12` · `bin/tests/test_claude_md_regras_preservadas.sh:116–138` · `bin/tests/test_claude_md_regras_preservadas.sh:197–205` · `app/docs/LEIS.md:72` · `x_aval.txt:1`
- **Quem constrói.** O Codex constrói `CLAUDE.md`, as duas skills e `.claude/agents/verificador.md` depois do pouso da habilitação pétrea. As duas referências são `bin/` comum e cabem ao Codex. Se o selo funcional nomear um item entregue da lista fechada, segue o rito pétreo, inclusive se for misto. A sessão integra a LÁPIDE 73 e os registros em `app/docs/` no mesmo marco e faz o pouso próprio do instrumento. O opus final independente confere o diff completo e grava `APROVA-DIFF EMENDA-V3-1212-1950 guardado=<sha256>` no laudo da obra. O ajuste em `bin/tests/` aciona a cobrança mecânica no merge, com digest do diff inteiro fora de `app/docs/`. `CLAUDE.md:269–275` · `CLAUDE.md:285–297` · `bin/codex_pergunta.sh:279–302` · `.claude/skills/raias-e-pouso/SKILL.md:46–55` · `.claude/agents/verificador.md:8` · `bin/disjuntor.py:2471–2483` · `bin/disjuntor.py:2532–2567`
- **Quando vale.** A cláusula de autoria já vale. A cópia registra o pouso do texto às 16:20 e ainda traz a recusa do wrapper para `CLAUDE.md` e `.claude/`. A habilitação fica para depois do comboio e só vale após o próprio pouso. Seu pouso posterior está `[nao verificado]`. Obras pétreas abertas antes das 09:50 seguem com opus construtor. `bin/deploy.sh`, `bin/raspar_publico.py`, seus selos exclusivos e `.git*` também ficam com o opus. `CLAUDE.md:289–299` · `app/docs/BACKLOG.md:3308` · `app/docs/RELATO.md:3905` · `bin/codex_pergunta.sh:279–290`
- **As cinco obras.** Minha leitura de implantação é julgar INTERVALO, DIA, SAÍDA, FOLHA e PAR pela emenda **na primeira volta de cada uma após o pouso próprio do instrumento**. O aval dá o corte e manda conferir antes de executar. A expressão “na próxima volta” está no PRONTO do pacote, e o texto não traz vigência antecipada como a que foi registrada no FATIA-NO-NOME. Antes do pouso, as obras andam pelos portões vigentes e pelos seus cortes próprios. A próxima volta efetiva e os laudos das cinco estão `[nao verificado]`. `x_aval.txt:1` · `CLAUDE.md:31–32` · `.claude/skills/raias-e-pouso/SKILL.md:41–49` · `app/docs/RELATO.md:3682–3684` · `app/docs/RELATO.md:3858`

## 12/12 19:56 · sessao 0ab3d4a8ce79 · TRIAGEM-TOPO-1212-1951 · verificador · origem=Code

RESUMO: verde | bloqueia 0 | proximo: aplicar os 10 sufixos e registrar 10/21/8 | onde: x_aval.txt:1 [nao verificado]

**MÉRITO · 0 impedimentos**

- O aval contém exatamente os 11 IDs `MARCAR` da triagem de 18:20 menos `ca4e11049b`. A recontagem dá **10 a marcar, 21 que ficam sem marca e 8 fora**, num total de 39 IDs distintos. A conferência de 18:26 registrou um único impedimento, a medição do PRONTO em `ca4e11049b`. O novo aval deixa essa pergunta em aberto. x_aval.txt:1, x_r_1820.md:27–103, x_r_1826.md:1–5, x_linhas_vivas.txt:29.
- Os dez motivos e todos os endereços coincidem com as respectivas colunas da triagem. As dez linhas do recorte estão sem `RESPONDIDA por`. Os prefixos SHA‑1 das linhas inteiras da cópia conferem com os IDs do recorte atual e da tabela anterior. A comparação byte a byte com o recorte anterior e a unicidade no RELATO vivo inteiro ficam [nao verificado]. x_marcas_propostas.txt:1–10, x_r_1820.md:27–103, x_r_1826.md:11–21, x_linhas_vivas.txt:1–32.

**REDAÇÃO · 0 correções nos sufixos**

- As coordenadas da tabela anterior são históricas. Para registrar a execução, valem as coordenadas do recorte atual, como `RELATO.md:127` para `b68aa19a98` e `RELATO.md:8639` para `365ca4a49a`. x_r_1826.md:11, x_r_1826.md:21, x_linhas_vivas.txt:1, x_linhas_vivas.txt:31, x_marcas_propostas.txt:1, x_marcas_propostas.txt:10.

**OBSERVAÇÕES · leitores da cópia**

- **B3 e trava armada.** Os dez sufixos produzem zero liberações ou rearmes diretos. O B3 exige `RESPONDIDA por` no início, reconhece a pergunta respondida e, na soltura por resposta, exige aprovação posterior e prova da árvore. A regravação do RELATO também atualiza o `mtime` que o B3 usa para avaliar uma linha `DESENHO` independente na janela. A cópia tem uma linha desse tipo. O estado das travas no vivo e o efeito efetivo dessa regravação ficam [nao verificado]. app/docs/RELATO.md:2, bin/disjuntor.py:1086, bin/disjuntor.py:1128–1139, bin/disjuntor.py:1186–1192, bin/disjuntor.py:1244, bin/disjuntor.py:1886–1903, bin/disjuntor.py:1979–2009.
- **Despacho.** `16eb2efd75` é a única marca que pode retirar um motivo de estacionamento entre os dez. O hook ignora a `lei:` com o sufixo se a obra estiver no universo consultado. Na cópia, a célula está `CONGELADO`, fora da lista andável do despacho. O B3 continua lendo a `lei:` como aberta. O censo `1ee4b20504` já fica fora da faixa e da primeira linha útil, e o sufixo quebra seu literal. O alarme e `rc_sem_colher` consultam esses mesmos leitores. O handoff ainda lista por prefixo e consulta o hook para o veredito. O vigia de disco procura `DISCO-VIGIA`. x_r_1826.md:15–17, app/docs/BACKLOG.md:3315, bin/hook_stop_fila1.py:288–308, bin/hook_stop_fila1.py:910–922, bin/hook_stop_fila1.py:950–962, bin/hook_stop_fila1.py:1755–1777, bin/disjuntor.py:1062–1063, bin/alarme_sessao_ociosa.py:145–147, bin/rc_sem_colher.py:805–820, bin/handoff_sessao.sh:113–147, bin/disco_estado.py:378.

## 12/12 19:55 · sessao d028fb86e574 · SAIDA-NOTURNA-NO-DIA-CERTO · construtor · origem=Code

RESUMO: verde | proximo: Code rodar os REDs Django e certificar os 16 mutantes | onde: app/chamados/services/competencia_trancada.py:192

- `competencia_trancada.py` agora decide em `_tem_trabalho` se a tranca tem encerramentos ou respostas para o DP. `encerrar` e `disparar_no_ato` usam essa decisão. `acoes` continua contando só encerramentos. A segunda passada reaproveita a Pauta viva pela chave existente. [Contagem e decisão](/home/ronald/wt-codex-saida-noturna-no-dia-certo-180238/app/chamados/services/competencia_trancada.py:188) · [Escritor da Pauta](/home/ronald/wt-codex-saida-noturna-no-dia-certo-180238/app/chamados/services/competencia_trancada.py:250) · [Gancho](/home/ronald/wt-codex-saida-noturna-no-dia-certo-180238/app/chamados/services/competencia_trancada.py:314)
- `test_a27_recusa_com_dono.py` ganhou os casos Django pelo ato de trancar e pelo comando `--apply`. Ambos exigem disputa aberta, `acoes=0`, `aplicadas=0` e uma Pauta viva com o PK da resposta após duas passadas. O caso do comando cobre também dry, competência sem tranca e aplicação com encerramento. [RED do ato](/home/ronald/wt-codex-saida-noturna-no-dia-certo-180238/app/chamados/tests/test_a27_recusa_com_dono.py:766) · [RED do comando](/home/ronald/wt-codex-saida-noturna-no-dia-certo-180238/app/chamados/tests/test_a27_recusa_com_dono.py:807) [nao verificado]
- `test_saida_noturna_c35_sem_banco.py` cobre os dois caminhos em memória, o retorno `nada` sem resposta a decidir e a conversa pronta de 24/10 diante da colisão datada de 28/10. O caso de 24/10 exige que `medir` omita a disputa e que `fechar` recuse o fecho. [Colisão de 28/10](/home/ronald/wt-codex-saida-noturna-no-dia-certo-180238/app/chamados/tests/test_saida_noturna_c35_sem_banco.py:62) · [RED da conversa de 24/10](/home/ronald/wt-codex-saida-noturna-no-dia-certo-180238/app/chamados/tests/test_saida_noturna_c35_sem_banco.py:170)

Na base c36, o RED de aplicação encontrou **zero Pautas** e o RED do gancho recebeu **`nada`**. Na árvore curada, **18 testes em memória passaram**. Os 16 patches passaram individualmente no `git apply --check -p1` a partir da raiz da cópia e cada alteração provocou a falha esperada em memória. [RED de aplicação](/home/ronald/wt-codex-saida-noturna-no-dia-certo-180238/app/chamados/tests/test_saida_noturna_c35_sem_banco.py:192) · [RED do gancho](/home/ronald/wt-codex-saida-noturna-no-dia-certo-180238/app/chamados/tests/test_saida_noturna_c35_sem_banco.py:212) · [Patches](/home/ronald/wt-codex-saida-noturna-no-dia-certo-180238/app/mutantes_37) [nao verificado]

| Mutante | Alteração | Teste que falhou em memória | [nao verificado]
|---|---|---|
| M1, M2, M3 | M1 ignora a irmã no fecho. M2 barra o fecho pela irmã datada dentro da janela. M3 ignora a guarda na medição. | [`test_RED_tranca_rele_a_irma_fora_e_mede_so_o_que_fecha`](/home/ronald/wt-codex-saida-noturna-no-dia-certo-180238/app/chamados/tests/test_saida_noturna_c35_sem_banco.py:132) |
| M4 | Grava a ocorrência do upload apesar da recusa do fecho. | [`test_RED_recibo_da_foto_exige_fecho_efetivo_com_irma_pronta`](/home/ronald/wt-codex-saida-noturna-no-dia-certo-180238/app/chamados/tests/test_cef_c1_sem_banco.py:298) |
| M5, M6, M7 | M5 volta ao dia da célula para batida sem par. M6 exige lâmpada para o texto nominal. M7 põe a saída diurna no dia seguinte. | [`test_RED_texto_da_ponta_usa_geometria_sem_exigir_lampada`](/home/ronald/wt-codex-saida-noturna-no-dia-certo-180238/app/ponto/tests/test_atela_pergunta_sem_par.py:584) |
| M8 | Usa a ponta nominal como prova de plantio da batida sem par. | [`test_RED_c10_B2_exclusao_do_destino_nao_muda_a_prova_de_plantio`](/home/ronald/wt-codex-saida-noturna-no-dia-certo-180238/app/ponto/tests/test_atela_pergunta_sem_par.py:559) |
| M9, M10, M11, M12 | M9 exclui conversas das prontas que seguram. M10 exclui datas nulas. M11 combina as duas exclusões. M12 usa o dia civil da conversa como dia de turno. | [`test_RED_tranca_so_libera_a_irma_datada_dentro_da_janela`](/home/ronald/wt-codex-saida-noturna-no-dia-certo-180238/app/chamados/tests/test_saida_noturna_c35_sem_banco.py:146) |
| M13, M15 | M13 faz `encerrar` sair com `acoes=0`. M15 soma `decidir_pelo_dp` em `acoes`. | [`test_RED_apply_encaminha_resposta_ao_dp_sem_encerrar`](/home/ronald/wt-codex-saida-noturna-no-dia-certo-180238/app/chamados/tests/test_saida_noturna_c35_sem_banco.py:183) |
| M14 | Faz o gancho devolver `nada` com `acoes=0`. | [`test_RED_ato_encaminha_resposta_ao_dp_sem_encerrar`](/home/ronald/wt-codex-saida-noturna-no-dia-certo-180238/app/chamados/tests/test_saida_noturna_c35_sem_banco.py:204) |
| M16 | Libera a conversa pronta cujo dia civil é anterior à janela. | [`test_RED_conversa_pronta_com_dia_civil_anterior_segue_segurando_a_disputa`](/home/ronald/wt-codex-saida-noturna-no-dia-certo-180238/app/chamados/tests/test_saida_noturna_c35_sem_banco.py:170) |

**[nao verificado]** Execução dos REDs em Django/PostgreSQL, suite, ocorrência do cenário em produção e certificação pelo Code e pelo Opus. Os rótulos abaixo foram conferidos no código. [Casos Django da c37](/home/ronald/wt-codex-saida-noturna-no-dia-certo-180238/app/chamados/tests/test_a27_recusa_com_dono.py:766) · [Contratos da tranca](/home/ronald/wt-codex-saida-noturna-no-dia-certo-180238/app/chamados/tests/test_competencia_trancada.py:24) [nao verificado]

Em `app/`, no ambiente Django de teste: [nao verificado]

```bash
PYTHONDONTWRITEBYTECODE=1 python3 manage.py test \
  chamados.tests.test_a27_recusa_com_dono.SaidaNoturnaDiaCertoTest \
  chamados.tests.test_competencia_trancada.CompetenciaTrancadaTest \
  chamados.tests.test_saida_noturna_c35_sem_banco \
  chamados.tests.test_cef_c1_sem_banco.UploadTest.test_RED_recibo_da_foto_exige_fecho_efetivo_com_irma_pronta \
  ponto.tests.test_atela_pergunta_sem_par.MarcoProjetadoTest
```

```text
Encaminha ao DP respostas da tranca sem encerramentos

Faz o gancho e a aplicação consultarem a mesma decisão de trabalho
e conserva a contagem de encerramentos em acoes.
Exige uma Pauta viva com o PK da resposta nas duas passadas e cobre
a conversa pronta com dia civil anterior à janela.

OBRA: SAIDA-NOTURNA-NO-DIA-CERTO
LEI-AKITA: origem=app/chamados/services/competencia_trancada.py:192, testemunha=app/chamados/tests/test_a27_recusa_com_dono.py:766 e :807, RED=app/chamados/tests/test_saida_noturna_c35_sem_banco.py:183 e :204, quem-mais-le=app/chamados/services/competencia_trancada.py:196 e :314, juizes novos=0, padrao=Single Source of Truth
```

## 12/12 19:52 · sessao 7d9d0c22859b · HOOK-STOP-9G-1012-1335 · leitura · origem=Code

RESUMO: vermelho | bloqueia 2 | proximo: CONTINUAR: corrigir texto e censo, registrar a pergunta de 2N e repetir a pré-verificação | onde: bin/disjuntor.py:500, bin/orcamento_contexto.py:108

## 1. Decisão do laço

**DECIDIDO PELA LEI, PARADA 3(c): CONTINUAR | contestavel.** A contagem ficou em dois nas pré-verificações da v12, v13 e v14, com `bin/orcamento_contexto.py` em comum. O laço da v12 já reduziu a volta à trilha, ao texto e à prova da leitura existente. O da v13 manteve essa redução. A v14 fechou a prova do pedido e da recusa com seek positivo e a prova do detalhe do aviso. O Code confere a decisão e registra uma linha no RELATO antes de abrir outro construtor. A decisão autoriza a volta textual. O enquadramento de `2N` ainda segura o pouso. `CLAUDE.md:167–172,196–218` `x_decisao_laco_v12.md:3,20–26` `x_decisao_laco_v13.md:3,9–10` `x_laudo_preverif_v14.md:1,7–13` `x_mutantes.txt:8–10`

| Item | O que segura e por qual texto |
|---|---|
| **v14.1 — agentes** | A docstring promete diagnóstico gravado e passagem na guarda. A função tenta apendar o aviso pela porta que contém falhas de escrita. O `None` elimina o impedimento **por agente** e deixa o B1 sem candidato a `TaskStop`. DIFF/apply ainda pode impedir o `/clear` antes da consulta a agentes. A descrição fiel e o motivo enviado à trilha são exigidos pelo Corrigido 2 e pela LEI-AKITA 5, 8 e 9. `x_aval_corrigido.txt:5` `CLAUDE.md:22–32` `bin/disjuntor.py:220–231,494–524` `bin/hook_stop_fila1.py:1275–1285,1715–1719` |
| **v14.1 — `_ler_cauda`** | A docstring promete `None` depois de descartar uma primeira linha inteira. O helper devolve registros e o indicador de recorte. O chamador recusa `clear` recortado e ainda pode calcular `compact` pelo marco e primeiro turno elegível retidos. `compact_dentro=120000` é a contraprova no selo. A promessa textual segura pelo Corrigido 3 e pela LEI-AKITA 8. `x_aval_corrigido.txt:6` `CLAUDE.md:27–32` `bin/orcamento_contexto.py:116–120,322–327,370–382` `bin/tests/test_disjuntor_agentes_em_fluxo.sh:64,157–159` `x_green.txt:5` |
| **v14.1 — censo** | `_prova_arquivo` consulta a trilha por metadados para excluí-la como prova de `ESPERANDO`. Os novos avisos podem criar o arquivo. A LEI-AKITA 5 e o selo de conduta exigem o censo no corpo do commit. A omissão segura junto com as docstrings. `CLAUDE.md:22–23,58–66` `bin/disjuntor.py:220–231,509–516` `bin/hook_stop_fila1.py:795–814` `x_msg_commit.txt:32` |
| **Lista do que falta** | Descarte de um marco inteiro na borda, perda de resposta no EOF exato, mutante que ordena IDs e lacuna do selo para leitura curta com seek positivo vão ao opus com a triagem. A Pétrea dá ao opus final a decisão sobre fila ou bloqueio. Os demais leitores do Stop seguem o 1615. Abaixo de 100 MB no Stop real, a fatia vai ao BACKLOG. Acima, a cura segue nesta obra. Medição e classificação efetiva [nao verificado]. `x_decisao_laco_v13.md:16` `x_laudo_preverif_v14.md:4–7` `x_aval_hook_9g_retoma_1212_1615.txt:1` `.claude/skills/cura-e-selos/SKILL.md:38–51` `CLAUDE.md:285–294` |

## 2. O que a lei escrita decide sobre `2N`

O MANTIDO exige **“ler so a cauda”** nos dois leitores **“pelo padrao”** indicado, com a janela de `_CAUDA_BYTES`, e diz **“proibido [...] teto novo”**. O Corrigido 2 pede `None` com motivo quando falta prova do prefixo. O Corrigido 3 exige prova na cauda para o piso e preserva a semeadura integral. O Corrigido 4 mantém a régua do selo em 49.152 KiB. O padrão identificável na cópia usa `seek` calculado de `_CAUDA_BYTES` seguido de `read()` até EOF. Frente à base do diff, `2N` introduz um limite no pedido ao `read` e uma recusa quando o bloco enche. A janela devolvida continua em `N = 4 MiB`. `x_aval_corrigido.txt:3,5–7` `x_diff_inteiro_v14.patch:5` `bin/orcamento_contexto.py:65,103–113,153–163`

A LEI-AKITA 9 e a L-004 mandam aplicar a vedação literalmente. A PARADA 3(b) trata o escopo vindo de `aval Ronald` como hipótese a conferir. O laço da v12 adotou a leitura de que o limite derivado cabe na janela, registrando a ressalva para pouso. O da v13 manteve o executável e a ressalva. O 1032 trata dos três selos por teto e da prova integral no SHA de pouso. O 1615 retira o 1540, remete à posição 3 do 1032 e trata dos outros leitores e do efeito real. A L-105 decide o pouso próprio e a L-117 disciplina a lacuna de lei. Esses textos deixam em aberto se a vedação abrange também o pedido derivado e sua recusa. `CLAUDE.md:29–32,186–218` `app/docs/LEIS.md:62,133,140` `x_decisao_laco_v12.md:20,26` `x_decisao_laco_v13.md:3,9,20` `x_aval_hook_9g_destrava_1212_1032.txt:1` `x_aval_hook_9g_retoma_1212_1540.txt:1` `x_aval_hook_9g_retoma_1212_1615.txt:1`

**Pergunta que sobra para o topo do RELATO.** O “teto novo” do MANTIDO abrange o único pedido de `8 MiB` ao `read` e sua recusa ao encher, inclusive no EOF exato, quando o helper usa a janela existente de `4 MiB` e devolve no máximo esses `4 MiB`? `x_aval_corrigido.txt:3` `CLAUDE.md:186–218` `bin/orcamento_contexto.py:65,103–113`

| Opção | Custo |
|---|---|
| **O pedido derivado cabe no aval.** | Preserva os appends aceitos, os cruzamentos de janela e o selo atual. Aceita-se a perda conservadora de resposta quando o bloco enche, inclusive com EOF exato. No maior sucesso, os comprimentos do bloco e da fatia somam `12 MiB − 1 byte`. É a soma do conteúdo desses dois objetos. O RSS do processo inclui também a decodificação, as linhas e, no piso, os objetos JSON. `bin/orcamento_contexto.py:65,103–120,304–327` `bin/tests/test_disjuntor_agentes_em_fluxo.sh:235–309` `x_green.txt:6` |
| **A vedação alcança o pedido derivado e sua recusa.** | A v14 fica fora da condição literal de pouso, mesmo com texto e selo fiéis. A perda imediata é o pouso desta candidata. Trocar por `read(N)` tem custo semântico demonstrável, de modo que essa troca exige resolver quais respostas o contrato aceita perder. `CLAUDE.md:29–32,210–218` `x_aval_corrigido.txt:3,5–6` `bin/orcamento_contexto.py:103–113` `bin/tests/test_disjuntor_agentes_em_fluxo.sh:240–251` |

**Comparação com um único `read(N)` após o mesmo seek, por inspeção.** Se aceitar `m == N`, os appends pequenos de `cresce_no_id` e `piso_cresce` continuam chegando completos porque cabem no pedido. Já em `cruza_agentes` e `cruza_clear`, havia `N` bytes no `tell` e entraram dois. O `read(N)` pararia no offset `N` e conservaria início zero, permitindo `a2222222` e piso `9`, onde a v14 devolve `None`. Em `cruza_compact`, o seek é `14` e entram quatro bytes. Com `read(N)`, a fatia ainda começa em `14` e o marco sobrevive ao descarte da primeira linha, dando piso `9`. A v14 devolve a fatia que começa em `18`, perde esse marco e dá `None`. Aceitar bloco cheio reabre a classe fechada na v12, a de decidir com evidência que já saiu da cauda. Se recusar `m == N`, recusa também arquivos estáveis de tamanho `N` e caudas estáveis de arquivos maiores que `N`. Isso perde pisos que a v14 consegue provar. O laço anterior analisou `read(tam - ini)`, que ainda cortaria os dois appends pequenos antes de completarem o ID e o segundo marco. Execução da alternativa `read(N)` [nao verificado]. `x_decisao_laco_v12.md:9,28` `bin/orcamento_contexto.py:103–120,370–382` `bin/disjuntor.py:506–524` `bin/tests/test_disjuntor_agentes_em_fluxo.sh:235–251` `x_green.txt:6`

## 3. Menor diff textual e mensagem para colar

O mínimo para fechar o bloqueio 1 troca as duas docstrings e a mensagem. A seção seguinte traz as demais trocas de texto para fechar a classe na mesma volta. O bloqueio 2 depende da resposta de escopo acima. `x_laudo_preverif_v14.md:7–13` `CLAUDE.md:22–32,58–66`

**`agentes_sem_entrega`** `bin/disjuntor.py:220–231,494–524` `bin/hook_stop_fila1.py:1275–1285,1715–1719`

```python
    """Devolve os IDs com marca de lancamento e sem marca de fim, ou None.

    Usa a fatia de le_cauda. Se a fatia comeca depois do byte zero ou
    se falha a obtencao da cauda, devolve None e tenta registrar o
    motivo pela trilha existente.

    Com a fatia aceita desde o byte zero, aplica as regex de lancamento
    e fim ao texto. Devolve os IDs pela primeira ocorrencia, sem
    duplicatas, ou [] se nenhum ID corresponder.

    Com None, a guarda de /clear fica sem impedimento por agente e o
    recado B1 fica sem candidato a TaskStop. A guarda verifica DIFF/apply
    antes de consultar os agentes.
    """
```

**`_ler_cauda`** `bin/orcamento_contexto.py:103–120,304–327,370–382`

```python
    """Devolve (registros, recortado) para piso_do_ciclo no hook.

    Usa a fatia aceita por le_cauda. Recortado indica offset positivo.
    Nesse caso, descarta a primeira linha da fatia, mesmo se estiver
    inteira. O parser conserva os dicionarios JSON na ordem de leitura.

    O chamador decide se os registros retidos bastam para medir o piso.
    """
```

### Censo conferido na cópia

| Dado | Leitores e escritores |
|---|---|
| **Transcript e retornos** | `agentes_sem_entrega` e `_ler_cauda` chamam `le_cauda` e `linhas_da_cauda`. `_guarda_clear` e `_disjuntor_contido` consomem agentes. `piso_do_ciclo` chama `_ler_cauda` e é consumido em `_orcamento_travado`, via `_orcamento` em Stop e PreToolUse. `semear_pisos` lê integralmente por `_ler_transcript`. Os dois caminhos do piso usam `_registros`, `_marcos_do_transcript` e `_primeiro_turno`. O selo chama diretamente os leitores e a semeadura. O runtime entrega `transcript_path` ao hook. O código que efetivamente escreve o JSONL real [nao verificado]. `bin/disjuntor.py:506–524,4310–4317` `bin/hook_stop_fila1.py:1275–1285,1332,1419–1427,1645–1654,1715–1719,1843–1851,1887` `bin/orcamento_contexto.py:304–352,370–405,496–500` `bin/tests/test_disjuntor_agentes_em_fluxo.sh:75–159,185–199,232–251,263–291` |
| **`disjuntor.log`** | `disjuntor.trilha` apenda, inclusive os avisos de agentes. `ler` e `_censo_24h` percorrem o arquivo e filtram os eventos que contam. `gerar_estado` e `disjuntor --linha` chegam a esses leitores. `_prova_arquivo` compara dispositivo e inode, com comparação de caminho no ramo de erro de `stat`, para excluir a própria trilha da prova. Chegam a essa consulta o Stop e o vigia `rc_sem_colher`, via `_esperando_com_prova`. O selo A faz `grep` do aviso e F lê o trecho acrescentado. Os selos legados `disjuntor`, `b3_solta_sozinho`, `censo_antes_da_vaga`, `mao_unica` e `agente_no_modelo` também sondam a trilha de teste. Os quatro primeiros têm preparação que escreve ou zera a trilha de fixture. `bin/disjuntor.py:138–139,220–231,509–516,4425–4433,4495,4540–4544,4803–4808` `bin/gerar_estado.py:295–301` `bin/hook_stop_fila1.py:795–814,1011–1018,1027–1035` `bin/rc_sem_colher.py:768–780` `bin/tests/test_disjuntor_agentes_em_fluxo.sh:94–95,253–261` `bin/tests/test_disjuntor.sh:752–756,1799–1806` `bin/tests/test_b3_solta_sozinho.sh:141,1300` `bin/tests/test_censo_antes_da_vaga.sh:439,535–537,1344,1379` `bin/tests/test_mao_unica.sh:172–175` `bin/tests/test_agente_no_modelo.sh:328` |
| **Piso, estado e trilha do orçamento** | `registrar_piso` apenda `pisos.log` a partir do hook e da semeadura. `ultimo_piso` o lê para `gatilho_tokens` e `disjuntor.ler`. O hook atualiza `piso_pendente`, publica o estado por `_orc_salva` e apenda `PISO` por `_orc_trilha`. `orcamento_contexto.ler`, `_orc_recado_quebrado_ja_dado`, `disjuntor.ler` e `_prova_arquivo` consultam os respectivos arquivos por conteúdo ou metadados. Os selos C1 e de orçamento também exercitam essas portas. `bin/orcamento_contexto.py:262–291,396–405,442–470` `bin/hook_stop_fila1.py:795–814,1203–1257,1419–1427` `bin/disjuntor.py:4425–4433,4488` `bin/tests/test_disjuntor.sh:154–177,667–669` `bin/tests/test_orcamento_contexto.sh:108–109,182` |
| **Outras leituras do mesmo insumo** | No caminho do Stop, `medir_contexto`, `inicio_do_transcript` e `ultima_fala` leem o principal. B3 lê os JSONL dos subagentes, localizados a partir do caminho do principal. Fora dessa decisão, `disjuntor._cache_do_dia` e `gerar_sessao.acoes` leem conteúdo, e `alarme_sessao_ociosa._transcript` consulta mtime. O 1615 condiciona o destino dos leitores do Stop ao efeito real. `bin/orcamento_contexto.py:143,153–163,200–214,416–426` `bin/disjuntor.py:906–934,1357–1368,2755–2765,4382–4408` `bin/gerar_sessao.py:33–56` `bin/alarme_sessao_ociosa.py:49–64` `x_aval_hook_9g_retoma_1212_1615.txt:1` |

**Mensagem inteira.** As fontes do texto são o censo acima, a mensagem fornecida e os recibos anexados. A autoria do trailer e o vínculo histórico dos recibos com o objeto Git [nao verificado]. `CLAUDE.md:58–66` `x_msg_commit.txt:1–34` `x_red_contra_base.txt:1–24` `x_red_contra_v12.txt:6–11` `x_green.txt:1–8` `x_mutantes.txt:1–10`

```text
HOOK-STOP-9G: limita a leitura de agentes e do piso do hook

OBRA: HOOK-STOP-9G-1012-1335

Agentes e o piso do hook passam a compartilhar a janela de 4 MiB.
Agentes devolve None com prefixo recortado ou falha ao obter a cauda
e tenta registrar o motivo pela trilha existente. Com a fatia aceita
desde o byte zero, conserva regex, ordem da primeira ocorrencia e
deduplicacao. O None retira o impedimento por agente e o candidato a
TaskStop no B1. A guarda verifica DIFF/apply antes dessa consulta.

O piso do hook usa os registros retidos em _ler_cauda. Compact usa o
ultimo marco retido e o primeiro turno elegivel posterior. Clear
exige a fatia desde o byte zero. Com None, o chamador mantem
piso_pendente. A semeadura por --semear-pisos le o transcript integral.

A leitura conserva a regra da v12. A partir de ini = max(0, tam - N),
faz um read(2N). Aceita tam - ini <= bytes_lidos < 2N e devolve ate
N bytes, com offset, ate o fim observado pelo read. Recusa bloco
cheio inclusive no EOF exato e bloco curto para o trecho a partir de
ini. A mede a diferenca entre dois picos de RSS de cada subprocesso.

Frente a v12, a falha ao obter a cauda passa tipo e detalhe a trilha
de agentes. A porta normaliza e corta o detalhe e pode criar o
disjuntor.log. F confere bytes e offset apos append, o pedido e a
recusa do helper com seek positivo em dois casos de bloco cheio, e
o aviso da propria chamada com os quatro numeros da leitura nas
falhas de agentes exercitadas.

LEI-AKITA: origem=bin/orcamento_contexto.py::le_cauda/_ler_cauda/piso_do_ciclo e bin/disjuntor.py::agentes_sem_entrega, testemunha=cauda aceita ate o fim observado pelo read com offset no hook e transcript integral na semeadura, RED=bin/tests/test_disjuntor_agentes_em_fluxo.sh (x_red_contra_base.txt: 18 falhas; x_red_contra_v12.txt: passa_do_teto, enche_no_fim e truncado; x_green.txt: rc 0; x_mutantes.txt: M1 a M10 com rc 2), quem-mais-le=le_cauda/linhas_da_cauda -> agentes_sem_entrega e _ler_cauda; agentes -> _guarda_clear e _disjuntor_contido (B1); _ler_cauda -> piso_do_ciclo -> _orcamento_travado via _orcamento (Stop e PreToolUse); _ler_transcript -> semear_pisos (--semear-pisos); _registros/_marcos_do_transcript/_primeiro_turno compartilhados pelo piso e pela semeadura; disjuntor.log escrito por disjuntor.trilha e lido por disjuntor.ler/_censo_24h (ESTADO via gerar_estado e disjuntor --linha), por metadados em hook_stop_fila1._prova_arquivo (Stop e rc_sem_colher via _esperando_com_prova) e pelos selos AGENTES-EM-FLUXO A/F, disjuntor, b3_solta_sozinho, censo_antes_da_vaga, mao_unica e agente_no_modelo (fixtures com escrita nos quatro selos legados que preparam a trilha); pisos.log escrito por registrar_piso (hook e semear_pisos), lido por ultimo_piso (gatilho_tokens e disjuntor.ler) e consultado por _prova_arquivo; estado e trilha do orcamento escritos por _orc_salva/_orc_trilha e consultados pelo hook, orcamento_contexto.ler, disjuntor.ler e _prova_arquivo; selo AGENTES-EM-FLUXO exercita leitores, consumidores e semeadura, juizes novos=0, padrao=n/a (instrumento)

Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>
```

## 4. Varredura do diff inteiro

Além das duas docstrings acima, estas são as frases que eu corrigiria antes de submeter o texto. As substituições de diagnóstico abaixo descrevem a condição que o selo realmente verificou. `x_diff_inteiro_v14.patch:1` `CLAUDE.md:27–32` `.claude/skills/cura-e-selos/SKILL.md:38–48`

| Onde | Texto para colar |
|---|---|
| `bin/orcamento_contexto.py:85–91` — domínio de `nbytes` e crescimento condicionado ao sucesso | `Devolve (bytes, offset) da cauda, com ate nbytes bytes, para nbytes inteiro positivo.` E no fim do primeiro parágrafo `Se o arquivo crescer e o bloco for aceito, entram os bytes que o read alcancou. O excedente acima de nbytes desloca o inicio devolvido.` `bin/orcamento_contexto.py:103–113` |
| `bin/orcamento_contexto.py:116–118` — “a ultima fica como foi lida” encobre a normalização e a possível entrada vazia depois da quebra final | `Decodifica em UTF-8 com replace e normaliza LF, CRLF e CR antes de separar por LF. Com offset positivo, descarta a primeira entrada, mesmo se inteira. Conserva a ultima entrada, que pode ser vazia se a fatia terminar em quebra de linha.` `bin/orcamento_contexto.py:119–120` |
| `bin/orcamento_contexto.py:316–319` — “so o CLI” omite a comparação direta de F e “todo marco elegivel” confunde leitura integral com seleção | `Le o transcript inteiro para semear_pisos, chamado por --semear-pisos. O selo F tambem usa esta leitura para comparar os resultados de compact.` `bin/orcamento_contexto.py:389–405,496–500` `bin/tests/test_disjuntor_agentes_em_fluxo.sh:185–190` |
| `bin/orcamento_contexto.py:365–367` — exceção de interpretação pode ser tratada por linha | `Falta de marco para compact, clear recortado, falta de primeiro turno elegivel ou usage sem soma positiva nesse turno resultam em None. O parser pula linhas com ValueError de JSON. Excecoes que chegam ao tratamento externo tambem resultam em None.` `bin/orcamento_contexto.py:304–313,342–352,370–382` |
| `bin/tests/test_disjuntor_agentes_em_fluxo.sh:3,8–10,17–18` — saídas explícitas, nome da medida e alcance de E | `# Saidas explicitas: 0 = casos passaram; 2 = caso falhou; 1 = arquivo de leitor ausente.` Para A, `# A mede a diferenca de ru_maxrss antes e depois de cada chamada, em KiB.` Para E, `# E chama semear_pisos diretamente e exige compact:120000 na amostra lida integralmente.` `bin/tests/test_disjuntor_agentes_em_fluxo.sh:25–30,75–108,151–159,312–313` |
| `bin/tests/test_disjuntor_agentes_em_fluxo.sh:47,53,75,86–89,95,107–108` — descrição da amostra, unidades, medida e causa | `# A (grande): a1 e a2 lancados, a1 entregue, 16000 registros de enchimento, a3 lancado e morto.` `# D: a soma de usage do turno e tk. As amostras com 1300 turnos de enchimento a 190000 tokens passam de 4 MiB.` `# A -- checa o acrescimo de pico antes da assercao sobre None.` No tamanho calculado com divisor `1048576`, usar `MiB`. Nos diagnósticos usar `A: acrescimo de pico ilegivel ($out)`, `A: acrescimo de pico de ${kb} KiB > 49152 KiB`, `A: aviso de prefixo ausente na trilha do caso`, `A: acrescimo de pico do piso ilegivel ($out)` e `A: acrescimo de pico do piso de ${out} KiB > 49152 KiB`. `bin/tests/test_disjuntor_agentes_em_fluxo.sh:36–71,75–108` `x_red_contra_base.txt:1–6` |
| `bin/tests/test_disjuntor_agentes_em_fluxo.sh:110,122,138,140` — alcance de B e da contraprova C | `# B -- na amostra integral, so a2222222 fica na lista.` `# C -- chama a guarda e o consumidor B1 reais, com julga_b3 e b1_disparados fixados.` `C: no caso grande, esperava guarda vazia e ausencia de TaskStop para o candidato B1 fixado` e `C: no caso pequeno, esperava impedimento por a2222222 e TaskStop para esse ID`. `bin/tests/test_disjuntor_agentes_em_fluxo.sh:110–140` `bin/hook_stop_fila1.py:1275–1285,1715–1719` |
| `bin/tests/test_disjuntor_agentes_em_fluxo.sh:191,197,252` — conteúdo exato das amostras e alcance de F | `# task-id e status estao em registros separados por CR; a regex de fim nao os une.` `# A amostra repete a1111111 e espera uma unica ocorrencia antes de a2222222.` `# Exercita a recusa do bloco cheio no EOF exato e com bytes por ler; nos casos de agentes, exige o aviso da chamada.` `bin/tests/test_disjuntor_agentes_em_fluxo.sh:191–199,253–309` `bin/disjuntor.py:517–524` |

O texto do `OSError` informa os quatro números qu

[truncado em 20000 de 24235 caracteres]

## 12/12 19:51 · sessao 1dadbf604268 · DIA-DA-BATIDA-JUIZ-UNICO · verificador · origem=Code

RESUMO: bloqueia 4 | proximo: fechar a prova do D5, unificar o teto da grade e testar a recuperação e a paridade do P13 | onde: app/ponto/services/cartorio.py:1683

Comparei a cópia `66888b4bf6609b044422cdd075d3d333463b7079` com a cópia da base `7f73a7391c96f750cd43a91eef97c7acc2b70baa`, byte a byte. Os blobs do Cartório, do P13 e dos dois testes A31 conferem com os diffs fornecidos. A identidade Git do commit, o conteúdo integral do laudo A29, o recorte Django dos nove mutantes, a suíte inteira, o opus e a incidência em produção ficaram [nao verificado].

## BLOQUEIO

| # | Defeito, origem, produtor e dano |
|---|---|
| **1** | **D5 toma compatibilidade parcial por prova do carimbo.** A volta criou o filtro que trata `ata.batida_sem_par` antiga como resposta do ato. Com previsto positivo, realizado zero, turno encerrado, sem batida atribuída, falta exigível e ata antiga com ponta, o predicado devolve `(None, None)`. Se o hash é nominal e os protestos antigos trazem `FURO_PARCIAL`, o D5 completa com o veredito antigo, embora a lavra atual, sem aquela ponta, possa exigir `FURO_PRE_ADOCAO` ou `FURO_SEM_COBRANCA`. O Cartório é produtor da chave da ata. Na direção inversa, uma decisão administrativa válida com status ausente vai à fila se conservou um protesto técnico vencido. A própria porta conserva esses protestos ao lavrar a decisão humana e deriva seu status pelo veredito do admin. O lote pode gravar um status ao lado de uma lavra tecnicamente vencida ou deixar uma decisão humana válida sem status. `app/ponto/services/cartorio.py:833` · `app/ponto/services/cartorio.py:1683` · `app/ponto/supra_juiz.py:240` · `app/ponto/portas/celula.py:1179` · `app/ponto/portas/celula.py:1251` |
| **2** | **A primeira viva tem teto, mas a grade do mesmo Cartório pode enxergar adiante.** A grade sem corte já existia na base. A volta criou a combinação de piso cortado com grade sem corte. `processar_cartorio`, D5 e a unidade levam `agora` ao piso e ao encerramento. A leitura de `bs` continua limitada pela janela civil, e a grade sem carga chama `turnos_do_colab` sem `ate`. Uma saída posterior ao ato pode acender marco, mudar o pareamento ou entrar no hash enquanto o piso e o encerramento a excluem. Há também um fallback novo: se falta a PK da primeira viva, `data_de_adesao` devolve o dia de outra PK. A projeção completa inclui todas as PKs, portanto a falta da primeira aponta para leituras divergentes ou mapa incompleto. O valor da segunda marca não prova o piso. `app/ponto/management/commands/processar_cartorio.py:68` · `app/ponto/management/commands/lavrar_status_competencia.py:56` · `app/ponto/services/cartorio.py:1325` · `app/ponto/services/cartorio.py:1366` · `app/escala/utils.py:1584` · `app/ponto/services/adesao.py:36` · `app/ponto/turnos.py:3114` |
| **3** | **O P13 recupera a vinculada, mas a nova leitura da avulsa ainda pode calar a trilha.** A A31 protege a avaliação da vinculada e seu mapa no `try` existente. A consulta avulsa já podia falhar na base. A volta acrescentou, fora dessa proteção, a avaliação de todas as candidatas `hora` e a leitura do mapa por PK. Se a consulta ou o mapa avulso levantar, o fluxo não chega à trilha. A validação chama o materializador, que consulta o juiz dentro do `atomic`. No C6 de pergunta já carimbada, a guarda externa devolve `False` para vitalidade. A lavra de veredito pode gravar `indeterminado`. O teste de recuperação injeta falha na vinculada e deixa a segunda consulta funcionar. `app/chamados/juizes.py:833` · `app/chamados/juizes.py:895` · `app/chamados/juizes.py:1685` · `app/chamados/services/validacao.py:864` · `app/chamados/services/materializacao.py:2174` · `app/chamados/veredito_lavrado.py:263` · `app/ponto/tests/test_dia_da_batida_resto35a8.py:423` |
| **4** | **A testemunha ainda depende do caminho e do relógio.** O TSV publica a testemunha devolvida pelo juiz, mas a consulta suplementar da vinculada repete o seletor sem `agora` e pode levantar depois de o juiz já ter devolvido uma avulsa ou trilha válida. O materializador e o leitor de fio do Cartório já chamavam o juiz sem relógio na base. A volta passou a usar, nesses caminhos, um mapa cujo pareamento também pode depender de uma segunda batida futura. No C6, o mapa apresenta uma janela com margem e usa vínculos carregados, enquanto o avulso pede o mapa histórico sem janela. A igualdade da PK nos casos testados com mapa injetado não prova igualdade dessas alimentações. O dano é uma decisão de materialização diferente entre portas ou a perda da linha TSV que deveria documentá-la. `app/chamados/management/commands/medir_ramo_slot_celula.py:109` · `app/chamados/management/commands/medir_ramo_slot_celula.py:123` · `app/chamados/juizes.py:296` · `app/ponto/turnos.py:3237` · `app/ponto/turnos.py:3352` · `app/chamados/services/materializacao.py:2187` · `app/ponto/services/cartorio.py:1614` · `app/chamados/tests/test_c6_p13_sem_banco.py:88` |

## 1–2. Bloqueios da A29 e entregas do laço

| Item | Verificação |
|---|---|
| **A29.1 · Relavra sem fato novo** | **Fechado para o marcador.** A impressão voltou à fórmula da base. O teste compara hash, ata, protestos e `julgada_em`, exige pulo sem classificação e usa uma batida alterada como controle positivo. **Parcial para a foto do ato inteiro**, pelo teto do bloqueio 2. `app/ponto/services/cartorio.py:500` · `app/ponto/services/cartorio.py:1649` · `app/ponto/tests/test_dia_da_batida_resto35a8.py:585` |
| **A29.2 · Batida posterior ao ato** | **Parcial.** Primeira viva e mapa usam a borda inclusiva. O teste cobre ausência de primeira viva, entrada no limite, segunda marca posterior que mudaria a PK e mapa vazio. O teste do save confirma o descarte do mapa antigo e o relógio do callback, com a seleção de dias substituída. Falta provar e fechar a grade do Cartório e a falta da primeira PK. `app/ponto/services/adesao.py:28` · `app/ponto/turnos.py:3166` · `app/ponto/tests/test_dia_da_batida_resto35a3.py:87` · `app/ponto/tests/test_dia_da_batida_resto35a8.py:900` |
| **A29.3 · Recuperação P13** | **Parcial.** O caso literal da vinculada está fechado pelo `try` e pelo teste consulta/mapa × avulsa/trilha/nenhum. A exceção na avulsa e a releitura suplementar do TSV conservam os bloqueios 3 e 4. `app/chamados/juizes.py:833` · `app/chamados/juizes.py:895` · `app/ponto/tests/test_dia_da_batida_resto35a8.py:423` |
| **A29.4 · Dívida `J`** | **Aberto para a obra-mãe.** O registro cai de **49 para 42 ocorrências**, com **14 no motor e 28 fora**. Há seis remoções de sítios e uma reclassificação `J → P` no detector de par-relâmpago. O selo exercita essa reclassificação e a matriz exige vermelho enquanto houver dívida. O produtor é o registro estrutural, e o dano é de certificação. A dívida remanescente pertence à **FILA** da obra-mãe. `app/ponto/tests/test_contract_no_batida_date.py:286` · `app/ponto/tests/test_contract_no_batida_date.py:316` · `app/ponto/tests/test_contract_no_batida_date.py:431` · `app/ponto/tests/test_contract_no_batida_date.py:556` · `app/ponto/tests/test_contract_no_batida_date.py:590` · `app/core/contratos_estruturais.py:225` |
| **Laço · D5 e entregue** | **Parcial.** Nominal vencido, zero vencido, legado sem prova, folga, parcial dispensada e pré-adoção válida têm controles. O teste de competência entregue cria uma entrega pelo caminho real e verifica dry, apply, rótulos e foto de FM/ED. O bloqueio 1 permanece. `app/ponto/tests/test_dia_da_batida_resto35a8.py:673` · `app/ponto/tests/test_dia_da_batida_resto35a8.py:685` · `app/ponto/tests/test_dia_da_batida_resto35a8.py:701` · `app/ponto/tests/test_dia_da_batida_resto35a8.py:724` · `app/ponto/tests/test_e3_status_lavrado.py:287` |
| **Laço · Redução de escopo** | **Entregue.** Iguais à base, byte a byte: gêmeos da API, desvio, propositor, E6, DIFF, núcleo, alimentação e regras do calculador, e os três testes preexistentes ligados ao calculador e ao DIFF. `signals.py` também é idêntico à base. A grade ficou no delta, com carga e testes próprios. A prova de mutantes dessa grade e os portões de pouso ficaram [nao verificado]. `app/api/views.py:630` · `app/api/views_core.py:619` · `app/chamados/services/desvio_escala.py:38` · `app/ponto/propositor.py:341` · `app/ponto/management/commands/e6_piso_autopsia.py:49` · `app/ponto/management/commands/diff_calculador.py:57` · `app/ponto/calculador/nucleo.py:42` · `app/ponto/calculador/alimentacao.py:370` · `app/ponto/calculador/regras.py:763` · `app/ponto/signals.py:159` · `app/ponto/management/commands/reconciliar_grade.py:130` |

## 3–5. Impressão, classificação e instante

- **Portões de lavra.** Com os mesmos insumos, o pulo nominal, a guarda L-124 de sobra sem fato novo, a comparação da ponta antes de carimbar e a trava de entrega têm o mesmo efeito da base. Há mudança com os mesmos registros: considere uma folga passada no horizonte do marcador, sem cobertura integral, sem sobra e com a única viva posterior ao ato e fora da janela local do hash. A base vê adesão e usa a impressão nominal. A candidata entra em `nunca_bateu`, acrescenta `sem_adesao:1` e pode recarimbar um `concorde` idêntico. Se a foto anterior já tem `sem_adesao:1`, a candidata pode pular onde a base relavraria. O produtor é a lavra ordinária. O dano é mover a foto e `julgada_em` sem mudança de mérito naquele dia. `app/ponto/services/cartorio.py:317` · `app/ponto/services/cartorio.py:1463` · `app/ponto/services/cartorio.py:1505` · `app/ponto/services/cartorio.py:1644` · `app/ponto/services/cartorio.py:1749` · `app/ponto/portas/celula.py:1382` · `app/ponto/tests/test_c7_razao_sobra_sem_banco.py:152` · `app/ponto/tests/test_dia_da_batida_resto35a8.py:856`
- **Previsto positivo.** Em 1.572.864 combinações em memória, com os mesmos insumos dos dois lados, comparei a lista de protestos da base com a da candidata e obtive igualdade. O ramo sensível ao piso exige realizado zero, dia de cobrança encerrado, zero marcas e `n_ok=0`, sem ponta, fio vivo, isenção, cobertura integral ou parcial toda dispensada. Antes do piso, dá `FURO_PRE_ADOCAO` se a falta é exigível e o dia não foi justificado. No piso ou depois, a ordem é sem vínculo → indefinido, âncora/folga indefinida com fase ausente → fase, régua degenerada → código da régua salvo justificativa, âncora/folga indefinida → indefinido, chamado sem fio → cobrança morta, sem chamado → furo nominal. Os dois últimos exigem falta exigível e ausência de justificativa. A mudança vem das entradas que o chamador passou a entregar, inclusive a existência e o dia da primeira viva. Fase e régua têm produtor no comando `supra_juiz`. A lavra ordinária e o D5 usam os defaults desses dois campos. `app/ponto/supra_juiz.py:227` · `app/ponto/supra_juiz.py:412` · `app/ponto/services/cartorio.py:1674` · `app/ponto/management/commands/supra_juiz.py:185`
- **Previsto zero ou fato presente.** Com zero previsto, sem fato encerrado, célula de trabalho sem vínculo, data passada, sem fio e sem integral, cruzar o piso liga ou desliga `PREVISTO_COM_DIA_INDEFINIDO`. Com fato encerrado, o piso é irrelevante: parcial sem período conserva `PARCIAL_SEM_PERIODO`, integral ou fato dentro conserva `FATO_EM_AUSENCIA`, e parcial fora exige `missing` e âncora conhecida, incluindo a guarda de folga indefinida. Sem cobertura aprovada, fato com zero previsto distingue cadastro sem vínculo de `FATO_SEM_PREVISAO`. Com previsto e fato ou batida sem par, seguem os ramos de ponta, parcial, cadastro e sobra. `app/ponto/supra_juiz.py:278` · `app/ponto/supra_juiz.py:396` · `app/ponto/supra_juiz.py:427` · `app/ponto/supra_juiz.py:485` · `app/ponto/supra_juiz.py:555`
- **Fronteira exata do D5.** Com hash nominal, a condição exige a presença do código atual, a ausência do código oposto distinto e rejeita `FURO_PRE_ADOCAO` quando ele não é o atual. Se ambos os códigos forem `None`, aceita qualquer protesto antigo, salvo pré-adoção. Se o código esperado estiver presente, também aceita protestos extras que não sejam o oposto ou pré-adoção. Daí o falso aceite do bloqueio 1. Na fila, além do caso admin, cai qualquer hash A29 com marcador, válido ou vencido, antes da conferência dos protestos. O teste injeta somente um `0` vencido. A existência de carimbo A29 válido gravado em produção ficou [nao verificado]. `app/ponto/services/cartorio.py:1634` · `app/ponto/services/cartorio.py:1683` · `app/ponto/tests/test_dia_da_batida_resto35a8.py:701`
- **Mesmo instante.** As quatro chamadas de produção encontradas a `data_de_adesao` passam `agora`. Só `reconciliar_grade` entrega mapa, tirado do histórico ordenado e cortado pelo mesmo instante usado na montagem. `dias_por_pk` aceita qualquer mapa sem verificar proveniência, embora esse chamador entregue o mapa correto. Na unidade, o callback conserva `agora`, mas o save ainda escolhe os dias afetados com histórico sem corte e o Cartório volta a consultar a grade. No abandono e no emissor retroativo, a derivação de `hoje` ainda pode ler o relógio de novo e cruzar meia-noite. Esse segundo relógio já existia na base. `app/ponto/services/cartorio.py:1410` · `app/ponto/services/cartorio.py:2433` · `app/ponto/management/commands/reconciliar_grade.py:87` · `app/ponto/management/commands/reconciliar_grade.py:130` · `app/ponto/management/commands/supra_juiz.py:118` · `app/ponto/management/commands/emitir_furo_retroativo.py:70` · `app/ponto/management/commands/emitir_furo_retroativo.py:105` · `app/ponto/management/commands/marcar_abandono_provisorio.py:24` · `app/ponto/turnos.py:3256`

## 6–8. Testemunha, campos e escopo

| Campo | Produtor, leitor e significado |
|---|---|
| `Batida.timestamp`, `tipo`, `pk`, `retratada_em`, `pergunta_origem_id` | Registro e materialização escrevem a marca física. O vínculo identifica a pergunta, e a PK identifica a marca. Adesão, mapa e P13 usam o instante para teto e ordenação. Na vinculada `hora`, as janelas locais D/D+1 selecionam candidatas e o mapa por PK decide o dia. A reutilização para plantio ainda usa o slot físico. Em `data_hora`, vale o instante declarado com fuso local e tolerância de 20 minutos. `app/ponto/models.py:26` · `app/ponto/registro_batida.py:171` · `app/chamados/services/materializacao.py:1070` · `app/chamados/services/materializacao.py:1760` · `app/chamados/juizes.py:246` · `app/chamados/juizes.py:262` · `app/chamados/juizes.py:415` |
| `data_evento`, contexto `data`, `resposta_colab`, `respondida_em`, `data_janela` | A emissão grava `data_evento` como dia do turno da pergunta de fato. `hora` lê esse dia ou a data do contexto legado; `respondida_em` é o instante de vigência, e `resposta_colab` fornece a hora ou o instante declarado. O TSV preenche `data_janela` pelo campo persistido. Por isso uma testemunha legítima do legado pode sair com essa coluna vazia. `foto_em` é o instante da sonda. `app/chamados/services/disputa_emissao.py:841` · `app/chamados/services/materializacao.py:634` · `app/chamados/juizes.py:361` · `app/chamados/juizes.py:382` · `app/chamados/management/commands/medir_ramo_slot_celula.py:208` |
| `data_turno`, piso, previsto, realizado, âncora, cobertura, marcos e sobras | `turnos` atribui `data_turno` e projeta por PK, com dia local para a marca sem turno reclamante. Adesão lê a primeira PK. A grade publica o dia, o previsto, o realizado, os marcos e as sobras. `_marcar_ausencias` escreve parcial, período e justificativa. O Cartório e o supra consomem esses campos; cadastro fornece vínculo e folga. No abandono, `data_turno` passa a ancorar os dias de falta provisória, enquanto a idade de 72 horas continua baseada no instante da entrada. `app/ponto/turnos.py:3114` · `app/ponto/services/adesao.py:28` · `app/escala/utils.py:1352` · `app/escala/utils.py:1943` · `app/ponto/supra_juiz.py:211` · `app/ponto/services/cartorio.py:1667` · `app/ponto/management/commands/marcar_abandono_provisorio.py:46` · `app/ponto/management/commands/marcar_abandono_provisorio.py:72` |
| `impressao`, `julgada_em`, `ata`, `protestos`, `veredito`, `status_dia`, `status_rotulo` | `carimbar` escreve hash e instante do ato. `lavrar_veredito` escreve ata, veredito e protestos. A porta escreve status e rótulo, e o calendário lê o lavrado. A retenção lê veredito e protestos. No aceite válido e idempotente do D5, status e rótulo são os campos alterados. `app/ponto/portas/celula.py:1203` · `app/ponto/portas/celula.py:1267` · `app/ponto/portas/celula.py:1374` · `app/ponto/status_dia.py:287` · `app/folha/export.py:1428` |
| `materializada_em`, trilha e `testemunha_id` | O materializador carimba depois da aceitação do juiz. A trilha busca `retratar_pergunta_obsoleta` para uma pergunta já carimbada, sem teto por `criado_em`. O TSV imprime o terceiro retorno, que pode ser PK de batida ou de trilha conforme o ramo. O teste em memória verifica `sim / slot_janela / 2`, PK 1 retratada como `sonda`, 05:40–06:20, vinculada e testemunha vazia. A prova Django com banco cobre a vinculada. A igualdade ponta a ponta entre banco, carga e TSV para a avulsa, em especial com empate de `timestamp` sem desempate por PK, ficou [nao verificado]. `app/chamados/services/materializacao.py:2187` · `app/chamados/juizes.py:254` · `app/chamados/juizes.py:309` · `app/chamados/juizes.py:759` · `app/chamados/management/commands/medir_ramo_slot_celula.py:220` · `app/ponto/tests/test_dia_da_batida_resto35a8.py:503` · `app/chamados/tests/test_medir_ramo_slot_celula.py:77` |

O D5 e a lavra usam o mesmo `efeito_do_piso`. A duplicação nova está na interpretação da ponta pelo D5, que usa a presença da chave antiga onde a lavra verifica o marco, as lâmpadas e os portões daquele ato. O TSV conserva uma segunda consulta de diagnóstico. O P13 reaproveita o `except` da vinculada. `motor_calculo_v2.py` é byte a byte igual à base. O aval fornecido abrange **2663–2690**, condicionado ao pouso do comboio e à atribuição dos sítios. Pouso do comboio e tabela final de donos [nao verificado]. `app/ponto/supra_juiz.py:396` · `app/ponto/supra_juiz.py:412` · `app/ponto/services/cartorio.py:1683` · `app/chamados/juizes.py:841` · `app/chamados/management/commands/medir_ramo_slot_celula.py:123` · `app/ponto/motor_calculo_v2.py:2663` · `x_aval_motor_2663.txt:2`

## FILA, mutantes e dinheiro

- **FILA da base.** A avulsa `data_hora` ainda aceita só a primeira candidata bruta e depois a descarta se retratada. Uma viva posterior dentro da janela pode ficar atrás dela. A trilha ainda pode provar por ato posterior à foto, e a consulta da trilha ainda pode levantar. Também ficou o piso ausente em `reconciliar_grade` para quem entra no universo por chamado ou situação ativa, tem histórico, mas não está em `batted`. Os produtores são, respectivamente, a consulta física, a auditoria e a seleção do comando. Os danos são perder prova, antecipar prova e deixar de proteger dias anteriores à adesão. Esses caminhos já existiam na base. `app/chamados/juizes.py:254` · `app/chamados/juizes.py:309` · `app/chamados/juizes.py:898` · `app/ponto/management/commands/reconciliar_grade.py:102` · `app/ponto/management/commands/reconciliar_grade.py:122` · `app/ponto/management/commands/reconciliar_grade.py:157`
- **Mutantes e dublês.** Reapliquei em memória as três retiradas da A29 no ramo mantido: folga indefinida, âncora e `missing`. Cada uma fez o caso negativo devolver indevidamente `PREVISTO_COM_DIA_INDEFINIDO`, que o teste de `:625` rejeita. Retornar o dia de outra PK quando falta a primeira e falhar só no mapa avulso são lacunas dos aceites examinados. O teste de teto executa um recorte do corpo, o de save substitui `_dias_batida`, e os testes C6 injetam os dois mapas. Os testes preexistentes do DIFF restaurados conferem bytes com a base. A prova mais forte de identidade por período e recusa de mapa incompleto que existia na A29 saiu com a reforma. Sobrevivência no conjunto integral e resultado dos outros mutantes [nao verificado]. `app/ponto/supra_juiz.py:320` · `app/ponto/supra_juiz.py:442` · `app/ponto/tests/test_dia_da_batida_resto35a8.py:625` · `app/ponto/tests/test_dia_da_batida_resto35a3.py:93` · `app/ponto/tests/test_dia_da_batida_resto3

[truncado em 20000 de 21117 caracteres]

## 12/12 19:50 · sessao 53dcd521d42b · INTERVALO-ABAIXO-DO-MINIMO-1112-0912 · construtor · origem=Code

Implementei a c35 e entreguei o [relato em `app/r.md`](/home/ronald/wt-codex-intervalo-abaixo-do-minimo-1112-0912-190000/app/r.md:1), com a matriz de REDs, os testes correspondentes aos 34 mutantes, o comando para o Code e a mensagem de commit.

A sondagem em memória reproduziu os cinco REDs da c34 e a exceção do primeiro escalar inválido na base. Os 34 patches passaram em `git apply -p1 --check`. [REDs](/home/ronald/wt-codex-intervalo-abaixo-do-minimo-1112-0912-190000/app/r.md:29) · [Mutantes](/home/ronald/wt-codex-intervalo-abaixo-do-minimo-1112-0912-190000/app/r.md:47)

A escrita semanal longa usa o conjunto de weekdays cadastrado. O quadro usa o leitor histórico para identificar CSV ilegível. [Guarda](/home/ronald/wt-codex-intervalo-abaixo-do-minimo-1112-0912-190000/app/escala/models.py:810) · [Quadro](/home/ronald/wt-codex-intervalo-abaixo-do-minimo-1112-0912-190000/app/relatorios/pendencias.py:143)

POSTs, `full_clean()`, mortes dos mutantes no Django, suíte inteira, Opus novo e reposição das demais fixtures citadas no aval estão [nao verificado]. [nao verificado]

## 12/12 19:43 · sessao 81d57477ccfc · SAIDA-NOTURNA-NO-DIA-CERTO · verificador · origem=Code

RESUMO: bloqueia 1 | proximo: preservar a Pauta DP quando acoes=0 e provar o caso | onde: app/chamados/services/competencia_trancada.py:194

## BLOQUEIO 1 — A tranca pode deixar uma resposta sem Pauta DP

A c36 pode retirar da lista a última disputa que fecharia, enquanto `medir` ainda indica uma resposta em `decidir_pelo_dp`. Com `acoes=0`, o gancho de trancar retorna `nada` e até `encerrar --apply` retorna antes de chamar `_pauta_do_dp`. A resposta de dia trancado já saiu da fila pelo C6. O teste de contrato existente exige que ela chegue à Pauta DP. `app/chamados/services/competencia_trancada.py:139` · `app/chamados/services/competencia_trancada.py:184` · `app/chamados/services/competencia_trancada.py:194` · `app/chamados/services/competencia_trancada.py:239` · `app/chamados/services/competencia_trancada.py:311` · `app/chamados/juizes.py:1640` · `app/chamados/tests/test_competencia_trancada.py:140`

Reproduzi em memória uma disputa com colisão, âncora pronta e uma resposta datada ainda sem veredito. Com o filtro c35 do anexo, deu `acoes=1` e uma chamada ao escritor da pauta. Com c36, `decidir_pelo_dp` conservou o mesmo PK, `acoes=0` e o escritor recebeu zero chamadas, tanto pelo gancho quanto por `encerrar`. O retorno antecipado já vinha da base. A c36 criou esse caminho até ele. As portas de produção permitem agregar a âncora à disputa aberta, gravar a resposta datada e disparar o gancho ao trancar. A ocorrência dessa combinação em produção está [nao verificado]. O efeito direto é a omissão do encaminhamento ao DP. A guarda e o retorno antecipado fazem zero escritas de dinheiro ou de exportada. `app/chamados/tests/test_saida_noturna_c35_sem_banco.py:43` · `app/chamados/services/disputa_emissao.py:1377` · `app/chamados/services/disputa_emissao.py:1563` · `app/ponto/services/fechamento.py:1725` · `app/chamados/services/competencia_trancada.py:244`

O RED deve exigir disputa aberta, `acoes=0`, `aplicadas=0` e uma Pauta DP com o PK da resposta, inclusive pelo gancho de trancar. A segunda aplicação deve conservar uma só pauta. O escritor atual já busca a pauta viva pela chave da competência. `app/chamados/services/competencia_trancada.py:244` · `app/chamados/tests/test_competencia_trancada.py:158`

## 1–2. Bloqueio da c35 e matriz da guarda

**O bloqueio da c35 está fechado na guarda.** A linha 2421 dispensa somente `conversa=False` com `data_evento` dentro da janela. O RED em memória verifica `medir` e `fechar` usando conversa, nula e datada dentro na mesma coleção. O RED Django verifica o reuso da disputa pelo pedido de âncora, a recusa na tranca e o plantio pelo POST real de **Regularizar**. O controle da irmã datada dentro fecha pela tranca. Rodei os 18 testes sem banco dos três grupos da entrega, todos passaram. `app/chamados/services/materializacao.py:2421` · `app/chamados/tests/test_saida_noturna_c35_sem_banco.py:103` · `app/chamados/tests/test_saida_noturna_c35_sem_banco.py:117` · `app/chamados/tests/test_a27_recusa_com_dono.py:616` · `app/chamados/tests/test_a27_recusa_com_dono.py:663` · `app/chamados/tests/test_cef_c1_sem_banco.py:298` · `app/ponto/tests/test_atela_pergunta_sem_par.py:584`

Para **uma irmã pronta**, supondo que haja colisão reconhecida e que as demais condições do fecho já tenham liberado a disputa, a decisão é esta. `app/chamados/services/materializacao.py:2409` · `app/chamados/models.py:2274`

| `conversa` | `data_evento` nula | Dentro da janela | Fora da janela |
|---|---|---|---|
| Sim | Fica | Fica | Fica |
| Não | Fica | Fecha | Fica |

`app/chamados/services/materializacao.py:2415` · `app/chamados/services/materializacao.py:2421`

Com **zero** irmãs elegíveis, a guarda libera. Com **duas ou mais**, basta uma que fique na matriz para segurar a disputa. Sem colisão reconhecida, a guarda libera de saída. Se há **uma única pergunta recusada por colisão**, ela própria é excluída das prontas. Com **duas ou mais colisões**, essa exclusão deixa de ocorrer. Na tranca ainda vale a matriz para cada pronta remanescente. `app/chamados/services/materializacao.py:2409` · `app/chamados/services/materializacao.py:2417`

**SQL e Python concordam para `NULL`.** O `exclude` nega a conjunção inteira. A forma verificada pelo teste é `NOT (NOT conversa AND data_evento BETWEEN ini AND fim AND data_evento IS NOT NULL)`. Para data nula, o `IS NOT NULL` torna a conjunção falsa e a linha permanece. O dublê faz o mesmo ao deixar o nulo fora do conjunto excluído. O teste Django exige essa forma no SQL capturado, com uma conversa de data preenchida. A linha nula é exercitada em memória. `app/chamados/tests/test_a27_recusa_com_dono.py:709` · `app/chamados/tests/test_saida_noturna_c35_sem_banco.py:21` · `app/chamados/tests/test_saida_noturna_c35_sem_banco.py:117`

## 3–4. Fecho posterior, repetição e chamadores

- **Fecho posterior.** O POST resolve a disputa aberta, chama o lote, planta e carimba a irmã. A cauda tenta o fecho ordinário assim que C7 libera e a guarda deixa de encontrar pronta elegível. Para a âncora, o RED exige uma batida no instante declarado, `materializada_em` e `fechada_em`. O callback de beco também pode tentar o fecho após um novo `save` de pergunta. `app/chamados/services/fio.py:174` · `app/chamados/services/fio.py:941` · `app/chamados/services/materializacao.py:2256` · `app/chamados/services/materializacao.py:2527` · `app/chamados/signals.py:242` · `app/chamados/tests/test_a27_recusa_com_dono.py:728`
- **Espera e repetição.** A guarda tem duração indefinida enquanto a pronta continuar sem plantio. Uma âncora cujo dia declarado está aprovado ou exportado pode continuar recusada até haver intervenção. Esse veto ao plantio já estava na base. A c36 preserva a disputa aberta nesse caso. A nova guarda só consulta, e o beco retorna antes de escrever. Nova tentativa de plantio pode reprovar de novo, mas a mesma recusa só gera outra ocorrência se mudar o motivo ou se o carimbo passar a ser aceito. Casos presos no acervo e frequência das tentativas em produção estão [nao verificado]. `app/chamados/services/materializacao.py:1825` · `app/ponto/registro_batida.py:205` · `app/ponto/janelas.py:100` · `app/chamados/services/materializacao.py:1936` · `app/chamados/services/becos.py:63`
- **`medir`, `encerrar` e `fechar`.** `medir` calcula a janela da empresa solicitada, seleciona pelo `data_evento` bruto e omite a disputa que a guarda segura. `encerrar` chama `medir`, passa `(empresa_id, mes, ano)` e só soma `aplicadas` se `fechar` devolver `True`. `fechar` relê o dono e a tranca sob a trava, recalcula pela mesma `janela_fechamento` e devolve `False` com `RECUSA_IRMA_PRONTA` se a irmã segurar. A empresa autorizada e a regra de janela são as mesmas. O corte é lido duas vezes, então uma edição concorrente do cadastro pode mudar os limites entre medição e ato. `app/chamados/services/competencia_trancada.py:97` · `app/chamados/services/competencia_trancada.py:120` · `app/chamados/services/competencia_trancada.py:184` · `app/chamados/services/competencia_trancada.py:235` · `app/chamados/models.py:2183` · `app/chamados/models.py:2261` · `app/chamados/models.py:2277` · `app/colaboradores/views.py:549`
- **Demais portas.** O beco lê a mesma decisão sem janela, sinaliza `AGUARDA_REGULARIZACAO` e reconfere sob trava. A cauda, o S128 e o comando de fato contabilizam só fecho efetivo. O upload condiciona a ocorrência ao retorno verdadeiro. Desligamento e decisão administrativa explícita passam pelas portas próprias. `app/chamados/services/becos.py:39` · `app/chamados/services/becos.py:63` · `app/chamados/services/materializacao.py:2318` · `app/chamados/services/disputa_emissao.py:2312` · `app/chamados/management/commands/encerrar_perguntas_com_fato.py:89` · `app/api/foto_recebida.py:126` · `app/chamados/models.py:2277` · `app/colaboradores/services/desligamento.py:205`

## 5–7. Campos, escopo e folha

| Campos | Escritores, leitores e significado |
|---|---|
| `data_evento`, `conversa`, `data_turno`, `timestamp` | `abrir` exige o **dia do turno**. `abrir_conversa` fornece o **dia civil da emissão**. O nascimento e a costura usam `gravar_dia_do_fato`. O juiz de turno devolve `None` para conversa. A seleção inicial da tranca lê a coluna bruta, e a guarda exige `conversa=False` para usar o dia como pertença à janela. O plantio de hora entrega ao registrador o **instante** e o **dia de turno** separadamente. Na âncora, o plantador obtém o instante da resposta declarada. `app/chamados/models.py:3316` · `app/chamados/models.py:3341` · `app/chamados/services/fio.py:1067` · `app/chamados/services/fio.py:1365` · `app/chamados/juizes.py:351` · `app/chamados/services/competencia_trancada.py:120` · `app/chamados/services/materializacao.py:1702` · `app/chamados/services/materializacao.py:1794` · `app/chamados/services/materializacao.py:2421` |
| `pergunta`, `motivo`, `origem_marco`, `tipo_resposta`, `celula`, DNA e ata | O emissor fornece a identidade e o texto. O nascimento associa a célula e grava no texto o **dia civil da ponta** lida pela geometria. O escritor de célula alimenta DNA e ata. A prova do próprio marco lê a ata. API e Fio exibem o texto gravado. `app/chamados/services/disputa_emissao.py:841` · `app/chamados/models.py:3558` · `app/ponto/management/commands/gerar_celulas.py:73` · `app/ponto/portas/celula.py:1407` · `app/chamados/juizes.py:1039` · `app/chamados/juizes.py:1110` · `app/api/views.py:1138` · `app/templates/chamados/partials/modal_fio.html:163` |
| `resposta_colab`, `respondida_em`, `validada_em/por`, `materializada_em/por`, `via_resolucao`, `recusa_motivo` e lavra | A resposta grava o texto e seu **instante**. A validação grava **instante e autor** com ato. A porta de carimbo escreve via, **instante e autor** da materialização. A lavra escreve veredito, **instante** de julgamento e **dia local** de expiração. `_carimbar_recusa` grava o motivo e chama o escritor da ocorrência. A guarda lê PK, via e motivo, e o inventário de prontas lê resposta, validação e ausência de materialização. C6, reabertura e Vigia leem essas projeções para seus atos. `app/chamados/services/disputa_emissao.py:1563` · `app/chamados/services/validacao.py:164` · `app/chamados/models.py:3668` · `app/chamados/veredito_lavrado.py:283` · `app/chamados/services/materializacao.py:1941` · `app/chamados/services/materializacao.py:2388` · `app/chamados/juizes.py:1634` · `app/chamados/juizes.py:2008` · `app/chamados/services/vigia_fio.py:871` |
| Dono, corte, estado e recibo | O cadastro grava `dia_inicio_competencia`. `trancar_periodo` grava a tranca por empresa/mês/ano. `fechar` grava **instante** do fecho, autor, resolução e motivo. As portas do Fio leem `fechada_em` para encontrar a disputa aberta. A recusa por irmã fica em memória, e o upload usa o retorno e `chamado_id` para decidir se grava a ocorrência. `app/colaboradores/views.py:549` · `app/ponto/services/fechamento.py:1705` · `app/chamados/models.py:2285` · `app/chamados/models.py:2334` · `app/chamados/services/fio.py:174` · `app/api/foto_recebida.py:126` |

**Escopo.** O delta c35→c36 troca um predicado da guarda e acrescenta provas. São zero `except` novos, zero fallbacks e zero contas novas de dia nesse delta. C7 conserva a decisão de fecho e a guarda compartilhada decide a execução automática. No acumulado, o texto usa a geometria existente, o D2 usa a lâmpada existente e o `ExitStack` protege o ato de recusa. A lavra estrita propaga a falha pelo `except` que já existia. `app/chamados/services/materializacao.py:1916` · `app/chamados/services/materializacao.py:2421` · `app/chamados/models.py:2078` · `app/chamados/models.py:3707` · `app/ponto/juiz_batida.py:125` · `app/chamados/veredito_lavrado.py:276`

**Folha.** O delta escreve zero números de folha diretamente. O caminho indireto é irmã preservada → plantio ou reuso → registrador → recálculo por dia da jornada → `FechamentoMensal` → leitura pelo TXT. O fecho também pode liberar a retomada de regularizações externas confirmadas. No passivo, a regeneração de exportada passa pela porta própria e exige plantio efetivo. Mudança concreta de horas, rubrica, valor, competência exportada ou TXT está [nao verificado]. `app/chamados/services/materializacao.py:2421` · `app/ponto/registro_batida.py:221` · `app/ponto/registro_batida.py:254` · `app/ponto/services/fechamento.py:2194` · `app/ponto/services/fechamento.py:1385` · `app/folha/export.py:825` · `app/chamados/signals.py:127` · `app/chamados/services/passivo_validado.py:528`

## 8. Mutantes e qualidade da prova

- O recorte fornecido registra **734 testes passando na candidata** e falha para os **12 mutantes entregues**. Os testes indicados cobrem M1–M3 no fecho e na medição, M4 no recibo, M5–M7 no texto, M8 na prova de plantio e M9–M12 na matriz de prontas. A aplicação dos `.patch`, a identidade Git dos hashes e a execução local em PostgreSQL estão [nao verificado]. `x_red_c36.txt:1` · `x_c36_r.md:9` · `app/chamados/tests/test_saida_noturna_c35_sem_banco.py:103` · `app/chamados/tests/test_saida_noturna_c35_sem_banco.py:117` · `app/chamados/tests/test_cef_c1_sem_banco.py:298` · `app/ponto/tests/test_atela_pergunta_sem_par.py:559` · `app/ponto/tests/test_atela_pergunta_sem_par.py:584`
- **Sobrevivente adicional reproduzido em memória.** Acrescentei ao predicado, só em memória, uma exclusão indevida da conversa cujo dia civil é **anterior** à janela. Os dois REDs da tranca passaram. Com uma conversa pronta de 24/10 e a colisão datada de 28/10 selecionando a disputa, a testemunha mudou de `([], False)` para `([21], True)`. O RED atual só põe a conversa com data civil **dentro** da janela, apesar de a resposta declarar dia fora. A porta de produção grava o dia civil da emissão e permite reusar a disputa. A falha é de cobertura. O predicado da c36 preserva esse caso. `app/chamados/tests/test_saida_noturna_c35_sem_banco.py:47` · `app/chamados/tests/test_saida_noturna_c35_sem_banco.py:117` · `app/chamados/tests/test_a27_recusa_com_dono.py:681` · `app/chamados/models.py:3341` · `app/chamados/services/disputa_emissao.py:1377` · `app/chamados/services/materializacao.py:2421`
- **Dublês e prova da base.** O novo RED Django adia a **primeira tentativa** de plantar com dublê. A validação, o fecho recusado e o POST posterior passam pelas portas reais do teste. No acumulado, o BUG-PAR mantém a colisão real e a asserção de rollback da irmã, mas passou a forçar `True` na leitura da lâmpada para exigir o terminal. A Central semeia o terminal com `update`. Esses dois testes provam, respectivamente, rollback sob lastro simulado e leitura de estado legado. O teste integrado do S148 cobre a decisão com lâmpada real em outro cenário. `app/chamados/tests/test_a27_recusa_com_dono.py:691` · `app/chamados/tests/test_a27_recusa_com_dono.py:728` · `app/chamados/tests/test_bug_par_projetado.py:297` · `app/chamados/tests/test_bug_par_projetado.py:954` · `app/chamados/tests/test_a27_recusa_com_dono.py:375`

## FILA

| Item | Origem, porta e efeito direto |
|---|---|
| JSON `disputas_fechadas` do upload | A base já publicava o número de disputas tratadas como fechadas. A guarda do acumulado acrescentou uma recusa alcançável pelos dois endpoints. O RED exige retorno `1` com a disputa aberta. O efeito direto é recibo HTTP incorreto. `app/api/foto_recebida.py:99` · `app/api/views.py:853` · `app/api/views_core.py:832` · `app/chamados/tests/test_cef_c1_sem_banco.py:311` |
| `remover_motivo` | A base já descartava o booleano de `fechar` e devolvia `estado='fechada'`. Há chamadores em signals de produção. O defeito direto é o recibo falso de fecho. `app/chamados/models.py:2518` · `app/escala/signals.py:174` · `app/colaboradores/signals.py:77` |
| Duas recusadas sem terminal | A espera mútua entrou na cadeia antes da c36 e foi posta expressamente em fila no brief. O lote e o passivo podem deixar validações após colisão sem terminal. As duas podem continuar segurando o fecho até plantio ou intervenção. Escrita de dinheiro errado, mudança de exportada ou corrupção silenciosa por essa espera estão [nao verificado]. `x_brief_c36.md:23` · `app/chamados/services/materializacao.py:2417` · `app/chamados/services/passivo_validado.py:615` · `app/chamados/tests/test_a27_recusa_com_dono.py:422` |
| Acervo fechado ou trancado | O escritor da base produzia `fato_ocupado` sem exigir a lâmpada. O acumulado exige `True` na origem e abre correção com trilha para as elegíveis. O próprio Vigia conta fechadas e trancadas, que ficam fora da correção de supervisão. A medição é leitura. Recuperação de #51467, estado de #56641 e zero do Vigia em produção estão [nao verificado]. `app/chamados/models.py:3707` · `app/chamados/juizes.py:1997` · `app/chamados/services/disputa_emissao.py:1730` · `app/chamados/services/vigia_fio.py:871` · `app/docs/BACKLOG.md:2581` |
| Recálculo ao validar conversa | A base já passava `perg.data_evento` cru ao recálculo. A validação da âncora pode assim solicitar recálculo pela competência do **pedido**, embora o plantio use o **dia declarado**. Há produtor na validação real. Alteração efetiva de valor, exportada ou dado em produção está [nao verificado]. `app/chamados/models.py:3341` · `app/chamados/services/validacao.py:829` · `app/chamados/services/materializacao.py:1794` · `app/ponto/services/fechamento.py:2188` |

## 12/12 19:43 · sessao 09b6d781a9bd · HOOK-STOP-9G-1012-1335 · verificador · origem=Code

RESUMO: vermelho | bloqueia 2 | proximo: fechar o texto e o censo da LEI-AKITA, resolver o enquadramento de 2N no aval e repetir a pré-verificação | onde: bin/disjuntor.py:500, bin/orcamento_contexto.py:108

## 1. Bloqueios da v13 e saldo da v14

| Bloqueio da v13 | Veredito |
|---|---|
| **1. Contrato escrito** | **Parcial.** A v14 corrige o erro de comparar com o tamanho total, delimita o piso pelo fim observado e descreve A como diferença de picos. `janela_exata` confirma bytes e offset após append com seek positivo. Ainda há promessas amplas nas docstrings entregues pelo diff inteiro. A de agentes promete motivo gravado e passagem na guarda. A de `_ler_cauda` dá a entender que descartar uma linha inteira resulta em `None`. `compact_dentro` mostra que um marco retido ainda produz `120000`. Essas duas imprecisões vieram antes da v14. Os contraexemplos são falha da trilha, DIFF/apply em curso e compact válido na parte retida. O dano é certificar um diagnóstico, uma liberação ou uma recusa que o código não garante. `x_laudo_preverif_v13.md:7–11` `x_decisao_laco_v13.md:9` `bin/orcamento_contexto.py:85–113,322–327,355–382` `bin/disjuntor.py:220–231,500–516` `bin/hook_stop_fila1.py:1275–1285` `bin/tests/test_disjuntor_agentes_em_fluxo.sh:64,157,251` `x_green.txt:5–6` |
| **2. Mordida do selo F** | **Fechado no escopo do laço.** Os dois casos com seek `14` chamam `le_cauda` diretamente e exigem `OSError` e exatamente um `read(2N)`. Os três casos de agentes exigem um aviso novo com o tipo e os quatro números da leitura. M8, M9 e M10 caem no recibo. A cobertura insuficiente já existia na v13. Seus produtores no selo são append e truncamento reais. A lacuna permitia perda do diagnóstico ou leitura até EOF antes da recusa. `x_decisao_laco_v13.md:10` `bin/tests/test_disjuntor_agentes_em_fluxo.sh:203–231,253–309` `x_mutantes.txt:8–10` |

**BLOQUEIO 1 — texto e censo.** Além das docstrings acima, o censo do commit omite `_prova_arquivo`, que consulta o `disjuntor.log` por caminho e inode para excluir a própria trilha como prova de espera. O `AVISO` pode passar a criar esse arquivo nos caminhos novos de recorte e falha. O leitor de metadados já existia na base. A omissão é da mensagem entregue e deixa incompleta a conferência do consumidor da trilha. A ocorrência desses cenários em produção fica [nao verificado]. `CLAUDE.md:22–30,58–66` `bin/disjuntor.py:220–231,509–516` `bin/hook_stop_fila1.py:765,795–814` `x_msg_commit.txt:32`

**BLOQUEIO 2 — escopo literal de `2N`.** O diff inteiro introduz um máximo físico de leitura de `8 MiB` e uma recusa ao atingi-lo, inclusive no EOF exato. O valor deriva da janela existente de `4 MiB`. A v12 já tinha a regra e a v14 a preserva, conforme o laço. O aval manteve a vedação a “teto novo” e o laço decidiu preservar o executável nesta volta. O enquadramento para pouso segue [nao verificado]. O produtor da recusa é um append suficiente entre `tell` e `read`. O dano é perder um resultado que podia estar disponível no EOF exato. `x_aval_corrigido.txt:3` `x_decisao_laco_v13.md:3,9,20` `CLAUDE.md:29–32,196–218` `bin/orcamento_contexto.py:65,103–113,153–163` `bin/tests/test_disjuntor_agentes_em_fluxo.sh:275–288` `x_red_contra_v12.txt:6`

## 2. Executável v13 → v14

**Nenhuma instrução operacional dos dois leitores mudou.** Em produção, o delta troca `__doc__` de `le_cauda` e `piso_do_ciclo`. `agentes_sem_entrega` fica fora do delta. A mudança executável está em F, que acrescenta chamadas e asserções. A trilha de falha em agentes e a recusa do helper já existiam na v13. `x_delta_v13_v14.patch:1` `x_laudo_preverif_v13.md:7–11` `bin/disjuntor.py:506–524` `bin/orcamento_contexto.py:103–113,370–382` `bin/tests/test_disjuntor_agentes_em_fluxo.sh:253–309`

## 3. Frases contra o código

| Texto | Veredito |
|---|---|
| **`le_cauda` — tupla de até `N`, seek `max(0,tam−N)`, um `read(2N)` e aceitação `tam−ini ≤ m < 2N`** | **Verdadeiras** para `N` inteiro positivo, como nas duas chamadas. `bin/orcamento_contexto.py:65,84–88,103–113,326` `bin/disjuntor.py:508–509` |
| **Arquivo estável devolve os últimos `min(tam,N)` bytes. Crescimento entra até onde o `read` alcança e desloca o começo.** | **Verdadeira** para arquivo estável. **Imprecisa** na frase sobre crescimento se lida sem a condição de sucesso: o bloco cheio é recusado, e o deslocamento só é calculado depois da validação. `bin/orcamento_contexto.py:89–96,103–113` |
| **Bloco cheio ou curto levanta, o fim é o observado, append posterior pode ficar fora e reescrita de comprimento suficiente pode passar.** | **Verdadeiras.** A validação usa os comprimentos observados. `bin/orcamento_contexto.py:93–97,103–113` |
| **Offset do primeiro byte, zero na cauda vazia, prefixo fora se positivo e soma de até `3N−1`.** | **Verdadeiras.** A soma conta os comprimentos dos dois blocos de bytes. `bin/orcamento_contexto.py:99–101,108–120` |
| **`piso_do_ciclo` — tokens do primeiro turno elegível ou `None`, registros válidos até o fim observado, descarte da primeira linha recortada mesmo inteira.** | **Verdadeiras.** O turno elegível é do assistente principal, excluídas as mensagens de erro de API e de modelo sintético. `bin/orcamento_contexto.py:116–120,304–327,342–380` |
| **Último compact retido. Clear desde o byte zero, com `/clear` nos primeiros 15 registros válidos ou início do arquivo.** | **Verdadeiras.** Entre os primeiros 15 dicionários JSON, vale a primeira ocorrência de `/clear` reconhecida. `bin/orcamento_contexto.py:304–313,330–339,370–380` |
| **Sem marco para compact, clear recortado, sem turno ou sem soma positiva dá `None`. Exceção de leitura ou interpretação dá `None`.** | **Verdadeiras** nas quatro condições enumeradas. **Imprecisa** quanto à interpretação: `ValueError` de JSON é tratado por linha. Um registro inválido pode ser pulado e o piso ainda sair. O `except` externo cobre a exceção que chega até ele. `bin/orcamento_contexto.py:299–313,342–352,365–382` |
| **Com `None`, mantém a pendência. Append posterior pode acrescentar marco ou turno.** | **Verdadeiras.** O hook só consome a pendência com inteiro positivo. `bin/hook_stop_fila1.py:1419–1426` `bin/orcamento_contexto.py:95–96,368` |
| **Cabeçalho do selo — identificação, saídas, chamadas e janela compartilhada.** | **Verdadeiras** para as saídas controladas do selo e para os caminhos indicados. `bin/tests/test_disjuntor_agentes_em_fluxo.sh:1–30,312–313` `bin/disjuntor.py:506–509` `bin/hook_stop_fila1.py:1280–1285,1422,1645–1654,1715–1719,1887` `bin/orcamento_contexto.py:65,322–327` |
| **Cabeçalho A–C — acréscimo de pico, ordem da checagem, `a2222222`, efeito na guarda e no B1.** | **Verdadeiras** para as amostras. C fixa o candidato B1 e B3. O impedimento independente de DIFF/apply continua no código. `bin/tests/test_disjuntor_agentes_em_fluxo.sh:75–140` `bin/hook_stop_fila1.py:1275–1285,1715–1719` `x_green.txt:1–4` |
| **Cabeçalho D–F — seleção do piso, pendência, semeadura integral e provas de borda.** | **Verdadeiras** como descrição do código e dos casos. D mede o retorno do piso. A manutenção da pendência é comprovada pelo chamador. E chama `semear_pisos` diretamente. F confere o motivo nas falhas de agentes exercitadas. `bin/tests/test_disjuntor_agentes_em_fluxo.sh:141–159,185–200,235–309` `bin/hook_stop_fila1.py:1419–1426` `bin/orcamento_contexto.py:385–405,496–500` |
| **Commit — título, obra e parágrafos frente à base.** | **Verdadeiros.** A janela, os retornos de agentes, regex, ordem e dedup, a seleção do piso, a pendência e a semeadura conferem. “Limita a leitura” descreve o pedido físico de até `2N` e a fatia devolvida de até `N` nesses leitores. `x_msg_commit.txt:1–13` `bin/disjuntor.py:506–524` `bin/orcamento_contexto.py:103–113,355–405,496–500` `bin/hook_stop_fila1.py:1419–1426` |
| **Commit — regra frente à v12, medida de A, nova trilha e prova de F.** | **Verdadeiros** no recorte descrito. A subtrai duas leituras de `ru_maxrss`. O aviso usa a porta existente com normalização e corte. F exige os quatro números da amostra após o prefixo, sem comparar o caminho. A autoria do trailer e o vínculo da mensagem ao objeto Git ficam [nao verificado]. `x_msg_commit.txt:15–34` `bin/disjuntor.py:220–231,509–512` `bin/orcamento_contexto.py:103–113` `bin/tests/test_disjuntor_agentes_em_fluxo.sh:75–108,253–309` `x_red_contra_v12.txt:6–10` |

## 4. O que o selo morde

- **`helper_passa_recortado` e `helper_enche_recortado`.** Após o seek `14`, restam respectivamente `2N+1` e `2N` bytes. Ambos exigem a recusa do próprio helper e um único pedido de `2N`. M8 registra um `read()` sem argumento e M10 aceita o bloco com seek positivo. Ambos morrem nos dois casos. `bin/tests/test_disjuntor_agentes_em_fluxo.sh:203–212,263–288,306–309` `x_prova.sh:21,23` `x_mutantes.txt:8,10`
- **`passa_do_teto`, `enche_no_fim` e `truncado`.** Cada caso exige `None`, um aviso acrescentado pela própria chamada e o detalhe numérico esperado. Os dois primeiros também exigem um único `read(2N)`. A v12 acerta os retornos e erra os avisos. M6 e M9 caem. O literal de M9 usa tamanho `73`, enquanto o lançamento preparado tem `66` bytes. Mesmo um literal ajustado para a saturação cairia em `truncado`, que exige outros valores. `bin/tests/test_disjuntor_agentes_em_fluxo.sh:179–180,236,253–281,292–309` `x_prova.sh:19,22` `x_red_contra_v12.txt:6–10` `x_mutantes.txt:6,9`
- **O caminho real.** F intercepta a abertura apenas do transcript do caso, delega `tell`, `seek` e `read` ao arquivo real e injeta a mudança imediatamente antes de ler. Helper, leitores e escrita da trilha são os da cópia. C fixa B3 e o estado dos disparos B1 e chama os consumidores reais. O selo mede esses caminhos com entradas controladas. `bin/tests/test_disjuntor_agentes_em_fluxo.sh:122–140,200–234,253–297` `bin/disjuntor.py:214–231,506–524`
- **FILA de cobertura — sobrevive recusar leitura curta só quando `ini == 0`.** Por inspeção, o mutante preserva as duas recusas de bloco cheio com seek positivo e as duas recusas curtas, ambas exercitadas com seek zero. Foi uma lacuna do selo anterior e permanece. O produtor modelável é truncar depois de um seek positivo, removendo um compact recente mas deixando um anterior mais seu turno na parte lida. O mutante poderia devolver o piso do ciclo anterior e consumir `piso_pendente`. O código entregue recusa esse bloco. Execução do mutante e produtor real [nao verificado]. `bin/orcamento_contexto.py:103–113,370–382` `bin/tests/test_disjuntor_agentes_em_fluxo.sh:223–231,283–309` `bin/hook_stop_fila1.py:1419–1426` `x_decisao_laco_v13.md:16`

## 5. Arquivo que cabe na janela

**Estável, com as duas leituras concluídas:** em agentes, decodificar com `replace`, normalizar LF/CRLF/CR e recompor o texto preserva a entrada das mesmas regex. No piso, retirar o separador de linha preserva os objetos JSON lidos em ordem. O selo confirma as bordas fornecidas, incluindo último registro sem quebra, JSON aberto para agentes e appends pequenos antes do `read`. IDs extraídos de JSON incompleto já ocorriam na base. `x_diff_inteiro_v14.patch:5` `bin/disjuntor.py:517–524` `bin/orcamento_contexto.py:116–120,304–327` `bin/tests/test_disjuntor_agentes_em_fluxo.sh:185–200,235–239` `x_red_contra_base.txt:12` `x_green.txt:6`

**Corrida abaixo de `N`: sim, diverge.** Nos truncamentos do selo, a base devolve `a1111111` e piso `5`; a v14 devolve `None` nos dois. A base viu a evidência após desaparecerem a entrega e o segundo marco. Nesses casos, os valores da base são menos seguros para decidir. Se a mesma corrida remover apenas espaços finais, a base ainda pode dar o resultado útil e a v14 recusa pela diferença de comprimento. A recusa veio antes desta volta. `os.truncate` é o produtor demonstrado, e o dano é a perda conservadora da resposta, mantendo o piso pendente ou retirando o impedimento por agente. Produtor real [nao verificado]. `bin/orcamento_contexto.py:103–113,370–382` `bin/tests/test_disjuntor_agentes_em_fluxo.sh:229–231,292–308` `bin/hook_stop_fila1.py:1280–1285,1419–1426` `x_red_contra_base.txt:12,21–22` `x_green.txt:6`

**Se cabia no `tell` e cruzou `N` durante a leitura**, a base fornece `a2222222` e piso clear `9` nas amostras, enquanto a v14 retorna `None`. A base tem a informação adicional nesses arquivos sintéticos porque lê o prefixo inteiro. O append é demonstrado pelo selo. A perda de disponibilidade é consequência do recorte pedido no aval. `x_aval_corrigido.txt:5–6` `bin/tests/test_disjuntor_agentes_em_fluxo.sh:223–228,240–246` `x_red_contra_base.txt:12–14` `x_green.txt:6`

## 6. Aval corrigido, linha por linha

| Linha | Entrega |
|---|---|
| **1–2. Rito, obra, substituição e pouso próprio** | **Parcial.** Obra identificada. A L-105 sustenta pouso próprio. O 1615 retira o 1540 e remete à posição 3 do 1032. Aplicação no `PROXIMO`, ordem viva e registro do laço no RELATO [nao verificado]. `x_aval_corrigido.txt:1–2` `x_aval_hook_9g_destrava_1212_1032.txt:1` `x_aval_hook_9g_retoma_1212_1615.txt:1` `app/docs/LEIS.md:133` `CLAUDE.md:196–218` `bin/tests/test_disjuntor_agentes_em_fluxo.sh:2` |
| **3. MANTIDO** | **Parcial.** Dois leitores de cauda, janela compartilhada, CLI integral e diff com os três arquivos previstos. O limite físico derivado fica no bloqueio 2. Equivalência à v6, composição com o comboio, trava livre e deploy `--sem-migrate` [nao verificado]. `x_aval_corrigido.txt:3,8` `x_diff_inteiro_v14.patch:1` `bin/orcamento_contexto.py:65,103–113,316–327,396,496–500` `bin/deploy.sh:31,64` |
| **4. Corrigido 1** | **Parcial.** Selo ajustado verde no recibo e pré-verificação entregue neste laudo. Bateria de host, aplicação da exceção dos três selos, inteira pela pista3 no SHA de pouso, opus final, `APROVA-DIFF` e efeito pós-pouso no RELATO [nao verificado]. A falta dos resultados externos de host e suite inteira fica fora da contagem. `x_aval_corrigido.txt:4` `x_green.txt:1–8` `x_aval_hook_9g_destrava_1212_1032.txt:1` `x_aval_hook_9g_retoma_1212_1615.txt:1` `CLAUDE.md:285–294` | [nao verificado]
| **5. Corrigido 2** | **Entregue no código.** Recorte ou falha dá `None` e tenta registrar o motivo pela trilha existente. Arquivo integral aceito preserva regex, ordem, dedup e `[]` quando não há vivos. A garantia de gravação da docstring está no bloqueio 1. `x_aval_corrigido.txt:5` `bin/disjuntor.py:220–231,506–524` `bin/tests/test_disjuntor_agentes_em_fluxo.sh:89–120,195–199,275–308` |
| **6. Corrigido 3** | **Entregue no comportamento.** O hook usa `_ler_cauda`. `_ler_transcript` é a porta integral usada pela semeadura. D/E confirma os resultados de compact, clear e semeadura. O hook só consome a pendência com piso positivo. `x_aval_corrigido.txt:6` `bin/orcamento_contexto.py:316–327,342–405,496–500` `bin/hook_stop_fila1.py:1419–1426` `bin/tests/test_disjuntor_agentes_em_fluxo.sh:141–159` |
| **7. Corrigido 4** | **Entregue no selo A/B e nos recibos.** O limite de `49.152 KiB` é checado antes da asserção sobre `None`. Base → v14 na amostra: agentes `152448 → 4096 KiB`, piso `78848 → 12288 KiB`. B confirma só `a2222222`. A origem histórica em `a78af99f9` [nao verificado]. `x_aval_corrigido.txt:7` `bin/tests/test_disjuntor_agentes_em_fluxo.sh:75–120` `x_red_contra_base.txt:1–7` `x_green.txt:1–3` |
| **8–9. Arquivos e commit** | **Arquivos entregues, commit parcial.** Os três blobs da cópia conferem com o diff fornecido. O trailer tem os seis campos e o censo está incompleto. SHA do objeto, ascendência e vínculo histórico dos recibos [nao verificado]. `x_aval_corrigido.txt:8–9` `x_diff_inteiro_v14.patch:1` `x_msg_commit.txt:32` `CLAUDE.md:58–66` | [nao verificado]

**Mecanismos.** Há um helper compartilhado para I/O e um parser compartilhado com a CLI. Os juízes existentes continuam sendo as regex de agentes e `_primeiro_turno` para piso. O `except` de agentes ganhou a captura de `e` e o aviso. O de piso e o tratamento de JSON foram reaproveitados. O índice `-1` de clear já era o caminho da base. O diff cria a validação física de comprimento, a recusa de clear recortado e os avisos. Zero segundo juiz, zero fallback novo, zero `except` adicional e zero cursor persistido novo. `x_diff_inteiro_v14.patch:5` `bin/disjuntor.py:506–524` `bin/orcamento_contexto.py:103–120,299–382`

## 7. LEI-AKITA e fila restante

**Completa na forma, parcial no conteúdo.** `origem` identifica o helper e agentes, e pode localizar também a nova decisão de clear em `piso_do_ciclo`. `testemunha` corresponde à cauda observada com offset e à leitura integral na semeadura. `RED` confere com os anexos: 18 falhas contra a base, três contra a v12 e M1–M10 com `rc=2`. A precedência histórica do RED e a identidade dos objetos usados ficam [nao verificado]. O script resolve a base por `merge-base HEAD main` e usa arquivos da cópia, sem gravar os SHAs nesses recibos. `quem-mais-le` acerta os consumidores enumerados e deixa de fora a consulta de metadados da trilha. `juizes novos=0` e `padrao=n/a (instrumento)` conferem. `x_msg_commit.txt:32` `x_prova.sh:1–12` `x_red_contra_base.txt:23–24` `x_red_contra_v12.txt:7–11` `x_mutantes.txt:1–10` `bin/orcamento_contexto.py:316–327,342–405` `bin/hook_stop_fila1.py:795–814` `bin/disjuntor.py:4425–4433,4540–4544` `CLAUDE.md:22–32,58–66`

- **FILA — alinhamento, saturação exata e ordem do selo.** O diff anterior à v14 já podia descartar um marco inteiro na borda ou recusar em EOF exato, com perda de piso. O alinhamento da janela e o append do selo produzem essas bordas. O selo também aceita uma regressão que ordene lexicograficamente os IDs, pois os sobreviventes das amostras já aparecem nessa ordem. Com lançamentos vivos em ordem diferente, a guarda pode exibir outros IDs entre os três primeiros. O laço destinou essas bordas e a lacuna de ordem à fila. `x_decisao_laco_v13.md:16` `bin/orcamento_contexto.py:103–120,370–382` `bin/tests/test_disjuntor_agentes_em_fluxo.sh:195–199,275–291` `bin/disjuntor.py:518–524` `bin/hook_stop_fila1.py:1282–1285`
- **FILA condicional — demais leitores do Stop.** `medir_contexto` e `ultima_fala` já tinham seek seguido de `read()` sem tamanho. `inicio_do_transcript` e B3 incremental já podiam percorrer dados até encontrar a condição de parada. Um append grande ou uma busca sem parada cedo pode aumentar RSS ou tempo. Pelo 1615, abaixo de 100 MB no Stop real a fatia vai ao BACKLOG, e acima disso volta à obra. Medição pós-pouso e enquadramento [nao verificado]. `bin/orcamento_contexto.py:153–163,200–212,416–426` `bin/disjuntor.py:906–934,2755–2766` `x_aval_hook_9g_retoma_1212_1615.txt:1`

Verificação em somente leitura. `bash -n` passou. Os resultados funcionais, os mutantes executados e o RSS citados vêm dos anexos. A reexecução integral do selo nesta cópia fica [nao verificado], pois o selo cria e remove temporários. `bin/tests/test_disjuntor_agentes_em_fluxo.sh:22–28` `x_green.txt:1–8` `x_mutantes.txt:1–10`

## 12/12 19:32 · sessao 712bb7d7dca6 · HOOK-STOP-9G-1012-1335 · leitura · origem=Code

RESUMO: vermelho | bloqueia 2 | proximo: CONTINUAR: fechar o texto do contrato e a prova no selo F, no escopo da v12, e repetir a pré-verificação | onde: bin/orcamento_contexto.py:90, bin/tests/test_disjuntor_agentes_em_fluxo.sh:265

**DECIDIDO PELA LEI, PARADA 3(c): CONTINUAR | contestável.** Os dois laudos contam 2 e têm `bin/orcamento_contexto.py` em `onde:`. A v12 já reduziu a volta à trilha, à documentação e à prova da leitura existente. A v13 fechou a falta de trilha demonstrada. O saldo cabe em texto e selo, dentro do recorte já decidido. Antes de abrir outro construtor, o Code confere a decisão e registra a linha do disparo no RELATO. `CLAUDE.md:167–172,196–211` `x_laudo_preverif_v12.md:1` `x_laudo_preverif_v13.md:1,7–11` `x_decisao_laco_v12.md:3`

## 1. O que segura o pouso [nao verificado]

| Bloqueio da v13 | Efeito e decisão |
|---|---|
| **1. Contrato escrito** | **Texto.** As docstrings, o cabeçalho e a mensagem certificam mais do que o código: a leitura curta compara com `tam - ini`, o piso trabalha com o fim observado, e A mede a diferença entre dois picos do subprocesso. Corrigir essas frases preserva as respostas da v13. Segura pelo núcleo da LEI-AKITA, que exige rótulo fiel à medida, escopo literal e mensagem fiel à cura. `bin/orcamento_contexto.py:84–102,344–364` `bin/tests/test_disjuntor_agentes_em_fluxo.sh:7–14,74–107` `CLAUDE.md:22–32,58–66,163–166` |
| **2. Mordida do selo F** | **Cobertura.** O F confere `read(2N)` com início zero e conta o prefixo do aviso. O mutante com `read()` só após seek positivo pode alocar até EOF antes de recusar. O mutante do detalhe fixo pode apagar o diagnóstico conservando `None` e `OSError:`. Os casos propostos exercitam o helper e a trilha existentes, preservando as respostas da v13. Segura pelo RED adversarial da LEI-AKITA, pelo Corrigido 2 e pelo rito que manda corrigir achado procedente e chamar o verificador de novo. Efeito desses mutantes em produção [nao verificado]. `bin/orcamento_contexto.py:92–102` `bin/disjuntor.py:509–516` `bin/tests/test_disjuntor_agentes_em_fluxo.sh:248–280` `CLAUDE.md:22–30` `x_aval_corrigido.txt:5` `.claude/skills/cura-e-selos/SKILL.md:38–48` |

**O efeito observável da v13 frente à v12 é o diagnóstico de agentes.** Nos casos anexados, agentes e piso mantêm os mesmos retornos. A v13 muda o texto do `OSError` e tenta registrar seu tipo e detalhe na trilha. Com `None`, B1 omite `TaskStop`, a guarda deixa de apontar agente após a checagem independente de DIFF/apply, e o orçamento mantém a pendência do piso. Escrita efetiva da trilha e ocorrência dessas corridas em produção [nao verificado]. `x_laudo_preverif_v13.md:7` `x_green.txt:3–6` `bin/disjuntor.py:220–231,509–516` `bin/hook_stop_fila1.py:1275–1285,1419–1426,1715–1719`

**A Pétrea decide o rito.** O diff inteiro toca `disjuntor.py`, e o delta proposto ainda toca um selo que o nomeia. A obra é mão única, com construtor opus no rito antigo, opus final completo e `APROVA-DIFF` antes do merge. O pouso é próprio pela L-105. Para esta obra, o Corrigido 1 pede selo ajustado e bateria aplicável verdes, nova pré-verificação após a correção e inteira verde antes do opus. O 1032 relata a exceção dos três selos por teto e exige prova integral no SHA do pouso. Recibos, aplicação da exceção à bateria, trava livre, ordem viva e `PROXIMO` atuais, `APROVA-DIFF` e deploy `--sem-migrate` [nao verificado]. O 1615 retira o 1540 e remete à posição 3 do 1032. `bin/codex_pergunta.sh:293–302` `bin/tests/test_disjuntor_agentes_em_fluxo.sh:7–9` `CLAUDE.md:146–150,163–166,196–203,285–294` `app/docs/LEIS.md:133` `x_aval_corrigido.txt:3–4` `x_aval_hook_9g_destrava_1212_1032.txt:1` `x_aval_hook_9g_retoma_1212_1615.txt:1`

**A lista do que falta** comporta as bordas e lacunas residuais triadas, com motivo e anexo ao opus, que pode reclassificá-las. O princípio de pousar com a lista vale para mão dupla. Para os demais leitores do Stop, o 1615 manda BACKLOG se o Stop real ficar abaixo de 100 MB e cura nesta obra se ficar acima. A medição pós-pouso em `time_stop.log`, com arquivo e hora no RELATO, fecha a obra como instrumento. Medição e enquadramento [nao verificado]. `CLAUDE.md:158–166,293–294` `.claude/skills/cura-e-selos/SKILL.md:38–51` `.claude/skills/raias-e-pouso/SKILL.md:67–72` `x_decisao_laco_v12.md:36–37` `x_aval_hook_9g_retoma_1212_1615.txt:1`

## 2. Menor diff contra a v13

Trocar as duas docstrings, o cabeçalho e a descrição de F, ajustar F na própria bateria e substituir a mensagem. O delta executável fica no selo. A leitura da v13 serve de referência, inclusive a recusa já existente de bloco cheio. `bin/orcamento_contexto.py:84–102,344–364` `bin/tests/test_disjuntor_agentes_em_fluxo.sh:1–20,161–163,253–282` `x_msg_commit.txt:1–17`

**Docstring de `le_cauda`** — `bin/orcamento_contexto.py:65,84–109`

```python
    """Devolve (bytes, offset) da cauda, com ate nbytes bytes, para nbytes positivo.

    A partir do tamanho observado, busca ini = max(0, tam - nbytes) e faz um
    read(2 * nbytes). Aceita m bytes lidos quando tam - ini <= m < 2 * nbytes.
    Em arquivo estavel com leitura bem-sucedida, devolve os ultimos
    min(tam, nbytes) bytes. Se o arquivo crescer, entram os bytes que o read
    alcancar, e o excedente acima de nbytes desloca o inicio devolvido.

    Levanta OSError se o bloco encher, inclusive no EOF exato, ou se faltarem
    bytes do trecho que restava a partir de ini, como num truncamento nesse
    trecho antes do read. Em caso de sucesso, o fim e o observado pelo read.
    Um append posterior pode ficar de fora. Truncar e reescrever com comprimento
    suficiente pode passar pela checagem de tamanho.

    O offset devolvido e o do primeiro byte da fatia, ou zero para a cauda
    vazia. Se for positivo, o prefixo ficou fora. No sucesso, a soma dos
    comprimentos do bloco lido e da fatia e de ate 3 * nbytes - 1 bytes.
    """
```

**Docstring de `piso_do_ciclo`** — `bin/orcamento_contexto.py:293–364` `bin/hook_stop_fila1.py:1419–1426`

```python
    """Devolve os tokens do primeiro turno elegivel do ciclo, ou None.

    O hook usa os registros validos de _ler_cauda ate o fim observado
    pelo read. Em cauda recortada, a primeira linha e descartada, mesmo
    se estiver inteira. Para compact, usa o ultimo compact_boundary entre
    os registros retidos. Para clear, exige a janela desde o byte zero:
    usa o /clear encontrado nos primeiros 15 registros validos ou toma
    o inicio do arquivo como inicio do ciclo.

    Falta de marco para compact, clear recortado, falta de primeiro turno
    elegivel, usage sem soma positiva nesse turno ou excecao de leitura ou
    interpretacao resultam em None. Com None, o hook mantem piso_pendente.
    Um append posterior ao read pode acrescentar outro marco ou turno.
    """
```

**Cabeçalho do selo** — `bin/tests/test_disjuntor_agentes_em_fluxo.sh:1–20,74–159,187–282` `bin/orcamento_contexto.py:92–109,305–364,378,478–482`

```bash
#!/usr/bin/env bash
# SELO: AGENTES-EM-FLUXO (HOOK-STOP-9G-1012-1335, aval HOOK-9G-FINALIZA-1112-1955 corrigido, itens 2 a 4).
# exit 0 = casos passaram; exit 2 = caso falhou; exit 1 = leitor ausente.
#
# No hook, disjuntor.agentes_sem_entrega (guarda de /clear e B1) e
# orcamento_contexto.piso_do_ciclo (Stop e PreToolUse, via _ler_cauda)
# usam le_cauda com a janela compartilhada de _CAUDA_BYTES.
#   A  Cada subprocesso mede o acrescimo de ru_maxrss da chamada, com limite
#      de 49152 KiB. Em agentes, o limite e checado antes de exigir None
#      e o aviso de prefixo ausente na amostra grande.
#   B  Na amostra que cabe inteira, agentes devolve so a2222222.
#   C  Na amostra grande, None retira o impedimento por agente e o recado
#      TaskStop. Na pequena, ambos apontam a2222222.
#   D  Compact usa o ultimo marco retido e exige usage positivo no primeiro
#      turno elegivel. Clear exige janela desde o byte zero. A falta de prova
#      da None, e o hook mantem a pendencia.
#   E  O selo chama semear_pisos, usado por --semear-pisos, e confirma o
#      marco achado pela leitura integral de _ler_transcript.
#   F  Exercita quebras de linha, EOF observado, append e truncamento.
#      Confere bytes e offset da cauda, pedido e recusa do helper em bloco
#      cheio e motivo na trilha de agentes nas falhas exercitadas.
```

Em F, substituir também o comentário genérico de `:161–163` por `# F -- quebras de linha, bordas do JSONL, append e truncamento entre tell e read.` Os casos estáveis, os appends e as recusas têm expectativas próprias no mesmo bloco. `bin/tests/test_disjuntor_agentes_em_fluxo.sh:161–163,187–200,236–282`

**Mensagem inteira do commit** — o RED da base é o anexo da v13, o RED contra a v12 é o registrado no laudo, e o trailer vem da mensagem fornecida. O vínculo histórico dos recibos ao SHA e a execução do selo ajustado ficam [nao verificado]. `CLAUDE.md:22–32,58–66` `x_red_contra_base.txt:1–23` `x_laudo_preverif_v13.md:7` `x_msg_commit.txt:15–17` [nao verificado]

```text
HOOK-STOP-9G: limita a leitura do transcript e registra a falta de prova

OBRA: HOOK-STOP-9G-1012-1335

Frente à base, agentes_sem_entrega e o piso do hook passam a usar a
janela compartilhada de 4 MiB. Agentes devolve None com prefixo
recortado ou falha ao obter a cauda. Com a janela desde o byte zero,
preserva regex, ordem de lançamento e deduplicação.

O piso do hook usa _ler_cauda. Para compact, usa o último marco retido
e o primeiro turno elegível depois dele. Para clear, exige a janela
desde o byte zero. Ausência de prova dá None e mantém piso_pendente.
A semeadura por --semear-pisos lê o transcript integral.

Frente à v12, le_cauda conserva a regra de leitura. A partir de ini,
faz um read(2N) e aceita tam - ini <= bytes_lidos < 2N. Devolve até N
bytes com seu offset, até o fim observado pelo read. Recusa bloco
cheio inclusive no EOF exato e bloco curto para o trecho que restava
a partir de ini. A régua de RSS do selo A mede o acréscimo ao pico de
cada subprocesso na amostra.

Frente à v12, agentes_sem_entrega passa a enviar à trilha existente
o tipo e o detalhe da falha ao obter a cauda. Se a trilha estiver
gravável, o aviso fica no disjuntor.log com a normalização e o corte
já aplicados pela trilha. O retorno nessa falha continua sendo None. [nao verificado]

F confere o deslocamento exato da fatia e a recusa de bloco cheio.
Com seek positivo, chama le_cauda diretamente e exige um read(2N)
tanto no EOF exato quanto com bytes por ler. Em agentes, exige um
aviso da própria chamada com os dados da leitura que falhou.

LEI-AKITA: origem=bin/orcamento_contexto.py::le_cauda e bin/disjuntor.py::agentes_sem_entrega, testemunha=bytes da cauda até o fim observado pelo read com offset no hook e transcript integral na semeadura, RED=bin/tests/test_disjuntor_agentes_em_fluxo.sh (x_red_contra_base.txt registra 16 falhas da versão anexada e x_laudo_preverif_v13.md registra passa_do_teto, enche_no_fim e truncado vermelhos contra a v12), quem-mais-le=hook_stop_fila1._guarda_clear e _disjuntor_contido (B1) / _orcamento (Stop e PreToolUse) / _ler_transcript de semear_pisos (--semear-pisos) / disjuntor.ler e _censo_24h (ESTADO) e selo A/F leem a trilha, juizes novos=0, padrao=n/a (instrumento)

Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>
```

## 3. Casos do selo F

Substituir de `def na_trilha(f):` até `piso_truncado`, mantendo `TRILHA` acima. `crescendo`, `encolhendo`, `Muda` e `caso` são os existentes. Nos dois casos diretos, o tamanho inicial é `N+14`, o seek é `14` e, depois do append, restam `2N+1` ou `2N` bytes a partir dele. O teste exige a recusa do próprio `O.le_cauda` e o argumento efetivamente recebido pelo `read`. Os três avisos comparam o trecho novo da trilha com números dados pelas amostras. A parte numérica vem antes do caminho, que pode ser cortado pela trilha. `bin/tests/test_disjuntor_agentes_em_fluxo.sh:175–179,201–232,242–271` `bin/orcamento_contexto.py:92–102` `bin/disjuntor.py:220–231,509–512`

```python
def na_trilha(f, lidos, inicio, tamanho):
    antes = open(TRILHA, encoding='utf-8').read() if os.path.exists(TRILHA) else ''
    v = f()
    novo = open(TRILHA, encoding='utf-8').read()[len(antes):] if os.path.exists(TRILHA) else ''
    aviso = ' AVISO agentes_sem_entrega nao sei: falha ao obter a cauda: '
    detalhe = ('OSError: read sem prova do fim: %d bytes lidos de %d pedidos '
               'a partir de %d, tamanho visto %d, em ' % (lidos, 2 * N, inicio, tamanho))
    return '%s avisos=%d detalhe=%s' % (v, novo.count(aviso), (aviso + detalhe) in novo)

def um_read(f):
    pedidos.clear()
    v = f()
    return '%s read_2N_uma_vez=%s' % (v, pedidos == [(2 * N,)])

def recusa_cauda(p):
    try:
        O.le_cauda(p)
    except OSError:
        return 'OSError'
    return 'aceitou'

passa, exato = um_so + b'x\n' * N, um_so + b'x' * (2 * N - len(um_so))
caso('passa_do_teto', lambda: na_trilha(
    lambda: um_read(lambda: crescendo('f_teto.jsonl', passa, len(um_so), agentes)),
    2 * N, 0, len(um_so)))
caso('enche_no_fim', lambda: na_trilha(
    lambda: um_read(lambda: crescendo('f_exato.jsonl', exato, len(um_so), agentes)),
    2 * N, 0, len(um_so)))

prefixo = b'z\n' * 7
exato_recortado = prefixo + exato
for nome, cru in (('helper_passa_recortado', exato_recortado + b'x'),
                  ('helper_enche_recortado', exato_recortado)):
    caso(nome, lambda: um_read(lambda: crescendo(
        'f_%s.jsonl' % nome, cru, N + len(prefixo), recusa_cauda)))

caso('um_byte_antes', lambda: crescendo(
    'f_menos1.jsonl', exato[:-1], len(um_so), lambda p: O.le_cauda(p)[1] == N - 1))
fim = b'{"t": "<task-id>a1111111</task-id><status>completed</status>"}\n'
caso('truncado', lambda: na_trilha(
    lambda: encolhendo('f_trunc.jsonl', um + fim, len(um), agentes),
    len(um), 0, len(um + fim)))
um_marco = BOUND + b'\n' + turno(5) + b'\n'
caso('piso_truncado', lambda: encolhendo('f_ptrunc.jsonl', dois, len(um_marco), compact))
```

Substituir a cauda do `for esp`, a partir de `janela_exata=True`, mantendo o `grep -qxF` existente. `bin/tests/test_disjuntor_agentes_em_fluxo.sh:275–282`

```bash
           janela_exata=True 'passa_do_teto=None read_2N_uma_vez=True avisos=1 detalhe=True' \
           'enche_no_fim=None read_2N_uma_vez=True avisos=1 detalhe=True' \
           'helper_passa_recortado=OSError read_2N_uma_vez=True' \
           'helper_enche_recortado=OSError read_2N_uma_vez=True' \
           um_byte_antes=True 'truncado=None avisos=1 detalhe=True' piso_truncado=None; do
```

O `read()` condicional deixa `pedidos == [()]` nos dois casos novos, mesmo se o helper ainda levantar `OSError`. Um detalhe literal idêntico ao de saturação ainda falha em `truncado`, que exige outros valores para bytes lidos e tamanho visto. O inverso falha nas saturações. A comparação usa o aviso que saiu da chamada real, com expectativa calculada a partir da amostra. Esse resultado é por inspeção. Execução dos dois mutantes e GREEN do selo ajustado [nao verificado]. `bin/tests/test_disjuntor_agentes_em_fluxo.sh:204–232,254–281` `bin/orcamento_contexto.py:92–102` `bin/disjuntor.py:220–231,509–512`

## 4. Conferência contra os dois laudos

| Frase ou caso proposto | Conferência |
|---|---|
| **`le_cauda`: “a partir do tamanho observado”, `tam - ini <= m < 2N`, “arquivo estável”.** | Fecha o erro do tamanho total da v13. Com 12 MiB estáveis, o seek fica em 8 MiB, restam 4 MiB e o helper aceita. A fórmula mantém o limite físico descrito no laudo da v12. `bin/orcamento_contexto.py:65,92–102` `x_laudo_preverif_v12.md:7` |
| **“Bytes que o read alcançar”, “bloco encher”, “truncamento nesse trecho”, “fim observado”, “reescrever com comprimento suficiente”.** | Cobre os três resultados da corrida: append aceito e recortado, saturação recusada mesmo no EOF exato e leitura curta recusada. Append posterior e reescrita que repõe o comprimento ficam fora da prova de atualidade. `bin/orcamento_contexto.py:92–102` `bin/tests/test_disjuntor_agentes_em_fluxo.sh:224–232,248–271` |
| **“Offset do primeiro byte”, “prefixo ficou fora”, “soma dos comprimentos”.** | `ini + sobra` é o offset exato, como `janela_exata` demonstra. `2N−1` mais uma fatia de `N` dá `3N−1` bytes de conteúdo. Decodificação, lista e objetos JSON têm custo próprio. Isso fecha a promessa de memória apontada na v12. `bin/orcamento_contexto.py:98–109,293–316` `bin/tests/test_disjuntor_agentes_em_fluxo.sh:248–252,267` `x_mutantes.txt:5,7` |
| **Piso: “registros válidos”, “primeira linha descartada”, “último marco retido”, “clear desde o byte zero”, “primeiro turno elegível”, “None mantém a pendência”.** | A ordem das frases acompanha o código: normaliza e descarta a borda, carrega objetos JSON, escolhe o marco e julga o primeiro turno após ele. `clear` recortado retorna cedo. O fallback sem `/clear` usa índice `-1`. Append posterior pode trazer outro marco, a lacuna textual da v13. `bin/orcamento_contexto.py:105–109,293–364` `bin/hook_stop_fila1.py:1419–1426` |
| **Cabeçalho: chamada da cauda, medida de A e alcance de B–F.** | O hook chama `_ler_cauda`, E chama `semear_pisos`, e `--semear-pisos` despacha para essa função. A subtrai `ru_maxrss` de antes do valor de depois e, em agentes, checa o limite antes de cobrar `None`. Os casos de B–F sustentam as expectativas descritas. `bin/orcamento_contexto.py:305–316,378,478–482` `bin/tests/test_disjuntor_agentes_em_fluxo.sh:74–159,187–282` |
| **Commit: “frente à base”, “frente à v12”, “se a trilha estiver gravável”, RED e censo.** | Explicita a mudança do piso no diff inteiro, a regra de leitura mantida frente à v12 e a condição para a linha de aviso ficar gravada. Inclui os consumidores do retorno e quem percorre a trilha adicional no ESTADO. Para a versão anexada, base → v13 foi `152448 → 4096 KiB` em agentes e `79104 → 12160 KiB` no piso, na amostra. O laudo registra os três REDs da v12. Cronologia e novos recibos [nao verificado]. `bin/disjuntor.py:220–231,506–524,4425–4433,4540–4544` `bin/gerar_estado.py:295–301` `x_red_contra_base.txt:1–6,23` `x_green.txt:1–2` `x_laudo_preverif_v13.md:7` |
| **F: recusa direta, seek positivo e detalhe da chamada.** | Cobre a lacuna da v12 de observar só `None` e as duas lacunas da v13: inspecionar o pedido só com seek zero e aceitar qualquer detalhe depois de `OSError:`. Conserva as expectativas que derrubam M1–M7 no recibo da v13. Reexecução [nao verificado]. `bin/tests/test_disjuntor_agentes_em_fluxo.sh:204–232,248–282` `x_mutantes.txt:1–7` |

**O que um verificador novo ainda poderia bloquear:**

- **Escopo literal de “teto novo”.** `2N` deriva de `N`, mas frente à base é um limite físico de I/O com condição nova de recusa. A interpretação adotada para **CONTINUAR** é a do laço da v12: manter essa leitura para corrigir texto e prova. O aceite para **pousar** sob o MANTIDO segue [nao verificado]. Se a vedação literal abranger esse limite derivado, o texto e o selo deixam a candidata bem descrita, e a condição do aval ainda segura o pouso. `x_aval_corrigido.txt:3` `x_decisao_laco_v12.md:20,26` `CLAUDE.md:29–32,200–218` `bin/orcamento_contexto.py:65,92–102`
- **Garantias nos textos adjacentes.** `_ler_cauda` pode ser lida como promessa de `None` sempre que descarta a primeira linha, embora um `compact_boundary` retido possa dar piso. A docstring de agentes também afirma motivo na trilha e guarda livre de forma ampla. O arquivo da trilha pode falhar e a guarda tem impedimento independente de DIFF/apply. São pontos que um verificador pode cobrar ao ler o diff inteiro. `bin/orcamento_contexto.py:311–316,352–364` `bin/disjuntor.py:220–231,500–516` `bin/hook_stop_fila1.py:1275–1285`
- **Bordas e prova de pouso.** Descartar uma primeira linha inteira pode perder um marco, saturar no EOF exato pode perder um piso disponível, e o selo atual de ordem aceita ordenar sobreviventes que já vêm em ordem crescente. Esses pontos constam da fila dos laudos e seguem ao opus com a triagem. Um RED procedente no diff ajustado, uma inteira vermelha ou a falta de `APROVA-DIFF` seguram o pouso. O Stop real abaixo de 

[truncado em 20000 de 20550 caracteres]

## 12/12 19:31 · sessao 82cf856bfccf · PAR-POUSO-1212-1925 · verificador · origem=Code

RESUMO: verde | proximo: registrar o desenho pelo aval 1925 e certificar a he_c9 antes do pouso | onde: x_vivo_relato_prompts.md:3685 [nao verificado]

O verde é do **aval**, com as correções de redação abaixo. A **he_c8 está vermelha no selo S4**. O último estado fornecido registra a he_c9 em construção, ainda com inteira e opus final pela frente. `x_vivo_relato_prompts.md:3685` [nao verificado]

**1. Comps 08 a 11 — CONFERE o alcance. DIVERGE — REDAÇÃO se “gravado intocado” for lido como trava permanente.** A apuração seleciona a versão pelo fim da janela da empresa. No 12x36 abrangido pela cura, vale o seguinte. `app/ponto/services/cartorio.py:163–165,286–307` · `app/core/regua_cct.py:449–453` · `app/ponto/motor_calculo_v2.py:2796–2797,3330–3339,3348–3376`

| Comp. | Versão selecionada | Desconto do previsto |
|---|---:|---|
| 08 | Sem versão declarada (`None`) | Por par |
| 09 | 1 | Por par. A Pauta DP compara com a v6 em memória. |
| 10 | 4 | Por par |
| 11 | 6 | Uma vez por jornada com mais de um par elegível e previsto conhecido |

`app/ponto/services/cartorio.py:163–165,303–307` · `app/ponto/motor_calculo_v2.py:3321–3327,3348–3376` · `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:151–167`

A tela **Recalcular** chama o escritor para a competência escolhida. Eventos também chamam o escritor pela competência do fato. O cron `gerar_celulas` trabalha na janela corrente e pode agendar o mensal a partir das células escritas. A guarda do recálculo cobre a **09 nas empresas com exportação vigente**. A **08 e a 10** podem ser recalculadas pelas portas normais. Há ainda um sinal de escala que pode limpar `previsto_em` e atualizar `atualizado_em` nas três competências, sem recalcular rubricas nessa operação. Escrita efetiva em produção depois do pouso [nao verificado]. `app/ponto/views.py:1250–1276` · `app/ponto/services/fechamento.py:39–53,1094–1102,1383–1408,1881–1893,1968–1974,2203–2210` · `app/config/crons.py:468,1235–1244` · `app/ponto/management/commands/gerar_celulas.py:290–300` · `app/ponto/portas/celula.py:975–984` · `app/escala/signals.py:137–146`

**Texto corrigido:** “Neste pouso, preservar o gravado de 08, 09 e 10. A cura da HE tem horizonte 2026-11. Abaixo dele, fato novo segue a regra da competência e a guarda aplicável. A lista de 08 e 10 vai ao DP como aviso, sem código novo.” São **2 colaboradores na 08 e 3 na 10**. A referência da L-124 na cópia é `app/docs/LEIS.md:147`. `x_aval.txt:1` · `x_he_12x36_1530.txt:1` · `x_dias_que_mudam.txt:10–12`

**2. Desenho do C9 — DIVERGE — REDAÇÃO, versão e nome.** A pergunta existe e ainda aparece sem `RESPONDIDA` no topo. O V2 item 1 respondeu pelo pareamento do juiz do turno. O **DOIS-BANG-V3-1012-1520 item 1** substituiu o V2 inteiro, manteve essa origem para todos os leitores e deixou a implementação a cargo do construtor. `x_vivo_relato_prompts.md:110,133,3666–3667`

**Texto corrigido:** “O DOIS-BANG-V3-1012-1520 item 1 mantém o C9 pelo juiz do turno em todos os leitores. Na he_c8, o mapa local `pares_c9` vem de `_turnos_do_juiz`, e `calcular_mes` publica `PeriodoCalculo.c9`, que o calculador lê.” Os leitores do mensal e o calculador usam esse C9 publicado. A Gestão consulta `turnos_do_colab` em separado, pelo mesmo `parear_turnos`, com sua própria carga e janela. Paridade dos pares em toda a frota [nao verificado]. `app/ponto/motor_calculo_v2.py:1047–1072,2699–2726,2907–2923,3473,3598,3851,3869,3962` · `app/ponto/calculador/alimentacao.py:116–119,608–632` · `app/ponto/services/teto_na_lista.py:53` · `app/ponto/turnos.py:1643–1645,2079–2082`

**3. B3 — CONFERE a condição de soltura. DIVERGE — REDAÇÃO no registro da resposta.** O armamento por reprovação de desenho está documentado, inclusive na reprovação posterior ao V3. A trilha fornecida deixa o estado operacional atual [nao verificado]. Para a soltura prevista no aval, registrar a pergunta como **`RESPONDIDA por PAR-POUSO-1212-1925`**, com a linha `DESENHO` prevista na regra de registro. O carimbo precisa alcançar o disparo e a última reprovação de desenho. O topo precisa estar sem pergunta aberta da obra. O opus final independente precisa abrir e aprovar depois do aval, com `ERRO-BOBO PAR-PELO-TURNO` e a árvore inteira no handback. O merge confere essa árvore fora de `app/docs/`. `x_vivo_relato_prompts.md:133,1511` · `x_aval.txt:1` · `.claude/skills/paradas-e-avais/SKILL.md:29–39` · `bin/disjuntor.py:1121–1139,1162–1192,1978–1995,2407–2417`

**4. Cinco pousos — CONFERE.**

| Obra | Commit de pouso | Fatia remanescente | [nao verificado]
|---|---|---|
| `SMOKE-CHROMIUM-ENCERRA-0` | `557110fab` | Aberta [nao verificado]. `x_vivo_backlog.md:849` |
| `BECO` | `703fa07b3` | `BECO-FATIA-3-EXPORT-FORA` aberta, com a ATELA como pré-requisito registrado. `app/docs/RELATO.md:929,989` · `x_vivo_backlog.md:1536` |
| `EXPIRACAO-DA-ABERTA-COPIA-ANTIGA` | `20fc5accd` | Aberta [nao verificado]. `x_vivo_backlog.md:1227` |
| `CURA-DE-FASE-NO-OP-APOS-FALHA` | `e8b7816b9` | Fatia 2 dos sinais, prevista para depois do pouso da E4B. `app/docs/RELATO.md:874` · `app/docs/PROMPTS.md:3582` · `x_vivo_backlog.md:2903` |
| `RESOLVER-PASSA-NA-FRENTE` | `a103bd362` | O restante nomeado, `RESOLVER-F1`, também pousou em `880cabf6b`. Outra fatia aberta [nao verificado]. `x_vivo_backlog.md:1999,2156` · `app/docs/BACKLOG.md:2522` |

**5. ORDEM VIVA — CONFERE.** A linha de ordem inteira, o marcador e o carimbo RAIAS devem usar o mesmo ID e entrar no mesmo commit. Preservar a ordem relativa dos demais itens, o comboio PAR–INTERVALO e a FOLHA, a precedência da CADEIA sobre SOBRA quando elegível, os pré-requisitos e motivos de espera, a posição da EC141, as raias SOBRA e INSTRUMENTO e o PAREI. Preservar também os construtores em curso e os portões do rito. As fatias remanescentes continuam nas suas entradas do BACKLOG. Adotei `ORDEM-VIVA-1212-1925` como ID da nova linha e usei o identificador `[nome]-NA-IMPRESSAO` da cópia. `x_aval.txt:1` · `x_vivo_backlog.md:1999` · `app/docs/BACKLOG.md:8–9,1533,2880` · `app/docs/PROMPTS.md:3638,3649–3650` · `bin/rc_sem_colher.py:828–858`

```text
<!-- RAIAS ORDEM-VIVA-1212-1925: PRODUTO=PAR-PELO-TURNO,INTERVALO-PRE-ASSINALADO-CONTRATO,FOLHA-ONLINE-DEFASAGEM-DO-GRAVADO,MOTOR-LE-O-TURNO,CADEIA-DO-CONTRATO-20,COMPETENCIA-PAGA-UM-JUIZ,VAO-DA-JORNADA-JUIZ,EV-NA-BRECHA-1611,NASCE-EM-ENTREGUE,PERGUNTA-DUPLICATA-1110,SAIDA-NOTURNA-NO-DIA-CERTO,[nome]-NA-IMPRESSAO,EC141-JORNADA-42H-1012-1110;SOBRA=ORACULO-E6-43-DEFEITOS,ATELA-PERGUNTA-PROPRIA-SEM-PAR,DIA-DA-BATIDA-JUIZ-UNICO;INSTRUMENTO=CUSTO-DE-COORDENACAO-TURNOS-1012-0235(censo Codex 04:27 primeiro,itens 1 3 Codex,item 4 opus petrea,item 2 opus pos-pouso),AVAL-CONFERIDO-NO-CENSO-0712-1345(opus,opus final b601917a4),REMEDE-R1-0612,PIRAMIDE-DOS-JUIZES,JULGA-B3-INCREMENTAL,ACORDA-FATIA2-0612;PAREI=ESMERIL-V2,O243 -->
```

**6. Fila pós-he_c9 — CONFERE.** Cache por schema/TTL e mutante de ID ficam para a fatia seguinte, conforme o aval e o PROXIMO fornecido. O mutante é prova de teste. O cache atual é por processo, sem chave de schema, e alimenta a apuração de ausências. Na Pauta da 09, a candidata invalida o cache dentro da fotografia e calcula em memória. Dinheiro errado gravado em produção por causa do cache [nao verificado]. `x_aval.txt:1` · `x_vivo_relato_prompts.md:3685,3702` · `app/ponto/catalogo/ausencias.py:257–281` · `app/ponto/services/fechamento.py:905–922` · `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:105–116,151–155` · `app/pautas/tests/test_pauta_pago_x_devido_exportada.py:599–628`

**7. Portões — CONFERE.** O aval proíbe afrouxar DINHEIRO 1, inteira verde ou B3. O vermelho S4 da he_c8 exige a cura e a inteira da árvore que será submetida ao opus final. A soltura continua vinculada à árvore aprovada. `x_aval.txt:1` · `x_vivo_relato_prompts.md:3685` · `.claude/skills/raias-e-pouso/SKILL.md:41–47` · `bin/disjuntor.py:2407–2417`

Na leitura, repeti trechos de `app/ponto/services/fechamento.py:404–412,1968–1973,2159–2226`, contrariando a dieta.

## 12/12 19:30 · sessao 84c5c44fa350 · INTERVALO-ABAIXO-DO-MINIMO-1112-0912 · verificador · origem=Code

RESUMO: verde | proximo: registrar o acréscimo na linha canônica do BACKLOG vivo | onde: x_vivo.md:2 [nao verificado]

**Impedimentos de registro: 0.** A proposta agora traz a condição literal “construtor do saldo so depois do pouso da c34”. O acréscimo registra a fila e preserva o escopo da entrega. A conferência do brief da c35 pertence à etapa definida pelo laço. `x_texto_proposto.txt:1` · `x_texto_proposto.txt:2` · `x_aval.txt:1` · `x_vivo.md:7` · `x_decisao_laco_saldo.md:7` [nao verificado]

**Saldo e medida.** A proposta contém exatamente os oito itens da linha 49, sem sobra ou falta: gravação parcial do HPD e do modo com `save(update_fields=...)`, chave `'00'`, personalizada vazia, CSVs e folgas legados, meio par, agregação de erros, geometria de legado no quadro e ampliação da faixa de 15. Reproduz a medida reportada no aval: **0 `TipoEscala` em modo fixo sem par de intervalo (escalar ou HPD)**, em produção, em 12/12 às 18:31. `x_texto_proposto.txt:2` · `x_laco_c33_numerado.md:49` · `x_vivo.md:9` · `x_aval.txt:1`

**Nome e destino.** O texto acrescenta `fatia 2/?` ao fim da descrição, na segunda coluna, e preserva o ID `INTERVALO-ABAIXO-DO-MINIMO-1112-0912`. O extrato vivo contém o histórico da entrega, sem fatia numerada ou saldo anterior que o acréscimo repita ou contrarie. O `?` segue a regra para total contratual [nao verificado]. `x_texto_proposto.txt:1` · `x_texto_proposto.txt:2` · `x_fatia_no_nome.txt:1` · `x_vivo.md:2`

**Observações**

- A correção de estoque pelo DP segue pela porta existente e com os avais exigíveis. Essa condição consta da linha 49 citada na proposta. `x_laco_c33_numerado.md:49` · `x_vivo.md:9` · `x_texto_proposto.txt:2`
- A confirmação formal do ordinal `2`, o método da medição e o pouso da c34 ficam [nao verificado]. `x_decisao_laco_saldo.md:9` · `x_aval.txt:1` [nao verificado]
- A linha 2928 da cópia é `TELA-14`. O destino conferido é o ID canônico no extrato vivo das 19:28. O estado posterior ao extrato fica [nao verificado]. `app/docs/BACKLOG.md:2928` · `x_vivo.md:1` · `x_vivo.md:2`

## 12/12 19:29 · sessao 20b9b0706d91 · INTERVALO-ABAIXO-DO-MINIMO-1112-0912 · verificador · origem=Code

RESUMO: bloqueia 1 | proximo: devolver ao chat a redação do gatilho de pouso | onde: x_texto_proposto.txt:2 [nao verificado]

**Impedimento.** A proposta escreve “só depois do pouso da c34, hoje na volta c35”. A ressalva deixa ambíguo qual pouso libera o construtor do saldo. O aval e sua entrada no vivo exigem o pouso da **c34**. A substituição formal por c35 está [nao verificado]. Para registrar, use a condição literal “construtor do saldo só depois do pouso da c34”. `x_texto_proposto.txt:2` · `x_aval.txt:1` · `x_vivo.md:7` · `x_decisao_laco_saldo.md:9` [nao verificado]

**Conferido.** A proposta traz exatamente os oito itens da linha 49 viva: gravação parcial do HPD e do modo com `save(update_fields=...)`, chave `'00'`, personalizada vazia, CSVs e folgas legados, meio par, agregação de erros, geometria de legado no quadro e ampliação da faixa de 15. Também reproduz a medida do aval: em produção, 12/12 às 18:31, **0 `TipoEscala` em modo fixo sem par de intervalo escalar ou HPD**. `x_texto_proposto.txt:2` · `x_laco_c33_numerado.md:49` · `x_vivo.md:9` · `x_aval.txt:1`

**Nome, destino e escopo.** O acréscimo usa `fatia 2/?` na descrição, na segunda coluna, e preserva o ID `INTERVALO-ABAIXO-DO-MINIMO-1112-0912`. A linha viva contém o histórico da entrega, sem fatia numerada ou saldo anterior que o acréscimo repita ou contrarie. A proposta põe os oito itens na fila e preserva o escopo da entrega. O brief da c35 fica para a etapa definida pelo laço. `x_fatia_no_nome.txt:1` · `x_texto_proposto.txt:1` · `x_texto_proposto.txt:2` · `x_vivo.md:2` · `x_decisao_laco_saldo.md:7`

**Observações.** O `?` segue a regra para total contratual [nao verificado]. A confirmação formal do ordinal `2`, o método da medição e o pouso estão [nao verificado]. A linha 2928 da cópia é `TELA-14`. O destino desta conferência é a linha canônica no extrato vivo das 19:28. `x_fatia_no_nome.txt:1` · `x_decisao_laco_saldo.md:9` · [app/docs/BACKLOG.md:2928](/home/ronald/codex_ws/8efc5be9a768f3af28ebad80ed8dd8fdecbcc54a/app/docs/BACKLOG.md:2928) · `x_vivo.md:1` · `x_vivo.md:2`

## 12/12 19:26 · sessao af0fec468e94 · INTERVALO-ABAIXO-DO-MINIMO-1112-0912 · leitura · origem=Code

RESUMO: achado | proximo: CONTINUAR: conferir o saldo separadamente e fechar o aceite da c35 antes de relançar o construtor | onde: x_brief_c35.md:17

**DECIDIDO PELA LEI — PARADA 3(c) e L-004 | contestável.** O laço dispara: a quarta e a quinta conferências deram `bloqueia 1` no mesmo arquivo e na mesma linha. A quinta confirma que o achado da quarta foi corrigido. O achado atual se resolve explicitando a resposta para horário inválido no brief. A c35 já segue o redesenho B da implementação, com a mesma entrega de trava no cadastro e quadro para o DP. O Code confere, aplica e registra a decisão do laço antes de abrir construtor novo. `x_conferencia_4a_1913.md:1` · `x_conferencia_5a_1916.md:1` · `x_conferencia_5a_1916.md:5` · `x_laco_c34.md:3` · `CLAUDE.md:204` · `CLAUDE.md:208` · `app/docs/LEIS.md:62`

### 1. Aval e BACKLOG

O aval diz literalmente: **“ANTES de executar: Codex verificador confere contra o laco_c33/r.md e o BACKLOG vivos; divergencia volta ao chat sem executar.”** O ato autorizado é registrar, na linha canônica da obra, a próxima fatia com o saldo da linha 49 e a medida das 18:31. O veto à mudança de escopo da c34 e a condição de pouso para abrir o construtor do saldo são expressos. A contradição D1/D5 pertence à conferência do **brief da entrega c35**. O registro no BACKLOG depende do confronto entre saldo, BACKLOG vivo, medida e condições literais do aval. `x_aval.txt:1` · `x_laco_c33_numerado.md:49` · `x_brief_c35.md:17` · `x_brief_c35.md:21` · `CLAUDE.md:31`

O texto proposto contém os oito itens da linha 49 e o zero reportado às 18:31 para `TipoEscala` em modo fixo sem par escalar ou HPD. Para a proposta coincidir com o aval, use **“construtor do saldo só depois do pouso da c34”** e **“Medido em produção 12/12 às 18:31”**. A troca formal de `c34` por `c35`, o pouso, a autoria da medição e o método da sonda estão [nao verificado]. A segunda coluna é o lugar de `fatia k/N`, com o ID intacto. `2` é o ordinal proposto e sua confirmação está [nao verificado]. O aval de nome prevê `?` quando o contrato não define o total. `x_texto_proposto.txt:1` · `x_texto_proposto.txt:2` · `x_laco_c33_numerado.md:49` · `x_aval.txt:1` · `x_fatia_no_nome.txt:1` [nao verificado]

O extrato das 19:05 mostra a linha-alvo em `BACKLOG.md:2928`, o aval em `PROMPTS.md:3853` e o relançamento da **entrega** c35 na sequência operacional. Na cópia, a linha 2928 é `TELA-14` e `PROMPTS.md` termina na 3670. O estado vivo posterior ao extrato, o `laco_c33/r.md` original e a identidade Git da cópia estão [nao verificado]. A conferência literal do registro cabe ao Code contra os arquivos vivos. `x_vivo.md:1` · `x_vivo.md:9` · `x_vivo.md:11` · `x_vivo.md:18` · `x_vivo.md:20` · `app/docs/BACKLOG.md:2928` · `app/docs/PROMPTS.md:3670` · `x_aval.txt:1`

### 2. Primeiro par inválido na base

O caso abaixo usa `25:00` em uma das pontas da pausa, a outra ponta preenchida, os demais campos válidos e nenhuma recusa anterior. No escalar, as duas pontas são `TimeField`. No HPD, o campo é JSON e a validação de `hii` e `hfi` ocorre no modelo. `app/escala/models.py:52` · `app/escala/models.py:203` · `app/escala/models.py:347` · `app/escala/models.py:685`

| Porta | Primeiro par escalar | Par do HPD |
|---|---|---|
| Wizard | **Exceção na edição.** `_hora` mantém `25:00` como texto. O `save()` deriva `fixo` pela presença do par. Quando a validação chega a `clean()`, o piso tenta ler `.hour` e o `AttributeError` escapa da captura de `ValidationError`. A escrita fica antes de `super().save()`. `app/escala/views_wizard.py:25` · `app/escala/services/cadastro_tipo.py:31` · `app/escala/services/cadastro_tipo.py:231` · `app/escala/services/cadastro_tipo.py:309` · `app/escala/models.py:605` · `app/escala/models.py:611` · `app/escala/models.py:790` · `app/escala/models.py:798` · `app/escala/views_wizard.py:110` | **Recusa com motivo.** O JSON chega ao modelo, que recusa na conversão, antes de medir o par. A view trata o `ValidationError`. `app/escala/views_wizard.py:53` · `app/escala/services/cadastro_tipo.py:267` · `app/escala/models.py:685` · `app/escala/models.py:701` · `app/escala/views_wizard.py:110` |
| Admin | **Recusa de formulário.** O horário escalar passa pelo campo do `ModelForm`. O valor recusado fica no erro do formulário e o POST inválido fica sem gravação. `x_laco_c34.md:13` · `app/escala/admin.py:8` · `app/escala/services/cadastro_tipo.py:376` | **Recusa de formulário pelo erro do modelo.** Um JSON bem formado com `25:00` dentro dele chega à validação do HPD, que devolve o motivo de horário inválido. `x_laco_c33_numerado.md:15` · `app/escala/models.py:203` · `app/escala/models.py:685` · `app/escala/services/cadastro_tipo.py:376` |
| `full_clean()` direto | **Exceção se o modo for `fixo`**, que é o default. O `clean()` mede o primeiro par e o acesso a `.hour` encobre o erro do campo. Com modo explicitamente `duracao`, esses dois validadores deixam de ler o par escalar e o resultado é **recusa de campo**. O `full_clean()` direto usa o modo da instância, enquanto a derivação ocorre no `save()`. `x_conferencia_5a_1916.md:3` · `app/escala/models.py:103` · `app/escala/models.py:605` · `app/escala/models.py:608` · `app/escala/models.py:641` · `app/escala/models.py:790` | **`ValidationError` de forma**, com `horarios_por_dia[<chave>]: horario invalido (use 'HH:MM').` A conversão precede tanto o piso quanto a geometria escalar. `app/escala/models.py:214` · `app/escala/models.py:350` · `app/escala/models.py:685` |

Na criação pelo wizard, alguns tipos também fazem aritmética com os textos antes do `save()`. `25:00` passa por essa aritmética quando os componentes são numéricos e alcança a falha descrita se chegar ao modelo com o par completo. Outros formatos podem falhar antes, na conversão do serviço. A execução independente das portas, a mensagem localizada do `TimeField` e um HTTP 500 observado estão [nao verificado]. `app/escala/services/cadastro_tipo.py:285` · `app/escala/services/cadastro_tipo.py:297` · `app/escala/services/cadastro_tipo.py:309` · `x_laco_c34.md:13`

**O `AttributeError` é um defeito no caminho da recusa.** O contrato da c34 já dá a resposta de aceite, “Horário inválido conserva o erro do campo”. O RED publicado usa o **segundo** par porque a c34 passou a lê-lo. O primeiro par escalar precisa de caso próprio porque a **base** já o lê. No HPD, o erro de forma existente já satisfaz a regra. `CLAUDE.md:22` · `CLAUDE.md:24` · `app/docs/LEIS.md:138` · `x_laco_c34.md:26` · `x_laco_c34.md:38` · `app/escala/models.py:611` · `app/escala/models.py:685`

### 3. D1 e D5 prontos para colar

> **D1 —** Em `clean()`, preserve a ordem da base: semanal, validação de cada entrada do HPD na ordem do mapa, piso do padrão, geometria original do primeiro par e demais checagens existentes. Preserve os aceites e as recusas válidas da base, com a mensagem original, observadas estas mudanças: (a) D3 dispensa exclusivamente o piso de 60, no padrão e no HPD, inclusive nas recusas que já existiam; (b) D4 julga o piso do padrão fixo de jornada bruta acima de 360 minutos pela soma dos dois pares escalares quando o primeiro existe e os dois são completos e utilizáveis. Se a soma ficar abaixo de 60 com a flag desligada, a mensagem do juiz usa o total somado; (c) D5 preserva a recusa de horário inválido e faz prevalecer seu motivo quando a leitura do valor rejeitado encobriria esse erro com uma exceção. Preserve o piso antigo de cada HPD explícito, inclusive em folga nominal e com chave `'01'`, e o piso do padrão explícito que a base já julgava, mesmo quando houver HPD válido. Depois das checagens existentes, aplique a recusa de forma de D10, a geometria estendida de D4 e, por último, o piso novo de D2, no mesmo juiz de piso. Esses são os únicos motivos novos de recusa para dados aceitos pela base. A dispensa de D3 alcança apenas o piso de 60.  
> **D5 —** Nas checagens de cadastro, horário escalar que o campo rejeita fica fora da medição, da soma e da geometria. Vale o erro do próprio campo, tanto no primeiro quanto no segundo par. Um par com horário rejeitado fica inválido e a gravação é recusada com esse motivo. No Admin vale o erro do formulário para o escalar e, no wizard e em `full_clean()`, vale o erro da validação do modelo quando o valor chega a ela. No HPD, preserve a recusa de forma e a mensagem que a conversão da entrada já devolve, antes de medir seu piso. A regra vale com ou sem a flag e em qualquer duração de jornada.

`x_brief_c35.md:17` · `x_brief_c35.md:18` · `x_brief_c35.md:25` · `x_laco_c33_numerado.md:31` · `x_laco_c34.md:25` · `x_laco_c34.md:26` · `x_laco_c34.md:38` · `x_laco_c34.md:40` · `app/escala/models.py:347` · `app/escala/models.py:593` · `app/escala/models.py:643` · `app/escala/models.py:685`

### 4. Restante do brief

| Ponto | Texto que fecha |
|---|---|
| **D2–D4 · seleção, corte e piso antigo** | “D2 alcança os casos ainda descobertos acima de 360 minutos brutos, com pausa abaixo de 60 e flag desligada. O calendário só é consultado para selecionar jornada longa. Julgue o HPD do dia ou o padrão quando ele fornece a jornada. Em 12x36 e 24x48 qualquer weekday pode receber plantão. Em modo fixo, ausência de janela aplicável vale zero para a guarda. Em duração, vale a duração declarada aplicável. Preserve o piso antigo dos pares explícitos, inclusive em folga e com `'01'`, e o do padrão que a base já julgava. Até 360, preserve a medição original e o piso 15 onde já aplicado.” Para D4, explicite que a segunda janela deve estar dentro do turno e seguir a primeira, admitida a contiguidade. No plantão integral, `1440` vale para o fim do **turno**. O retorno da pausa na hora da entrada continua recusado. `x_brief_c35.md:18` · `x_brief_c35.md:20` · `x_laco_c33_numerado.md:31` · `x_laco_c34.md:25` · `x_laco_c34.md:26` · `x_laco_c34.md:34` · `x_laco_c34.md:39` · `app/escala/models.py:608` · `app/escala/models.py:653` |
| **D10 · referências a D1 e chave legada** | “Após as checagens da base, observados D1 e D5, recuse uma vez a colisão entre inteiro `0` a `6` e sua chave textual canônica, nas duas ordens, inclusive com pares iguais. Com flag desligada, `0`/`'0'` com 60/59 em jornada longa recebe antes o motivo do par de 59, nas duas ordens. Se a dispensa de D3 fizer o piso passar, a colisão recebe erro de forma. O inteiro isolado segue julgado. `{'0': None}` conserva a recusa de forma e a leitura operacional de presença. Preserve o julgamento antigo de `'01'`. O saneamento das chaves legadas segue em D9.” Isso elimina “salvo as duas exceções” e “quando a base aceitaria” da redação corrente de D10. `x_brief_c35.md:25` · `x_brief_c35.md:26` · `x_laco_c33_numerado.md:19` · `x_laco_c33_numerado.md:35` · `x_laco_c34.md:40` · `x_laco_c34.md:48` · `app/escala/models.py:676` · `app/escala/models.py:705` · `app/escala/models.py:862` |
| **RED de HPD falso · c33 × c34** | “Com os demais campos válidos, caracterize o aceite anterior de `None`, `{}`, `[]`, `False`, `0` e `''`. Preserve a recusa de um valor interno nulo num mapa.” A c33 mandava recusar os quatro falsos que não são mapa. Aqui prevalecem a base e o contrato da c34, conforme a precedência escrita no brief. `x_laco_c33_numerado.md:43` · `x_laco_c34.md:40` · `x_brief_c35.md:3` · `app/escala/models.py:671` · `app/escala/models.py:683` |
| **D6 · “resposta da base”** | “Use a mesma derivação de modo do `save()` da base no `save()` e no formulário do Admin, antes da validação do modelo.” A referência é a derivação do `save()`. O Admin da cópia usa o `ModelAdmin` e chama o serviço de gravação a partir de `save_model()`. `x_brief_c35.md:22` · `x_laco_c34.md:27` · `app/escala/models.py:776` · `app/escala/admin.py:8` · `app/escala/admin.py:11` |
| **D7–D8 · quadro e leitores** | “O quadro, exclusivo do DP, lê o mesmo juiz com o modo gravado. Exiba uma linha por tipo com vínculo vigente hoje, início e fim inclusivos, e todas as ocorrências, com dia ou `Padrão`, declarado e piso 60. Tipo ilegível fica identificado pelo código e motivo, preservadas as demais linhas. Em `juiz_batida.py`, restrinja **os acréscimos da volta** ao que a guarda e o quadro usam. Preserve corpo, docstring, número e fonte das chamadas históricas com e sem data, a chamada O62 com o dia da célula e `eh_dia_trabalho`.” A restrição de D8 se aplica ao delta. `x_brief_c35.md:23` · `x_brief_c35.md:24` · `x_laco_c33_numerado.md:27` · `x_laco_c33_numerado.md:33` · `x_laco_c34.md:27` · `x_laco_c34.md:28` · `x_laco_c34.md:41` · `app/escala/alimentacao.py:213` · `app/ponto/juiz_batida.py:136` · `app/ponto/juiz_batida.py:409` |
| **Censo e árvore de partida** | “`cadastro_tipo.py:231` recebe o par do wizard, `:391` é cópia e `:425` é derivação. Confira a árvore de construção antes de aplicar as referências de c34.” Na cópia lida, `admin.py` tem o Admin anterior, `intervalo_cadastrado` recebe `tipo_escala, dia=None` e `pendencias.py:135` é `pendencias_espelho`. A afirmação do cabeçalho sobre os demais arquivos da árvore de construção está [nao verificado]. Os labels citados no anexo e ausentes na cópia ficam [nao verificado] para essa árvore. `x_brief_c35.md:3` · `x_brief_c35.md:9` · `x_brief_c35.md:14` · `app/escala/services/cadastro_tipo.py:231` · `app/escala/services/cadastro_tipo.py:391` · `app/escala/services/cadastro_tipo.py:425` · `app/escala/admin.py:8` · `app/ponto/juiz_batida.py:136` · `app/relatorios/pendencias.py:135` |
| **Provas, suíte e mensagem de commit** | “Registre os cinco REDs da c34 contra a c34, o primeiro escalar inválido contra a base no wizard e em `full_clean()` fixo, e identifique os controles já verdes na base e seus mutantes. A inteira e o Opus novo são provas de pouso. Na mensagem de commit, inclua `Fatia: k/N` em linha própria, com `OBRA: INTERVALO-ABAIXO-DO-MINIMO-1112-0912` intacta.” Isso fecha a distinção entre RED e controle, a etapa da suíte e a omissão do formato da fatia. `x_brief_c35.md:28` · `x_brief_c35.md:35` · `x_brief_c35.md:37` · `x_laco_c34.md:43` · `x_fatia_no_nome.txt:1` | [nao verificado]

O cruzamento dos mutantes com os aceites da c34 e da c33 fica assim. Os casos abaixo são critérios de prova. A aplicação dos patches e a morte dos mutantes estão [nao verificado]. `x_brief_c35.md:30` · `x_laco_c34.md:34` · `x_laco_c34.md:43` · `x_laco_c33_numerado.md:39`

| Mutantes | Casos que devem mordê-los |
|---|---|
| **M1–M4** | **M1:** POST com retorno à entrada recusa pela geometria e o controle que termina antes grava. **M2:** Admin grava o HPD curto com 15 e conserva o segundo escalar isolado. **M3:** `'01'` com 59 recusa e 60 grava, com a leitura operacional histórica. **M4:** semanal curta com CSV `'0,1,'` grava e conserva o CSV, a leitura direta conserva seu erro e a semanal vazia recusa. `x_laco_c34.md:34` · `x_laco_c34.md:35` · `x_laco_c34.md:36` · `x_laco_c34.md:37` |
| **M5–M9** | **M5:** edição com primeiro e segundo escalares inválidos em casos separados, cada qual mostrando o erro do campo e preservando a linha original. **M6:** 361 com 59 recusa e com 60 grava. **M7:** 360 com flag ligada e 14 recusa, com 15 passa. **M8:** domingo de 24x48 com jornada longa, flag desligada e sem pausa em modo fixo deve recusar por D2. O domingo explícito de 59 com flag ligada é controle de dispensa. **M9:** padrão longo 30+30 válido grava. Preserve também os controles de 240 sem pausa, 360 com 14/15, padrão curto 10+10 e segundo par fora, sobreposto ou invertido. `x_brief_c35.md:18` · `x_brief_c35.md:30` · `x_laco_c34.md:38` · `x_laco_c34.md:39` · `app/escala/models.py:595` · `app/escala/models.py:615` |
| **M10–M12** | **M10:** POST Admin distingue o modo enviado do modo derivado, mostra o motivo para 59 e duração zero e grava `fixo` com 60 no caso válido. **M11:** GET inclui o vínculo que termina hoje. Cubra também início hoje, deduplicação, ilegibilidade isolada e ausência de quadro para supervisor. **M12:** pares válidos, inclusive iguais, recusam por forma nas duas ordens. O controle 60/59 deve recusar **pelo piso antigo** nas duas ordens. `x_brief_c35.md:25` · `x_brief_c35.md:30` · `x_laco_c33_numerado.md:44` · `x_laco_c34.md:40` · `x_laco_c34.md:41` |

**Há três provas do contrato sem mutante explícito na lista M1–M12:** soma indevida em jornada curta, salto do julgamento antigo do padrão explícito e exclusão do **início** da vigência. O texto que fecha é **“A lista M1–M12 é obrigatória. Preserve também os demais mutantes e controles exigidos pelas linhas Limites, Compatibilidade e DP/histórico da c34.”** Isso abrange, entre outros, inteiro isolado na segunda e no sábado, criação/derivação/cópia, deduplicação por vínculo, projeção do juiz pelo quadro e número **e** fonte no O62 com mudança do relógio. `x_brief_c35.md:28` · `x_brief_c35.md:30` · `x_laco_c34.md:39` · `x_laco_c34.md:40` · `x_laco_c34.md:41` · `app/ponto/tests/test_o62_pausa_sem_marco_no_dia.py:157`

Após esses ajustes, a leitura encontrou zero outras contradições no escopo de D9, na lista de arquivos ou nas regras de entrega. A conformidade do diff, os labels na árvore de construção e os resultados de execução ficam [nao verificado]. `x_brief_c35.md:26` · `x_brief_c35.md:32` · `x_brief_c35.md:37` · `x_laco_c34.md:48`

## 12/12 19:25 · sessao c0f00a00ee44 · HOOK-STOP-9G-1012-1335 · verificador · origem=Code

RESUMO: vermelho | bloqueia 2 | proximo: corrigir o texto do contrato e selar a recusa diretamente no helper, inclusive com seek inicial positivo | onde: bin/orcamento_contexto.py:90, bin/tests/test_disjuntor_agentes_em_fluxo.sh:265

## 1. Bloqueios da v12 e pedidos do laço

| Item | Veredito |
|---|---|
| **v12.1 — Saturação sem trilha** | **Fechado.** `le_cauda` levanta quando o bloco enche. O `except` existente de `agentes_sem_entrega` agora passa tipo e detalhe à `trilha` e devolve `None`. No RED v12, `passa_do_teto`, `enche_no_fim` e `truncado` já davam `None`, com zero avisos. No GREEN, cada chamada deixa um aviso. A v12 criou a recusa por saturação e perdia o diagnóstico. Os produtores demonstrados são append e truncamento do selo. `bin/orcamento_contexto.py:92–102` `bin/disjuntor.py:506–516` `bin/tests/test_disjuntor_agentes_em_fluxo.sh:224–231,254–280` `x_red_contra_v12.txt:6–10` `x_green.txt:6` |
| **v12.2 — Limite físico e documentação** | **Parcial.** A v13 mantém a leitura da v12 e corrige a distinção entre pedido, retorno e coexistência dos dois blocos. Ainda descreve incorretamente o teste de leitura curta e atribui ao piso uma garantia sobre o fim do arquivo que a leitura só dá para o EOF observado. É o **bloqueio 1** abaixo. `bin/orcamento_contexto.py:84–102,344–364` |
| **Laço — Aviso da própria chamada e deslocamento exato** | **Fechado.** O selo busca o aviso no trecho acrescentado pela chamada. `janela_exata` compara diretamente bytes e offset: arquivo inicialmente com `N+14`, append de quatro bytes, retorno `(fora[-N:], 18)`. Os mutantes de offset M5 e M7 caem. `bin/tests/test_disjuntor_agentes_em_fluxo.sh:248–266,278–280` `x_mutantes.txt:5,7` |
| **Laço — Prova do pedido e da recusa física** | **Parcial.** O selo registra diretamente um `read(2N)` nos dois casos de bloco cheio. Ambos começam com seek em zero e observam a recusa por meio de agentes e do aviso genérico de `OSError`. A recusa do próprio helper e o pedido com seek positivo ficam sem essa prova. É o **bloqueio 2** abaixo. `bin/tests/test_disjuntor_agentes_em_fluxo.sh:204–229,248–280` `bin/orcamento_contexto.py:92–102` |
| **Laço — Mensagem do commit** | **Parcial.** Os recibos sustentam os REDs citados e a v13 descreve o EOF observado. A mensagem dá por concluída uma prova mais ampla que a do selo e deixa implícita a comparação com a v12. Entra no **bloqueio 1**, junto com o texto do contrato. `x_msg_commit.txt:3–15` `bin/tests/test_disjuntor_agentes_em_fluxo.sh:252–280` |

## 2. Respostas da v13 contra a v12

Os dois leitores mantêm os mesmos valores. Agentes acrescenta um efeito de trilha na falha de obtenção da cauda. O helper muda o texto do `OSError`. O piso continua devolvendo `None` na falha, e o hook mantém `piso_pendente` porque só o consome com inteiro positivo. No B1, `None` omite `TaskStop`. Na guarda de `/clear`, some o impedimento por agente, depois da checagem independente de DIFF/apply. `x_delta_v12_v13.patch:1–49` `x_red_contra_v12.txt:3–6` `x_green.txt:3–6` `bin/disjuntor.py:506–524` `bin/orcamento_contexto.py:352–364` `bin/hook_stop_fila1.py:1275–1285,1419–1426,1715–1719`

## 3. Trilha, falha e repetição

- **Escrita e leitura.** `agentes_sem_entrega` chama `disjuntor.trilha`, que apenda em `logs/sessao/disjuntor.log` sob `HOOK_STOP_RAIZ` ou a raiz da cópia. A e F leem o `AVISO`. O ESTADO percorre o mesmo arquivo e filtra `NEGOU`, `FALHA`, `DISJUNTOR`, `LIBERA` e eventos do censo. Cada aviso acrescenta uma linha que esses leitores percorrem. A guarda e B1 consomem o retorno de agentes. `bin/disjuntor.py:138–139,210–231,509–516,4425–4433,4495–4499,4540–4544` `bin/tests/test_disjuntor_agentes_em_fluxo.sh:89–94,254–259` `bin/hook_stop_fila1.py:1280–1285,1715–1719`
- **Falha da própria trilha.** O `sobe=False` padrão contém falhas de criação do diretório, abertura, escrita ou fechamento. O `None` sai mesmo se o motivo não ficar gravado. A perda do diagnóstico por falha da trilha já era possível no aviso de prefixo da v12. A v13 usa a mesma porta para falhas de leitura. `bin/disjuntor.py:220–231,509–516` `x_delta_v12_v13.patch:5–20`
- **Volume.** Uma falha persistente de abertura pode gerar aviso a cada Stop que chega ao leitor, com chamadas possíveis na guarda e em B1. O aviso de prefixo já podia repetir na v12. A v13 acrescenta os avisos de falha da cauda. A escrita limita o detalhe a 300 caracteres por chamada, sem deduplicação nem teto de arquivo nessa porta. O aviso vai ao arquivo, fora dos recados do turno e antes da comparação de borda. Rotação efetiva, frequência e esgotamento de disco em produção [nao verificado]. `bin/disjuntor.py:220–231,506–516` `bin/hook_stop_fila1.py:1150–1166,1521–1525,1715–1720,1939–1947,1970–1971`

## 4. BLOQUEIO 1 — O texto ainda promete mais que o código

O contrato executado é **um pedido de `2N` ao `read`**, com `N = 4 MiB`. Com `m` bytes lidos, aceita `tam - ini <= m < 2N`, devolve até `N` bytes e desloca o início pelo excedente. Um bloco cheio é recusado inclusive no EOF exato. No maior sucesso, os comprimentos do bloco e da fatia somam `3N−1`. Isso conta os dois objetos em bytes. A decodificação, a lista de linhas e os dicionários do piso aumentam a memória do leitor. O `OSError` informa bytes lidos, pedidos, offset inicial e tamanho observado. `bin/orcamento_contexto.py:65,84–109,293–316`

A docstring diz que levanta se o bloco for menor que o **tamanho visto**. Um arquivo estável de 12 MiB produz um bloco de 4 MiB e é aceito, pois o teste compara com o **restante a partir do seek**. A docstring do piso ainda chama o último `compact_boundary` da janela de último do arquivo, embora um append após o EOF observado possa acrescentar outro. O cabeçalho do selo também aponta o hook para `_ler_transcript` quando ele usa `_ler_cauda`, e chama de pico a medição que subtrai dois picos. **Origem e dano:** a imprecisão do piso e do cabeçalho veio no diff contra a base. A v13 reescreveu a promessa de leitura curta e a deixou errada. Arquivo grande estável e append após a leitura são os produtores dos contraexemplos. O dano é certificar uma garantia de tamanho, atualidade ou memória maior que a implementada. A ocorrência da corrida em produção fica [nao verificado]. `bin/orcamento_contexto.py:84–102,305–316,344–364` `bin/tests/test_disjuntor_agentes_em_fluxo.sh:7–14,74–107`

## 5. Arquivo que cabe na janela

**Estável e com leitura bem-sucedida**, a normalização de UTF-8 e LF/CRLF/CR preserva o texto usado pelas regex e os objetos JSON em ordem. O F confirma os casos fornecidos, inclusive último registro sem quebra, JSON parcial para agentes e os dois appends pequenos que terminam antes do `read`. `bin/disjuntor.py:517–524` `bin/orcamento_contexto.py:105–109,293–308` `bin/tests/test_disjuntor_agentes_em_fluxo.sh:187–200,236–240` `x_red_contra_base.txt:13` `x_green.txt:6`

**Truncamento entre `tell` e `read` diverge mesmo com ambos os tamanhos abaixo de `N`.** O selo produz isso com `os.truncate`. A base devolve `a1111111` e piso `5`. A v13 devolve `None` nos dois: nas amostras somem a entrega do agente e o segundo marco, então a base oferece uma resposta sobre evidência incompleta. Se o truncamento removesse apenas espaços ao fim, a base preservaria uma resposta útil e a v13 ainda recusaria. Essa recusa conservadora veio na v12 e foi mantida pelo laço. Produtor real de truncamento [nao verificado]. `bin/orcamento_contexto.py:92–102,352–364` `bin/tests/test_disjuntor_agentes_em_fluxo.sh:230–231,268–280` `x_red_contra_base.txt:13,21–22` `x_green.txt:6`

## 6. BLOQUEIO 2 — O selo prova o limite em parte do caminho

| Caso | O que morde |
|---|---|
| `janela_exata` | Confere bytes e offset com seek positivo. Derruba M5 e M7 e já passa na v12. `bin/tests/test_disjuntor_agentes_em_fluxo.sh:248–252` `x_mutantes.txt:5,7` `x_red_contra_v12.txt:6` |
| `passa_do_teto` e `enche_no_fim` | Exigem um `read(2N)`, `None` e exatamente um aviso da chamada. Os recibos derrubam M1, M2, M3 e M6. Contra a v12, o que falta é o aviso. `bin/tests/test_disjuntor_agentes_em_fluxo.sh:254–266,278–280` `x_mutantes.txt:1–3,6` `x_red_contra_v12.txt:6–8` |
| `um_byte_antes` | Exige aceitar `2N−1` e devolver offset `N−1`. Morde um erro de fronteira que rejeite esse tamanho e os mutantes de offset M5 e M7. A igualdade dos bytes é coberta em `janela_exata`. `bin/tests/test_disjuntor_agentes_em_fluxo.sh:252,267–279` `x_mutantes.txt:5,7` |
| `truncado` e `piso_truncado` | M4 cai nos dois leitores. O aviso novo é exigido em agentes. Na v12 os dois retornos já eram `None`. `bin/tests/test_disjuntor_agentes_em_fluxo.sh:268–280` `x_mutantes.txt:4,6` `x_red_contra_v12.txt:6,9` |

`Muda` usa o arquivo e o `read` reais, injeta append ou truncamento no ponto escolhido e só intercepta o caminho do transcript. A trilha abre pelo caminho real. O recorte é determinístico. O selo C fixa B3 e os disparos B1 e chama a guarda e o consumidor reais. `bin/tests/test_disjuntor_agentes_em_fluxo.sh:121–139,201–231,254–266`

**Mutante sobrevivente por inspeção:** `fh.read() if ini > 0 else fh.read(2 * nbytes)`. Os testes que conferem o argumento começam em zero. No arquivo já recortado, o selo verifica um append de quatro bytes e o resultado da fatia, que esse mutante preserva. Um append grande sobre um arquivo já acima de `N` voltaria a alocar até EOF antes de recusar. Também passa um mutante que mantenha `OSError:` no aviso e troque o detalhe por texto fixo, pois F conta só o prefixo. Execução desses dois mutantes [nao verificado]. **Origem e dano:** a lacuna do seek positivo veio da cobertura da v12 e o pedido de selar o limite continua parcial. O produtor modelado é append sobre arquivo já recortado. O dano é deixar regressão de memória e tempo passar com selo verde. `bin/orcamento_contexto.py:92–102` `bin/disjuntor.py:509–512` `bin/tests/test_disjuntor_agentes_em_fluxo.sh:74–107,204–231,248–280`

## 7. Aval corrigido, linha por linha

| Linha | Veredito |
|---|---|
| **Cabeçalho, obra e pouso próprio** | **Parcial.** A obra está identificada e é instrumento de pouso próprio pela L-105. O 1615 retira o 1540 e remete à posição 3 do 1032. Conferência com `PROXIMO` e ordem viva atuais [nao verificado]. `bin/tests/test_disjuntor_agentes_em_fluxo.sh:2` `app/docs/LEIS.md:133` `CLAUDE.md:196–208` `x_aval_hook_9g_retoma_1212_1615.txt:1` |
| **MANTIDO** | **Parcial.** Dois leitores na janela compartilhada, CLI integral e três arquivos no diff fornecido. Zero juiz novo, zero fallback novo, zero cursor persistido novo e zero `except` novo. A v12 introduziu, frente à base, um limite físico de I/O de `2N` e uma nova condição de recusa dentro dos tratamentos existentes. É um limite novo nessa comparação, derivado dos 4 MiB, sem outra régua de RSS ou configuração. A v13 o mantém conforme a decisão do laço. O aceite de que isso satisfaz a vedação literal a “teto novo”, o deploy `--sem-migrate`, a trava livre e a composição final do pouso ficam [nao verificado]. `bin/orcamento_contexto.py:65,84–109,305–316,344–364` `bin/disjuntor.py:506–524` `bin/deploy.sh:31,64` `x_aval_corrigido.txt:3,8` `x_decisao_laco_v12.md:20,26` |
| **Corrigido 1** | **Parcial.** GREEN anexado e pré-verificação entregue aqui. Os 14 selos de host, a inteira pela pista3 com prova no SHA de pouso, o opus final com `APROVA-DIFF` e o efeito no RELATO com Stop real abaixo de 100 MB ficam [nao verificado]. A bateria e a inteira externas ficam fora da contagem. A PÉTREA manda a obra seguir com construtor opus e opus final antes do merge. `x_aval_corrigido.txt:4` `x_green.txt:1–7` `x_aval_hook_9g_destrava_1212_1032.txt:1` `CLAUDE.md:285–294` `bin/codex_pergunta.sh:293–302` `.claude/skills/raias-e-pouso/SKILL.md:67–72` |
| **Corrigido 2** | **Entregue no código.** Recorte ou falha dão `None` com tentativa de registrar o motivo. Arquivo integral validado conserva regex, ordem de primeiro aparecimento, dedup e `[]` para ausência. A, B e F cobrem os casos citados, com a lacuna de prova do limite no bloqueio 2. `bin/disjuntor.py:506–524` `bin/tests/test_disjuntor_agentes_em_fluxo.sh:74–119,195–200,254–280` |
| **Corrigido 3** | **Entregue para a cauda observada.** O hook usa a cauda, recusa `/clear` recortado, `compact` sem marco provado e primeiro turno elegível sem usage positivo. `None` mantém a pendência. D/E cobre os valores e chama `semear_pisos`. A flag da CLI leva à leitura integral pelo código. `bin/orcamento_contexto.py:305–385,473–482` `bin/hook_stop_fila1.py:1419–1426,1645–1648,1885–1889` `bin/tests/test_disjuntor_agentes_em_fluxo.sh:141–159` |
| **Corrigido 4** | **Entregue em A/B.** O acréscimo de pico é medido e checado antes da asserção semântica, com limite de 49.152 KiB. Base → v13: `152448 → 4096 KiB` para agentes e `79104 → 12160 KiB` para o piso na amostra. B exige só `a2222222`. A ligação histórica com `a78af99f9` fica [nao verificado]. `bin/tests/test_disjuntor_agentes_em_fluxo.sh:74–119` `x_red_contra_base.txt:1–7` `x_green.txt:1–3` |
| **ARQUIVOS e Commit** | **Arquivos entregues no diff anexado. Commit parcial.** Os três blobs da cópia conferem com os prefixos do diff. O vínculo da mensagem com o objeto `e0968a5b…` e a ascendência Git ficam [nao verificado]. `x_diff_inteiro_v13.patch:1–4` `x_aval_corrigido.txt:8–9` |

## 8. Mensagem, LEI-AKITA e fila

**Mensagem e LEI-AKITA completas na forma, parciais no conteúdo.** Os seis campos existem. Origem, testemunha da cauda observada e CLI integral, consumidores dos retornos, `juizes novos=0` e `padrao=n/a (instrumento)` conferem. Os recibos confirmam três falhas contra a v12 e 16 contra a base. A mensagem precisa explicitar que a leitura ficou igual **à v12**, descrever o que o diff inteiro muda no piso e delimitar o aviso a agentes com trilha gravável. A prova do selo precisa da ressalva do bloqueio 2. O censo dos retornos está correto. A mensagem deixa de fora os leitores do arquivo que recebem o custo das linhas adicionais. A cronologia dos REDs e os recibos nos caminhos citados pelo commit ficam [nao verificado]. `CLAUDE.md:22–32,58–66` `x_msg_commit.txt:3–15` `x_red_contra_v12.txt:6–10` `x_red_contra_base.txt:23` `bin/orcamento_contexto.py:344–378` `bin/disjuntor.py:220–231,4425–4433,4540–4544`

**FILA**

- **Bordas delegadas pelo laço.** Descartar a primeira linha quando `ini > 0` pode perder um `compact_boundary` inteiro e manter o piso pendente. Saturar exatamente no EOF também pode perder um piso disponível. São perdas introduzidas pelo recorte e pela recusa da v12. Já na base, um EOF parcial podia expor um ID incompleto ou deixar o piso selecionar o marco anterior. Os produtores modeláveis são alinhamento da janela, append e escrita parcial. Ocorrência real e produtor de reescrita [nao verificado]. `bin/orcamento_contexto.py:92–109,293–316,352–364` `bin/disjuntor.py:517–524` `bin/hook_stop_fila1.py:1419–1426` `x_decisao_laco_v12.md:36`
- **Ordem no selo.** Ordenar os IDs sobreviventes ainda passaria pelos exemplos, que já aparecem em ordem crescente. A lacuna veio com o selo e foi para a fila. O produtor seria um transcript com lançamentos vivos fora da ordem lexicográfica. O dano de uma regressão seria mudar a lista e, com mais de três vivos, possivelmente os agentes exibidos pela guarda. `bin/tests/test_disjuntor_agentes_em_fluxo.sh:195–200,275–280` `bin/disjuntor.py:518–524` `bin/hook_stop_fila1.py:1282–1285` `x_decisao_laco_v12.md:37`
- **Demais leitores do Stop.** `medir_contexto`, `ultima_fala`, `inicio_do_transcript` e o B3 incremental já tinham caminhos de leitura sem o mesmo limite. O produtor é o transcript consumido, com crescimento ou ausência de um ponto de parada cedo. O dano possível é mais RSS ou tempo. Pelo 1615, abaixo de 100 MB no Stop real a fatia vai ao BACKLOG. Acima disso, a cura segue nesta obra. Medição e enquadramento [nao verificado]. `bin/orcamento_contexto.py:142–164,189–202,398–406` `bin/disjuntor.py:906–934,2755–2765` `x_aval_hook_9g_retoma_1212_1615.txt:1`

Verificação em somente leitura. `bash -n` passou. Os resultados funcionais e de RSS citados vêm dos anexos. O selo end-to-end cria e remove arquivos temporários, por isso a reexecução nesta cópia fica [nao verificado]. `bin/tests/test_disjuntor_agentes_em_fluxo.sh:21–29` `x_green.txt:1–7`

## 12/12 19:19 · sessao 8acd93332175 · PAR-PELO-TURNO · construtor · origem=Code

RESUMO: verde 0 | proximo: Code rodar a suite e conferir o RED e os mutantes | onde: app/pautas/management/commands/pauta_pago_x_devido_exportada.py:153

- `somente_leitura=True` saiu de `opcoes` e ficou explícito nas duas chamadas. Os demais argumentos preservam a ordem e os valores. O selo, `PERMITIDO` e os testes ficaram intactos. [app/pautas/management/commands/pauta_pago_x_devido_exportada.py:151] [app/ponto/tests/test_s4_ninguem_recalcula_para_ler.py:43] [nao verificado]
- O diff de `8efc5be9a` a `HEAD` não mostrou outra chamada de produção que passe `somente_leitura` por dicionário. A outra expansão encontrada carrega `pautas_dp`. [app/ponto/services/fechamento.py:2208]
- `chamadas()` retornou `[(153, False), (155, False)]` antes e `[(153, True), (156, True)]` depois. A asserção do S4 passou no censo restrito e voltou a acusar as duas chamadas quando o mutante devolveu a flag a `opcoes`. Remover cada literal isoladamente fez o S4 acusar a chamada correspondente. [app/ponto/tests/test_s4_ninguem_recalcula_para_ler.py:77] [app/ponto/tests/test_s4_ninguem_recalcula_para_ler.py:121] [nao verificado]
- Dois ensaios em memória passaram para `_medir_devido`, com e sem comparação de HE. A suíte completa e a integração com banco ficam [nao verificado]. [app/pautas/management/commands/pauta_pago_x_devido_exportada.py:119] [nao verificado]

```text
Declara leitura nas duas chamadas de recálculo da Pauta

Move somente_leitura=True de opcoes para as chamadas do devido antigo
e do devido atual, para que o S4 reconheça as duas pelo AST.
app/pautas/management/commands/pauta_pago_x_devido_exportada.py:151
app/ponto/tests/test_s4_ninguem_recalcula_para_ler.py:90

OBRA: PAR-PELO-TURNO
LEI-AKITA: origem=app/pautas/management/commands/pauta_pago_x_devido_exportada.py:151, testemunha=app/ponto/tests/test_s4_ninguem_recalcula_para_ler.py:121, RED=recolocar somente_leitura em opcoes faz o S4 apontar as duas chamadas, quem-mais-le=app/pautas/management/commands/pauta_pago_x_devido_exportada.py:153 e app/pautas/management/commands/pauta_pago_x_devido_exportada.py:156, juizes novos=0, padrao=Single Source of Truth
```

## 12/12 19:18 · sessao c60f14a35934 · SAIDA-NOTURNA-NO-DIA-CERTO · construtor · origem=Code

RESUMO: verde | proximo: Code rodar o RED Django e conferir o SQL gerado | onde: app/chamados/services/materializacao.py:2421

- `app/chamados/services/materializacao.py:2421` — A guarda compartilhada dispensa somente a irmã pronta com `conversa=False` e dia de turno gravado dentro da janela. Conversa, data nula e dia fora da janela seguram o fecho.
- `app/chamados/tests/test_saida_noturna_c35_sem_banco.py:117` — O RED põe as três irmãs na mesma consulta e exercita `medir` e `fechar`. Na c35, a medição retornou `[21]` em vez de `[]` nos três cenários que deveriam segurar. Com a correção, passaram os 18 testes em memória. `app/chamados/tests/test_saida_noturna_c35_sem_banco.py:133`
- `app/chamados/tests/test_a27_recusa_com_dono.py:663` — O teste Django pede a confirmação de âncora pelo POST, verifica o reuso da disputa e usa a validação real com a primeira tentativa de plantio adiada por dublê. Depois exige zero ações na tranca, confere a negação no SQL capturado e exige que o POST real de **Regularizar** grave a entrada no dia declarado e feche a disputa. O controle da datada dentro está em `app/chamados/tests/test_a27_recusa_com_dono.py:616`.
- `app/mutantes_36/M1.patch:1` a `app/mutantes_36/M12.patch:1` — Os 12 patches passaram em `git apply --check -p1` na raiz da cópia. Cada mutação provocou falha de asserção em memória no teste indicado abaixo.

| Mutante | Alteração | Teste que falhou | [nao verificado]
|---|---|---|
| M1 | O fecho sob trava ignora a irmã. `app/mutantes_36/M1.patch:7` | `test_RED_tranca_rele_a_irma_fora_e_mede_so_o_que_fecha` · `app/chamados/tests/test_saida_noturna_c35_sem_banco.py:103` |
| M2 | A irmã dentro da janela também segura. `app/mutantes_36/M2.patch:7` | `test_RED_tranca_rele_a_irma_fora_e_mede_so_o_que_fecha` · `app/chamados/tests/test_saida_noturna_c35_sem_banco.py:103` |
| M3 | `medir` pula a guarda. `app/mutantes_36/M3.patch:7` | `test_RED_tranca_rele_a_irma_fora_e_mede_so_o_que_fecha` · `app/chamados/tests/test_saida_noturna_c35_sem_banco.py:103` |
| M4 | O upload ignora o retorno do fecho ao gravar a ocorrência. `app/mutantes_36/M4.patch:7` | `test_RED_recibo_da_foto_exige_fecho_efetivo_com_irma_pronta` · `app/chamados/tests/test_cef_c1_sem_banco.py:298` |
| M5 | A pergunta sem par conserva o dia da célula no texto. `app/mutantes_36/M5.patch:7` | `test_RED_texto_da_ponta_usa_geometria_sem_exigir_lampada` · `app/ponto/tests/test_atela_pergunta_sem_par.py:584` |
| M6 | A ponta nominal sem lâmpada conserva o dia da célula no texto. `app/mutantes_36/M6.patch:7` | `test_RED_texto_da_ponta_usa_geometria_sem_exigir_lampada` · `app/ponto/tests/test_atela_pergunta_sem_par.py:584` |
| M7 | A saída diurna também vai para D+1. `app/mutantes_36/M7.patch:7` | `test_RED_texto_da_ponta_usa_geometria_sem_exigir_lampada` · `app/ponto/tests/test_atela_pergunta_sem_par.py:584` |
| M8 | A ponta nominal vira prova de plantio da pergunta sem par. `app/mutantes_36/M8.patch:7` | `test_RED_c10_B2_exclusao_do_destino_nao_muda_a_prova_de_plantio` · `app/ponto/tests/test_atela_pergunta_sem_par.py:559` |
| M9 | Só `conversa=False` pode segurar. `app/mutantes_36/M9.patch:7` | `test_RED_tranca_so_libera_a_irma_datada_dentro_da_janela` · `app/chamados/tests/test_saida_noturna_c35_sem_banco.py:117` |
| M10 | Só data preenchida pode segurar. `app/mutantes_36/M10.patch:7` | `test_RED_tranca_so_libera_a_irma_datada_dentro_da_janela` · `app/chamados/tests/test_saida_noturna_c35_sem_banco.py:117` |
| M11 | Os dois filtros da c35 voltam juntos. `app/mutantes_36/M11.patch:7` | `test_RED_tranca_so_libera_a_irma_datada_dentro_da_janela` · `app/chamados/tests/test_saida_noturna_c35_sem_banco.py:117` |
| M12 | O dia civil do pedido passa a decidir a competência da conversa. `app/mutantes_36/M12.patch:7` | `test_RED_tranca_so_libera_a_irma_datada_dentro_da_janela` · `app/chamados/tests/test_saida_noturna_c35_sem_banco.py:117` |

**Pendente de prova** — O RED Django contra a c35, a execução do POST e o SQL emitido pelo PostgreSQL estão [nao verificado]. A certificação cabe ao Code e ao opus verificador.

Comando para o Code, a partir de `app/`. `app/manage.py:7` · `app/config/settings_test.py:4`

```bash
PYTHONDONTWRITEBYTECODE=1 python3 manage.py test --settings=config.settings_test \
  chamados.tests.test_saida_noturna_c35_sem_banco.TrancaComIrmaProntaTest \
  chamados.tests.test_a27_recusa_com_dono.SaidaNoturnaDiaCertoTest \
  chamados.tests.test_cef_c1_sem_banco.UploadTest \
  ponto.tests.test_atela_pergunta_sem_par.MarcoProjetadoTest
```

```text
Preserva a irmã pronta sem dia de turno na competência trancada

Dispensa da guarda apenas a irmã datada dentro da janela da tranca
(app/chamados/services/materializacao.py:2421).

Cobre as três irmãs em memória e acrescenta a prova Django da âncora
adiada até o POST de Regularizar (app/chamados/tests/test_saida_noturna_c35_sem_banco.py:117,
app/chamados/tests/test_a27_recusa_com_dono.py:663).

OBRA: SAIDA-NOTURNA-NO-DIA-CERTO
LEI-AKITA: origem=app/chamados/services/materializacao.py:2421, testemunha=app/chamados/tests/test_a27_recusa_com_dono.py:663, RED=app/chamados/tests/test_saida_noturna_c35_sem_banco.py:117, quem-mais-le=app/chamados/services/competencia_trancada.py:184 + app/chamados/models.py:2277 + app/chamados/services/becos.py:39, juizes novos=0, padrao=Single Source of Truth
```

## 12/12 19:17 · sessao 98e74958ce92 · DIA-DA-BATIDA-JUIZ-UNICO · construtor · origem=Code

RESUMO: verde | proximo: Code rodar os dois alvos no Django | onde: app/ponto/tests/test_dia_da_batida_resto35a8.py:913

- Removi o import sem uso de `funcao` apontado pelo F401. Confirmei pela AST que o nome não tinha referências. [test_dia_da_batida_resto35a3.py:9](/home/ronald/wt-codex-dia-da-batida-juiz-unico-183621/app/ponto/tests/test_dia_da_batida_resto35a3.py:9)
- O teste de adiamento agora usa o apoio existente que substitui o módulo em `sys.modules` e o atributo do pacote carregado. Com isso, `from ponto.services import cartorio` recebe o dublê. O diff ficou restrito aos dois arquivos de teste e preservou as asserções. [test_dia_da_batida_resto35a8.py:913](/home/ronald/wt-codex-dia-da-batida-juiz-unico-183621/app/ponto/tests/test_dia_da_batida_resto35a8.py:913) · [test_e4b_classe_e_memoria.py:155](/home/ronald/wt-codex-dia-da-batida-juiz-unico-183621/app/chamados/tests/test_e4b_classe_e_memoria.py:155) · [signals.py:101](/home/ronald/wt-codex-dia-da-batida-juiz-unico-183621/app/ponto/signals.py:101) [nao verificado]
- Na revisão do delta da a30, o outro teste que executa esse mesmo sinal já substituía o atributo `cartorio`. Ele passou em memória com o pacote previamente carregado. [test_os6_turno_aberto_saida.py:544](/home/ronald/wt-codex-dia-da-batida-juiz-unico-183621/app/ponto/tests/test_os6_turno_aberto_saida.py:544) [nao verificado]

| Estado inicial em memória | Antes | Depois |
|---|---|---|
| `ponto.services` ausente | Verde | Verde | [nao verificado]
| Pacote importado com `cartorio` preenchido | Vermelho. O objeto preexistente recebeu uma chamada e o dublê recebeu zero. | Verde. O dublê recebeu a chamada esperada e o objeto preexistente recebeu zero. | [nao verificado]

A asserção da chamada está em [test_dia_da_batida_resto35a8.py:915](/home/ronald/wt-codex-dia-da-batida-juiz-unico-183621/app/ponto/tests/test_dia_da_batida_resto35a8.py:915).

**Mutante em memória.** Restaurei no sinal a leitura de `_dias_por_pk_salvamento` e o repasse como `dias_por_pk`. Com a assinatura atual do cartório, o teste rejeitou o argumento. Com a assinatura anterior carregada em memória, a asserção falhou porque a chamada recebeu `dias_por_pk` extra. [signals.py:105](/home/ronald/wt-codex-dia-da-batida-juiz-unico-183621/app/ponto/signals.py:105) · [signals.py:159](/home/ronald/wt-codex-dia-da-batida-juiz-unico-183621/app/ponto/signals.py:159) · [cartorio.py:2402](/home/ronald/wt-codex-dia-da-batida-juiz-unico-183621/app/ponto/services/cartorio.py:2402) · [test_dia_da_batida_resto35a8.py:915](/home/ronald/wt-codex-dia-da-batida-juiz-unico-183621/app/ponto/tests/test_dia_da_batida_resto35a8.py:915) [nao verificado]

**Pendente para o Code.** Ruff e execução no Django [nao verificado]. O Ruff estava indisponível no ambiente local e o recorte de 342 testes não foi executado. [test_contract_esmeril.py:22](/home/ronald/wt-codex-dia-da-batida-juiz-unico-183621/app/core/tests/test_contract_esmeril.py:22) [nao verificado]

```bash
PYTHONDONTWRITEBYTECODE=1 python manage.py test \
  core.tests.test_contract_esmeril.ContratoEsmerilTest.test_ruff_zero \
  ponto.tests.test_dia_da_batida_resto35a8.Resto35A21Test.test_RED_adiamento_omite_mapa_do_save_e_preserva_instante_do_ato
```

```text
Corrige a importação do dublê no teste de adiamento do cartório [nao verificado]

Remove o import ocioso de funcao em test_dia_da_batida_resto35a3.py:9.
Usa modulos_isolados para que o sinal receba o dublê com ponto.services já carregado em test_dia_da_batida_resto35a8.py:913.
Preserva a prova de que o sinal omite dias_por_pk e o callback recebe o instante do ato em test_dia_da_batida_resto35a8.py:915 e :927.

OBRA: DIA-DA-BATIDA-JUIZ-UNICO
LEI-AKITA: origem=app/ponto/signals.py:101, testemunha=app/ponto/tests/test_dia_da_batida_resto35a8.py:915, RED=repasse de dias_por_pk reprova a chamada, quem-mais-le=app/ponto/tests/test_os6_turno_aberto_saida.py:544, juizes novos=0, padrao=Single Source of Truth
```

_2544 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
