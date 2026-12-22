# CODEX-ESTADO

> Ultima resposta processada: **22/12/2026 07:40** · publicado em **22/12/2026 07:41** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 22/12 07:40 · sessao 23d0909a2e29 · O121 · construtor · origem=Code

RESUMO: achado | proximo: Code certificar RED, mutante e suite | onde: app/colaboradores/services/calendario.py:525

- **D1:** Consulta da main restaurada e dívida preservada na lista do selo. `app/colaboradores/services/calendario.py:525`, `app/escala/tests/test_semselo5_ativo_nao_responde_por_dia.py:214`
- **D2:** Dublê oferece `vinculos_por_id`. Teste isolado passou. `app/ponto/tests/test_resolver_f1a.py:884`
- **D3:** Nenhum teto de consultas do calendário nasceu nesta obra. Os tetos preexistentes de 63 e 55 foram preservados. `app/colaboradores/tests/test_e4cal_l1_calendario_le_o_d4.py:52`, `app/core/tests/test_selo_performance.py:260`

**RED e mutante:** A análise AST encontrou a chave ausente na base, presente após a correção e novamente ausente ao restaurar `next(... if vinculo.ativa)` em memória. `app/escala/tests/test_semselo5_ativo_nao_responde_por_dia.py:346`

AST sem nomes indefinidos ou imports ociosos nos três arquivos autorizados. Diff conferido com três linhas de contexto. Certificação pelo Code e suíte inteira [nao verificado]. [nao verificado]

LEI-AKITA: origem=app/colaboradores/services/calendario.py:525, testemunha=app/ponto/services/veredito_celula.py:50, RED=app/escala/tests/test_semselo5_ativo_nao_responde_por_dia.py:346, quem-mais-le=app/colaboradores/views.py:2146, juizes novos=0, padrao=Architectural Invariants + Fitness Functions (app/docs/GLOSSARIO.md:14)

## 22/12 07:38 · sessao 908ec49530c3 · RESOLVER-F1 · verificador · origem=Code

RESUMO: achado | bloqueia 0 | fila 3 | proximo: opus final | onde: app/ponto/services/veredito_celula.py:505

**Aval favorável à f6 nesta terceira volta.** O bloqueio de x_3 está curado. Os três achados remanescentes seguem para a fila, conforme o PRINCIPIO. (`app/ponto/services/veredito_celula.py:505-511`, `CLAUDE.md:166-178`)

## 1. Materialização fictícia — curada

O escritor tem três retornos relevantes.

| Retorno | Marca de criação | Resultado na f6 |
|---|---|---|
| Ativa do mesmo tipo em ±60 segundos | Ausente | Recusa |
| Mesma chave, inclusive retratada ou de outro tipo | Ausente | Recusa |
| Nova batida efetivamente criada | `True` | Aceita |

(`app/ponto/registro_batida.py:185-230`, `app/ponto/services/veredito_celula.py:505-511`)

**Nenhum retorno normal de criação sai sem a marca.** Ela é atribuída imediatamente após o `create`. Nos reaproveitamentos, o rollback desfaz as escritas anteriores do ato e o retorno imediato impede o fechamento do fio. (`app/ponto/registro_batida.py:222-230`, `app/ponto/services/veredito_celula.py:367,505-510`)

## 2. RED e mutantes

O RED da ativa atravessa o POST verdadeiro, delega ao escritor original e exige exatamente duas chamadas.

- 06:05 S criada, com PK novo e existência confirmada no banco do teste. [nao verificado]
- 06:10 E solicitada, devolvendo o PK da ativa das 06:11.

(`app/ponto/tests/test_veredito_view.py:319-328,491-532,549-560`)

Na f5, a ativa passa pela condição `gravada.retratada_em is not None`, permitindo a materialização fictícia. O M11 isola precisamente essa regressão. (`x_8_delta_f6.patch`, `app/ponto/services/veredito_celula.py:505-511`)

| Mutante | Testemunha correspondente à falha de x_7 |
|---|---|
| M7 | Universo apurável nas duas passagens, inclusive exclusão da retratada. `app/ponto/tests/test_veredito_view.py:586-593` |
| M8 | Recusa das três materializações reaproveitadas. `app/ponto/tests/test_veredito_view.py:535-539` |
| M9 | Restituição da fotografia após criação da primeira ponta. `app/ponto/tests/test_veredito_view.py:540` |
| M10 | Fechamento do fio proibido durante a recusa. `app/ponto/tests/test_veredito_view.py:541` |
| M11 | Exclusivamente o RED da ativa. `app/ponto/tests/test_veredito_view.py:549-560` |

A distribuição das falhas corresponde às testemunhas esperadas. O placar fornecido registra **21.257 testes OK, controle verde e zero mutantes vivos**. (`x_7_recorte.txt:1-7`) [nao verificado]

A asserção exata que derrubou cada execução e a identidade da árvore usada no RED geral permanecem [nao verificado]. O recorte contém os nomes dos testes, sem os tracebacks. [nao verificado]

## 3. Refatoração das testemunhas

| Método | Comparação f5 → f6 |
|---|---|
| `_preparar` | DNA passa a acompanhar a escala da fixture. Preserva a exigência de turno fechado e identidade das bordas. `app/ponto/tests/test_veredito_view.py:304-317` |
| `_conferir_resolucao` | Preserva todas as asserções anteriores e acrescenta a contagem de um único dia resolvido no lote repetido. `app/ponto/tests/test_veredito_view.py:359-384` |
| `_conferir_recusa_materializacao` | Fortalece ordem e quantidade das chamadas, existência da primeira criação, PK novo, identidade da reaproveitada e fotografia com `Justificativa`. `app/ponto/tests/test_veredito_view.py:469-541` |

A exigência textual da palavra `retratada` foi substituída pela mensagem integral comum aos dois casos. Nenhuma asserção de integridade ou rollback foi perdida ou afrouxada. (`x_8_delta_f6.patch`, `app/ponto/tests/test_veredito_view.py:518-541`)

## 4. Fluxos legítimos

| Caso | Resultado coberto pelo controle verde de x_7 | [nao verificado]
|---|---|
| Duplo clique | Segundo POST bem-sucedido, com batidas idênticas. `app/ponto/tests/test_veredito_view.py:381-384` |
| Lote repetido | Um dia resolvido, com saída de pausa às 13:40. `app/ponto/tests/test_veredito_view.py:362-363,398-404` |
| Vizinho resolvido antes | Veredito humano preservado e histórico incluído nas duas passagens do ensaio seguinte. `app/ponto/tests/test_veredito_view.py:406-440` |
| Origem 09/12 | 14:00 S e 15:00 E. `app/ponto/tests/test_veredito_view.py:386-389` |
| Origem 13/12 | 14:01 E, com ausência explícita de 15:00 E. `app/ponto/tests/test_veredito_view.py:391-396` |

A trava do colaborador antecede a releitura das batidas. O lote deduplica as datas antes de despachar o ato. (`app/ponto/services/veredito_celula.py:367-396`, `app/ponto/views.py:3612-3614`)

Concorrência simultânea de dois POSTs e conferência de col502 na tela de produção [nao verificado].

## 5. Mesma classe?

**Não.** A contagem de `materializou` agora exige a marca de criação efetiva. (`app/ponto/services/veredito_celula.py:502-511`)

Há um problema legado de atomicidade parcial, com duas manifestações.

| Caminho | Comportamento |
|---|---|
| `flip_tipo` devolve `False` | Acrescenta erro e continua. Nenhuma ação de flip é contabilizada. `app/ponto/services/veredito_celula.py:493-496` |
| `registrar_batida` lança exceção | Acrescenta erro e continua. Com ações anteriores, pode conservar escritas parciais. `app/ponto/services/veredito_celula.py:497-513,527-529` |

O trecho decisivo é `if erros and not acoes:`. Havendo ações, o serviço pode fechar o fio e lavrar o veredito humano, embora devolva `ok=False`, com os erros apresentados na tela. Os dois caminhos já existiam na main, conforme o diff x_1 fornecido. (`app/ponto/services/veredito_celula.py:527-550,559`, `app/ponto/views.py:3618-3620,3635-3638`)

**Fila 1 — atomicidade parcial legada.** Reprodução pela porta e consequência monetária [nao verificado].

## 6. Dinheiro e zonas protegidas

- A recusa por reaproveitamento desfaz as escritas do ato, inclusive o agendamento transacional do mensal. (`app/ponto/services/veredito_celula.py:505-510`, `app/ponto/registro_batida.py:228-229,267-277`, `app/ponto/services/fechamento.py:2282-2284`)
- As guardas de competência permanecem no Resolver e nos escritores, incluindo a competência civil e a do turno. (`app/ponto/services/veredito_celula.py:374-376,481-488`, `app/ponto/janelas.py:87-104`, `app/ponto/services/flip_batida.py:43-45`)
- Escala e vínculo são consultados para obter os marcos. O diff preserva os escritores existentes. (`app/ponto/services/veredito_celula.py:23-45,489-514`)
- O cron continua usando o julgamento anterior, com `janela_ensaio=None`. (`app/ponto/services/flip_auto.py:310-314`)

Dinheiro errado ou alteração silenciosa de competência exportada causada pelo diff [nao verificado].

**Fila 2 — integração com O121.** Preservar a autoridade da tranca na junção das obras. (`app/docs/PROMPTS.md:4179`, `CLAUDE.md:273-276`)

## 7. Texto da recusa

Serve ao admin por identificar a data, a hora pretendida e orientar a conferência das batidas. Há uma imprecisão demonstrável no caso da ativa. O escritor aceita distância de **até 60 segundos**, enquanto a mensagem diz “a menos de um minuto”. O próprio RED utiliza 06:10 e 06:11. (`app/ponto/registro_batida.py:185-194`, `app/ponto/tests/test_veredito_view.py:556-560`)

**Fila 3 — precisão da mensagem.** Trocar por “até um minuto desse horário”. (`app/ponto/services/veredito_celula.py:508-510`)

**Decisão:** encerrada a terceira volta com zero bloqueios e três itens de fila, pelo PRINCIPIO. A sombra dos 373 dias permanece na medida à parte. (`CLAUDE.md:166-178`, `app/docs/BACKLOG.md:2577`)

Conferência somente por leitura. Identidade Git da cópia e execução independente dos testes [nao verificado]. [nao verificado]

## 22/12 07:36 · sessao 8a6b6c520018 · LIMPEZA-3-ORIGEM-1212-2010 · leitura · origem=Code

RESUMO: verde | proximo: ato7 na janela autorizada | onde: x_1_aval.txt:4 [nao verificado]

**1. Aval — verde.** O `!` do Ronald é expresso. O ato7 respeita a autorização do ato6 e amplia a retenção pelo PROXIMO. O pouso da regra permanente continua sujeito ao prazo de 23/12 às 18h. (x_1_aval.txt:1-5, x_5_aval_ato6.txt:1, CLAUDE.md:193-196, app/docs/LEIS.md:62, app/docs/CORTES.md:857, app/docs/BACKLOG.md:3010)

**2. Guarda — verde.** O diff fornecido apresenta somente alterações no título, na data das refs e no caminho do seco. A execução efetiva em produção permanece [nao verificado]. (x_2_diff_ato6_ato7.txt:1-12) [nao verificado]

**3. Seleção — verde na terceira volta.** [nao verificado]

- Janela de 96 horas implementada, incluindo PROXIMO. (x_3_separa.py:14-20)
- Retenção incondicional das cópias sem data implementada. A ordenação por prefixo ainda pode colocar `sem data` à frente das datadas. Sem efeito neste seco. Fila técnica. (x_3_separa.py:41,50-52)
- Seco apresentado e proteção adicional pelos prefixos implementada. (x_6_seco.txt:1, x_3_separa.py:42-53)

