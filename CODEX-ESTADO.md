# CODEX-ESTADO

> Ultima resposta processada: **28/12/2026 16:07** · publicado em **28/12/2026 16:06** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 28/12 16:07 · sessao b3fd68482093 · DIA-DA-BATIDA-JUIZ-UNICO · construtor · origem=Code

RESUMO: verde | produto 95 de 95, teste 220 de 220 | proximo: Code executar RED-CERTO e mutantes | onde: app/ponto/motor_calculo_v2.py:2038

Construção entregue na cópia, sem commit. Contagem por linhas adicionadas, incluindo o teste novo. Foram removidas 39 linhas de produto e 64 de testes. A análise sintática dos 12 arquivos passou. Suíte, REDs e mutantes aguardam certificação pelo Code. [nao verificado]

## Decisões implementadas

| Decisão | Implementação | Onde |
|---|---|---|
| P1 | Entrada e saída compartilham o mesmo predicado de alcance. | `app/ponto/motor_calculo_v2.py:2033` |
| P2 | A porta única registra também o início da base da HE. | `app/ponto/motor_calculo_v2.py:2067` |
| P3 | O ganho líquido recuperado é transferido dos minutos fora da janela para o trabalhado, conservando o insumo do teto. | `app/ponto/motor_calculo_v2.py:2088` |
| P4 | Os gatilhos de pausa de 360 e 240 minutos continuam lendo a duração anterior à recuperação. | `app/ponto/motor_calculo_v2.py:3243`, `3711` |
| P5 | A geometria recebida do juiz permanece a autoridade. | `app/ponto/motor_calculo_v2.py:1049` |
| P6 | Autorização, janela desligada e piso continuam passando pelas guardas existentes. | `app/ponto/motor_calculo_v2.py:1619`, `1962` |

**Uma precisão no caso de origem.** Entre 18:52 e 19:00 são recuperados oito minutos trabalhados. O adicional noturno permanece igual porque a faixa começa às 22:00. O RED complementar com entrada às 22:52 cobra oito minutos adicionais de noturno. `app/ponto/motor_calculo_v2.py:82`; `app/ponto/tests/test_entrada_antes_do_marco.py:41`.

## REDs e mutantes para o Code

Valores em minutos, deduzidos estaticamente da BASE e da regra. Execução [nao verificado].

Os testes abaixo pertencem a `app/ponto/tests/test_entrada_antes_do_marco.py`.

| RED | BASE esperada | Regra esperada | Mutante a aplicar no produto |
|---|---|---|---|
| Duas pontas, linha 41 | 721 trabalhados | 729, base 720 | Trocar `e, fe = entrada, 0.0` por `e, fe = e_he, fe`, motor:2063 |
| Entrada dentro da faixa noturna, linha 41 | 361 noturnos | 369 noturnos | Entregar `e` em vez de `_e_real` ao escritor do noturno, motor:3278 e 3738 |
| 23:00–05:00, linha 82 | 330 trabalhados, 30 fora | 360 trabalhados, zero fora, base 330, desconto zero | Restaurar a condição `s_he == s` para apagar a base explícita, motor:2083 |
| Gatilho da pausa, linha 95 | 360 ou 240, desconto zero | 368 ou 248, desconto zero | Somar `(e - _e_real).total_seconds()/60` à duração examinada pelos gatilhos, motor:3243 e 3711 |
| Pausa que cruza o marco, linha 106 | 460 trabalhados, 20 de pausa | 470 trabalhados, 30 de pausa factual, base 460 | Trocar o recorte anterior por `intervalos = _itv_real`, motor:3237 e 3706 |
| Duas jornadas, linha 150 | Outro par com 270 trabalhados e 30 de pausa na releitura | O mesmo resultado | Restaurar `com_cauda = any(getattr(p, 'saida_da_base_da_he', None) is not None for p, _ft in _ps)`, calculador/periodo.py:622 |
| Par inteiro antes do marco, linha 162 | Zero trabalhado, 90 fora | 60 trabalhados, 30 fora, teto 570 | Remover a transferência de minutos fora da janela, motor:2097 |
| Split da HE, linha 171 | 361 trabalhados, HE noturna 60 | 391 trabalhados, HE noturna 60 | Trocar `_e_ponta` por `e`, calculador/alimentacao.py:136 |

A prova auxiliar da base nos segmentos e na releitura está na linha 68. Seu mutante deve trocar a entrada financeira por `e` na leitura da base, em `app/ponto/calculador/alimentacao.py:49` ou `app/ponto/calculador/periodo.py:784`.

As guardas de diurno, Partido, Plantão, Intermitente, folga, autorização, janela desligada e piso estão no teste da linha 117. Devem passar na BASE e na cura. A retirada dos termos do predicado compartilhado é o mutante de alcance, motor:2033. [nao verificado]

## Testes acertados [nao verificado]

| Teste | Antes → depois | Conta | [nao verificado]
|---|---|---|
| `test_janela_he_saida.py:90` | 666 → 675 | +9 de entrada |
| `test_janela_he_saida.py:103` | 660 → 669 | +9 de entrada |
| `test_noturno_v4_janela_dia_do_turno.py:85` | 720 → 725 | +5 de entrada |
| `test_noturno_v4_janela_dia_do_turno.py:107` | 746 → 748 | +2 de entrada |
| `test_ramo2b_c2h_saida.py:256` | 780 → 790 | +20 de entrada −10 de pausa. Base 700 e indenizada 40 |
| `test_ramo2b_c2u_escopo.py:42` | 320 → 340 | +20 de entrada, pausa zero |
| `test_ramo2b_c2u_escopo.py:43` | 720 → 730 | +20 de entrada −10 de pausa |
| `test_ramo2b_turno_que_cruza.py:112` | 710 → 720 | +10 de entrada |
| `test_ramo2b_turno_que_cruza.py:121` | 746 → 748 | +2 de entrada |
| `test_ramo2b_turno_que_cruza.py:301` | 1.041 → 1.043 | 748 + 295 minutos |
| `test_o280_bateria_da_lei.py:5042` | 0 → 60 | Par factual recuperado, base vazia, 30 fora |

No último caso, a releitura passa a julgar o par anteriormente recusado pelo contador de invertidos. O teto esperado é 570, conforme x_4, e a guarda do par diurno invertido continua coberta. `app/ponto/tests/test_o280_bateria_da_lei.py:5042`; `app/ponto/tests/test_entrada_antes_do_marco.py:144`.

Os dois testes de contrato foram adaptados à sexta posição da janela. `test_ramo2b_c2_base_da_he.py:492`; `test_ramo2b_c2x_janela.py:42`. [nao verificado]

## Recorte dos anexos

- **x_3:** a abertura da pausa pela duração recuperada ficou de fora. Os dois motores calculam primeiro a duração financeira anterior, conforme P4. `app/ponto/motor_calculo_v2.py:3243`, `3711`.
- **x_4:** ficaram guardados os casos de fechamento acima do teto, da última competência e o A6 pinado. `test_h_portao_teto_do_dia.py:32`; `test_ultimo_dia_da_competencia.py:289`; `test_o280_bateria_da_lei.py:2291`.
- **x_6:** o split foi provado com HE efetiva de 60 minutos sobre base de 360. Os cinco casos antigos de entrada muito antecipada com pausa ficaram fora da bateria nova. Quatro deles descontavam pausa após ultrapassar o gatilho pela entrada recuperada, comportamento incompatível com P4. O pareamento desses casos na BASE permanece [nao verificado].

## Quem mais lê

- O calculador recebe a entrada financeira e o recorte da pausa pela mesma função. `app/ponto/calculador/alimentacao.py:42`, `193`; `app/ponto/calculador/periodo.py:783`.
- O teto da pontualidade conserva a soma de trabalhado e minutos fora. `app/ponto/motor_calculo_v2.py:1414`.
- A dobra e o banco semanal leem a base da HE. `app/ponto/motor_calculo_v2.py:2109`, `3808`.
- A folha lê as rubricas do período e a base da HE na conferência da exportação. `app/ponto/services/dia_pago.py:189`; `app/folha/porta_export.py:357`.

**Pendências de certificação:** motivo dos REDs, morte dos mutantes, suíte inteira, medida na sombra, zero piora, zero mudança em turno que não cruza e leitura às cegas dos 30 dias. [nao verificado] [nao verificado]

## 28/12 16:06 · sessao 501c110e4a87 · ESCOPO-POR-BASE · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 5 | proximo: abrir construtor em copia | onde: app/docs/CORTES.md:2894

DIVERGENCIA: nenhuma.

OBSERVACAO 1: O comboio seguinte e a cura condicional respeitam o aval literal. Resolver o conflito em cópia respeita `.claude/skills/raias-e-pouso/SKILL.md:41-45` e `x_1_aval.txt:1`.

OBSERVACAO 2: A cura na origem é coerente com a separação dos schemas e o padrão existente (`app/config/settings/saas.py:22-37`, `app/core/context_processors.py:16`). Valem os tetos de 5 linhas de produto e 35 de teste do `x_4_o_pedido_da_cura.md:5`.

OBSERVACAO 3: Antes da releitura, cumprir a volta intermediária. Antes do opus final, exigir os mutantes verdes e a suíte certificada (`CLAUDE.md:150-154`, `app/docs/CORTES.md:921`).

