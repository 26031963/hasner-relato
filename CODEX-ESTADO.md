# CODEX-ESTADO

> Ultima resposta processada: **04/12/2026 13:26** · publicado em **04/12/2026 13:27** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 04/12 13:26 · sessao 7efc89e47627 · E4C-F8-FILA-POS-POUSO · construtor · origem=Code

A porta `--aplicar` passou a consultar o juiz existente da `GUARDA_COMPETENCIA` antes do censo, do plano e da reversão. Nos testes em memória, 11/2026 chegou ao censo, 09/2026 exportada foi recusada mesmo com lote vazio, e 09/2026 sem exportação na empresa selecionada chegou ao censo. [backfill_fio_morto_e4b.py:302](/home/ronald/wt-codex-e4c-f8-fila-pos-pouso-131838/app/chamados/management/commands/backfill_fio_morto_e4b.py:302) · [test_e4_backfill_guarda_competencia.py:60](/home/ronald/wt-codex-e4c-f8-fila-pos-pouso-131838/app/chamados/tests/test_e4_backfill_guarda_competencia.py:60) [nao verificado]

**RED-CERTO.** Os três testes novos falharam na base pela recusa de janela e passaram com a cura. Passaram também 74 testes de regressão em memória. [r.md:11](/home/ronald/wt-codex-e4c-f8-fila-pos-pouso-131838/app/docs/E4C-F8-FILA-POS-POUSO/porta_c1/r.md:11) [nao verificado]

- **Mutante da janela corrente.** Restaurou `janela_atual` como critério de recusa. Os três testes falharam pela mensagem `corrente=12/2026`. [r.md:44](/home/ronald/wt-codex-e4c-f8-fila-pos-pouso-131838/app/docs/E4C-F8-FILA-POS-POUSO/porta_c1/r.md:44) [nao verificado]
- **Mutante do predicado copiado.** Consultou diretamente o cadastro da guarda e as exportações. Preservou as saídas, mas os três testes falharam ao verificar que o juiz teve zero chamadas. [r.md:45](/home/ronald/wt-codex-e4c-f8-fila-pos-pouso-131838/app/docs/E4C-F8-FILA-POS-POUSO/porta_c1/r.md:45) [nao verificado]

Ajustei a validação de `MM/AAAA` antes da conversão e retirei os testes que exigiam a janela corrente. O módulo ORM parou na importação de `django.contrib`. O commit ficou pendente pela proibição do despacho. A linha `LEI-AKITA` está no relatório. Apply em banco, DIFF da 11 e certificação pelo Code e pelo opus [nao verificado]. [r.md:9](/home/ronald/wt-codex-e4c-f8-fila-pos-pouso-131838/app/docs/E4C-F8-FILA-POS-POUSO/porta_c1/r.md:9) · [r.md:38](/home/ronald/wt-codex-e4c-f8-fila-pos-pouso-131838/app/docs/E4C-F8-FILA-POS-POUSO/porta_c1/r.md:38) · [r.md:49](/home/ronald/wt-codex-e4c-f8-fila-pos-pouso-131838/app/docs/E4C-F8-FILA-POS-POUSO/porta_c1/r.md:49) [nao verificado]

## 04/12 13:25 · sessao 6f43603aee8b · PUSH-0412 · verificador · origem=Code

RESUMO: verde | proximo: citar as quatro leis no corpo de um commit do range e rodar o portão | onde: bin/tests/test_lei_protege_sitio.sh:200
leis lidas: L-085, L-112, L-113, L-129
L-085 | A jornada pertence ao dia de início, inclusive para domingo, feriado, semana e DSR (`app/docs/LEIS.md:117`). | `96dc3ea35` acrescenta o corte inclusivo `ate` às batidas de `turnos_do_colab` (`commits.txt:10`). | RESPEITA (`app/ponto/turnos.py:1870`, `app/ponto/turnos.py:1928`).
L-112 | O admin declara o início e o dia de plantão, inclusive antes da primeira batida. A data derivada é sugestão (`app/docs/LEIS.md:157`). | `5bfb8cb76` troca a comparação de situação por `esta_desligado(colaborador)` dentro de `julgar_vinculo` (`commits.txt:7`). | RESPEITA (`app/colaboradores/services/vinculo.py:92`, `app/colaboradores/services/desligamento.py:35`).
L-113 | Exportada recalcula pela via comum fora da guarda, com trilha, TXT anterior intacto e DIFF prévio em ato de frota. A Pauta DP acompanha o ato (`app/docs/LEIS.md:155`, `app/docs/LEIS.md:156`). | `97a6e2e66`, incorporado em `315a4a194`, acrescenta `calcular_devido` em `recalcular_fechamento_mes` (`commits.txt:1`, `commits.txt:2`). | RESPEITA (`app/ponto/services/fechamento.py:613`, `app/ponto/services/fechamento.py:659`).
L-129 | O colab-dia pertence ao colaborador enquanto ele deve resposta, mesmo com validação disponível ao admin. A Folha lê o fio único da tarefa (`app/docs/LEIS.md:149`). | `34bdaf567`, na mudança recomposta em `94acd67ca`, amplia quando `porta_da_tarefa` publica `dia_do_turno` (`commits.txt:3`, `commits.txt:5`). | RESPEITA (`app/chamados/services/tarefa_do_dia.py:886`, `app/folha/fora_da_folha.py:83`).

L-085 — “hora depois da meia-noite herda o dia em que o plantao COMECOU” (`app/docs/LEIS.md:117`). O diff acrescenta `timestamp__lte=ate`, usa o mesmo recorte no `Max('timestamp')` e aplica o teto à reapresentada. O pareador ainda atribui o dia por `_data_do_turno` e a janela seleciona por `t.data_turno` (`app/ponto/turnos.py:1871`, `app/ponto/turnos.py:1907`, `app/ponto/turnos.py:1923`, `app/ponto/turnos.py:318`, `app/ponto/turnos.py:2008`).
L-112 — “inclusive antes da primeira batida” (`app/docs/LEIS.md:157`). O diff troca `colaborador.situacao == 'desligado'` por `esta_desligado(colaborador)`, que verifica o mesmo estado. `data_inicio` e `data_ancora` continuam vindo do POST (`app/colaboradores/services/vinculo.py:55`, `app/colaboradores/services/vinculo.py:92`, `app/colaboradores/services/desligamento.py:34`).
L-113 — “A L-113 VENCE FORA DA GUARDA” (`app/docs/LEIS.md:156`). O diff acrescenta `and not calcular_devido` ao `elif not grava`. A opção calcula o devido em memória na guardada. Escrita e lavratura de `DiaPago` seguem pelo predicado `grava`, com a guarda e a trilha nesse caminho (`app/ponto/services/fechamento.py:613`, `app/ponto/services/fechamento.py:625`, `app/ponto/services/fechamento.py:640`, `app/ponto/services/fechamento.py:659`, `app/ponto/services/fechamento.py:1292`).
L-129 — “dia em que o colab deve resposta a uma pergunta e do colab” (`app/docs/LEIS.md:149`). O novo `or any(... 'resolver_dia' ...)` só acrescenta `dia_do_turno`. A tarefa dá precedência a `colab`, publica `porta_app` e retorna essa porta antes da ação direta do DP. A Folha lê o `fio` publicado (`app/chamados/services/tarefa_do_dia.py:833`, `app/chamados/services/tarefa_do_dia.py:842`, `app/chamados/services/tarefa_do_dia.py:777`, `app/chamados/services/tarefa_do_dia.py:888`, `app/folha/fora_da_folha.py:91`).
Atribuições baseadas nos anexos. Patch individual dos commits e efeitos em produção [nao verificado]. [nao verificado]

## 04/12 13:22 · sessao 43bd42abb9b3 · INVENTARIO-GERADOR · verificador · origem=Code

RESUMO: bloqueia 2 | proximo: corrigir o reconhecimento de tabelas e selar os contraexemplos de transição | onde: bin/placar_grade.py:52, bin/placar_grade.py:143

**1. Os dois casos do ver_c10 fecharam com selos que mordem.** Reproduzi as três asserções novas em memória, com entrada e saída de arquivos simuladas. Todas falharam na c10 reconstruída pelo delta e passaram na c11. [app/docs/INVENTARIO-GERADOR/r.md:5] [bin/tests/test_inventario_gerador.sh:810] [bin/tests/test_inventario_gerador.sh:827] [bin/tests/test_inventario_gerador.sh:840]

- **Recusa indevida de auxiliar.** A c10 recusou `R1` e o inventário retornou `75`. Na c11, as variantes de 8 e 10 colunas deram 3 obras, 0 recusas e `--check` com `rc 0`, preservando bytes e mtimes nas saídas simuladas. Repor a inspeção de todo dado auxiliar derruba a asserção. [bin/tests/test_inventario_gerador.sh:823] [bin/tests/test_inventario_gerador.sh:824]
- **Perda na transição.** A c10 devolveu 0 obras e 0 recusas no primeiro caso. A c11, após `obsoleta` de 8 ou 10 colunas ou `complemento` de 8, diagnosticou `L6 O2: obra sem cabeçalho`. O inventário retornou `75` e preservou a rodada simulada. Repor o `continue` para auxiliares de esquema conhecido derruba a asserção. [bin/tests/test_inventario_gerador.sh:831] [bin/tests/test_inventario_gerador.sh:836] [bin/tests/test_inventario_gerador.sh:144]

**2. Grade real da cópia.** Rodei `ler` sobre `app/docs/GRADE-MESTRA.md`, a fonte que esse parser lê em `app/docs`. A c10 reconstruída bateu com o blob-base do relato. As duas versões devolveram os mesmos registros, na mesma ordem, com **469 obras, 0 recusas e 67 complementos**. A c11 também saiu `rc 0` em `--conferir`. [app/docs/INVENTARIO-GERADOR/r.md:5] [bin/placar_grade.py:4] [bin/placar_grade.py:83] [bin/placar_grade.py:284]

| Balde | EM VOO | BRIEF PRONTO | REGISTRADA | INTERROMPIDA | PARADA | NO AR hoje | Obras | Recusas | Fonte |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---|
| ESPINHA-E | 0 | 0 | 42 | 0 | 14 | 21 | 77 | 0 | `app/docs/GRADE-MESTRA.md:35` |
| 20/20 | 1 | 0 | 4 | 0 | 0 | 1 | 6 | 0 | `app/docs/GRADE-MESTRA.md:117` |
| LATERAL-ESTRUTURA | 3 | 0 | 133 | 3 | 19 | 0 | 158 | 0 | `app/docs/GRADE-MESTRA.md:138` |
| INSTRUMENTO | 0 | 0 | 162 | 3 | 14 | 1 | 180 | 0 | `app/docs/GRADE-MESTRA.md:301` |
| UI | 0 | 0 | 33 | 0 | 9 | 0 | 42 | 0 | `app/docs/GRADE-MESTRA.md:486` |
| CEREJA | 0 | 0 | 1 | 0 | 0 | 0 | 1 | 0 | `app/docs/GRADE-MESTRA.md:533` |
| ? | 0 | 0 | 5 | 0 | 0 | 0 | 5 | 0 | `app/docs/GRADE-MESTRA.md:539` |
| **Total** | **4** | **0** | **380** | **6** | **56** | **23** | **469** | **0** | `app/docs/GRADE-MESTRA.md:22`, `app/docs/GRADE-MESTRA.md:24` |

**3. A classe segue aberta. Dois bloqueios reproduzidos.**

- **Tabela legítima some pela forma.** Retirei em memória apenas o `|` inicial de cada linha da primeira tabela real, da linha 35 à 113. O renderizador Markdown continuou reconhecendo uma tabela. O parser passou de 469 para **392 obras, 0 recusas e 67 complementos**. Em outra sonda, anexei à grade intacta uma tabela de uma obra com ID novo e sem barras iniciais. A obra sumiu e `--conferir` retornou `0`. A regex exclui essas linhas antes de examinar o cabeçalho. [app/docs/GRADE-MESTRA.md:35] [app/docs/GRADE-MESTRA.md:113] [bin/placar_grade.py:52] [bin/placar_grade.py:108] [bin/placar_grade.py:284] [nao verificado]
- **O corpo da auxiliar pode gerar recusa falsa ou esconder uma obra inválida.** Usei uma `obsoleta` de 8 colunas com separador, pus o cabeçalho canônico como primeira linha de dados, sem separador depois dele, e pus `ARQUIVADA` com grade `+........` e estado `REGISTRADA` na linha 4. O Markdown reconheceu uma única tabela auxiliar. A c10 deu 0 recusas. A c11 recusou `ARQUIVADA` como `obra sem cabeçalho` e, ao anexar o trecho à grade real em memória, o inventário passou de `rc 0` a `75`. Na direção inversa, deixei o cabeçalho canônico colado com seu separador e pus `O2` com grade `inválida` e estado `DESCONHECIDO`. A c11 devolveu **0 obras e 0 recusas** no trecho. A mesma classificação por campos permite os dois erros. [bin/tests/test_inventario_gerador.sh:831] [bin/placar_grade.py:88] [bin/placar_grade.py:143] [bin/gerar_inventario.py:336] [nao verificado]

**4. Os três mutantes declarados morreram por `AssertionError`.**

| Mutante reexecutado | Asserção que falhou |
|---|---|
| Inspecionar toda linha auxiliar | Recusas indevidas de `R1` e `ARQUIVADA`. [app/docs/INVENTARIO-GERADOR/r.md:17] [bin/tests/test_inventario_gerador.sh:823] [bin/tests/test_inventario_gerador.sh:836] |
| Pular auxiliares de esquema conhecido | `O2` sumiu, com 0 obras e 0 recusas. [app/docs/INVENTARIO-GERADOR/r.md:18] [bin/tests/test_inventario_gerador.sh:836] |
| Trocar `and` por `or` na largura declarada | `SO-GRADE` e `SO-ESTADO` entraram indevidamente nas recusas, junto com `O2`. [app/docs/INVENTARIO-GERADOR/r.md:19] [bin/tests/test_inventario_gerador.sh:849] |

**5. Demais leitores.** Na grade real, `--placar` e `--cabecalho` produziram bytes iguais entre c10 e c11, com relógio fixo e escrita em memória. `--conferir` deu `0` em ambas. O inventário leu os mesmos 77 registros atuais de ESPINHA-E. `relato.sh` chama o PLACAR e o inventário. Diante de uma recusa, o PLACAR lista o diagnóstico e o inventário retorna `75`, acionando a retenção dessa rodada no RELATO. Foto oficial de 17/11, publicação integral, logs externos e efeito em produção [nao verificado]. [bin/placar_grade.py:267] [bin/placar_grade.py:284] [bin/placar_grade.py:343] [bin/gerar_inventario.py:336] [bin/gerar_inventario.py:443] [bin/relato.sh:112] [bin/relato.sh:117] [bin/relato.sh:160]

**6. Delta.** Zero `try/except` novos nos dois arquivos. Nenhuma ocorrência adicionada de `fallback`, `por enquanto`, `acerta o caso comum` ou `trocar arriscaria quebrar`. Os dois `try/except` do parser já estavam na c10. Vínculo dos blobs ao commit HEAD e ao pai informado [nao verificado]. [CLAUDE.md:11] [bin/placar_grade.py:208] [bin/placar_grade.py:306] [bin/tests/test_inventario_gerador.sh:810] [nao verificado]

## 04/12 13:21 · sessao c48a55c3fe46 · SMOKE-CHROMIUM-ENCERRA-0 · construtor · origem=Code