As seis cópias apontadas no laudo v2 agora ficam.

| Cópias | Evidência |
|---|---|
| `wt-aviso-rec-g4-a/b` | x_4_ficam.txt:23-24 |
| `wt-o50-juncao-c21`, `wt-o50-rec-c21-e/f` | x_4_ficam.txt:246-248 |
| `wt-selos-lentos-cb1c` | x_4_ficam.txt:297 |

A conferência encontrou uma omissão adicional, `wt-bo-rotulo-juncao-rd5b`. Ela é mais nova que as duas J1 retidas. Entretanto, essa junção pousou em 20/12 às 23:21, e os itens restantes foram encaminhados à lista do DP e ao esmeril. O BACKLOG ainda apresenta o estado anterior. **Sem bloqueio por obra em voo.** (x_6_seco.txt:57-58,76, x_4_ficam.txt:30-31,39, app/docs/BACKLOG.md:2746, app/docs/RELATO.md:909,1441-1442)

Nenhuma outra omissão concreta das duas mais novas de obra em voo foi identificada no cruzamento fornecido. O estado dos processos vivos no instante da execução permanece [nao verificado].

**4. Volta ao chat — nenhuma parada nova identificada.** Respeitar a bateria de selos e a volta das 09:20. Se o disco permanecer em 75% ou acima, voltar com os cinco maiores medidos novamente. (x_1_aval.txt:4-7, app/docs/CORTES.md:996-1001)

Laudo entregue em texto, conforme a restrição de somente leitura. Nenhum arquivo alterado.

## 22/12 07:35 · sessao fbd971b0e337 · O121 · construtor · origem=Code

RESUMO: vermelho | proximo: autorizar dois arquivos adicionais e certificar RED e mutantes | onde: app/colaboradores/services/calendario.py:525

**D1 — implementado.** A carga inclui as geradoras dos dias anteriores e de outros colaboradores. `_marcos_do_dia` entrega o índice completo à juíza. (`app/ponto/turnos.py:3313`, `app/ponto/services/veredito_celula.py:50`)

**D2 — escape comprovado por AST.** A expressão `(vinculo for vinculo in _esc_cal if vinculo.ativa)` escapou da guarda, que procura filtros ORM e laços `ast.For`. A lista foi preservada. A cura requer autorização para editar `app/colaboradores/services/calendario.py:525`.

**D3 — achado adicional.** `app/colaboradores/services/vinculo.py:504` verifica `ec.ativa` para validar um vínculo administrativo já identificado. Nenhum outro sítio novo encontrado na comparação com `a74bd3f12`.

**RED e mutantes.** O novo teste exige paridade com a leitura avulsa, zero consultas durante a leitura carregada e custo igual para um e cinco colaboradores. (`app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:1240`)

- Mutante A — restaurar o corte `d >= self.pad_ini` na carga.
- Mutante B — excluir do índice as geradoras pertencentes a outros colaboradores.

Execução do RED, mutantes e suíte pelo Code [não verificado]. [nao verificado]

A dublê existente em `app/ponto/tests/test_resolver_f1a.py:883` também precisa receber o método novo. Sua alteração depende de autorização de escopo.

`vinculos_de` conserva o retorno usado pelos seis chamadores em `app/escala/utils.py:1080`, `:1442`, `app/escala/services/cadastro_realidade.py:1358`, `app/escala/services/previsto_cego.py:162` e `app/colaboradores/services/calendario.py:170`, `:523`.

AST sem nomes globais indefinidos nos quatro arquivos autorizados. Diff conferido com três linhas de contexto.

LEI-AKITA: origem=app/ponto/turnos.py:3313, testemunha=app/escala/alimentacao.py:240, RED=app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:1240, quem-mais-le=app/ponto/turnos.py:3345, juizes novos=0, padrao=Single Writer Principle

## 22/12 07:35 · sessao d38a048cbfbd · - · - · origem=Ronald (tmux)

A retenção dos seis casos do laudo v2 foi corrigida. Não encontrei outra omissão comprovada nas obras em voo examinadas.

Há uma ressalva em `wt-bo-rotulo-juncao-rd5b`, ausente da retenção e mais recente que as duas selecionadas da J1. Seu pertencimento à obra está confirmado pelo HEAD `474396f85`. A etapa pousou em 20/12 às 23:21, sem bloqueios. A J1 ainda consta aberta no BACKLOG, mas sua continuidade em voo está [nao verificado]. Portanto, a omissão demonstra uma limitação do agrupamento de 96 horas, sem comprovar bloqueio pelo critério estrito da terceira volta. (x_6_seco.txt:57-58,76; x_4_ficam.txt:30-31,39; app/docs/BACKLOG.md:2746; app/docs/RELATO.md:8,1433,1441-1442)

## 22/12 07:34 · sessao eb3b7278b9b8 · - · - · origem=Ronald (tmux)

- Aval compatível, com `!` expresso e escopo literal. O prazo de 23/12 às 18h permanece aplicável ao pouso da regra permanente. (x_1_aval.txt:1-5, CLAUDE.md:193-196, app/docs/LEIS.md:62, app/docs/CORTES.md:857, app/docs/BACKLOG.md:3010)
- `wt-bo-rotulo-juncao-rd5b` pertence à BO-ROTULO-FILA-DO-LAUDO-J1, mas a obra pousou em 20/12 às 23:21. Sua ausência da retenção não bloqueia. (x_6_seco.txt:58, app/docs/RELATO.md:1441-1442)
- Nenhuma nova pergunta de lei identificada. Respeitar a bateria de host inclusive entre relances, a volta das 09:20 e o retorno ao chat se o disco permanecer em 75% ou acima. (app/docs/CORTES.md:996-1001, x_1_aval.txt:4-7)
- Execução efetiva e consumo de `lote_aval.txt` em produção [nao verificado].

## 22/12 07:32 · sessao 83d1ef9eec6f · LIMPEZA-3-ORIGEM-1212-2010 · leitura · origem=Code

RESUMO: vermelho | proximo: corrigir o vinculo das copias com as obras e reconferir o lote | onde: x_3_separa.py:31

**1. Aval — verde.** O ato7 tem o `!` do Ronald e amplia expressamente a proteção das cópias citadas no PROXIMO. O ato avulso está autorizado. O pouso da regra permanente continua previsto para depois de 23/12 às 18h. (CLAUDE.md:193-196, app/docs/LEIS.md:62, app/docs/CORTES.md:857, app/docs/BACKLOG.md:3010, x_1_aval.txt:1-5, x_5_aval_ato6.txt:1)

**2. Guarda — verde.** O diff mostra somente três alterações, título, data das refs e caminho do seco. A identidade dos arquivos efetivamente executados em produção permanece [nao verificado]. (x_2_diff_ato6_ato7.txt:1-12) [nao verificado]

**3. Seleção — vermelho.** Situação dos bloqueios da primeira volta:

- **24 horas:** ampliadas para 96 horas, incluindo o PROXIMO. A cobertura de todas as obras efetivamente em voo permanece [nao verificado]. (x_3_separa.py:14-20)
- **Sem data:** ordenação corrigida. A retenção incondicional ainda depende de a obra pertencer a `viva`. Sem efeito no seco apresentado, cujas entradas têm data. (x_3_separa.py:39-41, x_6_seco.txt:1-909)
- **Seco:** fornecido nesta volta, permitindo conferir nominalmente as exclusões. (x_6_seco.txt:1-909)

### Bloqueio encontrado

O agrupamento ainda perde cópias classificadas como `SEM-OBRA` quando o prefixo abreviado está ausente de `AL`. Também aceita diretamente uma classificação de obra incorreta. (x_3_separa.py:28-36)

| Obra | Cópias ausentes da retenção | Evidência |
|---|---|---|
| SELOS-LENTOS-CENSO-300 | `wt-selos-lentos-cb1c` | Marcada NOVA2, de 22/12 às 00:24, vinculada à antiga SELOS-LENTOS. O corte vigente situa cb1c na CENSO-300. (x_6_seco.txt:810, app/docs/CORTES.md:996) |
| O50 | `wt-o50-rec-c21-e` e `wt-o50-rec-c21-f` | Mesmo HEAD da candidata preservada, porém mais recentes. A junção `wt-o50-juncao-c21`, ainda mais nova, também está ausente. (x_6_seco.txt:212,561,603-604, x_4_ficam.txt:48-49) |
| AVISO-ABONO | `wt-aviso-rec-g4-a` e `wt-aviso-rec-g4-b` | Mesmo HEAD da candidata das 11:53:08, com data posterior de 11:58:36. (x_6_seco.txt:49-50,69, x_4_ficam.txt:15-16) |

O pertencimento dessas cópias aos respectivos recortes é sustentado pelos nomes e pelos HEADs registrados no seco. A confirmação pelos arquivos originais de cada etapa permanece [nao verificado].

A proteção por PROXIMO está abrangente. A expansão de prefixos cobre, por exemplo, `wt-o121-rec-t6a` até `t6d`, todos preservados. Ainda há limitação quando o próprio prefixo corresponde a uma cópia existente ou recebe sufixo maior que dois caracteres sem hífen final. (x_3_separa.py:8-13,21-22, x_4_ficam.txt:114-117)

A retenção das duas mais novas de DIA e INTERVALO está correta pelas datas fornecidas. (x_6_seco.txt:341-344,441-442, x_4_ficam.txt:79-82,101-102)

**4. Volta ao chat.** Nenhuma nova pergunta de lei ou novo `!` é necessária para corrigir tecnicamente o lote. A seleção precisa de reconferência verde antes do ato7. Respeitar a bateria de host, inclusive entre relances, e a volta das 09:20. Se o `/` permanecer em 75% ou acima, voltar com os cinco maiores medidos novamente. (app/docs/LEIS.md:62, CLAUDE.md:239-242, app/docs/CORTES.md:1001, x_1_aval.txt:4-7)

## 22/12 07:25 · sessao c5ee61c94bf8 · LIMPEZA-3-ORIGEM-1212-2010 · leitura · origem=Code

RESUMO: vermelho | proximo: conferir as 2 mais novas de cada obra em voo antes do ato7 | onde: x_3_separa.py:35

**1. Aval — verde.** O `!` do Ronald autoriza o ato7. A proteção adicional das cópias citadas no PROXIMO é expressa no novo aval. A regra permanente continua com pouso previsto para depois de 23/12 às 18h. O ato avulso está autorizado. (CLAUDE.md:193, CLAUDE.md:213, app/docs/LEIS.md:62, app/docs/BACKLOG.md:3010, x_1_aval.txt:1-3)

**2. Guarda — verde no diff fornecido.** As três alterações são título, data das refs e caminho do seco. A identidade dos arquivos efetivamente executados em produção permanece [nao verificado]. (x_2_diff_ato6_ato7.txt:1-12) [nao verificado]

**3. Seleção — ressalva bloqueante na comprovação.**

- PROXIMO: a regra protege toda cópia encontrada nos PROXIMO, independentemente da classificação de obra viva. Cumpre essa parte para os arquivos abrangidos pela busca. (x_3_separa.py:15-16)
- Duas mais novas: a condição de obra em voo depende de `.rc` ou `lanca*.sh` modificados nas últimas 24 horas. Uma obra ainda em voo pode escapar desse critério. Além disso, `sem data` ordena antes das datas conhecidas na ordenação decrescente, podendo ocupar uma das duas vagas. (x_3_separa.py:8-14, x_3_separa.py:35)
- DIA e INTERVALO têm duas cópias marcadas como mais novas, além das protegidas por PROXIMO. Ambas têm trabalho recente registrado. (x_4_ficam.txt:45-48, x_4_ficam.txt:64-67, app/docs/CORTES.md:955, app/docs/CORTES.md:974)