OBSERVACAO 4: O laudo final deve trazer também APROVA-DIFF. Conferir a árvore arquivo a arquivo antes do commit e usar `bin/deploy.sh --sem-migrate` (`app/docs/CORTES.md:2894`, `.claude/skills/raias-e-pouso/SKILL.md:18-19,41-47`).

OBSERVACAO 5: O aval autoriza os achados na lista, preservados os portões de lei e `!`. A virada permanece condicionada à entrega da competência nas três empresas e ao aval expresso (`x_1_aval.txt:1`, `app/docs/CORTES.md:2893`).

NAO VERIFICADO: A cópia não contém a implementação candidata da trava descrita em x_4. O hash da chave, o conflito de import, os testes anteriores e os números de produção ficam [nao verificado]. [nao verificado]

NAO VERIFICADO: O registro do novo aval nos documentos vivos [nao verificado].

## 28/12 16:06 · sessao 29a47ddca404 · CENTRAL-DE-ACAO-LISTA-F4 · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 5 | proximo: concluir as provas antes do pouso | onde: app/docs/CORTES.md:2871

DIVERGENCIA — Nenhuma encontrada no escopo conferido (CLAUDE.md:31, app/docs/CORTES.md:2873).

OBSERVACAO 1 — O patch acrescenta 11 linhas, sendo duas em branco, e retira quatro. A finalidade autorizada permanece respeitada (x_1, x_4, app/ponto/services/gestao_he.py:459).

OBSERVACAO 2 — A conta mantém uma única implementação. O relógio dispensa o endereço e a Central continua recebendo os links (app/chamados/services/resolver.py:70, app/ponto/services/gestao_he.py:459).

OBSERVACAO 3 — Suite e bateria compartilhadas são permitidas. Registrar cada pouso e os minutos da bateria no RELATO (app/docs/CORTES.md:3124 e 3129).

OBSERVACAO 4 — Conferir também o APROVA-DIFF, a volta intermediária e o verificador exigidos (app/docs/CORTES.md:2871, CLAUDE.md:150-153).

OBSERVACAO 5 — O encerramento exige três voltas consecutivas do relógio sem falha (app/docs/CORTES.md:2874).

NAO VERIFICADO — Registro local do novo aval e da pergunta, comparação das 60 mil entradas, junção sem conflito e resultados das provas previstas [nao verificado].

## 28/12 16:03 · sessao c272d392b190 · CENTRAL-DE-ACAO-LISTA-F5 · construtor · origem=Code

RESUMO: verde | produto 30 de 30, teste 80 de 80 | proximo: Code executar REDs, mutantes e suite | onde: app/chamados/views_resolver.py:538

### Entrega

- **F5-50 — Conversa.** A abertura devolve o texto integral e o recibo assinado. A leitura confirmada usa exclusivamente os IDs do recibo e o escritor `nota.marcar_lidas`. O aviso depende de carimbos efetivamente novos. `app/chamados/views_resolver.py:538`, `app/chamados/services/resolver_caso.py:305`
- A gaveta envia o recibo após inserir a conversa. Se a entrega falhar, conserva o texto e exibe «Conversa aberta.». `app/templates/chamados/partials/_js_resolver.html:609`, `app/templates/chamados/partials/_js_resolver.html:660`
- **F5-51 — Conferência.** A origem Resolver exige os três campos de identificação e passa pelo escritor existente. O fio antigo conserva sua condição de entrada. `app/chamados/views.py:1473`, `app/chamados/services/validacao.py:1181`
- **Trava.** Transação explícita envolvendo a aquisição da trava e a consulta do followup. `app/chamados/services/fio.py:1094`

### RED-CERTO

Mutantes propostos para o certificador, com execução pendente.

| RED | Defeito que deve detectar | Mutante proposto |
|---|---|---|
| R6 — `app/chamados/tests/test_resolver_conversa.py:173` | Perder a primeira resposta retira o destaque da Central. | Em `resolver_caso.py:309`, carimbar os IDs de `mensagens` quando `recibo` for `None`. |
| R2/R4 — `app/chamados/tests/test_resolver_conversa.py:61,123` | Carimbar mensagem alheia ou chegada depois da captura. | Em `resolver_caso.py:309`, substituir os IDs do recibo por todos os IDs atuais do chamado. |
| R4 — `app/chamados/tests/test_resolver_conversa.py:123` | Repetição gera novo aviso ou recarimbo. | Em `views_resolver.py:556`, trocar por `if lidas or recibo:`. Para o recarimbo, retirar o filtro de leitura nula em `nota.py:138`. |
| Identidade — `app/chamados/tests/test_resolver_conversa.py:146` | Aceitar recibo alheio ou adulterado. | Em `views_resolver.py:545`, dispensar a comparação de identidade para recibos. Em `views_resolver.py:542`, decodificar a carga sem verificar assinatura. |
| Cliente — `app/tenants/test_isolamento.py:89` | Aceitar recibo de outro schema. | Em `views_resolver.py:545`, excluir o schema da comparação. |
| P6 — `app/chamados/tests/test_resolver_mais_portas.py:159` | Conferência forjada sem identificação carimba outra pergunta. | Em `views.py:1473`, restaurar `confirmacao = None`. |
| Navegador — `app/chamados/tests/test_resolver_conversa.py:213` | Exibir texto sem confirmar a leitura ou apresentar erro quando o recibo se perde. | Suprimir o envio em `_js_resolver.html:661` ou retirar a condição `aviso.reciboPerdido` em `_js_resolver.html:609`. |

### Testes acertados [nao verificado]

- **R2, R4 e R6** agora exercitam os dois pedidos, preservando as verificações de alcance, idempotência, aviso e fila da Central. `app/chamados/tests/test_resolver_conversa.py:61,123,173`
- **R9** passa a exigir ausência de carimbo inclusive dentro da renderização, mantendo as verificações após a falha. `app/chamados/tests/test_resolver_conversa.py:200`

### Leitores e escritores

- Gaveta — `app/templates/chamados/partials/_js_resolver.html:468`
- Central — `app/chamados/services/painel.py:364`
- Tabela pronta — `app/chamados/services/lista_resolver_lavrada.py:326`
- Escritores únicos — `app/chamados/services/nota.py:132` e `app/chamados/services/validacao.py:1132`

Juízes novos: **0**.

### Conferência

Sintaxe Python e JavaScript conferida. Diff entregue na cópia, com HEAD na base informada.

A execução dos REDs, dos mutantes, do Chromium, da suite e a validação da trava em banco permanecem **[nao verificado]**, conforme o rito de certificação externa. [nao verificado]

## 28/12 16:01 · sessao d6b2d45e289c · ESCOPO-POR-BASE · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 4 | proximo: aguardar resposta sobre o terceiro caso | onde: CLAUDE.md:277-283 [nao verificado]

OBSERVAÇÃO 1 — O pouso próprio respeita a regra de exclusão do comboio por conflito de merge. (.claude/skills/raias-e-pouso/SKILL.md:45)
OBSERVAÇÃO 2 — Os dois casos estão expressamente dispensados pelo aval. O terceiro permanece sujeito ao PRINCÍPIO e ao teto de voltas. (x_1_aval.txt:1, CLAUDE.md:166-174,277-283)
OBSERVAÇÃO 3 — Se autorizada nova cura, são devidos RED, defeitos plantados, nova verificação e leitura final com APROVA-DIFF da árvore que pousará. (app/docs/CORTES.md:2894)
OBSERVAÇÃO 4 — A espera estaciona somente a chave. O miolo e a fila independente continuam, preservada a condição da virada. (CLAUDE.md:191, app/docs/CORTES.md:2893-2895)

NAO VERIFICADO — O aval novo e a terceira pergunta ainda não aparecem na cópia. A parada anterior consta em app/docs/RELATO.md:4.
NAO VERIFICADO — A configuração confirma que colaboradores pertence aos clientes (app/config/settings/saas.py:22-37). A falha da nova trava e a medição em produção não foram verificadas.
NAO VERIFICADO — A junção corrigida, a inclusão dos dois casos no BACKLOG e os portões do futuro pouso. A prova r_chave11b consta como verde no registro anterior (app/docs/RELATO.md:27223).

## 28/12 15:58 · sessao 22f501836248 · ESCOPO-POR-BASE · verificador · origem=Code

RESUMO: vermelho | divergencias 1 | observacoes 5 | proximo: aguardar autorizacao da nova volta | onde: CLAUDE.md:277-281

**DIVERGENCIA**
- Item 3. O aval diz «Sobe como esta». Preparar a cura mediante escrita das 5/20 linhas abre outra volta com o teto esgotado. A LEI-AKITA 6 não amplia o escopo literal. Correção mínima: antes da resposta, somente investigar e desenhar a cura. Construir após autorização. (x_1_aval.txt:1; CLAUDE.md:25-32,277-281; app/docs/RELATO.md:27233)

