# CODEX-ESTADO

> Ultima resposta processada: **30/11/2026 14:05** · publicado em **30/11/2026 14:04** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 30/11 14:05 · sessao 22cc5152f175 · TELA-DIZ-TIPO-DO-TOQUE · verificador · origem=Code

BLOQUEIA 7

1. **Dedup ainda escolhe batidas diferentes.** Com duas saídas vivas às 18:00 e 18:02 e um toque `S` às 18:03, o POST legado devolveu `id=1`, “Saída já registrada às 18:00”. Os dois kernels devolveram `id=2`, “Saída já registrada às 18:02”. Reproduzido em memória. O legado pega a primeira da ordem crescente e os kernels invertem a ordem. A janela também diverge: o legado termina no instante do POST, os kernels incluem até cinco minutos depois do instante efetivo. O serializador é comum, mas recebe fatos diferentes. `app/ponto/turnos.py:2969` · `app/ponto/services/triagem_batida.py:670` · `app/api/views.py:527` · `app/api/views_core.py:513`

2. **A fila de flip usa três leituras do relógio.** A rodada captura `T` e chama as duas fontes sem repassá-lo. Em memória, um par cuja segunda batida cai exatamente em `T − 7 dias` entrou com a fonte em `T` e sumiu com a fonte em `T + 1 µs`. A fonte de recusas também calcula o próprio corte. `app/ponto/services/flip_auto.py:31` · `app/ponto/services/flip_auto.py:116` · `app/ponto/services/flip_auto.py:144` · `app/ponto/services/flip_auto.py:263`

3. **C6 deixa um ato futuro apagar a validação do instante consultado.** Com resposta em `T−1s`, validação em `T` e devolução em `T+1s`, reproduzi `pergunta_viva=True` ao julgar em `T`. Entregando ao mesmo redutor apenas os atos até `T`, o resultado foi `False`. A leitura reduz a sequência inteira antes de o C6 aplicar o corte. `app/chamados/juizes.py:1502` · `app/chamados/models.py:4667` · `app/chamados/models.py:4568` · `app/chamados/models.py:4592`

4. **A fila e a legenda continuam lendo carimbos com sentidos diferentes.** Uma pergunta com `via_resolucao=paridade_recusada`, motivo que aponta a batida vizinha e validação vigente na trilha fica fora da fila se `validada_em` estiver vazio. A fila filtra a coluna, embora exista a face SQL da leitura do ato. No outro sentido, reproduzi uma marcação manual cuja pergunta só tinha `materializada_em`: a procedência imprimiu “Resposta validada”. A mesma frase chega ao espelho e ao PDF. `app/ponto/services/flip_auto.py:128` · `app/chamados/models.py:3734` · `app/ponto/services/procedencia_batida.py:70` · `app/ponto/services/procedencia_batida.py:86` · `app/ponto/services/espelho.py:774` · `app/templates/core/_origem_batida.html:14` · `app/relatorios/pdf_espelho.py:956`

5. **A rota V2 continua presa a `base.html`.** Em `/ponto/bater-v2/?app=1`, o processador oferece `base_tpl=base_app.html`, mas o template estende `base.html` literalmente. O teste faz a segunda casca aparecer substituindo `base.html` no loader. Ele exercita o JS com os dois markups, mas deixa passar a ligação incorreta da rota real. `app/ponto/urls.py:12` · `app/core/utils.py:67` · `app/core/context_processors.py:194` · `app/ponto/views.py:379` · `app/templates/ponto/bater_ponto_v2.html:1` · `app/ponto/tests/test_camera_alternativa_previa.py:144`

6. **Batida de chão ainda para em runtime.** Na volta do almoço do próprio teste (`E` 07:02, `S` 12:01, toque 12:30), o botão legado agora sugere `E`, mas o primeiro POST renderiza confirmação e nem chama a porta. A hora da batida só é capturada no ramo alcançado pelo segundo POST. Na V2, sem selfie o JS retorna antes do envio. Nos três caminhos, uma oposta na janela de 60/300 s, fora da exceção de marco próprio, pode impedir a gravação. Se o toque estava na fila PWA, o `200 ignorada_intervalo` já basta para baixar o item. Os dois kernels também devolvem 403 para `desligado`, `ferias` e demais situações fora de `ativo`/`afastado`, dívida expressa na L-030. `CLAUDE.md:147` · `app/docs/LEIS.md:78` · `app/ponto/tests/test_bater_legado_tipo_sugerido.py:84` · `app/ponto/tests/test_bater_legado_tipo_sugerido.py:157` · `app/ponto/views.py:339` · `app/ponto/services/triagem_batida.py:631` · `app/templates/ponto/bater_ponto_v2.html:338` · `app/templates/ponto/bater_ponto_v2.html:365` · `app/ponto/registro_batida.py:21` · `app/ponto/registro_batida.py:114` · `app/ponto/registro_batida.py:174` · `app/static/pwa.js:158` · `app/api/views.py:401` · `app/api/views_core.py:387`

7. **O PDF ainda interpreta o tipo por conta própria.** Passei `X` ao desenhador em memória: saiu o mesmo triângulo de `S`, que a legenda chama de “saida”. Para esse mesmo tipo gravado, o serializador informa “tipo fora do catálogo”. A legenda do PDF também conserva os textos locais `entrada`/`saida` quando o catálogo usado pela tela e pelos kernels muda para `Chegada`/`Partida`. O teste do glifo cobre apenas `E` e `S`. Ocorrência de `X` em produção [nao verificado]. `app/relatorios/pdf_espelho.py:61` · `app/relatorios/pdf_espelho.py:106` · `app/relatorios/pdf_espelho.py:884` · `app/ponto/services/resposta_batida.py:7` · `app/ponto/services/resposta_batida.py:20` · `app/ponto/tests/test_dedup_retratada_c2.py:370` · `app/ponto/tests/test_glifo_saida.py:93`

### Os cinco bloqueios do tipo14

| Achado | Resultado no tipo15 |
|---|---|
| 1. Segundo escritor e reconsulta do legado | **Curado na classe da serialização.** Dedup, reúso e colisão usam os mesmos serializadores no POST legado, no kernel UI e no core. A colisão usa o retrato devolvido pela porta e sobrevive à retratação posterior. A paridade da **seleção** do dedup só passou no caso com uma candidata, como mostra o bloqueio 1. `app/ponto/services/triagem_batida.py:671` · `app/ponto/services/triagem_batida.py:719` · `app/api/views.py:529` · `app/api/views.py:660` · `app/api/views_core.py:515` · `app/api/views_core.py:651` · `app/ponto/tests/test_dedup_retratada_c2.py:215` · `app/ponto/tests/test_dedup_retratada_c2.py:315` |
| 2. RED sem mordida | **Curado na classe testada do leitor V2.** Em V8 com DOM simulado, o JS atual passou 8/8. O mutante que sempre usa o aviso padrão passou 6/8: falhou nos dois casos de mensagem rica. A matriz do repositório aplica esses mesmos casos às duas cascas. A ligação da rota é o bloqueio 5. `app/templates/ponto/bater_ponto_v2.html:182` · `app/ponto/tests/test_tela_diz_o_que_o_servidor_disse.py:254` |
| 3. Relógio da fila de flip | **Não curado.** `app/ponto/services/flip_auto.py:34` · `app/ponto/services/flip_auto.py:126` · `app/ponto/services/flip_auto.py:268` |
| 4. Horizonte do C6 | **Não curado.** `app/chamados/juizes.py:1504` · `app/chamados/models.py:4579` |
| 5. Validação pela coluna e legenda ambígua | **Não curado.** `app/ponto/services/flip_auto.py:128` · `app/ponto/services/procedencia_batida.py:72` · `app/ponto/services/procedencia_batida.py:86` |

### Quem escreve e quem lê

| Resposta | Escritor | Leitor |
|---|---|---|
| `ok` | Os kernels UI e core escrevem o envelope com `tipo=batida.tipo` e a hora local do fato. `mensagem_batida_registrada` escreve a frase. `app/api/views.py:781` · `app/api/views_core.py:775` · `app/ponto/services/resposta_batida.py:16` | O JS V2 escolhe pelo `status`, exige `E`/`S`, confere o formato do timestamp e usa o tipo devolvido para a cor. Exibe `mensagem` via `textContent`. `app/templates/ponto/bater_ponto_v2.html:160` · `app/templates/ponto/bater_ponto_v2.html:169` |
| `ja_registrada` | `resposta_batida_existente` escreve os três campos a partir da batida encontrada. `resposta_se_reutilizada` delega ao mesmo escritor. `app/ponto/services/resposta_batida.py:49` · `app/ponto/services/resposta_batida.py:61` | O JS V2 usa `status` e `mensagem`. Campo ausente, vazio ou não textual cai no aviso padrão. `app/templates/ponto/bater_ponto_v2.html:182` |
| `ignorada_intervalo` | A porta escolhe a oposta e devolve seus dados. `resposta_se_colidiu` escreve o JSON com `id` e `tipo` **da oposta**. `sucesso=True` acompanha tanto essa recusa quanto o `ok`, de modo que o booleano sozinho não prova gravação. `app/ponto/registro_batida.py:116` · `app/ponto/registro_batida.py:168` · `app/ponto/services/resposta_batida.py:28` · `app/api/views.py:781` | O JS V2 usa `status` e `mensagem`, com aviso padrão. A fila offline só exige HTTP 2xx e JSON legível para remover o item pelo `b.id` local. `app/templates/ponto/bater_ponto_v2.html:182` · `app/static/pwa.js:153` |
| Sucesso HTML do legado | A triagem escreve `sucesso`, `tipo_batida`, `rotulo_batida` e `hora_registro`. A view renderiza esse contexto e repassa diretamente o JSON nos ramos de dedup, reúso e colisão. `app/ponto/services/triagem_batida.py:719` · `app/ponto/services/triagem_batida.py:755` · `app/ponto/views.py:369` | O JS legado faz `.submit()` e o template mostra os campos do contexto. No V2, o JS faz `fetch` para a API. Ambas as bases fornecem `pwa.js` e o toast de `_dialogo.html`. A matriz de resposta reside no template V2. `app/templates/ponto/triagem/apto.html:4` · `app/templates/ponto/triagem/apto.html:228` · `app/templates/ponto/bater_ponto_v2.html:375` · `app/templates/base.html:20` · `app/templates/base.html:388` · `app/templates/base_app.html:20` · `app/templates/base_app.html:145` |

**Juiz e porta de gravação.** O juiz registrado de próximo tipo é `proximo_tipo_de`. A triagem, o dashboard e os dois kernels ao vivo o consultam. O POST legado grava o tipo recebido do formulário, que renderiza a sugestão. Os três caminhos chamam `registrar_batida`. Rodei o censo de escrita da cópia: sete sítios atribuíveis à família batida, todos na porta declarada. O `except Exception` de `veredito_celula` já constava no trecho anterior do diff fornecido. A alteração ali lê `conflito['motivo']` e mantém o `raise ValueError` existente. `app/core/juizes.py:217` · `app/ponto/services/triagem_batida.py:193` · `app/core/views.py:255` · `app/api/views.py:556` · `app/api/views_core.py:542` · `app/templates/ponto/triagem/apto.html:88` · `app/ponto/services/triagem_batida.py:706` · `app/api/views.py:645` · `app/api/views_core.py:636` · `app/core/censo_escritas.py:720` · `app/core/portas.py:103` · `app/ponto/services/veredito_celula.py:325`

**Dinheiro, célula e competência exportada.** A obra toca o caminho de escrita da célula ao adaptar a recusa de `registrar_batida` dentro de `veredito_celula`. O diff fornecido altera o transporte do motivo de F6. Para ajustes institucionais, F6 continua consultando o mensal `aprovado`/`exportado`. A batida de chão passa por fora de F6 e, quando criada, dispara o recálculo da competência do fato pela porta existente. Exportação vigente é a pergunta de K6. A proteção adicional do recálculo genérico vale para as competências cadastradas em `GUARDA_COMPETENCIA`. Efeito em valores, células ou exportações reais [nao verificado]. `app/ponto/services/veredito_celula.py:328` · `app/ponto/services/veredito_celula.py:358` · `app/ponto/janelas.py:75` · `app/ponto/registro_batida.py:160` · `app/ponto/registro_batida.py:182` · `app/ponto/services/fechamento.py:1941` · `app/ponto/services/fechamento.py:971` · `app/ponto/services/fechamento.py:1688` · `app/folha/export.py:661` · `app/docs/LEIS.md:156`

### FILA

- **Verificação de pouso.** Em memória, C1–C4 passaram **47 testes** com ORM e transporte simulados. Restaurar isoladamente a resposta curta do legado ou a reconsulta na colisão produziu **duas falhas por mutante**, uma por kernel. Metadados reais do ORM, Chromium, suíte Django completa, APK e produção [nao verificado]. O hash foi tomado do enunciado. A identidade Git da cópia, sem `.git`, fica [nao verificado]. `app/ponto/tests/test_dedup_retratada_c2.py:59` · `app/ponto/tests/test_dedup_retratada_c2.py:215` · `app/ponto/tests/test_dedup_retratada_c2.py:315` · `app/ponto/tests/test_dedup_retratada_c3.py:52` · `app/ponto/tests/test_tela_diz_o_que_o_servidor_disse.py:165`
- **Outras lacunas dos selos.** A checagem estrutural aceitou um retorno sintético `dict(mensagem=texto_local)` nos três caminhos. No JS V2, uma mensagem só de espaços ficou em branco e `2026-99-99T07:43:21+99:99` passou como timestamp de `ok` em memória. Emissão desses valores pelos caminhos normais [nao verificado]. `app/ponto/tests/test_contract_no_raw_tipo_judgment.py:240` · `app/ponto/tests/test_contract_no_raw_tipo_judgment.py:294` · `app/templates/ponto/bater_ponto_v2.html:173` · `app/templates/ponto/bater_ponto_v2.html:186`
- **Outro leitor do conflito.** Na materialização do par, o código ainda reconsulta todas as opostas para distinguir choque entre irmãs de choque com batida alheia. Se a alheia for retratada entre a recusa e a reconsulta, a classificação pode mudar. `app/ponto/registro_batida.py:168` · `app/chamados/services/materializacao.py:1633`

## 30/11 14:03 · sessao b1c2d0455aed · PISTA3-NA-ESTEIRA · verificador · origem=Code

BLOQUEIA 1

**1. Releitura contraditória de pouso cai na VM.** Reproduzi em memória um job já aceito, com mesmo ID e SHA e SSH `0` nas duas leituras. A primeira traz só o cabeçalho com `rc=0`. A segunda traz `rc=0 <CR>rc=1` no cabeçalho e completa o corpo com `imagem=… oom=0`. O coletor enxerga o mesmo `rc=0` nas duas leituras e publica a segunda. Com log válido, o certificador conta dois `rc=`, devolve `1` e a rota segue para a trava da VM. Trocando apenas `<CR>` por `<TAB>`, a coleta retorna `ERRO-INFRA PISTA`, rc `71`, antes de buscar o log. VT e FF reproduzem o caminho do CR. `bin/suite.sh:372`, `bin/suite.sh:526`, `bin/suite.sh:549`, `bin/suite.sh:597`, `bin/suite.sh:646`, `bin/pista_certifica.sh:61`, `bin/pista_certifica.sh:69`

A seção 3 permite repetir o pouso na VM após recusa do certificador. Neste cenário, a divergência já existe **entre duas leituras** e deveria parar na coleta, como exige o selo para mudança ou perda de campo. O `255` com bytes contraditórios continua dando `71` pela comparação bruta. Também reproduzi a sequência inversa: se o `rc=1` após CR some na segunda leitura, o bloco final certifica. `CLAUDE.md:101`, `CLAUDE.md:102`, `bin/suite.sh:365`, `bin/suite.sh:531`, `bin/tests/test_suite_pouso_na_pista.sh:380`

**Certificador.** O item 1 da ver9 está fechado na classe de tokens delimitados por `[[:space:]]` no bloco entregue ao juiz. `id=`, `sha=`, `rc=` e `oom=` contam uma vez cada, mesmo se a repetição tiver valor idêntico. A presença literal continua exigida. Todo ` rc=` ou ` oom=` contado pela c11 também conta agora, e as presenças obrigatórias garantem pelo menos uma ocorrência na c11. Assim, nenhum recibo recusado pela c11 passa por causa deste delta. `bin/pista_certifica.sh:59`, `bin/pista_certifica.sh:64`, `bin/pista_certifica.sh:67`, `bin/pista_certifica.sh:69`, `bin/pista_certifica.sh:71`

Com um `rc=0` válido, `RC=1`, `xrc=1` e `causa=rc=1` passam como tokens de outras chaves. Um segundo `rc=1=outro` conta como `rc=` e derruba a certificação. Um `rc=0=rc=1` sozinho falha na presença literal de `rc=0`. Reproduzi esses casos no recorte. `bin/pista_certifica.sh:64`, `bin/pista_certifica.sh:69`

**Selo e delta.** O `so_espaco` morde: o original deu `1` e o mutante deu `0` com linha `CERTIFICA` no caso do tab. Sem a âncora `# GRAMATICA`, o `sed` devolve bytes idênticos e a guarda `cmp` marca `FAIL=1`. Os blobs anterior e posterior dos dois arquivos conferem com o delta fornecido. Zero `except`, zero `|| true` e nenhum teto alterado pelo delta. `bin/tests/test_pista_certifica.sh:55`, `bin/tests/test_pista_certifica.sh:131`, `bin/tests/test_pista_certifica.sh:149`, `bin/tests/test_pista_certifica.sh:162`, `bin/pista_certifica.sh:54`, `bin/suite.sh:438`, `bin/suite.sh:509`

**Leitores.**

- `bin/suite.sh` isola e compara as releituras, lê o bloco publicado e entrega o arquivo bruto ao juiz. O ramo histórico tem leitura própria de cabeçalho, `rc` e OOM. A quebra observada é a classificação da releitura descrita acima. `bin/suite.sh:514`, `bin/suite.sh:545`, `bin/suite.sh:552`, `bin/suite.sh:573`, `bin/suite.sh:597`
- `test_suite_pouso_na_pista.sh` compara os bytes com `cmp` e delega ao juiz real. As asserções de OOM e identidade usam trechos preservados dos diagnósticos. `bin/tests/test_suite_pouso_na_pista.sh:51`, `bin/tests/test_suite_pouso_na_pista.sh:60`, `bin/tests/test_suite_pouso_na_pista.sh:309`, `bin/tests/test_suite_pouso_na_pista.sh:605`
- `test_suite_rota_pista.sh` usa `oom=0 oom=1` no recorte `--only appA`. A guarda histórica continua dando `71` sem VM, como o selo exige. A inteira `pouso_ok` usa um único `oom=0` e chama o juiz real. `bin/tests/test_suite_rota_pista.sh:35`, `bin/tests/test_suite_rota_pista.sh:80`, `bin/tests/test_suite_rota_pista.sh:82`, `bin/tests/test_suite_rota_pista.sh:276`, `bin/tests/test_suite_rota_pista.sh:295`, `bin/tests/test_suite_rota_pista.sh:334`, `bin/suite.sh:578`

**FILA.** Os dois casos herdados seguem reproduzíveis no recorte: log com `FAILED` pode certificar com as demais provas satisfeitas, e recibo com `oom=0` sem `imagem=` pode chegar ao juiz ao fim das três tentativas. O ponteiro da cópia é `ORDEM-VIVA-2911-1700`. `bin/pista_certifica.sh:100`, `bin/pista_certifica.sh:106`, `bin/suite.sh:549`, `bin/suite.sh:559`, `app/docs/BACKLOG.md:8`

Emissão desses recibos pelo lançador real, primeira inteira desta volta com duração e carimbo, estado da main, vínculo Git do snapshot ao commit e execução integral dos selos [nao verificado]. [nao verificado]

## 30/11 14:01 · sessao 508af6c75a94 · FIM-DE-SEMANA-JA-OS-6-DO-RETRATO · construtor · origem=Code

Implementei **C, uma guarda por colaborador na entrada do consumidor**. Antes de ler `agora`, o consumidor registra as versões de células e batidas dos colaboradores com eventos pendentes. Antes de executar qualquer etapa, compara essas versões sob trava e confere os carimbos e o outbox. Se houve mudança, se uma linha está em escrita concorrente ou se há testemunha posterior, o lote fica pendente sem baixa nem tentativa. A exclusão local por dia da m1 saiu, e o corte `criado_em <= agora` da fila continua em vigor. `chamados/reconciliador.py:1493–1547,1573–1618` `chamados/rejuncao.py:126–152`

**Por que C.** A2 baseada no outbox perde batidas sem evento. Acrescentar só um filtro por `Batida.criado_em` ainda perde uma inversão de tipo que conserva esse carimbo. A comparação de versões cobre os dois casos. B protege a data da lavra, mas permite que a religação e a retratação já tenham agido sobre a testemunha posterior. A guarda antecede essas etapas e preserva o relógio e os juízes existentes. `ponto/services/flip_batida.py:41–55` `chamados/reconciliador.py:1521–1547,1594–1602,1629–1665` `chamados/veredito_lavrado.py:256–285`

**Existe batida posterior sem evento correspondente.** `registrar_batida` grava a marca. O núcleo só pede emissão quando fecha um turno aberto e encontra a célula do dia. O cartório só emite pelo save quando os campos gravados incluem `veredito` ou `ata`. O `INSERT` de `EventoCelula` é de `emitir_evento_celula`. Ocorrência em produção [nao verificado]. `ponto/registro_batida.py:170–181` `ponto/nucleo.py:57–66,86–93` `ponto/portas/celula.py:978–1002`

**RED, GREEN e mutantes**

| Execução | Saída |
|---|---|
| RED em `8ffc493f4` | `Ran 3 tests` · `FAILED (failures=3)` · `rc 1`. Nos três casos, o reaponte foi para o credor 6 e a leitura às 10:00:30 aceitou `sim` lavrado às 10:00 com a versão da batida gravada às 10:01. `chamados/tests/test_os6_consumidor_horizonte_memoria.py:65–72,218–226` |
| GREEN | `test_os6_*`: `Ran 23 tests` · `OK`. `test_os6_consumidor_horizonte_memoria`: `Ran 5 tests` · `OK`. Os dois testes da m1 passaram. Ajustei o segundo para exigir que o evento elegível do colaborador adiado receba baixa só no ato seguinte. `chamados/tests/test_os6_consumidor_horizonte_memoria.py:59–72,229–249` |
| Mutante em memória | Trocar a chamada da guarda por `adiar = False` reproduziu as três falhas, `rc 1`. Suprimir só a comparação de versões reproduziu a falha da batida reescrita com `criado_em` preservado, `rc 1`. `chamados/reconciliador.py:1537–1547,1600–1602` `chamados/tests/test_os6_consumidor_horizonte_memoria.py:71–72,218–226` |

**Quem mais lê os campos.** O vigia de hora, a ponta pequena e a métrica do evento mais velho leem `EventoCelula.criado_em`. A fila e o contador de mortos leem `processado_em` e `tentativas`. Os marcos de célula e batida alimentam a invalidação da lavra na tarefa do dia e no raio-X. A foto genérica guarda os campos das células, eventos e perguntas. `ponto/services/vigia_de_hora.py:107–123` `ponto/services/ponta_pequena.py:110–118` `chamados/reconciliador.py:1416–1438` `chamados/veredito_lavrado.py:151–212` `chamados/services/tarefa_do_dia.py:485–495` `chamados/services/raiox.py:31–48` `chamados/services/foto_e4b.py:247–252,269–273`

A transação agora mantém as travas durante o trabalho do lote. Os ensaios foram em memória. SQL efetivo, concorrência e custo dessas travas em PostgreSQL [nao verificado]. A certificação fica com o Code e o opus verificador. `chamados/reconciliador.py:1521–1547,1597–1602` `chamados/tests/test_os6_consumidor_horizonte_memoria.py:192–217` `CLAUDE.md:388–389`

## 30/11 13:59 · sessao 0571aab5ce8c · RAZAO-DA-SOBRA · verificador · origem=Code

BLOQUEIA 3

1. **Fonte da razão, c10(a) — cura só o caso do dia com `ata={}`.** Nesse caso, tela e PDF passam a ler `orfas_grade` e a mostrar `Desconhecida`. Se a célula tem batida e a ata contém **só `precedencia`**, `montar_dias` trata o dicionário como foto de sobras, pula a grade viva e entrega `[]` aos dois. Essa forma de ata pode sair do julgamento unitário de hoje: sem marco vencido, o cartório pula a lavra, mas o chamador ainda carimba `precedencia`. A presença de algum conteúdo em `ata` está respondendo também se existe uma foto de sobras. `app/ponto/services/espelho.py:709` · `app/escala/services/leitor_celula.py:190` · `app/relatorios/pdf_espelho.py:556` · `app/ponto/services/cartorio.py:1440` · `app/ponto/services/cartorio.py:2181` · `app/ponto/portas/celula.py:1249`

