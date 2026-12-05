# CODEX-ESTADO

> Ultima resposta processada: **05/12/2026 20:03** · publicado em **05/12/2026 20:05** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 05/12 20:03 · sessao 5af696001a0a · BECO-FIO-FECHADO-CELULA-ABERTA · sonda · origem=Code

RESUMO: achado 2 | proximo: conferir a vigência dos 17 dias e a elegibilidade da pergunta 65287 | onde: app/escala/services/leitor_celula.py:385, app/chamados/services/vigia_carimbo.py:65  
leis lidas: L-002, L-007, L-021, L-061, L-099, L-113, L-117 e L-130 — `app/docs/LEIS.md:60`, `:65`, `:72`, `:95`, `:122`, `:138`, `:151`, `:155–156`.

### 1–2. O que a sonda confirma e onde o canal some

A cópia registra o despacho da c67_ler. A tabela original de hipóteses em `logs/BECO-FIO-FECHADO-CELULA-ABERTA/c67_ler/r.md` está indisponível na cópia, então seus rótulos exatos ficam **[nao verificado]**. A saída confirma **duas classes** pelos campos abaixo. `app/docs/RELATO.md:141`

| Colaborador | Campos decisivos na sonda | Causa e sítio |
|---|---|---|
| **970 · emp2** | Célula **147016**, padrão repetido nas 7. `caso`: `vinculo_confere=true`. `tarefa`: `razao=fora_vinculo`, `celula_da_tarefa=null`, `instancias=[]`, `porta=null`. `celula_e_emissao`: `trabalha=true`, vínculo **1444**, quatro marcos vencidos e apagados, `FURO_SEM_COBRANCA`, `motivos_a_perguntar=[]`, sem veto ou retenção. `vinculos` e `perguntas`: sem chamado, disputa ou pergunta do dia. | **Furo lavrado com dia fora do vínculo na leitura.** A grade devolve `fora_vinculo` antes de transportar a célula e os marcos. A tarefa retorna sem instâncias, e a fábrica pula os marcos desse dia. `app/escala/services/leitor_celula.py:365–398`, `app/chamados/services/tarefa_do_dia.py:224–229`, `app/chamados/services/declaracao_texto.py:101–116` |
| **510 · emp4** | Célula **158198**, padrão repetido nas 10. Mesmos valores em `caso`, `tarefa`, `vinculos` e `perguntas`. `celula_e_emissao`: vínculo **737**, `trabalha=true`, quatro marcos vencidos e apagados, `FURO_SEM_COBRANCA`, `motivos_a_perguntar=[]`, sem veto ou retenção. | **Mesma classe e mesmo sítio** de 970. O dado confirma o corte `fora_vinculo`. A data cadastral que o acionou, a vigência das geradoras e a condição que impediu a emissão automática em cada ato ficam **[nao verificado]**. `app/escala/services/leitor_celula.py:385–398`, `app/ponto/services/cartorio.py:1803–1849` |
| **354 · emp2** | Célula **148396**. `celula_e_emissao`: `FURO_PARCIAL`, `parcial_so_lista=true`, só **S 11:00** apagada. `pergunta` **65287**, `intervalo_saida`: respondida, validada e materializada via `declaracao`, `fato_no_espelho=false`, `viva_c6=false`, `elegivel_descarimbo=true`, `plano_reabrir_credor=null`. `tarefa`: `validada_sem_efeito`, ação `materializar` de `sistema`, âncora **42326** com verbo `cobrar`, `porta=null`. `disputa` **5527** aberta e `fio_vivo=true`, enquanto o `chamado` **42326** está vivo com `fio_vivo=false`. | **Validação carimbada sem efeito no marco, com ação de sistema sem rota publicada.** A fábrica para em `parcial_so_lista`. Na tarefa, com o chamado presente, a ação simbólica `materializacao` fica fora de `com_dono`, e o residual `cobrar` já sai pelo filtro vigente. A origem histórica da perda do efeito fica **[nao verificado]**. `app/chamados/services/fabrica_da_celula.py:122–125`, `app/chamados/services/tarefa_do_dia.py:182–189`, `:804–844` |

Na 148396, as perguntas **65230** e **65712** têm `fato_no_espelho=true`. O `retrato` gravado coincide com a leitura atual e aponta **04/12**. O furo investigado é de **01/12**, na saída de intervalo da **65287**. `app/chamados/juizes.py:1029–1049`, `app/folha/management/commands/lavrar_retrato_folha.py:63–79`

### 3. Portas existentes

- **970 e 510.** Nenhuma das portas listadas tem cura confirmada para o estado observado. Reabrir, descarimbar e materializar exigem uma pergunta. `perguntar_pela_celula` recebe zero motivos da leitura do dia. O emissor do cartório é a porta existente **se** o dia voltar a ser devido pelo cadastro e passar pelas guardas de emissão. Se a geradora estiver fora da vigência, a regra E1 já dá o dia a **CADASTRO**, com correção na origem e novo julgamento pelo cartório quando cabível. O anexo deixa a escolha entre esses caminhos **[nao verificado]**. `app/chamados/services/disputa_emissao.py:1949–1957`, `app/chamados/services/relavra_via.py:236–246`, `app/chamados/services/fabrica_da_celula.py:139–157`, `app/escala/alimentacao.py:281–295`, `app/ponto/services/cartorio.py:1821–1849`, `app/ponto/portas/celula.py:112–135`
- **354.** `reabrir_credor_de_pergunta_viva` para na pergunta respondida ou morta no C6. `desfazer_carimbo_sem_lastro` exige `viva_c6=true` depois do filtro de elegibilidade. `materializar_perguntas_validadas_da_disputa` seleciona `materializada_em=null`. A fábrica e a emissão respeitam `parcial_so_lista=true`. A entrada existente para uma validada **já carimbada** é o passivo **O317**, que chama a mesma unidade de materialização. Para a **65287**, a classe do vigia, o slot, a anuência e a passagem pelas guardas do ato ficam **[nao verificado]**. `app/chamados/services/disputa_emissao.py:1949–1957`, `app/chamados/services/relavra_via.py:236–246`, `app/chamados/services/materializacao.py:2286–2299`, `app/ponto/services/cartorio.py:1874–1887`, `app/chamados/services/vigia_carimbo.py:65–79`, `app/chamados/services/passivo_validado.py:55–65`, `:575–593`
- **Lei.** A sonda deixa **[nao verificado]** que seja necessário um corte novo. A célula soberana fornece a acusação, a L-099 manda resolver a divergência na origem, o juiz único decide vínculo e alcance, e o escritor único já existe para o plantio. Uma decisão de lei só fica pendente **se for exigido manter `furo` num dia confirmado como realmente fora do vínculo**. Nesse caso falta nomear quem recebe esse dia e por qual porta, pois a tarefa vigente encerra a exigibilidade em `fora_vinculo`. `app/docs/BACKLOG.md:1521`, `app/docs/LEIS.md:60`, `:65`, `:95`, `:122`, `:138`, `app/chamados/services/tarefa_do_dia.py:224–229`
- **Retrato.** `lavrar_retrato_folha` republica a leitura em `RetratoFolha`. Serve para refletir uma cura na origem. `app/folha/management/commands/lavrar_retrato_folha.py:63–79`

### 4. Contador `celula_furo_sem_canal`

Valores de `sem_rota` em `o66_competencia_corrente` e de `total` em `o66_canonico`, no anexo. A referência é **zero**. O código mede `furo` e `cobrado` pela rota publicada e registra `nao_sei` à parte. `app/chamados/services/furo_sem_canal.py:39–44`, `:82–119`

| Comp. | Recorte | `furo` sem rota | `cobrado` sem rota | Total / universo |
|---|---|---:|---:|---:|
| 11 | Empresa 2 | 47 | 5 | **52 / 1.087** |
| 11 | Empresa 3 | 4 | 1 | **5 / 244** |
| 11 | Empresa 4 | 21 | 0 | **21 / 37** |
| 11 | Canônico | 72 | 6 | **78 / 1.368** |
| 12 | Empresa 2 | 8 | 1 | **9 / 755** |
| 12 | Empresa 3 | 0 | 0 | **0 / 105** |
| 12 | Empresa 4 | 10 | 0 | **10 / 31** |
| 12 | Canônico | 18 | 1 | **19 / 894** |

Na comp. 11, a emp2 tem **52 `sem_rota` e 51 `ninguem`**. A diferença é o `furo` **133670/407**. Os recortes 2/3/4 somam **78/1.368** na 11 e **19/891** na 12. Em `conferencia_o66`, ambas têm `outras_empresas_ativas=[1]`, `totais_conferem=null` e nenhuma célula da amostra canônica ausente do recorte. `app/chamados/services/furo_sem_canal.py:62–89`, `:96–121`

**`red_comp12`** confirmou **18** pares do anexo, **7** de 970, **1** de 354 e **10** de 510. **Ausentes: 0. Novo: 1**, célula **154650**, colaborador **719**, emp2, `cobrado`. A causa desse caso novo e a extensão das duas classes aos casos da comp. 11 ficam **[nao verificado]**. `app/chamados/services/furo_sem_canal.py:105–122`

### 5. Risco de dinheiro e exportação

- **Emissão, pergunta e retrato** escrevem chamado, pergunta ou projeção. O risco financeiro entra quando uma resposta vira batida ou quando uma correção de vínculo dispara recálculo. O plantio de uma batida chama o fechamento por evento, que pode abranger os dias da jornada afetados. `app/ponto/services/cartorio.py:1846–1849`, `app/chamados/services/fabrica_da_celula.py:160–175`, `app/folha/management/commands/lavrar_retrato_folha.py:72–79`, `app/chamados/services/materializacao.py:1629–1638`, `app/ponto/registro_batida.py:181–218`, `app/ponto/portas/celula.py:495–510`
- **`DiaPago` e `FechamentoMensal`** podem mover horas trabalhadas, noturnas, extras, atraso, saída antecipada, falta, intrajornada, DSR, banco de horas e minutos previstos, realizados ou abonados. O diário também pode mudar `furo_apurado`. O mensal grava ainda `turnos_abertos`, `inconsistencias` e os carimbos de recálculo. No **TXT**, podem mudar a inclusão do colaborador, linhas ou quantidades de rubricas e datas de falta. A gravação do TXT tem porta própria. O delta destes casos fica **[nao verificado]**. `app/ponto/models.py:328–354`, `app/ponto/services/dia_pago.py:372–395`, `app/ponto/services/fechamento.py:1321–1368`, `app/folha/export.py:453–466`, `:819–850`, `app/folha/views.py:288–308`
- **`GUARDA_COMPETENCIA`** tem só **09/2026** na cópia. O anexo dá `trancada=false` para as seis combinações de empresa e competência. A exportação de **11/2026 e 12/2026 nas emps 2/3/4** fica **[nao verificado]**. Ela depende de TXT vigente pelo K6. Para a 65287, a unidade de materialização consulta K6 para o intervalo antes da escrita. O aval da O66 veda mexer no gravado de exportada, inclusive fora da lista da guarda. `app/ponto/services/fechamento.py:38–52`, `:1708–1728`, `:1748–1760`, `app/folha/export.py:661–679`, `app/chamados/services/materializacao.py:823–826`, `:2039–2044`, `app/docs/PROMPTS.md:3550`

## 05/12 20:02 · sessao 6f7cb1a9d5cb · E4B-SCA-25-COBRANCA-INDEVIDA · construtor · origem=Code

RESUMO: bloqueia 2 | proximo: Code conferir os selos de escala e o caso 36424 com pergunta viva ancorada | onde: app/escala/tests/test_cobranca_orfa_regeneracao.py:181, app/chamados/models.py:437  
leis lidas: E4B-CONTRATO-UNICO-0512-1930 no brief, LEI-AKITA em `CLAUDE.md:11` e `CLAUDE.md:58`, L-061 e L-130 em `app/docs/LEIS.md:95` e `app/docs/LEIS.md:151`, RED-CERTO em `app/docs/PROMPTS.md:3224` e O168 em `app/docs/CORTES.md:522`.

**Diff aplicado** [nao verificado]

- O168 voltou ao pai persistido, inclusive no contador. CSF, O168 e as portas de baixa da cobrança leem a união inteira de origem e destino. O lastro consulta essa lista também depois de uma relavra para `concorde`. O dry de premissa morta usa a mesma consulta do executor. `app/chamados/models.py:731`, `app/chamados/juizes.py:2792`, `app/ponto/supra_juiz.py:700`, `app/ponto/services/lastro.py:434`, `app/chamados/management/commands/reconciliar_chamados.py:89`, `app/chamados/reconciliador.py:1756`.
- O reconciliador consulta o juiz antes de despachar `forcar=True`. O cartório passa pelo escritor `CelulaDia.lavrar_veredito`, e a execução do CSF lê a lavra persistida. O diff de produção em `escala/` sobre `6621b90a6` contém apenas o repasse do kwarg. `app/chamados/reconciliador.py:1645`, `app/ponto/services/cartorio.py:1361`, `app/ponto/services/cartorio.py:1959`, `app/ponto/services/cartorio.py:1982`, `app/escala/models.py:1832`.
- Troquei `_retratar`, `_consulta_na_estampa` e `_lavra_da_cobranca` pelas APIs públicas nas portas da obra. O import de `_MAPA_VEREDITO` permanece pelo aval da c24b. `derivar_veredito` aplica precedência e lança `ValueError` para código desconhecido, enquanto o leitor da lavra procura um protesto reconhecido. O registro continua apontando para o juiz existente. `app/ponto/services/cartorio.py:1200`, `app/ponto/services/lastro.py:414`, `app/ponto/supra_juiz.py:708`, `app/chamados/reconciliador.py:1180`, `app/escala/models.py:1635`, `app/ponto/supra_juiz.py:553`, `app/core/juizes.py:316`.
- Atualizei o JSON e gerei as linhas do Markdown. A mensagem para o encadeamento está em `app/msg_c24b.txt`, com `OBRA`, `LEI-AKITA`, `padrao=juiz unico / escritor unico` e a cobertura de `8d821f513`, cuja mensagem de recomposição carece de `OBRA:` e `LEI-AKITA`. `app/docs/CORTES.json:1403`, `app/docs/CORTES.md:175`, `app/docs/CORTES.md:522`, `bin/gerar_cortes.py:97`, `app/msg_c24b.txt:1`, `app/docs/GLOSSARIO.md:12`.

**Matriz RED**

| Caso e teste | Motivo do RED e mutante | [nao verificado]
|---|---|
| Col246, empresa 2, célula 136215, chamado 36424, dia 01/11/2026. Fixture com os quatro horários previstos, as quatro batidas e a janela de 21/10 a 20/11. `app/ponto/tests/test_o_outbox_celula.py:812`, `app/ponto/tests/test_o_outbox_celula.py:881`, `app/ponto/tests/test_e4b_c5_sem_banco.py:235`. | Sem a tentativa CSF no consumidor, o chamado permanece `em_analise` com premissa viva. O mutante que apaga essa tentativa falhou pela asserção esperada em memória. A integração que verifica uma transição e uma nota após reentrega ficou [nao verificado]. `app/chamados/reconciliador.py:1604`, `app/ponto/tests/test_e4b_c5_sem_banco.py:252`, `app/ponto/tests/test_o_outbox_celula.py:914`. |
| Pai pela origem e pelo destino, inclusive com tranca. Cobrança comum com destino local, nulo, morto, vivo de furo, pai ou fora do catálogo. `app/ponto/tests/test_e4b_c12e_conversa_sem_banco.py:13`. | Na c23, o gate recusa a cobrança comum com destino pai vivo ou de furo. Falharam pela asserção esperada os mutantes que alargam O168 e que passam a ler só origem ou só destino. Voltar a excluir dia trancado é o mutante proposto para o controle de tranca, [nao verificado]. `app/chamados/models.py:738`, `app/ponto/supra_juiz.py:673`. |
| Último marco aceso, relavra para `concorde` e conversa em outro dia. `app/ponto/tests/test_e4b_c5_sem_banco.py:260`, `app/ponto/tests/test_e4b_c12_conversa.py:103`. | Na c23, o lastro libera a tentativa quando a lavra deixa de ser CSF. Apagar a leitura da conversa nesse ramo falhou pela asserção esperada em memória. Integração com destino vivo fora do catálogo [nao verificado]. `app/ponto/services/lastro.py:204`, `app/ponto/services/lastro.py:442`, `app/ponto/tests/test_e4b_c12_conversa.py:107`. |
| Validação, materialização e meia-resposta no mesmo lote. Devolução após baixa do evento anterior. `app/ponto/tests/test_e4b_c12e_conversa_sem_banco.py:70`, `app/ponto/tests/test_e4b_c12_conversa.py:149`, `app/ponto/tests/test_e4b_c12_conversa.py:162`, `app/ponto/tests/test_e4b_c12_conversa.py:197`. | A c23 reutiliza a leitura anterior ao ato. Apagar a invalidação do memo reteve o ID antigo nas duas variantes em memória. O mutante que acorda só o dia da pergunta na devolução e as integrações ficaram [nao verificado]. `app/chamados/models.py:3828`, `app/chamados/models.py:3852`, `app/ponto/supra_juiz.py:694`. |
| Trabalho vira folga, com leitura antes do despacho e baixa só depois da persistência. Controles com e sem adesão, admin e legada fora da fila. `app/ponto/tests/test_e4b_c5_sem_banco.py:376`, `app/ponto/tests/test_e4b_c5_sem_banco.py:496`, `app/ponto/tests/test_e4b_c5_sem_banco.py:1093`, `app/ponto/tests/test_e4b_c5_sem_banco.py:1100`, `app/ponto/tests/test_e4b_c5_sem_banco.py:1150`. | Na c23, o despacho chega antes da consulta. Remover a consulta anterior falhou pela asserção esperada. Para os controles, os mutantes propostos são fechar antes de persistir, retirar o veto admin, aceitar carimbo ou ID alheio e incluir a legada fora da fila. Execução desses mutantes [nao verificado]. `app/chamados/reconciliador.py:1645`, `app/ponto/supra_juiz.py:567`, `app/ponto/supra_juiz.py:734`, `app/ponto/services/cartorio.py:2220`. |
| Lavra ausente ou inválida, código desconhecido, marco pendente, hoje, turno aberto e orfandade. `app/ponto/tests/test_e4b_c5_sem_banco.py:425`, `app/ponto/tests/test_e4b_c5_sem_banco.py:452`, `app/ponto/tests/test_e4b_c5_sem_banco.py:600`, `app/ponto/tests/test_e4b_c5_sem_banco.py:609`. | Na c23, a janela booleana perde o motivo da espera. Trocar o motivo temporal por `turno_aberto` falhou pela asserção esperada. Remover a guarda de órfã fez o comando tentar três retratações em vez de uma. Os mutantes individuais das demais guardas ficaram [nao verificado]. `app/ponto/supra_juiz.py:600`, `app/ponto/supra_juiz.py:615`, `app/ponto/supra_juiz.py:627`, `app/ponto/management/commands/supra_juiz.py:217`. |

**Quem mais lê.** Cartório e segunda passada em `app/ponto/services/cartorio.py:1026` e `:1193`. Outbox e premissa morta em `app/chamados/reconciliador.py:1683` e `:1780`. Comando CSF em `app/ponto/management/commands/supra_juiz.py:217`. Vigia e executor do lastro em `app/ponto/services/lastro.py:336` e `:434`. Entrada sincronizada, triagem e detectores em `app/ponto/services/entrada_sincronizada.py:29`, `app/ponto/services/triagem_batida.py:607`, `app/ponto/management/commands/detectar_ausencias.py:408` e `app/ponto/management/commands/detectar_intervalo_ausente.py:140`. Fechos por ausência, feriado, cobertura, BUG 115 e S141 em `app/chamados/services/silencio_ausencia.py:102`, `app/chamados/services/feriado_reavaliar.py:50`, `app/ponto/services/cobertura.py:126` e `:326`, `app/ponto/management/commands/curar_residuo_bug115.py:157` e `app/ponto/management/commands/reconciliar_fantasmas.py:278`.

**Bloqueios da entrega**

1. O teste de escala foi restaurado byte a byte de `6621b90a6`. As duas asserções restauradas exigem `cobranca_orfa` e `COBRANCA_ORFA_REGENERACAO` no fonte do comando. A guarda agora mora no juiz e o comando agrega os motivos que recebe. O teste comportamental em `ponto/` passou em memória. `app/escala/tests/test_cobranca_orfa_regeneracao.py:181`, `app/escala/tests/test_cobranca_orfa_regeneracao.py:190`, `app/ponto/supra_juiz.py:627`, `app/ponto/management/commands/supra_juiz.py:219`, `app/ponto/tests/test_e4b_c5_sem_banco.py:609`.
2. A fixture 36424 usa conversa vazia e simula a representação de turno aberto. O verbo `cobrar` no painel exige pergunta viva, e o S128 ainda pode recusar uma pergunta viva ancorada sem destino legítimo para reata. A baixa dessa variante do caso literal ficou [nao verificado]. `app/ponto/tests/test_o_outbox_celula.py:820`, `app/chamados/catalogo/natureza.py:43`, `app/chamados/catalogo/natureza.py:58`, `app/chamados/models.py:401`, `app/chamados/models.py:437`.

A execução local passou **107 testes sem banco**. A tentativa de importar a bateria de integração parou em `django.contrib` e `django.test` ausentes. A suíte de impacto, o RED integral contra `6621b90a6` e a certificação do Code e do Opus ficam [nao verificado]. `app/ponto/tests/test_e4b_c5_sem_banco.py:1`, `app/ponto/tests/test_e4b_c12e_conversa_sem_banco.py:1`, `app/ponto/tests/test_e4b_c12_conversa.py:6`, `app/ponto/tests/test_o_outbox_celula.py:10`.

## 05/12 20:00 · sessao b7ec59022e8e · UI-RESCISAO · construtor · origem=Code

**UI-RESCISAO c1z — `RESUMO: bloqueia 7`.** Recomposição parcial registrada hunk a hunk. A mensagem de commit está pronta para a porta e os dois arquivos de entrega estão fora do índice. [r.md](/home/ronald/wt-codex-ui-rescisao-195157/app/r.md:1) · [msg_c1z.txt](/home/ronald/wt-codex-ui-rescisao-195157/app/msg_c1z.txt:1) [nao verificado]

Três hunks já estavam absorvidos ou perderam o sítio na main. A publicação crua abriu dois sítios no selo da DIA, elevou a contagem de derivações de 71 para 72 e mostrou, em memória, uma saída atribuída ao dia civil quando o mapa histórico a dava à véspera. O teste de histórico vazio ainda espera uma chamada ao pareador que a DIA dispensa. [Hunks absorvidos](/home/ronald/wt-codex-ui-rescisao-195157/app/r.md:7) · [Bloqueios observados](/home/ronald/wt-codex-ui-rescisao-195157/app/r.md:23) [nao verificado]

Quatro sondas falharam por asserção na base. As cinco passaram na recomposição, incluindo o controle de sequência. Os mutantes falharam por asserção ao substituir a projeção pelo mapa civil, recalcular `hoje`, trocar a porta por `Batida.objects` no caminho individual ou em lote, aceitar `<= ate` ou recolocar `turnos_abertos_de` na classificação B2. Suite Django, PDF e ORM [nao verificado]. [RED e mutantes](/home/ronald/wt-codex-ui-rescisao-195157/app/r.md:36) [nao verificado]

## 05/12 19:51 · sessao 73822177505f · BECO-FIO-FECHADO-CELULA-ABERTA · leitura · origem=Code

RESUMO: achado | proximo: rodar a sonda c67 e provar a causa das 18 celulas | onde: app/docs/RELATO.md:123
leis lidas: contrato O66 (`app/docs/PROMPTS.md:158`), LEI-AKITA 1–5 e 7–9 (`CLAUDE.md:11–23`, `CLAUDE.md:26–32`), L-002 e L-003 (`app/docs/LEIS.md:60–61`), mão única (`CLAUDE.md:152–160`).

## Leitura

Na comp 12, a c66 encontrou **18 células `furo` sem rota**. Emp 2 teve **8/744**, sete do col970 e uma do col354. Emp 3 teve **0/105**. Emp 4 teve **10/31**, todas do col510. O caso do col246 que provou o caminho `cobrar` tinha veredito `cobranca_indevida`, fora do universo estrito `furo`/`cobrado`. As causas dos 18 casos e o resultado da comp 11 ficam **[nao verificado]**. (`app/docs/RELATO.md:123`, `app/chamados/services/furo_sem_canal.py:39–41`)