**OBSERVACAO**
- O pouso próprio resolve a divergência anterior. Conflito de merge fica fora do comboio. (.claude/skills/raias-e-pouso/SKILL.md:41-45)
- Os dois casos podem ir ao BACKLOG sem bloquear, por aceite literal. (x_1_aval.txt:1; app/docs/BACKLOG.md:2950)
- O terceiro caso fica fora desse aceite. A separação das tabelas por schema sustenta o risco descrito. (app/config/settings/saas.py:22-38; app/config/urls_public.py:7)
- Permanecem obrigatórios RED primeiro, mutante, censo, APROVA-DIFF, `cmp` e deploy no mesmo ato. (CLAUDE.md:22-24,177-178; app/docs/CORTES.md:2896; .claude/skills/raias-e-pouso/SKILL.md:41-49)
- Cada pouso deve contar novamente as contas com perfil Supervisor de Posto. A virada continua condicionada à entrega da competência e ao aceite. (app/docs/CORTES.md:3020,2895)

**NAO VERIFICADO**
- Registro do novo aval e da terceira pergunta, conteúdo do commit 7de94606e, conflito efetivo, reprodução do terceiro erro e números de produção. [nao verificado]

## 28/12 15:57 · sessao 63c401b58428 · TXT-RESCISAO-DOMINIO · leitura · origem=Code

RESUMO: cabe | produto 50, teste 145 | perguntas de lei: 0 | onde: app/folha/services/rescisao_txt.py:40,119

1. **Empresa trocada.** Na montagem, recusar quando o mês e o ano gravados no `DiaPago` divergirem da competência calculada pelo corte vigente. Isso pega os dias 21–27/12 anteriormente lavrados em dezembro e agora alcançados por janeiro, independentemente do nome da empresa. `app/folha/services/rescisao_txt.py:115-129` · `app/ponto/janelas.py:22-45`

   - `DiaPago` e `FechamentoMensal` guardam pessoa e competência, sem empresa histórica. `app/ponto/models.py:320-328,410-415`
   - A marca externa guarda empresa e competência. O participante do mensal identifica também a pessoa. Somente este último comprova individualmente a inclusão no arquivo. `app/folha/models.py:78-102,248-258`
   - A divergência de competência demonstra risco de duplicação. A recusa alcançará também contas antigas ainda não pagas. Não detectará uma origem apagada por relavratura. `app/ponto/services/dia_pago.py:379-381` Incidência [nao verificado].

2. **Folga trabalhada.** A ciência posterior pode deixar indevidamente `horas_folga_trabalhada`, `horas_noturnas`, `horas_intra_indenizada` e dobra nas rubricas HE100. A comparação atual cobre somente HE. `app/ponto/motor_calculo_v2.py:1698-1734` · `app/ponto/services/dia_pago.py:225-263` · `app/folha/services/rescisao_txt.py:38,57-64`

   Acrescentar recusa por ciência administrativa posterior à lavra monetária quando houver parcela suscetível. Preservar ciência sem dinheiro e recusa automática de ponta pequena, que deliberadamente dispensa relavratura. `app/ponto/portas/he.py:217-250,327-342`

   Comparar novamente todos os campos exigiria derivar a conta, contrariando a L-095. `app/docs/LEIS.md:115`

   A guarda temporal pode recusar ciência inicial sem efeito monetário. Essa população é [nao verificado]. Os **169 dias, 81 pessoas e 7 desligados** de x_4 tinham conta já refeita e devem passar quando comprovada a lavra posterior. Uma recusa indiscriminada por ciência mais HE positiva os atingiria. `x_4_as_medidas.txt:6-7`

3. **Retrato com HE antiga.** `evento_origem` identifica o ato, `versao_motor` identifica a régua, `detalhe` explica parcelas e `lavrado_em` identifica a última escrita. A hora original da conta monetária não tem campo próprio. `app/ponto/models.py:310-322,379-385`

   O retrato conserva dinheiro e atualiza o carimbo. A apuração de furo também atualiza o carimbo, inclusive preservando a origem anterior. `app/ponto/services/dia_pago.py:552-568,604-611,738-750`

   Há uma testemunha aproveitável nas reproduções sequenciais: a linha `TIPO_AJUSTE` da mesma competência, criada junto com todos os dias pela lavra. Se conservar a origem e o carimbo do motor, permite recuperar a referência temporal da lavra conjunta. O retrato pode também tocar esse ajuste, portanto a prova deixa de valer quando ele próprio vira retrato. `app/ponto/services/dia_pago.py:367-382,573-615`

   Usar essa prova quando íntegra. Recusar autorização posterior à conta comprovada ou cuja conta não possa ser comprovada, ainda que exista HE positiva. Retratos sem decisão continuam elegíveis. Retratos bons com decisão e prova perdida serão recusados conservadoramente, quantidade [nao verificado].

4. **Frases da tela.** Moram em `_MOTIVOS`, com apresentação da data por `_detalhes`. `app/folha/views_rescisao.py:75-114`

   - “A conta deste dia pertence a outra competência. Confira se já foi paga antes de gerar.”
   - “A decisão mudou depois da conta do dia. Refaça a conta e confira novamente.”
   - “Não foi possível comprovar que a conta inclui a autorização. Confira o acerto antes de gerar.”

5. **Tamanho estimado** [nao verificado].

   | Caso | Produto | Teste | [nao verificado]
   |---|---:|---:|
   | 1 | 9 | 45 |
   | 2 | 15 | 40 |
   | 3, incluindo a prova compartilhada com 2 | 26 | 60 |
   | **Total** | **50** | **145** |

   Cabe em 70/170 com a recusa conservadora. Uma distinção completa dos retratos legados sem prova exigiria informação hoje ausente. Registrar futuramente a revisão consumida pelo motor no JSON existente dispensaria migration, mas exigiria alterar `ponto/`, vedado pelo corte da rescisão. `app/docs/CORTES.md:2214`

6. **REDs e guardas.**

   - **1 — Renomeação:** marca externa ou mensal legado, corte alterado, dia gravado na competência anterior. **Homônimos:** mesma reprodução, sem associação pelo nome. **Cadastro:** troca direta sem histórico. Todos exigem recusa e linhas vazias. Guarda com competência coerente continua gerando. `app/colaboradores/tests/test_empresa_corte_com_arquivo.py:79-102` · `app/folha/tests/test_rescisao_txt.py:396-412`
   - **2 — Folga:** autorização, lavra com folga/noturno/intra positivos e HE zerada, ciência, falha na relavratura. Exigir recusa. Relavratura bem-sucedida e ciência sem parcela indevida continuam passando. `app/folha/tests/test_rescisao_gaveta_he.py:56-84`
   - **3 — Retrato:** HE legítima antiga de 60 minutos, autorização posterior de 30, falha na relavratura e retrato com carimbo novo. Exigir recusa, inclusive após toque de furo. Guarda com autorização anterior à lavra comprovada e retrato posterior continua passando. `app/folha/tests/test_rescisao_txt.py:431-471` · `app/ponto/services/dia_pago.py:738-750`

7. **Leitores e lei viva.** A alteração fica na montagem. O veredito incorpora as recusas, a fotografia as registra, a emissão impede a geração e a gaveta apresenta o motivo. `app/folha/services/rescisao_veredito.py:72-99,213-222` · `app/folha/services/rescisao_emissao.py:62-85` · `app/folha/views_rescisao.py:151-172`

   A guarda administrativa por nome permanece como limitação registrada. `app/colaboradores/services/estrutura.py:34-56` Os bloqueios 2 e 4 de x_3 ficam na lista, conforme x_1.

   A recusa na montagem respeita a autoridade do gravado, a L-095, a separação estrutural da L-099 e o escopo literal do aval. Zero juiz novo. `CLAUDE.md:11-29,179-184` · `app/docs/LEIS.md:115,124` · `app/docs/CORTES.md:2214-2216`

   **Portão:** medir os 172 desligados, inclusive os 38 pendentes, conforme `x_1_aval.txt:1`. REDs, contagem efetiva do diff e hash independente [nao verificado].

## 28/12 15:56 · sessao 49eaebe13c8b · - · - · origem=Ronald (tmux)

**Caso 2.** A troca para ciência zera o par de folga comum com escala certa quando a janela se aplica. O dinheiro antigo pode sobreviver em `horas_folga_trabalhada`, `horas_noturnas`, `horas_intra_indenizada` e nas HE de feriado/dobra. A comparação atual só alcança campo `horas_extras_*`. `app/ponto/motor_calculo_v2.py:1698-1734`; `app/ponto/services/dia_pago.py:225-263`; `app/folha/services/rescisao_txt.py:38,54-64`.

- Usar a decisão vigente do admin e sua data de atualização, verificando a proveniência da conta monetária. `lavrado_em` sozinho é insuficiente porque retrato e apuração do furo atualizam esse carimbo. `app/ponto/models.py:1368-1369`; `app/ponto/services/dia_pago.py:552-611,738-750`.
- Excluir ciência automática da recusa por anterioridade. Ela deliberadamente não relavra e não sobrescreve autorizações. Ciência inicial do admin também pode conservar dinheiro legítimo, cuja ocorrência não está medida. `app/ponto/portas/he.py:327-342`; `app/ponto/models.py:1337-1339`.
- X4 traz 169 dias, 81 pessoas, 7 desligadas com negativa, HE gravada e conta já refeita. Esses seriam falsos positivos de uma recusa indiscriminada. A quantidade que uma comparação temporal estrita recusaria indevidamente é [nao verificado].
- Recalcular para conferir cada campo viola a autoridade diária lavrada e exigiria reproduzir a distinção da folga e da dobra. `app/docs/LEIS.md:115`; `app/docs/CORTES.md:2214`; `CLAUDE.md:14-16`.
- RED na cena existente, trocando o par normal por `ft_certa`, com HE zero e FT/noturno/intra positivos. A decisão vira ciência, a relavra falha, a gaveta recusa e nenhum TXT nasce. Guardas depois da relavra e ciência inicial sem parcela suscetível. `app/folha/tests/test_rescisao_gaveta_he.py:56-84`.

