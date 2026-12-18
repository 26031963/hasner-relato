# CODEX-ESTADO

> Ultima resposta processada: **18/12/2026 17:57** · publicado em **18/12/2026 17:57** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 18/12 17:57 · sessao a8008a3f8ea3 · - · - · origem=Ronald (tmux)

As quatro sondas são viáveis por leitura dos juízes reais. Encaminhei ao agente principal os corpos das funções, os critérios e as referências.

- 1462 — Pareador e autoridade do vínculo. `app/ponto/turnos.py:592-607,3295-3389`
- 1622 — Derivação do realizado usada pelo escritor. `app/ponto/services/fechamento.py:1334-1337`
- 1674 — Validação vigente e juiz da folga lançada. `app/chamados/models.py:4164-4202`, `app/ponto/precedencia.py:212-237`
- 1795 — Retrato recortado à matrícula sintética, enriquecido pelo juiz da Gestão de HE. `app/ponto/services/gestao_he.py:234-395`

Resultados e duração em produção [nao verificado].

## 18/12 17:57 · sessao 7ce983026ad9 · - · - · origem=Ronald (tmux)

- Porta de pertença integral, `turnos_do_colab(c, None, None, ate=agora)`, com identidade por PK e recorte posterior pelo comparador. `app/ponto/turnos.py:1864-1882,3140-3232`.
- Leitor C9, `pares_separados_pelo_teto(ts)`. Na main, situação implícita `separado`. Na candidata, situação explícita conforme x_3. A isenção deve exigir o mesmo par de PKs separado→fechado com aviso, com preservação da composição. `app/ponto/turnos.py:190-220,1885-1963`.
- Realizado, `realizado_do_dia(c, d, turnos=ts)._asdict()`. Vínculo, `vinculo_do_dia_carregado(c.pk, d)`. `app/ponto/turnos.py:581-584,757-777`, `app/escala/alimentacao.py:301-328`.
- Universo financeiro pela autoridade, `universo_da_competencia(mes, 2026, empresa_id)`. Para pertença, considerar também todos os colaboradores com batidas apuráveis. `app/ponto/services/fechamento.py:505-566`, `app/ponto/turnos.py:2992-3026`.
- Custo histórico do mensal de frota, 117 segundos por competência, aproximadamente 5,85 minutos por árvore para três competências. Custo atual e carga adicional [nao verificado]. `app/ponto/services/fechamento.py:2043`.

## 18/12 17:56 · sessao cafba887437f · - · - · origem=Ronald (tmux)

- **Decisão 1 parcial.** Wizard e Limbo passaram a adquirir Empresa → Colaborador antes de editar o template. A frota corrente e futura ainda reexecuta a seleção e pode encontrar um novo vínculo de outro colaborador após a confirmação inicial. Nesse caso, o novo helper pode levantar `EntregaNaoTravada`, subclasse de `RuntimeError`. `app/escala/services/cadastro_tipo.py:342-372`, x_1 `app/escala/services/cadastro_tipo.py:157`, `app/folha/export.py:645-665`.

- **Plano de Folgas parcial.** A ordem nominal é Empresa → Colaborador → vínculo, mas a Empresa vem de instância anterior à espera. A transferência concorrente pode deixar o dono relido em outra Empresa, levando o recálculo a barrar a escrita por ordem de trava ou empresa alterada. `app/escala/views_plano_folgas.py:115-124`, `app/ponto/services/fechamento.py:1115-1138`.

- **Inversão concreta do posto.** A propagação agora toma Empresa → Colaborador → Posto. A retratação mantém Posto → Colaborador. A alteração do município também segura Posto antes de regenerar dias com cobrança viva, adquirindo Empresa → Colaborador depois. Há ciclo possível entre os atos. x_1 `app/colaboradores/services/feriado_do_posto.py:366-368`, HEAD `app/colaboradores/services/feriado_do_posto.py:347-355`, `app/chamados/models.py:315-326`, `app/colaboradores/services/estrutura.py:53-79`, `app/colaboradores/services/vinculo.py:989-998`, `app/ponto/portas/celula.py:267-279`.

- **Decisão 2 parcial.** A tela do posto permite modificar seu `empresa_id`. `transferir_posto` utiliza o posto carregado antes da espera. Uma alteração concorrente pode fazê-lo salvar a Empresa antiga do posto. `app/colaboradores/views.py:789`, `:899-929`, `:1501`; x_1 `app/colaboradores/views.py:1518-1523`.

- **Vínculo e escala-auto.** O vínculo continua consumindo o veredito calculado antes da trava, inclusive piso baseado no corte, situação e snapshot. Escala-auto calcula a próxima competência e grava o template derivado antes do helper. `app/colaboradores/services/vinculo.py:64-86`, `:99-142`, x_1 `:209-220`, `app/escala/services/escala_auto_executor.py:24-31`, `:99-103`.

- **Decisão 4 parcial.** O POST de aprovação agora chama `trancar_periodo` dentro da transação. Para competências grandes, o processo externo nasce antes do commit e pode medir a tranca ainda invisível. x_1 `app/ponto/views.py:1403-1404`, `app/ponto/services/fechamento.py:1834-1839`, HEAD `app/chamados/services/competencia_trancada.py:305-332`.

- A prévia de feriado engloba todos os segmentos em um atomic, podendo disparar `RuntimeError` por acumulação fora da ordem de PK. Essa entrada é exclusiva da sombra. HEAD `app/colaboradores/services/feriado_do_posto.py:224`, `:399-401`, `:418-424`.

A ocorrência efetiva das corridas, dos deadlocks e das exceções em produção está [nao verificado].

## 18/12 17:55 · sessao e13e7f325aee · - · - · origem=Ronald (tmux)

O sítio da troca em memória é `app/ponto/motor_calculo_v2.py:3068`. Ampliar a guarda com o predicado de elegibilidade preserva os cálculos existentes de desconto integral, base HE e indenização (`:3072-3094`).

A substituição deve alcançar o método da classe `Motor12x36`, incluindo Plantão, CE e Intermitente (`:3831-3856,3868`). A L-084 usa as pontas originais do par e do dia geométrico, alimentando o juiz existente (`:1737-1749,1769-1790,2186-2202`).

A fixture F7c efetiva possui cadastro **07–19**, com pausa 12–13 e batidas 09:30/12/13/15 (`app/ponto/tests/test_o280_bateria_da_lei.py:1167-1170,2106-2110`). A reprodução sem lavra pode utilizar cadastro transitório, `_bats`, `montar_periodos` e `calcular_periodo`, exigindo 330/0/0 na main e 270/60/0 na intervenção. Execução [nao verificado].

A autoridade de vínculo, inclusive nas bordas geométricas, está em `app/ponto/services/fechamento.py:266-276`, usando `vinculo_do_dia`. A atribuição financeira continua pela data publicada pelo cálculo mensal (`app/ponto/motor_calculo_v2.py:2742-2744,2847`).

## 18/12 17:55 · sessao 1dd5bbd156d7 · - · - · origem=Ronald (tmux)

A projeção diária pode chamar `dia_pago.lavrar` em uma cópia da função em memória, substituindo exclusivamente a persistência final por `return novas`. Seus argumentos vêm do fechamento real capturado na linha 1389. Isso preserva folga trabalhada, feriado, créditos, horas órfãs e rubricas de ajustes. `app/ponto/services/dia_pago.py:160-397`; `app/ponto/services/fechamento.py:1463-1491`.

O F7c real utiliza cadastro **07–19**, pausa 12–13, e batidas 09:30/12/13/15. Sua reprodução pode usar `TipoEscala` e `EscalaColaborador` não salvos, `_bats`, `get_motor`, `celulas_do_ato` com mapa vazio e `calcular_mes`. A execução permanece [nao verificado]. `app/ponto/tests/test_o280_bateria_da_lei.py:1167-1170,2086-2110`; `app/escala/alimentacao.py:24-51`.

## 18/12 17:54 · sessao 5e721f000ef6 · - · - · origem=Ronald (tmux)

**Bloqueios encontrados por leitura estática:**

- `validar_inline` trava Colaborador antes de chamar a validação, inclusive para `declara_falta`. O novo helper exige Empresa anterior ao Colaborador e levanta `EntregaNaoTravada`, subclasse de `RuntimeError`. `app/chamados/views_cobrar.py:172`, `:218`, `:226`; `app/chamados/services/validacao.py:759`; pós-x_1 `app/chamados/services/materializacao.py:2372`, `app/ponto/services/fechamento.py:2399`; `app/folha/export.py:645`, `:659`.
- Fio e lote de validação ainda podem entrar com Colaborador travado quando a pergunta principal tem outro motivo, mas a materialização da disputa alcança uma irmã `declara_falta` pronta. `app/chamados/services/fio.py:874`; `app/chamados/services/validacao.py:862`, `:1199`; `app/chamados/services/materializacao.py:2494`.
- Edição administrativa de férias trava Agendamento e Período antes de `_trocar_janela`, que agora trava Empresa e Colaborador. A concorrência com cancelamento tem ordem inversa. `app/ferias/views.py:471`, `:537`, `:542`; pós-x_1 `app/ferias/services.py:700`, `:734`.
- Aprovação de solicitação trava a Solicitação antes de Empresa e Colaborador. `app/ferias/views.py:802`, `:818`; pós-x_1 `app/ferias/services.py:785`.
- Regularização de retorno grava Justificativa antes de adquirir Empresa/Colaborador pela porta de ausência. A aprovação concorrente da justificativa tem ordem inversa. `app/ponto/services/regularizacao.py:87`, `:89`, `:116`; pós-x_1 `app/ponto/services/justificativa.py:155`, `:172`.

As aprovações direta e em lote de justificativa, a materialização retroativa e o Resolver passam a adquirir Empresa/Colaborador antes dos respectivos donos inferiores, preservando o atomic por item. `app/ponto/views.py:1871`; `app/ponto/services/justificativa.py:168`, `:526`; pós-x_1 `app/ponto/services/veredito_celula.py:259`.

O helper confirma conjunto e FK com releitura e rollback do savepoint, exige posição da Empresa no registro de travas e rejeita nova PK fora de ordem. Pós-x_1 `app/ponto/services/fechamento.py:2392-2417`.

Ocorrência em produção e resultados dos testes [nao verificado]. [nao verificado]

## 18/12 17:53 · sessao ca603e993001 · - · - · origem=Ronald (tmux)

- Universo e janelas: `universo_da_competencia` e `janela_fechamento`, conforme `app/ponto/services/fechamento.py:505-568,746-750`.
- Proteções reais: `empresas_exportadas_no_escopo` e `empresas_com_competencia_guardada`, em `app/ponto/services/fechamento.py:1867-1889,1932-1944`.
- Mensal efetivo: capturar o objeto retornado pela leitura em `app/ponto/services/fechamento.py:1389`, com `calcular_devido=True`.
- Diário efetivo: executar `dia_pago.lavrar` com os argumentos de `app/ponto/services/fechamento.py:1460-1499`, interceptando a linha 393 de `app/ponto/services/dia_pago.py` antes da persistência. A variável `novas` já contém todos os objetos calculados, inclusive o ajuste mensal sem dia.
- Campos financeiros e unidades: `app/ponto/services/dia_pago.py:34-44`. Eventos-horas do exportador: `app/folha/export.py:388-475`.
- Execução na sombra e resultados [nao verificado].

## 18/12 17:53 · sessao e375e2d5179f · MOTOR-LE-O-TURNO · leitura · origem=Code

RESUMO: bloqueia 2 | proximo: redesenhar o momento do fecho autorizado e completar o DIFF financeiro | onde: app/ponto/turnos.py:1283-1286

**DECIDIDO PELA LEI L-085, L-123 e LEI-AKITA 9: redesenhar | contestavel.** O segundo laudo demonstra que restringir o predicado de elegibilidade foi insuficiente para preservar a pertença dos pares seguintes. `app/docs/LEIS.md:119,146`, `CLAUDE.md:30-31`.

A cópia disponível contém o fecho anterior à n1e. As referências à candidata correspondem ao patch x_6. Identidade Git e execução da n1e [nao verificado].

## 1. Bloqueio 1 — pertença

### Mesma família, outra geometria

Os dois verificadores encontraram regressões causadas pela alteração da lista de turnos que `_vespera` consulta durante o pareamento. A diferença está na elegibilidade do primeiro par.

| Laudo | Primeiro par | Segundo par prejudicado |
|---|---|---|
| x_1 | 390 min, teto da jornada 960 | 30 min |
| x_2 | 870 min, teto da jornada 732 | 180 min |

`app/ponto/turnos.py:85-89,1283-1286`, x_6, `app/ponto/turnos.py:1456-1460`.

A guarda da n1e resolveu a geometria específica de x_1. O primeiro par de x_2 satisfaz integralmente a classe autorizada. Portanto, apertar novamente a elegibilidade excluiria casos que o aval manda fechar. `app/docs/CORTES.md:730-733`.

### Menor cura local

Em `_vespera`, reconhecer que um turno fechado pela nova exceção ocupava a véspera quando permanecia aberto. O carimbo existente permite identificar esse fechamento. x_6, `app/ponto/turnos.py:176-180,1293-1299,1513-1514`.

Isso resolveria a geometria imediata de x_2:

- D recebe os 870 min do primeiro par, com excesso de 138 min.
- D+1 conserva os 180 min do segundo par.

`app/ponto/turnos.py:85-89,307-315,1283-1286`.

**Essa cura local é insuficiente para a família inteira.** Na main, a separação também produz uma saída órfã, cuja existência pode ocupar outro dia nas consultas posteriores. A n1e elimina essa ocupação ao fechar antecipadamente o par. `app/ponto/turnos.py:1459-1460,1283-1286`.

Um RED adicional deve exercitar justamente esse efeito. Conservar o primeiro par de x_2, cadastrar D+1 com marcos 21:30–05:42 e deslocar o segundo par de 05:00–08:00 para D+2. A saída órfã de D+1 ocupa aquele dia na main. O fechamento antecipado permite que o segundo par seja puxado para D+1. Derivação estática de `app/ponto/turnos.py:293-315,1283-1286,1459-1460`. Execução [nao verificado].

### Trajetórias alcançadas

- Os **11 pares de origem**, todos atravessando a meia-noite, passam pela nova trajetória de fechamento antecipado nas geometrias fornecidas.
- Os **3 domingos representativos da competência 10** também passam por ela.
- São **14 pares**, incluindo os dois de 29/11 já contados entre os onze. Todos podem alterar os insumos das consultas seguintes de `_vespera`.

x_6, `app/ponto/tests/test_teto_vira_aviso.py:22-75`.

O col879 sintético acrescenta outro controle dessa classe, com 1.287 min e excesso de 507 min. x_6, `app/ponto/tests/test_h_portao_teto_do_dia.py:33-42`.

Quantidade de pares seguintes efetivamente afetados na frota [nao verificado].

### Medida necessária

Comparar, pela identidade das batidas, os resultados completos de `turnos_do_colab` na main e na candidata, incluindo os dias seguintes a cada fechamento novo. Registrar dia julgado, abertura, orfandade, composição das batidas, realizado e C9. A contagem precisa abranger todas as ocorrências, inclusive mudanças de vínculo e de competência. `app/ponto/turnos.py:1955-1963`, `CLAUDE.md:26-27`.

Há também um efeito independente a conferir no motor. O fechamento novo disponibiliza um fim de período que pode acionar a herança de até seis horas. Preservar a pertença no pareador, isoladamente, é insuficiente para certificar o dia pago. `app/ponto/motor_calculo_v2.py:2663-2691,2707-2716`.

## 2. Bloqueio 2 — PRONTO financeiro

**O PRONTO é por colaborador da frota**, originalmente nas competências 10 e 11, estendido à medida das competências 10, 11 e 12 pelo corte de 13:20. A dobra de feriado devida pelo ciclo tem exclusão expressa. `app/docs/PROMPTS.md:3995,4001`, `app/docs/CORTES.md:732-733`.

O caso possível constitui teste adversarial e evidencia um caminho financeiro que precisa ser medido. Sua ocorrência em produção permanece [nao verificado]. [nao verificado]