| Colab | Hipótese a testar | Evidência que decide |
|---|---|---|
| **970** | **Canal ausente ou suprimido na emissão.** Testar se os sete dias compartilham um veto ou a regra de parcial que encaminha o dia à lista do admin. **[nao verificado]** | Cruzar `parcial_so_lista`, `veto_regua`, `motivos_ata`, `motivos_a_perguntar`, chamados ligados e porta publicada. O cartório aplica a guarda de parcial à emissão e a fábrica usa a mesma guarda. (`app/ponto/services/cartorio.py:417–448`, `app/ponto/services/cartorio.py:1803–1817`, `app/chamados/services/fabrica_da_celula.py:119–125`) |
| **354** | **Chamado encerrado ou veredito lavrado desatualizado.** Testar os dois caminhos na célula `148396`. **[nao verificado]** | Confrontar os códigos do cartório em seco com veredito, protestos, lâmpadas, `resolvido_em` e a recusa de reabertura. O supra-juiz distingue `FURO_COM_COBRANCA_MORTA` de `FURO_SEM_COBRANCA`, e o modelo mapeia ambos para `furo`. (`app/ponto/supra_juiz.py:373–383`, `app/escala/models.py:1623`, `app/chamados/models.py:1403–1428`) |
| **510** | **Pergunta carimbada ou disputa fechada.** Testar se as dez células compartilham uma disputa fechada ou uma via de materialização que deixou pergunta viva sem publicação. **[nao verificado]** | Cruzar `viva_c6`, `materializada_em`, `validada_em`, disputa, credor e partição do app. Uma pergunta viva pode ir ao histórico quando sua disputa está fechada. (`app/chamados/services/pergunta_no_app.py:106–118`, `app/chamados/services/relavra_via.py:187–207`, `app/chamados/services/disputa_emissao.py:1930–1958`) |

A sonda deixa a atribuição por célula para a leitura da saída. `cobrar` no mapa de verbos, chamado vivo na fila, instâncias sem ação e rota vazia reproduzem os sinais do col246. `nao_sei` com rota vazia entra no numerador O66 mesmo quando o fio diverge de `nada`. Uma rota presente na tarefa e ausente no retrato gravado aponta para a projeção do retrato. Se a tarefa também estiver sem rota, atualizar o retrato sozinho não fecha o RED. `OUTRO` tem sinais próprios, como `ata_sem_lampadas`, `competencia_trancada`, `fora_vinculo` ou marco ainda pendente. Ocultação efetiva na interface e necessidade de regra nova **[nao verificado]**. (`app/docs/RELATO.md:121–123`, `app/chamados/services/tarefa_do_dia.py:226–256`, `app/chamados/services/tarefa_do_dia.py:299–325`, `app/chamados/services/tarefa_do_dia.py:832–889`, `app/chamados/services/furo_sem_canal.py:96–110`, `app/folha/retrato_folha.py:1270–1288`)

## Portas existentes e dinheiro

- **Chamado encerrado com pergunta viva sem resposta.** A porta é `reabrir_credor_de_pergunta_viva`. A sonda consulta `executar=False` e imprime o plano ou a recusa. O ato muda o estado do chamado, limpa os carimbos de encerramento e pode ressuscitar perguntas. O signal da transição pode rejulgar a célula, por isso o efeito indireto entra no DIFF. (`app/chamados/services/disputa_emissao.py:1930–1996`, `app/chamados/models.py:1505–1520`, `app/chamados/signals.py:196–224`)
- **Carimbo sem lastro ou disputa fechada.** `desfazer_carimbo_sem_lastro` é a porta quando a pergunta é elegível e o C6 a dá viva. Escreve `via_resolucao`, `materializada_em` e `materializada_por`, e pode reabrir a disputa pela porta existente. A fábrica do julgamento usa a variante restrita a disputa aberta. Se a leitura mostrar validação legítima aguardando efeito, a porta é `materializar_perguntas_validadas_da_disputa`, que pode criar `Batida` ou `Ausencia`. (`app/chamados/services/relavra_via.py:171–207`, `app/chamados/services/relavra_via.py:233–262`, `app/chamados/models.py:3797–3807`, `app/chamados/models.py:2572–2591`, `app/chamados/services/fabrica_da_celula.py:191–219`, `app/chamados/services/materializacao.py:2345–2363`)
- **Canal que faltou na origem.** Para motivo devido ainda sem pergunta, a porta é `perguntar_pela_celula`. Para `FURO_SEM_COBRANCA`, `FURO_COM_COBRANCA_MORTA` ou `FURO_PARCIAL` elegível, o cartório usa o emissor existente e suas guardas. Se o problema for só o retrato gravado, com a rota atual já presente, a porta de projeção é `lavrar_retrato_folha` na competência autorizada. O cartório pode alterar `veredito`, `protestos` e `ata`, dos quais depende a retenção. A relavratura do retrato escreve `linhas` e `lavrado_em`. (`app/chamados/services/fabrica_da_celula.py:178–220`, `app/ponto/services/cartorio.py:1793–1835`, `app/ponto/services/cartorio.py:1867–1887`, `app/ponto/services/cartorio.py:971–980`, `app/folha/export.py:1366–1373`, `app/folha/management/commands/lavrar_retrato_folha.py:72–79`)

**Dinheiro nos três colabs [nao verificado].** O DIFF da porta confirmada precisa comparar, por colaborador, entrada ou retenção no TXT e os campos de `DiaPago` e `FechamentoMensal` que podem reagir ao efeito: `minutos_abonados`, `minutos_previstos`, `minutos_realizados`, `horas_trabalhadas`, `horas_falta`, `horas_atraso`, `horas_saida_antecipada`, `horas_intra_indenizada`, `horas_extras_*`, `horas_folga_trabalhada`, `horas_noturnas`, DSR e `saldo_banco_horas`. A rubrica 8069 usa atraso mais saída antecipada. O RED é `celula_furo_sem_canal = 0` nas duas competências, com reversão antes, DIFF por colab de dinheiro e opus final. (`app/ponto/models.py:328–354`, `app/ponto/models.py:415–471`, `app/folha/export.py:453–466`, `app/folha/export.py:1084–1091`, `app/ponto/services/diff_frota.py:1–22`, `app/chamados/services/furo_sem_canal.py:105–112`, `CLAUDE.md:152–160`)

## Sonda c67

`o66_canonico` chama `medir(mes, ano, agora=...)` para 11 e 12. A função mede todas as empresas ativas e limita a amostra a 20. O recorte por empresa mantém `o66_competencia_corrente` e `acusadoras_competencia_aberta` da c66, com os pares completos também em `ids_sem_rota`. O rótulo `o66_competencia_corrente` é preservado na comp 11 para comparação com a c66, e o campo `competencia` identifica o mês consultado. `fora_contrato_o66` expõe `nunca_bateu` e `discordante` inclusive se estiverem fora do recorte aberto. As duas janelas são consultadas no mesmo instante de execução, sobre o estado disponível nesse instante. (`app/chamados/services/furo_sem_canal.py:44–89`, `app/chamados/services/furo_sem_canal.py:90–123`, `app/ponto/janelas.py:65–74`, `app/docs/RELATO.md:123`, `app/chamados/services/tarefa_do_dia.py:556–565`)

A sonda está abaixo como conteúdo do `r.md`, entregue em texto para respeitar a volta só leitura. Execução ORM, resultado novo e identidade do hash da cópia **[nao verificado]**. Os modos de consulta usados pelo cartório e pela reabertura constam das portas existentes. (`app/ponto/management/commands/processar_cartorio.py:23–29`, `app/ponto/services/cartorio.py:1121–1127`, `app/chamados/services/disputa_emissao.py:1930–1941`)

