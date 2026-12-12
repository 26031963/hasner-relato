# CODEX-ESTADO

> Ultima resposta processada: **12/12/2026 17:11** · publicado em **12/12/2026 17:12** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 12/12 17:11 · sessao 1626eb4705f9 · SAIDA-NOTURNA-NO-DIA-CERTO · verificador · origem=Code

RESUMO: bloqueia 2 | proximo: preservar a irmã em todo fecho automático e completar a recuperação D3 e sua medição | onde: app/chamados/signals.py:250 · app/chamados/services/relavra_via.py:181

Os 15 arquivos alterados da cópia conferem com os blobs de destino do patch fornecido. A cópia veio sem `.git`. A identidade do commit e a cadeia c5–c31 ficam [nao verificado]. Rodei 12 testes sem banco e os três do selo de relógio, estes com `unittest.TestCase` no lugar de `django.test.SimpleTestCase`. A suíte Django inteira do hash, o Vigia em produção e o desfecho de col999/#51467 e #56641 ficam [nao verificado]. `app/chamados/tests/test_carimbo_colisao_d2_sem_banco.py:22` · `app/chamados/tests/test_e4b_c4v7_memoria.py:263` · `app/core/tests/test_selo_teste_sem_relogio.py:67` · `app/docs/BACKLOG.md:2581`

## BLOQUEIO

1. **O fecho automático ainda pode tirar a irmã pronta do Regularizar.** A cauda protege a disputa inteira. O callback protege somente quando o `post_save` veio de uma pergunta cuja via é `fato_ocupado`. Um callback de outra pergunta da mesma disputa passa pelo beco. O comando independente também passa direto pelo classificador e, com `--apply`, chama o fecho. Em memória, executei os corpos da árvore sobre a mesma disputa simulada com pai resolvido e irmã pronta. A cauda devolveu `(0, False)`, o beco classificou `fechavel` e o callback da outra pergunta chamou o beco. Uma vez fechada, a disputa sai da seleção do Regularizar. O RED exercita o callback do carimbo e prova que o POST planta a irmã. O próprio RED confirma que C7 já permite fechar nesse cenário. `app/chamados/services/materializacao.py:2304` · `app/chamados/signals.py:247` · `app/chamados/services/becos.py:25` · `app/chamados/services/becos.py:56` · `app/chamados/management/commands/fechar_becos_disputa.py:39` · `app/chamados/management/commands/fechar_becos_disputa.py:57` · `app/chamados/services/fio.py:121` · `app/chamados/tests/test_a27_recusa_com_dono.py:466`

2. **D3 recupera o terminal falso pelo questionário aberto. A recuperação do acervo e a medição desse caso ficaram incompletas.** O POST relê a disputa aberta sob trava, aceita `fato_ocupado` com lâmpada diferente de `True` fora da tranca e grava a foto da resposta e da validação antes de limpar a projeção. Relavra e Vigia ainda excluem `fato_ocupado` pelo filtro de identidade. Mesmo abrindo esse filtro, o C6 dá uma pergunta ainda validada por morta e a Relavra preserva a validação. Portanto, zero nesse contador sozinho não demonstra que os falsos terminais foram recuperados. O RED cria o estado legado em disputa aberta e prova o POST com trilha. O desfecho dos IDs reais e a medição pedida ficam [nao verificado]. `app/chamados/juizes.py:1980` · `app/chamados/services/acoes_disputa.py:105` · `app/chamados/views.py:1429` · `app/chamados/services/disputa_emissao.py:1730` · `app/chamados/services/relavra_via.py:181` · `app/chamados/services/relavra_via.py:206` · `app/chamados/services/vigia_fio.py:821` · `app/chamados/juizes.py:1617` · `app/chamados/tests/test_a27_recusa_com_dono.py:518`

## 1 e 2 — Contrato e bloqueios da c28

| Item | Veredito e prova |
|---|---|
| **D1 — texto no nascimento** | **Entregue no nominal.** O nascimento grava `data_evento` como 28/10 e usa o instante civil do marco para cobrar 29/10. **Parcial no alcance.** A troca depende de o leitor fornecer uma única data civil. Uma ponta sem lâmpada correspondente e a emissão `batida_sem_par` conservam o texto do emissor. O RED cobre a ponta nominal. A rota usada por #51467 fica [nao verificado]. `app/chamados/models.py:3549` · `app/chamados/juizes.py:1062` · `app/chamados/juizes.py:1071` · `app/chamados/services/disputa_emissao.py:1206` · `app/chamados/tests/test_a27_recusa_com_dono.py:284` |
| **Plantio S em D+1 atribuída a D** | **Entregue.** O derivador ajusta o instante e o registrador recebe `data_turno` separadamente. O RED chama o registrador real e confere timestamp, tipo `S`, argumento `data_turno` e atribuição pelo T1. `app/chamados/services/materializacao.py:777` · `app/chamados/services/materializacao.py:1702` · `app/ponto/registro_batida.py:221` · `app/chamados/tests/test_a27_recusa_com_dono.py:284` |
| **D2 — ato da recusa S148** | **Entregue para a regra literal da lâmpada.** Relê a célula, exige `is True` na porta de carimbo e grava via, autor, lavra, motivo e ocorrência na mesma transação. `False` e `None` preservam a batida alheia e registram a recusa sem terminal. Os REDs cobrem o PK oposto, o reenvio com o mesmo motivo e o rollback depois de escrever ocorrência ou lavra. O teste sem banco cobre `1`, frescor e relógio único. `app/chamados/services/materializacao.py:1904` · `app/chamados/models.py:3701` · `app/chamados/models.py:3775` · `app/chamados/tests/test_a27_recusa_com_dono.py:299` · `app/chamados/tests/test_a27_recusa_com_dono.py:337` · `app/chamados/tests/test_selo_a8_autor.py:96` · `app/chamados/tests/test_carimbo_colisao_d2_sem_banco.py:113` |
| **D3, REDs nominais e Vigia** | **Parcial.** Há reprodução sintética de 28/10, colisão sem falso terminal e reabertura manual com trilha. O RED de D3 simula a projeção legada depois de uma colisão real. Recuperação automática e elegibilidade no Vigia ausentes para essa via. Resultado de produção [nao verificado]. `app/chamados/tests/test_a27_recusa_com_dono.py:236` · `app/chamados/tests/test_a27_recusa_com_dono.py:518` · `app/chamados/services/relavra_via.py:171` · `app/chamados/services/vigia_fio.py:819` |
| **c28-1 — data velha sob trava** | **Fechado.** Saiu a retomada após antecipação. A validação relê a pergunta, limpa `_dfd_memo` e barra a divergência antes do carimbo. O plantio também limpa o memo no ramo de intervalo que reutiliza a instância. O RED troca 28 por 29 antes da trava e exige zero carimbos. `app/chamados/services/validacao.py:763` · `app/chamados/services/validacao.py:790` · `app/chamados/services/materializacao.py:2134` · `app/chamados/tests/test_a27_recusa_com_dono.py:500` |
| **c28-2 — veto de C7 e recibo** | **Fechado quanto ao veto e à contagem. Parcial quanto à irmã.** O desligamento volta a carimbar a muda. O comando e a cauda usam o retorno de `fechar`. A irmã ainda pode perder a entrada pelo caminho do bloqueio 1. `app/chamados/models.py:2272` · `app/chamados/management/commands/encerrar_perguntas_com_fato.py:89` · `app/chamados/services/materializacao.py:2324` · `app/chamados/tests/test_a27_recusa_com_dono.py:410` · `app/chamados/tests/test_a27_recusa_com_dono.py:436` |
| **c28-3 — rollback e reconferência do item comum** | **Fechado.** O `atomic` por item cobre a classe A relida sob trava e a ação inteira. O RED injeta a mesma exceção após ato, projeção e batida do segundo item e exige que só o primeiro persista. O Fio, a web e o chat usam as portas existentes. `app/chamados/services/validacao.py:1194` · `app/chamados/tests/test_a27_recusa_com_dono.py:376` · `app/chamados/services/fio.py:941` · `app/chamados/views_cobrar.py:279` · `app/core/views_ia.py:181` |
| **c28-4 — devolução fora do D2** | **Fechado.** Lote e passivo conservam a validação da colisão diurna sem criar `DEVOLUCAO`. A devolução unitária O261 continua onde já existia, para resposta de hora recusada sem terminal. `app/chamados/services/materializacao.py:2507` · `app/chamados/services/passivo_validado.py:624` · `app/chamados/services/validacao.py:294` · `app/chamados/services/validacao.py:844` · `app/chamados/tests/test_a27_recusa_com_dono.py:357` |

## 3 e 4 — Leitores, escritores e unidades

| Campo | Quem escreve e quem lê |
|---|---|
| **`via_resolucao`** | `carimbar` escreve o código `fato_ocupado` pela projeção. `carimbar_identidade` rejeita essa via. O C6 ainda a lê no conjunto de identidade. O recibo lê via e instante como **recusa terminal sem criar batida**. Cauda, callback e D3 também leem a via. Relavra e Vigia a usam para exclusão. `app/chamados/models.py:3031` · `app/chamados/models.py:3658` · `app/chamados/models.py:3782` · `app/chamados/models.py:3819` · `app/chamados/juizes.py:1657` · `app/chamados/services/materializacao.py:977` · `app/chamados/signals.py:250` · `app/chamados/juizes.py:1986` · `app/chamados/services/relavra_via.py:181` |
| **Autor** | `request_user.pk` alimenta `materializada_por_id`. A ocorrência recebe `autor_user` pelo mesmo usuário, em campo próprio, e a nota usa o autor na deduplicação. O passivo relê o autor do carimbo. A validação tem `validada_por` e o autor do ato em separado. D3 fotografa quem validou. `app/chamados/models.py:3709` · `app/chamados/services/materializacao.py:1947` · `app/chamados/services/nota.py:95` · `app/chamados/services/passivo_validado.py:615` · `app/chamados/services/validacao.py:171` · `app/chamados/services/disputa_emissao.py:1730` |
| **Instantes** | A recusa tira um `now()` e passa o mesmo datetime ao carimbo, ao C6 e à lavra. `materializada_em` marca o ato. `julgado_em` marca a lavra e entra no teste de frescor. `janela_expira_em` é uma **data civil local**. Sem ato novo de resposta ou validação, `DecisaoPergunta.registrar` salva só a projeção. O timestamp da batida e a janela S148 em segundos têm origem no registrador. `app/chamados/services/materializacao.py:1939` · `app/chamados/models.py:3707` · `app/chamados/models.py:3745` · `app/chamados/models.py:5150` · `app/chamados/veredito_lavrado.py:107` · `app/chamados/veredito_lavrado.py:224` · `app/chamados/veredito_lavrado.py:283` · `app/ponto/registro_batida.py:213` |
| **Motivo** | `motivo` identifica o marco cobrado. `recusa_motivo` é texto de até 240 caracteres. Escrevem nele o materializador, a recusa do admin, a resposta que exige decisão e a porta de identidade quando recebe motivo, como no dedup. O catálogo usa substring para `COLISAO`. `_carimbar_recusa` compara o texto inteiro para detectar mudança, e O261 compara a foto que inclui esse texto. O log O261 corta em 160 caracteres. O flip procura a expressão de **paridade** `batida vizinha #`, distinta de `vs batida #`. `app/chamados/juizes.py:1055` · `app/chamados/models.py:3081` · `app/chamados/services/materializacao.py:1575` · `app/chamados/services/materializacao.py:1914` · `app/chamados/services/materializacao.py:1937` · `app/chamados/services/validacao.py:191` · `app/chamados/services/validacao.py:333` · `app/chamados/services/validacao.py:1036` · `app/chamados/services/disputa_emissao.py:1592` · `app/chamados/models.py:3831` · `app/chamados/services/fio.py:1861` · `app/chamados/catalogo/recusa.py:96` · `app/ponto/services/flip_auto.py:139` |
| **Dia e texto** | `gravar_dia_do_fato` escreve `data_evento` como dia do turno para perguntas de fato. Fio compara esse dia ao dia do chamado. O plantio o passa como `data_turno`; o T1 atribui a batida pelo turno que a reclama. D1 usa a data **civil** do marco nominal só para o texto. A API publica o texto e `data_evento` em chaves distintas. `app/chamados/services/fio.py:75` · `app/chamados/services/fio.py:1067` · `app/chamados/juizes.py:351` · `app/chamados/services/materializacao.py:1702` · `app/ponto/turnos.py:3079` · `app/chamados/models.py:3550` · `app/api/views.py:1136` |

**O colaborador pode ver o sufixo no Meu Atendimento web.** O cartão mostra o motivo cru quando cai no ramo sem via nem pendência de admin. A colisão com lâmpada apagada ou indeterminada agora deixa a via vazia. Com `fato_ocupado`, o mesmo cartão diz “já havia batida registrada”. A API de perguntas omite `recusa_motivo`, e a ocorrência de sistema usa a tradução do catálogo, sem o PK. O modal da supervisão e o explicador leem o motivo cru no ramo de pendência. O sufixo novo entra na recusa comum de hora. O par que precisa voltar por inteiro e a âncora `data_hora` montam seus textos antes ou fora desse ponto. `app/templates/chamados/partials/_card_atendimento.html:192` · `app/chamados/tests/test_a27_recusa_com_dono.py:322` · `app/api/views.py:65` · `app/api/views.py:1128` · `app/chamados/services/materializacao.py:1945` · `app/templates/chamados/partials/modal_fio.html:230` · `app/chamados/services/explicador.py:113` · `app/chamados/services/materializacao.py:1743` · `app/chamados/services/materializacao.py:1839`

## 5 a 8 — Fecho, escopo, folha e testes [nao verificado]

**5. Pode ficar aberta indefinidamente pelo caminho protegido.** Enquanto uma irmã continuar validada, respondida e sem materialização, ela continua no inventário. A guarda não tem prazo nem agenda outro plantio. O evento que quita o caso nominal é um novo Regularizar que processa a última pronta e chega à cauda com C7 liberando. O teste prova a batida da irmã após o POST. A asserção do `fechada_em` depois desse POST está ausente. O beco pode fechar antes da quitação pelo caminho do bloqueio 1. `app/chamados/services/materializacao.py:2304` · `app/chamados/services/materializacao.py:2394` · `app/chamados/services/materializacao.py:2507` · `app/chamados/services/fio.py:941` · `app/chamados/tests/test_a27_recusa_com_dono.py:490`

**6. Escopo.** Saíram a antecipação, o commit separado, as opções de contagem e a devolução genérica. A lavra acrescenta `estrito=True` no `except` existente para propagar a falha D2. O `ExitStack` desfaz a transação da colisão e restaura a instância. D1 reutiliza a leitura dos marcos e D2 reutiliza a lâmpada e os escritores existentes. As duas guardas automáticas tomam o inventário existente, com alcance diferente entre cauda e callback. D1 roda em todo nascimento `hora` que satisfaz as condições do texto, inclusive nas pausas com data civil única. `app/chamados/services/validacao.py:763` · `app/chamados/services/materializacao.py:1904` · `app/chamados/services/materializacao.py:2304` · `app/chamados/services/materializacao.py:2490` · `app/chamados/veredito_lavrado.py:263` · `app/chamados/models.py:3550` · `app/chamados/juizes.py:1094` · `app/chamados/signals.py:247`

**7. Há caminho indireto para mudar valores.** D1 formata texto. D2, na tentativa recusada, para depois de o S148 devolver a colisão, antes da criação de `Batida`. Se a irmã preservada for plantada num Regularizar posterior, a nova batida aciona o recálculo no commit, que grava o mensal lido pela exportação. A guarda de data também pode barrar a validação antes de ela agendar seu recálculo. A competência entregue continua sujeita às guardas existentes. A regeneração explícita do passivo em exportada depende de plantio efetivo. Qualquer mudança de valor, rubrica ou exportação para os casos citados fica [nao verificado]. `app/chamados/models.py:3558` · `app/ponto/registro_batida.py:213` · `app/ponto/registro_batida.py:254` · `app/chamados/services/validacao.py:794` · `app/chamados/services/validacao.py:827` · `app/ponto/services/fechamento.py:1086` · `app/ponto/services/fechamento.py:1385` · `app/ponto/services/fechamento.py:2194` · `app/ponto/services/fechamento.py:2210` · `app/folha/export.py:825` · `app/chamados/services/passivo_validado.py:528`

**8. Mutantes e perda de prova.** O anexo da c30 registra os 21 mutantes com falha e 394 testes verdes na candidata. O mutante sobrevivente da c28 dependia da próxima iteração da antecipação, removida neste recorte. No hash fornecido, troquei em memória `autor_user` da ocorrência por `None`. Os 11 testes D2 sem banco passaram. A suíte inteira com esse mutante fica [nao verificado]. O reenvio do A27 chama `_carimbar_recusa` com a string já gravada, sem repetir o registrador. O A27 da base conservou as quatro asserções, agora com lâmpada real acesa. Já o BUG-PAR força `True` na saída quando a via está vazia, preservando a prova de rollback do par e deixando a prova de lastro real fora desse caso. O teste da Central grava a projeção direto para verificar o recibo. `x_red_c30.txt:1` · `x_red_c30.txt:22` · `app/chamados/services/validacao.py:781` · `app/chamados/services/materializacao.py:1947` · `app/chamados/tests/test_carimbo_colisao_d2_sem_banco.py:116` · `app/chamados/tests/test_a27_recusa_com_dono.py:72` · `app/chamados/tests/test_a27_recusa_com_dono.py:327` · `app/chamados/tests/test_bug_par_projetado.py:292` · `app/chamados/tests/test_bug_par_projetado.py:955`

## FILA

- O T1 já devolve o dia civil quando nenhum turno reclama a batida. A lâmpada também já pode vir `acesa=True` por dispensa, com `luz=None`. O D2 usa o retorno literal do leitor vigente. Uma ocorrência dessas no recorte de produção fica [nao verificado]. `app/ponto/turnos.py:3080` · `app/ponto/turnos.py:3114` · `app/ponto/services/cartorio.py:877` · `app/chamados/juizes.py:1071` · `app/chamados/models.py:3704`
- `remover_motivo` ainda pode anunciar `fechada` sem usar o retorno da porta. O descompasso já existia com os retornos antigos de `fechar`. O veto geral da c28 ampliava esse caso e saiu do recorte. `app/chamados/models.py:2273` · `app/chamados/models.py:2514`

## 12/12 17:11 · sessao e9205ecbd422 · CRON-LIBERA-B3-1212-1650 · verificador · origem=Code

RESUMO: bloqueia 1 | proximo: devolver ao Ronald para corrigir a linha DESENHO do aval | onde: bin/disjuntor.py:155

**1. Premissas.** Os anexos batem. `1b3a42487` é o prefixo do commit `1b3a42487151ec1f38c2db8789f1acf872730ea2`. O laudo identifica a árvore `1419be8df4fb0533b04d05e4412dab62cb624b15`, a base `da8da484c77d7d3d841dcb090c496068bee2f8b6` e a aprovação final da c26 com `APROVA-DIFF`. O PROXIMO e o RELATO registram o B3 ainda armado pela reprovação **DESENHO** da c16. O laudo registra a inteira da c26 verde com 19.962 testes. A conferência dos objetos Git, do recibo no diretório final e do estado persistido do B3 fica `[nao verificado]`. `x_aval.txt:1`, `x_proximo.md:45–49`, `x_relato_obra.txt:1,119`, `x_laudo_c26.md:1–6,49,62`.

**2. Linha DESENHO.** O leitor exige estes campos. `bin/disjuntor.py:155–159,965–1043`.

| Campo | O que o leitor exige |
|---|---|
| Cabeçalho | `DESENHO CRON-NAO-CABE-SOMBRA-87-MIN:`. O prefixo é literal após limpar a ponta esquerda da linha. A obra precisa aparecer antes do primeiro `:`. `bin/hook_stop_fila1.py:577–582`, `bin/disjuntor.py:669–679,1023–1029`. |
| `lei=` | Um de `juiz unico`, `escritor unico`, `celula soberana`, `lampada 4a`. O leitor põe em minúsculas, tira acentos e apara espaços, pontos e vírgulas. O campo termina antes de `pergunta=`, `\|`, `;` ou no fim da linha. `bin/disjuntor.py:155,623–624,1029–1033`. |
| `pergunta=` | Texto até o fim da linha, com pelo menos um token com letra ou dígito além de pelo menos um `arquivo:linha` válido dentro da pergunta. O caminho tem extensão, é relativo à raiz, aponta para arquivo regular sem symlink e a linha existe. Qualquer referência com cara de `arquivo:número` inválida no corpo derruba a linha toda. `bin/disjuntor.py:155–159,965–1012,1031–1038`. |
| `-- aval <ID>` | O registro exige a citação do aval e a baixa da pergunta como `RESPONDIDA`. O parser da linha DESENHO não valida o ID do aval nem a autoria. `.claude/skills/paradas-e-avais/SKILL.md:20–39`, `bin/disjuntor.py:1015–1043`. |

Passei ao leitor real, em memória, a linha reconstruída a partir de `x_aval.txt:1`. Com `lei=corrente por arquivo` retornou `[]`, inclusive ao acrescentar uma `pergunta=` com texto e o sítio válido `.claude/skills/crons-e-tabuleiro/SKILL.md:25`. Trocando **só para controle sintático** por `lei=juiz unico`, o leitor retornou `desenho`. A corrente por arquivo é uma regra escrita da seção 7, mas está fora dos quatro nomes aceitos. Para manter a via DESENHO, Ronald precisa indicar qual lei aceita fundamenta a decisão, explicitar a pergunta e o sítio, e manter a citação do aval. Se quiser usar `corrente por arquivo` como valor de `lei=`, o leitor teria de passar a aceitá-lo por corte próprio. `x_aval.txt:1`, `CLAUDE.md:107`, `.claude/skills/crons-e-tabuleiro/SKILL.md:21–27`, `bin/disjuntor.py:155,1028–1038`, `x_leis_vivo.md:140`.

No merge, `bin/commit_msg.sh` detecta `MERGE_HEAD` e passa a árvore do índice a `--merge-obra`. A porta exige `OBRA: <id>`, confere o `APROVA-DIFF` e classifica o diff do próprio merge. Em mão única, a cadeia é `estado_b3 → julga_b3 → decide_b3 → linhas_libera_b3`. A decisão lê as duas primeiras linhas úteis do topo e só consome um DESENHO novo, fora da fotografia do disparo e ainda não usado, com `mtime` suficiente e estado gravado. Em mão dupla, a porta já retorna com aviso após conferir o recibo. A classificação do diff real do merge está `[nao verificado]`. `bin/commit_msg.sh:19–41`, `bin/disjuntor.py:1214–1244,1886–1930,2027–2035,2064–2088,2375–2410,4819–4830`.

**Nenhuma outra via já fecha com este aval e este laudo.** A solta por ACHADO/`ERRO-BOBO` não cobre a reprovação DESENHO da c16. A via `RESPONDIDA` existe, mas exige a pergunta de desenho baixada por aval elegível, nenhuma pergunta da obra em aberto e um opus final independente **aberto e aprovado depois** desse aval, com a linha de handback e a árvore exigidas pelo código. O RELATO fornecido ainda traz o `PAREI` da obra. A c26 já estava aprovada às 16:47, antes do 1650, e seu laudo diz que `ERRO-BOBO` não se aplica. `.claude/skills/paradas-e-avais/SKILL.md:23–39`, `bin/disjuntor.py:688–712,1121–1139,1175–1192,1951–2009`, `x_relato_obra.txt:1,119`, `x_proximo.md:48–49`, `x_laudo_c26.md:62`.

**3. Árvore, recibo e lei viva.** Uma solta manual válida por DESENHO fica sem amarra de árvore no B3. Nas vias com árvore amarrada, o juiz compara a árvore **que o commit do merge grava** com a aprovada, excluindo `app/docs/`. O digest também exclui `app/docs/` e cobre o restante do diff `HEAD → árvore do merge` quando há `bin/` ou `migrations/`. Portanto, um commit anterior exclusivamente de docs não altera o digest **se o diff restante for idêntico**. O digest do merge efetivo está `[nao verificado]`. `bin/disjuntor.py:1411–1423,1897–1902,2405–2431,2460–2483,2532–2559`.

O commit avulso só para guardar o `LEIS.md` esbarra na **L-106**. As 173 linhas vivas estão fora do diff aprovado, mas o **arquivo** cruza o diff da c26. O rito é preservar o texto vivo na resolução do marco, inclusive a atualização autorizada da L-083 para 04:16, sem `checkout` nem `restore` do arquivo. A L-004 manda devolver a divergência literal antes de executar. Nos demais pontos conferidos, o 1650 mantém o 1525, o pouso próprio e suas guardas. A marca dos 15 selos vence em **14/12 às 23:59**, conforme o 1225. Outros atos vivos de hoje fora do dado fornecido estão `[nao verificado]`. `x_leis_vivo.md:62,112,133–135,149`, `app/docs/CORTES.json:499–504`, `x_laudo_c26.md:15`, `x_aval_1525.txt:1`, `x_conferencia_1525.md:14–18`, `x_relato_obra.txt:119`, `app/core/tests/marca_cron15.py:7–18,30`.

**4. Ordem do pouso, depois de corrigir o aval.** [nao verificado]