2. **Identidade em ata mista, c10(f) — cura só os casos com PK visível e as ambiguidades legadas que chegam à porta.** Exemplo: a foto contém o PK 31 às `21:15` e uma sobra legada às `21:16`. Se o PK 31 sai da linha e só o PK 32 é candidato às `21:16`, a tela mostra as duas ocorrências; o PDF vincula a legada e perde a do PK 31. O mapa aceita o PK ausente e a lista sem vínculo recebe apenas legadas. O teste ORM anterior já retira PKs do universo, mas confere os asteriscos, deixando a perda da ocorrência lavrada sem asserção. Outro leitor do mesmo campo ainda perde a identidade pelo minuto: uma sobra às `21:15` de 10/11 suprime no cabeçalho do PDF a anomalia `Entrada sem saída em 11/11 21:15`. `app/templates/ponto/espelho.html:249` · `app/escala/services/leitor_celula.py:221` · `app/escala/services/leitor_celula.py:234` · `app/relatorios/pdf_espelho.py:556` · `app/relatorios/pdf_espelho.py:684` · `app/relatorios/pdf_espelho.py:846` · `app/ponto/adaptador_motor.py:39` · `app/ponto/tests/test_razao_sobra_leitores.py:164`

3. **Nova chamada fora do tratamento de erro.** Numa janela com trecho histórico, se o builder falha na primeira chamada, o `except` existente registra a falha e segue com grade vazia. Ao encontrar uma linha com batida e ata vazia, a c11 chama o mesmo builder de novo, fora do `try`. O cache guarda retornos bem-sucedidos. Se a falha persistir, ela sobe pela tela e pelo PDF. O RED injeta um builder que sempre retorna uma grade. O delta anexo acrescenta zero cláusulas `except`. `app/ponto/services/espelho.py:501` · `app/ponto/services/espelho.py:548` · `app/ponto/services/espelho.py:586` · `app/ponto/services/espelho.py:711` · `app/ponto/views.py:162` · `app/relatorios/pdf_espelho.py:536` · `app/ponto/tests/test_razao_sobra_c11_sem_banco.py:53`

### Demais bloqueios da c10 e checklist

- **CxR sem medida, c10(f) — cura a classe da abstenção na fonte e na leitura da foto c10.** `None` vira `DESCONHECIDA`, `False` mantém `PERIODO_ADICIONAL` e `True` mantém `PERIODO_FORA_ESCALA_CADASTRO`. A foto antiga com `PERIODO_ADICIONAL` e medida `None` é corrigida numa cópia em memória. Restaurar a decisão booleana derruba a asserção de `None`; retirar a correção da foto derruba a asserção de tela/PDF. A atualização da foto após mudança da cobertura CxR continua em fila. `app/escala/orfa_classe.py:119` · `app/escala/services/leitor_celula.py:195` · `app/ponto/tests/test_razao_sobra_c11_sem_banco.py:127`
- **Selo do coletor, c10(e) — cura o caso cobrado, com mordida comportamental.** Mantendo a chamada à porta e trocando o mapa efetivo por `HH:MM → DESCONHECIDA`, os PKs 31 e 32 do mesmo minuto são marcados e o aberto cai de 1 para 0. O RED exige `[31]`, um aberto, o instante do PK 32 e a data certa, com e sem ata. A catraca AST só veda chaves cruas. Retirar a impressão de `sobras_sem_batida` deixa o RED verde por inspeção, pois ele só confere o retorno do coletor. Na competência com mensal, a chamada real de `folha_manda` ainda pode sobrescrever `turnos_abertos` e preservar a lista filtrada de datas; o RED usa `Mock` nessa chamada. Execução dos mutantes e da suíte [nao verificado]. `app/ponto/tests/test_razao_sobra_c11_sem_banco.py:101` · `app/ponto/tests/test_razao_sobra_c11_sem_banco.py:163` · `app/ponto/tests/test_razao_sobra_porta_pdf.py:142` · `app/relatorios/pdf_espelho.py:565` · `app/relatorios/pdf_espelho.py:860` · `app/relatorios/cartao_pela_celula.py:112` · `app/relatorios/cartao_pela_celula.py:352`
- **Segundo juiz e derivação paralela.** O caminho novo delega a grade ao builder existente. `sobras_por_batida` vincula uma sobra já declarada a uma batida exibida. Os juízes registrados continuam respondendo pelo turno, pelo marco previsto e pelo turno vivo. Para a razão, o PDF perdeu seu seletor paralelo. O supra ainda tem um ramo que lê `dia` quando recebe `ata=None` e, numa ata só legada, narra apenas as horas. Tela e PDF usam o mesmo rótulo para o código recebido, mas ainda derivam os abertos por caminhos diferentes. A folha lê a grade lavrada para causa e o mensal para as rubricas do TXT. `app/core/juizes.py:215` · `app/ponto/services/espelho.py:437` · `app/ponto/services/espelho.py:505` · `app/escala/services/leitor_celula.py:216` · `app/ponto/supra_juiz.py:527` · `app/relatorios/pdf_espelho.py:556` · `app/folha/causas.py:39` · `app/folha/export.py:836`
- **Segundo escritor e relógio.** As novas atribuições do leitor e do coletor são em memória. A foto continua passando por `lavrar_veredito` e `carimbar`. O novo caminho da grade recebe `agora` da borda. O relógio ambiente continua alcançável nos caminhos preexistentes de `folha_manda` chamado pelo espelho e do cartório unitário. `app/escala/services/leitor_celula.py:195` · `app/relatorios/pdf_espelho.py:556` · `app/ponto/portas/celula.py:1128` · `app/ponto/portas/celula.py:1238` · `app/ponto/services/espelho.py:505` · `app/ponto/services/espelho.py:1337` · `app/relatorios/cartao_pela_celula.py:419` · `app/ponto/services/cartorio.py:2140` · `app/ponto/services/cartorio.py:2161`

### Quem escreve e quem lê

| Campo ou valor | Escritores e leitores |
|---|---|
| **`ata.orfas`, `ata.n_orfas`, `ata.razoes_orfas`** | A grade produz as sobras finais e `ata_do_dia` monta a foto, usando o leitor alterado também na **escrita** de `razoes_orfas`. A porta atribui e persiste. `carimbar_precedencia` copia a ata e escreve sua própria chave. Leem a projeção o espelho, a grade da célula, o supra, o placar e o helper do cartão. Causa de folha, materialização e cluster também têm leituras de `orfas`. `app/escala/utils.py:2160` · `app/escala/utils.py:2193` · `app/ponto/services/cartorio.py:768` · `app/ponto/services/cartorio.py:798` · `app/ponto/portas/celula.py:1128` · `app/ponto/portas/celula.py:1238` · `app/ponto/portas/celula.py:1249` · `app/ponto/services/espelho.py:709` · `app/escala/services/leitor_celula.py:470` · `app/ponto/supra_juiz.py:527` · `app/ponto/services/cartorio.py:810` · `app/relatorios/cartao_pela_celula.py:294` · `app/folha/causas.py:43` · `app/chamados/services/materializacao.py:464` · `app/ponto/services/cluster_espurio.py:29` |
| **`batida_id`, `instante`, `data`, `tipo`, `hora`, `razao`, `escala_nao_descreve`** | `razao_da_sobra` escreve os sete campos. A porta lê PK para vínculo, hora ou instante para apresentação e `escala_nao_descreve` para compatibilidade. O placar lê razão, PK, instante e hora. `data` e `tipo` da ocorrência viajam no dict; leitura direta desses dois campos pelos consumidores alterados [nao verificado]. A porta de registro grava `Batida.timestamp` e `Batida.tipo`; o espelho usa o mapa do juiz por PK e publica as batidas da linha. `app/escala/orfa_classe.py:129` · `app/escala/services/leitor_celula.py:180` · `app/escala/services/leitor_celula.py:195` · `app/escala/services/leitor_celula.py:221` · `app/ponto/services/cartorio.py:811` · `app/ponto/registro_batida.py:170` · `app/ponto/services/espelho.py:466` · `app/ponto/services/espelho.py:591` · `app/ponto/services/espelho.py:787` |
| **`orfas_grade`, `sobras_sem_batida`, `Batida.orfa`, `Batida.razao_orfa`** | `montar_dias` publica `orfas_grade`; template e coletor leem. O coletor publica `sobras_sem_batida` e escreve os dois atributos em memória. O render lê a lista e os atributos para desenhar marcações, legenda e observações. Os instantes marcados alimentam a filtragem dos abertos; `folha_manda` lê as datas e o render lê as entradas. `app/ponto/services/espelho.py:871` · `app/templates/ponto/espelho.html:249` · `app/relatorios/pdf_espelho.py:556` · `app/relatorios/pdf_espelho.py:565` · `app/relatorios/pdf_espelho.py:684` · `app/relatorios/pdf_espelho.py:846` · `app/relatorios/pdf_espelho.py:936` · `app/relatorios/pdf_espelho.py:987` · `app/relatorios/cartao_pela_celula.py:402` |
| **`DESCONHECIDA` e `Desconhecida`** | A fonte escreve o código para turno completo sem medida CxR. O leitor escreve o código na normalização da foto, na lacuna legada e na projeção visual sem ata. `rotulo_da_sobra` fornece o texto, inclusive para código fora do catálogo. Filtro Django, PDF e supra chamam o formatador. O placar lê o código e agrega também ocorrências com identidade incompleta em `sobras_sem_razao`. `app/escala/orfa_classe.py:54` · `app/escala/orfa_classe.py:119` · `app/escala/services/leitor_celula.py:195` · `app/escala/services/leitor_celula.py:204` · `app/escala/services/leitor_celula.py:210` · `app/core/templatetags/hasner_filters.py:22` · `app/relatorios/pdf_espelho.py:854` · `app/ponto/supra_juiz.py:538` · `app/ponto/services/cartorio.py:811` |
| **Medida CxR, versão, janela e Art. 62** | O cron grava o snapshot CxR; `cxr_lavrado` lê a última lavra e a grade consulta `cobertos` e `itens` pela competência. O cartório declara `REGRA_VERSOES`, `versao_para` lê e o cartório usa a versão na impressão e na guarda da ata. As bordas da tela e do PDF produzem `agora`; o espelho passa janela e instante à grade. A grade e o leitor de célula produzem as marcas de isenção, `_celulas_isencao` projeta as horas e o PDF mantém o fallback para créditos do Art. 62. `app/ponto/management/commands/lavrar_cxr_do_motor.py:27` · `app/ponto/services/cxr_na_lista.py:142` · `app/ponto/services/cxr_na_lista.py:165` · `app/escala/utils.py:1019` · `app/ponto/services/cartorio.py:161` · `app/ponto/services/cartorio.py:284` · `app/ponto/services/cartorio.py:1475` · `app/ponto/services/cartorio.py:1496` · `app/ponto/views.py:101` · `app/relatorios/pdf_espelho.py:1055` · `app/ponto/services/espelho.py:505` · `app/escala/utils.py:899` · `app/escala/services/leitor_celula.py:245` · `app/ponto/services/espelho.py:366` · `app/relatorios/pdf_espelho.py:542` |

### MÃO ÚNICA

**Sim pela classificação do delta.** Em dinheiro, os caminhos inspecionados levam as rubricas ao mensal, a causa à presença de `orfas` e a retenção à célula. **Em célula exportada, há alcance indireto:** uma relavra de competência exportada v5 ou posterior pode persistir a razão nova pela porta existente, pois a inclusão usa o horizonte da versão. **Na 09**, o ramo normal está abaixo da v5, a leitura usa o mensal gravado quando há exportação vigente e a porta de recálculo barra a escrita nesse caso. O TXT armazenado tem escritor próprio. O PDF histórico pode mudar marcações e dias em aberto. Igualdade de dinheiro, atas, mensal e hashes do TXT da 09 em produção [nao verificado]. `CLAUDE.md:255` · `app/folha/export.py:836` · `app/folha/causas.py:43` · `app/folha/export.py:1438` · `app/ponto/services/cartorio.py:161` · `app/ponto/services/cartorio.py:1496` · `app/ponto/services/cartorio.py:1962` · `app/ponto/services/fechamento.py:659` · `app/ponto/services/fechamento.py:976` · `app/folha/models.py:174` · `app/relatorios/pdf_espelho.py:565`

### FILA

- **Atualização da CxR e placar.** Ganhar cobertura muda o cálculo novo, mas a impressão pode continuar igual e a próxima rodada pular a lavra. No placar, uma abstenção legítima com PK e instante completos entra no mesmo contador que uma ocorrência sem identidade. `app/escala/utils.py:1019` · `app/ponto/services/cartorio.py:498` · `app/ponto/services/cartorio.py:1486` · `app/ponto/services/cartorio.py:811`
- **Caminhos históricos.** `forcar`, fato novo e `precedencia` continuam podendo alcançar a célula da 09. `nunca_bateu` ainda usa o default de `ata_do_dia`; sobra apurável chegando a esse ramo [nao verificado]. Na parcial noturna, a razão usa o deslocamento desde a meia-noite da linha e a apuração ainda lê a hora legada em `HH:MM`. Impacto em produção e o caso col306 com ORM [nao verificado]. `app/ponto/services/cartorio.py:1324` · `app/ponto/services/cartorio.py:1501` · `app/ponto/services/cartorio.py:2181` · `app/escala/orfa_classe.py:77` · `app/ponto/turnos.py:2745` · `app/ponto/tests/test_razao_sobra_lavra.py:194`
- **Verificação da entrega.** Os sete blobs finais da cópia conferem com os prefixos do delta fornecido. Histórico dos commits, execução dos REDs e do PDF real, espúria, borda da folha e tetos SQL [nao verificado]. `app/ponto/tests/test_razao_sobra_c11_sem_banco.py:1` · `app/ponto/tests/test_razao_sobra_leitores.py:134` · `app/relatorios/tests/test_cartao_marca_espuria.py:70` · `app/folha/tests/test_borda_celula.py:11` · `app/ponto/tests/test_selo_chokepoint_escrita.py:491`

## 30/11 13:58 · sessao 49219b8ec2ab · INVENTARIO-PELA-REGRA · leitura · origem=Code

## (a) Roteiro e leitores

O R5 existente fixa **10/2026** e as empresas **2/3/4**. Ele tira a `foto2` depois da primeira rodada de cartório com `apply` e recálculo, repete a rodada e tira a `foto3`. O delta depende desses dois estados. A sonda abaixo mede **estoque gravado atual** e devolve `null` para nascidos, mortos e alterados. `bin/r5_idempotencia_frota.py:26–27,40–101,104–133` · `app/ponto/services/fechamento.py:528–550`

| Leitura | Fonte |
|---|---|
| Janela inclusiva de cada empresa | `janela_fechamento` delega a `corte_da_empresa` e `periodo_apuracao`. `app/ponto/janelas.py:10–21,36–57` |
| Célula e ata | `celulas_do_periodo` carrega a célula gravada. A ata é `CelulaDia.ata`. `app/escala/alimentacao.py:54–78` · `app/escala/models.py:1783–1791` |
| Chamado | Leitura de `ChamadoColaborador` por empresa, com a abrangência sem recorte de data do R5. O subtotal de vivos usa `VIVOS` do catálogo. `bin/r5_idempotencia_frota.py:59–62` · `app/chamados/models.py:50–72` · `app/chamados/catalogo/motor.py:19–32` |
| `DiaPago` | Leitura do modelo gravado por `mes` e `ano`, incluindo ajustes e todas as versões, como no recorte do R5. `bin/r5_idempotencia_frota.py:64–69` · `app/ponto/models.py:314–326` |
| Hash do `FechamentoMensal` | `_hash_dos_fechamentos` lê o gravado e devolve a impressão digital da empresa. O R5 histórico usa uma projeção por colaborador para o diff. `app/ponto/management/commands/lavrar_dias_pagos.py:54–78` · `bin/r5_idempotencia_frota.py:71–77` |
| Órfãs | `orfas_pela_lampada_sem_evento` já aplica o veredito e exclui perguntas de colaboradores com evento pendente vivo. A sonda recorta os PKs retornados por `data_evento`, na janela da empresa. `app/chamados/reconciliador.py:1166–1176,1182–1233,1325–1341,1389–1392` · `app/chamados/models.py:2719–2729` |
| Retidos e BECO | `dias_que_seguram` entrega os colaboradores retidos por `furo_espelho` e os dias acusadores. O cruzamento com (a) usa o PK do colaborador. Para (e), a sonda lê a trilha indicada para um chamado de um colaborador-dia ainda retido. `app/folha/fora_da_folha.py:124–183` · `app/chamados/models.py:416–449,718–745,828–837` · `app/chamados/reconciliador.py:466–509,587–598` · `app/core/models.py:285–307` |

## (b) Script

O envelope seleciona a sombra e abre o shell no tenant `juliani`. O próprio envelope prepara a credencial e os grants, cria uma cópia temporária da sonda e registra a execução. A entrega aqui é o texto do script. `bin/sonda_leitura.sh:93–105,115–164,216–218,235–251`

```python
from datetime import date
import json

from django.db import connection, transaction
from django.utils import timezone

from chamados.catalogo.motor import VIVOS
from chamados.models import ChamadoColaborador, PerguntaDisputa
from chamados.reconciliador import orfas_pela_lampada_sem_evento
from colaboradores.models import Colaborador, Empresa
from core.models import LogAuditoria
from escala.alimentacao import celulas_do_periodo
from folha.fora_da_folha import dias_que_seguram
from ponto.janelas import janela_fechamento
from ponto.management.commands.lavrar_dias_pagos import Command as ComandoDiaPago
from ponto.models import DiaPago, FechamentoMensal

NAO_VERIFICADO = "[nao verificado]"


def contagem_pks(pks):
    pks = sorted(set(pks))
    return {"total": len(pks), "pks": pks}


def guardas_registradas(casos, pares_retidos, chamados):
    if casos is None:
        return NAO_VERIFICADO

    acoes_retratacao = {
        "retratacao_retida_irma_orfa",
        "retratacao_retida_justificativa_alheia",
        "retratacao_retida_competencia_entregue",
    }
    motivos_fechamento = {
        "dia_furado_para_a_folha",
        "conversa_exige_decisao_humana",
        "pergunta_viva_na_competencia_aberta",
    }

    por_guarda = {}
    for colab_pk, dia_iso, chamado_pk, trilha_pk in casos:
        if (colab_pk, date.fromisoformat(dia_iso)) not in pares_retidos:
            continue
        chamados.values_list("pk", flat=True).get(pk=chamado_pk, colaborador_id=colab_pk)
        chave, usuario_pk = NAO_VERIFICADO, None
        if trilha_pk is not None:
            linha = LogAuditoria.objects.values("acao", "valor_depois", "usuario_id").get(
                pk=trilha_pk, modelo="ChamadoColaborador", objeto_id=chamado_pk,
            )
            acao = linha["acao"]
            depois = linha["valor_depois"] or {}
            if depois.get("dia", dia_iso) != dia_iso:
                raise ValueError("O dia gravado na trilha do BECO diverge do caso informado.")
            motivo = depois.get("motivo")
            if acao in acoes_retratacao:
                chave = acao
            elif acao == "fechamento_recusado" and motivo in motivos_fechamento:
                chave = motivo
            usuario_pk = linha["usuario_id"]
        por_guarda.setdefault(chave, []).append({
            "colaborador_pk": colab_pk,
            "chamado_pk": chamado_pk,
            "log_auditoria_pk": trilha_pk,
            "usuario_pk": usuario_pk,
        })
    return {
        guarda: {"total": len(linhas), "linhas": linhas}
        for guarda, linhas in por_guarda.items()
    }


def sonda(mes, ano, empresa_pks=(2, 3, 4), *, nominal_beco_a=None, retencoes_e=None):
    desconhecido = dict.fromkeys(("nascidos", "mortos", "alterados"))
    saidas = []
    with transaction.atomic(durable=True):
        with connection.cursor() as cursor:
            cursor.execute("SET TRANSACTION ISOLATION LEVEL REPEATABLE READ, READ ONLY")
            cursor.execute("SELECT current_database(), current_schema(), current_user")
            if cursor.fetchone() != ("sombra", "juliani", "leitor"):
                raise RuntimeError("Execute pelo envelope de leitura da sombra, tenant juliani.")

        agora = timezone.now()
        for empresa_pk in empresa_pks:
            empresa = Empresa.objects.get(pk=empresa_pk)
            ini, fim = janela_fechamento(mes, ano, empresa)
            colab_pks = list(
                Colaborador.objects.filter(empresa_id=empresa_pk).values_list("pk", flat=True)
            )
            celulas = celulas_do_periodo(colab_pks, ini, fim)
            chamados = ChamadoColaborador.objects.filter(colaborador__empresa_id=empresa_pk)
            competencia = {"colaborador__empresa_id": empresa_pk, "mes": mes, "ano": ano}
            dias_pagos = DiaPago.objects.filter(**competencia)

            alarme_pks = orfas_pela_lampada_sem_evento(
                agora=agora, colaborador_ids=colab_pks,
            )
            orfas = list(PerguntaDisputa.objects.filter(
                pk__in=alarme_pks,
                disputa__colaborador__empresa_id=empresa_pk,
                data_evento__range=(ini, fim),
            ).values_list("pk", "disputa__colaborador_id", "data_evento"))

            retencao = dias_que_seguram(empresa, mes, ano, hoje=timezone.localdate(agora))
            pares_retidos = {
                (colab_pk, dia["data"])
                for colab_pk, (_, dias) in retencao["dias"].items()
                for dia in dias
            }
            retidos = set(retencao["furo"])
            nominal = (nominal_beco_a or {}).get(empresa_pk)
            casos_e = (retencoes_e or {}).get(empresa_pk)
            orfas_em_dia_retido = [
                (pk, colab_pk) for pk, colab_pk, dia in orfas
                if (colab_pk, dia) in pares_retidos
            ]
            if nominal is not None:
                nominal = set(nominal)
                if any(type(pk) is not int or pk < 1 for pk in nominal):
                    raise ValueError("Informe o nominal do BECO com PKs inteiros positivos.")

            saidas.append({
                "empresa_pk": empresa_pk,
                "competencia": f"{mes:02d}/{ano}",
                "janela_inclusiva": [ini.isoformat(), fim.isoformat()],
                "delta_foto3_menos_foto2": {
                    "estado": NAO_VERIFICADO,
                    **dict.fromkeys(
                        ("celula_ata", "chamado", "dia_pago", "fechamento_mensal"),
                        desconhecido,
                    ),
                },
                "estoque_gravado_atual": {
                    "celulas_na_janela": len(celulas),
                    "celulas_com_ata_na_janela": sum(c.ata is not None for c in celulas.values()),
                    "chamados_empresa_sem_recorte_de_data": chamados.count(),
                    "chamados_vivos_empresa_sem_recorte_de_data": chamados.filter(
                        status_local__in=VIVOS,
                    ).count(),
                    "dia_pago_tipos_e_versoes_da_competencia": dias_pagos.count(),
                    "dia_pago_ajustes_da_competencia": dias_pagos.filter(
                        tipo=DiaPago.TIPO_AJUSTE,
                    ).count(),
                    "fechamentos_da_competencia": FechamentoMensal.objects.filter(
                        **competencia,
                    ).count(),
                    "hash_do_gravado_empresa": ComandoDiaPago()._hash_dos_fechamentos(
                        empresa, mes, ano,
                    ),
                },
                "orfas_encerraveis_sem_evento_vivo_na_janela": contagem_pks(
                    pk for pk, _, _ in orfas
                ),
                "orfas_do_alarme_em_dia_retido_por_furo_espelho": contagem_pks(
                    pk for pk, _ in orfas_em_dia_retido
                ),
                "retidos_por_furo_espelho": contagem_pks(retidos),
                "retidos_por_furo_espelho_no_beco_a_por_colaborador": (
                    NAO_VERIFICADO if nominal is None
                    else {
                        "colaboradores": contagem_pks(retidos.intersection(nominal)),
                        "perguntas_do_alarme_em_dia_retido": contagem_pks(
                            pk for pk, colab_pk in orfas_em_dia_retido if colab_pk in nominal
                        ),
                    }
                ),
                "beco_e_guardas_registradas_em_dias_ainda_retidos": guardas_registradas(
                    casos_e, pares_retidos, chamados,
                ),
            })

    for saida in saidas:
        print(json.dumps(saida, ensure_ascii=False, sort_keys=True))


# A: {empresa_pk: [colaborador_pk, ...]}.
# E: {empresa_pk: [(colaborador_pk, "AAAA-MM-DD", chamado_pk, log_auditoria_pk), ...]}.
sonda(11, 2026, nominal_beco_a=None, retencoes_e=None)
```

## (c) `[nao verificado]`

- **Delta R5 e idempotência de 11/2026.** Faltam as duas fotos da sequência de rodadas. A foto atual fornece as cardinalidades e o hash gravado da empresa no instante da leitura. `bin/r5_idempotencia_frota.py:40–101,104–133` · `app/ponto/management/commands/lavrar_dias_pagos.py:54–78`
- **Cruzamento nominal de (a) e guardas efetivas de (e).** O `RELATO` registra os totais anteriores e aponta para o nominal de (a). Os PKs para a junção e as trilhas vinculadas aos casos de (e) não vieram no recorte. Mesmo com o nominal de (a) por colaborador, a coincidência com o dia histórico fica `[nao verificado]`. A trilha de (e) evidencia a guarda do ato registrado. `app/docs/RELATO.md:15333` · `app/chamados/models.py:416–427` · `app/chamados/reconciliador.py:466–509,587–598`
- **Execução na sombra e valores resultantes** `[nao verificado]`. A sintaxe foi compilada em memória.

