# CODEX-ESTADO

> Ultima resposta processada: **12/12/2026 21:10** · publicado em **12/12/2026 21:19** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 12/12 21:10 · sessao 6726cf7ee2d4 · LASTRO-FAIXA-SEM-DEFAULT · leitura · origem=Code

RESUMO: achado 0 | proximo: fechar o RED 5356 e provar a recusa na porta, no dia e no lote | onde: app/docs/BACKLOG.md:2243

## A. Decisão pela lei escrita

A ordem da A2 é `ferias > afastamento > atestado > feriado > folga > trabalho`. Na cópia, os 17 ativos fora do mapa recebem `atestado` pelo default. A tabela soma as incidências da sonda por competência de agosto a dezembro de 2026. A unidade é dia-colab por código, empresa e competência. Um dia pode aparecer em mais de um código. A sonda conta **1.392 incidências**. O número de vencedores alterados exige comparar as duas respostas do juiz no mesmo dia. `app/ponto/precedencia.py:45–79,273–279,379–416` · `x_sonda.txt:3–921`

| Código ativo | Faixa e fundamento | Dias-colab 08/09/10/11/12 = total | Efeito na resposta do dia |
|---|---|---:|---|
| `abon_hr` | `atestado`. A2 nomeia o fato e o corte o liga a `abono`. `app/ponto/precedencia.py:48–51` · `app/docs/TICKETS.md:354` | 1/0/2/0/0 = **3**. `x_sonda.txt:134,186` | Mesma resposta. `app/ponto/precedencia.py:379–408` |
| `abono` | `atestado`. Fato humano nomeado na A2. `app/ponto/precedencia.py:48–51` | 75/114/35/50/26 = **300**. `x_sonda.txt:135–506` | Mesma resposta. `app/ponto/precedencia.py:379–408` |
| `atraso` | `atestado`. Fato humano parcial no catálogo. `app/ponto/precedencia.py:48–51` · `app/ponto/catalogo/ausencias.py:86–91` | **0**. `x_sonda.txt:4–920` | Mesma resposta. `app/ponto/precedencia.py:379–408` |
| `aviso_home_office` | `atestado`. Registro de ausência abonada no catálogo, sob a regra geral A2. `app/ponto/catalogo/ausencias.py:104` · `app/ponto/precedencia.py:48–51` | 43/17/0/13/0 = **73**. `x_sonda.txt:140,166,218,351` | Mesma resposta. `app/ponto/precedencia.py:379–408` |
| `declaracao` | `atestado`. Comparecimento, com cobertura parcial conforme o lançamento. `app/ponto/catalogo/ausencias.py:96` · `app/ponto/precedencia.py:48–51` · `app/ponto/turnos.py:2682–2699` | 29/40/17/19/4 = **109**. `x_sonda.txt:141–486` | Mesma resposta. `app/ponto/precedencia.py:379–408` |
| `declaracao_acompanhante_sem_ab` | `atestado`. Declaração de comparecimento na classificação escrita do c3. O efeito `desconta` vem do cadastro da sonda. `app/docs/RELATO-ARQUIVO.md:46702` · `x_sonda.txt:12` | **0**. `x_sonda.txt:4–920` | Mesma resposta. `app/ponto/precedencia.py:379–408` |
| `declaracao_de_acompanhante` | `atestado`. Comparecimento na classificação c3 e tipo médico no caso O124. `app/docs/RELATO-ARQUIVO.md:46702` · `app/docs/BACKLOG.md:1402` · `app/ponto/migrations/0070_alter_ausencia_tipo.py:1–7` | 0/0/2/0/5 = **7**. `x_sonda.txt:195,247` | Mesma resposta. `app/ponto/precedencia.py:379–408` |
| `desligamento` | `atestado` para o lançamento em `Ausencia`, pela classificação c3. O estado do vínculo segue a decisão de `esta_desligado`. `app/docs/RELATO-ARQUIVO.md:46702` · `app/docs/CORTES.md:525` | 0/0/0/3/0 = **3**. `x_sonda.txt:222` | Mesma resposta para o lançamento. `app/ponto/precedencia.py:379–408` |
| `falta` | `atestado` em jornada. A2 nomeia o fato e L-089 limita o efeito à jornada prevista. `app/ponto/precedencia.py:48–51,519–543` · `app/docs/LEIS.md:123` | 148/161/125/145/48 = **627**. `x_sonda.txt:67–516` | Declarar a faixa conserva a resposta. Aplicar L-089 no juiz fez `falta/atestado → folga/folga` nos **14 dias** do ensaio anterior com previsão `False`. `app/ponto/precedencia.py:379–408` · `x_decide_b.md:5–14` |
| `folga` | `folga`. A2 define a natureza da folga lançada. Caso 5356. `app/ponto/precedencia.py:60–63` · `app/docs/BACKLOG.md:2104,2243` | 0/3/41/28/7 = **79**. `x_sonda.txt:174,200,226,252,333,359` | No ensaio anterior, **77** respostas mudaram. Em 68, conservou o código e mudou a faixa. Em 5, passou à faixa `folga`, com código final [nao verificado]. Em 3, venceu o feriado efetivo. Em 1, venceu outra ausência em `atestado`. `x_decide_b.md:5–14` |
| `folga_abonada` | `folga`. A2 e c3 identificam a folga lançada. `abona` rege o efeito de folha. `app/ponto/precedencia.py:60–63` · `app/docs/RELATO-ARQUIVO.md:46691,46702` | 0/4/5/3/9 = **21**. `x_sonda.txt:175,201,227,253,386` | Se vencer, passa a `folga` na faixa e no rótulo, conservando seu código. Feriado efetivo ou uma ausência de faixa superior pode passar à frente. Quantos dos 21 mudam [nao verificado]. `app/ponto/precedencia.py:45–46,369–408` |
| `licenca_luto` | `afastamento`, pela classificação escrita e contestável do c3 para essa licença. `app/docs/RELATO-ARQUIVO.md:46702–46703` · `app/ponto/precedencia.py:54–59` | 0/3/0/1/0 = **4**. `x_sonda.txt:177,496` | Ganha prioridade sobre `atestado`. Onde já vencia, muda a faixa e o rótulo. O D4 ao vivo continua na classe `ausencia` se vencer o mesmo código abonado. Quantos dos quatro mudam [nao verificado]. `app/ponto/precedencia.py:45–46,379–408` · `app/ponto/status_dia.py:308–313` |
| `reciclagem` | `atestado` para a ausência abonada que o c3 identificou. `app/docs/RELATO-ARQUIVO.md:46702` | 5/0/0/24/0 = **29**. `x_sonda.txt:287,365` | Mesma resposta para esses registros de ausência. Trabalho efetivamente prestado nos dias da sonda [nao verificado]. `app/ponto/precedencia.py:379–408` · `x_sonda.txt:287,365` |
| `reducao_de_7_dias_do_aviso` | `atestado` para o lançamento de ausência, pela classificação c3. `app/docs/RELATO-ARQUIVO.md:46702` | **0**. `x_sonda.txt:4–920` | Mesma resposta. `app/ponto/precedencia.py:379–408` |
| `saida_antecipada` | `atestado`. Fato humano parcial no catálogo. `app/ponto/precedencia.py:48–51` · `app/ponto/catalogo/ausencias.py:86–91` | 8/8/2/2/1 = **21**. `x_sonda.txt:156–449` | Mesma resposta. `app/ponto/precedencia.py:379–408` |
| `treinamento` | `atestado` para a ausência abonada do catálogo. `app/ponto/catalogo/ausencias.py:103` · `app/ponto/precedencia.py:48–51` | 1/37/0/0/0 = **38**. `x_sonda.txt:158,184,317` | Mesma resposta. `app/ponto/precedencia.py:379–408` |
| `troca_de_plantao` | `folga` para o **cedido confirmado**. O assumido é `trabalho` pelo override. A linha de ausência registra o pedido. `app/docs/TICKETS.md:526` · `app/docs/CORTES.md:338` · `app/docs/BACKLOG.md:1434` | 0/10/20/19/29 = **78**. `x_sonda.txt:185–530` | O pedido sozinho sai da disputa e o juiz devolve o fato efetivo do dia. Com o par confirmado, lê o override de cada lado. Datas, lados, confirmações e total de respostas alteradas [nao verificado]. `app/ponto/portas/celula.py:790–828` · `app/ponto/precedencia.py:347–408` |

**Históricos reconhecidos.** `atestado_medico → atestado` pelo alias do corte, `outros → atestado` pela entrada reconhecida no A0 e pela classificação c3, `obito` bruto `→ atestado` pela A2 que o nomeia. `atestado_acompanhante → atestado` segue a natureza de `declaracao`, que é o destino do alias na API. A API também traduz `obito → licenca_luto` em entrada nova. O c3 documenta quatro linhas brutas de `atestado_medico`, uma de `obito` e uma de `outros`. São linhas históricas. A sonda atual tem zero incidências reportadas desses quatro códigos. Existência de `atestado_acompanhante` bruto [nao verificado]. Explicitar essas faixas conserva a resposta A2 das linhas brutas. `app/docs/TICKETS.md:354,526,630–649` · `app/docs/RELATO-ARQUIVO.md:46702` · `app/api/views.py:1723–1728` · `app/ponto/precedencia.py:48–51,76–79` · `x_sonda.txt:4–920`

**As três perguntas do dossiê.**

1. **Luto e óbito.** A regra geral A2 sustenta `atestado` para `obito` bruto. Para `licenca_luto`, o c3 já escreveu `afastamento`, por analogia às licenças que a A2 distingue. É uma decisão documentada como contestável. O alias da API regula a entrada, o catálogo regula abono e duração, a L-089 regula o alcance em jornada, e a cláusula de auxílio funeral trata do falecimento do empregado. Cada uma responde a outra pergunta. No caso histórico de **31/08**, entre os dois lançamentos documentados, o luto começa antes e vence nas duas hipóteses pela ordenação da A2, com faixa e rótulo diferentes. O teste existente fixa a **cobertura**, em que vence o atestado mais recente. O cruzamento desse caso com os quatro dias da sonda atual [nao verificado]. `app/docs/TICKETS.md:651–660` · `app/ponto/tests/test_selo_b5s_desempate_ausencia.py:53–69` · `app/ponto/precedencia.py:273–279,379–405` · `app/docs/RELATO-ARQUIVO.md:46702` · `app/api/views.py:1723–1728` · `app/ponto/catalogo/ausencias.py:97–99` · `app/docs/LEIS.md:123,464`
2. **Troca.** O corte A0 manda a linha para o caminho de troca de escala. O corte posterior exige confirmação do par. A porta grava duas cartas, os dois papéis e a trilha. A reprovação c3 registra precisamente o erro de dar `folga` incondicional ao código. A disputa atual da A2 admite linhas pendentes e aprovadas. Qual dessas 78 incidências corresponde a um pedido solo, a um cedido ou a um assumido [nao verificado]. `app/docs/TICKETS.md:326,526` · `app/docs/CORTES.md:338` · `app/docs/BACKLOG.md:1434` · `app/ponto/portas/celula.py:790–828` · `app/ponto/precedencia.py:273–279` · `app/docs/RELATO-ARQUIVO.md:46693`
3. **Personalizados.** O c3 classifica os cinco slugs de ausência como `atestado`. As cláusulas de acompanhamento decidem direito, prova e abono. As de reciclagem tratam de curso, jornada e custeio. As de rescisão tratam de verbas e aviso. O corte de desligamento julga o estado do vínculo. Nenhuma dessas fontes atribui outra faixa A2 a esses lançamentos. Nos **39** dias-colab com incidência dos personalizados, a sonda traz código e efeito. Uma resposta diferente para outra faixa, em dia identificado da sonda, está [nao verificado]. `app/docs/RELATO-ARQUIVO.md:46702` · `app/docs/LEIS.md:467,473,514,517,527,572,589` · `app/docs/CORTES.md:525` · `x_sonda.txt:195,222,247,287,365`

## B. Falta lavrada com previsto zero

**Lista ao DP.** A entrada da obra exige dez colaboradores ou evidência de dinheiro errado já exportado para superar esse corte quando a solução simples é conferência ou cadastro. Aqui são **seis dias, quatro colaboradores, 55 h em `DiaPago`**. A L-089 veda o efeito da falta sem jornada. O O198 já barra o novo lançamento com previsão `False`. Para estas linhas, a sonda mostra previsto gravado zero, previsão atual `False` e rateio atual coincidente com o valor lavrado. Jornada atribuível ao ato, lançamentos que compuseram a lavra e desconto efetivo entregue [nao verificado]. O caso de `col474` já tem registro nominal de célula que virou folga depois do lançamento e foi para a lista de cadastro. `CLAUDE.md:225–230` · `app/docs/LEIS.md:123,124` · `app/docs/TICKETS.md:175` · `app/docs/BACKLOG.md:2188` · `app/docs/RELATO.md:7015` · `x_sonda.txt:264–266,398–400`

| Empresa e competência | Dias e falta lavrada | Exportação |
|---|---|---|
| 3 · 09/2026 | `col502` 25/08 **12 h**. `col515` 29/08 e 31/08 **11 h cada**. `x_sonda.txt:398–400` | **Já exportada e guardada** no registro da cópia. Conteúdo vigente e presença desses valores no TXT recebido [nao verificado]. `app/docs/RELATO.md:6058` · `app/ponto/services/fechamento.py:39–53,1866–1878` |
| 2 · 11/2026 | `col474` 01/11 **7 h**. `x_sonda.txt:264` | Aberta na medição registrada. Entrega vigente na foto atual [nao verificado]. `app/docs/RELATO.md:6058` · `app/folha/export.py:661–683` |
| 2 · 12/2026 | `col1052` 07/12 e 11/12 **7 h cada**. `x_sonda.txt:265–266` | Fora da guarda. Entrega vigente na foto atual [nao verificado]. `app/ponto/services/fechamento.py:39–53` · `app/folha/export.py:661–683` |

`col137` em 15/11 é o controle com **720 min previstos**, fora dos seis. Para os três da competência 09, conferir a jornada do ato, o rateio e o TXT anterior. Se houver diferença comprovada, a L-092 manda Pauta DP com os dois números, pago/exportado e devido. A competência guardada só muda por `!` e pela porta `REGEN-EM-EXPORTADA`, com DIFF, trilha, reversão e preservação do TXT anterior. Para eventual entrega em 11 ou 12, vale a L-113 fora da guarda e o corte de folha on-line, com a lista do que mudou entregue ao DP. `x_sonda.txt:397–400` · `app/docs/LEIS.md:127,144,160–161,188` · `app/docs/CORTES.md:663` · `.claude/skills/dinheiro-e-exportacao/SKILL.md:25–43`

## C. Dossiê do construtor

**Já faz.** A2 já arbitra código, faixa, rótulo e suprimidos. O cartório já passa a precedência à porta da célula. O vigia já publica contadores para o DP. Na cópia, o mapa tem nove entradas e o default ainda responde `atestado`. `tipos_ativos_sem_faixa` é entrega da fatia. O relato que o dá por conferido descreve a candidata c11. O verde de chamado já consta na matriz por aval posterior. `app/ponto/precedencia.py:45–79,379–416` · `app/ponto/services/cartorio.py:2372–2394` · `app/ponto/portas/celula.py:1398–1410` · `app/ponto/services/vigia_ausencia.py:142–242` · `app/docs/RELATO-ARQUIVO.md:46643` · `app/core/contratos_estruturais.py:265–275`

**Quanto se usa.** São **17 tipos ativos** fora do mapa e **1.392 incidências** na janela observada. O ensaio anterior encontrou **91 respostas diferentes em 41 colaboradores**, somando **77** da faixa de `folga` e **14** da aplicação de L-089. A sonda anterior encontrou zero candidatos pelo cruzamento da 8792. Valor entregue em folha [nao verificado]. `x_sonda.txt:3–921` · `x_decide_b.md:5–22`

**Contrato de entrada.** Para o contador, a fonte é `TipoAusencia.ativo` no esquema e o mapa explícito da A2. A unidade é **um código ativo distinto fora do mapa**, inclusive com zero lançamentos. O universo é o catálogo ativo do esquema inteiro. Excluem-se inativos, códigos já mapeados, repetições por empresa e contagens de uso. Para o juiz, a fonte é `Ausencia.tipo` salvo, no dia coberto pelo lançamento não rejeitado, com intervalo e tipos em aberto conforme a consulta existente. Inclui legado com código conhecido. Tipo desconhecido recebe `Tipo sem faixa: <codigo>`. A célula ou vínculo fornece a previsão. Feriado só no pagamento fica fora da disputa. A sonda observa as competências 08–12. O vigia lê o cadastro atual sem janela de competência. `app/ponto/models.py:565–617` · `app/ponto/precedencia.py:52–79,242–279,345–408` · `app/ponto/services/vigia_ausencia.py:142–154` · `app/docs/BACKLOG.md:2243` · `x_sonda.txt:3–921`

**Censo da faixa, das bordas de exceção e da publicação.** As indicações de captura e propagação descrevem o caminho que a exceção seguiria se `faixa_de` passasse a levantá-la na cópia. `app/ponto/precedencia.py:76–103,379–381,496–518`

leitores:

- `app/ponto/precedencia.py::faixa_de` — lê o mapa. `app/ponto/precedencia.py:76–79`
- `app/ponto/precedencia.py::_nome_do_tipo` — captura falha do rótulo, a consulta de faixa no último recurso propaga. `app/ponto/precedencia.py:96–103`
- `app/ponto/precedencia.py::fatos_do_periodo` — propaga a partir do candidato. `app/ponto/precedencia.py:379–405`
- `app/ponto/precedencia.py::fatos_do_dia` — propaga da janela unitária. `app/ponto/precedencia.py:242–256`
- `app/ponto/precedencia.py::veto_de_lancamento` — propaga da consulta de faixa. `app/ponto/precedencia.py:496–518`
- `app/ponto/precedencia.py::folga_humana_ou_feriado` — lê a faixa já julgada. `app/ponto/precedencia.py:178–191`
- `app/ponto/precedencia.py::texto_da_supressao` — lê a faixa já julgada. `app/ponto/precedencia.py:419–427`
- `app/ponto/services/ausencia.py::criar_ausencia` — traduz só `VetoDePrecedencia`, no modo `veto`. A checagem de faixa precisa cobrir também os outros modos, como o reenvio da API. `app/ponto/services/ausencia.py:326,521–527,602–610` · `app/api/views.py:1777–1804`
- `app/ponto/services/ausencia.py::editar_ausencia_registro` — hoje valida catálogo e pode gravar um novo tipo. É a outra entrada da mesma checagem. `app/ponto/services/ausencia.py:614–625,646–659`
- `app/ponto/services/declarar_dia.py::_recusa_do_dia` — traduz veto, propaga outra exceção na prévia. `app/ponto/services/declarar_dia.py:98–148`
- `app/escala/folgas.py::lancar_folga` — propaga do veto. `app/escala/folgas.py:318–354`
- `app/escala/folgas.py::_foto_do_dia` — propaga do veto. `app/escala/folgas.py:364–374`
- `app/ferias/views.py::_validar_agendamento` — traduz só veto. `app/ferias/views.py:246,271–276`
- `app/ferias/models.py::AgendamentoFerias.clean` — traduz só veto. `app/ferias/models.py:422–437`
- `app/ferias/situacao.py::_dia_de_descanso` — captura e devolve `False`. `app/ferias/situacao.py:92–99`
- `app/ponto/status_dia.py::fatos_do_status` — propaga no ramo `indefinida`. `app/ponto/status_dia.py:166–181`
- `app/ponto/status_dia.py::status_do_dia_lavrado` — propaga da chamada unitária ao D4. `app/ponto/status_dia.py:201–218`
- `app/ponto/status_dia.py::status_dos_dias_lavrados` — propaga no ramo de natureza ao vivo, inclusive da consulta por janela. `app/ponto/status_dia.py:274–319`
- `app/ponto/services/dia_do_colab.py::dia_do_colab` — propaga à ficha e à API de consulta. `app/ponto/services/dia_do_colab.py:6–17` · `app/colaboradores/services/ficha.py:275–283` · `app/api/views_mensageria.py:1936–1980`
- `app/ponto/services/dia_do_colab.py::_veredito_do_dia` — lê a faixa na explicação. `app/ponto/services/dia_do_colab.py:116–142`
- `app/ponto/services/espelho.py::montar_dias` — captura e registra, deixando a palavra A2 indisponível na janela. `app/ponto/services/espelho.py:644–655,884`
- `app/ponto/services/espelho.py::montar_semanas` — pode propagar novamente pelo D4. `app/ponto/services/espelho.py:157–176`
- `app/relatorios/pdf_espelho.py::_coletar_dados_espelho` — projeta a linha do espelho. `app/relatorios/pdf_espelho.py:174–180,237–257,635`
- `app/colaboradores/services/calendario.py::contexto_calendario` — registra e relança na consulta A2, também consome D4. `app/colaboradores/services/calendario.py:646–666,726–732`
- `app/colaboradores/services/calendario.py::_ofertas_da_competencia_corrente` — propaga de D4. `app/colaboradores/services/calendario.py:185–212`
- `app/api/views.py::api_espelho_v2` — propaga na chamada D4. A serialização dos futuros precisa transportar a recusa do dia. `app/api/views.py:1453–1460,1560–1585` · `app/docs/BACKLOG.md:2814`
- `app/core/services/painel_op.py::_d4_em_lote` — propaga da consulta em lote. `app/core/services/painel_op.py:285–308`
- `app/relatorios/furos.py::dataset_furos` — propaga da consulta em lote. `app/relatorios/furos.py:123–148`
- `app/escala/services/semana_do_posto.py::_fato_do_dia` — captura e devolve `trabalho`. `app/escala/services/semana_do_posto.py:168–179`
- `app/escala/services/semana_do_posto.py::grade_do_posto` — consome o resultado. Trocar apenas `trabalho` pela mensagem faria o buraco aparecer como explicado. `app/escala/services/semana_do_posto.py:141–159` · `app/docs/RELATO-ARQUIVO.md:46642`
- `app/ponto/services/abriu_nao_bateu.py::com_nomes` — lê `trabalho` e propaga no filtro de previsão. `app/ponto/services/abriu_nao_bateu.py:94–123`
- `app/ponto/services/faltas_de_hoje.py::faltas_de_hoje_sem_cobranca` — lê o código e propaga. `app/ponto/services/faltas_de_hoje.py:13–25,61–70`
- `app/ponto/services/deslogados.py::apurar` — lê o código e propaga. `app/ponto/services/deslogados.py:125–138,155–195`
- `app/folha/services/sem_furo.py::dias_com_furo` — lê o código e propaga para a lista. `app/folha/services/sem_furo.py:16–32,50–59`
- `app/ponto/management/commands/detectar_ausencias.py::Command._abrir_chamado` — lê faixa `feriado` e propaga ao comando. `app/ponto/management/commands/detectar_ausencias.py:442,574,616–623`
- `app/chamados/services/feriado_reavaliar.py::espurios` — lê `feriado`/`folga` e propaga. O lote avalia a lista antes dos fechos. `app/chamados/services/feriado_reavaliar.py:24–41,69–90`
- `app/ponto/management/commands/reavaliar_ausencias_feriado.py::Command.handle` — propaga do filtro. `app/ponto/management/commands/reavaliar_ausencias_feriado.py:35–46`
- `app/chamados/signals.py::_feriado_post_save._reavaliar` — captura e registra. `app/chamados/signals.py:343–353`
- `app/ponto/portas/celula.py::_o_chao_do_dia_mudou._reavaliar_o_dia` — captura e registra. `app/ponto/portas/celula.py:597–611`
- `app/ponto/management/commands/reconciliar_grade.py::Command.handle` — captura falha do montador como `GRADE_FAIL` e segue, caminho que a candidata c11 expôs. `app/ponto/management/commands/reconciliar_grad

[truncado em 20000 de 29523 caracteres]

## 12/12 21:09 · sessao 64eaa7a0488d · EV-NA-BRECHA-1611 · leitura · origem=Code

RESUMO: achado 3 | proximo: rodar a sonda e conferir primeiro col922 em 01/11 e 04/11 | onde: app/docs/BACKLOG.md:831

**Envelope.** `bin/sonda_leitura.sh <arquivo.py>` recebe um único arquivo regular do chamador, sem argumentos para o Python. Em produção, abre `saas_hasner` no schema `juliani`, com a role `leitor`. Recusa opção ou argumento extra, arquivo ausente, descritor de outro dono e árvore sem `manage.py`. O padrão é `2g`, quatro CPUs no conjunto `4-7`. A chamada Docker da sonda não declara timeout. O executor atualiza a credencial, os privilégios e a trilha próprios. A restrição de leitura do bloco abaixo vale para o payload e os dados de negócio. `bin/sonda_leitura.sh:38–97,125–193,216–250` · `bin/recursos.sh:39–41,58–82`

- **Soma × desenho.** A unidade é empresa–colab–dia, com contagem adicional de colabs distintos e de minutos líquidos dos pares envolvidos. O universo são os registros de colaboradores das empresas 2, 3 e 4 nas janelas reais das comps. 10 e 11, inclusive colaboradores hoje inativos. O denominador informa quantos colabs e dias foram examinados. A sonda observa a contribuição líquida no ponto em que a função real a soma, inclusive no fecho posicional. Conta cada contribuição uma vez por classe. Pontas sem contribuição positiva, marcos `missing` e dias com erro ficam fora da contagem confirmada. O desenho é o da **linha do mesmo dia**. Uma ponta com PK visível está identificada. Uma marca sem PK com hora compatível, ou sem hora legível, deixa o casamento indeterminado. A classe `ausente` exige pelo menos uma ponta cuja ausência seja demonstrável. A classe `sem_identidade` reúne pares sem omissão demonstrável e com pelo menos uma ponta indeterminada. Um dia pode entrar nas duas classes por pares diferentes. `app/ponto/janelas.py:22–33,48–75` · `app/ponto/turnos.py:702–754` · `app/ponto/services/espelho.py:683–701,777–808,856` · `app/templates/ponto/espelho.html:244–266` · `app/escala/services/leitor_celula.py:278–312`
- **Chaves.** Uma linha por colab–dia, na competência que contém a data pelo corte da empresa. Para col868, o recorte adotado é **1º de outubro a 30 de novembro civil**. Cada linha traz as batidas apuráveis do dia civil ou atribuídas à data pelo juiz, a hora local, o papel publicado pela ata quando houver, os fechos usados no realizado, as pausas reconhecidas e as efetivamente descontadas, a janela descontada e a fonte dos minutos da tela. A marca retratada fica fora. A ausência de fonte permanece `null`. `app/ponto/janelas.py:72–75` · `app/ponto/turnos.py:690–778,1562–1577,3001–3059,3114–3123` · `app/ponto/services/espelho.py:466–475,808–837,1368–1370` · `app/ponto/management/commands/e6_oraculo.py:242–269`
- **E4.** A unidade é `TipoEscala.pk` distinto por competência e na união das duas. O universo é o schema `juliani`, com uso definido por pelo menos um dia em que `vinculo_do_dia` aponta para o tipo na janela da empresa. Dia sem vínculo ou sem tipo fica fora dos tipos em uso e aparece no denominador. A sonda conta a diferença textual entre o rótulo e cada valor que o wizard imprime, além da contradição de geometria **partido/contínuo** que o código permite testar. A diferença textual inclui diferenças de vocabulário e de formato. Os colabs ligados são contados uma vez por recorte e listados por ID. A linha 61 é renderizada em memória para a comparação, inclusive para tipo de sistema, cujo GET de edição recusa a abertura. `app/escala/alimentacao.py:147–162,240–298` · `app/escala/servico_jornada.py:159–205` · `app/templates/escala/wizard_tipo_escala.html:53–61` · `app/escala/views_wizard.py:65–92`

**Caminho de leitura.** `espelho_do_colab` lê a autoridade e monta a resposta. A consulta mensal que ele alcança por `folha_manda` passa por `fechamento_lido`, que chama o recálculo com `somente_leitura=True` e deixa `lavrar_dias_pagos=False`. O resultado mensal fica em memória e o ramo de lavra depende de `grava`. Os leitores de célula e escala fazem consultas, o vínculo é decidido em memória, o juiz recebe o histórico apurável e o realizado e o leitor de minutos devolvem valores em memória. O wizard é lido pelos dois nós de variável do template. Durante o payload, os registros de erro são interceptados em memória, inclusive os do caminho que normalmente tem handler de arquivo. `app/ponto/services/espelho.py:1272–1305,1342–1371` · `app/relatorios/cartao_pela_celula.py:48–70,350–356` · `app/ponto/services/fechamento.py:627–630,718–720,1355–1369,1416–1425,2104–2111` · `app/escala/alimentacao.py:54–79,147–189,282–298` · `app/ponto/turnos.py:485–529,690–778,1864–1878,3001–3034,3149–3242` · `app/ponto/management/commands/e6_oraculo.py:263–269` · `app/config/settings/saas.py:117–182`

A linha `soma_detalhe` é transmitida em uma linha JSON por empresa e competência, sem acumular a frota. Se precisar fatiar a execução, deixe um único par em `PARTES_SOMA` e mantenha `RODAR_CHAVES` e `RODAR_E4` ligados só na primeira rodada. O tempo efetivo e o pico de memória em produção ficam [nao verificado]. `bin/sonda_leitura.sh:235–251` · `bin/recursos.sh:62–82`

```python
# EV-NA-BRECHA-1611 — payload para bin/sonda_leitura.sh <arquivo.py>.
ANO = 2026
PARTES_SOMA = ((2, 11), (2, 10), (3, 10), (3, 11), (4, 10), (4, 11))
RODAR_CHAVES = True
RODAR_E4 = True
EMPRESAS_E4 = None  # None = todas no schema
LOTE = 25

import inspect
import json
import linecache
import logging
import re
import sys
from collections import Counter, defaultdict
from contextlib import redirect_stderr, redirect_stdout
from datetime import date, timedelta
from time import monotonic
from unittest.mock import patch

from django.db import connection, transaction
from django.template import Context, Engine
from django.template.base import VariableNode
from django.utils import timezone

from colaboradores.models import Colaborador, Empresa
from escala.alimentacao import celulas_do_periodo, escalas_do_periodo, vinculo_do_dia
from escala.models import TipoEscala
from escala.servico_jornada import eh_turno_partido_do_tipo, rotulo_do_desenho
from ponto import turnos
from ponto.janelas import janela_atual, janela_fechamento
from ponto.management.commands.e6_oraculo import minutos_do_espelho
from ponto.services import espelho

SAIDA = sys.stdout
ERROS = Counter()
FASE = "inicio"
HHMM = re.compile(r"[0-9]{2}:[0-9]{2}")
DIA = timedelta(days=1)
QS = Colaborador.objects.select_related("empresa")
CLASSES = ("ausente", "sem_identidade")


class LeituraIncompleta(Exception):
    pass


class SemLinhaNoEspelho(Exception):
    pass


class CopiaIncompativel(Exception):
    pass


def json_linha(valor):
    return json.dumps(valor, default=str, ensure_ascii=True, separators=(",", ":"))


def emitir(tipo, **campos):
    print(json_linha({"tipo": tipo, **campos}), file=SAIDA, flush=True)


def erro(local, tipo):
    ERROS[f"{FASE}/{local}/{tipo}"] += 1


def log_em_memoria(_logger, registro):
    if registro.exc_info or registro.levelno >= logging.ERROR:
        classe = registro.exc_info[0] if registro.exc_info else None
        erro(registro.name, classe.__name__ if classe else "ErroRegistrado")


def sql_observado(executar, sql, params, many, contexto):
    try:
        return executar(sql, params, many, contexto)
    except Exception as exc:
        erro("sql", type(exc).__name__)
        raise


class SaidaInterna:
    def write(self, texto):
        if texto.strip():
            erro("stdout_stderr", "SaidaInterna")
        return len(texto)

    def flush(self):
        pass


def tentar(funcao, *args):
    antes = ERROS.total()
    try:
        with transaction.atomic():
            resultado = funcao(*args)
            if ERROS.total() != antes:
                raise LeituraIncompleta
            return resultado
    except LeituraIncompleta:
        return None
    except Exception as exc:
        erro(funcao.__name__, type(exc).__name__)
        return None


def datas(ini, fim):
    for deslocamento in range((fim - ini).days + 1):
        yield ini + deslocamento * DIA


def lotes(qs):
    ultimo = 0
    while True:
        lote = list(qs.filter(pk__gt=ultimo).order_by("pk")[:LOTE])
        if not lote:
            return
        yield from lote
        ultimo = lote[-1].pk


def local(instante):
    return timezone.localtime(instante)


def relogio(instante):
    return local(instante).isoformat(timespec="seconds")


def conferir_copia():
    # Estas âncoras são observações da cópia, não regras de apuração.
    for funcao, linhas in (
        (turnos.realizado_dos_turnos, {
            715: "return RealizadoDoDia", 721: "if fim is None",
            753: "total += liquido",
        }),
        (espelho.montar_dias, {
            455: "_dp_por_dia = {}", 781: "_real_grade = [", 785: "dias.append",
        }),
        (turnos.papel_por_minuto_da_ata, {1647: "continue"}),
    ):
        arquivo = inspect.getsourcefile(funcao)
        if any(texto not in linecache.getline(arquivo, n) for n, texto in linhas.items()):
            raise CopiaIncompativel