1. Conferir o texto corrigido, registrar a linha válida no topo e confirmar o B3 livre. Colher `integral_c25/r.rc=0` dos **três** selos. Às 16:46 só `test_b3_solta_sozinho` havia fechado com `0`. O laudo aceita a integral da c25 para a c26 porque registra `bin/` idêntico. O `rc` final, a solta gravada e o `confere.rc` estão `[nao verificado]`. `x_aval.txt:1`, `x_laudo_c26.md:14,49–51`, `x_proximo.md:46–49`, `bin/disjuntor.py:1886–1930,3371–3409`.
2. Na vez da obra, depois da PETREA, guardar `crontab -l` na pasta da obra e preparar a resolução do `LEIS.md` antes do ato de publicação. Confirmar que não há outro `bin/deploy.sh` em curso e que merge e install ficarão fora da corrente **06:27 a ~09:00** e fora da sombra. A troca do quarto argumento de `encadeado.sh` de segundos relativos para prazo em epoch torna relevante qualquer elo em voo. `x_proximo.md:45,49`, `x_conferencia_1525.md:18`, `x_laudo_c26.md:15–18,38,43`.
3. Fazer **merge `--no-ff --no-commit` → resolver preservando o vivo → commit com `OBRA:` e recibo correspondente → deploy**, no mesmo ato. Confirmar o smoke da L-083 e registrar o resultado no RELATO. `x_leis_vivo.md:112,135,149`, `.claude/skills/raias-e-pouso/SKILL.md:17–19`, `x_conferencia_1525.md:18`, `x_laudo_c26.md:44`.
4. Fazer **`install --seco` → um dry do `detectar_par_relampago` sem `--apply`, com a contagem no RELATO → `install` → `check` verde**. O `check` confirma o host porque o `install` pode sair com `0` sem confirmar a gravação. O retroativo de 27/11 a 10/12 fica no BACKLOG. Se houver revert depois do install, restaurar com `crontab <arquivo guardado>`. O laudo registra que o render da main anterior falhava, por isso a volta usa o arquivo guardado. `x_conferencia_1525.md:14–18`, `x_laudo_c26.md:18–19,35,43`. [nao verificado]

**Horário e sombra.** Entre 17:00 e a sombra das 00:00, a janela informada fica fora da corrente da manhã. Isso não prova que a sombra esteja desocupada: o laudo registrou um `--rodar` em curso, com término `[nao verificado]`. O deploy normal exige o ensaio de hoje verde e consulta a sombra sem adquirir `sombra.lock`. Se for preciso refazer o ensaio, `--refazer` e `--bloco` precisam da trava. Com o ensaio válido e as condições do laudo cumpridas, o rito pode seguir nessa janela, sem esperar a próxima sombra agendada. O carimbo, a ocupação atual e a ausência de outro deploy estão `[nao verificado]`. `x_laudo_c26.md:16–17,30`, `bin/deploy.sh:132–149`, `bin/sombra.sh:20–23,542–565,568–583`.

**Observação do laudo.** A folga de 87 s pode virar estouro do orçamento até 08:42:05 nas medições simuladas de 13 e 14/12. O laudo coloca isso na fila e registra zero sobreposições na simulação. `x_laudo_c26.md:23–26`.

Nenhum passo do aval foi executado. Rodei apenas `linhas_libera_b3` em memória, sem escrever arquivos, rodar testes ou consultar banco. `bin/disjuntor.py:1015–1043`.

## 12/12 17:10 · sessao 1b3ac22332b9 · MAPA-LIGADO-1212-1640 · verificador · origem=Code

RESUMO: verde | bloqueia 0 | proximo: registrar a medida e a referencia da B em aval e fechar a linha da fatia | onde: x_backlog.txt:1189, x_backlog.txt:2423 [nao verificado]

**1. Números e causa.** Batem como classificação dos diffs. O anexo cobre 60 voltas em 18 obras. Das 24 com dado, 23 cairiam em `INTEIRA` por `Python novo`, mesmo com mapa fresco, e uma pode admitir recorte. O leitor compara o SHA do mapa com a candidata e devolve o primeiro motivo de inteira. Um `.py` adicionado dispara essa guarda antes da seleção, inclusive quando é teste. `x_aval.txt:1`, `x_ganho.md:3`, `x_ganho.md:7`, `bin/suite_impacto.py:111`, `bin/suite_impacto.py:232`, `bin/suite_impacto.py:236`, `bin/suite_impacto.py:263`

**Observação de prova.** A chamada da função real pela sonda, exigida pela L-003, está [nao verificado]. O anexo sustenta a classificação das 23 voltas, e a execução efetiva das suites está [nao verificado]. O recorte do `CRON-15/volta_c1` e o resultado das 36 voltas sem dado também estão [nao verificado]. `app/docs/LEIS.md:61`, `x_ganho.md:3`, `x_ganho.md:13`, `x_ganho.md:15`

**2. Lei, corte e coluna.** A opção A substitui integralmente o aval das 13:06, fecha só a fatia do gerador e preserva a guarda de `.py` novo e a inteira de pouso e pré-opus. A opção B fica registrada para consulta. Se for retomada, a exceção para teste Python novo conflita com o contrato vigente e precisa de aval que o altere. O registro cabe no commit de um marco, conforme L-106. `x_aval.txt:1`, `x_backlog.txt:2423`, `x_texto_b.txt:3`, `app/docs/PROMPTS.md:1683`, `app/docs/PROMPTS.md:3471`, `bin/suite.sh:266`, `app/docs/LEIS.md:62`, `app/docs/LEIS.md:132`

A medida e o ponteiro da B cabem na **4ª coluna, `aval`**, em `x_backlog.txt:1189`. A 3ª coluna, `estado`, já tem **1.447 caracteres** com os espaços laterais, acima dos 300 da L-109. A B literal tem 673 caracteres. Um registro que cabe em 193 caracteres, contando os espaços laterais, é o seguinte. `x_backlog.txt:1189`, `x_texto_b.txt:3`, `app/docs/BACKLOG.md:734`, `app/docs/LEIS.md:135`, `bin/backlog_estado.py:51`

> MAPA-LIGADO-1212-1640 (A), 12/12: 23/24 com dado → INTEIRA por Python novo com mapa fresco. B arquivada para quando a pista virar gargalo: logs/MAPA-LIGADO-1212-1306/ganho/texto_proposto.txt.

**3. Linhas e leitores.**

- **`x_backlog.txt:2423`** — começar a 3ª coluna com `**FECHADA** 12/12 pelo MAPA-LIGADO-1212-1640 (A)`, seguido do motivo curto. `DEVOLVIDA` e `espera o Ronald` ficam fora dos marcadores reconhecidos. O Stop, o handoff e o leitor de cabeças das raias usam o juiz de fechamento. `bin/hook_stop_fila1.py:66`, `bin/hook_stop_fila1.py:103`, `bin/hook_stop_fila1.py:176`, `bin/hook_stop_fila1.py:307`, `bin/handoff_sessao.sh:184`, `bin/rc_sem_colher.py:717`
- **`x_backlog.txt:1189`** — acrescentar o registro à célula `aval` existente. Nessa linha, `SAIU DA GRADE` está na descrição e `CONGELADA` está no aval. O juiz da fila procura o estado na terceira coluna, então essas frases não dão baixa mecânica. O indicador de inteiras por pouso lê recibos, janelas e merges. `app/docs/BACKLOG.md:1188`, `bin/hook_stop_fila1.py:176`, `bin/hook_stop_fila1.py:188`, `bin/suite_impacto_estado.py:28`, `bin/suite_impacto_estado.py:42`
- **`ORDEM-VIVA-TOPO` e `RAIAS`** — só precisam de ajuste se o fechamento mudar o topo ou a ordem vigente. Na cópia, o topo aponta para `ORDEM-VIVA-1012-1105`. O Stop e o handoff leem o ponteiro, e `rc_sem_colher.py` lê as raias. O ponteiro vivo está [nao verificado]. `app/docs/BACKLOG.md:8`, `app/docs/BACKLOG.md:9`, `bin/hook_stop_fila1.py:266`, `bin/handoff_sessao.sh:71`, `bin/rc_sem_colher.py:679`

A conferência ficou em leitura. Nenhum arquivo foi alterado, nenhum teste foi rodado e nenhum banco ou log de produção foi consultado. A presença do arquivo apontado para a B em produção está [nao verificado]. [nao verificado]

## 12/12 17:09 · sessao 3091d7384207 · DIA-DA-BATIDA-JUIZ-UNICO · verificador · origem=Code

RESUMO: bloqueia 2 | proximo: corrigir a validade do carimbo no complemento e registrar no TSV a PK aceita pelo juiz | onde: app/ponto/services/cartorio.py:1658

Conferi os 42 blobs do `x_diff_obra.patch` com a cópia. Todos batem com os prefixos do anexo. A atribuição independente ao commit `4c3c60062b9166179588070b7e8f9d875e2f1c24` e à base `7f73a7391c96f750cd43a91eef97c7acc2b70baa` fica [nao verificado] porque a cópia veio sem `.git`. `x_diff_obra.patch:1`

## BLOQUEIO

1. **O complemento aceita um carimbo nominal vencido quando o piso de adesão avança.** Em memória, adaptei a fixture da parcial com marco faltante. A primeira lavra gravou `FURO_SEM_COBRANCA`. Com o piso três dias depois da célula, o complemento contou `status_completaveis=1`. A lavra normal, com os mesmos insumos, gravou `FURO_PRE_ADOCAO` com outra impressão. O complemento extrai o marcador dos protestos antigos. Quando o carimbo nominal traz `marcador=None`, ele passa pela comparação mesmo quando o piso atual exigiria `pre_adocao:1`. Com `apply_`, esse caminho pode gravar o status junto ao protesto vencido. `app/ponto/services/cartorio.py:1653` `app/ponto/services/cartorio.py:1747` `app/ponto/services/cartorio.py:1001` `app/ponto/tests/test_dia_da_batida_resto35a8.py:491` `app/ponto/tests/test_dia_da_batida_resto35a8.py:530`

2. **O TSV do P13 avulso perde a testemunha aceita.** Em memória, acrescentei uma batida retratada às 05:50 à fixture que já tinha a viva das 06:00. O juiz devolveu `(True, 'slot', 2)`. O TSV devolveu `sim`, `slot_janela`, `fonte=sonda` e exibiu só a PK 1, retratada. A coleta descarta a testemunha retornada, ignora a chamada à janela feita de dentro do seletor e preenche a janela com a primeira batida da consulta bruta suplementar. Assim, a linha pode confirmar a materialização sem trazer a batida que a provou. `app/chamados/juizes.py:269` `app/chamados/juizes.py:302` `app/chamados/management/commands/medir_ramo_slot_celula.py:94` `app/chamados/management/commands/medir_ramo_slot_celula.py:110` `app/chamados/management/commands/medir_ramo_slot_celula.py:122` `app/ponto/tests/test_dia_da_batida_resto35a8.py:658`

## 1. Bloqueios da a22

| Ponto do laudo | Estado na a26 |
|---|---|
| **1. Complemento chamava o supra-juiz** | **Parcial.** A chamada a `classificar_dia` foi retirada do caminho do complemento. O teste exige zero chamadas no caso nominal e no de pré-adoção. A validade do carimbo ainda falha no sentido inverso, descrito no bloqueio 1. `app/ponto/services/cartorio.py:1653` `app/ponto/services/cartorio.py:1727` `app/ponto/tests/test_dia_da_batida_resto35a8.py:736` |
| **2. Grade julgava um lote e descartava a resposta** | **Fechado.** `turnos_para_grade` chama diretamente o carregador com a ata da montagem. O teste exige uma leitura para dois colaboradores e exatamente um pareamento por colaborador, com sua ata. A montagem intermitente usa duas passadas, uma para a reserva e outra para o resultado, e consome ambas. `app/ponto/turnos.py:3373` `app/ponto/tests/test_dia_da_batida_resto35a8.py:793` `app/escala/utils.py:1601` `app/escala/utils.py:2048` |

A pendência da **ata legada** fechou para o caso cobrado pela a22. O pulo nominal exclui o `FURO_PRE_ADOCAO` legado, e o teste exige relavra com a mesma impressão nominal. A retirada de **`Batida`** também fechou no código. A assinatura perdeu o parâmetro e o teste da porta confere que ela chama o corpo sem repassá-lo. `app/ponto/services/cartorio.py:1678` `app/ponto/tests/test_dia_da_batida_resto35a8.py:761` `app/ponto/services/cartorio.py:1275` `app/ponto/tests/test_dia_da_batida_resto35a8.py:535`

## 2. `minutos_previstos` e o teto

**Não muda.** Sem pendências, `_dia_j` é `dia`. Com pendências, `_dia_ate_o_teto` copia o dicionário, troca as colunas `missing` ainda pendentes por `None` e redefine apenas `celulas`, `n_ok` e `n_casadas`. O adaptador do supra acrescenta o insumo de dia sem trabalho e preserva o previsto. O supra normaliza ausente ou falso para `0`, com a mesma interpretação que as guardas do Cartório dão a esse valor. Os dois leitores recebem o mesmo previsto no julgamento. `app/ponto/services/cartorio.py:962` `app/ponto/services/cartorio.py:1652` `app/ponto/services/cartorio.py:1676` `app/ponto/services/cartorio.py:1376` `app/ponto/supra_juiz.py:80` `app/ponto/supra_juiz.py:248`

## 3. Universo de `ids_da_carga`

**Nos caminhos conferidos, o lote cobre quem a grade pede.** O reconciliador filtra as empresas e aplica `--limit` antes de construir a carga e iterar a mesma lista. O calendário monta a carga com o próprio colaborador. O histórico pré-carregado pelo reconciliador pode ter mais colaboradores que a seleção final, todos das empresas pedidas. O carregador só julga os `ids` solicitados na chamada. `app/ponto/management/commands/reconciliar_grade.py:86` `app/ponto/management/commands/reconciliar_grade.py:121` `app/ponto/management/commands/reconciliar_grade.py:128` `app/colaboradores/services/calendario.py:354` `app/colaboradores/services/calendario.py:456` `app/ponto/turnos.py:3181`

A API interna aceita um `cid` fora de `_colabs` e aceita um lote misto, pois a consulta filtra por PK. Se o `cid` faltar no histórico, o resultado da grade é vazio. Se a carga receber PKs de várias empresas, pode ler essas marcas, mas julga só o `cid` pedido. Não encontrei um chamador da grade que passe um colaborador fora da própria carga. `app/ponto/turnos.py:3320` `app/ponto/turnos.py:3168` `app/ponto/turnos.py:3181` `app/ponto/turnos.py:3377` `app/escala/utils.py:1584`

**Chamam sem `ids_da_carga`** o P13 avulso, o propositor e o pré-julgamento do reconciliador. Em `turnos.py`, também chamam sem ele `turnos_do_colab`, `dia_das_batidas`, `dias_das_batidas_identificadas`, `dia_do_turno_da_batida`, `marcacoes_cruas_por_dia`, as duas vias de `julgar_evento_da_batida` e as duas cargas de `_turnos_e_dias`. `app/chamados/juizes.py:299` `app/ponto/propositor.py:364` `app/ponto/management/commands/reconciliar_grade.py:90` `app/ponto/turnos.py:1876` `app/ponto/turnos.py:3060` `app/ponto/turnos.py:3069` `app/ponto/turnos.py:3100` `app/ponto/turnos.py:3137` `app/ponto/turnos.py:3264` `app/ponto/turnos.py:3266` `app/ponto/turnos.py:3355` `app/ponto/turnos.py:3363`

## 4. Escritores, leitores e eixo temporal

| Campo | Quem escreve e quem lê |
|---|---|
| `saida_sem_entrada.data`, `hora_tentativa`, `data_evento` | As APIs põem no contexto o dia julgado da tentativa e o confirmam pela batida gravada. `hora_tentativa` é a hora civil local da recepção. A emissão grava `data_evento` na pergunta. Plantio e P13 de `hora` leem esse dia, com o contexto como fonte legada. `data_hora` compara o instante declarado. `app/api/views.py:628` `app/api/views.py:738` `app/api/views_core.py:617` `app/api/views_core.py:727` `app/chamados/services/disputa_emissao.py:461` `app/chamados/services/materializacao.py:634` `app/chamados/juizes.py:278` `app/chamados/juizes.py:413` |
| `Batida.pk`, `colaborador_id`, `timestamp`, `tipo`, `retratada_em`, `pergunta_origem_id` | A porta grava colaborador, instante e tipo, e a retratação anota `retratada_em`. A materialização anota a origem. C6 lê origem para o vínculo e colaborador, instante e tipo para a janela. P13 de `hora` confirma a PK viva pelo mapa. O desvio mede minutos de relógio local desde a meia-noite do dia julgado. O fuso padrão é `America/Sao_Paulo`, com `USE_TZ`. `app/ponto/registro_batida.py:223` `app/ponto/registro_batida.py:342` `app/chamados/services/materializacao.py:1760` `app/chamados/services/carga_pergunta_viva.py:111` `app/chamados/juizes.py:246` `app/chamados/juizes.py:302` `app/chamados/services/desvio_escala.py:59` `app/config/settings/base.py:94` |
| `Turno.data_turno`, `dias_por_pk`, piso | `turnos.py` escreve o dia do turno e projeta o mapa por PK. O sinal do save passa o mapa ao Cartório. O callback pós-commit relê pela porta. Adesão toma o primeiro dia do histórico vivo. Propositor, reconciliador, retroativo, supra, autópsia e abandono leem o mapa, o piso ou o dia do turno. `app/ponto/turnos.py:330` `app/ponto/turnos.py:3114` `app/ponto/turnos.py:3172` `app/ponto/signals.py:28` `app/ponto/signals.py:166` `app/ponto/services/cartorio.py:2447` `app/ponto/services/adesao.py:28` `app/ponto/propositor.py:364` `app/ponto/management/commands/reconciliar_grade.py:94` `app/ponto/management/commands/emitir_furo_retroativo.py:70` `app/ponto/management/commands/supra_juiz.py:118` `app/ponto/management/commands/e6_piso_autopsia.py:67` `app/ponto/management/commands/marcar_abandono_provisorio.py:57` |
| Grade, `impressao`, `ata`, `protestos`, `veredito`, `veredito_via`, `julgada_em`, status | A grade escreve previsto, realizado, colunas, órfãs e cobertura da jornada. Para a impressão, o Cartório usa as marcas da vizinhança civil e lê DNA, cobertura, chamados e fio. Para `n_bat`, usa as marcas atribuídas ao dia. A porta grava a lavra e o carimbo. O complemento relê a impressão e os protestos. A retenção relê veredito e protestos. `app/escala/utils.py:1352` `app/escala/utils.py:1953` `app/escala/utils.py:2214` `app/ponto/services/cartorio.py:1593` `app/ponto/services/cartorio.py:1643` `app/ponto/services/cartorio.py:1655` `app/ponto/services/cartorio.py:2201` `app/ponto/portas/celula.py:1286` `app/ponto/portas/celula.py:1374` `app/folha/export.py:1430` |
| `dia_da_jornada`, detalhe de rubricas, mensal | O motor publica `dia_da_jornada[id(periodo)]` nos próprios objetos do resultado. A projeção de folga e o DIFF leem essa identidade. `do_dia` fornece `previsto_min`, `dia_de_trabalho` e `pontualidade`, que o DIFF exibe. O fechamento grava o mensal que a consulta guardada e a folha leem. `app/ponto/motor_calculo_v2.py:2744` `app/ponto/motor_calculo_v2.py:3011` `app/ponto/calculador/alimentacao.py:377` `app/ponto/calculador/regras.py:767` `app/ponto/management/commands/diff_calculador.py:158` `app/ponto/management/commands/diff_calculador.py:220` `app/ponto/services/fechamento.py:1369` `app/folha/export.py:819` |

## 5. Juízes restantes, exceções e motor

- **No diff**, D/D+1 delimita candidatas por hora civil. A aceitação usa o mapa por PK. O `except Exception` do P13 já existia, e a avaliação do slot agora fica fora dele. O núcleo e o reconciliador acrescentam `ValueError` por falta de dia. A projeção por identidade passa a expor `KeyError` quando falta um período no mapa. A guarda do complemento e a consulta suplementar do TSV têm os defeitos descritos nos bloqueios. `app/chamados/juizes.py:285` `app/chamados/juizes.py:834` `app/ponto/calculador/nucleo.py:124` `app/ponto/management/commands/reconciliar_grade.py:98` `app/ponto/calculador/alimentacao.py:390` `x_diff_obra.patch:1`
- **FILA da base.** Restam **35 sítios `J`**, em 30 registros, e a célula estrutural segue vermelha. Exemplos são a data civil no gate de férias do TXT, o fallback de `DiaPago`, a sequência sem pares do oráculo, a escolha posicional de completude e a herança de jornada do motor. A projeção civil para marca sem turno reclamante também já existia dentro do juiz. A obra-mãe ainda deve a meta `0` do aval. `app/ponto/tests/test_contract_no_batida_date.py:255` `app/ponto/tests/test_contract_no_batida_date.py:265` `app/ponto/tests/test_contract_no_batida_date.py:306` `app/ponto/tests/test_contract_no_batida_date.py:329` `app/ponto/tests/test_contract_no_batida_date.py:413` `app/core/contratos_estruturais.py:225` `app/ponto/turnos.py:3114` `app/ponto/propositor.py:277` `x_aval_1750.txt:1`
- **`motor_calculo_v2.py` está intocado no diff fornecido.** A igualdade independente do arquivo com o blob da base fica [nao verificado]. `x_diff_obra.patch:1`

## 6. Mutantes e força das provas

- **Sobreviveu no recorte local** o mutante que remove só a guarda de `marcador is False` no complemento. Passaram os dez testes dirigidos de Cartório, incluindo previsto zero, as duas parciais e a ata legada. O teste de previsto zero verifica a **lavra** de `PREVISTO_COM_DIA_INDEFINIDO`; o teste do **complemento** exercita os marcadores `True` e `None`. O resultado desse mutante na suíte inteira fica [nao verificado]. `app/ponto/services/cartorio.py:1660` `app/ponto/tests/test_dia_da_batida_resto35a8.py:453` `app/ponto/tests/test_dia_da_batida_resto35a8.py:736`
- O anexo da a25 registra **402 verdes** na candidata e quatro mutantes mortos. Na cópia, passaram 36 testes dos três módulos em memória que carregaram. O módulo do selo depende de `django.test`, ausente neste ambiente. Executei seu contador por AST e todas as contagens da tabela bateram, incluindo **90** no C6. A suíte Django inteira da a26 fica [nao verificado]. `x_red_a25.txt:1` `x_red_a25.txt:5` `app/chamados/tests/test_e4c_f5_duble_conforme.py:8` `app/chamados/tests/test_e4c_f5_duble_conforme.py:20` `app/chamados/tests/test_e4c_f5_duble_conforme.py:40`
- O noturno do C6 conserva os dois `assertFalse`, agora com o mapa por PK injetado. O apoio avulso deriva dia civil no dublê, e a prova do juiz real em `ponto` cobre a escolha **vinculada**, com e sem carga. Já o caso avulso com três candidatas injeta os dois mapas. O teste da grade substituiu a expectativa da chamada redundante por uma verificação de corte e identidade do lote. A prova de leitura única usa ORM e pareador dublados. Contagem de SQL em produção [nao verificado]. `app/chamados/tests/test_e3_c8b_sem_banco.py:432` `app/chamados/tests/e3_c8b_apoio.py:135` `app/ponto/tests/test_dia_da_batida_resto35a8.py:580` `app/chamados/tests/test_c6_p13_sem_banco.py:88` `app/chamados/tests/test_e3_c8b_sem_banco.py:585` `app/ponto/tests/test_dia_da_batida_resto35a8.py:793`

## 7. Folha, TXT e competência

- **O conteúdo de um TXT futuro pode mudar pela retenção.** A relavra de `FURO_PRE_ADOCAO` para `FURO_SEM_COBRANCA` conserva `furo` e perde a dispensa de retenção por código. Esse resultado entra na classificação que o export lê. Mudança de veredito ou ata também pode acionar recálculo mensal. Em `--apply`, abandono provisório pode abrir faltas em datas diferentes, a partir do dia do turno, sujeitas à aprovação. `app/ponto/tests/test_dia_da_batida_resto35a8.py:230` `app/ponto/tests/test_dia_da_batida_resto35a8.py:243` `app/ponto/supra_juiz.py:49` `app/folha/export.py:1373` `app/folha/export.py:1430` `app/folha/export.py:869` `app/ponto/portas/celula.py:1073` `app/ponto/portas/celula.py:1124` `app/ponto/management/commands/marcar_abandono_provisorio.py:57` `app/ponto/management/commands/marcar_abandono_provisorio.py:72`
- **Os números do DIFF e da autópsia podem mudar.** Ambos passaram a agrupar pelo dia julgado. A projeção de folga também entra na lavra `oraculo`, em savepoint, enquanto o export lê `DiaPago` da versão `motor`. Na competência guardada, o DIFF lê o mensal gravado e o fechamento mantém a guarda de escrita. Qualquer diferença efetiva de valor de folha, linha de TXT ou competência já exportada fica [nao verificado]. `app/ponto/management/commands/diff_calculador.py:93` `app/ponto/management/commands/diff_calculador.py:175` `app/ponto/management/commands/e6_piso_autopsia.py:67` `app/ponto/services/fechamento.py:1085` `app/ponto/services/fechamento.py:1473` `app/ponto/services/fechamento.py:1505` `app/folha/porta_export.py:290`

## 12/12 17:05 · sessao b9fbe542ec85 · INTERVALO-ABAIXO-DO-MINIMO-1112-0912 · verificador · origem=Code

RESUMO: bloqueia 4 | proximo: preservar as recusas de 15 min, alinhar a validação do Admin, completar os testes de aceite e fechar os selos | onde: app/escala/models.py:617

Os 12 arquivos alterados batem com os hashes de conteúdo do diff fornecido. A associação da árvore inteira ao commit e à base está [nao verificado]. O anexo registra 650 testes com `rc=0`, 27 pulados e 13 falhas esperadas. `x_diff_base_c31b.patch:1` · `x_red_c31b.txt:1` [nao verificado]

## BLOQUEIO — contrato final

