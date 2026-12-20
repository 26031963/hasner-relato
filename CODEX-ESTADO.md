# CODEX-ESTADO

> Ultima resposta processada: **20/12/2026 07:56** · publicado em **20/12/2026 07:57** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 20/12 07:56 · sessao b4fafb04c59d · PILHA-DA-BATIDA-RECALCULO-INLINE · leitura · origem=Code

RESUMO: achado | proximo: RED de contagem e paridade da leitura de destinos ocupados | onde: app/chamados/services/disputa_emissao.py:230

## 1. Onde estão as consultas

Os maiores sítios de x_1, por cadeia de chamada:

| Cadeia | Consultas | Repetidas |
|---|---:|---:|
| Órfãs → reatar → derivar → `exists` (`disputa_emissao.py:232`) | 7.851 | 6.277 |
| Órfãs → reatar → derivar → dia da célula (`juizes.py:103`) | 2.571 | 2.357 |
| Órfãs → reatar → derivar → chamados vivos (`disputa_emissao.py:206`) | 810 | 775 |
| Mensal → rubricas → intervalo → escala (`escala/utils.py:2341`) | 1.119 | 1.119 |
| Mensal → rubricas → previsto → escala (`escala/utils.py:2341`) | 1.119 | 1.110 |

A cadeia do derivador concentra **9.409 das 23.786 consultas repetidas (39,6%)**. `x_1_placar.txt:4–5`

| Fase | Tempo | Participação |
|---|---:|---:|
| Mensal | 46,26 s | 41,99% |
| Cartório | 30,59 s | 27,77% |
| Resto | 30,57 s | 27,76% |
| Emissão | 1,51 s | 1,37% |
| DiaPago | 0,98 s | 0,89% |
| Trava Empresa | 0,25 s | 0,22% |
| Push mock | 0 s | 0% | [nao verificado]
| Total | 110,16 s | 100% |

Fonte: `x_1_placar.txt:1`. Tempo individual dos sítios SQL e economia em segundos [nao verificado].

## 2. O que o derivador lê

- Uma consulta inicial aos chamados do colaborador em `VIVOS`, excluindo `disputa_supervisao`. `app/chamados/services/disputa_emissao.py:202–206`
- Por chamado compatível com o motivo, consulta a existência de pergunta com aquele destino, mesmo motivo e `materializada_em IS NULL`, inclusive de outra disputa. `app/chamados/services/disputa_emissao.py:215–233`
- Somente após passar essa guarda, consulta o dia do fato. Pode ler célula, batida, disputa, perguntas e histórico. `app/chamados/juizes.py:51–87,102–174`
- Havendo múltiplos candidatos, consulta os turnos abertos para desempatar. `app/chamados/services/disputa_emissao.py:131–167,239–248`

A guarda de existência pode ser alimentada de uma vez por chamada. A leitura da célula também admite alimentação conjunta dos chamados. Existe `dias_do_fato` para leitura em lote, cuja avaliação antecipada exigiria conferir a paridade das exceções e dos degraus percorridos. `app/chamados/juizes.py:177–238`

Preservar a ordem **motivo → ocupação → dia → desempate**, inclusive a ausência de consulta de ocupação quando nenhum motivo casa. Uma escrita concorrente pode alterar a fotografia observada entre consultas. O derivador não adquire trava própria, e a equivalência diante de escritas concorrentes e falhas SQL intercaladas está [nao verificado]. `app/chamados/services/disputa_emissao.py:195–258`

## 3. Quem chama e onde repete

- Batida → reconciliador → órfãs → `reatar_pergunta_orfa`: uma derivação por pergunta selecionada naquela passagem. **810 derivações medidas, média de 11,91 por batida.** `app/ponto/signals.py:245–255` · `app/chamados/reconciliador.py:1868–1878,1966–2023` · `x_1_placar.txt:4`
- `gerar_perguntas_disputa`: deriva por motivo e pode chamar o reatamento após criar a pergunta órfã. `app/chamados/services/disputa_emissao.py:434–436,472–498`

O conjunto de chamados vivos é relido para cada pergunta, inclusive perguntas da mesma disputa. Quantas vezes a mesma pergunta ou disputa foi visitada nas 68 batidas [nao verificado].

**Há escritas entre derivações:** reapontamento, materialização e reemissão podem modificar destino, carimbo e estado. A costura relê sob trava. `app/chamados/reconciliador.py:1174–1237,2085–2137` · `app/chamados/services/fio.py:1023–1053,1174–1183,1252–1261`

## 4. Primeira fatia única

`app/chamados/services/disputa_emissao.py::_derivar_chamado_destino`

Na primeira passagem elegível, ler de uma vez os IDs dos chamados vivos ocupados por perguntas com:

- `chamado_destino_id` pertencente aos chamados carregados.
- `motivo` igual ao solicitado.
- `materializada_em IS NULL`.

Usar pertencimento ao conjunto local de IDs para a guarda da linha 230. Conservar a consulta ao dia e o desempate atuais. `app/chamados/services/disputa_emissao.py:202–258`

**Economia esperada:** 7.851 − 810 = **pelo menos 7.041 consultas** na cadeia das órfãs, aproximadamente 103,5 por batida e 16,3% do total de x_1. A conta pressupõe até uma consulta de ocupação por derivação. Economia efetivamente obtida [nao verificado]. `x_1_placar.txt:1,4`

A candidata supera em quantidade de consultas a fatia de 272 releituras de DNA investigada em x_2. `app/escala/utils.py:1545–1546` · `x_1_placar.txt:1`

## 5. Censo

### Escritores

| Campo | Escritores localizados |
|---|---|
| `chamado_destino` | Nascimento/reuso e reapontamento. `app/chamados/models.py:3657–3685` · `app/chamados/services/fio.py:1258–1261`. Exclusão com `SET_NULL` em `models.py:4303–4308`. |
| `motivo` | Nascimento. `app/chamados/models.py:3020,3674`. |
| `materializada_em` | Escrita do carimbo e descarimbo em lote. `app/chamados/models.py:3796–3800,4105–4107`. |
| `status_local` | Nascimento e `_gravar_estado`. `app/chamados/models.py:261,337,1196`. |

Guardas estáticas dos escritores existentes em `app/core/tests/test_contract_escritores_estado.py:61,85–95,203` e `app/chamados/tests/test_selo_status_so_pelas_portas.py:28–48,340–363,411–462`.

### Leitores

Inventário dos principais sítios explícitos dos campos da fatia:

- Costura, dedup e emissão — `app/chamados/models.py:394,1600,1700,3716,4028–4037` · `app/chamados/services/disputa_emissao.py:232,860,1196,1235,1500–1502,2216–2217` · `app/chamados/services/fio.py:81,178–181,288–290,2577,2658–2662`.
- Julgamento, reconciliação e materialização — `app/chamados/juizes.py:273,300,735,769–800,916–931,1582,1698,2329,2645` · `app/chamados/reconciliador.py:735,747,807,1361,1970,2022` · `app/chamados/services/materializacao.py:151–152,1138,1300,1800,1880,1922,2373,2402`.
- Validação e Cartório — `app/chamados/services/validacao.py:254,462,561,687,1305` · `app/ponto/services/cartorio.py:152,1631,1969,1989`.
- Fila, apresentação e signals — `app/chamados/services/fila.py:126` · `app/chamados/services/painel.py:67,155,189,213–224` · `app/chamados/signals.py:76,200,216,319,388`.

O inventário existente das leituras de carimbo cru registra expressamente o derivador como leitura para dedup. `app/chamados/tests/test_contract_leitores_vitalidade.py:115,364`. Fechamento exaustivo de todos os consumidores dos quatro campos, inclusive leituras dinâmicas [nao verificado].

### Laços semelhantes

- `app/chamados/services/disputa_emissao.py:1191–1237` — consulta perguntas por chamado em dois laços, com possibilidade de escrita entre eles.
- `app/ponto/management/commands/reconciliar_fantasmas.py:167,196–201` — consulta por chamado, com filtro adicional de disputa aberta.
- `app/ponto/services/cartorio.py:152,1631,1969,1989` — alimentação conjunta já existente.

## 6. REDs e mutantes

**RED de volume:** oito chamados compatíveis, em dias distintos, um único destino correto. Capturar SQL e exigir uma consulta de ocupação, com retorno exato `(chamado, dia)`. Hoje o código executa oito. `app/chamados/services/disputa_emissao.py:206–239` · fixture em `app/chamados/tests/test_selo_mapa_motivos_do_dia.py:47–56`.

| Caso de paridade | Mutante individual |
|---|---|
| Pergunta viva já pendurada, inclusive de outra disputa | Retirar guarda de destino ou acrescentar filtro de disputa |
| Dois motivos pendurados no mesmo chamado, terceiro livre | Retirar filtro de motivo |
| Pergunta materializada libera destino | Retirar filtro de carimbo nulo |
| Chamado terminal, de outro colaborador ou `disputa_supervisao` | Retirar cada filtro isoladamente |
| Categoria incompatível | Retirar teste de pertencimento ao motivo | [nao verificado]
| Dois candidatos do mesmo dia | Escolher o primeiro sem desempatar |
| Chamado sem dia, candidato único | Exigir dia do chamado |
| Data da pergunta diferente do contexto | Inverter prioridade |
| Candidato ocupado ou incompatível cujo juiz de dia levantaria exceção | Antecipar avaliação do dia |

Base: `app/chamados/services/disputa_emissao.py:195–258`. Controles existentes em `app/chamados/tests/test_selo_mapa_motivos_do_dia.py:97–143`, `test_selo_desempate_destino.py:86–127` e `test_selo_derivacao_pela_data_da_pergunta.py:80–108`.

Execução dos REDs e mutantes [nao verificado].

## 7. Arquivos e cruzamentos

Arquivos candidatos:

- `app/chamados/services/disputa_emissao.py:230`
- `app/chamados/tests/test_selo_mapa_motivos_do_dia.py:47`

Pelo filtro exato de caminho de x_3, `disputa_emissao.py` cruza, entre outras, as famílias `diff-abono-*`, `diff-ramo2-*`, `wt-codex-bug-orfao-com-par-*`, `wt-orfpar-rec-*`, `wt-codex-intervalo-pre-assinalado-contrato-*`, `wt-intervalo-*`, `wt-codex-p14-*`, `wt-p14-*`, `wt-codex-reabrir-questionario-*` e `wt-reabrir-rec-*`. A lista integral corresponde às entradas desse caminho em `x_3_copias_que_tocam.txt`. Obra viva, sobreposição de hunks e cruzamento do arquivo de teste [nao verificado]. [nao verificado]

**Perguntas de lei: 0.**

Leitura concluída sem alteração de arquivos.

## 20/12 07:55 · sessao 57614293a6c7 · - · - · origem=Ronald (tmux)

Censo estático concluído e enviado ao agente principal.

- `chamado_destino`: nascimento/reuso e reapontamento, com `SET_NULL` na exclusão. `app/chamados/models.py:3657,3674,4303`; `app/chamados/services/fio.py:1258`.
- `motivo`: nascimento da pergunta. `app/chamados/models.py:3020,3674`.
- `materializada_em`: porta do carimbo e descarimbo em lote. `app/chamados/models.py:3796,4001,4107`.
- `status_local`: transição e nascimento. `app/chamados/models.py:261,337,1037,1070,1196`.
- Laços análogos no repasse consultam enquanto também escrevem. `app/chamados/services/disputa_emissao.py:1191–1237`.

Leitores detalhados enviados por arquivo. Escritores dinâmicos externos e execução dos selos [nao verificado].

## 20/12 07:54 · sessao dac1c7435499 · - · - · origem=Ronald (tmux)

- Chamadores diretos de `_derivar_chamado_destino`: emissão por motivo (`app/chamados/services/disputa_emissao.py:434,436`) e reate individual (`app/chamados/reconciliador.py:2022`). O primeiro pode chamar novamente pelo reate após criar uma pergunta órfã (`disputa_emissao.py:472–498`).
- A batida dispara a varredura (`app/ponto/signals.py:245–255`), que reata uma vez cada pergunta selecionada (`app/chamados/reconciliador.py:1966–1997`). Os 810 SELECTs de vivos registrados em x_1 correspondem a aproximadamente 11,91 derivações por batida nessa cadeia (`disputa_emissao.py:206`). Distribuição individual e total das demais cadeias [nao verificado].
- A lista de chamados vivos é relida para cada pergunta, inclusive perguntas da mesma disputa. Entre perguntas podem ocorrer costura, materialização, fechamento e reemissão (`reconciliador.py:2085–2137,1174–1237`). A releitura do status sob trava também protege a costura concorrente (`app/chamados/services/fio.py:1023–1053,1174–1183`). Identidades concretas repetidas em x_1 [nao verificado].
- A menor fatia é carregar uma vez por derivação os destinos ocupados por perguntas do mesmo motivo e `materializada_em IS NULL`, mantendo a elegibilidade por categoria e a consulta ao dia na ordem atual (`disputa_emissao.py:208–238`). Economia estimada de pelo menos 7.041 consultas nessa cadeia, calculada por 7.851 − 810. Economia aferida e equivalência sob escritas concorrentes [nao verificado].

## 20/12 07:54 · sessao 2571f5e6093c · - · - · origem=Ronald (tmux)

**RED de volume:** adaptar a fixture de `app/chamados/tests/test_selo_mapa_motivos_do_dia.py:47–56`, criando oito chamados elegíveis, em datas distintas, com um único destino correto. Exigir uma consulta à guarda de ocupação e o mesmo `(pk, data)`. Hoje são oito consultas pela execução de `exists()` dentro do laço. `app/chamados/services/disputa_emissao.py:206–239`. Execução [nao verificado].

**Paridade e mutantes individuais:**

- Retirar filtro por destino ou restringir à disputa atual: pergunta pendurada por outra disputa deve continuar bloqueando. `app/chamados/tests/test_selo_mapa_motivos_do_dia.py:97–104,122–130`.
- Retirar filtro por motivo: motivo irmão deve passar. Dois motivos pendurados devem bloquear individualmente, deixando um terceiro livre. `app/chamados/services/disputa_emissao.py:218–233`.
- Retirar filtro por materialização: pergunta carimbada deve liberar o destino. `app/chamados/tests/test_selo_mapa_motivos_do_dia.py:132–143`.
- Retirar filtro de categoria, colaborador ou status: respectivos candidatos indevidos devem continuar excluídos. `app/chamados/services/disputa_emissao.py:202–217`.
- Inverter prioridade das datas ou aceitar divergência: testes existentes em `app/chamados/tests/test_selo_derivacao_pela_data_da_pergunta.py:80–108` e `app/chamados/tests/test_c5_fabrica.py:23–29`.
- Exigir dia do chamado: candidato único sem dia continua aceito, retornando a data da pergunta ou `None` quando ambas faltam. `app/chamados/services/disputa_emissao.py:235–258`.
- Escolher arbitrariamente entre dois candidatos: preservar recusa sem desempate e seleção pelo turno verdadeiro. `app/chamados/tests/test_selo_desempate_destino.py:86–127`.
- Antecipar juiz do dia: testar que candidatos incompatíveis ou ocupados jamais chegam a `dia_do_fato`, inclusive quando a avaliação levantaria exceção. `app/chamados/services/disputa_emissao.py:216–235`.

Manter a guarda por carimbo cru dentro da função conserva a exceção já cadastrada no teste de vitalidade. `app/chamados/tests/test_contract_leitores_vitalidade.py:115`.

## 20/12 07:52 · sessao 2dc43f3aa00b · INTERVALO-PRE-ASSINALADO-CONTRATO · leitura · origem=Code

RESUMO: bloqueia 7 | proximo: fechar contrato de consumo f21 e escrever os REDs pela regra | onde: app/ponto/calculador/regras.py:846

## 1. O que os zeros medem

| Bloqueio | Interpretação do zero |
|---|---|
| B3 | Depende de identidades escalares previamente gravadas. A sonda não simula sua publicação antes de consultar o lastro. Ausência após o pouso [nao verificado]. `app/ponto/juiz_batida.py:267–278`, `app/ponto/services/lastro.py:76–81`. |
| B4 | Zero de candidatos no recorte observado. A sonda simula a versão 6, portanto sua ausência no ar não explica isoladamente o zero. Quantidade de competências entregues alcançáveis pelo bump [nao verificado]. `app/ponto/services/cartorio.py:165,1681`. |
| B5 | Zero no lote ordinário, com impressão diferente. Não cobre todos os futuros fatos novos nem relavraturas com impressão igual. `app/ponto/services/cartorio.py:1685–1689,1714–1736`. |
| B6 | Zero da divergência financeira projetada em comercial normal com P0. A sonda executa a candidata, inclusive a dedução escalar. Ausência de cadastro produtor [nao verificado]. `app/escala/utils.py:2495`, `app/ponto/motor_calculo_v2.py:3891`. |
| B7 | Zero do predicado estreito de período único, colapsado e com desconto positivo. Ausência nas demais composições [nao verificado]. `app/ponto/calculador/alimentacao.py:635–646`. |

A fase financeira registra ainda 524 ocorrências sem projeção e duas recusas de procedência. Os zeros são condicionais à cobertura da sonda. `x_3_alcance.md:9–13`.

## 2. Decisão de escopo