```python
from collections import Counter
from datetime import date
import json
import logging

from django.db import connection
from django.db.models import Q
from django.utils import timezone

from chamados.catalogo.motor import VIVOS
from chamados.juizes import (
    FIO_SEM_PORTA, alimentar_fila, dia_do_fato, dia_em_competencia_trancada,
    dia_sem_trabalho, dias_trancados, fato_do_marco_no_espelho, fio_vivo,
    pergunta_respondida, pergunta_viva,
)
from chamados.models import ChamadoColaborador, DecisaoPergunta, PerguntaDisputa
from chamados.reconciliador import _absolvido_pela_celula, qs_perguntas_absolviveis
from chamados.services.disputa_emissao import (
    motivo_fora_da_fabrica, reabrir_credor_de_pergunta_viva,
)
from chamados.services.fabrica_da_celula import (
    motivos_a_perguntar, motivos_pela_ata, vencidos_no_instante,
)
from chamados.services.fio import chamado_que_lista
from chamados.services.furo_sem_canal import CHAVE, VEREDITOS_QUE_COBRAM, medir
from chamados.services.pergunta_no_app import consulta_do_app
from chamados.services.relavra_via import q_carimbo_desfazivel
from chamados.services.tarefa_do_dia import (
    carga_da_tarefa, porta_da_tarefa, tarefa_do_dia,
)
from colaboradores.models import Colaborador, Empresa
from colaboradores.services.calendario import resolver_dia_oferecido_nas_datas
from escala.models import CelulaDia
from folha.export import competencia_fechada_para_celula, motivos_retencao_celula
from folha.fora_da_folha import _fio_da_porta
from folha.models import RetratoFolha
from folha.retrato_folha import (
    dono_da_linha, fio_da_linha, linha_do_colab, montar_linhas, portas_da_linha,
)
from ponto.janelas import janela_fechamento
from ponto.management.commands.detectar_ausencias import Command as Emissor
from ponto.marcos import celula_veta_cobranca
from ponto.services import cartorio, lastro
from ponto.services.furos_vetados import motivo_do_veto, vinculo_do_emissor
from ponto.status_dia import status_do_dia_lavrado


ANO = 2026
EMPRESAS = (2, 3, 4)
FORA_CONTRATO = ("nunca_bateu", "discordante")
JANELAS_ANEXO = {
    11: (date(2026, 10, 21), date(2026, 11, 20)),
    12: (date(2026, 11, 21), date(2026, 12, 20)),
}
ALVOS = {
    (2, 970): (147016, 147018, 147020, 147022, 147024, 147026, 147028),
    (2, 354): (148396,),
    (4, 510): (
        158198, 158199, 158200, 158201, 158202,
        158205, 158206, 158207, 158208, 158209,
    ),
}
IDS_ALVO = {pk for ids in ALVOS.values() for pk in ids}


def emitir(secao, **dados):
    print(json.dumps(dict(secao=secao, **dados), default=str, sort_keys=True))


def instante(valor):
    return timezone.localtime(valor).isoformat() if valor is not None else None


def resumo_censo(secao, emp, mes, janela, registros, classes, *, com_total=True):
    rotulos = (*classes, "total") if com_total else classes
    for classe in rotulos:
        linhas = [r for r in registros if classe == "total" or r[2] == classe]
        ninguem = [(pk, cid) for pk, cid, _, fio, _ in linhas if fio == FIO_SEM_PORTA]
        sem_rota = [(pk, cid) for pk, cid, _, _, rota in linhas if not rota]
        emitir(
            secao, ano=ANO, competencia=mes, empresa=emp.pk, ativa=emp.ativa,
            janela=janela, classe=classe, universo=len(linhas),
            esperado=None if secao == "fora_contrato_o66" else 0,
            por_fio=dict(Counter(r[3] for r in linhas)),
            ninguem=len(ninguem), ids_ninguem=ninguem,
            sem_rota=len(sem_rota), ids_sem_rota=sem_rota,
        )


def censo(mes, empresas, agora):
    oficial = medir(mes, ANO, agora=agora)
    emitir("o66_canonico", ano=ANO, competencia=mes, contador=CHAVE, **oficial)
    tarefas_alvo, sem_rota, universo = {}, set(), 0
    for eid in EMPRESAS:
        emp = empresas.get(eid)
        if emp is None:
            emitir("empresa_ausente", ano=ANO, competencia=mes, empresa=eid)
            continue

        ini, fim = janela = janela_fechamento(mes, ANO, emp)
        trancada = dia_em_competencia_trancada(emp, fim)
        emitir(
            "janela", ano=ANO, competencia=mes, empresa=eid, janela=janela,
            janela_anexo=JANELAS_ANEXO[mes], trancada=trancada,
        )
        alvos = list(CelulaDia.objects.filter(
            colaborador__empresa_id=eid, data__range=janela,
            veredito__in=CelulaDia.VEREDITOS_ACUSAM,
        ).order_by("pk").values_list("pk", "colaborador_id", "data", "veredito"))
        colabs = Colaborador.objects.select_related("empresa").in_bulk({r[1] for r in alvos})
        abertos = {
            cid for cid in colabs
            if not trancada and not competencia_fechada_para_celula(eid, mes, ANO, cid)
        }
        carga = carga_da_tarefa(list(colabs.values()), ini, fim, agora) if alvos else None
        o66, acusadoras_abertas, fora = [], [], []
        for pk, cid, dia, classe in alvos:
            tarefa = carga.tarefa(colabs[cid], dia)
            porta = porta_da_tarefa(tarefa)
            rota = (porta or {}).get("rota")
            linha = (pk, cid, classe, _fio_da_porta(porta), rota)
            if emp.ativa and classe in VEREDITOS_QUE_COBRAM:
                o66.append(linha)
                if not rota:
                    sem_rota.add((pk, cid))
            if cid in abertos:
                acusadoras_abertas.append(linha)
            if classe in FORA_CONTRATO:
                fora.append(linha)
            if mes == 12 and pk in IDS_ALVO:
                tarefas_alvo[pk] = (tarefa, porta, carga)

        universo += len(o66)
        resumo_censo("o66_competencia_corrente", emp, mes, janela, o66, VEREDITOS_QUE_COBRAM)
        resumo_censo(
            "acusadoras_competencia_aberta", emp, mes, janela,
            acusadoras_abertas, CelulaDia.VEREDITOS_ACUSAM,
        )
        resumo_censo("fora_contrato_o66", emp, mes, janela, fora, FORA_CONTRATO, com_total=False)

    outras_ativas = list(Empresa.objects.filter(ativa=True).exclude(
        pk__in=EMPRESAS,
    ).order_by("pk").values_list("pk", flat=True))
    amostra_recorte = {
        (r["celula"], r["colaborador"])
        for r in oficial["amostra"]
        if Colaborador.objects.filter(pk=r["colaborador"], empresa_id__in=EMPRESAS).exists()
    }
    emitir(
        "conferencia_o66", ano=ANO, competencia=mes, outras_empresas_ativas=outras_ativas,
        universo_recorte=universo, sem_rota_recorte=len(sem_rota),
        ids_amostra_canonica_ausentes_no_recorte=sorted(amostra_recorte - sem_rota),
        totais_conferem=None if outras_ativas else (
            universo == oficial.get("universo", 0) and len(sem_rota) == oficial["total"]
        ),
    )
    return tarefas_alvo, sem_rota


def retrato_resumo(linha, hoje):
    if linha is None:
        return None
    return dict(
        status=linha["status"], motivo=linha.get("motivo"),
        classes=linha.get("motivos_por_dia"), datas=linha.get("datas"),
        fio_gravado=linha.get("dono"), fio=fio_da_linha(linha),
        dono=dono_da_linha(linha, hoje=hoje),
        acoes=[a["acao"] for a in (linha.get("acoes") or ())],
        n_portas=len(portas_da_linha(linha, somente_com_destino=True)),
        dias_sem_porta=linha.get("dias_sem_porta"),
        dias_sem_leitura=linha.get("dias_sem_leitura"),
    )


def ler_fios(col, cel, tarefa, porta, chamados, no_cartorio, fila, app, agora, hoje, chave):
    dia = cel.data
    acusadores = (cel.ata or {}).get("chamados_acusadores") or ()
    ids_ch = set(no_cartorio) | set(acusadores) | set(tarefa["verbos"])
    ids_ch.update((porta or {}).get("fila") or ())
    ids_ch.update(ch.pk for ch, forte in chamados if ch.celula_id == cel.pk or forte == dia)
    ids_inst = {i["pergunta_id"] for i in tarefa["instancias"] if i["pergunta_id"] is not None}

    alvo = Q(data_evento=dia) | Q(celula_id=cel.pk) | Q(pk__in=ids_inst)
    alvo |= Q(chamado_destino_id__in=ids_ch)
    alvo |= Q(
        disputa__chamado_id__in=ids_ch, data_evento__isnull=True,
        celula__isnull=True, conversa=False,
    )
    qs = PerguntaDisputa.objects.filter(alvo, disputa__colaborador_id=col.pk)
    perguntas = list(qs.select_related(
        "disputa__colaborador__empresa", "celula", "chamado_destino",
    ).prefetch_related("decisoes").order_by("pk"))
    ids_p = {p.pk for p in perguntas}
    desfaziveis = set(qs.filter(q_carimbo_desfazivel()).values_list("pk", flat=True))
    candidatas_e2 = qs_perguntas_absolviveis(col, agora=agora).filter(pk__in=ids_p)
    emitir(
        "perguntas", **chave,
        app={k: sorted(ids_p & ids) for k, ids in app.items()},
        e2_candidatas=sorted(candidatas_e2.values_list("pk", flat=True)),
    )

    disputas = {}
    for p in perguntas:
        d = p.disputa
        disputas[d.pk] = d
        ancora = chamado_que_lista(p)
        ids_ch.update(pk for pk in (ancora, p.chamado_destino_id, d.chamado_id) if pk is not None)
        ato = DecisaoPergunta.composta(p, agora=agora)
        emitir(
            "pergunta", **chave, id=p.pk, disputa=d.pk, celula_da_pergunta=p.celula_id,
            ancora=ancora, destino=p.chamado_destino_id, pai=d.chamado_id,
            data_evento=p.data_evento, conversa=p.conversa, motivo=p.motivo,
            viva_c6=pergunta_viva(p, hoje=hoje, agora=agora),
            fato_no_espelho=fato_do_marco_no_espelho(p),
            respondida=pergunta_respondida(ato), via=ato.via_resolucao,
            validada_em=instante(ato.validada_em),
            validada_em_coluna=instante(p.validada_em),
            materializada_em=instante(ato.materializada_em),
            elegivel_descarimbo=p.pk in desfaziveis,
            plano_reabrir_credor=reabrir_credor_de_pergunta_viva(
                p, hoje=hoje, agora=agora, executar=False,
            ),
        )

    for d in disputas.values():
        ps = list(d.perguntas.all().prefetch_related("decisoes"))
        emitir(
            "disputa", **chave, id=d.pk, chamado=d.chamado_id,
            fechada_em=instante(d.fechada_em), motivo_fechamento=d.motivo_fechamento,
            fio_vivo=fio_vivo(ps, hoje=hoje, agora=agora),
            pode_fechar_c7=d.pode_fechar(perguntas=ps, agora=agora),
        )

    ligados = [(ch, forte) for ch, forte in chamados if ch.pk in ids_ch]
    emitir(
        "vinculos", **chave, chamados=[ch.pk for ch, _ in ligados],
        ids_referidos_fora_dos_chamados_do_colab=sorted(ids_ch - {ch.pk for ch, _ in ligados}),
        perguntas=sorted(ids_p), disputas=sorted(disputas),
    )
    for ch, forte in ligados:
        emitir(
            "chamado", **chave, id=ch.pk, celula_do_chamado=ch.celula_id,
            dia_forte=forte, no_cartorio=ch.pk in no_cartorio, modulo=ch.modulo_origem,
            status=ch.status_local, vivo=ch.status_local in VIVOS, via=ch.via_encerramento,
            resolvido_em=instante(ch.resolvido_em), silenciado_ate=instante(ch.silenciado_ate),
            na_fila=ch.pk in fila["fila_ids"], verbo=fila["verbo"].get(ch.pk),
            fio_vivo=fio_vivo(ch.perguntas_que_resolvem.all(), hoje=hoje, agora=agora),
            marcos_acesos=lastro.marcos_acesos(ch, cel),
            marcos_inexistentes=lastro.marcos_inexistentes(ch, cel),
            e2_absolvido=_absolvido_pela_celula(ch) is not None,
            fora_da_fabrica=motivo_fora_da_fabrica(ch),
            premissa_regularizada=ch.premissa_regularizada(para="folha"),
            gate_premissa=ch._gate_premissa_do_fechamento(registrar=False),
            recusa_reabrir=ch.recusa_da_reabertura()[0],
        )


def casos_comp12(empresas, tarefas_alvo, agora, hoje):
    cels = CelulaDia.objects.select_related("colaborador__empresa").in_bulk(IDS_ALVO)
    fotos = {}
    for (eid, cid), ids in ALVOS.items():
        emp = empresas.get(eid)
        janela = janela_fechamento(12, ANO, emp) if emp is not None else None
        alvos = []
        for pk in ids:
            cel = cels.get(pk)
            confere = cel is not None and cel.colaborador_id == cid and cel.colaborador.empresa_id == eid
            na_janela = bool(confere and janela and janela[0] <= cel.data <= janela[1])
            emitir(
                "caso", ano=ANO, competencia=12, empresa=eid, colaborador=cid, celula=pk,
                encontrada=cel is not None, vinculo_confere=confere, na_janela=na_janela,
                data=cel.data if cel is not None else None, janela=janela,
            )
            if na_janela:
                alvos.append(cel)
        if not alvos:
            continue

        ini, fim = janela
        col = alvos[0].colaborador
        if eid not in fotos:
    

[truncado em 20000 de 25500 caracteres]

## 05/12 19:42 · sessao f3c0b1219d7a · E4B-SCA-25-COBRANCA-INDEVIDA · construtor · origem=Code

RESUMO: bloqueia 1 | proximo: indicar a API pública equivalente ou autorizar a exposição do predicado no dono do mapa | onde: app/ponto/supra_juiz.py:553
leis lidas: E4B-CONTRATO-UNICO-0512-1930 no brief, LEI-AKITA em `CLAUDE.md:11`, `CLAUDE.md:22` e `CLAUDE.md:58`, L-061 e L-130 em `app/docs/LEIS.md:95` e `app/docs/LEIS.md:151`, P13 em `app/escala/models.py:1832`, O168 em `app/docs/CORTES.md:522` e RED-CERTO em `app/docs/PROMPTS.md:3224`.

**Parada no item 2.** Executei os dois corpos reais extraídos da cópia, sem Django nem banco. Para `['CODIGO_DESCONHECIDO']`, o leitor atual devolveu `None` e a API pública `derivar_veredito` lançou `ValueError`. Para `['FURO_PARCIAL', 'COBRANCA_SEM_FURO']`, o leitor selecionou `COBRANCA_SEM_FURO` e a API pública devolveu `furo`. Consultar código por código ainda lança a exceção para o desconhecido. Esse dado já tem um teste de retenção e hoje produz `CSF_LAVRA_SEM_CODIGO`. A busca na cópia encontrou a seleção equivalente apenas no leitor que importa `_MAPA_VEREDITO`. `app/escala/models.py:1622`, `app/escala/models.py:1635`, `app/ponto/supra_juiz.py:553`, `app/ponto/supra_juiz.py:609`, `app/ponto/tests/test_o_outbox_celula.py:932`.

### Matriz RED pendente

Os nomes abaixo identificam os casos propostos. Execução contra as bases, a cópia curada e os mutantes [nao verificado].

| Caso | Teste e motivo esperado do RED | Mutante | [nao verificado]
|---|---|---|
| col246, empresa 2, 01/11/2026, célula 136215, chamado 36424 | Completar `test_red_1_foto_36424_fecha_pela_lavra_csf` com os marcos `09:00/15:00/16:00/21:00` e as batidas `10:04/15:04/16:06/22:08` do anexo. Em `6621b90a6`, a absolvição genérica para no veredito e a premissa viva deixa o chamado na fila. Cobrar uma transição e uma nota após reentrega. `6621b90a6:app/chamados/reconciliador.py:1170`, `6621b90a6:app/chamados/reconciliador.py:1590`, `app/ponto/tests/test_o_outbox_celula.py:809`, `app/ponto/tests/test_o_outbox_celula.py:890`, `app/ponto/tests/test_o_outbox_celula.py:900`. | Apagar a tentativa CSF do lote ou condicioná-la à morte da premissa. `app/chamados/reconciliador.py:1590`. |
| Pai O168 por origem e destino | `test_pai_o168_le_a_conversa_inteira`. Conferir os IDs na recusa do pai, inclusive com dia trancado, e a retenção nas portas CSF. Controle já previsto na c23. `app/chamados/models.py:731`, `app/ponto/supra_juiz.py:671`, `app/ponto/supra_juiz.py:715`. | Ler só um lado da conversa ou excluir perguntas de dia trancado. `app/ponto/supra_juiz.py:676`. |
| Cobrança comum com resposta local, sem destino, com destino morto ou fora do catálogo | `test_conversa_da_cobranca_e_inteira_e_o168_so_alcanca_pais`. Cada variante permanece na lista de CSF. Um destino de furo vivo expõe a extensão indevida do gate da c23. `app/chamados/models.py:739`, `app/ponto/supra_juiz.py:715`. | Restaurar o seletor `no_reconciliar` ou ampliar o O168 a `FURO_MODULES`. `app/ponto/supra_juiz.py:721`, `app/chamados/models.py:739`. |
| Batida tardia, relavra para `concorde` e resposta em outro dia | Estender `test_RED_A_conversa_sobrevive_a_relavra_e_ao_evento` com destino vivo fora do catálogo. Na c23, o retorno `None` do CSF leva ao gate filtrado, que perde essa resposta. `app/ponto/tests/test_e4b_c12_conversa.py:103`, `app/ponto/services/lastro.py:432`, `app/ponto/supra_juiz.py:721`. | Liberar o lastro quando o CSF retorna `None` sem ler a conversa inteira, ou trocar a união pelo crédito do BUG 31. `app/ponto/services/lastro.py:433`, `app/chamados/juizes.py:2293`. |
| Validação, materialização e meia-resposta | `test_ato_atualiza_a_conversa_no_mesmo_lote`. Validar e materializar em casos distintos, reler no mesmo lote e conferir texto sem instante e instante sem texto. A leitura do ato é controle da c23. A releitura no mesmo lote é [nao verificado]. `app/chamados/models.py:2063`, `app/ponto/supra_juiz.py:737`. | Usar `respondida_em` cru, ignorar o ato ou reutilizar a leitura anterior ao ato. `app/chamados/models.py:2073`, `app/ponto/supra_juiz.py:738`. |
| Devolução com evento anterior baixado | `test_RED_B_devolucao_reentrega_dia_do_chamado_com_evento_legado_baixado`. Acordar os dois dias e fechar uma vez. Controle da c23. `app/ponto/tests/test_e4b_c12_conversa.py:165`, `app/chamados/models.py:3819`. | Emitir evento só para a célula da pergunta. `app/chamados/models.py:3829`. |
| Trabalho vira folga por regeneração ou edição | `test_consulta_antecede_relavra_da_folga`. Exercitar com e sem adesão, verificar a ordem da consulta, a lavra pelo escritor único e a baixa depois da persistência. Na c23, `forcar=True` precede a consulta CSF. `app/chamados/reconciliador.py:1627`, `app/chamados/reconciliador.py:1659`, `app/ponto/portas/celula.py:1097`. | Inverter consulta e despacho, gravar `lavra_csf` por fora ou fechar antes de persistir. `app/chamados/reconciliador.py:1627`, `app/ponto/portas/celula.py:1131`. |
| Folga com decisão admin ou órfã anterior à reescrita | `test_admin_vence_a_lavra_antiga` e `test_lavra_da_folga_inclui_so_a_legada_na_fila`. Controles da c23 para precedência humana, associação por ID e carimbo, orfandade e exclusão de legada fora da fila. `app/chamados/reconciliador.py:1620`, `app/ponto/supra_juiz.py:567`, `app/ponto/supra_juiz.py:629`, `app/ponto/services/cartorio.py:2194`. | Remover o veto admin ou a guarda de orfandade, aceitar carimbo antigo ou ID alheio, ou incluir legada fora da fila. Mesmos sítios. |
| Lavra ausente, via inválida, código desconhecido, marco pendente, hoje ou turno aberto | `test_portas_leem_o_mesmo_impedimento_csf`. Variar uma guarda por vez, exigir zero baixa e nota, e manter evento pendente sem consumir tentativa na espera temporal. Na c23, a janela booleana e a consulta avulsa podem classificar a mesma espera com motivos diferentes. `app/ponto/supra_juiz.py:600`, `app/ponto/supra_juiz.py:616`, `app/chamados/reconciliador.py:1555`. | Remover cada guarda isoladamente, apagar o motivo temporal ou baixar o evento no teto. Mesmos sítios. |

### Quem mais lê

- A lista da conversa é lida pelo CSF, pelo gate O168 e pelo contador em `chamados/juizes.py`. O gate da c23 usa o seletor e o contador carrega os IDs da trilha sem filtro explícito de categoria. `app/ponto/supra_juiz.py:631`, `app/chamados/models.py:742`, `app/chamados/juizes.py:2792`.
- A decisão de execução é lida pelo lote do outbox, pela premissa morta, pelo cartório, pelo comando `supra_juiz`, pelo lastro e pela triagem. O dry de premissa morta ainda usa retenção e `reconciliaria`. `app/chamados/reconciliador.py:1659`, `app/chamados/reconciliador.py:1735`, `app/ponto/services/cartorio.py:1193`, `app/ponto/management/commands/supra_juiz.py:217`, `app/ponto/services/lastro.py:335`, `app/ponto/services/lastro.py:432`, `app/ponto/services/triagem_batida.py:607`, `app/chamados/management/commands/reconciliar_chamados.py:81`.

### Diff e trilha

Diff vazio sobre `bb5b365ac`, conferido com `git diff` e `git status`. A parada ocorreu antes de qualquer edição, inclusive da mensagem `app/msg_c24.txt`. A porta exige ao menos um caminho de entrega além da mensagem. `bin/codex_pergunta.sh:621`, `bin/codex_pergunta.sh:631`.

A restauração isolada do teste de escala também expõe uma incompatibilidade verificável por leitura. O teste de `6621b90a6` procura `cobranca_orfa` e `COBRANCA_ORFA_REGENERACAO` no fonte do comando. Na cópia, o comando delega ao CSF e agrega os motivos devolvidos. Execução do teste restaurado [nao verificado]. `6621b90a6:app/escala/tests/test_cobranca_orfa_regeneracao.py:181`, `6621b90a6:app/escala/tests/test_cobranca_orfa_regeneracao.py:190`, `app/ponto/management/commands/supra_juiz.py:217`, `app/ponto/supra_juiz.py:629`.

O corpo de `8d821f513`, inspecionado com `git show`, registra a recomposição e carece de `OBRA:` e `LEI-AKITA` com `padrao=`. A cobertura da trilha fica pendente para o commit da cura, com `padrao=juiz unico / escritor unico`. `CLAUDE.md:58`, `app/docs/GLOSSARIO.md:12`.

## 05/12 19:35 · sessao 1ad750dca7f6 · E4B-SCA-25-COBRANCA-INDEVIDA · leitura · origem=Code

RESUMO: bloqueia 7 | proximo: usar a matriz RED na c24 e demonstrar a mesma resposta nas portas reais | onde: app/ponto/supra_juiz.py:715
leis lidas: E4B-CONTRATO-UNICO-0512-1930 (`/home/ronald/saas-hasner/app/docs/PROMPTS.md:3549`), LEI-AKITA (`CLAUDE.md:11`, `CLAUDE.md:22`, `CLAUDE.md:26`, `CLAUDE.md:31`, `CLAUDE.md:58`), L-061 e L-130 (`app/docs/LEIS.md:95`, `app/docs/LEIS.md:151`), P13 (`app/escala/models.py:1760`), O168 (`app/docs/CORTES.md:522`, `app/docs/CORTES.md:523`) e RED-CERTO (`app/docs/PROMPTS.md:3224`).

### 1. Pergunta A — a conversa segura a cobrança?

| Sítio | O que lê e quem responde | Divergência na c23 |
|---|---|---|
| `DisputaSupervisao.sem_veredito_entre` | É o corpo de `respostas_sem_veredito`. Lê o ato composto no instante pedido. Resposta exige instante e texto, sem validação nem materialização. `ignorar_tranca` controla a exclusão de perguntas de dia trancado. `app/chamados/models.py:2023`, `app/chamados/models.py:2043`, `app/chamados/models.py:2063`, `app/chamados/juizes.py:1714` | O predicado por pergunta é comum. A divergência está no universo de perguntas entregue por cada leitor. `app/ponto/supra_juiz.py:671`, `app/chamados/juizes.py:2293` |
| `perguntas_que_seguram_csf` | **Inteira por padrão**. União das perguntas cuja disputa tem `ch` como origem e das que têm `ch` como destino, julgadas com `ignorar_tranca=True`. A leitura avulsa e a de lote chamam o mesmo carregador. `app/ponto/supra_juiz.py:636`, `app/ponto/supra_juiz.py:653`, `app/ponto/supra_juiz.py:671`, `app/ponto/supra_juiz.py:710` | **Filtrada com `no_reconciliar=True` para quem não é pai O168**. Exige disputa aberta, origem e destino distintos e presentes, destino vivo e destino em `FURO_MODULES` ou pai O168. Uma resposta local, sem destino ou com destino morto pode segurar o CSF e sumir no gate. `app/ponto/supra_juiz.py:715`, `app/ponto/supra_juiz.py:721` |
| `impedimento_csf` → `pode_executar_csf` | **Inteira**, quando a lavra passa pelas guardas de existência, veredito, via e código. O juiz agrega impedimentos de marco, relógio, encerramento, orfandade e conversa. Expõe booleano ou motivos e pode devolver `None` para lavra ausente ou sem cobrança indevida. `app/ponto/supra_juiz.py:594`, `app/ponto/supra_juiz.py:612`, `app/ponto/supra_juiz.py:629`, `app/ponto/supra_juiz.py:743` | Com resultado precoce de lavra, o juiz ainda não leu a conversa. Há também diferença de **motivo** do relógio. Cartório e comando passam a janela booleana, cujo `False` vira `CSF_DIA_NAO_ENCERRADO`. A leitura avulsa pode devolver `CSF_AGUARDA_RELOGIO` para o mesmo impedimento temporal. `app/ponto/supra_juiz.py:600`, `app/ponto/supra_juiz.py:616`, `app/ponto/services/cartorio.py:1181`, `app/ponto/management/commands/supra_juiz.py:217`, `app/ponto/turnos.py:2141` |
| `_gate_conversa_do_pai` → `reconciliar` / `reconciliaria` | Ambos chamam `_decisao_do_fechamento`. A consulta `Exists` só prova presença de insumos. O gate chama o juiz com `no_reconciliar=True`, lê a lista **inteira para pai O168** e **filtrada para o restante de `FURO_MODULES`**. A nota usa os IDs que recebeu. `app/chamados/models.py:680`, `app/chamados/models.py:686`, `app/chamados/models.py:701`, `app/chamados/models.py:727`, `app/chamados/models.py:742`, `app/chamados/models.py:749`, `app/chamados/models.py:775`, `app/ponto/supra_juiz.py:645` | **Extensão proibida e segunda resposta para a mesma conversa.** Na base o gate só alcançava pai O168 e lia a lista inteira. `6621b90a6:app/chamados/models.py:727`, `6621b90a6:app/chamados/models.py:739`, `app/chamados/models.py:738`, `/home/ronald/saas-hasner/app/docs/PROMPTS.md:3549` |
| `irmas_respondidas_sem_consumo` → BUG 31 | **Filtrada pelo crédito**, com o mesmo juiz por pergunta. Lê perguntas destinadas a `ch` e as da origem cujo destino morreu, é nulo ou está previsto para fechar na prévia. S128 lê sob trava e remete o pai O168 ao gate. O fecho forçado lê a retenção diretamente. `app/chamados/juizes.py:2256`, `app/chamados/juizes.py:2293`, `app/chamados/reconciliador.py:440`, `app/chamados/reconciliador.py:534`, `app/chamados/reconciliador.py:576` | Crédito da mesa e conversa CSF divergem quando há outro destino vivo. Usar BUG 31 como substituto da lista CSF deixa escapar essa resposta de origem. `app/chamados/juizes.py:2297`, `app/ponto/supra_juiz.py:641` |
| Outros leitores do BUG 31 | Materialização de destino/clones consulta o crédito, exceto para pai O168, e depois passa ao gate. A prévia de reabertura S128 pode simular destinos fechando. Auditor I12 e aprovação de justificativa leem o mesmo recorte, pelo juiz ou pela retenção. `app/chamados/services/materializacao.py:1402`, `app/chamados/services/disputa_emissao.py:2050`, `app/chamados/management/commands/auditar_invariantes_chamados.py:984`, `app/ponto/services/justificativa.py:344` | Todos leem o recorte de **crédito**, inclusive quando também chegam ao gate. A prévia pode incluir perguntas que o crédito atual ainda atribui ao destino vivo. `app/chamados/juizes.py:2293`, `app/chamados/services/materializacao.py:1414` |
| Quatro consumidores de execução CSF | O outbox lê **inteira**, em `motivos=True`, e adia se houver impedimento. Premissa morta lê **inteira** depois de provar a morte da premissa, com retorno triestado. Cartório lê **inteira** após a lavra e E2. Comando `supra_juiz` lê **inteira** em `motivos=True`, conta os motivos e só tenta retratar com `--executar`. Todos chamam o juiz e, ao executar, passam por S128. `app/chamados/reconciliador.py:1653`, `app/chamados/reconciliador.py:1729`, `app/ponto/services/cartorio.py:1187`, `app/ponto/services/cartorio.py:1968`, `app/ponto/management/commands/supra_juiz.py:212`, `app/chamados/reconciliador.py:605` | O caminho final da retratação ainda lê BUG 31 e o gate. Premissa morta usa a escada de dia sem `fortes=True`. Outbox, cartório e comando usam o dia forte. A diferença aparece quando só há um degrau fraco para datar o chamado. `app/chamados/reconciliador.py:591`, `app/chamados/reconciliador.py:1655`, `app/chamados/reconciliador.py:1733`, `app/ponto/services/cartorio.py:147`, `app/ponto/management/commands/supra_juiz.py:170`, `app/chamados/juizes.py:89` |
| Lastro, tanto execução como vigia | `fechar_pelo_marco_colab` pergunta a lista **inteira** quando o marco acendeu. Se o CSF se aplica, usa seu veredito e sua nota. Com `None`, cai no gate comum. `lastro.julgar`, lido por `fechar_cobranca_com_lastro`, consulta o CSF **inteiro** e também o dry do gate. `app/ponto/services/lastro.py:332`, `app/ponto/services/lastro.py:423`, `app/ponto/management/commands/fechar_cobranca_com_lastro.py:49` | **Após relavrar para `concorde`**, o CSF pode voltar `None`, mesmo com conversa pendente. A proteção restante passa a ser a lista filtrada do gate. O vigia também aceita pareamento por proximidade quando falta lâmpada, enquanto o executor exige `marcos_acesos is True`. `app/ponto/supra_juiz.py:605`, `app/ponto/supra_juiz.py:753`, `app/ponto/services/lastro.py:317`, `app/ponto/services/lastro.py:430`, `app/chamados/models.py:742` |
| Entrada sincronizada, detector de ausências e saída no espelho | Entrada e detector leem o CSF **inteiro** por `marcos_acesos_do_dia(para_fecho=True)`, quando há lastro. Triagem de saída chama o juiz diretamente. Qualquer CSF aplicável, autorizado ou retido, fica para cartório/outbox. Com `None`, o fecho segue pelo gate comum. `app/ponto/services/lastro.py:185`, `app/ponto/services/entrada_sincronizada.py:29`, `app/ponto/management/commands/detectar_ausencias.py:404`, `app/ponto/services/triagem_batida.py:598` | A reserva só existe quando o juiz reconhece a lavra. A entrada sincronizada não repassa `agora` ao helper nem ao gate. A triagem passa `agora_local` ao CSF, mas não ao gate. O detector repassa seu `agora` aos dois. `app/ponto/services/lastro.py:195`, `app/ponto/services/entrada_sincronizada.py:30`, `app/ponto/services/triagem_batida.py:607`, `app/ponto/management/commands/detectar_ausencias.py:408`, `app/ponto/management/commands/detectar_ausencias.py:851` |
| Fechos comuns que podem alcançar cobrança | Cartório por marco, marco inexistente e dedup, reavaliação de folga/feriado, silêncio de ausência, cobertura, detector de intervalo e cura BUG 115 delegam ao gate. `reconciliar_fantasmas --aplicar` delega a S128. `app/ponto/services/cartorio.py:1026`, `app/ponto/services/cartorio.py:1624`, `app/ponto/services/cartorio.py:1647`, `app/ponto/services/cartorio.py:1733`, `app/chamados/services/feriado_reavaliar.py:48`, `app/chamados/services/silencio_ausencia.py:102`, `app/ponto/services/cobertura.py:123`, `app/ponto/services/cobertura.py:319`, `app/ponto/management/commands/detectar_intervalo_ausente.py:139`, `app/ponto/management/commands/curar_residuo_bug115.py:155`, `app/ponto/management/commands/reconciliar_fantasmas.py:281` | Nesses pontos de fecho, a c23 depende do gate filtrado ou de BUG 31 mais gate. Retirar a extensão exige que as tentativas de baixa **da cobrança** leiam a lista inteira na porta de retratação pertinente, inclusive após troca de lavra. `app/chamados/models.py:738`, `app/chamados/reconciliador.py:591`, `app/ponto/services/cartorio.py:1607`, `app/ponto/services/lastro.py:432`, `/home/ronald/saas-hasner/app/docs/PROMPTS.md:3549` |
| Contadores e diagnóstico | `pais_segurados_pela_conversa` lê lista **inteira** sobre fila e trilha de recusa. `reconciliar_chamados` em seco lê BUG 31 mais `reconciliaria`. O detector de intervalo também usa `reconciliaria` no dry. `app/chamados/juizes.py:2789`, `app/chamados/management/commands/reconciliar_chamados.py:73`, `app/ponto/management/commands/detectar_intervalo_ausente.py:136` | O contador de pais não filtra categoria e pode contar um furo recusado pelo gate estendido pela conversa de ontem, mesmo se **só** restou uma pergunta excluída pelo filtro de hoje. O dry de premissa morta omite a consulta CSF que o executor acrescentou. `app/chamados/juizes.py:2792`, `app/ponto/supra_juiz.py:721`, `app/chamados/management/commands/reconciliar_chamados.py:81`, `app/chamados/reconciliador.py:1732` |
| Leituras vizinhas | Fechar disputa, desligamento, ficha, fila por causa, competência trancada, auditor de classe A e varredura de órfãs consultam respostas **da disputa**, com seus recortes. Ressuscita do cartório consulta **resposta escrita** no destino e vitalidade. Defesa 1 delega o fecho do pai ao O168. `app/chamados/models.py:2087`, `app/chamados/models.py:2209`, `app/colaboradores/services/desligamento.py:185`, `app/colaboradores/services/ficha.py:169`, `app/chamados/services/fila_por_causa.py:226`, `app/chamados/services/competencia_trancada.py:126`, `app/chamados/management/commands/validar_classe_a.py:70`, `app/chamados/reconciliador.py:1330`, `app/ponto/services/cartorio.py:1717`, `app/chamados/signals.py:45` | Esses recortes respondem por disputa, crédito, vitalidade ou religação. Usá-los para responder A trocaria a união origem/destino pela lista da disputa, pelo destino ou pela existência de resposta já julgada. `app/chamados/models.py:2039`, `app/ponto/services/cartorio.py:1723`, `app/ponto/supra_juiz.py:676` |

### 2. Pergunta B — quem lavra a cobrança da folga?

| Sítio | Passa por `lavrar_veredito`? | Pergunta ao juiz antes de relavrar? |
|---|---|---|
| `CelulaDia.lavrar_veredito` → `ponto.portas.celula.lavrar_veredito` | **Sim.** O método repassa o kwarg. A porta escreve `veredito`, via, instante e protestos e cria, substitui ou retira `ata['lavra_csf']`. A lavra por cobrança guarda IDs e carimbo da reescrita. `app/escala/models.py:1832`, `app/ponto/portas/celula.py:1127`, `app/ponto/portas/celula.py:1175` | A porta recebe o resultado do julgamento. Preserva o veredito humano e só mexe na lavra de folga com via cartório e sem veredito admin. `app/ponto/portas/celula.py:1127`, `app/ponto/portas/celula.py:1145` |
| Cartório ordinário e segunda passada | **Sim.** Calcula os códigos em `classificar_dia`. Na folga reescrita, reapresenta ao classificador as legadas vivas sem marcos nomeados e na fila. Entrega os IDs ao escritor e `carimbar` persiste os campos do mesmo ato. `app/ponto/services/cartorio.py:1040`, `app/ponto/services/cartorio.py:1225`, `app/ponto/services/cartorio.py:1545`, `app/ponto/services/cartorio.py:1933`, `app/ponto/services/cartorio.py:2185`, `app/ponto/portas/celula.py:1266` | **Classificador antes da lavra. CSF depois da gravação e do E2.** Ao reservar `_csf`, pula a religação de fio. Quando CSF recusa, esse ramo não retorna à religação na mesma passada. `app/ponto/services/cartorio.py:1724`, `app/ponto/services/cartorio.py:1962`, `app/ponto/services/cartorio.py:1968`, `app/ponto/services/cartorio.py:1191` |
| Cartório sem adesão, ramo `nunca_bateu` | **Sim.** Usa o mesmo classificador e passa a lavra de folga ao mesmo escritor, ainda que a lavra geral desse ramo use `codigos=[]`. `app/ponto/services/cartorio.py:1323`, `app/ponto/services/cartorio.py:1349` | **Classificador antes.** Carimba e retorna antes do bloco de execução CSF da passada ordinária. `app/ponto/services/cartorio.py:1374`, `app/ponto/services/cartorio.py:1379`, `app/ponto/services/cartorio.py:1973` |
| Reconciliador, entrega de folga reescrita | **Indiretamente.** Sob a trava do colaborador, seleciona `trabalha=False`, reescrita ainda sem julgamento, exclui admin e competência entregue e chama `julgar_celula(forcar=True)`. `app/chamados/reconciliador.py:1534`, `app/chamados/reconciliador.py:1585`, `app/chamados/reconciliador.py:1611` | **Não.** O despacho forçado ocorre em `:1627`. A consulta de CSF do consumidor vem depois em `:1659`. A seleção também não exige chamado candidato antes do despacho. `app/chamados/reconciliador.py:1617`, `app/chamados/reconciliador.py:1626`, `app/chamados/reconciliador.py:1659` |
| Regeneração, edição e signals | As portas de grade emitem eventos e podem disparar o próprio cartório para dias tocados. Signals de batida, ausência, justificativa e chamado delegam ao cartório. Signal de pergunta e registro de decisão emitem eventos para as células afetadas. `app/ponto/portas/celula.py:328`, `app/ponto/portas/celula.py:481`, `app/ponto/portas/celula.py:699`, `app/ponto/portas/celula.py:1013`, `app/ponto/signals.py:85`, `app/ponto/signals.py:137`, `app/ponto/signals.py:149`, `app/ponto/signals.py:167`, `app/chamados/signals.py:220`, `app/chamados/signals.py:230`, `app/chamados/signals.py:267`, `app/chamados/models.py:5141` | São gatilhos. O escritor é o cartório pela porta. A reavaliação forçada síncrona de grade exclui vereditos humanos, mas a chamada em `:481` não consulta CSF antes. A c23 acrescenta a entrega por evento, não essa chamada síncrona. `app/ponto/portas/celula.py:469`, `6621b90a6:app/ponto/portas/celula.py:469`, `app/ponto/portas/celula.py:1013` |
| Commands e outras entradas de julgamento | `processar_cartorio`, `rejulgar_ausencia_em_folga`, `curar_residuo_bug115`, `celula_veredito_velho`, vigia de hora, cobrança manual, régua e reparo de furo sem cobrança chegam ao mesmo cartório. `consumir_eventos_celula` delega ao reconciliador. `app/ponto/management/commands/processar_cartorio.py:65`, `app/ponto/management/commands/rejulgar_ausencia_em_folga.py:78`, `app/ponto/management/commands/curar_residuo_bug115.py:146`, `app/ponto/management/commands/celula_veredito_velho.py:172`, `app/ponto/services/vigia_de_hora.py:183`, `app/chamados/services/cobrar_dia.py:41`, `app/escala/regua_defesa.py:695`, `app/ponto/services/furos_sem_cobranca.py:128`, `app/chamados/management/commands/consumir_eventos_celula.py:31` | Cada entrada segue a ordem do respectivo chamador. `supra_juiz --executar` lê a lavra para retratar **o chamado**. `fechar_cobranca_com_lastro` mede. `lavrar_status_competencia` pede só complemento de status, com o veredito já gravado. `app/ponto/management/commands/supra_juiz.py:212`, `app/ponto/management/commands/fechar_cobranca_com_lastro.py:49`, `app/ponto/management/commands/lavrar_status_competencia.py:56`, `app/ponto/services/cartorio.py:949` |
| Admin e outras escritas na ata | Resolver dia usa **a mesma porta** com `via='admin'` depois do ato das perguntas e antes de reconciliar os chamados. `carimbar_precedencia` escreve sua chave. `desfazer_julgamento_da_futura` limpa o julgamento futuro de cartório e preserva o humano. `app/ponto/services/veredito_celula.py:212`, `app/ponto/services/veredito_celula.py:235`, `app/ponto/portas/celula.py:1239`, `app/ponto/portas/celula.py:1290` | São operações com efeitos distintos. O veredito humano tem prioridade também na leitura de CSF, mesmo que exista `lavra_csf` antiga na ata. `app/ponto/portas/celula.py:1043`, `app/ponto/supra_juiz.py:563` |

### 3. Imports privados ligados a A ou B

| Import na c23 | Substituição mínima proposta |
|---|---|
| `chamados` → `ponto._lavra_da_cobranca`, novo. A absolvição genérica lê a lavra aplicável para reservar o caso ao CSF. `app/chamados/reconciliador.py:1172`, `6621b90a6:app/chamados/reconciliador.py:1172` | Ler a aplicabilidade pela resposta pública do CSF. Manter a leitura da ata no dono atual e distinguir **CSF aplicável e retido** de **CSF inaplicável**, inclusive no veto de nascimento e no vigia que reutilizam a absolvição. `app/ponto/supra_juiz.py:743`, `app/chamados/models.py:1180`, `app/chamados/reconciliador.py:1443` |
| `ponto` → `chamados._consulta_na_estampa`, novo. Indexa o memo de conversas pela aquisição da trava e pelo instante. `app/ponto/supra_juiz.py:728`, `app/chamados/juizes.py:1239` | Usar a API pública `estampa_das_travas` para o memo de CSF ou manter o acesso ao memo no app dono. Preservar a releitura quando muda a aquisição da trava. `app/chamados/services/trava_do_colaborador.py:49`, `app/ponto/supra_juiz.py:733` |
| `ponto` → `escala._MAPA_VEREDITO`, novo. Reconhece o protesto da lavra CSF. `app/ponto/supra_juiz.py:553`, `app/escala/models.py:1622` | Reusar `derivar_veredito` público para reconhecer códigos individualmente, preservando a rejeição por código ausente/desconhecido e a ordem determinística da nota. A alteração cabe no leitor de `ponto`. `app/escala/models.py:1635`, `app/ponto/supra_juiz.py:559`, `app/ponto/supra_juiz.py:609` |
| `ponto.cartorio` e `ponto.lastro` → `chamados._retratar`, novos. O comando já usa a entrada pública. `app/ponto/services/cartorio.py:1188`, `app/ponto/services/lastro.py:412`, `app/ponto/management/commands/supra_juiz.py:213` | Chamar `retratar`, que delega à mesma unidade S128 com nota e `agora`. `app/chamados/reconciliador.py:627` |
| Dependências herdadas adjacentes | A porta de grade lê `colaboradores._HUMANOS` para decidir quem poupar da relavra. Há vocabulário público em `CelulaDia.VEREDITOS_ADMIN`. `reconciliar_fantasmas` importa `_tem_turno_aberto` para a premissa S141, separada da conversa. `_dia_sem_trabalho_pelo_juiz` em cartório é import dentro de `ponto`. `app/ponto/portas/celula.py:471`, `6621b90a6:app/ponto/portas/celula.py:470`, `app/escala/models.py:1772`, `app/ponto/management/commands/reconciliar_fantasmas.py:245`, `app/ponto/services/cartorio.py:1303` |

### 4. Matriz RED proposta

| Entrada ou transição | Resposta a selar | Sítio que falha ou controle da c23 | Mutante que o caso mata |
|---|---|---|---|
| **Literal col246**, empresa `2`, dia `01/11/2026`, célula `136215`, chamado `36424`, verbo `cobrar`, janela **21/10–20/11**. Previsto `09:00/15:00/16:00/21:00`, batidas `10:04/15:04/16:06/22:08`, `turno_aberto` em análise, `cobranca_indevida/cartorio` com `COBRANCA_SEM_FURO`, zero marcos pendentes. Conversa completa na foto de produção [nao verificado]. `app/docs/RELATO.md:17912`, `app/ponto/janelas.py:21`, `/home/ronald/saas-hasner/logs/E4B-SCA-25-COBRANCA-INDEVIDA/sonda1/r.md:9`, `/home/ronald/saas-hasner/logs/E4B-SCA-25-COBRANCA-INDEVIDA/sonda1/r.md:15` | Com dia encerrado, sem órfã e lista vazia na fixture, fica na fila até retratar por S128. Grava uma transição e uma nota da lavra. Reentrega mantém ambas únicas. `app/ponto/tests/test_o_outbox_celula.py:887`, `app/ponto/tests/test_o_outbox_celula.py:897`, `app/ponto/tests/tes