| Entrega | Estado e prova |
|---|---|
| **1. Guarda de cadastro** | **Parcial.** `save()` chama `full_clean()`, e a guarda usa `intervalo_cadastrado(self, data)` com as pontas do mesmo dia. Há testes de save para 0/59/60 no padrão, 59/60 no HPD, dispensa no padrão e no HPD de segunda, os quatro HPDs falsos e a geometria. O zero no HPD fixo é provado no leitor, e a dispensa no fim de semana ficou sem prova. A faixa de 15 min também mudou em duas direções. Um HPD de folga com 5 h e pausa explícita de 10 min, antes recusado, agora é pulado. Um HPD trabalhável de 5 h em modo fixo sem pausa, antes aceito, agora é recusado, embora o contrato tenha posto essa ampliação na fila. `app/escala/models.py:583` · `app/escala/models.py:617` · `app/escala/models.py:627` · `app/escala/models.py:817` · `app/escala/tests/test_intervalo_piso_art71_cadastro.py:13` · `app/escala/tests/test_intervalo_piso_art71_cadastro.py:105` · `app/escala/tests/test_hpd_art71.py:71` · `app/escala/tests/test_hpd_art71.py:107` · `app/ponto/tests/test_o62_pausa_sem_marco_no_dia.py:205` · `x_diff_base_c31b.patch:1` · `x_contrato_laco_c30.md:24` |
| **2. Lista única do DP** | **Parcial.** O GET usa a data civil local, seleciona os tipos com vínculo vigente por `pk__in` e projeta o gerador da guarda. O quadro mostra a 157 uma vez com dois vínculos, mantém a linha ao encontrar HPD ilegível e fica oculto ao supervisor. O filtro implementa as duas pontas inclusivas. O teste prova o fim no próprio dia, mas a fixture da 157 usa `duracao`, embora o aceite peça `fixo`, e nenhum vínculo que o GET exige começa em `HOJE`. `app/escala/views.py:120` · `app/escala/alimentacao.py:227` · `app/relatorios/pendencias.py:135` · `app/templates/escala/tipos_lista.html:30` · `app/relatorios/tests/test_intervalo_piso_art71_cadastro.py:129` · `app/relatorios/tests/test_intervalo_piso_art71_cadastro.py:144` · `app/relatorios/tests/test_intervalo_piso_art71_cadastro.py:173` · `app/relatorios/tests/test_intervalo_piso_art71_cadastro.py:193` · `app/relatorios/tests/test_intervalo_piso_art71_cadastro.py:277` |
| **3. Recusa com mensagem no Admin** | **Parcial.** O formulário pode validar um turno de 9 h em modo `duracao`, com 60 min e um HPD de 59 min. O `save()` deriva `fixo` pelo par do HPD e a segunda validação recusa os 59 min. `save_model()` deixa a exceção escapar, caminho de 500 por leitura estática. A base já recusava esse HPD na validação do formulário, pois media o par do HPD independentemente do modo. POST no Django [nao verificado]. `app/escala/admin.py:11` · `app/escala/services/cadastro_tipo.py:376` · `app/escala/models.py:809` · `app/ponto/juiz_batida.py:147` · `x_diff_base_c31b.patch:1` |
| **4. Fecho** | **Parcial.** Por inspeção, a c30 falha nos testes novos dos HPDs falsos e da sobreposição. O anexo dá GREEN e quatro mutantes mortos, mas só identifica os mutantes por número. A execução dos REDs contra a c30, a correspondência M1–M4, a suíte inteira, a conferência da triagem pelo Code e o Opus final novo sobre a mesma árvore estão [nao verificado]. As provas do leitor histórico e do DNA livre estão na cópia. O diff não traz arquivos de fixture de produção. A restauração exata das fixtures da c14 está [nao verificado]. `x_delta_c30_c31b.patch:1` · `x_red_c31b.txt:1` · `x_contrato_laco_c30.md:19` · `app/ponto/tests/test_o62_pausa_sem_marco_no_dia.py:157` · `app/ponto/tests/test_o62_pausa_sem_marco_no_dia.py:231` · `x_aval_desenho_1225.txt:1` |

## Laudo c30 e geometria

- **HPDs falsos — fechado** no `save()` e no quadro. `[]`, `False`, `0` e `""` agora recebem erro de mapa. `None` e `{}` continuam válidos quanto à forma e o teste confirma que ambos são gravados e relidos. O GET prova código e motivo para cada falso, mantendo a 157. `app/escala/models.py:696` · `app/escala/tests/test_hpd_art71.py:107` · `app/relatorios/tests/test_intervalo_piso_art71_cadastro.py:277`
- **SDF — fechado para este aceite, exceção automática na FILA.** Com a flag desligada, a semanal trabalhável de jornada longa e pausa zero é recusada e entra no quadro. A sonda traz `campos_sdf: []`. A tela orienta a conferência manual. `x_contrato_laco_c30.md:9` · `x_sonda_prod_1606.txt:40` · `app/escala/models.py:583` · `app/templates/escala/tipos_lista.html:35`
- **Sobreposição — fechada na origem.** O `save()` recusa a duplicação de `12:00–12:30` e o teste exige a mensagem e confirma que nada foi gravado. Se um legado com esses dois pares já estiver gravado, o quadro ainda soma 30 + 30 e o omite, pois chama o gerador do piso, enquanto `clean()` chama a geometria separadamente. A sonda encontrou zero sobreposições. `app/escala/models.py:347` · `app/escala/models.py:677` · `app/escala/tests/test_intervalo_piso_art71_cadastro.py:63` · `app/ponto/juiz_batida.py:151` · `app/relatorios/pendencias.py:135` · `x_sonda_prod_1606.txt:24`

| Caso | Comportamento |
|---|---|
| Virada e pausas contíguas | Mede cada ponta em minutos relativos à entrada, módulo 24 h. `19–07`, com `23:45–00:15` e `00:15–00:45`, passa. O início da segunda pode coincidir com o fim da primeira. `app/escala/models.py:672` · `app/escala/models.py:687` · `app/escala/tests/test_intervalo_piso_art71_cadastro.py:74` |
| Segundo par fora do turno ou pares em ordem invertida | O segundo fora da janela é recusado com as próprias pontas na mensagem. Um segundo par inteiramente anterior ao primeiro é recusado como sobreposição. O teste cobre ambas as recusas. `app/escala/models.py:677` · `app/escala/tests/test_intervalo_piso_art71_cadastro.py:63` |
| Um par só | Primeiro par completo passa pela geometria e pelo piso aplicável. Segundo par escalar isolado, sem par completo no HPD, deixa o `save()` derivar `duracao`. O teste preserva o DNA livre e os 60 min históricos nesse caso. `app/escala/models.py:304` · `app/escala/models.py:662` · `app/escala/models.py:809` · `app/escala/tests/test_intervalo_piso_art71_cadastro.py:164` |
| Par pela metade | O leitor ignora meio par escalar. O wizard ainda limpa as duas pontas do segundo se faltar uma. O HPD com só `hii` ou `hfi` recebe erro de forma. `app/escala/models.py:274` · `app/escala/models.py:723` · `app/escala/services/cadastro_tipo.py:234` · `app/escala/tests/test_horarios_por_dia.py:80` |

A base aceitava, por exemplo, `08–17` com primeiro par `12–13` e segundo `16:45–17:15`. A c31b recusa o segundo par. Na sonda, só o 548 tem dois pares, `09:15–10:40` e `14:15–15:40`, separados e em ordem. As pontas do turno do 548 e a aceitação de todos os cadastros vigentes após a mudança estão [nao verificado]. A trinca `fixo, 0, false` vem sob o rótulo `590`. Sua associação ao código 157 está [nao verificado]. `x_diff_base_c31b.patch:1` · `app/escala/models.py:677` · `x_sonda_prod_1606.txt:8` · `x_sonda_prod_1606.txt:33`

## HPD ilegível nas portas de escrita

- **Admin, erro de forma.** Quando o valor chega como não mapa ao `ModelForm`, `clean()` já levanta a mensagem antes de `save_model()`. O caminho de 500 acima é o da recusa posterior por divergência de modo. O POST real para cada um dos quatro valores está [nao verificado]. `app/escala/admin.py:7` · `app/escala/services/cadastro_tipo.py:376` · `app/escala/models.py:347` · `app/escala/models.py:696`
- **Wizard e chamado de folga.** O wizard normaliza JSON não mapa para `{}`. Se a validação do modelo receber um HPD legado preservado ou encontrar outro erro, o wizard devolve a mensagem pela resposta da ação. O chamado de folga preserva o HPD e também traduz `ValidationError` em mensagem. Uma chamada direta a `salvar_tipo` para personalizada com não mapa verdadeiro pode falhar em `.items()` antes da normalização. O wizard já normalizou o valor nesse ponto. `app/escala/views_wizard.py:53` · `app/escala/views_wizard.py:108` · `app/escala/services/cadastro_tipo.py:45` · `app/escala/services/cadastro_tipo.py:219` · `app/escala/services/cadastro_tipo.py:267` · `app/chamados/services/limbo_folgas.py:91` · `app/chamados/views.py:433`
- **Save, cópia e derivação.** `save()` e `objects.create()` propagam `ValidationError` ao chamador. A cópia do Plano omite HPD e traduz eventual exceção em mensagem. A derivação clona o HPD legado e pode abortar no `save()` dentro da transação. O chamador encontrado é um comando de gestão, onde isso é exceção de CLI. Um endpoint HTTP dessa derivação está [nao verificado]. `app/escala/models.py:817` · `app/escala/services/cadastro_tipo.py:391` · `app/escala/views.py:155` · `app/escala/services/cadastro_tipo.py:425` · `app/escala/services/escala_auto_executor.py:102` · `app/escala/management/commands/ajustar_escalas_auto.py:95`

## Escritores, leitores e efeito nos números

| Dado ou função | Escrita, leitura, unidade e dia |
|---|---|
| Pontas, pares, HPD, ciclo e CSVs | Wizard/serviço e Admin gravam o cadastro. `_hpd_declara_intervalo` alimenta a derivação de modo no `save()`. `_validar_forma_horarios_por_dia` valida o mapa inteiro. `_intervalos_para_validar` usa `eh_dia_trabalho`, `_override_do_dia` e `marcos_do_dia` nos sete weekdays da segunda de referência, com o mesmo dia para as pontas e o juiz. São horários civis e weekdays `0–6`. Em `12x36`/`24x48`, a fase mora no vínculo e a guarda considera os sete weekdays possíveis. `app/escala/views_wizard.py:18` · `app/escala/services/cadastro_tipo.py:219` · `app/escala/models.py:203` · `app/escala/models.py:224` · `app/escala/models.py:599` · `app/escala/models.py:843` · `app/core/datas_cravadas.py:39` |
| Modo, duração, flag e jornada | `save()` deriva `fixo`/`duracao`. Wizard e Admin podem gravar a duração em minutos, e o Admin pode gravar a flag. `intervalo_cadastrado` lê duração ou soma as pausas do dia. `violacoes_intervalo_piso_legal` aplica a tabela à jornada bruta das pontas e lê a flag para dispensar 60. A guarda vira erro e o relatório vira linha. `minutos_jornada` é outro dado, derivado na criação pelo serviço nos ciclos previstos e lido pelo C2. `app/escala/models.py:103` · `app/escala/models.py:577` · `app/escala/models.py:630` · `app/escala/models.py:809` · `app/escala/services/cadastro_tipo.py:240` · `app/escala/services/cadastro_tipo.py:279` · `app/ponto/juiz_batida.py:136` · `app/escala/services/cadastro_realidade.py:311` |
| Vigência, acesso, identidade e quadro | A porta de vínculo grava FK, início, fim e `ativa`. O GET lê esses campos uma vez para o dia civil local. Vínculo inativo com fim cobrindo o dia entra, e inativo sem fim fica fora. Setores ativos alimentam `tem_perfil`, que aceita DP e o alias `dp_rh`. O quadro lê PK, código, descrição, editabilidade e permissão de edição. A view e o relatório montam a projeção em memória. `app/colaboradores/services/vinculo.py:276` · `app/colaboradores/services/vinculo.py:289` · `app/colaboradores/services/vinculo.py:639` · `app/colaboradores/mixins.py:78` · `app/colaboradores/mixins.py:126` · `app/escala/views.py:120` · `app/escala/alimentacao.py:227` · `app/templates/escala/tipos_lista.html:41` |
| Data e DNA da célula | `montar_dna` congela modo e marcos. A porta da célula grava o DNA e a data. `periodos_do_dia` lê o DNA livre e os minutos históricos com `celula.data`, o dia civil de início do turno. A chamada histórica sem data usa `date.today()`. `app/ponto/management/commands/gerar_celulas.py:73` · `app/ponto/portas/celula.py:341` · `app/ponto/juiz_batida.py:170` · `app/ponto/juiz_batida.py:410` |

**Com os mesmos dados, a leitura estática indica números preservados.** Motor e calculador seguem pelo leitor histórico sem data. As pausas batidas vêm da ata, e o C2 continua subtraindo os minutos históricos do DNA livre. O espelho lê a apuração. O TXT recebe mês e ano, recalcula em leitura e registra a exportação pela porta existente. Uma edição efetivamente gravada pode mudar insumos pela regeneração e invalidação mensal já existentes. Diferença em rubrica, espelho ou TXT de produção [nao verificado]. `app/ponto/motor_calculo_v2.py:769` · `app/ponto/motor_calculo_v2.py:935` · `app/ponto/calculador/alimentacao.py:471` · `app/ponto/juiz_batida.py:419` · `app/escala/services/cadastro_realidade.py:300` · `app/relatorios/pdf_espelho.py:174` · `app/folha/views.py:113` · `app/folha/views.py:182` · `app/folha/views.py:266` · `app/escala/services/cadastro_tipo.py:309` · `app/escala/services/cadastro_tipo.py:362`

**Há um juiz do piso e duas leituras de minutos.** Para HPD de 15 min e par escalar de 60, o juiz datado entrega 15 ao cadastro e o leitor histórico entrega 60 ao DNA livre. Os testes distinguem as duas respostas e preservam número e fonte. O leitor do previsto líquido também existe na base, para os minutos já descontados. O diff traz guarda, quadro, testes e registros de censo. Pautas, reacendimento, fecho local e fábrica ficaram fora do diff, conforme os avais. `app/escala/models.py:583` · `app/escala/models.py:633` · `app/ponto/juiz_batida.py:136` · `app/ponto/juiz_batida.py:159` · `app/ponto/tests/test_o62_pausa_sem_marco_no_dia.py:157` · `app/ponto/tests/test_o62_pausa_sem_marco_no_dia.py:188` · `app/escala/utils.py:2358` · `x_diff_base_c31b.patch:1` · `x_aval_1615.txt:1`

## Mutantes e FILA

- **Dois mutantes sobrevivem por inspeção dos testes do diff.** Restringir a dispensa a padrão e HPDs de segunda a sexta passa, pois sábado e domingo são testados com a flag desligada. Exigir início `< hoje` no GET passa, pois todos os vínculos exigidos começaram antes de `HOJE`. Execução desses dois mutantes [nao verificado]. `app/escala/tests/test_hpd_art71.py:71` · `app/relatorios/tests/test_intervalo_piso_art71_cadastro.py:94` · `app/relatorios/tests/test_intervalo_piso_art71_cadastro.py:153` · `app/relatorios/tests/test_intervalo_piso_art71_cadastro.py:179`
- **Verde sem chegar ao piso.** O teste de `'00'` prova que `clean()` aceita a chave. O leitor busca `'0'` ou `0`, e a fixture sem pontas escalares deixa o piso sem jornada para julgar. A prova positiva da base de HPD legal via `full_clean()` foi substituída por provas de `save()`. No O62, o resultado esperado de sexta/sábado segue 90/60 com número e fonte. A fixture de sábado agora declara 15, o que distingue a leitura histórica da datada. `app/escala/tests/test_hpd_art71.py:12` · `app/escala/models.py:224` · `app/escala/models.py:627` · `app/escala/tests/test_hpd_art71.py:71` · `app/ponto/tests/test_o62_pausa_sem_marco_no_dia.py:157` · `x_diff_base_c31b.patch:1`
- **FILA do contrato.** Exceção automática SDF e cadastro de mínimos por CCT ficam nas obras nomeadas. Também ficam na fila a queda antiga do Plano com CSV `'0,7'`, demais CSVs e folgas ilegíveis, chave `'00'`, personalizada vazia, diagnóstico do meio par escalar e agregação de erros. A autorização para ampliar a faixa dos 15 min fica na fila. A ampliação já presente no diff integra o bloqueio 1. `x_contrato_laco_c30.md:23` · `x_contrato_laco_c30.md:24` · `app/templates/escala/tipos_lista.html:116` · `app/escala/models.py:416` · `app/escala/models.py:849` · `app/relatorios/pendencias.py:149`

## 12/12 17:02 · sessao adb17ed84eb8 · SAIDA-NOTURNA-NO-DIA-CERTO · construtor · origem=Code

RESUMO: vermelho 1 | proximo: tratar a entrada de A8 em volta autorizada | onde: app/core/tests/testes_sem_relogio.txt:151

### O que mudou

- Retirei somente a linha de `test_a27_recusa_com_dono.py`. A execução isolada do selo estático ainda aponta `test_selo_a8_autor.py`, que já congela o relógio e cuja entrada ficou fora da remoção autorizada. [Lista:24](/home/ronald/wt-codex-saida-noturna-no-dia-certo-165843/app/core/tests/testes_sem_relogio.txt:24) · [A8:28](/home/ronald/wt-codex-saida-noturna-no-dia-certo-165843/app/chamados/tests/test_selo_a8_autor.py:28) · [Selo:74](/home/ronald/wt-codex-saida-noturna-no-dia-certo-165843/app/core/tests/test_selo_teste_sem_relogio.py:74)
- Corrigi o dublê da cascata com `via_resolucao=''` e `VIA_FATO_OCUPADO`. Acrescentei uma colisão com outra pergunta pronta na disputa para exercitar a guarda. As asserções originais foram preservadas e o teste passou isoladamente. [Dublês:272](/home/ronald/wt-codex-saida-noturna-no-dia-certo-165843/app/chamados/tests/test_e4b_c4v7_memoria.py:272) · [Asserções:287](/home/ronald/wt-codex-saida-noturna-no-dia-certo-165843/app/chamados/tests/test_e4b_c4v7_memoria.py:287) [nao verificado]

### Itens 2 e 3

**2. Sim.** O receiver está registrado para `PerguntaDisputa`. O modelo declara `via_resolucao` com padrão vazio e `VIA_FATO_OCUPADO` como constante da classe. O ramo `raw` retorna antes das duas leituras. [Receiver:241](/home/ronald/wt-codex-saida-noturna-no-dia-certo-165843/app/chamados/signals.py:241) · [Campo:3082](/home/ronald/wt-codex-saida-noturna-no-dia-certo-165843/app/chamados/models.py:3082) · [Constante:3008](/home/ronald/wt-codex-saida-noturna-no-dia-certo-165843/app/chamados/models.py:3008)

**3. O censo estático encontrou zero outros dublês incompletos chegando às implementações reais.**

- `_becos_post_save_pergunta` recebe os dois dublês da cascata. [Cascata:272](/home/ronald/wt-codex-saida-noturna-no-dia-certo-165843/app/chamados/tests/test_e4b_c4v7_memoria.py:272)
- `carimbar` e `_carimbar_recusa` recebem os dois atributos no ensaio D2. Os dublês OS6 que executam `carimbar` real carregam as constantes do modelo e recebem a via da fábrica de perguntas. [D2:47](/home/ronald/wt-codex-saida-noturna-no-dia-certo-165843/app/chamados/tests/test_carimbo_colisao_d2_sem_banco.py:47) · [OS6 chamados:358](/home/ronald/wt-codex-saida-noturna-no-dia-certo-165843/app/chamados/tests/test_os6_relogio_memoria.py:358) · [OS6 ponto:203](/home/ronald/wt-codex-saida-noturna-no-dia-certo-165843/app/ponto/tests/test_os6_turno_aberto_saida.py:203) · [Fábrica:35](/home/ronald/wt-codex-saida-noturna-no-dia-certo-165843/app/chamados/tests/duble_pergunta.py:35)

### Mutante

Apliquei o patch abaixo em memória. Sem a guarda, a cascata acrescentou `('fechar', 10)` e falhou na asserção original da ordem das chamadas. [Asserção:288](/home/ronald/wt-codex-saida-noturna-no-dia-certo-165843/app/chamados/tests/test_e4b_c4v7_memoria.py:288) [nao verificado]

```diff
--- a/app/chamados/signals.py
+++ b/app/chamados/signals.py
@@ -247,10 +247,6 @@
     def _fechar():
         from core.observ import engolir
         with engolir('chamados.signals', 'fechar_beco_da_disputa', disputa_id=disputa_id):
-            if instance.via_resolucao == instance.VIA_FATO_OCUPADO:
-                from chamados.services.materializacao import perguntas_prontas_da_disputa
-                if perguntas_prontas_da_disputa(instance.disputa).exists():
-                    return
             from chamados.services.becos import fechar_beco_da_disputa
             fechar_beco_da_disputa(disputa_id)
     transaction.on_commit(_fechar)
```

Suite inteira, execução do `post_save` com ORM real e certificação pelo Code e pelo opus [nao verificado]. [nao verificado]

## 12/12 17:01 · sessao 58c46c3db8a2 · DIA-DA-BATIDA-JUIZ-UNICO · construtor · origem=Code

RESUMO: verde 1 | proximo: certificação pelo Code e pelo Opus | onde: app/chamados/tests/test_e4c_f5_duble_conforme.py:20

O contador da cópia deu **89 na base `7f73a7391` e 90 na a25**. A única alteração desta volta foi atualizar `ASSERTS_MAIN` de 89 para 90. A cobertura das duas situações foi preservada. [Tabela](chamados/tests/test_e4c_f5_duble_conforme.py:20) · [Contador](chamados/tests/test_e4c_f5_duble_conforme.py:40)

Na tabela abaixo, as linhas da base são de `7f73a7391:app/chamados/tests/test_e3_c8b_sem_banco.py`.

| Caso | O que saiu | O que entrou e o que prova |
|---|---|---|
| Noturno com carga | A execução direta do `assertFalse` da base, linha 440. | O mesmo `assertFalse` recebe o dia julgado pelo PK da batida, com o relógio da carga fixado em `ts`. Continua provando que a pergunta encerra com a batida vinculada. [Teste](chamados/tests/test_e3_c8b_sem_banco.py:432) |
| Noturno avulso | `assertFalse(pergunta_viva(p, hoje=tarefa.ini))`, base linha 442. | O mesmo resultado com `agora=ts` explícito e o mapa de dias fornecido pelo dublê. O uso do juiz real para escolher a plantada pelo dia julgado está coberto em `ponto`, nos caminhos avulso e com carga. [C6](chamados/tests/test_e3_c8b_sem_banco.py:445) · [Juiz real](ponto/tests/test_dia_da_batida_resto35a8.py:580) |
| Pré-carga da grade | `carregar_janela.assert_called_once_with(colab, ate=AGORA)`, base linha 581. | O caminho atual passa o corte `AGORA` e o lote da janela diretamente ao juiz. O teste de `ponto` verifica uma única leitura para dois colaboradores e um julgamento por colaborador com a respectiva ata. Essa é a prova do comportamento que a chamada antiga protegia. [Implementação](ponto/turnos.py:3373) · [Corte](chamados/tests/test_e3_c8b_sem_banco.py:585) · [Leitura única](ponto/tests/test_dia_da_batida_resto35a8.py:793) |
| Chamada ao juiz da grade | A forma anterior de `juiz.assert_called_once_with(...)`, base linha 582. | A chamada única continua conferindo colaborador, período, vínculos, ata, corte e dados já lidos. Agora também confere `ids_da_carga=carga._colabs`. [Teste](chamados/tests/test_e3_c8b_sem_banco.py:585) |
| Identidade do lote | — | Entrou `self.assertIs(juiz.call_args.kwargs['ids_da_carga'], carga._colabs)`. Prova que o juiz recebe o próprio objeto da carga. É o único acréscimo contado pelo selo, que conta `assert` e `self.assert*`. [Assert](chamados/tests/test_e3_c8b_sem_banco.py:588) · [Contador](chamados/tests/test_e4c_f5_duble_conforme.py:40) |

O selo existente, executado isoladamente em memória, acusou `90 != 89` antes do ajuste e passou com 90. O mutante que apaga apenas o `assertIs` de identidade, mantendo a tabela em 90, produziu `89 != 90`. [Selo](chamados/tests/test_e4c_f5_duble_conforme.py:88) · [Assert removido no mutante](chamados/tests/test_e3_c8b_sem_banco.py:588)

Suite inteira, execução dos casos de `ponto` citados e comportamento em produção nesta volta [nao verificado]. [nao verificado]

## 12/12 16:54 · sessao a64be17544da · LIMPEZA-3-DISCO-1212-1318 · construtor · origem=Code

RESUMO: verde | proximo: Code conferir o RED e rodar a suíte, depois opus verificar | onde: bin/tests/test_retencao_copias.sh:291

### r.md