**DECIDIDO PELA LEI-AKITA 2 e pelo PRINCÍPIO — redesenhar o consumo existente | contestável.** B1 alcança 5 colaboradores, 5 dias e 228,48 minutos. B2 alcança 9 colaboradores, 32 dias e 4.067,72 minutos. São 12 colaboradores distintos conjuntamente. A obra supera a ENTRADA-DE-OBRA. `x_3_alcance.md:9–11`, `CLAUDE.md:233–238`, `app/docs/CORTES.md:717`.

| B | Destino |
|---|---|
| 1 e 2 | Ficam pela divergência medida entre leitores. `x_3_alcance.md:10–11` |
| 3 | Fica. Regressão da identidade escalar. Curar os leitores. `lastro.py:76–81` |
| 4 | Fica. Regressão do bump 6. Curar a guarda compartilhada, preservando a atualização do estoque aberto. `cartorio.py:1435–1439` |
| 5 | Fica. Regressão temporal. Retirar a autorização escalar pelo horizonte de emissão. `cartorio.py:1714` |
| 6 | Fica a divergência criada pela classe escalar P0. Resolver pelo consumo da HE publicada, conforme a ressalva abaixo. `motor_calculo_v2.py:3891`, `regras.py:906` | [nao verificado]
| 7 | Fica. Regressão da reaplicação da decisão anterior ao bloqueio. Retirar essa contribuição financeira. `alimentacao.py:639` |

O alcance zero não dispensa as regressões da candidata. `CLAUDE.md:162–169`.

Saem do escopo a mudança para HE por jornada, a cura da pausa entre pares do 12x36 e o passado por mudança de regra. Seus destinos são a lista ao DP ou decisão prevista no encerramento da PAR, a INTERVALO-12X36-PAUSA-ENTRE-PARES e o BACKFILL-UNICO, respectivamente. `app/docs/CORTES.md:712–713`, `app/docs/BACKLOG.md:2141,2439,1101`.

## 3. B1 e B2 na main

- **B1:** `regras.py::do_dia` recalcula a intra da folga pelo vão agregado. Deve ler o déficit já valorado por período pelo `periodos_do_dia`. O defeito sobreviveu à f19. Sua presença exata na main [nao verificado]. `app/ponto/calculador/regras.py:846,891`.
- **B2:** `do_dia` e `periodo.py::reler` recalculam HE pelo total diário. Devem consumir a HE por período publicada pelo motor. A divergência histórica da releitura está documentada antes da obra. Sua incidência exata no DiaPago oráculo da main [nao verificado]. `app/docs/RELATO-ARQUIVO.md:659–661`, `app/ponto/motor_calculo_v2.py:2195–2220`.

## 4. Contrato f21

Os caminhos abaixo são relativos a `app/`.

| Arquivo::função | Consumo e retirada |
|---|---|
| `ponto/calculador/regras.py::do_dia` | B1. Consumir `valoracoes_intervalo` antes da bifurcação da folga. Retirar a segunda conta do déficit quando já valorado. Preservar a partição FT. `:802–899` |
| `ponto/calculador/alimentacao.py::rubricas_por_dia`, `regras.py::do_dia`, `periodo.py::reler` | B2/B6. Consumir a HE publicada dos períodos, incluindo zero afirmado, faixas e subconjuntos noturnos. Retirar a derivação concorrente nos períodos já julgados. `alimentacao.py:149–158,714–720`, `regras.py:903–916`, `periodo.py:880–909` |
| `ponto/services/lastro.py::julgar`, `_texto_da_nota`, `marcos_inexistentes` e `relatorios/dia_da_frota.py::_faltando` | B3. Ler identidade integral, motivo e testemunha da ata. Retirar a exclusão escalar por `hora=None`. `lastro.py:76–81,100–118,184–225,347–359,445–467`, `dia_da_frota.py:23–25` |
| `ponto/services/cartorio.py::_julgar_colab_corpo` | B4/B5. Ler `competencia_do_dia_entregue`, `houve_fato_novo` e `_regra_do_dia`. Retirar o condicionamento da proteção às identidades especiais e o uso do horizonte de emissão para publicação escalar. Conservar travas e fato novo legítimo. `:390–436,1062–1099,1418–1439,1714–1736` |
| `ponto/calculador/alimentacao.py::segmentos_do_motor`, `rubricas_por_dia` | B7. Respeitar o bloqueio já publicado pelo motor. Retirar da contribuição valorativa o período bloqueado, preservando o relato da pendência. `:106–108,168–175,581–589,635–646` |

**Motor:** mudar `MotorComercial.calcular_mes:3891` para veto de HE quando P0 **PRECISA DE !**. O aval de 10/12 cobre o escopo da pausa, e o corte posterior de 18/12 restringe intervenções no motor a casos reais. Não há cobertura literal para esse veto. `app/docs/PROMPTS.md:3700`, `app/docs/CORTES.md:767`, `CLAUDE.md:191–192`.

Há caminho sem tocar o motor, consumindo a HE do escritor existente também no B6. O A10 trata HE zero sem vigência como convenção importada. Sua extensão ao cadastro vigente com P0 não tem lei demonstrada. O corte E1c inclusive proíbe o `continue` no tratamento do previsto zero. `app/ponto/tests/test_o280_bateria_da_lei.py:3971–3992`, `app/docs/PROMPTS.md:3148`.

## 5. Casos antes do código

Valores em minutos. T = trabalhado, I = intra indenizada.

| B | Cadastro e batidas | Gabarito |
|---|---|---|
| 1 | Comercial 6x1, 07–15, folga em feriado, sem pausa cadastrada. E17/S18:30/E22/S05 D+1 | T510, I60, HE100 450, sendo 420 noturnos de relógio. Adicional noturno 480 legais em CLT. `app/docs/LEIS.md:85,120`, `app/docs/PROMPTS.md:2956`, `app/ponto/tests/test_feriado_sem_limite_do_suprimido.py:310–314` |
| 2 | 12x36 07–19, duração60, flag falsa, janela desligada. E07:30/S17:30/E18:40/S21:10 | P660, T750, I60, HE0 pelo julgamento conservado por período, N0. `app/docs/CORTES.md:713`, `app/ponto/motor_calculo_v2.py:2195–2220` |
| 3 | 07–16, duração60 sem trilha. E07/S16, depois S12:40/E13:40 | T480, I0, HE0, N0. Duas perguntas escalares. Respostas 12/13 permanecem divergentes em 40 minutos, com testemunhas identificadas. `app/docs/LEIS.md:79–82`, `app/ponto/tests/test_intervalo_regressoes_f20.py:274–305` |
| 4 | Competência 11 entregue, fixo 07–16, pausa12–13 e quatro batidas coincidentes | T480, I0, HE0, N0. Fotografia entregue idêntica diante do bump. `app/docs/CORTES.md:767`, `app/docs/LEIS.md:80–82` |
| 5 | Comp10, 14/10, 07–16, duração60, E07 e posterior S16 | Devido pela regra T480, I0, HE0, N0. Relavra pela versão4 sem identidade escalar nova. Valor histórico efetivo [nao verificado]. `app/docs/LEIS.md:82,147`, `app/ponto/services/cartorio.py:165,1714` |
| 6 | Comercial 07–12, duração300, flag falsa, janela desligada, E07/S13 | P0, T60, I0, N0. HE60 publicada pelo mensal, a conservar no contrato de consumo. Lei que imponha HE0 nesse cadastro válido [nao verificado]. `app/docs/LEIS.md:82`, `app/docs/PROMPTS.md:3148`, `app/ponto/motor_calculo_v2.py:3891–3905` |
| 7 | Mesmo cadastro, feriado fora de folga, janela ativa, sem autorização ou recorte | T0, I0, HE0, N0, pendência60 pelo bloqueio vigente. `app/docs/LEIS.md:117`, `app/ponto/motor_calculo_v2.py:1650–1712` |

**Preservações obrigatórias:** duas pausas, virada comercial, dobra composta, crédito de jornada aberta, desconto diurno de duração escalar, testemunhas, estoque aberto idempotente, A10 e encerramento do vínculo. `app/ponto/tests/test_intervalo_regressoes_f20.py:144–188,274–415`, `app/ponto/tests/test_esmeril_espelho.py:199`, `app/docs/PROMPTS.md:3700`.

**Propriedades fixas:** partes somam o total, idempotência, previsto independente do realizado, leitores coerentes, juiz único, exportadas intocadas, DIFF 10/11/12 por dono, inteira e opus final. `CLAUDE.md:42–49,171–174`, `app/docs/CORTES.md:767`.

Nenhum arquivo criado, editado ou apagado.

## 20/12 07:51 · sessao b8587c5ec8ec · - · - · origem=Ronald (tmux)

- **B1:** `app/ponto/calculador/regras.py:844–853` recalcula indevidamente a intra. Deve consumir a valoração por período já recebida em `alimentacao.py:717–720`, compartilhando o consumo de `regras.py:883–899`. Preservar a partição de folga. Diferença na main exata [nao verificado].
- **B2:** `regras.py:903–916` e `periodo.py:880–909` derivam HE pelo agregado. Consumir os créditos publicados por período, já transportados em `alimentacao.py:145–158,715`. A divergência histórica v2/v3 está registrada em `app/docs/RELATO-ARQUIVO.md:659–661`. Preservar HE por período conforme `app/docs/CORTES.md:713`. A divergência exata do DiaPago oráculo na main [nao verificado].
- Ambos ficam na cura do consumo. Juntos atingem 12 colaboradores distintos, ultrapassando o limite da obra (`x_3_alcance.md`, `CLAUDE.md:233–238`). A mudança de HE por jornada pertence à matéria de `app/docs/BACKLOG.md:2439`, cuja PAR encerrou conforme `CORTES.md:712–713`.
- **Caso B1:** 6x1 CLT 07–15, folga-feriado, sem intervalo cadastrado, E17/S18:30 E22/S05+1. T510, I60, HE50 zero, HE100 feriado450, HE100 noturna420, adicional noturno480 minutos legais. `app/docs/LEIS.md:79–80,85–86,120`, `app/docs/PROMPTS.md:2956`.
- **Caso B2:** 12x36 07–19, pausa duração60, flag falsa, janela HE desligada, E07:30/S17:30 E18:40/S21:10. P660, T750, I60, HE0, noturno0. `app/docs/CORTES.md:713`, `app/docs/LEIS.md:79–82`.
- Preservar duas pausas, virada comercial, dobra composta e F10h fora da obra. `app/ponto/tests/test_intervalo_regressoes_f20.py:144–188`, `app/docs/BACKLOG.md:2141`.
- Em B6, a guarda de P0 precisa alcançar `motor_calculo_v2.py:3891`. **PRECISA DE !**. A igualdade da duração com o bruto é atualmente admitida; tornar a comparação estrita para evitar P0 ampliaria a fronteira da lei vigente. `app/ponto/juiz_batida.py:262–264`, `app/docs/CORTES.md:719,767`. Caminho equivalente sem motor [nao verificado].

## 20/12 07:51 · sessao 8cdd3de77306 · FILA-LIVRE · leitura · origem=Code

RESUMO: achado | proximo: medir o push duplo no HOST e as divergencias do BO na leitura | onde: app/ponto/views.py:2695-2701, app/folha/retrato_folha.py:580-608

## 1. Situação das sete linhas, por ordem de abertura

| Ordem | Linha | Situação | Decisão ou medida existente |
|---:|---|---|---|
| 1 | A4-PUSH-FILA-DO-VERIF-PB2 | **SEM NUMERO**, exceto API | «item da API medido 20/12: 0 reaberturas, 0 colabs, nao abre». Os demais itens aguardam medida. `linhas.md:1` | [nao verificado]
| 2 | BO-ROTULO-FILA-DO-LAUDO-J1 | **SEM NUMERO** | Sete itens identificados, com alcance ainda [nao verificado]. `app/escala/services/cadastro_realidade.py:1136-1138` |
| 3 | A4-HISTORICO-FILA-DO-OPUS | **SEM NUMERO** | «fila, junto da A4-PUSH-E-BOTAO-DA-ESPERA». `linhas.md:2` | [nao verificado]
| 4 | PORTA-DE-[nome]-LE-A-TRANCA | **Decidida** | «espera censo dos emissores». 58 casos em três colaboradores. `linhas.md:4` |
| 5 | DIAPAGO-ABONADOS-ACEITA-NULO | **Decidida** | «espera JUSTIFICATIVA-PAGA-O-PERIODO». Um colaborador, cinco dias com zero sem ata, zero leitor somando. `linhas.md:7` |
| 6 | JUIZ-NOVO-SEM-FRASE-NO-CORTES | **Decidida** | Baixada, selo rc=0 nesta árvore, conforme coleta de 20/12 às 05:48. `x_2_decidido_e_molde.md:8` |
| 7 | CORTES-RECEBIDO-FORA-DA-PAUSA | **Decidida** | Baixada, selo rc=0 nesta árvore, conforme a mesma coleta. `x_2_decidido_e_molde.md:8` |

O pouso informado de BO-ROTULO-FILA-DO-VERIF-C6 corresponde a outra linha, identificada nominalmente no despacho. A abertura de J1 continua [nao verificado]. `x_2_decidido_e_molde.md:11-12` [nao verificado]

## 2. Critério de entrada

A entrada exige defeito existente, alcance medido e impossibilidade de resolver por cadastro ou aviso simples. Com menos de dez colaboradores e sem dinheiro errado exportado, cabe cadastro ou lista ao DP. `CLAUDE.md:233-238`

As sondas usam três unidades:

- Colaboradores distintos.
- Datas distintas e pares colaborador/data distintos.
- Competência obtida por `janela_atual`, respeitando o corte empresarial. Entrega da competência obtida por `competencia_entregue`. `app/ponto/janelas.py:66-76`, `app/folha/export.py:668-708`

A existência de exportação vigente permite identificar exposição financeira. A comprovação de valor divergente exige também a comparação real do TXT. `app/folha/export.py:743-788`, `app/folha/services/vigia_txt.py:120-193`

## 3. A4-PUSH-FILA-DO-VERIF-PB2 [nao verificado]

### Medida disponível

| Mês de criação | App | PWA iOS | Plataforma vazia | Total de chamados |
|---|---:|---:|---:|---:|
| 2026-09 | 55 | 1 | 0 | 56 |
| 2026-10 | 100 | 8 | 2 | 110 |
| 2026-11 | 123 | 12 | 0 | 135 |
| 2026-12 | 81 | 2 | 0 | 83 |
| Total | 359 | 23 | 2 | 384 |

Fonte dos números fornecidos — `x_2_decidido_e_molde.md:21`.

São 153 colaboradores distintos no universo inteiro, dos quais 138 classificados como app, 14 como PWA iOS e um com plataforma vazia. A distinção da porta efetivamente utilizada, os dias ocupados por competência e o dinheiro errado exportado permanecem [nao verificado]. `app/chamados/models.py:54-58`, `app/colaboradores/models.py:389`, `x_2_decidido_e_molde.md:21`

### Medidas e cortes

| Item | Medida da entrada | Corte e destino | Cura estimada |
|---|---|---|---|
| 1.1 API | Zero reaberturas, zero colaboradores | Já decidido. Sem obra | `app/api/views.py:1819-1827` |
| 1.2 Push duplo | Chamados nascidos durante submissões web, cruzados pelo `ausencia_id`. Dias via `dias_da_ausencia` | ≥10 colaboradores atingidos pelo caminho duplicado e defeito estrutural confirmado admite obra. Abaixo disso, aviso ou lista | `app/ponto/views.py:2695-2701`, selo `test_push_diz_a_espera.py` |
| 1.3 Espera manual | Reaberturas por estado auditado e ausências geradas por declaração de falta. Comparação com `ESPERA` | ≥10 colaboradores com mensagem efetivamente incoerente admite obra conjunta com Histórico | `app/ponto/views.py:2704-2706,2741-2744`, `app/chamados/services/materializacao.py:1087-1095` |
| 1.4 Histórico | Colaboradores com formulário editável e histórico, dias da linha do tempo | ≥10 colaboradores com perda efetiva de edição admite obra. População potencial isolada pede investigação | `app/templates/ponto/partials/painel_ausencia.html:145-174,258` |
| 1.5 Selo | Cobertura da mudança do mapa `ESPERA` | Integra a cura de 1.2 e 1.3 quando admitida | `app/ponto/tests/test_push_diz_a_espera.py:21-71` |

**O que a conta não vê:** entrega efetiva das duas notificações, abertura das mensagens pelo DP, conteúdo perdido de formulário e consequências posteriores sobre aprovação ou pagamento. [nao verificado]

## 4. BO-ROTULO-FILA-DO-LAUDO-J1

Colaboradores, dias e dinheiro errado exportado por competência ainda [nao verificado].