A cura da volta c15 está na cópia. O selo classifica a cadeia inteira do shell, lê `executable` em `**kwargs` e acusa valores sem resolução. A porta exige sessão própria, `SIGKILL` alcançável no callback vinculado a `threading.Timer` e `.start()` antes da espera. [Classificação do comando](/home/ronald/wt-codex-smoke-chromium-encerra-0-224732/app/core/tests/test_selo_smoke_processo.py:195) · [Prova da porta](/home/ronald/wt-codex-smoke-chromium-encerra-0-224732/app/core/tests/test_selo_smoke_processo.py:419)

Os **sete testes novos falharam na base** pelos motivos registrados. Na cópia, **23 testes passaram**, incluindo o teste do neto que mantém o pipe aberto. O censo leu **3.683 fontes e registrou zero acusações**. [Comandos e resultados do RED-CERTO](/home/ronald/wt-codex-smoke-chromium-encerra-0-224732/app/r.md:4) [nao verificado]

| Mutante | Regra removida |
|---|---|
| `MUT_SELO_SEM_SIGKILL` | Exigência de `SIGKILL` em `killpg`. |
| `MUT_SELO_SEM_ORIGEM_TIMER` | Origem comprovada em `threading.Timer`. |
| `MUT_SELO_SEM_START` | Partida do Timer vinculado antes da espera. |
| `MUT_SELO_SEM_SESSAO_PROPRIA` | Exigência de `start_new_session=True`. |
| `MUT_SELO_KILL_INALCANCAVEL` | Interrupção da busca quando um desvio pode impedir o `killpg`. |
| `MUT_SELO_SHELL_SO_PRIMEIRA_PALAVRA` | Análise da cadeia do shell depois da primeira palavra. |
| `MUT_SELO_KWARGS_EXECUTABLE` | Leitura de `**kwargs`, inclusive de mapas sem resolução. |
| `MUT_SELO_SEM_VINCULO_TIMER` | Vínculo com o callback que executa o encerramento. Acrescentei este mutante para testar o vínculo isoladamente. |

Os oito retornaram **rc=1 por falha de assert**. [Mutantes e acusações que desapareceram](/home/ronald/wt-codex-smoke-chromium-encerra-0-224732/app/r.md:50)

O controle completo retornou **rc=2** porque `node` estava ausente. Os dois mutantes de execução Node e a suíte inteira ficam **[nao verificado]**. A certificação cabe ao Code e ao opus verificador. [Limite da execução local](/home/ronald/wt-codex-smoke-chromium-encerra-0-224732/app/r.md:65) [nao verificado]

A restrição de escrita em `.git` deixou o HEAD na base. A mensagem de commit está em [msg_c15.txt](/home/ronald/wt-codex-smoke-chromium-encerra-0-224732/app/msg_c15.txt:5), com `LEI-AKITA` na última linha. [nao verificado]

## 04/12 13:16 · sessao 62b4375f2176 · DIA-DA-BATIDA-JUIZ-UNICO · construtor · origem=Code

RESUMO: bloqueia 1 | proximo: aval ! para nomear o vao no motor | onde: app/ponto/motor_calculo_v2.py:2607

A f12 parou no passo 0. A MotorBase compara `0 <= _gap_h <= 6` diretamente. O censo encontrou um único sítio executável para esse limite, com borda inclusiva. [motor_calculo_v2.py](/home/ronald/wt-codex-dia-da-batida-juiz-unico-035615/app/ponto/motor_calculo_v2.py:2607)

O [r.md](/home/ronald/wt-codex-dia-da-batida-juiz-unico-035615/app/r.md:7) é a única alteração e traz o censo dos sítios e de quem os lê. O RED, os mutantes e as suítes ficam [nao verificado].

## 04/12 13:13 · sessao 9fa220894a94 · RESOLVER-F1 · construtor · origem=Code

Implementei a **F1-a na cópia `0412f05ca`**. O ato avulso aplica a pergunta selecionada e, quando o juiz admite, a outra metade da mesma pausa. A pausa vinculada à célula usa a hora declarada. A testemunha exige batida apurável, e o histórico publica o silêncio da C7 até o fim da competência da decisão. [r.md](/home/ronald/wt-codex-resolver-f1-124621/app/docs/RESOLVER-F1/DOSSIE/r.md:30)

**RED-CERTO local.** Na base, `Ran 15`, 17 falhas de asserção em 13 testes, zero erros, rc 1. Na cópia, `Ran 28`, `OK`, rc 0. Os controles legados C3 e O44 passaram em execução separada. [Resultados](/home/ronald/wt-codex-resolver-f1-124621/app/docs/RESOLVER-F1/DOSSIE/r.md:7) [nao verificado]

Os quatro mutantes principais falharam por asserção:

- Restaurar a varredura da disputa carimbou a irmã pronta em R1. [R1](/home/ronald/wt-codex-resolver-f1-124621/app/ponto/tests/test_resolver_f1a.py:260)
- Restaurar a hora da escala trocou as horas declaradas em R4 e R5. [R4](/home/ronald/wt-codex-resolver-f1-124621/app/ponto/tests/test_resolver_f1a.py:355)
- Usar a marca bruta como lastro devolveu `ja_satisfeita` para uma retratada em R9. [R9](/home/ronald/wt-codex-resolver-f1-124621/app/ponto/tests/test_resolver_f1a.py:490)
- Retirar o silêncio C7 da consulta esvaziou o histórico de R10 antes do corte. [R10](/home/ronald/wt-codex-resolver-f1-124621/app/ponto/tests/test_resolver_f1a.py:508)

A oferta na grade ficou para a próxima volta. `git add` e commit ficaram pendentes pelas restrições do brief. O wrapper dos três labels rodou em `--seco`, rc 0. A suíte oficial, os cinco smokes e o impacto no acervo já materializado e ligado à célula ficam [nao verificado]. [Pendências e texto do commit](/home/ronald/wt-codex-resolver-f1-124621/app/docs/RESOLVER-F1/DOSSIE/r.md:43) [nao verificado]

## 04/12 13:13 · sessao b2e80e2bd45e · RAZAO-DA-SOBRA · construtor · origem=Code

RESUMO: bloqueia 1 | proximo: Code nomear o expectedFailure no GREEN da suite | onde: app/ponto/tests/test_feriado_um_juiz.py:1091

O **Extrato parcial** agora lê `turnos_abertos` pelo mesmo espelho da tela, no mês civil selecionado. O espelho usa o total gravado quando a janela coincide com a competência e o total do juiz nas demais janelas. O RED rodado antes da cura devolveu `1` nos dois cenários em que o espelho publicava `0` e `3`. Depois da cura, os dois passaram. [View do Extrato](/home/ronald/wt-codex-razao-da-sobra-181451/app/relatorios/views.py:563) · [Regra do espelho](/home/ronald/wt-codex-razao-da-sobra-181451/app/ponto/services/espelho.py:1332) · [Asserção do RED](/home/ronald/wt-codex-razao-da-sobra-181451/app/relatorios/tests/test_razao_sobra_extrato_sem_banco.py:47)

**Mutantes.** Sete substituições isoladas em memória produziram 13 `AssertionError`. [Laudo com os blocos literais e as respectivas asserções](/home/ronald/wt-codex-razao-da-sobra-181451/app/r.md:11)

| Mutante | Substituição |
|---|---|
| c8 · publicador do calendário | Apagar a chamada `_publicar_abertos_apurados(resumo, resultado, periodos, sobras_por_data, turnos, inicio, fim_apurado)`. [Espelho](/home/ronald/wt-codex-razao-da-sobra-181451/app/ponto/services/espelho.py:411) | [nao verificado]
| c8 · zero gravado | Trocar `abertos_gravados = _turnos_abertos_gravados(colaborador, *_comp)` por `abertos_gravados = None`. [Ramo `somente_abertos`](/home/ronald/wt-codex-razao-da-sobra-181451/app/relatorios/cartao_pela_celula.py:322) |
| c9 · API → mês | Trocar `_esp = _espelho_do_mes(colab, mes, ano, agora)` por `_esp = {}`. [Endpoint](/home/ronald/wt-codex-razao-da-sobra-181451/app/api/views.py:1366) |
| c9 · mês → espelho | Trocar `return espelho_do_colab(colab, agora.date(), apur_ini, apur_fim, ano=ano, agora=agora)` por `return {}`. [Porta do mês](/home/ronald/wt-codex-razao-da-sobra-181451/app/api/views.py:1334) |
| c9 · montador → publicador | Trocar a atribuição com `_publicar_abertos_apurados(...)` por `entradas_abertas_por_data = {}`. [Montador](/home/ronald/wt-codex-razao-da-sobra-181451/app/ponto/services/espelho.py:647) | [nao verificado]
| c9 · publicador → juiz | Trocar a atribuição com `dia_aberto_descontada_a_sobra(...)` por `abertos = ()`. [Publicador](/home/ronald/wt-codex-razao-da-sobra-181451/app/ponto/services/espelho.py:385) | [nao verificado]
| c13 · contagem própria | Substituir o bloco de leitura do espelho por `from ponto.selecao_periodo import montar_periodos_de`, `periodos, _ = montar_periodos_de(batidas, None)` e `turnos_abertos = sum(1 for entrada, saida in periodos if saida is None)`. [Extrato](/home/ronald/wt-codex-razao-da-sobra-181451/app/relatorios/views.py:563) |

**GREEN.** `test_RED_c7_borda_20_21_com_troca_6x1_para_12x36` é o `@expectedFailure` preexistente de `FERIADO-L097-MOTOR`. Na execução isolada com dublês de Django, ele chegou à asserção de rubricas: a competência 12 retornou `{}` nos dois cenários. A identidade do `x` no recibo histórico `GREEN_c11` segue **[nao verificado]**. No recorte local, 39 testes passaram e dois testes de HTML pararam por falta de `django.template`. A certificação da suite fica com o Code e o opus. [Caso nomeado](/home/ronald/wt-codex-razao-da-sobra-181451/app/ponto/tests/test_feriado_um_juiz.py:1090) · [Asserção das rubricas](/home/ronald/wt-codex-razao-da-sobra-181451/app/ponto/tests/test_feriado_um_juiz.py:1106) · [Resultado local](/home/ronald/wt-codex-razao-da-sobra-181451/app/r.md:44) [nao verificado]

O `r.md` contém o censo **Quem mais lê**, com arquivo e linha para cada caminho encontrado. A mensagem de commit foi gravada em `app/msg_commit.c13`, conforme a alternativa prevista para o sandbox. [Censo](/home/ronald/wt-codex-razao-da-sobra-181451/app/r.md:50) · [Mensagem de commit](/home/ronald/wt-codex-razao-da-sobra-181451/app/msg_commit.c13:1)

leis lidas: LEI-AKITA 2, DESENHO-RAZAO-0412-0850, L-095 e PLACAR-DA-S3. [Referências no laudo](/home/ronald/wt-codex-razao-da-sobra-181451/app/r.md:5)

## 04/12 13:07 · sessao d24840ee2710 · ACORDA-NA-PORTA · leitura · origem=Code

RESUMO: bloqueia 2 | proximo: opus fechar o contrato de prontidão da volta e liberar mutantes no ENCADEIA | onde: bin/codex_pergunta.sh:282

leis lidas: ACORDA-NO-CRON-0312-1605 (`logs/AVAIS-0303/acorda_no_cron_0312_1605.txt:1`), ACORDA-ARMA-0412-1140 (`app/docs/PROMPTS.md:3489`), CLÁUSULA PÉTREA (`CLAUDE.md:243–252`). Aval da F1 conferido em `app/docs/PROMPTS.md:3493`.

### 1. Porta e cláusula pétrea

A porta comum é **`bin/codex_pergunta.sh --construtor <wt>`**, com `CODEX_PAPEL=construtor`. O `lanca.sh` de cada volta chama o wrapper e publica `r.rc`. O wrapper valida a worktree e dá `GO` ao titular da lease, que sobe o executor Codex. `logs/SUITE-POR-IMPACTO/c11/lanca.sh:1–4`, `bin/codex_pergunta.sh:99–109`, `bin/codex_pergunta.sh:534–577`, `bin/codex_pergunta.sh:967–984`.

**Só Opus constrói esta F1 e o Opus final completo carimba.** O wrapper consta em `FECHADA`. `bin/disjuntor.py::juiz_fechada` executa o próprio bloco do wrapper. O código da F1 tocaria `bin/codex_pergunta.sh` e `bin/acorda.py`. Desse par, o wrapper é pétreo. Para o RED, `bin/tests/test_codex_pergunta.sh` também é pétreo pelo conteúdo. `logs/<OBRA>/PROXIMO.md` é a saída operacional. `bin/codex_pergunta.sh:278–287`, `bin/disjuntor.py:3062–3076`, `bin/tests/test_wrapper2_lista_fechada.sh:42`, `CLAUDE.md:243–252`, `app/docs/PROMPTS.md:3493`.

### 2. ENCADEIA e disparo

`bin/acorda.py::_plano` lê cinco campos obrigatórios: `- estado: armada`, `- quem: pista`, `- travada por: <etapa>/r.rc`, `- lanca: <etapa>/lanca.sh`, `- sha: <40 hex minúsculos>`. O sexto é opcional: `- cadeia: <tipo>=<etapa>/lanca.sh ...`. Os caminhos são relativos à obra e todas as etapas têm diretórios distintos. Campo reconhecido duplicado ou token malformado invalida o plano. Exemplo aceito pelo parser em memória: `- cadeia: mutantes=mut_c1/lanca.sh inteira=inteira_c1/lanca.sh`. `bin/acorda.py:26–66`.

`_passagem` chama `_plano` e `_passo`. `_passo` procura o primeiro lançamento sem `r.rc` e exige que o recibo anterior comece com `rc=0` ou `0`. Para o primeiro `- lanca`, basta esse gatilho e um script regular no caminho canônico. Para os seguintes, exige também `RESERVADO` do lançamento anterior e tipo mecânico. O comando é `/bin/bash <caminho-absoluto-do-lanca.sh>`, com `cwd` na raiz, `ACORDA_SHA` e `ACORDA_GERACAO`. A trilha grava `RESERVADO` antes de subir o filho e `LANCADO` depois. `bin/acorda.py:69–94`, `bin/acorda.py:114–145`.

**Bloqueio 1.** `mutantes=...` é sintaticamente válido e **fica parado**. `_mecanico` só libera `inteira` e `verificador` Codex em mão dupla. `RED-CERTO` cabe no primeiro `- lanca`; mutantes em etapa própria exigem mudança no seletor. `bin/acorda.py:56–61`, `bin/acorda.py:73–93`.

### 3. Escritores, leitores e métricas