- A montagem veta quando a origem está na cópia ou abaixo dela, ou quando o alvo no host está dentro da cópia. A resolução da origem usa o dispositivo da cópia e só exige prova canônica para caminhos que a alcançam. `bin/retencao_disco.py:625`, `bin/retencao_disco.py:729`
- `PermissionError` em `cwd`, `fd` ou `maps` deixa a inspeção prosseguir com `mountinfo`, `cmdline` e o que mais estiver legível. Outros erros de leitura continuam conservando a cópia. O comentário registra o ponto cego para uso por outro usuário e a proteção pela cópia limpa e pelo HEAD salvo em `refs/rescaldo`. `bin/retencao_disco.py:641`, `bin/retencao_disco.py:679`, `bin/retencao_disco.py:725`
- Os cinco bloqueios deram RED na c5 nos casos `nsfs`, `perm-cwd`, `privado`, `origem-alheia` e `ancestral`. Na c6 passaram 23 casos no seco, incluindo os vetos por montagem da cópia ou subpasta, `cwd`, `fd` por outro nome, `argv` com `cwd` ilegível e alvo de montagem dentro da cópia. Suíte com apply e seco da c6 no host [nao verificado]. `bin/tests/test_retencao_copias.sh:205`, `bin/tests/test_retencao_copias.sh:474`
- Sai o mutante da c5 que retirava o veto global por origem de dispositivo desconhecido, antes coberto por `origem` com `9:9`. O D2 agora verifica que esse dispositivo fica fora da inspeção da cópia. O inventário nominal dos demais mutantes da c5 está [nao verificado]. `c5:bin/tests/test_retencao_copias.sh:245`, `bin/retencao_disco.py:737`
- O produtor passou de **1.215 para 1.233 linhas**. O selo passou de **440 para 489 linhas**. `bin/retencao_disco.py:1233`, `bin/tests/test_retencao_copias.sh:489`

### Mutantes

Os quatro diffs foram conferidos com `git apply --check --recount` na raiz da cópia. Cada mutante falhou na asserção indicada. `bin/tests/test_retencao_copias.sh:291`

**D1** recoloca o veto por ancestral. Cai o `SAIRIA` de `ancestral`. `bin/tests/test_retencao_copias.sh:291`

```diff
--- a/bin/retencao_disco.py
+++ b/bin/retencao_disco.py
@@ -630,7 +630,7 @@
         if not _wt_sub(raiz, base):
             continue
         origem = os.path.normpath(os.path.join(alvo, raiz[len(base):].lstrip('/')))
-        if not _wt_sub(origem, p):
+        if not (_wt_sub(origem, p) or _wt_sub(p, origem)):
             continue
         if (not os.path.exists(origem) or os.path.realpath(origem) != origem
                 or any(hd != dev and _wt_sub(origem, m) and _wt_sub(m, alvo) for hd, _, m in host)):
```

**D2** retira o filtro de dispositivo. Cai o `SAIRIA` de `privado` e de `nsfs` quando a montagem aparece só na tabela do processo. `bin/tests/test_retencao_copias.sh:268`, `bin/tests/test_retencao_copias.sh:291`

```diff
--- a/bin/retencao_disco.py
+++ b/bin/retencao_disco.py
@@ -734,7 +734,7 @@
     dispositivo = f'{os.major(ino.st_dev)}:{os.minor(ino.st_dev)}'
     for (dev, raiz), motivo in origens.items():
         _wt_prazo(restante)
-        if dev == dispositivo and _wt_origem(caminho, dev, raiz, host):
+        if _wt_origem(caminho, dev, raiz, host):
             raise WtConserva(f'uso vivo por {motivo}')
     motivo = inodes.get((ino.st_dev, ino.st_ino)) or next(
         (m for cam, m in usos.items() if _wt_sub(cam, caminho)), None)
```

**D3** antecipa a prova canônica ao filtro de caminho. Cai o `SAIRIA` de `origem-alheia` e o da vizinha em `origem-incerta`. `bin/tests/test_retencao_copias.sh:291`, `bin/tests/test_retencao_copias.sh:292`

```diff
--- a/bin/retencao_disco.py
+++ b/bin/retencao_disco.py
@@ -630,11 +630,11 @@
         if not _wt_sub(raiz, base):
             continue
         origem = os.path.normpath(os.path.join(alvo, raiz[len(base):].lstrip('/')))
-        if not _wt_sub(origem, p):
-            continue
         if (not os.path.exists(origem) or os.path.realpath(origem) != origem
                 or any(hd != dev and _wt_sub(origem, m) and _wt_sub(m, alvo) for hd, _, m in host)):
             raise WtConserva(f'montagem sem caminho canonico no host: {origem}')
+        if not _wt_sub(origem, p):
+            continue
         return origem
 
 
```

**D4** volta a propagar `PermissionError`. Cai o `SAIRIA` de `perm-cwd`, `perm-fd` e `perm-maps`. Em `perm-argv`, cai o `FICA` pelo motivo `argv do pid`. `bin/tests/test_retencao_copias.sh:275`, `bin/tests/test_retencao_copias.sh:291`

```diff
--- a/bin/retencao_disco.py
+++ b/bin/retencao_disco.py
@@ -642,7 +642,7 @@
     try:
         return leitor(*args)
     except PermissionError:
-        return None  # cwd, fd e maps podem estar vedados; a foto ainda usa mountinfo e cmdline.
+        raise
 
 
 def _wt_uso(restante, travas):
```

## 12/12 16:40 · sessao e9c285c01f58 · LIMPEZA-3-DISCO-1212-1318 · construtor · origem=Code

RESUMO: bloqueia 2 | proximo: Code conferir os REDs e medir o seco real, opus verificar a janela de checkout | onde: bin/retencao_disco.py:829

## r.md

A c5 está nos dois arquivos autorizados. O relato de entrega está aqui porque a volta limita a escrita ao produtor e ao selo. Em pastas temporárias, **35 casos passaram**, os cinco grupos deram RED contra a c4 e **53 mutantes** passaram por `git apply --recount --check` e falharam na asserção indicada. A certificação fica com Code e opus. `bin/retencao_disco.py:854`, `bin/tests/test_retencao_copias.sh:26`, `bin/tests/test_retencao_copias.sh:427`.

**Pendências para o apply real**

1. O seco real, o piso conjunto de **10 cópias e 1,00 GiB** e o `df` do produtor real estão [nao verificado]. Os testes usaram exclusivamente repositórios temporários. `x_contrato_c4b.md`, item 5, `bin/tests/test_retencao_copias.sh:436`.
2. A transação Git prende o SHA da branch durante a última leitura dos checkouts. Ainda existe uma janela entre essa leitura e o `commit` da transação para um checkout que não coopere com o protocolo. A exclusão contínua dos demais acessos no host também está [nao verificado]. `bin/retencao_disco.py:819`, `bin/retencao_disco.py:931`, `bin/retencao_disco.py:952`.

**O que mudou em relação à c4.** O corte retirou a prova de vagas e suas fixtures, `%W` e a via das 72 h, o veto por ancestralidade, o digest, a igualdade com o remoto, o limite de 60 e a entrada de `wt` pelo timer. Com isso morreram os achados sobre o formato incompatível de vagas, a candidata jovem aceita pelo mutante da idade e a suposta prova de origem pelo bloco igual no remoto. O apply recebe explicitamente o lote e reconfere a elegibilidade de cada item. `bin/retencao_disco.py:732`, `bin/retencao_disco.py:854`, `bin/retencao_disco.py:1038`, `bin/retencao_disco.py:1157`.

**Achados que sobreviveram ao corte.** A resolução do alias usa o caminho original antes da normalização lexical. A baixa da cópia usa `flock`, travas Git para HEAD, índice e refs, nova leitura da ordem e do uso vivo e releitura da ref de rescaldo. A trilha identifica cada baixa e permite retomar a branch com o mesmo lote. Se o Git expirar, o produtor confere o registro e o caminho antes de contar a baixa. A regra de `codex_ws` volta a consultar as worktrees e reavalia os hashes baixados. Os orçamentos de 120 e 300 s seguem no código. A duração máxima das operações de E/S no host está [nao verificado]. `bin/retencao_disco.py:649`, `bin/retencao_disco.py:790`, `bin/retencao_disco.py:806`, `bin/retencao_disco.py:838`, `bin/retencao_disco.py:943`, `bin/retencao_disco.py:1039`.

**Decisões da implementação.** Usei a `main` local do checkout principal como fonte da ordem e as `wt-*` irmãs desse checkout como raiz de coleta. O lote carrega nome, bytes alocados, SHA, dispositivo e inode, e branch. A publicação é um comando separado porque o seco precisa terminar sem escrita. O produtor ficou com **1.215 linhas, 178 acima do alvo**, pelas guardas de uso, travas Git, reconciliação de timeout e retomada da branch. O selo ficou com **440 linhas, 64 acima do alvo**, pelos casos independentes dessas guardas e pelos cenários de falha parcial. `bin/retencao_disco.py:732`, `bin/retencao_disco.py:887`, `bin/retencao_disco.py:905`, `bin/retencao_disco.py:1157`, `bin/tests/test_retencao_copias.sh:200`, `bin/tests/test_retencao_copias.sh:349`.

**Selo vizinho.** Em `test_disco_estado.sh`, vale manter o relógio injetado de `sec_F`, acrescentar `--aplicar --plano-wt` à prova de contenção da trava global e incluir uma linha `wt/remove` de dez colunas na fixture do leitor. O retorno de `resumo()` continua com produtor, ação, contagem e bytes. A execução do selo vizinho fica [nao verificado]. `bin/tests/test_disco_estado.sh:408`, `bin/tests/test_disco_estado.sh:443`, `bin/tests/test_disco_estado.sh:597`, `bin/retencao_disco.py:1121`.

### Comandos

Da raiz do produtor, com `lote` apontando para o arquivo escolhido pelo operador. A primeira linha captura o seco. A segunda publica o mesmo bloco pelo escritor do RELATO. A terceira é o apply explícito, condicionado à conferência do piso e das pendências acima. `bin/retencao_disco.py:750`, `bin/retencao_disco.py:1157`, `bin/relato.sh:226`.

```bash
PYTHONDONTWRITEBYTECODE=1 python3 -B bin/retencao_disco.py --seco-wt > "$lote"
PYTHONDONTWRITEBYTECODE=1 python3 -B bin/retencao_disco.py --publicar-plano-wt "$lote"
PYTHONDONTWRITEBYTECODE=1 python3 -B bin/retencao_disco.py --aplicar --plano-wt "$lote"
```

### RED (1) — Obra, ordem e Git

**Fecho.** Cai `veto por obra ou registro` em `aberta`. `bin/tests/test_retencao_copias.sh:155`.

```diff
--- a/bin/retencao_disco.py
+++ b/bin/retencao_disco.py
@@ -881,3 +881,3 @@
             raise WtConserva('obra na ORDEM VIVA')
-        if _obra_do_caminho(nome, celulas=ids) not in fechadas:
+        if False:
             raise WtConserva('obra aberta, sem fecho provado ou vinculo ambiguo')
```

**Reversão.** Cai `reversao reabre`. `bin/tests/test_retencao_copias.sh:164`.

```diff
--- a/bin/retencao_disco.py
+++ b/bin/retencao_disco.py
@@ -566,3 +566,4 @@
     pousadas = {obra for obra, pouso in eventos.items() if pouso} [nao verificado]
-    bloqueadas = reabertas | (eventos.keys() - pousadas)
+    bloqueadas = reabertas
+    pousadas = set(eventos)
     regra_item = rc.H._linha_de_item_re()
```

**Topo.** Cai o veto em `topo`. `bin/tests/test_retencao_copias.sh:155`.

```diff
--- a/bin/retencao_disco.py
+++ b/bin/retencao_disco.py
@@ -561,3 +561,3 @@
     no_head = rc._linhas_obras(certificado)
-    vivas = {rc.H._item_da_ordem_viva(backlog)[1]} | {obra for _, itens in rc.raias(backlog) for obra in itens}
+    vivas = {obra for _, itens in rc.raias(backlog) for obra in itens}
     fechadas = {obra for obra, linha in linhas.items() if rc.H._item_fechado(linha) and linha == no_head.get(obra)}
```

**Raia.** Cai o veto em `raia`. `bin/tests/test_retencao_copias.sh:155`.

```diff
--- a/bin/retencao_disco.py
+++ b/bin/retencao_disco.py
@@ -561,3 +561,3 @@
     no_head = rc._linhas_obras(certificado)
-    vivas = {rc.H._item_da_ordem_viva(backlog)[1]} | {obra for _, itens in rc.raias(backlog) for obra in itens}
+    vivas = {rc.H._item_da_ordem_viva(backlog)[1]}
     fechadas = {obra for obra, linha in linhas.items() if rc.H._item_fechado(linha) and linha == no_head.get(obra)}
```

**Raias divergentes.** Cai `raia divergente`. `bin/tests/test_retencao_copias.sh:178`.

```diff
--- a/bin/retencao_disco.py
+++ b/bin/retencao_disco.py
@@ -549,3 +549,3 @@
     defeito = _wt_cmd(restante, cmd, entrada=backlog).stdout.strip()
-    if defeito:
+    if False:
         raise WtConserva(defeito)
```

**Fonte da ordem.** Cai `fonte da ordem` com a raiz em outra branch. `bin/tests/test_retencao_copias.sh:170`.

```diff
--- a/bin/retencao_disco.py
+++ b/bin/retencao_disco.py
@@ -905,3 +905,3 @@
         principal = Path(next(iter(registros)))
-        if principal != raiz or registros[str(principal)].get('branch') != 'refs/heads/main':
+        if False:
             raise WtConserva('ordem sem a main local na raiz do produtor')
```

**Raia tardia.** Cai `ordem reconferida sob flock`. `bin/tests/test_retencao_copias.sh:197`.

```diff
--- a/bin/retencao_disco.py
+++ b/bin/retencao_disco.py
@@ -952,3 +952,2 @@
                         _wt_sem_uso(p, ino, _wt_uso(restante, {str(fd)}), restante)
-                        confere_obra(p, _wt_obras(raiz, restante))
                         if not os.path.samestat(ino, p.lstat()):
```

**Raiz da cópia.** Cai o veto em `sub/wt-alvo`. `bin/tests/test_retencao_copias.sh:155`.

```diff
--- a/bin/retencao_disco.py
+++ b/bin/retencao_disco.py
@@ -886,3 +886,3 @@
         branch, sha = r.get('branch', ''), r.get('HEAD', '')
-        if (p in (principal, raiz) or p.parent != raiz.parent or os.path.realpath(p) != str(p)
+        if (p in (principal, raiz) or os.path.realpath(p) != str(p)
                 or branch == 'refs/heads/main' or p.name == 'wt-vigia-tmux-132928' or proibido(str(p))
```

**Corte do vigia.** Cai o veto em `vigia-tmux-132928`. `bin/tests/test_retencao_copias.sh:155`.

```diff
--- a/bin/retencao_disco.py
+++ b/bin/retencao_disco.py
@@ -887,3 +887,3 @@
         if (p in (principal, raiz) or p.parent != raiz.parent or os.path.realpath(p) != str(p)
-                or branch == 'refs/heads/main' or p.name == 'wt-vigia-tmux-132928' or proibido(str(p))
+                or branch == 'refs/heads/main' or proibido(str(p))
                 or not WT_NOME.fullmatch(p.name) or not re.fullmatch(r'[0-9a-f]{40,64}', sha)
```

**Componente protegido.** Cai o veto em `alvo-dump`. `bin/tests/test_retencao_copias.sh:155`.

```diff
--- a/bin/retencao_disco.py
+++ b/bin/retencao_disco.py
@@ -887,3 +887,3 @@
         if (p in (principal, raiz) or p.parent != raiz.parent or os.path.realpath(p) != str(p)
-                or branch == 'refs/heads/main' or p.name == 'wt-vigia-tmux-132928' or proibido(str(p))
+                or branch == 'refs/heads/main' or p.name == 'wt-vigia-tmux-132928'
                 or not WT_NOME.fullmatch(p.name) or not re.fullmatch(r'[0-9a-f]{40,64}', sha)
```

**Registro bloqueado.** Cai o veto em `alvo-lock`. `bin/tests/test_retencao_copias.sh:155`.

```diff
--- a/bin/retencao_disco.py
+++ b/bin/retencao_disco.py
@@ -889,3 +889,3 @@
                 or not WT_NOME.fullmatch(p.name) or not re.fullmatch(r'[0-9a-f]{40,64}', sha)
-                or (branch and not branch.startswith('refs/heads/')) or 'locked' in r or 'prunable' in r
+                or (branch and not branch.startswith('refs/heads/')) or 'prunable' in r
                 or not (branch or 'detached' in r) or p in contem_copia):
```

**Diretório Git trocado.** Cai o veto em `alvo-trocada`. `bin/tests/test_retencao_copias.sh:155`.

```diff
--- a/bin/retencao_disco.py
+++ b/bin/retencao_disco.py
@@ -607,3 +607,3 @@
     admin = Path(admin)
-    if (topo != str(p) or repo != comum or ponta != sha or ref != branch or os.path.realpath(admin) != str(admin)
+    if False and (topo != str(p) or repo != comum or ponta != sha or ref != branch or os.path.realpath(admin) != str(admin)
             or admin.parent != Path(comum) / 'worktrees' or not stat.S_ISREG((p / '.git').lstat().st_mode)
```

### RED (2) — Trava e uso vivo

Todas as variantes abaixo derrubam `uso vivo e alcance`: a cópia vetada sai ou a vizinha sai quando a leitura inconclusiva exige conservar ambas. `bin/tests/test_retencao_copias.sh:248`.

**`flock` ocupado.**

```diff
--- a/bin/retencao_disco.py
+++ b/bin/retencao_disco.py
@@ -930,3 +930,2 @@
                 pilha.callback(os.close, fd)
-                fcntl.flock(fd, fcntl.LOCK_EX | fcntl.LOCK_NB)
                 ino = os.fstat(fd)
```

**Diretório de trabalho do processo.**

```diff
--- a/bin/retencao_disco.py
+++ b/bin/retencao_disco.py
@@ -680,3 +680,2 @@
             cwd = os.readlink(proc / 'cwd').removesuffix(' (deleted)')
-            marca(cwd, f'cwd do pid {proc.name}')
             for fd in (proc / 'fd').iterdir():
```

**Alias com `symlink/../..`.**

```diff
--- a/bin/retencao_disco.py
+++ b/bin/retencao_disco.py
@@ -652,3 +652,3 @@
             _wt_prazo(restante)
-            caminho = Path(os.path.realpath(cam))
+            caminho = Path(os.path.realpath(os.path.normpath(cam)))
             for ancestral in (caminho, *caminho.parents):
```

**Descritor aberto por outro nome do inode.**

```diff
--- a/bin/retencao_disco.py
+++ b/bin/retencao_disco.py
@@ -722,3 +722,3 @@
         None)
-    if not motivo and inodes:
+    if False:
         ids = _wt_cmd(restante, ['find', str(p), '-xdev', '!', '-type', 'd',
```

**Arquivo mapeado.**

```diff
--- a/bin/retencao_disco.py
+++ b/bin/retencao_disco.py
@@ -693,3 +693,3 @@
                 marca(alvo, motivo)
-            for mapa in _wt_le(restante, proc / 'maps').splitlines():
+            for mapa in ():
                 _wt_prazo(restante)
```

**Montagem no namespace do processo.**

```diff
--- a/bin/retencao_disco.py
+++ b/bin/retencao_disco.py
@@ -672,3 +672,3 @@
             montagens = _wt_le(restante, proc / 'mountinfo')
-            if montagens != tabela:
+            if False:
                 outras = list(_wt_mountinfo(montagens))
```

**Montagem por alias no host.**

```diff
--- a/bin/retencao_disco.py
+++ b/bin/retencao_disco.py
@@ -644,3 +644,3 @@
     bases = [m for m in host if m[1] == '/']
-    for dev, base, _ in host:
+    for dev, base, _ in ():
         if base != '/':
```

**Montagem diretamente dentro da cópia.**

```diff
--- a/bin/retencao_disco.py
+++ b/bin/retencao_disco.py
@@ -717,3 +717,3 @@
     usos, inodes, montagens = foto
-    if any(_wt_sub(m, str(p)) for m in montagens):
+    if False:
         raise WtConserva('montagem efetiva dentro da copia')
```

**Origem da montagem desconhecida.**

```diff
--- a/bin/retencao_disco.py
+++ b/bin/retencao_disco.py
@@ -627,3 +627,3 @@
     if not locais:
-        raise WtConserva(f'montagem sem origem conhecida no host: {dev} {raiz}')
+        return raiz
     if len(locais) != 1 or locais[0][0] != '/':
```

**Leitura negada.**

```diff
--- a/bin/retencao_disco.py
+++ b/bin/retencao_disco.py
@@ -711,3 +711,3 @@
         except OSError as e:
-            raise WtConserva(f'leitura inconclusiva do pid {proc.name}: {e}') from e
+            continue
     return usos, inodes, [alvo for _, _, alvo in host]
```

**Uso iniciado após o rescaldo.**

```diff
--- a/bin/retencao_disco.py
+++ b/bin/retencao_disco.py
@@ -951,3 +951,2 @@
                             raise WtConserva('diretorio Git trocado sob flock')
-                        _wt_sem_uso(p, ino, _wt_uso(restante, {str(fd)}), restante)
                         confere_obra(p, _wt_obras(raiz, restante))
```

### RED (3) — Limpeza

**Aceitar `??`.** Cai `residuo proibido` para o `.pyc` não rastreado. `bin/tests/test_retencao_copias.sh:264`.

```diff
--- a/bin/retencao_disco.py
+++ b/bin/retencao_disco.py
@@ -598,3 +598,3 @@
         pais = (p / item).parents
-        if (linha[:3] != '!! ' or '__pycache__' not in item.parts or item.is_absolute() or '..' in item.parts
+        if (linha[:3] not in ('!! ', '?? ') or '__pycache__' not in item.parts or item.is_absolute() or '..' in item.parts
                 or any(not stat.S_ISDIR(d.lstat().st_mode) for d in pais if d != p and p in d.parents)
```

**Aceitar `.pyc` fora de `__pycache__`.** Cai o veto em `wt-alvo-ignorado`. `bin/tests/test_retencao_copias.sh:264`.

```diff
--- a/bin/retencao_disco.py
+++ b/bin/retencao_disco.py
@@ -598,3 +598,3 @@
         pais = (p / item).parents
-        if (linha[:3] != '!! ' or '__pycache__' not in item.parts or item.is_absolute() or '..' in item.parts
+        if (linha[:3] != '!! ' or item.is_absolute() or '..' in item.parts
                 or any(not stat.S_ISDIR(d.lstat().st_mode) for d in pais if d != p and p in d.parents)
```

**Aceitar link com sufixo `.pyc`.** Cai o veto em `wt-alvo-link`. `bin/tests/test_retencao_copias.sh:264`.

```diff
--- a/bin/retencao_disco.py
+++ b/bin/retencao_disco.py
@@ -587,3 +587,3 @@
         return bool(filhos) and all(_wt_pyc(f, restante) for f in filhos)
-    return stat.S_ISREG(modo) and p.suffix == '.pyc'
+    return p.suffix == '.pyc'
 
```

**Ocultar alteração rastreada.** Cai o veto em `wt-alvo-rastreado`. `bin/tests/test_retencao_copias.sh:264`.

```diff
--- a/bin/retencao_disco.py
+++ b/bin/retencao_disco.py
@@ -594,2 +594,3 @@
                  '--ignore-submodules=none').stdout
+    status = ''.join(linha + '\0' for linha in status.split('\0') if not linha.startswith(' M '))
     for linha in filter(None, status.split('\0')):
```

### RED (4) — Rescaldo, HEAD e branch

**Suprimir a gravação da ref.** Cai a baixa esperada da cópia com HEAD fora da `main`. `bin/tests/test_retencao_copias.sh:299`.

```diff
--- a/bin/retencao_disco.py
+++ b/bin/retencao_disco.py
@@ -772,3 +772,2 @@
         raise WtConserva('ref de rescaldo ja aponta para outro HEAD')
-    git('update-ref', '--no-deref', ref, sha, anterior or '0' * len(sha))
     return ref
```

**Sobrescrever ref conflitante.** Cai a conservação da cópia em `conflito`. `bin/tests/test_retencao_copias.sh:299`.

```diff
--- a/bin/retencao_disco.py
+++ b/bin/retencao_disco.py
@@ -769,4 +769,3 @@
     anterior = cmd()
-    if ((anterior and anterior != sha)
-            or git('symbolic-ref', '-q', ref, aceitos=(0, 1)).returncode != 1):
+    if git('symbolic-ref', '-q', ref, aceitos=(0, 1)).returncode != 1:
         raise WtConserva('ref de rescaldo ja aponta para outro HEAD')
```

**Omitir releitura da ref.** Cai `ref relida antes do remove`. `bin/tests/test_retencao_copias.sh:280`.

```diff
--- a/bin/retencao_disco.py
+++ b/bin/retencao_disco.py
@@ -955,3 +955,2 @@
                             raise WtConserva('diretorio da copia mudou sob flock')
-                        _wt_confere_ref(git, rescaldo, sha)
                         teto |= _wt_remove(git, p, restante)
```

**Omitir as duas reconferências do HEAD.** Cai a conservação da cópia em `head`. `bin/tests/test_retencao_copias.sh:299`.

```diff
--- a/bin/retencao_disco.py
+++ b/bin/retencao_disco.py
@@ -607,3 +607,3 @@
     admin = Path(admin)
-    if (topo != str(p) or repo != comum or ponta != sha or ref != branch or os.path.realpath(admin) != str(admin)
+    if (topo != str(p) or repo != comum or ref != branch or os.path.realpath(admin) != str(admin)
             or admin.parent != Path(comum) / 'worktrees' or not stat.S_ISREG((p / '.git').lstat().st_mode)
@@ -947,3 +947,3 @@
                         contem_copia = {pai for cam in atuais for pai in Path(cam).parents}
-                        if atuais.get(nome) != r:
+                        if False:
                             raise WtConserva('registro ou HEAD da copia mudou sob flock')
```

**Soltar o HEAD antes do `remove`.** A asserção que exige falha de `update-ref --no-deref HEAD` cai. `bin/tests/test_retencao_copias.sh:283`.

```diff
--- a/bin/retencao_disco.py
+++ b/bin/retencao_disco.py
@@ -792,3 +792,3 @@
     with ExitStack() as pilha:
-        refs = [admin / 'HEAD', admin / 'index', Path(comum) / rescaldo]
+        refs = [admin / 'index', Path(comum) / rescaldo]
         if branch:
```