## 30/11 13:58 · sessao ee87749e0385 · CUSTO-DE-COORDENACAO · verificador · origem=Code

BLOQUEIA 3

1. **C1 — cura o disparo intercalado, mas deixa passar mudança de registro sem amarra.** A fase 3 relê todas as obras sob a mesma trava e devolve `rc 3` se alguma estiver PARADA. O `registro` que ela compara só é entregue para obra com `arvore_solta`. Cenário reproduzido em memória: W está LIVRE, sem amarra, com uma volta Codex procedente. Durante o `git log --all` de Z, Ronald rearma W. A volta sai de `codex` e entra em `rearmado`. As duas leituras de W entregam `LIVRE, {}` e o merge devolve `rc 0`, embora o registro tenha mudado. O item 6 pede `rc 4` nesse caso. `bin/disjuntor.py:141`, `bin/disjuntor.py:1315`, `bin/disjuntor.py:1429`, `bin/disjuntor.py:1544`, `bin/disjuntor.py:1563`, `bin/disjuntor.py:1646`, `bin/disjuntor.py:1905`.

2. **C4 — cura o `rc 9` que chega intacto ao executor.** `_mutante` exige função declarada em `CASOS` e rejeita `rc 0` e `rc 9`. O caso pode esconder a falha de preparo: se `_merge` falhar ao montar `MERGE_HEAD` e devolver 9, `c_merge_completa_so_no_merge` devolve 3, que o executor aceita como morte do mutante. Confirmei essa conversão em memória com o corpo do caso da cópia. `bin/tests/test_b3_solta_sozinho.sh:106`, `bin/tests/test_b3_solta_sozinho.sh:1075`, `bin/tests/test_b3_solta_sozinho.sh:1092`, `bin/tests/test_b3_solta_sozinho.sh:1112`.

3. **C5 — protege o ID novo, mas o selo fica aquém da classe.** Se o PreToolUse negar com `rc 0` sem gravar um ID novo, a checagem de estado falha. O substituto com transcript inexistente exercita a ausência de efeito. A execução do selo com `permissionDecision: deny` e `rc 0` fica **[nao verificado]**. Há um caso concreto que passa indevidamente: o selo do rearme intercalado chama `_pretool_sh` duas vezes com `c1`. Se a primeira gravar `c1` e a segunda negar antes da varredura com `rc 0`, a segunda aceita o `c1` antigo. O `rc 3` final também pode vir do disparo da primeira chamada. Uma negativa antes da varredura ocorre, por exemplo, quando o pedido final está sem obra. `bin/tests/test_b3_solta_sozinho.sh:762`, `bin/tests/test_b3_solta_sozinho.sh:890`, `bin/disjuntor.py:3008`, `bin/disjuntor.py:3066`, `bin/disjuntor.py:3135`, `bin/disjuntor.py:3160`.

## FILA

| Item | Resultado |
|---|---|
| **C2** | **Cura a classe** de chave recém-contada cujo selo não se localiza. Qualquer lookup vazio torna a entrada incompleta. Um selo encontrado que declara reprovação sem árvore conserva o tratamento anterior. O caso `r#1` exige `rc 3` e tem mutante próprio. `bin/disjuntor.py:974`, `bin/disjuntor.py:1335`, `bin/disjuntor.py:1355`, `bin/tests/test_b3_solta_sozinho.sh:1036`, `bin/tests/test_b3_solta_sozinho.sh:1271`. |
| **C3** | **Cura a classe no estado admitido pelo laudo.** Com triagem, `{}` é rearmado sem ganhar a marca, e chave ausente nasce com `True`. Para um valor `None` já armazenado, o efeito diverge de `r is None`: `setdefault` preserva `None` e o `.get` seguinte levanta `AttributeError`. Nenhum dos escritores inventariados grava esse valor. A condição mantida é a âncora de `cx7`. `bin/disjuntor.py:1037`, `bin/disjuntor.py:1336`, `bin/disjuntor.py:1361`, `bin/disjuntor.py:1637`, `bin/tests/test_disjuntor.sh:1793`. |
| **C6** | **Cura o selo do leitor no cenário pedido**, com a ressalva de C4. O caso parte de LIVRE com amarra válida, testa `False` e chave ausente (`null` na fixture apaga a chave), e exige `rc 4` em ambos. O mutante tira `completo=True` só do merge. `bin/tests/test_b3_solta_sozinho.sh:831`, `bin/tests/test_b3_solta_sozinho.sh:1069`, `bin/tests/test_b3_solta_sozinho.sh:1275`, `bin/disjuntor.py:1895`. |

**LIMITE.** Os três textos coincidem com o literal do laudo após normalizar espaços. Na cópia, LEI-AKITA roda depois do B3, em `commit_msg.sh:43`. `bin/disjuntor.py:1072`, `bin/disjuntor.py:1121`, `bin/disjuntor.py:1839`, `bin/commit_msg.sh:39`, `bin/commit_msg.sh:43`.

**Classes já reprovadas.** `estados_b3` usa um `julga_b3` e reaplica o mesmo `estado_b3` à leitura compartilhada. A persistência dos cinco campos passa por `_com_estado` sob `flock`. Os vetos das amarradas precedem um único `git log --all`, seguido da leitura final de todas as obras, com a lacuna de C1 na comparação. A CLI do merge, o Stop e o PreToolUse fornecem o relógio na borda. O fallback para chamada direta com `agora=None` já existia. O delta fornecido não acrescenta `except`. `False` registra perda conhecida e a marca ausente deixa o histórico sem certificação. Os dois leitores exigem exatamente `True`. `bin/disjuntor.py:351`, `bin/disjuntor.py:1040`, `bin/disjuntor.py:1093`, `bin/disjuntor.py:1131`, `bin/disjuntor.py:1285`, `bin/disjuntor.py:1525`, `bin/disjuntor.py:1538`, `bin/disjuntor.py:1901`, `bin/disjuntor.py:3129`, `bin/disjuntor.py:3617`, `bin/hook_stop_fila1.py:1572`.

### Quem escreve e quem lê

| Campo | Escritores | Leitores |
|---|---|---|
| `arvores_completas` | `_b3_nova` inicia `True`; `decide_b3` grava `False` ao contar uma perda. `bin/disjuntor.py:1037`, `bin/disjuntor.py:1355`. | `_historico_b3`, para a candidatura e para o merge. `bin/disjuntor.py:1048`, `bin/disjuntor.py:1476`, `bin/disjuntor.py:1895`. |
| `arvore_solta` | `decide_b3` grava na solta e apaga no DESENHO. `_rearma_sob` apaga no rearme. `bin/disjuntor.py:1393`, `bin/disjuntor.py:1420`, `bin/disjuntor.py:1649`. | `decide_b3` seleciona as amarras, `estado_b3` entrega a árvore e o registro, e `merge_obra` compara a árvore que vai pousar. `bin/disjuntor.py:1315`, `bin/disjuntor.py:1429`, `bin/disjuntor.py:1564`, `bin/disjuntor.py:1883`. |
| `arvores_reprovadas` | `decide_b3` acrescenta o OID na transação da reprovação. `bin/disjuntor.py:1345`. | `_historico_b3` serve à admissão pelo escritor e ao veto na candidatura e no merge. `bin/disjuntor.py:1047`, `bin/disjuntor.py:1346`, `bin/disjuntor.py:1476`, `bin/disjuntor.py:1895`. |
| `liberado` | `decide_b3` acumula chaves consumidas por solta ou DESENHO. `bin/disjuntor.py:1390`, `bin/disjuntor.py:1417`. | `decide_b3` evita recontagem de reprovações e voltas Codex, `_candidata_solta` exclui aprovadores e o selo consulta o ID. `bin/disjuntor.py:1353`, `bin/disjuntor.py:1363`, `bin/disjuntor.py:1475`, `bin/tests/test_b3_solta_sozinho.sh:767`. |
| `reprovados` | `_b3_nova` inicia a lista, `decide_b3` acrescenta e zera nas liberações, `_migra_limiar` arquiva e zera, e `_rearma_sob` arquiva e zera. `bin/disjuntor.py:1037`, `bin/disjuntor.py:1356`, `bin/disjuntor.py:1392`, `bin/disjuntor.py:1419`, `bin/disjuntor.py:879`, `bin/disjuntor.py:1646`. | Contagem e disparo, candidatura, arquivamento e checagem do selo. `bin/disjuntor.py:1368`, `bin/disjuntor.py:1470`, `bin/disjuntor.py:876`, `bin/disjuntor.py:1644`, `bin/tests/test_b3_solta_sozinho.sh:767`. |

O **Stop** delega a leitura e as transições do B3 a `julga_b3` e usa as contagens retornadas para avisar. O **`commit_msg.sh`** chama a porta `--merge-obra` com a árvore do índice e recusa qualquer `rc` diferente de zero. Os dois acessam os campos pela porta do disjuntor. `bin/hook_stop_fila1.py:1576`, `bin/hook_stop_fila1.py:1805`, `bin/commit_msg.sh:20`, `bin/commit_msg.sh:33`, `bin/disjuntor.py:3617`.

**[nao verificado]** O hash por metadados Git, o estado de produção e a execução integral dos selos no último hash. A cópia não contém `.git`. O `rc 0` e os 84 mutantes são relato do handback, que situa os testes vizinhos em `59a2ad03f`. A revisão foi somente leitura, com checagem de sintaxe e sondas isoladas em memória.

## 30/11 13:57 · sessao a93624ac55eb · - · - · origem=Ronald (tmux)

- **Fonte tela/PDF — cura o caso.** Na mesma linha, ambos recebem `orfas_grade` e abstêm da razão viva quando falta ata. Porém, se a foto aponta um PK que saiu do universo exibido, a tela conserva a razão e o PDF a descarta. O teste ORM já tira um PK da linha e verifica apenas a marcação asteriscada. `app/ponto/services/espelho.py:709` · `app/templates/ponto/espelho.html:249` · `app/escala/services/leitor_celula.py:221` · `app/relatorios/pdf_espelho.py:556` · `app/relatorios/pdf_espelho.py:860` · `app/ponto/tests/test_razao_sobra_leitores.py:164`.
- **Identidade e abertos — cura o caso de minutos coincidentes com segundos distintos.** No B13, entrada e saída têm o mesmo instante. O juiz mantém a entrada aberta e solta a saída como órfã. O PDF marca o PK certo, mas exclui a entrada aberta pelo timestamp compartilhado. O RED usa `:10` e `:40`; com timestamps idênticos, o coletor entrega zero abertos por inspeção. `app/ponto/turnos.py:85` · `app/ponto/turnos.py:1487` · `app/relatorios/pdf_espelho.py:562` · `app/ponto/tests/test_razao_sobra_c11_sem_banco.py:163`.
- **CxR — cura a semântica do triestado e a projeção da foto c10.** Ainda pode haver foto com a mesma impressão e razões diferentes: o cron passa a cobrir o colaborador, o cálculo novo muda, a rodada normal pula a ata e `forcar` pode regravá-la. O cartório usa o helper alterado na própria lavra. Uma célula v5 de competência exportada pode receber a nova razão pela porta existente, pois a guarda é por versão e impressão. Na 09 v1, o ramo normal omite a razão, com caminhos anteriores de relavra e precedência. `app/escala/orfa_classe.py:119` · `app/escala/services/leitor_celula.py:195` · `app/ponto/services/cxr_na_lista.py:142` · `app/ponto/services/cartorio.py:798` · `app/ponto/services/cartorio.py:1475` · `app/ponto/services/cartorio.py:1490` · `app/ponto/services/cartorio.py:1960` · `app/ponto/portas/celula.py:1238`.
- **Derivação e erro.** Tela conta os abertos do motor e PDF aplica a exclusão própria. O delta tem zero `except` novos, mas a chamada nova à grade sem ata fica fora do tratamento anterior. Se o builder falha ali, o erro sobe pela tela e pelo PDF. `app/core/juizes.py:909` · `app/ponto/services/espelho.py:436` · `app/ponto/services/espelho.py:586` · `app/ponto/services/espelho.py:711` · `app/relatorios/pdf_espelho.py:536` · `app/relatorios/pdf_espelho.py:565`.
- **Folha/TXT.** A folha lê a ata pela grade da célula. Causa lê presença de órfãs, retenção lê a célula e eventos do TXT leem o mensal. Equivalência com banco e regressão em produção [nao verificado]. `app/folha/export.py:329` · `app/folha/export.py:388` · `app/folha/causas.py:43` · `app/folha/export.py:1438`.

## 30/11 13:57 · sessao 7f07ce93225c · - · - · origem=Ronald (tmux)

- **MÃO ÚNICA pelo caminho.** O delta entra em `ponto/` e no leitor de célula. A nova projeção escreve listas, dicionários e atributos de renderização em memória. A razão nova pode chegar à foto em uma lavra futura pela porta existente. `CLAUDE.md:255-263` · `bin/mao_unica.py:22-28` · `app/escala/services/leitor_celula.py:186-213` · `app/relatorios/pdf_espelho.py:553-566` · `app/ponto/services/cartorio.py:798-800` · `app/ponto/services/cartorio.py:1960-1968` · `app/ponto/portas/celula.py:1128-1135` · `app/ponto/portas/celula.py:1238`
- **09.** A porta lê o mensal gravado e barra o recálculo na escrita para empresa com exportação vigente. O TXT armazenado tem escritor próprio. A marcação e a palavra de dias em aberto no PDF histórico podem mudar, pois datas e entradas filtradas alimentam `folha_manda` e o render, mesmo quando o mensal substitui `turnos_abertos`. Igualdade efetiva do dinheiro, hashes, células e TXT na 09 [nao verificado]. A relavra por fato novo ou `forcar` e a escrita de `precedencia` são preexistentes. `app/ponto/services/fechamento.py:37` · `app/ponto/services/fechamento.py:659-676` · `app/ponto/services/fechamento.py:976-979` · `app/ponto/services/fechamento.py:1896-1904` · `app/folha/models.py:174-187` · `app/relatorios/pdf_espelho.py:565-590` · `app/relatorios/pdf_espelho.py:634-643` · `app/relatorios/cartao_pela_celula.py:112` · `app/relatorios/cartao_pela_celula.py:402-428` · `app/ponto/services/cartorio.py:1496-1506` · `app/ponto/services/cartorio.py:2181-2183`
- **Novo ponto de falha.** O builder pode levantar no trecho histórico em `espelho.py:548`, ser capturado em `:586-588` e voltar a levantar sem captura ao encontrar um dia sem ata e com batidas em `:711-713`. O cache não guarda a falha. O RED injeta um builder de sucesso e `_folha_manda=Mock()`, logo não cobre nem a degradação nem o resumo final com mensal. `app/ponto/services/espelho.py:501-508` · `app/ponto/services/espelho.py:548` · `app/ponto/services/espelho.py:586-588` · `app/ponto/services/espelho.py:709-715` · `app/ponto/tests/test_razao_sobra_c11_sem_banco.py:53` · `app/ponto/tests/test_razao_sobra_c11_sem_banco.py:102-103`
- **Juízes e relógio.** O fallback usa a grade canônica e repassa `agora`; `sobras_por_batida` vincula uma ocorrência já declarada à batida exibida. O vínculo não refaz o casamento de marco registrado. As contagens de abertos da tela e do PDF seguem derivações distintas, com a assimetria documentada. A leitura de relógio ambiente no `folha_manda` do espelho e no cartório unitário segue acessível. `app/core/juizes.py:216-221` · `app/ponto/services/espelho.py:502-508` · `app/escala/services/leitor_celula.py:216-242` · `app/ponto/services/espelho.py:431-450` · `app/relatorios/pdf_espelho.py:493` · `app/relatorios/pdf_espelho.py:565-570` · `app/relatorios/management/commands/diff_pdf_x_espelho.py:31-36` · `app/ponto/services/espelho.py:1337` · `app/relatorios/cartao_pela_celula.py:404` · `app/relatorios/cartao_pela_celula.py:419` · `app/ponto/services/cartorio.py:2140` · `app/ponto/services/cartorio.py:2161`
- **Censo complementar.** O comando lavra a medida CxR em `MetricaSnapshot`; o leitor usa a última e o builder consulta a cobertura pela competência. O hash não carrega esse insumo, logo um `DESCONHECIDA` válido na lavra pode persistir após ganhar cobertura até nova lavra. `sobras_sem_razao` no placar conta também PK ou instante ausente, e `minutos_ambiguos` perde uma sobra legada com duas batidas candidatas porque conta ocorrências da foto, não candidatas. `app/ponto/management/commands/lavrar_cxr_do_motor.py:27-40` · `app/ponto/services/cxr_na_lista.py:142-160` · `app/ponto/services/cxr_na_lista.py:174-185` · `app/escala/utils.py:1019-1027` · `app/ponto/services/cartorio.py:498-548` · `app/ponto/services/cartorio.py:1475-1492` · `app/ponto/services/cartorio.py:811-821` · `app/escala/services/leitor_celula.py:227-241`

## 30/11 13:56 · sessao 72b6b9a3baea · - · - · origem=Ronald (tmux)

- A c11 corrige o descarte de ocorrências **legadas** em ata mista. Reserva os PKs e vincula por minuto somente quando sobra uma ocorrência e uma candidata. Nos demais casos preserva a ocorrência legada para impressão separada. `app/escala/services/leitor_celula.py:221` · `app/relatorios/pdf_espelho.py:860`
- A paridade de apresentação ainda tem um contraexemplo. Numa ata mista com PK 31 retratado e uma sobra legada às 21:16, a batida 31 sai do universo do espelho. A tela imprime as duas ocorrências da ata. O PDF vincula a legada, mas o PK 31 fica apenas no mapa e desaparece do papel. O teste ORM anterior espera esse descarte quando o PK sai da linha. `app/ponto/turnos.py:2961` · `app/ponto/services/espelho.py:1069` · `app/templates/ponto/espelho.html:249` · `app/escala/services/leitor_celula.py:221` · `app/relatorios/pdf_espelho.py:555` · `app/relatorios/pdf_espelho.py:846` · `app/ponto/tests/test_razao_sobra_leitores.py:164`
- O RED novo morde o mutante original no coletor, por inspeção. Manter a chamada à porta e usar `HH:MM → DESCONHECIDA` marca `[31, 32]` e zera os abertos. O teste exige `[31]`, um aberto, o instante do PK 32 e a data da linha. A catraca AST confere acesso cru e deixa essa troca passar. O RED também deixa passar a remoção da impressão de `sobras_sem_batida`, pois só verifica o retorno do coletor. Execução original e mutantes [nao verificado]. `app/ponto/tests/test_razao_sobra_c11_sem_banco.py:163` · `app/relatorios/pdf_espelho.py:556` · `app/ponto/tests/test_razao_sobra_porta_pdf.py:142` · `app/relatorios/pdf_espelho.py:860`
- O minuto isolado continua dirigindo outro efeito no PDF. Uma sobra de 10/11 às 21:15 retira do cabeçalho a anomalia `Entrada sem saída em 11/11 21:15` de uma batida regular, pela comparação textual em toda a competência. O coletor continua com um aberto nesse caso. `app/relatorios/pdf_espelho.py:565` · `app/relatorios/pdf_espelho.py:684` · `app/ponto/adaptador_motor.py:38`
- A c11 corrige `None/False/True` na fonte e normaliza em memória foto antiga com `None`. A classe mantém dois efeitos. A atualização da última lavra CxR não invalida a impressão da célula. O placar agrega abstenção legítima com PK e instante junto de pendências de identidade e cobertura da foto. `app/escala/orfa_classe.py:119` · `app/escala/services/leitor_celula.py:195` · `app/ponto/services/cxr_na_lista.py:152` · `app/ponto/services/cartorio.py:498` · `app/ponto/services/cartorio.py:1486` · `app/ponto/services/cartorio.py:810`
- O delta introduz uma chamada da grade fora do tratamento existente. Se a grade falhar no ramo histórico, o `except` segue com grade vazia. Uma linha com batida e ata vazia chama novamente o mesmo carregador fora do `try` e a exceção sai para a tela ou PDF. O RED substitui o carregador por um retorno bem-sucedido. `app/ponto/services/espelho.py:501` · `app/ponto/services/espelho.py:548` · `app/ponto/services/espelho.py:586` · `app/ponto/services/espelho.py:711` · `app/relatorios/pdf_espelho.py:536` · `app/ponto/tests/test_razao_sobra_c11_sem_banco.py:54`

## 30/11 13:54 · sessao 34dec02c0390 · TELA-DIZ-TIPO-DO-TOQUE · construtor · origem=Code

**Achado 1 corrigido.** O POST legado usa `resposta_batida_existente` no dedup e `resposta_se_colidiu` na colisão, os mesmos serializadores dos dois kernels. A colisão usa os dados devolvidos pela porta e elimina a segunda consulta. A view repassa o JSON do serviço. [Dedup legado](/home/ronald/wt-codex-tela-diz-tipo-do-toque-005710/app/ponto/services/triagem_batida.py:671) · [Colisão e reuso](/home/ronald/wt-codex-tela-diz-tipo-do-toque-005710/app/ponto/services/triagem_batida.py:705) · [View](/home/ronald/wt-codex-tela-diz-tipo-do-toque-005710/app/ponto/views.py:369) · [Kernel UI](/home/ronald/wt-codex-tela-diz-tipo-do-toque-005710/app/api/views.py:661) · [Kernel core](/home/ronald/wt-codex-tela-diz-tipo-do-toque-005710/app/api/views_core.py:652)

- **RED na base `f1e6f0517`** — `Ran 2 tests` · `FAILED (failures=4)`. Contra cada kernel, o dedup legado devolveu só `status` e `id`. Na colisão, devolveu `id=null`, `tipo=null` e o aviso genérico. Os kernels devolveram `id=2`, `tipo=E`, `timestamp=2026-11-15T18:02:30-03:00` e a mensagem com `18:02`. [Teste do dedup](/home/ronald/wt-codex-tela-diz-tipo-do-toque-005710/app/ponto/tests/test_dedup_retratada_c2.py:215) · [Teste da colisão](/home/ronald/wt-codex-tela-diz-tipo-do-toque-005710/app/ponto/tests/test_dedup_retratada_c2.py:315)
- **GREEN** — `Ran 47 tests` · `OK` na bateria C1–C4 com ORM e transporte simulados. O caso de metadados do ORM ficou fora da execução local. [Executor do POST](/home/ronald/wt-codex-tela-diz-tipo-do-toque-005710/app/ponto/tests/test_dedup_retratada_c2.py:59) · [Caso de metadados](/home/ronald/wt-codex-tela-diz-tipo-do-toque-005710/app/ponto/tests/test_dedup_retratada_c3.py:52)
- **Mutantes isolados** — restaurar o dedup só com `status` e `id`, ou restaurar a reconsulta após a recusa com o aviso genérico. Cada mutante produziu `FAILED (failures=2)`, uma falha por kernel, na comparação do JSON. [Dedup](/home/ronald/wt-codex-tela-diz-tipo-do-toque-005710/app/ponto/tests/test_dedup_retratada_c2.py:224) · [Colisão](/home/ronald/wt-codex-tela-diz-tipo-do-toque-005710/app/ponto/tests/test_dedup_retratada_c2.py:325)

**Achado 2.** A matriz mantém os 12 controles e acrescenta quatro casos que exigem o texto exato do servidor. Saída local com o JavaScript dos templates executado em V8 e DOM simulado. [Matriz das duas cascas](/home/ronald/wt-codex-tela-diz-tipo-do-toque-005710/app/ponto/tests/test_tela_diz_o_que_o_servidor_disse.py:254)

| Leitor | `base.html` | `base_app.html` |
|---|---|---|
| RED `fd34afb9d` | 6/8 OK, 2 falhas | 6/8 OK, 2 falhas |
| GREEN atual | 8/8 OK | 8/8 OK |
| Mutante `v2Aviso(mensagemPadrao)` | 6/8 OK, 2 falhas | 6/8 OK, 2 falhas |

O leitor antigo e o mutante exibiram os avisos genéricos nos casos textuais de colisão e dedup. O smoke real ficou pendente por falta de `django.test` e Chromium no ambiente. [Leitor da mensagem](/home/ronald/wt-codex-tela-diz-tipo-do-toque-005710/app/templates/ponto/bater_ponto_v2.html:182) · [Smoke](/home/ronald/wt-codex-tela-diz-tipo-do-toque-005710/app/ponto/tests/test_tela_diz_o_que_o_servidor_disse.py:165) · [nao verificado]

**Quem lê os campos.** Nas duas cascas V2, `tipo` decide a cor do sucesso, `timestamp` valida o horário da resposta e `mensagem` fornece o texto exibido. O leitor V2 não acessa `id`. A fila offline faz parse do JSON e remove o item pelo `b.id` local. O consumo pelo APK está [nao verificado]. [Leitor V2](/home/ronald/wt-codex-tela-diz-tipo-do-toque-005710/app/templates/ponto/bater_ponto_v2.html:161) · [Fila offline](/home/ronald/wt-codex-tela-diz-tipo-do-toque-005710/app/static/pwa.js:153)

## 30/11 13:53 · sessao ce507e8044db · RESOLVER-PASSA-NA-FRENTE · leitura · origem=Code