### Contraexemplo da janela ativa

Com marcos 21:30–05:42 e batidas 00:00–22:00 em D:

| Medida | Minutos |
|---|---:|
| Vão | 1.320 |
| Teto | 732 |
| Distância circular da entrada, no pareador | 150 |
| Distância ancorada da entrada, no motor | 1.290 |
| Distância ancorada da saída, no motor | 462 |

O pareador permite o fechamento e o motor afasta a janela pela L-084. Com previsto líquido de 432 e intervalo suprimido de 60, a consequência potencial é **828 min de HE**, sendo 120 HE50 e 708 HE100. `app/ponto/turnos.py:333-346,1446-1453`, x_6, `app/ponto/turnos.py:1453-1460`, `app/ponto/janela_he.py:20-70`, `app/ponto/motor_calculo_v2.py:1746-1758,3151-3165`.

A execução deste caso [nao verificado].

### O DIFF da n1e precisa entregar

Para cada competência, colaborador e dia:

- Identidade dos pares, dia da jornada e vínculo.
- Vigência da janela, situação das duas pontas, piso, extra declarada e decisões vigentes.
- HE pendente e rubricas pagáveis antes/depois, incluindo HE50, HE100, componentes noturnos e de feriado, trabalhado, intrajornada e demais rubricas afetadas.
- Dobra efetivamente devida pelo ciclo e saldo de HE paga sem decisão após sua exclusão.

`app/ponto/services/espelho.py:741-768`, `app/ponto/services/he_pendente_lavrado.py:98-116`, `app/ponto/services/dia_pago.py:197-210`, `app/docs/CORTES.md:730-733`.

O fechamento exige **nenhum aumento residual de HE paga sem decisão por colaborador e competência**, com cada alteração diária explicada. A dobra integra HE100 e deve ser descontada uma única vez. `app/docs/PROMPTS.md:3995`, `app/ponto/motor_calculo_v2.py:349-357,1994-2016`.

Os 1.728 min citados no laudo anterior correspondem aritmeticamente a quatro dobras de 432. A incidência dessas quatro dobras na frota [nao verificado].

Portas da medida:

- `recalcular_fechamento_mes(..., somente_leitura=True)` para o mensal. `app/ponto/services/fechamento.py:648-670`.
- `espelho_do_colab` e `he_pendente_lavrado.apurar` para pendências e decisões. `app/ponto/services/espelho.py:1258`, `app/ponto/services/he_pendente_lavrado.py:125`.
- Resultado diário pela autoridade consumida por `dia_pago.lavrar`. `app/ponto/services/fechamento.py:1464-1478`, `app/ponto/services/dia_pago.py:197-210`.

O universo deve incluir colaboradores sem fechamento gravado anterior, excluídos pelo recorte atual de `diff_frota.medir`. `app/ponto/services/diff_frota.py:61-88`.

**x_7 ainda não entrega essa medida.** O `diverge=0` informado pertence ao carimbo da sombra da n1d. `bin/sombra.sh:545-553`. Resultado financeiro da n1d e da n1e [nao verificado].

## 3. Portão do PRINCÍPIO

| Bloqueio | Prova disponível | Prova faltante |
|---|---|---|
| 1 — pertença | Contraexemplo estático com produtor identificado em `app/ponto/turnos.py:1958-1961` | Reprodução pela porta `turnos_do_colab` com cadastro, batidas e vínculo, seguida de conferência do dia pago. [nao verificado] |
| 2 — dinheiro | Caminho até o escritor identificado e N9 escrito pela porta do espelho. x_6, `app/ponto/tests/test_teto_vira_aviso.py:441-453` | Execução dos controles financeiros, reprodução do caso de 828 min e DIFF integral. [nao verificado] |

O PRINCÍPIO exige reprodução por porta de produção ou dado real. A identificação estática de um produtor estabelece alcançabilidade candidata. A execução permanece necessária. A dúvida bloqueia. `CLAUDE.md:162-170`.

Uma reprodução com dados sintéticos pela porta real pode cumprir a prova da LEI-AKITA 6. A ocorrência na frota é uma medida adicional, exigida expressamente pelo aval financeiro. `CLAUDE.md:165-166`, `app/docs/CORTES.md:733`.

## 4. Contrato da próxima volta — redesenhar

### Desenho

A decisão do excesso permanece no fecho E→S. A materialização do fechamento autorizado deve ser adiada até que o pareador tenha julgado os pares seguintes, aproveitando a fronteira dos pós-passes que já existe. `app/ponto/turnos.py:1453-1463,1503-1508`.

O desenho candidato deve:

1. Determinar a admissibilidade e o dia do par pelo juiz existente, guardando a decisão e a identidade das pontas.
2. Conservar, durante o julgamento dos pares seguintes, os turnos aberto e órfão que sustentam a ocupação original.
3. Efetivar o fechamento autorizado na fronteira final, respeitando a sobrevivência das pontas e as decisões de pausa, O68b e O95.

`app/ponto/turnos.py:319-331,1014-1088,1162-1174,1283-1286`, `CLAUDE.md:11-16`.

Isso elimina a causa da família de regressões de ocupação em fluxo para os fechamentos efetivamente adiados. A interação com absorção, pós-passes, carimbo e herança do motor precisa dos REDs abaixo. Correção integral desse desenho [nao verificado].

### Sítios

- `parear_turnos`, fecho E→S e fronteira final. `app/ponto/turnos.py:1428-1511`.
- Escritor e leitor do carimbo, com identidade e sobrevivência do par. x_6, `app/ponto/turnos.py:176-219`.
- Bateria `test_teto_vira_aviso.py` e controles existentes do pareador. x_6, `app/ponto/tests/test_teto_vira_aviso.py:57-218`.
- Instrumentação da medida pelas portas reais, sobre a mesma sombra carimbada. `bin/sombra.sh:588-628`.

A alteração é de sequência técnica dentro do juiz único, nos limites da MENOS-E-MAIS. `CLAUDE.md:175-179`.

### REDs pela regra

| Caso | Resultado exigido |
|---|---|
| x_2, segundo par diurno | 870 min em D, excesso 138; 180 min em D+1 |
| x_2, dia seguinte sem marcos ou com marcos iguais | Mesma pertença do segundo par |
| Variante D+2 descrita acima | 870 min em D e 180 min em D+2 |
| x_1, duas geometrias | 390 min em D−1; respectivamente 30 ou 270 min em D |
| N7 | 480 min em D−1, zero C9 |
| 11 pares de origem | 778–783 min, excesso 46–51, uma C9 por par |
| 3 domingos representativos | 780 min, excesso 48 |
| col879 | 1.287 min, excesso 507, primeira entrada aberta |
| Bordas do teto 732 | 732 sem aviso; 733 e 1.560 com aviso; 1.561 separado |
| Previsto de 23 h | Teto 1.620, par de 1.561 min fechado sem aviso |
| Pausa deslocada N8 | Pontas aceitas, vão 960 min, um aviso |
| Janela integral comum | Base 492; 288 pendentes; HE50/100 zero; intra indenizada 60 |
| Feriado devido pelo ciclo | Dobra 432 min, HE50 zero |
| Saída desligada | Controle financeiro de 48 HE50 |
| Janela desligada ou sem vigência | Controle financeiro de 120 HE50 + 168 HE100 |
| Janela integral afastada pela L-084 | Controle adversarial de 120 HE50 + 708 HE100 |

`app/ponto/turnos.py:85-89,307-315,1070-1087`, x_6, `app/ponto/tests/test_teto_vira_aviso.py:22-260,367-393,441-453`, `app/ponto/motor_calculo_v2.py:1746-1758,1928-1948,3151-3165`.

Os três últimos controles financeiros documentam o risco pela regra atual. O aceite financeiro depende do DIFF e, caso haja saldo positivo real, da cura nos sítios já autorizados pelo `!`. `app/docs/PROMPTS.md:3985,3990,3995`.

Mutantes devem morder a antecipação indevida da materialização, a perda da identidade, a classe civil, a retirada das 26 h e o carimbo incorreto. RED executado, mutantes e inteira [nao verificado].

### Fora da fatia e donas

| Saldo | Destino |
|---|---|
| Comercial, L-084 geral, DIA e NOTURNO D+1 | MOTOR-LE-O-TURNO, fila k/N |
| Partido | Fora pelo aval de 10:13 |
| INTERVALO | INTERVALO-PRE-ASSINALADO-CONTRATO |
| Par longo de dono CADASTRO ou BATIDA | Lista do admin, L-099 |
| Filas 2, 4 e 5 do laudo, herdadas da C9 | ESMERIL |
| Fila 1, perda do carimbo ao reparear | Conferir produtor real; se comprovada regressão desta fatia, MOTOR 1/N |
| Comentários atingidos pelo diff | Própria MOTOR 1/N; restantes, ESMERIL |

`app/docs/BACKLOG.md:2538,2903`, `app/docs/PROMPTS.md:3990,3995`, `CLAUDE.md:162-170`, `app/docs/LEIS.md:124`.

Toda regressão de pertença ou dinheiro criada pela volta continua sendo responsabilidade da 1/N, inclusive se aparecer no consumidor do motor. `CLAUDE.md:162-168`.

A competência 09 conserva sua guarda. A 10 e a 11 recalculam pela L-113, com a diferença da 10 encaminhada ao DP. `app/ponto/services/fechamento.py:39-53`, `app/docs/LEIS.md:160`, `app/docs/CORTES.md:725,731`.

**LEI-AKITA:** origem=`parear_turnos`, testemunha=`_data_do_turno`, `_teto_da_jornada` e `turno_cruza_meia_noite`, RED=matriz acima, quem-mais-le=censo x_5, juízes novos=0, padrão=juiz único. `CLAUDE.md:59-65`, `app/docs/GLOSSARIO.md:12`.

Pouso condicionado à reprodução, REDs, mutantes, inteira, DIFF integral e opus final, conforme o rito de mão única. `CLAUDE.md:159-174`, `app/docs/CORTES.md:733`.

## 5. Perguntas de lei

**0.** A classe, a pertença, a exclusão da dobra e a condição financeira já possuem autoridade escrita. O problema remanescente é de desenho técnico e prova. `app/docs/LEIS.md:117,119,138,146`, `app/docs/CORTES.md:730-733`, `CLAUDE.md:199-220`.

## 18/12 17:51 · sessao 692f023250dc · AUDITA-REGISTROS · leitura · origem=Code

RESUMO: 2 dívidas de código e 7 obras decididas por entrega ou absorção | decididas 9 | sonda 8 | sem prova 15 | proximo: executar a sonda de leitura | onde: app/docs/BACKLOG.md:1459-2174.

| BACKLOG linha | obra | balde ou SONDA ou SEM PROVA | prova ou o que resolveria | dinheiro |
|---:|---|---|---|---|
| 1459 | FOLGA-TRABALHADA-TRES-NUMEROS | SEM PROVA | O novo split consta em `app/docs/BACKLOG.md:1132`. A causa da divergência original exige DIFF triplo da frota na sombra pelo instrumento `app/ponto/management/commands/diff_calculador.py:23-55,76-102`. | sim |
| 1462 | FECHAMENTO-ZERO-COM-BATIDA | SONDA | Remedir os sete colaboradores pelo pareador real e pelo gravado. `app/ponto/turnos.py:592-607,3295-3394`. | sim |
| 1522 | K6-SITIOS-FORA-DO-CARTORIO | DIVIDA | Há reabertura por `on_commit` em `app/ponto/signals.py:293-312`, passando por `app/chamados/services/materializacao.py:1375-1397` e `app/chamados/models.py:2672-2691`, fora da proteção K6. Classe autorizada em `app/docs/PROMPTS.md:3035`. Quantidade atual dos sítios [nao verificado]. | sim |
| 1549 | O67b | DIVIDA | O156 resolveu parte do item 6. O topo ainda lê totais com composição distinta da coluna paga, que inclui folga trabalhada. `app/relatorios/pdf_espelho.py:448,465,615-620,696-706`, `app/relatorios/cartao_pela_celula.py:89-106`, `app/ponto/services/dia_pago.py:926-949`. Itens 7 a 9 [nao verificado]. | sim |
| 1569 | O94 | SEM PROVA | Falta decisão nominal de dinheiro. Medida posterior de 12 colaboradores e 219,02 h, com aval pendente, em `app/docs/RELATO.md:11737-11742`. | sim |
| 1622 | O171 | SONDA | Comparar o realizado gravado do col369 com a derivação da grade usada pelo próprio escritor. `app/ponto/services/fechamento.py:1286,1334-1337`, `app/ponto/services/dia_pago.py:399-436`. | sim |
| 1660 | O210 | ABSORVIDA — FOLHA-ESTRATIFICA-1712-1845 | Remedição posterior encontrou 161 colaboradores na competência 10 e encaminhou as causas às respectivas obras. `app/docs/BACKLOG.md:2618-2619`, `app/docs/PROMPTS.md:3982`. Quitação financeira histórica [nao verificado]. | sim |
| 1663 | O215 | SEM PROVA | Exige comparação integral TXT a TXT na sombra e comprovação da entrega da pauta ao DP. `app/docs/BACKLOG.md:1663,1751`. | sim |
| 1674 | O246 | SONDA | Remedir o estoque de aceites sem folga materializada pelo juiz atual. Os 103 dias encaminhados ao DP constam em `app/docs/BACKLOG.md:1650`. Juiz em `app/ponto/precedencia.py:194-218`. | sim |
| 1794 | O311 | SEM PROVA | Smoke de recebimento nativo e cobrança efetiva de disputa. O canal mascarado da sombra consta em `app/docs/RELATO.md:8470`. | não |
| 1795 | O312 | SONDA | A matrícula sintética 1805 está identificada em `app/docs/BACKLOG.md:1789`. Consultar o universo autorizável da Gestão de HE por `app/ponto/services/gestao_he.py:397-434`. | não |
| 1815 | O319 | SEM PROVA | Smoke dos três passos, incluindo sair e voltar do aplicativo e conferir a fila do supervisor. `app/docs/BACKLOG.md:1815`. | não |
| 1826 | BO-CARTAO-ESTRELA-X-REALIZADO | SEM PROVA | Autópsia das batidas por PK, sobras, retrato da HE e censo dos vigilantes. `app/ponto/services/espelho.py:779-849`, `app/relatorios/pdf_espelho.py:592-617`, `app/ponto/services/he_pendente_lavrado.py:313-327`. | sim |
| 1832 | BO-CARTAO-ESTRELA-COMPLEMENTO-19-10 | SEM PROVA | Recuperar a foto histórica e medir as quatro variantes com o mesmo dado, além do RED nominal da estrela. `app/docs/BACKLOG.md:1832`. | sim |
| 1837 | LAVRA-REGUA-VAZIA-NO-GRAVADO-DA-09 | SONDA | Carimbo legado em `app/ponto/models.py:311-313,379`. Leitor oficial em `app/folha/porta_export.py:286-315`. | sim |
| 1909 | RELAMPAGO-DURACAO-REMEDIR | SEM PROVA | Recuperar medição de duração posterior ao pouso no placar de execução. O instrumento preserva amostras antigas em `bin/crons_duracao.py:101-118`. | não |
| 1914 | EMISSOR-COBRA-MARCO-DO-TURNO-VIZINHO | SONDA | Conferir os dois chamados literais pela autoridade dos marcos acesos e inexistentes. `app/ponto/services/lastro.py:100-117,180-211`, `app/ponto/services/cartorio.py:2294-2328`. | não |
| 1923 | C5-FALTA-MAIOR-QUE-PREVISTO | SONDA | Remedir o estoque e consultar o juiz de dono dos resíduos. `app/folha/export.py:125-143`, `app/ponto/management/commands/e6_oraculo.py:53-110,128-195`. | sim |
| 1945 | SELO-IMPORT-TARDIO-INSTAVEL | ABSORVIDA — SELOS-DE-HOST-VERMELHOS-NO-MAIN | Despacho específico do selo em `app/docs/RELATO.md:3916,5986,5996`. Desaparecimento da intermitência [nao verificado]. | não |
| 2044 | DESLIGADO-PORTA-DE-REVERSAO | SEM PROVA | Construção condicionada à decisão de aplicar o passivo. `app/chamados/management/commands/reparar_passivo_desligamento.py:19-39`, `app/docs/RELATO.md:10038,10099`. | sim |
| 2051 | SESSAO-LE-SO-O-RESUMO | ABSORVIDA — CODEX-FECHA-A-VOLTA-VIVA e COLHEITA-NUM-BASH | Conduta incorporada em `app/docs/BACKLOG.md:2316,1531` e `.claude/skills/codex-e-agentes/SKILL.md:61-71`. Aplicação registrada em `app/docs/RELATO-ARQUIVO.md:57308,57330`. | não |
| 2058 | PORTAO-DE-NAO-REGRESSAO | SEM PROVA | Recuperar o ato de ativação posterior à aprovação do rascunho. `app/docs/RELATO.md:11030,11061,11085-11086`. | não |
| 2077 | V3-IMPACTO-COM-DONO | SEM PROVA | DIFF integral na sombra e lista das exportadas. Permanecem 231 excluídos e cobertura falsa em `app/docs/RELATO-ARQUIVO.md:48645-48654`. | sim |
| 2092 | BO-[nome]-0511-CENSO | FEITA | Censo G1–G6 publicado em `app/docs/RELATO-ARQUIVO.md:55242-55252`, com tabela e lista do admin em `app/docs/RELATO-ARQUIVO.md:47703-47718`. | não |
| 2097 | MEDE-CLEAR-X-COMPACT | FEITA | Sete dias, 166 compacts, oito clears, pisos disponíveis, tokens por turno e repartição sessão/agentes publicados em `app/docs/RELATO-ARQUIVO.md:55203-55210`. | não |
| 2118 | CL14-FERIADO | SONDA | Quatro casos pelas autoridades de vínculo, feriado, escala certa e rubrica. `app/escala/alimentacao.py:346`, `app/core/feriados.py:70`, `app/escala/services/escala_certa.py:49`, `app/ponto/calculador/regras.py:370`. | sim |
| 2147 | PASTA-HOST-9-RED | ABSORVIDA — SELOS-DE-HOST-VERMELHOS-NO-MAIN, ATOMICIDADE-PORTA-NO-MAIN, ORFAOS-DOS-CENSOS-DE-HOST e GRADE-FONTE-EM-DADOS | Destinação dos nove vermelhos confrontada em `app/docs/RELATO.md:10448,2699,5412,3928,558,4383,3965,4068`. | não |
| 2150 | REG33-COMP08-PELA-L113 | SEM PROVA | DIFF anterior realizado em `app/docs/RELATO-ARQUIVO.md:55883-55896`. Falta prova do ato humano e do aviso ao DP exigido em `app/docs/RELATO.md:10503`. | sim |
| 2152 | E1-PREVISAO-24H-GUARDADAS | SEM PROVA | Recuperar pauta efetivamente emitida e hashes históricos dos fechamentos. Ensaio documentado em `app/docs/RELATO.md:10472,10482,10488`. | sim |
| 2153 | DXG-R1-RODA-2511 | SEM PROVA | Recuperar relatório da execução v11k e prova do rollback. `app/docs/RELATO.md:10474,10489-10490`. | sim |
| 2161 | MEDE-PRE-EXPORT-2511 | FEITA | Universo de 960 colaboradores por empresa e mesa dos quatro chamados, com 26/26 rollbacks, publicados em `app/docs/RELATO-ARQUIVO.md:48423-48443`. | não |
| 2174 | DESPERTADOR-HEARTBEAT | SEM PROVA | Recuperar código do despertador externo e trilha de heartbeat. Alvo em `app/docs/BACKLOG.md:2174`, congelamento e revogação em `app/docs/RELATO.md:14459,14463`. | não |