Estimativa de 10–14 linhas de produto e 28–38 de teste, compartilhando a verificação de proveniência com o caso 3. [nao verificado] [nao verificado]

## 28/12 15:56 · sessao f87715e4c715 · - · - · origem=Ronald (tmux)

**Caso 3.** A hora da conta do motor não está gravada separadamente. `evento_origem` identifica o ato, `versao_motor` identifica a régua, `detalhe` guarda parcelas explicativas e `lavrado_em` registra a última escrita. `app/ponto/models.py:310-322,379-385` · `app/ponto/services/dia_pago.py:354-382`

O retrato conserva o dinheiro anterior e atualiza origem e carimbo. A apuração aditiva de furo também atualiza o carimbo, conservando a origem. Assim, uma HE positiva e um carimbo recente não comprovam a autorização. `app/ponto/services/dia_pago.py:552-568,604-611,738-750`

Cura mínima exclusivamente na montagem: recusar retratos com autorização vigente quando faltar prova. Isso necessariamente recusa também os retratos bons legados com autorização anterior à conta. Quantidade [nao verificado]. `app/folha/services/rescisao_txt.py:40-52` · `app/folha/tests/test_rescisao_txt.py:431-443`

Para distinguir contas futuras, pode-se preservar a hora da lavra do motor no JSON `detalhe`, sem migration. O comparador de fechamento precisa desconsiderar esse carimbo temporal para evitar divergências artificiais. `app/ponto/services/dia_pago.py:354-382` · `app/ponto/management/commands/recalcular_fechamento.py:82-105,172`

**RED:** HE antiga de 60 minutos, autorização posterior de 30 minutos, falha na relavra e retrato atualizando o carimbo. Exigir recusa e TXT vazio. Guarda de conta boa comprovada após autorização, inclusive quando a HE é zero por absorção na jornada. `app/folha/tests/test_rescisao_txt.py:431-488`

Estimativa com prova adicional: 18 linhas de produto e 45 de teste [nao verificado]. [nao verificado]

## 28/12 15:56 · sessao 16efce7e0dc8 · - · - · origem=Ronald (tmux)

**Caso 1 — cura mínima.** Na montagem, comparar cada `DiaPago` motor do recorte com o mês e ano da competência vigente. Recusar a pessoa quando divergirem. O caso de 21–27/12 lavrado em 12/2026 e alcançado pela rescisão de 01/2027 passa a ser detectado independentemente de renomeação, homônimos ou transferência direta pelo cadastro. [app/folha/services/rescisao_txt.py:115-129; app/folha/services/rescisao.py:14-18; app/ponto/janelas.py:22-45]

- `DiaPago` e `FechamentoMensal` guardam a pessoa e a competência, sem empresa histórica. A marca externa identifica empresa e competência, sem pessoa. A lista mensal nova identifica os três por PK. [app/ponto/models.py:320-328,410-415; app/folha/models.py:78-102,248-258]
- A divergência demonstra risco, ainda que o mensal antigo esteja por pagar. A recusa mais ampla pode bloquear essa conta legítima. Também não identifica pagamento anterior quando a linha antiga já foi apagada ou relavrada. [app/ponto/services/dia_pago.py:364-381] Incidências [nao verificado].
- A lei manda reconhecer participantes por cadastro, admite confirmação para legado e proíbe juiz novo. [app/docs/CORTES.md:2215-2216]
- Mensagem em `_MOTIVOS`: “A conta deste dia pertence a outra competência. Confira se já foi paga e acerte na Domínio antes de gerar.” [app/folha/views_rescisao.py:91-92]

**REDs:** renomeação da origem, homônimos, transferência pelo cadastro sem histórico, todos com dia gravado em competência anterior, e variantes de marca externa e mensal legado. Guarda com competência coerente e empresa terceira marcada continua gerando. [app/colaboradores/tests/test_empresa_corte_com_arquivo.py:79-102; app/folha/tests/test_rescisao_txt.py:70-90,396-412] Estimativa de 8 linhas de produto e 45 de teste [nao verificado].

A recusa administrativa excessiva por homônimos mora em `validar_corte_empresa`, cuja correção não decorre da guarda de montagem. [app/colaboradores/services/estrutura.py:34-56, anexo x_5]

Leitores da montagem: veredito, fotografia e gaveta. [app/folha/services/rescisao_veredito.py:74-90,213-222; app/folha/views_rescisao.py:146-172]

## 28/12 15:50 · sessao e54933d91127 · TXT-RESCISAO-DOMINIO · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 6 | proximo: decisao do LACO antes do construtor | onde: app/docs/CORTES.md:1734

**DIVERGENCIA:** nenhuma. O plano respeita o escopo literal do aval. (x_1_aval.txt:1; app/docs/LEIS.md:62)

**OBSERVACAO 1:** correspondência correta dos casos autorizados com os bloqueios 1, 3 e 5. Os bloqueios 4 e 2 ficam na lista. (x_2_a_pergunta.txt:1; x_3_a_releitura.md:5-28)
**OBSERVACAO 2:** escalada ao opus suspensa até 30/12 às 18h. A dispensa da pergunta de impacto para esta obra consta do corte anterior. (app/docs/CORTES.md:1734,2251)
**OBSERVACAO 3:** a prova anterior ao verificador deve passar pela `volta_intermediaria.sh`. O desenho deve declarar padrão e censo dos sítios tocados. (CLAUDE.md:150-154,177; app/docs/LEIS.md:146)
**OBSERVACAO 4:** defeitos plantados uma vez na cadeia final. Import tardio após o commit. Bateria de host já incluída na volta de pouso. (app/docs/CORTES.md:921,2385; bin/volta_intermediaria.sh:75-79)
**OBSERVACAO 5:** ordem, última volta e condição de subida respeitam o aval. Lei e `!` continuam sendo travas. (x_1_aval.txt:1)
**OBSERVACAO 6:** reconciliar os 173 desligados da primeira sonda com os 172 da segunda. Houve 134 montagens, 54 com recusa, 80 sem recusa e 38 erros. (x_4_as_medidas.txt:5,13-14)

**NAO VERIFICADO:** registro do aval das 15:40 e da pergunta das 15:33 nos documentos da cópia.
**NAO VERIFICADO:** código do commit 38ae84360, suas duas migrations e reprodução independente dos cinco bloqueios.
**NAO VERIFICADO:** incidência específica dos casos (2) e (3) em produção pela sonda fornecida.

## 28/12 15:49 · sessao 7620022ea318 · DIA-DA-BATIDA-JUIZ-UNICO · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 5 | proximo: construtor em copia nova | onde: app/docs/CORTES.md:927

DIVERGENCIA: nenhuma comprovada. A opção (a) autoriza separar a entrada antecipada e guardar o restante, inclusive o caso de origem. app/docs/RELATO.md:3; x_1_aval.txt:1.

OBSERVACAO 1: A regra única deve aproveitar o mesmo predicado da saída, incluindo a opção e a flag do motor. Testar somente se cruza a meia-noite seria insuficiente para excluir Partido, Plantão e Intermitente. app/ponto/motor_calculo_v2.py:2016-2027.

OBSERVACAO 2: A base da HE hoje guarda apenas o limite da saída. A entrada antecipada exige preservar também o limite inicial, publicado pelo motor e consumido pelos dois leitores. app/ponto/motor_calculo_v2.py:2058; app/ponto/calculador/periodo.py:778; app/ponto/calculador/alimentacao.py:178.

OBSERVACAO 3: A pontualidade já usa trabalhado mais minutos fora da janela. A prova deve garantir que a entrada antecipada não seja contada duas vezes. app/ponto/motor_calculo_v2.py:1400.

OBSERVACAO 4: Acrescentar à prova zero dias mudados no Partido que cruza. Os 30 dias novos complementam os casos já respondidos pela lei. app/docs/CORTES.md:927; app/docs/LEIS.md:138.

OBSERVACAO 5: Manter o AVISO no RELATO, o PROXIMO e o BACKLOG em dia. O pouso continua sujeito ao rito de mão única e ao aval posterior ao TXT. app/docs/CORTES.md:3082; CLAUDE.md:175-177.

NAO VERIFICADO: registro do aval DIA-PARTE-UM-2812-1541 na cópia, conteúdo das refs, resultados do futuro candidato e cumprimento dos critérios de fechamento. [nao verificado]

## 28/12 15:48 · sessao b841f2798a22 · ESCOPO-POR-BASE · verificador · origem=Code

RESUMO: vermelho | divergencias 1 | observacoes 4 | proximo: separar a chave do c25 | onde: .claude/skills/raias-e-pouso/SKILL.md:45