[truncado em 20000 de 33383 caracteres]

## 05/12 19:34 · sessao 98a1a6ed20cd · CRON-NAO-CABE-SOMBRA-87-MIN · leitura · origem=Code

RESUMO: achado 1 | proximo: rodar de novo a inteira no mesmo hash | onde: logs/CRON-NAO-CABE-SOMBRA-87-MIN/c7w_inteira/suite.log:8030  
leis lidas: `CLAUDE.md:147`, `app/docs/LEIS.md:101` (L-074), `.claude/skills/suite-e-pistas/SKILL.md:11`, `.claude/skills/cura-e-selos/SKILL.md:11`.

1. **Diff contra a merge-base `4411227469a2428a93d9e8e947036cf5a88a490f`.** O único arquivo alterado que encontrei no caminho do smoke foi `app/ponto/services/cartorio.py`. O calendário chama `grade_da_celula`, que importa uma constante do cartório. O diff ali altera apenas docstrings e comentário. A comparação deixa fora do diff as cascas, os estáticos, os templates do calendário e do feriado, as views, o smoke, o driver Node e a montagem da pista. O template alterado é o do ranking de furos, renderizado pela view de relatórios. `logs/CRON-NAO-CABE-SOMBRA-87-MIN/host_c7t/lanca.sh:6`, `app/colaboradores/services/calendario.py:461`, `app/escala/services/leitor_celula.py:80`, `app/ponto/services/cartorio.py:13`, `app/ponto/services/cartorio.py:969`, `app/ponto/services/cartorio.py:1778`, `app/templates/relatorios/ranking_furos.html:80`, `app/relatorios/views.py:1758`, `bin/suite.sh:665`.

2. **O `rc=1` veio do Node.** `_mede` prepara o HTML e as respostas HTMX locais e chama `node smoke_feriado_chromium.js <chromium> <html> 1366 <respostas>`. O Node abre o Chromium headless e fala com ele pelos pipes do DevTools. Há uma única tentativa, com timeout externo de 120 s e prazo interno de 30 s para a sonda concluir. Neste job, o Chromium saiu com código **0** e o erro `Chromium encerrou (0)` encerrou o Node com código **1**. O Python falhou em `_mede:574`, antes de conferir o mutante. Para matar o mutante, o Node precisa retornar **0** com o JSON cujo motivo é `Gatilho ausente no calendário`. `app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:305`, `:561`, `:574`, `:582`, `:607`, `:764`, `app/core/tests/smoke_feriado_chromium.js:18`, `:34`, `:113`, `:128`, `logs/CRON-NAO-CABE-SOMBRA-87-MIN/c7w_inteira/suite.log:7996`, `:8030`.

3. **Veredito (b), instabilidade do Chromium.** A c7w ficou vermelha com 1 falha em 19.192 testes. A c7m já teve o mesmo erro no mesmo subteste, e a c7n passou a inteira com o mesmo SHA da c7m. A E4B ficou verde na pista3 em outra árvore. O próximo passo é relançar a inteira de `fbccaf0fa49daa7e4cb6735d0a05b5e7b708f88b`. A causa da saída do Chromium é **[nao verificado]**. `logs/CRON-NAO-CABE-SOMBRA-87-MIN/c7w_inteira/suite.log:8040`, `:8052`, `logs/CRON-NAO-CABE-SOMBRA-87-MIN/inteira_c7m/suite.log:7967`, `:8020`, `:8042`, `logs/CRON-NAO-CABE-SOMBRA-87-MIN/inteira_c7n/suite.log:8085`, `logs/E4B-SCA-25-COBRANCA-INDEVIDA/c23_inteira/suite.log:2`, `:7974`.

## 05/12 19:24 · sessao faa25249e72f · UI-RESCISAO · construtor · origem=Code

RESUMO: bloqueia 1 | proximo: Code executar RED, mutantes, smoke, CHECK-DE-TELA e inteira, depois opus final novo | onde: app/core/tests/test_smoke_clique_rescisao.py:108  
leis lidas: LEI-AKITA 1, 2, 5 e 9 (`CLAUDE.md:11`, `CLAUDE.md:14`, `CLAUDE.md:22`, `CLAUDE.md:31`), L-095, L-123 e L-126 (`app/docs/LEIS.md:113`, `app/docs/LEIS.md:144`, `app/docs/LEIS.md:147`).

**Arquivos tocados**

- `app/relatorios/cartao_pela_celula.py:337` publica **sem lavratura** na origem. A expressão já existe no vocabulário da casa e preserva a distinção de **sem apuracao ainda**. A posição e o PDF exibem o valor publicado. `app/relatorios/management/commands/diff_extrato_parcial.py:122`, `app/templates/folha/_rescisao_posicao.html:25`, `app/relatorios/pdf_espelho.py:541`.
- `app/core/tests/test_smoke_clique_rescisao.py:87` congela o relógio e cobre o clique em Rescisão, a seleção da fixture pelo nome na lista, o saldo gravado de `-6,75 h` e a abertura do histórico com a emissão da fixture. A seleção pela lista mantém o percurso em GET. O formulário de busca existente usa POST. `app/core/tests/test_smoke_clique_rescisao.py:43`, `app/core/tests/test_smoke_clique_rescisao.py:119`, `app/core/tests/test_smoke_clique_rescisao.py:141`, `app/templates/folha/_rescisao_drawer.html:5`.
- `app/folha/tests/test_rescisao.py:233` confere o rótulo visível no drawer e no texto extraído do PDF. `app/relatorios/tests/test_lavratura_parcial.py:75` confere o valor publicado pela autoridade. A mensagem está em `app/msg_c1y.txt:1`, com `LEI-AKITA` na linha 13.

**RED e mutantes**

- `PYTHONDONTWRITEBYTECODE=1 python3 -m unittest -v relatorios.tests.test_lavratura_parcial` teve duas falhas na base pelo motivo esperado: `sem_lavratura` em vez de `sem lavratura`. Com a cura, os seis testes passaram. Restaurar `_fonte = 'sem_lavratura'` em memória reproduziu as duas falhas. `app/relatorios/tests/test_lavratura_parcial.py:80`, `app/relatorios/tests/test_lavratura_parcial.py:96`, `app/relatorios/cartao_pela_celula.py:337`.
- Para o smoke, remover o filtro de status em `saldo_banco_da_rescisao` deve fazer aparecer `32,25 h` do fechamento aberto em vez de `-6,75 h` do aprovado. Remover o link **Emissões deste colaborador** deve fazer o smoke falhar ao iniciar a abertura do histórico. Restaurar o rótulo cru deve falhar nas verificações da posição e do PDF. `app/folha/services/rescisao.py:74`, `app/core/tests/test_smoke_clique_rescisao.py:99`, `app/core/tests/test_smoke_clique_rescisao.py:70`, `app/core/tests/test_smoke_clique_rescisao.py:141`, `app/templates/folha/_rescisao_posicao.html:3`, `app/folha/tests/test_rescisao.py:239`.
- A tentativa local do teste integrado e do smoke parou na importação do Django. RED e mutantes integrados, smoke Chromium, CHECK-DE-TELA 10×200, inteira e opus final desta volta seguem `[nao verificado]`. `app/folha/tests/test_rescisao.py:7`, `app/core/tests/test_smoke_clique_rescisao.py:8`, `app/folha/tests/test_rescisao.py:795`.

**Quem mais lê**

- Além da posição e do PDF, o censo confirmou a ficha, a API e a porta de medição do export. A leitura do saldo gravado também chega ao PDF pela mesma função usada na posição. `app/colaboradores/services/ficha.py:211`, `app/api/views.py:1655`, `app/folha/porta_export.py:269`, `app/folha/services/rescisao.py:125`, `app/relatorios/pdf_espelho.py:795`.

## 05/12 19:20 · sessao 7cac7fdcd166 · BECO-FIO-FECHADO-CELULA-ABERTA · sonda · origem=Code

RESUMO: achado | proximo: colher no RELATO e aguardar aval de mao unica para cura | onde: app/docs/RELATO.md:107  
leis lidas: LEI-AKITA 2, 7, 8 e 9 (`CLAUDE.md:14–16`, `CLAUDE.md:26–31`), mão única (`CLAUDE.md:152–160`), L-002 e L-003 (`app/docs/LEIS.md:60–61`).

`anexo:N` aponta para a linha do dado raspado, contando o cabeçalho `sonda_leitura` como linha 1 e a linha em branco como linha 2. O `c66_ler/r.md` e o fonte da `sonda.py` estão indisponíveis na cópia. A identidade byte a byte da sonda com a etapa anterior fica [nao verificado]. O despacho está em `app/docs/RELATO.md:107`.

## 1. Caso literal — col246, empresa 2, 01/11/2026

**Caminho provado: vivo com `cobrar` sem ação.** O chamado `36424`, ligado à célula `136215`, tem `status=em_analise`, `resolvido_em=null`, `fio_vivo=true`, `na_fila=true` e `verbo=cobrar`. A tarefa lê `verbos={"36424":"cobrar"}`. Os quatro marcos têm `lampada=true`, `vencido=true`, `razao=aceso`, `pergunta_id=null` e `acoes=[]`. A tarefa encerra a leitura de cada marco aceso antes de procurar a pergunta e exclui `cobrar` dos verbos residuais que dão dono. O resultado publicado é `fio=nada`, `fio_da_porta=nada`, `porta=null`, `nao_sei=false` e `resolver=false`. O `status=ok` também fica fora dos status que oferecem **Resolver dia**. (`anexo:4–5`, `anexo:16`, `app/chamados/services/tarefa_do_dia.py:299–314`, `app/chamados/services/tarefa_do_dia.py:832–851`, `app/chamados/services/tarefa_do_dia.py:879–894`, `app/colaboradores/services/calendario.py:94–104`)

| Outro caminho candidato | O que a saída prova |
|---|---|
| Chamado encerrado | `36322` e `36324` têm `status=resolvido`, `resolvido_em` preenchido e `fio_vivo=false`. O único chamado no mapa de verbos da tarefa é `36424`, em análise. (`anexo:5`, `anexo:14–16`, `app/chamados/services/tarefa_do_dia.py:804–817`) |
| Pergunta carimbada ou disputa fechada | `52482` tem `materializada_em` preenchido, `via=celula_absolveu`, `fato_no_espelho=true` e `viva_c6=false`. A disputa `7755` tem `fechada_em` preenchido e `pode_fechar_c7=false`. `52485` e `52715` seguem `viva_c6=true`, com `materializada_em=null` e `validada_em=null`. O app põe ambas no histórico e retorna `pendentes=[]`, pois exige disputa aberta para publicar pendência. `52715` também aparece em `vivas_apos_fecho` de `36424`. (`anexo:9–13`, `anexo:16`, `app/chamados/services/pergunta_no_app.py:106–118`, `app/chamados/juizes.py:1614–1621`) |
| Canal ausente ou oculto | A ausência de **porta publicada pela tarefa** está provada por `porta=null` e `nao_sei=false`. Ocultação na interface [nao verificado]. (`anexo:5`, `app/chamados/services/tarefa_do_dia.py:879–889`) |
| Retrato gravado ou legado | No retrato `10`, `gravado` e `leitura_atual` coincidem em `status=fora`, `motivo=furo_espelho`, `fio=fio_gravado=ninguem`, `dono=sem_acao_disponivel`, `acoes=[]` e `n_portas=0`. A tarefa atual também retorna sem porta. Origem legada [nao verificado]. (`anexo:5`, `anexo:7`, `app/folha/fora_da_folha.py:70–91`, `app/folha/retrato_folha.py:228–232`) |

A célula `136215` está `trancada=false`, com veredito lavrado `cobranca_indevida`, protesto `COBRANCA_SEM_FURO` e retenção `espelho_cobranca_indevida`. O `furo_espelho` é o motivo exibido no retrato. A célula 136215 está na janela **21/10–20/11** e no recorte de vereditos acusadores; o invariante estrito da O66 seleciona `furo` e `cobrado` na janela corrente. (`anexo:4`, `anexo:6–8`, `app/folha/export.py:1366–1373`, `app/folha/export.py:1426–1430`, `app/escala/models.py:1780–1781`, `app/chamados/services/furo_sem_canal.py:41`, `app/chamados/services/furo_sem_canal.py:82–89`)

## 2. Contadores em 05/12/2026

A borda da sonda é **19:16:36 −03:00**. As empresas 2, 3 e 4 estão ativas na janela **21/11–20/12/2026**. `universo` conta células por veredito no recorte; `ninguem` e `sem_rota` são os numeradores publicados e coincidem com `por_fio.nada` em todas as linhas do anexo. A soma de `por_fio` fecha com `universo` em cada linha. O código do contador O66 usa a rota publicada pela tarefa e tem esperado **0**. (`anexo:3`, `anexo:17–49`, `app/ponto/janelas.py:71–74`, `app/chamados/services/furo_sem_canal.py:82–112`)

### `o66_competencia_corrente` — células `furo` ou `cobrado` na janela corrente

| Empresa | Classe | Universo | Ninguém | Sem rota | `por_fio` | Fonte |
|---:|---|---:|---:|---:|---|---|
| 2 | `furo` | 365 | 8 | 8 | admin 99, colab 258, nada 8 | `anexo:17` |
| 2 | `cobrado` | 379 | 0 | 0 | admin 27, colab 352 | `anexo:18` |
| **2** | **total** | **744** | **8** | **8** | admin 126, colab 610, nada 8 | `anexo:19` |
| 3 | `furo` | 75 | 0 | 0 | admin 22, colab 53 | `anexo:28` |
| 3 | `cobrado` | 30 | 0 | 0 | admin 12, colab 18 | `anexo:29` |
| **3** | **total** | **105** | **0** | **0** | admin 34, colab 71 | `anexo:30` |
| 4 | `furo` | 22 | 10 | 10 | admin 8, colab 4, nada 10 | `anexo:39` |
| 4 | `cobrado` | 9 | 0 | 0 | admin 3, colab 6 | `anexo:40` |
| **4** | **total** | **31** | **10** | **10** | admin 11, colab 10, nada 10 | `anexo:41` |

**IDs do numerador** em pares `(célula, colaborador)`. Os pares de `furo` são também os pares de `total` da O66 em cada empresa. (`anexo:17–19`, `anexo:28–30`, `anexo:39–41`)

- **Empresa 2:** `(147016,970)`, `(147018,970)`, `(147020,970)`, `(147022,970)`, `(147024,970)`, `(147026,970)`, `(147028,970)`, `(148396,354)`. (`anexo:17`, `anexo:19`)
- **Empresa 3:** `[]`. (`anexo:28–30`)
- **Empresa 4:** `(158198,510)`, `(158199,510)`, `(158200,510)`, `(158201,510)`, `(158202,510)`, `(158205,510)`, `(158206,510)`, `(158207,510)`, `(158208,510)`, `(158209,510)`. (`anexo:39`, `anexo:41`)

### `acusadoras_competencia_aberta` — células dos sete `VEREDITOS_ACUSAM` na janela corrente

As sete classes abaixo são as da tupla `CelulaDia.VEREDITOS_ACUSAM`. (`app/escala/models.py:1780–1781`)

| Empresa | Classe | Universo | Ninguém | Sem rota | `por_fio` | Fonte |
|---:|---|---:|---:|---:|---|---|
| 2 | `furo` | 365 | 8 | 8 | admin 99, colab 258, nada 8 | `anexo:20` |
| 2 | `discordante` | 4 | 1 | 1 | admin 1, colab 2, nada 1 | `anexo:21` |
| 2 | `indefinida` | 181 | 0 | 0 | admin 12, colab 169 | `anexo:22` |
| 2 | `cobranca_indevida` | 3 | 1 | 1 | admin 2, nada 1 | `anexo:23` |
| 2 | `cobrado` | 379 | 0 | 0 | admin 27, colab 352 | `anexo:24` |
| 2 | `nunca_bateu` | 168 | 162 | 162 | admin 1, colab 5, nada 162 | `anexo:25` |
| 2 | `fato_em_ausencia` | 11 | 0 | 0 | admin 11 | `anexo:26` |
| **2** | **total** | **1111** | **172** | **172** | admin 153, colab 786, nada 172 | `anexo:27` |
| 3 | `furo` | 75 | 0 | 0 | admin 22, colab 53 | `anexo:31` |
| 3 | `discordante` | 6 | 1 | 1 | colab 5, nada 1 | `anexo:32` |
| 3 | `indefinida` | 22 | 0 | 0 | colab 22 | `anexo:33` |
| 3 | `cobranca_indevida` | 0 | 0 | 0 | `{}` | `anexo:34` |
| 3 | `cobrado` | 30 | 0 | 0 | admin 12, colab 18 | `anexo:35` |
| 3 | `nunca_bateu` | 8 | 8 | 8 | nada 8 | `anexo:36` |
| 3 | `fato_em_ausencia` | 0 | 0 | 0 | `{}` | `anexo:37` |
| **3** | **total** | **141** | **9** | **9** | admin 34, colab 98, nada 9 | `anexo:38` |
| 4 | `furo` | 22 | 10 | 10 | admin 8, colab 4, nada 10 | `anexo:42` |
| 4 | `discordante` | 0 | 0 | 0 | `{}` | `anexo:43` |
| 4 | `indefinida` | 0 | 0 | 0 | `{}` | `anexo:44` |
| 4 | `cobranca_indevida` | 0 | 0 | 0 | `{}` | `anexo:45` |
| 4 | `cobrado` | 9 | 0 | 0 | admin 3, colab 6 | `anexo:46` |
| 4 | `nunca_bateu` | 0 | 0 | 0 | `{}` | `anexo:47` |
| 4 | `fato_em_ausencia` | 1 | 0 | 0 | admin 1 | `anexo:48` |
| **4** | **total** | **32** | **10** | **10** | admin 12, colab 10, nada 10 | `anexo:49` |

**IDs do numerador das acusadoras**

- **Empresa 2:** os oito pares de `furo` da O66, `(152242,442)` em `discordante`, `(141956,369)` em `cobranca_indevida` e os 162 pares de `nunca_bateu` abaixo. O total é 172 pares. (`anexo:20–27`)
- **Empresa 3:** `(145182,911)` em `discordante`. Em `nunca_bateu`, `(157446,144)`, `(157448,144)`, `(157450,144)`, `(157452,144)`, `(157454,144)`, `(157456,144)`, `(157458,144)`, `(157460,144)`. (`anexo:32`, `anexo:36`, `anexo:38`)
- **Empresa 4:** os mesmos dez pares de `furo` da O66. (`anexo:39`, `anexo:42–49`)

**Empresa 2, `nunca_bateu`** — cada linha traz o ID do colaborador seguido dos IDs das células. (`anexo:25`, `anexo:27`)

```text
 574 | 96861 96862 96863 96864 96865 96866 96868 96869 96870 96871 96872 96873
 216 | 124463 124464 124465 124470 126780 126781 126782 126783
1049 | 144377 144379 144381 144383 144385 144387 144389
1033 | 145026 145027 145028 145029 145030 145031 145032 145033 145034 145035 145036 145037 145038 145039 145040
1029 | 145216 145218 145220
1027 | 145737 145739 145741 145743 145745 145747 145749
1025 | 145918 145919 145920 145921 145922 145925 145926 145927 145928 145929
1009 | 146066 146068
1016 | 146126 146128 146130 146132
 186 | 146868 146869 146870 146871 146875 146876 146877 146878
 209 | 150956 150958 150960 150962 150964 150966 150968 150970
 225 | 151707 151709 151711 151713 151715 151717 151719
 257 | 151828 151829 151830 151831 151832 151835 151836 151837 151838 151839
 291 | 151886 151888 151890 151892 151894 151896 151898
 312 | 152326 152328 152330 152332 152334 152336 152338 152340
 650 | 152417 152419 152421 152423 152425 152427 152429
 393 | 152536 152538 152540 152542 152544 152546 152548
 268 | 153886 153888 153890 153892 153894 153896 153898 153900
 298 | 154967 154976 154977 154978 154979 154980
 534 | 154996 154997 154998 154999 155000 155001 155002 155003 155004 155005 155006 155007 155008 155009 155010
1072 | 159118 159119
1073 | 159136
```

## 3. Execução da sonda

O anexo chega ao último total da empresa 4 sem erro ou traceback visível. O código de saída `rc` fica [nao verificado]. (`anexo:1–49`, `bin/sonda_leitura.sh:241–251`)

## 05/12 19:18 · sessao f6720d0dd3fc · UI-RESCISAO · leitura · origem=Code

RESUMO: achado | proximo: sessão rodar a sonda na SOMBRA, primeiro na main e depois na obra | onde: app/folha/tests/test_rescisao.py:787
leis lidas: CHECK-DE-TELA-NA-BRECHA-1911-0150 (app/docs/CORTES.md:619) | avais UI-RESCISAO-CONSTROI-0512-0020 e 0025 (app/docs/PROMPTS.md:3522–3523)

O aval 0025 substitui o 0020 e inclui `CHECK-DE-TELA 10x200` no PRONTO. Os ponteiros registram a sigla como etapa da fila. O teste da obra dá sentido aos dois números no código: compara lista e histórico com **10 e 200 pessoas**, com uma emissão por pessoa na fixture, e testa também a segunda página do histórico. [app/docs/PROMPTS.md:3522–3523] [logs/UI-RESCISAO/PROXIMO.anterior_0044.md:3] [logs/UI-RESCISAO/PROXIMO.anterior_0921.md:19] [app/folha/tests/test_rescisao.py:787–829]