def vem_de(frame, *funcoes):
    for funcao in funcoes:
        frame = frame.f_back
        if frame is None or frame.f_code is not funcao.__code__:
            return False
    return True


def ler_espelho(colab, ini, fim, agora, detalhar=False):
    realizados, projecoes = {}, {}
    substituidas, papeis = set(), {}
    dia_por_pk = {}

    def monitor(frame, evento, valor):
        codigo = frame.f_code
        if codigo is espelho.montar_dias.__code__:
            return montar
        if codigo is turnos.papel_por_minuto_da_ata.__code__:
            return ata
        if codigo is turnos.realizado_dos_turnos.__code__ and vem_de(
            frame, turnos.realizado_do_dia, espelho._realizado_do_dia_tela,
        ):
            return realizado
        return None

    def montar(frame, evento, valor):
        if evento != "line":
            return montar
        linha = frame.f_lineno
        if linha == 455:
            classe = sys.exc_info()[0]
            erro("DiaPago", classe.__name__ if classe else "FallbackComErro")
        elif linha == 781:
            substituidas.add(frame.f_locals["data"])
        elif linha == 785:
            dados = frame.f_locals
            dia = dados["data"]
            if detalhar and not dia_por_pk:
                dia_por_pk.update(dados["_dia_por_pk"])
            if ini <= dia <= fim:
                identificadas, anonimas = set(), []
                grade = dados["_real_grade"]
                if not grade or dia in substituidas:
                    identificadas.update(b.pk for b in dados["batidas_dia"] if not b.orfa)
                else:
                    anonimas.extend(m.get("hora") for m in grade if not m.get("missing"))
                for sobra, batida in dados["sobras_da_linha"]:
                    pk = batida.pk if batida is not None else sobra.get("batida_id")
                    if pk is None:
                        anonimas.append(espelho_hora_sobra(sobra))
                    else:
                        identificadas.add(pk)
                projecoes[dia] = (identificadas, set(anonimas))
        return montar

    def ata(frame, evento, valor):
        if evento == "line" and frame.f_lineno == 1647:
            classe = sys.exc_info()[0]
            erro("papel_da_ata", classe.__name__ if classe else "FallbackComErro")
        if detalhar and evento == "return" and valor is not None and vem_de(
            frame, turnos._turnos_do_colab_puro, turnos._carregar_dias_das_batidas,
            turnos.turnos_do_colab, espelho.montar_dias,
        ):
            papeis.update(valor)
        return ata

    def realizado(frame, evento, valor):
        if evento == "line" and frame.f_lineno in (715, 721, 753):
            dados = frame.f_locals
            dia = dados["data"]
            if ini <= dia <= fim:
                registro = realizados.setdefault(dia, {"fechos": [], "pares": []})
                if frame.f_lineno == 715:
                    entrada, saida = dados["_t0"].entrada, dados["_ult"]
                    a, z = dados["_a"], dados["_z"]
                    registro["fechos"].append((entrada, saida))
                    registro["posicional"] = (entrada, saida, a, z, dados["_pausa"])
                elif frame.f_lineno == 721:
                    if dados["fim"] is not None:
                        registro["fechos"].append((dados["t"].entrada, dados["fim"]))
                else:
                    entrada, saida = dados["t"].entrada, dados["fim"]
                    reconhecidas = dados["_itv_t"]
                    usadas = [(a, z) for a, z in reconhecidas if z <= saida.timestamp]
                    registro["pares"].append((
                        entrada, saida, dados["liquido"], reconhecidas,
                        usadas, dados["pausas"] if reconhecidas else 0,
                    ))
        elif evento == "return" and valor is not None:
            dia = frame.f_locals["data"]
            if ini <= dia <= fim:
                registro = realizados.setdefault(dia, {"fechos": [], "pares": []})
                registro["real"] = valor
                posicional = registro.pop("posicional", None)
                if posicional is not None:
                    e, s, a, z, minutos = posicional
                    pausa = [(a.timestamp, z.timestamp)]
                    registro["pares"].append((e, s, valor.minutos, pausa, pausa, minutos))
        return realizado

    anterior = sys.gettrace()
    try:
        sys.settrace(monitor)
        tela = espelho.espelho_do_colab(
            colab, local(agora).date(), ini, fim,
            ano=ANO, modo_gestor=True, agora=agora,
        )
    finally:
        sys.settrace(anterior)

    linhas = {linha["data"]: linha for linha in tela["dias"] if ini <= linha["data"] <= fim}
    for dia, linha in linhas.items():
        registro = realizados.get(dia, {})
        if ("real" not in registro or dia not in projecoes
                or registro["real"].minutos != linha["minutos_realizados"]
                or registro["real"].janela_descontada != linha["realizado_janela_descontada"]):
            raise CopiaIncompativel
    return linhas, realizados, projecoes, tela["batidas"], dia_por_pk, papeis


def classe_ponta(batida, projecao):
    identificadas, anonimas = projecao
    if batida.pk is not None and batida.pk in identificadas:
        return "presente"
    if (batida.pk is None or local(batida.timestamp).strftime("%H:%M") in anonimas
            or any(not HHMM.fullmatch(h or "") for h in anonimas)):
        return "sem_identidade"
    return "ausente"


def ocorrencias(registro, projecao):
    resultado = Counter()
    for entrada, saida, liquido, *_ in registro["pares"]:
        if liquido <= 0:
            continue
        pontas = {classe_ponta(b, projecao) for b in (entrada, saida)}
        for classe in CLASSES:
            if classe in pontas:
                resultado[classe] += liquido
                break
    return dict(resultado)


def mostrar_chave(colab, dia, janela, lido):
    linhas, realizados, projecoes, batidas, dia_por_pk, papeis = lido
    if dia not in linhas:
        raise SemLinhaNoEspelho
    linha = linhas[dia]
    registro = realizados[dia]
    rel = registro["real"]
    minutos, fonte = minutos_do_espelho(linha)
    marcas = []
    for batida in batidas:
        civil = local(batida.timestamp)
        atribuido = dia_por_pk.get(batida.pk)
        if civil.date() != dia and atribuido != dia:
            continue
        minuto = civil.replace(tzinfo=None, second=0, microsecond=0)
        marcas.append({
            "local": relogio(batida.timestamp), "dia": atribuido,
            "tipo_gravado": batida.tipo if batida.tipo in ("E", "S") else None,
            "papel_ata": papeis.get(minuto),
        })
    return {
        "empresa": colab.empresa_id, "colab": colab.pk, "dia": dia,
        "janela": janela, "batidas": marcas,
        "fechos_E_S": [[relogio(e.timestamp), relogio(s.timestamp)]
                       for e, s in registro["fechos"]],
        "pares": [{
            "E": relogio(e.timestamp), "S": relogio(s.timestamp), "liquido": liquido,
            "visibilidade_E_S": [classe_ponta(b, projecoes[dia]) for b in (e, s)],
            "pausas_reconhecidas": [[relogio(a), relogio(z)] for a, z in reconhecidas],
            "pausas_descontadas": [[relogio(a), relogio(z)] for a, z in usadas],
            "pausa_batida_min": pausa_min,
        } for e, s, liquido, reconhecidas, usadas, pausa_min in registro["pares"]],
        "fecho_posicional": rel.borda_posicional,
        "janela_descontada_min": rel.janela_descontada,
        "tela_min": minutos, "fonte_tela": fonte,
        "ocorrencias_min": ocorrencias(registro, projecoes[dia]),
    }


def chaves(agora):
    nominais = (
        (922, (date(ANO, 11, 1), date(ANO, 11, 4))),
        (114, (date(ANO, 11, 8),)), (884, (date(ANO, 11, 8),)),
        (746, (date(ANO, 9, 24),)),
        (112, (date(ANO, 10, 21), date(ANO, 10, 22))),
        (252, (date(ANO, 11, 18), date(ANO, 11, 19))),
        (516, (date(ANO, 10, 23),)), (130, (date(ANO, 10, 29),)),
        (220, (date(ANO, 11, 10),)),
        (868, tuple(datas(date(ANO, 10, 1), date(ANO, 11, 30)))),
    )
    solicitadas = examinadas = 0
    for pk, dias in nominais:
        solicitadas += len(dias)
        colab = tentar(QS.get, pk) if False else tentar(lambda: QS.get(pk=pk))
        janelas = defaultdict(list)
        for dia in dias:
            janela = tentar(janela_atual, dia, colab.empresa) if colab is not None else None
            janelas[janela].append(dia)
        for janela, grupo in janelas.items():
            lido = tentar(ler_espelho, colab, *janela, agora, True) if janela else None
            for dia in grupo:
                detalhe = tentar(mostrar_chave, colab, dia, janela, lido) if lido else None
                if detalhe is None:
                    emitir("chave", colab=pk, dia=dia, resultado="[nao verificado]")
                else:
                    examinadas += 1
                    emitir("chave", **detalhe)
    emitir("universo_chaves", solicitadas=solicitadas, examinadas=examinadas)