**DIVERGENCIA 1** — O aval diz “no próximo comboio” (anexo x_1_aval.txt:1), mas a regra determina “conflito de merge = fora do comboio”. O conflito de import também está sujeito a essa regra. Correção mínima: pousar a chave separadamente, sobre a árvore atualizada e certificada. (.claude/skills/raias-e-pouso/SKILL.md:41-45; app/docs/CORTES.md:3120)

**OBSERVACAO 1** — Os dois achados estão expressamente liberados para a lista da obra. A dispensa vale para esses dois casos. (anexo x_1_aval.txt:1; app/docs/RELATO.md:4)

**OBSERVACAO 2** — Subir o import ao topo está autorizado. (app/docs/CORTES.md:2387)

**OBSERVACAO 3** — Exigir suíte verde certificada, APROVA-DIFF, conferência da árvore e merge `--no-ff --no-commit` seguido de deploy no mesmo ato. (app/docs/CORTES.md:2894; .claude/skills/raias-e-pouso/SKILL.md:41-48)

**OBSERVACAO 4** — Miolo em cópia, chave sem migration e virada condicionada à entrega da 12/2026 e ao sim expresso conferem. (app/docs/CORTES.md:2886-2897,3146)

**NAO VERIFICADO** — Identidade do commit, diff da junção, execução das provas, dados de produção e registro do novo aval. A cópia contém o PAREI anterior e código anterior à volta. (app/docs/RELATO.md:4; app/core/credenciais.py:207-224; app/core/views.py:1255-1260)

## 28/12 15:47 · sessao 106a3d78d31d · TXT-RESCISAO-DOMINIO · verificador · origem=Code

RESUMO: vermelho | divergencias 1 | observacoes 6 | proximo: corrigir item 0 e reconferir | onde: app/docs/CORTES.md:1734

**DIVERGENCIA**

1. Item 0 manda abrir opus antes do construtor. O aval x_1:1 não libera essa leitura. A regra das três voltas está suspensa até 30/12 às 18h: “a obra vai a decisao do LACO no Codex e o opus olha so na leitura final”. Correção mínima: substituir o opus antecipado pelo LACO no Codex. app/docs/CORTES.md:1722,1734.

**OBSERVACAO**

1. Os três casos, as duas entradas no BACKLOG, a ordem da fila e o limite dos novos achados respeitam o aval. x_1_aval.txt:1; x_3_a_releitura.md:5-28.
2. A recusa sem recalcular respeita a L-095. app/docs/LEIS.md:115.
3. RED primeiro, recorte pela volta_intermediaria e mutantes uma vez na cadeia final, preservada a lista completa. CLAUDE.md:23-24,150-154; app/docs/CORTES.md:921.
4. O import tardio após o commit está correto. app/docs/CORTES.md:2385-2387.
5. A volta_intermediaria com motivo de pouso já executa a bateria de host. Basta uma bateria, seguida da leitura final completa e do APROVA-DIFF. bin/volta_intermediaria.sh:75-80; app/docs/CORTES.md:907; .claude/skills/codex-e-agentes/SKILL.md:29-34.
6. O anexo conta 173 desligados, mas registra 134 montagens e 38 erros, totalizando 172. Conferir essa diferença antes do pouso. x_4_as_medidas.txt:4,12-16. [nao verificado]

**NAO VERIFICADO**

- Registro do aval das 15h40 nos documentos da cópia, conteúdo do commit 38ae84360 e incidência produtiva dos três defeitos [nao verificado].

## 28/12 15:45 · sessao 97d0bd79e702 · CENTRAL-DE-ACAO-LISTA-F5 · construtor · origem=Code

RESUMO: verde | produto 3 de 25, teste 58 de 60 | proximo: Code conferir RED, mutantes e suite | onde: app/chamados/tests/test_resolver_cobrar_massa.py:100

**Construção concluída.** As 25 marcas foram resolvidas. `git diff --check` passou e o HEAD permanece na base solicitada. A contagem inclui linhas repetidas além das existentes nos dois lados. [nao verificado]

## Resolução das 25 marcas

Cada item indica a linha original, a decisão e a localização resultante.

1. `fio.py:259` — ambos os imports preservados. `fio.py:259`
2. `fio.py:1296` — origem `'pessoa'` e aviso à tabela. `fio.py:1294`
3. `validacao.py:1220` — cópia, guarda da confirmação. `validacao.py:1220`
4. `validacao.py:1279` — cópia, assinatura compatível com ambas as portas. `validacao.py:1276`
5. `views.py:18` — união dos imports, eliminando duplicação. `views.py:18`
6. `views.py:34` — ambos os imports preservados. `views.py:30`
7. `views_cobrar.py:12` — união dos imports. `views_cobrar.py:12`
8. `views_cobrar.py:131` — origem `'sistema'` do ar e aviso da Resolver. `views_cobrar.py:126`
9. `atos_de_gestao.py:354` — cópia, leitura da trilha da resposta. `atos_de_gestao.py:354`
10. `test_resolver_cobrar_massa.py:9` — união dos imports. `:9`
11. `test_resolver_cobrar_massa.py:23` — união dos imports. `:18`
12. `test_resolver_cobrar_massa.py:52` — cópia, acesso à tela. `:40`
13. `test_resolver_cobrar_massa.py:69` — ambos os pares de auxiliares, cada qual pela sua porta. `:54`
14. `test_resolver_cobrar_massa.py:108` — ar, origem da cobrança de sistema. `:96`
15. `test_resolver_cobrar_massa.py:119` — ambas as prévias e asserções. `:100`
16. `test_resolver_cobrar_massa.py:132` — confirmação também pela Resolver. `:111`
17. `test_resolver_cobrar_massa.py:140` — cópia, recorte integral. `:116`
18. `test_resolver_cobrar_massa.py:173` — ambas as portas exercitadas. `:141`
19. `test_resolver_cobrar_massa.py:216` — ambas as portas exercitadas. `:184`
20. `test_resolver_cobrar_massa.py:229` — cópia, equivalência das prévias sem DML. `:208`
21. `test_resolver_cobrar_massa.py:389` — interrupção testada pelas duas portas. `:362`
22. `test_resolver_cobrar_massa.py:583` — ambos os casos C11, incluindo vencimento diário. `:562`
23. `test_resolver_cobrar_massa.py:606` — ambos os casos C12. `:587`
24. `tenants/test_isolamento.py:53` — envelopes da Central e da Resolver testados. `:45`
25. `tenants/test_isolamento.py:74` — cópia, isolamento da conversa. `:71`

## Cobrança e testes [nao verificado]

| Revisão | Métodos |
|---|---:|
| Ar | 22 |
| Cópia | 24 |
| Resultado | **29** |

Todos os métodos originais e suas chamadas de asserção foram conferidos por AST. Três cenários comuns ganharam execuções independentes pela Resolver. `app/chamados/tests/test_resolver_cobrar_massa.py:145`, `:188`, `:366`.

A cobrança preserva a reserva sob trava do ar, a confirmação pelo envelope e acrescenta o aviso condicionado à origem Resolver. `app/chamados/views_cobrar.py:66`, `:126`, `:169`.

## Junções sem marca

- Corrigida a fixture de conversa para declarar a origem da mensagem humana do DP. `app/chamados/tests/test_resolver_conversa.py:32`
- Conferida a assinatura atual da leitura da tabela pronta, já corretamente integrada. `app/chamados/views_resolver.py:362`, `app/chamados/services/resolver_lavrado.py:104`
- Conferidas a origem da recobrança e a assinatura do escritor de notas. `app/chamados/services/disputa_emissao.py:2065`, `app/chamados/services/nota.py:75`
- A leitura estática dos 16 arquivos indicados passou, incluindo símbolos, imports e chamadas examinadas. [nao verificado em execução] [nao verificado]

## RED e mutantes para o Code

| Caso | Mutante a eliminar |
|---|---|
| C2 Resolver, releitura | Remover a guarda de área em `views_cobrar.py:189`. |
| C2 Resolver, confirmação | Aceitar destinatário ausente dos confirmados em `views_cobrar.py:220`. |
| C6 Resolver, interrupção | Remover o registro parcial em `views_cobrar.py:223`. |
| C11, aviso da tabela | Remover a emissão do aviso em `views_cobrar.py:131`. |
| C5, concorrência da Central | Remover a trava por colaborador em `views_cobrar.py:71`. |
| Isolamento | Remover a conferência do schema em `views_resolver.py:346` ou `views_cobrar.py:169`. |
| Validação confirmada | Remover a comparação da identidade em `validacao.py:1260`. |

**Pendente de certificação:** RED, execução dos mutantes, suite e caso de origem no navegador. [nao verificado] [nao verificado]

Diff entregue na cópia, sem commit e sem execução de suite ou migration. [nao verificado]

LEI-AKITA: origem=app/chamados/views_resolver.py:304, testemunha=escritores existentes, RED=testes dos dois lados, quem-mais-le=Central, Resolver e trilha, juizes novos=0, padrao=Single Source of Truth. [nao verificado]

## 28/12 15:45 · sessao 8cf512986836 · ESCOPO-POR-BASE · construtor · origem=Code