**Sim.** `criar_ausencia` pode gravar uma ausência já aprovada em dia de competência entregue, inclusive na 09/2026 guardada. `decidir` também pode aprovar uma ausência existente nesse dia. A O44 retirou a recusa `periodo_fechado` da criação. A decisão valida o estado, a origem da ausência e o período parcial. A `GUARDA_COMPETENCIA` atua depois, na relavratura financeira. `app/ponto/services/ausencia.py:364`, `app/ponto/services/ausencia.py:483`, `app/ponto/services/ausencia.py:561`, `app/ponto/services/ausencia.py:955`, `app/ponto/services/ausencia.py:1057`, `app/ponto/services/fechamento.py:640`, `app/ponto/services/fechamento.py:721`

### 1. Caminhos e guardas antes da escrita

| Entrada | Guarda de competência |
|---|---|
| DP → `lancar_ausencia` → `criar_ausencia` | **Nenhuma.** Pede `status='aprovada'`. No INSS há uma conferência adicional da situação do colaborador. `app/ponto/views.py:2505`, `app/ponto/views.py:2558`, `app/ponto/views.py:2573` |
| DP → Resolver dia → `Faltou` ou `Justificado` → `criar_ausencia` | **Nenhuma.** Os dois ramos pedem criação aprovada. A F6 de **Trabalhou** está nas portas de inversão e plantio de batida. `app/ponto/views.py:3521`, `app/ponto/views.py:3546`, `app/ponto/services/veredito_celula.py:318`, `app/ponto/services/veredito_celula.py:336`, `app/ponto/services/flip_batida.py:37`, `app/ponto/registro_batida.py:154`, `app/ponto/janelas.py:75` |
| DP → aprovar, rejeitar ou cancelar, individual ou em lote, e editar período de parcial aprovada → `decidir` | **Nenhuma.** A aprovação da tela tem gate de documento e desconto. A transição para aprovada exige um estado compatível. `app/ponto/views.py:86`, `app/ponto/views.py:2384`, `app/ponto/views.py:2425`, `app/ponto/views.py:2461`, `app/ponto/views.py:2774`, `app/ponto/views.py:2840`, `app/ponto/views.py:2858`, `app/ponto/views.py:2901`, `app/ponto/services/ausencia.py:762`, `app/ponto/services/ausencia.py:914` |
| Colaborador → PWA `submeter_ausencia` ou app nativo `POST /ausencias/` → `criar_ausencia` | **Nenhuma.** O PWA verifica sobreposição. Ambos deixam o estado inicial para a porta. O reenvio do app pode devolver a linha existente e anexar o documento que faltava. `app/ponto/views.py:2692`, `app/ponto/views.py:2711`, `app/api/urls.py:82`, `app/api/views.py:1824`, `app/api/views.py:1852`, `app/ponto/services/ausencia.py:926` |
| DP → anexo, app → `POST /ausencias/<id>/documento/`, ou reenvio da API → `anexar_documento` | **Nenhuma.** O painel do DP aceita inclusive status terminal. A rota dedicada do app exige linha própria e aberta. O reenvio exige que falte anexo. O serviço grava o arquivo e, se aguardava documento, passa a aguardar decisão. `app/ponto/views.py:2169`, `app/api/urls.py:83`, `app/api/views.py:3103`, `app/api/views.py:3142`, `app/api/views.py:1852`, `app/ponto/services/ausencia.py:1015`, `app/ponto/services/ausencia.py:1033` |
| Resposta a pergunta no web ou app → escape `ATESTADO` ou `FALTA_DIA` → `criar_ausencia` | **C6 → C20 → K7 antes da resposta.** Tranca viva sem toque posterior do admin retira a pergunta do fluxo. Se C6 deixar passar, o escape cria pelo dia do fato sem F6, K6 ou `GUARDA_COMPETENCIA` antes da ausência. `ATESTADO` segue o estado inicial sem anexo. `FALTA_DIA` pede criação aprovada. `app/chamados/views.py:1286`, `app/api/views.py:2634`, `app/chamados/services/disputa_emissao.py:1519`, `app/chamados/services/disputa_emissao.py:1598`, `app/chamados/juizes.py:1026`, `app/chamados/juizes.py:1131`, `app/chamados/juizes.py:1502`, `app/chamados/services/materializacao.py:1049`, `app/chamados/services/materializacao.py:1193` |
| Validação/materialização de `declara_falta` → `criar_ausencia` | **Nenhuma para esse motivo.** A validação e o materializador passam pela composição de K6, cujo filtro só consulta o juiz para metades de intervalo. `declara_falta` segue pelo ramo de escolha, com anuência e conferência do dia do fato. `app/chamados/services/validacao.py:219`, `app/chamados/services/validacao.py:797`, `app/chamados/services/materializacao.py:819`, `app/chamados/services/materializacao.py:1015`, `app/chamados/services/materializacao.py:1791`, `app/chamados/services/materializacao.py:2000`, `app/chamados/services/materializacao.py:2021` |
| Copiloto do DP, regularização de retorno web/API, comando de abandono provisório e espelho de férias | **Nenhuma.** O copiloto pede criação aprovada. Retorno e abandono usam `garantir_ausencia`. O espelho pede criação aprovada por dia do agendamento. `app/core/views_ia.py:971`, `app/ponto/services/checar_ausencia.py:28`, `app/ponto/services/checar_ausencia.py:43`, `app/ponto/views.py:3398`, `app/api/views.py:2888`, `app/ponto/services/regularizacao.py:118`, `app/ponto/management/commands/marcar_abandono_provisorio.py:76`, `app/ponto/services/ausencia.py:602`, `app/ferias/models.py:388`, `app/ponto/services/ausencia.py:1342`, `app/ponto/services/ausencia.py:1389` |

O `/admin/` do Django expõe `Ausencia` em modo somente leitura. Na porta de criação, catálogo, sobreposição, precedência e estado ainda podem mudar o resultado. Um relançamento pode devolver uma linha existente ou reabrir uma rejeitada. `app/ponto/admin.py:37`, `app/core/admin.py:53`, `app/ponto/services/ausencia.py:329`, `app/ponto/services/ausencia.py:384`, `app/ponto/services/ausencia.py:521`

### 2. O que chega ao dinheiro

- **Célula e projeção.** O `post_save` tenta rejulgar as células do período. Resolver dia também pode lavrar o veredito humano. A cobertura da folha usa ausência aprovada. Se o ato mudar esse insumo, `invalidar_fechamento` zera `derivado_em` e atualiza `atualizado_em`, inclusive na 09 guardada. Uma criação pendente ou o anexo que apenas troca um estado aberto por outro pode rejulgar a célula, sem vencer a projeção por mudança de insumo. `app/ponto/signals.py:85`, `app/ponto/signals.py:120`, `app/ponto/signals.py:148`, `app/ponto/services/cartorio.py:2078`, `app/ponto/services/veredito_celula.py:351`, `app/ponto/turnos.py:2548`, `app/ponto/services/ausencia.py:154`, `app/ponto/services/ausencia.py:1033`, `app/ponto/services/fechamento.py:1793`
- **Recálculo e gravado.** Criar ou decidir ausência chama a invalidação. A validação de pergunta também pode agendar recálculo pelo dia do fato. Quando a competência consta da lista e a empresa tem TXT vigente, `recalcular_fechamento_mes` pula a escrita dos valores de `FechamentoMensal` e `DiaPago`. A leitura do recálculo devolve o mensal gravado. Exportada fora da lista pode ter os valores relavrados pelo caminho genérico da L-113. `app/ponto/services/ausencia.py:597`, `app/ponto/services/ausencia.py:1123`, `app/chamados/services/validacao.py:803`, `app/ponto/services/fechamento.py:28`, `app/ponto/services/fechamento.py:640`, `app/ponto/services/fechamento.py:659`, `app/ponto/services/fechamento.py:721`, `app/ponto/services/fechamento.py:977`, `app/ponto/services/fechamento.py:1261`, `app/docs/LEIS.md:156`
- **TXT.** A escrita da ausência deixa intacto o arquivo já registrado. Uma geração posterior precisa passar pelo portão do TXT. Mesmo na 09 guardada, essa geração usa o mensal gravado **e** lê a retenção pela célula atual e as faltas aprovadas para o bloco de faltas. Portanto, uma nova emissão pode mudar a inclusão de pessoas ou as linhas de falta sem relavrar os valores do mensal. A geração registra outra versão e preserva o conteúdo anterior. Reexportação ou alteração de pagamento em produção [nao verificado]. `app/ponto/services/ausencia.py:585`, `app/ponto/services/ausencia.py:1123`, `app/folha/views.py:133`, `app/folha/views.py:215`, `app/folha/views.py:276`, `app/folha/views.py:303`, `app/folha/porta_export.py:826`, `app/folha/export.py:169`, `app/folha/export.py:835`, `app/folha/export.py:1086`, `app/folha/export.py:1438`, `app/folha/models.py:173`

### 3. Juiz da casa

**Entregue** é `_K6`, `folha.export.competencia_entregue`, por empresa e competência. Ele verifica o TXT vigente e aceita `registro=True` para devolver o próprio registro. **Paga**, na leitura atual de `marcos_da_competencia`, é o marco de holerite de lote publicado. Já `competencia_ja_paga`, com a regra **TXT vigente ou marcação de paga fora do sistema**, está especificado na obra aberta `COMPETENCIA-PAGA-UM-JUIZ`. `app/core/juizes.py:350`, `app/docs/JUIZES.md:40`, `app/folha/export.py:661`, `app/ponto/services/fechamento.py:1648`, `app/docs/BACKLOG.md:2373`

`criar_ausencia` e `decidir` seguem sem consultar K6, F6 ou o marco de paga. A criação também segue sem derivar um predicado paralelo de entrega. Quem consulta K6 é a guarda posterior do recálculo, via `empresas_exportadas_no_escopo` → `marcos_da_competencia`. `app/ponto/services/ausencia.py:364`, `app/ponto/services/ausencia.py:521`, `app/ponto/services/ausencia.py:1057`, `app/ponto/services/fechamento.py:1623`, `app/ponto/services/fechamento.py:1662`, `app/ponto/services/fechamento.py:1688`

### 4. Sonda Django

A unidade é uma linha de `Ausencia`, pela competência de `Ausencia.data`, com a empresa e o corte atuais. A janela de 90 dias é do ato. A linha conta uma vez no status atual se `criado_em` **ou** `aprovada_em` passar no teste. Para aprovação, a sonda usa o primeiro carimbo ainda preservado nos mensais hoje aprovados ou exportados da empresa, seguindo o universo de `marcos_da_competencia`. Reaberturas podem apagar carimbos do mensal e decisões podem substituir o carimbo da ausência, então o histórico completo de aprovação e decisão fica [nao verificado]. `app/ponto/models.py:753`, `app/ponto/models.py:812`, `app/ponto/models.py:823`, `app/ponto/models.py:881`, `app/ponto/janelas.py:60`, `app/ponto/services/ausencia.py:1093`, `app/ponto/services/fechamento.py:1466`, `app/ponto/services/fechamento.py:1662`

Para entrega, a sonda chama K6 com a foto reconstruída das versões de TXT preservadas antes de cada ato, incluindo a data de revogação. Sintaxe e casos de vigência conferidos em memória com K6 da cópia. Execução no Django shell, totais de produção e hash Git da cópia [nao verificado]. `app/folha/export.py:685`, `app/folha/models.py:75`, `app/folha/models.py:120`, `app/folha/models.py:143`

```python
from bisect import bisect_left
from collections import Counter
from copy import copy
from datetime import timedelta
from functools import lru_cache

from django.db import connection, transaction
from django.db.models import Min, Q
from django.utils import timezone
from django_tenants.utils import schema_context

from colaboradores.models import Empresa
from folha.export import competencia_entregue
from folha.models import ExportacaoDominio
from ponto.janelas import janela_atual
from ponto.models import Ausencia, FechamentoMensal


def sondar():
    empresas = (2, 3, 4)
    agora = timezone.now()
    inicio = agora - timedelta(days=90)
    estados = dict(Ausencia.STATUS_CHOICES)
    contagem = Counter()
    totais = Counter()

    @lru_cache(maxsize=None)
    def marcos_disponiveis(empresa_id, mes, ano):
        aprovada_em = FechamentoMensal.objects.filter(
            colaborador__empresa_id=empresa_id, mes=mes, ano=ano,
            status__in=('aprovado', 'exportado'),
        ).aggregate(primeira=Min('aprovado_em'))['primeira']
        exportacoes = list(ExportacaoDominio.objects.filter(
            empresa_id=empresa_id, mes=mes, ano=ano, gerado_em__lte=agora,
        ).only('empresa_id', 'mes', 'ano', 'gerado_em', 'invalidada_em')
          .order_by('gerado_em', 'pk'))
        return aprovada_em, [reg.gerado_em for reg in exportacoes], exportacoes

    def entregue_no_ato(empresa_id, mes, ano, ato, datas, exportacoes):
        posicao = bisect_left(datas, ato) - 1
        if posicao < 0:
            return competencia_entregue(empresa_id, mes, ano, exportacoes=[])
        # K6 recebe a última versão da foto imediatamente anterior ao ato.
        # A invalidação posterior é retirada só da cópia em memória.
        foto = copy(exportacoes[posicao])
        foto._vigente_anotado = True
        if foto.invalidada_em is not None and foto.invalidada_em > ato:
            foto.invalidada_em = None
        return competencia_entregue(empresa_id, mes, ano, exportacoes=[foto])

    if connection.vendor != 'postgresql' or connection.in_atomic_block:
        raise RuntimeError('Use o shell PostgreSQL fora de outra transação.')

    with schema_context('juliani'), transaction.atomic(), connection.cursor() as cursor:
        cursor.execute('SET TRANSACTION ISOLATION LEVEL REPEATABLE READ, READ ONLY')
        cadastro = Empresa.objects.only('id', 'dia_inicio_competencia').in_bulk(empresas)
        ausencias = Ausencia.objects.filter(colaborador__empresa_id__in=empresas).filter(
            Q(criado_em__range=(inicio, agora)) | Q(aprovada_em__range=(inicio, agora))
        ).order_by().values_list(
            'colaborador__empresa_id', 'data', 'status', 'criado_em', 'aprovada_em',
        )
        for empresa_id, dia, status, criada, decidida in ausencias.iterator(chunk_size=2000):
            _, fim = janela_atual(dia, cadastro[empresa_id])
            mes, ano = fim.month, fim.year
            chave = (empresa_id, ano, mes, status if status in estados else 'outro')
            contagem.setdefault(chave, 0)
            aprovada, datas, exportacoes = marcos_disponiveis(empresa_id, mes, ano)
            for ato in {criada, decidida} - {None}:
                if inicio <= ato <= agora:
                    entregue = entregue_no_ato(empresa_id, mes, ano, ato, datas, exportacoes)
                    if entregue or (aprovada is not None and aprovada < ato):
                        contagem[chave] += 1
                        totais[empresa_id] += 1
                        break

    print('empresa|competencia|status_atual|ausencias')
    for (empresa_id, ano, mes, status), quantidade in sorted(contagem.items()):
        print(f'{empresa_id}|{mes:02d}/{ano}|{status}|{quantidade}')
    for empresa_id in empresas:
        print(f'{empresa_id}|total|todos|{totais[empresa_id]}')


sondar()
```

### 5. Classificação e dono

**MÃO ÚNICA.** A classificação da casa alcança mudanças em `ponto/`, fechamento e exportação. Aqui há um caminho concreto para mudar um TXT futuro de competência já entregue, mesmo com os valores do mensal da 09 protegidos. O ato isolado é reversível pelo fluxo da ausência e preserva o TXT anterior. Movimento de dinheiro já pago e irreversibilidade em produção [nao verificado]. `CLAUDE.md:255`, `app/ponto/services/ausencia.py:914`, `app/ponto/services/fechamento.py:721`, `app/folha/export.py:835`, `app/folha/models.py:173`

**L-099: ESTRUTURA.** A divergência examinada vem das guardas e dos leitores do código. **Obra dona da política de competência paga: `COMPETENCIA-PAGA-UM-JUIZ`**, que já lista a migração da guarda do fechamento e dos leitores. `RESOLVER-PASSA-NA-FRENTE` é dona do ato e da recusa de dia trancado no próprio POST, conforme o contrato registrado. `app/docs/LEIS.md:122`, `app/docs/BACKLOG.md:2373`, `app/docs/BACKLOG.md:2077`

## 30/11 13:52 · sessao f58b82819638 · E4C-F5-82-FALTA · leitura · origem=Code

## Triagem c7 — E4C-F5-82-FALTA

A3, A4 e o universo da API seguem em aberto. O `RELATO` operacional tira A3 do pouso e limita a c1 da API ao segundo eleitor entre abertas do mesmo dono, preservando a queda para o pai. As linhas 49–50 da cópia do commit estão vazias. Consultei essas linhas no `RELATO` operacional indicado pela obra. [DOSSIE/r.md:19–23](/home/ronald/saas-hasner/logs/E4C-F5-82-FALTA/DOSSIE/r.md:19) · [RELATO operacional:49–50](/home/ronald/saas-hasner/app/docs/RELATO.md:49) · [RELATO na cópia:49–50](/home/ronald/wt-codex-e4c-f5-82-falta-063557/app/docs/RELATO.md:49)

| Item | L/P/D | O que fazer | Arquivo:linha |
|---|:---:|---|---|
| 1 · A3 | **L** | Retirar a exigência do ID anunciado. Em `main`, o cartão nomeia a fechada da carga do colaborador e o POST elege entre **todas** as fechadas do container, por `fechada_em` e PK decrescentes. O diff transforma essa divergência preexistente em recusa, inclusive se a única fechada do container for alheia e o formulário vier sem ID. Restaurar o POST e conservar a projeção e a visibilidade do cartão de `main`. | `acoes_disputa.py:266–280` → `43d0f921c:app/chamados/services/acoes_disputa.py:264–270` · `app/chamados/services/fio.py:164–175,232–244,374–401` · `app/templates/chamados/partials/modal_fio.html:422–436` |
| 2 · A4 | **L** | Reverter os hunks da reabertura administrativa que introduzem o `atomic`, a leitura de ID/contador, as recusas de recarga e o `refresh_from_db`. Retirar os dois campos novos do formulário. Em `main`, o POST reelege na hora, devolve o erro original se faltar fechada e chama as portas existentes. A proteção da reabertura do **questionário** permanece. | `app/chamados/services/acoes_disputa.py:249–250,266–296` → `43d0f921c:app/chamados/services/acoes_disputa.py:264–279` · `app/templates/chamados/partials/modal_fio.html:408–409,433–436` · `app/chamados/views.py:1418–1434` |
| 3 · API | **L** | Restaurar o universo de `main`. As diretas vêm das abertas do próprio colaborador. O preenchimento por pergunta volta a percorrer `consulta_do_app` em PK crescente com `setdefault`, usa o destino em `VIVOS` e cai para o pai nos demais casos. Compartilhar com o fio somente a eleição das abertas diretas por container, em `-aberta_em, -pk`. O diff atual deixa uma pergunta já validada e ausente do cartão fornecer o `disputa_id` da correção. | `app/api/views.py:966,1014–1029,1161–1169,2693–2708` → `43d0f921c:app/api/views.py:1014–1040` · `app/chamados/services/fio.py:136–161` · `app/chamados/juizes.py:1502–1507` · `app/docs/RELATO.md:49` no operacional |
| 4 · Travas | **P** | **O diff cria a inversão neste POST.** Em `main`, a migração já existia e abria seu próprio `atomic`, adquirindo Disputas antes de Chamados. O novo `atomic` já segura o Chamado quando a migração pede D2 fechada, ausente do conjunto inicial. Retirar o `atomic` da ação junto com A4. **RED:** POST que alcança o irmão vivo, com pergunta de D2 fechada ancorada no chamado, e rastreio por transação que exige adquirir D2 antes do Chamado na migração. | `43d0f921c:app/chamados/services/acoes_disputa.py:264–279` · `43d0f921c:app/chamados/services/fio.py:2500–2513` · `app/chamados/services/acoes_disputa.py:268–296` · `app/chamados/models.py:1477–1482,2980–2999` · `app/chamados/services/fio.py:2471–2478,2523–2526` |
| 5 · Falha na explicação | **P** | Restaurar a carga de batidas dentro da explicação protegida por cartão. **RED:** GET com uma externa de hora validada, sem `data_evento` e com data legada inválida, mais uma externa sadia. Exigir HTTP 200 e a explicação sadia no HTML. A janela datada que pode perder um `data_hora` distante já vem de `main` e fica fora desta cura. | `app/chamados/services/fio.py:358–370,445–464` · `app/chamados/services/explicador.py:157–197` · `app/chamados/services/materializacao.py:638–645` · `43d0f921c:app/chamados/services/fio.py:434–451` · `43d0f921c:app/chamados/services/explicador.py:171–179` |
| 6 · A5/A6/R4 | **D** | O diagnóstico procede, mas a ampliação do teto de consultas fica fora do recorte. O R4 novo usa pendentes, que saem antes da testemunha, e as consultas da testemunha de validada e de `texto_desvio` já existiam em `main`. | `app/chamados/tests/test_e4c_f5_82c3c_cartao_misto.py:95–103,337–369` · `app/chamados/services/explicador.py:97–105` · `43d0f921c:app/chamados/services/explicador.py:122–144,198–204` · `app/chamados/juizes.py:805–815,863–866` · `logs/E4C-F5-82-FALTA/DOSSIE/r.md:11–14` |

## Lista fechada para o construtor c7

1. **Restaurar a reabertura administrativa de `main`.** Reverter os dois hunks da ação e os campos novos do formulário. Remover os dois REDs que exigem recarga e devolver os POSTs dos testes existentes ao payload anterior. Acrescentar o RED de ordem de trava do item 4, com registro separado por transação para distinguir as travas de atos sucessivos. `app/chamados/services/acoes_disputa.py:249–250,266–296` · `app/templates/chamados/partials/modal_fio.html:433–436` · `app/chamados/tests/test_e4c_f5_82c3c_cartao_misto.py:117–120,153,194,198–226` · `app/chamados/tests/test_reabrir_disputa_admin_sem_aberta.py:36–43` · `app/chamados/tests/test_e1_v9.py:44–53`
2. **Limitar a API ao segundo eleitor no container.** Restaurar o loop e o fallback de `main`. Usar uma eleição direta compartilhada com o fio sobre as abertas do próprio dono. Manter o RED das duas abertas do mesmo dono no container e a caracterização da queda para o pai. Trocar o teste que exige eleição pelo fio no destino por um caso em que a pergunta de maior PK está validada e ausente do cartão. O ID deve continuar vindo da candidata do app. `43d0f921c:app/api/views.py:1014–1040` · `app/api/views.py:1014–1029` · `app/chamados/services/fio.py:136–161` · `app/api/tests/test_chamados_v2_destino.py:62–102`
3. **Restaurar o isolamento da explicação e conservar A8.** Voltar a carga de batidas ao caminho avulso dentro do `try`, devolver o R4 de custo ao teste de `main` e acrescentar o RED do item 5. Preservar a ordenação externa por `(data_evento, pk)`, o RED visual de A8 e o selo de desempate R3. `app/chamados/services/fio.py:358–370,445–464` · `43d0f921c:app/chamados/services/explicador.py:166–179` · `43d0f921c:app/chamados/tests/test_e4c_f5_82c3c_cartao_misto.py:287–319` · `app/chamados/tests/test_e4c_f5_82c3c_cartao_misto.py:304–331,337–369`

Triagem somente leitura. Incidência em produção, deadlock efetivo e resultados da suíte, dos REDs e dos mutantes [nao verificado]. [nao verificado]

## 30/11 13:47 · sessao e32a41d1e1e6 · E4C-F5-82-FALTA · verificador · origem=Code

**BLOQUEIA 6.** O diff adota uma resposta para A4, escolhe o universo da API e deixa A3 com universos diferentes no cartão e no POST. Também há uma inversão de trava alcançável e dois problemas na carga de explicações. `app/chamados/services/acoes_disputa.py:266–296` · `app/api/views.py:1016–1029` · `app/chamados/services/fio.py:232–244,358–374,458–464`

Comparei em leitura as duas árvores locais. Os dez arquivos alterados e os hashes dos blobs de ambos os lados coincidem com o `delta.diff` anexado. A identidade dos commits Git, a incidência em produção, a suíte Django e a execução dos REDs e mutantes ficam [nao verificado]. `delta.diff:1` [nao verificado]

## Bloqueios

1. **A3 · o POST e o cartão continuam elegendo sobre conjuntos diferentes.** O cartão carrega as disputas do colaborador. O POST considera todas as fechadas do container. Se o cartão anuncia a própria D1 e a alheia D2 fechou depois, o POST pede recarga. Ao recarregar, o cartão volta a anunciar D1. Se só existe D2 e o cartão renderiza o formulário sem alvo, o POST também pede recarga, embora a recarga não forneça o alvo. A ação continua sem uma guarda de igualdade de dono entre a disputa eleita e o chamado. É uma resposta parcial a A3 imposta pelo anúncio, enquanto a eleição do POST conserva o universo anterior. `app/chamados/services/fio.py:164–175,232–244,374–401` · `app/chamados/services/acoes_disputa.py:266–289` · `app/templates/chamados/partials/modal_fio.html:422–436`