**Soltar o índice antes do `remove`.** A asserção que exige falha de `git add` cai. `bin/tests/test_retencao_copias.sh:284`.

```diff
--- a/bin/retencao_disco.py
+++ b/bin/retencao_disco.py
@@ -792,3 +792,3 @@
     with ExitStack() as pilha:
-        refs = [admin / 'HEAD', admin / 'index', Path(comum) / rescaldo]
+        refs = [admin / 'HEAD', Path(comum) / rescaldo]
         if branch:
```

**Forçar o `remove`.** Cai `remove sem force`. `bin/tests/test_retencao_copias.sh:281`.

```diff
--- a/bin/retencao_disco.py
+++ b/bin/retencao_disco.py
@@ -807,3 +807,3 @@
     try:
-        git('worktree', 'remove', '--', str(p), reserva=2)
+        git('worktree', 'remove', '--force', '--', str(p), reserva=2)
     except WtConserva as e:
```

**Apagar branch sem o SHA esperado.** Cai a conservação da branch reapontada. `bin/tests/test_retencao_copias.sh:301`.

```diff
--- a/bin/retencao_disco.py
+++ b/bin/retencao_disco.py
@@ -825,3 +825,3 @@
         try:
-            proc.stdin.write(f'start\noption no-deref\ndelete {branch} {sha}\nprepare\n')
+            proc.stdin.write(f'start\noption no-deref\ndelete {branch}\nprepare\n')
             if [proc.stdout.readline().strip() for _ in range(2)] != ['start: ok', 'prepare: ok']:
```

**Apagar branch em outro checkout.** Cai a conservação da branch compartilhada. `bin/tests/test_retencao_copias.sh:301`.

```diff
--- a/bin/retencao_disco.py
+++ b/bin/retencao_disco.py
@@ -828,3 +828,3 @@
                 raise WtConserva(f'branch sem preparo: {proc.stderr.read().strip()}')
-            if any(r.get('branch') == branch for r in _wt_registros(git).values()):
+            if False:
                 raise WtConserva('branch em outro checkout')
```

### RED (5) — Lote, trilha e tetos

**Publicar durante o seco.** Cai `seco sem escrita`. `bin/

[truncado em 20000 de 26895 caracteres]

## 12/12 16:37 · sessao e4b56b4cf3a7 · MAPA-LIGADO-1212-1306 · censo · origem=Code

RESUMO: achado 1 | proximo: validar volta_c1 do CRON-15 com mapa fresco da base | onde: x_voltas.txt:23

**60 voltas** em **18 obras**. São **24 voltas com dado** e **36 sem dado** — 33 com `SEM SHA NO LOG` e 3 com `SEM BASE LIDA`. Das 24 com dado, **23 cairiam em `INTEIRA` por `Python novo`** e **1 sobra como possível recorte**. Voltas distintas com o mesmo SHA contam separadamente. As linhas dos anexos começam na primeira linha de conteúdo. `x_voltas.txt:1`, `x_voltas.txt:15`, `x_voltas.txt:23`, `x_voltas.txt:178`, `x_voltas.txt:360`, `x_voltas.txt:1563`, `bin/suite_impacto.py:236`

| Classe | Voltas em que seria a primeira | Voltas em que está presente | Obras em que seria a primeira | Obras em que está presente | Fonte |
|---|---:|---:|---:|---:|---|
| `Python novo` | 23 | 23 | 7 | 7 | `bin/suite_impacto.py:111`, `x_voltas.txt:41`, `x_voltas.txt:213`, `x_voltas.txt:912`, `x_voltas.txt:1013`, `x_voltas.txt:1490`, `x_voltas.txt:1500`, `x_voltas.txt:1524` |
| `template` | 0 | 15 | 0 | 3 | `bin/suite_impacto.py:101`, `x_voltas.txt:358`, `x_voltas.txt:916`, `x_voltas.txt:1086` |
| `migration` | 0 | 4 | 0 | 1 | `bin/suite_impacto.py:103`, `x_voltas.txt:244`, `x_voltas.txt:426`, `x_voltas.txt:608`, `x_voltas.txt:790` |

O leitor percorre os caminhos na ordem do diff e para na primeira classe devolvida. Nas quatro voltas da Folha, o teste Python novo aparece antes das migrações, do script e do template. O script `app/scripts/folha_c21_sessao.sh` acionaria uma guarda nas quatro voltas, todas da mesma obra. A classe exata depende do mapa: `arquivo não Python com leitor` se houver leitor registrado para o caminho ou para `*`, e `arquivo fora do alcance da cobertura` caso contrário. A presença desse registro está [nao verificado]. `bin/suite_impacto.py:119`, `bin/suite_impacto.py:236`, `x_voltas.txt:213`, `x_voltas.txt:244`, `x_voltas.txt:357`, `x_voltas.txt:539`, `x_voltas.txt:721`, `x_voltas.txt:903`

**Possível recorte:** `CRON-15-PRAZO-1412/volta_c1`, base `adf2ef725`, candidata `bd975c7ef`. O diff traz apenas `M` em `app/core/tests/marca_cron15.py` e `app/core/tests/test_marca_cron15.py`. `x_voltas.txt:23`, `x_voltas.txt:25`, `x_voltas.txt:26`, `bin/suite_impacto.py:93`

**1 é o teto entre as 24 voltas com dado.** O `name-status` deixa três condições [nao verificado]:

- **Função memoizada.** O leitor inspeciona a AST das duas versões do arquivo, inclusive antes do atalho para teste tocado. `bin/suite_impacto.py:127`, `bin/suite_impacto.py:260`
- **Alteração fora do corpo rastreável.** Para os arquivos que seguem pela análise de corpos, cada trecho alterado precisa caber no corpo de uma única função ou método identificável nas duas versões. `bin/suite_impacto.py:164`, `bin/suite_impacto.py:266`
- **Função sem cobertura.** Cada função afetada precisa ter, no mapa da base, cobertura de pelo menos um módulo de teste de um app da régua. `bin/suite_impacto.py:270`

### Por obra distinta

**8 obras** têm pelo menos uma volta com dado e **10** só têm voltas sem dado. Entre as 8, **7** têm voltas classificadas como `INTEIRA` pelo diff e **1** tem possível recorte. O resultado das 36 voltas sem diff está [nao verificado]. `x_voltas.txt:1`, `x_voltas.txt:23`, `x_voltas.txt:1563`, `bin/suite_impacto.py:236`

| Obra | Total | Com dado | Sem dado | `INTEIRA` por `Python novo` | Possível recorte | Fonte |
|---|---:|---:|---:|---:|---:|---|
| ATELA-PERGUNTA-PROPRIA-SEM-PAR | 2 | 0 | 2 | 0 | 0 | `x_voltas.txt:1` |
| ATOMICIDADE-PORTA-NO-MAIN | 7 | 0 | 7 | 0 | 0 | `x_voltas.txt:5` |
| CODEX-ESTADO-VIGIA-CAI | 2 | 0 | 2 | 0 | 0 | `x_voltas.txt:19` |
| CRON-15-PRAZO-1412 | 1 | 1 | 0 | 0 | 1 | `x_voltas.txt:23` |
| CRON-NAO-CABE-SOMBRA-87-MIN | 1 | 0 | 1 | 0 | 0 | `x_voltas.txt:28` |
| DIA-DA-BATIDA-JUIZ-UNICO | 8 | 3 | 5 | 3 | 0 | `x_voltas.txt:30`, `x_voltas.txt:41`, `x_voltas.txt:87`, `x_voltas.txt:131` |
| FOLHA-ONLINE-DEFASAGEM-DO-GRAVADO | 7 | 4 | 3 | 4 | 0 | `x_voltas.txt:172`, `x_voltas.txt:213`, `x_voltas.txt:395`, `x_voltas.txt:577`, `x_voltas.txt:759` |
| INTERVALO-ABAIXO-DO-MINIMO-1112-0912 | 8 | 7 | 1 | 7 | 0 | `x_voltas.txt:906`, `x_voltas.txt:912`, `x_voltas.txt:981` |
| LIMPEZA-1-1212-0850 | 2 | 0 | 2 | 0 | 0 | `x_voltas.txt:989` |
| LIMPEZA-3-DISCO-1212-1318 | 1 | 0 | 1 | 0 | 0 | `x_voltas.txt:993` |
| ORACULO-E6-43-DEFEITOS | 2 | 0 | 2 | 0 | 0 | `x_voltas.txt:995` |
| PAR-PELO-TURNO | 7 | 4 | 3 | 4 | 0 | `x_voltas.txt:999`, `x_voltas.txt:1013`, `x_voltas.txt:1107`, `x_voltas.txt:1231`, `x_voltas.txt:1365` |
| PREVISTO-ZERADO-SEM-GUARDA | 2 | 1 | 1 | 1 | 0 | `x_voltas.txt:1484`, `x_voltas.txt:1490` |
| RETRATO-CAI-NO-LINK | 2 | 2 | 0 | 2 | 0 | `x_voltas.txt:1492`, `x_voltas.txt:1500`, `x_voltas.txt:1510` |
| SAIDA-NOTURNA-NO-DIA-CERTO | 3 | 2 | 1 | 2 | 0 | `x_voltas.txt:1512`, `x_voltas.txt:1524`, `x_voltas.txt:1549` |
| SELO-LE-O-RELATO-ROTACIONADO | 3 | 0 | 3 | 0 | 0 | `x_voltas.txt:1555` |
| SELO-SO-QUANDO-MUDA-1212-0840 | 1 | 0 | 1 | 0 | 0 | `x_voltas.txt:1561` |
| VERMELHO-DE-BASE-0612-2210 | 1 | 0 | 1 | 0 | 0 | `x_voltas.txt:1563` |

## 12/12 16:33 · sessao 62fe3728725e · PAR-PELO-TURNO · construtor · origem=Code

RESUMO: achado 4 | proximo: sessão rodar os quatro testes e conferir os REDs | onde: app/ponto/tests/test_o280_bateria_da_lei.py:158

As quatro correções ficaram nos testes. Os caminhos de produção já fornecem a versão de HE pela empresa e entregam o vínculo com colaborador ao motor. A conta de HE ficou intacta. [app/core/regua_cct.py:439] [app/ponto/management/commands/vigiar_motor_autoridade.py:58] [app/ponto/services/espelho.py:1152] [app/escala/models.py:872] [nao verificado]

| Caso | Causa, cura e mutante |
|---|---|
| **B-O272** | `julgar_o_dia` montava o motor sem versão. Agora chama `versao_para` com a data julgada, a empresa e `assunto='he'`. O seletor retorna v1 para 02/09/2026. **Mutante:** retirar `versao_he_para` dessa montagem. O RED fornecido é o `RuntimeError` de versão ausente. [app/ponto/tests/test_o280_bateria_da_lei.py:158] [app/ponto/services/cartorio.py:286] [app/ponto/motor_calculo_v2.py:3371] |
| **PDF da comp. 12** | O vínculo do dublê omitia o colaborador que a régua de tolerância lê. Completei o vínculo e alimentei o motor com o seletor real. Com corte 21, a véspera julgada em 20/11 recebe HE v6. **Mutante:** retirar `vinculo.colaborador = colab`. A consulta volta a acessar o atributo ausente. [app/ponto/tests/test_ramo2_heranca_vao.py:705] [app/ponto/tests/test_ramo2_heranca_vao.py:732] [app/ponto/motor_calculo_v2.py:2331] |
| **Censo do motor** | `_faixas_do_excedente_da_jornada` calcula e distribui as faixas entre pares já julgados, com um limite e uma tolerância por jornada. `_apurar_excedente_da_jornada` seleciona a conta pela versão e publica as faixas nos períodos. Registrei as duas responsabilidades e os dois nomes. **Mutante:** voltar o total esperado a 14. A medida encontrou 14 em `MotorBase` e dois em `Motor12x36`. [app/ponto/motor_calculo_v2.py:3345] [app/ponto/motor_calculo_v2.py:3362] [app/ponto/tests/test_contract_juiz_batida.py:360] |
| **Publicação A2** | `Motor12x36.calcular_periodo` entra em `A2_menos_A1` porque o `append` reúne o período já julgado e sua duração. O detector amplo reconhece a forma da tupla. Os contadores seguem em 9 pareadores e 53 derivações de dia. **Mutante:** omitir a entrada de `CLASSIFICAR`. A comparação direta com a publicação voltou a divergir com o registro anterior. [app/ponto/motor_calculo_v2.py:3319] [app/core/medida_turno_do_par.py:197] [app/core/medida_turno_do_par.py:431] [app/core/tests/test_medida_turno_do_par.py:340] |

**Outros testes encontrados com montagem sem versão e dois pares publicados na mesma jornada de 12x36** [nao verificado]

- Cauda posicional noturna, pontualidade da cauda e janela com recorte. O caso de releitura publica também dois pares, dos quais um é C9 e fica fora do acúmulo de HE comum. [app/ponto/tests/test_par_pelo_turno_p1.py:275] [app/ponto/tests/test_par_pelo_turno_p6.py:72] [app/ponto/tests/test_par_pelo_turno_p36.py:67] [app/ponto/tests/test_par_pelo_turno_p6.py:31] [app/ponto/motor_calculo_v2.py:3318]
- As duas ordens da troca noturno/diurno e o resumo que recorta a cauda pelo dia publicado. [app/ponto/tests/test_ramo2_heranca_vao.py:422] [app/ponto/tests/test_ramo2_heranca_vao.py:458] [app/ponto/tests/test_ramo2_heranca_vao.py:462] [app/ponto/tests/test_ramo2_heranca_vao.py:768] [nao verificado]
- O RED da D9 omite a versão de propósito. Na bateria O280, B-O272b, FN2 e FD6 também passam pela costura corrigida. [app/ponto/tests/test_he_12x36_por_jornada.py:226] [app/ponto/tests/test_o280_bateria_da_lei.py:2549] [app/ponto/tests/test_o280_bateria_da_lei.py:5940] [app/ponto/tests/test_o280_bateria_da_lei.py:5969]

A costura também é chamada pelas baterias de DiaPago e de feriado intermitente. O PDF e a tela leem a apuração do espelho. [app/ponto/tests/test_bob_dia_pago_se_contradiz.py:106] [app/ponto/tests/test_s6_intermitente_feriado.py:99] [app/relatorios/pdf_espelho.py:178] [app/ponto/services/espelho.py:1283]

Conferi a publicação AST e a vigência das duas datas. Resultado da suíte, execução dos mutantes nos testes, chamadas dinâmicas fora da busca estática e impacto de produção [nao verificado]. [nao verificado]

```text
PAR-PELO-TURNO he_c3: alinhar os dublês de HE e os censos

Alimentar a versão de HE pelo seletor da empresa, completar o vínculo
do dublê do PDF e registrar os dois ajudantes e o candidato A2.