RESUMO: achado | produto 326 de 420, teste 443 de 480 | proximo: Code verificar RED-CERTO, mutantes e suite, resolver a ligação da conta de preparação | onde: app/colaboradores/services/estrutura.py:333

## Decisões

- **D-1.** Escritor único com autorização por `tem_acao`, trava da revisão, transação, conferência de revisão, auditoria estrita e incremento. `app/colaboradores/services/contas_setores.py:126`
- **D-2.** Classificação expressa, código permanente, preservação do número nas famílias JSP/SUP e JDP/DP e conferência dos nomes existentes, inclusive inativos. `app/colaboradores/services/contas_setores.py:40,67,148`
- **D-3.** Conta de preparação criada inativa, com senha inutilizável e sem concessão de permissões. Campo recusado. `app/colaboradores/services/contas_setores.py:58,166`
- **D-4.** Reserva normalizada única, grafia, tipo e proprietária anulável na exclusão do usuário. `app/colaboradores/models.py:766`
- **D-5.** Conferência central da reserva nas quatro portas de escrita de nome. `app/colaboradores/services/contas_setores.py:29`
- **D-6.** Reserva e escrita de nome usam a mesma trava da revisão. `app/colaboradores/services/contas_setores.py:22`
- **D-7.** Conjunto de praças da conta, substituído integralmente e validado pela lista elegível. `app/colaboradores/services/contas_setores.py:89,178`, `app/colaboradores/queries.py:98`
- **D-8.** Pôr, trocar e retirar titular pelas operações existentes de `estrutura.py`, preservando os períodos e a recusa de quem tem postos. **Pendência:** as operações de ligação existentes exigem conta ativa. Isso impede associar titular a uma conta de preparação inativa. A restrição permanece respeitada. `app/colaboradores/services/contas_setores.py:186`, `app/colaboradores/services/estrutura.py:333,416,440,474`
- **D-9.** Duas migrations exclusivamente de criação de tabelas, reversíveis, sem atribuições iniciais ou permissões novas. `app/colaboradores/migrations/0061_nome_reservado_conta.py:12`, `app/colaboradores/migrations/0062_conta_praca.py:8`

**Decisão técnica contestável:** o número legado é preservado quando o setor expressamente escolhido corresponde à família antiga. Em outro setor escolhido, aplica-se a geração normal. `app/colaboradores/services/contas_setores.py:67`

## Escritores de username

| Escritor | Comportamento |
|---|---|
| Tela antiga | Consulta reserva antes de criar usuário. `app/core/views_usuarios.py:303` |
| Admissão pela ficha | Consulta reserva dentro da transação de criação. `app/colaboradores/views.py:1418` |
| Troca de CPF | Consulta reserva depois de reler e travar a conta vinculada. `app/colaboradores/views.py:1606` |
| Admin | Formulários de inclusão e edição consultam reserva, considerando a proprietária. `app/core/admin.py:115,177` |
| Escritor novo | Gera e reserva o código da preparação na mesma transação. `app/colaboradores/services/contas_setores.py:166` |
| Bootstrap | Exceção expressamente mantida. `app/tenants/bootstrap.py:34` |
| Usuário técnico | Exceção expressamente mantida. `app/core/utils.py:19`, `app/core/management/commands/garantir_user_sistema.py:13` |

**Caminhos adicionais fora da conferência:** criação de `sistema_bot` e usuários das fixtures do comando de smoke. Permanecem fora do recorte autorizado. `app/ponto/management/commands/marcar_abandono_provisorio.py:36`, `app/chamados/management/commands/smoke_chamados.py:69,164`

## RED-CERTO

Testes escritos. Execução dos RED, GREEN e mutantes pendente de certificação pelo Code. **[nao verificado]** [nao verificado]

| RED | Prova escrita | Mutante literal a aplicar |
|---|---|---|
| R1 | JSP06 conserva login, senha, grupos e as 33 respostas, reserva JSP06/SUP06 e recebe Curitiba. `app/colaboradores/tests/test_contas_setores_escritor.py:58` | Após `_reservar(codigo, usuario, 'codigo')`, inserir `usuario.username = codigo` e `usuario.save(update_fields=['username'])`. |
| R2 | Colisão com `sup01` inativo, salto para SUP02, GER01 e preservação do número JDP. `app/colaboradores/tests/test_contas_setores_escritor.py:83,95` | Retirar `if any(atual.casefold() == normalizado for atual in usuarios.values_list('username', flat=True).iterator()):` e seu retorno. |
| R3 | Duas criações concorrentes e disputa entre a reserva e a tela antiga. A revisão obsoleta exige nova tentativa. `app/colaboradores/tests/test_contas_setores_escritor.py:304,344` | `RevisaoContas.objects.select_for_update().get_or_create(pk=1)` → `RevisaoContas.objects.get_or_create(pk=1)`. |
| R4 | Recusa amigável nas quatro portas, incluindo inclusão e alteração no Admin. `app/colaboradores/tests/test_contas_setores_escritor.py:109,125,133,150` | Retirar, individualmente, os blocos condicionados a `erro_nome_reservado(username)`, `erro_nome_reservado(cpf_limpo)`, `erro_nome_reservado(_cpf_novo, colaborador.usuario_id)` e `erro_nome_reservado(nome, self.instance.pk)`. |
| R5 | Proprietária consegue salvar seu nome. `app/colaboradores/tests/test_contas_setores_escritor.py:162` | Retirar `if usuario_id is not None:` e `reservas = reservas.exclude(dona_id=usuario_id)`. |
| R6 | Reserva permanece após exclusão e recusa grafias diferentes. `app/colaboradores/tests/test_contas_setores_escritor.py:166` | `on_delete=models.SET_NULL` → `on_delete=models.CASCADE` na proprietária da reserva, com equivalente na migration. |
| R7 | Duas praças, substituição integral e recusa de cada entrada inválida. `app/colaboradores/tests/test_contas_setores_escritor.py:178` | `for pk in ids` → `for pk in ids[:1]`. Separadamente, retirar `or not ids`, a conferência de tipo, `if elegiveis != set(ids):`, `filter(ativa=True)`, `exclude(nome__iexact='A definir')` e `exclude(nome__iexact='T')`. |
| R8 | Segunda tela com revisão velha recusada. `app/colaboradores/tests/test_contas_setores_escritor.py:192` | Retirar `or linha.revisao != revisao`. |
| R9 | Falha da trilha desfaz usuário, classificação, reserva, praça, contador e revisão. `app/colaboradores/tests/test_contas_setores_escritor.py:200` | Retirar `@transaction.atomic` de `executar`, envolver as escritas em `with transaction.atomic():` e deslocar `observ.evento(...)` para depois desse bloco. |
| R10 | Troca entre titular de ficha e externo, histórico, praças, senha, sessão e recusa por postos. Retirada e rollback de troca inválida. `app/colaboradores/tests/test_contas_setores_escritor.py:216,240` | Inserir `ContaPraca.objects.filter(conta=conta).delete()` ao encerrar a ligação. Separadamente, retirar a chamada de encerramento do período anterior. |
| R11 | Comum com `gerir_usuarios` e superusuário inativo recusados em todos os atos. `app/colaboradores/tests/test_contas_setores_escritor.py:254` | Retirar `if not tem_acao(ator):` e seu `raise`. |
| R12 | Preparação sem privilégios e recusada no site, API e Admin, inclusive com senha conhecida plantada no teste. `app/colaboradores/tests/test_contas_setores_escritor.py:272` | `is_active=False` → `is_active=True`. |
| R13 | Ida, volta, ida, ausência de atribuições e restrições das tabelas novas. `app/colaboradores/tests/test_contas_setores_migration.py:13` | Individualmente, `operations = []`, retirada de `unique=True`, retirada de `UniqueConstraint` e acréscimo de `migrations.RunPython(migrations.RunPython.noop)` sem reversão. |

Prova complementar da trilha com ator, fotografias e revisão. Mutante: `ator=ator` → `ator=None` ou `antes=None`. `app/colaboradores/tests/test_contas_setores_escritor.py:292`

## Migrations e travas

- **0061:** índice único de `nome_normalizado` em `colaboradores_nomereservadoconta`, FK para `auth_user` e preservação da reserva por `SET_NULL` na exclusão pelo ORM. `app/colaboradores/migrations/0061_nome_reservado_conta.py:14`
- **0062:** unicidade do par conta/praça em `colaboradores_contapraca`, com ambas as referências protegidas. `app/colaboradores/migrations/0062_conta_praca.py:10`

A serialização entre escritores usa a linha única de `colaboradores_revisaocontas`. `app/colaboradores/services/contas_setores.py:22`

## Vizinhos para conferência

- `app/colaboradores/tests/test_contas_setores_catalogo.py:383,407` — o teste de reversão do M1 restaura somente 0060 em sua limpeza. Precisa restaurar também as migrations posteriores.
- `app/core/tests/test_chave_contas.py:524,833,955,993` — retrato das portas antigas, matriz dos 33 direitos e censo de privilégios. Precisa ser conferido diante do escritor acrescentado.
- `app/core/tests/test_censo_escritas.py:313,354` — conferência dos novos modelos e das portas declaradas em `app/core/portas.py:470`.
- `app/core/management/commands/gerar_diagrama.py:45`, `app/docs/ARQUITETURA.mmd:159`, `app/docs/MAPA.md:12` — incorporar o escritor à representação arquitetural.