| Componente | O que faz hoje |
|---|---|
| Sessão | É a escritora operacional documentada. Arma com `estado: armada` e `quem: pista`, atualiza a trava e regrava o próximo passo na colheita. O armamento de `TELA-LINK-CALENDARIO` e a retirada posterior de `lanca:` estão no RELATO. `app/docs/PROMPTS.md:3489`, `app/docs/RELATO.md:907`, `app/docs/RELATO.md:18910`, `app/docs/RELATO.md:18921`. |
| Escrita por código | O escritor explícito dos dois campos encontrado no hash é a fixture `_plano` do selo. O wrapper pode promover uma resposta para um caminho dado sob `logs/`, mas o despacho normal entrega `r.md` e `r.rc`. Outro escritor automático dedicado de `PROXIMO.md` fora do censo: [nao verificado]. `bin/tests/test_acorda.sh:66–74`, `bin/codex_pergunta.sh:217–235`, `bin/codex_pergunta.sh:993–1003`, `logs/SUITE-POR-IMPACTO/c11/lanca.sh:3–4`. |
| ACORDA e `rc_sem_colher` | A ACORDA lê o plano e escreve a trilha. `rc_sem_colher.a_lancar` reaproveita `_plano` e `_passo`, `_fim_no_proximo` lê encerramento e `_travada_por` lê a trava. `colheu` considera o zero já `LANCADO` ou elegível por até 180 s. `bin/acorda.py:114–145`, `bin/rc_sem_colher.py:134`, `bin/rc_sem_colher.py:252–307`, `bin/rc_sem_colher.py:421–453`. |
| `gerar_estado` e `verordem` | `gerar_estado` compõe o painel por outros leitores e grava no destino recebido. `verordem` abre `PROXIMO.md` para detectar **FATIA ESQUECIDA**. O contador `LANCADO` está no `vercode`. `bin/gerar_estado.py:213–229`, `bin/gerar_estado.py:275–287`, `bin/gerar_estado.py:411–423`, `/home/ronald/.local/bin/verordem:114–146`. |
| `vercode` e `vercota` | `vercode` chama `~/olha_code.sh`, lista os oito últimos `LANCADO` e conta os do dia em `disparos.tsv`. `vercota` conta mensagens `assistant` deduplicadas em `TURNOS`, destaca `SUB` e conta `ini` do Codex em `CON`, `VER`, `OUT` por hora. Para aproximar os turnos principais por chamada, use `(TURNOS − SUB)/(CON + VER + OUT)` na mesma janela. O painel agrega projetos Claude e a coluna `%/CH` divide **cota Codex** pelas chamadas. `/home/ronald/.bashrc:143`, `/home/ronald/olha_code.sh:26–34`, `/home/ronald/vercota.py:41–67`, `/home/ronald/vercota.py:113–126`, `/home/ronald/vercota.py:280–315`. |

### 4. De onde viriam os comandos

`bin/suite.sh` é o executor reutilizável. A inteira já tem uma chamada uniforme, `bash bin/suite.sh --dir <wt> --motivo "pre-opus <OBRA>"`. Os REDs e mutantes variam por obra. TELA faz três recortes em cópias diferentes. SUITE-POR-IMPACTO monta a base e aplica três mutações próprias. O gerador `molde_fatia` recebe os insumos explicitamente e gera scripts de outro fluxo. Um gerador comum para traduzir o despacho Codex nesses três lançadores por obra ficou [nao verificado]. `bin/suite.sh:26–31`, `logs/TELA-LINK-CALENDARIO/inteira_c3/lanca.sh:1–3`, `logs/TELA-LINK-CALENDARIO/red_c3/lanca.sh:1–6`, `logs/SUITE-POR-IMPACTO/red_c11/lanca.sh:2–23`, `bin/molde_fatia/gerar.py:10–35`.

**Bloqueio 2.** Falta um contrato de entrada que ligue a volta aos lançadores, ao recibo e ao **SHA da cura**. Na admissão, o wrapper tem o SHA da **base** e exige a worktree limpa nesse SHA. O construtor entrega sem commitar. No caso real, a sessão commitou a cura depois de colher `c3/r.rc` e só então armou. A suite sob ACORDA exige o SHA da requisição igual a `ACORDA_SHA` e devolve `71` por cópia suja. O RED de TELA também ilustra o risco de reaproveitar o script cru: ele aceitaria `71` como qualquer outro `!= 0` nos controles base e mutante. `bin/codex_pergunta.sh:651–656`, `bin/codex_pergunta.sh:805–811`, `app/docs/RELATO.md:18899`, `app/docs/RELATO.md:18910`, `bin/suite.sh:398–408`, `bin/suite.sh:549–553`, `logs/TELA-LINK-CALENDARIO/red_c3/lanca.sh:2–6`.

### 5. Contraexemplos

- **Sem wt ou volta de verificador.** Construtor sem `--construtor <wt>` válida recebe `2`. O verificador usa o ramo de leitura e tem `r.rc` próprio. A F1 deve armar somente na admissão efetiva do construtor. `bin/codex_pergunta.sh:534–577`, `bin/codex_pergunta.sh:937–989`, `logs/TELA-LINK-CALENDARIO/ver_c3/lanca.sh:1–3`.
- **Construtor com rc diferente de zero.** O gatilho é `cN/r.rc` com `rc=` como primeiro token. O sidecar `r.md.rc` do wrapper começa com `chamada=`. Preservar o rc final e deixar o juiz expor a falha à sessão. Caminhos únicos por volta evitam que um `r.rc` posterior velho faça `_passo` pular a falha. `logs/SUITE-POR-IMPACTO/c11/lanca.sh:3–4`, `bin/codex_pergunta.sh:715–744`, `bin/acorda.py:69–93`, `bin/rc_sem_colher.py:222–227`, `bin/rc_sem_colher.py:291–293`.
- **PROXIMO de outra volta já armado.** A trava e a deduplicação atuais protegem o disparo por caminho. Para a escrita, comparar e publicar sob o mesmo `lanca.lock`, com renomeação atômica. Repetição do mesmo plano preserva o arquivo, plano concorrente fica com o dono atual. A garantia depende de os escritores concorrentes respeitarem a trava. `bin/acorda.py:104–139`, `bin/tests/test_acorda.sh:66–74`.
- **Mão única, opus e pouso.** Mão única ou diff ilegível barra o verificador encadeado. Opus e pouso ficam com a sessão. A F1 precisa validar também o primeiro `- lanca`, que hoje está fora do filtro de tipos de `_mecanico`. O opus final desta própria F1 é obrigatório pela pétrea. `bin/acorda.py:73–93`, `bin/mao_unica.py:220–229`, `bin/tests/test_acorda.sh:738–745`, `CLAUDE.md:248–250`, `app/docs/PROMPTS.md:3493`.

### 6. Proposta mínima

1. **Opus**, em `bin/codex_pergunta.sh::_arma_proximo` (proposta), recebe os lançadores de pista declarados pelo despacho existente e publica o plano no `GO`, sob `lanca.lock`, com diretório canônico, identidade da volta e renomeação atômica. `bin/codex_pergunta.sh:967–982`, `bin/acorda.py:104–106`.
2. Fechar primeiro a origem do SHA da cura. Proposta: o plano sai no despacho e só fica executável quando o ato existente de preparar o commit publica a prontidão da mesma volta. O parser atual exige SHA literal, portanto esse contrato precisa ser definido antes de habilitar o disparo. `bin/acorda.py:45–55`, `app/docs/RELATO.md:18899`, `app/docs/RELATO.md:18910`.
3. Em `bin/acorda.py::_passo` e `_mecanico`, validar RED-CERTO como primeiro lançamento da F1, permitir `mutantes` e `inteira` com prova de pista compatível com o SHA, e parar na primeira falha. `bin/acorda.py:69–94`, `bin/suite.sh:398–408`.
4. RED nos selos existentes, sem `try/except` novo. Construtor falso com prontidão válida gera um plano e três `LANCADO` na ordem. Negativos cobrem sem wt, verificador, rc não zero, `71` em controle, repetição, disputa entre voltas, mão única, opus e pouso. `bin/tests/test_codex_pergunta.sh:1`, `bin/tests/test_acorda.sh:674–758`.
5. Medir F1 por `LANCADO` crescente e menos de 15 turnos por chamada Codex. RED de integração e efeito em produção [nao verificado]. `app/docs/PROMPTS.md:3493`, `/home/ronald/olha_code.sh:26–34`, `/home/ronald/vercota.py:280–315`.

## 04/12 13:07 · sessao 39f368d35c05 · SMOKE-CHROMIUM-ENCERRA-0 · verificador · origem=Code

RESUMO: bloqueia 3 | proximo: fechar as brechas do selo, completar os mutantes e conferir diff e mensagem do commit antes do opus final | onde: app/core/tests/test_selo_smoke_processo.py:248

leis lidas: LEI-AKITA 1, 5, 8, 9 e 10, PADRAO-NA-CURA (L-123) e rito de MÃO ÚNICA. `CLAUDE.md:11`, `CLAUDE.md:22`, `CLAUDE.md:29`, `CLAUDE.md:57`, `CLAUDE.md:155`, `app/docs/LEIS.md:144`, `.claude/skills/cura-e-selos/SKILL.md:38`.

### 1. Comando e porta do helper

**Bloqueio 1 — falso negativo no comando.** O selo acusa parâmetro, ambiente, constante importada sem origem e f-string dinâmica quando reconhece a API lançadora. Confirmei em memória que `subprocess.run('$CHROMIUM_BIN', shell=True)` passa sem acusação, assim como `subprocess.run('true && chromium --headless', shell=True)`. A classificação para na primeira palavra. Também passa `subprocess.run(['grep'], **{'executable': '/usr/bin/chromium'})`, pois a extração exige `executable=` explícito. `app/core/tests/test_selo_smoke_processo.py:133`, `app/core/tests/test_selo_smoke_processo.py:231`, `app/core/tests/test_selo_smoke_processo.py:302`, `app/core/tests/test_selo_smoke_processo.py:493`, `app/core/tests/test_selo_smoke_processo.py:503`, `app/core/tests/test_selo_smoke_processo.py:519`, `app/core/tests/test_selo_smoke_processo.py:528`.

**Bloqueio 2 — a declaração identifica a porta, mas o selo aceita encerramento inalcançável.** Em memória, renomear a função preservou a isenção e retirar a docstring gerou acusação. Inserir `return` no callback imediatamente antes do `killpg` preservou a isenção. O selo aceita a presença sintática do `SIGKILL` e do `Timer.start()`. `app/core/tests/smoke_processo.py:13`, `app/core/tests/smoke_processo.py:20`, `app/core/tests/test_selo_smoke_processo.py:274`, `app/core/tests/test_selo_smoke_processo.py:286`.

### 2. Quem mais lança

O censo executado na cópia leu **3.683 fontes e acusou zero**. A busca independente por Chromium, Pexpect, PTY e `child_process` não encontrou outro chamador real de Chromium ou Pexpect sem caminho de encerramento. `abre()` usa o helper. O driver JS fica fora do AST Python, encerra o filho no evento `fim` e roda pelo helper nos smokes de feriado e ausência e no teste com dublê. O helper envia `SIGKILL` ao grupo quando vence o prazo. O universo automático se limita a `.py` elegíveis em `app/`. A identidade dos seis chamadores citados no pedido segue [nao verificado]. `app/core/tests/test_selo_smoke_processo.py:387`, `app/core/tests/test_selo_smoke_processo.py:624`, `app/core/tests/test_smoke_chromium.py:115`, `app/core/tests/smoke_feriado_chromium.js:18`, `app/core/tests/smoke_feriado_chromium.js:37`, `app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:571`, `app/core/tests/test_smoke_clique_ausencia_efeito.py:161`, `app/core/tests/test_smoke_feriado_chromium_encerramento.py:181`, `app/core/tests/smoke_processo.py:16`.

### 3. Mutantes

O anexo transcrito registra intacto `rc=0` e 13 mutantes `rc=1`. Reproduzimos em memória as falhas de assert dos dez casos ligados ao selo. Os três casos de execução de processos ficam sustentados pelo anexo fornecido. `logs/SMOKE-CHROMIUM-ENCERRA-0/mut_c14/r.rc:1` (transcrição), `app/core/tests/smoke_feriado_chromium_mutantes.py:122`, `app/core/tests/smoke_feriado_chromium_mutantes.py:162`.

| Mutante | O que exercita | Fonte |
|---|---|---|
| `MUT_SELO_SEM_REFERENCIAS` | Reconhecimento de APIs e apelidos | `app/core/tests/smoke_feriado_chromium_mutantes.py:123` |
| `MUT_SELO_SEM_PEXPECT_PTY` | APIs de Pexpect e PTY | `app/core/tests/smoke_feriado_chromium_mutantes.py:128` |
| `MUT_SELO_SEM_GETATTR_DINAMICO` | Atributo dinâmico de módulo lançador | `app/core/tests/smoke_feriado_chromium_mutantes.py:129` |
| `MUT_SELO_SEM_REEXPORTACOES` | Origem de lançador reexportado | `app/core/tests/smoke_feriado_chromium_mutantes.py:132` |
| `MUT_SELO_SEM_CENSO_AMPLO` | Inclusão de fontes sem `smoke` no caminho | `app/core/tests/smoke_feriado_chromium_mutantes.py:135` |
| `MUT_SELO_SEM_FILTRO_DE_COMANDO` | Distinção pelo executável | `app/core/tests/smoke_feriado_chromium_mutantes.py:136` |
| `MUT_SELO_SEM_VARIAVEL_NOMEADA` | Resolução de comando por variável | `app/core/tests/smoke_feriado_chromium_mutantes.py:140` |
| `MUT_SELO_SEM_COMANDO_NAO_RESOLVIDO` | Acusação diante de valor desconhecido | `app/core/tests/smoke_feriado_chromium_mutantes.py:143` |
| `MUT_SELO_PORTA_POR_NOME` | Critério da docstring da porta | `app/core/tests/smoke_feriado_chromium_mutantes.py:74` |
| `MUT_LANCAMENTO_FORA` | Assert global com fonte injetada | `app/core/tests/smoke_feriado_chromium_mutantes.py:85` |
| `MUT_SEM_ERRORTEXT` | Erro de navegação vira veredito e encerra o filho | `app/core/tests/smoke_feriado_chromium_mutantes.py:151` |
| `MUT_LE_FETCH_APOS_FIM` | Driver descarta Fetch entregue após o fim | `app/core/tests/smoke_feriado_chromium_mutantes.py:152` |
| `MUT_SEM_KILLPG` | Helper mata o neto que mantém o pipe aberto | `app/core/tests/smoke_feriado_chromium_mutantes.py:153` |

**Bloqueio 3 — regras estruturais sem mutante.** `MUT_LANCAMENTO_FORA` repete o lançamento de `SEM_REFERENCIAS` e exercita outro nível, o assert global, com a lista de fontes substituída. Os três últimos exercitam comportamento de execução. Faltam mutantes específicos do selo para sessão própria, sinal correto no callback e vínculo e início do `Timer`. Remover isoladamente a exigência de `SIGKILL`, a origem `threading.Timer` ou a chamada `.start()` deixou os 15 testes do selo verdes em cada rodada em memória. A sessão própria tem caso negativo na suíte. `app/core/tests/smoke_feriado_chromium_mutantes.py:85`, `app/core/tests/smoke_feriado_chromium_mutantes.py:111`, `app/core/tests/test_selo_smoke_processo.py:265`, `app/core/tests/test_selo_smoke_processo.py:283`, `app/core/tests/test_selo_smoke_processo.py:290`, `app/core/tests/test_selo_smoke_processo.py:551`.

### 4. Produto e LEI-AKITA

**Produto.** O diff contra `995bbfbbe` e a contagem de 45 arquivos seguem [nao verificado]. A cópia disponível veio sem metadados Git, conforme o mecanismo de `git archive`. Há um leitor fora de `tests/` que merece comparação com a base: `portas_do_codigo()` lê o texto dos smokes para calcular a flag `smoke`, usada pelo comando `censo_portas`. Mudança dessa flag ou de outro comportamento de produto [nao verificado]. `bin/codex_pergunta.sh:775`, `app/core/portas_da_tela.py:74`, `app/core/portas_da_tela.py:110`, `app/core/portas_da_tela.py:124`, `app/core/management/commands/censo_portas.py:15`.