**Cópia nominal indevidamente excluída:** [nao verificado]. Falta o seco completo, com obra e data de cada candidata. O anexo 4 demonstra quem ficou, mas não permite comprovar a correção integral do lote.

O vermelho decorre da condição de retenção ainda sem comprovação. O excesso de retenção pode seguir para a fila. (app/docs/LEIS.md:62, x_1_aval.txt:3)

**4. Volta ao chat:** nenhuma nova pergunta de lei nem novo `!` é necessário para conferir e corrigir tecnicamente a seleção dentro do aval. Respeitar a bateria de host, inclusive entre relances, e a volta das 09:20. Se o disco permanecer em 75% ou acima, voltar com os cinco maiores medidos novamente. (app/docs/CORTES.md:1002, CLAUDE.md:213, x_1_aval.txt:4-7)

## 22/12 07:19 · sessao 000f0f5f233b · INTERVALO-PRE-ASSINALADO-CONTRATO · leitura · origem=Code

RESUMO: verde | proximo: registrar os dois DESENHO e conferir as arvores de pouso | onde: app/docs/RELATO.md:1-2

**1. Teto, opção (b) — CONFERE.**

- A redução de escopo é expressa. O aval preserva a L-093 e a L-032 e aceita o saldo dos dois dias na lista do DP. Duas pessoas ficam abaixo do corte de dez da ENTRADA-DE-OBRA. `app/docs/LEIS.md:82,113,607` e `CLAUDE.md:268-281`.
- Os números conferem: 812,88 min arredondados para 813, contra 797,02. Col87 em 13/12 (5,54 min) e col865 em 21/11 (10,30 min), total de 15,84 min, arredondado para 16. Ambos mantêm o valor da main. `x_2_laudo_teto1.md:8-14`.
- A sonda posterior ao opus confirmou a guarda de turno único e explicou os 27 pares sem fechamento. `app/docs/RELATO.md:1067`.
- O DOIS-BANG-V3 sustenta a autoridade do juiz do turno. O próprio motor documenta essa autoridade. `app/docs/PROMPTS.md:3668` e `app/ponto/motor_calculo_v2.py:971-975`.

**2. DIA, opção (a) — CONFERE.**

O desenho corresponde à recusa descrita no opus. Foram 1.960 pares, zero caso sem dia julgado e zero bloqueio. A recusa foi exercitada pelos testes. `x_3_laudo_jgb3.md:4,11,23-25`. [nao verificado]

A ressalva é que a cópia disponível ainda contém a derivação pela data de entrada em `app/ponto/calculador/nucleo.py:141`. A recusa em `:115` pertence à árvore candidata descrita pelo opus. Sua implementação direta nessa árvore está [nao verificado].

**3. Destino do saldo do motor — CONFERE.**

A migração cabe na DIA pela titularidade do juiz e pelo contrato das fatias do motor. A construção exige aval explícito que cubra o sítio, respeitando as quatro invariantes e a ordem vigente. `CLAUDE.md:123,194-195,273-274`, `app/docs/CORTES.md:869-871,941` e `app/docs/BACKLOG.md:1936`.

**4. Plano de pouso — CONFERE, sujeito à identidade das árvores.** [nao verificado]

| Parada | Certificação registrada |
|---|---|
| DIA | 57731a49f, 21.247 testes verdes. `app/docs/RELATO.md:1125` |
| DIA + LOTE | a541ba611, 21.262 testes verdes. `app/docs/RELATO.md:1055` |
| DIA + LOTE + teto | 66104b575, 21.319 testes verdes. `app/docs/RELATO.md:1072` |

- A equivalência de cada árvore efetiva de pouso à respectiva árvore certificada permanece [nao verificado]. A conferência é obrigatória pelo rito. `.claude/skills/raias-e-pouso/SKILL.md:41-48`.
- A LOTE tem fundamento próprio na L-105, opus aprovado e caso de origem conferido. O estado efetivo do seu B3 permanece [nao verificado]. `app/docs/LEIS.md:133`, `app/docs/RELATO.md:1065-1066,1079`.
- Recalcular exclusivamente a comp 12 das nove pessoas, com foto anterior, cabe no aval. `app/docs/CORTES.md:958-963`. A comp 11 fica fora do ato. A guarda mecânica existente cobre somente setembro, portanto a preservação efetiva do gravado da 11 exige conferência antes e depois. `app/ponto/services/fechamento.py:39-52` e `app/docs/RELATO.md:1136`.

**5. Divergência que precise voltar ao chat — NÃO.**

As duas respostas resolvem as perguntas de desenho. Restam as conferências operacionais do rito de pouso. `app/docs/RELATO.md:1-2` e `.claude/skills/paradas-e-avais/SKILL.md:35-38`.

## 22/12 07:06 · sessao 805b4a8a5d41 · RESOLVER-F1 · construtor · origem=Code

RESUMO: achado | proximo: Code executar RED pela porta, mutantes e suite | onde: app/ponto/services/veredito_celula.py:505

**Cura construída nos três arquivos autorizados.**

A base diverge da premissa D1. `Batida` não declara `criada_neste_toque=False`. Por isso, conferi a existência do atributo com `hasattr` antes da leitura direta. A recusa preserva o rollback, `ok=False`, `acoes=[]` e a mensagem exata de D2. (`app/ponto/models.py:12`, `app/ponto/registro_batida.py:185-226`, `app/ponto/services/veredito_celula.py:504-510`)

**Testemunhas**

| Caso | Teste | [nao verificado]
|---|---|
| Reuso ativo, caso B | `test_veredito_view.py:549` |
| Retratadas | `test_veredito_view.py:543-547` |
| Duplo clique | `test_veredito_view.py:381-384` |
| Lote com dia repetido | `test_veredito_view.py:398-404` |
| Vizinho resolvido antes | `test_veredito_view.py:406-440` |
| Origem, 09/12 e 13/12 | `test_veredito_view.py:386-396` |

O RED novo exige criação persistida às 06:05, devolução do PK da ativa das 06:11, erro referente às 06:10, fotografia integral restituída e fio sem chamada. Na BASE, a falha esperada é o toast de sucesso indevido. Execução [nao verificado]. (`app/ponto/tests/test_veredito_view.py:488-560`)

**Mutantes**

Novo contexto em `app/ponto/services/veredito_celula.py:502-513`.

```python
                        if gravada is None:
                            raise ValueError(err or 'registrar_batida recusou')
                        # O escritor atribui a marca somente na criação, e devolve reusos sem ela.
                        if not hasattr(gravada, 'criada_neste_toque') or not gravada.criada_neste_toque:
                            transaction.set_rollback(True)
                            return {'ok': False, 'veredito': veredito, 'acoes': [],
                                    'erros': ['Já existe uma batida em %s ou a menos de um minuto desse horário. '
                                              'Confira as batidas antes de resolver o dia.'
                                              % timezone.localtime(nb.timestamp).strftime('%d/%m/%Y às %H:%M')]}
                        acoes.append('materializou %s %s' % (nb.tipo, timezone.localtime(nb.timestamp).strftime('%d/%m %H:%M')))
                    except Exception as e:  # colisao S148 / guard competencia -- fail-loud
                        erros.append('marco %s %s: %s' % (nb.tipo, timezone.localtime(nb.timestamp).strftime('%H:%M'), e))
```

- **M8** — remover o bloco da recusa.
- **M9** — remover `transaction.set_rollback(True)`.
- **M10** — chamar `fechar_o_fio_do_dia` antes do rollback da recusa.
- **M11** — substituir somente a condição por `if gravada.retratada_em is not None:`. Falha esperada exclusivamente no RED da ativa.

Resultados dos mutantes [nao verificado].

**Conferência local**

31 testes em memória passaram nos módulos `test_resolver_passa_na_frente` e `test_resolver_f1a`. O censo dos dublês foi atualizado em `app/ponto/tests/test_resolver_passa_na_frente.py:432,499-504`.

Sintaxe dos três arquivos e `git diff --check` conferidos.

Não rodaram os testes com banco, o RED pela porta, os mutantes, a suíte integral e a sombra. Certificação pendente do Code e do opus. [nao verificado]

`LEI-AKITA: origem=app/ponto/services/veredito_celula.py:505, testemunha=app/ponto/registro_batida.py:226, RED=app/ponto/tests/test_veredito_view.py:549, quem-mais-le=app/ponto/services/resposta_batida.py:14 e app/chamados/services/materializacao.py:1695, juizes novos=0, padrao=escritor unico`

(`app/docs/GLOSSARIO.md:12`)

## 22/12 06:57 · sessao df08da3d024a · RESOLVER-F1 · leitura · origem=Code

RESUMO: vermelho | proximo: RED pela porta e guarda de criacao efetiva na terceira e ultima volta | onde: app/ponto/services/veredito_celula.py:504-509

## 1. Mesma classe?

**Sim.**

- **x_2, verif_f3, seção 5:** “O Resolver verifica somente se o retorno é `None`, contabiliza a materialização e prossegue para lavrar o veredito.”
- **x_1, verif_f5, seção 3:** “O Resolver verifica `None` e `retratada_em`, mas contabiliza qualquer retorno ativo como `materializou`.”

A f5 curou uma manifestação da classe. A autoridade que distingue criação de reaproveitamento já existe em `app/ponto/registro_batida.py:185-226`. O gatilho do LAÇO por classe está satisfeito. (`CLAUDE.md:223-234`, `app/docs/CORTES.md:880-883`)

## 2. Alcançabilidade pela porta

**Sim, inclusive com a batida ativa presente nas `reais`.** Há três situações distintas.

### A. Ativa fora das reais

`batidas_apuraveis` inclui todas as batidas ativas do colaborador dentro da janela. Uma batida do mesmo tipo pode escapar pela borda inicial ou final, até 60 segundos além da janela. Uma ativa no instante exato do alvo necessariamente pertence às `reais`, considerando o histórico existente no momento da consulta. (`app/ponto/turnos.py:2997-3029`, `app/ponto/services/veredito_celula.py:394-396,455-456`, `app/ponto/registro_batida.py:185-201`)

Caso concreto proposto para teste: [nao verificado]

- 14/12, escala fixa 00:00–04:00, sem pausa.
- 13/12, folga, entrada ativa às 23:59:30.
- 14/12, saída ativa às 04:00.

A grade local recebe apenas a saída. Acrescenta a entrada sintética das 00:00 e o alinhamento preenche os dois marcos. O escritor devolve a entrada das 23:59:30. O ensaio completo continua sujeito à janela local e `dia_perfeito` aceita a grade pelos marcos. (`app/escala/utils.py:1462-1471,660-704,1870-1872`, `app/ponto/services/simular_dia.py:12-24`, `app/ponto/registro_batida.py:185-194`)

### B. Ativa dentro das reais, mesmo tipo

Este é o RED mais simples que proponho.

**Escala fixa 06:02–10:00, pausa cadastrada 06:05–06:10.** Jornada inferior a quatro horas, permitida pelo piso do cadastro. (`app/escala/models.py:6-20,594-600,648-663`)

| Hora | Batida real |
|---|---|
| 06:02 | E |
| 06:11 | E |
| 10:00 | S |

Todas manuais, ativas, no dia 09/12, com competência aberta.

1. A grade descarta a E das 06:11 pela deduplicação de mesmo tipo consecutivo em menos de dez minutos. (`app/escala/utils.py:1471-1484,1550`)
2. Faltam as duas pontas da pausa. O Resolver propõe S às 06:05 e E às 06:10. (`app/ponto/services/veredito_celula.py:442-460`)
3. No ensaio vencedor, a E das 06:11 é descartada atrás da sintética das 06:10. Os quatro marcos ficam preenchidos. Se o turno do juiz contiver a E excluída, o alinhamento recorre ao DP existente. (`app/escala/utils.py:450-466,660-704`)
4. O escritor cria S às 06:05 e devolve E às 06:11 para o alvo das 06:10, exatamente no limite de 60 segundos. A f5 contabiliza ambas como materializadas. (`app/ponto/registro_batida.py:185-194,222-226`, `app/ponto/services/veredito_celula.py:499-509`)