def soma(empresa_id, mes, agora):
    empresa = Empresa.objects.get(pk=empresa_id)
    ini, fim = janela_fechamento(mes, ANO, empresa)
    elegiveis = tuple(datas(ini, min(fim, local(agora).date())))
    qs = QS.filter(empresa_id=empresa_id)
    total = qs.count()
    contagem = {classe: Counter(colab_dias=0, colabs=0, minutos=0) for classe in CLASSES}
    colabs_lidos = dias_lidos = 0
    separador = ""
    SAIDA.write(
        '{"tipo":"soma_detalhe","empresa":%d,"comp":%d,"colabs":[' % (empresa_id, mes)
    )
    SAIDA.flush()
    try:
        for colab in lotes(qs):
            lido = tentar(ler_espelho, colab, ini, fim, agora)
            if lido is None:
                continue
            colabs_lidos += 1
            linhas, realizados, projecoes, *_ = lido
            encontrados, classes_do_colab = {}, set()
            for dia in elegiveis:
                if dia not in linhas:
                    erro("soma", "SemLinhaNoEspelho")
                    continue
                dias_lidos += 1
                por_classe = ocorrencias(realizados[dia], projecoes[dia])
                for classe, minutos in por_classe.items():
                    contagem[classe]["colab_dias"] += 1
                    contagem[classe]["minutos"] += minutos
                    classes_do_colab.add(classe)
                if por_classe:
                    encontrados[dia.isoformat()] = por_classe
            for classe in classes_do_colab:
                contagem[classe]["colabs"] += 1
            if encontrados:
                SAIDA.write(separador + json_linha({"colab": colab.pk, "dias": encontrados}))
                separador = ","
    finally:
        print("]}", file=SAIDA, flush=True)
    dias_alvo = total * len(elegiveis)
    emitir(
        "soma", empresa=empresa_id, comp=mes, janela=[ini, fim],
        colabs_alvo=total,

[truncado em 20000 de 27186 caracteres]

## 12/12 21:08 · sessao c714114139d9 · - · - · origem=Ronald (tmux)

O cadastro do tipo continua retornando sucesso. O cadastro acende o novo contador na próxima leitura e a recusa nomeada aparece no lançamento humano. A guarda no cadastro está em outra obra. A API usa `devolver_mesmo_fato`, portanto uma validação restrita ao ramo `veto` deixa a API passar. A edição também pode introduzir o código e precisa da mesma guarda. `app/ponto/views_tipos_ausencia.py:57–97` · `app/ponto/services/ausencia.py:325–327,521–527,614–659,1761–1774` · `app/api/views.py:1777–1802` · `app/docs/BACKLOG.md:2812,3370`

O contrato escrito manda isolar o colaborador no cartório e publicar `Tipo sem faixa: <codigo>` no dia afetado do espelho/PDF. O lote atual só captura `UniversoMudouSobATrava`, o carimbo unitário engole com trilha, o calendário repropaga, o espelho engole na carga mensal mas o D4 pode relançar, a semana torna o dia `trabalho` e férias respondem `False` para descanso. Enviei ao agente principal o censo por função e os demais caminhos de propagação. `app/docs/PROMPTS.md:2136` · `app/docs/RELATO-ARQUIVO.md:46595,46642–46662` · `app/ponto/management/commands/processar_cartorio.py:60–78` · `app/ponto/services/cartorio.py:2481–2499` · `app/colaboradores/services/calendario.py:646–666` · `app/ponto/services/espelho.py:166–176,648–655` · `app/ponto/status_dia.py:296–319` · `app/escala/services/semana_do_posto.py:151–179` · `app/ferias/situacao.py:92–99`

A sonda contém 1.392 incidências de código por dia-colab, distribuídas em 310/397/249/307/129 de agosto a dezembro. O relato documenta a competência 09 como entregue na empresa 3, correspondente a três dos seis dias. A vigência atual do TXT em 11 e 12/2026 permanece [nao verificado]. `x_sonda.txt:3–921` · `app/docs/RELATO.md:6058` · `app/folha/export.py:661–683`

## 12/12 21:07 · sessao 669c03455214 · - · - · origem=Ronald (tmux)

**B. Lista nominal ao DP.** São seis dias em quatro colaboradores, com 55 h gravadas em `DiaPago` e previsão de zero na foto atual. A sonda deixa sem prova a oferta de jornada na lavra, quais lançamentos formaram o gravado e se houve desconto entregue. A regra de entrada encaminha abaixo de dez colaboradores para cadastro ou lista ao DP quando dinheiro errado já exportado segue sem prova. A O198 já recusa a criação de falta em dia explicitamente sem jornada, preservando a ausência aprovada como ato administrativo. `x_sonda.txt:264–266,398–400` · `CLAUDE.md:225–230` · `app/docs/TICKETS.md:175` · `app/docs/BACKLOG.md:2188` · `app/docs/LEIS.md:123–124`

- **Comp. 09/2026, empresa 3, exportação documentada e sob guarda:** `col502` 25/08, 12 h, e `col515` 29/08 e 31/08, 11 h cada. A competência vem da janela da empresa. Há documentação do TXT vigente e da recusa de regeneração pela guarda para o próprio `col515`. A presença ou valor dessas faltas no TXT recebido é [nao verificado]. `x_sonda.txt:398–400` · `app/docs/LEIS.md:125` · `app/docs/RELATO-ARQUIVO.md:2679–2686,56665` · `app/ponto/services/fechamento.py:30–49,1866–1878`
- **Comp. 11 e 12/2026, empresa 2:** `col474` 01/11, 7 h, e `col1052` 07/12 e 11/12, 7 h cada. K6 vigente no instante da sonda [nao verificado]. A cópia documenta foto anterior da 11 sem entrega e foto anterior da 11/12 sem exportação. O caso exato de `col474` consta como lançamento anterior à regeneração da célula para folga, dono CADASTRO, encaminhado à lista do admin. `x_sonda.txt:264–266` · `app/docs/RELATO.md:4333,4986,7015` · `app/folha/export.py:661–699`
- **Ação em 09 guardada:** preservar o gravado pelo caminho genérico, confrontar o valor efetivamente exportado com o devido e encaminhar Pauta DP com ambos quando comprovada diferença. Escrita excepcional exige `!` e a porta `REGEN-EM-EXPORTADA`, com trilha, DIFF e reversão. O comando nominal existente usa o gravado como lado “pago”, então esse número ainda precisa ser confrontado com o TXT e o Domínio. A L-113 aplica o genérico com aviso ao DP fora da guarda. `app/docs/LEIS.md:127,160–161,188` · `CLAUDE.md:181–189` · `.claude/skills/dinheiro-e-exportacao/SKILL.md:25–44` · `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:121–131`
- **Controle:** `col137` 15/11 tem previsão de 720 min atual e gravada. Ele está fora dos seis e a composição histórica segue [nao verificado]. `x_sonda.txt:397`

**C. Publicação do contador.** O vigia monta `linhas`, a revisão semanal transmite a lista ao DP, o endpoint expõe a lista e o comando imprime chave e valor. O cadastro ativo novo entra na próxima leitura mesmo sem lançamento se o contador consultar `TipoAusencia.ativo`. A declaração do rótulo em `pautas/semanal.py` integra a fatia, pois o selo exige rótulo para a chave nova. O mesmo selo já pegou essa falta na c8. `app/ponto/models.py:580–611` · `app/ponto/services/vigia_ausencia.py:154–211,227–242` · `app/api/views_mensageria.py:1408–1430` · `app/ponto/management/commands/vigiar_familia_ausencia.py:22–30` · `app/config/crons.py:791` · `app/pautas/semanal.py:38–73` · `app/pautas/tests/test_contract_rotulo_declarado.py:74–79` · `app/docs/RELATO-ARQUIVO.md:46663`

## 12/12 21:06 · sessao 4d6f98aea4bb · - · - · origem=Ronald (tmux)

A leitura sustenta **zero perguntas de lei demonstradas pela sonda atual**. O c3 registrou, como aplicação contestável da A2, `licenca_luto → afastamento`, `obito → atestado` e os cinco personalizados em `atestado`. A sonda conta quatro incidências de luto, sete de `declaracao_de_acompanhante`, três de `desligamento`, 29 de `reciclagem` e zero dos outros dois, sem identificar os rivais desses dias. O caso histórico luto × atestado de 31/08 fixa o desempate da cobertura, uma pergunta distinta da faixa A2. `app/docs/RELATO-ARQUIVO.md:46702–46703` · `app/ponto/precedencia.py:45–63,273–279,379–405` · `app/ponto/tests/test_selo_b5s_desempate_ausencia.py:53–68` · `x_sonda.txt:177,195,222,247,287,365,496`

O corte de `troca_de_plantao` resolve a semântica. Pedido sozinho fica fora da disputa como fato efetivo da troca. O par com duas cartas e confirmação do admin faz o cedido virar folga e o assumido virar jornada normal, por override com trilha. O c3 foi reprovado ao mapear o pedido incondicionalmente em `folga`. A sonda tem 78 incidências. Par, lado, concorrentes e diferenças reais por dia [nao verificado]. `app/docs/TICKETS.md:526` · `app/docs/CORTES.md:338` · `app/docs/BACKLOG.md:1434` · `app/ponto/portas/celula.py:790–828` · `app/docs/RELATO-ARQUIVO.md:46693` · `x_sonda.txt:185,211,237,263,344,370,396,478,504,530`

A sonda totaliza 1.392 incidências por código, empresa e competência. Destacam-se `folga → folga`, 79 incidências, e `folga_abonada → folga`, 21. Compõem o total `abon_hr` 3, `abono` 300, `atraso` 0, `aviso_home_office` 73, `declaracao` 109, `falta` 627, `saida_antecipada` 21, `treinamento` 38, e os personalizados, luto e troca já enunciados. A mudança de faixa conserva o efeito cadastral e pode mudar faixa, rótulo, suprimidos e vencedor A2. O ensaio anterior demonstrou 77 respostas de `folga` alteradas. A contagem atual de incidências não mede o número atual de respostas alteradas. `x_sonda.txt:3–921` · `x_decide_b.md:5–14` · `app/ponto/precedencia.py:48–63,379–413` · `app/ponto/catalogo/ausencias.py:1–16`

Os três dias da empresa 3 na competência 09 estão em competência historicamente registrada como entregue e guardada. São 25/08 de `col502` e 29/08 e 31/08 de `col515`. Pauta DP com gravado/exportado e devido demonstrado, com preservação do TXT e da guarda. Para `col474` em 11 e `col1052` em 12, entrega vigente [nao verificado]. A sonda traz 55 horas lavradas nos seis dias, com previsto atual e gravado zero. Jornada da lavra, composição histórica e desconto entregue [nao verificado]. A decisão imediata é lista DP pelo corte de quatro colaboradores e pela ausência de dinheiro exportado errado demonstrado. O caso de `col474` já foi documentado como folga posterior ao lançamento, classificado como cadastro. `x_sonda.txt:264–266,398–400` · `app/docs/RELATO.md:6058,7015` · `CLAUDE.md:225–231` · `app/docs/LEIS.md:123,127,144,160–161` · `app/ponto/services/fechamento.py:33–53,1826–1852`

## 12/12 21:04 · sessao fdb835b13397 · SAIDA-NOTURNA-NO-DIA-CERTO · verificador · origem=Code

RESUMO: bloqueia 1 | proximo: entregar os 20 patches reaplicáveis na cópia | onde: x_brief_c38.md:34

Os blobs dos três arquivos do delta c37→c38, de `models.py` e de `materializacao.py` batem com os índices dos diffs fornecidos. A cópia está sem `.git`. O vínculo com o commit completo e a árvore da base `f02977b2` ficam [nao verificado]. `x_diff_c37_c38.patch:1` · `x_diff_base_c38.patch:1`

## 1. Laudo da c37

| Bloqueio da c37 | Estado na c38 |
|---|---|
| **1. Conversa encaminhada ao DP** | **Fechado no código.** `medir` consulta o juiz antes das duas listas. Conversa com dia civil no recorte entra em `fora_conversa` e fica fora de `perguntas_com_resposta_sem_veredito` e `decidir_pelo_dp`. Os REDs cobrem conversa sozinha pelo ato e pelo `--apply`, e cenário misto com só o PK da datada na Pauta. A mistura já existia na base pelo diff fornecido. A c37 abriu a escrita falsa também com zero encerramentos. As portas reais são pedido de âncora, resposta e tranca. O efeito direto daquele defeito era Pauta e trilha com informação falsa, sem lançamento de batida, dinheiro ou exportada pelo ramo. `app/chamados/services/competencia_trancada.py:121` · `app/chamados/services/competencia_trancada.py:134` · `app/chamados/services/competencia_trancada.py:246` · `app/chamados/tests/test_a27_recusa_com_dono.py:785` · `app/chamados/tests/test_a27_recusa_com_dono.py:827` · `app/chamados/services/disputa_emissao.py:1416` · `app/chamados/services/disputa_emissao.py:1563` · `app/ponto/services/fechamento.py:1732` |
| **2. Mutantes ausentes** | **Aberto.** `app/mutantes_38/` está ausente na cópia. O anexo registra falhas para os 20 mutantes, mas o requisito é entregar os arquivos reaplicáveis. A lacuna de entrega vem da c37 e persiste na c38. É um bloqueio de entrega, sem produtor em runtime e sem efeito direto em dinheiro, exportada ou dado de produção. `x_brief_c38.md:34` · `x_red_c38.txt:2` |

**A conversa continua com dono.** A resposta sem validação continua viva no Fio e na mesa da supervisão. Gestores com acesso veem o chamado, o colaborador vê o próprio atendimento e a ação cabe à supervisão e ao gestor geral, conforme a regra do departamento. Para a âncora, o catálogo classifica o limbo como cadastro, atendido pela supervisão. A lista `respostas_sem_veredito` continua incluindo a conversa e segurando o fecho. `app/chamados/utils.py:24` · `app/chamados/utils.py:68` · `app/chamados/catalogo/modulos.py:131` · `app/templates/chamados/partials/modal_fio.html:125` · `app/chamados/models.py:2073` · `app/chamados/tests/test_a27_recusa_com_dono.py:823`

## 2. Guarda da tranca

Com colisão reconhecida, **uma irmã pronta** e os demais requisitos do fecho satisfeitos, vale a matriz abaixo. O inventário exige validação, ausência de materialização e uma das faces de resposta. `app/chamados/services/materializacao.py:2383` · `app/chamados/services/materializacao.py:2393` · `app/chamados/services/materializacao.py:2410` · `app/chamados/models.py:2273`

| `conversa` | `data_evento` nula | Dentro da janela | Fora da janela |
|---|---|---|---|
| Sim | Fica | Fica | Fica |
| Não | Fica | Fecha | Fica |

A regra da tabela é o `exclude(conversa=False, data_evento__range=...)`. Com **zero** prontas elegíveis, a guarda libera. Com **duas ou mais**, basta sobrar uma pela matriz. Sem colisão reconhecida, libera. Se há **uma única colisão**, exclui o PK da própria recusada. Se há **duas ou mais colisões**, essa exclusão deixa de operar e uma recusada ainda pronta pode segurar a outra. No fecho automático comum, a guarda recebe a chamada sem janela e qualquer pronta remanescente segura a disputa. `app/chamados/services/materializacao.py:2413` · `app/chamados/services/materializacao.py:2421` · `app/chamados/models.py:2277`

**Para nulo, o SQL esperado e o Python concordam.** O teste Django exige a forma `NOT (NOT conversa AND data_evento BETWEEN ini AND fim AND data_evento IS NOT NULL)`. O `IS NOT NULL` conserva a linha nula, como faz o dublê. O teste Django verifica a forma do SQL num cenário com dia preenchido. O caso de linha nula roda em memória. SQL efetivamente emitido nesta verificação [nao verificado]. `app/chamados/models.py:2955` · `app/chamados/tests/test_a27_recusa_com_dono.py:727` · `app/chamados/tests/test_saida_noturna_c35_sem_banco.py:21` · `app/chamados/tests/test_saida_noturna_c35_sem_banco.py:157`

## 3–4. Fecho posterior, repetição e chamadores

- **O evento que libera é a saída da última irmã elegível do inventário.** O POST `Regularizar` chama o lote real. Se a irmã é materializada, a cauda volta a tentar o fecho. Um `save` da pergunta também pode enfileirar o beco após o commit. O teste de 26/11 exige disputa aberta até o POST, entrada no instante declarado e disputa fechada depois. Se uma irmã continuar pronta e o plantio continuar barrado, a espera pode ser indefinida. Decisão explícita do admin e desligamento têm portas próprias. Caso permanentemente preso em produção [nao verificado]. `app/chamados/services/fio.py:941` · `app/chamados/services/materializacao.py:2530` · `app/chamados/signals.py:242` · `app/chamados/models.py:2277` · `app/chamados/models.py:2364` · `app/ponto/janelas.py:100` · `app/chamados/tests/test_a27_recusa_com_dono.py:740`
- **Na segunda passada estável, a Pauta viva conserva o PK.** Se a Pauta sair de `vivas()` enquanto a resposta datada segue pendente, outro `--apply` pode criar nova Pauta. A busca pela viva já existia na base, e a c37 passou a alcançá-la com zero encerramentos. O gancho da tranca só é chamado ao trancar ou retrancar. O beco pode repetir a leitura sob trava, mas retorna antes do ato enquanto a irmã segura. A recusa só volta a anotar ocorrência se o motivo mudar ou se o carimbo passar a ser aceito. `app/chamados/services/competencia_trancada.py:257` · `app/chamados/tests/test_a27_recusa_com_dono.py:914` · `app/ponto/services/fechamento.py:1716` · `app/chamados/services/becos.py:63` · `app/chamados/services/materializacao.py:1937`
- **Mesma guarda, fórmula de janela e empresa autorizada.** `medir` usa `janela_fechamento` da empresa pedida e omite a disputa barrada. `encerrar` mede de novo, entrega `(empresa_id, mes, ano)` à porta e soma `aplicadas` só quando o fecho retorna verdadeiro. `fechar` relê o dono sob trava, confere empresa e tranca, recalcula a janela e devolve `False` com `RECUSA_IRMA_PRONTA` antes da escrita. Uma edição do corte entre as leituras pode mudar os limites. O CLI publica o recibo, o gancho dimensiona o processo por `acoes` e `medir_frota` consome a mesma medição. `app/chamados/services/competencia_trancada.py:101` · `app/chamados/services/competencia_trancada.py:186` · `app/chamados/services/competencia_trancada.py:237` · `app/chamados/services/competencia_trancada.py:315` · `app/chamados/services/competencia_trancada.py:360` · `app/chamados/models.py:2191` · `app/chamados/models.py:2261` · `app/chamados/models.py:2283` · `app/colaboradores/views.py:549` · `app/chamados/management/commands/encerrar_por_competencia_trancada.py:41`
- **Demais portas.** Beco classifica como `AGUARDA_REGULARIZACAO` e reconfere sob trava. A cauda granular, o S128 e o comando de fato contam apenas fecho efetivo. O upload só grava a ocorrência de auto-fecho quando a porta fecha. Os dois recibos herdados que ignoram essa distinção estão na fila abaixo. `app/chamados/services/becos.py:37` · `app/chamados/services/becos.py:63` · `app/chamados/services/materializacao.py:2318` · `app/chamados/services/disputa_emissao.py:2312` · `app/chamados/management/commands/encerrar_perguntas_com_fato.py:89` · `app/api/foto_recebida.py:126`

## 5. Campos, escritores e leitores

| Campos | Significado, escritor e leitor |
|---|---|
| `conversa`, `data_evento`, `contexto_json.data_turno`, `data_conferida_em/por` | `abrir` grava **dia do turno**, `abrir_conversa` grava **dia civil do pedido**, e `gravar_dia_do_fato` faz a atribuição. O juiz retorna `None` para conversa e `medir` usa a coluna bruta para o recorte e o juiz para a classificação. `data_do_fato_de` compara o dia datado com o do chamado. A validação humana grava **instante e autor** da conferência, que a guarda `DATA_EM_DISPUTA` lê. `app/chamados/models.py:3323` · `app/chamados/models.py:3341` · `app/chamados/services/fio.py:85` · `app/chamados/services/fio.py:1067` · `app/chamados/juizes.py:351` · `app/chamados/services/competencia_trancada.py:121` · `app/chamados/services/validacao.py:1111` · `app/chamados/services/materializacao.py:174` |
| `pergunta`, `motivo`, `origem_marco`, `tipo_resposta`, `celula`, DNA e ata | A emissão dá a identidade e o texto. O nascimento ajusta o texto ao **dia civil da ponta prevista**. API e Fio exibem o texto gravado. O leitor usa geometria do DNA para datar a ponta e a ata para provar lastro. A origem `batida_sem_par` conserva a leitura de lastro própria. `app/chamados/services/disputa_emissao.py:892` · `app/chamados/models.py:3558` · `app/ponto/management/commands/gerar_celulas.py:73` · `app/ponto/portas/celula.py:1203` · `app/chamados/juizes.py:1062` · `app/chamados/juizes.py:1110` · `app/api/views.py:1138` · `app/templates/chamados/partials/modal_fio.html:163` |
| `timestamp`, `tipo`, `data_turno`, `pergunta_origem` | O plantador de hora passa **instante** e **dia do turno** separadamente. O registrador persiste batida e vínculo de origem, encaminha o dia ao evento, e T1 lê a pertença. Para âncora, o registrador recebe o **instante declarado** na resposta. `app/chamados/services/materializacao.py:1702` · `app/chamados/services/materializacao.py:1757` · `app/chamados/services/materializacao.py:1818` · `app/ponto/registro_batida.py:221` · `app/ponto/turnos.py:3079` |
| Resposta, validação, materialização, via, recusa e lavra | O núcleo grava texto e **instante** da resposta. Validação e materialização gravam instantes, autores e atos. `_carimbar_recusa` grava `recusa_motivo` e ocorrência no destino. A lavra grava veredito, `julgado_em` como **instante** e `janela_expira_em` como **dia**. A guarda lê PK, via, motivo e prontidão. C6, o POST de reabertura e o Vigia leem as projeções. `app/chamados/services/disputa_emissao.py:1563` · `app/chamados/services/validacao.py:164` · `app/chamados/models.py:3783` · `app/chamados/services/materializacao.py:1942` · `app/chamados/services/materializacao.py:2410` · `app/chamados/veredito_lavrado.py:283` · `app/chamados/juizes.py:1615` · `app/chamados/services/disputa_emissao.py:1730` · `app/chamados/services/vigia_fio.py:871` |
| Empresa, corte, tranca, fecho e Pauta | Cadastro grava o corte. `trancar_periodo` identifica a tranca por empresa, mês e ano. `fechar` grava instante, autor, motivo e resolução. O Fio lê `fechada_em` para achar a aberta. `recusa_do_fechamento` fica em memória. `medir` produz listas e `acoes`, `encerrar` conta `aplicadas` e `pautas.services.escrever` grava âncora, destinatário, autor, texto e trilha. `app/colaboradores/views.py:549` · `app/ponto/services/fechamento.py:1713` · `app/chamados/models.py:2285` · `app/chamados/models.py:2334` · `app/chamados/services/fio.py:137` · `app/chamados/services/competencia_trancada.py:189` · `app/chamados/services/competencia_trancada.py:245` · `app/pautas/services.py:203` |

## 6–8. Escopo, folha e provas

- **Escopo.** O delta de produção c38 move a chamada direta ao juiz e reaproveita seu retorno. Zero `except` novo, fallback novo, segundo juiz ou derivação paralela do dia nesse delta. No acumulado, a geometria do texto reutiliza `papel_da_ponta`, o D2 reutiliza a lâmpada, e o savepoint da recusa com restauração em memória sustenta o rollback. A lavra estrita propaga pelo `except` existente. O novo `getattr` de `batida_id` trata dois retornos reais do registrador, a recusa textual de competência e o objeto de colisão. `app/chamados/services/competencia_trancada.py:134` · `app/chamados/services/competencia_trancada.py:157` · `app/chamados/juizes.py:1110` · `app/chamados/services/materializacao.py:1746` · `app/chamados/services/materializacao.py:1916` · `app/chamados/veredito_lavrado.py:276` · `app/ponto/registro_batida.py:158` · `app/ponto/registro_batida.py:205`
- **Folha.** A mudança c38 afeta o censo e o conteúdo de novas Pautas `[TRANCA]`. No acumulado existe caminho para mudar números: irmã preservada → `Regularizar` → batida → recálculo da competência do fato → `FechamentoMensal` → próxima geração do TXT. O fecho também pode retomar regularizações externas. O mensal pode recalcular uma exportada quando autorizado pela guarda vigente, com trilha e preservação do TXT anterior. No passivo, a regeneração em exportada depende de plantio efetivo. Número, rubrica, TXT ou exportada concretamente alterados, zero do Vigia e desfechos de col999 e #56641 em produção [nao verificado]. `app/chamados/services/competencia_trancada.py:246` · `app/chamados/services/fio.py:941` · `app/ponto/registro_batida.py:228` · `app/ponto/services/fechamento.py:2188` · `app/ponto/services/fechamento.py:1385` · `app/folha/export.py:825` · `app/chamados/signals.py:127` · `app/ponto/services/fechamento.py:673` · `app/chamados/services/passivo_validado.py:528` · `app/docs/PROMPTS.md:2161`
- **Mutantes.** Rodei **25 testes em memória**, todos verdes. Recriei em memória as regras descritas para M17–M20. Cada uma causou duas falhas de asserção. M17, M19 e M20 caem em `test_RED_conversa_respondida_fica_fora_do_encaminhamento`. M18 cai em `test_RED_conversa_pronta_com_dia_civil_posterior_segue_segurando_a_disputa`. O anexo registra 744 testes verdes e os 20 mutantes falhando. A reaplicação dos arquivos exatos e a execução Django nesta cópia ficam [nao verificado]. `app/chamados/tests/test_saida_noturna_c35_sem_banco.py:229` · `app/chamados/tests/test_saida_noturna_c35_sem_banco.py:251` · `app/chamados/tests/test_cef_c1_sem_banco.py:298` · `app/chamados/tests/test_carimbo_colisao_d2_sem_banco.py:107` · `app/ponto/tests/test_atela_pergunta_sem_par.py:584` · `x_red_c38.txt:1`
- **Sobrevivente adicional.** Trocar `len(colisoes) == 1` por `if colisoes`, excluindo sempre todos os PKs recusados, passa os **sete testes em memória da tranca**. Com duas recusadas prontas sem terminal, uma dentro e outra fora da janela, o original deu `([], False)` em `medir`/`fechar`. O mutante deu `([21], True)`. O dublê fixa uma única colisão nos testes existentes. A lacuna vem da base da volta c38. O lote e o passivo são produtores de recusa sem terminal com validação preservada. O mutante retiraria a disputa do Regularizar pelo fecho, sem escrita financeira direta pela guarda. Cobertura dessa combinação na suíte Django [nao verificado]. `app/chamados/services/materializacao.py:2413` · `app/chamados/tests/test_saida_noturna_c35_sem_banco.py:65` · `app/chamados/tests/test_a27_recusa_com_dono.py:423` · `app/chamados/services/fio.py:121`
- **Prova da base e dublês.** No acumulado, BUG-PAR conserva a colisão e o rollback da irmã, mas injeta `True` na lâmpada. Assim, deixou de provar o terminal pela leitura real naquele cenário. A Central semeia o terminal via `update` e prova a leitura do legado. O A27 cobre separadamente a lâmpada real com `False`, `None` e `True`. O R3 usa a validação real, simula o primeiro adiamento do plantio e usa o POST real no plantio final. R1 prova vitalidade e resposta pendente pelo modelo, e a autorização da mesa é conferida pelo código. `app/chamados/tests/test_bug_par_projetado.py:297` · `app/chamados/tests/test_bug_par_projetado.py:954` · `app/chamados/tests/test_a27_recusa_com_dono.py:355` · `app/chamados/tests/test_a27_recusa_com_dono.py:709` · `app/chamados/tests/test_a27_recusa_com_dono.py:746` · `app/chamados/tests/test_a27_recusa_com_dono.py:823`

## FILA

| Item | Origem, porta de produção e efeito direto |
|---|---|
| **Pauta viva antiga** | A reutilização sem atualizar o texto vem da base. Se a c37 chegou a gravar uma Pauta com conversa, a c38 pode reutilizá-la quando houver datada pendente, e o texto antigo continua visível ao DP. Ato e `--apply` alcançam o escritor. O efeito é texto de Pauta desatualizado, sem escrita direta em dinheiro ou exportada. Existência desse estoque [nao verificado]. `app/chamados/services/competencia_trancada.py:246` · `app/chamados/services/competencia_trancada.py:257` · `app/chamados/services/competencia_trancada.py:315` |
| **Recibos de foto e `remover_motivo`** | A base já contava foto tratada como `disputas_fechadas` e ignorava o booleano no `remover_motivo`. A guarda do acumulado torna outra recusa alcançável. Há dois endpoints de foto e signals de escala e colaboradores. Efeito direto: o recibo pode dizer fechada com a disputa aberta. `remover_motivo` já gravou motivos e contexto nesse ponto. Dinheiro errado, exportada alterada ou corrupção silenciosa por esses recibos [nao verificado]. `app/api/foto_recebida.py:119` · `app/api/views.py:853` · `app/api/views_core.py:832` · `app/chamados/models.py:2509` · `app/chamados/models.py:2518` · `app/escala/signals.py:174` · `app/colaboradores/signals.py:77` |
| **Duas recusadas sem terminal** | O estado nasce no acumulado anterior à c38 e já estava na fila contratual da volta. Lote e passivo podem manter ambas prontas. Enquanto ambas continuarem recusando, a guarda pode manter a disputa aberta a cada tentativa. A guarda só lê. Dinheiro errado, exportada alterada e corrupção silenciosa nesse caso [nao verificado]. `app/chamados/services/materializacao.py:2417` · `app/chamados/services/passivo_validado.py:617` · `app/chamados/tests/test_a27_recusa_com_dono.py:423` · `x_laudo_c37.md:58` |
| **Coluna bruta e acervo** | Os leitores herdados incluem validação, fecho do chamado, lavra, passivo, reabertura histórica da tranca e o contador antigo por dono. A validação pode agendar recálculo pelo **dia do pedido**, enquanto o plantio usa o **instante declarado**. O Vigia novo mede o terminal legado sem lastro, e o POST corrige com trilha a parte elegível. A existência de conversa com carimbo histórico de tranca, o efeito financeiro e o saneamento do acervo fechado ou trancado ficam [nao verificado]. `app/chamados/services/validacao.py:829` · `app/chamados/models.py:391` · `app/chamados/models.py:417` · `app/chamados/veredito_lavrado.py:286` · `app/chamados/services/passivo_validado.py:620` · `app/chamados/services/competencia_trancada.py:290` · `app/chamados/services/vigia_fio.py:833` · `app/chamados/services/vigia_fio.py:871` · `app/chamados/juizes.py:1997` · `app/chamados/services/disputa_emissao.py:1730` |

## 12/12 21:02 · sessao 9f039839c357 · EMENDA-V3-1212-2015 · verificador · origem=Code

RESUMO: verde | proximo: colher as provas do rito pétreo e da próxima volta das seis obras | onde: CLAUDE.md:301 [nao verificado]

**0. Os três bloqueios da e1 estão fechados pelo texto gravado.** [x_laudo_e1.md:1]

| Bloqueio da e1 | Cura gravada |
|---|---|
| Achado fora do escopo podia sumir | A sessão confere **todo** achado recebido, inclusive fora de 5(e), e registra classe, motivo, destino e evidência. O saldo fora do marco segue ao ESMERIL. `.claude/skills/cura-e-selos/SKILL.md:42–46` · `CLAUDE.md:168` |
| Fila podia inflar o B3 | A sessão registra um veredito por **chamada**. `procedente` exige `N > 0` confirmado. Só fila ou improcedência dá `descartado`. O código valida o identificador e o hash da resposta e conta as chamadas cujo último veredito é `procedente`. `.claude/skills/cura-e-selos/SKILL.md:47–48` · `bin/disjuntor.py:1563–1566` · `bin/disjuntor.py:1586–1594` · `bin/disjuntor.py:1694–1696` |
| Pré-verificação limpa com inteira pendente ficava sem saída | Com `N=M=0` e nenhum portão reprovado, a saída é `verde \| fila 0`. A inteira pendente vai em `proximo:` e continua exigida antes do opus final e do pouso. `.claude/skills/codex-e-agentes/SKILL.md:61–67` · `.claude/skills/suite-e-pistas/SKILL.md:20–25` · `.claude/skills/cura-e-selos/SKILL.md:50–51` · `CLAUDE.md:172` |

**1. Gravado contra o texto conferido.** Os sete arquivos da cópia batem com os hashes de destino de `x_diff.patch`. O texto de e2 incorpora literalmente T1, T2 e T3. `x_diff.patch` · `x_texto_e2.md:3–14`

| Item | Comparação |
|---|---|
| (a) PRINCÍPIO 7b | Igual ao conferido. `CLAUDE.md:158–170` |
| (b) CODEX 5(b) | T1 amplia a triagem a todo achado e exige destino. T2 acrescenta o registro por chamada. O restante do bloco confere. `.claude/skills/cura-e-selos/SKILL.md:42–50` |
| (c) Verificador | As duas substituições conferem. Dinheiro remete aos itens 1 e 2, e a triagem fica no corpo do handback. `.claude/agents/verificador.md:17–26` |
| (d) RESUMO | T3 troca a condição do verde e manda nomear o portão pendente em `proximo:`. Os outros formatos e a colheita conferem. `.claude/skills/codex-e-agentes/SKILL.md:61–71` |
| (e) Lápide e selo | O item (1) histórico e o literal retirado da 7b estão na Lápide 73. O ID entrou no `.ref`. Em memória, os 879 hashes bateram com o composto de `CLAUDE.md` e das 16 skills. Retirar `Duvida bloqueia.` deixou um hash sem par. `app/docs/LAPIDES.md:817–824` · `bin/tests/claude_md_regras.ref:59` · `bin/tests/claude_md_linhas.ref:769` · `bin/tests/test_claude_md_regras_preservadas.sh:93–97` · `bin/tests/test_claude_md_regras_preservadas.sh:116–128` |

**2. Corte, PROIBIDOS e PRONTO.** O texto cumpre o corte e preserva DINHEIRO 1, exportada, inteira verde e B3. O diff deixa `bin/mao_unica.py` e `bin/disjuntor.py` intactos. O juiz devolveu mão dupla por caminho para os sete arquivos. O rito pétreo exige opus final e `APROVA-DIFF` de todo modo, e os `.ref` em `bin/` acionam a cobrança do recibo antes da decisão do B3 por caminho. `x_corte.txt:1` · `CLAUDE.md:158–174` · `CLAUDE.md:301` · `.claude/skills/dinheiro-e-exportacao/SKILL.md:20–39` · `bin/mao_unica.py:220–237` · `bin/disjuntor.py:2378–2390` · `bin/disjuntor.py:2460`

O **PRONTO textual** está na cópia. A conferência anterior à construção pelo wrapper, a autoria pelo opus, o vínculo com o hash informado, a execução do selo de host, o opus final independente, o recibo, o pouso próprio e a aplicação em INTERVALO, DIA, SAÍDA, FOLHA, PAR e HOOK-STOP-9G estão **[nao verificado]**. O texto conferido situa a aplicação na primeira volta nova após o pouso da emenda. A cópia registra que a HOOK v13 já tinha sido colhida e disparado o LAÇO. `x_corte.txt:1` · `CLAUDE.md:297–305` · `app/docs/RELATO.md:3688` · `.claude/skills/raias-e-pouso/SKILL.md:46–49`

**3. Compatibilidade e leitores.** Zero contradições bloqueantes no conjunto das skills e no `CLAUDE.md`. A prova por porta de produção ou dado real vale para a triagem da LEI-AKITA 6. RED, bateria obrigatória, vermelho de contrato em 20/20, PARADA 2–4 e LAÇO conservam seus gatilhos. A autoria pelo opus nesta obra vem do corte específico. `x_corte.txt:1` · `CLAUDE.md:22–25` · `CLAUDE.md:162–172` · `CLAUDE.md:189–218` · `.claude/skills/estrutural/SKILL.md:13` · `.claude/skills/cura-e-selos/SKILL.md:49–57` · `.claude/skills/paradas-e-avais/SKILL.md:20–34`

Os leitores continuam compatíveis. A colheita em um Bash usa o rc e a primeira linha, mantém `onde:` para o LAÇO e abre o corpo nas condições escritas. A conferência de aval conserva `verde|vermelho`, e o escritor exige a chamada real para gravar verde. O B3 lê `APROVADO` ou `REPROVADO` na primeira linha do handback e busca o selo no corpo. `.claude/skills/codex-e-agentes/SKILL.md:61–71` · `.claude/skills/relato-e-pendentes/SKILL.md:28–38` · `CLAUDE.md:212–218` · `bin/disjuntor.py:3595–3606` · `bin/disjuntor.py:688–712` · `bin/disjuntor.py:772–788`

**4. Regras vivas perdidas.** Nenhuma encontrada no diff. A regra substituída está na Lápide 73. Permanecem o motivo do improcedente, a lista quando não há opus, o reexame da fila pelo opus e a saída restrita aos itens com problema. `app/docs/LAPIDES.md:817–824` · `.claude/skills/cura-e-selos/SKILL.md:42–48` · `.claude/agents/verificador.md:19–23`

**5. Decisão de um achado.** Sim. Primeiro se verificam os bloqueios. Dinheiro errado, competência exportada, corrupção ou mistura silenciosa, falta de volta, regressão criada pela volta, bug provado no caminho, entrega obrigatória ou PRONTO faltante e dúvida bloqueiam. Reprodução só em memória com ausência de produtor demonstrada segue para o saldo se nenhum outro critério bloquear. Órfão deixado pela volta sai no mesmo commit. Fora do marco vai ao ESMERIL. CADASTRO e BATIDA vão ao admin. Só saldo elegível de ESTRUTURA vira fatia da mesma obra, com `fatia k/N` fora da identidade. `CLAUDE.md:162–170` · `.claude/agents/verificador.md:19–20` · `.claude/skills/cura-e-selos/SKILL.md:23–25` · `.claude/skills/cura-e-selos/SKILL.md:42–50`

## 12/12 21:01 · sessao 7d573c4c7fa2 · LASTRO-FAIXA-SEM-DEFAULT · leitura · origem=Code

RESUMO: bloqueia 3 | proximo: rodar a sonda e fechar as faixas pendentes | onde: app/ponto/precedencia.py:79

## 1. O que já faz

- **A2 já julga e publica.** `fatos_do_dia` delega ao juiz do período, que escolhe a faixa e o código. O cartório traduz a resposta para a ata e `carimbar_precedencia` grava pela porta da célula. Na cópia, o mapa tem nove códigos, `faixa_de` ainda devolve `atestado` por default e o vigia tem contadores de tipo fora do catálogo e de divergência de efeito ou bloqueio. Falta o contador específico `tipos_ativos_sem_faixa`. O relato que o dá por conferido refere-se à candidata c11. `app/ponto/precedencia.py:52–79,242–256,379–416` · `app/ponto/services/cartorio.py:2372–2394` · `app/ponto/portas/celula.py:1398–1410` · `app/ponto/services/vigia_ausencia.py:142–223` · `app/docs/RELATO-ARQUIVO.md:46643`
- **Mapa, recusa e contador podem ser construídos sem o acessor da ata.** A faixa vem de `Ausencia.tipo`, a previsão atual vem de `CelulaDia.trabalha` ou do vínculo do dia, e o contador pode comparar `TipoAusencia.ativo` com o mapa. A dependência escrita cabe na parte que muda a leitura e a escrita de órfãs. Na cópia, `ata_do_dia` ainda grava strings em `orfas`, o cartório ainda tem leituras cruas e `sobras_da_ata` ainda aceita a hora legada. O backlog registra TIPO-NA-FONTE como pousada em `4533b5ae6`. A presença desse commit na ancestralidade do hash fornecido é **[nao verificado]**, pois a cópia não tem metadados Git. `app/ponto/precedencia.py:273–279,345–381` · `app/ponto/models.py:580–611` · `app/ponto/services/cartorio.py:763–780,1227,1665` · `app/escala/services/leitor_celula.py:242–269` · `app/docs/PROMPTS.md:2183` · `app/docs/BACKLOG.md:2105,2243`
- **O verde de chamado já está declarado na cópia.** O aval de 07/12 levantou a condição antiga de LASTRO para essa célula porque as duas listas do contrato estavam vazias. O vermelho restante é `turno/marcos × um juiz por pergunta`. Nenhum dos dois estados comprova a entrega do mapa. `app/core/contratos_estruturais.py:225–232,265–275` · `app/docs/PROMPTS.md:3627` · `app/ponto/precedencia.py:76–79`
- **A medida é de resposta do dia.** São 91 dias de 41 colaboradores. Em 77, o ensaio muda a resposta de `folga` lançada como ausência. Em 14, retira `falta` da disputa onde a previsão é `False`. O cruzamento da 8792 deu zero candidatos pelo critério da sonda. Desconto efetivo, demais rubricas e efeitos de retenção **[nao verificado]**. `x_medida_b.txt:137–157` · `x_decide_b.md:5–22`

## 2. Catálogo e faixa

O seed cria **17 códigos** ativos na ausência de registro anterior. As migrations de fim e de atestado por horas mudam duração e entrada de minutos. O cadastro é comum ao esquema, com código único, efeito e flag de ativo. A UI pode criar outros códigos. A sonda repete o catálogo por empresa e mede a incidência de cada código nos seus colaboradores. Ativação atual e identidade dos aliases `tipo18`, `tipo19`, `tipo21`, `tipo22`, `tipo23` e `tipo26` **[nao verificado]**. `app/ponto/migrations/0052_seed_tipoausencia.py:8–37` · `app/ponto/migrations/0062_fim_dos_17_tipos.py:23–58` · `app/ponto/migrations/0063_atestado_aceita_horas.py:18–24` · `app/ponto/models.py:565–617` · `app/ponto/views_tipos_ausencia.py:57–95` · `x_medida_b.txt:18–26,39–57,77–79,113–115`

| Códigos do seed | Faixa e fundamento |
|---|---|
| `ferias` | `ferias`, explícita no mapa. `app/ponto/precedencia.py:45–54` |
| `afastamento_inss`, `suspensao`, `licenca_maternidade`, `licenca_paternidade` | `afastamento`, explícita para os quatro. `app/ponto/precedencia.py:54–57` |
| `atestado`, `atestado_inss` | `atestado`, explícita para os dois. `app/ponto/precedencia.py:58–59` |
| `folga_compensatoria`, `feriado_folga` | `folga`, explícita. O comentário trata o lançamento como a própria folga. `app/ponto/precedencia.py:60–63` |
| `falta`, `abono`, `atraso`, `saida_antecipada`, `declaracao`, `treinamento`, `aviso_home_office` | `atestado` explícita a construir pela regra A2 dos fatos humanos sem faixa própria. `falta` e `abono` estão nomeados no comentário. Para os demais, o seed identifica o fato humano, e a cobertura parcial continua decidida pelo intervalo e pelos minutos. `app/ponto/precedencia.py:48–51` · `app/ponto/catalogo/ausencias.py:86–104` · `app/ponto/turnos.py:2682–2699` |
| `licenca_luto` | Candidatas `atestado`, pela regra geral de A2 e pelo comportamento atual, e `afastamento`, por analogia com as licenças já mapeadas e pela proposta c3. O seed decide abono e duração. A proposta c3 registra a classificação como contestável. Faixa aprovada **[nao verificado]**. `app/ponto/precedencia.py:48–59,76–79` · `app/ponto/catalogo/ausencias.py:97–99` · `app/docs/RELATO-ARQUIVO.md:46702` |

| Códigos adicionais encontrados | Faixa e fundamento |
|---|---|
| `folga`, `folga_abonada` | `folga`. Para `folga`, valem a semântica escrita de folga lançada, o caso 5356 e o ensaio B. Para `folga_abonada`, o censo c3 identifica a mesma natureza. O abono continua sendo efeito de folha. Ativação atual **[nao verificado]**. `app/ponto/precedencia.py:60–63` · `app/docs/BACKLOG.md:2104,2243` · `app/docs/RELATO-ARQUIVO.md:46691,46702` · `x_decide_b.md:5–14` |
| `abon_hr`, `atestado_medico`, `atestado_acompanhante` | `atestado` para o legado reconhecido. A2 nomeia `abon_hr`, e o corte o liga a `abono` e `atestado_medico` a `atestado`. A API traduz `atestado_acompanhante` para `declaracao` na entrada. A existência de linhas históricas com esse último código bruto **[nao verificado]**. `app/ponto/precedencia.py:48–51` · `app/docs/TICKETS.md:354` · `app/api/views.py:1723–1728` |
| `obito`, `outros` | `atestado` pela regra de fato humano, com `obito` nomeado no comentário e `outros` incluído na leitura c3. O corte A0 registra ambos como entradas de catálogo. Para novas entradas `obito`, a API traduz para `licenca_luto`. Se o luto mudar de faixa, falta decidir a equivalência com o histórico bruto. `app/ponto/precedencia.py:48–51` · `app/docs/TICKETS.md:354,526` · `app/api/views.py:1723–1728` · `app/docs/RELATO-ARQUIVO.md:46702` |
| `troca_de_plantao` | Candidata `folga` para o dia **cedido e confirmado**. O corte distingue o lado assumido, que é jornada normal, e define a linha de ausência como pedido. O c3 sugere `folga` para o código. A2 hoje admite todo status não rejeitado na disputa, então o código sozinho não responde se houve confirmação nem qual foi o lado. `app/docs/CORTES.md:338` · `app/docs/TICKETS.md:526` · `app/docs/RELATO-ARQUIVO.md:46702` · `app/ponto/portas/celula.py:790–828` · `app/ponto/precedencia.py:273–279` |
| `declaracao_de_acompanhante`, `declaracao_acompanhante_sem_ab`, `reciclagem`, `desligamento`, `reducao_de_7_dias_do_aviso` | Candidata `atestado` no c3. A migration 0070 menciona o primeiro código por causa da largura. O campo `medico`, o efeito financeiro e o nome do cadastro não decidem o que vence na A2. Para códigos personalizados, a regra geral só resolve depois de identificar o fato que o código representa. A lista ativa e a confirmação dessa semântica **[nao verificado]**. `app/ponto/migrations/0070_alter_ausencia_tipo.py:1–7` · `app/ponto/models.py:574–611` · `app/ponto/precedencia.py:48–63` · `app/docs/RELATO-ARQUIVO.md:46702` |
| Eventuais códigos adicionais da sonda | Faixa **[nao verificado]**. `tipoNN` no anexo é apelido de PK. O efeito, os concorrentes e a vitória sob o default dão pistas, sem decidir a faixa. `app/ponto/models.py:580–611` · `app/ponto/precedencia.py:76–79` · `x_medida_b.txt:22–26,39–48,77–79,113–115` |

## 3. `falta` quando a previsão é `False`

**Para a resposta do dia, o dono é `app/ponto/precedencia.py::fatos_do_periodo`.** Depois de apurar `previsto`, retire `falta` dos candidatos efetivos daquele dia quando `previsto is False`, antes de ordenar `presentes`. Em `True`, a falta continua concorrendo. Em `None`, conserva-se a resposta atual de previsão desconhecida. A linha aprovada permanece como decisão administrativa, e `veto_de_lancamento` já recusa o novo lançamento humano no `False` explícito. A grade já conserva a folga nesse caso. `app/docs/LEIS.md:123` · `app/docs/TICKETS.md:175` · `app/ponto/precedencia.py:345–408,519–545` · `app/escala/utils.py:1327–1340`

**Para minutos de folha, a origem é `app/folha/export.py::minutos_de_falta_por_dia`.** Hoje ela usa ausências aprovadas e o rateio da linha sem ler jornada. O fechamento usa o mesmo mapa para `horas_falta` e `DiaPago`. Uma correção financeira da L-089 deve entrar nessa origem consumindo a previsão existente, com prova própria do rateio, do mensal e do TXT. Férias têm outro leitor de saldo. A sonda atual mostra seis positivos em dia hoje sem jornada. A jornada desses seis na lavra e a causa do sétimo **[nao verificado]**. `app/folha/export.py:71–143,169–185` · `app/ponto/services/fechamento.py:1132–1138,1424–1437` · `app/ponto/services/dia_pago.py:305–323` · `app/ferias/models.py:144–150` · `app/docs/LEIS.md:185` · `x_decide_b.md:24–32`

## 4. Censo da faixa

O censo abaixo inclui acessos diretos de produção ao mapa, à função e à faixa vencedora, além da passagem da faixa pela ata. A função `fatos_do_dia` é a fachada de um dia. Férias, calendário, espelho, `faltas_de_hoje`, `deslogados` e `sem_furo` recebem o resultado por outros campos ou derivados. `app/ponto/precedencia.py:242–256` · `app/ferias/situacao.py:92–99` · `app/colaboradores/services/calendario.py:648–654,839–845` · `app/ponto/services/espelho.py:305–322,650–651` · `app/ponto/services/faltas_de_hoje.py:61` · `app/ponto/services/deslogados.py:166` · `app/folha/services/sem_furo.py:28–32`

leitores:

- `app/ponto/precedencia.py::faixa_de` — lê o mapa. `app/ponto/precedencia.py:76–79`
- `app/ponto/precedencia.py::_nome_do_tipo` — chama `faixa_de` no último recurso da mensagem. `app/ponto/precedencia.py:96–103`
- `app/ponto/precedencia.py::fatos_do_periodo` — chama `faixa_de` por ausência e usa a faixa para ordenar. `app/ponto/precedencia.py:379–405`
- `app/ponto/precedencia.py::veto_de_lancamento` — chama `faixa_de` na travessia da folga e no texto da recusa. `app/ponto/precedencia.py:496–518`
- `app/ponto/precedencia.py::folga_humana_ou_feriado` — lê a faixa para o status de lavra. `app/ponto/precedencia.py:178–191` · `app/ponto/status_dia.py:166–181`
- `app/ponto/precedencia.py::texto_da_supressao` — lê a faixa para o texto. `app/ponto/precedencia.py:419–427`
- `app/ponto/status_dia.py::status_dos_dias_lavrados` — lê a faixa no ramo da natureza atual. `app/ponto/status_dia.py:296–319`
- `app/ponto/services/dia_do_colab.py::_veredito_do_dia` — lê a faixa para a explicação da divergência com a célula. `app/ponto/services/dia_do_colab.py:116–142`
- `app/ponto/services/abriu_nao_bateu.py::com_nomes` — exige `trabalho` quando filtra por previsão. `app/ponto/services/abriu_nao_bateu.py:94–123`
- `app/ponto/management/commands/detectar_ausencias.py::Command._abrir_chamado` — usa `feriado` como veto específico de abertura. `app/ponto/management/commands/detectar_ausencias.py:574,616–623`
- `app/chamados/services/feriado_reavaliar.py::espurios` — lê `feriado` ou `folga`, depois de exigir previsão conhecida. `app/chamados/services/feriado_reavaliar.py:24–40`
- `app/escala/services/semana_do_posto.py::_fato_do_dia` — lê a faixa e hoje converte exceção em `trabalho`. `app/escala/services/semana_do_posto.py:168–179`
- `app/ponto/services/cartorio.py::aplicar_precedencia_na_celula` — lê a resposta e a entrega à porta. `app/ponto/services/cartorio.py:2384–2394`
- `app/ponto/portas/celula.py::carimbar_precedencia` — lê o objeto publicado inteiro para idempotência. `app/ponto/portas/celula.py:1398–1406`
- `app/ponto/portas/celula.py::lavrar_veredito` — lê o objeto publicado inteiro para preservá-lo no repasse da ata. `app/ponto/portas/celula.py:109,1203,1227–1235`

escritores:

- `app/ponto/precedencia.py::<módulo>` — declara `_FAIXA_DE_TIPO`. `app/ponto/precedencia.py:52–64`
- `app/ponto/precedencia.py::fatos_do_periodo` — publica `faixa` na resposta do juiz. `app/ponto/precedencia.py:379–416`
- `app/ponto/services/cartorio.py::aplicar_precedencia_na_celula` — monta o objeto a publicar. `app/ponto/services/cartorio.py:2384–2393`
- `app/ponto/portas/celula.py::carimbar_precedencia` — grava `ata['precedencia']`. `app/ponto/portas/celula.py:1398–1410`
- `app/ponto/portas/celula.py::lavrar_veredito` — preserva o objeto existente na escrita da ata. `app/ponto/portas/celula.py:1203,1227–1235`

**Cruzamento de arquivos.** O manifesto de **FIO-E0-V4-E4B c12** nomeia os dois sítios: `app/ponto/services/ausencia.py::fechar_chamado_da_ausencia` (S32) e `app/chamados/services/feriado_reavaliar.py::encerrar` (S10). Na cópia, ambos usam `transicionar_com_pauta`. Para LASTRO, os pontos de integração são `criar_ausencia`, na tradução da recusa da A2, e `espurios`, no consumo da faixa. O relato posterior registra o pouso de **E4B-SCA-25-COBRANCA-INDEVIDA**. O diff de uma raia ainda em voo contra este hash **[nao verificado]**. `app/docs/FIO-E0-V4-E4B-c12.txt:64,86` · `app/ponto/services/ausencia.py:521–527,832–848` · `app/chamados/services/feriado_reavaliar.py:24–60` · `app/docs/RELATO.md:688`

## 5. REDs e mutantes

| A regra vem primeiro | RED e mutante que tem de morrer |
|---|---|
| **5356.** A ausência `folga` contra jornada prevista publica código **e** faixa `folga`. Se concorrer feriado efetivo, publica `feriado`. | Fixar os dois campos na A2 e na ata. Fixar a admissão pelo filtro `espurios` com chamado elegível, previsão conhecida e premissa morta. Matar a volta de `folga → atestado`, a cura que troca só o rótulo e o leitor que troca o juiz atual pela ata antiga. O relato documenta o caso; o estado atual da linha **[nao verificado]**. `app/docs/BACKLOG.md:2104,2243` · `app/docs/RELATO-ARQUIVO.md:55213` · `app/ponto/precedencia.py:45–63,379–408` · `app/ponto/services/cartorio.py:2384–2393` · `app/ponto/tests/test_e4_1_cron_le_o_juiz_nao_a_lavra.py:91–109` |
| **Fantasma.** Código fora do mapa recebe `Tipo sem faixa: <codigo>`. Um tipo ativo fora do mapa acrescenta uma unidade ao contador, mesmo com zero lançamentos. | Exercitar código ativo desconhecido e código bruto legado sem cadastro; verificar diagnóstico na borda e que a próxima pessoa ou dia elegível segue. Matar default, recusa sem código, contador por lançamentos e captura que transforma recusa em `trabalho`. O `test_05` cria o tipo e a ausência diretamente pelo ORM. O corte MANHA-1211 pede prova pela porta, além do caso separado de legado já gravado. `app/docs/PROMPTS.md:2126,2136` · `app/docs/RELATO-ARQUIVO.md:46642,46650,46662` · `app/relatorios/tests/test_rotulo_ausencia_pdf.py:57–64` · `app/escala/services/semana_do_posto.py:168–179` |
| **Feriado só no pagamento.** Em plantão previsto, sozinho conserva `trabalho`; com `folga` lançada, a folga vence. Com feriado efetivo, o feriado entra na disputa. | Fixar `feriado_so_no_pagamento`, código, faixa e decisão do filtro no controle de trabalho. Matar a inclusão de todo feriado em `presentes` e a regra baseada só na flag `trabalha_em_feriado`. `app/ponto/precedencia.py:369–387` · `app/ponto/tests/test_a2_precedencia.py:304–326` · `x_decide_b.md:10–14` |
| **Falta em folga e em jornada.** Com `False`, a falta perde efeito naquele dia. Em jornada, a falta válida segue como `falta` na faixa `atestado`. `None` conserva o tratamento vigente. | Usar o mesmo lançamento aprovado em dias `False` e `True`, mais controle `None`. Fixar a resposta publicada, o D4 ao vivo e o filtro de revisão. Matar `if not previsto`, a exclusão global de `falta` e a cura só no veto de criação. `app/docs/LEIS.md:123` · `app/ponto/precedencia.py:357–408,529–543` · `app/ponto/status_dia.py:308–319` · `app/ponto/tests/test_o198_falta_em_dia_sem_jornada.py:100–150,218–226` |
| **Cobertura parcial.** A faixa do dia pode ser `atestado`, com cobrança nos marcos que sobram fora do intervalo. | Usar, por exemplo, cobertura de 19h30 a 23h e marco faltante na madrugada. Fixar intervalo, previsão e cobrança do restante. Matar a dispensa integral por faixa, o uso de `parcial=True` como cobertura automática e a troca do tipo da grade para `trabalho` para recuperar a cobrança. `app/ponto/turnos.py:2682–2699` · `app/escala/utils.py:1346–1363` · `app/ponto/tests/test_cobparc_v4_procedentes.py:102–131,234–240,263–292` |

## 6. Sonda de leitura

O censo conta **dia-colaborador distinto por código, empresa e competência**, com lançamentos não rejeitados. Ele também mostra incidência de passivos inativos ou sem cadastro. Para B, o script reinspeciona as competências indicadas no anexo, repete o contrafactual pelo juiz real e acusa divergência se a foto atual já não reproduzir os sete. `app/ponto/precedencia.py:273–279,379–416` · `app/folha/export.py:47–70` · `x_medida_b.txt:133–156`

A lavra grava os minutos de falta, os minutos previstos, os carimbos de versão e o evento de origem. O zero de previsto pode vir da inicialização da linha sem entrada no mapa de previsto. Um `retrato` pode substituir essa coluna, e a apuração de furo pode avançar `lavrado_em`. A linha também não guarda os PKs que entraram no rateio. Por isso a saída traz o **previsto gravado**, o **previsto atual** e os **PKs que entram no rateio reexecutado hoje**, com as datas de criação, aprovação e atualização. A composição e a previsão histórica que não puderem ser provadas ficam **[nao verificado]**, mesmo quando o total atual coincide. `app/ponto/models.py:346–383,823–827` · `app/ponto/services/dia_pago.py:189–195,305–323,497–529,702–712` · `app/ponto/services/fechamento.py:1132–1138,1424–1461`

Para executar, passe o bloco pela entrada padrão de `python -B manage.py shell`, já no contexto do tenant leitor `juliani`. A transação exige PostgreSQL, usa uma única foto somente leitura e reporta erros de SQL mesmo quando um leitor os captura. Execução contra produção **[nao verificado]**. `app/manage.py:6–13` · `app/ponto/catalogo/ausencias.py:240–282` · `app/ponto/precedencia.py:365–368`

```python
import json
import logging
import os
import signal
import sys
from collections import defaultdict
from unittest.mock import patch

sys.dont_write_bytecode = True
logging.disable(logging.CRITICAL)

from django.db import connection, transaction
from django.db.models import Q

from colaboradores.models import Colaborador, Empresa
from escala.utils import minutos_previstos_do_dia
from folha import export
from ponto import precedencia as p
from ponto.catalogo import ausencias as cat
from ponto.models import Ausencia, DiaPago, FechamentoMensal, TipoAusencia

ANO = 2026
MESES = (8, 9, 10, 11, 12)
NV = "[nao verificado]"
# x_medida_b.txt:133–154. Controles por empresa: 3 e 4 dias.
B = {2: {474: 11, 1052: 12}, 3: {137: 11, 502: 9, 515: 9}}
ESPERADOS = {2: 3, 3: 4}
falhas = []


class FalhaDaSonda(Exception):
    pass


def emitir(registro, **dados):
    print(json.dumps({"registro": registro, **dados}, ensure_ascii=False, default=str),
          flush=True)


def prazo(*_):
    emitir("fim", completa=0, falha="prazo")
    raise SystemExit(124)


def falha(etapa, exc=None, **chave):
    falhas.append(etapa)
    emitir("falha", etapa=etapa, erro=type(exc).__name__ if exc else None, **chave)


def consultar(etapa, fn, **chave):
    erros_sql = []

    def vigiar_sql(execute, sql, params, many, context):
        try:
            return execute(sql, params, many, context)
        except Exception as exc:
            erros_sql.append(exc)
            raise

    try:
        with connection.execute_wrapper(vigiar_sql), transaction.atomic():
            dado = fn()
            if erros_sql:
                raise erros_sql[0]
            return dado
    except Exception as exc:
        falha(etapa, erros_sql[0] if erros_sql else exc, **chave)
        return None


def catalogo():
    # app/ponto/models.py:580–611; app/ponto/catalogo/ausencias.py:240–282.
    cadastro = dict((codigo, (ativo, efeito)) for codigo, ativo, efeito in
                    TipoAusencia.objects.values_list("codigo", "ativo", "efeito"))
    if not any(ativo for ativo, _ in c

[truncado em 20000 de 30279 caracteres]

## 12/12 20:59 · sessao 732d85c6df6e · EV-NA-BRECHA-1611 · leitura · origem=Code

RESUMO: achado | proximo: medir soma x desenho na frota e encaminhar os casos aos donos vigentes | onde: app/docs/BACKLOG.md:831

A **EV-NA-BRECHA-1611** segue na ordem de trabalho. A entrada de obra ainda pede duas provas para o resíduo de produto: alcance por colaborador e eventual erro no TXT já exportado. O corte de 11/12 já dá destino ao resíduo do instrumento: a **ORACULO-E6-43-DEFEITOS** foi encerrada, e a retirada do E6 e do R1 ficou com **APOSENTA-ORACULO-1112-1645**. O código antigo continua presente na cópia. `CLAUDE.md:225–230` · `app/docs/BACKLOG.md:831,2001,2886–2887` · `app/docs/PROMPTS.md:3765` · `app/core/placar_estrutural.py:126`

### Já faz? Quanto afeta? Cabe na origem? Destino

| Item | Leitura da cópia e dos anexos | Origem e destino |
|---|---|---|
| **SISTEMA 2 · col922** | **Soma:** `montar_dias` chama `_realizado_do_dia_tela`, que usa `turnos_do_colab` e `realizado_do_dia` com o vínculo e o intervalo do dia. **Desenho:** `montar_dias` alimenta `montar_realizado_grade` com a grade da célula ou do builder, e o template imprime `realizado_grade`. Os caminhos continuam distintos. O laudo antigo registra **1 colab, 2 dias**, 01/11 (`1382 × 481`) e 04/11 (`676 × 458`), e uma varredura incompleta de **38/7.990** dias na comp. 10 e **39/6.858** na 11, com três erros de correspondência. Em 06/12, R77 confirma `1382 × 68` em 01/11, sendo **68 o piso E6**. O desenho atual, 04/11 e o número de colabs afetados na frota ficam [nao verificado]. `app/ponto/services/espelho.py:253–280,494–504,530–538,615–619,681–699,808` · `app/escala/utils.py:1178` · `app/templates/ponto/espelho.html:244` · `app/docs/RELATO-ARQUIVO.md:45318` · `c11_s.r:53` | **Complemento de MOTOR-LE-O-TURNO**, encaminhamento posterior ao de **O54/E3-geometria** do R77. Se a sonda localizar a perda exclusivamente na projeção da grade ou da ata, O54/E3 recebe esse ponto de leitura. Validação de cadastro só cabe se o vínculo do dia estiver errado. Um aviso pode esclarecer qual valor se vê, mas o caso de um par válido omitido pede correção na origem da omissão. `app/docs/RELATO.md:876,6518` · `app/docs/BACKLOG.md:1510,2525` · `app/docs/LEIS.md:60,124` · `r1_dono_20261204.txt:77` |
| **12 SEM NOME** | São **12 dias do V0**. O registro antigo cita seis vãos internos, quatro casos de batida fora do turno, col868 como candidata a CADASTRO, col516 23/10 e col884 08/11. O envelope de i2 falhou para col130, col220, col868, col516 e col884. Em 04/12, **R1-SEM-DONO-2611** deu encaminhamento aos **65/65** dias daquele recorte. Há destinos recuperáveis por chave: **col516 23/10 → MOTOR-LE-O-TURNO**, **col884 08/11 → O73**, **col130 29/10 e col220 10/11 → investigação histórica do E6**. A chave de col868, o cruzamento integral dos 12 com os 65, a contagem de colabs dos 12 e a cura por chave ficam [nao verificado]. `app/docs/RELATO-ARQUIVO.md:45318,45487–45489` · `app/docs/BACKLOG.md:843` · `app/docs/RELATO.md:876,4613` · `r1_dono_20261204.txt:53,57,70,74` | **Fechar o encaminhamento das chaves já atribuídas** e usar os destinos abaixo para o E6 aposentado. Para as chaves restantes, o juiz L-099 decide: CADASTRO confirmado vai à origem do vínculo e à lista do DP, BATIDA confirmada vai à lista, ESTRUTURA reproduzida vai à obra dona. O rótulo histórico de col868 fica como hipótese. `app/docs/LEIS.md:124` · `app/ponto/management/commands/e6_oraculo.py:182–195` · `app/docs/PROMPTS.md:3765` |
| **Placar R1** | **O achado continua no código.** O número e a prova são de **24/11**. `_medido_em` usa a maior data do nome dos arquivos, e `veredito` usa essa data para a cadência de sete dias. Com o arquivo de 04/12, a regra dá verde em 06/12, embora a tabela ainda publique o número de 24/11. A saída efetivamente publicada fica [nao verificado]. A medida de 06/12 registrou **355 dias-colab divergentes na comp. 11**, dos quais 37 ESTRUTURA, e **150 na 12 parcial**, dos quais 17 ESTRUTURA. São números da medição, não uma contagem de pessoas afetadas pelo rótulo. `app/core/placar_estrutural.py:126–135,661–698` · `bin/gerar_estado.py:32–58,106–121` · `c11_s.r:9–19` · `c12_s.r:11–21` | **Complemento de APOSENTA-ORACULO-1112-1645**. REMEDE-R1-0612 já entregou a medida e o diagnóstico. A retirada do R1 resolve o problema no publicador. Cadastro de escala não incide aqui. `app/docs/BACKLOG.md:2365,2887` · `app/docs/RELATO.md:3027–3029` · `app/docs/PROMPTS.md:3765` |
| **E4 · rótulo** | **A pílula da lista já lê o desenho**, via `desenho_do_turno` → `rotulo_do_desenho`, com RED em O74. No wizard, a pílula usa o nome canônico e as linhas 56 e 61 ainda mostram `tipo_base` como base canônica. Existe, portanto, um resíduo de apresentação fora da lista. Os **37/37 templates** citados são a medição histórica do rótulo gravado. Colabs, dias e alcance atual do wizard ficam [nao verificado]. `app/templates/escala/tipos_lista.html:55` · `app/core/templatetags/hasner_filters.py:60–89` · `app/templates/escala/wizard_tipo_escala.html:55–61` · `app/escala/servico_jornada.py:167–182` · `app/escala/tests/test_o74_pilula_le_desenho.py:59` | **Fechar a pílula da lista como O74**. Para o wizard, **aviso simples** na própria prévia, com o desenho vindo de `rotulo_do_desenho` e a base identificada como campo de cadastro. O caso de aceite é o plantão contínuo que cruza a meia-noite com base gravada `turno_partido`. A prévia deve mostrar a geometria contínua. `app/docs/BACKLOG.md:1549` · `app/escala/servico_jornada.py:167–197` · `app/escala/tests/test_o74_pilula_le_desenho.py:37,59` |
| **R51 · col114, 08/11** | **1 colab, 1 dia**, comp. 11. Espelho **439**, piso **429**, teto **499**. Os descontos implícitos frente ao teto são **60** e **70 min**. O `−10` impresso é arredondado depois da classificação. A cópia soma pausas reconhecidas pelo turno ou, no outro ramo, desconta a janela fixa declarada. Qual ramo produziu os 439 fica [nao verificado]. `c11_s.r:27` · `r1_dono_20261204.txt:51` · `app/ponto/turnos.py:739–754` · `app/ponto/management/commands/e6_oraculo.py:362–372,401` | **Complemento de O73 / R1-RESIDUO-DO-INTERVALO**, conforme DONO-DOS-6. Validar cadastro só resolve se a janela do vínculo estiver errada. Se o cadastro estiver certo, o ponto a conferir é o papel das marcas e a origem do desconto. `app/docs/RELATO.md:876` · `app/docs/PROMPTS.md:1110` · `app/ponto/services/espelho.py:272–280` |
| **R74 · col884, 08/11** | **1 colab, 1 dia**, comp. 11. Espelho **679**, piso **699**, teto **739**, dia `rejeitado`. Os descontos implícitos são **60** e **40 min**. A marca fora do turno é hipótese histórica. O papel das quatro marcas, o desconto aplicado e eventual impacto em rubrica ficam [nao verificado]. `c11_s.r:50` · `r1_dono_20261204.txt:74` · `app/ponto/turnos.py:739–754` | **Complemento de O73 / R1-RESIDUO-DO-INTERVALO**. Lista ao DP se a leitura do dia confirmar CADASTRO ou BATIDA. O estado `rejeitado`, por si, não identifica a origem dos minutos. `app/docs/RELATO.md:876` · `app/docs/LEIS.md:124` · `app/ponto/management/commands/e6_oraculo.py:401–404` |
| **R32 · col746, 24/09** | **1 colab, 1 dia**, comp. 10. A solução da **O65** existe no pareador de produto: o papel vem da ata quando ela responde. A fixture `E/E/S/S` registra os papéis internos e sela a estabilidade da relavra. O E6 legado ainda soma marcas consecutivas pela posição. O replay do piso **193** e o valor atual desse dia ficam [nao verificado]. `r1_dono_20261204.txt:32` · `app/ponto/turnos.py:1384–1393,1910–1912` · `app/escala/tests/test_juiz_do_par_ata_casa_pelo_turno.py:319–344` · `app/ponto/calculador/nucleo.py:240–251` | **Fechar a correção do pareamento no E6** pelo corte de aposentadoria. A fixture da O65 já dá o ponto de partida para um caso do motor real, com o resultado escrito pela L-087. A repetição dos tipos gravados não pede trava de cadastro. `app/docs/PROMPTS.md:3765` · `app/docs/LEIS.md:121` |
| **R47–48 · col112, 21–22/10** | **1 colab, 2 dias**, comp. 11. Espelho/piso **546/838** e **541/835** em 06/12. O pareamento posicional continua no E6. O nexo das duas chaves com esse ramo e os minutos corretos pela regra ficam [nao verificado]. `r1_dono_20261204.txt:47–48` · `c11_s.r:23–24` · `app/ponto/calculador/nucleo.py:240–251` | **Complemento do censo de APOSENTA-ORACULO** como casos candidatos. Se a sonda provar erro no par ou no dia do produto, encaminhar à **PAR-PELO-TURNO / MOTOR-LE-O-TURNO**, conforme o sítio. Os totais disponíveis não sustentam validação de cadastro. `app/docs/PROMPTS.md:3765` · `app/docs/BACKLOG.md:2001,2525` · `app/docs/LEIS.md:119,121,124` |
| **R63–64 · col252, 18–19/11** | **1 colab, 2 dias**, comp. 11. Espelho/piso/teto **550/596/610** e **554/599/613**. A família medida de col252 tem **23 dias distintos** nos anexos: 8 na comp. 10, 7 na 11, incluindo R63–64, e 8 na 12 parcial. O produto tem ramo para a janela fixa e piso de 15 min para pausa reconhecida no realizado. O E6 soma os pares adjacentes. Marcas, janela e ramo exato dessas duas chaves ficam [nao verificado]. `r1_dono_20261204.txt:14–21,58–64` · `c11_s.r:34–40` · `c12_s.r:28–35` · `app/ponto/turnos.py:482,739–754` · `app/ponto/calculador/nucleo.py:240–251` | **Fechar a correção no E6**. Se houver erro de produto comprovado na dedução ou na indenização, **complemento de INTERVALO-PRE-ASSINALADO-CONTRATO**. Se a sonda provar cadastro vigente abaixo do mínimo, cabe a validação de `TipoEscala` e a lista única ao DP já previstas em **INTERVALO-ABAIXO-DO-MINIMO-1112-0912**. A assinatura numérica sozinha não prova esse cadastro. `app/docs/PROMPTS.md:3757,3765` · `app/docs/BACKLOG.md:2885,2930` · `app/docs/LEIS.md:80,82,124` |

O **65/65 de 04/12** mede encaminhamentos. O **54 de 06/12** mede dias ESTRUTURA das comps. 11 e 12 parcial. Dos sete que o segundo anexo deixa sem dona na comp. 11, o primeiro permite recuperar os encaminhamentos históricos de R47–48, R52–53, R57, R73 e R81. Os oito da comp. 12 continuam com dona nominal [nao verificado]. Nenhuma dessas contagens identifica por si o conjunto original dos 12. `app/docs/RELATO.md:3027–3029,4613` · `r1_dono_20261204.txt:47–48,52–53,57,73,81` · `c12_s.r:24–26,36–40` · `app/docs/RELATO-ARQUIVO.md:45489`

### Sondas de produção, somente leitura

- **Soma × desenho e efeito no TXT.** Por empresa e comp. 10/11, usar `janela_fechamento` e chamar `espelho_do_colab` com a mesma janela e o mesmo instante do pedido. Começar por col922 em 01 e 04/11 e varrer a frota. Confrontar as pontas dos turnos de `turnos_do_colab` que entram em `realizado_do_dia` com as marcas e sobras que `montar_dias` entrega à tela. Contar chaves empresa–colab–dia e colabs distintos com par fechado contribuinte ausente do desenho. Separar os casos sem identidade suficiente para casar as marcas. Para efeito financeiro, usar `recalcular_fechamento_mes(somente_leitura=True, lavrar_dias_pagos=False, retornar_objeto=True, calcular_devido=True)` e `montar_linhas_export` com os objetos em memória. Confrontar por colab e rubrica com o `conteudo` da exportação vigente obtida por `competencia_entregue(..., registro=True)`. Contagem atual e dinheiro errado já exportado [nao verificado]. `app/ponto/janelas.py:66` · `app/ponto/services/espelho.py:683–699,777–808,1237,1368–1370` · `app/ponto/turnos.py:690–754,1864` · `app/ponto/services/fechamento.py:627–650` · `app/folha/export.py:661,795–809` · `app/folha/models.py:86`
- **12 SEM NOME, R51, R74, R32, R47–48 e R63–64.** Reunir as chaves nominais recuperáveis e rodar `batidas_apuraveis`, `papel_por_minuto_da_ata`, `turnos_do_colab`, `vinculo_do_dia`, `intervalos_do_turno` e `realizado_do_dia` na mesma janela. Por chave, devolver papel e dia de cada marca, par fechado, minutos de pausa reconhecida, `janela_descontada` e fonte dos minutos de tela por `minutos_do_espelho`. Para reproduzir a classificação histórica enquanto o comando existir, chamar `InsumosDoDono.dono(data)` com o espelho da mesma janela e guardar o carimbo de corte de `minutos_do_oraculo`. Contar colabs e dias distintos por causa confirmada. Onde faltar a chave V0 ou a foto de origem, manter [nao verificado]. `app/ponto/turnos.py:485,690–778,1562,1864,3001` · `app/escala/alimentacao.py:240` · `app/ponto/management/commands/e6_oraculo.py:128–154,182–195,242–269` · `app/ponto/calculador/nucleo.py:219–251`
- **R1 e E4.** Para o R1, renderizar em memória `bin/gerar_estado.py::_placar_estrutural` com a fonte disponível no publicador e confrontar `numero`, `prova`, `medido em` e `veredito` na mesma linha. A unidade é a publicação. Para E4, ler os tipos usados por `vinculo_do_dia`, chamar `rotulo_do_desenho` e renderizar os dois ramos do wizard para os mesmos tipos. Contar templates divergentes e colabs/dias ligados a eles nas comps. 10/11. A quantidade de pessoas que viu o wizard fica [nao verificado]. `bin/gerar_estado.py:32–61,106–121` · `app/core/placar_estrutural.py:683–698` · `app/escala/alimentacao.py:240` · `app/escala/servico_jornada.py:167` · `app/templates/escala/wizard_tipo_escala.html:53–61`

### Menor fatia, se a medição confirmar resíduo estrutural

**Soma × desenho:** usar a obra dona já registrada. Escrever antes do código um dia com vínculo válido, entrada **08:00**, pausa fechada **12:00–13:00** e saída **17:00**. Pela regra, são **480 minutos realizados**, e o desenho mostra as quatro pontas com os papéis julgados. O RED de integração chama `espelho_do_colab` e falha se os 480 aparecerem com uma ponta contribuinte omitida. Um controle mantém uma órfã visível sem somá-la. O replay nominal de col922 exige as batidas, a ata e o vínculo do dia [nao verificado]. Se o par sair errado do juiz, o sítio é `turnos_do_colab`/`parear_turnos`. Se sair certo e se perder na projeção, o sítio é `grade_da_celula`/`montar_dias`, com o template lendo a resposta. `CLAUDE.md:14–16,22–23,39–45` · `app/docs/LEIS.md:82,121,138,159` · `app/ponto/turnos.py:690–754,1177,1864` · `app/escala/services/leitor_celula.py:487` · `app/ponto/services/espelho.py:530–538,683–699`

O **PREPARA** consta como fechado no arquivo histórico e houve despacho explícito para seguir sem esperá-lo. O pré-requisito de pouso é **PAR-PELO-TURNO**, seguido de **INTERVALO-PRE-ASSINALADO-CONTRATO** para a fatia de pausa. Para liquidar E6/R1 vale a dependência própria de **PAR + INTERVALO + TOLERÂNCIA**. A ordem de 12/12 ainda põe o pouso da PAR no topo. Com o alcance atual e o TXT por verificar, a entrada fica em **medida e complementos**, sem abertura de obra autônoma. `app/docs/RELATO-ARQUIVO.md:45370` · `app/docs/BACKLOG.md:1996,2001,2885,2887` · `app/docs/RELATO.md:2184,3682` · `CLAUDE.md:225–230`

**Lei:** nenhuma lacuna ficou demonstrada. L-087 decide o papel quando a ata responde, e a ata das chaves em dúvida falta no recorte. L-032 trata da pausa declarada e do envelope, L-031 complemento trata da supressão de pausa reconhecida, e L-115 exige uma pausa fechada antes da última marca. Os totais de R51/R74/R63–64 não mostram essas premissas. L-084 classifica incompatibilidade com os marcos, L-085 atribui o dia de início, e L-099 dá destino depois de identificada a causa. Nenhuma delas identifica, a partir dos totais, qual marca foi pausa, órfã ou ponta do turno. `app/docs/LEIS.md:80,82,118–121,124,158–159` · `c11_s.r:27,39–40,50` · `CLAUDE.md:191–195`

A leitura foi feita na pasta indicada pelo hash. A cópia veio sem metadados Git, de modo que a identidade do commit por `git rev-parse`, o deploy e o replay de produção ficam [nao verificado]. [nao verificado]

## 12/12 20:56 · sessao 8d1416f90faf · PAR-PELO-TURNO · construtor · origem=Code

RESUMO: bloqueia 2 | proximo: autorizar a atualização dos selos afetados | onde: app/ponto/tests/test_ramo2b_c2u_escopo.py:73

Parei na cerca de arquivos do brief. A única alteração foi o registro em [app/r.md](/home/ronald/wt-codex-par-pelo-turno-205123/app/r.md:3).

| Bloqueio | O que a cura exige |
|---|---|
| `app/ponto/tests/test_ramo2b_c2u_escopo.py:73–83` | O selo fixa o SHA da classe inteira `MotorTurnoPartido`. Retirei só a valoração especial do C9 em memória. O SHA mudou e a comparação falhou. A cura exige essa retirada e a volta da apuração por vão elegível. `app/ponto/motor_calculo_v2.py:3417–3426,3494–3521` |
| `app/ponto/tests/test_par_pelo_turno_p6.py:31–55` | O teste exige **60 indenizados com `True` e 0 com `False`** para o mesmo par de 510 min sem pausa. Pela conta legada sobre esse par, o piso é 60, o gozo é zero e a indenização é **60 nas duas flags**. O controle de exclusão do C9 da HE comum pode ser preservado. `4aeabbf5:app/ponto/motor_calculo_v2.py:2077–2084,3068–3092` |

A troca do quarto valor de `intra_publicada` para somar os minutos indenizados também exige atualizar o selo estrutural de S5b. `app/ponto/calculador/alimentacao.py:628–633` · `app/ponto/tests/test_s5b_porta_unica.py:205–217`

Cura, tabela de migração dos testes, REDs D6 e patches Q1–Q10 ficaram pendentes pela cerca de escopo. Lavras em banco, bateria, DIFF de sombra e Opus final [nao verificado]. `app/r.md:16–18`

Mensagem proposta para a entrega após a cura e os REDs. `app/r.md:16–18`

```text
Restaura a apuração de intervalo da main na PAR

Aplica os gatilhos e o mínimo legados sobre os pares e o dia julgados.
Usa os minutos indenizados no limite de HE e na conferência da dobra.
Mantém a pausa real no recorte do C9 e a vigência da HE v6 em 2026-11.

OBRA: PAR-PELO-TURNO
LEI-AKITA: origem=LEIS.md:79-83 e main 4aeabbf5, testemunha=pares e dia julgados e duas lavras, RED=D6 e Q1-Q10 pendentes nesta volta, quem-mais-le=calculador e porta_export, juizes novos=0, padrao=Single Source of Truth
```

## 12/12 20:56 · sessao e89f82fcf5ce · INTERVALO-ABAIXO-DO-MINIMO-1112-0912 · construtor · origem=Code

Implementei a c38. A saída anterior à entrada dentro do mesmo minuto vale 1440 para o piso. A saída posterior vale zero. O padrão e o HPD usam essa regra na gravação e no quadro do DP, e a medição da pausa passa pelo juiz de cadastro. [app/escala/models.py:631](/home/ronald/wt-codex-intervalo-abaixo-do-minimo-1112-0912-204659/app/escala/models.py:631)

Os 46 patches passaram em `git apply --check --no-index`. P1 e P2 devolvem zero ao HPD e ao padrão de quase 24 h, respectivamente. P3 cobra piso pelos 59 segundos no mesmo dia. P4 mede a pausa longa do HPD fora do juiz e perde um minuto. P5 pula o domingo do 12x36. [app/r.md:20](/home/ronald/wt-codex-intervalo-abaixo-do-minimo-1112-0912-204659/app/r.md:20)

O relatório registra os quatro REDs esperados, os testes associados a cada mutante e o comando para o Code. A execução do recorte, dos REDs e dos mutantes está [nao verificado]. [app/r.md:9](/home/ronald/wt-codex-intervalo-abaixo-do-minimo-1112-0912-204659/app/r.md:9) [nao verificado]

## 12/12 20:49 · sessao 77a67a4c789d · CADEIA-DO-CONTRATO-20 · leitura · origem=Code

RESUMO: vermelho 1 | proximo: concluir RESTO-35A na DIA-DA-BATIDA-JUIZ-UNICO e cruzar os 7 DiaPago com a jornada da lavra | onde: app/core/contratos_estruturais.py:225

## 1. O que muda nos leitores

A sonda mediu **91 dias de 41 colaboradores**. Para `folga`, ela pôs `folga → folga` no mapa. Para `falta`, ela retirou o lançamento da disputa quando a previsão dizia `False`. O segundo ensaio testa a L-089, que limita o efeito à jornada prevista. `x_medida_b.txt:156` · `x_entrada_c7.md:164–182,200–204` · `app/docs/LEIS.md:123`

| Grupo | Dias | Resposta do juiz e efeito nos leitores |
|---|---:|---|
| `folga` × trabalho, incluindo feriado só no pagamento | **68** | O código vencedor continua `folga`, e a faixa passa de `atestado` para `folga`. O leitor só de código conserva a resposta. O D4, quando consulta a natureza ao vivo, passa da classe de ausência para folga. A revisão de chamados passa a admitir o dia no filtro de folga. O feriado só no pagamento fica fora da disputa. `x_medida_b.txt:138,140,142,146,148,150,153,155` · `app/ponto/precedencia.py:369–396` · `app/ponto/status_dia.py:308–315` · `app/chamados/services/feriado_reavaliar.py:34–40` |
| `folga` × outra folga | **5** | A faixa passa a `folga`, com as mesmas mudanças de ramo no D4 e na revisão. O código vencedor exato é **[nao verificado]**. Uma `FolgaDia` ou a folga da escala entra depois das ausências, enquanto uma ausência de outro subtipo na mesma faixa pode vencer pelo desempate existente. `x_medida_b.txt:141,147,152` · `app/ponto/precedencia.py:273–278,379–405` |
| `folga` × feriado efetivo | **3** | O vencedor vira `feriado`, tanto em faixa quanto em código. Muda a resposta de natureza do dia e passa a incidir o veto de feriado na abertura da cobrança. Na palavra do espelho, a troca aparece quando a cobertura ou a decisão humana não tem prioridade. `x_medida_b.txt:139,144–145` · `app/ponto/management/commands/detectar_ausencias.py:621–623` · `app/ponto/services/dia_decidido.py:401–414` |
| `folga` × outra ausência na faixa `atestado`, com trabalho previsto | **1** | Em `col137`, a faixa continua `atestado` e o **código vencedor muda**. A revisão por feriado/folga conserva o resultado. O D4 pode passar de `ausencia` a `falta` se o novo vencedor descontar. O código rival exato é **[nao verificado]**. `x_medida_b.txt:154` · `app/ponto/precedencia.py:379–405` · `app/chamados/services/feriado_reavaliar.py:34–40` · `app/ponto/status_dia.py:308–313` |
| `falta` × folga com previsão `False` | **14** | O resultado passa de `falta` na faixa `atestado` para `folga`. Muda o ramo do D4 ao vivo e o filtro da revisão. A grade já conserva a folga quando a cobertura é `falta`, mesmo aprovada. `x_medida_b.txt:137,143,149,151` · `x_entrada_c7.md:200–204` · `app/ponto/status_dia.py:308–315` · `app/chamados/services/feriado_reavaliar.py:34–40` · `app/escala/utils.py:1327–1336` |

- **Tela, ficha e perguntas de consulta.** O cartório grava faixa, código e texto de supressão na ata. A ficha e o copiloto devolvem o rótulo, o código e os fatos suprimidos. A semana do posto troca a explicação dos dias previstos sem batida e os mantém fora dos buracos. O D4 lê primeiro o andamento e o status lavrado. No ramo lavrado de `indefinida`, `folga_humana_ou_feriado` aceita feriado, `folga_lancada` ou subtipo distinto de `folga`. Esse último detalhe impede contar toda mudança para a faixa `folga` como mudança de status lavrado. A sonda não identificou quais dias chegaram a cada ramo da tela, do app, do painel ou do espelho. **[nao verificado]** `app/ponto/services/cartorio.py:2384–2393` · `app/ponto/services/dia_do_colab.py:84–94,116–146` · `app/escala/services/semana_do_posto.py:141–177` · `app/ponto/status_dia.py:143–154,178–181,274–315` · `app/ponto/precedencia.py:178–191`
- **Chamado e pergunta de ponto.** Nos grupos que passam a `feriado` ou `folga`, pode mudar a resposta de «a premissa do chamado morreu?». Para encerrar, ainda precisa haver chamado elegível, previsão conhecida, premissa vencida e passagem pela guarda de perguntas. O encerramento pode resolver perguntas pelo fluxo existente. A elegibilidade e os encerramentos reais nos 91 dias são **[nao verificado]**. `app/chamados/services/feriado_reavaliar.py:15–51` · `app/chamados/models.py:1366–1373` · `app/chamados/signals.py:94–123` · `app/chamados/services/pergunta_no_app.py:254–270`
- **Leitores que conservam a decisão.** `abriu_nao_bateu` pede faixa `trabalho`. `faltas_de_hoje` e `deslogados` pedem código `trabalho` ou `None`. `sem_furo` pede código `trabalho` ou a marca `batida_sem_par`. Os vencedores da sonda ficam fora do ramo `trabalho` antes e depois. A véspera de férias lê os fatos de feriado, folga lançada e previsão. Nos vetos de lançamento, `faixa_de` decide se o tipo atravessa uma folga lançada, privilégio reservado a férias, e pode mudar o texto da recusa. `app/ponto/services/abriu_nao_bateu.py:123` · `app/ponto/services/faltas_de_hoje.py:61` · `app/ponto/services/deslogados.py:166` · `app/folha/services/sem_furo.py:28–32` · `app/ferias/situacao.py:92–99` · `app/ponto/precedencia.py:82–103,496–518`
- **Folha e TXT.** A palavra do calendário, espelho e cartão lê `tipo_do_dia`, com prioridade para cobertura e decisão humana. Já `horas_falta` e os dias da 8792 vêm do catálogo de tipos que descontam e das ausências aprovadas. Trocar a faixa sozinha deixa esses insumos iguais. A sonda encontrou **zero candidatos nas linhas da 8792** pelo cruzamento de matrícula única e data com falta aprovada em dia sem jornada na foto atual. Dinheiro entregue, outros eventos e efeitos indiretos de retenção são **[nao verificado]**. `app/colaboradores/services/calendario.py:839–845` · `app/ponto/services/espelho.py:305–322` · `app/ponto/services/dia_decidido.py:401–414` · `app/ponto/services/fechamento.py:1136–1138` · `app/folha/export.py:125–143,169–185,844–848` · `x_entrada_c7.md:200–204,224–243` · `x_medida_b.txt:157`

## 2. Os sete `DiaPago` positivos

**Seis recaem sobre dia sem jornada na foto da sonda.** São os três positivos de `col474` e `col1052` e três dos quatro da empresa 3, de `col502` e `col515`. O sétimo é o único dia de `col137` no conjunto de erros, com `folga` vencedora e `trabalho` entre os concorrentes. Ali a previsão atual é `True`, portanto o cruzamento não caracteriza falta em dia sem jornada. A causa nominal desse valor é **[nao verificado]**. `x_medida_b.txt:134,136,143,149,151,154` · `x_entrada_c7.md:109–112,215–219`

**O código explica como pode haver falta gravada em folga.** O fechamento soma o rateio dos minutos das ausências aprovadas cujo tipo desconta. O rateio expande as datas do lançamento sem consultar a jornada, e a lavra põe o valor em `horas_falta` e `detalhe.falta_min`. O furo do motor é outro campo. Se a jornada também era zero no ato da lavra, os seis são candidatos a violação da L-089 no gravado. O saldo de férias tem outro leitor a conferir, pois conta faltas aprovadas sem filtrar a jornada. `app/folha/export.py:82–143` · `app/ponto/services/fechamento.py:1136–1138,1424–1437` · `app/ponto/services/dia_pago.py:305–313` · `app/ponto/models.py:356–369` · `app/docs/LEIS.md:123,185` · `app/ferias/models.py:144–150`

**Leitura que fecha:** por empresa, competência, colaborador e data, juntar `DiaPago` com `falta_min`, versões e evento da lavra, o vínculo e DNA/ata válidos naquele ato e os lançamentos aprovados que compuseram o rateio, com PK, tipo, efeito, intervalo e minutos. Reproduzir a previsão e o rateio daquela foto, conferir o mensal e confrontar a retenção e os registros 10/11 do TXT entregue. A sonda trouxe o sinal do valor e a foto atual. A imputação histórica e o desconto efetivo continuam **[nao verificado]**. `app/ponto/models.py:350–382` · `app/ponto/precedencia.py:346–369` · `app/folha/export.py:82–143,224–237,826–848` · `x_entrada_c7.md:214–243`

## 3. Entrada da obra

**Obra na origem, na fatia já registrada.** O juiz e a lavra já existem. O default ainda altera a resposta publicada em 91 dias de 41 colaboradores, acima do corte de entrada, mesmo sem débito exportado demonstrado. Validar a ativação no cadastro resolve a entrada futura. O juiz precisa resolver a leitura dos códigos já gravados. Para os sete valores, a saída imediata é **lista ao DP para conferência nominal**, com o cruzamento acima. `CLAUDE.md:167–172,225–231` · `app/docs/BACKLOG.md:2243,3370` · `app/ponto/precedencia.py:76–79` · `app/ponto/services/ausencia.py:1761–1774` · `x_medida_b.txt:134,136,156–157`

- **Padrão e sítios.** *Single source of truth / um juiz por pergunta*. Declarar a faixa de cada tipo ativo no mapa de `precedencia.py`, com recusa que nomeie o código fora do mapa e contador `tipos_ativos_sem_faixa` em zero. A lavra continua pela porta da célula. A leitura de legado precisa ser explícita, inclusive onde a semana do posto hoje converte uma exceção em `trabalho`. As faixas corretas dos aliases sem regra no anexo são **[nao verificado]**. `app/docs/PLANO-PADROES.md:49` · `app/docs/PROMPTS.md:2126` · `app/docs/BACKLOG.md:2243` · `app/ponto/precedencia.py:52–79,379–405` · `app/ponto/portas/celula.py:1398–1406` · `app/escala/services/semana_do_posto.py:168–179` · `x_entrada_c7.md:38`
- **REDs com a resposta da regra.** Para o caso **5356**, `folga` contra trabalho devolve código e faixa `folga`. Com feriado efetivo concorrente, vence `feriado`. Para `falta` em dia com previsão `False`, a folga vence e a ausência fica sem efeito naquele dia. Em jornada prevista, a falta válida conserva o tratamento vigente. Tipo fantasma dá recusa com o código, e tipo ativo sem faixa faz o contador subir. Cobrir a resposta publicada e o filtro de revisão. A fotografia exata do 5356 é **[nao verificado]**. `app/docs/BACKLOG.md:2243` · `app/docs/LEIS.md:123` · `app/ponto/precedencia.py:45–62,379–405,536–543` · `app/ponto/status_dia.py:308–315` · `app/chamados/services/feriado_reavaliar.py:34–40` · `x_medida_b.txt:148`
- **Invariantes.** Preservar o feriado só no pagamento, a diferença entre previsão `None` e `False`, a cobertura parcial e os valores de dias conformes. Preservar a foto fora do horizonte e seguir a porta vigente para eventual diferença provada em exportada. A correção da classificação fica no juiz do dia. O mecanismo de cálculo e a fila continuam pelas autoridades existentes. `app/ponto/precedencia.py:369–377,530–543` · `app/escala/utils.py:1346–1357` · `app/docs/LEIS.md:127,144,147,160` · `CLAUDE.md:167–172`

## 4. Os 49 `J` que faltam para 20/20

Na cópia, **chamado × um juiz** já está verde. **Turno/marcos × um juiz** segue vermelho com **49 sítios `J` em 44 linhas**, contando os ordinais. A autoridade é o dia do turno para a marca reclamada pelo par e o dia local para a marca que nenhum turno reclama, pela porta existente. `app/core/contratos_estruturais.py:225–232,265–275` · `app/ponto/tests/test_contract_no_batida_date.py:427–446,572–578` · `app/ponto/turnos.py:3036–3043`

As referências abaixo são linhas do registro em `app/ponto/tests/test_contract_no_batida_date.py`.

| Pergunta | J | Sítios |
|---|---:|---|
| A que jornada pertence a saída no app? | 2 | `api/views` e `views_core`, linhas 151 e 157 |
| Qual dia ancora o contexto da pergunta e o plantio do slot? | 3 | `chamados/juizes` e `materializacao`, linhas 163–164 e 192 |
| O par da virada resolveu a cobrança órfã? | 2 | `disputa_emissao`, linhas 180–181 |
| Que dias sustentam o desvio, a sugestão de folga e a guarda de semana muda? | 4 | `desvio_escala` e `limbo_folgas`, linhas 177, 184 e 187–188 |
| Que jornada monta a grade e que marcas a completam? | 3 | `escala/utils` e `propositor`, linhas 251, 257 e 349 |
| Que dia ancora o furo, o abandono ou o início da avaliação da grade? | 5 | `emitir_furo_retroativo`, `marcar_abandono_provisorio`, `reconciliar_grade`, comando `supra_juiz` e `cartorio`, linhas 296, 303, 313, 319 e 355 |
| A que dia pertence o candidato a par relâmpago? | 1 | `detectar_par_relampago`, linha 287 |
| Houve batida no dia de férias que trava o TXT? | 1 | `folha/export`, linha 263 |
| Qual dia e competência governam a trava, a fatia e os órfãos do fechamento? | 6 | `janelas` e `fechamento`, linhas 277, 374 e 378–381 |
| Que dia recebe o crédito, o `DiaPago` e a comparação das rubricas? | 4 | `credito_parcial`, `dia_pago` e `esmeril_espelho`, linhas 359, 362 e 365 |
| Que dia indexa o período no oráculo, DIFF e autópsia? | 4 | `calculador/nucleo`, `diff_calculador` e `e6_piso_autopsia`, linhas 270, 274, 290 e 293 |
| Que dia governa o período, previsto, intervalo, pontualidade e herança do motor? | 14 | `motor_calculo_v2`, linhas 334–342 e 345, com cinco ordinais na 340 |

**Menor fatia:** nenhum `J` pode ser baixado em paralelo à DIA com separação integral de arquivos, pois toda baixa passa pelo registro que ela já altera. Dentro da dona, o menor recorte documentado é **um sítio, nº 18, `detectar_par_relampago`**. O par já recebe `dia_turno` do juiz. A prova deve garantir que a data civil sirva apenas para preparar a consulta, inclusive na virada. O RELATO registra esse `J → P` na RESTO-35A, e a cópia ainda o registra como `J`. A RESTO-35A foi despachada com 13 sítios em arquivos então livres. O cruzamento integral com os diffs atuais das quatro raias é **[nao verificado]**. `app/ponto/tests/test_contract_no_batida_date.py:287,427–446` · `app/ponto/management/commands/detectar_par_relampago.py:176–192` · `app/docs/RELATO.md:2223,2230,3703`

- **Pouso da RESTO-35A** libera o registro para conferir o saldo real e retomar a parte B. **SAÍDA-NOTURNA** libera os sítios de contexto e plantio nos arquivos em comum, com cruzamento documentado em `chamados/juizes.py` e `materializacao.py`. A conferência dos 49 deu zero sítios sob a titularidade da SAÍDA. `app/docs/RELATO.md:1536,2213,2223,2338,3649` · `app/ponto/tests/test_contract_no_batida_date.py:162–164,190–192`
- **Pousos de PAR e INTERVALO**, seguidos das liberações de TOLERÂNCIA e FOLHA previstas no aval, liberam os trechos compartilhados de pareamento, intervalo e apuração. Há cruzamento registrado em `motor_calculo_v2.py` e em `fechamento.py::apurar_por_fatia`. Para os **14 do motor**, os nº 25–37 seguem com **MOTOR-LE-O-TURNO** e o nº 38 com **VÃO-DA-JORNADA-JUIZ**. O `!` de 2663–2690 só libera escrita após o comboio. `app/docs/BACKLOG.md:2001,2885` · `app/docs/RELATO.md:1353,1553,2223,2288` · `app/docs/PROMPTS.md:3786`

## 12/12 20:47 · sessao d886cc8745bb · PAR-PELO-TURNO · leitura · origem=Code

RESUMO: bloqueia 2 | proximo: restaurar a apuração de intervalo da base na PAR e refazer a certificação | onde: app/ponto/motor_calculo_v2.py:2154

## 1. Escopo

**A. A PAR entrega a apuração de intervalo da base sobre a geometria julgada pela PAR. A INTERVALO-PRE-ASSINALADO-CONTRATO é a única obra do comboio que muda devido, desconto, indenização e seus efeitos na HE.** A árvore tem dois desvios: usa a flag para zerar indenização de pausa batida curta e introduz desconto pré-assinalado na própria PAR. Trocar apenas a condição da indenização corrige o primeiro desvio nos casos de 15 e 30 minutos e deixa o segundo aberto. [x_avais.txt:3–10,15] [app/docs/BACKLOG.md:2150,2863] [app/ponto/motor_calculo_v2.py:2154–2189]

| Data | O que prevalece |
|---|---|
| **10/12 21:30** | `COMBOIO-PELA-REGRA-1012-2130` substitui os itens 1, 2 e 4 do 2110 e o 2120. Libera o motor por **escopo de cada obra**, sob quatro invariantes. A redação original de (c) dizia que só a flag indenizava. [x_avais.txt:2] |
| **10/12 22:07** | `L031-BATIDA-CURTA-1012-2207` substitui integralmente o 2204 e corrige (c). A pausa batida a menor indeniza em ambas as flags. O complemento gravado fixa devido pelo cadastro e déficit sem tolerância, com a cura atribuída à INTERVALO. [x_avais.txt:1] [app/docs/LEIS.md:79–82] |
| **11/12 00:15** | `COMBOIO-ESCOPO-1112-0015` substitui integralmente o 2335. Diz expressamente que **tudo de intervalo volta à base na PAR**, inclusive devido, tolerância, não batido e piso. Os gabaritos da regra nova pertencem à INTERVALO. [x_avais.txt:3–6] |
| **11/12 01:15** | `CONFERE-RESPOSTAS-1112-0115` substitui integralmente o 0105. Reafirma a volta à base na PAR e resolve, para a INTERVALO, o não batido nesta etapa: flag adiada, desconto do cadastrado e zero intra. Uma ponta segue o corte do miolo. A hierarquia é lei viva, corte, dossiê/BACKLOG/brief. [x_avais.txt:7–14] [app/docs/LEIS.md:79–83] [app/docs/CORTES.md:424] |
| **11/12 07:40 e 15:25** | O contrato 0740 mantém a apuração da base na PAR. O aval literal 1525 delimita a mudança da PAR aos casos **7, 10 e 14**, mantém **1–6, 8, 9 e 11** como travas e envia **12 e 15** à INTERVALO e **13** à TOLERÂNCIA. [x_contrato_0740_lC.md:7–17] [x_avais.txt:15] |
| **11/12 18:00 e 18:30** | A decisão técnica das 18:00 reafirma a base, retira o veto `piso_sem_lastro` e mantém um escritor de C9. Às 18:30, a L-131 resolve o destinatário da intra na INTERVALO e a L-132 resolve a virada de vínculo na PAR. [x_avais.txt:10,15] [app/docs/LEIS.md:60,65,154–155] [app/ponto/motor_calculo_v2.py:2915–2923] |
| **12/12 15:30 e 19:25** | `HE-12X36-1212-1530` substitui 1505/1525 e versiona a HE por jornada a partir de **2026-11**. `PAR-POUSO-1212-1925` substitui 1920, confirma a origem do C9 e protege os gravados de 08, 09 e 10. O objeto desses dois avais é HE, C9 e pouso. [x_avais.txt:16–17] [app/docs/LEIS.md:147] | [nao verificado]

**p21, p22 e p37 não mudam o escopo.** p21 tomou o zero de indenização com flag falsa como resposta financeira da PAR. p22 encontrou um problema real de entrada, `tipo_escala=None`, em fechamento e espelho. p37 fixou o zero com flag falsa até na pausa batida. São evidências de teste e implementação, subordinadas aos avais e à lei viva. A solução para `None` preserva os chamadores e retira a leitura financeira da flag da PAR. [app/docs/LEIS.md:62,79–82,138] [x_avais.txt:7–10,15] [app/ponto/tests/test_intervalo_universal.py:60–86] [app/ponto/services/fechamento.py:1050–1051] [app/ponto/services/espelho.py:1204–1216] [app/ponto/tests/test_par_pelo_turno_p18.py:15–40] [nao verificado]

## 2. Valores

A matriz abaixo isola a apuração sobre **a mesma geometria julgada**. Usei 720 min entre as pontas externas, pausa curta de 45, inteira de 60 e cadastro de 60 quando presente. “Sem intervalo” é zero declarado, com a flag ainda disponível na escala. Um template que cai na duração padrão de 60 pertence à coluna **duração**. “Normal” é `MotorComercial`. No Partido, a pausa fechada separa os blocos, de modo que o vão já saiu do trabalhado e o desconto adicional é zero. [app/ponto/juiz_batida.py:136–184] [app/escala/models.py:108–110] [app/ponto/motor_calculo_v2.py:3233–3269,3381–3395,3494–3521,3749–3777]

Cada célula dá **(trabalhado, desconto, indenização, HE)**. A seta indica **base → árvore**. A coluna **A** usa o primeiro valor de cada célula, sobre os pares e o dia julgados pela PAR. A base foi reconstruída pelo lado removido do diff fornecido. Identidade Git e execução da matriz [nao verificado]. [x_avais.txt:5,10,15] [app/ponto/motor_calculo_v2.py:2016–2084,3053–3092,3268–3293,3509–3549 (base, lado removido de x_diff_motor.patch)]

- **`H(t,s)`** é a HE comum do ramo. Sem cauda, feriado ou C9, calcula-se o excesso de `t` sobre **`P + min(s,Q)`**, onde `P` é o limite do ramo e `Q` é o intervalo que o previsto já descontou. Até o teto de tolerância do ramo, HE zero. Na base e em A, `s` é a intra **indenizada**. Na árvore é `intra_suprimida`, mesmo quando a flag zera a indenização. No normal, `P` vem dos marcos no mensal. No 12×36 vem do previsto do dia, por par ou jornada conforme a versão. No Partido vem do previsto, com os ramos próprios da régua de excedente. [app/ponto/motor_calculo_v2.py:2098–2118,3330–3376,3633–3657,3904–3934] [app/ponto/motor_calculo_v2.py:2016–2040 (base, lado removido de x_diff_motor.patch)]
- As células de **uma ponta** valem quando as duas bordas externas fecham e a marca solta fica no miolo, sem formar pausa. Se a marca muda o fecho ou o dia, é preciso usar os pares efetivamente julgados. Sem fechar o dia, os quatro totais do dia ficam **[nao verificado]**. A pergunta do miolo segue o corte 424. Na INTERVALO, sem resposta ou com recusa indeniza-se o déficit. Resposta validada que materializa 60 de gozo leva ao caso inteiro. A árvore da PAR exige as duas pontas para transportar uma pausa da ata ao motor. [app/docs/CORTES.md:424] [app/docs/LEIS.md:83,158] [app/ponto/juiz_batida.py:378–435] [app/ponto/motor_calculo_v2.py:779–812]

| Pausa | Flag | Cadastro | Normal e 12×36, cada ramo com seu `H` | Partido comum | A |
|---|---|---|---|---|---|
| Curta | True | Janela | `(675,45,15,H(675,15))` | `(675,0,15,H(675,15))` | Base |
| Curta | False | Janela | `(675,45,15,H(675,15)) → (675,45,0,H(675,15))` | `(675,0,15,H(675,15)) → (675,0,0,H(675,15))` | Base |
| Curta | True | Duração | `(675,45,15,H(675,15))` | `(675,0,15,H(675,15))` | Base |
| Curta | False | Duração | `(675,45,15,H(675,15)) → (675,45,0,H(675,15))` | `(675,0,15,H(675,15)) → (675,0,0,H(675,15))` | Base |
| Curta | True | Sem intervalo | `(675,45,15,H(675,15))` | `(675,0,15,H(675,15))` | Base |
| Curta | False | Sem intervalo | `(675,45,15,H(675,15)) → (675,45,0,H(675,15))` | `(675,0,15,H(675,15)) → (675,0,0,H(675,15))` | Base |
| Inteira | True e False | Janela | `(660,60,0,H(660,0))` | `(660,0,0,H(660,0))` | Base |
| Inteira | True e False | Duração | `(660,60,0,H(660,0))` | `(660,0,0,H(660,0))` | Base |
| Inteira | True e False | Sem intervalo | `(660,60,0,H(660,0))` | `(660,0,0,H(660,0))` | Base |
| Uma ponta | True | Janela | `(720,0,60,H(720,60))` | `(720,0,0,H(720,0))` | Base |
| Uma ponta | False | Janela | `(720,0,60,H(720,60)) → (660,60,0,H(660,0))` | `(720,0,0,H(720,0))` | Base |
| Uma ponta | True | Duração | `(720,0,60,H(720,60))` | `(720,0,0,H(720,0))` | Base |
| Uma ponta | False | Duração | `(720,0,60,H(720,60)) → (660,60,0,H(660,0))` | `(720,0,0,H(720,0))` | Base |
| Uma ponta | True | Sem intervalo | `(720,0,60,H(720,60))` | `(720,0,0,H(720,0))` | Base |
| Uma ponta | False | Sem intervalo | `(720,0,60,H(720,60)) → (720,0,0,H(720,60))` | `(720,0,0,H(720,0))` | Base |
| Não batida | True | Janela | `(720,0,60,H(720,60))` | `(720,0,0,H(720,0))` | Base |
| Não batida | False | Janela | `(720,0,60,H(720,60)) → (660,60,0,H(660,0))` | `(720,0,0,H(720,0))` | Base |
| Não batida | True | Duração | `(720,0,60,H(720,60))` | `(720,0,0,H(720,0))` | Base |
| Não batida | False | Duração | `(720,0,60,H(720,60)) → (660,60,0,H(660,0))` | `(720,0,0,H(720,0))` | Base |
| Não batida | True | Sem intervalo | `(720,0,60,H(720,60))` | `(720,0,0,H(720,0))` | Base |
| Não batida | False | Sem intervalo | `(720,0,60,H(720,60)) → (720,0,0,H(720,60))` | `(720,0,0,H(720,0))` | Base |

As linhas de pausa fechada pressupõem reconhecimento pelo juiz, inclusive no Partido sem janela cadastrada. O **60 de piso** neste exemplo vem de jornada acima de 360. Cadastro ausente por inteiro, `tipo_escala=None`, é outro caso: nos ramos contínuos com par julgado de 720, a árvore registra déficit de 60 e indeniza zero, enquanto a base apura 60 de intra pelo fato. DNA sem modo também é outro caso. O zero devolvido pela ata com a causa `dna sem modo de intervalo` não declara ausência de intervalo. [app/escala/models.py:6–21] [app/ponto/turnos.py:478–513] [app/ponto/motor_calculo_v2.py:2120–2189,3494–3521] [app/ponto/juiz_batida.py:403–434] [app/ponto/tests/test_intervalo_universal.py:77–86]

Três limites da matriz importam para os REDs:

- **12×36 previsto líquido de 660 e `Q=60`.** Com pausa de 45, `675 − (660+15)=0`. Sem batida na base, `720 − (660+60)=0`. Com desconto sintético de 60 na árvore, `660 − 660=0`. Os três dão HE zero, embora as duas últimas contas publiquem trabalhado e intra distintos. Com previsto bruto de 720 e `Q=0`, **731 − 720 = 11 de HE**. [app/ponto/motor_calculo_v2.py:2098–2118,3330–3339] [app/ponto/tests/test_he_intra_dobrada.py:77–112] [app/ponto/tests/test_o280_bateria_da_lei.py:5448–5461]
- **Piso e tolerância.** A base usa o mínimo legado e corta déficit de até 10; `60−59=1` dá **zero na PAR** e **1 na INTERVALO**. Com cadastro de 30, gozo de 20 e piso legado de 60, a PAR dá **40** e a INTERVALO **10**. O par marcado de 2 min fica abaixo do piso de gozo de 15: gozo **0**, intra de **60** na figura com devido 60. [x_avais.txt:4,9–10] [app/docs/LEIS.md:80] [app/ponto/turnos.py:445,478–513] [app/ponto/tests/test_intra_tolerancia.py:35–50] [app/ponto/tests/test_bug100_intra_da_autoridade.py:87–100]
- **Geometria da PAR.** No caso 10, a árvore e A dão **583 trabalhados**, contra **540 na base**, com **43** de cauda fora da base da HE. No 14 a base separa as pontas, e A fecha com **540 trabalhados, 0 desconto, 0 intra, 0 HE automática**, C9 **540/480** e **300** pendentes. O devido de 60 atualmente exigido no 14 vem da régua acrescentada para C9. [x_avais.txt:15] [app/docs/LEIS.md:117] [app/ponto/tests/test_par_pelo_turno_p14.py:119–124] [app/ponto/tests/test_par_pelo_turno_p1.py:197–221] [app/ponto/motor_calculo_v2.py:1984–2008,3252–3257]

## 3. Cura mínima

| Sítio | Mudança |
|---|---|
| `MotorBase._intra_minima`, `_intervalo_cadastrado_do_dia`, `_pausa_pre_assinalada`, `_publicar_intervalo` | Restaurar a conta `PerfilApuracao` ou `max(cadastro do motor, piso pelo previsto/fato)` e o limiar legado **déficit > 10**. Usar o dia julgado para consultar o previsto. Retirar a releitura financeira por dia introduzida em `_intervalo_cadastrado_do_dia`, o piso especial do C9, a leitura da flag e a fabricação de gozo por janela ou duração. O leitor cadastral do construtor já existe. Manter os campos consumidos a jusante, preenchidos pela mesma apuração restaurada. [app/ponto/motor_calculo_v2.py:970–986,1000–1007,2120–2189] [app/ponto/calculador/alimentacao.py:629–632] |
| `Motor12x36.calcular_periodo` e `MotorComercial.calcular_periodo` | Restaurar os gatilhos legados. 12×36 desconta gozo quando o integral passa de 360 e mede devido quando a base passa de 360. Comercial desconta gozo acima de 240 e mede devido quando a base líquida passa de 360. Desconto integral e desconto na base usam o respectivo recorte. Preservar a geometria fechada de C9 e o recorte da pausa real. Plantão e `Motor12x36ComEscala` herdam pelo delegante. [app/ponto/motor_calculo_v2.py:3233–3277,3732–3782,4059–4077] [app/ponto/motor_calculo_v2.py:3053–3098,3509–3555 (base, lado removido de x_diff_motor.patch)] |
| `MotorTurnoPartido.calcular_periodo` e `.calcular_mes` | Retirar a valoração especial do par único C9 e restaurar, nos blocos ordinários, a conta da base por vão elegível do mesmo turno, publicada no sucessor. Preservar os vãos já ausentes do trabalho, as pausas reais e o carimbo geométrico no C9. O agregado de déficit num único portador pertence à INTERVALO. [app/ponto/motor_calculo_v2.py:3397–3441,3494–3521] [app/ponto/motor_calculo_v2.py:3268–3293 (base, lado removido de x_diff_motor.patch)] [app/docs/LEIS.md:154] | [nao verificado]
| `_limite_com_suprimido`, `calcular_mes` e releitura | O limite volta a somar **intra indenizada**, limitado ao desconto do previsto. A releitura deve receber o mesmo valor da origem, inclusive no recorte de HE comum que exclui C9. Retirar `_dias_com_pausa_batida` e `_escala_do_calculo` se ficarem sem leitores após a retirada. Conservar `_carimbar_segmento`, o desconto real, a indisponibilidade explícita quando falta dia julgado e o único carimbo `periodo.c9 = par.c9`. [app/ponto/motor_calculo_v2.py:2098–2118,2192–2201,2703–2724,2803–2809,2906–2923] [app/ponto/calculador/periodo.py:835] [app/ponto/calculador/alimentacao.py:629–632] |

- **HE de dois pares:** depende dos minutos líquidos e do limite publicado, portanto a cura pode corrigir seus insumos. O agrupamento, o consumo único do previsto, a faixa única de 120 e a escolha de versão são independentes da leitura da flag. No RED de limite, `(640−20)+180=800`, `660+min(40,30)=690`, **110 de HE**. Os 40 continuam sendo produzidos pela conta legada `60−20`, inclusive se a fixture for bancada com flag falsa. [app/ponto/motor_calculo_v2.py:3321–3376] [app/ponto/tests/test_he_12x36_por_jornada.py:149–169] [nao verificado]
- **C9 e cauda da L-097:** o C9 nasce em `turnos.py` e o mensal o transcreve. Seu recorte de HE depende de **pausa real e vão sem trabalho**, que ficam. No controle da cauda C9, **300−60=240** pendentes ou autorizados. No Partido com vão curto, **300−10=290**, sem contar os 10 como gozo. A dobra usa a intra efetivamente indenizada no período. K1 continua **500−30=470** trabalhados e **470−30=440** de dobra, mais **30** de intra. [app/ponto/turnos.py:1572–1579] [app/ponto/motor_calculo_v2.py:1645–1689,1984–2008,2074–2096,2915–2923] [app/ponto/tests/test_par_pelo_turno_p1.py:318–350,526–552] [app/ponto/tests/test_feriado_um_juiz_porta.py:405–419]
- **L-084:** usa as duas pontas reais contra os marcos do dia julgado. A retirada da pré-assinalação e do piso especial de C9 não retira esses insumos. Preservar também o veto da L-097 quando falta previsto, a consulta confirmada e a recusa de feriado. [app/docs/LEIS.md:117–119] [app/ponto/motor_calculo_v2.py:1739–1783,1824–1866,2367–2394]

## 4. Testes [nao verificado]

**Gabaritos a corrigir ou levar com a regra da INTERVALO, mantendo cada método.** As contas abaixo são leitura estática. O censo de falhas da suíte após a cura [nao verificado]. [x_avais.txt:5,10,15] [app/docs/LEIS.md:138,159] [nao verificado]

| Método na cópia | Gabarito pela decisão A |
|---|---|
| `test_intra_batida_de_45min_com_cadastro_false_registra_a_supressao` | `(devido,suprimido,intra) = (60,15,15)`, pois **60−45=15**. [app/ponto/tests/test_intra_tolerancia.py:45–50] |
| `test_pausa_batida_de_45_min_publica_15_suprimidos_e_le_a_flag` | Nos contínuos e no Partido em dois blocos, **675 trabalhados**, **15 intra nas duas flags**, desconto **45/45/0** por ramo. No subcaso Partido C9, manter o fecho e os **675** com **45** de pausa geométrica. O par único C9 carece do sucessor exigido pela valoração da base do Partido. O gabarito que exige nova intra nesse par pertence à INTERVALO. [app/ponto/tests/test_par_pelo_turno_p36.py:93–116] [app/ponto/motor_calculo_v2.py:3494–3521] |
| `test_motor_publica_desconto_e_so_indeniza_com_a_flag` | **30 nas duas flags**. Os trabalhados ficam **540−30=510** e **840−30=810**. Conservar desconto **30**, HE automática **0** nas figuras e as duas lavras. [app/ponto/tests/test_par_pelo_turno_p18.py:15–40] |
| `test_pausa_colada_na_entrada_efetiva_e_a_mesma_do_motor` | Controle `False` passa de `(20,40,0)` a **`(20,40,40)`**. Trabalho **800−20=780**, base **720−20=700**, limite **660+40=700**, HE **0**. [app/ponto/tests/test_ramo2b_c2h_saida.py:265–285] |
| `test_duracao_sem_par_sem_previsao_nao_indeniza`, `test_intervalo_suprimido_sem_escala_nao_indeniza`, `test_pausa_cadastrada_so_por_duracao_desconta_60_sem_batida`, `test_duracao_do_template_desconta_sem_posicionar_a_pausa` | **720 trabalhados, 0 desconto, 60 intra** no par de 12 h sem gozo. Janela de pausa vazia. No método com duas flags, o gabarito de `True` já está certo. [app/ponto/tests/test_intervalo_universal.py:53–86] [app/ponto/tests/test_par_pelo_turno_p36.py:118–135] [app/ponto/tests/test_par_pelo_turno_p30.py:37–49] |
| `test_pre_assinalada_sai_da_jornada_sem_indenizacao`, `test_janela_pre_assinalada_com_cadastro_false`, `test_sem_pausa_com_cadastro_false_nao_indeniza`, `test_lavra_zero_intra_com_cadastro_false` | Para os pares de 720, **720/0/60**. Na lavra são **1 h** de intra. No controle com previsto líquido de 660, **HE 0**, pois `720−(660+60)=0`. [app/ponto/tests/test_par_pelo_turno_p25.py:14–30] [app/ponto/tests/test_he_intra_dobrada.py:106–112] [app/ponto/tests/test_bug100_intra_da_autoridade.py:138–143] [app/ponto/tests/test_dia_pago_soma.py:182–189] |
| `test_janela_pre_assinalada_so_desconta_dentro_do_par`, `test_o_12x36_desconta_a_pausa_batida_do_par_curto`, `test_pausa_do_dia_vence_template_e_preserva_piso` | No primeiro, spans **600/375/540**, desconto **0**, intra **75** em cada e janela vazia. No segundo, **330/0/0**, pois 330 não passa do gatilho de 360. No terceiro, ficha **90**, gozo **30**, déficit **60**, trabalhado **510−30=480**. As expectativas de pré-assinalação e do devido novo seguem para a INTERVALO. [app/ponto/tests/test_par_pelo_turno_p30.py:27–65] [app/ponto/tests/test_par_pelo_turno_p25.py:32–49] [app/ponto/motor_calculo_v2.py:3053–3092,3530–3549 (base, lado removido de x_diff_motor.patch)] |
| `test_continuos_conservam_a_geometria_c9`, `test_c9_com_janela_preserva_a_intra_do_calculo_avulso`, `test_partido_publica_intervalo_no_par_unico_do_c9` | Primeiro: **840/0/60**, HE automática **0**, mantendo **840/780** do C9. Segundo: caso 14 **devido/intra 0/0**, mantendo **540/480**. Terceiro: manter **540−10=530**, **290** pendentes e **410** noturnos, com **0 desconto de intra**. Retirar a exigência de **60** de intra no par único do Partido. [app/ponto/tests/test_par_pelo_turno_p5.py:67–83] [app/ponto/tests/test_par_pelo_turno_p1.py:186–221] [app/ponto/tests/test_par_pelo_turno_p25.py:51–70] |
| `test_virada_le_o_fecho_da_vespera_apos_pausa_sem_volta` e `test_RED7_a_cauda_chega_ao_DiaPago` | Na figura de virada que mantém os dois pares em D, retirar os 60 sintéticos: **240+300=540** nas duas ordens. No RED7, **295+746=1.041** trabalhados, sem o desconto sintético de 60. Manter as pontas, a cauda e a prova de HE zero na figura. O caso distinto de **jornada nova na troca** segue a L-132, **240 em D e 300 em D+1**. [app/ponto/tests/test_par_pelo_turno_p1.py:383–399] [app/ponto/tests/test_ramo2b_turno_que_cruza.py:112–119,296–313] [app/docs/LEIS.md:155] |
| `test_pausa_pre_assinalada_sai_do_noturno_sem_indenizacao`, `test_dobra_com_cadastro_false_desconta_pausa_sem_indenizar`, `test_V1_cadastro_false_dobra_sem_indenizar`, `test_12x36_em_dobra_com_cadastro_false_tem_intra_zero` | No noturno 12×36, **420 noturnos de relógio, 0 desconto e 60 intra**. Na dobra 21–07, **0 desconto, 60 intra e 9 h de HE100 noturna**, conforme o controle de mesmo par sem pausa. Na dobra 07–16, **540−60=480** de dobra e **60 intra**. Na dobra de 12 h, **720−60=660** de dobra e **60 intra**. [app/ponto/tests/test_noturno_desconta_intervalo.py:65–72] [app/ponto/tests/test_v3_dobra_split_noturno_porta.py:86–103] [app/ponto/tests/test_feriado_sem_limite_do_suprimido.py:381–390] [app/ponto/tests/test_s6_intermitente_feriado.py:168–188] |
| `test_RED_noturno_legal_da_fatia_6x1_e_lido_nas_duas_lavras`, `test_o_cadastro_false_che

[truncado em 20000 de 29687 caracteres]

## 12/12 20:46 · sessao f164b901b3de · EMENDA-V3-1212-2015 · verificador · origem=Code

RESUMO: bloqueia 3 | proximo: corrigir escopo da triagem, registro do B3 e RESUMO com portao pendente | onde: .claude/skills/cura-e-selos/SKILL.md:42

## 1. Gravado contra o texto conferido

| Item | O que ficou na cópia |
|---|---|
| **(a) CLAUDE.md 7b** | Igual ao bloco conferido. Classificação por caminho para o rito e o B3 do merge, bloqueio por achado, prova pela porta de produção ou por dado real, dúvida bloqueante e destinos do saldo. `CLAUDE.md:158–170` |
| **(b) CODEX 5(b)** | Igual ao bloco conferido. A sessão registra classe, motivo e destino, anexa a triagem quando há opus final e abre volta de cura por achado com `N > 0`. O contexto de 5(d) na cópia diz `[nome]`, onde o diff raspado mostra `[nome]`. `.claude/skills/cura-e-selos/SKILL.md:41–49` |
| **(c) Verificador** | Iguais as duas substituições. Dinheiro remete aos itens 1 e 2, inclusive ESPELHO-ONLINE e a guarda aplicável. A triagem fica no corpo e o handback começa por `APROVADO` ou `REPROVADO`. `.claude/agents/verificador.md:17–26` |
| **(d) RESUMO** | Igual ao bloco conferido. A verificação de obra ganhou os quatro formatos com fila, inclusive `vermelho` para outro portão reprovado. A conferência de aval mantém `verde\|vermelho`. `.claude/skills/codex-e-agentes/SKILL.md:61–69` |
| **(e) Lápide 73 e selo** | Gravados o item (1) histórico e o literal retirado da 7b. O ID entrou no `.ref` de regras. Em memória, os 874 hashes bateram com o composto das 16 skills e do `CLAUDE.md`. Retirar `Duvida bloqueia.` produziu uma linha faltante. `app/docs/LAPIDES.md:817–826` · `bin/tests/claude_md_regras.ref:59` · `bin/tests/claude_md_linhas.ref:764` · `bin/tests/test_claude_md_regras_preservadas.sh:116–128` |

## 2. Três bloqueios

1. **Achado fora do escopo pode sumir antes de chegar ao ESMERIL.** O corte manda conferir **cada** achado. O 5(b) restringe a conferência ao escopo de 5(e), e a redação anterior incluía expressamente “fora do escopo” na triagem entregue ao opus. Um achado recebido sobre um sítio alheio ao diff e aos seus leitores e escritores pode ficar sem registro. A instrução precisa mandar triar todo achado recebido e aplicar os destinos do saldo depois de verificar os bloqueios. `x_corte.txt:1` · `CLAUDE.md:162–170` · `.claude/skills/cura-e-selos/SKILL.md:42–50` · `app/docs/PISTA.md:126–135`
2. **Falta ligar a triagem nova ao registro que o B3 conta.** O 5(b) manda registrar classe por item. O disjuntor espera um veredito `procedente` ou `descartado` por **chamada**, vindo do escritor da trilha. Antes, fila aparecia explicitamente entre os descartados. Com a redação nova, um achado verdadeiro destinado à fila pode ser registrado como `procedente` e contar indevidamente para o B3. É preciso explicitar o registro por chamada e como uma chamada só com fila entra nele. `x_corte.txt:1` · `.claude/skills/cura-e-selos/SKILL.md:42–47` · `app/docs/PISTA.md:126–128` · `bin/disjuntor.py:153–154` · `bin/disjuntor.py:1563–1566` · `bin/disjuntor.py:1694–1696` · `bin/disjuntor.py:1843–1851`
3. **O formato de obra deixa sem saída a pré-verificação limpa com outro portão pendente.** Com `N=M=0`, `verde` exige todos os portões verdes e `vermelho` exige uma reprovação. A inteira pode estar aguardando vez, inclusive com `rc 75`, que a skill distingue de vermelho. É preciso dizer quais portões o `verde` da pré-verificação atesta. `.claude/skills/codex-e-agentes/SKILL.md:61–65` · `.claude/skills/cura-e-selos/SKILL.md:38–48` · `.claude/skills/suite-e-pistas/SKILL.md:20–25`

## 3. PROIBIDOS, PRONTO e leitores

- **PROIBIDOS preservados no delta.** Os sete caminhos do diff deixam `bin/mao_unica.py` e `bin/disjuntor.py` intactos. DINHEIRO 1 e exportada continuam nas regras vivas, e a inteira verde continua exigida antes do pouso e do opus final. O juiz classificou os sete caminhos como mão dupla por caminho. O rito pétreo ainda exige opus final e `APROVA-DIFF`, e os `.ref` sob `bin/` acionam a cobrança do recibo antes da decisão de B3 por caminho. `x_corte.txt:1` · `CLAUDE.md:171–174` · `CLAUDE.md:301` · `.claude/skills/dinheiro-e-exportacao/SKILL.md:20–39` · `.claude/skills/cura-e-selos/SKILL.md:47–54` · `bin/mao_unica.py:220` · `bin/disjuntor.py:2378–2390` · `bin/disjuntor.py:2460`
- **PRONTO parcial.** A redação, a lápide e as referências do selo estão na cópia. O corte específico manda o opus construir e exige o rito pétreo completo. A chamada real da conferência, a autoria do commit indicado, a execução do selo de host, o recibo final, o pouso e a primeira aplicação em INTERVALO, DIA, SAÍDA, FOLHA, PAR e HOOK-STOP-9G estão **[nao verificado]**. A cópia registra a HOOK v13 com LAÇO já disparado. `x_corte.txt:1` · `CLAUDE.md:297–301` · `app/docs/RELATO.md:3688`
- **Leitores da primeira linha.** A conferência de aval continua legível pelo código, que exige prova da chamada real para gravar verde. O B3 continua lendo `APROVADO` ou `REPROVADO` na primeira linha do handback e o selo no corpo. Na prosa, `onde:` continua disponível ao LAÇO, `verde | fila 0` implica `N=0` e `achado`, `bloqueia` ou `vermelho` abrem o corpo. A colheita ainda reúne os demais insumos no mesmo Bash. `bin/disjuntor.py:3595–3605` · `bin/disjuntor.py:772–788` · `CLAUDE.md:212–218` · `.claude/skills/codex-e-agentes/SKILL.md:61–69` · `.claude/skills/relato-e-pendentes/SKILL.md:33–38`

## 4. Regras vivas e decisão de um achado

A cobertura explícita de “fora do escopo” é a perda de regra operacional do bloqueio 1. O motivo do improcedente, o reexame pelo opus, a lista quando não há opus e o pós-mortem continuam escritos. No restante do conjunto das skills, os portões específicos continuam aplicáveis, inclusive o vermelho de contrato em 20/20, a bateria de cálculo e o smoke de front. `.claude/skills/cura-e-selos/SKILL.md:42–59` · `.claude/skills/estrutural/SKILL.md:13–14` · `.claude/skills/validacao-do-calculo/SKILL.md:14–16` · `.claude/skills/front-ui/SKILL.md:14–17`

Para os casos centrais, a pessoa consegue decidir: bug no caminho provado por porta real ou dado real volta à cura. Reprodução só em memória com ausência de produtor demonstrada segue para o saldo, desde que nenhum outro motivo bloqueie. Produtor incerto bloqueia. Órfão da volta sai no mesmo commit, CADASTRO e BATIDA vão ao admin, e só saldo elegível de ESTRUTURA vira fatia da mesma obra. Para um achado qualquer, ainda falta resolver a fronteira de escopo e o registro no B3 descritos acima. `CLAUDE.md:162–170` · `.claude/agents/verificador.md:19–21` · `.claude/skills/cura-e-selos/SKILL.md:42–50` · `bin/disjuntor.py:1563–1566`

## 12/12 20:45 · sessao bb1925e19c29 · INTERVALO-ABAIXO-DO-MINIMO-1112-0912 · verificador · origem=Code

RESUMO: bloqueia 2 | proximo: cobrir a virada com segundos e medir a pausa longa só no leitor autorizado | onde: app/escala/models.py:774

Os 12 blobs conferem com os prefixos do diff fornecido. O anexo registra **167 testes verdes** na c37 e os REDs nas portas contra base, c34 e c35. A cópia veio sem `.git`. A identidade integral dos commits, a suíte inteira, a leitura final e o resultado dos mutantes estão [nao verificado]. `x_diff_base_c37.patch:1` · `x_red_recorte.txt:1` [nao verificado]

## BLOQUEIO

1. **D2/D7 — uma jornada de quase 24 h pode virar zero na guarda e sumir do quadro.** Contraexemplo por leitura: 12x36 com padrão fixo de `08:00–17:00` e pausa de 60 min, flag desligada e HPD de domingo `07:00:59–07:00:00` sem pausa. O HPD aceita segundos. Como as pontas são diferentes, `_jornada_bruta_cadastro()` toma a diferença modular dos minutos e obtém zero. A passagem nova corta esse dia antes do piso. Para o gerador, a saída é anterior à entrada no relógio e cai em **D+1**. O aceite já existia na base. O diff deixa descoberta a correção exigida por D2, e a projeção nova omite a ocorrência pelo mesmo caminho. Admin e POST do wizard podem fornecer o HPD, e o `save()` permite gravar o cadastro abaixo do piso sem aviso. Dinheiro errado, alteração de exportada e ocorrência na sonda [nao verificado]. `app/escala/models.py:214` · `app/escala/models.py:751` · `app/escala/models.py:771` · `app/escala/models.py:829` · `app/escala/models.py:873` · `app/escala/servico_jornada.py:104` · `app/ponto/management/commands/gerar_celulas.py:67` · `app/escala/admin.py:19` · `app/escala/views_wizard.py:53` · `app/escala/services/cadastro_tipo.py:267` · `x_diff_base_c37.patch:1`

2. **Aval de desenho — a guarda ainda reconstrói a pausa longa.** O padrão fixo e o HPD calculam os minutos no modelo e depois sobrescrevem o resultado com `intervalo_cadastrado()` na faixa longa. O juiz de piso continua único, mas a medição longa tem duas implementações executadas. A aritmética inline era da base. A duplicação da medição para a mesma decisão nasce no diff. Admin, wizard e derivação passam pela guarda, e o quadro passa pelos mesmos medidores. Para os pares tipados, as duas fórmulas dão o mesmo número, e essa duplicação por si só não grava dinheiro, célula nem exportação. `x_aval_desenho_1225.txt:1` · `app/escala/models.py:616` · `app/escala/models.py:644` · `app/escala/models.py:749` · `app/escala/models.py:865` · `app/ponto/juiz_batida.py:153`

## Decisões e testemunhas

| Decisão | Estado na c37 |
|---|---|
| **D1** | **Entregue quanto à ordem e aos motivos da base.** Semanal → entradas do HPD na ordem do mapa → piso do padrão → geometria original → tipo base e hierarquia → colisão → geometria do segundo par → piso novo. As testemunhas cobrem ordem do mapa, `'01'`, par explícito em folga e padrão explícito sob HPD válido. O buraco de jornada longa está em D2. `app/escala/models.py:349` · `app/escala/models.py:721` · `app/escala/tests/test_hpd_art71.py:47` · `app/escala/tests/test_hpd_art71.py:107` · `app/escala/tests/test_hpd_art71.py:169` · `app/escala/tests/test_hpd_art71.py:191` |
| **D2** | **Parcial.** O corte antecede o calendário. A guarda seleciona HPD ou padrão, admite qualquer weekday nos dois ciclos e mede zero no fixo sem janela ou a duração declarada no modo duração. A virada com segundos escapa. Testes de modo, domingo de 24x48 e 361/360 sem par. `app/escala/models.py:826` · `app/escala/models.py:841` · `app/escala/tests/test_intervalo_piso_art71_cadastro.py:104` · `app/escala/tests/test_intervalo_piso_art71_cadastro.py:226` · `app/escala/tests/test_hpd_art71.py:150` |
| **D3** | **Entregue.** Dispensa só 60. Os testes conferem 59 no padrão e HPD, e 14/15 aos 360 com flag. `app/escala/models.py:619` · `app/escala/tests/test_intervalo_piso_art71_cadastro.py:44` · `app/escala/tests/test_intervalo_piso_art71_cadastro.py:190` · `app/escala/tests/test_hpd_art71.py:87` |
| **D4** | **Entregue quanto ao resultado dos pares.** Soma 30+29 e 30+30 no longo, conserva a medição do primeiro no curto e restringe a segunda geometria aos dois pares. Os testes cobrem segundo isolado, virada, contiguidade, sobreposição, inversão, saída do turno e retorno à entrada. A duplicação da medição fica no bloqueio 2. `app/escala/models.py:648` · `app/escala/models.py:694` · `app/escala/models.py:783` · `app/escala/tests/test_intervalo_piso_art71_cadastro.py:291` · `app/escala/tests/test_intervalo_piso_art71_cadastro.py:321` · `app/escala/tests/test_intervalo_piso_art71_cadastro.py:354` · `app/escala/tests/test_intervalo_piso_art71_cadastro.py:492` · `app/escala/tests/test_intervalo_piso_art71_cadastro.py:549` |
| **D5** | **Entregue para valores que chegam à validação.** Há testemunhas para erro do campo no Admin, no POST de edição e no `full_clean()` fixo, para as quatro pontas. HPD inválido recebe o motivo de conversão antes do piso do item. `app/escala/models.py:355` · `app/escala/models.py:379` · `app/escala/models.py:730` · `app/escala/tests/test_intervalo_piso_art71_cadastro.py:479` · `app/escala/tests/test_intervalo_piso_art71_cadastro.py:607` · `app/escala/tests/test_intervalo_piso_art71_cadastro.py:620` · `app/escala/tests/test_hpd_art71.py:210` |
| **D6** | **Entregue.** Um derivador atende ao formulário antes da validação e ao `save()`. O POST distingue o modo enviado, a recusa de 59 e de duração zero, e a gravação em `fixo`. `app/escala/admin.py:9` · `app/escala/models.py:234` · `app/escala/models.py:963` · `app/escala/tests/test_intervalo_piso_art71_cadastro.py:443` |
| **D7** | **Parcial.** DP e alias `dp_rh`, modo gravado, data local, pontas inclusivas, um tipo por PK e isolamento dos casos ilegíveis cobertos. Fica a ocorrência omitida no bloqueio 1. `app/escala/views.py:121` · `app/colaboradores/mixins.py:78` · `app/escala/alimentacao.py:227` · `app/relatorios/pendencias.py:138` · `app/relatorios/tests/test_intervalo_piso_art71_cadastro.py:191` · `app/relatorios/tests/test_intervalo_piso_art71_cadastro.py:202` · `app/relatorios/tests/test_intervalo_piso_art71_cadastro.py:217` · `app/relatorios/tests/test_intervalo_piso_art71_cadastro.py:235` · `app/relatorios/tests/test_intervalo_piso_art71_cadastro.py:339` |
| **D8** | **Entregue.** Corpo e docstring históricos, número e fonte com e sem data, O62 com `celula.data` e leitor de dia preservados. `app/ponto/juiz_batida.py:136` · `app/ponto/juiz_batida.py:161` · `app/ponto/juiz_batida.py:417` · `app/escala/models.py:987` · `app/ponto/tests/test_o62_pausa_sem_marco_no_dia.py:157` · `app/ponto/tests/test_o62_pausa_sem_marco_no_dia.py:188` · `app/ponto/tests/test_o62_pausa_sem_marco_no_dia.py:231` |
| **D9** | **Entregue como recorte.** Escrita parcial, legado, SDF, CCT, motor e células seguem na fila. D10 trata a colisão canônica. Reposição byte a byte das fixtures da c14 [nao verificado]. `x_contrato_brief_c35.md:30` · `x_aval_desenho_1225.txt:1` · `x_diff_base_c37.patch:1` |
| **D10** | **Entregue.** Colisão nas duas ordens, inclusive com pares iguais. O 59 recebe primeiro o motivo do piso. Com dispensa, vem o erro de forma. Inteiro isolado e nulo interno têm controles próprios. `app/escala/models.py:381` · `app/escala/models.py:762` · `app/escala/tests/test_intervalo_piso_art71_cadastro.py:138` · `app/escala/tests/test_intervalo_piso_art71_cadastro.py:166` · `app/escala/tests/test_intervalo_piso_art71_cadastro.py:650` |
| **D11** | **Entregue.** Os seis valores falsos são gravados e relidos com o mesmo tipo. O nulo dentro de mapa conserva a recusa de forma e a presença no leitor operacional. `app/escala/models.py:716` · `app/escala/models.py:728` · `app/escala/tests/test_hpd_art71.py:226` · `app/escala/tests/test_intervalo_piso_art71_cadastro.py:650` |
| **D12** | **Entregue.** Padrão integral explícito julgado com zero ou sete HPDs. Admin, wizard e derivação recusam 59 e gravam 60. A derivação cobre flag e padrão sem janela sob sete HPDs. O GET exige uma ocorrência por tipo. `app/escala/models.py:822` · `app/escala/models.py:859` · `app/escala/tests/test_intervalo_piso_art71_cadastro.py:248` · `app/escala/tests/test_intervalo_piso_art71_cadastro.py:414` · `app/escala/tests/test_intervalo_piso_art71_cadastro.py:527` · `app/relatorios/tests/test_intervalo_piso_art71_cadastro.py:303` |
| **D13** | **Entregue.** O GET acusa a semanal de 5 h com `'0,1,'`. O wizard grava o mesmo CSV na edição curta, e o leitor direto conserva o `ValueError`. `app/relatorios/pendencias.py:144` · `app/relatorios/tests/test_intervalo_piso_art71_cadastro.py:261` · `app/escala/tests/test_intervalo_piso_art71_cadastro.py:565` |
| **D14** | **Entregue.** HPD fixo sem par e flag desligada recusa 361 por 0/60 e grava 360. Há RED registrado na base. `app/escala/models.py:830` · `app/escala/tests/test_intervalo_piso_art71_cadastro.py:226` · `x_red_recorte.txt:3` |
| **D15** | **Entregue quanto ao recorte da c36.** Seu delta de produção se limita ao integral explícito e ao diagnóstico semanal. `x_diff_c35_c36.patch:1` · `app/escala/models.py:822` · `app/relatorios/pendencias.py:144` |
| **D16** | **Entregue.** O código de 17 caracteres cabe no limite de 20. A metade de 361 exige a mensagem de intervalo e a de 360 grava com o mesmo código. A asserção de mensagem é por substring. `app/escala/models.py:47` · `app/escala/tests/test_intervalo_piso_art71_cadastro.py:226` |
| **D17** | **Entregue.** Dois colaboradores em 08/12, chaves distintas das de 07/12, e os dois tipos no GET de 11/12. O teste confere as duas linhas e uma ocorrência em cada. `app/escala/models.py:1186` · `app/relatorios/tests/test_intervalo_piso_art71_cadastro.py:15` · `app/relatorios/tests/test_intervalo_piso_art71_cadastro.py:145` · `app/relatorios/tests/test_intervalo_piso_art71_cadastro.py:303` |
| **D18** | **Entregue.** Os casos acrescentados na c36 têm códigos dentro do limite, chaves e datas distintas no GET e POSTs que chegam às asserções. As outras mudanças no HPD qualificam chamadas pelo módulo. O recorte c37 registra zero erros de preparo. `app/escala/tests/test_intervalo_piso_art71_cadastro.py:248` · `app/escala/tests/test_intervalo_piso_art71_cadastro.py:414` · `app/escala/tests/test_intervalo_piso_art71_cadastro.py:527` · `app/escala/tests/test_intervalo_piso_art71_cadastro.py:590` · `app/relatorios/tests/test_intervalo_piso_art71_cadastro.py:261` · `app/escala/tests/test_hpd_art71.py:44` · `x_red_recorte.txt:1` |
| **D19** | **Entregue.** O delta c36→c37 muda três linhas de preparo em dois testes. Produção e valores das asserções são iguais entre as duas voltas. `x_diff_c36_c37.patch:1` · `app/escala/tests/test_intervalo_piso_art71_cadastro.py:228` · `app/relatorios/tests/test_intervalo_piso_art71_cadastro.py:307` |

## Fecho do laudo c35 e FILA

- **Os três bloqueios da c35 estão fechados nos casos do laudo.** D12 fecha o padrão integral coberto, D13 fecha a omissão da semanal curta, e o relatório registra `FAIL` nos cinco alvos da c34 e nos dois testes do escalar contra a base. Na c35, registra os REDs das três portas do integral e dos dois GETs. O anexo traz nomes e contagens. Os textos efetivamente emitidos por cada subcaso histórico estão [nao verificado]. A lacuna de prova era da entrega, sem produtor de dados ou efeito de escrita. `x_laudo_c35.md:7` · `x_red_recorte.txt:3` · `app/escala/tests/test_intervalo_piso_art71_cadastro.py:549` · `app/escala/tests/test_intervalo_piso_art71_cadastro.py:607` · `app/escala/tests/test_intervalo_piso_art71_cadastro.py:620`
- **CSV, escrita parcial e legado.** A base já permitia o CSV curto com vírgula final e já podia falhar ao lê-lo. `'0,7'` ainda pode falhar no rótulo antigo de uma variante. A reclassificação ainda grava só `tipo_base`. Wizard e reclassificação são portas na árvore. Dinheiro errado, alteração de exportada e ocorrência na sonda [nao verificado]. Saneamento, meio par, escrita fora de `save()` e ampliação do piso de 15 seguem na fila do contrato. `app/escala/tests/test_intervalo_piso_art71_cadastro.py:565` · `app/escala/models.py:438` · `app/escala/models.py:1001` · `app/templates/escala/tipos_lista.html:116` · `app/escala/services/cadastro_tipo.py:136` · `x_contrato_laco_c34.md:48`
- **Geometria do HPD, SDF, CCT e dia de vínculo.** A falta de geometria do HPD é herdada. D3 abre, por contrato, o aceite de uma pausa indenizável de 30 min fora do turno que a base já aceitaria com 60 min. Admin pode produzir essa combinação, e o gerador pode gravar os marcos fora de ordem em dia trabalhado. Dinheiro errado e exportada [nao verificado]. SDF, CCT e trocas do dia real ficam na fila. `app/escala/admin.py:19` · `app/escala/models.py:619` · `app/escala/models.py:742` · `app/ponto/management/commands/gerar_celulas.py:62` · `app/ponto/portas/celula.py:337` · `x_contrato_laco_c34.md:47`

## Chamadores, campos e consequências

| Percurso | Quem escreve, quem lê e com qual referência |
|---|---|
| **Cadastro** | Wizard, Admin, cópia, derivação e aceite de folga chegam a `save()` → `full_clean()` → `clean()`. Admin e `save()` são os chamadores do derivador de modo. Hierarquia, prazo bruto, tipagem, colisão e geometria têm chamadas internas. O teste W6x1 também chama diretamente o validador do HPD. As recusas barram a escrita antes de trocar o cadastro ou vínculo. `app/escala/services/cadastro_tipo.py:309` · `app/escala/services/cadastro_tipo.py:379` · `app/escala/services/cadastro_tipo.py:391` · `app/escala/services/cadastro_tipo.py:425` · `app/chamados/services/limbo_folgas.py:92` · `app/escala/admin.py:9` · `app/escala/models.py:378` · `app/escala/models.py:963` · `app/escala/tests/test_w6x1_horario_por_dia.py:43` |
| **Pontas, pausas, modo e flag** | O wizard grava pontas e pares em hora civil, duração em minutos, HPD por weekday e ciclo/CSV/folga. O Admin também recebe a flag booleana. `save()` grava o modo derivado. A cópia leva escalares e CSVs e usa os defaults dos campos omitidos. A derivação clona o tipo e aplica ajustes. `marcos_do_dia()` e `pausas_do_dia()` leem o dia do turno, e `montar_dna()` congela marcos, modo e `minutos_jornada`. A ata lê a flag booleana. O wizard deriva jornada líquida na criação aplicável. A guarda mede jornada bruta pelas pontas. `app/escala/services/cadastro_tipo.py:207` · `app/escala/services/cadastro_tipo.py:231` · `app/escala/services/cadastro_tipo.py:263` · `app/escala/services/cadastro_tipo.py:281` · `app/escala/services/cadastro_tipo.py:391` · `app/escala/models.py:328` · `app/escala/models.py:774` · `app/ponto/management/commands/gerar_celulas.py:88` · `app/ponto/juiz_batida.py:438` |
| **Quadro e vigência** | `lista_tipos_escala()` é a porta de `escalas_intervalo_abaixo_do_minimo()` → `_intervalos_a_conferir()` → `violacoes_intervalo_piso_legal()`. Lê `tipo_escala`, `data_inicio`, `data_fim` e `ativa` da porta de vínculos, pela data civil local. Exibe código, descrição, editabilidade, weekday e minutos declarados e de piso. O quadro só lê. `app/escala/urls.py:12` · `app/escala/views.py:121` · `app/relatorios/pendencias.py:138` · `app/escala/alimentacao.py:227` · `app/colaboradores/services/vinculo.py:292` · `app/colaboradores/services/vinculo.py:842` · `app/templates/escala/tipos_lista.html:40` |
| **Leitores históricos e dinheiro** | Motor, calculador, alimentação, `diff_calculador` e leitura inicial da ata continuam com `intervalo_cadastrado()` sem dia e com o relógio histórico. O62 passa a data da célula. Cadastro × realidade, motor e retenção de folha continuam consumidores da ata. Para o mesmo dado gravado, esses caminhos dão a mesma resposta. Uma escrita aceita pode chegar à regeneração existente. A porta barra o dia exportado e o download usa o TXT gravado. Diferença efetiva de folha, espelho ou competência exportada [nao verificado]. `app/ponto/motor_calculo_v2.py:664` · `app/ponto/motor_calculo_v2.py:935` · `app/ponto/calculador/periodo.py:514` · `app/ponto/calculador/alimentacao.py:471` · `app/ponto/calculador/alimentacao.py:579` · `app/ponto/management/commands/diff_calculador.py:170` · `app/ponto/juiz_batida.py:375` · `app/ponto/juiz_batida.py:417` · `app/escala/services/cadastro_realidade.py:300` · `app/folha/export.py:1276` · `app/ponto/portas/celula.py:332` · `app/folha/views.py:549` |

**Sonda e HTTP 500.** A sonda traz 407 tipos, 48 mapas sem conteúdo aberto, 63 flags e um tipo com dois pares. Os pares do `548` somam 170 min, mas a sonda não dá as pontas atuais do turno. Do `590`, dá `fixo`, duração zero e flag desligada. Um cadastro válido da sonda que passe a recusar, a equivalência `590`/`157` e os efeitos em produção estão [nao verificado]. `x_sonda_prod_1606.txt:2` · `x_sonda_prod_1606.txt:8` · `x_sonda_prod_1606.txt:24` · `x_sonda_prod_1606.txt:33`

A recusa por piso vira mensagem no wizard, na cópia e no aceite de folga. A derivação propaga a exceção ao comando antes da troca do vínculo. O Admin valida no formulário e depois chama `save()` sem captura local. Um POST em que **só** essa segunda validação recuse está [nao verificado]. Há um 500 herdado por leitura: na criação pelo wizard com base comercial ou turno partido, um escalar como `abc` pode quebrar o cálculo da jornada antes do `full_clean()`. A porta captura `ValidationError` e esse caminho produz `ValueError` antes de gravar. `app/escala/views_wizard.py:108` · `app/escala/views.py:159` · `app/chamados/services/limbo_folgas.py:91` · `app/escala/services/escala_auto_executor.py:101` · `app/escala/management/commands/ajustar_escalas_auto.py:95` · `app/escala/admin.py:24` · `app/escala/services/cadastro_tipo.py:285`

**Mecanismos.** Há uma tabela de pisos e um derivador de modo. A escrita semanal longa chama o leitor tolerante de conjunto, enquanto o quadro usa o leitor estrito existente para diagnosticar CSV. O `except` de produção acrescentado contra a base está na projeção autorizada do DP. A captura e o fallback históricos de `intervalo_cadastrado()` permanecem no ramo antigo. A segunda-feira fixa serve à consulta por weekday e a entrada em `DECLARADAS` é lida pelo censo de datas. A duplicação da medição longa está no bloqueio 2. `app/escala/models.py:6` · `app/escala/models.py:415` · `app/escala/models.py:820` · `app/escala/models.py:845` · `app/escala/models.py:1001` · `app/relatorios/pendencias.py:144` · `app/relatorios/pendencias.py:158` · `app/ponto/juiz_batida.py:165` · `app/core/datas_cravadas.py:39` · `app/core/datas_cravadas.py:130`

## Mutantes e asserções

- **Sobrevivente por inspeção:** retirar apenas a delegação do HPD longo em `models.py:753` deixa a medição inline produzir o mesmo valor. As asserções de número e mensagem continuam satisfeitas. Também fica descoberta no recorte a mutação que salta **só** o domingo de 12x36 na guarda nova. O caso de domingo sem janela usa 24x48, e o teste histórico de domingo de 12x36 mede marcos de um HPD de 360 min. Execução desses mutantes [nao verificado]. `app/escala/models.py:751` · `app/escala/models.py:841` · `app/ponto/juiz_batida.py:158` · `app/escala/tests/test_hpd_art71.py:150` · `app/escala/tests/test_w12x36_hpd.py:36`
- **N6 tem agora testemunha direta.** A mutação de `<= 360` para `<= 361` na guarda nova faria o `save()` de 361 passar e falhar na asserção de recusa. O teste de 361 com par explícito, sozinho, fica verde sem passar por essa guarda. O aceite de `'00'` fica verde com um mutante que ignore a entrada. A testemunha negativa da chave legada está no 59/60 de `'01'`. Mortes observadas de M1–M12 e N1–N7 [nao verificado]. `app/escala/models.py:830` · `app/escala/tests/test_intervalo_piso_art71_cadastro.py:190` · `app/escala/tests/test_intervalo_piso_art71_cadastro.py:226` · `app/escala/tests/test_hpd_art71.py:12` · `app/escala/tests/test_hpd_art71.py:169`
- **Asserções da base.** O antigo `full_clean()` positivo foi substituído por gravação, releitura e `full_clean()` da chave já textual. O O62 conserva 90/60 e fonte e passa a distinguir o override de 15 do escalar de 60. O `suppress(AttributeError)` fica dentro de `assertRaises(ValidationError)`, portanto uma exceção histórica engolida faz a asser

[truncado em 20000 de 20270 caracteres]

## 12/12 20:37 · sessao b712f4f84366 · CADEIA-DO-CONTRATO-20 · leitura · origem=Code

RESUMO: achado 2 | proximo: medir os erros de leitura em A e B | onde: CLAUDE.md:225

## A · TIPO-NA-FONTE item 3

**Já faz?** O histórico registra `4533b5ae6` como pouso do instrumento do item 1. O código confirma a diferença de escopo. `leitores_de_chave.py` é um censo AST, declara a contagem como cota inferior e deixa a catraca de execução para o item 3. Rodei `--contar-crus CelulaDia.ata` nesta cópia. Saiu com código 2 porque `PARAMS` ainda aponta para `_orfas_da_ata`, função que já saiu. O diff Git do commit está [nao verificado]. [app/docs/RELATO-ARQUIVO.md:55724] [bin/leitores_de_chave.py:2] [bin/leitores_de_chave.py:78] [bin/leitores_de_chave.py:822]

O leitor em uso já conserva PK, instante e razão quando lavrados. Para legado, conserva a multiplicidade por hora, declara `DESCONHECIDA` e só associa pelo minuto quando resta uma ocorrência e uma batida candidata. O consumidor que recebe o mapa de atas pode buscar a grade viva quando falta foto. O item 3 ainda pede um tipo fechado com estados nomeados, a migração das leituras cruas, uma porta de escrita das sobras e os dois selos com mutantes. Hoje `sobras_da_ata` devolve uma lista, inclusive `[]` quando falta foto, e chamado e plantio ainda abrem as chaves da ata. [app/escala/services/leitor_celula.py:242] [app/escala/services/leitor_celula.py:278] [app/escala/services/leitor_celula.py:314] [app/chamados/juizes.py:580] [app/chamados/services/materializacao.py:471] [app/docs/BACKLOG.md:2105]

**Quanto afeta?**

| Recorte | O que a medida confirma |
|---|---|
| **09 e 10** | **1.528 dias** com diferença só em `supra`, sendo **889** em competência com TXT. A projeção acrescenta a razão legada `DESCONHECIDA` ao detalhe que antes trazia as horas. A lista de horas usada pelo juiz de batida ficou igual. A versão da lavra que grava razão começa na comp 11. Os 889 dias contam exposição à competência, e o efeito observado é de apresentação. [x_medida.txt:5] [x_medida.txt:18] [x_medida.txt:54] [x_medida.txt:62] [x_medida.txt:86] [x_medida.txt:93] [app/ponto/services/cartorio.py:161] [app/ponto/supra_juiz.py:565] |
| **11** | Zero diferenças nos leitores da sonda. O desalinhamento ata/DNA aparece mesmo com `A_diff=0` e é outro contador. [x_medida.txt:29] [x_medida.txt:30] [x_medida.txt:69] [x_medida.txt:70] [x_medida.txt:98] [x_medida.txt:99] [app/ponto/juiz_batida.py:282] |
| **12** | **Dois dias, um colaborador (`col992`), empresa 2**, sem TXT nessa competência. A lista de horas muda de ordem. Com zero ocorrências sem PK, a projeção conseguiu casar cada hora crua com uma ocorrência detalhada, pois uma hora excedente criaria uma ocorrência sem PK. `esmeril=0` confirma a mesma cardinalidade. O detalhamento é ordenado pelo instante na origem. A sonda acusou a lista devolvida por `juiz_batida`, a lista de marcas entregue ao plantio e a lista do diagnóstico de `supra`. [x_medida.txt:42] [x_medida.txt:43] [app/escala/services/leitor_celula.py:247] [app/escala/orfa_classe.py:82] [app/ponto/services/esmeril_espelho.py:132] |

**Retratação, pergunta, folha e TXT.** O texto de `supra` pode mudar onde o diagnóstico é apresentado. O código `BATIDA_ORFA_FORA_TOLERANCIA` pertence ao veredito `discordante`. A retratação pela lavra procura os códigos de `cobranca_indevida`, e a retenção lê o código do protesto. Em dezembro, a guarda de plantio reordena as marcas por minuto antes da atribuição. A permutação das mesmas horas preserva o resultado da guarda. O motor e a exceção de pausa da folha leem bordas, papéis, intervalo e batidas apuráveis. O fechamento que desconta a sobra do turno aberto já usa o leitor de sobras vinculadas e compara instantes em um conjunto. **As diferenças observadas não demonstram erro em retratação, pergunta, folha ou TXT.** A associação real das sobras legadas às batidas candidatas, incluindo o minuto ambíguo da comp 10, e o efeito integral nos consumidores seguem [nao verificado]. [app/escala/models.py:1622] [app/ponto/supra_juiz.py:603] [app/folha/export.py:1368] [app/ponto/propositor.py:138] [app/ponto/propositor.py:254] [app/ponto/motor_calculo_v2.py:680] [app/ponto/motor_calculo_v2.py:708] [app/folha/export.py:1276] [app/ponto/services/fechamento.py:1244] [app/ponto/juiz_dia_aberto.py:12] [x_medida.txt:17]

**Cabe na origem?** A identidade e o instante ausentes ficaram no legado medido de 09/10, preservado pelo horizonte da lavra. A ata nova já recebe os dois, mas ainda publica duas representações da sobra. `ata_do_dia` grava as horas e a contagem da grade e monta a lista detalhada em seguida. Os dois dias de dezembro mostram por que o trabalho na origem continua tendo objeto: publicar uma única ordem e uma única multiplicidade. A sonda não estabelece que esse resíduo justifica uma obra pela entrada. Falta medir o vínculo da sobra legada com a batida real, o resultado dos leitores aplicáveis e o dinheiro exportado. [app/docs/LEIS.md:147] [app/ponto/services/cartorio.py:773] [app/ponto/services/cartorio.py:807] [app/ponto/services/cartorio.py:1605] [x_medida.txt:42] [x_medida.txt:43] [CLAUDE.md:225]

**FALTA MEDIR** — ENTRADA-DE-OBRA e horizonte da lavra. [CLAUDE.md:225] [app/docs/LEIS.md:147]

## B · LASTRO-FAIXA-SEM-DEFAULT

**Já faz?** `fatos_do_periodo` já é o juiz comum, e o cartório já grava a resposta na ata. `faixa_de` ainda devolve `atestado` para qualquer código omitido do mapa. A sonda encontrou **17 de 26 tipos ativos** nessa situação. Faltam a faixa explícita dos ativos, a recusa nomeada do código fora do mapa, o contador de cobertura com caso que morde e o tratamento dos gravados legados. A execução em produção de um vigia com esse contador está [nao verificado]. [app/ponto/precedencia.py:52] [app/ponto/precedencia.py:76] [app/ponto/precedencia.py:259] [app/ponto/services/cartorio.py:2384] [x_medida.txt:3] [app/docs/BACKLOG.md:2243]

**Quanto afeta?** Foram **1.074 colaborador-dias de 305 colaboradores distintos** em que retirar um código muda o vencedor. **397 dias** estão em competências com TXT. O contrafactual pode deixar outro vencedor ou deixar o dia sem fato. A medida agrega essas respostas. Ela também conta ausência não rejeitada no juiz, enquanto o leitor de falta do TXT exige ausência aprovada. [x_medida.txt:6] [x_medida.txt:19] [x_medida.txt:31] [x_medida.txt:44] [x_medida.txt:55] [x_medida.txt:63] [x_medida.txt:71] [x_medida.txt:81] [x_medida.txt:87] [x_medida.txt:94] [x_medida.txt:100] [x_medida.txt:107] [x_medida.txt:111] [app/ponto/precedencia.py:273] [app/ponto/precedencia.py:379] [app/folha/export.py:82]

A regra comum aos códigos abaixo é **férias > afastamento > faixa atestado > feriado efetivo > folga > trabalho**. Férias e afastamento presentes já vencem o fallback. Feriado que só entra no pagamento fica fora da disputa pelo tipo do dia. O juiz mantém o código vencedor em `tipo_do_dia`, separado de `faixa`. A tela pode usar o efeito pelo código, e a revisão de chamados de feriado e folga lê a faixa diretamente. [app/ponto/precedencia.py:45] [app/ponto/precedencia.py:369] [app/ponto/precedencia.py:396] [app/ponto/status_dia.py:308] [app/chamados/services/feriado_reavaliar.py:34]

| Código | Quando há erro ou dependência |
|---|---|
| `folga` | **Erro de faixa confirmado para pelo menos um colaborador.** A ausência 5356, `col993`, empresa 2, comp 11, entrou no juízo e a substituição por `folga → folga` mudou uma resposta, em competência sem TXT. O fallback põe a folga acima de feriado efetivo. Com outra folga, pode mudar o motivo declarado. Contra trabalho previsto, a folga continua vencendo com a faixa `folga`. O concorrente exato da 5356 segue [nao verificado]. [x_medida.txt:41] [app/docs/BACKLOG.md:2104] [app/ponto/precedencia.py:60] [app/ponto/precedencia.py:379] [app/ponto/precedencia.py:511] |
| `falta` | **Erro de classificação se vence num dia que a escala declara sem jornada.** A L-089 e a própria porta explicitam esse caso, e a grade conserva a folga. Em trabalho previsto, retirar uma falta válida e voltar a `trabalho` é dependência. O número de dias da medida com falta vencedora **e** sem jornada segue [nao verificado]. O TXT tem um caminho que merece o cruzamento direto: o bloco de falta recebe as datas aprovadas pelo catálogo, inclusive sem consultar a precedência nesse trecho. [app/docs/LEIS.md:123] [app/ponto/precedencia.py:536] [app/escala/utils.py:1328] [app/folha/export.py:169] [app/folha/export.py:844] |
| `abono`, `aviso_home_office`, `licenca_luto`, `treinamento` | O catálogo da cópia os declara abonáveis. Sobre trabalho previsto, tirar a cobertura pode devolver `trabalho` corretamente. Em dia sem jornada, a L-089 veda efeito de abono. A política da faixa para o fato gravado e a ocorrência de efeito financeiro indevido nesses cruzamentos seguem [nao verificado]. A política atual de precedência prevê que uma ausência humana vença feriado e folga. [app/ponto/catalogo/ausencias.py:95] [app/ponto/precedencia.py:48] [app/docs/LEIS.md:123] |
| `declaracao` | O catálogo a declara abonável e parcial. Em trabalho previsto, a cobertura pode coexistir com o restante da jornada. O crédito parcial abate atraso do próprio dia. A combinação em que o fallback teria tomado indevidamente o dia inteiro, e seu efeito no TXT, seguem [nao verificado]. [app/ponto/catalogo/ausencias.py:96] [app/ponto/catalogo/ausencias.py:288] [app/escala/utils.py:1346] [app/ponto/services/fechamento.py:1228] |
| `saida_antecipada` | O catálogo a declara parcial e sem abono. A folha apura o desvio em horas na 8069. Usar o vencedor da precedência como supressão da jornada inteira seria outra decisão. A sonda mediu a dependência do vencedor. Supressão ou desconto indevido nos casos medidos seguem [nao verificado]. [app/ponto/catalogo/ausencias.py:91] [app/folha/export.py:400] [app/escala/utils.py:1346] |
| `tipo18`, `tipo19`, `tipo21`, `tipo22`, `tipo23`, `tipo26` | A medida viu ocorrências, mas o alias só identifica o cadastro. A faixa correta, inclusive se algum deveria ficar junto de `afastamento` ou `folga`, segue [nao verificado]. `atraso`, `tipo25` e `tipo27` aparecem entre os ativos sem mapa, sem linhas `B_tipo` na medida fornecida. [x_medida.txt:3] [x_medida.txt:25] [x_medida.txt:28] [x_medida.txt:40] [x_medida.txt:78] [app/ponto/models.py:580] |

**Contagem confirmada:** o piso é **1 colaborador com classificação divergente**, no caso 5356. O total de colaboradores com resposta errada e o total com dinheiro errado já exportado estão [nao verificado]. Para fechar os dois números, o cruzamento mínimo é por **colaborador e dia**, com código, estado da ausência, fatos concorrentes, jornada prevista, vencedor atual e vencedor pela regra explícita. Nos casos exportados, junte a retenção, a lavra de `DiaPago` e o TXT entregue. Para falta sem jornada, a data no registro `11` da rubrica 8792 permite localizar o débito no arquivo. Para rubrica mensal, compare o TXT por colaborador e rubrica, com retenção e valores recalculados sobre os insumos da entrega. O TXT arquivado preserva a saída. A sonda fornecida não traz a fotografia dos insumos daquele ato. [x_medida.txt:41] [app/ponto/precedencia.py:387] [app/folha/export.py:224] [app/folha/export.py:795] [app/folha/export.py:1302] [app/ponto/models.py:318] [app/folha/models.py:75]

**Cabe na origem?** Uma guarda em `gravar_tipo_ausencia` pode impedir novas ativações sem faixa. A porta hoje salva os campos recebidos, e o modelo cadastra efeito, parcialidade e atividade. A precedência consulta um mapa de código separado. A guarda prospectiva deixa os gravados sujeitos ao fallback, inclusive o `folga` legado. Aviso ao DP pode encaminhar a correção de um cadastro ou lançamento específico. A resposta dos gravados continua dependendo da regra de leitura. [app/ponto/services/ausencia.py:1761] [app/ponto/models.py:574] [app/ponto/models.py:608] [app/ponto/precedencia.py:76] [app/docs/BACKLOG.md:3370]

**FALTA MEDIR** — ENTRADA-DE-OBRA, L-089 e o contrato de faixa explícita. [CLAUDE.md:225] [app/docs/LEIS.md:123] [app/docs/BACKLOG.md:2243]

## O 19/20 neste hash

**Chamado × um juiz por pergunta já está verde** em `app/core/contratos_estruturais.py:269`. O aval de 07/12 levantou a dependência de A e B. As duas exceções estão vazias no código: `PENDENTES['chamado']` e `JUIZES_POR_VARREDURA`. O RELATO registra o merge e deploy de `a0311aab1`. Para `1b3a42487`, registra correção de teste da obra de cron e a inteira verde da c26. A atribuição do diff exato aos hashes fica [nao verificado], pois a cópia está sem metadados Git. [app/core/contratos_estruturais.py:265] [app/core/juizes.py:491] [app/config/crons.py:2170] [app/config/crons.py:2235] [app/docs/RELATO.md:1169] [app/docs/RELATO.md:3887] [app/docs/RELATO.md:3898]

**Falta turno/marcos × um juiz por pergunta.** Contei **49 sítios `J` em 44 linhas** do registro, expandindo os ordinais como `_registro()` faz. Para 20/20, é preciso zerar `DIVIDA_DIA_DA_BATIDA`, migrando os juízos paralelos para a autoridade do dia da batida ou retirando os sítios que deixaram de julgar. As classes `P` e `E` ficam fora dessa dívida. Com as duas exceções da célula vazias, o selo permite declarar `verde=True`, e o placar conta o vigésimo verde. [app/ponto/tests/test_contract_no_batida_date.py:151] [app/ponto/tests/test_contract_no_batida_date.py:427] [app/ponto/tests/test_contract_no_batida_date.py:572] [app/ponto/turnos.py:3036] [app/core/contratos_estruturais.py:225] [app/core/contratos_estruturais.py:1058] [app/core/tests/test_selo_contratos_estruturais.py:81] [nao verificado]

## Sonda B para `bin/sonda_leitura.sh`

Passe o `.py` ao envelope. O bloco usa uma transação `REPEATABLE READ, READ ONLY`, um núcleo no Python, zero workers paralelos na consulta e alarme de 150 s. `comb` conta concorrentes e vencedor atual para todos os códigos. `erro` calcula os dois contrafactuais fundamentados acima. `txt_8792_sem_jornada_atual` cruza as datas efetivamente exportadas com a jornada da fotografia atual. Para os demais códigos, a faixa aprovada e a prova de dinheiro histórico continuam [nao verificado]. Compilei a sintaxe em memória. Execução no banco e tempo de ponta a ponta [nao verificado]. O envelope exige um arquivo do chamador e mantém a própria trilha. [bin/sonda_leitura.sh:54] [bin/sonda_leitura.sh:84] [bin/sonda_leitura.sh:216] [bin/sonda_leitura.sh:245] [app/ponto/precedencia.py:259] [app/folha/export.py:224]

```python
import logging
import os
import signal
import sys
from collections import defaultdict
from datetime import date
from itertools import groupby
from unittest.mock import patch


def prazo(*_):
    print("completa=0 prazo=1", flush=True)
    raise SystemExit(124)


def erro(_tipo, _valor, tb):
    while tb.tb_next:
        tb = tb.tb_next
    print(f"completa=0 erro_linha={tb.tb_lineno}", flush=True)


signal.signal(signal.SIGALRM, prazo)
signal.setitimer(signal.ITIMER_REAL, 150)
sys.excepthook = erro
sys.dont_write_bytecode = True
logging.disable(logging.CRITICAL)
os.sched_setaffinity(0, {min(os.sched_getaffinity(0))})

from django.db import connection, transaction
from django.db.models import Q

from colaboradores.models import Colaborador, Empresa
from core import feriados
from escala.alimentacao import celulas_do_periodo, escalas_do_periodo, folgas_do_periodo
from folha.export import datas_no_periodo, janela_competencia, partes_da_linha
from folha.models import ExportacaoDominio, anotar_vigencia
from ponto import precedencia as p
from ponto.catalogo.ausencias import CATALOGO, descontam_vigentes
from ponto.models import Ausencia, DiaPago, TipoAusencia

ANO, MESES, EMPRESAS = 2026, (9, 10, 11, 12), (2, 3, 4)


def chave(fato):
    return fato["tipo_do_dia"], fato["faixa"]


def concorrentes(resposta, tipo):
    fatos = resposta["fatos"]
    faixas = {p.faixa_de(t) for t in fatos["ausencias"] if t != tipo}
    if fatos["feriado"]:
        faixas.add("feriado_so_pagamento" if fatos["feriado_so_no_pagamento"] else "feriado")
    if fatos["folga_lancada"] or resposta["era_dia_previsto"] is False:
        faixas.add("folga")
    if resposta["era_dia_previsto"] is True:
        faixas.add("trabalho")
    return "+".join(sorted(faixas)) or "nenhum"


def executa():
    if connection.vendor != "postgresql" or connection.schema_name != "juliani":
        raise RuntimeError
    cont = defaultdict(set)
    erros = set()
    txt = set()
    with transaction.atomic(), connection.cursor() as cur:
        cur.execute("SET TRANSACTION ISOLATION LEVEL REPEATABLE READ, READ ONLY")
        cur.execute("SET LOCAL max_parallel_workers_per_gather = 0")
        cur.execute("SET LOCAL statement_timeout = '10s'")
        aliases = {t: f"tipo{pk}" for pk, t in TipoAusencia.objects.values_list("pk", "codigo")}
        aliases.update({t: t for t in (*CATALOGO, "folga")})
        descontam = descontam_vigentes()

        for emp in Empresa.objects.filter(pk__in=EMPRESAS).order_by("pk"):
            janelas = {m: janela_competencia(emp, m, ANO) for m in MESES}
            ini = min(i for i, _ in janelas.values())
            fim = max(f for _, f in janelas.values())
            feriados_carga = feriados.carregar(ini, fim)
            falta_ro = set()
            erros_emp = set()
            qs = (Ausencia.objects.filter(colaborador__empresa=emp, data__lte=fim)
                  .exclude(status="rejeitada").exclude(tipo__in=tuple(p._FAIXA_DE_TIPO))
                  .filter(Q(data__gte=ini) | Q(data_fim__gte=ini) |
                          Q(data_fim__isnull=True, tipo__in=Ausencia.TIPOS_EM_ABERTO))
                  .only("colaborador_id", "tipo", "status", "data", "data_fim")
                  .order_by("colaborador_id", "data", "pk"))
            for cid, grupo in groupby(qs.iterator(chunk_size=1000), key=lambda a: a.colaborador_id):
                dias = defaultdict(set)
                aprovadas = defaultdict(set)
                for a in grupo:
                    for d in datas_no_periodo(a, ini, fim):
                        dias[d].add(a.tipo)
                        if a.status == "aprovada":
                            aprovadas[d].add(a.tipo)
                if not dias:
                    continue

                celulas = celulas_do_periodo([cid], ini, fim)
                geradoras = {c.escala_geradora_id for c in celulas.values()} - {None}
                vinculos = escalas_do_periodo(cid, ini, fim, mais=geradoras)
                foto = folgas_do_periodo([v.pk for v in vinculos], ini, fim) if vinculos else {}
                fer = feriados.feriados_do_colab(cid, ini, fim, carregados=feriados_carga,
                                                vinculos=vinculos, celulas=celulas)
                lancadas = p.folgas_lancadas_do_periodo(cid, ini, fim)
                gestor = Ausencia.objects
                filtro = gestor.filter

                def julgar(retirar_falta=False):
                    def consulta(*args, **kwargs):
                        linhas = filtro(*args, **kwargs)
                        return linhas.exclude(tipo="falta") if retirar_falta else linhas
                    with patch.object(p, "folgas_lancadas_do_periodo", lambda *_: lancadas):
                        with patch.object(gestor, "filter", consulta):
                            return p.fatos_do_periodo(
                                cid, ini, fim, feriados=fer, vinculos=vinculos,
                                folgas_foto=foto, celulas_geradoras=celulas)

                base = julgar()
                falta_ganha_sem_jornada = any(
                    chave(base[d])[0] == "falta" and base[d]["era_dia_previsto"] is False
                    for d in dias)
                sem_falta = julgar(True) if falta_ganha_sem_jornada else {}
                como_folga = {}
                if any("folga" in tipos for tipos in dias.values()):
                    with patch.dict(p._FAIXA_DE_TIPO, {"folga": "folga"}):
                        como_folga = julgar()

                for m, (i, f) in janelas.items():
                    prefixo = f"empresa={emp.pk} comp={ANO}-{m:02d}"
              

[truncado em 20000 de 23810 caracteres]

## 12/12 20:33 · sessao 22d74406d724 · SAIDA-NOTURNA-NO-DIA-CERTO · construtor · origem=Code

RESUMO: verde | proximo: Code executar os REDs Django e opus verificar a entrega | onde: app/chamados/services/competencia_trancada.py:134

- `competencia_trancada.py` consulta o juiz do dia antes de preencher as duas listas de respostas. A conversa entra em `fora_conversa`, e o dia já julgado é reaproveitado na leitura do toque do admin. A consulta ampla continua trazendo a conversa para o censo. `app/chamados/services/competencia_trancada.py:121` · `app/chamados/services/competencia_trancada.py:134` · `app/chamados/services/competencia_trancada.py:157`
- `test_a27_recusa_com_dono.py` cobre conversa respondida sozinha pelo ato e pelo `--apply`, competência mista com apenas a datada na Pauta e irmã pronta de 26/11 preservada até o POST Regularizar. O último caso confere o instante declarado na entrada gravada. `app/chamados/tests/test_a27_recusa_com_dono.py:785` · `app/chamados/tests/test_a27_recusa_com_dono.py:827` · `app/chamados/tests/test_a27_recusa_com_dono.py:686` · `app/chamados/tests/test_a27_recusa_com_dono.py:751`
- `test_saida_noturna_c35_sem_banco.py` carrega o juiz real do dia. Na c37, o PK da conversa entrou indevidamente na lista tanto sozinho quanto no cenário misto. Na candidata, os 18 testes em memória passaram e os 20 mutantes provocaram falhas de asserção em memória. Os 20 patches passaram em `git apply -p1 --check` na raiz da cópia. `app/chamados/tests/test_saida_noturna_c35_sem_banco.py:116` · `app/chamados/tests/test_saida_noturna_c35_sem_banco.py:229` · `app/chamados/tests/test_saida_noturna_c35_sem_banco.py:251` · `app/chamados/tests/test_cef_c1_sem_banco.py:298` · `app/mutantes_38/M01_fecho_sem_guarda_da_tranca.patch:1` · `app/mutantes_38/M20_consulta_descarta_conversa.patch:1`

Suite Django, RED/GREEN das portas com banco, SQL emitido e comportamento em produção [nao verificado]. Para M05–M08, a falha observada veio de uma prova avulsa em memória. A tabela aponta o teste Django correspondente. `app/chamados/tests/test_a27_recusa_com_dono.py:306`

| Mutante | Regra removida ou alterada | Teste que acusa | [nao verificado]
|---|---|---|
| M01 | Pula a guarda no fechamento pela tranca | `test_RED_tranca_rele_a_irma_fora_e_mede_so_o_que_fecha` · `app/chamados/tests/test_saida_noturna_c35_sem_banco.py:143` |
| M02 | Chama a guarda do fechamento sem janela | `test_RED_tranca_rele_a_irma_fora_e_mede_so_o_que_fecha` · `app/chamados/tests/test_saida_noturna_c35_sem_banco.py:143` |
| M03 | Mede disputas sem consultar a guarda | `test_RED_tranca_rele_a_irma_fora_e_mede_so_o_que_fecha` · `app/chamados/tests/test_saida_noturna_c35_sem_banco.py:143` |
| M04 | Grava ocorrência de foto mesmo quando a disputa fica aberta | `test_RED_recibo_da_foto_exige_fecho_efetivo_com_irma_pronta` · `app/chamados/tests/test_cef_c1_sem_banco.py:298` |
| M05 | Retira a ponta prevista do texto da pergunta sem par | `test_RED_nascimento_grava_o_dia_civil_da_ponta_e_preserva_a_identidade` · `app/chamados/tests/test_a27_recusa_com_dono.py:306` |
| M06 | Retira a geometria do texto da pergunta nominal | `test_RED_nascimento_grava_o_dia_civil_da_ponta_e_preserva_a_identidade` · `app/chamados/tests/test_a27_recusa_com_dono.py:306` |
| M07 | Soma um dia à ponta final que cai no dia do turno | `test_RED_nascimento_grava_o_dia_civil_da_ponta_e_preserva_a_identidade` · `app/chamados/tests/test_a27_recusa_com_dono.py:306` |
| M08 | Usa a lâmpada nominal como prova para a pergunta sem par | `test_RED_nascimento_grava_o_dia_civil_da_ponta_e_preserva_a_identidade` · `app/chamados/tests/test_a27_recusa_com_dono.py:306` |
| M09 | Descarta prontas de conversa na guarda | `test_RED_tranca_so_libera_a_irma_datada_dentro_da_janela` · `app/chamados/tests/test_saida_noturna_c35_sem_banco.py:157` |
| M10 | Descarta prontas com data nula na guarda | `test_RED_tranca_so_libera_a_irma_datada_dentro_da_janela` · `app/chamados/tests/test_saida_noturna_c35_sem_banco.py:157` |
| M11 | Descarta prontas de conversa e com data nula | `test_RED_tranca_so_libera_a_irma_datada_dentro_da_janela` · `app/chamados/tests/test_saida_noturna_c35_sem_banco.py:157` |
| M12 | Julga a conversa pronta pelo dia civil | `test_RED_tranca_so_libera_a_irma_datada_dentro_da_janela` · `app/chamados/tests/test_saida_noturna_c35_sem_banco.py:157` |
| M13 | Exige encerramentos para executar o `--apply` | `test_RED_apply_encaminha_resposta_ao_dp_sem_encerrar` · `app/chamados/tests/test_saida_noturna_c35_sem_banco.py:194` |
| M14 | Exige encerramentos para o gancho agir | `test_RED_ato_encaminha_resposta_ao_dp_sem_encerrar` · `app/chamados/tests/test_saida_noturna_c35_sem_banco.py:215` |
| M15 | Soma as respostas do DP em `acoes` | `test_RED_apply_encaminha_resposta_ao_dp_sem_encerrar` · `app/chamados/tests/test_saida_noturna_c35_sem_banco.py:194` |
| M16 | Libera a conversa pronta anterior à janela | `test_RED_conversa_pronta_com_dia_civil_anterior_segue_segurando_a_disputa` · `app/chamados/tests/test_saida_noturna_c35_sem_banco.py:181` |
| M17 | Insere a conversa nas duas listas antes do juiz | `test_RED_conversa_respondida_fica_fora_do_encaminhamento`, nos cenários só conversa e misto · `app/chamados/tests/test_saida_noturna_c35_sem_banco.py:229` |
| M18 | Libera a conversa pronta posterior à janela | `test_RED_conversa_pronta_com_dia_civil_posterior_segue_segurando_a_disputa`, em `medir` e `fechar` · `app/chamados/tests/test_saida_noturna_c35_sem_banco.py:251` |
| M19 | Filtra só no escritor da Pauta e mantém as listas misturadas | `test_RED_conversa_respondida_fica_fora_do_encaminhamento` · `app/chamados/tests/test_saida_noturna_c35_sem_banco.py:229` |
| M20 | Filtra `conversa=False` na consulta ampla e perde `fora_conversa` | `test_RED_conversa_respondida_fica_fora_do_encaminhamento` · `app/chamados/tests/test_saida_noturna_c35_sem_banco.py:229` |

Comando para o Code, a partir de `app/`. Inclui os REDs Django e os controles da c36 e c37. `app/manage.py:1` · `app/chamados/tests/test_a27_recusa_com_dono.py:207` · `app/chamados/tests/test_a27_recusa_com_dono.py:844` · `app/chamados/tests/test_a27_recusa_com_dono.py:885`

```bash
PYTHONDONTWRITEBYTECODE=1 python3 manage.py test \
  chamados.tests.test_a27_recusa_com_dono.SaidaNoturnaDiaCertoTest \
  chamados.tests.test_saida_noturna_c35_sem_banco.TrancaComIrmaProntaTest \
  chamados.tests.test_cef_c1_sem_banco.UploadTest
```

```text
Exclui respostas de conversa do encaminhamento da tranca ao DP

Classifica o dia pelo juiz existente antes de preencher as duas listas de
respostas. Conserva a conversa em fora_conversa e encaminha a resposta
datada ao DP mesmo quando a tranca tem zero encerramentos.

Cobre conversa respondida pelo ato e pelo --apply, competência mista e
a irmã pronta pedida após o corte até o POST Regularizar. Entrega M01 a
M20 reaplicáveis sobre a candidata.

OBRA: SAIDA-NOTURNA-NO-DIA-CERTO
LEI-AKITA: origem=competencia_trancada.medir, testemunha=_dia_de_turno_da_pergunta e respostas_sem_veredito, RED=pedido de ancora pelo modal + resposta + trancar_periodo e --apply, quem-mais-le=encerrar / disparar_no_ato / CLI / medir_frota, juizes novos=0, padrao=Single Source of Truth
```

## 12/12 20:31 · sessao 36e8bb505b69 · LIMPEZA-3-ORIGEM-1212-2010 · leitura · origem=Code

RESUMO: bloqueia 4 | proximo: conferir as provas na sessão e rodar o seco | onde: x_confere.md:1

O universo sai do Git no momento da execução. O nome e a branch dão indícios de obra. O `OBRA:` do HEAD, o `PROXIMO.md` e os briefs entram no cruzamento. O vínculo e a idade exigem registro de criação ou de lançamento inaugural com caminho exato e data completa. O script aceita essas referências por `--provas`, cruza cada uma com o arquivo na sessão e deixa `FICA` quando falta prova. O anexo de `mtime` fornece indícios. A ordem de criação, os vetos atuais e o tamanho do lote continuam [nao verificado]. (x_confere.md:29–31, bin/disjuntor.py:1500–1519,3132–3153,3203–3226)

O arquivo de provas é um insumo opcional de leitura e pode cobrir qualquer subconjunto do universo. A sessão precisa nele identificar as fontes que conferiu para visibilidade do host e para filas, retomadas e insumos fora da leitura local. A fila da pista tem consulta própria de estado. Sem essas provas, o relatório ainda mostra a triagem e registra os vetos de cobertura. A CRON tem pouso registrado em `8efc5be9a`, com deploy verde e efeito pendente. A retenção da c23 como prova entra separadamente. (bin/suite.sh:499–517, app/docs/RELATO.md:3824,3970, x_confere.md:29–35)

```python
#!/usr/bin/env python3
"""
Uso na sessão:
  python3 -IB seco.py --saida /caminho/novo.tsv [--provas /caminho/provas.json]

Formato do insumo de leitura. Cada FONTE é ["arquivo relativo ao repo vivo", linha].
Os campos com datas usam ISO 8601 com fuso. "criacao" aponta o registro
inaugural com o caminho absoluto e a hora. "data" aponta a linha que dá
a data completa desse evento. Pode ser a mesma FONTE.

{
  "copias": {
    "/caminho/wt-...": {
      "criada": "2026-12-12T18:02:00-03:00",
      "criacao": FONTE,
      "data": FONTE,
      "obras": {"ID-DA-OBRA": FONTE}
    }
  },
  "obras": {
    "ID-DA-OBRA": {"estado": "viva", "fonte": FONTE},
    "OUTRA-OBRA": {"estado": "pousada", "fonte": FONTE, "sha": "OID"}
  },
  "vetos": [
    {"copia": "/caminho/wt-...", "motivo": "pouso pendente", "fonte": FONTE} [nao verificado]
  ],
  "cobertura": {
    "inicio": "2026-12-12T18:00:00-03:00",
    "fim": "2026-12-12T18:05:00-03:00",
    "host": FONTE,
    "filas_e_insumos": FONTE
  }
}

A sessão confere o sentido das fontes: criação desta geração do caminho,
todas as obras do comboio, estado vigente (incluindo reabertura), host
inteiro e estado das filas/retomadas/insumos na janela declarada.
Referências sem caminho literal, como um plano ligado só por SHA ou por
receita, entram em "vetos" depois de resolvidas pela sessão.
Fundamento: x_confere.md:6-8,29-35; app/docs/RELATO.md:5198.
"""
import sys

sys.dont_write_bytecode = True

import argparse
import csv
import datetime as dt
import fcntl
import json
import os
import re
import stat
import subprocess
from collections import Counter, defaultdict
from pathlib import Path

R = Path("/home/ronald/saas-hasner")
MAIN = "refs/heads/main"
RESCALDO = "refs/rescaldo/1212"
OID = re.compile(r"[a-f0-9]{40}|[a-f0-9]{64}")
OBRA = re.compile(r"[A-Z0-9][A-Z0-9-]+")
POUSO = re.compile(r'^(Revert ")?(?:RE-)?POUSO ([A-Z0-9-]+)(?=\W|$)') [nao verificado]
CRIACAO = re.compile(
    r"\b(?:criad[oa]|nasceu|lançamento inaugural|lancamento inaugural)\b"
    r"|git\s+worktree\s+add\b", re.I
)
PENDENTE = re.compile(
    r"\bpouso\b.{0,80}\b(?:pendente|armad[oa]|aguarda|espera|a fazer)\b"
    r"|\b(?:pendente|aguarda|espera|falta)\b.{0,80}\bpouso\b", re.I
)
ENV = {k: v for k, v in os.environ.items() if not k.startswith("GIT_")}
ENV.update(GIT_OPTIONAL_LOCKS="0", GIT_NO_REPLACE_OBJECTS="1",
           GIT_NO_LAZY_FETCH="1", LC_ALL="C")
ERROS = (OSError, ValueError, KeyError, TypeError, IndexError,
         OverflowError, subprocess.SubprocessError)


def exige(ok, motivo):
    if not ok:
        raise ValueError(motivo)


def run(*argv, rc_ok=(0,)):
    r = subprocess.run(argv, capture_output=True, env=ENV, timeout=90)
    if r.returncode not in rc_ok or r.stderr:
        raise ValueError(
            f"{argv[0]} {argv[-1]} rc={r.returncode} "
            f"{os.fsdecode(r.stderr).strip()[:250]}"
        )
    return r.returncode, r.stdout


def git(p, *argv, rc_ok=(0,)):
    return run("git", "--no-pager", "-c", "core.fsmonitor=false",
               "-c", "core.untrackedCache=false", "-C", str(p), *argv,
               rc_ok=rc_ok)


def sondar(vetos, nome, fn, *args):
    try:
        return fn(*args)
    except ERROS as e:
        vetos[nome + "_falhou"].add(f"{type(e).__name__}: {e}")
        return None


def registro():
    dados = git(R, "worktree", "list", "--porcelain", "-z")[1]
    exige(dados.endswith(b"\0\0"), "registro incompleto")
    reg = {}
    for bloco in dados[:-2].split(b"\0\0"):
        campos = {}
        for item in bloco.split(b"\0"):
            chave, _, valor = os.fsdecode(item).partition(" ")
            exige(chave and chave not in campos, "campo ambíguo no registro")
            campos[chave] = valor
        p = campos.get("worktree", "")
        exige(os.path.isabs(p) and p not in reg, "caminho inválido ou repetido")
        reg[p] = campos
    exige(str(R) in reg, "raiz viva ausente do registro")
    return reg


def dentro(p, base):
    return p == base or p.startswith(base.rstrip("/") + "/")


def cita(texto, caminho):
    return re.search(r"(?<![\w./-])" + re.escape(caminho) + r"(?![\w.-])",
                     texto) is not None


def menciona(texto, p):
    return cita(texto, p) or re.search(
        r"(?<![\w.-])" + re.escape(Path(p).name) + r"(?![\w.-])", texto
    ) is not None


def identidade(s):
    return s.st_dev, s.st_ino


def assinatura(s):
    return (*identidade(s), s.st_size, s.st_mtime_ns, s.st_ctime_ns)


def ler(p, vistos):
    exige(p.resolve(strict=True) == p, f"fonte não canônica: {p}")
    with os.fdopen(os.open(p, os.O_RDONLY | os.O_NOFOLLOW | os.O_NONBLOCK),
                   "rb") as f:
        antes = os.fstat(f.fileno())
        exige(stat.S_ISREG(antes.st_mode), f"fonte não regular: {p}")
        texto = f.read().decode("utf-8")
        marca = assinatura(os.fstat(f.fileno()))
        exige(marca == assinatura(antes) == assinatura(p.lstat()),
              f"fonte mudou durante leitura: {p}")
    exige(vistos.setdefault(p, marca) == marca, f"fonte mudou: {p}")
    return texto


def fonte(ref, vistos, textos):
    arq, n = ref
    exige(type(n) is int and n > 0, f"linha inválida: {ref}")
    p = R / arq
    exige(p.is_relative_to(R) and ".." not in p.parts, f"fonte fora do repo: {p}")
    if p not in textos:
        textos[p] = ler(p, vistos).splitlines()
    linha = textos[p][n - 1]
    exige(linha.strip(), f"fonte vazia: {arq}:{n}")
    return f"{arq}:{n}", linha


def instante(s):
    t = dt.datetime.fromisoformat(s)
    exige(t.utcoffset() is not None, f"data sem fuso: {s}")
    return t


def andar_erro(e):
    raise e


def docs(rows, vistos, textos, geral):
    # Formatos locais de plano e brief: bin/acorda.py:33-104;
    # bin/disjuntor.py:3132-3153. Varre também lançadores fora do 1º nível.
    logs = R / "logs"
    for pasta, dirs, files in os.walk(logs, onerror=andar_erro):
        d = Path(pasta)
        exige(d.resolve(strict=True) == d, f"diretório não canônico: {d}")
        vistos[d] = assinatura(d.lstat())
        for nome in dirs:
            exige(stat.S_ISDIR((d / nome).lstat().st_mode),
                  f"diretório de logs ilegível ou alias: {d / nome}")
        for nome in files:
            tipo = ("PROXIMO.md" if nome == "PROXIMO.md" else
                    "lanca.sh" if nome == "lanca.sh" else
                    "brief" if "brief" in nome.lower() and nome.endswith(".md") else "")
            if not tipo:
                continue
            p = d / nome
            linhas = sondar(geral, "documento", ler, p, vistos)
            if linhas is None:
                continue
            textos[p] = linhas.splitlines()
            rel = p.relative_to(R)
            for n, linha in enumerate(textos[p], 1):
                if "wt-" not in linha:
                    continue
                ref = f"{rel}:{n}"
                for w, row in rows.items():
                    if not menciona(linha, w):
                        continue
                    if tipo in ("PROXIMO.md", "brief"):
                        row["fontes"][tipo].add(ref)
                    if tipo == "lanca.sh":
                        row["vetos"]["lanca.sh"].add(ref)
                    if re.match(r"^\s*(?:-\s*)?travada por\s*:", linha, re.I):
                        row["vetos"]["travada por"].add(ref)
                    if tipo == "PROXIMO.md" and PENDENTE.search(linha):
                        row["vetos"]["pouso pendente"].add(ref) [nao verificado]


def vinculo(p, row, dados, vistos, textos, catalogo, inicio):
    r = row["registro"]
    sha = r.get("HEAD", "")
    exige(OID.fullmatch(sha), f"HEAD inválido no registro: {p}")
    mensagem = os.fsdecode(git(Path(p), "show", "-s", "--format=%B", sha)[1])
    trailer = set(re.findall(r"^OBRA:[ \t]*([A-Z0-9-]+)[ \t]*$",
                             mensagem, re.M))
    if mensagem.count("\nOBRA:") + mensagem.startswith("OBRA:") > len(
        re.findall(r"^OBRA:[ \t]*[A-Z0-9-]+[ \t]*$", mensagem, re.M)
    ):
        row["vetos"]["OBRA do HEAD"].add(f"declaração sem forma reconhecida: {sha}")
    nome = Path(p).name[3:]
    branch = r.get("branch", "").removeprefix("refs/heads/")

    def indicios(slug):
        slug = slug.rsplit("/", 1)[-1].lower()
        slugs = {slug, re.sub(r"^(codex|opus)-", "", slug)}
        return {ob for ob in catalogo if any(
            s == ob.lower() or s.startswith(ob.lower() + "-") for s in slugs
        )}

    pistas = {"nome": indicios(nome), "branch": indicios(branch), "OBRA do HEAD": trailer}
    for k, ids in pistas.items():
        row["fontes"][k].add(", ".join(sorted(ids)) if ids else "sem indicação de ID")
    if dados is None:
        row["vetos"]["vínculo"].add("sem registro de vínculo desta cópia [nao verificado]")
        row["vetos"]["ordem"].add("sem registro inaugural datado [nao verificado]")
        return

    cri = sondar(row["vetos"], "fonte de criação", fonte, dados.get("criacao"), vistos, textos)
    data = sondar(row["vetos"], "fonte de data", fonte, dados.get("data"), vistos, textos)
    obras = dados.get("obras", {})
    exige(isinstance(obras, dict) and obras, "lista de obras ausente ou inválida")
    for ob, ref in obras.items():
        try:
            local, linha = fonte(ref, vistos, textos)
            exige(OBRA.fullmatch(ob) and cita(linha, p)
                  and (menciona(linha, ob) or f"logs/{ob}/" in local),
                  f"{local} não confirma {ob} e o caminho exato")
            row["obras"].add(ob)
            row["fontes"]["vínculo confirmado"].add(f"{ob} {local}")
        except ERROS as e:
            row["vetos"]["vínculo"].add(str(e))
    for k, ids in pistas.items():
        if ids - row["obras"]:
            row["vetos"]["vínculo divergente"].add(f"{k}: {sorted(ids - row['obras'])}")
    exige(cri and data, "sem origem completa para a ordem [nao verificado]")
    onde, linha = cri
    t = instante(dados["criada"])
    exige(t <= inicio and cita(linha, p) and CRIACAO.search(linha)
          and t.strftime("%H:%M:%S") in linha
          and (t.date().isoformat() in data[1] or t.strftime("%d/%m/%Y") in data[1]),
          f"evento inaugural ou data/hora sem confirmação: {onde}, {data[0]}")
    row["criada"] = t
    row["fontes"]["criação"].update((onde, data[0]))


def estados(dados, vistos, textos, main):
    # Último evento reconhecível; regra de assunto em bin/rc_sem_colher.py:183-185,431-446.
    eventos = {}
    log = git(R, "log", "--first-parent", "--format=%H%x09%s", "-E",
              '--grep=^(Revert "|RE-)?POUSO ', main)[1] [nao verificado]
    for linha in os.fsdecode(log).splitlines():
        oid, assunto = linha.split("\t", 1)
        m = POUSO.match(assunto) [nao verificado]
        if m:
            eventos.setdefault(m[2], (oid, bool(m[1])))
    resultado = {}
    for ob, item in dados.items():
        try:
            ref, linha = fonte(item["fonte"], vistos, textos)
            exige(menciona(linha, ob) or f"logs/{ob}/" in ref,
                  f"{ref} não vincula o estado a {ob}")
            estado = item["estado"]
            exige(estado in ("viva", "pousada"), f"estado ambíguo: {ref}")
            if estado == "viva":
                resultado[ob] = (estado, ref, None)
                continue
            sha = item["sha"]
            exige(re.fullmatch(r"[0-9a-f]{7,64}", sha) and cita(linha, sha)
                  and not re.search(r"\bparcial\b", linha, re.I)
                  and re.search(r"\bdeploy\b.{0,18}\b(?:ok|verde)\b", linha, re.I), [nao verificado]
                  f"sem prova de pouso integral com deploy: {ref}") [nao verificado]
            oid = os.fsdecode(git(R, "rev-parse", "--verify", sha + "^{commit}")[1]).strip() [nao verificado]
            exige(git(R, "merge-base", "--is-ancestor", oid, main, rc_ok=(0, 1))[0] == 0,
                  f"pouso fora da main: {ref}, {oid}") [nao verificado]
            if ob in eventos:
                ultimo, revert = eventos[ob]
                rc = git(R, "merge-base", "--is-ancestor", ultimo, oid, rc_ok=(0, 1))[0]
                exige(rc == 0 and (not revert or ultimo != oid),
                      f"pouso/revert posterior exige reconferência: {ultimo}, {ref}") [nao verificado]
            data = os.fsdecode(git(R, "show", "-s", "--format=%cI", oid)[1]).strip()
            resultado[ob] = (estado, f"{ref} main={oid}", instante(data))
        except ERROS as e:
            resultado[ob] = ("incerto", str(e), None)
    return resultado


def sem_mount_escape(p, s):
    exige(stat.S_ISDIR(s.st_mode) and p.resolve(strict=True) == p,
          f"worktree não canônica: {p}")


def lease(p, s):
    fd = os.open(p, os.O_RDONLY | os.O_DIRECTORY | os.O_NOFOLLOW | os.O_CLOEXEC)
    try:
        exige(identidade(os.fstat(fd)) == identidade(s) == identidade(p.lstat()),
              f"inode da lease diverge: {p}")
        try:
            fcntl.flock(fd, fcntl.LOCK_EX | fcntl.LOCK_NB)
        except BlockingIOError:
            return "flock exclusivo já tomado no diretório"
        exige(identidade(os.fstat(fd)) == identidade(p.lstat()),
              f"inode da lease mudou: {p}")
    finally:
        os.close(fd)


def limpa(p, row, refs):
    # x_ato.py:69-105. Toda saída usada abaixo tem rc e stderr conferidos.
    veto = row["vetos"]
    r = row["registro"]
    exige(OID.fullmatch(r.get("HEAD", "")), f"HEAD inválido: {p}")
    sha = r["HEAD"]
    topo, comum, admin, head = os.fsdecode(git(
        p, "rev-parse", "--path-format=absolute", "--show-toplevel",
        "--git-common-dir", "--absolute-git-dir", "HEAD"
    )[1]).splitlines()
    exige(topo == str(p) and Path(comum).resolve(strict=True) == R / ".git"
          and head == sha and dentro(admin, str(R / ".git" / "worktrees")),
          f"HEAD, raiz ou repositório comum diverge: {p}")
    abertos = {
        "MERGE_HEAD", "CHERRY_PICK_HEAD", "REVERT_HEAD", "rebase-merge",
        "rebase-apply", "BISECT_LOG", "index.lock", "sequencer",
    }
    for x in sorted(abertos & set(os.listdir(admin))):
        veto["Git em operação"].add(str(Path(admin) / x))

    # A configuração pode invocar filtro externo ou buscar objetos durante status.
    rc, _ = git(p, "config", "--get-regexp",
                r"^(filter\..*\.(clean|process)|remote\..*\.promisor|extensions\.partialclone)$",
                rc_ok=(0, 1))
    exige(rc == 1, f"status exige conferência de filtros/promisor: {p}")
    flags = git(p, "ls-files", "-v", "-z")[1]
    for item in flags.split(b"\0"):
        if item and (item[:1] == b"S" or item[:1].islower()):
            veto["índice mascara status"].add(os.fsdecode(item))
    indice = git(p, "ls-files", "--stage", "-z")[1]
    for item in indice.split(b"\0"):
        if item.startswith(b"160000 "):
            veto["submódulo sem sonda de limpeza"].add(os.fsdecode(item))
    dados = git(p, "status", "--porcelain=v1", "-z", "--no-renames",
                "--ignored=matching", "--untracked-files=all",
                "--ignore-submodules=all")[1]
    exige(not dados or dados.endswith(b"\0"), f"status truncado: {p}")
    for item in dados.split(b"\0"):
        if not item:
            continue
        exige(len(item) > 3 and item[2:3] == b" ", f"status malformado: {p}")
        xy, rel = item[:2], os.fsdecode(item[3:]).rstrip("/")
        if xy == b"!!" and pycache(p, rel):
            continue
        classe = {b"!!": "ignorado fora da exceção",
                  b"??": "não rastreado"}.get(xy, "cópia suja")
        veto[classe].add(f"{os.fsdecode(xy)} {rel}")
    ref = f"{RESCALDO}/{p.name}"
    volta = refs.get(ref)
    row["ref"] = f"{ref} = {volta or 'ausente'}"
    if volta and volta != sha:
        veto["ref conflitante"].add(row["ref"])

    git(p, "reflog", "exists", "HEAD")
    reflog = set(os.fsdecode(git(p, "reflog", "show", "--format=%H", "HEAD")[1]).split())
    exige(reflog and all(OID.fullmatch(h) for h in reflog), f"reflog sem leitura completa: {p}")
    for oid in sorted(reflog | {sha}):
        # refs/pista são descartáveis: bin/suite.sh:631-636.
        alcance = git(R, "for-each-ref", f"--contains={oid}", "--format=%(refname)")[1]
        if not any(not x.startswith(b"refs/pista/") for x in alcance.splitlines()):
            veto["commit fora de ref"].add(oid) [nao verificado]


def pycache(p, rel):
    q = p / rel
    if "__pycache__" not in Path(rel).parts or q.resolve(strict=True) != q:
        return False

    def pyc_regular(f):
        return f.suffix == ".pyc" and stat.S_ISREG(f.lstat().st_mode)

    if stat.S_ISDIR(q.lstat().st_mode):
        return all(pyc_regular(f) for f in q.iterdir())
    return pyc_regular(q)


def usos(rows, geral):
    # x_ato.py:29-68. Inclui threads e namespaces; erro sem atribuição veta todos.
    raizes = defaultdict(set)
    for w, row in rows.items():
        if row["inode"]:
            raizes[row["inode"]].add(w)

    def marca(valor, classe, detalhe, st=None, ancestral=False):
        valor = valor.removesuffix(" (deleted)")
        for w in rows:
            if dentro(valor, w) or (ancestral and valor and dentro(w, valor)):
                rows[w]["vetos"][classe].add(detalhe)
        if st is not None:
            for w in raizes.get(identidade(st), ()):
                rows[w]["vetos"][classe].add(detalhe)

    def monta(proc, host):
        base = proc / "root"
        for n, linha in enumerate((proc / "mountinfo").read_text().splitlines(), 1):
            esq, dir_ = linha.split(" - ", 1)
            campos, outros = esq.split(), dir_.split()
            exige(len(campos) >= 6 and len(outros) >= 3,
                  f"mountinfo incompleto: {proc}/mountinfo:{n}")

            def descapa(s):
                return re.sub(r"\\([0-7]{3})", lambda m: chr(int(m[1], 8)), s)

            raiz, ponto, origem = map(descapa, (campos[3], campos[4], outros[1]))
            ref = f"{proc}/mountinfo:{n}"
            marca(ponto, "montagem", ref, (base / ponto.lstrip("/")).stat())
            if raiz != "/":
                marca(raiz, "montagem", ref, ancestral=True)
            if origem.startswith("/") and not origem.startswith("/dev/"):
                marca(origem, "montagem", ref, ancestral=True)
            if host:
                exige(not any(x.startswith(("hidepid=", "subset="))
                              for x in (campos[5] + "," + outros[2]).split(",")),
                      f"visibilidade de /proc restrita: {ref}")

    def tarefa(proc, namespaces):
        info = (proc / "stat").read_bytes().rsplit(b")", 1)[1].split()
        if info[0] in (b"Z", b"X") or int(info[6]) & 0x00200000:
            return
        argv = (proc / "cmdline").read_bytes()
        exige(not argv or argv.endswith(b"\0"), f"argv truncado: {proc}")
        for w in rows:
            

[truncado em 20000 de 38530 caracteres]

## 12/12 20:25 · sessao fdc13d5aeb53 · INTERVALO-ABAIXO-DO-MINIMO-1112-0912 · construtor · origem=Code

Entreguei a c37 em [app/r.md](/home/ronald/wt-codex-intervalo-abaixo-do-minimo-1112-0912-201920/app/r.md:1), com a revisão do preparo da c36, a matriz RED, os sete mutantes e a mensagem de commit. [nao verificado]

- **D16.** O código do HPD agora tem 17 caracteres. A checagem isolada de `clean()` devolveu apenas a recusa pelo intervalo aos 361 min e aceitou 360 min. O mutante N6 troca `<= 360` por `<= 361` e deve derrubar a asserção de recusa. [Teste do HPD](/home/ronald/wt-codex-intervalo-abaixo-do-minimo-1112-0912-201920/app/escala/tests/test_intervalo_piso_art71_cadastro.py:226) [nao verificado]
- **D17.** Os dois plantões agora usam colaboradores distintos. A projeção isolada retornou uma ocorrência de 59/60 por tipo. O mutante N7 duplica a ocorrência e deve derrubar a asserção de contagem. [Teste do quadro](/home/ronald/wt-codex-intervalo-abaixo-do-minimo-1112-0912-201920/app/relatorios/tests/test_intervalo_piso_art71_cadastro.py:303) [nao verificado]

O diff ficou restrito ao preparo dos dois testes, e a comparação por AST confirmou as mesmas asserções. Suíte, REDs históricos, morte dos mutantes e certificação Code/Opus [nao verificado]. [Registro da revisão](/home/ronald/wt-codex-intervalo-abaixo-do-minimo-1112-0912-201920/app/r.md:8) [nao verificado]

## 12/12 20:24 · sessao e5873c6074b0 · SAIDA-NOTURNA-NO-DIA-CERTO · leitura · origem=Code

RESUMO: bloqueia 1 | proximo: CONTINUAR e excluir conversa na origem do encaminhamento ao DP | onde: app/chamados/services/competencia_trancada.py:139

**DECIDIDO PELA LEI L-001, L-002 e LEI-AKITA 6: CONTINUAR | contestavel.** O LAÇO disparou com 1 → 2 bloqueios no mesmo arquivo. Na triagem, fica um bloqueio de código. Os 16 patches estão no recorte externo por dado da sessão, com inventário no anexo. A reaplicação dos patches está [nao verificado]. A c38 deve conservar a entrega reaplicável e provar a mordida dos mutantes. `CLAUDE.md:193` · `app/docs/LEIS.md:59` · `app/docs/LEIS.md:60` · `x_aval_emenda_2015.txt:1` · `x_verif_c36.md:1` · `x_verif_c37.md:1` · `x_lista_mutantes_c37.txt:1`

### 1. O que nasceu na c37 e onde curar

O bloqueio 1 nasceu na c37 **como escrita**. O censo já punha o mesmo PK de conversa em `decidir_pelo_dp` e `fora_conversa`. Na c36, com zero encerramentos, o gancho devolvia `nada`. Na c37, `_tem_trabalho` passou a aceitar a lista do DP sozinha, e a Pauta passou a afirmar que a conversa saiu da fila. O laudo reproduziu essa escrita em memória e identificou as portas reais que geram o caso. Ocorrência em produção [nao verificado]. `x_verif_c37.md:5` · `x_diff_c36_c37.patch:1` · `app/chamados/services/competencia_trancada.py:139` · `app/chamados/services/competencia_trancada.py:192` · `app/chamados/services/competencia_trancada.py:245`

A menor cura é **antecipar em `medir` a consulta que já existe a `_dia_de_turno_da_pergunta`**, antes de preencher **as duas listas** `perguntas_com_resposta_sem_veredito` e `decidir_pelo_dp`. A conversa continua em `fora_conversa`. O juiz devolve `None` para ela, pois `abrir_conversa` grava o dia civil do pedido. `respostas_sem_veredito` continua sendo a autoridade sobre quem respondeu e ainda espera julgamento, inclusive na supervisão. A consulta SQL ampla ainda serve ao diagnóstico, e `medir_frota` recebe a classificação corrigida pela mesma porta. `app/chamados/services/competencia_trancada.py:120` · `app/chamados/services/competencia_trancada.py:125` · `app/chamados/services/competencia_trancada.py:139` · `app/chamados/services/competencia_trancada.py:360` · `app/chamados/juizes.py:351` · `app/chamados/models.py:2023` · `app/chamados/models.py:3341`

O outro leitor bruto no módulo é **`reabrir`**. Ele usa `data_evento` para selecionar o carimbo `competencia_trancada` e para descrever o dia na trilha. A porta de reabertura existe, mas esse ramo consome carimbo histórico. A tranca atual tira a pergunta datada da fila por leitura. Conversa com esse carimbo no acervo fornecido [nao verificado]. **Fila.** `app/chamados/services/competencia_trancada.py:273` · `app/chamados/services/competencia_trancada.py:289` · `app/chamados/models.py:3629` · `app/chamados/models.py:4011` · `app/ponto/services/fechamento.py:1752`

### 2. Base e escolha do LAÇO

A mistura já vinha da base **segundo o laudo c37**, e o censo que está na cópia registra expressamente essa dívida. O diff fornecido confirma que a c37 abriu o caminho de escrita com zero ações. A inspeção direta da árvore `main` em `4aeabbf5d` está [nao verificado]. `x_verif_c37.md:5` · `x_diff_c36_c37.patch:1` · `app/chamados/services/fio.py:1906`

| Saída | Efeito |
|---|---|
| **CONTINUAR** | Preserva o caso exigido pela c36. Uma resposta datada sai da fila pelo C6, a irmã pronta mantém a disputa aberta e a resposta chega à Pauta mesmo com `acoes=aplicadas=0`. A c38 corrige a composição da lista na origem. `x_verif_c36.md:5` · `app/chamados/juizes.py:1637` · `app/chamados/tests/test_a27_recusa_com_dono.py:766` |
| **REDUZIR ESCOPO**, retirando a Pauta com zero encerramentos | Suprime a escrita falsa no caso reproduzido e reabre a omissão da c36 para a resposta datada. O problema reaparece tanto no ato quanto no `--apply`. `x_verif_c36.md:5` · `x_brief_c37.md:19` · `app/chamados/tests/test_a27_recusa_com_dono.py:807` |
| **REDESENHAR** | Os laudos já apontam a autoridade do dia, o dono da lista de respostas e o escritor da Pauta. A solução cabe entre essas portas, com a matriz D1–D3 do aval preservada. `app/chamados/juizes.py:351` · `app/chamados/models.py:2023` · `app/chamados/services/competencia_trancada.py:250` · `app/docs/PROMPTS.md:2161` |

### 3. Censo da mesma classe e destino

| Sítio | Destino e motivo |
|---|---|
| `medir`, classificação das respostas e leitura pela frota | **Nesta volta.** É a origem da Pauta falsa e do mesmo PK indevido nos recibos. A consulta ampla também fornece candidatas a disputa, cujo fecho já passa por C7 e pela guarda compartilhada. Fecho indevido motivado só pelo dia civil nesse segundo uso [nao verificado]. `app/chamados/services/competencia_trancada.py:122` · `app/chamados/services/competencia_trancada.py:139` · `app/chamados/services/competencia_trancada.py:174` · `app/chamados/services/competencia_trancada.py:360` |
| `validacao.validar_pergunta` | **Fila.** A validação real agenda recálculo com o dia civil do pedido. A porta de plantio da âncora lê o instante declarado. O laudo identifica o leitor anterior à volta e o brief põe o item em fila. Escrita errada de valor ou em exportada [nao verificado]. `app/chamados/services/validacao.py:829` · `app/chamados/services/materializacao.py:1794` · `app/ponto/services/fechamento.py:2188` · `x_verif_c36.md:5` · `x_brief_c37.md:23` |
| `ChamadoColaborador._vivas_entre` e `_plano_pergunta_viva` | **Fila.** O gate consulta entrega e procura cobrança sobrevivente pelo dia bruto. São dois leitores já inventariados, no fecho do chamado. Regressão provocada pela c37 nesses ramos [nao verificado]. `app/chamados/models.py:391` · `app/chamados/models.py:417` · `app/chamados/services/fio.py:1906` |
| `veredito_lavrado.lavrar` | **Fila.** `expira_em` recebe o dia civil bruto, embora sua documentação diga que o relógio da conversa fica sem expiração. O acumulado toca a propagação estrita de falha na lavra. Efeito desse relógio sobre uma conversa produzida pelo ramo D2 [nao verificado]. `app/chamados/veredito_lavrado.py:131` · `app/chamados/veredito_lavrado.py:276` · `app/chamados/veredito_lavrado.py:286` · `app/chamados/services/fio.py:1909` |
| `passivo_validado` e ramos de materialização | **Fila de verificação.** O passivo lê a coluna ao admitir o dia e volta a somá-la aos dias do lote. O plantio da âncora já usa o juiz e a data declarada. A materialização também consulta o dia bruto no K6 restrito às metades de intervalo e no cálculo da via sem declaração. Uma escrita errada por conversa admitida nesses ramos [nao verificado]. `app/chamados/services/passivo_validado.py:111` · `app/chamados/services/passivo_validado.py:373` · `app/chamados/services/passivo_validado.py:620` · `app/chamados/services/materializacao.py:642` · `app/chamados/services/materializacao.py:891` · `app/chamados/services/materializacao.py:2244` |
| Vigia | **Fila** para o contador antigo `carimbos_sem_lastro_por_dono`, que atribui competência pelo dia bruto. O Vigia do D3 lê a lâmpada e a elegibilidade compartilhada, cujo teste de tranca já usa o juiz do dia. `app/chamados/services/vigia_fio.py:833` · `app/chamados/services/vigia_fio.py:871` · `app/chamados/juizes.py:1149` · `app/chamados/juizes.py:1997` |

`reabrir` entra na mesma fila de acervo descrita acima. A atribuição exata de cada leitor ao diff acumulado contra `4aeabbf5d` está [nao verificado]. A fila segue anexa ao opus e pode voltar a bloqueio com prova de regressão, violação de dado ou bug pela porta da fatia. `app/chamados/models.py:3629` · `x_aval_emenda_2015.txt:1` · `.claude/skills/cura-e-selos/SKILL.md:42`

### 4. Contrato da c38

1. **D1 — Uma classificação na origem.** Em `app/chamados/services/competencia_trancada.py`, classificar o dia pelo juiz antes de alimentar as duas listas de respostas. **RED pela porta real:** pedir a confirmação de âncora pelo modal, responder pelo núcleo real sem validar e trancar por `trancar_periodo`. Em cenário só com a conversa respondida e zero encerramentos, exigir PK em `fora_conversa`, ausência nas duas listas, conversa viva na supervisão, retorno `nada` e zero Pautas. Repetir pelo comando `--apply` sobre a tranca já existente, com `aplicadas=0`. Em cenário misto da mesma competência, exigir que só o PK da datada entre nas listas e no texto da Pauta. Testes Django em `test_a27_recusa_com_dono.py`. `app/chamados/services/competencia_trancada.py:139` · `app/chamados/services/fio.py:779` · `app/chamados/services/disputa_emissao.py:1502` · `app/ponto/services/fechamento.py:1705` · `app/chamados/management/commands/encerrar_por_competencia_trancada.py:20` · `app/chamados/tests/test_a27_recusa_com_dono.py:663`
2. **D2 — Preservar o aceite da c36.** A datada sem veredito que perdeu a fila pelo C6 produz uma Pauta viva com seu PK pelo ato e pelo `--apply`, mesmo com a disputa aberta e `acoes=aplicadas=0`. A segunda passada conserva o PK da Pauta. Reexecutar os REDs existentes e os controles de dry, competência sem tranca, ausência de trabalho e encerramento efetivo. `acoes` segue contando encerramentos para o recibo e o limite do processo. `app/chamados/services/competencia_trancada.py:188` · `app/chamados/services/competencia_trancada.py:256` · `app/chamados/services/competencia_trancada.py:319` · `app/chamados/tests/test_a27_recusa_com_dono.py:766` · `app/chamados/tests/test_a27_recusa_com_dono.py:807`
3. **D3 — Fechar a lacuna da irmã pronta posterior.** Com corte 26, usar colisão datada de 28/10 e conversa aberta civilmente em **26/11**, depois do fim da janela de novembro. Usar relógio fixo, pedido de âncora pelo modal, resposta e validação reais. Pelo serviço de medição e pela porta `DisputaSupervisao.fechar` da tranca, exigir disputa ausente das ações, `False` com `RECUSA_IRMA_PRONTA` e disputa aberta. Pelo POST **Regularizar**, provar que a irmã continua alcançável e que a entrada usa o instante declarado. A guarda de `materializacao.py` já conserva esse caso. O RED é contra o mutante posterior. Manter a irmã anterior e os controles de datada dentro, conversa dentro e data nula. No teste sem banco, carregar o juiz real do dia, pois o dublê atual devolve a coluna bruta. `app/ponto/janelas.py:66` · `app/chamados/services/materializacao.py:2421` · `app/chamados/models.py:2277` · `app/chamados/tests/test_a27_recusa_com_dono.py:663` · `app/chamados/tests/test_a27_recusa_com_dono.py:728` · `app/chamados/tests/test_saida_noturna_c35_sem_banco.py:105` · `x_verif_c37.md:5`
4. **D4 — Entregar mutantes reaplicáveis sobre a c38.** Reaplicar M01–M16 e registrar o teste que mata cada um. **M17:** recolocar a conversa nas listas antes do juiz, morto pelo RED de conversa só e pelo misto. **M18:** dispensar só a pronta de dia civil posterior, morto pela prova `medir` e `fechar` de 26/11. **M19:** corrigir só o escritor da Pauta e deixar o censo misturado, morto pelas asserções das duas listas. **M20:** filtrar `conversa=False` na consulta inteira, morto pela exigência do PK em `fora_conversa`. Registrar RED na porta, GREEN da candidata e falha de cada mutante reaplicado, com inteira e rito de pouso preservados. `x_lista_mutantes_c37.txt:1` · `x_brief_c37.md:35` · `app/chamados/services/competencia_trancada.py:122` · `app/chamados/services/competencia_trancada.py:139` · `app/chamados/services/materializacao.py:2421` · `.claude/skills/cura-e-selos/SKILL.md:38` · `x_aval_emenda_2015.txt:1`

### 5. MENOS-E-MAIS

A Pauta `[TRANCA]` já é o encaminhamento do DP previsto para a resposta datada que perde a fila. A c37 tornou esse escritor alcançável com zero encerramentos. A c38 corrige uma classificação de domínio com o juiz existente. O excesso seria acrescentar tratamento especial para a data declarada dentro da Pauta, uma segunda fila ou um mecanismo no fechamento. O caso de 26/11 entra como prova da classe. **Zero juízes novos. Nenhuma pergunta de lei.** `x_aval_menos_e_mais.txt:1` · `app/chamados/services/competencia_trancada.py:245` · `app/chamados/juizes.py:351` · `app/chamados/services/materializacao.py:2421` · `CLAUDE.md:175`

`LEI-AKITA: origem=competencia_trancada.medir, testemunha=_dia_de_turno_da_pergunta e respostas_sem_veredito, RED=pedido de ancora + resposta + trancar_periodo e comando --apply, quem-mais-le=encerrar, disparar_no_ato, CLI e medir_frota, juizes novos=0, padrao=Single Source of Truth` `CLAUDE.md:59` · `app/docs/GLOSSARIO.md:11` · `app/chamados/services/competencia_trancada.py:139`

Execução própria dos REDs Django, reaplicação dos patches, dados gravados em produção, zero do Vigia e desfecho dos casos do aval [nao verificado].

_2575 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