[nao verificado] leitura: na SOMBRA, fazer **10 repetições por tela em cada carga de 10 e 200 colaboradores com data de desligamento registrada**. Usar as emissões já existentes desses colaboradores. A disponibilidade das duas cargas, de uma segunda página preenchida e de um PDF arquivado segue [nao verificado].

| Tela ou função | Caminho real |
|---|---|
| Índice `/folha/` e abertura do drawer | `folha.views.index` renderiza o botão. `views_rescisao.drawer` abre o painel com a primeira página de `rescisao.lista`. [app/folha/views.py:463] [app/templates/folha/index.html:14–16] [app/folha/views_rescisao.py:29–31] |
| Lista de desligamentos | `views_rescisao.lista` → `rescisao.lista` → `com_estado_do_desligamento` e `_pagina`. A lista seleciona quem tem `data_demissao` preenchida e exibe o estado do desligamento. [app/folha/views_rescisao.py:37–39] [app/folha/services/rescisao.py:35–51] [app/colaboradores/services/desligamento.py:103–117] |
| Busca por CPF ou nome completo | `views_rescisao.busca` recebe POST. A sonda chama `rescisao.buscar` diretamente e renderiza o fragmento. O serviço busca CPF normalizado ou formatado e nome completo por igualdade sem distinção de maiúsculas. [app/folha/views_rescisao.py:42–47] [app/folha/services/rescisao.py:19–32] |
| Posição | `views_rescisao.posicao` → `rescisao.posicao`, que usa a janela da competência até a data de desligamento e lê espelho, saldo gravado, faltas, ausências e férias. [app/folha/views_rescisao.py:53–57] [app/folha/services/rescisao.py:12–16, 89–137] |
| Histórico paginado e PDF arquivado | `views_rescisao.historico` → `rescisao.historico` → `rescisao.registros`, com filtros opcionais por colaborador e período. `views_rescisao.arquivo` lê o PDF já guardado. [app/folha/views_rescisao.py:63–78, 105–111] [app/folha/services/rescisao.py:54–68] |
| Prévia PDF | `views_rescisao.pdf` → `gerar_pdf_espelho_livre` → `_gerar_pdf_espelho_informacional_bytes` → `registrar_emissao_pdf`. A sonda mede a seleção, a validação e a geração em memória. O `INSERT` da emissão fica fora da medida. [app/folha/views_rescisao.py:87–102] [app/relatorios/services.py:101–116] [app/relatorios/pdf_espelho.py:783–820] [app/relatorios/pdf_base.py:92–103] |

O índice existe nas duas árvores. As rotas de rescisão, da abertura do drawer ao PDF, estão na obra e saem como `ausente na main` na comparação. O Gerar TXT ficou pendente segundo o ponteiro da obra. [app/folha/urls.py:7–14 (obra)] [app/folha/urls.py:6–30 (main)] [logs/UI-RESCISAO/PROXIMO.anterior_0044.md:2–3]

[nao verificado] A sessão pode iniciar o `sonda.py` de fora das cópias com `python -B - < /caminho/fora/sonda.py`, a partir do `app/` de cada árvore e no ambiente da SOMBRA. O arquivo abre o Django shell com os settings `config.settings.sombra`. A inicialização suprime os logs em arquivo e usa URLs de estáticos sem manifesto, pois os settings SaaS criam `/app/logs` e configuram o backend com manifesto. [app/config/settings/sombra.py:27–29, 47–51] [app/config/settings/saas.py:109–118, 136–142, 160–167]

[nao verificado] `consultas` é o máximo observado nas dez repetições e `n` é o número de repetições concluídas. O mesmo superusuário existente é usado em toda a execução. Cada coorte é um recorte por PK dos desligamentos mais recentes, aplicado sobre o seletor real de visibilidade. O índice usa seu escopo normal. A sonda e as medidas ficam [nao verificado] até a sessão executar nas duas árvores. [nao verificado]

```python
import logging
import os
import re
import sys
from contextlib import redirect_stderr, redirect_stdout, suppress
from importlib import import_module
from io import StringIO
from statistics import median
from time import perf_counter_ns
from unittest.mock import patch


REPETICOES = 10
CARGAS = (10, 200)
SETTINGS_SOMBRA = "config.settings.sombra"

ROTAS = {
    "drawer": "rescisao_drawer",
    "lista": "rescisao_lista",
    "busca_cpf": "rescisao_busca",
    "busca_nome": "rescisao_busca",
    "posicao": "rescisao_posicao",
    "historico_p1": "rescisao_historico",
    "historico_p2": "rescisao_historico",
    "preview_pdf": "rescisao_pdf",
    "pdf_arquivado": "rescisao_arquivo",
}

saida = sys.stdout
pendentes = dict.fromkeys(
    ["folha"] + [f"{tela}_{carga}" for carga in CARGAS for tela in ROTAS]
)


class RollbackSonda(Exception):
    pass


def linha(tela, consultas, mediana="-", maximo="-", n=0):
    print(f"{tela}|{consultas}|{mediana}|{maximo}|{n}", file=saida, flush=True)
    pendentes.pop(tela, None)


def sem_medida(tela, motivo):
    linha(tela, f"CHECK-DE-TELA nao medido: {motivo}")


def falha_sem_dados(tipo, _valor, _trilha):
    for tela in tuple(pendentes):
        sem_medida(tela, f"execucao interrompida ({tipo.__name__})")


def medir(conexao, tela, executar):
    from django.test.utils import CaptureQueriesContext

    consultas = []
    tempos = []
    for _ in range(REPETICOES):
        conexao.queries_log.clear()
        with CaptureQueriesContext(conexao) as captura:
            inicio = perf_counter_ns()
            resposta = executar()
            fim = perf_counter_ns()
        consultas.append(len(captura))
        conexao.queries_log.clear()
        if getattr(resposta, "status_code", 200) != 200:
            sem_medida(tela, f"HTTP {resposta.status_code}")
            return
        tempos.append((fim - inicio) / 1_000_000)

    linha(tela, max(consultas), f"{median(tempos):.3f}",
          f"{max(tempos):.3f}", len(tempos))


def telas(conexao):
    from django.contrib.auth import get_user_model
    from django.shortcuts import get_object_or_404
    from django.template.loader import render_to_string
    from django.test import RequestFactory
    from django.urls import reverse
    from django.utils import timezone
    from folha.urls import urlpatterns

    views = {rota.name: rota.callback for rota in urlpatterns}
    for carga in CARGAS:
        for tela, rota in ROTAS.items():
            if rota not in views:
                linha(f"{tela}_{carga}", "ausente na main")

    ator = (get_user_model().objects.filter(is_active=True, is_superuser=True)
           .order_by("-is_staff", "pk").first())
    if ator is None:
        for tela in tuple(pendentes):
            sem_medida(tela, "sem superusuario ativo")
        return

    fabrica = RequestFactory()

    def requisicao(rota, parametros=None, **chaves):
        caminho = reverse(f"folha:{rota}", kwargs=chaves or None)
        request = fabrica.get(
            caminho, data=parametros or {}, secure=True,
            HTTP_HOST="juliani.hasner.com.br",
        )
        request.user = ator
        return request

    def medir_get(tela, rota, parametros=None, **chaves):
        medir(conexao, tela, lambda: views[rota](
            requisicao(rota, parametros, **chaves), **chaves
        ))

    medir_get("folha", "index")
    if "rescisao_drawer" not in views:
        return

    from chamados.veredito_lavrado import _hoje
    from colaboradores.mixins import get_colaboradores_visiveis
    from folha import views_rescisao
    from folha.services import rescisao
    from relatorios.models import RegistroPDFAuditavel
    from relatorios.pdf_espelho import _gerar_pdf_espelho_informacional_bytes
    from relatorios.services import recusa_por_data_final

    agora = timezone.now()
    hoje = _hoje(agora)
    amostra = list(
        get_colaboradores_visiveis(ator)
        .filter(data_demissao__isnull=False)
        .order_by("-data_demissao", "pk")
        .values_list("pk", "data_demissao", "nome", "cpf")[:max(CARGAS)]
    )

    modelo = RegistroPDFAuditavel._meta
    with conexao.cursor() as cursor:
        cursor.execute(
            "SELECT column_name FROM information_schema.columns "
            "WHERE table_schema = current_schema() AND table_name = %s",
            [modelo.db_table],
        )
        colunas = {nome for (nome,) in cursor.fetchall()}
    historico_disponivel = {campo.column for campo in modelo.local_fields} <= colunas

    for carga in CARGAS:
        coorte = amostra[:carga]
        if len(coorte) < carga:
            for tela in ROTAS:
                sem_medida(f"{tela}_{carga}", f"carga disponivel {len(coorte)}")
            continue

        ids = [item[0] for item in coorte]
        alvo_pdf = next((item[0] for item in coorte if item[1] < hoje), None)
        alvo_posicao = alvo_pdf if alvo_pdf is not None else ids[0]
        termo_nome = next((nome for _, _, nome, _ in coorte if nome and nome.strip()), "")
        termo_cpf = next(
            (cpf for _, _, _, cpf in coorte
             if cpf and re.fullmatch(r"[0-9]{11}", cpf)),
            "",
        )

        def visiveis_da_coorte(usuario):
            return get_colaboradores_visiveis(usuario).filter(pk__in=ids)

        def busca(termo):
            encontrados = rescisao.buscar(visiveis_da_coorte(ator), termo)
            return render_to_string(
                "folha/_rescisao_busca.html", {"encontrados": encontrados},
                request=requisicao("rescisao_busca"),
            )

        def preview():
            colaborador = get_object_or_404(
                visiveis_da_coorte(ator).select_related("empresa"),
                pk=alvo_pdf, data_demissao__isnull=False,
            )
            inicio, fim, _ = rescisao.periodo_da_rescisao(colaborador)
            if recusa_por_data_final(fim, hoje):
                raise RuntimeError("periodo recusado")
            return _gerar_pdf_espelho_informacional_bytes(
                colaborador, inicio, fim, por=ator, origem=rescisao.ORIGEM_RESCISAO,
                agora=agora, hoje=hoje,
            )

        with patch.object(views_rescisao, "get_colaboradores_visiveis",
                          visiveis_da_coorte):
            medir_get(f"drawer_{carga}", "rescisao_drawer")
            medir_get(f"lista_{carga}", "rescisao_lista", {"pagina": 1})
            for tela, termo in (("busca_cpf", termo_cpf), ("busca_nome", termo_nome)):
                if termo:
                    medir(conexao, f"{tela}_{carga}", lambda: busca(termo))
                else:
                    sem_medida(f"{tela}_{carga}", "sem termo utilizavel")

            medir_get(f"posicao_{carga}", "rescisao_posicao", colaborador_id=alvo_posicao)
            if alvo_pdf is None:
                sem_medida(f"preview_pdf_{carga}", "sem desligamento ate ontem na coorte")
            else:
                medir(conexao, f"preview_pdf_{carga}", preview)

            if not historico_disponivel:
                for tela in ("historico_p1", "historico_p2", "pdf_arquivado"):
                    sem_medida(f"{tela}_{carga}", "schema de emissoes indisponivel")
                continue

            registros = list(
                rescisao.registros(visiveis_da_coorte(ator))
                .order_by("-gerado_em", "-pk")
                .values_list("pk", flat=True)[:rescisao.POR_PAGINA + 1]
            )
            medir_get(f"historico_p1_{carga}", "rescisao_historico", {"pagina": 1})
            if len(registros) > rescisao.POR_PAGINA:
                medir_get(f"historico_p2_{carga}", "rescisao_historico", {"pagina": 2})
            else:
                sem_medida(f"historico_p2_{carga}", "sem segunda pagina preenchida")
            if registros:
                medir_get(f"pdf_arquivado_{carga}", "rescisao_arquivo", registro_id=registros[0])
            else:
                sem_medida(f"pdf_arquivado_{carga}", "sem emissao arquivada na coorte")


def sondar():
    from django.conf import settings
    from django.db import connection, transaction
    from django_tenants.utils import schema_context

    banco = connection.settings_dict
    if (settings.SETTINGS_MODULE != SETTINGS_SOMBRA
            or not settings.HASNER_SOMBRA
            or (banco["NAME"], banco["HOST"]) != ("sombra", "sombra_db")
            or connection.in_atomic_block):
        raise RuntimeError("ambiente da sonda invalido")

    with suppress(RollbackSonda), schema_context("juliani"), transaction.atomic():
        with connection.cursor() as cursor:
            cursor.execute("SET TRANSACTION ISOLATION LEVEL REPEATABLE READ, READ ONLY")
            cursor.execute("SELECT current_database(), current_schema()")
            if cursor.fetchone() != ("sombra", "juliani"):
                raise RuntimeError("banco ou schema invalido")
        telas(connection)
        raise RollbackSonda


def iniciar_shell():
    import django
    from django.core.management import call_command

    if os.environ.setdefault("DJANGO_SETTINGS_MODULE", SETTINGS_SOMBRA) != SETTINGS_SOMBRA:
        raise RuntimeError("settings da sombra obrigatorios")
    os.environ["POSTGRES_DB"] = "sombra"

    def impedir_mkdir(caminho, *args, **kwargs):
        if os.fspath(caminho) != "/app/logs":
            raise RuntimeError("mkdir inesperado nos settings")

    with patch.object(os, "makedirs", impedir_mkdir):
        sombra = import_module(SETTINGS_SOMBRA)
    sombra.LOGGING_CONFIG = None
    sombra.ROOT_URLCONF = "config.urls"
    sombra.STORAGES = {
        **sombra.STORAGES,
        "staticfiles": {"BACKEND": "django.contrib.staticfiles.storage.StaticFilesStorage"},
    }

    django.setup()
    call_command("shell", command="from __main__ import sondar; sondar()",
                 no_imports=True, verbosity=0)


if __name__ == "__main__":
    sys.dont_write_bytecode = True
    sys.excepthook = falha_sem_dados
    logging.disable(logging.CRITICAL)
    print("tela|consultas|ms_mediana|ms_max|n", file=saida, flush=True)
    with redirect_stdout(StringIO()), redirect_stderr(StringIO()):
        iniciar_shell()
```

## 05/12 19:15 · sessao 08df96f2dad2 · BECO-FIO-FECHADO-CELULA-ABERTA · leitura · origem=Code

RESUMO: achado 1 | proximo: rodar a sonda de leitura e confrontar retrato, tarefa e trilha do chamado 36424 | onde: app/chamados/services/tarefa_do_dia.py:832
leis lidas: O66 `app/docs/BACKLOG.md:1520`, LEI-AKITA 2, 7, 8 e 9 `CLAUDE.md:14` `CLAUDE.md:26` `CLAUDE.md:29` `CLAUDE.md:31`, L1, L2 e L4 `app/docs/LEIS-UI.md:12` `app/docs/LEIS-UI.md:23` `app/docs/LEIS-UI.md:39`, LEI-C17-UM-JUIZ `app/docs/PROMPTS.md:2007`, C7 `app/chamados/models.py:2078`, L-051 `app/docs/LEIS.md:92`, L-130 `app/docs/LEIS.md:151`, protocolo de leitura `CLAUDE.md:147` e `bin/codex_pergunta.sh:21`. Literal do aval `[nome]-E-ROTA-0512-1905`, item 2, na cópia [nao verificado].

## 1. Por que a célula pode ficar sem ação

**O caminho mais bem sustentado para `246 / 2 / 01/11/2026` é uma cobrança viva que a tarefa deixou sem rota.** A leitura anterior registrou célula `136215`, motivo diário `espelho_cobranca_indevida`, chamado `36424` com verbo `cobrar` e status do dia `ok`. O retrato de 29/11 registrou `fora / furo_espelho / ninguem / acoes=[]`. Outra leitura registrou `marcos_acesos=None`, pergunta `52715` viva no C6 e recusa de fechar o chamado por `pergunta_viva_na_competencia_aberta`. Nesse registro, o fechador identificado **recusou** o ato. O estado atual dos três IDs [nao verificado]. `app/docs/RELATO.md:18046` `app/docs/RELATO.md:19819` `app/docs/RELATO.md:19989`

| Passo | Código e efeito |
|---|---|
| A célula acusa | O cartório separa chamados em `VIVOS` dos que têm `fio_vivo`. Em dia de trabalho, `_protesta` mantém o chamado na classificação quando `marcos_acesos` devolve `None`. Essa resposta ocorre, por exemplo, quando falta marco nomeado, tipo ou lâmpada correspondente. Com todos os marcos do dia casados, realizado suficiente e chamado acusador, o supra-juiz dá `COBRANCA_SEM_FURO`. O mapa dá `cobranca_indevida`, e a lavra registra os IDs acusadores. `app/ponto/services/cartorio.py:1419` `app/ponto/services/cartorio.py:1499` `app/ponto/services/lastro.py:153` `app/ponto/supra_juiz.py:476` `app/escala/models.py:1622` `app/ponto/services/cartorio.py:1906` |
| A Folha retém | `cobranca_indevida` integra `VEREDITOS_ACUSAM`. A retenção lê o veredito lavrado e pode publicar `espelho_cobranca_indevida` no dia. `classificar_export` publica `furo_espelho` na linha da pessoa. `app/escala/models.py:1780` `app/folha/export.py:1366` `app/folha/export.py:1404` `app/folha/export.py:1426` `app/folha/export.py:1086` |
| O cartório cala nova cobrança | `_cala_emissao` aceita a simples presença de um chamado vivo no dia. O outro braço é o piso da emissão automática. Os portões de abertura exigem os códigos de furo aplicáveis, além das condições de vínculo, afastamento e marcos. `COBRANCA_SEM_FURO` entra no braço de reconciliação. `app/ponto/services/cartorio.py:1619` `app/ponto/services/cartorio.py:1783` `app/ponto/services/cartorio.py:1803` `app/ponto/services/cartorio.py:1818` `app/ponto/services/cartorio.py:1869` |
| A fábrica pode ficar sem pergunta nova | `motivos_a_perguntar` lê adesão, dia de trabalho, situação, teto, veredito, parcial só lista e identidade já perguntada. `motivos_pela_ata` só oferece motivo para marco faltante e vencido. O escritor é `perguntar_pela_celula`, chamado pelo cartório no `apply_`. O repasse de um chamado existente também passa por `motivo_fora_da_fabrica`. Assim, uma célula acusadora com todos os marcos atendidos pode ter pergunta antiga e lista de motivos novos vazia. `app/chamados/services/fabrica_da_celula.py:35` `app/chamados/services/fabrica_da_celula.py:52` `app/chamados/services/fabrica_da_celula.py:92` `app/chamados/services/fabrica_da_celula.py:139` `app/chamados/services/fabrica_da_celula.py:178` `app/ponto/services/cartorio.py:1058` `app/chamados/services/disputa_emissao.py:761` |
| O juiz da tarefa deixa o dia sem rota | Marco aceso em dia de trabalho encerra o julgamento daquela instância antes de expor sua pergunta. A porta do colaborador exige ação `RESPONDER` e pendência no app. A do admin exige ação alcançável. O residual `cobrar` é excluído. O calendário só oferece Resolver dia para os status previstos no seu predicado. Para `espelho_cobranca_indevida`, o destino depende de o próprio chamado acusador aparecer na fila publicada da tarefa. `app/chamados/services/tarefa_do_dia.py:299` `app/chamados/services/tarefa_do_dia.py:817` `app/chamados/services/tarefa_do_dia.py:832` `app/chamados/services/tarefa_do_dia.py:762` `app/colaboradores/services/calendario.py:94` `app/folha/portas_retencao.py:54` `app/folha/portas_retencao.py:77` `app/folha/portas_retencao.py:112` |
| O leitor declara `ninguem` | `porta_da_tarefa` devolve `None` na ausência conhecida de rota. `_fio_da_porta` lê `nada`, `_grupo` dá D se todos os dias derem `nada`, e `_fio_cru` grava `ninguem`. O mesmo `_fio_cru` também dá `ninguem` para `furo_espelho` sem letra de grupo. `fio_da_linha` lê o gravado ou usa essa regra para o legado, e `dono_da_linha` mostra `sem_acao_disponivel` para o fio `ninguem` com dia passado. `nao_sei` tem grupo e balde próprios. `app/chamados/services/tarefa_do_dia.py:879` `app/folha/fora_da_folha.py:86` `app/folha/fora_da_folha.py:94` `app/folha/retrato_folha.py:214` `app/folha/retrato_folha.py:389` `app/folha/retrato_folha.py:474` `app/folha/retrato_folha.py:526` |

### Caminhos candidatos e como distingui-los

- **Vivo, com `cobrar`, sem ação publicada.** Procurar `36424` em `VIVOS`, `cobrar` no mapa, lâmpadas acesas na tarefa e ausência de rota. O C6 pode considerar `52715` viva enquanto a tarefa deixa de oferecer uma ação para ela. A leitura histórica registrou também que `cobranca_indevida` tirou a pergunta do seletor E2. O teste que usa o literal `246 / 01/11` verifica que `cobrar` sozinho deixa o balde sem ação e que um `decidir` de outro chamado não dá destino causal à cobrança acusadora. `app/docs/RELATO.md:19989` `app/chamados/reconciliador.py:750` `app/chamados/services/tarefa_do_dia.py:305` `app/chamados/services/tarefa_do_dia.py:832` `app/folha/tests/test_e4c_f5_instante_destinos_da_retencao.py:14`
- **Chamado realmente encerrado.** `_gravar_estado` escreve estado, instante, via e trilha. `encerrar` pela via `cascade` e `cancelar` consultam a guarda da pergunta viva. `reconciliar`, via `sistema`, consulta também a premissa e a conversa antes da guarda de reata. A premissa pode liberar por marco aceso, marco inexistente, pai vivo ou cobrança sobrevivente do dia. A trilha e `via_encerramento` distinguem esses atos da via humana e da tranca. Se houve fecho, a recusa de reabertura e a presença de um sucessor separam terminal sem reposição de deduplicação com sobrevivente. `app/chamados/models.py:214` `app/chamados/models.py:306` `app/chamados/catalogo/motor.py:87` `app/chamados/models.py:669` `app/chamados/models.py:692` `app/chamados/models.py:785` `app/chamados/models.py:841` `app/chamados/models.py:1320` `app/chamados/models.py:1386` `app/chamados/models.py:1772`
- **Pergunta carimbada ou disputa fechada.** O E2 carimba `celula_absolveu` a partir de seu seletor e do C6. A resolução por chamado pode carimbar pela via que o fato sustenta, inclusive `completude_turno` ou `chamado_encerrado`. `DisputaSupervisao.fechar` tem vias próprias, e o fecho automático de “nada a perguntar” consulta `pode_fechar`. Comparar via, materialização, validação e C6 distingue carimbo efetivo de pergunta ainda viva. `app/chamados/reconciliador.py:701` `app/chamados/reconciliador.py:750` `app/chamados/juizes.py:1565` `app/chamados/juizes.py:1974` `app/chamados/services/disputa_emissao.py:2247` `app/chamados/models.py:2078` `app/chamados/services/disputa_emissao.py:1290`
- **Canal ausente desde a emissão, ou oculto da fila.** Códigos do cartório, piso, veto de régua ou célula, parcial só lista e motivos da fábrica distinguem a ausência de emissão. `arquivo.silenciar` pode retirar um chamado da fila durante a vigência do silêncio mantendo o estado. A tranca é outra via. O arquivador Q2-JA ainda silencia chamados, e o bloco que fechava disputa por conversa parada foi removido. `app/ponto/services/cartorio.py:417` `app/ponto/services/cartorio.py:1783` `app/ponto/services/furos_vetados.py:30` `app/ponto/marcos.py:122` `app/chamados/services/arquivo.py:141` `app/chamados/services/painel.py:188` `app/chamados/models.py:1789` `app/chamados/management/commands/arquivar_competencia_encerrada.py:61` `app/chamados/management/commands/arquivar_competencia_encerrada.py:275`
- **Retrato gravado ou legado.** Se a linha gravada diz `ninguem` e a leitura atual publica rota, a diferença está entre a lavra e a leitura atual. Uma linha antiga sem `dono` válido também pode ler `ninguem` pela regra do legado. Se a leitura atual retorna `nao_sei`, há desconhecimento identificado pelo juiz. `app/folha/models.py:293` `app/folha/models.py:315` `app/folha/retrato_folha.py:474` `app/folha/retrato_folha.py:1270` `app/chamados/services/tarefa_do_dia.py:879`

## 2. Sonda só leitura