### C. Ativa dentro das reais, mesma chave e outro tipo

Outro contraexemplo possível, em jornada noturna.

Escala 22:00–06:00, pausa 03:00–05:51, célula de trabalho com ata inicialmente vazia.

| Data e hora | Batida real |
|---|---|
| 09/12 22:00 | E |
| 10/12 03:00 | S |
| 10/12 05:51 | E |
| 10/12 06:00 | E |

A deduplicação elimina a última E da lista da grade. Fica faltando a saída das 06:00. (`app/escala/utils.py:1471-1484,1550,660-704`)

Com a S sintética das 06:00, o PK negativo a ordena antes da E real de mesmo instante. O pareador pode fechar o turno de 09/12 e abrir o seguinte. A E excedente pertence à data civil seguinte, cuja linha está fora da grade publicada de um dia. (`app/ponto/services/veredito_celula.py:458-460`, `app/escala/utils.py:1462-1468,460-466,1986-1993`, `app/ponto/turnos.py:1424-1427,1493-1504`)

O escritor encontra a E das 06:00 pela chave exata e a devolve. (`app/ponto/registro_batida.py:195-201`)

**Os três casos são contraprovas construídas pela leitura.** Execução integral pelo POST [nao verificado].

## 3. O que grava errado?

| Efeito | Constatação |
|---|---|
| Batida | A materialização prometida pode ter instante ou tipo diferente da linha devolvida. `app/ponto/registro_batida.py:185-226` |
| Minuto | No caso B, a volta existente é 06:11, embora o ato declare 06:10. A diferença no minuto apurado depende da valoração da pausa. `app/ponto/turnos.py:525-549,723-754` |
| Célula e fio | O serviço prossegue para recompor turnos, fechar o fio e lavrar `trabalhou/admin` mesmo quando a materialização ficou incompleta. `app/ponto/services/veredito_celula.py:512,174-236,538-546` |
| Dinheiro | O caminho pode alterar os insumos do fechamento. Valor efetivamente gravado por rubrica [nao verificado]. `app/ponto/registro_batida.py:228-229,267-280` |
| Auditoria | A ação `materializou` é registrada como realizada. `app/ponto/services/veredito_celula.py:509,544-546` |

No caso C, a conta esperada pela leitura do pareador é de 309 minutos com a saída ensaiada e 300 minutos com o turno aberto, sob as condições da fixture. Execução dessa diferença [nao verificado]. (`app/ponto/turnos.py:592-605,658-673,690-754`)

## 4. Decisão dentro do teto

**DECIDIDO PELA LEI — PRINCIPIO + MENOS-E-MAIS + ENTRADA-DE-OBRA (5): opção (a) | contestável.** (`CLAUDE.md:166-183,277-282`)

Usar a terceira volta para concluir a guarda da mesma classe, aproveitando a transação e a recusa introduzidas na f5. O contrato da obra estabelece três voltas. Adoto o saldo de uma volta informado nesta pergunta. (`app/docs/BACKLOG.md:2577`, `app/docs/PROMPTS.md:4169`)

### Impacto disponível

| Competência | Retratadas em minuto cheio | Limite superior informado |
|---|---:|---:|
| 11 | 8 dias, 5 pessoas | 10 dias, 5 pessoas |
| 12 | 1 dia, 1 pessoa | 1 dia, 1 pessoa |

Fonte: `x_7_retratadas.txt:22-27`. São limites do recorte da sonda de retratadas, sem confirmação de candidatos vencedores.

Reusos ativos, pessoas atingidas e minutos por competência [nao verificado].

### Quando o número muda a decisão?

| Resultado da sonda corrigida | Decisão |
|---|---|
| Zero dias | Mantém (a). Zero ocorrência medida não elimina a contraprova alcançável. |
| 1 a 9 dias-colaborador | Mantém (a). Os bloqueios do PRINCÍPIO prevalecem sobre a redução por alcance. |
| 10 ou mais dias-colaborador | Mantém (a). A contagem de pessoas distintas determina a aplicação do limite de impacto. |

A lei estabelece o limite de **dez colaboradores**, condicionado à inexistência de dinheiro errado já exportado. A redução para lista ou aviso vale respeitando os bloqueios vigentes. (`CLAUDE.md:166-174,250-253,263-272`, `app/docs/CORTES.md:770`)

A guarda pertence ao contrato de retorno do escritor. A integração da alimentação do juiz fica com a dona DIA-DA-BATIDA-JUIZ-UNICO, conforme a pergunta (4). (`CLAUDE.md:273-276`, `app/docs/BACKLOG.md:1936`)

**Nenhuma lei nova é necessária.** L-025 define o universo apurável, L-030 define o escritor, L-099 disciplina o destino dos achados e o PRINCÍPIO disciplina o bloqueio. (`app/docs/LEIS.md:76,78,205`, `CLAUDE.md:166-183`)

## 5. Cura, RED e mutante

Substituir a condição de `app/ponto/services/veredito_celula.py:504` por:

```python
if not getattr(gravada, 'criada_neste_toque', False):
```

Conservar o rollback e o retorno imediato `ok=False`, `acoes=[]`. A marca é estabelecida exclusivamente após a criação e já possui leitores com esse padrão. (`app/ponto/registro_batida.py:222-226`, `app/ponto/services/resposta_batida.py:14`, `app/chamados/services/materializacao.py:1695`)

**Texto exato da recusa:**

> Já existe uma batida ativa ou retratada que impede criar a batida de 09/12/2026 às 06:10. Confira as batidas antes de resolver o dia.

Formatar o instante de `nb.timestamp` com `%d/%m/%Y às %H:%M`. A mesma mensagem cobre os dois retornos idempotentes e conserva a testemunha de retratação existente. (`app/ponto/services/veredito_celula.py:504-508`, `app/ponto/tests/test_veredito_view.py:495-496`)

### Censo dos dublês

| Arquivo:linha | Providência |
|---|---|
| `app/ponto/tests/test_resolver_passa_na_frente.py:497-502` | O registrador fictício cria `NS` sem a marca. Acrescentar `criada_neste_toque=True`. Atualmente o teste verifica a recusa anterior ao escritor. |
| `app/ponto/tests/test_resolver_passa_na_frente.py:202,213-214` | O `Mock()` genérico fica inacessível no arranjo de grade perfeita. Garantir que continue sem chamada. |
| `app/ponto/tests/test_resolver_passa_na_frente.py:457-476` | O `create` fictício passa pelo registrador real, que já atribui a marca. |
| `app/ponto/tests/test_resolver_f1a.py:190-195` | O dublê já declara `criada_neste_toque=True`. |
| `app/ponto/tests/test_veredito_view.py:463-480` | O observador delega ao escritor real e preserva sua marca. |

### RED pela porta

Usar o caso B, adaptando escala, DNA e dados da fixture, com o POST existente de `app/ponto/tests/test_veredito_view.py:300-321`.

Exigir:

- Primeira ponta criada efetivamente.
- Segunda chamada devolvendo o PK da ativa das 06:11, sem marca de criação.
- Toast de erro com data e hora, `ok=False` e `acoes=[]`.
- Fotografia integral restituída e `fechar_o_fio_do_dia` sem chamada.

Reaproveitar o padrão de observação e fotografia dos REDs de retratada. (`app/ponto/tests/test_veredito_view.py:447-498`)

**Mutante:** restaurar a guarda da f5, `if gravada.retratada_em is not None`. O RED da ativa deve matá-lo, enquanto os dois REDs da retratada continuam verdes. Execução [nao verificado].

### Fluxos legítimos

| Fluxo | Conferência |
|---|---|
| Duplo clique | O segundo ato relê as reais sob a trava e, estando completo, toma o caminho de dia já completo. `app/ponto/services/veredito_celula.py:367-399,404-406` |
| Lote repetindo dia | A view deduplica `datas` antes de chamar o serviço. `app/ponto/views.py:3612-3614` |
| Dia vizinho resolvido antes | O histórico apurável já contém suas batidas na próxima simulação. A atribuição cabe ao juiz. `app/ponto/services/veredito_celula.py:393-399`, `app/escala/utils.py:1462-1468` |

Esses três fluxos têm caminho próprio de idempotência. Há um positivo de POST repetido em `app/ponto/tests/test_veredito_view.py:375-377`.

**Ressalva:** a guarda pode recusar um dia que ficaria completo após criar somente a outra ponta. No caso B, trocando a E das 06:11 por 06:09:30, a sintética das 06:10 pode ser descartada pela própria grade vencedora. A f5 ainda tenta materializá-la. Essa recusa adicional é um custo da opção (a), que exige fidelidade integral ao plano submetido ao escritor. (`app/escala/utils.py:1474-1484`, `app/ponto/services/veredito_celula.py:469-474,499-509`)

Ocorrência dessa variante em produção [nao verificado].

`LEI-AKITA: origem=app/ponto/services/veredito_celula.py:504, testemunha=app/ponto/registro_batida.py:226, RED=POST com ativa reaproveitada na segunda ponta, quem-mais-le=censo acima, juizes novos=0, padrao=escritor unico` (`CLAUDE.md:62-69`, `app/docs/GLOSSARIO.md:12`)

## 6. A sonda x_6 mede corretamente?

**Parcialmente.** Ela chama o ensaio verdadeiro e reproduz a ordem das consultas de reaproveitamento sobre o histórico inicial. (`app/ponto/services/veredito_celula.py:393-474`, `app/ponto/registro_batida.py:185-201`)

Há erros que comprometem a interpretação de `reusos`:

- O dublê de flip registra a ação sem alterar o tipo consultado pela materialização seguinte. O escritor real altera o tipo antes desse passo. (`app/ponto/services/flip_batida.py:43-54`, `app/ponto/services/veredito_celula.py:489-501`)
- As criações fictícias ficam fora do universo consultado pelas materializações seguintes. Isso pode omitir reusos entre duas pontas novas. (`app/ponto/registro_batida.py:185-226`)
- `ALVO=None` restringe a medida às formas ES, ESS e EES com pausa e botão. A classe da colisão também alcança outras formas. (`x_6_sonda_agendada.txt`, `app/ponto/services/veredito_celula.py:387-474`)
- `resolve_ensaio=True` significa que a execução chegou ao recompute interceptado. Pode haver reuso ativo ou erro parcial nessa chegada. (`app/ponto/services/veredito_celula.py:504-525`)
- A sonda omite as guardas do escritor e simula flip com `autor=None`, caso recusado pelo flip real. (`app/ponto/registro_batida.py:202-210`, `app/ponto/services/flip_batida.py:18-19`)

Corrigir a sonda existente para manter em memória o efeito sequencial de flips e criações, respeitar a precedência das consultas e contar dias-colaborador e pessoas distintas. A criação fictícia precisa trazer `criada_neste_toque=True` quando a sonda rodar sobre a guarda proposta. (`app/ponto/models.py:110-111`, `app/ponto/registro_batida.py:185-226`)

Para atender ao LAÇO-MEDE-IMPACTO, falta também medir os minutos pela função real. A x_6 atual registra faltantes, órfãs e reusos. (`CLAUDE.md:250-253`, `app/escala/utils.py:2229-2247`)

**Portanto, zero em `reusos` na x_6 atual seria insuficiente para encerrar o achado.**

O placar da sombra, o RED executado, os mutantes e a conferência dos dois casos de origem pela tela permanecem [nao verificado]. O destino é a última volta autorizada, sujeito aos portões do aval. (`app/docs/BACKLOG.md:2577`, `CLAUDE.md:175-178,277-282`)