OBRA: PAR-PELO-TURNO
LEI-AKITA: origem=app/ponto/services/cartorio.py:286, testemunha=app/core/regua_cct.py:439, RED=app/ponto/tests/test_o280_bateria_da_lei.py:2480 e app/ponto/tests/test_ramo2_heranca_vao.py:699, quem-mais-le=app/ponto/services/espelho.py:1152 e app/relatorios/pdf_espelho.py:178, juizes novos=0, padrao=Single Source of Truth
```

## 12/12 16:32 · sessao 0951fc3fedba · MAPA-LIGADO-1212-1306 · leitura · origem=Code

RESUMO: bloqueia 2 | proximo: conferir o diff da PAR e medir a coleta sem truncar a prova | onde: bin/suite_impacto.py:235, bin/suite.sh:758

**1. Dentro do job de pouso.** A ligação atual está bloqueada. A porta envia SHA, labels e paralelo opcional. O motivo `pouso` fica no cliente, então o runner remoto não tem, pelo pedido mostrado, como distinguir uma inteira de pouso de uma inteira pré-Opus. O RELATO registra que a foto da pista deixa `bin/` de fora, onde moram o gerador e o runner. Além disso, a chamada atual do gerador passa `--testrunner`, que o certificador recusa ao ler o argv real. `bin/suite.sh:665–669,813–824`, `app/docs/RELATO.md:1495`, `bin/suite_impacto_mapa.py:472–484`, `app/core/tests/test_ambiente_do_run.py:50–56`, `bin/pista_certifica.sh:86–106`.

O log abre uma possibilidade técnica com os mesmos verbos. Um runner importável pelo app, selecionado no CI, poderia instrumentar a própria execução mantendo o argv e emitir o mapa em um bloco de log que o coletor remontaria. Hoje o CI escolhe o runner de quarentena, `RunnerComMapa` só grava o inventário, e o gerador só anuncia o resumo do TSV. Disponibilidade dos módulos e do `coverage` nas duas pistas, transporte íntegro e enquadramento desse formato novo na proibição de instrumento novo **[nao verificado]**. `app/config/settings/ci.py:38–40`, `bin/suite_impacto_runner.py:8–14`, `bin/suite_impacto_mapa.py:437–445`, `bin/suite.sh:756–792`, `x_aval.txt:1`.

**Volume.** O aval registra três gerações de 30/10. O arquivo histórico cita um mapa completo, `e54eae6e`. Bytes e linhas das três gerações **[nao verificado]**. No formato atual, uma inteira de ~20 mil testes já dá ~20 mil linhas `T`, mais cabeçalho, vínculos `L` por arquivo/linha/módulo e vínculos `F` de fonte. O cliente pede **1.000.000 de linhas**, carrega o log inteiro numa variável, reimprime o conteúdo e entrega o bruto ao certificador, que o copia e varre. As linhas `T`, `L` e `F` não colidem com os marcadores. O volume aumenta transferência, memória e leitura. Se o remoto devolver uma cauda que corte `AMBIENTE`, `Found`, `Ran` ou a lista de podados, a prova pode falhar. Limite efetivo e truncamento nas pistas **[nao verificado]**. `x_aval.txt:1`, `app/docs/RELATO-ARQUIVO.md:47926–47928`, `bin/suite_impacto_mapa.py:407–445`, `bin/suite.sh:756–792`, `bin/pista_certifica.sh:33–56,73–111`.

**2. Rotas existentes depois do pouso** [nao verificado]

| Rota e chamador | Trava, atraso e alcance do aval |
|---|---|
| **VM, pela sessão.** O lançador atual pode chamar o gerador no ramo de deploy OK, com retrato do SHA pousado. | É uma segunda inteira. A trava de teste fica ocupada pelo comando inteiro, incluindo combinação e gravação se estiverem no mesmo comando. Os 3.600 s limitam a espera pela vaga e os 7.200 s limitam o subprocesso dos testes. Duração real **[nao verificado]**. Atrasa régua, pre-push, vigia e outras suítes da VM. Em síncrono, atrasa também o recibo do lançador. Cumpre o gatilho depois de cada pouso, mas a medição vem de outra corrida, contrariando a regra de uma suíte por árvore quando a árvore é a mesma. `x_lanca_pouso.txt:31–39`, `bin/arvore_do_push.sh:94–103`, `bin/trava_teste.sh:21–42`, `bin/suite_impacto_mapa.py:479–505`, `.claude/skills/raias-e-pouso/SKILL.md:41–48`. |
| **Vigia da árvore, pelo cron.** O cron declara uma passada a cada hora no `:05`, inclusive `00:05`. | Já roda inteira com paralelo 2 e banco próprio, sob a mesma trava de teste. Instrumentar uma passada que já rodaria acrescenta o tempo de coverage e gravação à ocupação da trava e adia o veredito do vigia. O retrato vivo não prova o SHA. É preciso fixar o commit da `main` para publicar. A auditoria histórica registrou o vigia pausado. Ativação e duração atuais **[nao verificado]**. Cabe na cláusula noturna complementar, sem cobrir cada pouso. `app/config/crons.py:292–296`, `bin/vigia_arvore.sh:16–25,36–64,71–106`, `app/docs/BACKLOG.md:3269`, `x_aval.txt:1`. |
| **Integrador e pre-push.** O timer do integrador chama a régua do lote. O hook roda no push quando o carimbo não dispensa o arsenal. | Ambos usam a trava de teste. Reaproveitar a corrida acrescentaria o tempo da instrumentação ao lote ou ao push **[nao verificado]**. A régua do integrador antecede o deploy final e o pre-push pode pular a inteira. Nenhum cobre todos os pousos manuais. `bin/hasner-integrador.timer:1–7`, `app/core/integrador_lote.py:367–381,636–640,739–756`, `bin/regua.sh:165–169`, `bin/pre-push.sh:52–74,142–145`. |

**3. Menor diff.** Pelos dados disponíveis, **nenhum diff de ligação do gerador fecha o pronto literal**. O menor diff versionado para publicar um mapa é `bin/vigia_arvore.sh`, reaproveitando uma passada noturna e o gerador existente, mais `app/docs/RELATO.md` quando houver efeito medido. Ele deixa de cumprir a geração em toda inteira verde de pouso. Para disparar a cada pouso, o menor ponto é o lançador que a sessão já escreve em `logs/`, no ramo de deploy OK. Esse caminho acrescenta a corrida da VM. Em ambos, a publicação deve conferir o SHA e o `HEAD` antes da troca atômica, para uma geração atrasada não sobrescrever a mais nova. O leitor da cópia resolve o commit e faz o diff. A ancestralidade pedida pelo aval precisa ser conferida na candidata. `bin/vigia_arvore.sh:36–88`, `bin/suite_impacto_mapa.py:437–459,501–505`, `bin/suite_impacto.py:220–239`, `x_lanca_pouso.txt:31–39`, `.gitignore:53`, `.claude/skills/raias-e-pouso/SKILL.md:67–72`, `x_aval.txt:1`.

A PAR faz parte do próprio aceite. **Se o template informado continuar no delta contra o SHA publicado, a próxima volta cai em `INTEIRA` mesmo com mapa fresco.** O diff exato da próxima candidata **[nao verificado]**. O selo de host também pode encerrar a volta antes da seleção, como já ocorreu na PAR. Com delta elegível e execução real, o RELATO precisa registrar SHA, decisão, `Ran` e `tempo_s` antes × depois. `x_censo.md:39,59`, `bin/suite_impacto.py:93–116,235–239,289–317`, `app/docs/RELATO.md:1378`, `bin/volta_intermediaria.sh:42–58,71–75`.

**4. O ganho paga o custo? [nao verificado].**

- **Conta conhecida.** 36 ocorrências × ~22 min = **~792 min, ou 13 h 12 min de execução acumulada de referência**, para inteiras de ~20 mil testes. Voltas/dia = `36 ÷ dias da amostra`. O número de dias **[nao verificado]**. `x_aval.txt:1`. [nao verificado]
- **Quedas mesmo com mapa.** O censo identifica **um diff informado**, a PAR por template. O RELATO cita um Python novo em um brief anterior da mesma PAR. Seu status `A` contra o SHA que seria publicado **[nao verificado]**. O total recente por template, `bin/`, migration ou Python novo **[nao verificado]**. Para obter esse total, é preciso classificar o delta de cada volta contra o mapa que estaria fresco naquele momento e contar cada diff uma vez, mesmo quando toca várias classes. `x_censo.md:39`, `app/docs/RELATO.md:4235`, `bin/suite_impacto.py:74–82,93–116,220–239`.
- **Ponto de equilíbrio.** Somar `tempo da inteira − tempo do recorte` das voltas elegíveis. Descontar o adicional de coverage e coleta por pouso, ou o tempo total das gerações extras na VM. Para o vigia, descontar o adicional sobre a passada comum quando ela já ocorreria. Faltam horários de voltas e pousos, idade do mapa, tempos dos recortes e um A/B no mesmo SHA, host, imagem, labels e paralelo, separando fila de execução. Os **1.471 s** históricos são de uma geração vermelha com **12.731** testes. A corrida comum citada teve **13.521** em outra árvore. Esse par não mede o adicional de coverage. `x_censo.md:27,43`, `app/docs/RELATO-ARQUIVO.md:47926–47928`, `bin/suite_impacto_mapa.py:479–505`, `bin/suite_impacto_estado.py:14–44`.

**5. ENTRADA-DE-OBRA.** O aval chama a entrega de **fatia** da SUITE-POR-IMPACTO, já registrada. Se aplicar as três perguntas como entrada de obra nova, **3/3 não está demonstrado**. `x_aval.txt:1`, `app/docs/BACKLOG.md:1188`, `CLAUDE.md:225–230`.

1. **Já faz?** O gerador existe. A entrega operacional é a lacuna medida pelo aval, com zero `mapa.tsv`. `bin/suite_impacto_mapa.py:509–527`, `x_aval.txt:1`.
2. **Quanto afeta?** Há 36 voltas de referência. Colabs, dias afetados e dinheiro errado já exportado **[nao verificado]**. A contagem de voltas não responde ao critério literal. `x_aval.txt:1`, `CLAUDE.md:226–230`.
3. **Cabe na origem?** Sim como desenho, ligando o gerador à inteira que mede a árvore. A ligação certificável e a entrega pelo log ainda precisam de prova. O cron cobre a geração complementar. `bin/suite_impacto_mapa.py:449–505`, `bin/pista_certifica.sh:86–111`, `bin/suite.sh:756–792`, `x_aval.txt:1`.

## 12/12 16:31 · sessao 67b4d19b4ed8 · - · - · origem=Ronald (tmux)

A VM pode medir o SHA pousado depois do deploy, com o gerador existente sob `trava_teste.sh`. O lançador da sessão deve chamar no ramo de sucesso, passar o SHA do commit, usar um retrato desse SHA e publicar somente se continuar sendo o `HEAD` da `main`. A montagem precisa dar acesso aos módulos em `bin/` e a um destino persistente, pois `/app/logs` é `tmpfs` no retrato. É uma segunda inteira que ocupa a trava pelo comando todo, atrasa régua, pre-push e vigia, e atrasa o recibo se for síncrona. Os 3.600 s são prazo para entrar na trava. Os 7.200 s mais 30 s até `KILL` cobrem o subprocesso Django, com combinação e gravação posteriores. Ocupação real [nao verificado]. Preserva a inteira certificada de pouso e pode reagir a cada pouso, mas a medição acontece em outra corrida. `x_lanca_pouso.txt:31–39` (anexo), `bin/suite.sh:367–387,876–896`, `bin/trava_teste.sh:21–42`, `bin/arvore_do_push.sh:67–82,94–103`, `bin/suite_impacto_mapa.py:449–505`, `.claude/skills/raias-e-pouso/SKILL.md:41–47`.

O vigia é o encaixe da opção noturna. O cron versionado chama todo `:05`, inclusive `00:05`. O vigia tem `flock` próprio, pula sobreposição e pausa, tenta até dez minutos pelo retrato vivo e pode materializar `HEAD`. A medição deve fixar o SHA do retrato, pois `rsync` da árvore viva sozinho dá um retrato sem identidade de commit. Hoje a inteira do vigia tem banco próprio, paralelo 2 e a mesma trava de teste. Substituir uma passada noturna acrescenta à ocupação o delta com coverage, quando comparada à passada comum, e desloca o resultado da vigilância. O orçamento declarado de 3.300 s pode ser sobrescrito pela duração medida, de 30 s no JSON versionado. Nenhum valor é teto de execução da inteira. A auditoria de 11/11 registrava vigia pausado e zero corridas/dia. Situação efetiva atual e delta de custo [nao verificado]. Sozinho, cumpre a opção noturna, com lacuna no requisito a cada pouso e sem garantia para a próxima PAR. `app/config/crons.py:139,146–160,292–296`, `app/config/crons_duracao.json:89`, `bin/vigia_arvore.sh:16–25,36–64,71–88,101–113,131–135`, `app/docs/BACKLOG.md:3269`, `x_aval.txt:1` (anexo).

O timer do integrador chama um lote a cada 5 min. A inteira de régua usa a mesma trava e paralelo 4, após recarregar a cópia e antes da confirmação do deploy do lote. Reaproveitá-la prolonga a ocupação da trava de teste, da árvore, da raia e da régua pelo acréscimo da medição. Cobre apenas lotes e exige vincular o mapa ao SHA final. O pre-push só roda no push e pode pular a inteira por carimbo. Se reaproveitado, a medição acrescenta custo à passagem que roda e atrasa o push. Os timers de teto apenas mudam vagas. Os testes de relógio e calendário estavam sem chamador automatizado na auditoria. `bin/hasner-integrador.timer:1–7`, `bin/integrador.sh:9–10,24–32,51–52`, `bin/trava.sh:57–70`, `app/core/integrador_lote.py:367–381,636–641,739–756`, `bin/regua.sh:165–169`, `bin/pre-push.sh:52–74,142–150,184–200`, `bin/hasner-teto-noite.service:1–7`, `app/docs/BACKLOG.md:3269`.

No remoto, o cert aceita provas reconhecidas por prefixos ancorados e pode conviver com outras linhas. O canal de log poderia transportar um payload numerado e validado após mudança no runner e no coletor, mas o repo atual não faz isso. O `--testrunner` do gerador é recusado e o runner de mapa só escreve a descoberta. Um payload maior faria o coletor transferir, salvar, carregar em Bash, imprimir e varrer mais bytes. A capacidade integral dos dois hosts para o volume histórico permanece [nao verificado]. `bin/pista_certifica.sh:42–56,73–114`, `bin/suite_impacto_mapa.py:472–484`, `bin/suite_impacto_runner.py:8–14`, `bin/suite.sh:756–761,788–792`.

## 12/12 16:31 · sessao 6e68446ccb35 · - · - · origem=Ronald (tmux)

**Entrada de obra:** (1) passa quanto à falha operacional. O gerador existe e o aval registra nenhum `mapa.tsv` com 36 voltas inteiras. (2) A escala operacional é 36 voltas de ~22 min. Colaboradores, dias afetados e dinheiro errado já exportado estão [nao verificado]. (3) Cabe ligar o gerador na origem em princípio. O chamador atual envia SHA, labels e paralelo, sem enviar o motivo local `pouso`, e recolhe recibo e log. O aval descreve a iniciativa como fatia de instrumento existente. A passagem literal nas três perguntas fica [nao verificado]. `CLAUDE.md:225–230`, `x_aval.txt:1`, `bin/suite_impacto_mapa.py:509–527`, `bin/suite.sh:665–669,756–792,813–824`, `app/docs/BACKLOG.md:1188`.

**Menor alteração parcial:** reaproveitar o lançador gerado pela sessão, depois do deploy bem-sucedido, para disparar a inteira instrumentada na VM sob a trava existente usando o retrato do SHA pousado. Isso responde ao gatilho por pouso com uma segunda inteira. A alternativa noturna altera só `bin/vigia_arvore.sh` para usar a passada existente quando necessária, fixando o retrato no commit e publicando após verde do gerador. Ela deixa de cobrir toda inteira verde de pouso. Ambas precisam do efeito real no `app/docs/RELATO.md`. `x_lanca_pouso.txt:33–40`, `.gitignore:53`, `bin/arvore_do_push.sh:9–17,77–81,94–98`, `bin/trava_teste.sh:21–42`, `bin/vigia_arvore.sh:36–88`, `.claude/skills/raias-e-pouso/SKILL.md:46–49,57–72`, `x_aval.txt:1`.

**Pronto literal:** nenhuma dessas alterações faz a PAR rodar por impacto enquanto seu delta contenha template. O mapa fresco remove a razão de arquivo ausente. O seletor continua aceitando somente o delta elegível e, na modalidade host, o selo pode encerrar a volta antes da decisão. O delta atual da PAR, seu SHA ancestral e um verde real da próxima volta estão [nao verificado]. `x_censo.md`, seção 6 (anexo), `bin/suite_impacto.py:34–45,93–116,220–239,289–317`, `app/docs/RELATO.md:1378`.

## 12/12 16:31 · sessao b277462c1167 · - · - · origem=Ronald (tmux)

- **Volume e log.** O repositório cita um mapa completo de 30/10, SHA `e54eae6e`, sem registrar bytes ou linhas das três gerações [nao verificado]. A geração de 1.471 s e 12.731 testes foi uma corrida vermelha de 04/11. O TSV tem um cabeçalho, um registro por teste, um por vínculo arquivo/linha/módulo e os vínculos de leitura de fonte. Uma corrida com ~20 mil testes já produz ~20 mil linhas de inventário antes dos vínculos. `app/docs/RELATO-ARQUIVO.md:47926–47928`, `bin/suite_impacto_mapa.py:407–445`, `x_aval.txt:1` (anexo).
- O cliente pede 1.000.000 de linhas, lê o arquivo inteiro numa variável, reimprime o conteúdo e entrega o bruto ao certificador. O certificador copia e varre o arquivo. Registros `T`, `L` e `F` não colidem com as âncoras. Truncamento que descarte marcadores `AMBIENTE`, `Found`, `Ran` ou podados pode derrubar a certificação. Limite efetivo, truncamento e volume em produção [nao verificado]. O log permite transporte textual em tese, mas o gerador atual só anuncia metadados do TSV e o coletor não o remonta. A foto das pistas deixa `bin/` de fora segundo o RELATO, e a chamada direta do gerador passa `--testrunner`, que o certificador recusa. `bin/suite.sh:756–761,788–795`, `bin/pista_certifica.sh:33–45,48–56,73–110`, `bin/suite_impacto_mapa.py:437–445,476–484`, `app/docs/RELATO.md:1495`.
- **Conta.** São 36 ocorrências registradas, ~22 min e ~20 mil testes por inteira. `36 × 22 = ~792 min`, ou ~13 h 12 min somadas de execução de referência. Voltas/dia = `36 ÷ dias da amostra`, duração da amostra [nao verificado]. O censo identifica **um diff**, a PAR, com template no delta informado. O RELATO também cita um Python novo no brief antigo da PAR, mas sua presença com status `A` contra a base atual é [nao verificado]. A amostra real tem pelo menos quatro voltas com mapa ausente documentadas, mas o total de diffs bloqueados por template, `bin/`, migrations ou Python novo é [nao verificado]. Para medir, classificar uma vez por volta contra o SHA que estaria publicado e contar a união das classes. `x_aval.txt:1`, `x_censo.md` §6 (anexos), `app/docs/RELATO.md:1378–1381,4235`, `bin/suite_impacto.py:74–82,93–116,220–239`.
- **Retorno.** Somar `Tinteira − Trecorte` das voltas elegíveis e descontar o adicional de coverage/coleta em cada pouso instrumentado ou o custo total de cada segunda corrida, mais a publicação. Medir horários, quantidade de pousos/gerações, classes dos diffs, frescor do mapa, duração dos recortes e um A/B no mesmo SHA, host, imagem, labels e paralelo, separando fila e execução. O comparador histórico envolveu contagens diferentes e não dá o adicional. A próxima PAR com template teria ganho zero na seleção. `app/docs/RELATO-ARQUIVO.md:47926–47928`, `bin/suite_impacto_mapa.py:449–505`, `bin/suite_impacto_estado.py:14–44`, `bin/suite_impacto.py:99–116,220–239`.
- **Entrada.** A regra literal vale para obra nova e o aval denomina a entrega uma fatia da obra existente. Por analogia, o gerador já faz isoladamente e falta operação, o impacto em colabs/dias e dinheiro exportado está [nao verificado] e corrigir na origem significa ligar o gerador à árvore testada, com cron apenas como complemento. A fatia não demonstra 3/3 como obra nova. `CLAUDE.md:225–230`, `x_aval.txt:1` (anexo), `app/docs/BACKLOG.md:1188`, `app/docs/PROMPTS.md:1682–1683`, `bin/suite_impacto_mapa.py:437–445`.

## 12/12 16:28 · sessao 8b9c6d14e73a · FATIA-NO-NOME-1212-1620 · verificador · origem=Code

RESUMO: vermelho | bloqueia 3 | proximo: devolver o aval ao chat para ajustar o formato ou autorizar a migração dos leitores | onde: bin/disjuntor.py:2201

## 1. Aval contra a lei e os cortes

- **Conflito direto com SIMPLIFICA-V3-2211-1726.** O corte exige `OBRA: <id>` no merge e manda recusá-lo sem essa declaração. O aval exige `fatia k/N` na própria linha e mantém os scripts como estão. O leitor exige fim de linha depois da identidade e rejeita as duas formas propostas. O nome canônico permanente é compatível com o corte. `x_aval.txt:1`, `app/docs/CORTES.md:638`, `bin/disjuntor.py:2201`, `bin/disjuntor.py:2375`.
- **L-004, L-117 e L-122.** A L-004 obriga a respeitar a condição literal, então mover a fatia para outra linha do commit exige ajuste do aval. A L-117 admite o corte literal do Ronald. A L-122 exige ADR caso a regra seja inscrita como lei nova no índice. `x_aval.txt:1`, `x_claude_vivo.md:31`, `x_leis_vivo.md:62`, `x_leis_vivo.md:140`, `x_leis_vivo.md:145`. [nao verificado]
- **L-109 e L-116.** A fatia cabe na descrição do BACKLOG, preservando o teto de 300 caracteres da célula de **estado**. No RELATO, o acréscimo em linhas novas cabe no rito se preservar o teto de 25 linhas e a gramática das declarações. Aplicar “todo registro” retroativamente às seções já escritas contradiz a L-116. A vigência a partir do próximo `PROXIMO.md` permite a leitura prospectiva. `x_aval.txt:1`, `x_leis_vivo.md:137`, `x_leis_vivo.md:157`, `.claude/skills/relato-e-pendentes/SKILL.md:15`.
- **L-126, cláusula pétrea e L-105/L-106.** O recibo existente continua vinculado à identidade e ao digest do diff guardado. Uma mudança nos leitores pétreos exigiria o rito próprio. Registrar a fatia também cabe no rito de pouso se os docs entrarem no marco e a ordem da fila for preservada. `x_leis_vivo.md:133`, `x_leis_vivo.md:134`, `x_leis_vivo.md:149`, `CLAUDE.md:293`, `app/docs/CORTES.md:389`, `app/docs/CORTES.md:390`.

## 2. Gramáticas conferidas em memória

Nas tabelas, `ID` representa `DIA-DA-BATIDA-JUIZ-UNICO`. Cada exemplo com `S` foi avaliado com `S = " fatia 3/5"` e `S = " fatia 3/?"`. Os resultados coincidiram nos dois casos. As referências apontam para as gramáticas simuladas.

### `PROXIMO.md`

| Leitor | Exemplo e resultado nos dois casos |
|---|---|
| `acorda._plano`, usado pela ACORDA e por `rc_sem_colher` | `- estado: armadaS` invalida o plano, pois o valor tem de ser exatamente `armada`. `# PROXIMO IDS` na primeira linha, com `- estado: armada` e os outros campos válidos abaixo, preserva o plano e a identidade da pasta. `bin/acorda.py:34`, `bin/acorda.py:44`, `bin/rc_sem_colher.py:344`. |
| `rc_sem_colher` e `colher_rc` | `- estado: POUSADAS` ainda é terminal. `- estado: fatia 3/5 POUSADA` e `- estado: fatia 3/? POUSADA` perdem o terminal. A leitura da trava usa `- travada por:` em campo próprio. A colheita aceita o terminal com marca `superado` e só aceita o plano armado com as condições da ACORDA. `bin/rc_sem_colher.py:187`, `bin/rc_sem_colher.py:413`, `bin/rc_sem_colher.py:547`, `bin/rc_sem_colher.py:613`, `bin/colher_rc.py:104`. |
| `codex_pergunta.sh --encadeia` | `- estado: armadaS` escapa da guarda que protege o plano armado de outra volta. Acrescentar `S` ao título depois do GO faz a comparação integral falhar. O próprio gerador escreve a primeira linha sem a fatia e a substitui ao armar. `bin/codex_pergunta.sh:590`, `bin/codex_pergunta.sh:607`, `bin/codex_pergunta.sh:611`. |

### BACKLOG

| Leitor | Exemplo e resultado nos dois casos |
|---|---|
| Hook, `rc_sem_colher`, censo e `interrompidas_estado` | `\| IDS \| descrição \| em voo \| …` some da leitura do bloco entre `OBRAS:INICIO` e `OBRAS:FIM`. A `/` invalida a célula de ID para o regex compartilhado. Com `ID` na primeira célula e `descriçãoS` na segunda, a linha mantém a identidade e o veredito da terceira célula. O extrator de token do censo, isoladamente, ainda vê `ID`, mas a linha inválida já ficou fora da lista que o alimenta. `bin/hook_stop_fila1.py:128`, `bin/hook_stop_fila1.py:266`, `bin/hook_stop_fila1.py:288`, `bin/rc_sem_colher.py:701`, `bin/disjuntor.py:3158`, `bin/disjuntor.py:3229`, `bin/interrompidas_estado.py:93`. |
| Marcadores, alarme e handoff | `ORDEM-VIVA-TOPO: IDS` passa a apontar para a string inteira, sem linha correspondente. `PRODUTO=IDS` em `RAIAS` também devolve a string inteira e perde a associação com a linha e a pasta canônicas. O handoff herda o veredito do ponteiro e sua busca literal de avais perde `\| IDS \|`. Já o contador bruto do alarme ainda conta a linha aberta do exemplo. `bin/hook_stop_fila1.py:266`, `bin/rc_sem_colher.py:679`, `bin/rc_sem_colher.py:717`, `bin/handoff_sessao.sh:71`, `bin/handoff_sessao.sh:172`, `bin/alarme_sessao_ociosa.py:90`. |
| `backlog_estado.py` | A busca com `ID` falha se a primeira célula virar `IDS`. Na célula de estado, `**POUSADA**S` ainda fecha, mas `S` antes de `**POUSADA**` perde o prefixo terminal. No escritor, 288 caracteres de texto mais `S` e os dois espaços da célula dão 300 e passam. Com 289, dão 301 e a porta recusa. A ferramenta mede a célula, não a linha inteira. `bin/backlog_estado.py:29`, `bin/backlog_estado.py:51`, `bin/hook_stop_fila1.py:66`. |
| `gerar_backlog_topo` e `fabricante_alvo` | No controle numérico `O9`, `\| O9S \| …` desaparece dos dois leitores. Com `O9` intacto e o sufixo na descrição, ambos continuam lendo `O9`. No topo público, a fatia após um título em negrito pode ficar fora do título extraído. `bin/gerar_backlog_topo.py:16`, `bin/gerar_backlog_topo.py:28`, `bin/fabricante_alvo.py:251`. |

### Commit e recibo [nao verificado]

| Leitor | Exemplo e resultado nos dois casos |
|---|---|
| `commit_msg.sh` → B3, e vínculo da árvore à obra | `OBRA: IDS` rende lista vazia de declarações. Num merge com essa única linha, o disjuntor devolve `rc=1` e o hook recusa antes de consultar o recibo. O mesmo parser impede vincular a árvore a `ID` por essa mensagem. Em commit comum, o hook passa pela guarda LEI-AKITA, sem aplicar a porta de merge. `bin/commit_msg.sh:25`, `bin/commit_msg.sh:33`, `bin/commit_msg.sh:43`, `bin/disjuntor.py:1500`, `bin/disjuntor.py:1540`, `bin/disjuntor.py:2375`. |
| `APROVA-DIFF` | `APROVA-DIFF IDS guardado=<sha256>` e `APROVA-DIFF ID guardado=<sha256>S` falham. O recibo canônico da pasta `logs/ID/final/` continua legível com o digest correto. Se o merge guardado chega à porta com declaração válida e só um recibo ornamentado, falta o digest aprovado para a obra e a porta devolve `rc=5`. `bin/disjuntor.py:2465`, `bin/disjuntor.py:2515`, `bin/disjuntor.py:2532`. |
| Ativação do AVAL-CONFERIDO e assunto de pouso | `OBRA: AVAL-CONFERIDO-NO-CENSO-0712-1345S` passa pelo pré-filtro do Git, mas falha na comparação da linha exata, mesmo com `AVAL:` correto. Já o assunto `POUSO IDS` continua lido como `POUSO ID`. São dois leitores distintos. `bin/disjuntor.py:3293`, `bin/disjuntor.py:3361`, `bin/rc_sem_colher.py:181`, `bin/rc_sem_colher.py:431`. |

### RELATO

| Leitor | Exemplo e resultado nos dois casos |
|---|---|
| Marca V6, colheita e vigia | `- 15:10 colhido IDS c25/r.rc (15:05)` perde a marca. Também perde se `S` entrar entre o caminho e a abertura do horário. `- 15:10 colhido ID c25/r.rc (15:05)S` conserva a chave `(ID, c25/r.rc, 15:05)`. O mesmo vale para `superado`. `colher_rc` e `rito colheita` recusam a marca sem a chave esperada. O vigia deixa de reconhecê-la como colhida por essa via, inclusive para recibos de aval. `bin/rc_sem_colher.py:162`, `bin/rc_sem_colher.py:190`, `bin/rc_sem_colher.py:209`, `bin/rc_sem_colher.py:487`, `bin/colher_rc.py:90`, `bin/rito.py:41`. |
| Topo, `lei:` e `PAREI: !` | `lei: IDS falta regra` e `PAREI: ! IDS \| espera Ronald` preservam `ID` e estacionam a obra andável. O mesmo vale abaixo de uma linha de diário enquanto estiverem no topo. Depois da primeira `## ` ou do segundo `# RELATO`, ficam fora. Stop, alarme, vigia e handoff consultam esse recorte ou o veredito dele. `bin/disjuntor.py:1062`, `bin/hook_stop_fila1.py:540`, `bin/hook_stop_fila1.py:1733`, `bin/rc_sem_colher.py:799`, `bin/alarme_sessao_ociosa.py:143`, `bin/handoff_sessao.sh:101`. |
| Censo e `ESPERANDO:` | `PAREI: censo-IDS \| espera Codex` e `PAREI: censo-ID \| espera CodexS` perdem a forma literal e saem da faixa de censo. `ESPERANDO: IDS \| pid=42` falha por ter produtor com mais de uma palavra. Acrescentar o sufixo ao campo `pid=` também falha. `bin/disjuntor.py:3012`, `bin/hook_stop_fila1.py:475`, `bin/hook_stop_fila1.py:910`, `bin/hook_stop_fila1.py:925`. |
| B3 e `DESPACHO` | `ERRO-BOBO IDS: motivo` conserva `ID`, assim como `DESENHO IDS: …` se os campos obrigatórios valerem. Acrescentar a fatia a uma declaração B3 já lida muda o hash da linha. `DESPACHO IDS: …` deixa de casar. `DESPACHO ID: …S` conserva `ID` e permite a exceção se o corpo trouxer Sonnet e a causa exigida. `bin/disjuntor.py:960`, `bin/disjuntor.py:1015`, `bin/disjuntor.py:1121`, `bin/disjuntor.py:3931`, `bin/disjuntor.py:4034`. |

A identidade **muda como string** nos marcadores do BACKLOG. Nas declarações mecânicas de commit, recibo e colheita ornamentadas, ela **desaparece da leitura**. Nas posições de prosa aceitas, continua `ID`. `bin/hook_stop_fila1.py:266`, `bin/rc_sem_colher.py:679`, `bin/disjuntor.py:2201`, `bin/disjuntor.py:2465`, `bin/rc_sem_colher.py:162`.

## 3. Posição que respeita o literal

**Nenhuma atende ao aval inteiro com os leitores atuais.** Os três bloqueios são a linha `OBRA:` ancorada até o fim, o gerador automático da primeira linha do `PROXIMO.md` e a linha literal do censo no RELATO. Há posições compatíveis em parte, como a descrição do BACKLOG, o título de um `PROXIMO.md` fornecido à colheita e a cauda de uma marca V6 depois do horário. Para valer em todos os registros, o próximo passo é devolver ao chat a escolha entre ajustar o literal para permitir metadado separado e autorizar mudanças nos escritores e leitores. `x_aval.txt:1`, `bin/disjuntor.py:2201`, `bin/codex_pergunta.sh:590`, `bin/hook_stop_fila1.py:475`, `bin/backlog_estado.py:36`, `bin/rc_sem_colher.py:162`.

## 4. Histórico da DIA

- O histórico anexado mostra o pouso `0747ffc92` em **05/12**. O rótulo `f35` para esse pouso está **[nao verificado]** no extrato Git e aparece ligado ao mesmo commit no RELATO da cópia, em `pouso_f35/r.rc`. O pouso `c25`, `1bed50241`, consta em **10/12** nos dois anexos. `x_git_dia.txt:14`, `x_git_dia.txt:15`, `app/docs/RELATO.md:238`, `x_git_dia.txt:2`, `x_git_dia.txt:3`, `x_dia.txt:1`.
- A **3ª fatia é compatível com a sequência**. Depois dos dois pousos, a obra está viva com `RESTO-35` em cópia e `MOTOR-14` após o comboio. O ordinal registrado no contrato, o total `N` e a ausência de outros pousos fora do extrato ficam **[nao verificado]**. Os anexos exibem árvores diferentes para `1bed50241`, `a2e7ae55d` e `3188e126d`. A árvore exata fica **[nao verificado]**. `x_aval.txt:1`, `x_dia.txt:10`, `x_git_dia.txt:3`, `x_dia.txt:1`.

## 5. Selos que mordem

- **Commit e recibo:** `test_b3_solta_sozinho.sh` cobre declaração inválida, vínculo da árvore e recibo por identidade. `test_wrapper2_lista_fechada.sh` cobre o recibo exato, outra identidade e quebra de linha. `test_censo_antes_da_vaga.sh` cobre a linha exata do merge de ativação. `bin/tests/test_b3_solta_sozinho.sh:662`, `bin/tests/test_wrapper2_lista_fechada.sh:164`, `bin/tests/test_censo_antes_da_vaga.sh:664`, `bin/tests/test_censo_antes_da_vaga.sh:1809`.
- **Plano e colheita:** `test_acorda.sh` muda o estado de um plano armado. `test_codex_pergunta.sh` cobre plano armado de outra volta e alteração depois do GO. `test_colher_rc.sh` e `test_rc_sem_colher.sh` cobrem a chave V6, o plano e o efeito de perder a marca. `bin/tests/test_acorda.sh:524`, `bin/tests/test_codex_pergunta.sh:1252`, `bin/tests/test_colher_rc.sh:167`, `bin/tests/test_colher_rc.sh:224`, `bin/tests/test_rc_sem_colher.sh:1257`.
- **Fila e topo:** `test_hook_nao_cobra_congelado.sh` e `test_raias_viva.sh` cobrem ponteiro ausente ou parado. `test_parei_estaciona_so_a_obra.sh` cobre o ID e as bordas do topo. `test_censo_antes_da_vaga.sh` cobre a faixa de censo. `test_agente_no_modelo.sh` cobre o despacho por obra. `bin/tests/test_hook_nao_cobra_congelado.sh:143`, `bin/tests/test_raias_viva.sh:68`, `bin/tests/test_parei_estaciona_so_a_obra.sh:70`, `bin/tests/test_parei_estaciona_so_a_obra.sh:210`, `bin/tests/test_censo_antes_da_vaga.sh:1231`, `bin/tests/test_agente_no_modelo.sh:212`.
- O teto de 300 tem guarda no escritor opcional. Um selo que exija `fatia k/N` nos quatro registros fica **[nao verificado]**. Os resultados acima vêm da leitura e da simulação em memória. Nenhum selo foi rodado. `x_leis_vivo.md:137`, `bin/backlog_estado.py:51`.

## 12/12 16:22 · sessao 954f0c4b11d2 · FOLHA-ONLINE-DEFASAGEM-DO-GRAVADO · leitura · origem=Code

RESUMO: bloqueia 5 | proximo: rodar a sonda na sombra para identificar a etapa e a causa por evento | onde: app/ponto/tests/folha_c89_sonda.py:233