**Balanço das decididas:** 3 FEITAS, 4 ABSORVIDAS, 2 DIVIDAS e 0 MORTAS, conforme a tabela.

## Resultado da sonda → balde

Os critérios abaixo são fixados antes da execução. Universo insuficiente, erro ou limite excedido deixam a respectiva obra SEM PROVA.

| BACKLOG | medida | resultado → balde |
|---:|---|---|
| 1462 | `zero_ausente_sem_vinculo` | Tupla com contagem de fechamentos zerados com par, ausentes com par e casos com par sem vínculo. Todos zero em universo 7 → MORTA quanto ao achado nominal atual. Positivo → SEM PROVA até determinar o dono e eventual ato financeiro. `app/ponto/services/espelho.py:1229-1239`. |
| 1622 | `delta_min` | Zero em universo 1 → FEITA quanto à convergência atual do col369. Diferente de zero → DIVIDA no gravado frente à ata. Identidade do primeiro evento posterior [nao verificado]. `app/ponto/services/fechamento.py:1334-1337`. |
| 1674 | `aceite_sem_folga` | Zero em universo positivo → MORTA quanto ao estoque atual. Positivo → SEM PROVA até decisão sobre competência, precedência e trilha do lote. `app/ponto/services/declarar_dia.py:78-95`, `app/docs/BACKLOG.md:1650,1674`. |
| 1795 | `casos_autorizaveis` | Positivo → FEITA, insumo sintético disponível. Zero → SEM PROVA, precisa localizar outro sintético ou preparar o caso. `app/ponto/services/gestao_he.py:397-434`. |
| 1837 | `dias_sem_carimbo` | Zero em universo positivo → MORTA quanto ao estoque atual. Positivo → SEM PROVA quanto ao dono histórico e eventual tratamento da competência paga. `app/folha/porta_export.py:286-315`. |
| 1914 | `encerrados_vizinhos_outros` | Dois encerrados → MORTA quanto aos chamados nominais. Vizinho indevidamente cobrado ainda vivo → DIVIDA. Outros casos → SEM PROVA. Cura geral do emissor depende de RED próprio. `app/ponto/services/lastro.py:100-117,180-211`. |
| 1923 | `excesso_e_donos` | Zero em universo positivo → MORTA quanto ao estoque. Excesso com dono ESTRUTURA → DIVIDA, dinheiro sim. Excesso somente CADASTRO, BATIDA ou dono indeterminado → SEM PROVA até tratar os casos. `app/ponto/management/commands/e6_oraculo.py:53-110,128-195`. |
| 2118 | `casos` | Quatro casos concordantes com a rubrica indicada pelo juiz → ABSORVIDA por FERIADO-UM-JUIZ. Cadastro inconsistente → ação do admin, SEM PROVA. Rubrica divergente ou assinatura alterada → SEM PROVA até apurar dono e efeito. `app/ponto/calculador/regras.py:370-377`. |

## Script único

Envelope seguido: `bin/sonda_leitura.sh:235-240` abre o Django no tenant `juliani`, conforme o exemplo de `bin/sonda_frota.sh:42-47`. A credencial de leitura está definida em `bin/sonda_leitura.sh:136-164`.

A proposta limita cada obra a 20 segundos e 80 consultas, com oito execuções independentes e transações somente leitura. O tempo efetivo e os resultados em produção estão [nao verificado]. O limite de consultas pode deixar um julgamento parcial, expressamente como ERRO ou dono indeterminado.