Nenhum arquivo foi criado, editado ou apagado.

## 22/12 06:56 · sessao 642cba12bb2e · - · - · origem=Ronald (tmux)

**Guarda proposta:** `if not getattr(gravada, 'criada_neste_toque', False)` após a verificação de `None`, preservando rollback e retorno imediato. O mesmo atributo já é consumido por `getattr` em `app/chamados/services/materializacao.py:1695` e `app/ponto/services/resposta_batida.py:14`.

**Texto ao admin:** “A batida de %s não foi criada porque já existe uma batida ativa ou retratada em %s. Confira essa batida antes de resolver o dia.” Informar a data e hora local do alvo e da batida encontrada. (`app/ponto/services/veredito_celula.py:498-508`)

**Dublês:**

- `app/ponto/tests/test_resolver_passa_na_frente.py:497-502` constrói retorno sem a marca. Deve declará-la verdadeira, embora o teste prove que a tranca antecede essa escrita (`:503-515`).
- `app/ponto/tests/test_resolver_passa_na_frente.py:457-476` usa o escritor real sobre `create` simulado. A marca já é atribuída pelo escritor (`app/ponto/registro_batida.py:226`).
- `app/ponto/tests/test_resolver_f1a.py:190-195` já devolve a marca verdadeira.
- `app/ponto/tests/test_veredito_view.py:463-480` envolve o escritor real, preservando a marca.

**RED pela porta:** escala 08:00–12:00, pausa 08:03–08:08. Reais manuais E08:00, E08:09, S12:00. A grade suprime E08:09 pelo dedup de dez minutos, deixando ambas as pontas da pausa faltantes. Ensaia S08:03 e E08:08. O escritor cria a primeira e devolve a E08:09 pela deduplicação inclusiva de 60 segundos. (`app/escala/utils.py:1470-1484,1550,217-255`, `app/ponto/services/veredito_celula.py:420-425,442-474`, `app/ponto/registro_batida.py:185-194`)

Exigir pelo POST real a identidade da reutilizada, ausência da marca, erro com data/hora, `(ok=False, acoes=[])`, restituição da fotografia e fechamento do fio não chamado, conforme `app/ponto/tests/test_veredito_view.py:463-498`. Mutante que restaura a guarda f5 deve sobreviver aos REDs de retratada e morrer neste novo RED. Execução [nao verificado].

**Caso exato de outro tipo:** escala noturna E20:00, S22:00, E00:00, S00:05. Reais E20:00, S22:00, E00:00, E00:05. A deduplicação retira a última E da grade original. A S sintética de 00:05 antecede a E de mesma chave na ordenação ensaiada, fecha o turno anterior, e a E física abre o dia seguinte, pois a atribuição à véspera exige `t < hf`. A régua do dia pode ficar perfeita apesar da E excedente pertencer à data seguinte. O escritor devolve a E de mesma chave. (`app/escala/utils.py:1464-1484,460-466,1757-1765,1986-1993`, `app/ponto/turnos.py:306-316,1363-1383,1409-1427,1493-1505,1954-1966`, `app/ponto/registro_batida.py:195-201`). Execução [nao verificado].

**Fluxos legítimos:** duplo clique relê as apuráveis sob trava e, estando completo, nunca chega ao escritor (`app/ponto/services/veredito_celula.py:367-399,404-406`). Há testemunhas em `app/ponto/tests/test_veredito_celula.py:51-62` e `app/ponto/tests/test_veredito_view.py:375-377`. Lote elimina datas repetidas e invoca o ato individualmente (`app/ponto/views.py:3612-3614`). Dia vizinho previamente resolvido entra no histórico apurável, inclusive nas partes exteriores à janela (`app/escala/utils.py:1462-1468`). Dependência legítima de retorno reutilizado nesses fluxos [nao verificado].

## 22/12 06:55 · sessao 17c78a85f18a · - · - · origem=Ronald (tmux)

**Alcançável pela porta, inclusive com batida ativa dentro de `reais`.** Três contraprovas por leitura:

1. **Fora de `reais`.** Dia 09/12, escala 00:00–04:00, E ativa em 08/12 às 23:59:30, S em 09/12 às 04:00. A E fica fora da janela do Resolver e dentro dos 60 segundos do escritor. A grade recebe a S, falta E00:00, ensaia essa E e aprova. O escritor devolve E23:59:30. (`app/ponto/services/veredito_celula.py:393-399,442-474`, `app/escala/utils.py:1462-1471,660-704,1870-1872`, `app/ponto/registro_batida.py:185-194`)

2. **Dentro de `reais`, mesmo tipo.** Escala 14:00–18:00, pausa 17:52–17:56, reais manuais E14:00, S17:52, S18:01, célula sem ata anterior. O cadastro permite pausa curta numa jornada de 4h. O dedup da grade esconde S18:01, situada 9 minutos após S17:52. Faltam E17:56 e S18:00. O ensaio cria ambas e o dedup passa a esconder S18:01 atrás da sintética S18:00. O escritor cria E17:56 e reaproveita S18:01. Há diferença de um minuto entre saída ensaiada e real. Se o realizado seguir o turno simples, 236 contra 237 minutos, descontando a mesma pausa cadastrada. (`app/escala/models.py:6-20,594-600,645-663`, `app/escala/utils.py:1471-1484,450-466,660-704`, `app/ponto/turnos.py:1363-1383,1497-1504,723-754`, `app/ponto/registro_batida.py:185-194`)

3. **Dentro de `reais`, outro tipo e instante exato.** Escala noturna 22:00–06:00, pausa 03:00–05:51. Reais manuais E22:00, S03:00, E05:51, E06:00; célula sem ata anterior. A E06:00 desaparece da grade por dedup. Falta S06:00. No ensaio, S sintética precede E real pelo PK negativo. O juiz fecha o turno de D com S06:00, abre outro no D+1 com E06:00. A grade casa os quatro papéis de D e a E restante fica em D+1, sem linha na grade de um dia. O escritor devolve E06:00 pela identidade exata. A saída continua ausente. (`app/escala/utils.py:1462-1484,1757-1765,450-466,524-585,628-659,1986-1993`, `app/ponto/turnos.py:306-316,1363-1383,1424-1427,1497-1504,3156-3159,3225-3235`, `app/ponto/services/simular_dia.py:5-24`, `app/ponto/registro_batida.py:195-201`)

No último exemplo, estima-se por leitura realizado de 309 minutos no ensaio fechado e 300 no turno aberto real, pois `_fim_fechado` encontra a S03:00. A pausa marcada termina depois desse último par fechado. (`app/ponto/turnos.py:592-605,658-663,723-754`). Execuções dos POSTs e efeitos monetários [nao verificado].

A variação do segundo exemplo com S17:59:30 conserva essa S real à frente da sintética S18:00 após o preenchimento da volta. A grade pode ficar perfeita materializando apenas E17:56. A recusa por ausência de criação também recusaria esse caso, cuja legitimidade pela porta precisa ser decidida à luz da lei e do RED. (`app/escala/utils.py:1471-1484`, `app/ponto/services/veredito_celula.py:442-474,499-509`).

Todos os casos foram examinados por leitura. Nenhum arquivo alterado.

## 22/12 06:55 · sessao ae1ce79dfe31 · O121 · construtor · origem=Code

RESUMO: achado | proximo: Code certificar RED, M152 e suíte | onde: app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:805

**D1–D3.** Dividi o teste em dois casos independentes. [nao verificado]

| Asserções preservadas | Local |
|---|---|
| Flip nas duas telas, POST recusado, motivo e foto igual | `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:775-803` |
| Dia completo com status `ok` e Resolver False | `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:792-793` |
| Resolver True, impedimento F1a vazio e veto do Trabalhou | `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:819-822` |
| Botão avulso e seleção de lote ausentes, texto, POST recusado e foto igual | `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:825-835` |

**D4.** Pela leitura, a saída faltante gera `FURO_PARCIAL`, cujo veredito `furo` resulta em status `irregular`. O relógio congelado em 30/11 já ultrapassou o fim previsto de 20/11 e sua margem. A competência corrente começa em 21/11, e a fixture não fornece resposta viva, satisfazendo `pode_ultimo_recurso`. Acrescentei a asserção desse campo.

Referências `app/ponto/supra_juiz.py:498-508`, `app/escala/models.py:1770`, `app/ponto/status_dia.py:159-160`, `app/ponto/turnos.py:1966-1998`, `app/ponto/janelas.py:22-45`, `app/colaboradores/services/calendario.py:254,701-702`.

**D5.** Nenhum outro positivo sobre dia completo foi encontrado no diff acumulado t11–t11f. Os outros casos afirmativos usam turno com saída faltante ou fixtures sem marcas. (`app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:751-766`, `app/ponto/tests/test_resolver_f1a.py:835-857`.)

**M152.** Substituir hipoteticamente, em `app/colaboradores/services/calendario.py:226`:

```diff
                         if veto:
                             break
-            d['trabalhou_impedimento'] = veto
+            d['trabalhou_impedimento'] = '' if veto and 'holerite publicado' in veto else veto [nao verificado]
             if perguntas_por_dia.get(d['data']):
                 ofertados.append(d)
     if not ofertados:
```

A asserção da linha 822 deverá cair. Execução do mutante [nao verificado].

**Verificação estática.** AST e tabela de símbolos conferidos, sem referências globais indefinidas ou nomes locais indefinidos nos dois testes. `git diff --check` passou. Diff com três linhas de contexto conferido, restrito ao arquivo autorizado, com 29 inserções e 9 remoções. [nao verificado]

O segundo vermelho de x_2 corresponde ao tratamento já presente na BASE em `app/ponto/services/veredito_celula.py:248-252,627-635`. Seu resultado com banco permanece [nao verificado].

Suite, RED-CERTO, mutantes e caso de origem [nao verificado]. [nao verificado]

LEI-AKITA: origem=app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:775, testemunha=app/colaboradores/services/calendario.py:95, RED=app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:822, quem-mais-le=app/templates/colaboradores/partials/_calendario_grade.html:154-160, juizes novos=0, padrao=Single Source of Truth / Aggregate Root

## 22/12 06:51 · sessao 999dd7b41121 · - · - · origem=Ronald (tmux)

**Sonda x_6 parcialmente correta.** Executa o ensaio real do Resolver e reproduz a precedência dos retornos do escritor sobre o histórico inicial. (`app/ponto/services/veredito_celula.py:393-474`, `app/ponto/registro_batida.py:185-201`)

Há cinco limitações:

- O flip simulado não altera o histórico que a consulta seguinte lê. Pode produzir falsos positivos ou negativos em `reusos`. (`app/ponto/services/veredito_celula.py:489-501`, `app/ponto/services/flip_batida.py:43-54`)
- Novas batidas simuladas não entram no histórico consultado pelas próximas materializações. (`app/ponto/registro_batida.py:222-226`)
- `autor=None` seria recusado pelo flip real, e as guardas de competência do escritor são omitidas pela sonda. (`app/ponto/services/flip_batida.py:18-19`, `app/ponto/registro_batida.py:202-210`)
- `resolve_ensaio=True` significa chegada à recomposição interceptada. A resolução completa e o impacto financeiro permanecem [nao verificado]. (`app/ponto/services/veredito_celula.py:512,525-548`)
- `ALVO=None` restringe a amostra a ES/ESS/EES, com pausa e botão conhecido. A tela pode retornar oferta desconhecida (`None`) devido a falha de leitura, sem que a sonda a conte entre as exceções. (`app/colaboradores/services/calendario.py:437-439,615-617,696-704,900-901`)