2. **A4 · a pergunta 2 do dossiê foi decidida, e a recusa cobre só ID e contador.** O POST passa a exigir o par anunciado e pede recarga quando um dos valores diverge. Cenário que passa pela guarda: o GET anuncia D1 fechada, D2 é aberta no mesmo container antes do POST, e D1 conserva ID e contador. Um GET novo esconderia o formulário pelo cabeçalho aberto. O POST antigo ainda reabre D1 e deixa duas abertas. Outro caso que o par não distingue é D1 reaberta pelo sistema e fechada novamente. A reabertura do sistema não consome o contador administrativo. Os REDs adicionados cobrem troca da fechada eleita e troca do contador. `app/chamados/services/acoes_disputa.py:266–296` · `app/chamados/services/fio.py:390–401` · `app/chamados/models.py:2191–2195,2425–2439` · `app/chamados/tests/test_e4c_f5_82c3c_cartao_misto.py:198–225`

3. **API · o segundo eleitor por ordenação sai, mas a disputa da ação pode divergir das perguntas do cartão.** O diff escolhe abertas do próprio dono, dá precedência ao container e limita a eleição por destino aos cartões visíveis em `VIVOS`. Nesse segundo passo concorre qualquer pergunta de disputa aberta. A lista exibida continua restrita ao C6 e conserva a queda para o pai quando o destino não é vivo. Cenário: duas disputas abertas sem container apontam para o mesmo destino vivo. D1 tem a resposta visível e corrigível. D2 tem a pergunta de maior PK, já validada. D2 vence a eleição, só D1 aparece nas perguntas, e a permissão pode sair verdadeira com o ID de D2. A porta de correção recebe esse ID e só procura corrigíveis em D2. Na base, a candidata por destino vinha da própria lista do app. O RED da queda cobre o caso simples em que a disputa já é a do container pai. `app/api/views.py:997–1029,1161–1169,2693–2708` · `app/chamados/services/fio.py:145–161` · `app/chamados/services/pergunta_no_app.py:45–77` · `app/chamados/juizes.py:1502–1507` · `app/chamados/models.py:2485–2493` · `app/api/tests/test_chamados_v2_destino.py:62–102` · `43d0f921c/app/api/views.py:1016–1040`

4. **Ordem de trava · a nova transação pode adquirir uma Disputa depois de um Chamado.** Um chamado encerrado pode ter irmão vivo do mesmo turno e uma pergunta ancorada em outra disputa fechada, D2. A ação trava a eleita e as abertas, depois trava o chamado. Ainda dentro desse `atomic`, `ch.reabrir()` pode redirecionar ao irmão e chamar a migração. A migração inclui D2 no conjunto de disputas a travar. D2 ficou fora da aquisição inicial por estar fechada e ser diferente da eleita. A ordem efetiva passa por `Chamado → Disputa`, apesar de cada chamada isolada usar `trava_na_ordem`. As recusas dentro do `atomic` também mantêm as travas durante a remontagem do modal. Deadlock efetivo [nao verificado]. `app/chamados/services/acoes_disputa.py:268–296` · `app/chamados/models.py:1419–1422,1477–1482,2932–2948,2980–2999` · `app/chamados/services/fio.py:658–662,2471–2478,2523–2526`

5. **A5 · uma falha de explicação externa passa a derrubar o modal inteiro.** A carga de batidas roda antes do `try` por cartão. Numa disputa externa sem `data_evento`, uma pergunta de hora validada com data legada inválida em `disputa.contexto[motivo]['data']` chega ao `date.fromisoformat` antes da proteção do cartão. Na base, a derivação dentro do explicador ficava sob o `except` que degradava aquela explicação. Há ainda uma limitação semântica já presente na base: se existe qualquer `data_evento`, a janela sai dessas datas. Uma resposta `data_hora` pode declarar um instante fora dela, inclusive em conversa cujo `data_evento` é o dia civil da emissão. A batida desse instante fica fora da carga usada para o diagnóstico. `app/chamados/services/fio.py:358–370,445–464` · `app/chamados/services/explicador.py:50–89,157–174,185–197` · `app/chamados/juizes.py:389–418` · `app/chamados/services/materializacao.py:638–645` · `app/chamados/models.py:3105–3113` · `43d0f921c/app/chamados/services/fio.py:442–451` · `43d0f921c/app/chamados/services/explicador.py:171–178`

6. **A5/A6/R4 · o selo melhorou, mas o caminho com batida continua fora da prova.** O teste exige HTML em cada cartão, inclui externa vazia e compara o total de consultas entre 1 e N cartões. As perguntas criadas estão pendentes, então `explicar_pergunta` retorna antes da testemunha de batida. Com N externas contendo uma pergunta de hora validada por disputa e sem batida plantada com lastro, cada explicação ainda chama a testemunha sem `carga`, que consulta batidas por pergunta. O ramo de cadastro também pode chamar `texto_desvio` por disputa. O lote resolve a consulta de vizinhança que o explicador fazia diretamente. O cenário validado ainda pode crescer com N e o RED atual não o exercita. `app/chamados/tests/test_e4c_f5_82c3c_cartao_misto.py:95–103,337–369` · `app/chamados/services/explicador.py:97–105,121–143,220–246` · `app/chamados/juizes.py:240–252,805–815,863–866` · `app/chamados/services/desvio_escala.py:38–65,100–110`

## Escritores, leitores e significado

| Campo ou função | Escrita, leitura e diferença relevante |
|---|---|
| **Dono, container, `pk`, `aberta_em`, `fechada_em`, `aberta` da disputa** | A emissão cria a disputa com dono e container. `aberta_em` é carimbo do nascimento. `fechar` grava `fechada_em`, `reabrir_admin` e `reabrir_sistema` o limpam, e `aberta` lê a nulidade. Leem esses dados os dois seletores do fio, a API, a partição do app, o modal e o sinal do pai. `aberta` indica estado da disputa. C6 julga vida da pergunta e C7 julga se a disputa pode fechar. `app/chamados/services/disputa_emissao.py:601–606,1137–1142,1372–1377` · `app/chamados/models.py:1914–1929,1986–1989,2038–2044,2191–2195,2411–2439` · `app/chamados/services/fio.py:145–175,232–261` · `app/chamados/services/pergunta_no_app.py:80–92` · `app/chamados/signals.py:19–46` |
| **`reaberturas_admin`, `reaberturas_colab` e campos do formulário** | `reabrir_admin` grava o primeiro contador e `reabrir_por_colab` grava o segundo. O fio projeta alvo, visibilidade e contador. O modal usa o contador para o limite e só o envia como contagem anunciada quando existe alvo. Sem alvo, o contador de exibição pode ser o do cabeçalho. O POST lê ID e contagem anunciados, e a auditoria lê o contador efetivo. O homônimo `disputa_anunciada` na rota do questionário vem acompanhado de `corrigiveis_anunciadas`, que conta perguntas. A API e o cartão do colaborador leem o contador de correções do colaborador. `app/chamados/models.py:2400–2423,2504–2527` · `app/chamados/services/fio.py:386–401,503–511` · `app/templates/chamados/partials/modal_fio.html:418–436` · `app/chamados/services/acoes_disputa.py:266–285,323–325` · `app/chamados/views.py:1415–1434` · `app/api/views.py:1161–1169` · `app/templates/chamados/partials/_card_atendimento.html:199–206` |
| **`PerguntaDisputa.disputa`, `chamado_destino`, `pk`, `status_local` e seleção** | `_nascer` grava a disputa e o destino. Reuso e `reapontar_resolvedora` podem trocar o destino. O escritor de transição de status é `_gravar_estado`. `chamado_que_lista` ancora pelo destino existente, com queda ao container na ausência de destino. A API também cai ao pai quando o destino está fora de `VIVOS`. O seletor unitário do fio é usado pelo POST do fio, pela reabertura do questionário e pela cobrança. `VIVOS` inclui `registrado`. `ENCERRADOS` cobre `resolvido` e `fechado`, e `TERMINAIS` inclui também `cancelado` e `superado`. `app/chamados/models.py:213–240,3308–3332` · `app/chamados/services/fio.py:97–161,732–747,1153–1162` · `app/chamados/views.py:1412–1428` · `app/chamados/views_cobrar.py:163,222` · `app/api/views.py:1014–1029` · `app/chamados/catalogo/motor.py:22–32` |
| **`perguntas_por_chamado`, `disputa_por_chamado`, `disputa_id` e correção** | A API monta o mapa de perguntas pela consulta do app e recebe o mapa de disputas do seletor em lote. O serializador usa o primeiro para as perguntas e `aguarda_o_colaborador`, e o segundo para ID e limite. A porta REST procura a disputa por ID, dono e abertura e chama `reabrir_por_colab`. O consumo no cliente nativo fica [nao verificado]. `app/chamados/services/pergunta_no_app.py:45–92` · `app/chamados/services/fio.py:203–214` · `app/api/views.py:1016–1029,1137–1169,2686–2712` · `app/api/urls.py:94` |
| **`data_evento`, `conversa`, `tipo_resposta`, `estado`, resposta e slot** | `gravar_dia_do_fato` atribui a data. A porta de conversa fornece o dia civil e o leitor de dia do turno exclui conversas. A emissão grava tipo, motivo e texto da pergunta no nascimento. A resposta e a validação têm portas próprias. `estado` lê a sequência composta e os carimbos, e `_slot_esperado` lê a resposta vigente. Para `hora`, delega ao plantio, que pode passar ao dia seguinte. Para `data_hora`, usa a data civil declarada. A API e o explicador exibem a coluna `data_evento`. O lote do explicador também a usa para delimitar batidas. `app/chamados/services/fio.py:975–986` · `app/chamados/models.py:3100–3113,3328–3334,3348–3368,4701` · `app/chamados/services/disputa_emissao.py:1471,1532` · `app/chamados/services/validacao.py:171,711` · `app/chamados/juizes.py:339–343,360–423` · `app/chamados/services/materializacao.py:638–645,705–720` · `app/chamados/services/explicador.py:97–100,152–174` · `app/api/views.py:1147–1154` |
| **`Batida.colaborador_id`, `timestamp`, `tipo`, `pk` e janelas** | `registrar_batida` insere os dados, e a troca de tipo usa `anotar`. O lote carrega por dono e instante e entrega a lista a `_explicar_validada`. A janela de vizinhança parte da meia-noite civil no fuso local, com fim exclusivo na leitura de vizinhança. A busca próxima do slot usa ±20 minutos com as duas pontas inclusivas. O diagnóstico lê batidas sem filtrar retratação. A testemunha do C6 exige batida viva para provar o fato. `app/ponto/registro_batida.py:170–178,223–226,255` · `app/ponto/services/flip_batida.py:29–49` · `app/chamados/services/explicador.py:64–93,152–161,178–201` · `app/chamados/juizes.py:240–252,863–866` · `app/config/settings/base.py:94` |
| **`perguntas_por_disputa`, `batidas`, `ch.explicacao`, C7 e ordem** | O montador grava os mapas em memória. `None` pede carga ao explicador e `[]` representa carga vazia. O explicador produz a projeção e delega fechamento a `pode_fechar`. O modal lê resumo e itens, e `desenlace` lê também o resultado e o indicador de gravação. A8 foi atendido no caminho externo: a carga externa e a avulsa usam `(data_evento, pk)`. A carga própria do fio segue por `id`, e o explicador preserva a ordem recebida. `app/chamados/services/fio.py:302–336,358–370,445–464,565–571` · `app/chamados/services/explicador.py:27,215–231,255` · `app/chamados/models.py:2038–2044` · `app/chamados/services/desenlace.py:62–83` · `app/templates/chamados/partials/modal_fio.html:479–490` |
| **Escritas laterais da ação e do GET** | O POST delega a reabertura, o nascimento da conversa e a transição do chamado às portas existentes. Depois do bloco de estado, anexa nota e dispara push e auditoria. O GET mantém a chamada a `marcar_lidas`, que grava o carimbo de leitura consumido pelo serializador. A reabertura do chamado pode recusar ou redirecionar pelas guardas próprias. `app/chamados/services/acoes_disputa.py:284–325` · `app/chamados/models.py:1428–1508,2388–2423,3105–3113` · `app/chamados/services/nota.py:75–109,126–133` · `app/core/auditoria.py:8–26` · `app/api/views.py:1031–1032,1105–1118` |

## Catracas e checklist

- **`REGISTRO`, `LINHAS_REGISTRADAS`, B1/B2 e `testes_sem_relogio` conferem.** Rodei os dois censos estáticos em memória sobre ambas as árvores. O `.date()` que atribuía `_d0` saiu, e o detector mediu B1 **78 → 77**, B2 **191 → 190**, derivações **81 → 80** e pareadores **9 → 9**. Registro, linhas, composição e `CLASSIFICAR` bateram nos dois lados. A lista de relógio bateu integralmente com o detector, **452 → 451**, após a troca para data UTC fixa no teste. O detector B1/B2 é lexical e essa baixa não prova a semântica da janela. `43d0f921c/app/chamados/services/explicador.py:77` · `app/chamados/services/explicador.py:79–84,152–161` · `app/core/medida_turno_do_par.py:197–228,426–444` · `app/core/tests/test_medida_turno_do_par.py:111–112,548–575` · `app/core/tests/test_selo_teste_sem_relogio.py:24–45,58–74` · `app/core/tests/testes_sem_relogio.txt:128–132` · `app/chamados/tests/test_reabrir_disputa_admin_sem_aberta.py:31–34`
- **Segundo juiz, fonte única e segundo escritor.** C4, C6, C7 e C21 continuam nas autoridades registradas. A eleição REST em dicionário foi substituída pelo seletor do fio. Os recortes de A3 e a separação entre eleição e ancoragem na API ainda produzem respostas diferentes nos casos acima. As mutações persistentes acrescentadas ao fluxo passam pelas portas existentes. `app/core/juizes.py:292–313` · `app/chamados/services/fio.py:145–175,232–244,727–747` · `app/api/views.py:1016–1029` · `app/chamados/services/acoes_disputa.py:281–300`
- **Relógio, dois significados, ordem e `except`.** As chamadas novas de `localtime(ts)` e `make_aware` convertem valores fornecidos. A conversa continua tomando o dia civil na porta existente. O campo com duas semânticas relevantes é `data_evento`, conforme o discriminador `conversa`. A inversão de trava está no bloqueio 4. O `except ValueError` já existia e foi movido para dentro do `atomic`. A mudança relevante no tratamento de falhas é a carga externa ter ficado fora do `except` por cartão. `app/chamados/services/explicador.py:152–174` · `app/chamados/models.py:3105–3113` · `app/chamados/juizes.py:339–343` · `43d0f921c/app/chamados/services/acoes_disputa.py:264–271` · `app/chamados/services/acoes_disputa.py:268–296` · `app/chamados/services/fio.py:358–370,445–464`
- **Mordida dos REDs.** R3 exige a maior PK no empate e a cláusula SQL com `id DESC`, cobrindo estaticamente a retirada ou inversão do desempate. A8 exige a ordem visível por data e PK. R4 passou a acusar explicação suprimida e crescimento no cenário pendente. Os cenários que escapam aos REDs de A4, API e R4 estão nos bloqueios 2, 3 e 6. Resultados dos mutantes [nao verificado]. `app/chamados/tests/test_e4c_f5_82c3c_cartao_misto.py:198–225,304–331,337–369` · `app/api/tests/test_chamados_v2_destino.py:62–102`

## 30/11 13:45 · sessao eb7a3b644779 · TELA-DIZ-TIPO-DO-TOQUE · verificador · origem=Code

## 1. De onde vem a frase

A frase padrão vem da matriz de **status** no próprio JS. `ja_registrada` mostra “Essa batida já estava registrada” e `ignorada_intervalo` mostra “Não registramos esta batida. Você bateu há pouco.” Esse ramo usa apenas `status` e `mensagem`. A sugestão exibida antes do toque vem de `proximo_tipo_de`, o juiz registrado que os kernels também consultam para a batida ao vivo. Na confirmação `ok`, a tela valida o tipo e o timestamp devolvidos, usa o tipo para a cor e exibe `mensagem` como texto. [bater_ponto_v2.html:160](/home/ronald/codex_ws/f1e6f051733f3387b45a53c4ece80acc5793100b/app/templates/ponto/bater_ponto_v2.html:160) [triagem_batida.py:193](/home/ronald/codex_ws/f1e6f051733f3387b45a53c4ece80acc5793100b/app/ponto/services/triagem_batida.py:193) [core/juizes.py:217](/home/ronald/codex_ws/f1e6f051733f3387b45a53c4ece80acc5793100b/app/core/juizes.py:217) [api/views.py:556](/home/ronald/codex_ws/f1e6f051733f3387b45a53c4ece80acc5793100b/app/api/views.py:556) [api/views_core.py:542](/home/ronald/codex_ws/f1e6f051733f3387b45a53c4ece80acc5793100b/app/api/views_core.py:542)

## 2. Duas cascas

O teste rende o mesmo template e executa o mesmo JS com ambas as cascas, substituindo `base.html` no loader. Na rota real, `/ponto/bater-v2/?app=1` recebe `base_tpl=base_app.html` pelo processador de contexto, mas o template estende `base.html` literalmente. As duas bases têm o bloco `content`, `pwa.js` e `_dialogo.html`, que fornece o toast. `_js_cobranca.html` e `_copiloto.html` ficam só em `base.html`. A matriz está no próprio template de batida. [test_camera_alternativa_previa.py:144](/home/ronald/codex_ws/f1e6f051733f3387b45a53c4ece80acc5793100b/app/ponto/tests/test_camera_alternativa_previa.py:144) [ponto/urls.py:12](/home/ronald/codex_ws/f1e6f051733f3387b45a53c4ece80acc5793100b/app/ponto/urls.py:12) [ponto/views.py:379](/home/ronald/codex_ws/f1e6f051733f3387b45a53c4ece80acc5793100b/app/ponto/views.py:379) [context_processors.py:194](/home/ronald/codex_ws/f1e6f051733f3387b45a53c4ece80acc5793100b/app/core/context_processors.py:194) [bater_ponto_v2.html:1](/home/ronald/codex_ws/f1e6f051733f3387b45a53c4ece80acc5793100b/app/templates/ponto/bater_ponto_v2.html:1) [base.html:20](/home/ronald/codex_ws/f1e6f051733f3387b45a53c4ece80acc5793100b/app/templates/base.html:20) [base.html:336](/home/ronald/codex_ws/f1e6f051733f3387b45a53c4ece80acc5793100b/app/templates/base.html:336) [base.html:388](/home/ronald/codex_ws/f1e6f051733f3387b45a53c4ece80acc5793100b/app/templates/base.html:388) [base.html:432](/home/ronald/codex_ws/f1e6f051733f3387b45a53c4ece80acc5793100b/app/templates/base.html:432) [base_app.html:20](/home/ronald/codex_ws/f1e6f051733f3387b45a53c4ece80acc5793100b/app/templates/base_app.html:20) [base_app.html:94](/home/ronald/codex_ws/f1e6f051733f3387b45a53c4ece80acc5793100b/app/templates/base_app.html:94) [base_app.html:145](/home/ronald/codex_ws/f1e6f051733f3387b45a53c4ece80acc5793100b/app/templates/base_app.html:145)

## 3. Escritores e leitores

- **`ok`**. Os dois kernels escrevem o envelope com `batida.tipo` e chamam `mensagem_batida_registrada` com o timestamp da batida em hora local. **`ja_registrada`** usa `resposta_batida_existente` tanto no dedup da API quanto no reúso pela porta. **`ignorada_intervalo`** usa `resposta_se_colidiu`, que escreve o tipo da batida oposta identificada pela porta. A frase rica usa o mesmo catálogo nos três status. [api/views.py:527](/home/ronald/codex_ws/f1e6f051733f3387b45a53c4ece80acc5793100b/app/api/views.py:527) [api/views.py:781](/home/ronald/codex_ws/f1e6f051733f3387b45a53c4ece80acc5793100b/app/api/views.py:781) [api/views_core.py:513](/home/ronald/codex_ws/f1e6f051733f3387b45a53c4ece80acc5793100b/app/api/views_core.py:513) [api/views_core.py:775](/home/ronald/codex_ws/f1e6f051733f3387b45a53c4ece80acc5793100b/app/api/views_core.py:775) [resposta_batida.py:7](/home/ronald/codex_ws/f1e6f051733f3387b45a53c4ece80acc5793100b/app/ponto/services/resposta_batida.py:7) [resposta_batida.py:28](/home/ronald/codex_ws/f1e6f051733f3387b45a53c4ece80acc5793100b/app/ponto/services/resposta_batida.py:28) [resposta_batida.py:49](/home/ronald/codex_ws/f1e6f051733f3387b45a53c4ece80acc5793100b/app/ponto/services/resposta_batida.py:49)
- **Semântica no leitor.** Ausente, `""`, `null` e objeto têm o mesmo destino no v2. Para os dois status de aviso, cai na matriz. Para `ok`, cai em “Não foi possível confirmar”. Uma string só de espaços passa e pode deixar o aviso visualmente em branco. O `tipo` devolvido pertence à batida identificada pelo `id`, que na colisão é a oposta. O sincronizador PWA lê o JSON e baixa a pendência sem consultar `tipo` ou `mensagem`. Comportamento do APK e payloads em produção **[nao verificado]**. [bater_ponto_v2.html:165](/home/ronald/codex_ws/f1e6f051733f3387b45a53c4ece80acc5793100b/app/templates/ponto/bater_ponto_v2.html:165) [resposta_batida.py:32](/home/ronald/codex_ws/f1e6f051733f3387b45a53c4ece80acc5793100b/app/ponto/services/resposta_batida.py:32) [pwa.js:153](/home/ronald/codex_ws/f1e6f051733f3387b45a53c4ece80acc5793100b/app/static/pwa.js:153)

## 4. Os 12 casos

São duas cascas × dois status × três formas de `mensagem`. Na execução em memória do leitor JS, **12/12 passaram com o trecho atual e 12/12 passaram com o trecho anterior do delta**. O anterior já mostrava as duas frases fixas. No mutante que manda `d.mensagem` direto ao aviso, **12/12 falharam**. No mutante que usa `d.mensagem || mensagemPadrao`, **só os 4 casos de objeto falharam**. Nenhum caso aceita texto visível vazio, pois o teste exige a frase exata. O smoke completo no Chromium fica **[nao verificado]**. Ele cria e apaga arquivos temporários. [bater_ponto_v2.html:169](/home/ronald/codex_ws/f1e6f051733f3387b45a53c4ece80acc5793100b/app/templates/ponto/bater_ponto_v2.html:169) [test_tela_diz_o_que_o_servidor_disse.py:165](/home/ronald/codex_ws/f1e6f051733f3387b45a53c4ece80acc5793100b/app/ponto/tests/test_tela_diz_o_que_o_servidor_disse.py:165) [test_tela_diz_o_que_o_servidor_disse.py:254](/home/ronald/codex_ws/f1e6f051733f3387b45a53c4ece80acc5793100b/app/ponto/tests/test_tela_diz_o_que_o_servidor_disse.py:254)

## Veredito — BLOQUEIA 5

1. **Segundo escritor e derivação paralela no POST legado.** Reproduzi a colisão com uma `E` às 18:02:30, retratada logo após a porta recusar a nova batida. Os kernels preservam `id=2`, `tipo=E` e a hora. O legado descarta o conflito, consulta de novo e devolve `id=null`, `tipo=null` e a frase genérica. No dedup antecipado, o legado também escreve `ja_registrada` só com `id`. [triagem_batida.py:667](/home/ronald/codex_ws/f1e6f051733f3387b45a53c4ece80acc5793100b/app/ponto/services/triagem_batida.py:667) [triagem_batida.py:704](/home/ronald/codex_ws/f1e6f051733f3387b45a53c4ece80acc5793100b/app/ponto/services/triagem_batida.py:704) [test_dedup_retratada_c2.py:255](/home/ronald/codex_ws/f1e6f051733f3387b45a53c4ece80acc5793100b/app/ponto/tests/test_dedup_retratada_c2.py:255)
2. **Teste sem mordida contra o código anterior.** Os 12 casos protegem a matriz contra sua remoção, mas ficam verdes com o leitor antigo que sempre ignorava a mensagem rica. [test_tela_diz_o_que_o_servidor_disse.py:254](/home/ronald/codex_ws/f1e6f051733f3387b45a53c4ece80acc5793100b/app/ponto/tests/test_tela_diz_o_que_o_servidor_disse.py:254)
3. **Relógio fora da borda na fila de flip.** A rodada captura `T`, mas cada fonte lê seu próprio `now()`. Um par com a segunda batida exatamente em `T − dias` entra pelo corte de `T` e some se a fonte rodar um microssegundo depois. [flip_auto.py:31](/home/ronald/codex_ws/f1e6f051733f3387b45a53c4ece80acc5793100b/app/ponto/services/flip_auto.py:31) [flip_auto.py:116](/home/ronald/codex_ws/f1e6f051733f3387b45a53c4ece80acc5793100b/app/ponto/services/flip_auto.py:116) [flip_auto.py:263](/home/ronald/codex_ws/f1e6f051733f3387b45a53c4ece80acc5793100b/app/ponto/services/flip_auto.py:263)
4. **C6 aplica o horizonte depois de reduzir os atos.** Reproduzi em memória resposta em `T−1s`, validação em `T` e devolução em `T+1s`. Julgando em `T`, o código atual diz que a pergunta está viva. Com os atos recortados em `T`, a validação ainda vale e a pergunta está encerrada. [chamados/juizes.py:1479](/home/ronald/codex_ws/f1e6f051733f3387b45a53c4ece80acc5793100b/app/chamados/juizes.py:1479) [chamados/juizes.py:1502](/home/ronald/codex_ws/f1e6f051733f3387b45a53c4ece80acc5793100b/app/chamados/juizes.py:1502) [chamados/models.py:4568](/home/ronald/codex_ws/f1e6f051733f3387b45a53c4ece80acc5793100b/app/chamados/models.py:4568)
5. **Leitura paralela da validação e dois significados na legenda.** Uma validação vigente na trilha com `validada_em` vazio fica fora da fila de recusas de flip. Na procedência, uma batida com só carimbo de materialização ganha a legenda “Resposta validada”. O delta volta a consultar colunas onde a leitura do ato distingue esses casos. [flip_auto.py:123](/home/ronald/codex_ws/f1e6f051733f3387b45a53c4ece80acc5793100b/app/ponto/services/flip_auto.py:123) [chamados/models.py:3734](/home/ronald/codex_ws/f1e6f051733f3387b45a53c4ece80acc5793100b/app/chamados/models.py:3734) [procedencia_batida.py:70](/home/ronald/codex_ws/f1e6f051733f3387b45a53c4ece80acc5793100b/app/ponto/services/procedencia_batida.py:70)