A sonda usa a competência que contém **HOJE** pelo corte de cada empresa. `o66_competencia_corrente` usa o universo do contador instalado, `furo` e `cobrado` nas empresas ativas. `sem_rota` é o numerador do O66, que pode incluir `nao_sei`. O recorte `acusadoras_competencia_aberta` cobre todas as classes de `VEREDITOS_ACUSAM`, inclusive `cobranca_indevida`, e consulta a tranca e o juiz de competência fechada para a célula. `ninguem` conta a ausência conhecida de porta. Cada total e sua distribuição saem da mesma lista de células julgadas, com os pares de IDs no numerador. O contador instalado expõe apenas o agregado da frota, sem parâmetro de empresa. `app/ponto/janelas.py:71` `app/chamados/services/furo_sem_canal.py:41` `app/chamados/services/furo_sem_canal.py:64` `app/chamados/services/furo_sem_canal.py:90` `app/escala/models.py:1780` `app/chamados/juizes.py:2304` `app/folha/export.py:702` `app/folha/fora_da_folha.py:86`

O conteúdo de `r.md` segue nesta resposta. A sessão executa o bloco pelo envelope, que usa `juliani` e monta a árvore de aplicação em leitura. A sonda mantém autocommit porque a decisão de fechamento pode pedir trava se chamada dentro de `atomic`. O ensaio do cartório usa a janela do literal em modo seco e informa os códigos da passada, enquanto a retenção lê a célula lavrada. Execução no banco e números atuais [nao verificado]. `bin/sonda_leitura.sh:232` `app/chamados/models.py:763` `app/ponto/services/cartorio.py:977` `app/ponto/services/cartorio.py:1120` `app/folha/export.py:1426`