Para medir corretamente, atualizar em memória as batidas após cada flip e criação fictícia, respeitar a ordem por timestamp da consulta e contar pares distintos colaborador/dia por retorno ativo ou retratado. (`app/ponto/models.py:110-111`, `app/ponto/registro_batida.py:185-226`) Se executar sobre a futura guarda, a nova fictícia precisa de `criada_neste_toque=True`. (`app/ponto/registro_batida.py:226`)

Zero na sonda atual não excluiria a classe. Os números da coorte original e os reusos ativos ainda estão [nao verificado]. O limite superior de retratadas fornecido em x_7 não equivale a reusos efetivamente alcançados.

A parte cron usa a mesma janela do comando quando há empresas ativas, mas mede propostas. Escritas efetivas passam ainda pelas guardas do flip. (`app/ponto/management/commands/flip_automatico.py:24-33,64-85`) O antes/depois requer as duas versões sobre as mesmas chaves da mesma sombra [nao verificado].

## 22/12 06:50 · sessao 6383fcaa5558 · O121 · construtor · origem=Code

RESUMO: achado | proximo: Code reproduzir os dois REDs ORM e conferir o teto de consultas | onde: app/colaboradores/services/calendario.py:444

## D1 — Recusa da relavra

A captura agora alcança a lavra do veredito na célula. A recusa chega ao envelope com o motivo original e o rollback do ato inteiro. `app/ponto/services/veredito_celula.py:250`, `:633`.

Outras exceções dentro de `fechar_o_fio_do_dia`:

| Exceção | Comportamento |
|---|---|
| `UniversoMudouSobATrava` | Propaga e desfaz o ato. `app/chamados/models.py:3273` |
| `ColaboradorNaoTravado` | Propaga e desfaz o ato. `app/chamados/models.py:5330` |
| Religação de pergunta sem trilha | Caso alcance o reconciliador, a exceção conserva sua propagação. `app/chamados/services/fio.py:1196` |
| Falha nas consultas do fio ou do aviso | Propaga através do atomic do dia. `app/ponto/services/veredito_celula.py:187`, `:664` |

A execução ORM dos dois selos de falha da consulta do aviso permanece [nao verificado].

## D2 — Oferta compartilhada

Encontrei uma diferença concreta na alimentação dos marcos. Quando falta o DNA, a leitura avulsa de `escala_vigente` pode receber a geradora nomeada pela célula, inclusive se pertencer a outro colaborador. O índice da carga omitia essa geradora. Completei o índice e mantive a consulta à mesma autoridade. `app/escala/servico_jornada.py:44`, `app/ponto/turnos.py:3385`, `app/ponto/services/veredito_celula.py:50`.

Também restaurei a leitura própria do pareador no corte de `agora` e completei a carga do Resolver com as marcas cruas, inclusive as retratadas. `app/colaboradores/services/calendario.py:428`, `:444`.

**A causa específica do `False` em x_1 permanece [nao verificado].** O predicado depende do status D4, da precedência e da disponibilidade do último recurso, antes da apresentação dos impedimentos do Trabalhou. `app/colaboradores/services/calendario.py:95`, `:812`, `:996`.

### Conta de consultas

| Leitura | Base | Cura |
|---|---:|---:|
| Histórico apurável até agora | Compartilhada | 1 |
| Histórico completo | 1 | 1, incluindo as marcas cruas |
| Existência de retratadas | 1 | 0 |
| Marcas candidatas ao simulador | 0 ou 1 | 0 |

A conta estática dessas leituras passa de 2–3 para 2 consultas. Na fixture com vínculo próprio, o complemento da geradora utiliza os vínculos já carregados. `app/core/tests/test_selo_performance.py:301`, `app/colaboradores/services/calendario.py:444`, `app/ponto/services/veredito_celula.py:50`.

Teto de 55 consultas e contagem SQL efetiva [nao verificado].

## D3 — Conferência das leituras

| Leitura | Paridade conferida |
|---|---|
| Célula | Mesmo colaborador, mesma data e mesma célula gravada. `app/ponto/services/veredito_celula.py:35`, `app/ponto/turnos.py:3333` |
| Vínculo do dia | Mesma geradora e mesma autoridade de vigência, com o complemento acima. `app/escala/servico_jornada.py:44`, `app/ponto/services/veredito_celula.py:50` |
| Vínculo ativo | Filtro `ativa=True` sobre os vínculos do colaborador, ordenados por `-data_inicio`. `app/colaboradores/services/calendario.py:525`, `app/escala/models.py:1150` |
| Batidas da grade | Histórico apurável, corte inclusivo em `agora`, ordenação do carregador. `app/ponto/turnos.py:3157`, `:3341` |
| Batidas do flip | Histórico vivo completo, ordenado por instante e PK. `app/colaboradores/services/calendario.py:445`, `app/ponto/turnos.py:3246` |
| Batidas do Trabalhou | Marcas cruas, recortadas pelo próprio simulador em `[j0, j1)`, ordenadas por timestamp. `app/ponto/services/veredito_celula.py:397` |
| Retratadas | Projeção da mesma autoridade de exibição. `app/colaboradores/services/calendario.py:448`, `app/ponto/turnos.py:3117` |
| Fechos | Fontes por pessoa e competência, tranca e guarda por empresa e competência, F6 por pessoa e competência. `app/ponto/services/fechamento.py:2038`, `:2048`, `:2073` |

## D4 — RED-CERTO

As asserções dos dois testes de x_1 foram preservadas. `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:775`, `:870`.

Acrescentei dois ensaios sem banco:

| Ensaio | Base | Cópia | Mutante |
|---|---|---|---|
| Recusa na lavra da célula, `app/ponto/tests/test_resolver_f1a.py:927` | RuntimeError escapa | Passou | M150 produz o mesmo RuntimeError |
| Marcos alimentados pela geradora nomeada, `app/ponto/tests/test_resolver_f1a.py:865` | Marcos divergem | Passou | M151 produz a divergência |

**62 testes sem banco passaram** no recorte Resolver, C8C e RelogioEDesconhecimentoLU3. `app/ponto/tests/test_resolver_f1a.py:62`, `app/chamados/tests/test_e3_c8c_sem_banco.py:15`, `app/chamados/tests/test_e3_degrau_dono_e_porta.py:689`.

AST, compilação dos quatro arquivos alterados e conferência de nomes globais sem definição concluídas sem apontamentos. Certificação pelo Code, suite integral e caso de origem [nao verificado]. [nao verificado]

## Mutantes

### M150 — Deixa escapar a recusa da primeira lavra

```diff
--- a/app/ponto/services/veredito_celula.py
+++ b/app/ponto/services/veredito_celula.py
@@ -246,10 +246,7 @@
         _nota.anexar_ocorrencia(chamado_id, trilha, tipo='dia_decidido_pelo_admin', autor_user=autor)
     # O ato da pergunta lê o fio anterior. A premissa do chamado lê a lavra deste ato.
     if cel is not None and veredito is not None:
-        try:
-            cel.lavrar_veredito(via='admin', veredito=veredito, ator=autor)
-        except RuntimeError as erro:
-            raise _RecusaDaRelavra(str(erro)) from erro
+        cel.lavrar_veredito(via='admin', veredito=veredito, ator=autor)
     # SELO-FECHAR3-INSTAVEL (aval 28/10 08:3x, (a)): dia ainda furado para a folha -> o gate deixa fechar so com OUTRA
     # cobranca viva (dedup); quem sobrevive e o que o C8 responde (a mais nova), e quem pergunta a ele e o gate
     # (O261-E-F1-CLASSE-4 item 2) -- a ordem da lista nao decide.
```

### M151 — Retira o complemento da geradora

```diff
--- a/app/ponto/services/veredito_celula.py
+++ b/app/ponto/services/veredito_celula.py
@@ -44,15 +44,7 @@
         return cel, (_t(mk.get('hi')), _t(mk.get('hf')), _t(mk.get('hii')), _t(mk.get('hfi'))), _ps
     # S127: vinculo do dia = autoridade unica escala_vigente (janela data_inicio..data_fim).
     from escala.servico_jornada import escala_vigente
-    if carga is None:
-        ec = escala_vigente(colaborador, data)
-    else:
-        vinculos = {v.pk: v for v in carga.vinculos_de(colaborador.pk)}
-        # A leitura avulsa leva a geradora nomeada pela célula, inclusive
-        # quando ela pertence a outro colaborador. Complete o mesmo índice.
-        if cel is not None and cel.escala_geradora_id and cel.escala_geradora_id not in vinculos:
-            vinculos[cel.escala_geradora_id] = cel.escala_geradora
-        ec = escala_vigente(colaborador, data, celulas={(colaborador.pk, data): cel}, escalas_por_id=vinculos)
+    ec = escala_vigente(colaborador, data) if carga is None else carga.vinculo(colaborador, data)
     if ec and ec.tipo_escala and ec.tipo_escala.hora_inicio:
         return cel, tuple(ec.tipo_escala.marcos_do_dia(data)), ec.tipo_escala.pausas_do_dia(data)
     return cel, None, ()
```

Esse mutante derruba o novo ensaio de paridade dos marcos. A mordida específica do vermelho ORM de holerite permanece [nao verificado].

### M143 — Contexto atualizado

```diff
--- a/app/colaboradores/services/calendario.py
+++ b/app/colaboradores/services/calendario.py
@@ -997,8 +997,7 @@
                                          if _oferta_conhecida else None)
     # C19 também consome TT11. Só as duas telas carregam a apresentação depois de ler TT11.
     if com_resolver_f1a and _oferta_conhecida:
-        _ligar_resolver_f1a(colaborador, dias, hoje, agora, _perguntas_f1a, carga=_carga, memo_fechos=memo_fechos,
-                            batidas_cruas=batidas_cruas)
+        _ligar_resolver_f1a(colaborador, dias, hoje, agora, _perguntas_f1a, memo_fechos=memo_fechos)

     # Resumo real do período
     resumo = {
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -2034,8 +2034,7 @@
             competencias.setdefault(competencia_do_fato(colaborador, fato), fato)
     # Memo apenas da leitura corrente. Guardar as fontes por competência,
     # e não a resposta composta: outro fato do mesmo ato pode ter TXT.
-    if memo is None:
-        memo = {}
+    memo = {}
     fontes = {}
     for comp in competencias:
         chave = ('fontes', empresa_id, colaborador.pk, *comp)
```

Dos diffs fornecidos, M143 teve alteração de contexto. M144–M148 conservam seus sítios, conforme x_2. Os contextos originais de M96–M142 e M149 estão ausentes dos anexos [nao verificado].

**Entrega parcial.** D1 possui reprodução local da recusa. D2 possui a correção comprovada da divergência dos marcos, mas falta demonstrar a resolução do vermelho original de holerite. `app/ponto/tests/test_resolver_f1a.py:865`, `:927`.

LEI-AKITA: origem=app/ponto/services/veredito_celula.py:250 e :50, testemunha=app/colaboradores/services/calendario.py:444, RED=app/ponto/tests/test_resolver_f1a.py:865 e :927, quem-mais-le=app/ponto/services/declarar_dia.py:236 e app/chamados/services/validacao.py:573, juizes novos=0, padrao=Single Source of Truth / Aggregate Root (app/docs/GLOSSARIO.md:11).

perguntas de lei: 0

## 22/12 06:48 · sessao d408003e8b27 · RESOLVER-F1 · verificador · origem=Code

RESUMO: bloqueia 1 | fila 1 | proximo: RED pela porta para devolução de batida ativa | onde: app/ponto/services/veredito_celula.py:499-509

### 1. Bloqueio de x_3 — curado

O `set_rollback(True)` seguido de `return` desfaz as escritas anteriores do ato e impede a recomposição, o fechamento do fio e a auditoria posterior. (`app/ponto/services/veredito_celula.py:367,504-512,538-546`)