## 30/11 13:43 · sessao a2725d2a8e1f · FIM-DE-SEMANA-JA-OS-6-DO-RETRATO · verificador · origem=Code

**BLOQUEIA 1 — o consumidor limita a fila ao `agora` da entrada, mas ainda pode lavrar com esse carimbo usando uma testemunha posterior.** A exclusão de dias na religação direta não alcança a retratação de chamados nem o reaponte que ela pode disparar. `app/chamados/reconciliador.py:1517–1525,1546–1557`, `app/chamados/rejuncao.py:138–158`, `app/chamados/models.py:413–427,465–479`, `app/chamados/services/fio.py:985–1001`.

### 1. Caminhos de escrita

| Caminho | Pode ler estado gravado depois de `agora`? |
|---|---|
| `rejuntar_perguntas_dos_eventos` | **A célula fica de fora** se a mesma consulta enxergar um evento posterior ainda pendente e com tentativas disponíveis para aquele colaborador e dia. **A lavra ainda pode ler testemunha posterior** para uma célula admitida. A busca da batida pelo slot filtra `timestamp`, sem teto em `Batida.criado_em`. `app/chamados/rejuncao.py:138–158`, `app/chamados/reconciliador.py:1416–1419`, `app/chamados/juizes.py:240–252,866–872`. |
| `rejuntar_celula_dos_vivos` | **Sim.** Busca a célula atual dos chamados vivos do colaborador, inclusive fora das datas do lote. Esse save grava a FK e `atualizado_em`. Os receivers de fechamento e de julgamento saem sem lavrar nesse save de chamado vivo com status igual. A FK pode ser usada pelas etapas seguintes do mesmo ato. `app/chamados/rejuncao.py:59–107`, `app/chamados/services/vinculos.py:65–66,93–102`, `app/chamados/signals.py:92–107,187–198`, `app/chamados/reconciliador.py:1546–1553`. |
| `retratar_perguntas_absolvidas_por_celula` | **Sim.** Relê a FK e o veredito atual da célula. O C6 recorta a sequência da pergunta, mas usa o veredito e a ata atuais. A chamada direta grava `materializada_em=agora` pela via `celula_absolveu`, com `lavrar_veredito=False` por padrão. O fechamento da disputa pode acionar o pai e chegar a `reconciliar`. `app/chamados/reconciliador.py:664–729,748–778,803–814`, `app/chamados/juizes.py:1509–1514,1526–1543,1561–1577`, `app/chamados/models.py:3481,3533,3576–3584`, `app/chamados/signals.py:24–48`. |
| `retratar_chamados_absolvidos_por_celula` | **Sim.** Varre os chamados de turno vivos do colaborador e consulta o veredito e os marcos atuais da célula, sem teto. A retratação chega a `reconciliar`, que herda o par do consumidor. Pode reapontar uma viva pelo gate, relavrar perguntas de destino em `_gravar_estado` ou chegar a `carimbar(..., lavrar_veredito=True)` pelo S128, também acionado pelo S143. `app/chamados/reconciliador.py:1141–1176,553–576,602–616`, `app/chamados/models.py:326–334,465–479,677–727`, `app/chamados/signals.py:113–119`, `app/chamados/services/disputa_emissao.py:2023–2043,2133–2159`. |
| `reapontar_resolvedora` | **Sim.** Com `religar_celula=True`, relê a pergunta e pode buscar a célula atual pela data, sem a exclusão da `rejuncao`. O C2 chama esse ramo. O gate de fechamento usa o ramo comum, que também chama `salvar_costura` se mudar o destino, mesmo sem ligar a célula. Em ambos, a lavra usa o par herdado e a busca do slot admite batida gravada depois dele. `app/chamados/services/fio.py:1064–1068,1098–1105,1136–1169,985–1001`, `app/chamados/reconciliador.py:1087–1100`, `app/chamados/models.py:465–472`, `app/chamados/juizes.py:240–252,866–869`. |

Há outras entradas para a mesma escrita. A retratação por premissa e o fechamento por lastro leem o estado corrente e chegam aos gates de fechamento acima. A fábrica relê as células atuais das datas do lote, pode chegar ao C2 pela emissão e pode chamar `salvar_costura` pelo reúso de `abrir`, inclusive via re-chaveamento. Essas leituras também podem incorporar estado posterior. `app/chamados/reconciliador.py:1643–1656`, `app/ponto/services/lastro.py:388–403`, `app/chamados/services/fabrica_da_celula.py:160–178,295–309`, `app/chamados/services/disputa_emissao.py:455–476`, `app/chamados/models.py:3259–3262,3318–3332,3364–3372`, `app/chamados/services/fio.py:1268–1277`.

### 2. Pergunta do dia excluído

Na religação direta, `celula is None` dá `continue` antes do juiz da lâmpada, da atribuição da FK e do save. A mesma pergunta sem FK fica fora do seletor de `retratar_perguntas_absolvidas_por_celula`. Ainda assim, pode ser reapontada pelo gate do chamado ou, se já carimbada e elegível, ter o carimbo desfeito pela fábrica no mesmo ato. A exclusão é local ao dicionário da religação. `app/chamados/rejuncao.py:130–158`, `app/chamados/reconciliador.py:757–778`, `app/chamados/models.py:370–377,392–427,465–472`, `app/chamados/services/fabrica_da_celula.py:148–156,213–216,304–308`, `app/chamados/services/relavra_via.py:238–250`.

### 3. Baixa e tentativas

- **`criado_em > agora`** fica fora de `lote` e de `ids`. O consumidor não dá baixa nem incrementa `tentativas` desse evento. Ele fica elegível no próximo ato cujo corte o inclua, se continuar pendente e com tentativas disponíveis. `app/chamados/reconciliador.py:1416–1419,1522–1534,1583–1600`.
- **`criado_em == agora`** é elegível pelo `lte` e não veta o dia pelo `gt`. Se for lido, recebe o tratamento normal do lote. Sucesso dá baixa com `processado_em=agora`, falha incrementa tentativa e adiamento sem falha mantém pendente. `app/chamados/rejuncao.py:142–146`, `app/chamados/reconciliador.py:1522–1528,1583–1593`.

### 4. Escritores e leitores

| Campo | Quem escreve e com qual relógio | Quem lê |
|---|---|---|
| `EventoCelula.criado_em` | `emitir_evento_celula` faz o `create` sem passar o campo. O `auto_now_add` carimba no INSERT, inclusive em eventos emitidos durante um ato do consumidor. Usa o relógio da criação da linha, que pode ser posterior ao `agora` do consumidor. `app/ponto/portas/celula.py:981–1002`, `app/escala/models.py:1871–1877`, `app/chamados/models.py:3676–3695`. | Consumidor, exclusão de dias na religação, métrica do pendente mais velho, vigia de hora que testa prazo no instante do último evento, ponta pequena e foto genérica. `app/chamados/reconciliador.py:1434–1438,1522–1525`, `app/chamados/rejuncao.py:142–146`, `app/ponto/services/vigia_de_hora.py:107–123`, `app/ponto/services/ponta_pequena.py:110–118`, `app/chamados/services/foto_e4b.py:247–252,269–273`. |
| `PerguntaDisputa.julgado_em` | `lavrar` atribui o campo e pode salvá-lo diretamente. `salvar_costura`, `carimbar` com relavra e `relavra_via` persistem o valor calculado pela mesma função. `desfazer_lavra_em_memoria` restaura a foto na instância. No consumidor, os caminhos acima usam o par da entrada. A lavra avulsa lê o próprio relógio, inclusive no cron de stale. O backfill tem atribuição própria com `now()` na entrada do comando e persiste pela porta de lote. `app/chamados/veredito_lavrado.py:237–296`, `app/chamados/services/fio.py:985–1001`, `app/chamados/models.py:3506–3523,3576–3587`, `app/chamados/services/relavra_via.py:114–128`, `app/chamados/management/commands/lavrar_perguntas_stale.py:57–60,86–89`, `app/chamados/management/commands/backfill_veredito_lavrado.py:94–106,138–146`. | `esta_stale` e `relogio_virou`, usados pela tarefa do dia e pelo auditor. A varredura do raio-X também lê a coluna diretamente. `foto_da_lavra`, a foto genérica e a foto de reversão do passivo guardam o valor. `app/chamados/veredito_lavrado.py:107–116,213–234,287–296`, `app/chamados/services/tarefa_do_dia.py:485–489`, `app/chamados/management/commands/auditar_invariantes_chamados.py:1185–1195`, `app/chamados/services/raiox.py:31–48`, `app/chamados/services/foto_e4b.py:247–252,272–273`, `app/chamados/services/passivo_validado.py:67–88`. |

### 5. Checklist

- **Segundo juiz e segundo escritor.** O delta usa o C6 e o juiz da lâmpada existentes, com escrita pela porta de costura. A exclusão nova é uma seleção do outbox. A atribuição avulsa do backfill já está na cópia, fora do consumidor. `app/core/juizes.py:298`, `app/chamados/rejuncao.py:123–158`, `app/chamados/services/fio.py:985–1001`, `app/chamados/management/commands/backfill_veredito_lavrado.py:133–146`.
- **Relógio fora da borda e campo com dois significados.** A lavra do consumidor herda o par da borda. A inconsistência é usar `julgado_em` como instante da lavra e como corte para aceitar o resultado histórico, embora a testemunha possa vir depois. `EventoCelula.criado_em` registra a criação da linha. A baixa tem campo próprio. `app/chamados/reconciliador.py:1517–1518,1537,1581–1593`, `app/chamados/models.py:2941–2946`, `app/chamados/veredito_lavrado.py:213–234,262–283`, `app/escala/models.py:1871–1877`.
- **Derivação paralela.** Persiste a divergência do laudo anterior. Com validação às 10h, devolução às 12h, coluna zerada e corte às 11h, a face SQL elimina a validação antes do corte. A leitura usada pelo C6 corta a sequência primeiro e conserva a validação. O selo citado compara as duas faces sem passar `agora`. `app/chamados/models.py:3800–3830,4666–4702`, `app/chamados/juizes.py:1509–1514`, `app/chamados/tests/test_e4c_f2_leitura_do_ato.py:179–201`.
- **Testes e travas.** Por inspeção, o primeiro RED acusa a retirada do filtro da fila e o segundo acusa a retirada da exclusão do dia. As duas retratações, o lastro e a fábrica estão simulados, então os REDs deixam passar o cenário abaixo. A consulta nova entra depois de `trava_na_ordem(colab.pk)`. É uma leitura da célula com subconsulta do outbox, sem novo `select_for_update`. O `.exists()` anterior é a triagem das candidatas. Execução dos REDs, SQL e concorrência real [nao verificado]. `app/chamados/tests/test_os6_consumidor_horizonte_memoria.py:41–46,74–99,107–149`, `app/chamados/rejuncao.py:130–148`, `app/chamados/models.py:3023–3051`.

**Cenário concreto do bloqueio.** Às 10:00, o consumidor tem um evento elegível para o dia de uma pergunta de hora sem FK de célula, com resposta vigente e carimbo anterior pela via `declaracao`. Ela ainda está viva pelo C6 e aponta para um chamado de turno. Às 10:01, ficam visíveis uma batida com horário de ponto **09:30**, no slot da pergunta, e a célula que absolve o dia, com seu evento posterior. A religação direta pula o dia. Se o chamado ainda está vivo e há outro credor vivo compatível do mesmo dia, a retratação lê a célula nova e o gate reaponta a pergunta para esse credor. `salvar_costura` pode então gravar `sim` com `julgado_em=10:00`. Uma consulta às **10:00:30** pode aceitar essa lavra, pois o marco histórico exclui a batida criada às 10:01. Cenário derivado do código. Ocorrência em produção [nao verificado]. `app/chamados/rejuncao.py:138–158`, `app/chamados/juizes.py:1531–1543,2370–2386,240–252,866–869`, `app/chamados/models.py:413–427,465–479,2068–2074,4320–4323`, `app/chamados/reconciliador.py:1141–1176`, `app/chamados/services/fio.py:1151–1162,991–1001`, `app/chamados/veredito_lavrado.py:163–179,213–234,262–283`, `app/chamados/services/tarefa_do_dia.py:485–489`.

## 30/11 13:40 · sessao 746298c4d636 · E4C-F5-82-FALTA · construtor · origem=Code

`fechada_em` usa uma data fixa, e `le_relogio_solto` retornou `0`. (`app/chamados/tests/test_reabrir_disputa_admin_sem_aberta.py:33`, `app/core/tests/test_selo_teste_sem_relogio.py:32`)  
Diff da linha 131 de `app/core/tests/testes_sem_relogio.txt`: `-chamados/tests/test_reabrir_disputa_admin_sem_aberta.py`.  
O diff total contra `55fd45e56` mostrou `1 file changed, 1 deletion(-)`. (`app/core/tests/testes_sem_relogio.txt:131`)  
RED antes da remoção, estado que o mutante restaura ao recolocar a linha: `FAILED (failures=1)` em `test_a_lista_so_encolhe`. (`app/core/tests/test_selo_teste_sem_relogio.py:74`)  
Selo inteiro após a remoção: `Ran 3 tests in 5.151s` → `OK`. Usei `unittest.TestCase` em memória porque `django.test` não estava disponível. (`app/core/tests/test_selo_teste_sem_relogio.py:18`)

## 30/11 13:34 · sessao 1ecd7c398111 · RESOLVER-PASSA-NA-FRENTE · sonda · origem=Code

Usei a saída raspada anexada. O wrapper executa a sonda antes de incluir a saída no pedido. Uma nova execução nesta sessão fica [nao verificado]. [bin/codex_pergunta.sh:792](/home/ronald/codex_ws/43d0f921ce0b25c77ada8b5946e5a3f046cf0651/bin/codex_pergunta.sh:792) [bin/codex_pergunta.sh:824](/home/ronald/codex_ws/43d0f921ce0b25c77ada8b5946e5a3f046cf0651/bin/codex_pergunta.sh:824)

O anexo contém a tabela abaixo e nenhum erro literal. O código de saída da execução fica [nao verificado]. [bin/codex_pergunta.sh:824](/home/ronald/codex_ws/43d0f921ce0b25c77ada8b5946e5a3f046cf0651/bin/codex_pergunta.sh:824)

```text
Empresa | Fonte | Situação | Evidência | Estado atual | Via gravada | N
2 | Chamado | Atraso | — | — | — | 0
2 | Chamado | Saída antecipada | — | — | — | 0
2 | Chamado | Atestado | explícito | aberto | — | 15
2 | Chamado | Atestado | explícito | em_analise | — | 2
2 | Chamado | Atestado | explícito | fechado | admin | 2
2 | Chamado | Atestado | explícito | fechado | cascade | 3
2 | Chamado | Atestado | explícito | resolvido | sistema | 52
2 | Chamado | Declaração de comparecimento | explícito | resolvido | sistema | 3
2 | Chamado | Esquecimento com hora | indício | aberto | — | 1122
2 | Chamado | Esquecimento com hora | indício | em_analise | — | 258
2 | Chamado | Esquecimento com hora | indício | fechado | admin | 22
2 | Chamado | Esquecimento com hora | indício | fechado | cascade | 140
2 | Chamado | Esquecimento com hora | indício | resolvido | sistema | 1964
2 | Chamado | Batida duplicada/indevida | indício | aberto | — | 13
2 | Chamado | Batida duplicada/indevida | indício | resolvido | sistema | 3
2 | Chamado | Intervalo | — | — | — | 0
2 | Chamado | Falta justificada | — | — | — | 0
2 | Chamado | Falta injustificada | — | — | — | 0
2 | Chamado | Troca de folga/jornada | indício | em_analise | — | 1
2 | Chamado | Escala x jornada praticada | indício | fechado | cascade | 2
2 | Chamado | Escala x jornada praticada | indício | registrado | — | 185
2 | Chamado | Trabalho em folga/feriado | indício | resolvido | sistema | 1
2 | Chamado | Decisão de HE | indício | em_analise | — | 2
2 | Chamado | Sem classificação | — | aberto | — | 250
2 | Chamado | Sem classificação | — | fechado | admin | 60
2 | Chamado | Sem classificação | — | fechado | cascade | 35
2 | Chamado | Sem classificação | — | registrado | — | 23
2 | Chamado | Sem classificação | — | resolvido | admin | 10
2 | Chamado | Sem classificação | — | resolvido | sistema | 576
2 | Chamado | Total de registros | — | aberto | — | 1400
2 | Chamado | Total de registros | — | em_analise | — | 260
2 | Chamado | Total de registros | — | fechado | admin | 84
2 | Chamado | Total de registros | — | fechado | cascade | 180
2 | Chamado | Total de registros | — | registrado | — | 208
2 | Chamado | Total de registros | — | resolvido | admin | 10
2 | Chamado | Total de registros | — | resolvido | sistema | 2598
2 | Pergunta | Atraso | — | — | — | 0
2 | Pergunta | Saída antecipada | — | — | — | 0
2 | Pergunta | Atestado | explícito | resolvida | ausencia_dia | 27
2 | Pergunta | Declaração de comparecimento | — | — | — | 0
2 | Pergunta | Esquecimento com hora | explícito | resolvida | celula_absolveu | 11
2 | Pergunta | Esquecimento com hora | explícito | resolvida | declaracao | 293
2 | Pergunta | Esquecimento com hora | explícito | resolvida | fato_ocupado | 1
2 | Pergunta | Esquecimento com hora | explícito | resolvida | paridade_recusada | 10
2 | Pergunta | Esquecimento com hora | explícito | respondida | — | 96
2 | Pergunta | Esquecimento com hora | indício | pendente | celula_absolveu | 2
2 | Pergunta | Esquecimento com hora | indício | pendente | — | 2095
2 | Pergunta | Esquecimento com hora | indício | resolvida | adesao | 1
2 | Pergunta | Esquecimento com hora | indício | resolvida | admin_decidiu | 193
2 | Pergunta | Esquecimento com hora | indício | resolvida | ausencia_dia | 66
2 | Pergunta | Esquecimento com hora | indício | resolvida | celula_absolveu | 1264
2 | Pergunta | Esquecimento com hora | indício | resolvida | chamado_encerrado | 7
2 | Pergunta | Esquecimento com hora | indício | resolvida | completude_turno | 8
2 | Pergunta | Esquecimento com hora | indício | resolvida | fantasma | 232
2 | Pergunta | Esquecimento com hora | indício | resolvida | sem_turno_aberto | 13
2 | Pergunta | Esquecimento com hora | indício | respondida | admin_decidiu | 1
2 | Pergunta | Esquecimento com hora | indício | respondida | — | 80
2 | Pergunta | Batida duplicada/indevida | — | — | — | 0
2 | Pergunta | Intervalo | explícito | pendente | celula_absolveu | 2
2 | Pergunta | Intervalo | explícito | pendente | — | 1976
2 | Pergunta | Intervalo | explícito | resolvida | admin_decidiu | 154
2 | Pergunta | Intervalo | explícito | resolvida | ausencia_dia | 16
2 | Pergunta | Intervalo | explícito | resolvida | celula_absolveu | 1344
2 | Pergunta | Intervalo | explícito | resolvida | chamado_encerrado | 1
2 | Pergunta | Intervalo | explícito | resolvida | declaracao | 173
2 | Pergunta | Intervalo | explícito | resolvida | paridade_recusada | 12
2 | Pergunta | Intervalo | explícito | respondida | admin_decidiu | 2
2 | Pergunta | Intervalo | explícito | respondida | celula_absolveu | 1
2 | Pergunta | Intervalo | explícito | respondida | — | 281
2 | Pergunta | Falta justificada | — | — | — | 0
2 | Pergunta | Falta injustificada | explícito | resolvida | ausencia_dia | 22
2 | Pergunta | Troca de folga/jornada | — | — | — | 0
2 | Pergunta | Escala x jornada praticada | indício | pendente | celula_absolveu | 10
2 | Pergunta | Escala x jornada praticada | indício | pendente | — | 86
2 | Pergunta | Escala x jornada praticada | indício | resolvida | admin_decidiu | 1
2 | Pergunta | Escala x jornada praticada | indício | resolvida | celula_absolveu | 1030
2 | Pergunta | Escala x jornada praticada | indício | resolvida | completude_turno | 31
2 | Pergunta | Escala x jornada praticada | indício | resolvida | declaracao | 23
2 | Pergunta | Escala x jornada praticada | indício | respondida | — | 66
2 | Pergunta | Trabalho em folga/feriado | — | — | — | 0
2 | Pergunta | Decisão de HE | — | — | — | 0
2 | Pergunta | Sem classificação | — | pendente | celula_absolveu | 4
2 | Pergunta | Sem classificação | — | pendente | — | 40
2 | Pergunta | Sem classificação | — | resolvida | celula_absolveu | 63
2 | Pergunta | Sem classificação | — | resolvida | declaracao | 24
2 | Pergunta | Sem classificação | — | respondida | — | 11
2 | Pergunta | Sem classificação | — | sem_fio/pendente | — | 2
2 | Pergunta | Sem classificação | — | validada | — | 1
2 | Pergunta | Total de registros | — | pendente | celula_absolveu | 18
2 | Pergunta | Total de registros | — | pendente | — | 4197
2 | Pergunta | Total de registros | — | resolvida | adesao | 1
2 | Pergunta | Total de registros | — | resolvida | admin_decidiu | 348
2 | Pergunta | Total de registros | — | resolvida | ausencia_dia | 82
2 | Pergunta | Total de registros | — | resolvida | celula_absolveu | 3712
2 | Pergunta | Total de registros | — | resolvida | chamado_encerrado | 8
2 | Pergunta | Total de registros | — | resolvida | completude_turno | 39
2 | Pergunta | Total de registros | — | resolvida | declaracao | 513
2 | Pergunta | Total de registros | — | resolvida | fantasma | 232
2 | Pergunta | Total de registros | — | resolvida | fato_ocupado | 1
2 | Pergunta | Total de registros | — | resolvida | paridade_recusada | 22
2 | Pergunta | Total de registros | — | resolvida | sem_turno_aberto | 13
2 | Pergunta | Total de registros | — | respondida | admin_decidiu | 3
2 | Pergunta | Total de registros | — | respondida | celula_absolveu | 1
2 | Pergunta | Total de registros | — | respondida | — | 534
2 | Pergunta | Total de registros | — | sem_fio/pendente | — | 2
2 | Pergunta | Total de registros | — | validada | — | 1
3 | Chamado | Atraso | — | — | — | 0
3 | Chamado | Saída antecipada | — | — | — | 0
3 | Chamado | Atestado | explícito | aberto | — | 2
3 | Chamado | Atestado | explícito | resolvido | sistema | 5
3 | Chamado | Declaração de comparecimento | — | — | — | 0
3 | Chamado | Esquecimento com hora | indício | aberto | — | 219
3 | Chamado | Esquecimento com hora | indício | em_analise | — | 94
3 | Chamado | Esquecimento com hora | indício | fechado | cascade | 8
3 | Chamado | Esquecimento com hora | indício | resolvido | sistema | 401
3 | Chamado | Batida duplicada/indevida | indício | aberto | — | 2
3 | Chamado | Intervalo | — | — | — | 0
3 | Chamado | Falta justificada | — | — | — | 0
3 | Chamado | Falta injustificada | — | — | — | 0
3 | Chamado | Troca de folga/jornada | — | — | — | 0
3 | Chamado | Escala x jornada praticada | indício | registrado | — | 25
3 | Chamado | Trabalho em folga/feriado | — | — | — | 0
3 | Chamado | Decisão de HE | — | — | — | 0
3 | Chamado | Sem classificação | — | aberto | — | 60
3 | Chamado | Sem classificação | — | fechado | cascade | 2
3 | Chamado | Sem classificação | — | registrado | — | 4
3 | Chamado | Sem classificação | — | resolvido | admin | 3
3 | Chamado | Sem classificação | — | resolvido | sistema | 156
3 | Chamado | Total de registros | — | aberto | — | 283
3 | Chamado | Total de registros | — | em_analise | — | 94
3 | Chamado | Total de registros | — | fechado | cascade | 10
3 | Chamado | Total de registros | — | registrado | — | 29
3 | Chamado | Total de registros | — | resolvido | admin | 3
3 | Chamado | Total de registros | — | resolvido | sistema | 562
3 | Pergunta | Atraso | — | — | — | 0
3 | Pergunta | Saída antecipada | — | — | — | 0
3 | Pergunta | Atestado | explícito | resolvida | ausencia_dia | 6
3 | Pergunta | Declaração de comparecimento | — | — | — | 0
3 | Pergunta | Esquecimento com hora | explícito | resolvida | celula_absolveu | 8
3 | Pergunta | Esquecimento com hora | explícito | resolvida | declaracao | 52
3 | Pergunta | Esquecimento com hora | explícito | resolvida | paridade_recusada | 1
3 | Pergunta | Esquecimento com hora | explícito | respondida | — | 43
3 | Pergunta | Esquecimento com hora | indício | pendente | — | 335
3 | Pergunta | Esquecimento com hora | indício | resolvida | admin_decidiu | 28
3 | Pergunta | Esquecimento com hora | indício | resolvida | ausencia_dia | 7
3 | Pergunta | Esquecimento com hora | indício | resolvida | celula_absolveu | 282
3 | Pergunta | Esquecimento com hora | indício | resolvida | chamado_encerrado | 7
3 | Pergunta | Esquecimento com hora | indício | resolvida | completude_turno | 2
3 | Pergunta | Esquecimento com hora | indício | resolvida | fantasma | 47
3 | Pergunta | Esquecimento com hora | indício | resolvida | sem_turno_aberto | 1
3 | Pergunta | Esquecimento com hora | indício | respondida | admin_decidiu | 1
3 | Pergunta | Esquecimento com hora | indício | respondida | — | 35
3 | Pergunta | Batida duplicada/indevida | — | — | — | 0
3 | Pergunta | Intervalo | explícito | pendente | — | 361
3 | Pergunta | Intervalo | explícito | resolvida | admin_decidiu | 14
3 | Pergunta | Intervalo | explícito | resolvida | ausencia_dia | 1
3 | Pergunta | Intervalo | explícito | resolvida | celula_absolveu | 319
3 | Pergunta | Intervalo | explícito | resolvida | chamado_encerrado | 1
3 | Pergunta | Intervalo | explícito | resolvida | declaracao | 45
3 | Pergunta | Intervalo | explícito | resolvida | paridade_recusada | 2
3 | Pergunta | Intervalo | explícito | respondida | — | 90
3 | Pergunta | Falta justificada | — | — | — | 0
3 | Pergunta | Falta injustificada | explícito | resolvida | ausencia_dia | 2
3 | Pergunta | Troca de folga/jornada | — | — | — | 0
3 | Pergunta | Escala x jornada praticada | indício | pendente | celula_absolveu | 19
3 | Pergunta | Escala x jornada praticada | indício | pendente | — | 13
3 | Pergunta | Escala x jornada praticada | indício | resolvida | celula_absolveu | 180
3 | Pergunta | Escala x jornada praticada | indício | resolvida | declaracao | 5
3 | Pergunta | Escala x jornada praticada | indício | respondida | — | 10
3 | Pergunta | Trabalho em folga/feriado | — | — | — | 0
3 | Pergunta | Decisão de HE | — | — | — | 0
3 | Pergunta | Sem classificação | — | pendente | — | 2
3 | Pergunta | Sem classificação | — | resolvida | celula_absolveu | 7
3 | Pergunta | Sem classificação | — | resolvida | declaracao | 2
3 | Pergunta | Sem classificação | — | respondida | — | 21
3 | Pergunta | Sem classificação | — | sem_fio/pendente | — | 1
3 | Pergunta | Total de registros | — | pendente | celula_absolveu | 19
3 | Pergunta | Total de registros | — | pendente | — | 711
3 | Pergunta | Total de registros | — | resolvida | admin_decidiu | 42
3 | Pergunta | Total de registros | — | resolvida | ausencia_dia | 8
3 | Pergunta | Total de registros | — | resolvida | celula_absolveu | 796
3 | Pergunta | Total de registros | — | resolvida | chamado_encerrado | 8
3 | Pergunta | Total de registros | — | resolvida | completude_turno | 2
3 | Pergunta | Total de registros | — | resolvida | declaracao | 104
3 | Pergunta | Total de registros | — | resolvida | fantasma | 47
3 | Pergunta | Total de registros | — | resolvida | paridade_recusada | 3
3 | Pergunta | Total de registros | — | resolvida | sem_turno_aberto | 1
3 | Pergunta | Total de registros | — | respondida | admin_decidiu | 1
3 | Pergunta | Total de registros | — | respondida | — | 199
3 | Pergunta | Total de registros | — | sem_fio/pendente | — | 1
4 | Chamado | Atraso | — | — | — | 0
4 | Chamado | Saída antecipada | — | — | — | 0
4 | Chamado | Atestado | explícito | aberto | — | 1
4 | Chamado | Atestado | explícito | resolvido | sistema | 2
4 | Chamado | Declaração de comparecimento | — | — | — | 0
4 | Chamado | Esquecimento com hora | indício | aberto | — | 18
4 | Chamado | Esquecimento com hora | indício | em_analise | — | 3
4 | Chamado | Esquecimento com hora | indício | fechado | cascade | 19
4 | Chamado | Esquecimento com hora | indício | resolvido | sistema | 56
4 | Chamado | Batida duplicada/indevida | — | — | — | 0
4 | Chamado | Intervalo | — | — | — | 0
4 | Chamado | Falta justificada | — | — | — | 0
4 | Chamado | Falta injustificada | — | — | — | 0
4 | Chamado | Troca de folga/jornada | — | — | — | 0
4 | Chamado | Escala x jornada praticada | indício | registrado | — | 5
4 | Chamado | Escala x jornada praticada | indício | resolvido | sistema | 1
4 | Chamado | Trabalho em folga/feriado | — | — | — | 0
4 | Chamado | Decisão de HE | — | — | — | 0
4 | Chamado | Sem classificação | — | aberto | — | 7
4 | Chamado | Sem classificação | — | fechado | cascade | 1
4 | Chamado | Sem classificação | — | registrado | — | 3
4 | Chamado | Sem classificação | — | resolvido | sistema | 29
4 | Chamado | Total de registros | — | aberto | — | 26
4 | Chamado | Total de registros | — | em_analise | — | 3
4 | Chamado | Total de registros | — | fechado | cascade | 20
4 | Chamado | Total de registros | — | registrado | — | 8
4 | Chamado | Total de registros | — | resolvido | sistema | 88
4 | Pergunta | Atraso | — | — | — | 0
4 | Pergunta | Saída antecipada | — | — | — | 0
4 | Pergunta | Atestado | — | — | — | 0
4 | Pergunta | Declaração de comparecimento | — | — | — | 0
4 | Pergunta | Esquecimento com hora | explícito | resolvida | declaracao | 4
4 | Pergunta | Esquecimento com hora | explícito | respondida | — | 2
4 | Pergunta | Esquecimento com hora | indício | pendente | celula_absolveu | 1
4 | Pergunta | Esquecimento com hora | indício | pendente | — | 6
4 | Pergunta | Esquecimento com hora | indício | resolvida | admin_decidiu | 24
4 | Pergunta | Esquecimento com hora | indício | resolvida | celula_absolveu | 28
4 | Pergunta | Esquecimento com hora | indício | resolvida | completude_turno | 1
4 | Pergunta | Esquecimento com hora | indício | resolvida | fantasma | 16
4 | Pergunta | Esquecimento com hora | indício | respondida | — | 4
4 | Pergunta | Batida duplicada/indevida | — | — | — | 0
4 | Pergunta | Intervalo | explícito | pendente | — | 19
4 | Pergunta | Intervalo | explícito | resolvida | admin_decidiu | 42
4 | Pergunta | Intervalo | explícito | resolvida | celula_absolveu | 43
4 | Pergunta | Intervalo | explícito | resolvida | declaracao | 10
4 | Pergunta | Intervalo | explícito | resolvida | paridade_recusada | 2
4 | Pergunta | Intervalo | explícito | respondida | — | 12
4 | Pergunta | Falta justificada | — | — | — | 0
4 | Pergunta | Falta injustificada | — | — | — | 0
4 | Pergunta | Troca de folga/jornada | — | — | — | 0
4 | Pergunta | Escala x jornada praticada | indício | resolvida | admin_decidiu | 2
4 | Pergunta | Escala x jornada praticada | indício | resolvida | celula_absolveu | 7
4 | Pergunta | Escala x jornada praticada | indício | respondida | — | 1
4 | Pergunta | Trabalho em folga/feriado | — | — | — | 0
4 | Pergunta | Decisão de HE | — | — | — | 0
4 | Pergunta | Sem classificação | — | resolvida | celula_absolveu | 3
4 | Pergunta | Total de registros | — | pendente | celula_absolveu | 1
4 | Pergunta | Total de registros | — | pendente | — | 25
4 | Pergunta | Total de registros | — | resolvida | admin_decidiu | 68
4 | Pergunta | Total de registros | — | resolvida | celula_absolveu | 81
4 | Pergunta | Total de registros | — | resolvida | completude_turno | 1
4 | Pergunta | Total de registros | — | resolvida | declaracao | 14
4 | Pergunta | Total de registros | — | resolvida | fantasma | 16
4 | Pergunta | Total de registros | — | resolvida | paridade_recusada | 2
4 | Pergunta | Total de registros | — | respondida | — | 19
```