```python
import io
import logging
import signal
from collections import defaultdict
from contextlib import redirect_stdout, redirect_stderr
from datetime import date, timedelta

from django.db import connection, transaction
from django.utils import timezone


class TempoExcedido(BaseException):
    pass


class ConsultasExcedidas(BaseException):
    pass


class SaidaReservada(io.TextIOBase):
    def write(self, texto):
        return len(texto)


def executar(numero, funcao):
    consultas = 0

    def contar(execute, sql, params, many, context):
        nonlocal consultas
        consultas += 1
        if consultas > 80:
            raise ConsultasExcedidas()
        return execute(sql, params, many, context)

    def alarme(signum, frame):
        raise TempoExcedido()

    anterior = signal.signal(signal.SIGALRM, alarme)
    nivel = logging.root.manager.disable

    try:
        signal.setitimer(signal.ITIMER_REAL, 20)
        logging.disable(logging.CRITICAL)

        with redirect_stdout(SaidaReservada()), \
             redirect_stderr(SaidaReservada()), \
             transaction.atomic():

            with connection.cursor() as cursor:
                cursor.execute("SET TRANSACTION READ ONLY")
                cursor.execute("SET LOCAL statement_timeout = '5s'")

            with connection.execute_wrapper(contar):
                medida, valor, universo = funcao()

        print(f"BACKLOG {numero} | {medida}={valor} | universo={universo}")

    except (Exception, TempoExcedido, ConsultasExcedidas) as erro:
        print(
            f"BACKLOG {numero} | ERRO={type(erro).__name__}"
            " | universo=?"
        )

    finally:
        signal.setitimer(signal.ITIMER_REAL, 0)
        signal.signal(signal.SIGALRM, anterior)
        logging.disable(nivel)


def obra1462():
    # app/ponto/turnos.py:592-607,3295-3394
    from colaboradores.models import Colaborador
    from ponto.models import FechamentoMensal
    from ponto.janelas import janela_fechamento
    from ponto.turnos import CargaDaJanela, _fim_fechado

    ids = (43, 924, 882, 968, 947, 30, 643)
    pessoas = list(
        Colaborador.objects.filter(pk__in=ids)
        .select_related("empresa")
    )
    mensais = {
        f.colaborador_id: f
        for f in FechamentoMensal.objects.filter(
            colaborador_id__in=ids, mes=10, ano=2026
        )
    }

    grupos = defaultdict(list)
    for pessoa in pessoas:
        grupos[janela_fechamento(10, 2026, pessoa.empresa)].append(pessoa)

    zero = ausente = sem_vinculo = 0

    for (ini, fim), grupo in grupos.items():
        carga = CargaDaJanela(grupo, ini, fim)

        for pessoa in grupo:
            pares = [
                turno for turno in carga.turnos(pessoa)
                if ini <= turno.data_turno <= fim
                and _fim_fechado(turno) is not None
            ]
            if not pares:
                continue

            fechamento = mensais.get(pessoa.pk)

            if fechamento is None:
                ausente += 1
            elif not any((
                fechamento.horas_trabalhadas,
                fechamento.horas_folga_trabalhada,
                fechamento.horas_extras_50,
                fechamento.horas_extras_100,
                fechamento.horas_extras_100_feriado,
            )):
                zero += 1

            if any(
                carga.vinculo(pessoa, turno.data_turno) is None
                for turno in pares
            ):
                sem_vinculo += 1

    return (
        "zero_ausente_sem_vinculo",
        (zero, ausente, sem_vinculo),
        len(pessoas),
    )


def obra1622():
    # app/folha/export.py:329-339
    # app/ponto/services/dia_pago.py:399-436
    from ponto.models import FechamentoMensal
    from folha.export import grade_do_fechamento
    from ponto.services.dia_pago import por_dia_da_grade

    fechamento = (
        FechamentoMensal.objects.filter(
            colaborador_id=369, mes=10, ano=2026
        )
        .select_related("colaborador__empresa")
        .first()
    )

    if fechamento is None or fechamento.minutos_realizados is None:
        return "delta_min", 0, 0

    grade = grade_do_fechamento(fechamento)
    _, previsto, realizado = por_dia_da_grade(grade)

    if not previsto:
        return "delta_min", 0, 0

    campo = fechamento._meta.get_field("minutos_realizados")
    devido = campo.get_prep_value(sum(realizado.values()))

    return (
        "delta_min",
        devido - fechamento.minutos_realizados,
        1,
    )


def obra1674():
    # app/chamados/models.py:4164-4176
    # app/chamados/services/validacao.py:509-511
    # app/ponto/precedencia.py:194-218
    from chamados.models import PerguntaDisputa
    from chamados.services.validacao import _e_aceite_de_folga
    from escala.alimentacao import vinculos_dos_dias
    from escala.models import FolgaDia
    from ponto.precedencia import folga_lancada_do_dia

    perguntas = PerguntaDisputa.objects.filter(
        PerguntaDisputa.q_validada_pelo_ato(),
        data_evento__isnull=False,
    ).only("colaborador_id", "data_evento", "resposta_colab")

    dias = {
        (p.colaborador_id, p.data_evento)
        for p in perguntas.iterator(chunk_size=1000)
        if _e_aceite_de_folga(p)
    }

    if not dias:
        return "aceite_sem_folga", 0, 0

    ids = {cid for cid, _ in dias}
    ini = min(d for _, d in dias)
    fim = max(d for _, d in dias)

    vinculos = vinculos_dos_dias(dias)
    folgas = defaultdict(list)

    for folga in (
        FolgaDia.objects.filter(
            escala_colaborador__colaborador_id__in=ids,
            data__range=(ini, fim),
        )
        .select_related("escala_colaborador")
        .order_by("pk")
    ):
        chave = (folga.escala_colaborador.colaborador_id, folga.data)
        folgas[chave].append(folga)

    pendentes = sum(
        folga_lancada_do_dia(folgas.get(chave), vinculos[chave]) is None
        for chave in dias
    )

    return "aceite_sem_folga", pendentes, len(dias)


def obra1795():
    # app/docs/BACKLOG.md:1789
    # app/ponto/views.py:668-676
    # app/ponto/services/gestao_he.py:397-434
    from colaboradores.models import Colaborador
    from ponto.services.gestao_he import (
        competencia_de_hoje,
        itens_sem_decisao,
    )
    from folha.export import competencia_entregue

    pessoa = (
        Colaborador.objects.select_related("empresa")
        .filter(matricula_hasner=1805)
        .first()
    )

    if pessoa is None:
        return "casos_autorizaveis", 0, 0

    mes, ano = competencia_de_hoje(pessoa.empresa)

    if competencia_entregue(pessoa.empresa_id, mes, ano):
        return "casos_autorizaveis", 0, 0

    itens = itens_sem_decisao(
        pessoa.empresa,
        mes,
        ano,
        limite=int(pessoa.empresa.limite_decisao_he_min or 0),
        so_acima=True,
        colab=pessoa.pk,
    )

    return "casos_autorizaveis", len(itens), 1


def obra1837():
    # app/folha/porta_export.py:286-315
    from django.db.models import Count, Q
    from ponto.models import DiaPago
    from folha.porta_export import regua_das_linhas

    grupos = list(
        DiaPago.objects.filter(
            colaborador__empresa_id=2,
            mes=9,
            ano=2026,
            versao="motor",
            tipo=DiaPago.TIPO_DIA,
        )
        .values("colaborador_id")
        .annotate(
            n=Count("pk"),
            vazio=Count("pk", filter=Q(versao_motor="")),
        )
    )

    exemplo = next((g for g in grupos if g["vazio"]), None)

    if exemplo is not None:
        carimbos = regua_das_linhas(
            exemplo["colaborador_id"], 9, 2026
        )["lavra_regua"]

        if carimbos.get("", 0) != exemplo["vazio"]:
            raise ValueError()

    return (
        "dias_sem_carimbo",
        sum(g["vazio"] for g in grupos),
        sum(g["n"] for g in grupos),
    )


def obra1914():
    # app/ponto/services/lastro.py:100-117,180-211
    # app/chamados/services/cobranca_folha.py:29-36
    from chamados.models import ChamadoColaborador
    from chamados.catalogo.motor import VIVOS
    from chamados.services.cobranca_folha import dia_do_chamado
    from escala.models import CelulaDia
    from ponto.services.lastro import marcos_acesos, marcos_inexistentes

    encerrados = vizinhos = outros = universo = 0

    for chamado in ChamadoColaborador.objects.filter(
        pk__in=(34548, 29292), colaborador_id=868
    ):
        universo += 1

        if chamado.status_local not in VIVOS:
            encerrados += 1
            continue

        dia = dia_do_chamado(chamado)
        if dia is None:
            outros += 1
            continue

        vespera = dia - timedelta(days=1)
        celulas = {
            c.data: c
            for c in CelulaDia.objects.filter(
                colaborador_id=868, data__in=(dia, vespera)
            )
        }

        atual = celulas.get(dia)
        anterior = celulas.get(vespera)

        if (
            atual is not None
            and anterior is not None
            and marcos_inexistentes(chamado, atual)
            and marcos_acesos(chamado, anterior) is True
        ):
            vizinhos += 1
        else:
            outros += 1

    return (
        "encerrados_vizinhos_outros",
        (encerrados, vizinhos, outros),
        universo,
    )


def obra1923():
    # app/ponto/models.py:330-356
    # app/folha/export.py:125-143
    # app/ponto/management/commands/e6_oraculo.py:53-110,128-195
    from decimal import Decimal
    from colaboradores.models import Colaborador
    from ponto.models import DiaPago
    from escala.models import CelulaDia
    from ponto.janelas import janela_fechamento
    from ponto.services.cxr_na_lista import cxr_lavrado
    from ponto.management.commands.e6_oraculo import InsumosDoDono

    linhas = list(
        DiaPago.objects.filter(


[truncado em 20000 de 26499 caracteres]

## 18/12 17:50 · sessao 6c4f1d521e98 · UI-SETAS-CLASSE · verificador · origem=Code

RESUMO: bloqueia 1 | fila 7 | proximo: invalidar o Raio-X quando mudar o recorte e selar a resposta atrasada | onde: app/templates/folha/exportar.html:23-55

## 1. PRONTO — os quatro bloqueios anteriores

| Bloqueio de s12b | Resultado na s13 | Evidência |
|---|---|---|
| D1 — Menu do Retrato perdia o recorte | **Fechou** | O Retrato fornece o recorte inicial e vincula o menu ao formulário vigente. `app/templates/folha/retrato_folha.html:28-50` |
| D2 — Atalho e menu discordavam | **Fechou** | Ambos consultam o mesmo formulário no clique. `app/templates/ponto/fechamento.html:3-4,50,88` `app/templates/base.html:345-356` |
| D3 — Ano válido substituído silenciosamente | **Fechou** | O ano solicitado passa a integrar as opções. `app/folha/views.py:99-105` |
| D4 — Prévia antiga conservava POST errado | **Fechou** | A troca elimina a prévia, sincroniza as requisições e mantém os formulários separados. `app/templates/folha/exportar.html:23-25` `app/templates/folha/index.html:86-99` |

O clique específico do aval, empresa visível em 11/2026, preserva o trio tanto pelo menu oficial do Retrato quanto pelo atalho do Fechamento anterior. `app/templates/base.html:153,259` `app/templates/folha/retrato_folha.html:28-29` `app/templates/ponto/fechamento.html:88` `app/folha/views.py:95-105`

A volta direta para Folha também preserva o recorte empacotado. As voltas condicionais pela prévia e pelo Raio-X receberam o mesmo tratamento, embora dependam de um motivo órfão, tratado na fila 4. `app/templates/folha/index.html:18-24,44-57` `app/folha/views.py:405-414,738-745` `app/core/respostas.py:97-120`

### FILA 1 — Navegação e recortes parciais

- Todas as empresas em 11/2026 abre Folha sem empresa e em 12/2026. O comportamento está expressamente selado pelo teste. `app/folha/views.py:93-105` `app/folha/tests/test_fechamento_para_folha.py:292-294`
- Filtrar dentro do Fechamento descarta o envelope de volta. As setas de competência conservam o envelope original, portanto Voltar recupera a competência de origem. `app/templates/ponto/fechamento.html:37-60`
- Abrir o link em outra aba pelo menu de contexto pode utilizar o endereço anterior, pois sua atualização depende do evento `click`. `app/templates/base.html:345-356`

## 2. SEMÂNTICA

| Etapa | Escritor ou leitor |
|---|---|
| Chegada | `_seletores_folha` sanitiza e resolve o GET. `app/folha/views.py:88-113` |
| Formulário | Os seletores recebem os valores resolvidos. `app/templates/folha/index.html:95-129` `app/templates/folha/exportar.html:28-49` |
| Prévia | HTMX transmite o trio e `dias_que_seguram` classifica aquele recorte. `app/folha/views.py:348-365` |
| POST | O formulário da prévia contém o trio consultado. Folha também possui formulário próprio com os seletores vigentes. `app/folha/views.py:465-472` `app/templates/folha/index.html:87-137` |
| TXT | A porta valida o POST, recalcula e monta as linhas para a empresa e competência recebidas. `app/folha/views.py:127-158,204-210,257-303` |

Competência designa o mês de encerramento da janela de apuração. Com corte 21, 11/2026 corresponde a 21/10–20/11. O mês civil permanece como valor padrão da chegada sem recorte. `app/ponto/janelas.py:22-45,66-76` `app/folha/views.py:93-105`

O contraexemplo anterior de geração pelo formulário antigo da prévia está corrigido. `app/templates/folha/exportar.html:23-25` `app/folha/tests/test_fechamento_para_folha.py:324-379`

### BLOQUEIA 1 — Raio-X de outra empresa permanece na tela de Exportar

Contraexemplo pelo caminho existente da interface.

1. Abrir Exportar em E, 11/2026, e consultar o Raio-X.
2. Trocar a empresa para F, mantendo 11/2026. A troca limpa exclusivamente `preview-box`.
3. O Raio-X de E permanece em `raiox-box`, enquanto a nova prévia e o formulário do TXT passam a representar F. `app/templates/folha/exportar.html:23-55`

O cabeçalho do Raio-X identifica somente mês e ano. Assim, a mesma tela pode apresentar silenciosamente os colaboradores e contadores de E junto da prévia de F. O produtor é a view efetiva, que consulta `dias_que_seguram` para a empresa recebida. `app/folha/views.py:622-636,674-685`

O atalho Raio-X do próprio Fechamento também conserva a empresa anterior quando se troca o seletor antes de Filtrar. `app/templates/ponto/fechamento.html:53-59,88-89`

O teste novo verifica os parâmetros enviados ao Raio-X, porém troca a empresa sem entregar sua resposta e sem conferir a permanência do conteúdo anterior. `app/folha/tests/test_fechamento_para_folha.py:381-412`

A classificação é **BLOQUEIA** pela mistura silenciosa de dados entre empresas na interface. Um TXT efetivamente incorreto em produção permanece [nao verificado].

## 3. VISIBILIDADE

Na chegada a Folha e Exportar:

| Entrada | Resultado |
|---|---|
| Usuário sem a ação exigida | Redirecionamento ao dashboard |
| Empresa inexistente, inativa ou de diagnóstico | Empresa vazia e competência civil |
| Empresa textual ou ID fora da faixa | Empresa vazia e competência civil |
| Empresa válida, mês 0 ou 13 | Mês civil |
| Empresa válida, ano fora de 2000–2100 | Ano civil |
| Somente empresa válida | Mês e ano civis |
| Somente mês e ano | Empresa vazia e competência civil |

`app/folha/views.py:88-122,480-493` `app/core/sanitiza.py:11-35` `app/colaboradores/queries.py:78-87`

### FILA 2 — Visibilidade e sanitização das portas diretas

A visibilidade do dropdown considera empresas ativas e exclui empresas de diagnóstico. A autorização RBAC verifica ações do usuário. `app/colaboradores/queries.py:78-87` `app/colaboradores/mixins.py:322-331`

Contraexemplos:

- A prévia direta aceita o ID de uma empresa excluída do dropdown e converte mês 13 sem validação de faixa, podendo falhar ao construir a janela. `app/folha/views.py:348-361` `app/ponto/janelas.py:22-33`
- O POST valida mês e ano, mas resolve a empresa pelo gerente geral de objetos. `app/folha/views.py:134-145`
- O Retrato também resolve a empresa da URL ou preferência pelo gerente geral. `app/folha/views_retrato.py:149-166`

A própria documentação de `empresas_visiveis` distingue exportação de visibilidade de UI. Uma proibição de acesso individual por empresa permanece [nao verificado]. `app/colaboradores/queries.py:78-83`

O SaaS configura isolamento por schema. Vazamento entre clientes em produção [nao verificado]. `app/config/settings/saas.py:34-53,68,83-95`

## 4. CHEGADA SEM RECORTE

A entrada pelo menu de outra tela administrativa conserva o comportamento civil descrito na main pelo anexo x_1. O menu tem os blocos vazios por padrão e a prévia automática exige empresa selecionada. `app/templates/base.html:259` `app/folha/views.py:93-105` `app/templates/folha/index.html:97` `app/templates/folha/exportar.html:28`

### FILA 3 — Custo da prévia automática

Entrar com uma empresa válida passa a executar a classificação da competência e o detalhamento por colaborador retido. `app/folha/views.py:361` `app/folha/fora_da_folha.py:150-178`

O custo real para J.A em 11/2026 permanece [nao verificado].

A prévia consulta o estado da porta. O disparo da medição, a aprovação e o registro da exportação ficam no caminho POST. `app/folha/porta_export.py:1367-1407,1420-1459` `app/folha/views.py:127-158,237-247,298-303`

## 5. CASCAS

`base.html` é a casca administrativa. `base_app.html` possui estrutura própria. As quatro telas examinadas estendem diretamente `base.html`. `app/core/context_processors.py:195-210` `app/templates/base_app.html:84-95` `app/templates/folha/index.html:1` `app/templates/folha/exportar.html:1` `app/templates/folha/retrato_folha.html:1` `app/templates/ponto/fechamento.html:1`

- **Demais telas administrativas:** os blocos vazios conservam o destino padrão. O manipulador retorna quando inexiste formulário vinculado. `app/templates/base.html:259,345-348`
- **HTMX do Retrato:** funciona para a troca parcial da barra e lista, pois o formulário permanece e o manipulador consulta seus valores no clique. `app/templates/folha/retrato_folha.html:34-55` `app/folha/tests/test_fechamento_para_folha.py:245-294`
- **Duas trocas consecutivas:** os testes conferem os dois destinos após mudanças do seletor. `app/folha/tests/test_fechamento_para_folha.py:296-310`
- **Voltar do navegador:** há recarga no `pageshow` para páginas restauradas do bfcache. O Retrato pode retornar ao recorte original da URL depois de uma troca HTMX. Incluído na fila 1. `app/static/pwa.js:431` `app/templates/folha/retrato_folha.html:41-44` `app/folha/views_retrato.py:155-159`

Smoke integral nas duas cascas, restauração real pelo navegador e inserção de página inteira via HTMX [nao verificado].

## 6. SELO

O anexo x_3 registra controle com 44 testes verdes, RED com 11 falhas e cinco mutantes mortos, incluindo a reaplicação de `s13_atalho_parado`. `x_3_red_mutantes.txt:1-8` [nao verificado]

Há mordida pela regra. Os testes comparam parâmetros estruturados, opções selecionadas, envelopes, cancelamento de requisição e dados submetidos pelo formulário. `app/folha/tests/test_fechamento_para_folha.py:42-56,284-310,342-379` `app/core/tests/test_setas_voltar_origem.py:111-120`

### FILA 4 — Fixture sem produtor vivo

As setas da prévia e do Raio-X ainda dependem do motivo `nao_aprovado`, fabricado pelo mock. O juiz vivo retirou a aprovação das condições de entrada no TXT. `app/folha/tests/test_volta_do_fechamento.py:186-193` `app/folha/export.py:879-892,968-972`

Essas setas permanecem órfãs. `app/folha/views.py:405-414,738-745`

### FILA 5 — Limites do selo

As empresas da fixture são representáveis pelo modelo. Um universo com colaborador elegível também é possível pelo juiz vivo. `app/folha/tests/test_fechamento_para_folha.py:23-26,127-134` `app/colaboradores/models.py:40-44` `app/folha/export.py:954-967`

Restam lacunas:

- O teste fabrica a elegibilidade e intercepta o POST antes do envio efetivo. `app/folha/tests/test_fechamento_para_folha.py:127-134,361-379`
- A preferência testada usa a chave artificial `teste`, enquanto o Retrato usa `retrato_folha_empresa`. O relógio congelado também reduz a capacidade de detectar uma regravação pelo timestamp. `app/folha/tests/test_fechamento_para_folha.py:17,137,167-170` `app/folha/views_retrato.py:59,155-159`

## 7. CLASSES HISTÓRICAS

### FILA 6 — Competência civil e relógio fora da borda

O seletor foi consolidado, mas seu valor padrão permanece registrado como pendência do juiz de competência. `app/folha/views.py:93-105` `app/core/juizes.py:757,837`

Contraexemplo em 25/12/2026, com corte 21 e GET contendo somente empresa. Folha seleciona 12/2026 e `janela_atual` responde 01/2027. `app/ponto/janelas.py:36-45,72-75`

Permanece também o relógio independente da classificação da prévia, declarado no próprio serviço. `app/folha/fora_da_folha.py:141-144` `app/folha/export.py:1432-1439`

### FILA 7 — Comentário falso

O Retrato ainda afirma que fica fora do menu, embora seja o destino do botão Fechamento da navbar. `app/templates/folha/retrato_folha.html:26` `app/folha/views_retrato.py:255` `app/templates/base.html:153`

| Classe | Resultado |
|---|---|
| Segundo juiz do seletor | Chegadas consolidadas. Fila 6. |
| Derivação paralela | D2 e D3 fechados. |
| Relógio fora da borda | Fila 6. |
| Selo sem mordida | Cinco mutantes mortos. Filas 4 e 5. |
| Campo com dois significados | Bloqueia 1 e fila 6. |
| Órfão deixado pela volta | Fila 4. |
| Comentário falso | Filas 4 e 7. |

**Veredito:** o item específico do aval está atendido, mas a certificação permanece bloqueada pela coexistência do Raio-X antigo com o novo recorte de Exportar. `app/templates/folha/retrato_folha.html:28-29` `app/templates/folha/exportar.html:23-55`

Verificação exclusivamente por leitura da cópia e dos anexos. Identidade Git, execução independente dos testes e efeitos reais em produção [nao verificado]. [nao verificado]

## 18/12 17:49 · sessao 8d7106f8b06a · INTERVALO-REFATORA-NO-JUIZ-1812-1615 · verificador · origem=Code

RESUMO: vermelho | proximo: medir impacto efetivo da fatia 1 | onde: app/docs/CORTES.md:706

**A. Conferência do aval**

- Conferem o juiz declarado, o leitor cadastral único, a LEI-AKITA 4, a L-031, a L-084, a L-099 e o corte TURNO-CURTO. (`app/core/juizes.py:1220`, `app/ponto/juiz_batida.py:136`, `CLAUDE.md:17`, `app/docs/LEIS.md:79,118,124`, `app/docs/CORTES.md:708`)
- Os seis verificadores, bloqueios 4,1,0,3,2,4, sete controles da c71 e o caso col1023 de 06/11 permanecem [nao verificado]. x_2 reconhece a primeira limitação. O hash também permanece [nao verificado].
- Os 59.213 dias, zero não lidos e partição completa são coerentes aritmeticamente com x_3. Execução na sombra [nao verificado]. A cobertura não resolve o portão de impacto. (`app/docs/CORTES.md:706`)
- O mapa de oito sítios está ausente do x_2 fornecido. A contagem 8 → 0 permanece [nao verificado].

**B. Escopo**

A migração da decisão para o juiz existente cabe no aval. O toque no motor está limitado à leitura dessa decisão. (`CLAUDE.md:28,119,190-192`)

A dispensa das sondas c71/c73 encolhe o item 1 literal. A equivalência da medida substituta permanece [nao verificado]. O congelamento adicional no DNA, proposto em x_5, exige fundamentação própria de escopo. (`CLAUDE.md:28-29`)

**C. Leis vivas**

O redesenho é compatível com a LEI-AKITA. A abertura imediata do construtor contraria a ENTRADA-DE-OBRA e o LACO-MEDE-IMPACTO. (`CLAUDE.md:233-238`, `app/docs/CORTES.md:706`)

As decisões anteriores de 18/12 invocadas em x_5 permanecem [nao verificado]. Os anexos x_3 e x_4 fornecidos são a medida e seu script, respectivamente.

**D. PRONTO**

Verificável mediante bateria pela regra, quatro propriedades fixas, censo antes/depois, DIFF das três competências por dono e proteção das exportadas. O censo deve incluir a dedução noturna ainda existente. (`app/docs/LEIS.md:124,159`, `app/ponto/motor_calculo_v2.py:1105`, `CLAUDE.md:171-174`)

**E. ENTRADA-DE-OBRA**

1. **JÁ FAZ?** Não. F7c cobra 270 trabalhados e 60 descontados. A guarda `_liq > 360` conserva os 330 minutos integrais na main. O `expectedFailure` confirma o defeito documentado. Execução do teste [nao verificado]. (`app/ponto/tests/test_o280_bateria_da_lei.py:2086-2110`, `app/ponto/motor_calculo_v2.py:3068-3093`)

2. **QUANTO AFETA?** x_3 relata candidatos da família 12x36, com os seguintes minutos de pausa carimbada e colaboradores distintos.

   | Comp. | Colabs | Minutos |
   |---|---:|---:|
   | 10 | 2 | 162,99 |
   | 11 | 2 | 38,46 |
   | 12 | 1 | 60,86 |

   Todos [nao verificado]. Há inclusive um candidato L-084 e outro com bruto zero, compatível com o colapso posterior da janela. (`app/ponto/motor_calculo_v2.py:1660-1670`)

   **Falta medir**, por competência, colaboradores e dias distintos com delta efetivo, somando os minutos alterados por rubrica. O predicado inicial é a execução de `Motor12x36.calcular_periodo`, inclusive delegações, com par fechado, `0 < (s-e) ≤ 360 min` após `_janela_do_par`, e `_intra_real(_intervalos_na_janela(e,s,intervalos)) > 0`. Aplicar a classificação L-084 real, as exclusões contratuais e conferir o efeito no resultado mensal, inclusive créditos admitidos. (`app/ponto/motor_calculo_v2.py:1950-1975,2186-2201,2838-2857,3057-3097,3831-3868`)

   A decisão depende dessa medida e da condição de dinheiro exportado errado. (`app/docs/CORTES.md:706`)

3. **CABE NA ORIGEM?** O cadastro válido de F7c já descreve a pausa. O defeito nasce na valoração financeira. Cadastro ou aviso simples não corrigem essa conta. (`app/ponto/tests/test_o280_bateria_da_lei.py:2090-2098`, `app/ponto/motor_calculo_v2.py:3068-3083`)

**Conclusão:** mede antes. O corte manda refatorar, sem dispensar nenhuma das três perguntas. Abaixo do limite legal de entrada, aplica-se a saída simples. (`CLAUDE.md:233-238`, `app/docs/CORTES.md:706`)

As pendências desta decisão são de medição e comprovação documental. (`CLAUDE.md:199-203`)

perguntas de lei: 0

## 18/12 17:48 · sessao d611b4f63f03 · ESTOQUE-PARADO-1812-1700 · verificador · origem=Code

RESUMO: verde | proximo: concluir os registros apos a auditoria | onde: app/docs/BACKLOG.md:9

**A. Conferencia**

1. **REMEDE:** encerrada conforme RELATO.md:817. **ACORDA:** divergencia corrigida por x_2, com aprovacao da c8 e pouso `4f68724a8` (RELATO.md:1331-1332). A prova do efeito permanece pendente (RELATO.md:6036). A retirada da fila vale pelo corte literal.
2. **EV:** PAR encerrada e medida de 36/242 tipos, 41 colaboradores registrada (BACKLOG.md:2165, RELATO.md:4767). Medicao em producao [nao verificado]. Dono adequado (BACKLOG.md:2950). As ressalvas do cadastro conferem (cadastro_tipo.py:110,166-173,231; test_jm_derivado.py:77; limbo_folgas.py:92).
3. **CUSTO:** item 2 confirmado (bin/disjuntor.py:589,692). O efeito das 13:13 pertence à ACORDA-NA-PORTA-USO (BACKLOG.md:2546). Zero ocorrencias em 885 agentes [nao verificado]. Esse numero determina o encerramento.
4. **PREVISTO:** x_3 sustenta a independencia tecnica. Guarda e travas existem (fechamento.py:1106,1932; folha/export.py:599,668). Serie com O317 correta (PISTA.md:48). Censo de arquivos em voo e medida 697/653/602 pares com zero alteracoes [nao verificado]. A disponibilidade dos arquivos determina a liberacao.
5. **LIMPEZA:** maquina e guardas historicamente registradas (RELATO.md:4794,5171). Inventario de 886/490 copias e scripts do seco4 [nao verificado]. Os numeros alteram a lista, permanecendo necessario o `!` (CLAUDE.md:188-191).

**B.** A execucao cabe no aval. O destino do aviso atende MENOS-E-MAIS (CLAUDE.md:175-180). A subida do inventario preserva a ordem de construcao (BACKLOG.md:2967).

**C.** Nenhuma oposicao de lei identificada (LEIS.md:62,67,140; CLAUDE.md:207-209). Em x_6, «Segue a fila» e «a obra de reorganizar e limpar nasce depois» permitem continuar as obras preexistentes. A cronologia dos commits e dos despachos permanece [nao verificado]. [nao verificado]

**D.** PRONTO verificavel pela linha RAIAS (BACKLOG.md:9; bin/tests/test_raias_viva.sh:2), lista nominal das copias, destino do aviso e despacho da PREVISTO no RELATO. Cumprimento posterior à copia fornecida [nao verificado].

perguntas de lei: 0

## 18/12 17:47 · sessao db24fe1fd79e · AUDITA-REGISTROS · leitura · origem=Code

RESUMO: 2 FEITAS, 7 ABSORVIDAS, 1 DIVIDA documental, 0 MORTAS | decididas 10 | sonda 3 | sem prova 18 | proximo: rodar a sonda de leitura | onde: bin/sonda_leitura.sh:239

| BACKLOG linha | Obra | Balde | Prova ou o que resolveria | Dinheiro |
|---:|---|---|---|---|
| 2357 | FIM-DE-SEMANA-JA | SEM PROVA | Recuperar laudo de domingo com Retrato pós-lavra e zero por classe. app/docs/BACKLOG.md:2357,2187 | Sim |
| 2425 | E4C-RAJADA-DA-REGENERACAO | ABSORVIDA | E4C-F5-INSTANTE recebeu expressamente o achado 7 e pousou. app/docs/RELATO-ARQUIVO.md:56771, app/docs/BACKLOG.md:2424. Cura específica [nao verificado]. | Não |
| 2446 | SONDA-ESPURIAS-RAMO2 | FEITA | Quatro lados concluídos, 963 colaboradores, 99 sobras, RAMO2 mudou 0 dos 14. app/docs/RELATO-ARQUIVO.md:56288,57318 | Não |
| 2461 | FALTA-APROVADA-MOVE-O-TXT-ENTREGUE | SEM PROVA | Ensaio com rollback dos 19 casos e decisão do DP para os 34. app/docs/BACKLOG.md:2461, app/docs/RELATO.md:11125 | Sim |
| 2478 | POSTMORTEM-POR-OBRA-SUMIU | DIVIDA | A obrigação da medida por pouso permanece em .claude/skills/cura-e-selos/SKILL.md:58-64. Pouso A4 registrado sem a medida completa em app/docs/RELATO.md:9331. Série integral [nao verificado]. | Não |
| 2488 | C11-OPUS-3-MOTIVO-FAIXA-151 | SEM PROVA | Recuperar o fila.md identificado em app/docs/BACKLOG.md:2485 e conferir o motivo próprio publicado por app/ponto/services/espelho.py:176-187. | Não |
| 2522 | F5-BECO-PENDENTE-SEM-ACAO | SEM PROVA | Recuperar os 37 PKs originais para sondar a tarefa em lote. O universo integral tinha 10.092 pendentes. app/docs/RELATO-ARQUIVO.md:44908-44909 | Não |
| 2537 | V2-I2-COL270-DONO | SEM PROVA | Recuperar fotografia ou trilha de 29/10. Ata histórica declarada irrecuperável. app/docs/RELATO-ARQUIVO.md:48634, app/docs/BACKLOG.md:2537 | Sim |
| 2541 | CONTRATO-MOTOR-LE-O-TURNO | SEM PROVA | Recuperar o dossiê integral das quatro entregas do aval. app/docs/RELATO.md:10677,990-991 | Sim |
| 2543 | SELOS-HOST-VERMELHOS-NO-ORIGIN | ABSORVIDA | SELOS-DE-HOST-VERMELHOS-NO-MAIN, ATOMICIDADE-PORTA-NO-MAIN e ORFAOS-DOS-CENSOS-DE-HOST receberam os quatro selos e seus resíduos. app/docs/RELATO.md:3916,3945,4055,4540, app/docs/BACKLOG.md:2674,3351 | Não |
| 2563 | E1-FILA-OPUS6-FILA | SEM PROVA | Acervo V2-2 medido e repasse pousado. Restam ensaio de concorrência e medida do custo. app/docs/RELATO-ARQUIVO.md:47312,47275, app/docs/BACKLOG.md:2565-2566 | Não |
| 2573 | E4B-D3-ARQUIVAR-PRESCRITOS | SONDA | Cron desligado em app/config/crons.py:1566. Medir estoque e verbos pelo juiz chamado em app/chamados/management/commands/arquivar_prescritos.py:43-63. | Não |
| 2577 | E3-X2-NUNCA-JULGADAS | ABSORVIDA | CLASSE-D/LU2-07. Medição posterior com zero nunca lavrados e exclusão operacional da empresa 1. app/docs/RELATO-ARQUIVO.md:46017, app/docs/CORTES.md:609, app/chamados/services/vigia_fio.py:282-293 | Não |
| 2578 | E3-COL962-C6-X-LAMPADA | SONDA | Caso identificado em 25/10, intervalo_saida. app/docs/RELATO-ARQUIVO.md:46947-46948. Juízes em app/chamados/juizes.py:974,1042 | Não |
| 2581 | ORDEM-ATE-O-ZERO | SEM PROVA | Recuperar três medições em dias distintos com alcance, hoje+ e alarme zero. app/docs/BACKLOG.md:2581 | Não |
| 2603 | BO-0611-05-DESLIGADO-FERIAS | SEM PROVA | DP precisa decidir as duas regras de pagamento e abono. app/docs/BACKLOG.md:2603, app/docs/LEIS.md:78 | Sim |
| 2613 | DECLARADO-X-GRAVADO-PASSIVO-11 | FEITA | Lista e DIFF entregues no escopo original de leitura. app/docs/RELATO.md:10658,10663. Conclusão do APPLY posterior [nao verificado], app/docs/BACKLOG.md:2153. | Sim |
| 2616 | DXG-DONOS-ESTRUTURA-390-920-941 | ABSORVIDA | FOLHA-ONLINE-DEFASAGEM-DO-GRAVADO recebeu expressamente os três casos e encerrou por medida zero da comp 11. app/docs/PROMPTS.md:2925, app/docs/BACKLOG.md:2618, app/docs/CORTES.md:713 | Sim |
| 2631 | TELA-DIZ-NAO-ALCANCA-O-ANDROID | SEM PROVA | Smoke no APK nativo dos três retornos da API. app/docs/RELATO-ARQUIVO.md:45618 | Não |
| 2640 | ALCANCE-X-RETRATO | SEM PROVA | Corte decidindo as competências de cada leitor. A diferença permanece em app/ponto/services/he_pendente_lavrado.py:330-345 e app/folha/retrato_folha.py:1432-1447. | Não |
| 2659 | E3-IMPACTO-E-CONTRATOS-DE-ENTRADA | ABSORVIDA | E3-POUSA-O-VERDE e E3-RESTO-R3 reescoparam o aceite. A1-A3 medidos em app/docs/RELATO-ARQUIVO.md:46304-46305,46338,46284. B/C registrados em app/docs/BACKLOG.md:2855-2856. Completude do censo [nao verificado]. | Não |
| 2753 | PERGUNTA-VIVA-COM-CELULA-ABSOLVEU | SONDA | PK 54831, C6, carimbo, elegibilidade da porta automática e tarefa atual. app/docs/RELATO-ARQUIVO.md:46818,46824, app/chamados/services/relavra_via.py:174-187 | Não |
| 2819 | E4-8-COMP-ANTIGA | ABSORVIDA | E4CAL-L1-P1 abrangeu as competências antigas, 35.435 nulas passaram a zero, FM06–10 e TXT preservados. app/docs/BACKLOG.md:995, app/docs/RELATO-ARQUIVO.md:48099-48100 | Não |
| 2836 | V3-E1 | SEM PROVA | Recuperar a raia interrompida, decidir a lei pendente e executar a validação. app/docs/BACKLOG.md:2836, app/docs/RELATO-ARQUIVO.md:48355-48356 | [nao verificado] |
| 2852 | TIPO-ITEM3-CONTRACT | SEM PROVA | Aguardar Expand e contador real. A leitura tolerante permanece em app/ponto/marcos.py:20-29. Pré-requisito pendente em app/docs/RELATO.md:901,3185. | Não |
| 2862 | ESPELHO-VERDADE-FECHO-V2 | ABSORVIDA | APOSENTA-ORACULO-1112-1645 substituiu o portão E6/R1 por casos, ponta a ponta e reprocessamento. app/docs/PROMPTS.md:3766, app/docs/BACKLOG.md:2905. Cura particular E1/E3 [nao verificado]. | Sim |
| 2902 | PISTA3-CHROMIUM-SAI | SEM PROVA | Smoke na pista3 com árvore recomposta, causa medida ou exclusão formal. app/docs/RELATO.md:6181,7345 | Não |
| 2909 | JUIZ-DO-DIA-LE-A-LAMPADA-DA-ATA | SEM PROVA | Sonda concordou nos 28 dias. Falta decisão do destino após a medida seguinte. app/docs/RELATO-ARQUIVO.md:44823,44758 | Não |
| 2913 | SONDA-CHEGA-A-FROTA | SEM PROVA | Recuperar foto posterior à cura e anterior ao cron de 19/11 ou saída da v3. app/docs/RELATO-ARQUIVO.md:44802-44803,45002 | Não |
| 2916 | AUDITORIA-ESPURIAS-FECHA | SEM PROVA | Recuperar predicado perdido dos 73 turnos e concluir item 6. app/docs/RELATO-ARQUIVO.md:44693,44746 | Não |
| 2918 | RESPOSTAS-DE-LEI-1811-1010 | SEM PROVA | Corte do item 7 e prova da obra que cobre o item 8. app/docs/RELATO-ARQUIVO.md:44956-44961 | Não |

### Resultado da sonda → balde

| BACKLOG | Resultado | Balde | Fundamento |
|---:|---|---|---|
| 2573 | Universo positivo, sem_dono=0 | FEITA — medição | app/chamados/services/verbos.py:30-62 |
| 2573 | sem_dono>0 | DIVIDA | app/chamados/catalogo/natureza.py:36-74 |
| 2578 | divergentes>0 | DIVIDA | app/chamados/juizes.py:1633-1731 |
| 2578 | comparaveis>0, divergentes=0 | FEITA — divergência atual zerada | app/chamados/juizes.py:974,1042 |
| 2578 | comparaveis=0 | SEM PROVA | Caso original em app/docs/RELATO-ARQUIVO.md:46947 |
| 2753 | Mesmo caso, viva=1, via_celula=1, fato_em_ausencia=1, elegivel_auto=0, rota=0 e acoes=0 | DIVIDA | app/chamados/services/relavra_via.py:174-187, app/chamados/services/tarefa_do_dia.py:1198-1218 |
| 2753 | Mesmo caso, viva=0, trancada=0 | FEITA — saída do estoque atual | app/chamados/juizes.py:1633-1731 |
| 2753 | Trancada, mecanismo alterado ou viva com porta | SEM PROVA | app/chamados/juizes.py:1130-1155 |
| Todas | Universo=0 ou ERRO | SEM PROVA | Ausência de testemunho suficiente [nao verificado]. |

### Script único

O envelope já configura Django no schema `juliani`, conforme `bin/sonda_leitura.sh:235-240`. A sonda segue o exemplo de `app/chamados/tests/cef_c3_sonda.py:21-22`, com `schema_context` e transação READ ONLY.

Teto programado de 40 consultas de aplicação e 50 segundos por obra. Execução e duração real [nao verificado]. Nenhuma sonda foi executada contra produção.

```python
import io
import logging
import signal
from contextlib import redirect_stdout, redirect_stderr
from datetime import date, timedelta
from time import monotonic