```python
from datetime import date
import json
import logging

from django.db import connection
from django.db.models import Q
from django.utils import timezone

from chamados.catalogo.motor import decidir
from chamados.juizes import (
    FIO_SEM_PORTA, alimentar_fila, dia_do_fato, dia_em_competencia_trancada,
    dia_sem_trabalho, fato_do_marco_no_espelho, fio_vivo,
    pergunta_respondida, pergunta_viva,
)
from chamados.models import ChamadoColaborador, DecisaoPergunta, PerguntaDisputa
from chamados.reconciliador import _absolvido_pela_celula, qs_perguntas_absolviveis
from chamados.services.disputa_emissao import motivo_fora_da_fabrica
from chamados.services.fabrica_da_celula import (
    dia_nunca_bateu_sem_adesao, motivos_a_perguntar, motivos_pela_ata,
    vencidos_no_instante,
)
from chamados.services.fio import chamado_que_lista
from chamados.services.furo_sem_canal import VEREDITOS_QUE_COBRAM
from chamados.services.pergunta_no_app import consulta_do_app
from chamados.services.tarefa_do_dia import carga_da_tarefa, porta_da_tarefa, tarefa_do_dia
from colaboradores.models import Colaborador, Empresa
from colaboradores.services.calendario import resolver_dia_oferecido_nas_datas
from core.models import LogAuditoria
from escala.models import CelulaDia
from folha.export import competencia_fechada_para_celula, motivos_retencao_celula
from folha.fora_da_folha import _fio_da_porta
from folha.models import RetratoFolha
from folha.retrato_folha import (
    dono_da_linha, fio_da_linha, linha_do_colab, montar_linhas, portas_da_linha,
)
from ponto.janelas import janela_atual
from ponto.management.commands.detectar_ausencias import Command as Emissor
from ponto.marcos import celula_veta_cobranca
from ponto.services import cartorio, lastro
from ponto.services.furos_vetados import motivo_do_veto, vinculo_do_emissor
from ponto.status_dia import status_do_dia_lavrado
from ponto.supra_juiz import pode_executar_csf

EMPRESAS = (2, 3, 4)
DIA = date(2026, 11, 1)


def emitir(secao, **dados):
    print(json.dumps(dict(secao=secao, **dados), default=str, sort_keys=True))


def instante(valor):
    return timezone.localtime(valor).isoformat() if valor is not None else None


def retrato_resumo(linha, hoje):
    if linha is None:
        return None
    return dict(
        status=linha["status"], motivo=linha.get("motivo"),
        classes=linha.get("motivos_por_dia"), datas=linha.get("datas"),
        fio_gravado=linha.get("dono"), fio=fio_da_linha(linha),
        dono=dono_da_linha(linha, hoje=hoje),
        acoes=[a["acao"] for a in (linha.get("acoes") or ())],
        n_portas=len(portas_da_linha(linha, somente_com_destino=True)),
    )


def caso_literal(agora, hoje):
    col = Colaborador.objects.select_related("empresa").filter(pk=246, empresa_id=2).first()
    if col is None:
        emitir("caso", empresa=2, colaborador=246, data=DIA, encontrado=False)
        return

    emp = col.empresa
    ini, fim = janela_atual(DIA, emp)
    cels = list(CelulaDia.objects.filter(colaborador=col, data__range=(ini, fim)).order_by("data"))
    cel = next((c for c in cels if c.data == DIA), None)
    cel_id = cel.pk if cel else None
    emitir(
        "caso", empresa=emp.pk, colaborador=col.pk, data=DIA, celula=cel_id,
        janela=(ini, fim), trancada=dia_em_competencia_trancada(emp, DIA),
        fontes_fechada=competencia_fechada_para_celula(
            emp.pk, fim.month, fim.year, col.pk, fontes=True,
        ),
    )

    carga = carga_da_tarefa([col], DIA, DIA, agora)
    tarefa = tarefa_do_dia(col, DIA, agora, carga=carga)
    porta = porta_da_tarefa(tarefa)
    status = status_do_dia_lavrado(col, DIA, agora=agora)
    emitir(
        "tarefa", fio=tarefa["fio"], fio_da_porta=_fio_da_porta(porta),
        porta=porta, razao=tarefa["razao"], nao_sei=tarefa["nao_sei"],
        verbos=tarefa["verbos"], instancias=tarefa["instancias"],
        status=status["status"], fonte_status=status["fonte"],
        resolver=resolver_dia_oferecido_nas_datas(col, [DIA], agora=agora, carga=carga)[DIA],
    )

    _, retidos = motivos_retencao_celula(col, ini, fim, hoje=hoje, com_dias=True)
    emitir("retencao_do_dia", dias=[r for r in retidos if r["data"] == DIA])
    foto = RetratoFolha.objects.filter(empresa=emp, mes=fim.month, ano=fim.year).first()
    linhas_atuais = montar_linhas(emp, fim.month, fim.year, agora=agora, hoje=hoje)
    atual = next((l for l in linhas_atuais if l["colab"] == col.pk), None)
    emitir(
        "retrato", id=foto.pk if foto else None,
        lavrado_em=instante(foto.lavrado_em) if foto else None,
        gravado=retrato_resumo(linha_do_colab(foto, col.pk), hoje),
        leitura_atual=retrato_resumo(atual, hoje),
    )

    if cel is not None:
        out = cartorio.contadores()
        cartorio.julgar_colab(
            col, cels, hoje=hoje, agora=agora,
            apply_=False, emissor=Emissor(), out=out, forcar=True,
        )
        vinc = vinculo_do_emissor(col, DIA)
        vencidos = vencidos_no_instante(col, cel, hoje, agora)
        emitir(
            "celula_e_emissao", id=cel.pk, veredito=cel.veredito, via=cel.veredito_via,
            julgada_em=instante(cel.julgada_em), protestos=cel.protestos,
            acusadores=(cel.ata or {}).get("chamados_acusadores", ()),
            cods_dry=(out.get("cods") or {}).get(DIA),
            sem_trabalho=dia_sem_trabalho(cel),
            apagados=lastro.marcos_apagados(cel), pendentes=lastro.marcos_pendentes(cel),
            horizonte=cartorio.emissao_no_horizonte(DIA, emp),
            vinculo=vinc.pk if vinc else None, veto_regua=motivo_do_veto(col, vinc, DIA),
            veto_celula=celula_veta_cobranca(col.pk, DIA),
            parcial_so_lista=cartorio.parcial_so_lista(col.pk, DIA, cel.ata, cel.julgada_em, agora),
            sem_adesao=dia_nunca_bateu_sem_adesao(cel),
            vencidos=sorted(vencidos) if vencidos is not None else None,
            motivos_ata=motivos_pela_ata(col, DIA, vencidos=vencidos),
            motivos_a_perguntar=motivos_a_perguntar(cel, hoje, agora, vencidos=vencidos),
        )

    alvo_p = Q(data_evento=DIA) | Q(pk=52715)
    if cel is not None:
        alvo_p |= Q(celula_id=cel.pk)
    perguntas = list(
        PerguntaDisputa.objects.filter(alvo_p, disputa__colaborador=col)
        .select_related("disputa__colaborador", "celula", "chamado_destino")
        .prefetch_related("decisoes").order_by("pk")
    )
    ids_p = {p.pk for p in perguntas}
    app = consulta_do_app(col, agora=agora)
    absolviveis = set(
        qs_perguntas_absolviveis(col, agora=agora)
        .filter(pk__in=ids_p).values_list("pk", flat=True)
    )
    emitir(
        "perguntas", app={k: [p.pk for p in ps if p.pk in ids_p] for k, ps in app.items()},
        e2_candidatas=sorted(absolviveis),
    )
    for p in perguntas:
        ato = DecisaoPergunta.composta(p, agora=agora)
        emitir(
            "pergunta", id=p.pk, disputa=p.disputa_id, celula=p.celula_id,
            ancora=chamado_que_lista(p), motivo=p.motivo, data=p.data_evento,
            viva_c6=pergunta_viva(p, hoje=hoje, agora=agora),
            fato_no_espelho=fato_do_marco_no_espelho(p),
            respondida=pergunta_respondida(ato), via=ato.via_resolucao,
            validada_em=instante(ato.validada_em), materializada_em=instante(ato.materializada_em),
        )

    for d in {p.disputa_id: p.disputa for p in perguntas}.values():
        emitir("disputa", id=d.pk, fechada_em=instante(d.fechada_em),
               pode_fechar_c7=d.pode_fechar(agora=agora))

    ids_cartorio = {ch.pk for ch in cartorio.chamados_que_falam_de_batida(col).get(DIA.isoformat(), ())}
    ids_ch = ids_cartorio | {36424} | {chamado_que_lista(p) for p in perguntas}
    fila = alimentar_fila([cel_id], agora=agora, colab_ids=[col.pk])
    for ch in ChamadoColaborador.objects.filter(colaborador=col).order_by("pk"):
        dia_forte = dia_do_fato(ch, fortes=True)
        if ch.pk not in ids_ch and dia_forte != DIA and (cel_id is None or ch.celula_id != cel_id):
            continue
        motor = decidir(ch.status_local, "RECONCILIAR")
        vivas, reatas = (
            ch._plano_pergunta_viva(motor.novo_estado, agora=agora)
            if motor.permitido else ([], [])
        )
        decisao = ch._decisao_do_fechamento(registrar=False, agora=agora)
        trilha = LogAuditoria.objects.filter(
            modelo="ChamadoColaborador", objeto_id=ch.pk,
            acao__in=("estado_chamado", "fechamento_recusado", "arquivar_chamado"),
        )
        emitir(
            "chamado", id=ch.pk, celula=ch.celula_id, dia_forte=dia_forte,
            no_cartorio=ch.pk in ids_cartorio, status=ch.status_local, via=ch.via_encerramento,
            resolvido_em=instante(ch.resolvido_em), silenciado_ate=instante(ch.silenciado_ate),
            na_fila=ch.pk in fila["fila_ids"], verbo=fila["verbo"].get(ch.pk),
            fio_vivo=fio_vivo(ch.perguntas_que_resolvem.all(), agora=agora),
            marcos_acesos=lastro.marcos_acesos(ch, cel),
            marcos_inexistentes=lastro.marcos_inexistentes(ch, cel),
            e2_absolvido=_absolvido_pela_celula(ch) is not None,
            fora_da_fabrica=motivo_fora_da_fabrica(ch),
            premissa_regularizada=ch.premissa_regularizada(para="folha"),
            pode_executar_csf=pode_executar_csf(ch),
            motor=dict(permitido=motor.permitido, destino=motor.novo_estado),
            gate_premissa=ch._gate_premissa_do_fechamento(registrar=False),
            vivas_apos_fecho=[p.pk for p in vivas],
   

[truncado em 20000 de 23181 caracteres]

## 05/12 19:13 · sessao a74c5ed55ab1 · ROTA-PISTA-PRIMEIRO · censo · origem=Code

RESUMO: achado 1 | proximo: obter carimbos de aceite e inicio por job e historico de ocupacao para medir a fila | onde: bin/suite.sh:542  
leis lidas: LEI-AKITA 8 e 9 (`CLAUDE.md:29`, `CLAUDE.md:31`), ROTA-PISTA-PRIMEIRO (`app/docs/PROMPTS.md:3425`), DESENHO-SEIS item 2 (`app/docs/PROMPTS.md:3435`) e suite-e-pistas (`.claude/skills/suite-e-pistas/SKILL.md:15`).

**E4B `inteira_c22` e SMOKE `inteira_c30s` foram aceitas na `pista`, com estimativas de 335,5 s e 289,5 s.** Nas consultas de rota das duas, a outra pista (`pista3`) registrou `rodando=2`, `fila=0`, `vagas=2`. A espera de aproximadamente 35 min e a ociosidade da `pista3` durante essa espera ficam **[nao verificado]**. Fonte: `rota_24h_f.txt`, linhas `ROTA ESTIMATIVA` e `ROTA PISTA: host=` de `inteira_c22` às 18:52 e `inteira_c30s` às 18:55 de 05/12.

### Como a rota estima

- `bin/suite.sh` chama `_rota_pista`, que consulta `_rp_estima` na ordem `pista3`, `pista`. Por SSH, `ping` fornece o relógio do host e `estado` fornece os jobs `fim`, `rodando desde` e `na fila`. Se `rodando + fila < 2`, a rota registra vaga imediata e encerra a busca. Nos demais casos, escolhe a menor estimativa elegível. O teto é 1.800 s e pode ser reduzido por `--espera`. `bin/suite.sh:501`, `bin/suite.sh:506`, `bin/suite.sh:514`, `bin/suite.sh:553`, `bin/suite.sh:589`, `bin/suite.sh:595`, `bin/suite.sh:825`.
- `D` é o maior `fim − inicio` válido entre os últimos até cinco IDs `fim` retornados por `estado` **daquele host**. `_rp_estima` chama `espera <id>` para ler os recibos desses IDs e descarta amostras inválidas ou ambíguas. Sem duração positiva, o host fica sem estimativa elegível. `bin/suite.sh:518`, `bin/suite.sh:522`, `bin/suite.sh:529`, `bin/suite.sh:534`, `bin/suite.sh:539`.
- A conta é **`(Σ max(0, D − idade do job rodando) + jobs na fila × D) / 2`**. O job longo entra na contagem de ocupação e contribui pela sua idade. A duração esperada dele vem do mesmo `D` histórico usado para todos. Se o job já rodou por `D` ou mais, contribui **0 s** ao restante mesmo ocupando uma vaga. Na `pista`, o anexo registra `D=286 s` nas duas chamadas da queixa, com restante agregado de `385 s` para E4B e `7 s` para SMOKE. Qual job longo estava em voo e quanto lhe faltava ficam [nao verificado]. `bin/suite.sh:508`, `bin/suite.sh:540`, `bin/suite.sh:546`. `rota_24h_f.txt`, linhas `ROTA ESTIMATIVA: host=pista rodando=` dessas duas inteiras.

### Totais e cobertura

| Medida | Resultado | Fonte |
|---|---:|---|
| Tentativas identificadas como `inteira` pelo caminho do log | **137** | `rota_24h_f.txt`, linhas identificadas na tabela abaixo |
| Destino registrado | **90 `pista3`, 40 `pista`, 5 VM** | `rota_24h_f.txt`, linhas `ROTA PISTA: host=` e `ROTA VM` da tabela |
| Tentativas com destino [nao verificado] | **2** | `rota_24h_f.txt`, `inteira_c7q_abortada` e `inteira_c30r`, só com `ROTA ESTIMATIVA` |
| Aceites em pista com espera real mensurável | **0 de 130** | `rota_24h_f.txt`, linhas `ROTA PISTA: host=` da tabela e ausência de carimbos de aceite e início do mesmo job |
| Soma de minutos reais em fila de pista | **[nao verificado]** | Faltam os horários de aceite e início por job |
| Soma de minutos em que uma inteira aguardava enquanto a outra pista tinha vaga | **[nao verificado]** | Faltam os intervalos de fila e o histórico de ocupação da outra pista durante esses intervalos |
| Inteiras com sobreposição comprovada entre espera real e vaga na outra pista | **[nao verificado]** | As linhas de estimativa registram consultas pontuais anteriores ao aceite. `bin/suite.sh:595`, `bin/suite.sh:637`, `bin/suite.sh:678` |

Nas consultas da própria rota, **27** aceites têm a outra pista em `2/2` e os dois carimbos de `ping` no mesmo minuto. Em **29**, a outra pista estava `2/2` na consulta pareada e a linha `há vaga` do host escolhido veio sem carimbo. Em **5**, os carimbos caem em minutos diferentes. Nos **69** aceites restantes, o estado da outra pista fica [nao verificado]: **64** sem linha própria da outra pista e **5** com `pista fora (estado rc=124)`. Nenhuma consulta pareada de um aceite mostra `há vaga` **na pista que ficou de fora**. Fonte: `rota_24h_f.txt`, linhas `ROTA ESTIMATIVA` dos 130 aceites da tabela. `bin/suite.sh:501`, `bin/suite.sh:514`, `bin/suite.sh:546`, `bin/suite.sh:595`.

**Espera real, por linha da tabela:** [nao verificado] para todo aceite e para as duas tentativas sem destino registrado. Nas linhas `VM`, a espera em fila de pista fica sem aplicação. Para medir `início − aceite`, faltam o **horário de aceite ou entrada em fila** e o **`inicio=` do recibo do mesmo `job=`**. A linha de aceite traz host, ID e SHA. A semântica do prefixo numérico do ID como horário de aceite fica [nao verificado]. `ROTA PISTA: fim` traz status, `Ran … in …` traz duração dos testes e o prefixo do anexo é o `mtime` do arquivo. O código imprime o recibo com `inicio=` em outra linha, fora do recorte fornecido. `bin/suite.sh:375`, `bin/suite.sh:669`, `bin/suite.sh:678`, `bin/suite.sh:788`, `bin/suite.sh:793`, `bin/suite.sh:808`. `rota_24h_f.txt`, linhas `ROTA PISTA` e `Ran`.

### Censo por inteira

Cada linha da tabela localiza a fonte em `rota_24h_f.txt` pelo **`mtime` e caminho** do prefixo do anexo, seguido de `ROTA ESTIMATIVA: host=` e `ROTA PISTA: host=` ou `ROTA VM:`. Os caminhos começam em `logs/` e terminam em `/suite.log`, exceto quando a extensão já aparece. O recorte `recorte_inteira_c8.log` repete o job da inteira de OS6 e fica fora da contagem. `logs/push/0412-1828/push.log` tem `Ran 18924` e `Ran 22`, sem linha de rota. O pre-push da cópia tem caminho próprio pela trava, portanto esse log fica fora do censo de inteiras da rota. `rota_24h_f.txt`, linhas de `recorte_inteira_c8.log` às 19:17 e `push.log` às 20:06 de 04/12. `bin/pre-push.sh:142`, `bin/pre-push.sh:184`, `bin/pre-push.sh:198`.

`0v` = estimativa zero por vaga explícita. `0c` = estimativa calculada em zero com ocupação `2/2`. `Sem vaga` = a outra pista registrou `2/2` e os carimbos de `ping` caem no mesmo minuto. `*` = `2/2` na consulta pareada, coincidência de minuto [nao verificado] porque a linha do host escolhido veio sem carimbo. `†` = `2/2` no minuto indicado, estado no minuto do host escolhido [nao verificado]. `—` = estimativa ausente ou, na coluna da outra pista, sem aplicação para `VM`. `bin/suite.sh:501`, `bin/suite.sh:514`, `bin/suite.sh:540`, `bin/suite.sh:546`, `bin/suite.sh:606`.

| `mtime` dez/2026 | Caminho no anexo | Destino registrado | `pista3` (s) | `pista` (s) | Vaga na outra pista |
|---|---|---|---:|---:|---|
| 04 19:15 | OS6-BOTAO-DO-DIA/inteira_c8 | pista3 | 1165,5 | fora | [nao verificado] |
| 04 19:16 | RAZAO-DA-SOBRA/inteira_c15n | pista3 | 909 | 6106,5 | Sem vaga |
| 04 19:34 | RESOLVER-F1/inteira_c7b | pista3 | 1210,5 | 5615,5 | Sem vaga |
| 04 19:35 | GRADE-FONTE-EM-DADOS/inteira_c14b | pista3 | 909 | fora | [nao verificado] |
| 04 19:37 | DIA-DA-BATIDA-JUIZ-UNICO/inteira_f21 | pista | 1665 | 0v | Sem vaga* |
| 04 19:38 | E4C-F8-FILA-POS-POUSO/inteira_c14 | pista | 1502 | 0v | Sem vaga* | [nao verificado]
| 04 19:41 | SMOKE-CHROMIUM-ENCERRA-0/inteira_c27 | pista3 | 0v | — | [nao verificado] |
| 04 19:57 | OS6-BOTAO-DO-DIA/inteira_c9 | pista3 | 873 | fora | [nao verificado] |
| 04 20:01 | RAMO2-HERANCA-VAO/inteira_pouso | pista3 | 1638,5 | 3238,5 | Sem vaga às 19:35 † |
| 04 20:03 | E4B-SCA-25-COBRANCA-INDEVIDA/inteira_c4o | VM | 1856,5 | 5590,5 | — |
| 04 20:08 | TELA-LINK-CALENDARIO/inteira_c5 | pista3 | 1086,5 | 2692 | Sem vaga às 20:04 † |
| 04 20:17 | GRADE-FONTE-EM-DADOS/inteira_c15 | pista3 | 678,5 | 3386,5 | Sem vaga |
| 04 20:23 | RAMO2-HERANCA-VAO/inteira_pouso2 | pista3 | 0v | — | [nao verificado] |
| 04 20:30 | E4C-F8-FILA-POS-POUSO/inteira_c14b | pista | 1401 | 0v | Sem vaga* | [nao verificado]
| 04 20:38 | E4B-SCA-25-COBRANCA-INDEVIDA/inteira_c4p | pista3 | 1688,5 | 2647 | Sem vaga |
| 04 20:42 | DIA-DA-BATIDA-JUIZ-UNICO/inteira_f23 | pista | 1217,5 | 0v | Sem vaga* |
| 04 20:44 | TELA-LINK-CALENDARIO/inteira_c6 | pista3 | 948,5 | 1908 | Sem vaga às 20:17 † |
| 04 20:53 | SMOKE-CHROMIUM-ENCERRA-0/inteira_c28 | VM | 1856,5 | 3302 | — |
| 04 20:56 | E4B-SCA-25-COBRANCA-INDEVIDA/inteira_c4q | pista | 2047,5 | 1624,5 | Sem vaga |
| 04 20:56 | OS6-BOTAO-DO-DIA/inteira_c10 | pista3 | 1465 | 1519,5 | Sem vaga |
| 04 20:58 | RAZAO-DA-SOBRA/inteira_c16 | VM | 1846 | 3331,5 | — |
| 04 21:03 | DIA-DA-BATIDA-JUIZ-UNICO/inteira_f24 | pista3 | 0v | — | [nao verificado] |
| 04 21:18 | E4B-SCA-25-COBRANCA-INDEVIDA/inteira_c5 | pista | 11,5 | 0v | Sem vaga* |
| 04 21:34 | SMOKE-CHROMIUM-ENCERRA-0/inteira_c28b | pista3 | 840,5 | fora | [nao verificado] |
| 04 21:44 | GRADE-FONTE-EM-DADOS/inteira_c16b | pista | 11,5 | 0v | Sem vaga* |
| 04 21:44 | OS6-BOTAO-DO-DIA/inteira_c11 | pista3 | 97,5 | 525,5 | Sem vaga |
| 04 21:50 | E4C-F8-FILA-POS-POUSO/inteira_c14q | VM | 1945 | 3007,5 | — | [nao verificado]
| 04 21:53 | TELA-LINK-CALENDARIO/inteira_c7 | pista3 | 51 | 637,5 | Sem vaga |
| 04 22:04 | RAZAO-DA-SOBRA/inteira_c21 | pista3 | 0v | — | [nao verificado] |
| 04 22:50 | OS6-BOTAO-DO-DIA/inteira_c11b | pista | 877 | 459 | Sem vaga |
| 04 22:54 | SMOKE-CHROMIUM-ENCERRA-0/inteira_c29 | pista3 | 0v | — | [nao verificado] |
| 04 22:57 | RESOLVER-F1/inteira_c9c | pista3 | 0v | — | [nao verificado] |
| 04 23:28 | RAZAO-DA-SOBRA/inteira_c22 | pista | 21 | 0c | Sem vaga |
| 04 23:33 | SMOKE-CHROMIUM-ENCERRA-0/inteira_c29r | pista3 | 1201,5 | 1255 | Sem vaga |
| 04 23:40 | RAMO2-B-EM-TURNO-QUE-CRUZA/inteira_c4 | pista | 644 | 168 | Sem vaga |
| 04 23:58 | TELA-LINK-CALENDARIO/inteira_c8 | pista3 | 1429,5 | 1992 | Sem vaga às 23:34 † |
| 05 00:11 | RESOLVER-F1/inteira_c9d | pista | 1456 | 1071,5 | Sem vaga |
| 05 00:22 | TELA-LINK-CALENDARIO/inteira_c9 | pista3 | 0v | — | [nao verificado] |
| 05 00:37 | E4C-F8-FILA-POS-POUSO/inteira_c16 | pista | 1594 | 0v | Sem vaga* | [nao verificado]
| 05 00:56 | GRADE-FONTE-EM-DADOS/inteira_c16c | pista | 78 | 0c | Sem vaga |
| 05 01:07 | RAMO2-B-EM-TURNO-QUE-CRUZA/red_c5/inteira.log | pista3 | 0c | 1766 | Sem vaga |
| 05 01:13 | SUITE-POR-IMPACTO/inteira_c7 | pista | 774 | 0v | Sem vaga* | [nao verificado]
| 05 01:17 | UI-RESCISAO/red_c1d/inteira.log | pista3 | 0v | — | [nao verificado] |
| 05 01:27 | RESOLVER-F1/inteira_c12 | pista3 | 0v | — | [nao verificado] |
| 05 01:36 | RAMO2-B-EM-TURNO-QUE-CRUZA/red_c6/inteira.log | pista3 | 0v | — | [nao verificado] |
| 05 02:07 | SUITE-POR-IMPACTO/inteira_c7b | pista3 | 0v | — | [nao verificado] | [nao verificado]
| 05 02:07 | UI-RESCISAO/red_c1e/inteira.log | pista3 | 0v | — | [nao verificado] |
| 05 02:18 | E4B-SCA-25-COBRANCA-INDEVIDA/inteira_c8 | pista | 774 | 0v | Sem vaga* |
| 05 02:21 | CRON-NAO-CABE-SOMBRA-87-MIN/inteira_c3 | pista | 774 | 0v | Sem vaga* |
| 05 02:29 | CRON-15-PRAZO-1212/inteira_c2 | pista3 | 0c | 1748,5 | Sem vaga |
| 05 02:30 | RESOLVER-F1/inteira_c13 | pista3 | 156,5 | 1621,5 | Sem vaga |
| 05 02:56 | E4B-SCA-25-COBRANCA-INDEVIDA/inteira_c9 | pista3 | 0v | — | [nao verificado] |
| 05 03:11 | CRON-15-PRAZO-1212/inteira_c3 | pista | 0c | 0v | Sem vaga* |
| 05 03:11 | UI-RESCISAO/red_c1f/inteira.log | pista3 | 0v | — | [nao verificado] |
| 05 03:32 | SUITE-POR-IMPACTO/inteira_c14 | pista3 | 0v | — | [nao verificado] | [nao verificado]
| 05 03:33 | E4B-SCA-25-COBRANCA-INDEVIDA/inteira_c10 | pista3 | 0v | — | [nao verificado] |
| 05 03:43 | CRON-15-PRAZO-1212/inteira_c3b | pista | 915,5 | 0v | Sem vaga* |
| 05 03:55 | UI-RESCISAO/inteira_c1g | pista3 | 0v | — | [nao verificado] |
| 05 04:12 | SUITE-POR-IMPACTO/inteira_c15b | pista3 | 0v | — | [nao verificado] | [nao verificado]
| 05 04:18 | CRON-15-PRAZO-1212/inteira_c4 | pista3 | 0v | — | [nao verificado] |
| 05 04:44 | CRON-15-PRAZO-1212/inteira_c5 | pista3 | 0v | — | [nao verificado] |
| 05 04:54 | SUITE-POR-IMPACTO/inteira_c16 | pista3 | 0v | — | [nao verificado] | [nao verificado]
| 05 05:02 | UI-RESCISAO/inteira_c1h | pista3 | 0v | — | [nao verificado] |
| 05 05:21 | E4B-SCA-25-COBRANCA-INDEVIDA/inteira_c11b | pista | 732 | 0v | Sem vaga* |
| 05 05:52 | UI-RESCISAO/inteira_c1i | pista3 | 0v | — | [nao verificado] |
| 05 05:54 | E4B-SCA-25-COBRANCA-INDEVIDA/inteira_c11c | pista3 | 0v | — | [nao verificado] |
| 05 06:06 | SUITE-POR-IMPACTO/inteira_c17 | pista | 681 | 0v | Sem vaga* | [nao verificado]
| 05 06:11 | UI-RESCISAO/inteira_c1j | pista3 | 0v | — | [nao verificado] |
| 05 06:57 | UI-RESCISAO/inteira_c1k | pista3 | 0v | — | [nao verificado] |
| 05 07:21 | UI-RESCISAO/inteira_c1l | pista3 | 0v | — | [nao verificado] |
| 05 08:06 | UI-RESCISAO/inteira_c1m | pista3 | 0v | — | [nao verificado] |
| 05 08:11 | SUITE-POR-IMPACTO/inteira_c18 | pista3 | 0v | — | [nao verificado] | [nao verificado]
| 05 08:24 | E4B-SCA-25-COBRANCA-INDEVIDA/inteira_c12c | pista3 | 0v | — | [nao verificado] |
| 05 08:51 | UI-RESCISAO/inteira_c1n | pista3 | 0v | — | [nao verificado] |
| 05 08:56 | SUITE-POR-IMPACTO/inteira_c19 | pista3 | 0v | — | [nao verificado] | [nao verificado]
| 05 09:15 | E4B-SCA-25-COBRANCA-INDEVIDA/inteira_c12e | pista3 | 0v | — | [nao verificado] |
| 05 09:45 | UI-RESCISAO/inteira_c1p | pista3 | 0v | — | [nao verificado] |
| 05 09:59 | SUITE-POR-IMPACTO/inteira_c21 | pista3 | 0v | — | [nao verificado] | [nao verificado]
| 05 10:17 | E4B-SCA-25-COBRANCA-INDEVIDA/inteira_c15 | pista3 | 0v | — | [nao verificado] |
| 05 10:36 | E4B-SCA-25-COBRANCA-INDEVIDA/inteira_c16 | pista3 | 0v | — | [nao verificado] |
| 05 10:52 | SUITE-POR-IMPACTO/inteira_c22 | pista3 | 0v | — | [nao verificado] | [nao verificado]
| 05 11:09 | RAMO2-B-EM-TURNO-QUE-CRUZA/inteira_pouso | pista3 | 0v | — | [nao verificado] |
| 05 11:15 | RESOLVER-F1/inteira_pouso | pista3 | 0v | — | [nao verificado] |
| 05 11:30 | TELA-LINK-CALENDARIO/inteira_pouso | pista3 | 0v | — | [nao verificado] |
| 05 11:33 | E4C-F8-FILA-POS-POUSO/inteira_pouso | pista3 | 0v | — | [nao verificado] | [nao verificado]
| 05 11:36 | CATRACA-SEM-LINHA/inteira_c2b | pista | 800,5 | 0v | Sem vaga* |
| 05 11:50 | UI-RESCISAO/inteira_c1t | pista3 | 0v | — | [nao verificado] |
| 05 11:59 | CRON-NAO-CABE-SOMBRA-87-MIN/inteira_c6 | pista3 | 0v | — | [nao verificado] |
| 05 12:16 | E4C-F8-FILA-POS-POUSO/inteira_c17 | pista | 807 | 0v | Sem vaga* | [nao verificado]
| 05 12:20 | CRON-NAO-CABE-SOMBRA-87-MIN/inteira_c7 | pista3 | 0v | — | [nao verificado] |
| 05 12:52 | CATRACA-SEM-LINHA/inteira_c2c | pista3 | 0v | — | [nao verificado] |
| 05 12:52 | CRON-NAO-CABE-SOMBRA-87-MIN/inteira_c7m | pista3 | 0v | — | [nao verificado] |
| 05 13:08 | GRADE-FONTE-EM-DADOS/inteira_c19r | pista | 996 | 0v | Sem vaga* |
| 05 13:11 | E4B-SCA-25-COBRANCA-INDEVIDA/inteira_c18 | pista | 748 | 0v | Sem vaga* |
| 05 13:14 | DIA-DA-BATIDA-JUIZ-UNICO/inteira_f29 | pista3 | 622,5 | 1716 | Sem vaga |
| 05 13:14 | OS6-BOTAO-DO-DIA/inteira_c12 | pista3 | 365 | 2119 | Sem vaga |
| 05 13:31 | RAZAO-DA-SOBRA/inteira_c25 | pista3 | 1245 | 1642 | Sem vaga |
| 05 13:42 | CATRACA-SEM-LINHA/inteira_c2e | pista3 | 0v | — | [nao verificado] |
| 05 13:42 | UI-RESCISAO/inteira_c1u | pista | 748 | 0v | Sem vaga* |
| 05 13:45 | CRON-NAO-CABE-SOMBRA-87-MIN/inteira_c7n | pista | 1937,5 | 1490 | Sem vaga |
| 05 13:52 | GRADE-FONTE-EM-DADOS/inteira_c19 | pista3 | 1096 | 1350 | Sem vaga |
| 05 14:03 | OS6-BOTAO-DO-DIA/inteira_c13 | pista3 | 1440,5 | 3120 | Sem vaga |
| 05 14:13 | RAZAO-DA-SOBRA/inteira_c26 | pista3 | 1440 | 2593 | Sem vaga às 13:37 † |
| 05 14:16 | E4B-SCA-25-COBRANCA-INDEVIDA/inteira_c19 | pista | 1464,5 | 1030 | Sem vaga |
| 05 14:24 | CRON-NAO-CABE-SOMBRA-87-MIN/inteira_c7o | pista3 | 0v | — | [nao verificado] |
| 05 14:29 | DIA-DA-BATIDA-JUIZ-UNICO/inteira_f30 | VM | 1953,5 | 2420 | — |
| 05 14:30 | CATRACA-SEM-LINHA/inteira_c2f | pista | 483,5 | 0v | Sem vaga* |
| 05 14:35 | OS6-BOTAO-DO-DIA/inteira_c14 | pista3 | 0v | — | [nao verificado] |
| 05 14:44 | GRADE-FONTE-EM-DADOS/inteira_c21 | pista3 | 0v | — | [nao verificado] |
| 05 14:49 | DIA-DA-BATIDA-JUIZ-UNICO/inteira_f31 | pista | 696,5 | 0v | Sem vaga* |
| 05 14:52 | CRON-NAO-CABE-SOMBRA-87-MIN/inteira_c7p | pista3 | 0v | — | [nao verificado] |
| 05 14:59 | E4B-SCA-25-COBRANCA-INDEVIDA/inteira_c20 | pista | 601 | 0v | Sem vaga* |
| 05 15:13 | CRON-NAO-CABE-SOMBRA-87-MIN/inteira_c7q_abortada | [nao verificado] | 0c | — | [nao verificado] |
| 05 15:25 | OS6-BOTAO-DO-DIA/inteira_c15 | pista3 | 0v | — | [nao verificado] |
| 05 15:28 | GRADE-FONTE-EM-DADOS/inteira_c22b | pista3 | 0v | — | [nao verificado] |
| 05 15:43 | CRON-NAO-CABE-SOMBRA-87-MIN/inteira_c7q | pista | 0c | 0v | Sem vaga* |
| 05 16:54 | CRON-NAO-CABE-SOMBRA-87-MIN/inteira_c7r | pista3 | 0v | — | [nao verificado] |
| 05 16:54 | GRADE-FONTE-EM-DADOS/inteira_c22c | pista3 | 0v | — | [nao verificado] |
| 05 17:08 | OS6-BOTAO-DO-DIA/inteira_c16 | pista | 1223 | 0v | Sem vaga* |
| 05 17:17 | DIA-DA-BATIDA-JUIZ-UNICO/inteira_f33 | pista3 | 0v | — | [nao verificado] |
| 05 17:19 | E4B-SCA-25-COBRANCA-INDEVIDA/inteira_c21 | pista | 1379 | 0v | Sem vaga* |
| 05 17:28 | RAZAO-DA-SOBRA/inteira_c30 | pista3 | 0v | — | [nao verificado] |
| 05 17:34 | GRADE-FONTE-EM-DADOS/inteira_c23 | pista3 | 0c | fora | [nao verificado] |
| 05 17:46 | SMOKE-CHROMIUM-ENCERRA-0/inteira_c30r | [nao verificado] | 556 | 302,5 | [nao verificado] |
| 05 17:55 | DIA-DA-BATIDA-JUIZ-UNICO/inteira_f35 | pista3 | 0v | — | [nao verificado] |
| 05 17:56 | CRON-NAO-CABE-SOMBRA-87-MIN/inteira_c7t | pista3 | 0v | — | [nao verificado] |
| 05 18:16 | OS6-BOTAO-DO-DIA/inteira_c18 | pista | 1056 | 108 | Sem vaga |
| 05 18:17 | UI-RESCISAO/inteira_c1w | pista | 814 | 0v | Sem vaga* |
| 05 18:42 | GRADE-FONTE-EM-DADOS/inteira_comboio | pista3 | 0v | — | [nao verificado] |
| 05 18:50 | UI-RESCISAO/inteira_c1x | pista3 | 0v | — | [nao verificado] |
| **05 18:52** | **E4B-SCA-25-COBRANCA-INDEVIDA/inteira_c22** | **pista** | 774 | **335,5** | Sem vaga |
| **05 18:55** | **SMOKE-CHROMIUM-ENCERRA-0/inteira_c30s** | **pista** | 530 | **289,5** | Sem vaga |
| 05 18:57 | GRADE-FONTE-EM-DADOS/inteira_comboio2 | pista | 160 | 0v | Sem vaga* |
| 05 18:57 | RAZAO-DA-SOBRA/inteira_c32 | pista | 160 | 0v | Sem vaga* |
| 05 18:57 | SMOKE-CHROMIUM-ENCERRA-0/inteira_c30t | pista | 160 | 0v | Sem vaga* |
| 05 19:00 | CRON-NAO-CABE-SOMBRA-87-MIN/inteira_c7v | pista3 | 0v | — | [nao verificado] |
| 05 19:00 | E4B-SCA-25-COBRANCA-INDEVIDA/c23_inteira | pista3 | 0v | — | [nao verificado] |

## 05/12 19:10 · sessao 3c8bf2b46711 · - · - · origem=Ronald (tmux)

O histórico do caso literal aponta para chamado vivo sem ação publicada. A célula 136215 de col246 em 01/11 reteve por `espelho_cobranca_indevida`, com o chamado 36424 no verbo `cobrar` e tarefa `ok`. A lavra posteriormente registrou `fora/furo_espelho/dono=ninguem/acoes=[]`. A sonda de então viu o predicado de absolvição barrar o fechamento porque `cobranca_indevida` integra `VEREDITOS_ACUSAM`. O estado atual e o autor de eventual fechamento ainda exigem leitura. `app/docs/RELATO.md:18046`, `app/docs/RELATO.md:19819`, `app/docs/RELATO.md:19247`, `app/chamados/reconciliador.py:1161`, `app/escala/models.py:1780`. [nao verificado]

- **Chamado vivo e sem porta.** O cartório separa o chamado vivo da cobrança com pergunta viva. O primeiro já cala nova emissão. O cartório ignora ressuscitação se faltam perguntas ou se há resposta do colaborador, tenta reconciliar duplicatas e pode pular perguntas por marco aceso ou por C6. A tarefa exclui `cobrar` residual, enquanto `cobrar` do painel pode vir do crédito SQL sem confirmação C6. A tarefa exige `RESPONDER` em pergunta pendente no app, ação administrativa alcançável ou uma rota residual elegível. Sem essas condições, devolve `nada`, gravado como `ninguem`. `app/ponto/services/cartorio.py:1419`, `app/ponto/services/cartorio.py:1698`, `app/ponto/services/cartorio.py:1783`, `app/chamados/models.py:1530`, `app/chamados/services/raiox.py:150`, `app/chamados/services/tarefa_do_dia.py:818`, `app/chamados/services/tarefa_do_dia.py:832`, `app/folha/retrato_folha.py:222`.
- **Chamado encerrado.** `_gravar_estado` escreve o terminal, o instante e a via. `encerrar` e `cancelar` consultam a guarda da pergunta viva. `reconciliar` também consulta a premissa, a conversa e o reatamento. A premissa pode permitir fechamento por marca satisfeita ou inexistente, pai vivo ou sobrevivente C8. A via indica `admin`, `sistema`, `cascade`, `cancelado`, `superado`, `legado` ou `competencia_trancada`. A reemissão pode encontrar o chamado terminal sem renascimento por colaborador inativo, cascata, tranca, veto, premissa regularizada ou transição proibida. Verificar `silenciado_ate` também, pois `arquivo.silenciar` retira a acessibilidade sem terminal. `app/chamados/models.py:214`, `app/chamados/models.py:669`, `app/chamados/models.py:785`, `app/chamados/models.py:841`, `app/chamados/models.py:1072`, `app/chamados/models.py:1386`, `app/chamados/models.py:1772`, `app/chamados/catalogo/motor.py:88`, `app/ponto/management/commands/detectar_ausencias.py:738`, `app/chamados/services/arquivo.py:141`, `app/chamados/services/verbos.py:48`.
- **Nenhum canal nasce.** O cartório emite por `FURO_SEM_COBRANCA`, `FURO_COM_COBRANCA_MORTA`, limbo do dia no teto e `FURO_PARCIAL`, com filtros de piso, desligamento, afastamento, vínculo, horário e parcial só lista. Um código isolado de `COBRANCA_SEM_FURO` ou `COBRANCA_EM_DIA_SEM_TRABALHO` pede reconciliação. A fábrica consulta a ata para marcos apagados e vencidos, com guardas de adesão, trabalho, situação, veredito, parcial e deduplicação. A fábrica via chamado tem guardas próprias de `motivo_fora_da_fabrica` e `dia_na_lista_do_admin`. `app/ponto/services/cartorio.py:1619`, `app/ponto/services/cartorio.py:1783`, `app/ponto/services/cartorio.py:1818`, `app/ponto/services/cartorio.py:1869`, `app/chamados/services/fabrica_da_celula.py:52`, `app/chamados/services/fabrica_da_celula.py:92`, `app/chamados/services/disputa_emissao.py:761`, `app/chamados/services/disputa_emissao.py:930`, `app/chamados/services/disputa_emissao.py:1059`.

Para a sonda, são leitores reais `julgar_celula(apply_=False, forcar=True)`, `_absolvido_pela_celula`, `pode_executar_csf`, `premissa_regularizada(para='folha')`, `perguntas_puladas_na_ressuscitacao`, `recusa_da_reabertura`, `motivos_a_perguntar`, `motivo_fora_da_fabrica`, `dia_na_lista_do_admin`, `fio_vivo`, `consulta_do_app` e `porta_da_tarefa`. `reconciliaria()` é leitura fora de `transaction.atomic`, onde o carregador não trava. Em `julgar_celula`, o recorte unitário pode mudar a leitura de pares que atravessam a meia-noite em comparação ao lote. `app/ponto/services/cartorio.py:977`, `app/ponto/services/cartorio.py:2082`, `app/chamados/reconciliador.py:1161`, `app/ponto/supra_juiz.py:579`, `app/chamados/models.py:686`, `app/chamados/models.py:763`, `app/chamados/models.py:1320`, `app/chamados/models.py:1386`, `app/chamados/models.py:1530`, `app/chamados/services/fabrica_da_celula.py:92`, `app/chamados/services/disputa_emissao.py:761`, `app/chamados/services/disputa_emissao.py:930`, `app/chamados/juizes.py:1675`, `app/chamados/services/pergunta_no_app.py:70`, `app/chamados/services/tarefa_do_dia.py:879`.

O66 canônico cobre `furo` e `cobrado` na competência aberta por empresa ativa e considera ausência de rota, inclusive desconhecimento contado à parte. A classe `cobranca_indevida` pertence à retenção diária da Folha, cuja classe agregada `furo_espelho` vem de `classificar_export`. O contador por empresa pode ler as mesmas autoridades com a seleção explícita de empresas 2, 3 e 4 e relatar, separadamente, uma medida mais ampla dos `VEREDITOS_ACUSAM` para abranger o literal. `app/chamados/services/furo_sem_canal.py:22`, `app/chamados/services/furo_sem_canal.py:41`, `app/chamados/services/furo_sem_canal.py:64`, `app/chamados/services/furo_sem_canal.py:82`, `app/chamados/services/furo_sem_canal.py:96`, `app/folha/export.py:1088`, `app/folha/export.py:1366`, `app/folha/export.py:1426`.

## 05/12 19:10 · sessao 62796f9c5316 · - · - · origem=Ronald (tmux)

O caso histórico está registrado como célula `136215`, veredito `cobranca_indevida`, motivo diário `espelho_cobranca_indevida` e chamado `36424` com verbo residual `cobrar`. A oferta de Resolver dia foi negada com status `ok`. Outra sonda registrou a pergunta `52715` viva pelo C6 e a recusa do fechamento pela guarda de pergunta viva. O retrato da época gravou `furo_espelho`, fio `ninguem` e `acoes=[]`. O estado atual depende da nova sonda. [app/docs/RELATO.md:18046](/home/ronald/codex_ws/ca866df3d025932613eecd0ad814fed28605852d/app/docs/RELATO.md:18046), [app/docs/RELATO.md:19819](/home/ronald/codex_ws/ca866df3d025932613eecd0ad814fed28605852d/app/docs/RELATO.md:19819), [app/docs/RELATO.md:19989](/home/ronald/codex_ws/ca866df3d025932613eecd0ad814fed28605852d/app/docs/RELATO.md:19989)

O contador canônico O66 tem universo `furo`/`cobrado` na janela corrente de empresas ativas. A ausência de rota define seu numerador, que pode incluir `nao_sei`. Para medir por classe com cobertura do literal, a fonte é `dias_que_seguram`, agrupada por `motivo` diário, com a interpretação do fio por `_fio_da_porta`. `nada` é a falta conhecida de porta e `nao_sei` é uma resposta distinta. O relato deve explicitar o universo de cada medida. [app/chamados/services/furo_sem_canal.py:41](/home/ronald/codex_ws/ca866df3d025932613eecd0ad814fed28605852d/app/chamados/services/furo_sem_canal.py:41), [app/chamados/services/furo_sem_canal.py:90](/home/ronald/codex_ws/ca866df3d025932613eecd0ad814fed28605852d/app/chamados/services/furo_sem_canal.py:90), [app/folha/fora_da_folha.py:86](/home/ronald/codex_ws/ca866df3d025932613eecd0ad814fed28605852d/app/folha/fora_da_folha.py:86), [app/folha/fora_da_folha.py:125](/home/ronald/codex_ws/ca866df3d025932613eecd0ad814fed28605852d/app/folha/fora_da_folha.py:125)

O envelope roda `tenant_command shell --schema=juliani`, monta a árvore somente para leitura e usa a credencial `leitor`. As etapas administrativas do envelope escrevem credencial e trilha fora da árvore de aplicação. A sonda em si pode restringir-se às funções de leitura e aos caminhos explicitamente secos. [bin/sonda_leitura.sh:126](/home/ronald/codex_ws/ca866df3d025932613eecd0ad814fed28605852d/bin/sonda_leitura.sh:126), [bin/sonda_leitura.sh:235](/home/ronald/codex_ws/ca866df3d025932613eecd0ad814fed28605852d/bin/sonda_leitura.sh:235), [bin/sonda_leitura.sh:248](/home/ronald/codex_ws/ca866df3d025932613eecd0ad814fed28605852d/bin/sonda_leitura.sh:248), [app/chamados/models.py:686](/home/ronald/codex_ws/ca866df3d025932613eecd0ad814fed28605852d/app/chamados/models.py:686), [app/ponto/services/cartorio.py:2082](/home/ronald/codex_ws/ca866df3d025932613eecd0ad814fed28605852d/app/ponto/services/cartorio.py:2082)

## 05/12 19:10 · sessao a93a05be83c6 · - · - · origem=Ronald (tmux)

O histórico do literal registra célula 136215 em `cobranca_indevida`, chamado 36424 vivo com verbo `cobrar`, dia `ok` e Resolver dia indisponível. A lavra de 29/11 registrou `fora/furo_espelho/dono=ninguem`. A sonda anterior também registrou a pergunta 52715 viva e a recusa do encerramento do chamado. O estado atual depende da nova sonda. [app/docs/RELATO.md:18046] [app/docs/RELATO.md:19819] [app/docs/RELATO.md:19989] [nao verificado]

- A célula continua acusando quando o cartório inclui na lista de protestos um chamado cujo `marcos_acesos` é `None`, e o supra-juiz vê trabalho com todas as células casadas, realizado ≥ previsto e chamado vivo. O cartório grava o ID acusador. A guarda de absolvição recusa um veredito acusador e a guarda de pergunta viva recusa o fechamento terminal sem reancoragem. [app/ponto/services/cartorio.py:1499] [app/ponto/supra_juiz.py:476] [app/escala/models.py:1624] [app/ponto/services/cartorio.py:1909] [app/chamados/reconciliador.py:1161] [app/chamados/models.py:437]
- O emissor de chamados pode calar por vivo no mesmo dia, piso, desligamento, afastamento e falta de marco, entre outras guardas. A fábrica de perguntas responde separadamente por ata, teto, cobertura parcial e deduplicação de identidade. [app/ponto/services/cartorio.py:1783] [app/ponto/services/cartorio.py:1803] [app/ponto/services/cartorio.py:1818] [app/ponto/services/cartorio.py:1869] [app/chamados/services/fabrica_da_celula.py:52] [app/chamados/services/fabrica_da_celula.py:92]
- A tarefa exclui `cobrar` residual. A rota COLAB exige ação de responder vinculada a pergunta pendente no app. A porta ADMIN exige ação alcançável, inclusive Resolver dia quando o calendário oferece. A tarefa sem rota conhecida vira `nada`, o grupo D vira `ninguem`, e o retrato leva esse fio ao balde `sem_acao_disponivel` para dias passados. O teste do caso demonstra ausência de destino causal para a cobrança indevida quando o próprio acusador só tem `cobrar`. [app/chamados/services/tarefa_do_dia.py:818] [app/colaboradores/services/calendario.py:94] [app/chamados/services/tarefa_do_dia.py:879] [app/folha/fora_da_folha.py:86] [app/folha/fora_da_folha.py:94] [app/folha/retrato_folha.py:214] [app/folha/retrato_folha.py:526] [app/folha/tests/test_e4c_f5_instante_destinos_da_retencao.py:14] [nao verificado]
- O contador O66 instalado usa `furo` e `cobrado`, competência corrente de cada empresa ativa e falta de rota inclusive com `nao_sei`. O universo que abrange o literal deve explicitar o recorte mais amplo dos vereditos acusadores e ler `nada` separadamente de `nao_sei`. [app/chamados/services/furo_sem_canal.py:41] [app/chamados/services/furo_sem_canal.py:64] [app/chamados/services/furo_sem_canal.py:90] [app/escala/models.py:1780] [app/folha/fora_da_folha.py:86]

## 05/12 19:06 · sessao 034b2d8664b5 · CRON-NAO-CABE-SOMBRA-87-MIN · construtor · origem=Code

RESUMO: verde 5 | proximo: commit pela porta e verificacao pelo Code | onde: app/core/tests/test_crons_na_documentacao.py:64
leis lidas: L-001 a L-005 (app/docs/LEIS.md:59), L-123 (app/docs/LEIS.md:144), L-126 (app/docs/LEIS.md:147) e RED-CERTO (app/docs/PROMPTS.md:3225)

Corrigi os cinco horários divergentes, incluí os dois disparos semanais e atualizei o fim da segunda faixa para 08:02. Conferi as 58 linhas de horário da consulta contra 72 linhas do render. A conferência incluiu a entrada de domingo, cujo dia vem antes da hora para se adequar ao formato aceito pelo teste existente. [app/docs/CRONS.md:65] [app/docs/CRONS.md:73] [app/docs/CRONS.md:88] [app/config/crons.py:2065] [app/core/tests/test_crons_na_documentacao.py:66] [nao verificado]

O recorte `PYTHONDONTWRITEBYTECODE=1 python3 -m unittest core.tests.test_crons_na_documentacao` reproduziu as cinco falhas antes da edição. Depois, os cinco testes passaram, com `rc=0`. [app/core/tests/test_crons_na_documentacao.py:38] [nao verificado]

Cada mutante restaurou em memória um horário antigo e provocou uma falha no subteste correspondente. Usei 07:48 para `alertar_justificativas_sla`, 07:49 para `alertar_retornos`, 07:50 para `alertar_ferias_vencendo`, 07:51 para `pautas_de_ferias` e 07:53 para `vigiar_familia_ausencia`. [app/core/tests/test_crons_na_documentacao.py:75] [app/docs/CRONS.md:91]

A mensagem com a linha `LEI-AKITA` está pronta para o commit pela porta. [msg_c7w.txt](/home/ronald/wt-codex-cron-nao-cabe-sombra-87-min-173339/app/msg_c7w.txt:1) [bin/codex_pergunta.sh:618] [nao verificado]

## 05/12 19:03 · sessao aabe808c752c · RAZAO-DA-SOBRA · construtor · origem=Code

RESUMO: verde | proximo: Code resolver o caminho da mensagem e certificar a c33 | onde: bin/tests/test_alarme_conta_fato.sh:60  
leis lidas: LEI-AKITA 1, 2, 5, 6, 8, 9 e 10 (`CLAUDE.md:11`), L-105 e L-126 (`app/docs/LEIS.md:131`, `app/docs/LEIS.md:147`).

O selo monta seu próprio estado com `mktemp` e chama o alarme real com `--estado DIRETORIO`. A comparação duplicada em Python saiu do selo. Sem argumento, o alarme continua lendo `/home/ronald/saas-hasner/.esteira` e importando o vigia de `/home/ronald/saas-hasner/app`. Conferi os dois caminhos passados ao Python e redirecionei a leitura para a cópia durante o ensaio local. [Selo](/home/ronald/wt-codex-razao-da-sobra-185748/bin/tests/test_alarme_conta_fato.sh:34) · [Alarme](/home/ronald/wt-codex-razao-da-sobra-185748/bin/alarme_sem_fatia.sh:38)

- **RED na base, código de saída `1`.** Na cópia sem `.esteira/`, o alarme retornou `?` e o selo acusou `o alarme nao devolveu numero`. No ensaio local, redirecionei o caminho absoluto da base em memória. A execução original da c32 registrou a mesma falha. [Registro da c32](/home/ronald/saas-hasner/logs/RAZAO-DA-SOBRA/c32_red/suite.log:2)
- **Verde com o patch, código de saída `0`.** O carimbo `rc=0` de três horas retornou `180`. O carimbo `rc=1` e a reimpressão sem carimbo retornaram `?`. [Asserções](/home/ronald/wt-codex-razao-da-sobra-185748/bin/tests/test_alarme_conta_fato.sh:60) [nao verificado]
- **Mutantes, código de saída `1` em cada ensaio.** Forcei o alarme a devolver `?` sempre, e o selo rejeitou o caso `rc=0`. Em ensaios separados, deixei `rc=1` contar como sucesso e fiz um pacote sem carimbo contar como fatia. Cada alteração derrubou a asserção correspondente. [Filtro do alarme](/home/ronald/wt-codex-razao-da-sobra-185748/bin/alarme_sem_fatia.sh:64) · [Asserções](/home/ronald/wt-codex-razao-da-sobra-185748/bin/tests/test_alarme_conta_fato.sh:60)

A mensagem ficou em `bin/msg_c33.txt`, fora do índice, conforme o brief. A porta encadeada exige `app/msg_c33.txt`, mas o brief da c33 proíbe escrever em `app/`. Esse conflito impede o commit automático nesta configuração. Suíte inteira e certificação pelo Code e pelo Opus [nao verificado]. [Mensagem](/home/ronald/wt-codex-razao-da-sobra-185748/bin/msg_c33.txt:1) · [Brief](/home/ronald/saas-hasner/logs/RAZAO-DA-SOBRA/c33/q.md:8) · [Porta](/home/ronald/wt-codex-razao-da-sobra-185748/bin/codex_pergunta.sh:620)

## 05/12 18:57 · sessao 8f16269456e3 · E4B-SCA-25-COBRANCA-INDEVIDA · construtor · origem=Code

RESUMO: verde 0 | proximo: Code roda a inteira e encaminha ao Opus verificador | onde: app/ponto/services/cartorio.py:1226
leis lidas: LEI-AKITA (CLAUDE.md:8), L-126 (app/docs/LEIS.md:147), RED-CERTO (app/docs/PROMPTS.md:3224), CODEX-FAZ-TUDO-2811-1735 (app/docs/PROMPTS.md:3258), WRAPPER-JA-2811-1840 (app/docs/PROMPTS.md:3265).

```diff
--- a/app/ponto/services/cartorio.py
+++ b/app/ponto/services/cartorio.py
@@ -1225,3 +1225,3 @@
-    def _classificar_com_cadastro(dia, celula, ata, **insumos):
+    def _classificar_com_cadastro(dia, celula, ata, *, cobrancas_vivas, **insumos):
         return classificar_dia(com_insumo_dia_sem_trabalho(dia, trabalha=celula.trabalha, ata=ata), marcos,
-                              **_cadastro(celula.data), **insumos)
+                              cobrancas_vivas=cobrancas_vivas, **_cadastro(celula.data), **insumos)
```

**Origem.** A chamada da linha 1226 nasceu no diff desta obra, no commit `4b785e612`. A `main` já passava `cobrancas_vivas` explicitamente nas duas chamadas diretas, em `main:app/ponto/services/cartorio.py:1302` e `:1509`. A c23 segue a forma dos dois construtores vizinhos, em `app/ponto/management/commands/supra_juiz.py:198` e `app/ponto/management/commands/emitir_furo_retroativo.py:103`. O auxiliar exige e repassa o valor que cada ramo já fornece, `0` em `app/ponto/services/cartorio.py:1324` e `len(_com_fio)` em `:1537`.

**Tripwire.** O teste procura por AST as chamadas `classificar_dia` nos módulos `.py` que importam o juiz de `ponto.supra_juiz`, excluindo testes e migrações. Exige a palavra-chave explícita porque, se o chamador omitir a contagem, o default `0` faz o juiz tratar o dia como sem cobrança viva. `app/ponto/tests/test_tripwire_o261_gate_le_o_fio.py:21`, `:40`, `:45`; `app/ponto/supra_juiz.py:218`, `:329`, `:469`.

**RED e mutante.** Antes da cura, o selo existente falhou com `{'ponto/services/cartorio.py': [1226]}`. Com a cura, os três testes do módulo passaram. O mutante retirou em memória apenas `cobrancas_vivas=cobrancas_vivas` da chamada ao juiz e reproduziu a mesma falha na mesma asserção. Como `django.test` estava indisponível, executei o módulo com `unittest.TestCase` no lugar de `SimpleTestCase`. A execução com Django e a suíte inteira da c23 ficam para o Code [nao verificado]. `app/ponto/tests/test_tripwire_o261_gate_le_o_fio.py:15`, `:61`, `:65`, `:67`, `:77`.

Mensagem de commit preparada em `app/msg_c23.txt:1`, com `LEI-AKITA` em `app/msg_c23.txt:4`.

## 05/12 18:54 · sessao 3e82cfe5b28e · GRADE-FONTE-EM-DADOS · construtor · origem=Code

RESUMO: achado 2 | proximo: colher c26 e rodar selos de host no Code | onde: app/docs/BACKLOG.md:2097  
leis lidas: LEI-AKITA (`CLAUDE.md:8`), L-126 (`app/docs/LEIS.md:147`), CODEX-FAZ-TUDO-2811-1735 e WRAPPER-JA-2811-1840 (`app/docs/PROMPTS.md:3258`, `app/docs/PROMPTS.md:3265`), RED primeiro (`.claude/skills/cura-e-selos/SKILL.md:16`).

Conferi as 65 etiquetas dos quatro inventários e corrigi 37 números de linha. A mensagem para a porta está em [msg_c26.txt](/home/ronald/wt-codex-grade-fonte-em-dados-184800/app/msg_c26.txt:1). `app/folha/tests/_inventario_bateria.py:5`, `app/folha/tests/_inventario_c3_mutantes.py:151`.

**Conferência do laudo.** ESC-04 confirmou `turnos.py:2943`. Para ESC-03, a linha sugerida `alimentacao.py:230` explica o parâmetro `prefixo` de `q_vinculo_cobre_a_data`. A função que escolhe o vínculo do dia começa em `:240`. Para CMP-03, a linha sugerida `fechamento.py:1099` comenta a preservação dos campos de aprovação. O ramo que encaminha o feriado trabalhado para a dobra começa em `:1142`. `app/ponto/turnos.py:2943`, `app/escala/alimentacao.py:227`, `app/escala/alimentacao.py:230`, `app/escala/alimentacao.py:240`, `app/ponto/services/fechamento.py:1099`, `app/ponto/services/fechamento.py:1142`, `app/docs/FILA.md:20`.

| Etiqueta | Sitio | Nascente antiga → nova | Conteúdo da linha nova |
|---|---|---|---|
| ESC-03 | `app/ponto/tests/test_inventario_escala.py:230` | `app/escala/alimentacao.py:228` → `:240` | `def vinculo_do_dia(colaborador_id, data, escalas, celulas=None):` |
| ESC-04 | `app/ponto/tests/test_inventario_escala.py:254` | `app/ponto/turnos.py:2971` → `:2943` | `def dia_das_batidas(colab, ini, fim, *, batida_reapresentada=None):` |
| CMP-03 | `app/folha/tests/test_inventario_competencia.py:223` | `app/ponto/services/fechamento.py:1082` → `:1142` | `if _ft_feriado:` |
| ESC-05 | `app/ponto/tests/test_inventario_escala.py:274` | `app/ponto/motor_calculo_v2.py:1063` → `:1089` | `def calcular_noturnas(self, entrada: datetime.datetime, saida: datetime.datetime,` |
| ESC-06 | `app/ponto/tests/test_inventario_escala.py:296` | `app/ponto/motor_calculo_v2.py:961` → `:1037` | `return bool(self.feriado_em_dobra) and self.eh_feriado(dia)` |
| ESC-08 | `app/ponto/tests/test_inventario_escala.py:330` | `app/ponto/services/dia_pago.py:239` → `:254` | `L['horas_folga_trabalhada'] += (p.minutos_trabalhados or 0) / 60` |
| ESC-10 | `app/ponto/tests/test_inventario_escala.py:390` | `app/ponto/motor_calculo_v2.py:3537` → `:1837` | `'autorizado': (getattr(self, '_he_decisoes', None) or {}).get(dia) == 'autorizado'}` |
| ESC-11 | `app/ponto/tests/test_inventario_escala.py:405` | `app/ponto/motor_calculo_v2.py:3538` → `:3713` | `ultimo.minutos_extra_100 = extra_dia - 120.0` |
| ESC-12 | `app/ponto/tests/test_inventario_escala.py:433` | `app/ponto/services/dia_pago.py:239` → `:254` | `L['horas_folga_trabalhada'] += (p.minutos_trabalhados or 0) / 60` |
| ESC-13 | `app/ponto/tests/test_inventario_escala.py:457` | `app/ponto/services/dia_pago.py:250` → `:267` | `L['horas_extras_100_feriado'] += he_dobra / 60` |
| AUS-01 | `app/ponto/tests/test_inventario_ausencia.py:37` | `app/ponto/motor_calculo_v2.py:3596` → `:3773` | `dsr_ok = not faltas` |
| AUS-02 | `app/ponto/tests/test_inventario_ausencia.py:55` | `app/ponto/services/dia_pago.py:396` → `:431` | `abono[_k] = abono.get(_k, 0.0) + (_pv - _coberto)` |
| AUS-04 | `app/ponto/tests/test_inventario_ausencia.py:92` | `app/ponto/services/dia_pago.py:193` → `:296` | `L['horas_atraso'] += max((m or 0) - usa, 0) / 60` |
| AUS-05 | `app/ponto/tests/test_inventario_ausencia.py:111` | `app/ponto/services/dia_pago.py:346` → `:378` | `detalhe=det, furo_apurado=(None if _furos is None else d in _furos),` |
| AUS-10 | `app/ponto/tests/test_inventario_ausencia.py:231` | `app/ponto/services/dia_pago.py:396` → `:431` | `abono[_k] = abono.get(_k, 0.0) + (_pv - _coberto)` |
| CMP-01 | `app/folha/tests/test_inventario_competencia.py:176` | `app/ponto/janelas.py:15` → `:26` | `corte = max(2, min(28, int(dia_corte)))` |
| CMP-02 | `app/folha/tests/test_inventario_competencia.py:195` | `app/folha/export.py:443` → `:457` | `('hora_extra_feriado_diurna', _fer_diurna),` |
| CMP-04 | `app/folha/tests/test_inventario_competencia.py:255` | `app/ponto/motor_calculo_v2.py:3603` → `:3780` | `resultado.semanas_dsr_ok += 1` |
| CMP-05 | `app/folha/tests/test_inventario_competencia.py:272` | `app/ponto/motor_calculo_v2.py:3811` → `:3925` | `CICLOS_FERIADO_SIMPLES = frozenset({'12x36'})` |
| CMP-07 | `app/folha/tests/test_inventario_competencia.py:301` | `app/ponto/motor_calculo_v2.py:961` → `:987` | `def _dia_do_turno(self, batidas, data_ini, data_fim, tipo_escala, escala_colaborador, colaborador_id, turnos=None):` |
| CMP-08 | `app/folha/tests/test_inventario_competencia.py:309` | `app/ponto/motor_calculo_v2.py:961` → `:987` | `def _dia_do_turno(self, batidas, data_ini, data_fim, tipo_escala, escala_colaborador, colaborador_id, turnos=None):` |
| CMP-09 | `app/folha/tests/test_inventario_competencia.py:318` | `app/ponto/motor_calculo_v2.py:3593` → `:3787` | `dias_trab = len({` |
| CMP-10 | `app/folha/tests/test_inventario_competencia.py:352` | `app/ponto/motor_calculo_v2.py:3593` → `:3787` | `dias_trab = len({` |
| CMP-11 | `app/folha/tests/test_inventario_competencia.py:390` | `app/ponto/motor_calculo_v2.py:3593` → `:3787` | `dias_trab = len({` |
| CMP-12 | `app/folha/tests/test_inventario_competencia.py:430` | `app/folha/export.py:875` → `:974` | `if sai_pela_rescisao(colab, _fim_cj):` |
| CMP-13 | `app/folha/tests/test_inventario_competencia.py:495` | `app/folha/export.py:875` → `:974` | `if sai_pela_rescisao(colab, _fim_cj):` |
| CMP-14 | `app/folha/tests/test_inventario_competencia.py:542` | `app/folha/export.py:875` → `:974` | `if sai_pela_rescisao(colab, _fim_cj):` |
| CMP-14-DSR | `app/folha/tests/test_inventario_competencia.py:562` | `app/ponto/motor_calculo_v2.py:3603` → `:3773` | `dsr_ok = not faltas` |
| FOL-01 | `app/folha/tests/test_inventario_folha.py:134` | `app/folha/export.py:439` → `:419` | `def eventos_do_fechamento(fech, tipo_ciclo=None, feriado_12x36_em_dobra=False):` |
| FOL-02 | `app/folha/tests/test_inventario_folha.py:150` | `app/folha/export.py:441` → `:455` | `('hora_extra_diurna', float(fech.horas_extras_50)),` |
| FOL-03 | `app/folha/tests/test_inventario_folha.py:163` | `app/folha/export.py:446` → `:460` | `('folga_trabalhada_diurna', float(getattr(fech, 'horas_folga_trabalhada', 0) or 0)),` |
| FOL-04 | `app/folha/tests/test_inventario_folha.py:179` | `app/folha/export.py:443` → `:457` | `('hora_extra_feriado_diurna', _fer_diurna),` |
| FOL-06 | `app/folha/tests/test_inventario_folha.py:208` | `app/ponto/motor_calculo_v2.py:3603` → `:3780` | `resultado.semanas_dsr_ok += 1` |
| FOL-08 | `app/folha/tests/test_inventario_folha.py:242` | `app/folha/export.py:752` → `:215` | `def montar_bloco_falta(matricula, comp, datas, cod_sistema, rub_codigo, rub_tipo):` |
| FOL-10 | `app/folha/tests/test_inventario_folha.py:271` | `app/folha/export.py:739` → `:419` | `def eventos_do_fechamento(fech, tipo_ciclo=None, feriado_12x36_em_dobra=False):` |
| FOL-11 | `app/folha/tests/test_inventario_folha.py:294` | `app/ponto/janelas.py:15` → `:26` | `corte = max(2, min(28, int(dia_corte)))` |
| FOL-13 | `app/folha/tests/test_inventario_folha.py:335` | `app/folha/export.py:525` → `:565` | `return ('\r\n'.join(linhas) + '\r\n') if linhas else ''` |

**Achados no BACKLOG.** ESC-09 (`app/ponto/tests/test_inventario_escala.py:354`) e ESC-09-HE50 (`app/ponto/tests/test_inventario_escala.py:385`) apontam para `A4-FILA-TEXTO` em `app/docs/BACKLOG.md:2097`. A entrada `INTERJORNADA-ALERTA`, nomeada pela FILA, está em `app/docs/BACKLOG.md:2118`. `app/docs/FILA.md:23`, `app/docs/FILA.md:41`.

**RED e mutante.** Na base `050071d4f`, os dois selos de host falharam pela linha em branco de ESC-04. Com o patch, os oito casos da classe `Inventario` passaram. O mutante em memória repôs somente `turnos.py:2971` em ESC-04. O censo voltou a falhar na asserção de linha não vazia e o gerador voltou a rejeitar a nascente como inválida. Os selos verificam a presença de conteúdo. A correspondência de cada trecho com o enunciado foi conferida por leitura, conforme a tabela. `app/ponto/tests/test_inventario_escala.py:254`, `app/folha/tests/_inventario_c3_mutantes.py:122`, `bin/gerar_inventario.py:253`, `bin/tests/test_grade_fonte_em_dados.py:733`, `bin/tests/test_grade_fonte_em_dados.py:835`.

Suite inteira e certificação pelo Code e pelo opus final [nao verificado]. [nao verificado]

## 05/12 18:53 · sessao 040105231d6b · RAZAO-DA-SOBRA · leitura · origem=Code

RESUMO: bloqueia 1 | proximo: tornar o selo independente do estado da esteira | onde: bin/tests/test_alarme_conta_fato.sh:37  
leis lidas: L-001 `app/docs/LEIS.md:59`, L-003 `app/docs/LEIS.md:61`, L-105 `app/docs/LEIS.md:131`

**1. O que o selo mede e por que deu `?` na c32.** O selo exige que a primeira linha do alarme tenha `minutos_sem_fatia_fabricada=<número>`. Também procura no código a leitura de `cadeia.done`, o uso do vigia e o filtro `rc=0`. O caso temporário de três horas compara `rc=0` com `rc=1` em Python duplicado dentro do selo. Ele roda depois da chamada real e o cenário de reimpressão só confere o texto de um log simulado. `bin/tests/test_alarme_conta_fato.sh:27–40`, `bin/tests/test_alarme_conta_fato.sh:42–74`

O alarme importa o vigia e procura `.esteira/` sob `/home/ronald/saas-hasner`, caminho absoluto fixo. A bateria monta a candidata em modo somente leitura sobre esse caminho e usa um `/tmp` isolado, onde o vigia procura a trava de uma fatia viva. A cópia c32 examinada não tem `.esteira/`, que é estado de execução ignorado pelo Git. Sem fatia viva nem `cadeia.done` válido, o alarme imprime `?` e retorna `0`. A exigência de um número é que deixa o selo vermelho. `bin/suite_impacto_host.sh:26–54`, `app/core/esteira_vigia.py:690–701`, `.gitignore:56–63`, `bin/alarme_sem_fatia.sh:38–76`, `bin/tests/test_alarme_conta_fato.sh:36–40`

**2. Na main, o mesmo selo fica vermelho nas mesmas condições.** Comparei o diff da c32 contra a base e os arquivos das duas cópias. Selo, alarme, vigia e executor dos selos são idênticos, e a cópia da main também está sem `.esteira/`. O resultado da main é deduzido pela leitura. Execução na main e estado da esteira viva [nao verificado]. No anexo, o mapa ausente ou ilegível seleciona `INTEIRA`, e a falha da bateria encerra a volta antes do Django. `bin/tests/test_alarme_conta_fato.sh:23–40`, `bin/alarme_sem_fatia.sh:38–76`, `bin/suite_impacto_host.sh:36–54`, `red_suite.log:1–5`, `bin/suite_impacto.py:267–284`, `bin/suite.sh:271–277`

**3. A cura é de instrumento.** Mudar `bin/tests/test_alarme_conta_fato.sh` para chamar o alarme real com os dados temporários que o selo já prepara, cobrindo `rc=0`, `rc=1` e ausência de carimbo, com valor numérico ou `?` conforme o caso. Para permitir essa chamada, mudar `bin/alarme_sem_fatia.sh` para aceitar uma raiz de estado explícita, com o caminho operacional atual como padrão. A correção fica em `bin/`. `bin/tests/test_alarme_conta_fato.sh:36–65`, `bin/alarme_sem_fatia.sh:38–76`, `app/docs/LEIS.md:61`, `app/docs/LEIS.md:131`

_10742 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