**Totais por situação**

Somei `N` por situação, empresa e fonte a partir do anexo. Os totais por desfecho estão nas linhas `Total de registros` da saída. [bin/codex_pergunta.sh:824](/home/ronald/codex_ws/43d0f921ce0b25c77ada8b5946e5a3f046cf0651/bin/codex_pergunta.sh:824)

| Situação | 2 Chamado | 2 Pergunta | 3 Chamado | 3 Pergunta | 4 Chamado | 4 Pergunta |
|---|---:|---:|---:|---:|---:|---:|
| Atraso | 0 | 0 | 0 | 0 | 0 | 0 |
| Saída antecipada | 0 | 0 | 0 | 0 | 0 | 0 |
| Atestado | 74 | 27 | 7 | 6 | 3 | 0 |
| Declaração de comparecimento | 3 | 0 | 0 | 0 | 0 | 0 |
| Esquecimento com hora | 3506 | 4373 | 722 | 849 | 96 | 86 |
| Batida duplicada/indevida | 16 | 0 | 2 | 0 | 0 | 0 |
| Intervalo | 0 | 3962 | 0 | 833 | 0 | 128 |
| Falta justificada | 0 | 0 | 0 | 0 | 0 | 0 |
| Falta injustificada | 0 | 22 | 0 | 2 | 0 | 0 |
| Troca de folga/jornada | 1 | 0 | 0 | 0 | 0 | 0 |
| Escala x jornada praticada | 187 | 1247 | 25 | 227 | 6 | 10 |
| Trabalho em folga/feriado | 1 | 0 | 0 | 0 | 0 | 0 |
| Decisão de HE | 2 | 0 | 0 | 0 | 0 | 0 |
| Sem classificação | 954 | 145 | 225 | 33 | 40 | 3 |
| **Soma das situações** | **4744** | **9776** | **981** | **1950** | **145** | **227** |
| **Soma das linhas `Total de registros`** | **4740** | **9727** | **981** | **1942** | **145** | **227** |

Os totais pelos critérios F1 e F2 da auditoria ficam [nao verificado]. O código exige, respectivamente, chamado vivo sem pergunta viva e pergunta viva não materializada em disputa fechada de colaborador ativo. [auditar_invariantes_chamados.py:1748](/home/ronald/codex_ws/43d0f921ce0b25c77ada8b5946e5a3f046cf0651/app/chamados/management/commands/auditar_invariantes_chamados.py:1748) [auditar_invariantes_chamados.py:1794](/home/ronald/codex_ws/43d0f921ce0b25c77ada8b5946e5a3f046cf0651/app/chamados/management/commands/auditar_invariantes_chamados.py:1794)

## 30/11 13:34 · sessao ca7c6fd0492e · FIM-DE-SEMANA-JA-OS-6-DO-RETRATO · construtor · origem=Code

Apliquei a opção A do brief na cópia. Os dois contraexemplos falharam no HEAD, passaram com a cura e voltaram a falhar com o mutante combinado. A execução com PostgreSQL e a ocorrência em produção ficam [nao verificado]. `chamados/tests/test_os6_consumidor_horizonte_memoria.py:42`

### Cura e diff

1. O consumidor só admite eventos com `criado_em <= agora`. O limite é inclusivo e usa o instante capturado na borda. `chamados/reconciliador.py:1517` `chamados/reconciliador.py:1522`
2. Um evento elegível pode apontar para uma célula atualizada depois da entrada. A consulta da religação exclui os dias do colaborador com evento pendente posterior. A célula e seu evento são gravados no mesmo `atomic`. `chamados/rejuncao.py:138` `ponto/portas/celula.py:994`
3. A opção A restringe a leitura antes da costura. A lavra usa o relógio do ato e o juiz existente. O diff acrescenta **0 `except`**, **0 leituras de relógio** e **0 juízes**. `chamados/rejuncao.py:149` `chamados/services/fio.py:985` `chamados/veredito_lavrado.py:262`

O diff está em [reconciliador.py](/home/ronald/wt-codex-fim-de-semana-ja-os-6-do-retrato-132326/app/chamados/reconciliador.py:1522), [rejuncao.py](/home/ronald/wt-codex-fim-de-semana-ja-os-6-do-retrato-132326/app/chamados/rejuncao.py:138), [test_os6_relogio_memoria.py](/home/ronald/wt-codex-fim-de-semana-ja-os-6-do-retrato-132326/app/chamados/tests/test_os6_relogio_memoria.py:304) e no [novo teste de regressão](/home/ronald/wt-codex-fim-de-semana-ja-os-6-do-retrato-132326/app/chamados/tests/test_os6_consumidor_horizonte_memoria.py:42). [nao verificado]

```bash
git diff -- chamados/reconciliador.py chamados/rejuncao.py chamados/tests/test_os6_relogio_memoria.py
git diff --no-index -- /dev/null chamados/tests/test_os6_consumidor_horizonte_memoria.py
```

### RED, GREEN e mutantes

| Rodada | Saída resumida |
|---|---|
| RED no HEAD `f75961342` | `2 testes, 2 falhas, 0 erros`. A religação gravou `sim` com `julgado_em=10:00`, anterior à testemunha das `10:01`. `chamados/tests/test_os6_consumidor_horizonte_memoria.py:133` |
| GREEN | `Ran 20 tests … OK`. O evento posterior ficou pendente no primeiro ato. No segundo, a religação gravou `sim` às `10:02` e `esta_stale` devolveu `False`. `chamados/tests/test_os6_consumidor_horizonte_memoria.py:137` |
| Mutante da fila | Removi `.filter(criado_em__lte=agora)`. Os dois testes falharam porque o ato consumiu dois eventos. `chamados/reconciliador.py:1522` `chamados/tests/test_os6_consumidor_horizonte_memoria.py:137` |
| Mutante da religação | Removi `.exclude(data__in=dias_posteriores)`. O teste com evento elegível do mesmo colaborador e dia voltou a gravar às `10:00` com testemunha das `10:01`. `chamados/rejuncao.py:146` `chamados/tests/test_os6_consumidor_horizonte_memoria.py:45` |
| Mutante combinado | Removi ambos os filtros. Os dois testes voltaram a falhar pelo mesmo motivo do HEAD. `chamados/tests/test_os6_consumidor_horizonte_memoria.py:133` |

Comando do GREEN:

```bash
PYTHONDONTWRITEBYTECODE=1 python3 -m unittest -v \
  chamados.tests.test_os6_consumidor_horizonte_memoria \
  chamados.tests.test_os6_relogio_memoria
```

Comando do RED e dos mutantes em memória:

```bash
PYTHONDONTWRITEBYTECODE=1 python3 - <<'PY'
import subprocess
import unittest
from chamados.tests.e4_catracas import FONTES_MUTADAS, fonte_real

fila = 'chamados/reconciliador.py'
celula = 'chamados/rejuncao.py'
cortes = {
    fila: '.filter(criado_em__lte=agora)',
    celula: '\n                   .exclude(data__in=dias_posteriores)',
}
modulo = 'chamados.tests.test_os6_consumidor_horizonte_memoria'

for modo, arquivos in (
    ('HEAD', (fila, celula)), ('fila', (fila,)),
    ('celula', (celula,)), ('fila+celula', (fila, celula)),
):
    FONTES_MUTADAS.clear()
    for arquivo in arquivos:
        if modo == 'HEAD':
            fonte = subprocess.check_output(['git', 'show', 'HEAD:app/' + arquivo], text=True)
        else:
            fonte = fonte_real(arquivo)
            assert fonte.count(cortes[arquivo]) == 1
            fonte = fonte.replace(cortes[arquivo], '', 1)
        FONTES_MUTADAS[arquivo] = fonte
    print(modo, flush=True)
    unittest.TextTestRunner(verbosity=2).run(unittest.defaultTestLoader.loadTestsFromName(modulo))
PY
```

### Testes de chamados [nao verificado]

A rodada ampliada executou **359 testes em 24 arquivos**, com **353 aprovados, 0 falhas de asserção e 6 erros de importação do Django**, reproduzidos no HEAD. Outros **183 módulos** ficaram bloqueados na importação por Django ou `freezegun`. Entre eles estão `test_c20_juiz3_outbox.py`, `test_e4c_f5_guarda_reconciliador.py`, `test_selo_rejuncao_celula.py` e `test_selo_lavrado_orfaos.py`. Os 5 testes estruturais de `test_e1_v15e_contrato_de_saida.py` passaram em execução isolada por AST. `requirements.txt:13` `requirements.txt:43` `chamados/tests/test_e1_v15e_contrato_de_saida.py:178`

Arquivos executados na rodada ampliada, sob `chamados/tests/`:

```text
test_bug_par_sem_banco.py                 test_e1_fila_v2_2_recusa.py
test_e1_fila_v2_2_trava.py                test_e3_c8c_sem_banco.py
test_e3_catraca_respondedores.py          test_e3_degrau_dono_e_porta.py
test_e3_pendentes_app.py                   test_e3_r3_c14_sem_banco.py
test_e3_r3_c5_sem_banco.py                test_e3_r3_c6_sem_banco.py
test_e3_r3_c7_sem_banco.py                test_e3_tarefa_admin_sem_banco.py
test_e4_c20.py                            test_e4_expand.py
test_e4b_c4v11_memoria.py                 test_e4b_c4v7_memoria.py
test_e4b_c6_memoria.py                    test_e4b_classe_e_memoria.py
test_e4c_f5_selo_chamada.py               test_e4c_f6f7_c14_lei3_pela_leitura.py
test_os6_consumidor_horizonte_memoria.py  test_os6_relogio_memoria.py
test_raiz_disputa_col265.py               test_raiz_disputa_costura.py
```

### Quem lê `julgado_em` e `janela_expira_em`

- `esta_stale` lê os dois campos. `relogio_virou` compara a expiração com o dia local. A tarefa do dia e o auditor S6 consultam `esta_stale`. `chamados/veredito_lavrado.py:107` `chamados/veredito_lavrado.py:224` `chamados/services/tarefa_do_dia.py:489` `chamados/management/commands/auditar_invariantes_chamados.py:1192`
- A varredura do raio-X lê os dois campos e abastece o comando de relavra. `chamados/services/raiox.py:34` `chamados/management/commands/lavrar_perguntas_stale.py:60`
- A foto usada para desfazer uma lavra e a foto de reversão do passivo leem os dois campos. O backfill compara `janela_expira_em` e também atribui `julgado_em` antes da gravação em lote. `chamados/veredito_lavrado.py:289` `chamados/models.py:3569` `chamados/services/passivo_validado.py:69` `chamados/services/passivo_validado.py:88` `chamados/management/commands/backfill_veredito_lavrado.py:135`

**Commit pendente.** As permissões da cópia deixam `.git` somente leitura. Mensagem preparada: [nao verificado]

```text
OBRA: FIM-DE-SEMANA-JA-OS-6-DO-RETRATO
LEI-AKITA: origem=chamados/reconciliador.py:1517, testemunha=escala/models.py:1874 e ponto/portas/celula.py:994, RED=chamados/tests/test_os6_consumidor_horizonte_memoria.py:42, quem-mais-le=chamados/veredito_lavrado.py:224 e chamados/services/raiox.py:34 e chamados/services/tarefa_do_dia.py:489 e chamados/management/commands/auditar_invariantes_chamados.py:1192, juizes novos=0, padrao=juiz unico
```

## 30/11 13:31 · sessao 8d73a1723e45 · RESOLVER-PASSA-NA-FRENTE · leitura · origem=Code

## 1. JÁ FAZ

**“Resolver dia” hoje fica na grade do calendário e no drawer de diagnóstico.** O juiz oferece o menu para dia passado, anterior à competência corrente, sem pergunta viva e com status `falta`, `irregular`, `aberto` ou `sem_certidao`. A grade também exige `regularizar_batida`. O juiz decide a oferta do **menu inteiro**. Dentro dele, aparecem **Trabalhou no horário da escala**, **Não trabalhou (falta)**, **Justificado** com os tipos vigentes exceto `falta`, e **Cobrar este dia**, que chama outra view para emitir a cobrança pelo cartório. O POST `veredito_celula_view` aceita dia ou lote e confere permissão, data e veredito. A oferta calculada para o dia e o motivo do DP ficam fora dessa validação. (`app/colaboradores/services/calendario.py:94`, `app/colaboradores/services/calendario.py:117`, `app/templates/colaboradores/partials/_drawer_diagnostico.html:35`, `app/templates/colaboradores/partials/_calendario_grade.html:138`, `app/colaboradores/views.py:2028`, `app/templates/ponto/partials/_veredito_dia.html:17`, `app/ponto/views.py:3521`, `app/chamados/services/cobrar_dia.py:39`)

**A cascata comum tem três limites.** O despachante tenta encerrar as perguntas de fato vivas **do dia inteiro**, grava `admin_decidiu` e o ato `silencio`, tenta reconciliar os chamados pelos gates e lavra o veredito humano quando há célula. A nota vai para o chamado que efetivamente reconciliou. A API do app monta seu histórico a partir das perguntas ainda vivas pelo C6, de modo que essa trilha persistida ainda não entrega o histórico com **“resolvido pelo DP: \<motivo\>”**. Na folha, o veredito humano pode tirar a retenção desse dia, mas a elegibilidade continua sendo de `classificar_export` e do portão do TXT. (`app/ponto/services/veredito_celula.py:136`, `app/ponto/services/veredito_celula.py:176`, `app/ponto/services/veredito_celula.py:348`, `app/chamados/services/pergunta_no_app.py:45`, `app/api/views.py:2539`, `app/folha/export.py:1086`, `app/folha/export.py:1409`, `app/folha/porta_export.py:873`)