Com uma transação externa saudável, o `atomic()` interno usa seu próprio savepoint. O rollback fica contido nele. A fotografia consultada após a recusa, dentro de um `TestCase`, reforça essa conclusão. (`app/ponto/tests/test_veredito_view.py:281,497`)

O teste comprova a criação efetiva da primeira ponta e a restituição da fotografia anterior. A fotografia não inclui explicitamente `Justificativa` nem todas as categorias de auditoria. A cobertura específica dessas escritas permanece [nao verificado]. (`app/ponto/tests/test_veredito_view.py:447-461,487-498`)

### 2. Chamadores — recusa tratada

| Porta | Comportamento |
|---|---|
| Tela avulsa | Toast de erro com o motivo. `app/ponto/views.py:3613-3638` |
| Lote | Contabiliza a recusa e apresenta erro ou aviso. `app/ponto/views.py:3619-3650` |
| Chat | A declaração de falta transforma `ok=False` em recusa. `app/ponto/services/declarar_dia.py:214-219,243-248` |
| Fila de flip e cron | Consomem `avaliar_fila`, sem chamar o despachante do Resolver. `app/ponto/views.py:3552`, `app/ponto/management/commands/flip_automatico.py:23-33` |

No lote misto, a reconciliação posterior ainda percorre o intervalo inteiro. O registro HTTP da própria recusa também permanece devido. (`app/ponto/views.py:3623-3627`, `app/core/respostas.py:164-166`)

### 3. BLOQUEIO 1 — materialização fictícia de batida ativa

O escritor possui três retornos relevantes.

| Retorno | Escrita efetiva |
|---|---|
| Mesmo tipo em ±60 segundos | Reutiliza a existente. `app/ponto/registro_batida.py:185-194` |
| Mesma chave, inclusive outro tipo | Reutiliza a existente. `app/ponto/registro_batida.py:195-201` |
| Nova batida | Cria e marca `criada_neste_toque=True`. `app/ponto/registro_batida.py:222-226` |

O Resolver verifica `None` e `retratada_em`, mas contabiliza qualquer retorno ativo como `materializou`. Também não confirma o tipo, o instante ou o turno efetivamente atendido. (`app/ponto/services/veredito_celula.py:499-509`)

**Contraprova proposta pela porta.** Jornada começando às 00:00, com uma entrada ativa às 23:59:30 da véspera. Essa entrada fica fora do lote local ensaiado, mas dentro da deduplicação do escritor. O candidato sintético das 00:00 pode ser substituído pela entrada anterior. (`app/ponto/services/veredito_celula.py:393-399`, `app/escala/utils.py:1462-1471`, `app/ponto/registro_batida.py:185-194`)

Reprodução completa pelo POST [nao verificado]. É uma dúvida concreta de materialização silenciosamente divergente, bloqueante pelo PRINCIPIO. (`CLAUDE.md:166-171`)

### 4. REDs e mutantes

| Mutante | Testemunha correta segundo x_7 |
|---|---|
| M7 | Identidades apuráveis nas duas passagens. `app/ponto/tests/test_veredito_view.py:506-537` |
| M8 | Recusa da retratada. `app/ponto/tests/test_veredito_view.py:492-496` |
| M9 | Restituição da fotografia após criar a primeira ponta. `app/ponto/tests/test_veredito_view.py:487-497` |
| M10 | Fechamento do fio não chamado. `app/ponto/tests/test_veredito_view.py:498` |

Os nomes das falhas em x_7 correspondem às testemunhas esperadas. As linhas exatas das falhas durante a execução estão [nao verificado].

O acerto f5 completa o dublê com `retratada_em=None`, preservando as asserções do c5b. (`app/ponto/tests/test_resolver_passa_na_frente.py:458,478-484`)

Placar fornecido de 21.256 testes, controle verde e zero mutantes vivos. Execução independente [nao verificado]. Nenhum afrouxamento de asserção identificado no diff x_1. [nao verificado]

### 5. Mesma classe?

**mesma classe? sim.** A aceitação de uma linha devolvida pelo escritor como prova de materialização continua presente para batidas ativas. (`app/ponto/services/veredito_celula.py:504-509`, `app/ponto/registro_batida.py:193-201`)

### 6. Dinheiro e zonas protegidas

Na recusa por retratada, o rollback também elimina o agendamento transacional do mensal. (`app/ponto/registro_batida.py:228-229,267-280`, `app/ponto/services/fechamento.py:2282-2284`)

As guardas de competência permanecem presentes. Contudo, os retornos idempotentes antecedem a guarda do escritor, reforçando a dúvida do bloqueio acima. (`app/ponto/registro_batida.py:193-210`, `app/ponto/janelas.py:87-105`)

Alteração monetária efetiva, de competência exportada, escala ou vínculo [nao verificado]. O diff x_1 não altera diretamente seus escritores.

### 7. ENTRADA-DE-OBRA (4) — FILA 1

Há compatibilização semântica obrigatória no merge com a O121. A guarda atual do Resolver consulta a tranca, enquanto a O121 altera a autoridade que determina quando o ato humano pode entrar. (`app/ponto/services/veredito_celula.py:374-376`, `app/docs/PROMPTS.md:4179`, `app/docs/RELATO.md:995`)

O merge deve preservar a guarda da O121 antes de qualquer escrita vencedora, inclusive nas jornadas que atravessam competências, junto com a atomicidade da RESOLVER-F1. (`app/ponto/services/veredito_celula.py:479-508`, `CLAUDE.md:273-276`)

Conflito concreto entre os dois diffs [nao verificado]. A integração fica na fila do merge.

**Decisão desta volta.** Um bloqueio pela mesma classe de materialização fictícia, agora envolvendo retornos ativos. A medida na sombra permanece para a sessão posterior, conforme o corte solicitado.

Nenhum arquivo criado, editado ou apagado.

## 22/12 06:30 · sessao 2b5ca414d401 · O121 · leitura · origem=Code

RESUMO: verde | proximo: aplicar cada mutante isoladamente e executar seu teste | onde: app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:1183

### M86

Deve falhar o teste de custo por competência, pela repetição das consultas de veto. `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:1183`

```diff
--- a/app/chamados/services/tarefa_do_dia.py
+++ b/app/chamados/services/tarefa_do_dia.py
@@ -617,8 +617,7 @@
                 for c, dia in pares:
                     fim = janela_atual(dia, c.empresa)[1]
                     chave = (c.pk, fim.month, fim.year)
-                    if chave not in vetos:
-                        vetos[chave] = motivo_que_barra_ato_humano(c, dia, memo=getattr(self, '_memo_fechos', None))
+                    vetos[chave] = motivo_que_barra_ato_humano(c, dia, memo=getattr(self, '_memo_fechos', None))
                     if vetos[chave]:
                         barrados.add((c.pk, dia))
                 return barrados
```

### M87

Deve falhar o teste que exige a aplicação da F6 também quando há TXT. `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:817`

```diff
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -2058,7 +2058,7 @@
                 memo[chave] = empresas_com_competencia_guardada(mes, ano, empresa_id=empresa_id)
             if memo[chave]:
                 return 'Competência %02d/%s protegida pela GUARDA_COMPETENCIA.' % (mes, ano)
-    if conferir_f6:
+    if conferir_f6 and not entrega_no_ato:
         from django.utils import timezone as tz
         from ponto.janelas import competencia_fechada
         import datetime as dt
```

### M94

Deve falhar o teste que exige a aplicação da F6 em competência sem TXT. `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:983`

```diff
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -2058,7 +2058,7 @@
                 memo[chave] = empresas_com_competencia_guardada(mes, ano, empresa_id=empresa_id)
             if memo[chave]:
                 return 'Competência %02d/%s protegida pela GUARDA_COMPETENCIA.' % (mes, ano)
-    if conferir_f6:
+    if False:
         from django.utils import timezone as tz
         from ponto.janelas import competencia_fechada
         import datetime as dt
```

### M99

Deve falhar o teste do Trabalhou avulso que exige o rejulgamento da célula. `app/ponto/tests/test_resolver_f1a.py:790`, asserção em `app/ponto/tests/test_resolver_f1a.py:346`.

```diff
--- a/app/ponto/services/veredito_celula.py
+++ b/app/ponto/services/veredito_celula.py
@@ -624,7 +624,7 @@
                 competencias.setdefault(competencia_do_fato(colaborador, instante), _so_a_data(instante))
             if any(competencia_entregue(empresa_id, *comp) for comp in competencias):
                 for dia_turno in sorted(dias_de_turno):
-                    julgar_celula(colaborador, dia_turno, apply_=True, forcar=True, ato_humano=True)
+                    pass
                 for dia in competencias.values():
                     try:
                         recalcular_por_evento(colaborador, dia, motivo='veredito trabalhou',
```

### M100

Deve falhar o teste do Trabalhou avulso que exige a relavra mensal. `app/ponto/tests/test_resolver_f1a.py:790`, asserção em `app/ponto/tests/test_resolver_f1a.py:348`.

```diff
--- a/app/ponto/services/veredito_celula.py
+++ b/app/ponto/services/veredito_celula.py
@@ -626,13 +626,7 @@
                 for dia_turno in sorted(dias_de_turno):
                     julgar_celula(colaborador, dia_turno, apply_=True, forcar=True, ato_humano=True)
                 for dia in competencias.values():
-                    try:
-                        recalcular_por_evento(colaborador, dia, motivo='veredito trabalhou',
-                                              ato_humano=True, no_atomic_do_ato=True)
-                    except RuntimeError as erro:
-                        # D45: a recusa da relavra desfaz o ato e chega ao envelope.
-                        transaction.set_rollback(True)
-                        return {'ok': False, 'veredito': veredito, 'acoes': [], 'erros': [str(erro)]}
+                    pass
         # BUG 120: `objeto_id` e INTEIRO. Dia sem celula nao tem id, e a
         # identidade vai no texto -- passar 'colab:data' aqui derrubava a
         # escrita inteira pelo savepoint (ver core/observ.py::evento).
```

### M106

Deve falhar o teste que exige a recusa do Trabalhou em lote sobre competência exportada. `app/ponto/tests/test_resolver_f1a.py:801`

```diff
--- a/app/ponto/views.py
+++ b/app/ponto/views.py
@@ -3630,7 +3630,7 @@
     for data in sorted(set(datas)):
         r = _vc(colaborador=colab, data=data, veredito=veredito, autor=request.user,
                 tipo_ausencia=(request.POST.get('tipo_ausencia') or None), request=request, motivo=motivo,
-                ato_humano=veredito == 'trabalhou' and len(datas) == 1)
+                ato_humano=veredito == 'trabalhou')
         if r['ok']:
             oks.append('%s: %s' % (data.strftime('%d/%m'), '; '.join(r['acoes']) or 'nada a escrever'))
             datas_aviso.update(r['datas_aviso_abono'])
```

### M109

Deve falhar o teste que exige a relavra dentro do atomic do ato. `app/ponto/tests/test_resolver_f1a.py:815`

```diff
--- a/app/ponto/services/veredito_celula.py
+++ b/app/ponto/services/veredito_celula.py
@@ -628,7 +628,7 @@
                 for dia in competencias.values():
                     try:
                         recalcular_por_evento(colaborador, dia, motivo='veredito trabalhou',
-                                              ato_humano=True, no_atomic_do_ato=True)
+                                              ato_humano=True, no_atomic_do_ato=False)
                     except RuntimeError as erro:
                         # D45: a recusa da relavra desfaz o ato e chega ao envelope.
                         transaction.set_rollback(True)
```

### M123

Deve falhar o teste que exige a publicação do impedimento na oferta do flip avulso. `app/ponto/tests/test_resolver_f1a.py:1071`