from django.db import connection, transaction
from django.utils import timezone
from django_tenants.utils import schema_context

from core.observ import engolidos


class LimiteConsultas(Exception):
    pass


class LimiteTempo(Exception):
    pass


class ErroRegistradoPeloJuiz(Exception):
    pass


def obra_2573(agora):
    # chamados/management/commands/arquivar_prescritos.py:43-63
    # chamados/services/verbos.py:30-62
    from chamados.catalogo.motor import VIVOS
    from chamados.catalogo.natureza import VERBOS, eh_acionavel
    from chamados.services.painel import montar_qs_filtrado
    from chamados.services.verbos import particionar_verbos

    vivos = montar_qs_filtrado().filter(status_local__in=VIVOS)
    mapa = particionar_verbos(vivos, agora=agora)["mapa"]

    alvos = list(
        vivos.filter(
            criado_em__lt=agora - timedelta(days=30),
            silenciado_ate__isnull=True,
            resgatado_em__isnull=True,
        ).values_list("pk", "modulo_origem")
    )

    medidas = {
        verbo: sum(mapa.get(pk) == verbo for pk, _ in alvos)
        for verbo in VERBOS
    }
    medidas["elegiveis"] = sum(medidas.values())
    medidas["sem_dono"] = sum(
        eh_acionavel(modulo) and mapa.get(pk) not in VERBOS
        for pk, modulo in alvos
    )

    return medidas, len(alvos)