| Item | Medida pela autoridade real | Corte e destino | Cura estimada |
|---|---|---|---|
| 3.1 `ec_id` | `_vinculos` e `lista`, contando vínculos presentes nas linhas publicadas e respectivos dias | Limpeza incorporável a uma obra admitida. Defeito funcional independente [nao verificado] | `app/escala/services/cadastro_realidade.py:908-928` |
| 3.2 Data inválida | `ler_lavra` e execução de `lista`, registrando exceção e identificação da lavra | Uma lavra inválida efetivamente derrubando a lista exige medir todos os colaboradores afetados. Com ≥10 e defeito estrutural, obra | `app/ponto/services/esmeril_espelho.py:405-423`, `app/escala/services/cadastro_realidade.py:1136-1138` |
| 3.3 Rótulo datado | Linhas com tarefas datadas, sem avisos cadastrais, confrontadas com `_rotulos_dos_dias_publicados`, `portas_e_dias_da_linha` e `o_que_fazer` | ≥10 colaboradores com omissão relevante da ação admite obra. Abaixo disso, aviso ou lista | `app/folha/retrato_folha.py:580-608,1086-1205` |
| 3.4 C11/C14 + A11 | Pares presentes na `lista`, dono de `dias_na_lista` e vínculo do dia | ≥10 colaboradores com orientação efetivamente conflitante admite obra. Coexistência de causas válidas pede cadastro | `app/escala/services/cadastro_realidade.py:1314-1387` |
| 3.5 Agregada + datada | Coexistência A11 na lista e metadados existentes na lavra | Aviso de medida desconhecida quando faltam metadados. Mudança estrutural depende de demonstrar defeito além do contrato vigente | `app/escala/services/cadastro_realidade.py:1220-1232` |
| 3.6 Frescor | `frescor_dos_retratos` e comparação, na sombra, da fotografia com `montar_linhas` | Aviso de frescor primeiro. ≥10 colaboradores com consequência operacional que o aviso não resolve admite obra | `app/folha/retrato_folha.py:1278-1314,1504-1541` |
| 3.7 Folga regularizada | Aviso gravado, `vinculos_dos_dias`, `defeito_folga_nao_definida`, `lista` e gaveta | Cadastro enquanto persiste o defeito mensal. Aviso de frescor quando regularizado. ≥10 colaboradores com divergência prejudicial persistente admite obra | `app/escala/services/cadastro_realidade.py:644-694`, `app/escala/models.py:1388-1397`, `app/folha/retrato_folha.py:1121-1127` |

**O que a conta não vê:** leitura histórica pelos gestores, duração passada da divergência entre fotografias, consequência de uma orientação seguida pelo DP e produtor histórico de `medido_ate` inválido. [nao verificado]

A lavra do Esmeril utilizada pela lista vem do banco. Sua medida pode rodar na sonda de leitura ordinária. `app/ponto/services/esmeril_espelho.py:405-423`

## 5. A4-HISTORICO-FILA-DO-OPUS

Colaboradores, dias e dinheiro errado exportado por competência ainda [nao verificado].

| Item | Medida pela autoridade real | Corte e destino | Cura estimada |
|---|---|---|---|
| 2.1 Afirmação de anexo | Mesma população das reaberturas de 1.3, destacando estado que aguarda documento | ≥10 colaboradores atingidos admite cura conjunta de ESPERA | `app/ponto/views.py:2730-2744`, `app/ponto/services/dia_decidido.py:146-149` |
| 2.2 Template | Ausências que respondem verdadeiro a `esta_aberta` e falso a `pode_aprovar`, com porta de decisão disponível | ≥10 colaboradores com incoerência relevante admite cura conjunta | `app/ponto/models.py:707-734`, `app/templates/ponto/partials/painel_ausencia.html:320-341` |
| 2.3 Licenças | `linha_do_tempo` e `rotulo_curto`, comparando maternidade e paternidade | ≥10 colaboradores com perda relevante de identificação admite obra de apresentação | `app/ponto/catalogo/ausencias.py:135-136,161-175` |
| 2.4 Emoji | Executar `historico_atestados` e ler `alerta_15dias` produzido pela view | Aviso ou acabamento de apresentação. Defeito operacional independente [nao verificado] | `app/ponto/views.py:3003-3065`, `app/templates/ponto/historico_atestados.html:12` |
| 2.5 Docstring | Divergência documental já localizada | Incorporar à cura correspondente | `app/relatorios/tests/test_a4_pdf_espera_da_ausencia.py:4-11` |

**O que a conta não vê:** se o usuário abriu o painel, interpretou mal a licença, acreditou que um anexo existia ou tomou decisão financeira influenciada pela apresentação. [nao verificado]

## 6. Sondas prontas

Todos os scripts abaixo destinam-se à execução posterior pela sessão que possui acesso autorizado. Nenhum foi executado sobre produção ou sombra. Resultado de execução [nao verificado].

A leitura de eventos usa a janela de 90 dias do molde. As contagens de dias de ausência usam a autoridade `dias_da_ausencia`, incluindo o período conhecido e limitando períodos indeterminados ao dia da observação. `app/ponto/turnos.py:2922-2938`

Cada bloco registra `completa 1` quando termina ou imprime tipo e localização da exceção. As contagens de colaboradores em competências entregues representam exposição. A atribuição de dinheiro errado a cada defeito permanece [nao verificado].

### Sonda 1 — A4, leitura do banco

Mede o teto do push, a espera nas reaberturas, a materialização, o ramo do painel e o alerta de atestados. As autoridades são `dias_da_ausencia`, `ESPERA`, `estado_inicial`, as propriedades de `Ausencia` e a própria view de histórico. `app/ponto/turnos.py:2922-2938`, `app/ponto/services/dia_decidido.py:146-149`, `app/ponto/services/ausencia.py:1087`, `app/ponto/models.py:707-734`, `app/ponto/views.py:3003-3065`

sonda_a4.py

```python
import datetime as dt
import os
import traceback
from collections import defaultdict
from functools import lru_cache
from unittest.mock import patch

from django.contrib.auth import get_user_model
from django.db import connection
from django.test import RequestFactory
from django.utils import timezone

from chamados.models import ChamadoColaborador
from core.models import LogAuditoria
from folha.export import competencia_entregue
from ponto import views
from ponto.janelas import janela_atual
from ponto.models import Ausencia
from ponto.services.ausencia import estado_inicial
from ponto.services.dia_decidido import ESPERA, veredito_do_lancamento
from ponto.turnos import dias_da_ausencia

with connection.cursor() as c:
    c.execute("SET default_transaction_read_only = on")
    c.execute("SET statement_timeout = '30s'")

agora = timezone.now()
hoje = timezone.localdate(agora)
desde = agora - dt.timedelta(days=90)
ini = timezone.localtime(desde).date()
falhas = []


def executar(nome, funcao):
    print(nome)
    try:
        funcao()
    except Exception as e:
        f = traceback.extract_tb(e.__traceback__)[-1]
        print("excecao", type(e).__name__, os.path.basename(f.filename), f.lineno)
        falhas.append(nome)
    else:
        print("completa 1")


@lru_cache(maxsize=None)
def entregue(emp, mes, ano):
    return competencia_entregue(emp, mes, ano)


def dias(a):
    return dias_da_ausencia(
        a.tipo, a.data, a.data_fim, a.data,
        a.data_fim or max(hoje, a.data),
    )


def registrar(balde, a, datas):
    emp = a.colaborador.empresa
    for d in datas:
        _, fim = janela_atual(d, emp)
        balde[(fim.year, fim.month)].add((a.colaborador_id, d, emp.pk))


def imprimir(nome, balde):
    print(nome, "competencias", len(balde))
    for (ano, mes), pares in sorted(balde.items()):
        cols = {cid for cid, _, _ in pares}
        exp = {cid for cid, _, emp in pares if entregue(emp, mes, ano)}
        print(
            ano, mes,
            "colabs", len(cols),
            "dias", len({d for _, d, _ in pares}),
            "colab_dias", len({(cid, d) for cid, d, _ in pares}),
            "ids", sorted(cols),
            "colabs_comp_entregue", len(exp),
            "ids_comp_entregue", sorted(exp),
            "dinheiro_errado", "[nao verificado]",
        )


def ausencias():
    return Ausencia.objects.select_related(
        "colaborador__empresa", "documento_referencia"
    )


def push_teto(): [nao verificado]
    grupos = defaultdict(set)
    total = defaultdict(set)
    faltantes = 0
    qs = ChamadoColaborador.objects.filter(
        modulo_origem="ausencia_colab", criado_em__gte=desde
    ).select_related("colaborador").order_by("pk")

    for ch in qs.iterator(chunk_size=200):
        aid = (ch.contexto_json or {}).get("ausencia_id")
        a = ausencias().filter(pk=aid, colaborador_id=ch.colaborador_id).first()
        if a is None:
            faltantes += 1
            continue
        plataforma = ch.colaborador.plataforma_principal or "vazia"
        registrar(total, a, dias(a))
        for d in dias(a):
            _, fim = janela_atual(d, a.colaborador.empresa)
            grupos[(plataforma, fim.year, fim.month)].add(
                (a.colaborador_id, d)
            )

    print("chamados_sem_ausencia_localizada", faltantes)
    imprimir("1.2_teto_todas_portas", total)
    for (plataforma, ano, mes), pares in sorted(grupos.items()):
        print(
            plataforma, ano, mes,
            "colabs", len({c for c, _ in pares}),
            "dias", len({d for _, d in pares}),
            "colab_dias", len(pares),
        )
    print("porta_web_exata", "[nao verificado]")


def reaberturas():
    por_estado = defaultdict(lambda: defaultdict(set))
    candidatos_dp = defaultdict(set)
    sem_documento_atual = defaultdict(set)
    faltantes = 0

    qs = LogAuditoria.objects.filter(
        modelo="Ausencia",
        acao="editar",
        criado_em__gte=desde,
        valor_antes__status="rejeitada",
        valor_depois__status__in=list(ESPERA),
    ).order_by("pk")

    for log in qs.iterator(chunk_size=200):
        a = ausencias().filter(pk=log.objeto_id).first()
        if a is None:
            faltantes += 1
            continue

        estado = log.valor_depois["status"]
        ESPERA[estado]
        registrar(por_estado[estado], a, dias(a))

        if log.usuario_id and log.usuario_id != a.colaborador.usuario_id:
            registrar(candidatos_dp, a, dias(a))
            raiz = a.documento_referencia or a
            if not raiz.documento:
                registrar(sem_documento_atual, a, dias(a))

    print("auditorias_sem_ausencia", faltantes)
    for estado, grupo in por_estado.items():
        imprimir("1.3_reabertura_" + estado, grupo)
    imprimir("2.1_candidato_ato_DP", candidatos_dp)
    imprimir("2.1_candidato_sem_documento_atual", sem_documento_atual)
    print("porta_e_anexo_no_instante", "[nao verificado]")


def materializacao():
    grupos = defaultdict(lambda: defaultdict(set))
    sem_trilha = 0
    estado_diferente_do_catalogo_atual = 0

    qs = ausencias().filter(
        criado_em__gte=desde,
        chamado_origem__isnull=False,
        descricao__startswith="Declarada pelo colaborador via disputa #",
    ).order_by("pk")

    for a in qs.iterator(chunk_size=200):
        log = LogAuditoria.objects.filter(
            modelo="Ausencia", acao="criar", objeto_id=a.pk
        ).order_by("criado_em", "pk").first()

        atual = estado_inicial(a.tipo, False)[0]
        if log is None:
            sem_trilha += 1
            registrar(grupos["sem_trilha"], a, dias(a))
            continue

        estado = (log.valor_depois or {})["status"]
        if estado != atual:
            estado_diferente_do_catalogo_atual += 1

        ESPERA.get(estado)
        registrar(grupos[estado], a, dias(a))

    print("sem_trilha", sem_trilha)
    print("nascimento_diferente_do_juiz_atual",
          estado_diferente_do_catalogo_atual)
    for estado, grupo in grupos.items():
        imprimir("1.3_materializacao_" + estado, grupo)


def usuario_autorizado():
    for u in get_user_model().objects.filter(is_active=True).iterator(chunk_size=100):
        if views.pode_ver_ausencias(u) and views.pode_decidir_ausencias(u):
            return u
    raise RuntimeError("sem perfil autorizado para medir painel")


def painel():
    usuario_autorizado()
    grupo = defaultdict(set)
    qs = ausencias().filter(status__in=list(ESPERA)).order_by("pk")

    for a in qs.iterator(chunk_size=200):
        if a.esta_aberta and not a.pode_aprovar:
            ESPERA[a.status]
            veredito_do_lancamento(a)
            registrar(grupo, a, dias(a))

    imprimir("2.2_ramo_espera_documento", grupo)


def emoji():
    usuario = usuario_autorizado()
    grupo = defaultdict(set)
    perfis_com_alerta = set()

    universo = Ausencia.objects.filter(
        status="aprovada", data__year=hoje.year
    ).order_by().values_list("colaborador_id", flat=True).distinct()

    for cid in universo.iterator(chunk_size=200):
        req = RequestFactory().get(
            "/ponto/ausencias/atestados/", {"ano": hoje.year}
        )
        req.user = usuario

        with patch("ponto.views.render", side_effect=lambda r, t, ctx: ctx):
            ctx = views.historico_atestados(req, cid)

        if not isinstance(ctx, dict):
            raise RuntimeError("view nao devolveu contexto")

        if ctx["alerta_15dias"]:
            perfis_com_alerta.add(cid)
            for a in ctx["atestados"]:
                registrar(
                    grupo, a,
                    dias_da_ausencia(
                        a.tipo, a.data, a.data_fim,
                        dt.date(hoje.year, 1, 1), hoje,
                    ),
                )

    print("perfis_com_alerta", len(perfis_com_alerta))
    imprimir("2.4_historicos_com_emoji", grupo)


executar("A4_1.2", push_teto) [nao verificado]
executar("A4_1.3_e_2.1_reaberturas", reaberturas)
executar("A4_1.3_materializacao", materializacao)
executar("A4_2.2", painel)
executar("A4_2.4", emoji)

if falhas:
    raise SystemExit(1)
```

**Limite específico:** a trilha da criação registra tipo, data, status e chamado de origem. A trilha da transição registra estados anterior e posterior. A identificação exata da porta e a existência do documento naquele instante continuam [nao verificado]. `app/ponto/services/ausencia.py:732-740,1182-1185`

### Sonda 2 — HOST — porta web e histórico com media real

A rota web é `/ponto/ausencias/submeter/`. O log de acesso registra ID do colaborador, método, URL, código HTTP e duração. Isso permite pareamento temporal com o nascimento do chamado. `app/config/urls.py:29`, `app/ponto/urls.py:66`, `app/gunicorn.conf.py:46-49`

A linha do tempo consulta o conteúdo do documento por `tipo_real`. O próprio modelo pode devolver `None` diante de falha de abertura. Por isso a medida do histórico roda com media real e verifica a leitura do documento. `app/ponto/services/dia_decidido.py:656-669`, `app/ponto/models.py:860-872`

Comando de execução no host, a partir da raiz de produção, com `SONDA_ARVORE` apontando para o `app` da cópia e `SONDA_HOST` apontando para o arquivo da sonda:

```bash
set -o pipefail

RAIZ_PROD="$(pwd)"
MEDIA_HOST="$(docker inspect saas_ui --format '{{range .Mounts}}{{if eq .Destination "/app/media"}}{{.Source}}{{end}}{{end}}')"

if [ -z "$MEDIA_HOST" ]; then
    APP_HOST="$(docker inspect saas_ui --format '{{range .Mounts}}{{if eq .Destination "/app"}}{{.Source}}{{end}}{{end}}')"
    test -n "$APP_HOST" || exit 1
    MEDIA_HOST="$APP_HOST/media"
fi

test -d "$MEDIA_HOST" || exit 1
test -f "$SONDA_HOST" || exit 1
test -f "$SONDA_ARVORE/manage.py" || exit 1
test -r "$RAIZ_PROD/logs/.env_leitor" || exit 1

docker logs --timestamps --since 2160h saas_ui 2>&1 |
docker run --rm -i --network sonda_leitura \
    --env-file "$RAIZ_PROD/logs/.env_leitor" \
 

[truncado em 20000 de 46871 caracteres]

## 20/12 07:51 · sessao e10849263693 · - · - · origem=Ronald (tmux)

- B6 e B7 medem projeções da candidata. Os zeros não dependem de atas gravadas, porém os predicados estreitos e as 524 lacunas de projeção impedem concluir ausência absoluta. Anexos x_3 e x_5.
- B6 é regressão de consumo. O P0 cadastral nasce de `app/ponto/juiz_batida.py:262,342` e `app/escala/utils.py:2495`. A10 trata ausência de vigência por convenção importada, enquanto E1c determina limite literal e proíbe `continue`. `app/ponto/tests/test_o280_bateria_da_lei.py:3970`, `app/docs/PROMPTS.md:3148`, `app/docs/BACKLOG.md:2350`.
- B6: cadastro 07–12, duração300, E07/S13, janela desligada, trabalho normal. P0, T60, I0, N0, HE60 publicada pelo motor e HE0 nos leitores. A regra explícita que imponha HE0 nesse cadastro válido permanece [nao verificado]. Consumir a publicação existente evita alterar o motor. Uma guarda nova nele **PRECISA DE !**. `app/ponto/motor_calculo_v2.py:3881–3905`, `CLAUDE.md:119,191`, `app/docs/CORTES.md:767`.
- B7: mesmo cadastro, feriado fora da folga, janela ativa, sem autorização. T/I/HE/N zero, pendência60. Retirar a decisão anterior ao bloqueio da contribuição pagável em `app/ponto/calculador/alimentacao.py::segmentos_do_motor`, usando o colapso e a lista publicada pelo motor. Preservar a inclusão do dia bloqueado e a composição de créditos. `app/docs/LEIS.md:117`, `app/ponto/motor_calculo_v2.py:1693–1712`, `app/ponto/calculador/alimentacao.py:106–108,168–175,581–589,635–646`.
- Ambas regressões precisam desaparecer antes do pouso, mesmo com alcance zero. Casuísmo cadastral segue origem/lista DP, e a decisão geral sobre limite comercial tem obra própria E1c. `CLAUDE.md:162–179,233–238`, `app/docs/BACKLOG.md:2350`.

## 20/12 07:50 · sessao 06f3314b7993 · ATA-X-TURNO-PAUSA · leitura · origem=Code

RESUMO: achado | proximo: conferir a publicacao CxR das pausas e reduzir o escopo da obra | onde: app/ponto/motor_calculo_v2.py:3013

# ATA-X-TURNO-PAUSA — LEI-PELO-CODEX

Referências a x_1 usam a numeração do anexo fornecido, começando em `sonda_leitura`. Para os textos presentes em x_3, prevalecem as linhas da árvore viva informadas pelo usuário. Conferência independente em produção [nao verificado].

## 1. Lei vigente por degrau

### Precedência dos textos

| Data | Texto | Efeito vigente |
|---|---|---|
| 26/09 | L-084, `app/docs/LEIS.md:118` | Ambas as pontas externas do turno a mais de 180 minutos dos respectivos marcos caracterizam CADASTRO x REALIDADE. |
| 27/10, 10:3x | ATA-PAUSA-ORDEM, `app/docs/PROMPTS.md:1527` | A ata lê o juiz do par, sem limite próprio. Pausa deslocada mais de três horas vai à CxR. |
| 27/10, 15:5x | ATA-PAUSA-NO-MOTOR, `app/docs/CORTES.md:520` | Especifica as duas pontas da pausa, publicação pelo motor, causa identificada e dinheiro igual. |
| 28/10, 21:3x | JUIZ-DO-PAR-CURA-NA-FONTE, `app/docs/PROMPTS.md:1598` | O papel do juiz entra pelo `_match_marcos`. |
| 08/11, 11:1x | TRES-DO-TOPO-1109, `app/docs/PROMPTS.md:1984` | A ocupação é lida pelo juiz existente. Mantém a obrigação da publicação CxR. |
| 11/11, 09:19 | F4-PAR-PELA-CELULA, `app/docs/PROMPTS.md:2095` | O par cadastrado vem dos marcos soberanos da célula. Ausência de marco pertence ao cadastro. |
| 17/11, 18:00 | Corte D1, `app/docs/CORTES.md:664` da cópia | Texto expressamente substituído. |
| 17/11, 19:50 | RESPOSTAS-1711-1950, `app/docs/CORTES.md:674` | Preserva a comparação anterior da guarda e introduz uma exceção cumulativa, aplicável aos dois ramos. |
| 18/12, 11:42 | INTERVALO-PERGUNTA-A-L084-1812-1145, `app/docs/PROMPTS.md:3996` | Em dia L-084, a pausa pré-assinalada segue o resultado da main e o dia vai à CxR. |

**O corte decisivo é RESPOSTAS-1711-1950.** Sua unidade literal é a batida casada a um marco pelo casador. Manda conservar a comparação anterior e estabelece uma única exceção, cumulativa:

- Distância do próprio marco ≤ 90 minutos.
- Distância da batida dona do marco vizinho > 15 minutos.

O texto determina expressamente sua aplicação nos dois ramos. A exceção está implementada em `app/escala/utils.py:515-521`, com as constantes de `app/escala/regua_defesa.py:387` e `app/escala/orfa_classe.py:16`. (`app/docs/CORTES.md:674`, 17/11)

A ordem de 27/10 governa a leitura do juiz pela ata. O corte posterior de 17/11 governa especificamente quando o próprio casador desfaz uma atribuição. A obrigação de publicar pausas com ambas as pontas a mais de três horas continua vigente. (`app/docs/PROMPTS.md:1527`, `app/docs/CORTES.md:674`, `app/docs/CORTES.md:520`)

### Degraus medidos e decisão

| Degrau | Dias | O que a lei manda |
|---|---:|---|
| 1 — Sem turno do juiz no casador | 1 | CxR, pois a FORMA registra ambas as pontas da pausa >180 min. A causa da ausência do turno na entrada do casador permanece [nao verificado]. |
| 2 — L-084 desligou o papel | 26 | CxR pelo deslocamento do turno inteiro. |
| 3 — DP, batida >90, dona >15 | 5 | A retirada é compatível com a guarda. Nos dois dias com ambas as pontas da pausa >180, deve haver também CxR. |
| 3 — DP, batida ≤90, dona ≤15 | 1 | A exceção cumulativa falha. A batida pode permanecer órfã pela guarda vigente. |
| 3 — Papel, batida >90, dona >15 | 165 | A retirada é compatível com a guarda. Nos 57 dias com ambas as pontas da pausa >180, deve haver também CxR. |
| 3 — Papel, batida >90, dona ≤15 | 3 | A exceção cumulativa falha. A batida pode permanecer órfã pela guarda vigente. |
| **Total** | **201** | |

Fontes da medida e da decisão: `x_1_decomposicao.txt:17-44`, `app/docs/LEIS.md:118` (26/09), `app/docs/CORTES.md:520` (27/10), `app/docs/CORTES.md:674` (17/11).

A guarda julga cada batida. Uma ou ambas podem acabar órfãs, conforme a comparação com as ocupantes dos marcos vizinhos. O código realiza essa comparação depois de sentar os pares no ramo papel e também depois da atribuição por DP. (`app/escala/utils.py:583-595`, `app/escala/utils.py:672-688`)

### A faixa acima de 90 minutos

A lei responde inclusive essa faixa. Ainda que a dona esteja a mais de 15 minutos, uma batida situada a mais de 90 minutos do marco que lhe foi atribuído fica fora da exceção de 17/11. Sentar indiscriminadamente as duas pernas contrariaria a comparação que o corte manda preservar. (`app/docs/CORTES.md:674`, 17/11)

Há uma ressalva de medição. Dois dias classificados no degrau DP acima de 90 aparecem na tabela FORMA com as duas pontas da pausa até 90 minutos. A equivalência entre os marcos usados nas duas medições e a correção da atribuição anterior à guarda são [nao verificado]. (`x_1_decomposicao.txt:21-22`, `x_1_decomposicao.txt:34-35`)

Não há lacuna de lei demonstrada para os degraus medidos. Há uma questão factual sobre a alimentação e atribuição anterior à guarda nesses casos. (`app/docs/CORTES.md:674`, `app/docs/PROMPTS.md:1598`)

## 2. Classificação e dono pela L-099

| Degrau | Classificação | Dono |
|---|---|---|
| 1 | Cadastro incoerente quanto à pausa. Possível defeito na alimentação do turno [nao verificado]. | CADASTRO. ESTRUTURA condicionada à comprovação da falha de alimentação. |
| 2 | Cadastro que não descreve o turno. | CADASTRO. |
| 3, DP ou papel, >90 e dona >15 | Comportamento previsto pela guarda. | Sem divergência estrutural demonstrada na retirada. |
| 3, DP ≤90 e dona ≤15 | Comportamento previsto pela guarda. | Sem divergência estrutural demonstrada. |
| 3, papel >90 e dona ≤15 | Comportamento previsto pela guarda. | Sem divergência estrutural demonstrada. |
| Pausa com ambas as pontas >180 sem publicação correspondente | Defeito do produtor de CxR, condicionado à ausência de explicação equivalente. | ESTRUTURA. A correção da escala pertence a CADASTRO. |

Fundamento: L-099, corte de 02/10 numerado em 03/10, `app/docs/LEIS.md:124`, e os cortes de 27/10 e 17/11, `app/docs/CORTES.md:520`, `app/docs/CORTES.md:674`.

O degrau 1 precisa distinguir a primeira consulta ao juiz, o seletor que exige exatamente um turno fechado e a consulta posterior realizada com a ata provisória. A causa concreta daquele dia não foi fornecida. (`app/escala/utils.py:1599-1603`, `app/escala/utils.py:1734-1744`, `app/escala/utils.py:2038-2049`, [nao verificado])

## 3. O código publica na CxR a pausa acima de três horas?

**A publicação específica da pausa está ausente na cópia.** O motor possui a comparação de 180 minutos para duas pontas e produtores de CxR, mas falta a operação que compare conjuntamente a ida e a volta da mesma pausa reconhecida pelo juiz com seus respectivos marcos. (`app/ponto/motor_calculo_v2.py:1782-1813`, `app/ponto/motor_calculo_v2.py:2184-2258`, `app/ponto/motor_calculo_v2.py:3339-3374`)

### Quem escreve

| Função | Publicação atual |
|---|---|
| `_cadastro_nao_descreve` | Predicado das duas distâncias absolutas >180 min. `app/ponto/motor_calculo_v2.py:2184-2199` |
| `_janela_do_dia` | CxR pelas pontas externas, causa `l084_do_dia`. `app/ponto/motor_calculo_v2.py:1782-1813` |
| `_acusa_cadastro_x_realidade` | Escrita das acusações da janela de HE. `app/ponto/motor_calculo_v2.py:1839-1857` |
| `aplicar_tolerancia` | Acusação genérica pelas pontas do período trabalhado. `app/ponto/motor_calculo_v2.py:2241-2258` |
| Motor mensal | Publica a coleção em `resultado.dias_cadastro_x_realidade`. `app/ponto/motor_calculo_v2.py:3013` |

A Zona 5 compara períodos trabalhados E→S. Uma acusação genérica pode ocorrer no mesmo dia, inclusive por um período interno, mas sua presença e equivalência à explicação da pausa medida em x_1 são [nao verificado]. (`app/ponto/motor_calculo_v2.py:3353-3374`)

### Quem lê

- `app/ponto/services/cxr_na_lista.py:79-104` lê os itens publicados pelo motor, agrupando-os por dia e causa.
- `app/escala/services/cadastro_realidade.py:447-466` consome a publicação na lista C12.
- `app/ponto/management/commands/e6_oraculo.py:170` utiliza a acusação na atribuição do dono.

### Texto que exige a publicação

O aval ATA-PAUSA-NO-MOTOR, de 27/10, determina o acusador no próprio motor e exige os dez turnos históricos explicados por causa `l084_pausa` ou motivo nomeado por turno, com dinheiro igual na frota. O aval de 08/11 reafirma expressamente essa condição. (`app/docs/CORTES.md:520`, `app/docs/PROMPTS.md:1984`)

## 4. ENTRADA-DE-OBRA refeita com x_1

### Desconto dos degraus

| Competência | Colabs vivos | Dias vivos | Guarda vigente | Cadastro L-084 | Alimentação a esclarecer | Defeito de lâmpada comprovado |
|---|---:|---:|---:|---:|---:|---:|
| 09 exportada | 23 | 48 | 48 | 0 | 0 | 0 |
| 10 aberta | 21 | 41 | 33 | 8 | 0 | 0 |
| 11 aberta | 13 | 44 | 32 | 11 | 1 | 0 |
| 12 aberta | 17 | 68 | 61 | 7 | 0 | 0 |
| **Total** | **49 distintos** | **201** | **174** | **26** | **1** | **0** |

Fonte e aritmética: `x_1_decomposicao.txt:4-7`, `x_1_decomposicao.txt:15-30`. Classificação pela `app/docs/CORTES.md:674` e pela L-084, `app/docs/LEIS.md:118`.

**O saldo demonstrado do defeito de retirada pela guarda é zero.** O saldo a esclarecer pela alimentação do casador é um colaborador e um dia de novembro, já pertencente à classe de pausa acima de três horas. (`x_1_decomposicao.txt:17`, `x_1_decomposicao.txt:31`, `app/docs/CORTES.md:674`)

### Saldo distinto de publicação CxR

| Origem | Dias com ambas as pontas da pausa >180 |
|---|---:|
| Degrau 1 | 1 |
| Degrau 2 | 26 |
| Degrau 3, DP | 2 |
| Degrau 3, papel | 57 |
| **Total** | **86** |
| **Fora do degrau 2** | **60** |

Fonte: `x_1_decomposicao.txt:31-44`.

Os 60 dias fora do degrau 2 envolvem entre **16 e 27 colaboradores distintos**, pelos limites de união das contagens fornecidas nas FORMAS. Quantos desses dias já aparecem na CxR com explicação equivalente é [nao verificado]. (`x_1_decomposicao.txt:31`, `x_1_decomposicao.txt:36-37`, `x_1_decomposicao.txt:40-41`)

A tabela FORMA não contém competência. É possível obter apenas os seguintes limites para candidatos à publicação, fora do degrau 2, cruzando as contagens acumuladas dos ramos com as mensais.

| Competência | Colabs candidatos, limites | Dias candidatos, limites | Ausências efetivas da CxR |
|---|---:|---:|---|
| 09 | 1–23 | 1–45 | [nao verificado] |
| 10 | 0–19 | 0–32 | [nao verificado] |
| 11 | 1–12 | 1–32 | [nao verificado] |
| 12 | 0–14 | 0–57 | [nao verificado] |

Limites aritméticos derivados de `x_1_decomposicao.txt:17-30` e `x_1_decomposicao.txt:31-44`. Os máximos mensais não são simultâneos.

Os 44 dias somente de ata velha ficam fora dos 201 vivos. Seu eventual impacto sobre dinheiro ou perguntas permanece [nao verificado]. (`x_1_decomposicao.txt:12-16`)

### As quatro perguntas da entrada

1. **Já faz?** A guarda já realiza o corte vigente. A classe específica de CxR da pausa ainda carece de produtor. (`app/escala/utils.py:515-521`, `app/ponto/motor_calculo_v2.py:1839-1857`, `app/docs/CORTES.md:520`)

2. **Quanto afeta?** Zero defeito de retirada comprovado, um dia de alimentação a esclarecer e 60 candidatos à publicação específica fora do L-084 externo. Falta a incidência efetiva da ausência na CxR, por competência. (`x_1_decomposicao.txt:17-44`)

3. **Cabe na origem?** Os dias de cadastro seguem para correção ou validação do cadastro pela origem e lista do admin. A inconsistência da publicação cabe no escritor existente do motor. A MENOS-E-MAIS determina validação e aviso simples antes de mecanismo novo. (`CLAUDE.md:175-179`, corte de 11/12, `app/docs/LEIS.md:124`, `app/docs/CORTES.md:520`)

4. **Depende de juiz em obra?** Sim, caso a publicação consuma o turno, seu dia e os marcos pela entrada que a DIA-DA-BATIDA-JUIZ-UNICO está unificando. O corte de 19/12, 15:57, manda incorporar essa intervenção como fatia da dona. (`app/docs/CORTES.md:842-855`, `app/docs/BACKLOG.md:2553`)

**Destino pela entrada:**

- Retirada pela guarda: reduzir o escopo da obra.
- Cadastro incoerente: validação na origem e lista do admin.
- Diferença financeira exportada, quando demonstrada: lista ao DP.
- Publicação específica da pausa: conferir a ausência efetiva na CxR e aplicar o critério de entrada à classe estrutural, como fatia da dona do juiz.

Fundamento: ENTRADA-DE-OBRA de 11/12, `CLAUDE.md:233-238`, LACO-MEDE-IMPACTO de 17/12, `app/docs/CORTES.md:744`, e ENTRADA-E-LACO-POR-CLASSE de 19/12, `app/docs/CORTES.md:854-858`.

## 5. Menor cura na origem e controles

### Arquivos e funções

| Origem | Cura delimitada pela lei |
|---|---|
| `app/ponto/motor_calculo_v2.py:1839` — `_acusa_cadastro_x_realidade` | Publicar a causa específica da pausa pela coleção existente, lendo o par e seus marcos pela autoridade da casa. |
| `app/ponto/motor_calculo_v2.py:2186` — `_cadastro_nao_descreve` | Reaproveitar o predicado das duas distâncias. |
| `app/escala/utils.py:450` — `_papeis_do_turno` | Conferir a alimentação do único caso do degrau 1, cuja causa permanece [nao verificado]. |
| `app/escala/utils.py:400` — `marco_ocupado_pela_batida` | Preservar a leitura da ocupação pelo casador, conforme o aval de 08/11. |

Fundamento: L-001, L-002 e L-007, de 23/09, `app/docs/LEIS.md:59-65`, ATA-PAUSA-NO-MOTOR, `app/docs/CORTES.md:520`, e `app/docs/PROMPTS.md:1984`.

### Rubricas com superfície financeira

Uma intervenção no casador tem alcance financeiro direto. A publicação isolada da causa CxR tem como condição histórica dinheiro igual. (`app/docs/PROMPTS.md:1598`, `app/docs/CORTES.md:520`)

| Rubrica | Leitor |
|---|---|
| Atraso e saída antecipada | Zona 5, que chama `_match_marcos` para escolher marcos e julgar pontualidade. `app/ponto/motor_calculo_v2.py:3353-3374` |
| Realizado e intrajornada | `_periodos_pelo_marco`, que pode adotar períodos e intervalos a partir da ata. `app/ponto/motor_calculo_v2.py:664-752` |
| Noturno | Consumo dos períodos e intervalos. `app/ponto/motor_calculo_v2.py:1114-1139` |
| Retenção do colaborador | Leitura do protesto, veredito e exceção do furo exclusivamente de intervalo. `app/folha/export.py:1325-1353`, `app/folha/export.py:1483-1486` |

Minutos ou valores efetivamente movidos em x_1 [nao verificado].

### Competência exportada

A L-092, de 27/09, estabelece a Pauta DP com os dois valores. A L-113, de 07/10, modificou a regra geral de recálculo, posteriormente delimitada pelo corte de 25/11, que preserva a guarda específica de setembro. (`app/docs/LEIS.md:127`, `app/docs/LEIS.md:160-161`)

Para 09/2026, cabe comparação em memória, hash do gravado, preservação de TXT, fechamento e DiaPago, e envio da diferença demonstrada à Pauta DP. Para as abertas, eventual reconstrução das projeções segue a porta, DIFF anterior e reversão, conforme L-121 de 27/10. (`app/docs/PROMPTS.md:1598`, `app/ponto/services/fechamento.py:22-55`, `app/docs/LEIS.md:144`)

### RED exigidos pela regra

| Caso | Resposta exigida |
|---|---|
| 11:31 na régua 07–11–12–19 | Ocupa o marco pela exceção vigente. |
| 12:29 na régua 08–12–13–17 | Ocupa o marco pela exceção vigente. |
| Mutantes removendo a condição dos 90 ou dos 15 minutos | Ambos devem falhar. |
| 11:29, rajada de 11/07 e três selos existentes | Preservar os resultados determinados pelo corte. |
| Pausa com ambas as pontas >180 min | CxR com causa identificada, dinheiro igual. |
| Dia L-084 pelas pontas externas | CxR pelo turno inteiro, com horas trabalhadas preservadas. |
| Meia pausa realmente ausente | Pergunta legítima e aplicação da L-033. |
| Ocupação da pausa | Fixture contra a resposta do juiz existente. |

Fundamento: `app/docs/CORTES.md:674` (17/11), `app/docs/CORTES.md:520` (27/10), `app/docs/LEIS.md:118` (26/09), `app/docs/LEIS.md:83` (25/09), `app/docs/PROMPTS.md:1984` (08/11).

A condição específica de 10/10 do aval de outubro continua registrada. Os 86 dias da medida nova exigem explicação pela mesma regra. A execução dos RED e o DIFF financeiro [nao verificado]. (`app/docs/CORTES.md:520`, `x_1_decomposicao.txt:31-44`)

## 6. Cruzamentos com obras em andamento

| Obra | Cruzamento demonstrável |
|---|---|
| ABONO-LE-O-CATALOGO | O registro de 19/12 comprova arquivo comum com PAR-NAO-ADJACENTE. O tratamento de ausências do builder passa por `_marcar_ausencias`. Alteração direta em `_match_marcos` ou `_papeis_do_turno` [nao verificado]. `app/docs/BACKLOG.md:1372`, `app/escala/utils.py:1274`, `app/escala/utils.py:1996` |
| O50-CELULA-APOS-DESLIGAMENTO | Os registros de 17 e 19/12 identificam geração, regeneração e consulta ao juiz de desligamento pelas portas da célula. Cruzamento funcional com o casador [nao verificado]. `app/docs/RELATO.md:10169`, `app/docs/RELATO.md:10200`, `app/docs/RELATO.md:1814` |
| INTERVALO-PRE-ASSINALADO-CONTRATO | O corte de 18/12 transfere a decisão da pausa não batida para `periodos_do_dia`. O registro de 19/12 identifica alterações no previsto dentro do builder da grade. Haverá cruzamento se a intervenção alcançar esse builder. Alteração direta da guarda ou da alimentação do papel [nao verificado]. `app/docs/CORTES.md:794`, `app/docs/RELATO.md:1704`, `app/escala/utils.py:1784` |

A publicação restrita ao escritor de CxR reduz a superfície de colisão com essas três obras. A dependência da entrada única do juiz pertence à DIA-DA-BATIDA-JUIZ-UNICO, conforme o corte de 19/12. (`app/docs/CORTES.md:520`, `app/docs/CORTES.md:842-855`)

DECIDIDO PELA LEI app/docs/CORTES.md:674 e app/docs/CORTES.md:520: conservar a guarda vigente nos dois ramos, reduzir o escopo da ata e cumprir a publicação CxR das pausas com ambas as pontas acima de três horas pelo escritor existente do motor.

## 20/12 07:50 · sessao 69e638d55c7d · - · - · origem=Ronald (tmux)

RESUMO: achado | proximo: medir e completar a publicacao da pausa em Cadastro x Realidade por competencia | onde: app/ponto/motor_calculo_v2.py:1839

# ATA-X-TURNO-PAUSA — LEI-PELO-CODEX

## 1. Lei vigente e precedência

A guarda dos marcos permanece vigente, inclusive quando a batida está a mais de 90 minutos do marco que ocupa. O corte posterior preserva expressamente a comparação antiga nos dois ramos do casador. A pausa com ambas as pontas a mais de 180 minutos tem destino próprio em Cadastro x Realidade (CxR). (`app/docs/PROMPTS.md:2494`, 17/11; `app/docs/PROMPTS.md:1527`, 27/10)

### Textos que decidem

| Texto e data | Alcance literal |
|---|---|
| L-032, 25/09 | A batida de intervalo dentro do envelope pertence ao intervalo. (`app/docs/LEIS.md:82`) |
| L-084, 26/09, ~23:5x | Ambas as pontas **externas do turno** a mais de 180 minutos caracterizam cadastro que não descreve o dia. Horas trabalhadas contam normalmente. (`app/docs/LEIS.md:118`) |
| ATA-PAUSA-ORDEM, 27/10, 10:3x | A ata lê o juiz do par, sem limite próprio. Pausa >3 h encaminhada a CxR antes do pouso. (`app/docs/PROMPTS.md:1527`, x_3 vivo) |
| ATA-PAUSA-NO-MOTOR, 27/10, 15:5x | Os dez turnos históricos com ambas as pontas da pausa >3 h precisam ser explicados por `l084_pausa` ou motivo nomeado por turno. Dinheiro igual no DIFF. (`app/docs/PROMPTS.md:1552`, `app/docs/CORTES.md:518` da cópia) |
| JUIZ-DO-PAR-CURA-NA-FONTE, 28/10, 21:3x | O papel do juiz entra por `_match_marcos`, com impacto do motor medido por rubrica. (`app/docs/PROMPTS.md:1598`) |
| Aval de 08/11, 11:1x | A ocupação vem do juiz existente. O bloco METADE PAUSA deixa de derivar. Continua a condição 10/10 e dinheiro igual. (`app/docs/PROMPTS.md:1984`, x_3 vivo) |
| F4-PAR-PELA-CELULA, 11/11, 09:19 | O par cadastrado vem dos marcos da célula. Ausência de marco de pausa pertence ao cadastro. (`app/docs/PROMPTS.md:2095`, x_3 vivo) |
| D1, 17/11, 18:00 | Redação substituída integralmente pelo corte das 19:50. (`app/docs/CORTES.md:253`, `:664` da cópia) |
| RESPOSTAS-1711-1950, 17/11, 19:50 | Comparação antiga inteira. Uma exceção cumulativa, distância ao próprio marco ≤90 **e** distância à dona vizinha >15 minutos. Vale nos dois ramos. (`app/docs/PROMPTS.md:2494`, `app/docs/CORTES.md:672` da cópia) |
| INTERVALO-PERGUNTA-A-L084, 18/12, 11:42 | Em dia L-084, a pausa pré-assinalada deixa de descontar pelo cadastro. Dia encaminhado a CxR. A ATA-X-TURNO-PAUSA recebe a classe como registro. (`app/docs/PROMPTS.md:3996`, x_3 vivo) |

**Conferência das referências vivas.** x_3 mostra que `CORTES.md:518` e `:672` atualmente contêm outros cortes. Os textos dos dois avais estão na cópia e são corroborados por `PROMPTS.md:1552` e `:2494`. Sua localização atual no CORTES vivo permanece [nao verificado].

### Qual texto prevalece

O aval de 27/10 governa a atribuição inicial do papel da pausa. O corte de 17/11, posterior e específico sobre a retirada de uma batida já casada, governa a guarda após essa atribuição. O BACKLOG registra expressamente que o objeto dessa correção era o casador desfazer o papel do par, deixando marco vazio e órfã. (`app/docs/PROMPTS.md:1527`, `:2494`; `app/docs/BACKLOG.md:2888`, registro de 17/11, pouso registrado em 11/12)

Portanto, a redação das 18:00, que originalmente condicionava a retirada à combinação de >90 e ≤15 minutos, perdeu vigência. A redação das 19:50 preserva toda a comparação anterior. A proteção exige simultaneamente as duas condições. (`app/docs/CORTES.md:664`, `:672` da cópia)

A obrigação de CxR continua incidindo sobre as duas pontas da pausa acima de 180 minutos. O aval posterior de 08/11 mantém expressamente essa condição de publicação. (`app/docs/PROMPTS.md:1984`)

**Não há lacuna de lei para a guarda já demonstrada em x_1.** Há resposta expressa para o casamento, para a disputa posterior entre batidas e para o destino da pausa deslocada. (`app/docs/PROMPTS.md:1527`, `:2494`; `app/docs/BACKLOG.md:2888`)

## 2. Decisão por degrau e dono pela L-099

A L-099, corte de 02/10, 22:5x, numerada em 03/10, determina que somente ESTRUTURA vira fatia de código. CADASTRO e BATIDA seguem para a lista do administrador. (`app/docs/LEIS.md:124`)

| Degrau de x_1 | Dias | Resposta pela lei | Dono |
|---|---:|---|---|
| 1 — sem turno do juiz no casador | 1 | CxR, pois ambas as pontas da pausa estão >180. | CADASTRO quanto ao deslocamento. Causa da ausência do turno no casador [nao verificado]. |
| 2 — L-084 desligou o papel | 26 | CxR pelo deslocamento das pontas externas do turno. | CADASTRO. |
| 3 — DP, batida >90, dona >15 | 5 | 2 dias CxR. Nos outros 3, a guarda pode retirar a batida. | 2 CADASTRO, 3 comportamento previsto pela guarda. |
| 3 — DP, batida ≤90, dona ≤15 | 1 | Órfã pela guarda vigente. | Comportamento previsto. |
| 3 — papel, batida >90, dona >15 | 165 | 57 dias CxR. Nos outros 108, prevalece a guarda. | 57 CADASTRO, 108 comportamento previsto. |
| 3 — papel, batida >90, dona ≤15 | 3 | Órfã pela guarda vigente. | Comportamento previsto. |
| **Total** | **201** | **86 CxR e 115 abrangidos pela guarda** | |

Fontes dos quantitativos e das formas: `x_1_decomposicao.txt:17-44`, anexo de 20/12. Fundamento: `app/docs/LEIS.md:118`, `:124`; `app/docs/PROMPTS.md:1527`, `:2494`, `:3996`.

### Particularidades que importam

- **Batida >90 e dona >15.** A condição dos 15 minutos, sozinha, é insuficiente para proteger a batida. O corte corrigido exige também a condição dos 90 minutos. (`app/docs/PROMPTS.md:2494`; `app/escala/utils.py:515-521`)
- **Batida ≤90 e dona ≤15.** A exceção igualmente falha, por faltar a separação superior a 15 minutos. (`app/escala/utils.py:515-521`)
- **Ramo DP.** Os dois dias classificados como batida >90 cuja FORMA informa ambas as pontas nominais ≤90 merecem conferência da atribuição anterior à guarda. A distância ao marco efetivamente casado governa a proteção. Um erro anterior de atribuição permanece [nao verificado]. (`x_1_decomposicao.txt:34-35`; `app/escala/utils.py:672-688`)
- **Quantidade de órfãs.** A guarda opera por batida. Pode produzir duas órfãs quando ambas satisfazem sua condição de retirada. (`app/escala/utils.py:588-594`, `:681-688`)

Nenhuma linha de DEGRAU demonstra a combinação protegida de batida ≤90 e dona >15. (`x_1_decomposicao.txt:17-30`)

## 3. O código publica a pausa >3 h em CxR?

**Falta a publicação específica da pausa deslocada na cópia.** O escritor e a lista já existem no motor. (`app/ponto/motor_calculo_v2.py:1839-1858`, `:3013`)

| Situação | Código encontrado |
|---|---|
| L-084 das pontas externas | `app/ponto/motor_calculo_v2.py:1790-1812`, causa `l084_do_dia`. |
| Predicado das duas distâncias >180 | `MotorBase._cadastro_nao_descreve`, `app/ponto/motor_calculo_v2.py:2184-2199`. |
| Pontualidade que acusa L-084 | `app/ponto/motor_calculo_v2.py:2241-2256`. |
| Publicação de extrapolação da janela HE | `_acusa_cadastro_x_realidade`, `app/ponto/motor_calculo_v2.py:1839-1858`, chamado em `:1896` e `:1942`. |
| Resultado publicado | `ResultadoMes.dias_cadastro_x_realidade`, `app/ponto/motor_calculo_v2.py:3013`. |
| Leitor e lavra da lista | `app/ponto/services/cxr_na_lista.py:78-86`, `:141-162`. |
| Consumidor da tela CxR | `app/escala/services/cadastro_realidade.py:447-466`, `:1108-1114`. |

A dependência já está declarada no BACKLOG desde 08/11. O acusador `l084_pausa` existia na raia histórica e os sete dias de col841 aguardavam o pouso da ATA-X-TURNO-PAUSA. (`app/docs/BACKLOG.md:940`)

A obrigação vem do ATA-PAUSA-NO-MOTOR, de 27/10, reafirmado em 08/11. O aval exige a publicação de `l084_pausa` ou motivo nomeado por turno, juntamente com igualdade financeira. (`app/docs/CORTES.md:518` da cópia; `app/docs/PROMPTS.md:1552`, `:1984`)

A existência de publicação incidental desses dias por outro caminho do motor permanece [nao verificado].

**Dono da falta de publicação: ESTRUTURA. Dono do cadastro deslocado: CADASTRO.** (`app/docs/LEIS.md:124`, 02/10)

## 4. ENTRADA-DE-OBRA novamente

### 4.1. Descontando comportamento previsto e cadastro

| Competência | Vivo na grade | Defeito demonstrado de retirada pela guarda |
|---|---:|---:|
| 09 exportada | 23 colabs / 48 dias | 0 colabs / 0 dias |
| 10 aberta | 21 colabs / 41 dias | 0 colabs / 0 dias |
| 11 aberta | 13 colabs / 44 dias | 0 colabs / 0 dias |
| 12 aberta | 17 colabs / 68 dias | 0 colabs / 0 dias |
| **Total distinto** | **49 colabs / 201 dias** | **0 colabs / 0 dias** |

Fonte: `x_1_decomposicao.txt:4-7`, `:15`, `:17-44`, combinada com a guarda vigente em `app/docs/PROMPTS.md:2494`.

Isso fecha a entrada de uma cura genérica para impedir que a guarda retire pernas da pausa. Eventuais defeitos anteriores à guarda permanecem [nao verificado].

### 4.2. Classe de publicação CxR

Dos 86 dias com ambas as pontas da pausa >180 minutos:

- 26 pertencem ao degrau L-084 externo.
- 59 pertencem aos ramos da guarda.
- 1 pertence ao degrau sem turno do juiz no casador.

Fonte: `x_1_decomposicao.txt:31-44`.

A incidência candidata da publicação específica da pausa, descontando os 26 dias de L-084 externo, é de **60 dias, entre 16 e 27 colaboradores distintos**. O intervalo decorre das contagens FORMA e da possibilidade de sobreposição de colaboradores entre grupos. O número distinto exato permanece [nao verificado]. (`x_1_decomposicao.txt:31`, `:36-37`, `:40-41`)

| Competência | Dias CxR possíveis, incluindo L-084 externo | Dias candidatos à publicação específica |
|---|---:|---:|
| 09 exportada | 1–45 | 1–45 |
| 10 aberta | 8–40 | 0–32 |
| 11 aberta | 12–43 | 1–32 |
| 12 aberta | 7–64 | 0–57 |
| **Total global** | **86** | **60** |

São limites aritméticos independentes, derivados das margens DEGRAU e FORMA de `x_1_decomposicao.txt:17-44`. O cruzamento exato FORMA × competência × colaborador está [nao verificado].

### 4.3. Aplicação das perguntas de entrada

1. **Já faz?** A guarda já executa a regra vigente. A publicação específica da pausa continua faltando. (`app/escala/utils.py:583-594`, `:672-688`; `app/docs/BACKLOG.md:940`)
2. **Quanto afeta?** Zero defeitos comprovados da guarda. Há 60 dias candidatos à publicação específica, com pelo menos 16 colaboradores. Quantos efetivamente estão ausentes da lista e quantos minutos financeiros afetam estão [nao verificado]. (`x_1_decomposicao.txt:31-44`)
3. **Cabe na origem?** Sim. A lista do motor e seu consumidor já existem. (`app/ponto/motor_calculo_v2.py:1839-1858`; `app/ponto/services/cxr_na_lista.py:78-86`)
4. **Depende de juiz em outra obra?** Uma eventual cura da entrada turno/marcos pertence à DIA-DA-BATIDA-JUIZ-UNICO. A necessidade dessa intervenção para a publicação específica permanece [nao verificado]. (`app/docs/CORTES.md:842-845`, 19/12, 11:50; `:854-857`, 19/12, 15:57)

A ENTRADA-DE-OBRA de 11/12 prevê lista ao DP ou cadastro abaixo de dez colaboradores e sem dinheiro errado exportado. O complemento de 17/12 exige medição pela função real, estratificada por causa, colaboradores e minutos por competência. (`CLAUDE.md:233-238`; `app/docs/CORTES.md:744`, `:751`)

**Encaminhamento pela MENOS-E-MAIS:**

- **Guarda:** comportamento vigente.
- **Cadastro incoerente:** lista existente ao administrador, com correção do cadastro pela origem.
- **Publicação CxR:** fatia estrutural já autorizada da ATA-X-TURNO-PAUSA, condicionada à medição do resíduo real.
- **Validação cadastral:** aplicável quando o cadastro contém uma inconsistência demonstrável na entrada.

Esse encaminhamento decorre da L-099 e da MENOS-E-MAIS de 11/12, que determina validação na origem e aviso simples para casuísmo de cadastro. (`app/docs/LEIS.md:124`; `CLAUDE.md:175-180`)

Os 44 dias somente da ata velha ficam fora dos 201 vivos. Sua eventual diferença de dinheiro permanece [nao verificado]. (`x_1_decomposicao.txt:12-16`)

## 5. Menor cura autorizada na origem

### Arquivos e funções

| Sítio | Responsabilidade |
|---|---|
| `app/ponto/motor_calculo_v2.py:1839` — `_acusa_cadastro_x_realidade` | Reutilizar o escritor existente da lista. |
| `app/ponto/motor_calculo_v2.py:2184` — `_cadastro_nao_descreve` | Reutilizar o predicado vigente das duas distâncias. |
| `app/ponto/turnos.py:485-529` — `intervalos_do_turno` | Ler as pausas reconhecidas pelo juiz. |
| `app/escala/utils.py:400-449` — `marco_ocupado_pela_batida` | Consultar a ocupação pelo casador conforme aval de 08/11. |
| `app/ponto/motor_calculo_v2.py:3013` | Entregar a causa pelo resultado já consumido pela lista CxR. |

Fundamento: L-001, L-002 e L-007, de 23/09; autorização ATA-PAUSA-NO-MOTOR de 27/10; aval de 08/11. (`app/docs/LEIS.md:59-65`; `app/docs/CORTES.md:518` da cópia; `app/docs/PROMPTS.md:1984`)

A autorização histórica nomeia `MotorBase.acusar_pausa_l084`. A função específica está ausente na cópia. O local exato de sua reintegração aos motores depende da conferência dos chamadores e da entrada única do juiz [nao verificado].

### Dinheiro e leitores

Uma alteração na guarda teria alcance financeiro direto.

| Rubrica | Leitor |
|---|---|
| Atraso e saída antecipada | Zona 5 chama `_match_marcos`. (`app/ponto/motor_calculo_v2.py:3353-3371`) |
| Pontualidade da volta do intervalo | `marco_ocupado_pela_batida`. (`app/escala/regua_defesa.py:454-487`) |
| Realizado e períodos remunerados | `_periodos_pelo_marco` pode aceitar a ata quando todas as batidas passam a estar explicadas. (`app/ponto/motor_calculo_v2.py:664-741`) |
| HE, intrajornada e noturno | Consomem períodos e intervalos. (`app/ponto/motor_calculo_v2.py:3059-3102`) |
| Retenção e elegibilidade ao TXT | Leitura do veredito e dos protestos, com a exceção L-033 para furo exclusivamente de pausa. (`app/folha/export.py:1330-1353`, `:1483-1486`) |

Para a publicação CxR, a condição escrita é **dinheiro igual na frota**, incluindo minutos, períodos, atraso e intrajornada. Qualquer movimento exige parar com o número, conforme o aval de 27/10 reafirmado em 08/11. (`app/docs/CORTES.md:518` da cópia; `app/docs/PROMPTS.md:1984`)

Diferença financeira efetiva em x_1 [nao verificado].

### Competência 09 exportada

A emenda L-113 × DINHEIRO 2, de 25/11, mantém a proteção do gravado nas competências presentes em `GUARDA_COMPETENCIA`. A 09 permanece nessa guarda. (`app/docs/LEIS.md:161`; `app/ponto/services/fechamento.py:22-55`)

A apuração do devido cabe em memória por `recalcular_fechamento_mes(somente_leitura=True, calcular_devido=True)`. Eventual diferença segue à Pauta DP com pago e devido, pela L-092, de 27/09. (`app/ponto/services/fechamento.py:648-671`; `app/docs/LEIS.md:127`)

A proteção alcança fechamento, DiaPago e TXT anterior. Para as competências abertas, aplica-se a reconstrução das projeções pela porta, com DIFF anterior e reversão, pela L-121, de 27/10. (`app/ponto/services/fechamento.py:773-790`; `app/ponto/services/dia_pago.py:481-493`; `app/docs/LEIS.md:144`, `:160-161`)

### Casos RED exigidos pela regra

| Caso | Resposta exigida |
|---|---|
| Pausa com as duas pontas >180 | CxR com causa da pausa ou motivo nomeado por turno. |
| Uma única ponta >180 | Segue a regra normal de atribuição e guarda. |
| Ambas exatamente a 180 | O predicado estrito >180 permanece falso. |
| Turno externo L-084 | CxR do turno e contagem normal do trabalhado. |
| 11:31 na régua 07–11–12–19 | Marco ocupado pela exceção dos 90/15. |
| 12:29 na régua 08–12–13–17 | Marco ocupado pela mesma exceção. |
| Mutantes sem a condição de 90 ou de 15 | Ambos devem falhar. |
| 11:29 e rajada de quatro batidas | Controles exigidos pelo corte de 17/11. |
| Meia pausa real | Marco faltante, pergunta legítima e aplicação da L-033. |
| Pausa atravessando meia-noite | Propriedade do dia de início pela L-085. |

Fundamentos: `app/docs/CORTES.md:518`, `:672` da cópia; `app/docs/LEIS.md:83` (25/09), `:118` (26/09), `:119` (27/09); `app/docs/PROMPTS.md:2494` (17/11).

A bateria deve ainda conferir convergência das lavraturas, conservação das ocorrências e igualdade entre leitores. Há testes de convergência e resposta única em `app/escala/tests/test_juiz_do_par_ata_casa_pelo_turno.py:193`, `:270`, `:338`.

RED e GREEN executados nesta leitura [nao verificado]. A regra L-110, de 05/10, e a L-114 exigem certificação pela bateria e reservam o DIFF à medição de impacto. (`app/docs/LEIS.md:138`, `:159`)

## 6. Cruzamento com obras em voo

| Obra | Cruzamento comprovável |
|---|---|
| **ABONO-LE-O-CATALOGO** | O registro de 19/12 identifica cura em `dia_pago.py:386-396` e arquivo comum com PAR-NAO-ADJACENTE, que trabalha em `_papeis_do_turno`. A função de `utils.py` efetivamente alterada pela ABONO permanece [nao verificado]. (`app/docs/BACKLOG.md:2326`, `:1372`) |
| **O50-CELULA-APOS-DESLIGAMENTO** | Registrada em 11/11, reaberta em 17/12. Atua nas portas de geração e regeneração da célula. A função compartilhada com o casador permanece [nao verificado]. (`app/docs/BACKLOG.md:1513`; `app/docs/RELATO.md:1806`, `:1814`, 19/12) |
| **INTERVALO-PRE-ASSINALADO-CONTRATO** | O registro de 19/12, 15:34, cita `utils.py:2497` e `:1784` para a dedução do intervalo no previsto. Na cópia, `:1784` pertence a `montar_grade_prevista_periodo_por_turno`. Há cruzamento no arquivo e nessa função. Alteração direta em `_match_marcos` ou `_alinhar_por_papel` [nao verificado]. (`app/docs/RELATO.md:1704`; `app/escala/utils.py:1405`, `:1783-1787`) |

A INTERVALO também compartilha a classe L-084, conforme o corte de 18/12, que encaminhou expressamente o registro à ATA-X-TURNO-PAUSA. (`app/docs/PROMPTS.md:3996`, x_3 vivo)

A ordem de 19/12 atribui a entrada única turno/marcos à DIA-DA-BATIDA-JUIZ-UNICO e determina o pouso independente da INTERVALO, respeitando os arquivos comuns. (`app/docs/CORTES.md:842-845`)

## Conclusão

Dos 201 dias vivos, **115 estão abrangidos pela guarda vigente e 86 têm destino CxR**. A medida sustenta a publicação específica já autorizada da pausa deslocada. O resíduo efetivamente ausente da lista, sua distribuição exata por competência e eventual impacto financeiro permanecem [nao verificado]. (`x_1_decomposicao.txt:17-44`; `app/docs/PROMPTS.md:1527`, `:1984`, `:2494`)

DECIDIDO PELA LEI app/docs/PROMPTS.md:2494 e app/docs/PROMPTS.md:1527: preservar a guarda vigente nos dois ramos e completar a publicação CxR da pausa com ambas as pontas acima de 180 minutos.

## 20/12 07:50 · sessao 9679926039e5 · - · - · origem=Ronald (tmux)

**B3, B4 e B5 ficam na obra por serem regressões da candidata**, independentemente do alcance zero. `CLAUDE.md:162-169`.

- **B3:** a sonda depende de identidades escalares previamente lavradas. Ausência de produtores após pouso [nao verificado]. Curar `lastro.py::julgar`, `_texto_da_nota`, `marcos_inexistentes` e `dia_da_frota.py::_faltando`, consumindo identidade e testemunha existentes. `app/ponto/juiz_batida.py:267-278`, `app/ponto/services/lastro.py:64-81,100-118,184-225,347-395,445-467`, `app/relatorios/dia_da_frota.py:23-25`.
- **B4:** o dry simula a versão 6, mesmo antes do pouso. Zero restringe-se às atas nominais entregues que atravessaram as guardas. Denominador das entregues ≥11 [nao verificado]. Curar a proteção compartilhada pelo juiz da entrega, conservando o rejulgamento legítimo por fato novo e as travas existentes. `app/ponto/services/cartorio.py:390-436,1062-1099,1425-1439,1512,1681`, `app/docs/LEIS.md:147,160`, `app/docs/CORTES.md:767`.
- **B5:** zero no lote ordinário observado, condicionado à impressão diferente. Toques e fatos posteriores estão fora da medida. Publicação escalar deve ler `_regra_do_dia`/`versao_para`; emissão conserva seu piso próprio. Passado por mudança de regra pertence ao BACKFILL-UNICO. `app/ponto/services/cartorio.py:291-310,373-388,1418-1421,1685-1689,1714-1736`, `app/docs/BACKLOG.md:1101`.

**Casos pela regra**, em minutos:

- B3, 07–16, duração60 sem trilha, E07/S16. T480, I0, HE0, duas perguntas sem horário nominal. S12:40/E13:40 diante das respostas 12/13 conserva perguntas vivas e testemunhas reais. `app/docs/LEIS.md:79-82`, `app/ponto/tests/test_intervalo_regressoes_f20.py:274-305`.
- B4, competência11 entregue, fixo07–16, pausa12–13, quatro batidas coincidentes. T480, I0, HE0 e fotografia entregue idêntica diante do bump. Exercitar também o ramo sem adesão. `app/docs/CORTES.md:767`, `app/ponto/services/cartorio.py:1498-1520,1664-1687`.
- B5, 14/10 competência10, duração60, E07 e posterior S16. Gabarito pela regra T480, I0, HE0. Relavra por fato novo sob versão4, sem publicação escalar nova; valor histórico vigente [nao verificado]. `app/docs/LEIS.md:79-82,147`, `app/ponto/services/cartorio.py:162-165,1714-1736`.

Preservar o estoque aberto relavrado sem forçar, estabilidade da segunda rodada, PKs das perguntas e retratação em competência entregue. `app/ponto/tests/test_intervalo_regressoes_f20.py:344-382,406-415`. Nenhuma dessas três curas necessita alterar o motor.

## 20/12 07:48 · sessao 67366519b594 · - · - · origem=Ronald (tmux)

- **ABONO-LE-O-CATALOGO:** o registro de 19/12 comprova arquivo comum com PAR-NAO-ADJACENTE. O diagnóstico histórico de 15/11 identifica o tratamento de ausência, atualmente em `_marcar_ausencias`, chamado pelo builder da grade. Alteração direta no casador [nao verificado]. (`app/docs/BACKLOG.md:1372`, `app/docs/RELATO-ARQUIVO.md:45755`, `app/escala/utils.py:1274`, `:1335`, `:1996`)
- **O50-CELULA-APOS-DESLIGAMENTO:** registros de 17 e 19/12 identificam gerador, regeneração e juiz de desligamento pelas portas da célula. Cruzamento de função em `utils.py` [nao verificado]. (`app/docs/RELATO.md:10169`, `:10200`, `:1814`)
- **INTERVALO-PRE-ASSINALADO-CONTRATO:** refatoração para `periodos_do_dia` autorizada em 18/12. Em 19/12 aparece alteração do previsto dentro do builder da grade. Há cruzamento se a cura da ata alterar esse builder. Alteração direta de `_match_marcos` [nao verificado]. (`app/docs/CORTES.md:794`, `app/docs/RELATO.md:1704`, `app/escala/utils.py:1405`, `:1784`)
- **ENTRADA-DE-OBRA:** desde 19/12 15:57, a quarta pergunta manda incorporar à obra dona qualquer mudança que consuma juiz, célula ou entrada de juiz em unificação. A publicação da pausa em CxR precisa consumir o juiz de turno cuja entrada única pertence à DIA-DA-BATIDA-JUIZ-UNICO. Portanto, cabe como fatia dessa obra, conservando o escritor do motor determinado pelo aval de 27/10. (`app/docs/CORTES.md:842`, `:855`, `app/docs/BACKLOG.md:1929`, `app/ponto/motor_calculo_v2.py:970`, CORTES vivo `:520`)
- **Exportada:** a L-113 de 07/10 foi delimitada em 25/11. Setembro continua na guarda específica. Comparação em memória, Pauta DP com os dois números se houver diferença; preservação do gravado e TXT. (`app/docs/LEIS.md:127`, `:160-161`, `app/ponto/services/fechamento.py:22-55`)
- **RED:** casos 11:31 e 12:29 com mutantes das condições 90/15; controles 11:29, rajada e três selos existentes; teste contra o juiz, convergência, pausa integral, meia pausa real, L-084 externa e pausa deslocada em ambas as pernas. Certificação pela regra e DIFF financeiro conforme aval específico. (CORTES vivo `:674`, `:520`, PROMPTS vivo `:1984`, `app/docs/LEIS.md:138`, `:159`, `app/escala/tests/test_juiz_do_par_ata_casa_pelo_turno.py:101`, `:175`, `:301`)

## 20/12 07:48 · sessao c97680f6007a · - · - · origem=Ronald (tmux)

- A publicação específica da pausa ausente: `aplicar_tolerancia` compara períodos trabalhados E→S, inclusive P1 e P2 do partido. Nenhum desses caminhos compara conjuntamente ida e volta da pausa reconhecida. `app/ponto/motor_calculo_v2.py:2204-2258,2470,3339-3374`.
- O motor publica acusações do turno e da janela de HE em `app/ponto/motor_calculo_v2.py:1782-1813,1839-1857,1895-1897,1941-1943,2241-2258,3013`. A lista C12 lê essa publicação por `app/ponto/services/cxr_na_lista.py:79-104` e `app/escala/services/cadastro_realidade.py:447-466`.
- A obrigação específica consta de `app/docs/PROMPTS.md:1527` (27/10), `app/docs/CORTES.md:520` (27/10, x_3 vivo) e `app/docs/PROMPTS.md:1984` (08/11). Exigem acusador no motor existente, causa explícita ou motivo por turno e identidade financeira medida.
- O impacto possível da cura na ata alcança períodos e intervalos pelo leitor `app/ponto/motor_calculo_v2.py:664-760` e pontualidade pela Zona 5 `app/ponto/motor_calculo_v2.py:3353-3374`. Valores efetivamente afetados [nao verificado].
- Setembro permanece protegido pela guarda específica de 09, conforme `app/docs/LEIS.md:161` (25/11). A diferença deve ser medida sem alteração do gravado, conforme L-092 (`app/docs/LEIS.md:127`, 27/09).

Nenhum arquivo foi alterado.

## 20/12 07:47 · sessao c97fbf1f8649 · - · - · origem=Ronald (tmux)

## ENTRADA-DE-OBRA

A regra original de 11/12 exige três respostas: se já faz, quanto afeta e se cabe na origem. Abaixo de dez colaboradores e sem dinheiro errado exportado, o destino é cadastro ou lista ao DP. MENOS-E-MAIS manda validar o cadastro na origem, com aviso simples. (`CLAUDE.md:175-180`, `:233-238`)

Complementos vigentes:

- **17/12 15:30:** medir pela função real, por competência, colaboradores e minutos, inclusive para obras anteriores à ENTRADA-DE-OBRA. (`app/docs/CORTES.md:744`)
- **17/12 18:45:** estratificar pela causa, com filtro conferido no universo integral e na competência anterior, sem falsos positivos ou negativos. (`app/docs/CORTES.md:751`)
- **19/12 15:57:** quarta pergunta, se depende de juiz, célula ou entrada que outra obra viva unifica, vira fatia da dona. (`app/docs/CORTES.md:854-857`)
- Pela L-099, corte de 02/10, numerada em 03/10, somente ESTRUTURA é fatia. CADASTRO e BATIDA são lista do admin. (`app/docs/LEIS.md:124`)

### Quantitativos possíveis

| Classe de x_1 | Dias |
|---|---:|
| Degrau 1 | 1 |
| Degrau 2 | 26 |
| Degrau 3, até 90 e dona até 15 | 1 |
| Degrau 3, acima de 90 | 173 |
| Destes 173, ambas as pontas da pausa acima de 180 | 59 |
| Destes 173, demais formas | 114 |

Fonte: anexo `x_1_decomposicao.txt`, seções DEGRAU e FORMA. Medição independente [nao verificado].

Os 114 dias correspondem a 26–33 colaboradores distintos, pelos limites inferior e superior das contagens FORMA. O total distinto exato permanece [nao verificado]. A distribuição dos 59 dias de pausa acima de 180 nas duas pontas por competência permanece [nao verificado], porque o anexo não cruza FORMA com competência.

Se a classe de 114 dias for juridicamente defeito, os limites de dias por competência são 09: 3–47; 10: 1–33; 11: 0–31; 12: 4–61. São limites independentes derivados das contagens por DEGRAU e FORMA, com total global de 114 dias. A contagem exata de colaboradores e dias por competência fica [nao verificado].

A classe completa acima de 180 nas duas pontas compreende 86 dias, incluindo os 26 do degrau 2 que já se enquadram na L-084 do turno inteiro. A incidência da publicação efetivamente ausente e seu impacto financeiro permanecem [nao verificado].

## Cruzamentos

- **ABONO-LE-O-CATALOGO:** BACKLOG registra a cura do efeito SUPRIME em `dia_pago.py:386-396` (15/11, situação de 19/12). Há arquivo comum com PAR-NAO-ADJACENTE, que mexe em `_papeis_do_turno`. A função específica compartilhada entre ABONO e ATA-PAUSA permanece [nao verificado]. (`app/docs/BACKLOG.md:2326`, `:1372`)
- **O50-CELULA-APOS-DESLIGAMENTO:** registrada 11/11, reaberta 17/12, trata gerador, regeneração e passivo pela porta. Em 19/12, duas portas automáticas da célula passaram a consultar o juiz de desligamento. O registro aponta dois arquivos sem nomeá-los. Cruzamento de função com a cura da pausa [nao verificado]. (`app/docs/BACKLOG.md:1512-1513`, `app/docs/PROMPTS.md:3959`, `app/docs/RELATO.md:1806`, `:1814`)
- **INTERVALO-PRE-ASSINALADO-CONTRATO:** o corte de 18/12 16:15 desloca a decisão para `periodos_do_dia`, com leitura de `intervalo_cadastrado`. O registro de 19/12 15:34 identifica os sítios `utils.py:2497` e `:1784` relativos ao previsto. Na cópia, `:1783-1787` pertence a `montar_grade_prevista_periodo_por_turno`, que também abriga a construção da ata. Cruzamento direto com `_match_marcos` ou `_alinhar_por_papel` permanece [nao verificado]. (`app/docs/CORTES.md:794`, `app/docs/BACKLOG.md:2923`, `app/docs/RELATO.md:1704`, `app/escala/utils.py:1783-1787`)
- **DIA-DA-BATIDA-JUIZ-UNICO:** o corte de 19/12 11:50 identifica essa obra como dona da entrada turno/marcos. A dependência material da cura sobre sua entrada única exige a quarta pergunta da ENTRADA-DE-OBRA. (`app/docs/CORTES.md:842-845`, `:854-857`)

O aval de 06/12 determina série para obras com arquivo comum. (`app/docs/PROMPTS.md:3573`)

## 20/12 07:47 · sessao e54fab68cdce · - · - · origem=Ronald (tmux)

O texto posterior responde à guarda em ambos os ramos. A obra fora aberta precisamente porque o casador desfazia o papel do par, e a correção preservou a comparação antiga, com exceção cumulativa de distância ≤90 minutos do próprio marco e >15 minutos da batida dona vizinha. Prevalece na retirada posterior ao casamento. O aval de 27/10 continua governando a atribuição inicial e o destino da pausa deslocada. (`app/docs/BACKLOG.md:2888`, 17/11 17:25; `app/docs/PROMPTS.md:2494`, 17/11 19:50; `app/docs/PROMPTS.md:1527`, 27/10 10:3x)

As referências `app/docs/CORTES.md:518` e `:672` são da cópia. Os textos vivos fornecidos em x_3 ocupam essas linhas com outros cortes. As posições vivas dos dois avais estão [nao verificado]. Os conteúdos são corroborados por `app/docs/PROMPTS.md:1552` (27/10 15:5x) e `:2494` (17/11 19:50).

- Degrau 1. A forma única tem ambas as pontas da pausa >180 minutos. Destino obrigatório CxR. A causa concreta da falta de turno no casador permanece [nao verificado]. (`app/docs/PROMPTS.md:1527`, 27/10; `app/escala/utils.py:1736-1744`)
- Degrau 2. CxR por L-084, ambas as pontas externas deslocadas. Dono CADASTRO. (`app/docs/LEIS.md:118`, 26/09 ~23:5x; `app/docs/PROMPTS.md:3996`, 18/12 11:42)
- Degrau 3. Ambas as pontas nominais da pausa >180 minutos exigem CxR. Nas demais formas a guarda preservada pode retirar batida >90, qualquer que seja a distância da dona, ou retirar batida ≤90 quando a dona está ≤15. A distância ao marco efetivamente casado governa a exceção. O eventual defeito anterior no fallback DP não foi individualizado pela sonda. (`app/docs/PROMPTS.md:1527`, `:2494`; `app/docs/CORTES.md:672` na cópia; `app/escala/utils.py:515-521`, `:583-594`, `:672-688`)
- Totais do dado x_1. 86 dias com destino CxR, sendo 27 dos degraus 1/2 e 59 do degrau 3. Sobram 115 dias de guarda fora dessa classe, 112 intermediários e três com ambas as pernas nominais ≤90. A guarda vigente responde pelas retiradas medidas. Se considerado o conflito entre preservar a guarda e preservar integralmente todo par reconhecido, a segunda interpretação afetaria os 115 dias e pelo menos 26 colaboradores. Os totais deduplicados e a distribuição exata por competência são [nao verificado].
- O defeito de publicação CxR e eventuais fallbacks indevidos pertencem à ESTRUTURA. A incoerência do cadastro pertence a CADASTRO, lista ao admin. (`app/docs/LEIS.md:124`, 02/10 22:5x, numerada 03/10 00:2x)

A origem da obra é o casador existente. A classe de publicação CxR deve utilizar o escritor do motor já autorizado. A referência específica à dependência dos sete dias do caso histórico consta em `app/docs/BACKLOG.md:940` (08/11).

## 20/12 07:47 · sessao 0510730a6437 · - · - · origem=Ronald (tmux)

**Precedência aplicável à ata**

- L-084, de 26/09, manda publicar CADASTRO x REALIDADE quando as duas pontas externas do turno distam mais de três horas dos marcos. Preserva o trabalhado. `app/docs/LEIS.md:118`
- ATA-PAUSA-ORDEM, de 27/10, manda a ata ler o juiz do par, sem limite próprio. ATA-PAUSA-NO-MOTOR, da mesma data, acrescenta o encaminhamento das pausas cujas duas pontas distam mais de três horas. `app/docs/PROMPTS.md:1527`, `app/docs/CORTES.md:520` (x_3 vivo).
- RESPOSTAS-1711-1950, de 17/11 às 19:50, substitui expressamente D1 das 18:00. Preserva a comparação anterior da guarda nos dois ramos do casador, com uma exceção cumulativa: distância do marco próprio ≤90 minutos e distância da dona >15 minutos. O corte posterior específico prevalece na retirada da batida. `app/docs/CORTES.md:664` (cópia), `app/docs/CORTES.md:674` (x_3 vivo).

| Degrau | Destino pela regra | Dono |
|---|---|---|
| 1 | CxR pela pausa com ambas as pontas >180 min. Ausência do turno no casador requer diagnóstico próprio. | CADASTRO pela classe medida. Eventual falha de alimentação ESTRUTURA [nao verificado]. |
| 2 | CxR pela L-084 externa. | CADASTRO. |
| 3 DP >90, dona >15 | Guarda vigente retira a batida. CxR adicional quando ambas as pontas da pausa >180. | Comportamento legal. |
| 3 DP ≤90, dona ≤15 | Guarda vigente retira a batida. | Comportamento legal. |
| 3 papel >90, dona >15 | Guarda vigente retira a batida. CxR adicional quando ambas as pontas da pausa >180. | Comportamento legal. |
| 3 papel >90, dona ≤15 | Guarda vigente retira a batida. | Comportamento legal. |

Fundamento da tabela: `app/docs/CORTES.md:674` (x_3 vivo), `app/docs/CORTES.md:520` (x_3 vivo), `app/docs/LEIS.md:118`, `app/docs/LEIS.md:124`, `app/escala/utils.py:583-595`, `app/escala/utils.py:672-688`.

O aval de 08/11 acrescentou a leitura do juiz no bloco METADE PAUSA. O de 18/12 determinou que, no turno L-084, a pausa pré-assinalada siga o resultado da main e o dia chegue à CxR. Nenhum desses textos retira a guarda posterior específica. `app/docs/PROMPTS.md:1984`, `app/docs/PROMPTS.md:3996`.

**Censo**

Os 174 dias do degrau 3 estão fora da exceção cumulativa. A retirada registrada nesses ramos é compatível com a guarda. Há 86 dias com ambas as pontas da pausa >180 minutos, sendo 26 do degrau 2. Restam 60 dias candidatos à publicação específica da pausa fora do degrau 2. O número que efetivamente ficou ausente da lista e a distribuição das FORMAS por competência são [nao verificado]. `x_1_decomposicao.txt`, `app/docs/CORTES.md:674` e `:520` (x_3 vivo).

A eventual falta de publicação na CxR é um defeito estrutural próprio, embora a incoerência de horário pertença ao cadastro. Pela L-099, somente a falha estrutural justifica fatia de código. `app/docs/LEIS.md:124`.

DECIDIDO PELA LEI app/docs/CORTES.md:674: conservar a guarda vigente nos dois ramos e cumprir a publicação específica de CxR da pausa.

## 20/12 07:46 · sessao 9f5abc579d4b · - · - · origem=Ronald (tmux)

- **Pausa >3 h nas duas pontas:** falta a publicação específica na cópia. Os escritores existentes publicam incoerência das pontas externas do turno ou extrapolação da janela HE. `app/ponto/motor_calculo_v2.py:1790-1812`, `:1839-1858`, `:1896`, `:1942`, `:2184-2199`, `:2241-2256`, `:3013`. Não há referência Python a `l084_pausa` ou `acusar_pausa_l084`. Eventual acusação incidental por período em x_1 é [nao verificado].

- **Obrigação vigente:** `app/docs/PROMPTS.md:1527` (27/10), `:1984` (08/11), preservando o aval ATA-PAUSA-NO-MOTOR. O texto integral da cópia em `app/docs/CORTES.md:518` (27/10 15:5x) exige 10/10 explicados por `l084_pausa` ou motivo nomeado por turno e igualdade de minutos, períodos, atraso e intrajornada no DIFF. A localização viva desse corte é [nao verificado], pois x_3 mostra outra linha 518. A dependência expressa da publicação está em `app/docs/BACKLOG.md:939-940` (27/10, 08/11, fechamento 11/12).

- **Leitor existente:** `app/ponto/services/cxr_na_lista.py:78-86`, `:141-162`, lavra o resultado do motor. `app/escala/services/cadastro_realidade.py:447-466`, `:1108-1114` agrega C12 à lista. O cron contempla competência corrente e anterior. `app/config/crons.py:1915-1925`, `app/ponto/services/cxr_na_lista.py:24-27`.

- **Dinheiro:** `app/ponto/motor_calculo_v2.py:664-741` pode trocar geometria por períodos e pausas da ata quando esta passa a explicar todas as batidas. Realizado, HE, intrajornada e noturno dependem dos intervalos (`:3059-3102`). Pontualidade lê diretamente `_match_marcos` (`:3353-3371`) e o juiz da volta (`:2370`, `app/escala/regua_defesa.py:454-487`). Retenção observa veredito e protestos, com exceção L-033 (`app/folha/export.py:1330-1353`, `:1422-1429`, `:1483-1486`). Impacto monetário efetivo em x_1 é [nao verificado].

- **09 exportada:** L-113 x DINHEIRO 2, de 25/11, determina que a L-113 vence fora da guarda (`app/docs/LEIS.md:161`). A 09 permanece guardada (`app/ponto/services/fechamento.py:22-55`). Apurar devido em memória por `recalcular_fechamento_mes(somente_leitura=True, calcular_devido=True)` (`:648-671`), comparar com pago e encaminhar diferenças à Pauta DP pela L-092 (`app/docs/LEIS.md:127`, 27/09). Guarda também protege DiaPago (`app/ponto/services/dia_pago.py:481-493`). Nenhuma alteração do gravado.

## 20/12 07:39 · sessao 045b471fd8c2 · HJ-066 · verificador · origem=Code

RESUMO: achado | bloqueia 0 | fila 3 | proximo: avaliar perda de navegacao e lacunas dos testes | onde: app/templates/core/dashboard_colaborador_v2.html:96

# HJ-066 — Relatório de verificação

A volta cumpre as alterações de HTML previstas no brief. O principal efeito funcional é a perda dos atalhos web para consultar o saldo individual de férias e os benefícios registrados. A confirmação e a recusa de férias continuam acessíveis. (`app/templates/core/dashboard_colaborador_v2.html:96`, `app/templates/core/dashboard_colaborador.html:134`, `app/templates/ferias/_meu_atendimento_ferias.html:8`)

## 1. Caminhos do colaborador

| Função | Situação depois do diff | Evidência |
|---|---|---|
| Consultar saldo de férias | Perdeu o atalho das duas dashboards. A URL direta continua autorizada ao titular. | `app/ferias/views.py:108` |
| Solicitar férias | A rota de solicitação já estava ausente. Agendar exige `editar_ferias`. | `app/ferias/urls.py:7`, `app/ferias/views.py:289` |
| Confirmar férias | Continua pelo Meu Atendimento. | `app/templates/ferias/_meu_atendimento_ferias.html:8` |
| Recusar férias | Continua pelo Meu Atendimento. | `app/templates/ferias/_meu_atendimento_ferias.html:12` |
| Consultar benefícios | Perdeu o atalho das duas dashboards. A URL direta continua autorizada ao titular. | `app/colaboradores/views.py:2067` |
| Solicitar benefício | A rota e o formulário específico continuam disponíveis por URL direta. | `app/colaboradores/urls.py:74`, `app/templates/colaboradores/solicitar_beneficio.html:16` |

### Caminhos que permanecem

- **Meu Atendimento.** Ambas as dashboards conservam o link. A view busca os agendamentos do próprio colaborador com confirmação aguardando e entrega os formulários de resposta. (`app/templates/core/dashboard_colaborador.html:81`, `app/templates/core/dashboard_colaborador_v2.html:78`, `app/chamados/views.py:662`, `app/chamados/views.py:683`)

- **Nova solicitação pelo Meu Atendimento.** A taxonomia contempla Benefícios e Férias. O botão depende da configuração `app_solicitacoes` da empresa, desligada por padrão. Abre um chamado, enquanto o formulário específico de benefício também registra uma `SolicitacaoBeneficio`. (`app/chamados/classificador.py:116`, `app/chamados/classificador.py:129`, `app/templates/chamados/meu_atendimento.html:48`, `app/chamados/services/solicitacoes_no_app.py:13`, `app/chamados/services/abertura.py:47`, `app/colaboradores/views.py:2149`)

- **API autenticada.** Permanecem os endpoints de consulta de férias e benefícios. O POST de férias retorna 405. A existência de telas correspondentes no aplicativo instalado em produção está [nao verificado]. (`app/api/urls.py:95`, `app/api/urls.py:96`, `app/api/views.py:2145`, `app/api/views.py:2183`)

- **Notificações.** O envio para confirmação de férias e o aviso de avaliação de benefício continuam produzindo endereços de destino. O service worker atual, ao receber um clique, focaliza uma janela existente ou abre `/`. (`app/ferias/views.py:962`, `app/colaboradores/views.py:2254`, `app/static/sw.js:102`)

### Caminhos de gestão que permanecem

- Navbar de gestão com Férias, Solicitações VA/VT e Benefícios VA/VT. O menu correspondente fica no ramo `user.is_staff`. (`app/templates/base.html:126`, `app/templates/base.html:254`, `app/templates/base.html:265`)
- Aba Férias do painel do colaborador, que carrega a seção por JavaScript. (`app/templates/colaboradores/partials/painel_colaborador.html:43`, `app/templates/core/_drawer_generico.html:176`, `app/ferias/views.py:852`)
- Painel de ausência derivada de férias, com link explícito para a gestão de férias, protegido pela permissão de visualizar ausências. (`app/templates/ponto/partials/painel_ausencia.html:140`, `app/ponto/services/ausencia.py:154`, `app/ponto/views.py:2079`)
- Botões Cancelar na criação de período e no agendamento. (`app/templates/ferias/criar_periodo.html:28`, `app/templates/ferias/agendar.html:31`)
- Retornos das operações de férias ao saldo. (`app/ferias/views.py:148`, `:242`, `:305`, `:331`, `:365`, `:368`, `:387`, `:435`, `:498`, `:722`, `:910`, `:911`, `:933`, `:934`, `:951`, `:960`, `:979`, `:1030`, `:1045`)
- Notificação ao DP por férias recusadas. (`app/ferias/views.py:1012`)
- Configurações de gestão com acesso à lista coletiva de benefícios. (`app/templates/core/config/hub.html:51`)

### F1 — FILA — Consultas individuais sem atalho web

**Contraexemplo concreto.** Um colaborador comum, sem permissão de gestão, que queira consultar o valor do seu VA pode entrar na dashboard, mas perdeu o link para Meus Benefícios. A view individual ainda permite seu acesso e apresenta os valores registrados. O mesmo ocorre com o saldo individual de férias. (`app/templates/base.html:265`, `app/templates/core/dashboard_colaborador_v2.html:96`, `app/colaboradores/views.py:2067`, `app/templates/colaboradores/beneficios_colaborador.html:29`, `app/ferias/views.py:108`, `app/templates/ferias/saldo.html:41`)

Classifico como FILA porque a retirada dos atalhos foi expressamente determinada em D1. Uso real dessas consultas por colaboradores em produção [nao verificado].

## 2. Dependências dos elementos retirados

| Leitor | Resultado da verificação |
|---|---|
| Navbar | O comentário afirma que todas as funções do colaborador são acessíveis pelos cards. Ficou desatualizado quanto às consultas retiradas. `app/templates/base.html:266` |
| JavaScript do relógio | Usa `hero-relogio` e `hero-data`, preservados. `app/templates/core/dashboard_colaborador_v2.html:135` |
| PWA | Usa `indicador-conexao`, preservado nas duas versões. `app/static/pwa.js:185` |
| CSS | Os seletores `.dashv2 > div` continuam encontrando os contêineres exteriores. `app/templates/core/dashboard_colaborador.html:5`, `app/templates/core/dashboard_colaborador_v2.html:5` |
| Service worker | Opera por URL e modo de navegação, com fallback de cache. `app/static/sw.js:33`, `app/static/sw.js:45`, `app/static/sw.js:68` |
| Testes anteriores | Localizam o link Justificar pelo conteúdo da âncora e pelo destino. Independem da posição dos cards retirados. `app/ponto/tests/test_envio_justificativa_unico.py:668`, `:717` |
| Scanner de URLs | Lê a v1 e procura `fetch`, XHR, URLs literais e ações de formulários. Os links Django removidos dos cards escapavam desses padrões. `app/tools/check_frontend_urls.py:28`, `:33`, `:48` |

Dependência posicional dos quatro cards em outro leitor, script ou ferramenta [nao verificado]. A busca estática não revelou referência desse tipo.

Existência de dashboards antigas no cache de dispositivos reais [nao verificado]. O fallback permanece previsto em `app/static/sw.js:48`.

## 3. Integridade do HTML

| Decisão | Resultado |
|---|---|
| D1 | Os quatro cards foram retirados integralmente. A segunda linha do Financeiro da v2 também saiu. `app/templates/core/dashboard_colaborador.html:134`, `app/templates/core/dashboard_colaborador_v2.html:96` |
| D2 | Financeiro e Holerites permanecem. A linha da v2 perdeu a margem inferior de 8px e recebeu o espaçador equivalente ao de Ausência. `app/templates/core/dashboard_colaborador_v2.html:92`, `:98`, `:100`, `:104` |
| D3 | O diff fornecido preserva os demais cards, os contêineres externos e os modais de cadastro. `app/templates/core/dashboard_colaborador.html:155`, `:158`, `app/templates/core/dashboard_colaborador_v2.html:108`, `:111` |
| D4 | As rotas e views continuam presentes na cópia. `app/ferias/urls.py:13`, `app/colaboradores/urls.py:73` |

**Tags balanceadas.** A conferência de aninhamento das tags estruturais encontrou 90 pares na v1 e 77 na v2, sem fechamento incompatível ou abertura pendente. Os fechamentos do Financeiro e dos contêineres externos estão em `app/templates/core/dashboard_colaborador.html:152`, `:153`, `:155`, `:156` e `app/templates/core/dashboard_colaborador_v2.html:103`, `:105`, `:106`, `:108`, `:109`.

A largura de Holerites conserva a distribuição em duas colunas por `flex:1;min-width:0` e pelo `box-sizing:border-box` global. A aparência efetivamente renderizada em navegador [nao verificado]. (`app/templates/core/dashboard_colaborador_v2.html:99`, `:100`, `:104`, `app/static/css/hasner-ponto.css:46`)

A comparação independente byte a byte contra a main e a identidade Git do checkout estão [nao verificado]. A verificação do escopo do diff usa o anexo x_7 fornecido.

## 4. Para quem cada dashboard é servida

- **V2:** a rota `core:dashboard` escolhe a dashboard do colaborador quando `tem_acao(user, 'ver_dashboard_gestao')` é falso, após as guardas iniciais de autenticação, senha e comunicados. (`app/core/urls.py:17`, `app/core/views.py:137`, `:142`, `:156`, `:179`, `:269`)
- **V1:** permanece como template diretamente renderizado pelos testes. A busca de referências encontrou a escolha da v2 na view e nenhuma seleção da v1 por rota. Outros consumidores externos [nao verificado]. (`app/core/views.py:269`, `app/ponto/tests/test_envio_justificativa_unico.py:668`, `app/core/tests/test_dashboard_colab_sem_ferias_beneficios.py:51`)
- **Gestão:** usuários com `ver_dashboard_gestao` seguem pelo ramo de gestão. O perfil `supervisor_posto` é redirecionado à dashboard do supervisor. (`app/core/views.py:179`, `:224`, `:226`)
- **URL legada:** `/colaborador/dashboard/` redireciona para a mesma `core:dashboard`. (`app/core/urls.py:18`)

O universo de 719 pessoas elegíveis mencionado no brief está [nao verificado].

## 5. Testes, RED e mutantes [nao verificado]

T1 e T2 fazem GET real autenticado, verificam HTTP 200, confirmam o template v2 utilizado e extraem os links do HTML da resposta. T3 renderiza diretamente o template v1 com contexto mínimo. Os destinos esperados são obtidos por `reverse()`. (`app/core/tests/test_dashboard_colab_sem_ferias_beneficios.py:26`, `:29`, `:32`, `:34`, `:35`, `:48`, `:55`)

| Execução | Placar fornecido | Motivo esperado no código |
|---|---|---|
| Controle | 35 testes, OK (`x_4_placar.txt:1`) | T1, T2 e T3 satisfeitos. | [nao verificado]
| RED | 4 falhas, 2 em T1 e 2 em T3 (`x_4_placar.txt:2`) | Os dois destinos proibidos em cada versão. `app/core/tests/test_dashboard_colab_sem_ferias_beneficios.py:41`, `:55` |
| M1 | 1 falha em T1 (`x_4_placar.txt:3`) | Retorno do link de férias na v2. `app/core/tests/test_dashboard_colab_sem_ferias_beneficios.py:41` |
| M2 | 1 falha em T1 (`x_4_placar.txt:4`) | Retorno do link de benefícios na v2. `app/core/tests/test_dashboard_colab_sem_ferias_beneficios.py:41` |
| M3 | 1 falha em T3 (`x_4_placar.txt:5`) | Retorno do link de férias na v1. `app/core/tests/test_dashboard_colab_sem_ferias_beneficios.py:55` |
| M4 | 1 falha em T2 (`x_4_placar.txt:6`) | Remoção do link de Holerites. `app/core/tests/test_dashboard_colab_sem_ferias_beneficios.py:45` |

O RED e os quatro mutantes apresentam exatamente os testes e as quantidades de falhas esperados. Os tracebacks com as asserções individuais de cada execução estão [nao verificado]. [nao verificado]

A volta registra 20.997 testes, zero vermelhos, Ruff zero e `rc=0` para o hash informado. (`x_5_volta.txt:1`) [nao verificado]

### F2 — FILA — Teste antigo de solicitação de férias sem mordida [nao verificado]

**Contraexemplo concreto.** `test_solicitacao_duplicada_bloqueada` cria uma solicitação, faz POST para `/ferias/solicitar/` e verifica somente que continua existindo um registro. A URL não consta das rotas atuais. Uma resposta 404 satisfaz a mesma contagem esperada. (`app/ponto/tests/test_fluxos.py:150`, `:161`, `:168`, `app/ferias/urls.py:7`)

É uma lacuna preexistente. A HJ-066 não modificou esse teste nem as rotas de férias, conforme x_7. [nao verificado]

### F3 — FILA — Limite da proteção dos novos testes [nao verificado]

**Contraexemplo concreto.** Um card restaurado com `href="{% url 'ferias:saldo_ferias' colaborador.id %}?origem=dashboard"` levaria novamente ao saldo. A comparação de igualdade entre o `href` extraído e o `reverse()` deixaria passar esse destino com query string. (`app/core/tests/test_dashboard_colab_sem_ferias_beneficios.py:27`, `:41`, `:55`)

As quatro mutações fornecidas demonstram a mordida sobre os cards originais. A variante acima foi deduzida estaticamente. Sua execução [nao verificado].

## 6. Classes de reprovação

| Classe | Veredito |
|---|---|
| Segundo juiz | Nenhum introduzido. A seleção da dashboard continua perguntando a `tem_acao`. `app/core/views.py:179`, `app/colaboradores/mixins.py:322` |
| Segundo escritor fora da porta | Nenhum introduzido pelo diff. A confirmação continua delegada ao serviço de férias. `app/ferias/views.py:1001`, `app/ferias/services.py:912` |
| Relógio fora da borda | Nenhuma nova leitura de relógio de negócio. O teste usa `freeze_time`. `app/core/tests/test_dashboard_colab_sem_ferias_beneficios.py:13` |
| Derivação paralela | Nenhuma introduzida. As alterações dos templates são estruturais. `app/templates/core/dashboard_colaborador_v2.html:96`, `app/templates/core/dashboard_colaborador.html:134` |
| Selo sem mordida | Os novos testes matam os quatro mutantes previstos. Há as lacunas F2 e F3. `x_4_placar.txt:3`, `:4`, `:5`, `:6` | [nao verificado]
| Campo com dois significados | Nenhuma mudança em campos de domínio no diff fornecido. `app/core/tests/test_dashboard_colab_sem_ferias_beneficios.py:16`, `app/templates/core/dashboard_colaborador_v2.html:96` |

O GET de saldo já sincronizava os períodos aquisitivos. Existe também a rotina de sincronização de férias agendada no código. O efeito da redução de visitas ao saldo sobre a produção está [nao verificado]. (`app/ferias/views.py:118`, `:124`, `app/config/crons.py:483`)

## Parecer final

**BLOQUEIA 0 | FILA 3.** A retirada solicitada foi realizada e as funções de confirmação e recusa permanecem acessíveis. A conclusão considera o diff e o placar fornecidos, com as três pendências descritas acima. (`app/templates/core/dashboard_colaborador_v2.html:96`, `app/templates/ferias/_meu_atendimento_ferias.html:8`, `x_5_volta.txt:1`)

Verificação realizada somente por leitura, sem execução da suíte ou alteração de arquivos. Banco, logs e comportamento efetivo em produção [nao verificado]. [nao verificado]

## 20/12 07:35 · sessao 935fb9325ae4 · PISTA-PESO · construtor · origem=Code

RESUMO: verde | proximo: Code conferir RED-CERTO e suite com opus verificador | onde: bin/tests/test_pista_admissao.sh:700

## PISTA-PESO c11 — entrega do construtor

**D1 — B1.** O preparo, a montagem dos argumentos e a abertura do log tratam qualquer `Exception` comum como infraestrutura 71 antes do `Popen`. Respostas inválidas de `nproc` produzem a recusa por capacidade inconclusiva. O terminal publica o rc e libera o peso. Após o lançamento, a dúvida conserva a reserva. (`bin/pista_roda.sh:75-118,130-151`, `bin/pista.sh:73-93,144-149`)

**D2 — B2.** A volta confere os IDs das duas raízes sob a trava, antes de mover qualquer recibo. IDs no segundo corrente ou adiantados provocam recusa com rc 71. (`bin/pista.sh:296-328`)

A virada do ano foi resolvida com os campos existentes:

- Pedidos novos usam a ocorrência anual mais próxima de `ordem`, distinguindo a virada nos dois sentidos. (`bin/pista.sh:113-124`)
- Legados usam o ano do `fim`. Um ID de dezembro cujo término ocorreu em janeiro é atribuído ao ano anterior. (`bin/pista.sh:108-110,125-131`)
- A igualdade com o segundo corrente provoca recusa inclusive para IDs de outro ano. (`bin/pista.sh:325-326`)

Uma repetição anual futura ou um retrocesso do relógio após a restauração constitui limitação do predecessor fornecido. (`x_2_servidor_antigo.sh:24-27`)

## D3/D4 — Cobertura

- **Caso16:** recusa a volta com ID adiantado e corrente, confirma inventário preservado, aceita a volta no segundo seguinte e executa outro pedido do mesmo SHA, com ID próprio e recibo rc 1. O recibo anterior conserva rc 0. (`bin/tests/test_pista_admissao.sh:700-791`)
- **Caso18:** injeta bytes inválidos no SSH e no `nproc` após o aceite. Exige rc 71, peso em voo zero, peso em fila zero e execução posterior bem-sucedida. (`bin/tests/test_pista_admissao.sh:821-859`)
- **Caso23:** exercita janeiro antecipado em dezembro e a aceitação da volta com histórico de dezembro após a virada. (`bin/tests/test_pista_admissao.sh:996-1026`)

Uma tentativa do caso16 atingiu o limite de espera pelo log do predecessor. O uso direto de `basename` nesse caso eliminou o custo das centenas de chamadas ao dublê Python. A repetição passou. (`bin/tests/test_pista_admissao.sh:714,741`)

## D5 — Mutantes exercitados

| Decisão | Mutação exata | RED observado |
|---|---|---|
| D1 preparo | `bin/pista_roda.sh:92` — trocar `except Exception as e:` por `except (OSError, Recusa, subprocess.CalledProcessError, TypeError) as e:` | Caso18, rc 1, `ssh_bytes: falha anterior ao run prendeu pedido`. |
| D1 nproc | `bin/pista.sh:90` — trocar `except Exception:` por `except (OSError, subprocess.SubprocessError):` | Caso18, rc 1, `nproc_bytes: falha anterior ao run prendeu pedido`. |
| D2 recusa | `bin/pista.sh:326` — trocar `raise Recusa(f"pista: id ainda reutilizavel na volta: {d.name}")` por `pass` | Caso16, rc 1, volta indevidamente aceita. |
| D2 virada | `bin/pista.sh:129` — trocar `if segundo > fim.strftime("%m%d%H%M%S"):` por `if False:` | Caso23, rc 1, dezembro anterior impediu a volta em janeiro. |

Os quatro mutantes falharam pelo motivo correspondente à regra removida. (`bin/tests/test_pista_admissao.sh:775,848,1025`)

## Prova local

`bash -n` individual retornou rc 0 nos três arquivos. (`bin/pista.sh:1`, `bin/pista_roda.sh:1`, `bin/tests/test_pista_admissao.sh:1`)

Execução dos casos selecionados com os dublês locais, rc 0:

```text
OK caso16
OK caso18
OK caso23
```

(`bin/tests/test_pista_admissao.sh:137-155,700,821,996,1029-1042`)

LEI-AKITA: origem=bin/pista_roda.sh:suite e bin/pista.sh:main, testemunha=recibo rc da pista, RED=casos 16, 18 e 23, quem-mais-le=bin/suite.sh:670-678,732 e bin/pista_certifica.sh:74, juizes novos=0, padrao=n/a (instrumento)

Relatório gravado em [r.md](/tmp/tmp.SglOZUfPcj/r.md).

Certificação pelo Code e opus, suite inteira, execução real nas pistas e identidade Git da base [nao verificado]. [nao verificado]

## 20/12 07:29 · sessao 278b79866c8f · - · - · origem=Ronald (tmux)

P2 concluída e encaminhada à consolidação, com sondas para CARTA, O261, LENVIVOS, ORFAS, PREVISTO e CRON.

- LASTRO-BORDAS já decidida em x_4, com incidência zero.
- ORFAS (1) já autorizada para obra em x_4. Os itens restantes aguardam evidência.
- O261 (7) contém decisão anterior F5C-3 (b), expressamente registrada em `app/docs/RELATO-ARQUIVO.md:48310`.
- PREVISTO exige distinguir divergência de exportação de dano financeiro atribuível à concorrência. `app/folha/services/vigia_txt.py:120-202`
- CRON exige os arquivos reais de logs para medir incidência histórica. `bin/sonda_leitura.sh:204`

As sondas não foram executadas contra produção [nao verificado]. Nenhum arquivo foi criado, modificado ou apagado.

_5515 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