```diff
--- a/app/colaboradores/services/calendario.py
+++ b/app/colaboradores/services/calendario.py
@@ -185,7 +185,7 @@
 
     for dia in dias:
         for batida in dia.get('batidas', ()):
-            _, batida.flip_impedimento = ler_flip(batida)
+            batida.flip_impedimento = ''
     candidatos = [d for d in dias if d['data'] < hoje and
                   (d['resolver_dia_oferecido'] or d['data'] in perguntas_por_dia)]
     if not candidatos:
```

### M125

Deve falhar o teste que exige conferir a F6 das marcas simuladas na virada. `app/ponto/tests/test_resolver_f1a.py:844`

```diff
--- a/app/colaboradores/services/calendario.py
+++ b/app/colaboradores/services/calendario.py
@@ -219,7 +219,7 @@
                 veto = erro
                 if not veto:
                     veto = motivo_que_barra_ato_humano(
-                        colaborador, d['data'], outros_dias=[b.timestamp for b, _ in flips] + [b.timestamp for b in novas],
+                        colaborador, d['data'], outros_dias=[],
                         conferir_f6=True, memo=memo_fechos)
                     if not veto:
                         for batida, _ in flips:
```

### M126

Deve falhar o teste que exige publicar a recusa do simulador na oferta Trabalhou. `app/ponto/tests/test_resolver_f1a.py:861`

```diff
--- a/app/colaboradores/services/calendario.py
+++ b/app/colaboradores/services/calendario.py
@@ -216,7 +216,7 @@
                     _, marcos, pausas = _marcos_do_dia(colaborador, d['data'], carga=carga)
                     flips, novas, erro = simular_trabalhou(colaborador, d['data'], marcos, pausas, agora=agora,
                                                           batidas=batidas_janela)
-                veto = erro
+                veto = ''
                 if not veto:
                     veto = motivo_que_barra_ato_humano(
                         colaborador, d['data'], outros_dias=[b.timestamp for b, _ in flips] + [b.timestamp for b in novas],
```

### M131

Deve falhar o teste que exige devolver a recusa da relavra sem gravar. `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:872`

```diff
--- a/app/ponto/services/veredito_celula.py
+++ b/app/ponto/services/veredito_celula.py
@@ -630,9 +630,7 @@
                         recalcular_por_evento(colaborador, dia, motivo='veredito trabalhou',
                                               ato_humano=True, no_atomic_do_ato=True)
                     except RuntimeError as erro:
-                        # D45: a recusa da relavra desfaz o ato e chega ao envelope.
-                        transaction.set_rollback(True)
-                        return {'ok': False, 'veredito': veredito, 'acoes': [], 'erros': [str(erro)]}
+                        raise
         # BUG 120: `objeto_id` e INTEIRO. Dia sem celula nao tem id, e a
         # identidade vai no texto -- passar 'colab:data' aqui derrubava a
         # escrita inteira pelo savepoint (ver core/observ.py::evento).
```

### M136

Deve falhar o teste que exige conferir os dias de turno julgados, inclusive os distintos da data civil da batida. `app/ponto/tests/test_resolver_f1a.py:1071`

```diff
--- a/app/ponto/services/flip_batida.py
+++ b/app/ponto/services/flip_batida.py
@@ -43,10 +43,8 @@
 
     if data_turno is None:
         return 'Batida fora do universo de apuração.'
-    if dias_julgados is None:
-        dias_julgados = julgar_evento_da_batida(batida).dias
     return motivo_que_barra_ato_humano(
-        colaborador, data_turno, outros_dias=(batida.timestamp, *dias_julgados),
+        colaborador, data_turno, outros_dias=(batida.timestamp,),
         conferir_f6=True, memo=memo)
 
 
```

### M143

Deve falhar o teste que exige o reaproveitamento das consultas de fechamento por competência. `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:1220`

```diff
diff --git a/app/colaboradores/services/calendario.py b/app/colaboradores/services/calendario.py
--- a/app/colaboradores/services/calendario.py
+++ b/app/colaboradores/services/calendario.py
@@ -995,7 +995,7 @@
                                          if _oferta_conhecida else None)
     # C19 também consome TT11. Só as duas telas carregam a apresentação depois de ler TT11.
     if com_resolver_f1a and _oferta_conhecida:
-        _ligar_resolver_f1a(colaborador, dias, hoje, agora, _perguntas_f1a, carga=_carga, memo_fechos=memo_fechos)
+        _ligar_resolver_f1a(colaborador, dias, hoje, agora, _perguntas_f1a, memo_fechos=memo_fechos)
 
     # Resumo real do período
     resumo = {
diff --git a/app/ponto/services/fechamento.py b/app/ponto/services/fechamento.py
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -2034,8 +2034,7 @@
             competencias.setdefault(competencia_do_fato(colaborador, fato), fato)
     # Memo apenas da leitura corrente. Guardar as fontes por competência,
     # e não a resposta composta: outro fato do mesmo ato pode ter TXT.
-    if memo is None:
-        memo = {}
+    memo = {}
     fontes = {}
     for comp in competencias:
         chave = ('fontes', empresa_id, colaborador.pk, *comp)
```

### M145

Deve falhar o teste que exige o registro da recusa de GET pelo envelope de resposta. `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:1263`

```diff
--- a/app/colaboradores/views.py
+++ b/app/colaboradores/views.py
@@ -227,10 +227,7 @@
     from escala.models import EscalaColaborador, FolgaCalendario
     volta_padrao = reverse('colaboradores:vincular')
     if request.method != 'POST':
-        resp = resposta_acao(request, ok=False, msg='Método não permitido.', volta_padrao=volta_padrao,
-                             corpo_html='Método não permitido.', recusas=[{'colab': cid}])
-        resp.status_code = 405
-        return resp
+        return HttpResponse(status=405)
     if not tem_acao(request.user, 'editar_escalas'):  # J3: mesmo juiz do vincular_escala
         resp = resposta_acao(request, ok=False, msg='Sem permissão para editar escalas.', volta_padrao=volta_padrao,
                              corpo_html='Sem permissão para editar escalas.', recusas=[{'colab': cid}])
```

---

Os 14 mutantes passaram na verificação de aplicação com `git apply --check --recount` e na compilação em memória dos arquivos indicados nos diffs. Execução dos testes e confirmação independente do hash [nao verificado]. [nao verificado]

Conteúdo de `r.md` entregue na resposta em cumprimento da regra de somente leitura.

## 22/12 06:28 · sessao 7caf39f41c21 · - · - · origem=Ronald (tmux)

M123, M125, M126, M136 e M145 permanecem vivos. Os cinco diffs enviados passaram em `git apply --check --recount`. Compilação integral e execução dos testes [nao verificado]. [nao verificado]

- M123 — `app/ponto/tests/test_resolver_f1a.py:1071`
- M125 — `app/ponto/tests/test_resolver_f1a.py:844`
- M126 — `app/ponto/tests/test_resolver_f1a.py:861`
- M136 — `app/ponto/tests/test_resolver_f1a.py:1071`
- M145 — `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:1263`

## 22/12 06:28 · sessao e9d13c13facc · - · - · origem=Ronald (tmux)

### M99

Deve falhar `test_trabalhou_avulso_refaz_competencia_com_txt`, que exige o rejulgamento da célula (`app/ponto/tests/test_resolver_f1a.py:790`, asserção em `:346`).

```diff
--- a/app/ponto/services/veredito_celula.py
+++ b/app/ponto/services/veredito_celula.py
@@ -624,7 +624,7 @@
                 competencias.setdefault(competencia_do_fato(colaborador, instante), _so_a_data(instante))
             if any(competencia_entregue(empresa_id, *comp) for comp in competencias):
                 for dia_turno in sorted(dias_de_turno):
-                    julgar_celula(colaborador, dia_turno, apply_=True, forcar=True, ato_humano=True)
+                    pass
                 for dia in competencias.values():
                     try:
                         recalcular_por_evento(colaborador, dia, motivo='veredito trabalhou',
```

### M100

Deve falhar `test_trabalhou_avulso_refaz_competencia_com_txt`, que exige a relavra mensal (`app/ponto/tests/test_resolver_f1a.py:790`, asserção em `:348`).

```diff
--- a/app/ponto/services/veredito_celula.py
+++ b/app/ponto/services/veredito_celula.py
@@ -626,13 +626,7 @@
                 for dia_turno in sorted(dias_de_turno):
                     julgar_celula(colaborador, dia_turno, apply_=True, forcar=True, ato_humano=True)
                 for dia in competencias.values():
-                    try:
-                        recalcular_por_evento(colaborador, dia, motivo='veredito trabalhou',
-                                              ato_humano=True, no_atomic_do_ato=True)
-                    except RuntimeError as erro:
-                        # D45: a recusa da relavra desfaz o ato e chega ao envelope.
-                        transaction.set_rollback(True)
-                        return {'ok': False, 'veredito': veredito, 'acoes': [], 'erros': [str(erro)]}
+                    pass
         # BUG 120: `objeto_id` e INTEIRO. Dia sem celula nao tem id, e a
         # identidade vai no texto -- passar 'colab:data' aqui derrubava a
         # escrita inteira pelo savepoint (ver core/observ.py::evento).
```

### M106

Deve falhar `test_trabalhou_avulso_refaz_competencia_com_txt`, que exige a recusa do lote sobre competência exportada (`app/ponto/tests/test_resolver_f1a.py:801`).

```diff
--- a/app/ponto/views.py
+++ b/app/ponto/views.py
@@ -3630,7 +3630,7 @@
     for data in sorted(set(datas)):
         r = _vc(colaborador=colab, data=data, veredito=veredito, autor=request.user,
                 tipo_ausencia=(request.POST.get('tipo_ausencia') or None), request=request, motivo=motivo,
-                ato_humano=veredito == 'trabalhou' and len(datas) == 1)
+                ato_humano=veredito == 'trabalhou')
         if r['ok']:
             oks.append('%s: %s' % (data.strftime('%d/%m'), '; '.join(r['acoes']) or 'nada a escrever'))
             datas_aviso.update(r['datas_aviso_abono'])
```

### M109

Deve falhar `test_trabalhou_avulso_refaz_competencia_com_txt`, que exige a relavra no atomic do ato (`app/ponto/tests/test_resolver_f1a.py:815`).

```diff
--- a/app/ponto/services/veredito_celula.py
+++ b/app/ponto/services/veredito_celula.py
@@ -628,7 +628,7 @@
                 for dia in competencias.values():
                     try:
                         recalcular_por_evento(colaborador, dia, motivo='veredito trabalhou',
-                                              ato_humano=True, no_atomic_do_ato=True)
+                                              ato_humano=True, no_atomic_do_ato=False)
                     except RuntimeError as erro:
                         # D45: a recusa da relavra desfaz o ato e chega ao envelope.
                         transaction.set_rollback(True)
```

### M131

Deve falhar `test_trabalhou_e_flip_devolvem_recusa_da_relavra_sem_gravar`, que exige a tradução da exceção em recusa (`app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:872`).

```diff
--- a/app/ponto/services/veredito_celula.py
+++ b/app/ponto/services/veredito_celula.py
@@ -630,9 +630,7 @@
                         recalcular_por_evento(colaborador, dia, motivo='veredito trabalhou',
                                               ato_humano=True, no_atomic_do_ato=True)
                     except RuntimeError as erro:
-                        # D45: a recusa da relavra desfaz o ato e chega ao envelope.
-                        transaction.set_rollback(True)
-                        return {'ok': False, 'veredito': veredito, 'acoes': [], 'erros': [str(erro)]}
+                        raise
         # BUG 120: `objeto_id` e INTEIRO. Dia sem celula nao tem id, e a
         # identidade vai no texto -- passar 'colab:data' aqui derrubava a
         # escrita inteira pelo savepoint (ver core/observ.py::evento).
```

Aplicação e compilação aguardam validação consolidada pelo agente principal. [nao verificado]

_6441 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