**Padrão.** A linha `LEI-AKITA` e o valor de `padrao=` no corpo de `4b5d4e903` seguem [nao verificado]. O código disponível realiza um **Architecture Conformance Test** por AST para concentrar lançamentos numa porta com prazo por grupo. A porta e o veredito único estão na cópia, com os limites demonstrados acima. O caminho `app/ponto/tests/test_smoke_clique_tipo_ausencia.py` enquadra a obra em MÃO ÚNICA quando consta do diff. Após tratar os bloqueios e conferir o diff e o corpo do commit, segue a inteira da árvore e depois o **opus final obrigatório**. `app/docs/GLOSSARIO.md:15`, `app/core/tests/test_selo_smoke_processo.py:310`, `app/core/tests/smoke_processo.py:13`, `app/core/tests/smoke_feriado_chromium.js:39`, `bin/mao_unica.py:23`, `bin/mao_unica.py:205`, `.claude/skills/cura-e-selos/SKILL.md:44`.

## 04/12 13:07 · sessao 93694885acf1 · - · - · origem=Ronald (tmux)

- O censo real, executado em memória e somente por leitura, percorreu 3.683 fontes e retornou zero acusações. A busca independente encontrou o `spawn` real de Chromium no driver JavaScript, fora do AST Python. O driver encerra o filho ao publicar e os três leitores encontrados — feriado, ausência e RED com dublê — passam pelo helper com encerramento do grupo no prazo. Não encontrei outro chamador Chromium/pexpect sem encerramento. [app/core/tests/test_selo_smoke_processo.py:387](app/core/tests/test_selo_smoke_processo.py#L387) · [app/core/tests/smoke_feriado_chromium.js:18](app/core/tests/smoke_feriado_chromium.js#L18) · [app/core/tests/smoke_feriado_chromium.js:37](app/core/tests/smoke_feriado_chromium.js#L37) · [app/core/tests/smoke_processo.py:16](app/core/tests/smoke_processo.py#L16) · [app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:566](app/core/tests/test_smoke_clique_feriado_vira_trabalho.py#L566) · [app/core/tests/test_smoke_clique_ausencia_efeito.py:161](app/core/tests/test_smoke_clique_ausencia_efeito.py#L161) · [app/core/tests/test_smoke_feriado_chromium_encerramento.py:181](app/core/tests/test_smoke_feriado_chromium_encerramento.py#L181)
- O censo atual encontra dezenas de chamadas com executável resolvido fora da classe. São exemplos `grep`, Python/Django, `nice` e `bash`. A identidade dos seis alterados, o delta em `app/` fora de `tests/` e a mensagem do commit são [nao verificado]. O procedimento local documenta que `codex_ws/<hash>` é exportado por `git archive`, e esta cópia não tem os metadados Git. [app/core/tests/test_arvore_vermelha.py:61](app/core/tests/test_arvore_vermelha.py#L61) · [app/chamados/services/competencia_trancada.py:326](app/chamados/services/competencia_trancada.py#L326) · [app/folha/porta_export.py:1463](app/folha/porta_export.py#L1463) · [app/core/esteira_vigia.py:801](app/core/esteira_vigia.py#L801) · [.claude/skills/codex-e-agentes/SKILL.md:16](.claude/skills/codex-e-agentes/SKILL.md#L16)
- Dois contraexemplos deram `[]` no selo em memória. `subprocess.run('true && chromium --headless', shell=True)` é classificado pelo primeiro executável. `import_module('pexpect').spawn('chromium')` não chega à classificação porque o selo desconhece a origem do lançador. [app/core/tests/test_selo_smoke_processo.py:231](app/core/tests/test_selo_smoke_processo.py#L231) · [app/core/tests/test_selo_smoke_processo.py:310](app/core/tests/test_selo_smoke_processo.py#L310)
- Outro leitor dos smokes é o censo de portas, que usa o conteúdo textual para preencher a flag `smoke`. Alteração da flag contra a base fica [nao verificado]. [app/core/portas_da_tela.py:74](app/core/portas_da_tela.py#L74) · [app/core/portas_da_tela.py:123](app/core/portas_da_tela.py#L123)

## 04/12 13:07 · sessao 774f9e9a6828 · - · - · origem=Ronald (tmux)

Os 10 mutantes ligados a `SmokeProcessoTest` produziram falhas de assert sem erros em execução em memória. Os três restantes foram ligados aos testes de comportamento do encerramento pelo executor, com resultado informado pelo anexo raspado. [app/core/tests/smoke_feriado_chromium_mutantes.py:122] [nao verificado] [nao verificado]

| Mutante | Regra ou propriedade |
|---|---|
| `SEM_REFERENCIAS` | Reconhecer APIs de lançamento e seus apelidos. `app/core/tests/smoke_feriado_chromium_mutantes.py:25` |
| `SEM_PEXPECT_PTY` | Reconhecer as APIs de `pexpect` e `pty`. `app/core/tests/smoke_feriado_chromium_mutantes.py:29` |
| `SEM_GETATTR_DINAMICO` | Conservar a classificação do módulo em `getattr` com atributo dinâmico. `app/core/tests/smoke_feriado_chromium_mutantes.py:38` |
| `SEM_REEXPORTACOES` | Rastrear o lançador através de reexportações. `app/core/tests/smoke_feriado_chromium_mutantes.py:42` |
| `SEM_CENSO_AMPLO` | Incluir fontes mesmo sem `smoke` ou `tests` no caminho. `app/core/tests/smoke_feriado_chromium_mutantes.py:46` |
| `SEM_FILTRO_DE_COMANDO` | Filtrar pela classe do executável. `app/core/tests/smoke_feriado_chromium_mutantes.py:53` |
| `SEM_VARIAVEL_NOMEADA` | Resolver o comando vinculado a nome. `app/core/tests/smoke_feriado_chromium_mutantes.py:57` |
| `SEM_COMANDO_NAO_RESOLVIDO` | Acusar resolução estática incompleta. Os quatro testes selecionados falharam. `app/core/tests/smoke_feriado_chromium_mutantes.py:69` `app/core/tests/smoke_feriado_chromium_mutantes.py:143` |
| `PORTA_POR_NOME` | Exigir declaração no corpo da função. `app/core/tests/smoke_feriado_chromium_mutantes.py:74` |
| `LANCAMENTO_FORA` | Acusar lançamento injetado pela entrada do selo global. A injeção repete o espécime `getattr(..., 'Popen')` e substitui a fonte por uma lista manual. Verifica a integração sem representar regra independente. `app/core/tests/smoke_feriado_chromium_mutantes.py:85` `app/core/tests/test_selo_smoke_processo.py:448` |
| `SEM_ERRORTEXT` | Usar o `errorText` de navegação no veredito. `app/core/tests/smoke_feriado_chromium_mutantes.py:103` |
| `LE_FETCH_APOS_FIM` | Ignorar entrega Fetch posterior ao fim. `app/core/tests/smoke_feriado_chromium_mutantes.py:107` |
| `SEM_KILLPG` | Matar o grupo quando o neto mantém o stdout aberto. Substitui somente a função do teste de comportamento. `app/core/tests/smoke_feriado_chromium_mutantes.py:111` |

**Achado de cobertura.** Em execução independente, todos os 15 testes do selo continuaram verdes, com zero erros, depois de cada um destes enfraquecimentos isolados em memória. Dispensa da chamada `.start()`, dispensa da origem `threading.Timer` e aceitação de qualquer sinal no lugar de `SIGKILL`. A exigência `start_new_session=True` tem caso negativo, mas o `mut_c14` não inclui um mutante dedicado à sua omissão. [app/core/tests/test_selo_smoke_processo.py:265] [app/core/tests/test_selo_smoke_processo.py:283] [app/core/tests/test_selo_smoke_processo.py:293] [app/core/tests/test_selo_smoke_processo.py:296] [app/core/tests/test_selo_smoke_processo.py:551] [app/core/tests/smoke_feriado_chromium_mutantes.py:122] [nao verificado]

A cópia implementa um `Architecture Conformance Test`, termo do glossário que alerta para a distinção entre forma e significado. O nome declarado pelo commit e o diff contra a base ficam [nao verificado]. A cópia de leitura nasce de `git archive`. [app/docs/GLOSSARIO.md:15] [app/core/tests/test_selo_smoke_processo.py:310] [app/core/tests/test_selo_smoke_processo.py:624] [bin/codex_pergunta.sh:779] [nao verificado]

leis lidas: LEI-AKITA 5 e 8, L-123, verificação de obra e SUITE-ANTES-DO-OPUS. [CLAUDE.md:22] [CLAUDE.md:29] [CLAUDE.md:57] [app/docs/LEIS.md:144] [.claude/skills/cura-e-selos/SKILL.md:35] [.claude/skills/cura-e-selos/SKILL.md:44] [nao verificado]

## 04/12 13:06 · sessao 76bfb202b1d7 · - · - · origem=Ronald (tmux)

O selo acusa parâmetro, variável de ambiente, constante importada sem origem e f-string dinâmica quando reconhece a API lançadora. Confirmei os quatro casos em memória pelo próprio censo. As regressões ficam em `app/core/tests/test_selo_smoke_processo.py:493`, `app/core/tests/test_selo_smoke_processo.py:503`, `app/core/tests/test_selo_smoke_processo.py:519` e `app/core/tests/test_selo_smoke_processo.py:528`.

- `subprocess.run('$CHROMIUM_BIN', shell=True)` e `subprocess.run(['sh', '-c', 'chromium --headless'])` passam sem acusação. O selo classifica a primeira palavra ou o primeiro argumento, deixando a expansão e o comando do shell fora da análise. `app/core/tests/test_selo_smoke_processo.py:231–249`.
- `subprocess.run(['grep'], **{'executable': '/usr/bin/chromium'})` também passa sem acusação. A extração só reconhece `executable=` como argumento nomeado explícito. `app/core/tests/test_selo_smoke_processo.py:133–142`.
- A porta exige a docstring exata e busca `Popen` com sessão própria, `SIGKILL` de grupo e início do temporizador. Inserir `return` no callback antes de `killpg` passa sem acusação, pois o selo verifica presença sintática. Inserir `alarme.cancel()` logo após `start()` também passa. `app/core/tests/test_selo_smoke_processo.py:274–299`, `app/core/tests/smoke_processo.py:13–32`.
- A matriz de mutação não isola a exigência de sessão própria nem a de início do temporizador. `MUT_SEM_KILLPG` exercita o teste de execução do helper, enquanto `MUT_SELO_PORTA_POR_NOME` troca apenas o critério da docstring. `app/core/tests/smoke_feriado_chromium_mutantes.py:74–82`, `app/core/tests/smoke_feriado_chromium_mutantes.py:111–153`.

leis lidas: `CLAUDE.md:8–65`, `app/docs/LEIS.md:144`, `.claude/skills/cura-e-selos/SKILL.md:31–51`, `.claude/agents/verificador.md:7–15`.

## 04/12 12:59 · sessao 559fec130d7f · RAZAO-DA-SOBRA · verificador · origem=Code

RESUMO: bloqueia 3 | proximo: comprovar os contratos de c8/c9, identificar a falha esperada do GREEN e sanar a derivacao dos abertos por dia | onde: app/ponto/services/espelho.py:385

O bloqueio de `final_espelho_c10` **continua aberto**. A c12 comprovou as 15 quedas do `RED_base` e as 35 quedas dos **17 mutantes**. Restam três pontos: cobertura dos contratos de c8/c9, identificação da falha esperada do `GREEN_c11` e leitura dos abertos por dia a partir da apuração. `laudo.md:7` · `RED_base.log:5` · `mut.json:3–19` · `GREEN_c11.log:20` · `app/docs/PROMPTS.md:3225` · `app/ponto/services/espelho.py:381`

### 1. RED_base — 15 de 15 quedas pela asserção esperada

O recibo executou 12 testes e registrou 15 falhas, contando os subtestes. Cada traceback termina em `AssertionError` na asserção abaixo. São zero quedas por `ImportError`, `AttributeError` ou `TypeError`. A foto `59b24407` parte de `51d0eb9fd` e repõe nos 24 caminhos alterados o conteúdo ou a ausência da base `0d867ae71`, preservando os testes do HEAD. `RED_base.log:2–18` · `placar_red_c11.txt:1–16`

| Teste ou subteste | Quedas | Asserção que caiu | [nao verificado]
|---|---:|---|
| `test_RED_carimbo_txt_le_turnos_gravados_em_ambos_os_sentidos` | 1 | Travas de aprovação invertidas em relação ao gravado. `test_razao_sobra_c6_txt_sem_banco.py:59` |
| `test_RED_card_diario_le_o_espelho_com_zero_gravado_e_com_ft` | 2 | Card marca aberto com `publicado=False` e fechado com `publicado=True`. `test_espelho_app_aberto_publicado_sem_banco.py:64` | [nao verificado]
| `test_RED_justificativas_le_os_abertos_publicados_em_cada_mes` | 1 | Lista traz a entrada de dezembro no lugar da publicada em novembro. `test_espelho_app_aberto_publicado_sem_banco.py:101` | [nao verificado]
| `test_grava_so_o_turno_que_a_sobra_nao_cobre` | 1 | Gravou 2, esperado 1. `test_razao_sobra_fechamento.py:98` |
| `test_v3_cartao_da_celula_le_sobras_pela_porta` | 1 | O cartão acessa a chave crua `orfas`. `test_razao_sobra_porta_pdf.py:177` · `test_razao_sobra_porta_pdf.py:180` |
| `test_v3_coletor_pdf_le_ocorrencias_em_vez_das_horas_cruas` | 1 | O coletor do PDF acessa a chave crua `orfas` em dois pontos. `test_razao_sobra_porta_pdf.py:177` · `test_razao_sobra_porta_pdf.py:183` |
| `test_RED_classificador_por_hora_foi_aposentado` | 1 | A inspeção da árvore sintática encontra `classificar_orfas`. `test_razao_sobra_c11_sem_banco.py:671` |
| `test_RED_espelho_repassa_a_folha_o_mesmo_agora_de_montar_dias` | 1 | A folha recebe `None` no lugar do mesmo `agora`. `test_razao_sobra_c11_sem_banco.py:687` |
| `test_foto_antes_do_horizonte_com_impressao_vencida_sem_fato_novo` | 1 | Ata e impressão foram alteradas antes do horizonte, sem fato novo. `test_c7_razao_sobra_sem_banco.py:142` |
| `test_horizonte_invalida_a_impressao_v4_e_lavra_a_razao` | 1 | Lavrou 0 vezes, esperado 1 após o horizonte. `test_c7_razao_sobra_sem_banco.py:150` |
| `test_coletores_deixam_o_gravado_prevalecer` | 3 | A inspeção encontra derivação antecipada do total em `montar_dias`, `espelho_do_colab` e `_coletar_dados_espelho`, cada qual em seu subteste. `test_selo_turnos_abertos_gravados.py:88` |
| `test_so_o_escritor_deriva_o_total_mensal` | 1 | O escritor atribui `turnos_abertos` sem passar pelo juiz único. `test_selo_turnos_abertos_gravados.py:128` |

### 2. Mutantes e cobertura das curas

Conferi os 17 commits dos recibos contra o HEAD. Os diffs correspondem às substituições de `mut.json`, inclusive a volta literal do cadastro de c10. O total correto é **17**, com **35 `AssertionError`** nos testes nomeados. Os cinco `REC_*` são rodadas adicionais e somam oito falhas pela asserção esperada. `mut.json:3–19` · `placar_red_c11.txt:17–30` · `MUT_pendente_tela_impressao_antiga.log:2–3` [nao verificado]

| Recibo `MUT_*.log` | Falhas | Alteração conferida e asserção que a matou |
|---|---:|---|
| `MUT_export_le_online` | 1 | Export ignora o mapa gravado. O teste do TXT vê as travas invertidas. `app/folha/export.py:934` · `test_razao_sobra_c6_txt_sem_banco.py:59` |
| `MUT_views_sem_gravados` | 1 | View deixa de passar o mapa ao export. Cai a mesma asserção do TXT. `app/folha/views.py:222` · `test_razao_sobra_c6_txt_sem_banco.py:59` |
| `MUT_cartao_zero_ignorado` | 1 | Zero deixa de limpar as datas candidatas. O PDF mantém um dia em aberto. `app/relatorios/cartao_pela_celula.py:354` · `test_razao_sobra_c11_sem_banco.py:248` |
| `MUT_cartao_sem_fe_perde_gravados` | 2 | Sem rubricas online, perde o total gravado. Tela e PDF devolvem 1 nos cenários de 0 e 3. `app/relatorios/cartao_pela_celula.py:65` · `test_razao_sobra_c11_sem_banco.py:244` |
| `MUT_calendario_sem_abertos` | 1 | Calendário descarta a lista publicada. A FT chega à palavra do dia com `em_aberto=False`. `app/colaboradores/services/calendario.py:586` · `test_razao_sobra_c11_sem_banco.py:310` |
| `MUT_espelho_zero_nao_limpa` | 3 | Zero deixa de vetar as marcações do dia. Caem tela, PDF e o cenário sem rubricas online. `app/ponto/services/espelho.py:1336` · `test_razao_sobra_c11_sem_banco.py:386` · `test_razao_sobra_c11_sem_banco.py:248` |
| `MUT_montador_ignora_grade_viva` | 6 | Some a sobra da grade quando falta foto. Caem o veto no escritor e nos leitores, o vínculo por PK, a recuperação após remapeamento, os dois formatos de ata e a marcação de órfã no PDF. `app/escala/services/leitor_celula.py:267` · `test_razao_sobra_c11_sem_banco.py:421` · `:755` · `:651` · `:461` · `:449` |
| `MUT_cartao_total_do_online` | 6 | O total online `2` substitui o gravado `0` ou `3`. Caem os seis subtestes de cartão, tela e PDF, pela linha aberta ou pelo total. `app/relatorios/cartao_pela_celula.py:67` · `test_razao_sobra_c11_sem_banco.py:386` · `:390` |
| `MUT_cartao_descarta_total_sem_rubricas_online` | 2 | A falta de rubricas descarta o gravado. Tela e PDF devolvem `(1, 1)` para gravado `0` e `3`. `app/relatorios/cartao_pela_celula.py:348` · `test_razao_sobra_c11_sem_banco.py:244` |
| `MUT_pdf_total_so_das_linhas` | 3 | PDF reconta as linhas impressas. Devolve 1 onde o resumo publicado pede 2 ou o gravado pede 3. `app/relatorios/pdf_espelho.py:522` · `test_razao_sobra_c11_sem_banco.py:264` · `:390` · `:244` |
| `MUT_pdf_datas_sem_recorte` | 2 | Datas de turno aberto e de furo entram sem linha impressa. Os dois testes acusam a data extra. `app/relatorios/pdf_espelho.py:526` · `test_razao_sobra_c11_sem_banco.py:265` · `:288` |
| `MUT_api_card_le_geometria` | 2 | Card volta à geometria. Os dois subtestes acusam a inversão do publicado. `app/api/views.py:1393` · `test_espelho_app_aberto_publicado_sem_banco.py:64` |
| `MUT_api_kpi_reconta_periodos` | 1 | API reconta `periodos + periodos_ft`. O KPI devolve 1 com publicação zero. `app/api/views.py:1442` · `test_espelho_app_aberto_publicado_sem_banco.py:63` |
| `MUT_api_justificativas_so_mes_atual` | 1 | A janela começa no mês atual. A entrada publicada no mês anterior some. `app/api/views.py:2023` · `test_espelho_app_aberto_publicado_sem_banco.py:101` |
| `MUT_calendario_nao_repassa_carga` | 1 | A grade deixa de receber a carga da janela. A chamada registrada mantém o instante e perde `carga`. `app/colaboradores/services/calendario.py:354` · `test_razao_sobra_c11_sem_banco.py:56` |
| `MUT_carga_sem_vespera` | 1 | A carga perde a véspera. A consulta começa em 08/11, esperado 07/11. `app/ponto/turnos.py:3069` · `test_razao_sobra_c11_sem_banco.py:90` |
| `MUT_pendente_tela_impressao_antiga` | 1 | O cadastro volta a apontar para uma expressão removida. O teste acusa a referência obsoleta. É a regra estrutural de c10. `app/core/juizes.py:911` · `app/core/tests/test_contract_juiz_tela.py:34–38` |

**BLOQUEIA 1 — contratos de c8/c9 sem mutante comprovado.**

- **c7.** Há mutante morto para card da API, recorte das datas do PDF e preservação do total publicado. O C15 exige o total gravado mesmo quando a sobra veta o aviso da linha. `app/api/views.py:1399` · `app/relatorios/pdf_espelho.py:522–527` · `app/ponto/tests/test_razao_sobra_leitores.py:187–201`
- **c8.** Há prova para justificativas entre meses, recorte do PDF e consumo da lista pelo calendário. `REC_calendario` também restaura a chamada anterior e cai na asserção da FT. A retirada isolada da chamada ao publicador comum `_publicar_abertos_apurados` e da leitura do zero gravado no ramo `somente_abertos` do calendário segue **[nao verificado]**. O teste da FT força `competencia_do_periodo` a devolver `None`, então a queda dele não prova esse ramo com fechamento. `mut.json:7–18` · `REC_calendario.log:5` · `app/ponto/services/espelho.py:400–412` · `app/ponto/services/espelho.py:647` · `app/relatorios/cartao_pela_celula.py:319–322` · `app/ponto/tests/test_razao_sobra_c11_sem_banco.py:290–311`
- **c9.** A volta ajustou testes. `MUT_api_card_le_geometria` comprova a regra funcional do card no teste sem banco. A morte dos próprios contratos ajustados em c9 para `api_espelho_v2 → _espelho_do_mes → espelho_do_colab` e `montar_dias → _publicar_abertos_apurados → juiz` segue **[nao verificado]**. `MUT_api_card_le_geometria.log:7` · `app/api/tests/test_r4_par6_app_le_a_tela.py:62–70` · `app/ponto/tests/test_impar_em_aberto.py:87–101`
- **c10.** Coberta. `REC_cadastro` e `MUT_pendente_tela_impressao_antiga` restauram a âncora antiga e caem no contrato de que a impressão cadastrada deve existir no código. `REC_cadastro.log:5` · `MUT_pendente_tela_impressao_antiga.log:7` · `app/core/juizes.py:911` · `app/core/tests/test_contract_juiz_tela.py:34–38`

### 3. GREEN_c11

**BLOQUEIA 2 — identidade e causa da falha esperada.** O recibo do HEAD registra 470 testes, `rc=0` e um `expected failure` anônimo. O candidato no código é `test_RED_c7_borda_20_21_com_troca_6x1_para_12x36`, um `@expectedFailure` preexistente de `FERIADO-L097-MOTOR`. Ele cobra a atribuição das horas e da dobra do feriado na fronteira entre as competências 11 e 12, quando a escala muda de 6x1 para 12x36. É uma falha esperada documentada. Que seja o `x` desta execução e que tenha caído na asserção de rubricas segue **[nao verificado]**. `GREEN_c11.log:2–3` · `GREEN_c11.log:18–27` · `app/ponto/tests/test_feriado_um_juiz.py:1090–1107` · `app/docs/RELATO.md:16032`

### 4. Leitores no HEAD

**BLOQUEIA 3 — marcações por dia ainda derivadas.** O fechamento conta `periodos + periodos_ft` pelo juiz e persiste o inteiro `FechamentoMensal.turnos_abertos`. Para a competência com registro, o cartão lê esse inteiro, a tela o aplica, o PDF o copia da tela e a API lê o mesmo resumo. Para janela livre ou sem registro, a tela soma os abertos apurados na janela. `app/ponto/services/fechamento.py:1152–1158` · `app/ponto/services/fechamento.py:1308` · `app/ponto/models.py:432` · `app/relatorios/cartao_pela_celula.py:50–67` · `app/relatorios/cartao_pela_celula.py:348–350` · `app/ponto/services/espelho.py:1332–1344` · `app/relatorios/pdf_espelho.py:522` · `app/api/views.py:1442`

As **datas e entradas** vêm de uma nova apuração pelo mesmo juiz. O zero gravado limpa as marcações da competência. Com gravado positivo, a tela mantém as entradas apuradas e o PDF e a API as consomem. O calendário também chama `autoridade_do_periodo` pela porta do espelho e usa o gravado como veto quando é zero. O próprio C15 cobra um cenário com **total gravado 1 e aviso diário ausente**. A ocorrência dessa divergência em produção segue **[nao verificado]**. `app/ponto/services/espelho.py:381–412` · `app/ponto/services/espelho.py:1336–1344` · `app/relatorios/pdf_espelho.py:497–502` · `app/api/views.py:1393–1400` · `app/api/views.py:2026–2035` · `app/colaboradores/services/calendario.py:580–586` · `app/relatorios/cartao_pela_celula.py:319–322` · `app/relatorios/cartao_pela_celula.py:354–355` · `app/ponto/tests/test_razao_sobra_leitores.py:187–201`

Há ainda uma contagem independente na tela **Extrato parcial**. Ela monta pares de batidas e conta os pares sem saída para exibir `turnos_abertos`. Esse caminho já existe na base. `app/relatorios/urls.py:18` · `app/relatorios/views.py:574–580` · `app/relatorios/views.py:598` · `app/templates/relatorios/extrato_parcial.html:79–80`

## 04/12 12:59 · sessao d3bca49a10cf · SUITE-POR-IMPACTO · construtor · origem=Code

A cura c11 está na cópia. `classe_inteira` encaminha à INTEIRA arquivos do app que não são Python quando o mapa aponta um leitor exato ou curinga. O teste reproduz a retirada da entrada da quarentena citada no laudo. O mapa agora registra `F *` para `call_command`, rejeita `impacto-v5` e gera `concurrency = multiprocessing,thread`. [Seleção](/home/ronald/wt-codex-suite-por-impacto-075316/bin/suite_impacto.py:119) · [Quarentena](/home/ronald/wt-codex-suite-por-impacto-075316/bin/tests/test_suite_impacto.py:401) · [Mapa](/home/ronald/wt-codex-suite-por-impacto-075316/bin/suite_impacto_mapa.py:257) · [Coverage](/home/ronald/wt-codex-suite-por-impacto-075316/bin/suite_impacto_mapa.py:465) [nao verificado]

**RED-CERTO local.** Oito casos falharam no HEAD `889706b69c5eca22909ee81953637c1ba7f1c9ee`. Com a cura, os 63 testes do selo passaram pela raiz da cópia. [r.md](/home/ronald/wt-codex-suite-por-impacto-075316/bin/r.md:13)

- Apagar a classificação nova e restaurar a continuação antiga fez seis testes voltarem a receber recorte, incluindo a quarentena. [r.md](/home/ronald/wt-codex-suite-por-impacto-075316/bin/r.md:17) [nao verificado]
- Retirar `call_command` da emissão de `F *` voltou a dispensar o manual. Remover `,thread` fez o teste do rc falhar. Voltar para `impacto-v5` fez o seletor aceitar o mapa antigo. Os três mutantes deram `rc=1`. [r.md](/home/ronald/wt-codex-suite-por-impacto-075316/bin/r.md:18) [nao verificado]
- Apagar a linha `LEI-AKITA` da mensagem proposta fez a checagem local de formato falhar. A mensagem completa cita o c5. [r.md](/home/ronald/wt-codex-suite-por-impacto-075316/bin/r.md:9) · [Mensagem do commit](/home/ronald/wt-codex-suite-por-impacto-075316/bin/msg_commit.c11:10) [nao verificado]

**Bloqueia 1.** O commit c11 ficou pendente pela restrição do brief e pelo diretório Git fora das raízes graváveis. A suíte inteira e a certificação ficam com a sessão [nao verificado]. O item `mapa.tsv` sem escritor está registrado na fila. [Pendência](/home/ronald/wt-codex-suite-por-impacto-075316/bin/r.md:24) · [Fila](/home/ronald/wt-codex-suite-por-impacto-075316/bin/r.md:26) [nao verificado]

## 04/12 12:59 · sessao 66e0c800c19b · DIA-DA-BATIDA-JUIZ-UNICO · construtor · origem=Code

A pré-marcação sem marcos agora expira o estado aberto quando a volta da pausa ultrapassa **26h desde a entrada**. O fechamento usa o mesmo teto, e as guardas de 3h e 14h continuam no pareador. [app/ponto/turnos.py:402](/home/ronald/wt-codex-dia-da-batida-juiz-unico-035615/app/ponto/turnos.py:402)

O RED falhou na base e passou com a cura em memória. A entrada das 08h ficou no mesmo dia com e sem a entrada remota, e o par de 24h10 ficou no dia da entrada. O mutante removeu a expiração e tornou o carimbo incondicional após as guardas de 3h e 14h. As duas falhas voltaram. [app/r.md:38](/home/ronald/wt-codex-dia-da-batida-juiz-unico-035615/app/r.md:38) [nao verificado]

A execução dos dois módulos Django parou na importação de `django.core`. A suíte e a certificação seguem [nao verificado]. A entrega ficou no diff da cópia, sem commit, conforme a proibição do brief. [app/r.md:58](/home/ronald/wt-codex-dia-da-batida-juiz-unico-035615/app/r.md:58) · [app/r.md:9](/home/ronald/wt-codex-dia-da-batida-juiz-unico-035615/app/r.md:9) [nao verificado]

## 04/12 12:53 · sessao ff25e19c1207 · TELA-LINK-CALENDARIO · construtor · origem=Code

A cura da c4 está na cópia. A execução dos labels Django e o commit seguem bloqueados. O [r.md](/home/ronald/wt-codex-tela-link-calendario-103109/app/r.md:1) registra os resultados, os mutantes e a mensagem de commit com `LEI-AKITA` e `Co-Authored-By`. [nao verificado]

- A tag trata caminho ausente como origem ausente. O leitor trata método ausente como ausência de envelope, e `destino_volta` continua decidindo o destino padrão. [nav_extras.py:52](/home/ronald/wt-codex-tela-link-calendario-103109/app/core/templatetags/nav_extras.py:52), [respostas.py:37](/home/ronald/wt-codex-tela-link-calendario-103109/app/core/respostas.py:37)
- O selo do retrato usa o mesmo colaborador e request do include e mantém a comparação byte a byte. Nas duas cascas, o drawer abre o mesmo painel com `window.abrirDrawer(nome, urlPainel, 1100)`. [test_retrato_no_drawer.py:160](/home/ronald/wt-codex-tela-link-calendario-103109/app/colaboradores/tests/test_retrato_no_drawer.py:160), [_drawer_generico.html:95](/home/ronald/wt-codex-tela-link-calendario-103109/app/templates/core/_drawer_generico.html:95)
- Em Turnos em Aberto, `next_para` publica a URL no painel lateral. O abridor verifica se a URL existe e substitui apenas o ID no caminho. [turnos_abertos.html:115](/home/ronald/wt-codex-tela-link-calendario-103109/app/templates/ponto/turnos_abertos.html:115)

**Verificação local.** Drawer em memória `Ran 7, OK`. Recorte estático de core `Ran 10, OK`. Forma JS do ponto `Ran 2, OK`. Os dois novos testes de core deram `Ran 2, OK` na sonda Python. Retirar a guarda de `get_full_path` ou voltar a ler `request.method` diretamente reproduziu o `AttributeError` correspondente. No JS, retirar `!molde` reproduziu a falha com URL ausente. [r.md:10](/home/ronald/wt-codex-tela-link-calendario-103109/app/r.md:10) [nao verificado]

**Bloqueios.** A execução dos labels parou antes de `Ran` por falta de `django.core`. O render Django, o ORM e o mapa em Chromium seguem [nao verificado]. O commit está pendente porque o diretório Git da wt fica fora das raízes graváveis. [manage.py:11](/home/ronald/wt-codex-tela-link-calendario-103109/app/manage.py:11), [r.md:39](/home/ronald/wt-codex-tela-link-calendario-103109/app/r.md:39) [nao verificado]

## 04/12 12:48 · sessao 4207594db168 · RAZAO-DA-SOBRA · verificador · origem=Code

RESUMO: bloqueia 1 | proximo: completar a prova de pista do RED-CERTO | onde: placar_red_c11.txt:30

**O bloqueio do `final_espelho_c10` segue aberto.** O anexo registra 15 falhas e zero erros no `RED_base`, um `expected failure` sem identificação no `GREEN_c11` e **17** recibos `MUT_`, todos com falha e zero erros. O 18º mutante, os diffs aplicados e os tracebacks das asserções estão [nao verificado]. O aceite exige a falha pela asserção esperada e a morte do mutante que retira a regra. `placar_red_c11.txt:1`, `placar_red_c11.txt:30`, `placar_red_c11.txt:31`, `placar_red_c11.txt:83`, `app/docs/PROMPTS.md:3225`

## 1. As 15 quedas do `RED_base`

As 15 entradas são `FAIL`, com `erros=0`. O placar sustenta a classificação como falhas de asserção, sem `ImportError`, `AttributeError` ou `TypeError` reportados como erros. A tabela identifica o que cada teste cobra no código. Qual asserção disparou em cada execução está [nao verificado]. `placar_red_c11.txt:1`, `placar_red_c11.txt:2`, `placar_red_c11.txt:16` [nao verificado]

| Linha do placar | Asserção conferida na cópia |
|---|---|
| 2 | TXT: gravado zero libera o carimbo mesmo com aberto online, e gravado positivo mantém a trava mesmo com online zero. `app/ponto/tests/test_razao_sobra_c6_txt_sem_banco.py:17`, `app/ponto/tests/test_razao_sobra_c6_txt_sem_banco.py:59` |
| 3 | API, `publicado=False`: KPI zero e card fechado mesmo com a geometria indicando aberto. `app/api/tests/test_espelho_app_aberto_publicado_sem_banco.py:52`, `app/api/tests/test_espelho_app_aberto_publicado_sem_banco.py:63` |
| 4 | API, `publicado=True`: KPI um e card aberto por FT publicada mesmo com a geometria indicando fechado. `app/api/tests/test_espelho_app_aberto_publicado_sem_banco.py:55`, `app/api/tests/test_espelho_app_aberto_publicado_sem_banco.py:64` |
| 5 | Justificativas: a janela móvel devolve a FT publicada no mês anterior e exclui as demais entradas da fixture. `app/api/tests/test_espelho_app_aberto_publicado_sem_banco.py:75`, `app/api/tests/test_espelho_app_aberto_publicado_sem_banco.py:101` |
| 6 | Escritor: entre períodos normais e FT, grava apenas o aberto que a sobra vinculada deixa passar. `app/ponto/tests/test_razao_sobra_fechamento.py:94`, `app/ponto/tests/test_razao_sobra_fechamento.py:98` |
| 7 | Cartão: o selo AST exige ausência de acesso direto às chaves de sobra da ata. `app/ponto/tests/test_razao_sobra_porta_pdf.py:177`, `app/ponto/tests/test_razao_sobra_porta_pdf.py:179` |
| 8 | PDF: o mesmo selo cobre o coletor e seus auxiliares. `app/ponto/tests/test_razao_sobra_porta_pdf.py:155`, `app/ponto/tests/test_razao_sobra_porta_pdf.py:182` |
| 9 | Classificador por hora: o selo AST exige a retirada de `classificar_orfas`. `app/ponto/tests/test_razao_sobra_c11_sem_banco.py:671` |
| 10 | Espelho: `montar_dias` e `folha_manda` recebem a mesma instância de `agora`. `app/ponto/tests/test_razao_sobra_c11_sem_banco.py:683`, `app/ponto/tests/test_razao_sobra_c11_sem_banco.py:687` |
| 11 | Antes do horizonte: preserva foto e impressão vencida sem fato novo e sem gravar outra ata. `app/ponto/tests/test_c7_razao_sobra_sem_banco.py:138`, `app/ponto/tests/test_c7_razao_sobra_sem_banco.py:146` |
| 12 | No horizonte: troca para a v5, invalida a impressão anterior e grava a razão da sobra. `app/ponto/tests/test_c7_razao_sobra_sem_banco.py:148`, `app/ponto/tests/test_c7_razao_sobra_sem_banco.py:155` |
| 13 | `montar_dias`: o selo AST barra atribuição própria do total mensal. `app/ponto/tests/test_selo_turnos_abertos_gravados.py:25`, `app/ponto/tests/test_selo_turnos_abertos_gravados.py:88` |
| 14 | `espelho_do_colab`: o selo permite a soma quando a folha já foi consultada e o total segue ausente. `app/ponto/tests/test_selo_turnos_abertos_gravados.py:76`, `app/ponto/tests/test_selo_turnos_abertos_gravados.py:88` |
| 15 | `_coletar_dados_espelho`: o selo barra a escrita direta do total apurado no coletor. `app/ponto/tests/test_selo_turnos_abertos_gravados.py:26`, `app/ponto/tests/test_selo_turnos_abertos_gravados.py:88` |
| 16 | Escritor único: uma atribuição pelo juiz e uso do mesmo valor na retenção e no `update`, com checagem dos leitores enumerados. `app/ponto/tests/test_selo_turnos_abertos_gravados.py:98`, `app/ponto/tests/test_selo_turnos_abertos_gravados.py:113`, `app/ponto/tests/test_selo_turnos_abertos_gravados.py:128` |

## 2. Mutações das curas

| Volta | Cobertura que o placar sustenta |
|---|---|
| `espelho_c7` | `MUT_api_card_le_geometria` e `MUT_api_kpi_reconta_periodos` trocam a fonte do card ou do KPI. `MUT_pdf_datas_sem_recorte` e `MUT_pdf_total_so_das_linhas` trocam o universo das datas ou da contagem de turnos. São mudanças de regra observáveis nos asserts. `placar_red_c11.txt:63`, `placar_red_c11.txt:67`, `placar_red_c11.txt:70`, `placar_red_c11.txt:73`, `app/api/tests/test_espelho_app_aberto_publicado_sem_banco.py:63`, `app/ponto/tests/test_razao_sobra_c11_sem_banco.py:264` |
| `espelho_c8` | `MUT_api_justificativas_so_mes_atual` perde a FT da virada do mês. `MUT_calendario_sem_abertos` perde a FT na publicação do calendário. **Ficou sem morte demonstrada o ramo que lê o zero gravado para vetar abertos no calendário em modo competência.** A fixture do teste que matou o mutante fixa `competencia_do_periodo` em `None`, fora desse ramo. `placar_red_c11.txt:40`, `placar_red_c11.txt:75`, `app/relatorios/cartao_pela_celula.py:321`, `app/relatorios/cartao_pela_celula.py:354`, `app/chamados/tests/e3_lu3_apoio.py:57` |
| `espelho_c9` | A volta ajustou testes e dublês ao contrato publicado. As mortes do card da API aparecem em outro módulo. Nenhum `FAIL` listado é dos testes ajustados na c9. A execução deles no verde está [nao verificado]. `app/api/tests/test_r4_par6_app_le_a_tela.py:67`, `app/ponto/tests/test_feriado_l097_c11.py:229`, `placar_red_c11.txt:70`, `placar_red_c11.txt:82` |
| `espelho_c10` | `MUT_pendente_tela_impressao_antiga` derruba o contrato de `PENDENTES` ao restaurar a impressão obsoleta. A morte valida o cadastro. A regra de contagem de turnos é exercitada pelos outros mutantes. `placar_red_c11.txt:81`, `app/core/tests/test_contract_juiz_tela.py:34`, `app/core/juizes.py:911`, `placar_red_c11.txt:53` |

O montador comum tem prova de regra além do selo estrutural. `MUT_montador_ignora_grade_viva` derruba o cenário que exige o mesmo veto na gravação, na tela, no PDF e no calendário quando falta foto. `placar_red_c11.txt:17`, `placar_red_c11.txt:46`, `app/escala/services/leitor_celula.py:258`, `app/ponto/tests/test_razao_sobra_c11_sem_banco.py:421`

## 3. `expected failure` do `GREEN_c11`

O candidato é `FeriadoUmJuizParticaoTest.test_RED_c7_borda_20_21_com_troca_6x1_para_12x36`, o único `@expectedFailure` explícito nos arquivos de teste alterados entre a base e o HEAD. A marcação já existia na base, tem dono em `FERIADO-L097-MOTOR` e cobra a partição das horas na virada 20/21 com troca de escala. A marcação é justificada no código. A identidade e a exceção real do caso contado no `GREEN_c11` estão [nao verificado]. `0d867ae71:app/ponto/tests/test_feriado_um_juiz.py:1087`, `app/ponto/tests/test_feriado_um_juiz.py:1090`, `app/ponto/tests/test_feriado_um_juiz.py:1106`, `app/docs/RELATO.md:16032`, `placar_red_c11.txt:30`

## 4. Leitores que ainda derivam

- **Total mensal do espelho, cartão, PDF e KPI da API.** O escritor grava a contagem do juiz sobre `periodos + periodos_ft`. Com fechamento na janela da competência, o cartão lê esse total, inclusive zero e mesmo sem rubricas online. A tela o aplica, e PDF e KPI o herdam. Sem total gravado aplicável, a tela soma os abertos por dia. `app/ponto/services/fechamento.py:1152`, `app/ponto/services/fechamento.py:1308`, `app/relatorios/cartao_pela_celula.py:50`, `app/relatorios/cartao_pela_celula.py:348`, `app/ponto/services/espelho.py:1332`, `app/ponto/services/espelho.py:1342`, `app/relatorios/pdf_espelho.py:522`, `app/api/views.py:1442`
- **Datas e entradas por dia.** O espelho reapura pelo juiz comum. Zero gravado limpa as entradas na competência. Com gravado positivo, as datas e entradas continuam vindo da apuração. PDF, cards e justificativas da API herdam essa publicação. A própria fixture C15 aceita total gravado de um com a linha diária sem aviso. `app/ponto/services/espelho.py:381`, `app/ponto/services/espelho.py:1336`, `app/relatorios/pdf_espelho.py:525`, `app/relatorios/pdf_espelho.py:541`, `app/api/views.py:1393`, `app/api/views.py:2026`, `app/ponto/tests/test_razao_sobra_leitores.py:187`, `app/ponto/tests/test_razao_sobra_leitores.py:200`
- **Calendário.** A palavra do dia vem de `resumo_abertos_do_periodo`, que reapura os períodos pelo mesmo juiz. Na janela exata da competência, o gravado entra como veto quando vale zero. O rodapé **Abertos** conta dias com status D4 `aberto`, que também inclui dia ainda em andamento. `app/colaboradores/services/calendario.py:580`, `app/ponto/services/espelho.py:400`, `app/relatorios/cartao_pela_celula.py:321`, `app/relatorios/cartao_pela_celula.py:354`, `app/colaboradores/services/calendario.py:799`, `app/templates/colaboradores/partials/_calendario_grade.html:191`
- **Extrato parcial, tela e CSV.** Há um leitor com contagem própria. Ele remonta pares e soma os que ficaram sem saída, inclusive quando se pede um mês passado. Essa linha já existia na base e usa uma fonte diferente do fechamento gravado. `0d867ae71:app/relatorios/views.py:580`, `app/relatorios/views.py:513`, `app/relatorios/views.py:574`, `app/relatorios/views.py:598`, `app/relatorios/views.py:632`

## 04/12 12:48 · sessao 83ddd288a1e8 · DIA-DA-BATIDA-JUIZ-UNICO · leitura · origem=Code

RESUMO: bloqueia 1 | proximo: corrigir a pré-marcação e provar a estabilidade da guarda antes de limitar a carga | onde: app/ponto/turnos.py:1295

Os dois mecanismos já existiam no pareador da base `2882df2e0`. A obra fez a consulta `[D,D]` passar a enxergar seus efeitos remotos ao trocar a carga com pad pelo histórico apurável e aplicar o recorte depois do julgamento. A lei escrita decide onde curar e como expirar a pausa. A regra para interromper a propagação da véspera e um limite fixo de carga ainda precisam de prova. `2882df2e0:app/ponto/turnos.py:392` · `2882df2e0:app/ponto/turnos.py:1295` · `2882df2e0:app/ponto/turnos.py:1868` · `app/ponto/turnos.py:3002` · `app/ponto/turnos.py:3060`

### 1. O que já está escrito

| Fonte | O que decide |
|---|---|
| **“Espúria fica onde apareceu”**, LEI-AKITA 4 e corte PDF-SEM-REGRA-PRÓPRIA, L-038 | **Responde** para a marca que nenhum turno reclama. Ela aparece no dia civil e PDF e espelho leem o mesmo juiz. **Não responde** qual saída sem entrada a véspera pode reclamar, porque a regra começa depois dessa decisão. O texto da base inclui “órfã” na condição **nenhum turno reclama**. `CLAUDE.md:19` · `app/docs/CORTES.md:335` · `app/docs/LEIS.md:86` · `2882df2e0:app/ponto/turnos.py:2971` |
| **L-085 e O195** | **Respondem** que a jornada pertence ao dia de início e que uma `S` sem entrada pode pertencer à véspera se couber no envelope. **Não respondem** se uma atribuição anterior, feita pela própria guarda, vale como prova de fim de jornada no dia seguinte. O selo O195 cobre tanto a órfã que migra quanto a que fica no próprio dia quando a véspera tem um par fechado. `app/docs/LEIS.md:117` · `app/ponto/turnos.py:281` · `app/ponto/turnos.py:1263` · `app/ponto/tests/test_o195_dia_do_turno_por_envelope.py:113` · `app/ponto/tests/test_o195_dia_do_turno_por_envelope.py:149` |
| **Célula soberana e irretroatividade, L-020** | **Respondem** quais marcos usar quando há célula. Vale o DNA daquele dia, com a exceção formal e rastreada para passado errado por cadastro. **Não respondem** os dois casos da sonda porque `CelulaDia` guarda o previsto e os casos vieram sem células. `app/docs/LEIS.md:71` · `CLAUDE.md:125` · `app/escala/models.py:1109` · `app/escala/models.py:1646` · `app/escala/models.py:1682` · `logs/DIA-DA-BATIDA-JUIZ-UNICO/f10/r_wt_app.md:7` |
| **LÁPIDES, GLOSSÁRIO e PLANO-PADRÕES** | **Não respondem** a guarda nem o tamanho da carga. A Lápide 19 remete ao teto temporal e a 64 registra a origem da célula e da lâmpada. O Glossário e o Plano identificam a fonte única e o juiz único. A L-125 do Plano trata do fechamento de **chamados** de cluster por lastro. `app/docs/LAPIDES.md:244` · `app/docs/LAPIDES.md:710` · `app/docs/GLOSSARIO.md:11` · `app/docs/PLANO-PADROES.md:53` · `app/docs/PLANO-PADROES.md:79` |
| **L-073, teto temporal** | **Responde** que a pausa tem de caber no envelope da jornada que começou, por comparação de instantes ou fato encerrado. Virar a data, sozinho, é insuficiente. **Não responde** o tamanho da carga porque o teto vale para a jornada sob julgamento. `app/docs/LEIS.md:100` · `app/ponto/turnos.py:1328` |
| **Contrato F2 e selo de estabilidade** | **Respondem** que a mesma PK tem o mesmo dia em toda janela que a contém e que a cura é no juiz. O brief exige preservar a regra de pareamento. O selo compara consulta unitária, casca e lote, exige que o par sem marcos de **24h10** fique no dia da entrada e fixa a última `S` da série curta em `D`, com um par fechado inicial. **Não responde** qual é o alcance máximo do histórico porque varia a janela sobre o mesmo conjunto de marcas, sem retirar uma marca remota. `logs/DIA-DA-BATIDA-JUIZ-UNICO/brief_f2.md:11` · `logs/DIA-DA-BATIDA-JUIZ-UNICO/brief_f2.md:22` · `app/ponto/tests/test_dia_das_batidas_estavel_na_janela.py:51` · `app/ponto/tests/test_dia_das_batidas_estavel_na_janela.py:61` · `app/ponto/tests/test_dia_das_batidas_estavel_na_janela.py:66` |

### 2. O que a base fazia

Executei `parear_turnos` dos dois hashes em memória com as marcas sintéticas. A 30, 366 e 1.000 dias, ambos deram `D` com a `S 18h` remota e `D−1` sem ela para a órfã-alvo. No caso sem marcos, ambos atribuíram a `E 08h` a `D0` com a entrada remota e a `D` sem ela. Os dois ramos são idênticos entre os hashes. `2882df2e0:app/ponto/turnos.py:392` · `2882df2e0:app/ponto/turnos.py:1295` · `2882df2e0:app/ponto/turnos.py:1447` · `app/ponto/turnos.py:392` · `app/ponto/turnos.py:1295` · `app/ponto/turnos.py:1447`

Na **consulta pública `[D,D]` da base**, `D0` ficava fora da carga nos dois casos. Na série de órfãs, o pareador com pad punha a `S` em `D−1`, o recorte descartava esse turno e o mapa retornava `D` pela data civil da PK sem reclamante no recorte. No caso sem marcos, chegavam ao pareador a órfã das 07h e o par 08h–16h. Uma janela larga podia incluir `D0` e expor os mesmos mecanismos. `2882df2e0:app/ponto/turnos.py:1868` · `2882df2e0:app/ponto/turnos.py:1985` · `2882df2e0:app/ponto/turnos.py:2005` · `2882df2e0:app/ponto/turnos.py:2996` · `2882df2e0:app/ponto/turnos.py:3034`

### 3. Cura na origem e limite da carga

- **Pré-marcação sem marcos — decidido pela L-073.** Vincular `aberto` ao instante da entrada que abriu a jornada e expirar esse estado antes de carimbar `S/E` como pausa fora do envelope. Para o caso sem marcos, o teto externo já usado no fechamento é **26h**. As **3h** entre ida e volta e as **14h** da volta à saída posterior são guardas distintas da pausa. Um reset à meia-noite ou um teto geral de 14h contrariaria o caso selado de 24h10. `app/ponto/turnos.py:382` · `app/ponto/turnos.py:392` · `app/ponto/turnos.py:1328` · `app/ponto/turnos.py:1423` · `app/ponto/tests/test_dia_das_batidas_estavel_na_janela.py:61`
- **Guarda da véspera — a correção precisa quebrar a dependência do `data_turno` que a própria guarda inferiu.** Testei em memória excluir `entrada is None` da guarda. Isso elimina a cadeia da sonda, mas muda a última `S` do selo curto de `D` para `D−1`. Também deixa uma cadeia com pares fechados. No mesmo vínculo 19h–07h, pares diários `E 05h/S 06h` continuam mudando de `D−1` para `D` quando se acrescenta um par `E 16h/S 18h` em `D0`, às três distâncias. A guarda precisa de evidência de fim de jornada independente da atribuição que ela está decidindo. As leis citadas não escolhem esse predicado porque regem a atribuição e a autoridade, sem definir a evidência que interrompe essa recorrência. `app/ponto/turnos.py:293` · `app/ponto/turnos.py:1253` · `app/ponto/turnos.py:1295` · `app/ponto/tests/test_dia_das_batidas_estavel_na_janela.py:66`
- **Carga — nenhum `janela_com_pad + N` fixo está demonstrado.** O pad atual é `[ini−2, fim+1]`. O teto de 26h limita a duração de uma jornada sem marcos, e a recorrência entre jornadas pode atravessar qualquer quantidade de dias. A carga ainda precisa preservar o fato de haver batida posterior que confirma pausa sem volta e, no salvamento, os dias que mudam entre as versões. A etapa que cabe agora é provar a guarda no juiz com os casos acima e com o selo curto, antes de reduzir a carga. `app/ponto/turnos.py:1135` · `app/ponto/turnos.py:1156` · `app/ponto/turnos.py:1295` · `app/ponto/turnos.py:1847` · `app/ponto/turnos.py:3082` · `app/ponto/turnos.py:3105`

Suíte Django, impacto financeiro e p95 neste hash [nao verificado]. [nao verificado]

## 04/12 12:46 · sessao 326988b09c1f · SMOKE-CHROMIUM-ENCERRA-0 · construtor · origem=Code

RESUMO: verde | proximo: Code conferir RED, mutantes e suíte para o Opus final | onde: app/core/tests/test_selo_smoke_processo.py:624

O censo final de `app/` examinou **3.683 arquivos e registrou 0 acusações**. Passaram os 15 testes do selo e o teste que verifica se o prazo encerra o neto que mantém o pipe aberto. `app/core/tests/test_selo_smoke_processo.py:624`, `app/core/tests/test_smoke_feriado_chromium_encerramento.py:21`

O selo agora acusa `comando nao resolvido` para parâmetros, valores do ambiente, importações sem origem resolvida e f-strings com partes desconhecidas. Constantes importadas da cópia e f-strings resolvidas são julgadas pela classe do executável. A porta do helper exige a declaração no corpo, `start_new_session=True` e o alarme ligado ao `killpg` do mesmo processo. `app/core/tests/test_selo_smoke_processo.py:176`, `app/core/tests/test_selo_smoke_processo.py:211`, `app/core/tests/test_selo_smoke_processo.py:261`, `app/core/tests/test_selo_smoke_processo.py:302`, `app/core/tests/smoke_processo.py:13`

- `MUT_SELO_SEM_COMANDO_NAO_RESOLVIDO` volta a descartar `None`. Deu `rc=1`, com quatro falhas de assert e zero erros. Sumiram as acusações esperadas para parâmetro, importação sem resolução, ambiente e interpolação dinâmica. `app/core/tests/smoke_feriado_chromium_mutantes.py:69`, `app/core/tests/smoke_feriado_chromium_mutantes.py:143`
- `MUT_SELO_PORTA_POR_NOME` troca a exigência da declaração pelo nome `executa_com_prazo`. Deu `rc=1`, com uma falha de assert e zero erros. Sumiu a acusação de `wrapper.py:15`, a cópia sem declaração. `app/core/tests/smoke_feriado_chromium_mutantes.py:74`, `app/core/tests/test_selo_smoke_processo.py:544`

Deixei o executável explícito nos seis chamadores fora da classe encontrados no primeiro censo. No integrador, mantive `cwd`, stdout e stderr no contexto compartilhado. Os 16 testes locais do integrador e da lógica de lote passaram com `unittest.TestCase` no lugar de `django.test.SimpleTestCase`. `app/chamados/services/competencia_trancada.py:326`, `app/chamados/tests/e4b_c4_verificar.py:129`, `app/core/esteira_vigia.py:760`, `app/core/esteira_vigia.py:937`, `app/core/integrador_lote.py:244`, `app/core/tests/test_contract_esmeril.py:20`, `app/core/tests/test_integrador_lote.py:15`, `app/core/tests/test_suite_por_lote.py:21`

CDP com Node, suíte inteira, RED contra a base pré-cura e classificação do diff ficam **[nao verificado]**. [nao verificado]

## 04/12 12:44 · sessao ab5aea6c2c54 · RESOLVER-F1 · censo · origem=Code

RESUMO: achado 4 | proximo: abrir os REDs por pergunta, começando por entrada e saída com hora declarada | onde: app/ponto/tests/test_resolver_passa_na_frente.py:115

# Dossiê RESOLVER-F1-a

Quatro achados para os REDs. A validação unitária ainda chama o materializador da disputa inteira. A pausa fixa ainda pode trocar a hora declarada pela do marco. Uma batida retratada pode aparecer como `ja_satisfeita` na testemunha de aplicação. O silêncio gravado pela C7, sozinho, fica fora do histórico do Resolver. `app/chamados/services/validacao.py:851`, `app/chamados/services/materializacao.py:702`, `app/chamados/services/materializacao.py:946`, `app/chamados/models.py:2298`, `app/chamados/services/pergunta_no_app.py:82`

A ordem do aval é esquecimento com horário e intervalo, depois escala × jornada, depois atestado. O dossiê usa a árvore entregue para o hash informado. A confirmação do hash pelo Git, a execução dos REDs e os cinco resultados de smoke ficam [nao verificado]. `app/docs/PROMPTS.md:3491`, `app/docs/BACKLOG.md:2451`

## 1. Censo de escritores e leitores

O censo abaixo cobre os leitores identificados nas rotas de oferta, aplicação, fecho, histórico e folha da F1-a. A exaustividade de consumidores indiretos, comandos e consultas por campo em toda a árvore fica [nao verificado].

| Estado | Escritor canônico e demais escritas encontradas |
|---|---|
| **Pergunta fechada por fato ou por admin** | `PerguntaDisputa._escrever_carimbo` é o ponto de atribuição da tripla. `carimbar` aplica a via de fato e `fechar_por_admin` chama `carimbar_identidade` para `admin_decidiu`. As duas vias entregam a projeção a `DecisaoPergunta.registrar`, que persiste o ato e a projeção. Há **dois escritores diretos adicionais de `via_resolucao`** para vias derivadas de fato, `encerrar_por_fato_no_espelho` e `relavrar`. `descarimbar` e `descarimbar_em_lote` são as portas da transição inversa. `app/chamados/models.py:3556`, `app/chamados/models.py:3616`, `app/chamados/models.py:3622`, `app/chamados/models.py:3732`, `app/chamados/models.py:3751`, `app/chamados/models.py:3784`, `app/chamados/models.py:3797`, `app/chamados/models.py:3846`, `app/chamados/models.py:3887`, `app/chamados/models.py:5066`, `app/chamados/services/relavra_via.py:106` |
| **Chamado resolvido ou fechado** | `ChamadoColaborador._gravar_estado` é o escritor canônico da transição persistida de `status_local`, `resolvido_em` e `via_encerramento`. A F1-a alcança essa escrita por `reconciliar`, que consulta premissa, conversa do pai e pergunta viva. `_aplicar`, `encerrar` e `encerrar_por_competencia_trancada` delegam ao mesmo escritor. `criar` instala o estado inicial. `app/chamados/models.py:214`, `app/chamados/models.py:313`, `app/chamados/models.py:474`, `app/chamados/models.py:669`, `app/chamados/models.py:711`, `app/chamados/models.py:1122`, `app/chamados/models.py:1772`, `app/chamados/models.py:1789` |
| **Marco ou batida materializada** | `registrar_batida` é o escritor operacional de novas batidas. `anotar` escreve em uma batida existente, inclusive o vínculo `pergunta_origem` usado pelo materializador. `semear` é uma segunda inserção física restrita a ensaio. Para lavrar o dia e seus marcos, a porta é `lavrar_veredito`. `app/ponto/registro_batida.py:118`, `app/ponto/registro_batida.py:173`, `app/ponto/registro_batida.py:258`, `app/ponto/registro_batida.py:358`, `app/ponto/registro_batida.py:373`, `app/chamados/services/materializacao.py:1661`, `app/ponto/portas/celula.py:1086` |
| **`Justificativa.status = aprovada`** | A porta avulsa é `aprovar_justificativa_dp`. Há **outras três bocas** para o mesmo estado. `materializar_saida_dp` também escreve `aprovada`, inclusive se recebeu pendente. `aprovar_lote_justificativas` grava diretamente e o comentário reconhece a dívida. `JustificativaAdmin` expõe a edição, registrada no backlog. A validação de uma pergunta de hora tem seus próprios atos de resposta e batida. A aprovação de `Justificativa` entra quando existe o registro correspondente. `app/ponto/services/justificativa.py:132`, `app/ponto/services/justificativa.py:205`, `app/ponto/services/justificativa.py:451`, `app/ponto/services/justificativa.py:500`, `app/ponto/views.py:1795`, `app/ponto/views.py:1826`, `app/ponto/admin.py:18`, `app/docs/BACKLOG.md:939`, `app/chamados/services/validacao.py:828` |
| **Encerramento admin da disputa** | `DisputaSupervisao.admin_encerra` exige motivo e delega a `DisputaSupervisao.fechar`, escritor do fecho e da seleção persistida. No modo selecionado, aplica silêncio somente às mudas escolhidas e deixa a disputa aberta se ainda houver pendência. `reabrir_admin` e `reabrir_sistema` escrevem a transição inversa nas mesmas colunas. `limpar_resolucao_residual` também escreve `resolucao` no passivo de disputa aberta. `app/chamados/models.py:2089`, `app/chamados/models.py:2298`, `app/chamados/models.py:2319`, `app/chamados/models.py:2324`, `app/chamados/models.py:2344`, `app/chamados/models.py:2533`, `app/chamados/models.py:2572`, `app/chamados/models.py:2715` |

**Leitores por estado**

- **Pergunta e ato.** `PerguntaDisputa.estado` e `q_vivas`, `DecisaoPergunta.leitura` e `composta`, `pergunta_viva` e `_pergunta_viva_calc`, `_perguntas_do_dia` e `fechar_o_fio_do_dia`, `contexto_calendario` e `contexto_drawer`. `app/chamados/models.py:3535`, `app/chamados/models.py:4004`, `app/chamados/models.py:4795`, `app/chamados/models.py:4921`, `app/chamados/juizes.py:919`, `app/chamados/juizes.py:1514`, `app/ponto/services/veredito_celula.py:162`, `app/ponto/services/veredito_celula.py:175`, `app/colaboradores/services/calendario.py:226`, `app/colaboradores/services/drawer.py:17`
- **Pergunta no fio, na tarefa e no app.** `montar_chamados_fio`, `creditos_perguntas`, `_tarefa_pura`, `_fatos_das_perguntas`, `explicar_pergunta`, `estado_aplicacao_pergunta`, `perguntas_prontas_da_disputa`, `_fechar_disputa_se_quitada`, `perguntas_que_seguram_csf`, `perguntas_do_app`, `consulta_do_app`, `encerradas_pelo_resolver`, `particao_do_app`, `projecao_do_app`, `api_disputa_perguntas` e `api_disputa_responder`. `app/chamados/services/fio.py:351`, `app/chamados/services/raiox.py:51`, `app/chamados/services/tarefa_do_dia.py:205`, `app/chamados/services/tarefa_do_dia.py:385`, `app/chamados/services/explicador.py:96`, `app/chamados/services/materializacao.py:896`, `app/chamados/services/materializacao.py:2249`, `app/chamados/services/materializacao.py:2152`, `app/ponto/supra_juiz.py:561`, `app/chamados/services/pergunta_no_app.py:45`, `app/chamados/services/pergunta_no_app.py:70`, `app/chamados/services/pergunta_no_app.py:82`, `app/chamados/services/pergunta_no_app.py:103`, `app/chamados/services/pergunta_no_app.py:118`, `app/api/views.py:2526`, `app/api/views.py:2624`
- **Chamado fechado.** `chamados_vivos_do_dia`, `_reconciliar_destino_e_clones`, `irmas_respondidas_sem_consumo`, `resolver_perguntas_por_chamado_resolvido`, `disputa_fechada_fecha_chamado_pai`, `resolve_perguntas_ao_resolver`, `_cartorio_pre_save_chamado`, `_cartorio_post_save_chamado`, `_filho_morto_acorda_o_pai`, `montar_contexto_painel`, `api_chamados_v2`, `classificar_export` e `motivos_retencao_celula`. `app/ponto/services/veredito_celula.py:138`, `app/chamados/services/materializacao.py:1348`, `app/chamados/juizes.py:2204`, `app/chamados/services/disputa_emissao.py:1992`, `app/chamados/signals.py:20`, `app/chamados/signals.py:94`, `app/chamados/signals.py:187`, `app/chamados/signals.py:196`, `app/chamados/signals.py:362`, `app/chamados/services/painel.py:198`, `app/api/views.py:972`, `app/folha/export.py:869`, `app/folha/export.py:1300`
- **Batida e lastro.** Leem a origem `_pergunta_materializada_de_fato`, `carga_da_vida`, `plantadas`, `_fatos_das_perguntas`, `perguntas_absorvidas_por`, `procedencia` e as rotinas de diagnóstico `classificar`, `vigia_plantio_overnight` e `passivo_s84`. Leem o efeito `turnos_do_colab`, `recompute_turnos`, `periodos_do_dia`, `marcos_acesos`, `julgar_celula`, `contexto_calendario`, `espelho_do_colab` e `_cartorio_post_save_batida`. `app/chamados/juizes.py:720`, `app/chamados/services/carga_pergunta_viva.py:69`, `app/chamados/services/carga_pergunta_viva.py:186`, `app/chamados/services/tarefa_do_dia.py:385`, `app/chamados/services/materializacao.py:1199`, `app/ponto/services/procedencia_batida.py:54`, `app/chamados/management/commands/migrar_data_evento_dia_do_turno.py:130`, `app/ponto/management/commands/vigia_plantio_overnight.py:74`, `app/ponto/services/passivo_s84.py:53`, `app/ponto/turnos.py:1850`, `app/ponto/nucleo.py:40`, `app/ponto/juiz_batida.py:153`, `app/ponto/services/lastro.py:153`, `app/ponto/services/cartorio.py:2082`, `app/colaboradores/services/calendario.py:696`, `app/ponto/services/espelho.py:1243`, `app/ponto/signals.py:137`
- **Justificativa aprovada ou que sai da fila.** `efeitos_da_ausencia`, `_marcar_ausencias`, `recalcular_fechamento_mes`, `_cartorio_post_save_justificativa`, `houve_fato_novo`, `pendentes_do_vinculo`, `retencao_da_retratacao`, `rejeitar_justificativas_dos_chamados`, `justificativas_pendentes_nascidas_depois_do_fecho`, `painel_fechamento`, `painel_justificativa`, `fila_justificativas`, `meu_atendimento`, `api_justificativas_historico`, `_just_formal`, `aprovar_fechamento`, `dashboard`, `dashboard_dados`, `montar_situacional`, `detectar_bloqueio_turno_orfao`, `alertar_justificativas_sla.Command.handle` e `diff_extrato_parcial.Command._antes`. As portas avulsa, retroativa e em lote também releem a justificativa e seu vínculo com a batida. `app/ponto/services/efeito_ausencia.py:28`, `app/escala/utils.py:1195`, `app/ponto/services/fechamento.py:766`, `app/ponto/signals.py:167`, `app/ponto/services/cartorio.py:376`, `app/ponto/services/justificativa.py:262`, `app/chamados/reconciliador.py:440`, `app/ponto/services/justificativa.py:292`, `app/ponto/services/justificativa.py:359`, `app/ponto/views.py:996`, `app/ponto/views.py:1694`, `app/ponto/views.py:1727`, `app/chamados/views.py:557`, `app/api/views.py:2074`, `app/core/views.py:958`, `app/ponto/views.py:1289`, `app/core/views.py:118`, `app/core/views.py:1153`, `app/colaboradores/services/situacional.py:65`, `app/ponto/utils_turno_orfao.py:9`, `app/ponto/management/commands/alertar_justificativas_sla.py:17`, `app/relatorios/management/commands/diff_extrato_parcial.py:33`, `app/ponto/services/justificativa.py:142`, `app/ponto/services/justificativa.py:464`, `app/ponto/views.py:1826`
- **Encerramento admin e publicação.** `_ja_fechada` e a releitura sob trava consomem motivo e seleção. `encerrar_disputa_admin` lê o resultado por pergunta e `disputa_vazia` lê o motivo. `pode_fechar`, `processar_post_fio`, `particao_do_app` e os sinais do pai, regularização e materialização leem o fecho. Para publicar o silêncio **do Resolver**, `encerradas_pelo_resolver` hoje exige lavra humana, `admin_decidiu`, `SILENCIO` no instante do carimbo e prefixo próprio. A C7 grava `admin_encerra: …`. O RED precisa verificar a publicação pelo ato selecionado sem lavrar `trabalhou` para completar artificialmente o dia. `app/chamados/models.py:2168`, `app/chamados/models.py:2256`, `app/chamados/models.py:2078`, `app/chamados/views_disputa_admin.py:63`, `app/chamados/services/vigia_fio.py:734`, `app/chamados/services/fio.py:783`, `app/chamados/services/pergunta_no_app.py:103`, `app/chamados/signals.py:20`, `app/chamados/signals.py:127`, `app/chamados/signals.py:154`, `app/chamados/services/pergunta_no_app.py:82`, `app/chamados/models.py:2298`, `app/docs/PROMPTS.md:3337`

## 2. Leis herdadas e juízes de compatibilidade

| Autoridade | Frase que obriga |
|---|---|
| **Akita 2, 4 e 7, L-002 e L-007** | “Testemunha lê, não recalcula.” “Lei existente antes de corte novo.” “Campo de estado tem 1 escritor canônico + tripwire.” A ação crítica registra autor, antes/depois e motivo. Na cópia, os itens 4 e 7 estão nas linhas 19 e 26. `CLAUDE.md:14`, `CLAUDE.md:19`, `CLAUDE.md:26`, `app/docs/LEIS.md:60`, `app/docs/LEIS.md:65` |
| **Célula soberana, L-020 e L-024** | “Dia + marcos são dado com DNA congelado.” “A grade é fonte única de previsto.” A correção formal de cadastro tem porta e trilha próprias. `CLAUDE.md:124`, `app/docs/LEIS.md:71`, `app/docs/LEIS.md:75` |
| **Batida e tempo, L-025, L-030, L-073 e L-087** | A apuração exclui retratadas. A batida de chão nunca é barrada pela regra da fatia. O instante da batida e o marco da ata determinam o papel. O teto exige instante ou fato encerrado. O motor exige aval explícito. `CLAUDE.md:117`, `CLAUDE.md:134`, `app/docs/LEIS.md:76`, `app/docs/LEIS.md:78`, `app/docs/LEIS.md:100`, `app/docs/LEIS.md:119` |
| **Intervalo, L-031, L-032, L-033 e corte do miolo** | O cadastro decide a indenização. O intervalo cadastrado sai da jornada. Uma marca no envelope da pausa vale como intervalo. “Furo só de intervalo não trava a folha.” As lâmpadas de saída e retorno são marcos da célula. Para B1, o V2 registra dedução do cadastrado, intra zero e “sem cobrança”. `app/docs/LEIS.md:79`, `app/docs/LEIS.md:80`, `app/docs/LEIS.md:81`, `app/docs/CORTES.md:423`, `app/docs/BACKLOG.md:2792` |
| **Hora declarada, DXG** | “Vale a hora declarada no dia do plantão.” Marco oposto pela régua devolve ao colaborador, preserva a trilha e mostra as duas horas ao admin. O aval dá a regra para frente e o backlog dá a obra dona. `app/docs/PROMPTS.md:2175`, `app/docs/RELATO.md:4294`, `app/docs/BACKLOG.md:2512` |
| **Pergunta e fecho, L-130 e C7** | Respondida exige instante e texto. C7 encerra por pergunta selecionada, pela porta `admin_encerra`. A resposta sem veredito tem guarda própria. A regra de uma pergunta viva em disputa fechada preserva o fecho da disputa. `app/docs/LEIS.md:151`, `app/docs/CORTES.md:569`, `app/docs/PROMPTS.md:3248`, `app/docs/CORTES.md:466`, `app/chamados/models.py:2344` |
| **Resolver e Contrato Reduzido V2** | Oferecer também com pergunta aberta, exigir motivo nessa condição, fechar sob trava pelo escritor existente e publicar “resolvido pelo supervisor” até o fim da competência da decisão. A F1 oferece as ações compatíveis pelo juiz e “liquida só o que cobre”. A conferência geral da oferta no POST ficou registrada sem vez. `app/docs/CORTES.md:638`, `app/docs/CORTES.md:661`, `app/docs/PROMPTS.md:2896`, `app/docs/PROMPTS.md:3337`, `app/docs/PROMPTS.md:3491`, `app/docs/BACKLOG.md:2110`, `app/docs/BACKLOG.md:2111` |
| **Competência, L-051, L-090, L-092 e B3** | Preservar o acervo histórico. Usar a janela da empresa. No Resolver, consultar C20 e recusar o dia trancado. A entrega das metades de intervalo se verifica pelo dia do fato antes do plantio. A retificação da exportada tem os ritos próprios registrados em L-092/L-113. `app/docs/LEIS.md:92`, `app/docs/LEIS.md:123`, `app/docs/LEIS.md:125`, `app/docs/LEIS.md:155`, `app/docs/CORTES.md:571`, `app/docs/CORTES.md:581`, `app/docs/CORTES.md:661` |
| **Critério do RED, L-099 e L-110** | O sistema deve ser determinístico e idempotente com o cadastro que tem. A expectativa vem da regra aplicada ao cadastro e às batidas. `CLAUDE.md:22`, `CLAUDE.md:39`, `app/docs/LEIS.md:122`, `app/docs/LEIS.md:136` |

- **Oferta e ação.** TT11 `resolver_dia_oferecido` responde se o dia oferece Resolver. C19 `tarefa_do_dia` responde a ação exigível, o ator e a porta por instância de marco. C6 `pergunta_viva`, C21 `pergunta_respondida` e C4 `pode_agir_chamado` governam a pergunta e a ação. C7 `pode_fechar` e o gate `pode_executar_csf` governam disputa e chamado. `app/core/juizes.py:152`, `app/core/juizes.py:296`, `app/core/juizes.py:298`, `app/core/juizes.py:311`, `app/core/juizes.py:315`, `app/core/juizes.py:760`
- **Hora, pausa e travas.** A tabela de turno/marcos aponta `turnos_do_colab`, `_match_marcos`, `marcos_do_dia`, `intervalos_do_turno` e `dia_encerrado`. A família batida aponta `periodos_do_dia`. `estado_aplicacao_pergunta`, `par_do_intervalo` e `motivo_implausivel_validacao` são as leituras existentes da aplicação. C20, F6 e K6 respondem por tranca, inserção institucional e entrega. K1/K2 respondem pelo resultado da folha. `app/core/juizes.py:215`, `app/core/juizes.py:243`, `app/core/juizes.py:312`, `app/core/juizes.py:322`, `app/core/juizes.py:336`, `app/core/juizes.py:350`, `app/core/juizes.py:1218`, `app/chamados/services/materializacao.py:183`, `app/chamados/services/materializacao.py:896`, `app/chamados/juizes.py:2181`

## 3. Contrato de entrada da tela e do ato

- **Identidade e autorização.** A entrada avulsa aponta colaborador, dia do turno, pergunta, instância do marco e ação. A hora vem da resposta humana vigente, da correção autorizada do DP com a original em trilha, ou de uma `Justificativa` existente para saída. O servidor relê dono, data do fato, cartão, resposta, papel e guardas sob a trava. Resolver exige `regularizar_batida`. O fio aplica a permissão específica do chamado e a tela C7 exige `staff` ou `admin_ti`. `app/ponto/views.py:3522`, `app/ponto/services/veredito_celula.py:263`, `app/chamados/services/validacao.py:711`, `app/chamados/services/fio.py:770`, `app/chamados/utils.py:68`, `app/chamados/views_disputa_admin.py:38`, `app/chamados/services/acoes_disputa.py:325`, `app/ponto/services/justificativa.py:132`
- **Unidade e escala.** `HH:MM` é hora local UTC−3. A batida é gravada como instante em UTC. A data do fato é a do plantão e o instante civil pode cair em D+1. A fonte é `CelulaDia.dna` e a grade do vínculo daquele dia. Respeitar as instâncias de pausa do cadastro, inclusive segunda pausa. Modo duração pode ter pausa sem marcos fixos. A interface lê a decisão da grade e da porta, incluindo quando a autoridade não identifica um marco. `CLAUDE.md:122`, `app/config/settings/base.py:94`, `app/ponto/services/veredito_celula.py:22`, `app/escala/models.py:243`, `app/escala/servico_jornada.py:15`, `app/chamados/juizes.py:301`, `app/chamados/services/materializacao.py:626`
- **Universo e exclusões.** Ler `batidas_apuraveis`, incluindo pendentes do DP e excluindo retratadas. A linha histórica retratada pode impedir replantio e permanece visível no bruto. Ela fica fora da prova de preenchimento. Excluir do ato o dia trancado por C20 na forma `(colaborador, dia)`, inclusive após toque anterior. Excluir a competência entregue pelo K6 do dia do fato e respeitar F6 na inserção institucional. `app/ponto/turnos.py:2941`, `app/chamados/juizes.py:862`, `app/chamados/juizes.py:1031`, `app/chamados/services/materializacao.py:826`, `app/ponto/janelas.py:75`, `app/ponto/registro_batida.py:158`
- **Oferta, motivo e unidade da escrita.** Preservar o C3. Se a única pergunta viva já foi respondida, a oferta genérica segue fechada e a ação está no fio. Num dia que já oferece Resolver, mostrar as opções por pergunta e marco. Para pergunta aberta e muda, o motivo do Resolver acompanha a frase fixa no Log, nota e ato. Corrigir a resposta já dada tem motivo próprio. Consumir apenas a pergunta coberta, ou o par que o juiz autorizar, na unidade do dia. A casca atual de correção pode gravar resposta e nota antes de uma validação que recuse, e a validação atual percorre outras perguntas prontas. Os REDs precisam cruzar essas duas fronteiras. `app/colaboradores/services/calendario.py:97`, `app/colaboradores/services/calendario.py:541`, `app/ponto/tests/test_resolver_passa_na_frente.py:388`, `app/ponto/services/veredito_celula.py:274`, `app/ponto/services/veredito_celula.py:218`, `app/chamados/services/acoes_disputa.py:399`, `app/chamados/services/acoes_disputa.py:410`, `app/chamados/services/acoes_disputa.py:422`, `app/chamados/services/validacao.py:851`, `app/docs/PROMPTS.md:2892`, `app/docs/PROMPTS.md:3337`

## 4. Matriz de transições RED

**Destino dos REDs de integração** é `app/ponto/tests/test_resolver_passa_na_frente.py:115`, abreviado como **R**. Os horários abaixo são fixtures propostas. Base comum de dia passado e elegível, corte 21, escala fixa 08h–17h com pausa 12h–13h, salvo indicação. Para provar a ação dentro do menu em um caso respondido, usar um dia que já oferece Resolver e uma irmã muda fora do alcance do ato. Testar também a respondida is

[truncado em 20000 de 35396 caracteres]

_10284 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