## 1. Por que a main pode deixar a fila pendente

O anexo de produção mostra **46 dos 48 eventos listados ainda sem baixa**, com **77 pendentes no total, todos com zero tentativas e sem erro**. O mais antigo foi criado em 07/12. O anexo da sombra mostra cinco grupos de colaborador com falha. A causa por colaborador e a passagem efetiva de cada evento pelo consumidor da main estão **[nao verificado]**. As linhas dos anexos abaixo são contadas a partir da primeira linha de conteúdo. (x_producao.txt:3, x_producao.txt:9, x_falha_sombra.txt:3)

Na **main**, se a rodada chega ao lote e recebe `adiar=True` sem falha, ela soma `adiados` e deixa `processado_em`, `tentativas` e `erro` como estavam. A próxima chamada pode pegar o mesmo evento. Uma exceção capturada ou uma falha registrada pelo processamento tem prioridade e incrementa as tentativas. O anexo traz o chamador, mas a implementação dos auxiliares da main está **[nao verificado]**. (x_consumidor_main.txt:47, x_consumidor_main.txt:54, x_consumidor_main.txt:66, x_consumidor_main.txt:86)

Na **candidata**, há duas guardas de negócio que explicam essa assinatura. A sonda abaixo identifica quando elas são efetivamente chamadas e quais motivos retornam. (app/chamados/reconciliador.py:2108, app/chamados/reconciliador.py:2120)

- **Chamado de cobrança sem furo, CSF.** Para uma cobrança viva de uma célula candidata dos dias do lote, qualquer lista não vazia de impedimentos adia. A lista pode vir de via ou código da lavra, marco pendente, relógio, dia sem encerramento, cobrança órfã de regeneração ou resposta sem veredito na conversa de origem ou destino. Um teste cobre o evento ainda pendente com zero tentativas **depois** do teto, enquanto a conversa segue aberta, e a baixa após a devolução da pergunta. Cinco dias são compatíveis com uma guarda persistente. A guarda concreta dos cinco colaboradores está **[nao verificado]**. (app/chamados/reconciliador.py:2147, app/chamados/reconciliador.py:2164, app/ponto/supra_juiz.py:648, app/ponto/supra_juiz.py:754, app/ponto/supra_juiz.py:785, app/ponto/tests/test_e4b_c12_conversa.py:174)
- **Pergunta órfã.** A etapa varre o colaborador inteiro. Uma órfã viva, sem resposta, com a lâmpada do próprio marco acesa, adia pelo teto se o dia for hoje ou futuro, ou se o encerramento ainda depender do relógio. Turno aberto sem escala ou ausência de previsto deixam a pergunta viva por essa via, sem retornar `TETO`. Assim, a idade do evento também não identifica a pergunta que o segura. (app/chamados/reconciliador.py:1352, app/chamados/reconciliador.py:1368, app/chamados/reconciliador.py:1392, app/chamados/reconciliador.py:1453, app/chamados/reconciliador.py:1470)

Na main, o pedido financeiro, quando presente e ainda sem recálculo, vem antes do juízo do lote. Fábrica de perguntas e ponta pequena também são chamadas mesmo com `adiar=True`, em etapa própria, se o fluxo chegar lá. O efeito em chamado ou pergunta depende da guarda encontrada. Defasagem do gravado, retenção no TXT e defeito vivo de produção para estes cinco estão **[nao verificado]**. (x_consumidor_main.txt:45, x_consumidor_main.txt:54, x_consumidor_main.txt:57, x_consumidor_main.txt:74, x_producao.txt:3)

## 2. O que muda na candidata

| Caminho | Efeito se ocorrer após o pouso | [nao verificado]
|---|---|
| **Vínculo da lavra.** Célula ausente ou com identidade divergente, referência inválida, despacho suspenso ou evento legado anterior a um carimbo da célula. | A candidata pode gravar `sem vínculo demonstrável com a lavra` e cobrar uma tentativa daquele evento **sem lançar exceção**. Uma foto identificada como superada tem outro tratamento: baixa com a relavra admitida na unidade quando esta pode baixar, ou com prova de que a sucessora já baixou. Sem essa prova, pode ficar adiada. (app/chamados/reconciliador.py:1814, app/chamados/reconciliador.py:1832, app/chamados/reconciliador.py:1871, app/chamados/reconciliador.py:1908) |
| **Publicação esgotada da mesma foto.** | Pode barrar a admissão e debitar o evento que reencontra aquela foto. A seleção que retém a foto exige `publicacao=True` e a mesma identidade da lavra. Há teste em que um evento comum esgotado continua no alarme e outro evento da mesma foto baixa. (app/chamados/reconciliador.py:88, app/chamados/reconciliador.py:119, app/chamados/reconciliador.py:1821, app/ponto/tests/test_folha_online_defasagem.py:191) |
| **Pedido financeiro.** | Referência a outro banco ou schema, pedido sem vínculo vigente, selo de estoque incompleto ou divergente, erro do escritor ou ausência de lavra fora dos vetos admitidos podem cobrar tentativa **só do pedido que falhou**. A etapa financeira bem-sucedida pode ficar carimbada mesmo se a unidade de célula falhar depois. (app/chamados/reconciliador.py:1723, app/chamados/reconciliador.py:1752, app/chamados/reconciliador.py:1973, app/chamados/reconciliador.py:1993, app/chamados/reconciliador.py:2034, app/chamados/reconciliador.py:2075, app/ponto/tests/test_folha_online_defasagem_c27_fila.py:347) |
| **Exceção na unidade de célula.** | Rejunção, retratação estrita, fecho, S2, entrega da relavra, fábrica ou ponta pequena podem desfazer os efeitos da unidade e gerar diagnóstico para os eventos do lote travado. A main do anexo já conta exceções e falhas reportadas, mas sua etapa de fábrica e HE roda separada do bloco anterior. (app/chamados/reconciliador.py:1791, app/chamados/reconciliador.py:1856, app/chamados/reconciliador.py:1877, app/chamados/reconciliador.py:2102, app/chamados/veredito_lavrado.py:266, app/ponto/portas/celula.py:1258, x_consumidor_main.txt:50, x_consumidor_main.txt:57, x_consumidor_main.txt:72) |

Se a mesma falha persistir e o diagnóstico for gravado em cinco passadas, o evento chega ao teto de **5**, fica sem baixa, sai da seleção viva e entra no contador de mortos. A exceção na gravação do diagnóstico tem tratamento próprio e pode deixar o placar com falha sem avançar a tentativa. No mensal, falhar antes da entrega pode deixar a relavra por fazer. Se uma relavra com invalidação falhar na apuração e a invalidação for efetivada, a prontidão de uma projeção aberta pode passar a `projecao_vencida`. O efeito nas rubricas, no TXT e no gravado destes cinco está **[nao verificado]**. (app/chamados/reconciliador.py:1548, app/chamados/reconciliador.py:1593, app/chamados/reconciliador.py:1890, app/chamados/reconciliador.py:2047, app/ponto/portas/celula.py:1245, app/ponto/services/fechamento.py:630, app/ponto/services/fechamento.py:2125, app/folha/export.py:1223)

A candidata mantém a saída saudável de **adiado**. A falha por vínculo legado é um comportamento adicional diante do código fornecido da main e pode ser regressão de compatibilidade se o evento antigo tiver uma sucessão legítima. Uma exceção numa etapa já presente na main pode revelar um problema comum, mas o trecho da main também a debitaria se ela ocorresse ali. A classificação dos cinco depende da etapa observada na sombra. (app/chamados/reconciliador.py:1814, app/chamados/reconciliador.py:1869, app/chamados/reconciliador.py:1930, x_consumidor_main.txt:66, x_consumidor_main.txt:74, x_falha_sombra.txt:3, [nao verificado])

## 3. Sonda para a sombra

Use o bloco como `logs/sombra/sonda_falhas_c90.py` e rode `SOMBRA_ARVORE=/caminho/da/copia/app bash bin/sombra.sh --rodar sonda_falhas_c90.py`. A chamada consome **a fila inteira uma vez**, como na primeira passagem do DIFF, e detalha os cinco IDs. Os observadores delegam aos juízes reais. O código captura exceções antes do truncamento da fila e imprime também os diagnósticos que dispensam exceção. (bin/sombra.sh:182, bin/sombra.sh:615, app/scripts/folha_c21_sessao.sh:81, app/ponto/tests/folha_c89_sonda.py:210, app/chamados/reconciliador.py:1741, app/chamados/reconciliador.py:1890)

A sonda reutiliza o executor temporário da c89 para **`ponto.0079` e `escala.0046`**, a proteção de sequências e a conferência pós-rollback. A transação externa usa o mesmo autocommit desligado da c89, com savepoint SQL e `raise` ao fim. Isso permite que o consumidor abra seu próprio `atomic(durable=True)` sem um `atomic()` Django externo na pilha. A saída remove CPF e os nomes mascarados pela sombra. Sintaxe conferida localmente. Execução na sombra **[nao verificado]**. (app/ponto/tests/folha_c89_sonda.py:33, app/ponto/tests/folha_c89_sonda.py:105, app/ponto/tests/folha_c89_sonda.py:145, app/ponto/tests/folha_c89_sonda.py:451, app/ponto/tests/folha_c89_sonda.py:468, app/chamados/reconciliador.py:1993, bin/sombra_mascara.py:63)

```python
import io
import logging
import re
import runpy
import sys
import traceback
from collections import defaultdict
from contextlib import redirect_stderr, redirect_stdout
from unittest.mock import patch

sys.dont_write_bytecode = True

from django.conf import settings
from django.db import connection, transaction
from chamados import reconciliador as rec
from escala.models import EventoCelula
from ponto import supra_juiz

ALVOS = (220, 727, 902, 1039, 1086)
PESSOA = re.compile(r"\b(?:colaborador|usu[aá]rio)\s+\d{5,}\b", re.I)
CPF = re.compile(r"(?<!\d)\d{3}\.?\d{3}\.?\d{3}-?\d{2}(?!\d)")
ETAPAS = set("""
    _consumir_recalculo_da_regen _vinculo_da_lavra _consumir_unidade_celula
    trava_na_ordem _entregar_relavra perguntas_da_relavra_do_destino lavrar
    _processar_eventos_do_colaborador rejuntar_celula_dos_vivos
    rejuntar_perguntas_dos_eventos retratar_perguntas_absolvidas_por_celula
    _retratar_cobrancas_das_celulas_do_lote retratar_chamados_absolvidos_por_celula
    retratar_premissa_morta_colab encerrar_orfas_pela_lampada fechar_pelo_marco_colab
    perguntar_por_eventos decidir_eventos
""".split())

registros = defaultdict(list)
guardas = defaultdict(set)
visto = set()


def limpar(texto):
    return CPF.sub("[CPF]", PESSOA.sub("[nome]", texto))


def registrar(cid, exc, etapa, eventos=()):
    quadros = traceback.extract_tb(exc.__traceback__)
    etapa = next((q.name for q in reversed(quadros) if q.name in ETAPAS), etapa)
    chave = (cid, id(exc), etapa)
    if chave in visto:
        return
    visto.add(chave)
    cauda = "".join(traceback.format_exception(exc)).splitlines()[-6:]
    registros[cid].append((exc, limpar(
        f"etapa={etapa} eventos={tuple(eventos)} "
        f"classe={type(exc).__module__}.{type(exc).__qualname__} mensagem={exc}\n"
        + "\n".join(cauda)
    )))


def captar(_logger, _msg, *args, **kwargs):
    exc = sys.exc_info()[1]
    frame = sys._getframe(1)
    etapa = frame.f_code.co_name
    while exc is not None and frame is not None:
        codigo = frame.f_code
        if codigo is rec._consumir_unidade_celula.__code__:
            cid = frame.f_locals["colab_id"]
            if cid in ALVOS:
                registrar(cid, exc, etapa, frame.f_locals.get("ids_da_unidade", ()))
            return
        if codigo is rec.consumir_eventos_celula.__code__:
            cid = frame.f_locals.get("colab_id")
            evento = frame.f_locals.get("evento")
            if cid in ALVOS:
                registrar(cid, exc, "financeiro", () if evento is None else (evento.pk,))
            return
        frame = frame.f_back


csf_real = supra_juiz.pode_executar_csf
orfa_real = rec.veredito_orfa
vinculo_real = rec._vinculo_da_lavra


def csf(ch, cel, **kwargs):
    valor = csf_real(ch, cel, **kwargs)
    if (valor and ch.colaborador_id in ALVOS
            and sys._getframe(1).f_code is rec._retratar_cobrancas_das_celulas_do_lote.__code__):
        guardas[ch.colaborador_id].add(
            f"etapa=CSF chamado={ch.pk} dia={cel.data} guardas={valor}")
    return valor


def orfa(p, *args, **kwargs):
    valor = orfa_real(p, *args, **kwargs)
    if valor == rec.TETO and p.disputa.colaborador_id in ALVOS:
        guardas[p.disputa.colaborador_id].add(
            f"etapa=órfã pergunta={p.pk} dia={p.data_evento} guarda=teto")
    return valor


def vinculo(evento, celula, banco):
    valor = vinculo_real(evento, celula, banco)
    if evento.colaborador_id in ALVOS and valor != (True, False):
        pedido = evento.pedido_recalculo
        politica = isinstance(pedido, dict) and "politica_lavra" in pedido
        campos = ("gerada_em", "regenerada_em", "editada_em", "julgada_em", "veredito_em")
        posteriores = [campo for campo in campos if celula is not None
                       and getattr(celula, campo) is not None
                       and getattr(celula, campo) > evento.criado_em]
        guardas[evento.colaborador_id].add(
            f"etapa=vínculo evento={evento.pk} célula={getattr(celula, 'pk', None)} "
            f"vínculo={valor[0]} superada={valor[1]} política={politica} "
            f"carimbos_posteriores={posteriores}")
    return valor


class FimEnsaio(Exception):
    pass


def sondar():
    if (settings.SETTINGS_MODULE != "config.settings.sombra"
            or connection.vendor != "postgresql"
            or connection.settings_dict["NAME"] != "sombra"
            or connection.settings_dict["HOST"] != "sombra_db"
            or not connection.get_autocommit()):
        raise RuntimeError("Conexão fora da sombra ou sem autocommit inicial.")
    with connection.cursor() as cursor:
        cursor.execute("SELECT current_database(), current_schema()")
        if cursor.fetchone() != ("sombra", "juliani"):
            raise RuntimeError("Conexão fora de sombra/juliani.")

    c89 = runpy.run_path("/app/ponto/tests/folha_c89_sonda.py")
    catalogo = c89["retrato_schema"]()
    foto = c89["foto_reversao"](sem_coluna_temporaria=True)
    connection.set_autocommit(False)
    try:
        with connection.cursor() as cursor:
            cursor.execute("SET TRANSACTION ISOLATION LEVEL REPEATABLE READ")
        c89["proteger_sequencias"]()
        with transaction.atomic():
            c89["aplicar_migracoes_temporarias"](catalogo)

        with c89["reverter_ato"]("sonda_falhas_c90"):
            fila = rec.eventos_pendentes().filter(colaborador_id__in=ALVOS)
            antes = {pk: tent for pk, tent in fila.values_list("pk", "tentativas")}
            with redirect_stdout(io.StringIO()), redirect_stderr(io.StringIO()):
                with patch.object(logging.Logger, "exception", captar), \
                     patch.object(logging.Logger, "handle", lambda *_: None), \
                     patch.object(supra_juiz, "pode_executar_csf", csf), \
                     patch.object(rec, "veredito_orfa", orfa), \
                     patch.object(rec, "_vinculo_da_lavra", vinculo):
                    c89["executar_callbacks"]()
                    placar = rec.consumir_eventos_celula()

            linhas = list(EventoCelula.objects.filter(pk__in=antes).order_by("pk").values_list(
                "pk", "colaborador_id", "tentativas", "processado_em", "erro"))
            print("placar", placar)
            for cid in ALVOS:
                print(f"colab={cid}")
                for guarda in sorted(guardas[cid]):
                    print(limpar(guarda))
                for _, texto in registros[cid]:
                    print(texto)
                for pk, dono, tent, baixa, erro in linhas:
                    if dono != cid:
                        continue
                    diagnostico = erro.removeprefix(f"evento={pk} ")
                    etapa = "fila"
                    if diagnostico.startswith("sem vínculo demonstrável"):
                        etapa = "vínculo da lavra"
                    elif diagnostico.startswith("origem=") and " esgotada " in diagnostico:
                        etapa = "publicação da foto"
                    print(limpar(f"etapa={etapa} evento={pk} baixa={baixa is not None} "
                                 f"tentativas={antes[pk]}->{tent} erro={erro or '-'}"))
                if not registros[cid]:
                    print("classe=- mensagem=- traceback=- (sem exceção capturada)")
            raise FimEnsaio()
    finally:
        connection.run_on_commit.clear()
        connection.rollback()
        connection.set_autocommit(True)
        if (c89["retrato_schema"]() != catalogo
                or c89["foto_reversao"](sem_coluna_temporaria=True) != foto):
            raise RuntimeError("Catálogo ou dados divergentes após rollback.")


try:
    sondar()
except FimEnsaio:
    print("ROLLBACK conferido", flush=True)
except Exception as exc:
    registrar(None, exc, "sonda")
    print(registros[None][-1][1], flush=True)
    raise SystemExit(1) from None
```

## 4. Cura na origem e regra do DIFF

- **Se a sonda confirmar rejeição de legado legítimo pela c90**, o sítio é a admissão em `_vinculo_da_lavra` e a prova de sucessão em `_consumir_unidade_celula`. A regra proposta é reconhecer o legado como superado somente com prova do mesmo fato e da relavra sucessora, sob trava. A porta `emitir_evento_celula` já grava a identidade completa das novas emissões. **RED:** evento legado da mesma célula, carimbo posterior e sucessão comprovável. Antes da baixa da sucessora, zero tentativas e sem baixa do legado. Depois, baixa do legado sem repetir efeitos. Controle com célula ausente ou vínculo ambíguo continua falhando. (app/chamados/reconciliador.py:1832, app/chamados/reconciliador.py:1908, app/ponto/portas/celula.py:1176, app/ponto/tests/test_folha_online_defasagem.py:177, app/ponto/tests/test_folha_online_defasagem.py:229)
- **Se a sonda confirmar guarda de negócio válida**, preserve o adiamento e acompanhe a condição que o libera. Para CSF com conversa, o sítio de uma eventual correção é a porta que grava o veredito e acorda as células afetadas. Para cobrança órfã de regeneração, o rejulgamento pertence ao emissor. **RED:** chamar o consumidor antes e depois da liberação, manter chamado e pergunta protegidos com zero tentativas enquanto a guarda vigora, depois obter baixa e uma única trilha. A cópia já tem testes para conversa, teto e reentrega após devolução. (app/chamados/models.py:3876, app/chamados/signals.py:287, app/escala/services/regeneracao.py:20, app/ponto/tests/test_e4b_c12_conversa.py:174, app/ponto/tests/test_e4b_c12_conversa.py:197, app/ponto/tests/test_e4b_c5_sem_banco.py:430)
- **Se sair uma exceção real**, o sítio da cura é a etapa que a produziu. **RED:** reproduzir o dado mínimo pela função real, exigir que a causa original fique observável e que a unidade desfaça os efeitos quando falhar, e verificar baixa e efeitos únicos após corrigir a origem. O erro específico e a correção correspondente estão **[nao verificado]**. (app/chamados/reconciliador.py:1856, app/chamados/reconciliador.py:1877, app/ponto/portas/celula.py:1256)
- **No DIFF**, `drenar_fila` precisa distinguir, por **ID de evento**, baixa, adiamento com motivo observado, e falha. `adiados` agregado sozinho é insuficiente. Preserve o vermelho para falha do consumidor, débito novo, morto, pedido mensal sem baixa ou pendência sem causa demonstrada. Uma guarda comprovada do estoque inicial pode aparecer no relatório como pendência esperada. Se ela impedir a medição de um ato ou a comparação do gravado, marque a medição como bloqueada com o ID e o motivo. **RED da sonda:** no mesmo ensaio, um evento legitimamente adiado e outro com falha. O primeiro aparece no relatório e o segundo continua derrubando o DIFF. (app/ponto/tests/folha_c89_sonda.py:210, app/ponto/tests/folha_c89_sonda.py:227, app/ponto/tests/folha_c89_sonda.py:412, app/chamados/reconciliador.py:1847, app/chamados/reconciliador.py:1871, app/chamados/reconciliador.py:1890)

## 12/12 16:19 · sessao 430fe3509e76 · RETRATO-CAI-NO-LINK · leitura · origem=Code

RESUMO: achado | proximo: preencher USUARIO_ID e rodar a sonda | onde: bin/sonda_leitura.sh:239

`USUARIO_ID` recebe o mesmo ID passado em `--usuario`. O ID da sonda anterior está [nao verificado]. O envelope aceita um arquivo `.py`, executa no schema `juliani` e configura a role `leitor`. O Python abre uma transação `REPEATABLE READ, READ ONLY`. O envelope mantém sua própria trilha de execução. `app/folha/management/commands/sondar_botoes_do_retrato.py:13` · `bin/sonda_leitura.sh:68` · `bin/sonda_leitura.sh:140` · `bin/sonda_leitura.sh:239` · `bin/sonda_leitura.sh:248` · `app/chamados/management/commands/medir_ramo_slot_celula.py:266`

Cada par entra em uma única linha agregada. `+` reúne guardas do mesmo tipo de verbo e `|` mantém a correspondência entre tipos de verbo e guardas. `glpi_misto` indica ofertas sem formulário com e sem ticket no mesmo par. Outubro é apurado pela data civil. A sintaxe e a soma foram exercitadas em memória. A execução em produção e a repartição das 30 ocorrências estão [nao verificado]. `app/chamados/services/tarefa_do_dia.py:1039` · `app/chamados/services/tarefa_do_dia.py:1044` · `app/chamados/models.py:52`