def obra_2578(agora):
    # docs/RELATO-ARQUIVO.md:46947-46948
    # chamados/juizes.py:974,1042,1130,1783
    # chamados/models.py:5149-5163
    from chamados.models import DecisaoPergunta, PerguntaDisputa
    from chamados.juizes import (
        dia_da_pergunta_trancado,
        fato_do_marco_no_espelho,
        pergunta_respondida,
        pergunta_viva,
        tranca_da_consulta,
    )

    perguntas = list(
        PerguntaDisputa.objects.filter(
            colaborador_id=962,
            data_evento=date(2026, 10, 25),
            motivo="intervalo_saida",
            conversa=False,
        ).select_related(
            "celula",
            "disputa__colaborador__empresa",
            "chamado_destino",
        ).prefetch_related("decisoes")
    )

    medidas = dict(
        comparaveis=0,
        divergentes=0,
        sem_lampada=0,
        respondidas=0,
        trancadas=0,
        validadas=0,
    )

    with tranca_da_consulta(perguntas):
        for p in perguntas:
            leitura = DecisaoPergunta.composta(p, agora=agora)
            respondida = pergunta_respondida(leitura)
            trancada = dia_da_pergunta_trancado(p)
            validada = leitura.validada_em is not None
            luz = fato_do_marco_no_espelho(p)
            viva = pergunta_viva(p, agora=agora)

            medidas["sem_lampada"] += int(luz is None)
            medidas["respondidas"] += int(respondida)
            medidas["trancadas"] += int(trancada)
            medidas["validadas"] += int(validada)

            # Recorte comparável ao testemunho original.
            if luz is True and not (
                respondida or trancada or validada
            ):
                medidas["comparaveis"] += 1
                medidas["divergentes"] += int(viva)

    return medidas, len(perguntas)


def obra_2753(agora):
    # chamados/models.py:5149-5163
    # chamados/juizes.py:974,1130
    # chamados/services/relavra_via.py:174-187
    # chamados/services/tarefa_do_dia.py:1198-1218,1264-1275
    from chamados.models import DecisaoPergunta, PerguntaDisputa
    from chamados.juizes import (
        dia_da_pergunta_trancado,
        pergunta_viva,
    )
    from chamados.services.fio import chamado_que_lista
    from chamados.services.relavra_via import q_carimbo_desfazivel
    from chamados.services.tarefa_do_dia import (
        tarefa_do_dia,
        porta_da_tarefa,
    )

    qs = PerguntaDisputa.objects.filter(pk=54831)
    p = qs.select_related(
        "celula",
        "disputa__colaborador__empresa",
        "chamado_destino",
    ).prefetch_related("decisoes").first()

    if p is None:
        return {"encontrada": 0}, 0

    leitura = DecisaoPergunta.composta(p, agora=agora)
    mesmo_caso = (
        p.colaborador_id == 237
        and p.data_evento == date(2026, 11, 7)
        and not p.conversa
    )

    medidas = {
        "id": p.pk,
        "mesmo_caso": int(mesmo_caso),
        "viva": int(pergunta_viva(p, agora=agora)),
        "trancada": int(dia_da_pergunta_trancado(p)),
        "validada": int(leitura.validada_em is not None),
        "via_celula": int(
            leitura.via_resolucao
            == PerguntaDisputa.VIA_CELULA_ABSOLVEU
        ),
        "materializada": int(leitura.materializada_em is not None),
        "fato_em_ausencia": int(
            p.celula_id is not None
            and p.celula.veredito == "fato_em_ausencia"
        ),
        "elegivel_auto": int(
            qs.filter(
                q_carimbo_desfazivel(so_disputa_aberta=True)
            ).exists()
        ),
        "ancora": chamado_que_lista(p) or 0,
        "rota": 0,
        "acoes": 0,
    }

    if mesmo_caso:
        tarefa = tarefa_do_dia(
            p.disputa.colaborador,
            p.data_evento,
            agora,
        )
        porta = porta_da_tarefa(tarefa) or {}
        medidas["rota"] = int(bool(porta.get("rota")))
        medidas["acoes"] = sum(
            len(instancia["acoes"])
            for instancia in tarefa["instancias"]
            if instancia["pergunta_id"] == p.pk
        )
        medidas["nao_sei"] = int(bool(tarefa.get("nao_sei")))

    return medidas, 1


def executar(numero, funcao):
    consultas = 0
    falha_sql = None
    inicio = monotonic()

    def expirar(signum, frame):
        raise LimiteTempo()

    def limitar(execute, sql, params, many, context):
        nonlocal consultas, falha_sql
        consultas += 1

        try:
            if consultas > 40:
                raise LimiteConsultas()
            if monotonic() - inicio >= 50:
                raise LimiteTempo()
            return execute(sql, params, many, context)
        except Exception as exc:
            falha_sql = exc
            raise

    anterior = signal.signal(signal.SIGALRM, expirar)
    nivel_log = logging.root.manager.disable

    try:
        signal.setitimer(signal.ITIMER_REAL, 50)

        # Impede que saídas transitivas exponham dados pessoais.
        logging.disable(logging.CRITICAL)
        antes = engolidos()["total"]

        with redirect_stdout(io.StringIO()), redirect_stderr(io.StringIO()):
            with schema_context("juliani"), transaction.atomic():
                with connection.cursor() as cursor:
                    cursor.execute(
                        "SET TRANSACTION ISOLATION LEVEL "
                        "REPEATABLE READ, READ ONLY"
                    )
                    cursor.execute("SET LOCAL statement_timeout = '8s'")

                with connection.execute_wrapper(limitar):
                    medidas, universo = funcao(timezone.now())

                if falha_sql is not None:
                    raise falha_sql

                # core/observ.py:60-79
                if engolidos()["total"] != antes:
                    raise ErroRegistradoPeloJuiz()

                if monotonic() - inicio >= 50:
                    raise LimiteTempo()

                transaction.set_rollback(True)

        saida = ",".join(
            f"{chave}:{int(valor)}"
            for chave, valor in sorted(medidas.items())
        )
        print(f"BACKLOG {numero} | medida={saida} | universo={universo}")

    except Exception as exc:
        print(
            f"BACKLOG {numero} | medida=ERRO:{type(exc).__name__}"
            " | universo=NA"
        )

    finally:
        signal.setitimer(signal.ITIMER_REAL, 0)
        signal.signal(signal.SIGALRM, anterior)
        logging.disable(nivel_log)