| Situação | Porta existente e onde a cascata chega |
|---|---|
| **F1 · Entrada atrasada / saída antecipada** | `lancar_ausencia` → `criar_ausencia` aceita minutos nos tipos parciais. `atraso` e `saida_antecipada` são tipos sem abono. Para abono, o efeito vem do tipo aprovado e da cobertura. A parcial paga com período abate só a ponta coberta. A 8069 recebe a soma residual de atraso e saída antecipada. A célula é rejulgada e a ausência que muda insumo vence a projeção. **Para aí como ato integrado**. O menu tem **sem porta** para combinar ponta, período e abono integral/parcial com fecho seletivo de pergunta/chamado. (`app/ponto/views.py:2576`, `app/ponto/catalogo/ausencias.py:86`, `app/ponto/services/ausencia.py:338`, `app/ponto/services/credito_parcial.py:15`, `app/ponto/motor_calculo_v2.py:1264`, `app/ponto/signals.py:148`, `app/ponto/services/ausencia.py:154`, `app/folha/export.py:463`) |
| **F1 · Atestado** | `criar_ausencia`, `anexar_documento` e `decidir` já existem. Sem anexo no fluxo normal que exige documento, nasce `aguardando_documento`. Anexar passa a `aguardando_decisao`. O escape `ATESTADO` já cria ausência pelo fluxo da pergunta. O chamado próprio da ausência fica aberto enquanto ela espera e a decisão aciona o fecho pelo fato. O aprovado entra na cobertura e na projeção. **Para na integração com o menu**. `Justificado` pede criação já aprovada, sem enviar documento ou ID de registro existente. Vincular documento já existente pelo menu: **sem porta**. (`app/ponto/services/ausencia.py:832`, `app/ponto/services/ausencia.py:926`, `app/ponto/services/ausencia.py:1005`, `app/ponto/services/ausencia.py:1057`, `app/chamados/services/materializacao.py:1170`, `app/chamados/services/materializacao.py:1190`, `app/ponto/services/veredito_celula.py:336`) |
| **F1 · Declaração de comparecimento** | Mesmas portas de ausência, com `declaracao` abonável e parcial. `decidir` também recebe o período. A cobertura parcial com período deixa o restante exigível. O chamado próprio acompanha a decisão e a folha usa o abono e o desconto residual. `declaracao` está fora da seleção 8932. **Para antes de um ato seletivo no menu**, que só envia o tipo e tenta fechar o fio do dia inteiro. (`app/ponto/catalogo/ausencias.py:96`, `app/ponto/catalogo/ausencias.py:290`, `app/ponto/services/ausencia.py:1057`, `app/chamados/services/materializacao.py:60`, `app/ponto/signals.py:255`, `app/ponto/services/veredito_celula.py:180`, `app/ponto/services/veredito_celula.py:342`) |
| **F1 · Esquecimento com horário informado** | `validar_pergunta` → `_materializar_uma` julga e planta a marcação pela resposta. Para saída informada em justificativa, há também `aprovar_justificativa_dp` e `materializar_saida_dp`. A marcação recompõe a célula e entra nas rubricas normais. A pergunta aplicada e o destino podem fechar por lastro, e o pai depende de C7. **Fecha o fato quando o plantio passa**. Para em recusa, espera de materialização ou outra pendência. `Trabalhou` usa marcos da escala ou a geometria da pausa, sem campo de horário informado. (`app/chamados/services/validacao.py:711`, `app/chamados/services/validacao.py:820`, `app/chamados/services/materializacao.py:626`, `app/chamados/services/materializacao.py:1348`, `app/chamados/services/materializacao.py:2150`, `app/ponto/services/justificativa.py:179`, `app/ponto/services/justificativa.py:451`, `app/ponto/services/veredito_celula.py:274`) |
| **F1 · Batida duplicada/indevida** | A grade tem `retratar` → `retratar_batida`, por marcação, com motivo. Preserva a linha, grava a retratação, tira a marca da apuração e dispara rejulgamento, reconciliação e recálculo. O efeito nas rubricas e no export vem dessa reapuração. **Para no rejulgamento do lastro**. A porta não dá quitação geral do fio. Há também `flip_tipo`, que altera o tipo na própria linha com trilha de antes/depois. Para duas marcas já gravadas, proximidade sozinha não é o ato de retratação. Na entrada de uma **nova** marcação, a cópia ainda reaproveita a de mesmo tipo em até 60 s. (`app/templates/colaboradores/partials/_calendario_grade.html:134`, `app/ponto/services/retratar_humano.py:146`, `app/ponto/registro_batida.py:118`, `app/ponto/registro_batida.py:287`, `app/ponto/signals.py:137`, `app/ponto/signals.py:211`, `app/ponto/services/flip_batida.py:37`) |
| **F1 · Intervalo** | `Trabalhou` pode completar pausas da escala. `validar_pergunta` também trata saída/volta por marco e pode aplicar o par. **Fecha o fato quando a aplicação passa**. Divergência entre hora declarada e a que seria gravada, paridade e K6 podem parar o plantio. A apuração tem rubrica de intrajornada. Entrada e saída batidas com furo **só** da pausa têm a exceção própria de retenção. (`app/ponto/services/veredito_celula.py:47`, `app/ponto/services/veredito_celula.py:274`, `app/chamados/services/validacao.py:663`, `app/chamados/services/materializacao.py:751`, `app/chamados/services/materializacao.py:826`, `app/folha/export.py:462`, `app/folha/export.py:1424`) |
| **F1 · Falta justificada / injustificada** | `Justificado` e `Faltou` → `criar_ausencia` com tipo escolhido ou `falta`, aprovado, mais a cascata comum. **Fecha célula e chamado no caso simples de falta** coberto pelo teste. Sobreposição, folga lançada ou falta em dia sem jornada podem barrar. O efeito é do catálogo. Ausência que desconta alimenta o bloco de falta do TXT conforme rubrica cadastrada. A que abona alimenta minutos próprios. Existe seletor de dias para 8932, mas `montar_linhas_export` emite os eventos usuais e o bloco de falta, sem chamar esse seletor. A projeção da ausência é invalidada e a elegibilidade é reavaliada. (`app/ponto/services/veredito_celula.py:336`, `app/ponto/tests/test_veredito_celula.py:71`, `app/ponto/precedencia.py:508`, `app/ponto/precedencia.py:536`, `app/folha/export.py:169`, `app/folha/export.py:193`, `app/folha/export.py:835`, `app/ponto/services/fechamento.py:1182`) |
| **F2 · Troca de folga/jornada** | `trocar_plantao` já edita o par com duas cartas e motivo. Cedente vira folga sem desconto, substituto vira trabalho normal. `editar_dia` rejulga, recalcula e encaminha a cobrança para reavaliação. **Fecha a edição do par**, com rollback se um lado falha. Para na reavaliação do fio e da folha. No menu, **sem porta** para confirmar o par. (`app/ponto/portas/celula.py:677`, `app/ponto/portas/celula.py:688`, `app/ponto/portas/celula.py:714`, `app/ponto/portas/celula.py:404`, `app/templates/ponto/partials/_veredito_dia.html:17`) |
| **F2 · Escala x jornada praticada** | `executar_vinculo` corrige cadastro e regenera as células. `editar_dia` corrige a previsão de um dia. A nova previsão dispara rejulgamento, recálculo e rejunção. **Para no rejulgamento**. A pergunta e o chamado seguem o próprio lastro e a folha ainda pode reter por `cadastro_zero`. No menu, **sem porta** para corrigir vínculo ou jornada praticada. (`app/colaboradores/services/vinculo.py:170`, `app/colaboradores/services/vinculo.py:323`, `app/ponto/portas/celula.py:579`, `app/ponto/portas/celula.py:404`, `app/folha/export.py:1077`, `app/templates/ponto/partials/_veredito_dia.html:17`) |
| **F2 · Trabalho em folga/feriado e decisão de HE** | O espelho oferece **Decidir HE deste dia** → `decidir_he`. Em dia sem previsto, as batidas permanecem e o motor publica a pendência da L-097. A decisão vigente libera ou mantém o bloqueio dos minutos, relavra a folha e pode retirar a pendência do portão de HE. As rubricas distinguem HE e folga trabalhada. **Pode fechar a pendência de HE do dia**. Pergunta e chamado ficam fora desse ato. Há uma porta distinta, `feriado_vira_trabalho_view` → `editar_dia`, para mudar a **previsão** de feriado que a célula dizia ser folga. No menu, **sem porta** própria para decidir HE ou trabalho em folga/feriado. (`app/templates/ponto/espelho.html:189`, `app/ponto/motor_calculo_v2.py:1587`, `app/ponto/portas/he.py:195`, `app/ponto/portas/he.py:229`, `app/folha/export.py:453`, `app/folha/porta_export.py:873`, `app/ponto/views.py:3627`, `app/templates/ponto/partials/_veredito_dia.html:17`) |

## 2. ATRAVESSA

Casos de matriz abaixo são **respostas esperadas pela regra da cópia**. Execução dos casos nesta sessão [nao verificado].

| Guarda | Cadastro, batidas, ato e resposta esperada |
|---|---|
| **Competência entregue, F6 e `GUARDA_COMPETENCIA` 09** | Empresa com corte 21, dia 31/08, jornada prevista, entrada batida e saída faltante. Com mensal 09 aprovado/exportado, plantar saída manual ou inverter tipo é recusado por F6. Com TXT vigente na 09, validar metade de intervalo encontra K6 pelo **dia do fato** e preserva a pergunta. Editar o DNA ou trocar um plantão encontra a guarda da lavra. Já retratar ou decidir HE pode gravar o ato, mas o recálculo da 09 é barrado para a empresa que entregou. `Faltou`/`Justificado` entram pela criação de ausência, que retirou a recusa por período fechado. Portanto, o POST atual não oferece um veto único para todos esses atos. (`app/ponto/janelas.py:75`, `app/ponto/registro_batida.py:154`, `app/ponto/services/flip_batida.py:37`, `app/chamados/services/materializacao.py:826`, `app/folha/export.py:661`, `app/ponto/portas/celula.py:598`, `app/ponto/services/ausencia.py:364`, `app/ponto/services/fechamento.py:37`, `app/ponto/services/fechamento.py:1688`, `app/ponto/portas/he.py:215`) |
| **C7 por pergunta** | Jornada com saída e retorno da pausa faltantes. O DP valida e materializa só a saída final. O destino pode reconciliar pelo lastro, mas uma irmã viva, ou uma resposta sem veredito, segura a disputa e pode segurar o pai. A conversa fica fora da seleção direta de `fechar_o_fio_do_dia`. A pausa tem testemunha própria. (`app/chamados/models.py:2038`, `app/chamados/models.py:718`, `app/chamados/juizes.py:1547`, `app/chamados/services/materializacao.py:2150`, `app/ponto/services/veredito_celula.py:178`) |
| **Escritores** | Escala 08–17, pausa 12–13, batidas E 08:01 e S 12:02. `Trabalhou` pode gravar só as duas faltantes por `registrar_batida`. `flip_tipo` passa a mudança de tipo a `anotar`, e `retratar_batida` grava o carimbo de retratação por essa mesma porta. `lavrar_veredito` escreve veredito/via/hora/status da célula, e `editar_dia` escreve DNA/previsão. `criar_ausencia` cria e `mudar_estado` transiciona ausência. `validar_pergunta` é a porta do ato de validação, `carimbar_identidade` grava o trio da materialização pela porta do carimbo, `DecisaoPergunta.registrar` grava a sequência e `_gravar_estado` grava o estado do chamado. (`app/ponto/tests/test_veredito_celula.py:45`, `app/ponto/services/flip_batida.py:44`, `app/ponto/registro_batida.py:287`, `app/ponto/portas/celula.py:587`, `app/ponto/portas/celula.py:1069`, `app/ponto/services/ausencia.py:262`, `app/ponto/services/ausencia.py:955`, `app/chamados/services/validacao.py:711`, `app/chamados/models.py:213`, `app/chamados/models.py:3569`, `app/chamados/models.py:4386`) |
| **ABONO** | Previsto 07–19, E 08:00 e S 17:00. Aprovar parcial paga 17–19 zera os 120 min de saída antecipada e mantém os 60 min de atraso na 8069. Os minutos abonados têm campo próprio, separado dos realizados e das horas trabalhadas. (`app/ponto/tests/test_abono_parcial_abate_a_ponta.py:159`, `app/folha/export.py:463`, `app/ponto/services/fechamento.py:1182`, `app/ponto/services/dia_pago.py:509`, `app/ponto/services/dia_pago.py:959`) |
| **`DecisaoHE`** | Folga com previsto zero e E 06:30/S 12:00. O DP com `autorizar_he` decide o dia, com motivo ao autorizar. `_gravar` persiste estado, minutos da decisão, autor, origem, motivo e trilha. Repetir decisão vigente igual é idempotente. Autorização libera os 330 min do caso. A saída do portão depende da decisão vigente e da configuração da empresa. (`app/ponto/tests/test_he100_dia_sem_previsto.py:55`, `app/ponto/tests/test_he100_dia_sem_previsto.py:83`, `app/ponto/portas/he.py:44`, `app/ponto/portas/he.py:110`, `app/ponto/portas/he.py:175`, `app/ponto/portas/he.py:195`, `app/folha/porta_export.py:696`) |
| **L-097** | Dia 07–19 com janela de HE e E 06:40/S 19:00. Sem decisão ou com `nao`, apura 720 min. Autorizado, apura 740 min. O veredito `Trabalhou` tem caminho próprio de batidas e célula e não escreve `DecisaoHE`. (`app/ponto/tests/test_janela_he_saida.py:224`, `app/ponto/tests/test_janela_he_saida.py:247`, `app/ponto/services/veredito_celula.py:318`, `app/ponto/services/veredito_celula.py:351`, `app/ponto/portas/he.py:206`) |
| **B2b** | Pergunta de intervalo de dia entregue, batidas e resposta preservadas, tentativa de carimbar. Com coletor ligado e sem cerca, a porta devolve `RETIDA` antes de escrever. Dia indecidível também pode ser retido. Com cerca ativa, a tentativa vetada desfaz o ato pelo savepoint. O coletor nasce desligado. `fechar_o_fio_do_dia` chama a porta de identidade, mas acrescenta “pergunta fechada” sem conferir seu retorno. (`app/chamados/tests/test_e4c_b2b_f0_espinha.py:298`, `app/chamados/tests/test_e4c_b2b_f0_espinha.py:314`, `app/chamados/tests/test_e4c_b2b_f0_espinha.py:330`, `app/chamados/services/fio.py:1544`, `app/chamados/services/fio.py:1662`, `app/chamados/services/fio.py:1696`, `app/ponto/services/veredito_celula.py:200`) |

## 3. QUANTO SE USA

A sonda usa **30 datas locais incluindo hoje**. A safra de chamados é por `criado_em`. A de perguntas de fato é por `data_evento`, o dia do evento. Assim, a sonda de perguntas mede fatos datados no recorte, não emissões no recorte. O desfecho é uma foto atual de estado e via. Uma linha pode contribuir para mais de uma situação, e **Total de registros** conta cada linha uma vez. A consulta usa a empresa atual do colaborador. (`app/chamados/models.py:56`, `app/chamados/models.py:64`, `app/chamados/models.py:79`, `app/chamados/models.py:2724`, `app/chamados/models.py:2736`, `app/chamados/models.py:2864`, `app/chamados/models.py:3348`, `app/colaboradores/models.py:321`)

| Situação | Mapeamento usado na sonda |
|---|---|
| **Atraso, saída antecipada, declaração e falta justificada** | Chamado `ausencia_colab`, subcategoria `atraso`, `saida_antecipada`, `declaracao` ou `abono`. Para abono de atraso/saída, o código do chamado, sozinho, não separa a ponta nem integral/parcial. Pergunta dedicada [nao verificado]. (`app/chamados/models.py:56`, `app/ponto/services/ausencia.py:805`, `app/ponto/catalogo/ausencias.py:86`, `app/ponto/services/ausencia.py:483`) |
| **Atestado e falta injustificada** | Mesmo emissor, subcategorias `atestado`, `atestado_inss`, `atestado_medico` e `falta`. Na pergunta, respostas estruturadas `ATESTADO` e `FALTA_DIA`, sobre a leitura composta. Isso conta a declaração, e o estado/via informa o desfecho da pergunta. (`app/chamados/models.py:2750`, `app/chamados/models.py:4701`, `app/ponto/services/ausencia.py:815`, `app/ponto/migrations/0057_a4_backfill_pendente.py:30`, `app/chamados/services/materializacao.py:1190`) |
| **Esquecimento com hora e intervalo** | Chamado de furo ou regularização é indício de esquecimento. Justificativa vinculada `esqueci_entrada`/`esqueci_saida` com `saida_informada` é sinal explícito. Na pergunta, motivos de entrada/saída com resposta de hora são explícitos, e sem hora são indícios. Intervalo usa `intervalo_pendente` no chamado e `intervalo_saida`/`intervalo_volta` na pergunta. (`app/chamados/models.py:81`, `app/ponto/models.py:119`, `app/ponto/models.py:149`, `app/ponto/models.py:176`, `app/api/views.py:1971`, `app/chamados/catalogo/modulos.py:103`, `app/chamados/catalogo/modulos.py:151`, `app/chamados/catalogo/motivos.py:33`, `app/chamados/catalogo/motivos.py:47`, `app/chamados/juizes.py:1887`) |
| **Duplicada/indevida, troca, trabalho em folga/feriado e HE** | `batida_duplicada`, `batida_errada`, `troca_turno`, `folga_trabalhada` e `hora_extra` são tipos de justificativa que podem aparecer vinculados ao chamado ou em sua subcategoria. São indícios do assunto. Par-relâmpago e cluster também são indícios. Pergunta própria dessas decisões [nao verificado]. O ato de HE tem modelo próprio, fora desta contagem de chamados/perguntas. (`app/ponto/models.py:119`, `app/ponto/models.py:1289`, `app/api/views.py:1984`, `app/ponto/services/justificativa.py:409`, `app/chamados/catalogo/modulos.py:113`, `app/chamados/models.py:4220`) |
| **Escala x jornada praticada** | Indícios em chamados `regua_suspeita`, `geofence` e `batida_fora_escala_leve`, e em perguntas `colisao_escala` e `batida_fora_escala_grave`. Confirmação da divergência pelo DP [nao verificado]. (`app/chamados/catalogo/modulos.py:133`, `app/chamados/catalogo/modulos.py:164`, `app/chamados/catalogo/motivos.py:36`, `app/chamados/catalogo/motivos.py:41`) |

Uma transação PostgreSQL `READ ONLY` envolve as consultas no schema `juliani`. A tabela imprime apenas empresas, rótulos fixos ou de catálogo e contagens. Conferi a sintaxe em memória. Execução no shell Django e números de produção [nao verificado]. (`app/chamados/tests/cef_c3_sonda.py:16`, `app/chamados/catalogo/motor.py:93`, `app/chamados/models.py:40`, `app/chamados/models.py:2828`)

```python
from collections import Counter, defaultdict
from datetime import datetime, time, timedelta

from django.db import connection, transaction
from django.utils import timezone
from django_tenants.utils import schema_context

from chamados.catalogo.motor import VIAS_ENCERRAMENTO
from chamados.juizes import declarou_hora, pergunta_respondida, pergunta_viva
from chamados.models import ChamadoColaborador as C, DecisaoPergunta as D, PerguntaDisputa as P
from ponto.models import Justificativa as J

empresas = (2, 3, 4)
atraso, saida, atestado, declaracao, esqueci, duplicada, intervalo, justificada, falta, troca, escala, folga, he = (
    'Atraso', 'Saída antecipada', 'Atestado', 'Declaração de comparecimento',
    'Esquecimento com hora', 'Batida duplicada/indevida', 'Intervalo',
    'Falta justificada', 'Falta injustificada', 'Troca de folga/jornada',
    'Escala x jornada praticada', 'Trabalho em folga/feriado', 'Decisão de HE',
)
situacoes = (atraso, saida, atestado, declaracao, esqueci, duplicada, i

[truncado em 20000 de 28329 caracteres]

## 30/11 13:25 · sessao 5a03306c7b51 · E4C-F5-82-FALTA · construtor · origem=Code

Removi apenas as duas entradas de `_explicar_validada`. A suite principal passou **35/35**. O C8c completo teve **8 testes OK e 1 erro de importação**, reproduzido também com o arquivo da base carregado em memória. [Registro](/home/ronald/wt-codex-e4c-f5-82-falta-063557/app/core/tests/test_medida_turno_do_par.py:162) · [Teste de foto temporal](/home/ronald/wt-codex-e4c-f5-82-falta-063557/app/chamados/tests/test_e3_c8c_sem_banco.py:137) [nao verificado]

```diff
--- a/app/core/tests/test_medida_turno_do_par.py
+++ b/app/core/tests/test_medida_turno_do_par.py
@@ -184 +183,0 @@ REGISTRO
-                       ('chamados/services/explicador.py::_explicar_validada', 'B1'),
@@ -276 +274,0 @@ LINHAS_REGISTRADAS
-                       ('chamados/services/explicador.py::_explicar_validada', 'B1'): [77],
```

**B2.** O total bruto de B2 não tem catraca registrada no arquivo. A asserção de `CLASSIFICAR` confere `B2_menos_B1`, que ficou idêntico com 113 funções. O recenso mediu B2 **191 → 190** da revisão `43d0f921c` à cópia. Reinserir só `_d0` recuperou B2 = 191 e B1 = 78, confirmando a origem da queda. B2 não exigiu edição. `43d0f921c:app/chamados/services/explicador.py:77` · [Detector B1/B2](/home/ronald/wt-codex-e4c-f5-82-falta-063557/app/core/medida_turno_do_par.py:217) · [Totais registrados](/home/ronald/wt-codex-e4c-f5-82-falta-063557/app/core/tests/test_medida_turno_do_par.py:111) · [CLASSIFICAR](/home/ronald/wt-codex-e4c-f5-82-falta-063557/app/core/tests/test_medida_turno_do_par.py:570)

| Execução | Saída resumida |
|---|---|
| `turno red` | `Ran 35 tests`, rc 1. `REGISTRO` falhou com `mudou a identidade: revisar/registrar no MESMO commit`. `LINHAS_REGISTRADAS` falhou com `linhas mudaram: registrar no MESMO commit`. Ambos ainda listavam o sítio removido. `f018a9133:app/core/tests/test_medida_turno_do_par.py:560`, `:567` |
| `turno green` | `Ran 35 tests`, `OK`, rc 0, incluindo identidade, linhas e `CLASSIFICAR`. [Asserções](/home/ronald/wt-codex-e4c-f5-82-falta-063557/app/core/tests/test_medida_turno_do_par.py:548) |
| `turno mutante` | `Ran 3 tests`, `FAILED (failures=3)`, rc 1. A catraca numérica e o selo C8c acusaram `81 not less than or equal to 80` e `derivacoes_de_dia SUBIU: derivacao nova; ler o juiz do turno`. O selo de linhas acusou `linhas mudaram: registrar no MESMO commit`. A única mutação foi reinserir `_d0 = _tz.localtime(ts).date()` em memória imediatamente antes de `_janela_da_vizinhanca(ts)`. [Sítio](/home/ronald/wt-codex-e4c-f5-82-falta-063557/app/chamados/services/explicador.py:79) · [Catraca](/home/ronald/wt-codex-e4c-f5-82-falta-063557/app/core/tests/test_medida_turno_do_par.py:513) · [Linhas](/home/ronald/wt-codex-e4c-f5-82-falta-063557/app/core/tests/test_medida_turno_do_par.py:565) · [Selo C8c](/home/ronald/wt-codex-e4c-f5-82-falta-063557/app/chamados/tests/test_e3_c8c_sem_banco.py:160) | [nao verificado]
| `PYTHONDONTWRITEBYTECODE=1 python3 -B -m unittest -v chamados.tests.test_e3_c8c_sem_banco` | `Ran 9 tests`, `FAILED (errors=1)`, rc 1. O selo de turno passou. O teste de foto temporal deu `ImportError: cannot import name 'transaction' from 'django.db'`. O apoio instala um `django.db` em memória sem `transaction`, que o serviço de trava importa. A execução com o arquivo de `f018a9133` em memória deu o mesmo resultado. [Selo](/home/ronald/wt-codex-e4c-f5-82-falta-063557/app/chamados/tests/test_e3_c8c_sem_banco.py:151) · [Apoio](/home/ronald/wt-codex-e4c-f5-82-falta-063557/app/chamados/tests/e3_c8b_apoio.py:159) · [Importação](/home/ronald/wt-codex-e4c-f5-82-falta-063557/app/chamados/services/trava_do_colaborador.py:9) |

Para reproduzir a partir de `app/`, o comando abaixo lê a versão c4 do teste em memória no modo `red` e usa o carregamento sem Django documentado no próprio arquivo. [Comando documentado](/home/ronald/wt-codex-e4c-f5-82-falta-063557/app/core/tests/test_medida_turno_do_par.py:28) [nao verificado]

```bash
turno() {
  PYTHONDONTWRITEBYTECODE=1 python3 -B - "$1" <<'PY'
import io
import sys
import unittest
from pathlib import Path
from subprocess import check_output
from unittest.mock import patch

mode = sys.argv[1]
path = Path('core/tests/test_medida_turno_do_par.py').resolve()
source = (check_output(['git', 'show', 'f018a9133:app/core/tests/test_medida_turno_do_par.py']).decode()
          if mode == 'red' else path.read_text())
ns = {'__file__': str(path), '__name__': 'suite_turno'}
exec(compile(source.replace('from django.test import SimpleTestCase',
                            'from unittest import TestCase as SimpleTestCase'), str(path), 'exec'), ns)
case = ns['CatracaTurnoDoParTest']
runner = unittest.TextTestRunner()
if mode == 'mutante':
    from chamados.tests.e4_catracas import FONTES_MUTADAS
    from chamados.tests.test_e3_c8c_sem_banco import C8cSemBanco

    rel = 'chamados/services/explicador.py'
    target = Path(rel).resolve()
    original = target.read_text()
    anchor = '        inicio_dia, fim_dia = _janela_da_vizinhanca(ts)\n'
    assert original.count(anchor) == 1
    mutant = original.replace(anchor, '        _d0 = _tz.localtime(ts).date()\n' + anchor, 1)
    FONTES_MUTADAS[rel] = mutant
    real_open = open

    def read(name, *args, **kwargs):
        if name == str(target):
            return io.StringIO(mutant)
        return real_open(name, *args, **kwargs)

    with patch('builtins.open', side_effect=read):
        result = runner.run(unittest.TestSuite([
            case('test_CATRACA_numeros_exatos_e_registro_no_mesmo_commit'),
            case('test_CATRACA_linhas_reais_congeladas_exigem_registro_no_mesmo_commit'),
            C8cSemBanco('test_selo_turno_sem_derivacao_nova'),
        ]))
else:
    result = runner.run(unittest.defaultTestLoader.loadTestsFromTestCase(case))
sys.exit(not result.wasSuccessful())
PY
}
turno red
turno green
turno mutante
```

**LEI-AKITA** — origem=`43d0f921c:app/chamados/services/explicador.py:77`, testemunha=`app/chamados/tests/test_e3_c8c_sem_banco.py:151`, RED=`f018a9133:app/core/tests/test_medida_turno_do_par.py:560` e `:567`, quem-mais-lê=`app/core/tests/test_medida_turno_do_par.py:548` e `:564`, juízes novos=0 (diff acima), padrão=n/a (instrumento).

_9512 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