## Conferência pendente

- Análise sintática dos 11 arquivos e `git diff --check` concluídos. Execução funcional dos testes, migrations, concorrência PostgreSQL e mutantes **[nao verificado]**. [nao verificado]
- Caso de origem em execução e igualdade dos 33 direitos em produção **[nao verificado]**.
- Associação de titular à preparação inativa pendente pela recusa existente de `estrutura.py`. `app/colaboradores/services/estrutura.py:333`

**LEI-AKITA:** origem=app/core/views_usuarios.py::_criar_usuario_sistema, testemunha=NomeReservadoConta e RevisaoContas, RED=R1 a R13, quem-mais-le=as quatro portas que escrevem username, juizes novos=0, padrao=Parallel Change.

## 28/12 15:44 · sessao 57474f05a30d · PILHA-DA-BATIDA-RECALCULO-INLINE · verificador · origem=Code

RESUMO: bloqueia 2 | fila 3 | commit 26abb8c2d6e8d093ce338bf28d2455f49e4123ca | proximo: encerrar a segunda volta e devolver a Ronald | onde: app/folha/porta_export.py:540

## 1. Os seis bloqueios anteriores

- **B1 — parcial.** A esgotada sem mensal nem `DiaPago` agora impede o verde da porta. Entretanto, permanecem duas lacunas na medida da competência, descritas abaixo. app/folha/porta_export.py:538-542,825,1454.
- **B2 — fechou.** Selecionar A limpa com B pendente fora da seleção aprova A sem mencionar B. A busca dos nomes reconfere a empresa e a aprovação reconfere a pendência sob trava. app/ponto/views.py:1344-1384,1417,1441; app/ponto/services/fechamento.py:1670-1688.
- **B3 — fechou.** Intrajornada indenizada e turnos abertos recebem a marca, inclusive na página servida ao app. app/templates/ponto/espelho.html:88,93; app/api/painel_do_app.py:44.
- **B4 — fechou.** A pendente mostra as 13 evidências em HTML e PDF. A limpa conserva 12 e o aviso +1. app/templates/relatorios/furos.html:46; app/relatorios/furos_pdf.py:76-78; app/relatorios/tests/test_furos_pdf_vocabulario.py:201.
- **B5 — fechou.** Somente emissores efetivos identificam a seção do PDF. Duas emissoras com código igual recebem indicação expressa de ambiguidade e referências identificadas individualmente. app/folha/export.py:858-860; app/folha/validacao_pdf.py:103-117.
- **B6 — fechou.** Os filtros de estado e dono eliminam pessoas sem dias. HTML e PDF compartilham o produtor. app/ponto/services/gestao_he.py:378-379; app/ponto/views.py:818,977; app/ponto/tests/test_tela_gestao_he_filtros.py:339.

## 2. Bloqueios desta leitura

**1. Medida ainda falsamente verde.** CLAUDE.md:166-171. [nao verificado]

- Pela porta de produção `lavrar_dias_pagos`, é possível existir lavratura sem mensal. Após uma batida e cinco falhas, `referencias_ausentes` exclui essa pessoa porque existe `DiaPago`. O comando cartão × TXT também a exclui porque `classificar_export` parte dos mensais. A comparação adicionada para esse cenário fica inalcançada. app/ponto/management/commands/lavrar_dias_pagos.py:113-114; app/relatorios/cartao_pela_celula.py:221-233,271-285; app/folha/export.py:905-911; app/relatorios/management/commands/cartao_x_txt_divergentes.py:66-84.
- Mesmo no caso corrigido, sem qualquer referência, o comando publica zero divergências e o placar de produção descarta o contador de referências ausentes. app/relatorios/management/commands/cartao_x_txt_divergentes.py:92-95; bin/placar_code.sh:330-332.
- **RED que falharia:** ampliar app/folha/tests/test_porta_conta_pendente.py:143 com lavratura sem mensal divergente da apuração atual e conferir também a saída consumida pelo placar.

**2. Tranca perdida após selecionar todos.** Regressão da volta, CLAUDE.md:166-171.

- POST de aprovação com todos os mensais limpos selecionados carimba todos, mas não tranca. Novo POST sem seleção encontra zero abertos e retorna antes da tranca. O botão de fechar também deixa de satisfazer seu predicado. app/ponto/urls.py:33; app/ponto/views.py:1220,1321-1325,1396-1399,1441; app/templates/ponto/fechamento.html:223.
- Havia consequência operacional da tranca: retirar chamados e perguntas da fila. Esse disparo deixa de acontecer por aquela porta. app/ponto/services/fechamento.py:1854-1862; app/chamados/tests/test_competencia_trancada.py:68.
- **RED que falharia:** ampliar app/ponto/tests/test_recalculo_apaga_aprovacao.py:217 para selecionar todos, depois fechar o período por POST e conferir a tranca e a saída do chamado.
- O primeiro clique informa que o período permanece aberto. Depois, todos podem aparecer aprovados, sem advertência persistente. A ausência de tranca deixou de ser dívida do DP, mas o efeito operacional acima continua existente. app/ponto/views.py:1456; app/templates/ponto/fechamento.html:69-70,236; app/ponto/tests/test_tranca_sem_efeito_nao_e_defeito.py:1-6. Uso efetivo dessa seleção em produção [nao verificado].

## 3. Mesma classe e censo

- Central, gaveta, atalho de Relatórios, ranking de furos e pendências do espelho receberam as correções. app/ponto/services/gestao_he.py:533-557; app/relatorios/views.py:1761,1801-1826; app/relatorios/views_pend.py:101-107.
- Prévia TXT, Raio-X, retidos PDF e proposta HTML/CSV incluem a primeira conta ausente do mensal. app/folha/views.py:461,730,889,937; app/folha/retidos_pdf.py:53,74; app/folha/previa.py:68-73.
- A lista principal da Resolver mostra minutos de HE sem decisão de um dia. A exceção dada é compatível com a regra do total mensal e com o alcance financeiro da L-095. A redação geral da marca diária em x_1 e x_2 é mais ampla. app/docs/LEIS.md:115; app/chamados/services/resolver.py:75-83; app/chamados/services/resolver_caso.py:165; app/templates/chamados/resolver.html:88.
- Outro total mensal sem marca continua na pauta de dias em aberto. Trata-se de um ato pontual de deploy, destinado à fila abaixo. app/ponto/services/dias_em_aberto.py:115-141; app/pautas/management/commands/pauta_dia_em_aberto.py:34-51; app/config/crons.py:1390.

## 4. TXT, Gestão de HE e trava

- **TXT:** pelo diff, a instrumentação de emissores não altera os bytes. O gerador continua usando a apuração de leitura. O teste compara os bytes integrais sob a mesma tentativa, com rollback entre cliques, HE nova e mudança de veredito. app/folha/export.py:858-860; app/folha/views.py:263-315; app/folha/tests/test_txt_conta_pendente.py:145-224. Execução independente [nao verificado].
- **PDF:** com duas emissoras, as referências individuais são corretas e a seção das rubricas declara ambiguidade. A atribuição de cada rubrica a uma pessoa específica permanece indeterminada no arquivo Domínio. app/folha/validacao_pdf.py:103-128; app/folha/pdf_export.py:113-125.
- **Gestão de HE:** muda somente a disponibilidade do botão coletivo. Ele continua alcançando empresa, competência e busca, nos dois donos. O número anunciado corresponde ao universo do POST no mesmo estado dos dados. app/templates/ponto/gestao_he.html:63,80-85,349; app/ponto/views.py:600-603; app/ponto/services/gestao_he.py:413-416,455-460.
- **Trava:** mesmos predicados, mesma seleção por PK e mesma ordem Empresa → Colaborador → Evento. O `atomic(savepoint=False)` mantém a trava na transação exterior. app/chamados/reconciliador.py:1580-1584,1847-1854; app/ponto/services/fechamento.py:2531-2542. SQL executado [nao verificado].

## 5. Primeiro passo da subida

Provedores que precisam estar disponíveis antes dos consumidores, considerando também as interfaces ampliadas:

- `chamados.reconciliador`: `pedidos_financeiros_sem_baixa`, `dias_do_pedido`, `dias_da_obrigacao`; `ponto.registro_batida`: `obrigacoes_excepcionais`. app/ponto/services/conta_pendente.py:19-25.
- `ponto.services.conta_pendente`: `conta_pendente`, `RECUPERAVEL`, `ESGOTADA`. app/ponto/services/conta_pendente.py:4-8.
- `ponto.services.espelho`: `ROTULO_CONTA_CHEGANDO`, `marca_da_conta`, `contas_da_janela`, `conta_no_intervalo`, `conta_do_dia`. app/ponto/services/espelho.py:142-188.
- `folha.previa`: `contas_dos_itens`, `contas_da_competencia`; `folha.retrato_folha`: `linhas_com_conta`, `numero_do_retrato`, `contar_contas_do_retrato`. app/folha/previa.py:29-47; app/folha/retrato_folha.py:153-168.
- `relatorios.cartao_pela_celula`: `referencias_ausentes`, `divergencia` com novos argumentos; comando `cartao_x_txt_divergentes` com as opções novas. app/relatorios/cartao_pela_celula.py:221,236; app/relatorios/management/commands/cartao_x_txt_divergentes.py:16.
- Assinaturas compatíveis: `classificar_export`, `montar_linhas_export`, `aprovar_lote`, `espelho_do_colab`, `_coletar_dados_espelho_mes`, `contexto_calendario`, `saldo_banco_da_rescisao`. app/folha/export.py:804,883; app/ponto/services/fechamento.py:1658; app/ponto/services/espelho.py:1328; app/relatorios/pdf_espelho.py:316; app/colaboradores/services/calendario.py:365; app/folha/services/rescisao.py:73.