```python
# Imports padrão conferidos em app/core/observ.py:7 e :9,
# app/folha/tests/test_os6_botao_do_dia_c2.py:3 e :9,
# app/folha/management/commands/sondar_botoes_do_retrato.py:3.
import logging
import sys
from contextlib import contextmanager
from datetime import date
from functools import partial
from unittest.mock import patch

# app/folha/management/commands/sondar_botoes_do_retrato.py:18
# app/chamados/management/commands/medir_ramo_slot_celula.py:9 e :11
from django.contrib.auth import get_user_model
from django.db import connection, transaction
from django.utils import timezone

# app/chamados/services/fio.py:405
# app/colaboradores/models.py:283
# app/colaboradores/views.py:940, :944 e :953
# app/folha/export.py:1356
# app/folha/retrato_folha.py:971 e :1022
# app/ponto/precedencia.py:242 e :259
from chamados.services import fio
from colaboradores.models import Colaborador
from colaboradores.views import (
    _pode_abrir_porta_do_retrato,
    _pode_ver_retratos_na_gaveta,
    _retratos_visiveis_na_gaveta,
)
from folha.export import ROTULO_DO_MOTIVO_DIARIO
from folha.retrato_folha import linhas_por_colab_do_retrato, portas_e_dias_da_linha
from ponto.precedencia import fatos_do_dia, fatos_do_periodo

USUARIO_ID = None  # ID passado em --usuario na sonda original.
MOTIVOS_DIARIOS = {*ROTULO_DO_MOTIVO_DIARIO, "ferias_com_batida"}


class ErroDaSonda(RuntimeError):
    pass


def local_do_erro(pilha):
    while pilha.tb_next is not None:
        pilha = pilha.tb_next
    return f"{pilha.tb_frame.f_code.co_filename}:{pilha.tb_lineno}"


def guarda_da_pergunta(locais):
    # Lê o cache preenchido pelo predicado que já devolveu False.
    # app/chamados/services/apresentacao_resposta.py:17
    # app/chamados/services/fio.py:380
    leitura = vars(locais["resposta"])["leitura"]
    if not leitura.respondida:
        return "sem_resposta_vigente"
    if leitura.resposta.validada_em:
        return "ja_validada"
    if locais["pergunta"].pendencia_admin:
        return "pendencia_admin"
    return locais["estado_aplicacao"]["estado"]


@contextmanager
def observar_fio(falhas):
    cod_alvos = fio.alvos_disponiveis_no_fio.__code__
    cod_cabecalho = fio.disputa_do_cabecalho_no_fio.__code__
    cod_validar = fio.pode_validar_pergunta_no_fio.__code__
    cod_testemunha = fio.estado_aplicacao_no_fio.__code__
    cod_fatos = fatos_do_periodo.__code__
    cabecalhos, recusas, ofertas = {}, {}, {}

    def colher(frame, evento, valor):
        codigo = frame.f_code
        if evento == "exception" and codigo in (cod_testemunha, cod_fatos):
            _, erro, pilha = valor
            if isinstance(erro, Exception):
                falhas.append(f"{type(erro).__name__} em {local_do_erro(pilha)}")
        elif evento == "return":
            if codigo is cod_cabecalho:
                pai = frame.f_back.f_locals
                cabecalhos[pai["chave"]] = (
                    bool(valor), tuple(p.pk for p in pai["selecionadas"]),
                )
            elif codigo is cod_validar and valor is False:
                chave = frame.f_back.f_back.f_locals["chave"]
                locais = frame.f_locals
                recusas[chave, locais["pergunta"].pk] = guarda_da_pergunta(locais)
            elif codigo is cod_alvos and valor is not None:
                alvos = frame.f_locals["alvos"]
                for chave, (chamado, tem_formulario) in valor.items():
                    if chamado is not None and not tem_formulario:
                        _, pergunta_id, verbo = alvos[chave]
                        ofertas.setdefault(chave[1], []).append(
                            (chave, chamado, pergunta_id, verbo),
                        )
        return colher

    def selecionar(frame, evento, valor):
        codigo = frame.f_code
        if codigo is cod_cabecalho and frame.f_back.f_code is not cod_alvos:
            return None
        if codigo is cod_validar:
            gerador = frame.f_back
            if gerador.f_code.co_name != "<genexpr>" or gerador.f_back.f_code is not cod_alvos:
                return None
        if codigo in (cod_alvos, cod_cabecalho, cod_validar, cod_testemunha, cod_fatos):
            frame.f_trace_lines = False
            return colher
        return None

    anterior = sys.gettrace()
    sys.settrace(selecionar)
    try:
        yield ofertas, cabecalhos, recusas
    finally:
        sys.settrace(anterior)


def classificar(oferta, cabecalhos, recusas):
    chave, chamado, pergunta_id, verbo = oferta
    tem_glpi = bool(chamado.ticket_id_glpi)
    if verbo == "decidir" and tem_glpi:
        return verbo, {"ticket_glpi"}, tem_glpi
    if verbo != "validar":
        raise ErroDaSonda("Oferta sem formulário com guarda desconhecida")

    tem_cabecalho, selecionadas = cabecalhos[chave]
    guardas = set()
    if pergunta_id is not None:
        rotulo = "validar_com_pergunta"
    elif chamado.modulo_origem == "gps_fora_geofence":
        rotulo = "validar_geofence"
        guardas.add("geofence_sem_gps")
    else:
        rotulo = "validar_sem_pergunta"

    if not selecionadas:
        if not guardas:
            guardas.add("sem_pergunta_elegivel")
    elif not tem_cabecalho:
        guardas.add("sem_disputa_cabecalho")
    else:
        guardas.update(recusas[chave, pk] for pk in selecionadas)
    return rotulo, guardas, tem_glpi


def motivo_gravado(linha, iso):
    # app/folha/retrato_folha.py:104
    # app/folha/portas_retencao.py:309
    # app/folha/fora_da_folha.py:286
    for campo in ("motivos_por_dia", "tarefas_retencao"):
        motivos = {r["motivo"] for r in linha.get(campo) or () if r.get("data") == iso}
        if motivos:
            if motivos - MOTIVOS_DIARIOS:
                raise ErroDaSonda("Código de motivo diário desconhecido")
            return "+".join(sorted(motivos))
    return "sem_motivo_gravado"


def contar(usuario, agora, falhas):
    pares = {}
    pode_abrir = partial(_pode_abrir_porta_do_retrato, usuario)
    retratos = _retratos_visiveis_na_gaveta(usuario).filter(
        mes=11, ano=2026, empresa_id__in=(1, 2, 3, 4),
    ).order_by("empresa_id")
    for foto in retratos:
        linhas = linhas_por_colab_do_retrato(foto)
        ids = {linha["colab"] for linha in linhas.values() if linha.get("colab")}
        colabs = {
            str(pk): colab
            for pk, colab in Colaborador.objects.select_related("empresa").in_bulk(ids).items()
        }
        for cid, linha in linhas.items():
            colab = colabs.get(cid)
            if colab is None or colab.empresa_id != foto.empresa_id:
                continue
            with observar_fio(falhas) as (ofertas, cabecalhos, recusas):
                _, dias = portas_e_dias_da_linha(
                    linha, colab=colab, agora=agora, usuario=usuario,
                    pode_abrir=pode_abrir, somente_estados=True,
                )
                for iso, estado in dias.items():
                    if estado["estado"] != "acao_indisponivel":
                        continue
                    dia = date.fromisoformat(iso)
                    por_verbo, tickets = {}, set()
                    for oferta in ofertas[dia]:
                        verbo, guardas, tem_glpi = classificar(oferta, cabecalhos, recusas)
                        por_verbo.setdefault(verbo, set()).update(guardas)
                        tickets.add(tem_glpi)
                    verbos = sorted(por_verbo)
                    chave = (
                        foto.empresa_id, "|".join(verbos),
                        "|".join("+".join(sorted(por_verbo[v])) for v in verbos),
                        motivo_gravado(linha, iso),
                        fatos_do_dia(colab, dia)["faixa"] or "sem_dados",
                    )
                    par = (colab.pk, dia)
                    if par in pares:
                        raise ErroDaSonda("Par colaborador-data repetido")
                    pares[par] = chave, tickets, (dia.year, dia.month) == (2026, 10)
    return pares


def estatisticas(itens):
    return (
        len(itens),
        len({cid for cid, _, _ in itens}),
        sum(outubro for _, _, outubro in itens),
        sum(tickets == {True} for _, tickets, _ in itens),
        sum(len(tickets) == 2 for _, tickets, _ in itens),
        sum(outubro and tickets == {True} for _, tickets, outubro in itens),
        sum(outubro and len(tickets) == 2 for _, tickets, outubro in itens),
    )


def emitir(pares):
    grupos, total = {}, []
    for (cid, _), (chave, tickets, outubro) in pares.items():
        item = (cid, tickets, outubro)
        grupos.setdefault(chave, []).append(item)
        total.append(item)
    print(
        "empresa", "verbo", "guarda", "motivo", "faixa", "pares", "colaboradores",
        "pares_outubro", "pares_glpi_sim", "pares_glpi_misto",
        "pares_outubro_glpi_sim", "pares_outubro_glpi_misto", sep="\t",
    )
    for chave, itens in sorted(grupos.items()):
        print(*chave, *estatisticas(itens), sep="\t")
    print("TOTAL", "", "", "", "", *estatisticas(total), sep="\t")
    print("colaborador_id", "data", "verbo", "guarda", sep="\t")
    for (cid, dia), (chave, _, _) in sorted(pares.items()):
        print(cid, dia.isoformat(), chave[1], chave[2], sep="\t")


def main():
    if type(USUARIO_ID) is not int or USUARIO_ID <= 0:
        raise ErroDaSonda("Preencha USUARIO_ID com o ID usado em --usuario")
    falhas = []

    def observar_log(logger, registro):
        # Este diagnóstico instancia Exception e inclui a resposta no log.
        # app/chamados/services/materializacao.py:604 · app/core/observ.py:79
        if (registro.name == "chamados.materializacao"
                and registro.msg == "best-effort falhou: operacao=%s %s causa=%r"
                and registro.args[:1] == ("tipo_marco_divergente",)):
            return
        if registro.levelno >= logging.ERROR or (registro.exc_info and registro.exc_info[0]):
            falhas.append(f"Erro registrado em {registro.pathname}:{registro.lineno}")

    with patch.object(logging.Logger, "handle", observar_log), transaction.atomic():
        with connection.cursor() as cursor:
            cursor.execute("SET TRANSACTION ISOLATION LEVEL REPEATABLE READ, READ ONLY")
            cursor.execute("SELECT current_user")
            if cursor.fetchone()[0] != "leitor" or connection.schema_name != "juliani":
                raise ErroDaSonda("Execute pelo envelope como leitor no schema juliani")
        usuario = get_user_model().objects.filter(pk=USUARIO_ID).first()
        if usuario is None or not _pode_ver_retratos_na_gaveta(usuario):
            raise ErroDaSonda("Usuário inexistente ou sem acesso ao Retrato da Folha")
        pares = contar(usuario, timezone.now(), falhas)
        if falhas:
            raise ErroDaSonda(f"{len(falhas)} falha(s) durante a leitura. Primeira: {falhas[0]}")
    emitir(pares)


try:
    main()
except ErroDaSonda:
    raise
except Exception as erro:
    raise ErroDaSonda(
        f"{type(erro).__name__} em {local_do_erro(erro.__traceback__)}"
    ) from None
```

- `sem_pergunta_elegivel` — origem publica verbo errado. O `validar` residual aponta para um cartão sem pergunta elegível naquele turno. `app/chamados/services/tarefa_do_dia.py:886` · `app/chamados/services/fio.py:431` · `app/folha/tests/test_os6_botao_do_dia_c5.py:84`
- `ticket_glpi` — origem publica verbo errado para o cartão indicado. O `decidir` residual aponta para um cartão sem o formulário local de decisão. `app/chamados/services/tarefa_do_dia.py:886` · `app/chamados/services/fio.py:400` · `app/templates/chamados/partials/modal_fio.html:727`
- `geofence_sem_gps` — guarda certa, fica o aviso. `app/chamados/services/fio.py:389` · `app/chamados/services/fio.py:437` · `app/ponto/services/geofence.py:145`
- `sem_disputa_cabecalho` — guarda certa, fica o aviso. `app/chamados/services/fio.py:352` · `app/chamados/services/fio.py:440`
- `sem_resposta_vigente` — guarda certa, fica o aviso. `app/chamados/services/fio.py:382` · `app/chamados/juizes.py:1763`
- `ja_validada` — guarda certa, fica o aviso. `app/chamados/services/fio.py:382`
- `pendencia_admin` — guarda certa, fica o aviso. `app/chamados/services/fio.py:382`
- `espera_declarado_x_gravado` — guarda certa, fica o aviso. `app/chamados/services/fio.py:384`
- `indisponivel` — guarda certa, fica o aviso quando a testemunha devolve esse estado sem exceção. `app/chamados/services/fio.py:362` · `app/chamados/services/fio.py:384`
- `invalida` — guarda certa, fica o aviso. `app/chamados/services/fio.py:384` · `app/chamados/services/materializacao.py:1017`
- `bloqueada_competencia_entregue` — guarda certa, fica o aviso. `app/chamados/services/fio.py:385` · `app/chamados/services/materializacao.py:910`
- `bloqueada_sem_dia_do_fato` — guarda certa, fica o aviso. A seleção pelo turno já exclui a pergunta sem dia do fato. `app/chamados/services/fio.py:385` · `app/chamados/services/fio.py:431` · `app/chamados/juizes.py:351`

## 12/12 16:17 · sessao 8e5c72dc5882 · LIMPEZA-3-DISCO-1212-1318 · leitura · origem=Code

RESUMO: achado | proximo: tirar os vetos artificiais da c4 e rodar o seco real de worktrees pousadas ou fechadas | onde: x_mede_72.txt:14

**1. A via das 72 h continua no aval e ainda não pode ser a principal.** Nenhuma das datas fornecidas prova os três silêncios. O `ctime` data mudanças no inode do diretório. Os `mtime` datam alterações nos respectivos arquivos administrativos. O `%W` da c4 data a criação do diretório. A sonda usa `HEAD`, `index`, `gitdir` e `ORIG_HEAD` quando presentes, sem ler `commondir`. Para provar a via do aval seria preciso cobrir as 72 h com histórico de agente, job e commits atribuível à obra. O JSON de vaga registra chamadas do construtor, `jobs_vivos()` é uma fotografia e `pousos()` lê eventos de pouso e reversão no `HEAD`. `x_aval_1318.txt:1`, `x_mede_72.txt:13–18`, `bin/retencao_disco.py:815–818`, `bin/codex_pergunta.sh:423–441`, `bin/rc_sem_colher.py:431–445`, `bin/rc_sem_colher.py:465–484`.

**Caso concreto e dano real** — [nao verificado]. O anexo mostra 35 cópias rotuladas como abertas que passaram pelo filtro da sonda. Ela não verificou processo, `flock`, ref de rescaldo ou baixa. O dado deixa sem prova tanto um caso que reúna as condições da pergunta quanto um dano ocorrido. `x_mede_72.txt:5–21`, `x_mede_72.out.txt:1–4`, `x_mede_72.out.txt:14`.

**2. HEAD fora da `main` já é autorizado.** A cópia precisa passar por uma das vias do aval e pelos vetos. Gravada a ref para o **SHA efetivamente baixado**, ficam recuperáveis esse commit e seus ancestrais. A baixa elimina o checkout e seu estado administrativo próprio. Se a branch também baixar, perde-se seu nome local e pode-se perder o histórico que só existia no reflog. A presença de estado valioso desse tipo nas candidatas está [nao verificado]. A c4 ainda veta pela ancestralidade e, após remover a cópia, tenta `branch -d`. São dois pontos distintos a ajustar. `x_aval_1318.txt:1`, `bin/retencao_disco.py:604–609`, `bin/retencao_disco.py:755–760`, `bin/retencao_disco.py:869–890`.

**3. `__pycache__` ignorado pode sair** quando a única sobra for cache descartável, com arquivos regulares `.pyc` sob um componente real `__pycache__`. Exija `!!`, recuse links e qualquer outro conteúdo. A c4 também aceita `??`; a sonda só procura a substring `__pycache__` em linhas `!!`. Os 20 da sonda ainda precisam passar pela regra do produtor. `x_aval_1318.txt:1`, `bin/retencao_disco.py:585–603`, `bin/tests/test_retencao_copias.sh:159–172`, `x_mede_72.txt:17–19`, `x_mede_72.out.txt:15`.

**4. O vínculo com a obra é necessário. O nome é uma forma de prová-lo.** Para pouso ou fechamento, use vínculo inequívoco e estado vigente. Para a via de 72 h, use o mesmo vínculo para atribuir o histórico e excluir o topo e as raias da ORDEM VIVA. Obra aberta fora da ordem **pode sair** pelo literal se os três silêncios forem provados. Com esta sonda, **fica**. Cópia sem obra identificável pelo nome pode passar com outro vínculo inequívoco. Sem vínculo demonstrado, **fica**. Os 60 casos `sem obra` passaram pelo filtro, com o vínculo ainda em aberto. `x_aval_1318.txt:1`, `app/docs/LEIS.md:62`, `app/docs/BACKLOG.md:8–9`, `bin/hook_stop_fila1.py:242–285`, `bin/retencao_disco.py:538–548`, `x_mede_72.txt:10–18`, `x_mede_72.out.txt:13`.

**5. Contrato mínimo desta volta**

- **Por cópia.** Worktree registrada, caminho canônico sob a raiz do produtor, obra comprovadamente pousada ou fechada, fora do topo e das raias. Preserve as guardas de caminho e Git e o corte específico do `wt-vigia-tmux-132928`. Aceite árvore limpa ou só o cache do item 3. Exclua uso vivo por caminho, inode e montagem, conserve onde a inspeção for inconclusiva e mantenha a exclusão até a baixa. O `flock` cobre os admitidos pelo protocolo Codex. A exclusão dos demais acessos no host está [nao verificado]. Sob trava, reconfira ordem, identidade e SHA, grave a ref e use `git worktree remove` sem `--force`. Só baixe a branch correspondente se ainda apontar para o SHA salvo e estiver livre de outro checkout, com verificação válida até a baixa. `x_aval_1318.txt:1`, `app/docs/CORTES.md:648`, `bin/retencao_disco.py:805–857`, `bin/retencao_disco.py:866–890`, `bin/codex_admissao.py:265–268`, `bin/codex_admissao.py:294–306`.
- **Por passada.** Seco `wt` sem escrita, lista e tamanho por item no RELATO, apply explícito do lote listado sob a trava de disco, baixa registrada por item e `df` antes × depois. Use o escritor existente. O **recibo privado** foi acrescentado pela decisão anterior. A **porta de igualdade com o `main` remoto** foi acrescentada pela c4. O aval exige o seco com lista e tamanho **no RELATO**, o apply e o `df`. `x_aval_1318.txt:1`, `x_laco_c4.md:32`, `bin/retencao_disco.py:712–752`, `bin/retencao_disco.py:1010–1016`, `bin/retencao_disco.py:1042–1054`, `bin/relato.sh:226–232`.
- **Corte e orçamento.** Tire `%W`, `_wt_vagas` e suas fixtures, o veto de ancestralidade, o digest e a porta remota, o limite fixo de 60 e a entrada de baixa `wt` pelo timer. Mantenha os tetos de 120/300 s. Teto proposto para a volta, **1.037 linhas no produtor e 376 no selo**, contra 1.090 e 404 na cópia. A regra atual de `codex_ws` volta a avaliar o hash após a baixa. Cópias soltas, sujas com patch, sessões com mais de sete dias após conferir os quatro leitores e Docker com listagem prévia seguem na fila do aval integral. `CLAUDE.md:167–171`, `x_aval_1318.txt:1`, `x_laco_c4.md:20–23`, `bin/retencao_disco.py:79–82`, `bin/retencao_disco.py:213–241`, `bin/retencao_disco.py:494–499`, `bin/retencao_disco.py:815–831`, `bin/retencao_disco.py:847–866`, `bin/retencao_disco.py:1009`, `bin/retencao_disco.py:1090`, `bin/tests/test_retencao_copias.sh:404`, `bin/relato.sh:48`.
- **RED, em ordem.** (1) Aberta ou ambígua, topo, raia e guarda Git vetam, com vizinha elegível. (2) `flock` ocupado, processo, alias com `symlink/../..`, montagem e leitura inconclusiva vetam as cópias que podem alcançar. (3) `.pyc` ignorado passa, `??`, sujeira e outro ignorado ficam. (4) HEAD fora da `main` sai com ref prévia, e ref conflitante, troca de HEAD ou branch reapontada impedem a baixa correspondente. (5) Seco sem escrita com bytes por item, apply limitado à lista, primeira baixa visível se a segunda falhar, erro de trilha sobe e timeout confere o registro antes de contabilizar. Um mutante por guarda mantida. `bin/tests/test_retencao_copias.sh:159–183`, `bin/tests/test_retencao_copias.sh:204–230`, `bin/tests/test_retencao_copias.sh:283–359`, `bin/tests/test_retencao_copias.sh:361–385`, `CLAUDE.md:163–166`.
- **Piso no seco real.** **10 cópias e 1,00 GiB alocado no mesmo lote**, com os dois mínimos atendidos e vetadas e adiadas fora da soma. É coerente com as **16 / 1,18 GiB** limpas informadas e as **20 / 1,47 GiB** com cache na sonda. As **115 / 8,50 GiB** são resultado do filtro de metadados, e as **308 fora da `main`** foram contadas antes de testar limpeza. O total que passa pelo produtor real está [nao verificado]. Abaixo do piso, sem apply nesta volta. `x_laco_c4.md:49`, `x_mede_b.txt:29–41`, `x_mede_72.txt:14–21`, `x_mede_72.out.txt:1–15`.

## 12/12 16:16 · sessao 02c73318ea41 · HOOK-9G-RETOMA-1212-1615 · verificador · origem=Code

RESUMO: verde | proximo: aguardar o pouso da CRON e recompor a v8 sobre a main resultante | onde: x_vivo.md:47 [nao verificado]

### 1. Premissas do 1615

- **Posição 3 do 1032, depois da CRON.** Confere. O 1032 recolocou a HOOK na terceira posição da sequência original. O PROXIMO registra a resposta do TETO-HOST e manda juntar a cura sobre a árvore da CRON. O 1615 retira inteiro o 1540. `x_vivo.md:47`, `x_vivo.md:54`, `x_vivo.md:58`, `x_aval_1615.txt:1`.
- **Candidata v8 `1aba05296`.** Confere com o registro do PROXIMO, na `wt-pouso-hook-9g-112325`. O `rc=0` da inteira_v7 pertence à árvore superada `361441b81`. O HEAD atual da worktree e os recibos da árvore final estão [nao verificado]. `x_vivo.md:3`, `x_vivo.md:51–52`.
- **Rito.** Confere: recompor depois da CRON, inteira de pouso, prova integral dos três selos no SHA do pouso, opus final e pouso próprio de instrumento. A anotação intermediária das 10:50, que dizia “logo após a SELO-SO”, foi sucedida pela das 11:23. `x_vivo.md:47–52`, `x_vivo.md:58`, `app/docs/LEIS.md:131`.

### 2. Escopo e ordem

Nos avais fornecidos, a sequência efetiva é **SELO-SO feita → PETREA → CRON → HOOK → LIMPEZA-2**. A antecipação da PETREA muda a fila à frente da CRON e preserva a relação que o 1615 manda executar: **HOOK depois da CRON**. O 0950 preserva o rito antigo da HOOK. A íntegra da retomada das 13:3x está [nao verificado]. `x_vivo.md:58`, `x_vivo.md:63–65`, `x_vivo_1540.md:64`, `x_aval_1615.txt:1`.

A bifurcação do 1615 cabe no contrato mínimo dos dois leitores. A LEI-AKITA 6 manda curar na hora o bug **provado** no caminho. A leitura estática localiza as leituras residuais sem teto rígido. O efeito delas no RSS do Stop real pós-pouso está [nao verificado]. `x_vivo_1540.md:61`, `CLAUDE.md:24–25`, `x_aval_1615.txt:1`. [nao verificado]

### 3. Medida e leitores para o BACKLOG

A fonte é **`logs/HOOK-STOP-9G-1012-1335/time_stop.log`**, campo **`Maximum resident set size (kbytes)`** do `/usr/bin/time -v` do Stop real. O RELATO registra **1.870.008 kB** na medição anterior. A medição pós-pouso está [nao verificado]. Abaixo de 100 MB, registrar a fatia e fechar após cumprir o rito. Acima, curar na mesma obra e medir de novo. A igualdade exata fica sem ramo no literal. `app/docs/RELATO.md:1253`, `app/docs/RELATO.md:1261`, `app/docs/LEIS.md:61`, `x_aval_1615.txt:1`.

| Leitor residual | Caminho e leitura |
|---|---|
| `inicio_do_transcript` | O orçamento do Stop chama `avaliar`. Sem marco, procura o primeiro timestamp e pode chegar ao EOF. `bin/hook_stop_fila1.py:1427`, `bin/orcamento_contexto.py:352–359`, `bin/orcamento_contexto.py:161–174`. |
| `julga_b3` | Nos recados do Stop, lê os JSONLs dos subagentes. O incremental pode começar do byte zero e avança sem teto. Sem estado de leitura, usa `_veredito_e_obra` → `_linhas`. `bin/hook_stop_fila1.py:1705`, `bin/disjuntor.py:1752–1760`, `bin/disjuntor.py:1343–1353`, `bin/disjuntor.py:892–912`, `bin/disjuntor.py:725`, `bin/disjuntor.py:470–478`. |
| `medir_contexto` | Busca a cauda e faz `read()` até o EOF. Acréscimos concorrentes podem ultrapassar a janela observada. `bin/orcamento_contexto.py:352`, `bin/orcamento_contexto.py:119–124`. |
| `ultima_fala` | Chega ao Stop pela escada B4 e por `janela_ausente`. Também busca a cauda e faz `read()` até o EOF. `bin/hook_stop_fila1.py:1701`, `bin/disjuntor.py:2822`, `bin/disjuntor.py:2780–2789`, `bin/hook_stop_fila1.py:1450`, `bin/orcamento_contexto.py:104`, `bin/disjuntor.py:2748–2751`. |

**Observações.** A semeadura integral é da CLI, `medir_b1` roda no PreToolUse, `_cache_do_dia` alimenta o placar e `gerar_sessao.py` é chamado pelo `relato.sh`. O Stop consulta os disparos B1 gravados. Esses caminhos ficam fora da linha da fatia do Stop. A cópia registra o comando Python simples no settings, e o RELATO documenta a instrumentação usada na medição anterior. A configuração viva pós-pouso está [nao verificado]. `bin/orcamento_contexto.py:320–332`, `bin/disjuntor.py:608–618`, `bin/disjuntor.py:4480`, `bin/relato.sh:57`, `bin/hook_stop_fila1.py:1715–1719`, `.claude/settings.json:9`, `app/docs/RELATO.md:1261`.

### 4. Até fechar, em ordem

1. **Depois do pouso da CRON, recompor a v8 em cópia da main do ato.** Conferir o diff resultante e completar o `quem-mais-le`. Preservar os pousos anteriores, com `ff1828c78` na SELO-SO e o restante de `c39b68025` fora da HOOK. **L-005, L-123 e LEI-AKITA 5.** `x_vivo.md:47–52`, `app/docs/LEIS.md:63`, `app/docs/LEIS.md:144`, `CLAUDE.md:22–23`.
2. **Refazer as provas no SHA recomposto.** Colher inteira de pouso, selo de transcript grande, selos de host aplicáveis e prova integral de `b3_solta`, `codex_n_vagas` e `censo_antes_da_vaga`. A opção B dispensa o bloqueio por teto desses três na inteira e exige o resultado integral no mesmo SHA. O executor da exceção está [nao verificado]. O script genérico da cópia para no primeiro selo que excede 300 s. **L-074, TETO-HOST e 1032.** `x_vivo.md:45–47`, `x_vivo.md:58`, `x_vivo_1540.md:61`, `app/docs/LEIS.md:101`, `bin/suite_impacto_host.sh:7–15`.
3. **Colher opus final e `APROVA-DIFF` para o diff recomposto.** Recalcular o digest contra a main do ato e conferir o recibo pela porta de merge. O laudo c6 anexado aponta `adf2ef725`, da SELO-SO. **L-126 e rito antigo preservado pelo 0950.** `x_vivo_1540.md:64`, `x_vivo_1540.md:400–407`, `app/docs/LEIS.md:147`, `bin/disjuntor.py:2447–2456`, `bin/commit_msg.sh:29–41`.
4. **Pousar por `lanca.sh`, com merge `--no-ff` e `bin/deploy.sh --sem-migrate` no mesmo ato.** Pouso próprio de instrumento, com as cercas preservadas. **L-083, L-105 e L-107.** `x_vivo.md:10–11`, `x_vivo_1540.md:61`, `app/docs/LEIS.md:110`, `app/docs/LEIS.md:131–133`.
5. **Medir o Stop real e fechar pelo ramo do 1615.** Publicar o pico e a prova no RELATO. Se ficar abaixo do limite, registrar a fatia dos leitores no BACKLOG e fechar. Se ficar acima, curar na origem na mesma obra, renovar as provas e o recibo do diff novo, pousar e medir de novo. **L-001, L-003, L-010, L-116 e LEI-AKITA 6.** `x_aval_1615.txt:1`, `CLAUDE.md:24–25`, `app/docs/LEIS.md:59–61`, `app/docs/LEIS.md:68`, `app/docs/LEIS.md:152`, `bin/disjuntor.py:2556–2567`.

_2471 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