executar(2573, obra_2573)
executar(2578, obra_2578)
executar(2753, obra_2753)
```



## 18/12 17:47 · sessao d755b71360f4 · - · - · origem=Ronald (tmux)

| BACKLOG linha | obra | balde | prova ou condição | dinheiro |
|---|---|---|---|---|
| 1795 | O312 | SONDA | Sintético 1805 identificado em `app/docs/BACKLOG.md:1789`; universo autorizável pelo juiz `app/ponto/services/gestao_he.py:397–434`. | não |
| 1815 | O319 | SEM PROVA | Smoke completo dos três passos exigido em `app/docs/BACKLOG.md:1815`. | não |
| 1826 | BO-CARTAO-ESTRELA-X-REALIZADO | SEM PROVA | Autópsia dos pares, sobras, retrato HE e censo dos vigilantes. `app/ponto/services/espelho.py:779–849` e `app/relatorios/pdf_espelho.py:592–617`. | sim |
| 1832 | BO-CARTAO-ESTRELA-COMPLEMENTO-19-10 | SEM PROVA | Replay da foto histórica, quatro variantes e RED identificado pela batida. `app/docs/BACKLOG.md:1832`. | sim |
| 1837 | LAVRA-REGUA-VAZIA-NO-GRAVADO-DA-09 | SONDA | Leitor `app/folha/porta_export.py:286–315`; carimbo legado `app/ponto/models.py:311–313`. | sim |
| 1909 | RELAMPAGO-DURACAO-REMEDIR | SEM PROVA | Valor 30 s em `app/config/crons_duracao.json:21,127`; amostra antiga preservada em `bin/crons_duracao.py:101–118`. Falta placar pós-pouso. | não |
| 1914 | EMISSOR-COBRA-MARCO-DO-TURNO-VIZINHO | SONDA | Juízes em `app/ponto/services/cartorio.py:2294–2328` e `app/ponto/services/lastro.py:100–117,180–211`. | não |
| 1923 | C5-FALTA-MAIOR-QUE-PREVISTO | SONDA | Falta decidida em `app/folha/export.py:125–143`; dono em `app/ponto/management/commands/e6_oraculo.py:53–110,128–195`. | sim |
| 1945 | SELO-IMPORT-TARDIO-INSTAVEL | ABSORVIDA | SELOS-DE-HOST-VERMELHOS-NO-MAIN, despacho explícito em `app/docs/RELATO.md:3916,5986,5996`. Instabilidade específica [nao verificado]. | não |
| 2044 | DESLIGADO-PORTA-DE-REVERSAO | SEM PROVA | Porta condicionada à necessidade do apply. `app/chamados/management/commands/reparar_passivo_desligamento.py:19–39`, `app/docs/RELATO.md:10038,10099`. | sim |
| 2051 | SESSAO-LE-SO-O-RESUMO | ABSORVIDA | CODEX-FECHA-A-VOLTA-VIVA e COLHEITA-NUM-BASH, `app/docs/BACKLOG.md:2316,1531`; `.claude/skills/codex-e-agentes/SKILL.md:61–71`. Frequência integral [nao verificado]. | não |

As funções propostas e os critérios de interpretação foram enviados ao agente principal. Nenhum arquivo foi alterado.

## 18/12 17:46 · sessao 32760e195f03 · MOTOR-LE-O-TURNO · verificador · origem=Code

RESUMO: bloqueia 2 | fila 5 | proximo: preservar a pertença dos pares seguintes e completar o DIFF financeiro de frota | onde: app/ponto/turnos.py:1293-1299

## 1. Conferência dos achados anteriores

| Achado de x_5 | Situação atual |
|---|---|
| BLOQUEIA 1 — Regressão de pertença | **Contraexemplos anteriores resolvidos.** Permanece outra geometria regressiva, demonstrada abaixo. `app/ponto/turnos.py:1456-1460` |
| BLOQUEIA 2 — HE paga sem decisão | **Permanece.** O N9 ainda prevê 288 min de HE automática. `app/ponto/tests/test_teto_vira_aviso.py:441-453` |
| FILA 1 — Carimbo perdido ao reparear | Permanece. `app/ponto/turnos.py:1304-1305` |
| FILA 2 — Lavra parcial substitui retrato | Permanece. `app/ponto/management/commands/lavrar_teto_do_dia.py:33-36` |
| FILA 3 — Comentários falsos | Parcialmente resolvida. `app/ponto/turnos.py:1442-1443`, `app/config/crons.py:556-558` |
| FILA 4 — Dia do turno com marcos civis | Permanece. `app/ponto/turnos.py:1444-1446,1463-1465,206-219` |

## 2. CLASSE

### BLOQUEIA 1 — Um fechamento autorizado altera o dia de outro par, diurno

A guarda acrescentada nesta volta resolve a família específica indicada pelo laço. Ainda existe uma regressão de pertença causada pelo fechamento de um primeiro par efetivamente pertencente à classe autorizada. `app/ponto/turnos.py:1293-1299,1456-1460,1503-1504`

**Contraexemplo concreto**, sem ata interveniente, com bordas do template 21:30–05:42 e sem intervalo declarado.

| Dia | Marcos | Batidas |
|---|---|---|
| D | 21:30–05:42 | 14:00 E |
| D+1 | 05:00–08:00 | 04:30 S, 05:00 E, 08:00 S |

O primeiro par dura 870 min, excede seu teto de 732 min e cabe nas 26 h. A saída está a 72 min do marco noturno. L-084 não se aplica e a saída não é absorvida como pausa. O segundo par dura 180 min, dentro do teto diurno de 420 min. `app/ponto/turnos.py:85-89,332-346,392-444,1240-1249`

| Resultado | Main, reconstruída pelo diff | Atual |
|---|---|---|
| Primeiro par | Aberto + S órfã | Fechado com aviso |
| Segundo par | Dia D+1 | **Dia D** |
| Realizado livre em D+1 | 180 min | Sem turno |

Derivação de `app/ponto/turnos.py:307-328,689-704,1070-1087,1293-1299,1453-1468,1503-1514`.

- Na main, a entrada aberta ocupa D e impede que o segundo par seja atribuído à véspera.
- Na candidata, a primeira saída está em D+1. A guarda de ocupação deixa D disponível.
- A segunda entrada, às 05:00, antecede o `hf` da véspera. Sua saída, às 08:00, cabe no envelope da véspera, que termina às 09:42.

`app/ponto/turnos.py:235-237,307-315,1293-1299`

O segundo par pertence a uma jornada diurna e sequer excede seu teto. Perde sua pertença original. O mesmo mecanismo alcança um segundo dia sem marcos ou com marcos iguais, pois o julgamento de pertença consulta a véspera. `app/ponto/turnos.py:85-89,294-315,1444-1452`

Há produtor de produção. `turnos_do_colab` seleciona o resultado pelo dia julgado, e o motor usa esse dia para atribuir períodos à competência. O próprio motor também passa a dispor do fim do primeiro par para aplicar a herança de até seis horas. `app/ponto/turnos.py:1973-1976`, `app/ponto/motor_calculo_v2.py:2657-2691,2707-2713`

Este contraexemplo já era alcançável antes da guarda adicional de x_2. Sua ocorrência na frota está [nao verificado].

### Alcance direto do fecho

Para uma mesma trajetória anterior à candidata, a nova exceção exige simultaneamente:

- Separação pela regra civil da main.
- Vão de até 1.560 min.
- Excesso sobre o teto diário efetivo da jornada.
- Jornada que cruza a meia-noite, pelo juiz existente.

`app/ponto/turnos.py:1444-1460`, `app/escala/servico_jornada.py:104-111`

A guarda resolve a família anterior porque, quando `_data_do_turno` atribui o par à véspera, a saída precisa caber no envelope ancorado no início cadastrado daquela véspera. A entrada é posterior a essa âncora. Logo, o vão do par é estritamente menor que o teto da véspera. `app/ponto/turnos.py:85-89,235-237,307-315`

| Controle isolado | Conferência estática |
|---|---|
| Diurno, inclusive saída após meia-noite | Conserva o teto civil. |
| Marcos iguais | Conserva o envelope, com `do_dia=False`. |
| 24x48 sem jornada declarada | Conserva o envelope. |
| Folga sem marcos | Conserva o envelope. |
| Véspera com teto suficiente | Conserva a trajetória da main, incluindo recuperação pelo O68b quando aplicável. |

`app/ponto/turnos.py:85-89,1070-1087,1444-1468`

Os onze pares de origem, com durações de 778–783 min e teto de 732 min, permanecem elegíveis ao fechamento com aviso. Os três da competência 10 estão representados pela geometria sintética de 780 min. `app/ponto/tests/test_teto_vira_aviso.py:22-40,57-75`

A cobertura dos horários e cadastros reais dos quatorze pares está [nao verificado].

Para o fecho isolado, não encontrei omissão de uma candidata que satisfaça simultaneamente as condições autorizadas. Segmentos sem mapa diário, inclusive o caminho de intervalo2, continuam usando o envelope da main. `app/ponto/turnos.py:85-89,1453-1460,1966-1976`

## 3. ORDEM E LIMITES

**Ordem conforme para uma mesma trajetória.** `_vespera` depende da entrada, dos turnos anteriores e dos marcos. Os ramos que consomem ou alteram a candidata antes do fechamento terminam em `continue`. O `append(b)` final não interfere nesses insumos. O valor antecipado e o consultado no fechamento normal da main coincidem. `app/ponto/turnos.py:1251-1261,1293-1299,1479-1504`

A alteração dos turnos anteriores demonstrada no BLOQUEIA 1 interfere na chamada seguinte de `_vespera`. `app/ponto/turnos.py:1293-1299`

| Guarda | Conferência |
|---|---|
| L-084 | Conserva a distância circular, o predicado das duas pontas e a leitura civil original. `app/ponto/turnos.py:332-346,1240-1249` |
| 732/733 min | Para o cadastro 21:30–05:42, fecha sem aviso em 732 e com aviso em 733. `app/ponto/turnos.py:1453-1460,1511-1514` |
| 1.560/1.561 min | Para teto de 732, fecha com aviso em 1.560 e separa em 1.561. `app/ponto/turnos.py:1448-1468` |
| O68b | Corpo preservado. Recebe uma lista potencialmente diferente. `app/ponto/turnos.py:1070-1087,1523` |
| O95 | Corpo preservado. Recebe uma lista potencialmente diferente. `app/ponto/turnos.py:1161-1173,1524` |
| Absorção | Guardas preservadas, inclusive o `continue` da pausa deslocada antes do carimbo. `app/ponto/turnos.py:1368-1395,1479-1492` |
| Degenerado | Conserva a entrada corrente aberta e a saída órfã. `app/ponto/turnos.py:1498-1501` |

**Previsto de 23 h e vão de 1.561 min:** fecha diretamente no E→S em ambas as versões. O teto diário é de 1.620 min, L-084 fica inaplicável e o aviso não nasce. O68b é dispensável. `app/ponto/turnos.py:85-89,1240-1249,1452-1453,1503-1514`, `app/ponto/tests/test_teto_vira_aviso.py:121-129`

## 4. CARIMBO

O escritor único é `_declara_excesso_do_teto`. Seus dois chamadores declaram a separação e o fechamento efetivamente aceito. A limpeza ocorre no início do processamento de cada batida. `app/ponto/turnos.py:176-180,1304-1305,1463-1464,1513-1514`

O leitor:

- Exige entrada aberta e saída órfã para o separado.
- Exige as duas pontas correspondentes para o fechado.
- Deduplica pela identidade de ambas as batidas, usando PK e, na ausência dele, a instância.
- Descarta a declaração cujo par foi desfeito pelos pós-passes.

`app/ponto/turnos.py:191-219`

As cópias por segmento preservam os PKs e a lavra lê os turnos resultantes. `app/ponto/turnos.py:1962-1976`, `app/ponto/services/teto_na_lista.py:61`

A busca na cópia não encontrou leitor Python de `_separada_pelo_teto`. O leitor atual usa `_excesso_do_teto`. `app/ponto/turnos.py:199`

**FILA 1 — Carimbo perdido no resultado anterior.** Parear 17:30–06:30, conservar o turno fechado com aviso e reparear as mesmas instâncias com cadastro corrigido apaga o aviso também do primeiro resultado. O N8 verifica somente o resultado novo. `app/ponto/turnos.py:199,1304-1305`, `app/ponto/tests/test_teto_vira_aviso.py:199-218`

Consumidor C9 de produção que retenha simultaneamente esses resultados [nao verificado].

## 5. DINHEIRO

### BLOQUEIA 2 — Permanece o caminho de HE paga sem decisão

Para jornada prevista líquida de 432 min, intervalo suprimido de 60 min, marcos 21:30–05:42 e batidas 17:30–06:30:

| Configuração | Base efetiva da HE | HE nova sem decisão individual |
|---|---:|---:|
| Janela ativa nas duas pontas, piso e extra zero | 492 min | 0 |
| Entrada ativa, saída desligada | 540 min | 48 HE50 |
| Janela desligada | 780 min | 120 HE50 + 168 HE100 |
| Cadastro ou vigência da janela ausente | 780 min | 120 HE50 + 168 HE100 |

`app/ponto/motor_calculo_v2.py:1562-1567,1876-1878,1928-1948,3044-3105,3147-3162`

O N9 continua documentando o terceiro caso. Quando `minutos_base_da_he=None`, o leitor consome o próprio trabalhado. A conta é `780 − 432 − 60 = 288`. `app/ponto/motor_calculo_v2.py:281-285,1987-1992`, `app/ponto/tests/test_teto_vira_aviso.py:441-453`

Com janela integralmente ativa, piso de 60 permite os 48 min posteriores ao marco. Extra fixa de 60 min permite HE expressamente autorizada pelo cadastro. O DIFF precisa identificar cada uma dessas configurações e sua autorização. `app/colaboradores/models.py:69-73`, `app/escala/models.py:77-85`, `app/ponto/janela_he.py:127-136,197-200`

### Contraexemplo mesmo com janela integralmente ativa

Com os mesmos marcos e batidas em D às 00:00 E e 22:00 S, sem véspera apta:

- Vão de 1.320 min.
- O pareador mede a entrada a 150 min do marco mais próximo. L-084 fica inaplicável e o par fecha com aviso.
- O motor mede a entrada a 1.290 min do marco de D e a saída a 462 min do marco de D+1. Sua L-084 desativa a janela.
- Mantidos previsto de 432 min e suprimido de 60, a HE resultante é de **828 min**, sendo 120 HE50 e 708 HE100.

`app/ponto/turnos.py:332-346,1240-1249,1453-1460`, `app/ponto/janela_he.py:20-70`, `app/ponto/motor_calculo_v2.py:1743-1758,2184-2202,3147-3162`

Execução e ocorrência dessa geometria na frota [nao verificado].

### Caminho até o gravado

| Etapa | Produtor ou leitor |
|---|---|
| Formação dos períodos | `app/ponto/adaptador_motor.py:60-86`, `app/ponto/motor_calculo_v2.py:551-579` |
| Atribuição do dia | `app/ponto/motor_calculo_v2.py:2657-2666,2740-2745` |
| Cálculo das rubricas | `app/ponto/motor_calculo_v2.py:3053-3162` |
| Pendência no espelho | `app/ponto/services/espelho.py:741-768,817,956-965` |
| Lavra da pendência | `app/ponto/services/he_pendente_lavrado.py:98-116` |
| Soma e gravação mensal | `app/ponto/motor_calculo_v2.py:345-353`, `app/ponto/services/fechamento.py:1216-1221,1417-1426` |
| Gravação diária | `app/ponto/services/fechamento.py:1461-1478`, `app/ponto/services/dia_pago.py:197-210,394-395` |

Com a janela desligada, a pendência deixa de nascer. A retenção por HE sem decisão consulta o retrato dessas pendências, portanto esse motivo de retenção não intercepta os 288 min. `app/ponto/services/espelho.py:740-768`, `app/folha/export.py:1128-1145`

Com a janela integral da fixture, as pontas de 240 e 48 min ficam pendentes, HE50 e HE100 ficam zeradas e há 60 min de intrajornada indenizada em rubrica própria. `app/ponto/tests/test_teto_vira_aviso.py:367-384`, `app/ponto/motor_calculo_v2.py:3083-3094`

### Dobra autorizada

A fixture N4 prevê 432 min de dobra, correspondentes a 492 menos 60. A rubrica integra HE100 e é somada uma vez. `app/ponto/tests/test_teto_vira_aviso.py:386-393`, `app/ponto/motor_calculo_v2.py:1994-2016,349-357`

A classificação efetiva dos feriados, os 1.728 min mencionados no laudo anterior e o saldo residual da frota permanecem [nao verificado].

### Competência exportada

**Sim, o gravado pode ser tocado** pelo caminho genérico de recálculo, inclusive por evento, fora da guarda. A competência 09/2026 permanece protegida nas empresas que a exportaram. `app/ponto/services/fechamento.py:39-53,773-775,855-857,1417-1426,2266-2267`

A L-113 autoriza o recálculo fora da guarda. O aval permite recalcular a 10 e a 11, com a diferença da 10 destinada ao DP. `app/docs/LEIS.md:160-161`, `app/docs/CORTES.md:714`, `x_7_aval.txt:2`

Alteração efetiva do gravado, entrega da lista ao DP e preservação da 09 em produção [nao verificado].

## 6. LISTA C9

| Item | Conferência |
|---|---|
| Contador | `total=len(itens)` e uma ocorrência por assinatura apresentada. Igualdade para o mesmo universo visível, sujeito aos filtros da lista. `app/ponto/services/teto_na_lista.py:86-93`, `app/escala/services/cadastro_realidade.py:1077-1079,1136-1138` |
| Dono | Insumos pelo juiz existente, por competência do dia, com vínculo daquele dia. `app/ponto/services/teto_na_lista.py:62-80`, `app/ponto/management/commands/e6_oraculo.py:182-193` |
| Snapshot antigo | Ausência de `situacao` recebe `separado`. `app/ponto/services/teto_na_lista.py:111-123` |
| Idempotência | Chave histórica e `update_or_create` preservados. Idempotência sequencial de identidade demonstrável pelo código. Concorrência com `escopo_id=None` [nao verificado]. `app/ponto/services/teto_na_lista.py:101-108`, `app/inteligencia/models.py:89-105` |
| Texto | Horário real, cadastrado e situação individual em português. `app/escala/services/cadastro_realidade.py:427-441` |

**FILA 2 — Lavra parcial substitui o retrato anterior.** Uma falha num colaborador elimina seus itens da nova medição. O cron grava o retrato parcial antes de sinalizar erro. Herdado da main. `app/ponto/services/teto_na_lista.py:81-93`, `app/ponto/management/commands/lavrar_teto_do_dia.py:33-36`, `app/config/crons.py:561-562`

**FILA 4 — Dia do turno com marcos civis.** Véspera 23:00–01:30, dia civil 04:00–06:00, batidas 00:00–08:00. O par permanece separado. A C9 publica a data e o vínculo da véspera com os marcos civis 04:00–06:00. Herdado da main. `app/ponto/turnos.py:307-315,1070-1079,1444-1465,206-219`, `app/ponto/services/teto_na_lista.py:62-80`

**FILA 5 — Excesso inferior a um minuto fica invisível no texto.** Com E às 17:30:00 e S às 05:42:01, o par fecha com aviso. O descarte dos segundos faz a lista mostrar duração de 732 min e teto de 732 min, pedindo conferência do excesso. A perda de precisão já existia na apresentação dos separados. `app/ponto/turnos.py:1447-1449,1511-1514,219`, `app/escala/services/cadastro_realidade.py:438-440`

## 7. Classes de reprovação

| Classe | Resultado |
|---|---|
| Segundo juiz | A classe consulta a autoridade existente. `app/ponto/turnos.py:1450,1459` |
| Segundo escritor | Carimbo e snapshot conservam seus escritores próprios. `app/ponto/turnos.py:176-180`, `app/ponto/services/teto_na_lista.py:101-108` |
| Relógio fora da borda | A consulta do fecho deriva do timestamp da entrada. `app/ponto/turnos.py:1444` |
| Derivação paralela | Permanece a divergência circular versus ancorada da L-084, demonstrada no BLOQUEIA 2. `app/ponto/turnos.py:332-346`, `app/ponto/janela_he.py:20-70` |
| Campo com dois significados | Pertença regressiva e marcos civis associados ao dia da véspera. BLOQUEIA 1 e FILA 4. |
| Selo sem mordida | N7 agora exige o resultado final correto. Os novos REDs exercitam primeiros pares dentro do teto da véspera. Falta a geometria do primeiro fechamento legitimamente autorizado que altera o segundo par. `app/ponto/tests/test_teto_vira_aviso.py:131-159` |

**FILA 3 — Documentação restante.**

- O cron ainda descreve a C9 exclusivamente como pares separados. `app/config/crons.py:556-558`
- Comentários da lista continuam usando C9 como referência de cardinalidade por dia. `app/escala/services/cadastro_realidade.py:78,107,120`
- `_cabe_na_jornada_da_vespera` afirma que o juiz da classe garante marcos distintos, embora ele aceite igualdade. `app/ponto/turnos.py:229-230`, `app/escala/servico_jornada.py:104-111`

Os registros de composição e projeção civil correspondem aos sítios existentes. `app/core/tests/test_medida_turno_do_par.py:159,188-189`, `app/ponto/tests/test_contract_no_batida_date.py:401`

## 8. Cumprimento da decisão do LAÇO x_6

**Incompleto.**

| Exigência | Resultado |
|---|---|
| Recuperar o teto da jornada e exigir excesso | Cumprida. `app/ponto/turnos.py:1456-1460` |
| Restaurar V1, V2 e as duas variantes de pertença | Cumprida por análise estática. `app/ponto/tests/test_teto_vira_aviso.py:142-197` |
| Corrigir N7 | Cumprida. Cobra forma final, dia, 480 min e ausência de C9. `app/ponto/tests/test_teto_vira_aviso.py:131-140` |
| Conservar os 14 casos | Elegibilidade preservada nas geometrias fornecidas. `app/ponto/tests/test_teto_vira_aviso.py:22-75` |
| Preservar as outras classes | **Descumprida**, pelo BLOQUEIA 1. `app/ponto/turnos.py:1293-1299,1503-1504` |
| Controles financeiros | Parcialmente cumprida. N3, N4 e N9 estão escritos. Faltam os controles específicos de saída desligada, ausência de vigência e a geometria financeira de 828 min na bateria nova. `app/ponto/tests/test_teto_vira_aviso.py:367-393,441-453` |
| Preservar carimbo e C9 por par | Cumprida nas geometrias cobertas, com as filas registradas. `app/ponto/turnos.py:176-219`, `app/ponto/services/teto_na_lista.py:61-80` |
| DIFF completo, por colaborador, dia e rubrica nas competências 10–12 | [nao verificado]. O instrumento existente ainda parte das linhas mensais gravadas. `app/ponto/services/diff_frota.py:45-87` |
| Guarda da 09 | Preservada estaticamente. `app/ponto/services/fechamento.py:39-53` |
| RED, mutantes, inteira e opus final | [nao verificado] |

O próximo passo é resolver a regressão de pertença após um fechamento autorizado e obter o DIFF exigido pelo aval, incluindo os dois pares de 29/11 e o saldo de HE sem decisão por colaborador, descontada a dobra devida uma única vez. `app/ponto/turnos.py:1293-1299,1503-1504`, `x_7_aval.txt:3-4`

Identidade Git da cópia [nao verificado]. Conferência realizada exclusivamente por leitura, sem alteração de arquivos.

## 18/12 17:46 · sessao 75db6cd1724d · - · - · origem=Ronald (tmux)

| BACKLOG linha | obra | balde | prova ou condição | dinheiro |
|---:|---|---|---|---|
| 1459 | FOLGA-TRABALHADA-TRES-NUMEROS | SEM PROVA | DIFF triplo da frota atual na sombra, pelas autoridades de `app/ponto/management/commands/diff_calculador.py:23–55,76–102`. V3-RETOMA-FILA registra novo split em `app/docs/BACKLOG.md:1132`, sem provar convergência do gravado. | sim |
| 1462 | FECHAMENTO-ZERO-COM-BATIDA | SONDA | Remedir os sete IDs por `CargaDaJanela`, `app/ponto/turnos.py:3295–3394`, e `_fim_fechado`, :592–607. Dono de casos sem vínculo consta em `app/ponto/services/espelho.py:1229–1239`. | sim |
| 1522 | K6-SITIOS-FORA-DO-CARTORIO | DIVIDA | O `on_commit` em `app/ponto/signals.py:293–312` reabre perguntas e disputas por `app/chamados/services/materializacao.py:1375–1397`, chegando à reabertura em `app/chamados/models.py:2672–2691` sem K6. Classe autorizada em `app/docs/PROMPTS.md:3035`; censo nominal dos 61 [nao verificado]. | sim |
| 1549 | O67b | DIVIDA | O156 soma rodapé em `app/relatorios/pdf_espelho.py:615–620,696–706`, enquanto topo lê totais distintos :448,465; `app/relatorios/cartao_pela_celula.py:89–106` exclui folga do total, `app/ponto/services/dia_pago.py:926–949` inclui folga na coluna paga. Outros três itens [nao verificado]. | sim |
| 1569 | O94 | SEM PROVA | Decisão financeira nominal ainda não respondida conforme `app/docs/RELATO.md:11737–11742`. | sim |
| 1622 | O171 | SONDA | Medir col369 gravado contra a grade pela mesma função do escritor em `app/ponto/services/fechamento.py:1286,1334–1337`, `app/ponto/services/dia_pago.py:399–436`. | sim |
| 1660 | O210 | ABSORVIDA | FOLHA-ESTRATIFICA recebeu estoque reavaliado da comp10 de 161 colaboradores em `app/docs/BACKLOG.md:2618–2619`; o aval posterior encaminha as divergências às donas em `app/docs/PROMPTS.md:3982`. Quitacão financeira histórica [nao verificado]. | sim |
| 1663 | O215 | SEM PROVA | TXT x TXT por matrícula e rubrica mais entrega da pauta; `app/docs/PENDENTES_RONALD.json:2265–2276`, `app/docs/BACKLOG.md:1663,1751`. Exige DIFF integral na sombra. | sim |
| 1674 | O246 | SONDA | Estoque atual pelo juiz de folga `app/ponto/precedencia.py:194–218`; O199 registrou 103 dias antigos destinados ao DP em `app/docs/BACKLOG.md:1650`. | sim |
| 1794 | O311 | SEM PROVA | Smoke de recebimento nativo e cobrança efetiva de disputa. Sombra mascarada constatada em `app/docs/RELATO.md:8470`. | não |

Sondas e critérios encaminhados ao agente principal. Nenhum arquivo alterado.

## 18/12 17:45 · sessao abc1d9f31308 · - · - · origem=Ronald (tmux)

| BACKLOG | Obra | Balde | Prova ou condição | Dinheiro |
|---|---|---|---|---|
| 2659 | E3-IMPACTO-E-CONTRATOS-DE-ENTRADA | ABSORVIDA — E3-POUSA-O-VERDE e E3-RESTO-R3 | A1, A2 e A3 medidos em app/docs/RELATO-ARQUIVO.md:46304,46305,46338,46284. Aceite final por novo escopo em :45977, deploy :45958. Complementos B/C registrados em app/docs/BACKLOG.md:2855-2856. Completude do censo [nao verificado]. | não |
| 2753 | PERGUNTA-VIVA-COM-CELULA-ABSOLVEU | SONDA | Caso confirmado historicamente em app/docs/RELATO-ARQUIVO.md:46818,46824. Medir C6, composição, tranca, elegibilidade automática e tarefa atual. | não |
| 2819 | E4-8-COMP-ANTIGA | ABSORVIDA — E4CAL-L1-P1 | Apply nas entregues de 06–09 abrangido por app/docs/BACKLOG.md:995 e app/docs/RELATO-ARQUIVO.md:48099-48100. Nulas 35.435→0 nas 12 competências, FM06–10 e TXT preservados. | não |
| 2836 | V3-E1 | SEM PROVA | Falta validar os casos C06/C16/C17 e recuperar a raia interrompida, app/docs/BACKLOG.md:2836 e RELATO-ARQUIVO.md:48355-48356. | [nao verificado] |
| 2852 | TIPO-ITEM3-CONTRACT | SEM PROVA | Expand aguarda ATELA, app/docs/RELATO.md:901,3185. Leitura tolerante app/ponto/marcos.py:20-29 e app/escala/services/leitor_celula.py:177. Aferir contador real após pouso do Expand. | não |
| 2862 | ESPELHO-VERDADE-FECHO-V2 | ABSORVIDA — APOSENTA-ORACULO-1112-1645 | Corte app/docs/PROMPTS.md:3766 substitui critério E6/R1 por casos, ponta a ponta e reprocessamento; app/docs/BACKLOG.md:2905. Cura particular dos casos E1/E3 [nao verificado]. | sim |
| 2902 | PISTA3-CHROMIUM-SAI | SEM PROVA | Ainda viva após SMOKE-CHROMIUM, app/docs/RELATO.md:6181; c15 certificada na pista2, :7345. Falta smoke da própria obra na pista3 após recomposição ou exclusão formal. | não |
| 2909 | JUIZ-DO-DIA-LE-A-LAMPADA-DA-ATA | SEM PROVA | Grade e ata concordaram nos 28 dias, app/docs/RELATO-ARQUIVO.md:44823. A medida seguinte deixou a pergunta de desenho em aberto, :44758. Falta corte do destino. | não |
| 2913 | SONDA-CHEGA-A-FROTA | SEM PROVA | Parte (a) medida; quatro colaboradores e 76 células na cura, app/docs/RELATO-ARQUIVO.md:45002. Parte (b) exige foto de 19/11 anterior ao cron, :44802-44803. `regenerada_em` e `julgada_em` retêm últimos carimbos, app/escala/models.py:1865-1904. | não |
| 2916 | AUDITORIA-ESPURIAS-FECHA | SEM PROVA | Falta recuperar predicado dos 73 turnos, explicitamente perdido em app/docs/RELATO-ARQUIVO.md:44693,44746. | não |
| 2918 | RESPOSTAS-DE-LEI-1811-1010 | SEM PROVA | Item 7 exige corte e item 8 cobertura por obra ainda sem prova, app/docs/RELATO-ARQUIVO.md:44956-44961. | não |

2753 — C6 viva, carimbo e veredito originais, porta automática inelegível e tarefa sem ação alcançável indicam DIVIDA. Morte pelo C6 sem tranca comprova saída do estoque atual. Tranca, desaparecimento do PK ou mudança do mecanismo deixam o aceite histórico SEM PROVA. Funções em `app/chamados/juizes.py:974,1130`, `app/chamados/models.py:5149`, `app/chamados/services/relavra_via.py:174-187` e `app/chamados/services/tarefa_do_dia.py:1264-1275`.

## 18/12 17:45 · sessao f825a9d138b7 · - · - · origem=Ronald (tmux)

| BACKLOG linha | obra | balde | prova | dinheiro |
|---|---|---|---|---|
| 2058 | PORTAO-DE-NAO-REGRESSAO | SEM PROVA | Aprovação do rascunho e congelamento em `app/docs/RELATO.md:11030,11061`; falta ato de ativação exigido em :11085–11086. | não |
| 2077 | V3-IMPACTO-COM-DONO | SEM PROVA | `app/docs/RELATO-ARQUIVO.md:48645–48654` registra 231 excluídos e cobertura falsa; exige DIFF integral na sombra e lista de exportadas. | sim |
| 2092 | BO-[nome]-0511-CENSO | FEITA | Censo G1–G6 e sonda G1 publicados em `app/docs/RELATO-ARQUIVO.md:55242–55252`; tabela de 46 casos e lista do admin em :47703–47718. | não |
| 2097 | MEDE-CLEAR-X-COMPACT | FEITA | Sete dias, 166 compacts, oito clears, pisos, tokens por turno e repartição sessão/agentes em `app/docs/RELATO-ARQUIVO.md:55203–55210`. | não |
| 2118 | CL14-FERIADO | SONDA | Juízes de vínculo, feriado, escala certa e rubrica em `app/escala/alimentacao.py:346`, `app/core/feriados.py:70`, `app/escala/models.py:1529`, `app/escala/services/escala_certa.py:49`, `app/ponto/calculador/regras.py:370`. | sim |
| 2147 | PASTA-HOST-9-RED | ABSORVIDA | SELOS-DE-HOST-VERMELHOS-NO-MAIN, ATOMICIDADE-PORTA-NO-MAIN, ORFAOS-DOS-CENSOS-DE-HOST e GRADE-FONTE-EM-DADOS. Correspondência dos nove nomes em `app/docs/RELATO.md:10448,2699,5412,3928,558,4383,3965,4068`. | não |
| 2150 | REG33-COMP08-PELA-L113 | SEM PROVA | DIFF anterior realizado em `app/docs/RELATO-ARQUIVO.md:55883–55896`. Falta comprovar ato humano e aviso ao DP exigidos por `app/docs/RELATO.md:10503,4924`. | sim |
| 2152 | E1-PREVISAO-24H-GUARDADAS | SEM PROVA | Ensaiada sem aplicar, `app/docs/RELATO.md:10472,10482,10488`; falta Pauta efetiva e hashes históricos. | sim |
| 2153 | DXG-R1-RODA-2511 | SEM PROVA | DRY3 sem COMMIT, v11k em voo em `app/docs/RELATO.md:10474,10489–10490`. Falta relatório de execução e rollback. | sim |
| 2161 | MEDE-PRE-EXPORT-2511 | FEITA | Universo de 960 colaboradores por empresa e mesa dos quatro chamados, 26/26 rollback, publicados em `app/docs/RELATO-ARQUIVO.md:48423–48443`. | não |
| 2174 | DESPERTADOR-HEARTBEAT | SEM PROVA | Alvo externo à cópia em `app/docs/BACKLOG.md:2174`; vigia congelado e instalação revogada em `app/docs/RELATO.md:14459,14463`. Falta fonte e trilha do heartbeat. | não |

Sonda 2118 e critérios enviados ao agente principal. Nenhum arquivo alterado.

## 18/12 17:44 · sessao 769c46931456 · - · - · origem=Ronald (tmux)

| BACKLOG | Balde | Prova | Dinheiro |
|---|---|---|---|
| 2563 | SEM PROVA | Acervo medido e repasse pousado, RELATO-ARQUIVO.md:47312,47275. Restam concorrência e custo, BACKLOG.md:2565-2566. | Não |
| 2573 | SONDA | Cron desligado, app/config/crons.py:1566. Medir candidatos e dono pelo juiz `particionar_verbos`, chamado em arquivar_prescritos.py:43-63. | Não |
| 2577 | ABSORVIDA pela CLASSE-D/LU2-07 | Medição com 0 nunca lavrados, RELATO-ARQUIVO.md:46017. Empresa 1 fora de operação, CORTES.md:609, vigia_fio.py:282-293,560-562. Pouso RELATO.md:10635. | Não | [nao verificado]
| 2578 | SONDA | Caso original identificado em RELATO-ARQUIVO.md:46947-46948. Comparar `pergunta_viva` e `fato_do_marco_no_espelho`, chamados/juizes.py:974,1042. | Não |
| 2581 | SEM PROVA | BACKLOG.md:2581 exige três dias distintos e alarme zero. Última remedida encontrada ainda com 579, RELATO-ARQUIVO.md:46908. | Não |
| 2603 | SEM PROVA | Duas decisões de pagamento dependem do DP, LEIS.md:78 e BACKLOG.md:2603. | Sim |
| 2613 | FEITA quanto à lista e DIFF | RELATO.md:10658. Apply posterior separado em BACKLOG.md:2153, sem prova de conclusão. | Sim |
| 2616 | ABSORVIDA pela FOLHA-ONLINE-DEFASAGEM-DO-GRAVADO | PROMPTS.md:2925 atribui causa da defasagem à sucessora. Encerrada por medida de zero na comp 11, BACKLOG.md:2618 e CORTES.md:713. | Sim |
| 2631 | SEM PROVA | Smoke dos três retornos no APK necessário, RELATO-ARQUIVO.md:45618. | Não |
| 2640 | SEM PROVA | Decisão de escopo pendente, BACKLOG.md:2640 e RELATO-ARQUIVO.md:45653. Divergência das funções preservada em he_pendente_lavrado.py:330-345 e retrato_folha.py:1432-1447. | Não |

Nenhum arquivo alterado. Código e critérios das duas sondas enviados ao agente principal.

## 18/12 17:43 · sessao af7ecc234459 · - · - · origem=Ronald (tmux)

| BACKLOG | Obra | Balde | Prova ou resolução | Dinheiro |
|---:|---|---|---|---|
| 2357 | FIM-DE-SEMANA-JA | SEM PROVA | BACKLOG.md:2357 exige aceite histórico pós-lavra com zero por classe; :2187 prova somente o pouso da OS6. Recuperar o laudo de domingo. | Sim | [nao verificado]
| 2425 | E4C-RAJADA-DA-REGENERACAO | ABSORVIDA | RELATO-ARQUIVO.md:56771 atribui expressamente o achado à E4C-F5-INSTANTE, pousada conforme BACKLOG.md:2424. Cura específica [nao verificado]. | Não |
| 2446 | SONDA-ESPURIAS-RAMO2 | FEITA | RELATO-ARQUIVO.md:56288,57318: quatro lados concluídos, 963 colaboradores, 99 sobras, RAMO2 mudou zero dos 14. | Não |
| 2461 | FALTA-APROVADA-MOVE-O-TXT-ENTREGUE | SEM PROVA | BACKLOG.md:2461 e RELATO.md:11125. Ensaiar os 19 com rollback e obter decisão do DP para os 34. | Sim |
| 2478 | POSTMORTEM-POR-OBRA-SUMIU | DIVIDA | .claude/skills/cura-e-selos/SKILL.md:58–64 exige medida completa por pouso. RELATO.md:9331 registra pouso de A4 sem essa medida; :31 registra reprovação e aprovação. Série integral [nao verificado]. | Não |
| 2488 | C11-OPUS-3-MOTIVO-FAIXA-151 | SEM PROVA | BACKLOG.md:2485 identifica o documento como logs/ESPURIA-TELA-C11/fila.md. Recuperá-lo e verificar o motivo próprio, confirmado no leitor em app/ponto/services/espelho.py:176–187. | Não |
| 2522 | F5-BECO-PENDENTE-SEM-ACAO | SEM PROVA | RELATO-ARQUIVO.md:44908–44909 registra 37 dentre 368, no universo de 10.092 pendentes. Recuperar os PKs de BACKLOG.md:2522 para sondar a tarefa real em lote, app/chamados/services/tarefa_do_dia.py:1259–1275. | Não |
| 2537 | V2-I2-COL270-DONO | SEM PROVA | RELATO-ARQUIVO.md:48634 declara a ata histórica irrecuperável e o juiz incapaz de discriminar a causa. Recuperar fotografia ou trilha de 29/10. | Sim |
| 2541 | CONTRATO-MOTOR-LE-O-TURNO | SEM PROVA | RELATO.md:10677 despacha quatro entregas, :990–991 registra matriz parcial, :6739 mede outro corte. Recuperar dossiê e sonda do aval original. | Sim |
| 2543 | SELOS-HOST-VERMELHOS-NO-ORIGIN | ABSORVIDA | SELOS-DE-HOST-VERMELHOS-NO-MAIN, ORFAOS-DOS-CENSOS-DE-HOST e ATOMICIDADE-PORTA-NO-MAIN. RELATO.md:3916,3945,4055,4540 e BACKLOG.md:2674,3351 registram destino e tratamento dos quatro selos. | Não |

Resultado do lote: quatro decididas, seis SEM PROVA. Nenhuma sonda integral viável dentro das restrições solicitadas.

_4427 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