Estado efetivo dos módulos carregados no processo em produção [nao verificado].

## 6. Regressão, Proibido e fila

- Nenhuma infração adicional ao Proibido identificada no diff fornecido. A prova financeira reutiliza `fechamento_lido` e a montagem existente. app/relatorios/cartao_pela_celula.py:281-285; app/folha/views.py:263-315.
- Os cenários originais sem fotografia e sem pedido foram restaurados. A expectativa de tranca do teste vizinho foi substituída pela expectativa de período aberto, relacionada ao bloqueio 2. app/ponto/tests/test_tela_gestao_he.py:118; app/ponto/tests/test_tela_gestao_he_filtros.py:324; app/ponto/tests/test_recalculo_apaga_aprovacao.py:226-228.
- **Fila 1 — Code:** custo excepcional do juiz e dos calendários da auditoria. app/ponto/services/conta_pendente.py:65-73; app/relatorios/furos.py:169-193.
- **Fila 2 — Code:** conferência isolada PDF × espelho ainda sem declaração das contas pendentes. app/relatorios/management/commands/pdf_x_espelho_divergentes.py:58-69,113-114.
- **Fila 3 — Code:** qualificar o passivo mensal da pauta de dias em aberto. app/ponto/services/dias_em_aberto.py:115-141.

Identidade Git independente, execução da pista, suíte e situação em produção [nao verificado]. [nao verificado]

## 28/12 15:44 · sessao ba17f149244a · CENTRAL-DE-ACAO-LISTA-F4 · verificador · origem=Code

RESUMO: verde | fila 0 | commit 483f33d829567d47b5b85164ec7e13e5a9cc2a42 | proximo: RED-CERTO e mutantes | onde: app/chamados/tests/test_reconstruir_lista_resolver.py:204

**1. Mesmo retorno. SIM.** A conta, os recortes, a ordenação, o tratamento de retratos ausentes, empresas vazias e `hoje=None` foram preservados. `app/ponto/services/gestao_he.py:480-534` (comparação com x_1).
- A URL mantém a mesma rota, o mesmo `urlencode` e a ordem `empresa`, `mes`, `ano`, inclusive para identificadores inteiros grandes. `app/ponto/services/gestao_he.py:465-468`.

**2. Caminho inteiro.** Nenhuma dependência de rota ou template encontrada nos caminhos examinados.
- Montagem, partição e competência. `app/chamados/services/resolver.py:142-169`.
- Resposta composta e enriquecimento. `app/chamados/services/resolver.py:231-253`, `app/chamados/services/resolver_caso.py:395-448`.
- Os `reverse` da gaveta pertencem a outros caminhos. `app/chamados/services/resolver_caso.py:226,253,256,265,362`.
- Publicação, controle, confirmação e purga. `app/chamados/services/lista_resolver_lavrada.py:246-283,403-413,469-481`.
- A trilha eventualmente criada dispara um sinal que retorna na ausência de requisição POST. Nenhuma tarefa decorrente encontrada. `app/core/observ.py:152`, `app/chamados/signals.py:477-481`, `app/chamados/services/lista_resolver_lavrada.py:308-311`.

**3. Outros relógios.** Nenhum consumidor adicional encontrado. Os consumidores de produção identificados são a Central e Relatórios. `app/chamados/views.py:877-880`, `app/relatorios/views.py:46-52`.

**4. Leitores do campo `url`.** A tabela consome empresa, competência e pendências. Os templates continuam recebendo os endereços pelo serviço original. `app/chamados/services/resolver.py:70-84`, `app/templates/chamados/partials/_he_da_central.html:19`, `app/templates/relatorios/index.html:130-131`.

**5. O teste morde. SIM.** Executa o comando real com `--apply` nas duas URLconfs. Na base, a segunda execução alcançaria o `reverse` sem namespace `ponto`, reproduzindo x_2. Confere expressamente a linha de HE de 31 minutos, a igualdade dos campos gravados e o controle completo. `app/chamados/tests/test_reconstruir_lista_resolver.py:46-49,204-219`, `app/config/urls_core.py:4-7`.

**6. Entre merge e recarga.**
- A lista antiga consegue chamar o serviço novo pela assinatura preservada. Uma execução antiga do relógio no core continua sujeita à queda original. `app/ponto/services/gestao_he.py:459-468`.
- Lista nova com serviço antigo daria `AttributeError`. Contudo, a lista é carregada durante `AppConfig.ready()`, antes das chamadas preguiçosas ao serviço. Após o merge concluído, não identifiquei produtor dessa combinação nos processos inicializados. `app/chamados/apps.py:8-10`, `app/chamados/signals.py:16`, `app/chamados/services/lista_resolver_lavrada.py:140-141`.
- A janela de escrita física dos arquivos durante o merge é [nao verificado].

**7. Testes vizinhos.** Nenhum afrouxamento identificado em x_1. Os dois dublês mudaram de função e conservaram as asserções. `app/chamados/tests/test_lista_resolver_lavrada.py:73-80`, `app/chamados/tests/test_resolver_lavrado.py:375-384`.

**Portão 7b:** nenhum achado bloqueante identificado. `CLAUDE.md:166-173`. Hash e base não conferidos independentemente por Git, execução dos testes, mutantes e resultado pós-publicação [nao verificado]. [nao verificado]

## 28/12 15:42 · sessao 91ed526cbb64 · TXT-RESCISAO-DOMINIO · verificador · origem=Code

RESUMO: vermelho | divergencias 1 | observacoes 5 | proximo: ajustar o rito da quarta volta | onde: .claude/skills/cura-e-selos/SKILL.md:52

**DIVERGENCIA 1:** O aval permite “mais uma volta em cópia” (x_1_aval.txt:1). A regra exige escalonar ao opus após três voltas Codex, em leitura distinta da final. A terceira já consta em app/docs/RELATO.md:27162.
Correção mínima: acrescentar o escalonamento ao opus, preservando o escopo dos três casos. .claude/skills/cura-e-selos/SKILL.md:51-54.

**OBSERVACOES**
1. Escopo, recusas, fila dos dois casos restantes, ordem e condição de subida conferem com o aval. x_1_aval.txt:1; x_2_a_pergunta.txt:1.
2. Reservar os mutantes para a cadeia que abre a leitura final. app/docs/CORTES.md:921.
3. Cumprir o censo obrigatório e o verificador de import tardio antes da reserva da VM. CLAUDE.md:177; app/docs/CORTES.md:2385-2386.
4. A suíte inteira pela volta_intermediaria exige `--motivo "pouso TXT-RESCISAO-DOMINIO"`; o APROVA-DIFF deve corresponder ao diff efetivo. bin/volta_intermediaria.sh:35-36; bin/disjuntor.py:2581.
5. A sonda registra 173 desligados inicialmente, depois 134 montagens e 38 erros, com 54 recusas entre as montagens. Conferir o universo e distinguir recusas legítimas de erros no dia da subida. x_4_as_medidas.txt:4,12-16.

**NAO VERIFICADO:** o aval de 15:40 e a pergunta de 15:33 nos documentos da cópia, o hash independente, o código da volta 3 e a incidência produtiva dos cinco casos. [nao verificado]

## 28/12 15:35 · sessao deeab5f23ec4 · CENTRAL-DE-ACAO-LISTA-F4 · construtor · origem=Code

RESUMO: verde | produto 10 de 10, teste 37 de 45 | proximo: Code executar RED-CERTO, mutantes e suíte | onde: app/ponto/services/gestao_he.py:470

1. Conta única por competência, sem URL. `app/ponto/services/gestao_he.py:470`
2. Endereço gerado pelo serviço, preservando os parâmetros e sua ordem. `app/ponto/services/gestao_he.py:459`
3. Relógio e dois dublês atualizados, com asserções preservadas. `app/chamados/services/lista_resolver_lavrada.py:141`, `app/chamados/tests/test_lista_resolver_lavrada.py:73`, `app/chamados/tests/test_resolver_lavrado.py:375`
4. Teste de reconstrução com HE real, igualdade das linhas publicadas e controle completo. Mutante: restaurar a chamada a `pendentes_na_central`, provocando `NoReverseMatch`. `app/chamados/tests/test_reconstruir_lista_resolver.py:204`
5. Teste de equivalência dos retornos e delegação da conta. Mutante: remover a atribuição da URL, provocando falha ao extrair o endereço. `app/chamados/tests/test_atalho_he_na_central.py:171`

Diff entregue nos seis arquivos autorizados, sem commit. [nao verificado]

Execução dos REDs, mutantes, suíte e comportamento em produção [nao verificado]. [nao verificado]

_8019 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
