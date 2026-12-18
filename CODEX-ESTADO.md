# CODEX-ESTADO

> Ultima resposta processada: **18/12/2026 20:34** · publicado em **18/12/2026 20:34** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 18/12 20:34 · sessao 2d39501f9f35 · - · - · origem=Ronald (tmux)

**B4 — questões 4 e 5**

- **Data:** L-085 determina que a jornada pertence ao dia de início. O corte LEIS-AGRUPA-87-0612-1900, item 7, determina que, quando parou no meio, os dois lados usam o dia do turno. Nenhuma dessas normas especifica os cortes de 72 horas e quatro dias, estabelecidos pelo comando. `app/docs/LEIS.md:119`, `app/docs/CORTES.md:690`, `app/ponto/management/commands/marcar_abandono_provisorio.py:49-71`.
- **Exportada:** L-113 altera expressamente L-092 e L-052. A exportada recalcula normalmente fora da `GUARDA_COMPETENCIA`; a guarda vigente protege a competência 09/2026 quando efetivamente exportada. A folha online gera lista das diferenças ao DP, sem TXT automático de reposição. `app/docs/LEIS.md:127,160-161`, `app/docs/CORTES.md:688`, `app/ponto/services/fechamento.py:39-53`.
- **Escopo da obra:** a conduta 7b bloqueia alcance novo sobre exportada e exige `!` para tocar seu gravado. O corte COMP11-SEM-TRAVA é específico de MOTOR-LE-O-TURNO. `CLAUDE.md:162-167,189-197`, `app/docs/CORTES.md:714`. Exportações reais do cenário B4 [nao verificado].

**Menor mudança proposta:** manter `data_turno` na contagem e geração. Somente para o filtro de compatibilidade da BASE, calcular `civil = timezone.localdate(ult_e.timestamp)`. Antes de `garantir_ausencia`, se `(hoje-civil).days < 4` ou `dia <= civil`, consultar `competencia_entregue` usando a competência de `janela_atual(dia, colab.empresa_id)`. Pular o dia somente se entregue. Assim, as escritas adicionais ficam confinadas às competências não exportadas, preservando o alcance anterior das escritas autorizadas pelo RH. `app/ponto/management/commands/marcar_abandono_provisorio.py:49-81`, `app/ponto/janelas.py:22-73`, `app/folha/export.py:668-709`, `app/ponto/services/ausencia.py:421-444`.

**RED:** R5 com corte 21 e um TXT vigente registrado para competência 10. Aos 71h59, nenhuma falta. Aos 72h, somente 21 e 22/10. Em 24/10, 21, 22 e 23/10, ficando 20 ausente da lista. Com competência 11 também entregue, aos 72h nenhuma falta, em 24/10 as três que a BASE já alcançava. R5 original sem exportação e R6 diurno conservam suas expectativas. `app/ponto/tests/test_abandono_nucleo.py:83-105`, `app/folha/models.py:174-188`. Execução dos REDs [nao verificado].

## 18/12 20:34 · sessao ada865f0f05e · MOTOR-LE-O-TURNO · leitura · origem=Code

RESUMO: bloqueia 3 | proximo: redesenhar | onde: app/ponto/turnos.py:1464

## 1. Decisão do LAÇO

**DECIDIDO PELA LEI L-085, L-123 e PRINCÍPIO 7b: redesenhar | contestavel.** Os dois laudos consecutivos apontam o mesmo arquivo, com aumento de dois para três bloqueios. O disparo do LAÇO procede. (`x_1_laudo_n1e.md:1`, `x_2_laudo_n1g.md:1`, `CLAUDE.md:212-220`).

O redesenho anterior preservou a ocupação dos dias, mas deixou a exceção alcançar a absorção de pausa e alterar a entrada do consumidor financeiro. (`app/ponto/turnos.py:1464-1510`, `app/ponto/motor_calculo_v2.py:2663-2693`).

- **Sai:** a passagem pela absorção habilitada exclusivamente pela exceção, incluindo a expectativa de fundir os quatro marcos do N8. (`app/ponto/turnos.py:1483-1496`, `app/ponto/tests/test_teto_vira_aviso.py:230-241`).
- **Fica:** a classe autorizada, o teto como aviso, o limite de 26 h, a C9 por par e o PRONTO financeiro. (`x_5_aval.txt:2-4`, `app/docs/CORTES.md:710`).
- **MENOS-E-MAIS:** aproveitar o ramo existente de separação e a fronteira final do pareador. (`CLAUDE.md:175-179`, `app/ponto/turnos.py:1464-1472,1522-1547`).
- **ENTRADA-DE-OBRA:** o corte anterior registra impacto em nove colaboradores. A fatia possui autorização expressa posterior pela classe. A abertura de outra obra com base nesses contraexemplos depende de medida de alcance, atualmente [nao verificado]. (`app/docs/CORTES.md:710`, `CLAUDE.md:233-238`, `x_5_aval.txt:2`).

Reduzir a classe aos 14 pares contrariaria o item 1 do aval. O item 2 continua sendo condição de pouso. (`x_5_aval.txt:2-4`, `CLAUDE.md:31-32`). [nao verificado]

## 2. Os três bloqueios

| Bloqueio | Procede? Produtor de produção | PRINCÍPIO 7b |
|---|---|---|
| **1 — Absorção** | Sim, por derivação estática. `turnos_do_colab` alimenta o pareador com DNA e template. A exceção permite consumir a S e a E seguintes antes de registrar o pendente. (`app/ponto/turnos.py:1988-2000,1464-1496`) | Bloqueia por regressão criada pela volta. |
| **2 — Herança de 6 h** | Sim, por derivação estática. O adaptador entrega a saída recém-fechada ao motor, que pode substituir o dia do segundo par por `_prev_dj`. (`app/ponto/adaptador_motor.py:71-86`, `app/ponto/motor_calculo_v2.py:2663-2693,2707`) | Bloqueia por mudança de pertença com consequência financeira. |
| **3 — HE sem decisão** | Sim. O motor recebe o novo par fechado e pode calcular HE pela base integral quando a janela está inaplicável. Há controles escritos pela porta do espelho. (`app/ponto/motor_calculo_v2.py:1562-1567,3044-3165`, `app/ponto/tests/test_teto_vira_aviso.py:593-656`) | Bloqueia por risco financeiro e PRONTO obrigatório ainda sem prova. |

A ocorrência dos três contraexemplos na frota e a execução dos REDs estão [nao verificado]. A regra exige reprodução por porta de produção ou dado real, e determina que a dúvida bloqueia. Portanto, os três permanecem bloqueios. (`CLAUDE.md:162-170`).

No bloqueio 3, os valores esperados nas fixtures são

| Configuração | HE50 | HE100 |
|---|---:|---:|
| Janela integral, piso e extra zero | 0 | 0 |
| Saída desligada | 48 | 0 |
| Janela desligada ou sem vigência | 120 | 168 |
| Janela integral afastada pela L-084 | 120 | 708 |

Valores em minutos, conforme `app/ponto/tests/test_teto_vira_aviso.py:519-536,593-656`. Execução [nao verificado].

## 3. Causa comum e ponto de decisão

1. A causa comum é a mudança do estado de pareamento consumido pelas decisões seguintes. (`app/ponto/turnos.py:1296-1299,1464-1510`, `app/ponto/motor_calculo_v2.py:2707`).
2. Na pausa deslocada, muda a alcançabilidade da absorção. Em x_1, muda a ocupação consultada por `_vespera`. (`app/ponto/turnos.py:1296-1299,1483-1496`).
3. O motor acrescenta uma causa própria, pois a saída efetiva habilita sua herança de seis horas. (`app/ponto/motor_calculo_v2.py:2665-2693`).
4. O ponto único da decisão no pareador deve ser o ramo original `_separa`, antes da pausa deslocada. (`app/ponto/turnos.py:1455-1472`).
5. Ali se registra a elegibilidade pelo teto efetivo, classe existente, L-084, 26 h, identidade e dia julgado. (`app/ponto/turnos.py:1243-1252,1457-1463`).
6. Executa-se incondicionalmente a separação original da main, inclusive seu `continue`. (`app/ponto/turnos.py:1468-1472`).
7. Após O68b e O95, materializa-se exclusivamente o par autorizado cujas pontas sobrevivem livres. (`app/ponto/turnos.py:1522-1547`).
8. A situação C9 final é declarada pelo escritor existente. (`app/ponto/turnos.py:176-219`).
9. Essa fronteira preserva as trajetórias internas do pareador. A preservação do dia financeiro exige resolver também o consumidor da herança. (`app/ponto/motor_calculo_v2.py:2663-2693`). Correção integral [nao verificado].

### REDs indispensáveis

| Geometria | Resultado exigido |
|---|---|
| Pausa deslocada de x_2, 20:00 E / 10:00 S / 10:30 E / 22:30 S | Primeiro par 840 min com aviso; segundo par 720 min em D+1. (`app/ponto/turnos.py:1464-1496`) |
| Variante N8, última S às 12:00 | Primeiro par 840 min com aviso; segundo par 90 min. Inverter a expectativa atual de fusão. (`app/ponto/tests/test_teto_vira_aviso.py:230-241`) |
| x_1, diurno seguinte, sem marcos, marcos iguais e D+2 | Primeiro par 870 min em D; segundo 180 min no seu dia, inclusive no mapa financeiro. (`app/ponto/tests/test_teto_vira_aviso.py:456-487`, `app/ponto/motor_calculo_v2.py:2742-2744`) |
| N7, V1, V2, O68b e O95 | Preservar recuperações, pertença e sobrevivência das pontas. (`app/ponto/tests/test_teto_vira_aviso.py:131-197,243-285`) |
| Origem, três domingos e limites | 14 casos representados, 732/733, 1.560/1.561 e previsto de 23 h. (`app/ponto/tests/test_teto_vira_aviso.py:22-129`) |
| Dinheiro | Janela ativa, desligada, parcial, sem vigência, L-084 e dobra devida pelo ciclo. (`app/ponto/tests/test_teto_vira_aviso.py:519-545,593-656`) |

Execução dos REDs [nao verificado].

## 4. Motor e aval

**O bloqueio 2 exige alcançar o motor caso se preserve o fechamento autorizado e o dia julgado do segundo par.** O ponto é a substituição de `data_jornada` por `_prev_dj`. (`app/ponto/motor_calculo_v2.py:2665-2693`).

O bloqueio 3 também pode exigir cura financeira, caso a medida confirme aumento residual. O sítio exato dessa cura permanece [nao verificado].

**Falta aval explícito para essa mudança nesta fatia.**

- O x_5 autoriza classe, exclusão da dobra devida e medida financeira. (`x_5_aval.txt:2-4`).
- O corte do teto indica expressamente cura fora do motor. (`app/docs/CORTES.md:710`).
- Existe referência a um `! motor-2691` anterior. (`app/docs/CORTES.md:704`). Seu escopo original está associado à autoridade do vão, com exigência de valor igual, e pertence à VAO-DA-JORNADA-JUIZ. (`app/docs/PROMPTS.md:3497,3609`).
- O aval de 2663–2690 possui condição específica de pouso do comboio. Seu cumprimento está [nao verificado]. (`app/docs/PROMPTS.md:3787`).

A extensão desses avais à correção financeira desta fatia carece de autorização literal. (`CLAUDE.md:119,189-192`).

## 5. Medida de frota em leitura

**Universo.** Competências 10, 11 e 12/2026, por empresa e janela real, todos os colaboradores de `universo_da_competencia`, inclusive aqueles sem fechamento anterior. Para o pareamento, partir das batidas apuráveis antes do pareamento, com as bordas existentes e os dias seguintes. (`app/ponto/services/fechamento.py:505-566,746-754`, `app/ponto/turnos.py:3031-3063,1887-1900`, `x_5_aval.txt:4`).

| Medida | Função real | Campos |
|---|---|---|
| Pareamento | `turnos_do_colab` | PKs das pontas e batidas internas, abertura, orfandade, `data_turno`, realizado e composição. (`app/ponto/turnos.py:320-332,1997-2002`) |
| C9 | `pares_separados_pelo_teto` e `teto_na_lista.medir` | Situação, teto, vão, marcos, vínculo, competência, dono e contador. (`app/ponto/turnos.py:188-219`, `app/ponto/services/teto_na_lista.py:61-94`) |
| Dia financeiro | `espelho_do_colab`, lendo `resultado` | `dia_da_jornada`, períodos, minutos trabalhados, HE50/100, noturno, feriado, folga e intrajornada. (`app/ponto/services/espelho.py:1389-1392`, `app/ponto/services/dia_pago.py:197-210`) |
| HE e decisões | `he_pendente_lavrado.apurar`, `gestao_he.estado_por_dia` | Vigência, configuração das pontas, piso, extra declarada, decisões vigentes e minutos pendentes. (`app/ponto/services/he_pendente_lavrado.py:98-159`, `app/ponto/services/gestao_he.py:69-95`) |
| Mensal | `recalcular_fechamento_mes(..., somente_leitura=True, lavrar_dias_pagos=False)` | Todas as rubricas antes/depois e gravado anterior. (`app/ponto/services/fechamento.py:648-670,746,1383-1389`) |

O `diff_frota.medir` atual limita os IDs às linhas mensais existentes. A apuração de pendências também restringe sua consulta aos ativos. Esses recortes são insuficientes, isoladamente, para certificar o universo completo. (`app/ponto/services/diff_frota.py:61-88`, `app/ponto/services/he_pendente_lavrado.py:156-159`).

O resultado deve demonstrar, por colaborador, competência e dia, a diferença de HE paga sem decisão, descontando a dobra efetivamente devida uma única vez, pois ela integra HE100. Incluir os dois pares de 29/11. (`x_5_aval.txt:3-4`, `app/ponto/motor_calculo_v2.py:345-357`).

## Limites da conferência

- DIFF financeiro integral, incidência real dos contraexemplos, mutantes, inteira e opus final [nao verificado].
- A cópia de `CORTES.md` termina na linha 715. As referências às linhas 730–733 dos laudos estão [nao verificado]. O corte das 13:20 foi lido no anexo `x_5_aval.txt:1-5`.
- Identidade Git do hash [nao verificado].

Leitura realizada sem criar, editar ou apagar arquivos.

## 18/12 20:33 · sessao 688af740fd6c · - · - · origem=Ronald (tmux)

**B3. O pareamento defeituoso antecede a fatia, mas existe uma regressão diagnóstica possível introduzida pela troca.** `app/ponto/management/commands/reconciliar_fantasmas.py:82-108`, `app/escala/utils.py:174-205`, x_2 fornecido.

- O pareador local já recebia os marcos fixos de `d0`. O juiz histórico recebe também o mapa por dia, papéis da ata e segmentos por vínculo. No contraexemplo do x_1, a jornada indevidamente atribuída à segunda-feira já desapareceria da consulta de terça-feira antes da fatia, pela seleção `t.data_turno == d0`. `app/ponto/management/commands/reconciliar_fantasmas.py:82-110`, `app/ponto/turnos.py:1898-1961`.

- Há outro contraexemplo deduzido pelo código. Considere segunda 23h–07h com intervalo 03h–04h, terça 13h–22h com intervalo 17h–18h e quarta 04h–10h30 com intervalo 07h–08h. Batidas E23 segunda/S07 terça e E00h50 quarta/S10h30 quarta. O pareador fixo da segunda atribui o segundo par à terça, pois sua saída cabe no envelope até 11h. O histórico atribui à quarta porque terça não cruza a meia-noite. `app/ponto/turnos.py:73-89,223-238,293-316,1283-1290`.

- Antes da troca, a segunda entrada era abertura pelos marcos da quarta (distâncias de 190 e 430 minutos). Depois, pelos marcos da terça erroneamente atribuída, deixa de ser abertura (710 e 410 minutos). O diagnóstico passa de completo para incompleto, incorporando S10h30 à jornada de segunda, 210 minutos além do fim previsto. `app/escala/utils.py:185-205`, `app/ponto/management/commands/reconciliar_fantasmas.py:98-132`. Execução independente e ocorrência em produção [nao verificado].

- O efeito é diagnóstico. Núcleo e premissa decidem a reconciliação, independentemente da completude. O cron chama `--alarme` a cada 15 minutos. No `--apply`, o texto diagnóstico pode integrar a ocorrência persistida e a trilha de auditoria. `app/ponto/management/commands/reconciliar_fantasmas.py:186-195,228-253,261-305,312-317`, `app/config/crons.py:427`, `app/chamados/reconciliador.py:599-606,653-670`.

**Parecer pelo PRINCÍPIO 7b:** a deficiência preexistente isolada é candidata à fila. A possibilidade de regressão diagnóstica nova impede liberar B3 sem conferir o contraexemplo. A regra bloqueia regressão criada, entrega obrigatória descumprida e dúvida, exigindo reprodução pela porta de produção ou dado real para a prova da LEI-AKITA 6. `CLAUDE.md:162-170`. O contrato da obra também exige migrar juízo paralelo ao dia do juiz do par. `app/docs/BACKLOG.md:1925`.

## 18/12 20:32 · sessao d00ca42ad6a6 · APP-MENSAGENS-MSG-0 · leitura · origem=Code

RESUMO: bloqueia 2 | proximo: corrigir reemissao c2 e preparar fixture E6 antes do POST | onde: app/chamados/reconciliador.py:1025

## 1. As duas falhas

O controle de `03088e092` registra 74 testes e duas falhas. Ambos passaram pela conferência da resposta do POST e pelo vínculo bilateral da justificativa pendente com a cobrança vencedora. (`x_1_controle.txt`, `app/ponto/tests/test_envio_justificativa_unico.py:137–143`)

### E6 — Fixture incompleta

- **Esperado:** a linha inteira da cobrança perdedora permanecesse idêntica ao retrato anterior ao POST.
- **Obtido:** o contexto ganhou `_marco_por: lampada_da_celula`. O restante do diff foi truncado. (`x_1_controle.txt`, `app/ponto/tests/test_envio_justificativa_unico.py:142`)

O escritor responsável é `_espelhar_marcos`, que atualiza os marcos faltantes conforme a ata da célula. (`app/ponto/management/commands/detectar_ausencias.py:548–573`)

**Caminho da gravação:**

1. POST web → `app/ponto/urls.py:37` → `app/ponto/views.py:1575–1642`.
2. Seleção da entrada, eleição da cobrança e criação da justificativa → `app/ponto/services/justificativa.py:76–90,163–174`.
3. Signal da justificativa acorda o cartório → `app/ponto/signals.py:197–204,97–114`.
4. Cartório espelha os marcos na cobrança viva → `app/ponto/services/cartorio.py:2132–2168`.
5. `_espelhar_marcos` → `renovar_contexto` → `save` → `app/chamados/services/contexto.py:82–104`.

**Prova da causa:** a fixture insere batidas e cobranças por `bulk_create`, sem os signals. A cobrança perdedora nasce sem `marcos_faltantes`, e seu estado é fotografado antes da primeira lavra completa. O POST provoca a atualização legítima desse contexto. (`app/ponto/tests/test_envio_justificativa_unico.py:48–59,208–216`; `app/ponto/signals.py:90–95`)

### E7 — Defeito estrutural no reemissor

- **Esperado:** duas cobranças vinculadas à célula do dia.
- **Obtido:** três. A igualdade integral da perdedora passou na asserção anterior. (`x_1_controle.txt`, `app/ponto/tests/test_envio_justificativa_unico.py:142–143`)

O caminho comum chega ao cartório pelo mesmo signal do E6. A partir daí:

1. O cartório aciona a fábrica de perguntas → `app/ponto/services/cartorio.py:1159–1171`.
2. A fábrica produz a pergunta → `app/chamados/services/fabrica_da_celula.py:180–221`.
3. Dois candidatos válidos deixam a pergunta sem destino → `app/chamados/services/disputa_emissao.py:241–248`.
4. A pergunta órfã aciona `reatar_pergunta_orfa`, que chega à reemissão c2 → `app/chamados/services/disputa_emissao.py:490–495`; `app/chamados/reconciliador.py:1913–1915,1968–1979`.
5. O c2 procura exclusivamente `batida_ausente` e chama `ChamadoColaborador.abrir` → `app/chamados/reconciliador.py:1025–1038,1100–1112`.
6. A porta vincula a célula e grava o chamado → `app/chamados/models.py:1051–1068`.

**Prova do defeito no código:** a reemissão foi destinada à pergunta cujo dia carece de chamado. Sua consulta ignora as duas cobranças vivas `turno_aberto` do E7. A ambiguidade de destino torna-se oportunidade de emissão adicional. (`app/chamados/reconciliador.py:951–956,1025–1038`; `app/ponto/tests/test_envio_justificativa_unico.py:226–234`)

O controle registra avisos S160 compatíveis com esse percurso. A identificação individual da terceira linha como `batida_ausente` e a execução exata do ramo c2 estão **[nao verificado]**.

## 2. Esses estados existem em produção?

| Caso | Evidência disponível |
|---|---|
| E6 | O código documenta ocorrências históricas de cobranças sem marcos nomeados e ainda admite contexto sem marcos quando sua obtenção falha. (`app/chamados/reconciliador.py:865–903`) |
| E7 | A emissão produtiva tenta criar o fio em regime best-effort. O juiz também reconhece entradas distintas no mesmo dia como fatos distintos. (`app/ponto/management/commands/processar_alertas_turno.py:374–389`; `app/chamados/juizes.py:2533–2543`) |

A ocorrência atual em produção do estado integral de qualquer das fixtures está **[nao verificado]**. Os anexos apresentados contêm resultados de bancos de teste. [nao verificado]

## 3. O que mudou com o ajudante de escala

| Execução | E6 | E7 |
|---|---|---|
| Diagnóstico anterior, x2 | 0 pendentes, esperava 1 | 0 pendentes, esperava 1 |
| `03088e092`, x1 | Falha na integridade da perdedora | Falha na contagem de chamados |

Referência das asserções atuais em `app/ponto/tests/test_envio_justificativa_unico.py:88–101,137–143`.

O ajudante atual cria vínculo de escala e gera células pela porta existente. E6 usa jornada 19–07 e E7 usa 06–15. (`app/ponto/tests/test_envio_justificativa_unico.py:111–128,209,220`)

O mecanismo que explica a diferença é a grade. Sem vínculo, classifica o dia como folga. O cartório pode encerrar as cobranças e rejeitar automaticamente a justificativa. Com vínculo real, o dia adquire os marcos previstos e permite conservar a pendência. (`app/escala/utils.py:1746–1753,1923–1956`; `app/chamados/juizes.py:507–521`; `app/ponto/services/cartorio.py:1713–1714,1843–1859`; `app/ponto/services/justificativa.py:474–487,570`)

**Houve mudança no ponto da falha, com ambos os testes ainda vermelhos.** A comparação direta com `cc1980ceb` está **[nao verificado]**, pois a cópia não disponibiliza histórico Git e o diagnóstico x2 não identifica seu SHA.

## 4. Menor cura na origem

**E7 primeiro.** Em `app/chamados/reconciliador.py:1025–1038`, proteger o nascimento de uma cobrança c2 consultando o C8 sobre o universo canônico de cobranças do dia. Preservar a costura legítima da cobrança existente e a recusa de destino ambíguo. (`app/chamados/juizes.py:2505–2522`; `app/chamados/services/disputa_emissao.py:170–178`)

**E6 depois.** Em `app/ponto/tests/test_envio_justificativa_unico.py:214–215`, preparar a fixture pelo cartório antes de fotografar a perdedora. Conferir como pré-condição os dois chamados vivos e a eleição da cobrança mais nova. A cura anterior do c2 protege também contra uma possível terceira cobrança durante essa preparação. (`app/ponto/services/cartorio.py:2152–2168`; `app/chamados/reconciliador.py:1025–1038`)

**Leis aplicáveis**

- **L-001** — cura na origem. `app/docs/LEIS.md:59`; `CLAUDE.md:11–12`.
- **L-061** — autoridade da lâmpada. `app/docs/LEIS.md:97`; `app/docs/CORTES.md:429`.
- **L-099** — coerência estrutural diante dos dados existentes. `app/docs/LEIS.md:124`.
- **SELO-FECHAR3-QUEM-SOBREVIVE** — eleição da cobrança mais nova pelo C8. `app/docs/CORTES.md:517`.

Preservar integralmente as asserções das linhas 142 e 143. A confirmação de 74/74 verdes após as curas propostas está **[nao verificado]**.

## 18/12 20:32 · sessao d39aa88f1cbb · - · - · origem=Ronald (tmux)

**E6 — Falha de preparação da fixture.** O teste espera que a cobrança perdedora permaneça integralmente igual ao snapshot. O anexo mostra mudança em `contexto_json`, com `_marco_por='lampada_da_celula'`. O escritor é `_espelhar_marcos`, que chama `renovar_contexto` e grava `contexto_json` e `atualizado_em`. `app/ponto/tests/test_envio_justificativa_unico.py:142`, `app/ponto/management/commands/detectar_ausencias.py:548–573`, `app/chamados/services/contexto.py:52,82–104`.

O POST cria a justificativa pendente, acordando o cartório, que espelha os marcos apagados na cobrança existente. Caminho:

- `app/ponto/views.py:1575–1642`
- `app/ponto/services/justificativa.py:76–90,163–174`
- `app/ponto/signals.py:197–204,97–114`
- `app/ponto/services/cartorio.py:2479–2485,1113,2132–2168`

A fixture usa `bulk_create`, omitindo os signals do núcleo e do cartório, além de fabricar cobranças sem marcos e com data JSON divergente da célula. `app/ponto/tests/test_envio_justificativa_unico.py:48–58,208–216`, `app/ponto/signals.py:1–5,45–48,90–95`.

**Produção:** há caminhos que admitem cobranças sem marcos, inclusive falha no mapeamento e ausência de ata. A ocorrência atual da combinação exata fabricada pelo teste permanece [não verificado]. `app/ponto/management/commands/detectar_ausencias.py:480–502`, `app/chamados/reconciliador.py:879–903,1100–1112`.

**Cura proposta:** em E6, criar a velha `batida_ausente` com JSON do dia D, manter o JSON D+1 na nova para preservar o exercício da eleição pelo dia da célula e chamar `cartorio.julgar_celula` antes de capturar `antes`. A chave canônica da velha permite que eventual reemissão C2 encontre a cobrança existente. Confirmar os dois IDs vivos previamente e manter todas as asserções existentes. `app/ponto/tests/test_envio_justificativa_unico.py:208–217`, `app/chamados/reconciliador.py:1025–1029,1100–1112`, `app/chamados/models.py:1005–1024`. Resultado após a cura [não verificado].

A lei exige corrigir a origem, ler a autoridade existente e preservar seu escritor canônico. `app/docs/LEIS.md:59–60`, `app/docs/CORTES.md:64`, `CLAUDE.md:11–16,22–30`.

## 18/12 20:30 · sessao 19b794eb96d3 · - · - · origem=Ronald (tmux)

**E7 — falha estrutural de reemissão.** A asserção esperava duas cobranças vinculadas à célula e encontrou três. A resposta do POST, o vínculo bilateral da justificativa com a cobrança vencedora e a integridade da perdedora passaram pelas verificações anteriores. `app/ponto/tests/test_envio_justificativa_unico.py:137–144,219–237`.

O caminho que explica a terceira cobrança é:

- POST → `app/ponto/views.py:1575,1592,1639` → serviço de justificativa → criação da justificativa (`app/ponto/services/justificativa.py:85–88,163–174`).
- Signal → cartório → fábrica de perguntas (`app/ponto/signals.py:197–204,97–114`, `app/ponto/services/cartorio.py:2397,1171`, `app/chamados/services/fabrica_da_celula.py:160–176,219–221`).
- Destino ambíguo gera pergunta órfã. O reconciliador interpreta a ausência de destino como possível ausência de cobrança e chama c2 (`app/chamados/services/disputa_emissao.py:241–248,490–495`, `app/chamados/reconciliador.py:1913–1915,1968–1979`).
- c2 procura apenas `batida_ausente` e pode inserir uma terceira cobrança, embora já existam duas `turno_aberto`. `app/chamados/reconciliador.py:1025–1030,1100–1112`, `app/chamados/models.py:1051–1068`.

O anexo comprova a contagem e registra warnings de ambiguidade S160. A identificação individual da terceira linha e o percurso efetivamente executado permanecem [nao verificado].

A fixture utiliza `bulk_create` sem sinais e não constrói o fio preexistente, porém os dois turnos distintos continuam ambíguos mesmo quando materializados. `app/ponto/tests/test_envio_justificativa_unico.py:48–59,221–234`, `app/ponto/signals.py:1–6`, `app/chamados/services/disputa_emissao.py:149–165`. A possibilidade de fio ausente existe na implementação produtiva, cuja criação é best-effort. `app/ponto/management/commands/processar_alertas_turno.py:374–389`. A ocorrência atual do estado idêntico em produção está [nao verificado].

**Cura:** em c2, proteger nascimento/renascimento quando já existe cobrança viva no universo canônico do dia, consultando C8. Preservar a resolução da ambiguidade pelo juiz de destino e a reutilização legítima do `batida_ausente` existente. `app/chamados/reconciliador.py:1025–1030`, `app/chamados/juizes.py:2505–2522`, `app/chamados/tests/test_raiz_disputa_acervo.py:270–279`.

Fundamento em `app/docs/CORTES.md:429,517`, `app/docs/LEIS.md:59–60,65,124` e `CLAUDE.md:11–25`. O teste existente de ambiguidade determina que dois candidatos não reatam. `app/chamados/tests/test_reconciliar_pergunta_orfa.py:53–59`.

## 18/12 20:30 · sessao 9e5fc1c9d1aa · PISTA-PESO · leitura · origem=Code

RESUMO: vermelho | bloqueia 2 | proximo: reduzir | onde: x_3_brief.md:23

## 1. Decisão pela lei viva

**DECIDIDO PELA LEI — PRINCIPIO e MENOS-E-MAIS: reduzir o escopo da transição, preservando integralmente os avais.** (CLAUDE.md:158-180)

As sete rodadas concentraram as pendências na instalação, na volta e no desligamento. As entregas autorizadas continuam coerentes entre si. O desenho da transição ainda promete garantias que o servidor anterior não oferece. (x_3_brief.md:20-31, x_4_servidor.sh:11-27)

O disparo automático do laço pelo item (c) permanece [nao verificado]. Os últimos laudos não apresentam as contagens exigidas pela lei. Também falta a medida de impacto em colaboradores e minutos por competência prevista no corte LACO-MEDE-IMPACTO. (CLAUDE.md:212-219, app/docs/CORTES.md:717)

### O que sai

- A promessa de fechamento pelo simples aparecimento de `fechada` enquanto o servidor antigo atende. (x_4_servidor.sh:11-27)
- A disponibilidade do `cancela` durante a transição, evitando que o cancelamento novo opere sobre um executor antigo que desconhece sua trava. As consultas continuam disponíveis. (x_3_brief.md:23,31, x_5_roda.sh:54-63)
- A reabertura antecipada das pistas enquanto a troca do cliente estiver pendente. (x_3_brief.md:23,30)

### O que fica

| Aval | Entrega preservada |
|---|---|
| PISTA-PESO-1812-1905, item 1 | Admissão por peso nas duas pistas, certificação em parallel 8. (x_7_os_dois_avais.txt:1) |
| Item 2 | NOC e vercodex em paralelo, prazo individual e ausência de resposta explícita. (x_7_os_dois_avais.txt:1) |
| Item 3 | Servidor e executor versionados no repositório. (x_7_os_dois_avais.txt:1) |
| Medição | Quatro medidas por pista, durante 2 h antes e 2 h depois. (x_7_os_dois_avais.txt:1) |
| PISTA-PESO-SCRIPTS-1812-1920 | Retenção do histórico, autorizada pela varredura integral demonstrada. (x_7_os_dois_avais.txt:2, x_4_servidor.sh:34-40) |

Permanecem FIFO, identidade dos jobs, contrato do cancelamento, retenção sem apagar recibos e adequação do cliente. O rito completo de concorrência e o rito pétreo dos selos continuam obrigatórios. (x_3_brief.md:20-31, CLAUDE.md:171-174,293-307)

A redução é de encaixe técnico e cabe à sessão. Perguntas de lei: 0. (app/docs/LEIS.md:557, .claude/skills/paradas-e-avais/SKILL.md:40-46)

## 2. Achados das 20:19

**Os dois achados procedem.**

- O servidor antigo aceita pedidos com `fechada` presente, tanto antes da instalação quanto depois de sua reinstalação. (x_4_servidor.sh:11-27)
- O cliente antigo aceita o ping ampliado, pois procura a data no fim da linha e continua julgando a disponibilidade pelo estado. Portanto, reverter somente o cliente pode deixar a pista elegível. (bin/suite.sh:501-516)

Há ainda uma corrida simétrica. Um `pede` novo suspenso antes de consultar `fechada` pode despertar depois da reinstalação do executor antigo. Apagar o marcador imediatamente após o rename da volta permite que esse pedido atravesse a transição. (x_3_brief.md:23, x_4_servidor.sh:25-27)

**Existe uma ordem segura, desde que se definam corretamente os instantes de fechamento e reabertura.** Na instalação, o rename do servidor novo previamente fechado constitui o fechamento. Na volta, o rename final do servidor antigo constitui a reabertura. Os pedidos antigos iniciados antes do fechamento precisam ser drenados. (x_3_brief.md:23, x_4_servidor.sh:11-27)

### Decisão 4 — Texto substituto

**Regra comum.** Cada troca tem um fechamento e uma reabertura identificáveis. Enquanto fechada, a pista recusa novos pedidos e cancelamentos, sem devolver ID, e mantém as consultas. Nenhuma retenção ocorre. A sessão comprova a drenagem por processos, pastas e containers, independentemente do número exibido pelo estado. Docker sem resposta impede a troca. (x_3_brief.md:22-24,31, x_4_servidor.sh:28-54)

#### Instalação

1. Guardar os dois arquivos anteriores e seus hashes. Preparar e conferir os arquivos novos em caminhos temporários no mesmo sistema de arquivos dos destinos. (x_3_brief.md:5,23,26)
2. Criar `fechada` sob a trava de admissão. A preparação ainda permite pedidos pelo servidor anterior. (x_3_brief.md:23, x_4_servidor.sh:11-27)
3. Publicar o `pista.sh` novo por rename atômico. Este é o instante do fechamento. O servidor novo, durante a drenagem dos antigos, recusa `pede` e `cancela`, informa `fechada=1` no ping e mantém as consultas compatíveis com o histórico antigo, sem recuperar executores antigos pelo mecanismo novo. (x_3_brief.md:22-24,26)
4. Aguardar todos os processos anteriores ao rename, inclusive pedidos suspensos e leitores antigos. Aguardar também todas as pastas publicadas por esses pedidos, executores e containers. Uma pasta inconclusiva ou uma consulta Docker inconclusiva mantém a pista fechada. (x_4_servidor.sh:24-33, x_5_roda.sh:6-9,58-73) [nao verificado]
5. Publicar o `roda.sh` novo por rename e conferir os hashes dos dois arquivos instalados. (x_3_brief.md:23,26)
6. Repetir na outra pista, conservando a primeira fechada. Publicar o cliente novo e conferir o deploy. (x_3_brief.md:23,30, CLAUDE.md:170-174) [nao verificado]
7. Reabrir cada pista removendo `fechada` sob a trava de admissão. Somente então pode começar a retenção. (x_3_brief.md:23-24)

**RED da instalação.** Suspender um pedido antigo imediatamente antes do `mkdir`. Fechar, soltar o pedido e tentar instalar o executor. A troca deve aguardar esse job. Pedidos iniciados depois do fechamento devem ser recusados. Manter também uma espera antiga viva e comprovar que nenhuma pasta é arquivada antes da sua saída e da reabertura. (x_4_servidor.sh:24-33, x_3_brief.md:47-49)

#### Volta

1. Fechar a entrada de cada pista ainda nova, criando `fechada` sob a trava de admissão. (x_3_brief.md:23)
2. Drenar pedidos, cancelamentos já iniciados, executores, containers e operações de retenção. (x_3_brief.md:22-24,31)
3. Restaurar `runs_antigos` em `runs`, sem sobrescrita e com exclusão entre a movimentação e as consultas afetadas. Colisão interrompe a volta com a entrada fechada. (x_3_brief.md:24,29, x_4_servidor.sh:28-50)
4. Conferir o hash do servidor anterior preparado para publicação. Reinstalar o executor anterior e conferir seu hash no destino. Manter o servidor novo fechado. (x_3_brief.md:23,26)
5. Se o cliente novo já foi publicado, executar sua reversão conforme a decisão 11, antes de qualquer reabertura. (x_3_brief.md:30) [nao verificado]
6. Publicar o `pista.sh` anterior, previamente conferido, por rename atômico. Esse ato constitui a reabertura, pois o servidor anterior ignora `fechada`. A conferência posterior do hash instalado serve como prova da publicação realizada. (x_4_servidor.sh:11-27)
7. Conservar `fechada` até confirmar a saída de todos os processos da versão nova que ainda poderiam consultar o marcador ou executar uma operação de escrita. Só então removê-lo. Enquanto houver dúvida, conservá-lo é compatível com o servidor anterior. (x_3_brief.md:23, x_4_servidor.sh:11-27)

**RED da volta.** Manter um executor novo enfileirado e um `pede` novo suspenso antes de consultar o marcador. Tentar pedidos durante cada passo. Até o rename final, todos os novos pedidos devem ser recusados. Após o rename, o pedido suspenso deve continuar recusado e um pedido pelo servidor anterior deve funcionar. Consultar também um recibo anteriormente arquivado. (x_3_brief.md:23-24, x_4_servidor.sh:24-33)

### Decisão 11 — Texto substituto

Conservar as definições de quem chama, quem espera, limites e medidas. Alterar o trecho do desligamento conforme segue. (x_3_brief.md:30, app/docs/PISTA.md:174-179)

**Quem desliga:** Ronald, mediante decisão expressa de voltar ao instrumento anterior, inclusive diante de regressão comprovada na admissão, na certificação ou nos recibos. O aval não estabelece limiar numérico de desempenho para desligamento automático. (x_7_os_dois_avais.txt:1, x_8_contrato_e_corte.txt:4)

**Ordem do desligamento:**

1. Fechar as duas pistas.
2. Drenar e preparar a volta de ambas até o passo 4 da decisão anterior.
3. Fazer o `git revert` da alteração do cliente e executar `bin/deploy.sh`, conferindo seu resultado.
4. Reabrir cada pista exclusivamente pelo rename final do servidor anterior.
5. Conferir os hashes, consultar recibos anteriores e comprovar o funcionamento do cliente revertido.

Qualquer falha anterior à reabertura mantém a pista afetada fechada. Os dois atos do desligamento constituem uma única operação de manutenção. (x_3_brief.md:23,30, CLAUDE.md:170-174, bin/deploy.sh:411-426)

**RED do desligamento.** Usar as duas pistas novas com o cliente antigo e comprovar que o ping ampliado ainda pode torná-las elegíveis. Executar a volta completa, injetando uma falha no deploy do cliente. Nenhuma pista deve reabrir antes do deploy bem-sucedido. Após a conclusão, comprovar os dois pares de hashes anteriores e um pedido completo pelo cliente anterior. (bin/suite.sh:501-516, x_3_brief.md:23,30)

## 3. O que fechar antes do construtor

O contrato de instrumento exige que divergências procedentes de desenho sejam corrigidas antes do código. (app/docs/PISTA.md:174-179)

### No brief

| Decisão | Definição obrigatória |
|---|---|
| 4 | Instantes exatos de fechamento e reabertura, tratamento dos pedidos anteriores à troca, verbos permitidos durante a drenagem e momento seguro de remover `fechada`. (x_3_brief.md:23) |
| 4 | Condição de drenagem, restauração do histórico e comportamento diante de falha ou colisão. (x_3_brief.md:22-24,29) |
| 11 | Condição de desligamento, fechamento das duas pistas e ordem entre reversão do cliente, reinstalação e reabertura. (x_3_brief.md:30, app/docs/PISTA.md:174-179) |

Essas escolhas determinam o comportamento que o selo deve cobrar. Deixá-las para o verificador produziria outra rodada de decisão de desenho após a construção. (CLAUDE.md:19-25,175-180)

### No construtor e no verificador do diff, com RED

- Identificação confiável dos processos anteriores ao rename, inclusive PID reciclado e lançamento destacado atrasado. (x_4_servidor.sh:25-27, x_5_roda.sh:9-19)
- Exclusão efetiva entre fechamento, publicação do pedido, cancelamento e lançamento. (x_3_brief.md:23,31)
- Ausência de arquivamento durante a drenagem e restauração sem corrida com leitores. (x_3_brief.md:23-24)
- Volta com pedido novo suspenso, marcador conservado e reabertura pelo rename final. (x_3_brief.md:23)
- Falhas intermediárias de rename, hash, Docker e deploy, comprovando que a pista permanece fechada. (x_3_brief.md:22-23,30) [nao verificado]
- Preservação das asserções e dos mutantes dos selos atingidos, com o rito pétreo integral. (x_3_brief.md:58-61, CLAUDE.md:293-307)

## Conclusão

**Fechar as decisões 4 e 11 e entregar ao construtor.** Os demais pontos já definidos e os 24 casos anteriores seguem para verificação do diff. (x_3_brief.md:20-31,58-61)

Resultados dos REDs, viabilidade operacional da identificação dos processos nas pistas, hashes instalados e medições de produção permanecem [nao verificado].

Nenhum arquivo foi alterado. A resposta é o conteúdo proposto para o `r.md`, apresentado aqui conforme a restrição de somente leitura.

## 18/12 20:30 · sessao 6939b9f2c95e · - · - · origem=Ronald (tmux)

RESUMO: bloqueia 3 | fila 1 | proximo: conferir aval literal, harmonizar descarte e fechar o selo | onde: .claude/skills/raias-e-pouso/SKILL.md:75

## 1. Fidelidade ao aval

O `x_2_aval.txt` não veio no dado fornecido. A comparação integral permanece [nao verificado]. A cópia contém o resumo do aval em `app/docs/PROMPTS.md:3863` e `app/docs/BACKLOG.md:2967`.

| Trecho novo | Conferência |
|---|---|
| Quem cria remove no mesmo ato as cópias além das duas mais novas | Limite confirmado. Responsável, momento e critério de idade [nao verificado]. |
| O pouso remove todas as cópias da obra | Confirmado pelo resumo do aval. | [nao verificado]
| Antes, ref em `refs/rescaldo` | [nao verificado] |
| `git worktree remove` sem `--force` | [nao verificado] |
| Sem script novo | [nao verificado] |
| Proibições de remoção | [nao verificado] |

Fonte do texto candidato: `.claude/skills/raias-e-pouso/SKILL.md:75`.

**Achado 1 — bloqueia.** A fidelidade literal das condições acrescentadas permanece sem prova. O PRINCIPIO determina que dúvida bloqueia (`CLAUDE.md:167`, `app/docs/LEIS.md:62`).

## 2. Contradições com regras vivas

**Achado 2 — bloqueia. Descarte da worktree recusada.**

- A regra nova exige remoção sem `--force` e proíbe remover cópia suja (`.claude/skills/raias-e-pouso/SKILL.md:75`).
- A regra vigente exige descarte pelo comando da `.recusa`, com `flock -n` e `worktree remove --force` (`.claude/skills/codex-e-agentes/SKILL.md:44-47`).
- O wrapper efetivamente emite essa instrução quando o inventário reprova (`bin/codex_pergunta.sh:1208-1214`).

**Estado que falha:** cópia com inventário reprovado, alterações proibidas e lease livre. O Code recebe uma ordem de descarte incompatível com a nova regra. Bloqueia por regressão ou dúvida sobre a conduta aplicável (`CLAUDE.md:163-167`).

O ato sobre o estoque existente continua esperando o `!` do Ronald (`app/docs/CORTES.md:768`). A execução desse ato e o efeito real da regra nova permanecem [nao verificado].

## 3. Mordida do selo

Conferi o próprio `_julgar`, com mutações em memória (`bin/tests/test_copias_por_obra.sh:12-27`).

| Frase | Apagada | Trocada |
|---|---|---|
| Título | Vermelho | Vermelho |
| Limite de duas cópias | Vermelho | Vermelho |
| Limpeza no pouso | Vermelho | Vermelho | [nao verificado]
| Ref, comando e ausência de script | Vermelho | Vermelho |
| Proibições | Vermelho | Vermelho |

O texto original retornou `0`. Todas as dez mutações retornaram `1`.

**Achado 3 — bloqueia. Selo aceita regra contraditória.**

Estado errado comprovado em memória, acrescentando após a linha 75:

```text
EXCECAO: pode remover copia suja sem ref de volta.
```

Resultado:

- `_julgar` retorna `0`.
- Os três MORDE continuam vermelhos.
- Nenhuma linha protegida pelo `.ref` desaparece.

O selo procura substrings pelo arquivo inteiro e aceita a exceção contraditória (`bin/tests/test_copias_por_obra.sh:20-27`, `:47-58`). O selo de preservação também aceita linhas adicionais (`bin/tests/test_claude_md_regras_preservadas.sh:125-130`).

Bloqueia pela insuficiência do selo da regra obrigatória nesta entrega (`CLAUDE.md:164-167`).

## 4. `claude_md_linhas.ref`

**Verde.** Recalculei os hashes pelo critério de `bin/tests/test_claude_md_regras_preservadas.sh:122-124`.

| Skill | SHA-256 | Referência |
|---|---|---|
| Linha 74 | `bf0e4b9640b08064f25d9811734fb8a201a50ce5568d4609469c8d8f9c10d0f5` | `bin/tests/claude_md_linhas.ref:642` |
| Linha 75 | `dbd184a88fe83d2e3aedff3984d9dcc107795f29306ad95a8874bd812e96fcda` | `bin/tests/claude_md_linhas.ref:774` |

Multiconjunto atual: 881 linhas esperadas, 881 presentes, zero faltantes, zero excedentes, ordenação correta. O diff fornecido acrescenta dois hashes sem retirar nenhum. A comparação independente com a main permanece [nao verificado].

## 5. Leitores

| Leitor | Situação |
|---|---|
| Agentes que operam raias e pousos (`CLAUDE.md:76-81`) | Conflito de conduta do achado 2. |
| `bin/tests/test_instrumento_so_com_efeito.sh:11-27` | Frases exigidas preservadas. |
| `bin/tests/test_claude_md_regras_preservadas.sh:93-147` | Composto e `.ref` compatíveis. |
| `bin/tests/test_suite_sh.sh:20-35` | Âncora preservada. |
| `bin/tests/test_agente_no_modelo.sh:357-367` | Âncoras preservadas. |
| `bin/tests/test_teto_construtores_fonte_unica.sh:15-51` | Predicados preservados. |
| `bin/tests/test_segredo_fora_do_argv.sh:34-40` | Nenhuma instrução nova de senha no argv. |

O selo novo tem chamadores pelo glob de `bin/regua.sh:138-145` e `bin/suite_impacto_host.sh:16-48`.

**Fila 1 — registro do nome.** O identificador novo também deveria entrar em `claude_md_regras.ref`, conforme a instrução do selo. O leitor trata sua ausência como informação, e o hash do título já garante sua preservação literal (`bin/tests/test_claude_md_regras_preservadas.sh:9-11`, `:149-150`).

Execução integral dos selos, suite e opus final com `APROVA-DIFF`: [nao verificado]. O rito de mão única permanece obrigatório (`CLAUDE.md:301-302`). [nao verificado]

## 18/12 20:29 · sessao a3193e956681 · - · - · origem=Ronald (tmux)

- Anexo x2 mostram ambos os testes com `0 != 1` em pendente e a justificativa rejeitada. Anexo x1, identificado pelo SHA atual, demonstra que passaram dessa etapa e falharam nas asserções seguintes, `app/ponto/tests/test_envio_justificativa_unico.py:137-143`.
- O ajudante atualmente cria um vínculo de escala e gera células reais, `app/ponto/tests/test_envio_justificativa_unico.py:111-128`. E6 e E7 o chamam nas linhas 209 e 220, respectivamente.
- A ausência de vínculo explica a mudança observada. A grade sem escala produz folga, `app/escala/utils.py:1746-1753,1923-1945`. O cartório incorpora esse resultado à ata, `app/ponto/services/cartorio.py:773-775`. O juiz reconhece dia sem trabalho, `app/chamados/juizes.py:507-521`, o chamado deixa de protestar e pode ser encerrado, `app/ponto/services/cartorio.py:1713-1714,1828,1843-1859`, com rejeição automática da justificativa, `app/ponto/services/justificativa.py:474-487,570`.
- A comparação direta dos commits está indisponível. A cópia não possui histórico Git e x2 não identifica SHA. A identidade de x2 com `cc1980ceb`, o diff integral e o ramo exato da antiga rejeição permanecem [não verificado].
- Há registro histórico no próprio código de chamados vivos sem marcos nomeados, `app/chamados/reconciliador.py:865-879`, inclusive casos do reemissor c2 com apenas o dia e origem. A presença atual em produção do estado integral das fixtures permanece [não verificado].
- Lei aplicável à eleição, `app/docs/CORTES.md:517`, determina a cobrança mais nova pelo C8. Cura na origem, `app/docs/LEIS.md:59` e `CLAUDE.md:11-12`. RED adversarial, `CLAUDE.md:22-23`. Escritor canônico, `app/docs/LEIS.md:65` e `CLAUDE.md:26-28`.

## 18/12 20:29 · sessao ad5ec50ef2f3 · DIA-DA-BATIDA-JUIZ-UNICO · verificador · origem=Code

RESUMO: bloqueia 4 | fila 3 | proximo: corrigir F1 e conferir a autoridade e o alcance da escrita da F3 | onde: app/ponto/services/esmeril_espelho.py:185

## 1. Achados bloqueantes

### B1 — F1: A6 publica três dias onde existem somente dois

A descrição da A6 exige hora extra semelhante em **3+ dias**. O contador usa uma lista de períodos, podendo repetir o mesmo dia julgado. O teste novo exige expressamente `[D1, D1, D2]` como resultado válido. `app/ponto/services/esmeril_espelho.py:20,188-194`, `app/ponto/tests/test_esmeril_espelho.py:184-195`.

O próprio contraexemplo da fixture demonstra a divergência. Três períodos com 60 minutos de HE, pertencentes a somente dois dias de jornada, fazem nascer A6. O copiloto recebe `ocorrencias=3` e a lavra da frota contabiliza três ocorrências sob a descrição de três dias. `app/ponto/services/esmeril_espelho.py:206-215,244-258`.

**BLOQUEIA por contrato não cumprido**, com produtor de produção no cron do Esmeril. A1 utiliza corretamente um conjunto de dias distintos. `app/config/crons.py:694`, `app/ponto/services/esmeril_espelho.py:184-187`.

### B2 — F1: ausência de resposta do juiz derruba o retrato inteiro

F1 carrega as batidas, calcula o motor e posteriormente consulta o histórico do juiz. O acesso `dia_por_pk[pk_por_instante[p.entrada]]` exige que a marca permaneça apurável entre essas operações. Ambas as assinaturas fazem esse acesso fora do tratamento de exceção do motor. `app/ponto/services/esmeril_espelho.py:167-191`.

Contraexemplo concreto:

- O motor calcula um período elegível para A1 ou A6.
- Outra operação retrata sua entrada pela porta existente.
- A consulta histórica exclui a PK retratada.
- A assinatura levanta `KeyError`. A lavra completa da frota é interrompida antes da publicação do retrato.

`app/ponto/registro_batida.py:392-400`, `app/ponto/turnos.py:3017-3024,3158-3164`, `app/ponto/services/esmeril_espelho.py:182-191,240-244,326-334`.

**BLOQUEIA por regressão de execução.** A BASE conseguia extrair a data do período já calculado. A existência desse intercalamento concreto na frota está [nao verificado].

### B3 — F3: `_eh_abertura` recebe julgamento com alimentação diferente da autoridade histórica

O único chamador de produção localizado passa `t.data_turno`. Entretanto, esse `t` vem de um pareamento local alimentado com os marcos fixos de `d0`, sem o mapa histórico de DNA, papéis da ata e segmentação por vínculo utilizados pelo juiz histórico. `app/ponto/management/commands/reconciliar_fantasmas.py:69-105`, `app/ponto/turnos.py:1898-1957`.

Contraexemplo:

- Segunda-feira tem escala diurna 08h–16h.
- Terça-feira tem escala noturna 23h–07h.
- E terça às 00h50, S terça às 07h.
- O juiz histórico examina os marcos de segunda, que não cruzam a meia-noite, e atribui a entrada à terça.
- `_completude`, examinando terça, fornece ao pareador a escala fixa 23h–07h. Sem mapa por dia, o pareador usa essa mesma escala como borda da segunda-feira e pode atribuir a jornada à segunda.

`app/ponto/turnos.py:300-317,1241-1289`, `app/ponto/management/commands/reconciliar_fantasmas.py:83-108`.

O teste R4 utiliza marcos compatíveis com a atribuição esperada e não exercita essa divergência de alimentação. `app/ponto/tests/test_completude_marcos_do_dia.py:70-99`.

**BLOQUEIA por contrato de autoridade não cumprido.** O efeito localizado é diagnóstico do reconciliador. A decisão de fechar o chamado se apoia separadamente no núcleo. `app/ponto/management/commands/reconciliar_fantasmas.py:186-232`.

### B4 — F3: abandono pode alcançar uma competência exportada que a BASE não alcançaria

O próprio R5 fornece o contraexemplo. Turno de 19/10, entrada física em 20/10 às 00h50. Aos 72h, F3 cria faltas de 20, 21 e 22/10. A BASE ainda recusaria o lançamento pela condição de quatro dias. `app/ponto/tests/test_abandono_nucleo.py:83-94`, `app/ponto/management/commands/marcar_abandono_provisorio.py:53-81`.

Com corte 21, a falta adicional de 20/10 pertence à competência 10. Se esta estiver exportada, o comando passa a alcançar uma competência anterior à da entrada física como consequência direta da troca. A porta de ausência contém dispensa expressa da trava para esse comando de RH. `app/ponto/janelas.py:22-45`, `app/ponto/services/ausencia.py:421-444`.

Existe caminho de escrita efetivo:

`garantir_ausencia` → `post_save` → `julgar_celula` → `carimbar` → alteração de `CelulaDia.ausencia`. Se veredito ou ata mudarem, há também agendamento do recálculo mensal. `app/ponto/services/ausencia.py:714-723`, `app/ponto/signals.py:180-183`, `app/ponto/services/cartorio.py:1588,2212`, `app/ponto/portas/celula.py:1817-1840,1557-1577`.

A guarda do cartório relativa à entrega tem predicados específicos. Uma célula vigente sem batida pareável no próprio dia pode seguir pela lavra normal. `app/ponto/services/cartorio.py:1287-1304,1648-1662`.

**BLOQUEIA pelo alcance adicional sobre competência exportada**, conforme o critério desta verificação. A existência efetiva de exportação nesse cenário, a alteração monetária e o movimento de um TXT entregue estão [nao verificado].

## 2. Achados de fila

| Achado | Contraexemplo e evidência |
|---|---|
| **FILA 1 — F4, mapa parcialmente ausente** | Dois períodos, mapa contendo somente o primeiro. Se o juiz recuperar o segundo, `erro_dia_da_jornada` permanece zero e a cópia entregue ao calculador elimina também seu contador de ausência de dia. A recuperação fica invisível no resumo. `app/ponto/management/commands/diff_calculador.py:215-229,278-299`, `app/ponto/calculador/alimentacao.py:87-96`. Produtor real de mapa parcial [nao verificado]. |
| **FILA 2 — F4, autópsia agrupa jornadas distintas** | E16–S20 em D e E03–S07h30 em D+1 são jornadas independentes no contraexemplo documentado pelo juiz. O gap de sete horas conserva ambas no mesmo bloco da autópsia, atribuindo os 510 minutos a D pela primeira PK. Limitação anterior à fatia, conservada pelo método de medição. `app/ponto/turnos.py:1250-1251`, `app/ponto/management/commands/e6_piso_autopsia.py:84-106`. |
| **FILA 3 — F2, hora da tentativa offline** | S às 06h50 recebida às 12h do dia seguinte conserva a data correta da jornada, porém `hora_tentativa` registra 12h. Problema anterior à troca. O contexto mantém ainda o timestamp efetivo e o recebimento, separadamente. `app/api/tests/test_dia_da_batida_f2.py:106-111`, `app/api/views.py:631-633,751-756`, `app/api/views_core.py:619-621,739-744`. Leitura dessa hora aninhada para decisão de negócio [nao verificado]. |

## 3. Conferência dos nove sítios

| Sítios | Autoridade e unidade |
|---|---|
| 28–29, F1 | Consulta `dia_das_batidas` por PK recuperada pelo instante da entrada. A1 conta dias. A6 conta períodos, incidindo B1 e B2. `app/ponto/services/esmeril_espelho.py:181-194`. |
| 01–02, F2 | Recorte singular do juiz depois da gravação. Uma data por saída identificada. `app/api/views.py:738-746`, `app/api/views_core.py:726-734`. |
| 05, F3 | Mapa histórico por PK em lote. Agrupa dias distintos e calcula minutos desde a meia-noite local da jornada. `app/chamados/services/desvio_escala.py:64-100,120-130`. |
| 12, F3 | Recebe `data_turno` obrigatoriamente. A alimentação anterior ao julgamento apresenta B3. `app/escala/utils.py:174-205`, `app/ponto/management/commands/reconciliar_fantasmas.py:98-105`. |
| 21, F3 | Consome `data_turno` do turno aberto histórico. Conta dias inteiros posteriores à jornada, mantendo o corte temporal de 72h. Incide B4. `app/ponto/management/commands/marcar_abandono_provisorio.py:46-81`. |
| 18, F4 | Prioriza o dia publicado pelo motor. Na lacuna, consulta o juiz por PK e transporta a resposta ao instante do período. `app/ponto/management/commands/diff_calculador.py:215-280`. |
| 19, F4 | Consulta o juiz por PK da primeira marca de cada bloco. Soma minutos dos pares completos. `app/ponto/management/commands/e6_piso_autopsia.py:71-106`. |

O universo histórico exclui retratadas, conserva a data física das sobras apuráveis e sobrepõe o dia dos turnos reclamantes. `app/ponto/turnos.py:3017-3054,3105-3113`.

## 4. Semântica, leitores e casos de borda

### F1

O Esmeril produz assinaturas, contagens e datas para o copiloto, a lavra da frota e a lista Cadastro x Realidade. A janela é inclusiva, da competência aberta mais antiga até ontem. O dia publicado passa a ser o da jornada. `app/ponto/services/esmeril_espelho.py:39-64,206-259`, `app/api/views_mensageria.py:1824-1825`, `app/escala/services/cadastro_realidade.py:1060,1146-1149`.

Dois períodos de um mesmo dia contam uma vez em A1. A6 conserva a multiplicidade problemática descrita em B1. A ausência de resposta causa B2. Sem vínculo ou sem células, os retornos continuam protegidos pelos ramos anteriores. `app/ponto/services/esmeril_espelho.py:98-105,166-194`.

### F2 — ambas as portas

**Nenhum consumo da chave incompleta foi encontrado no caminho normal.**

- O dedup antecipado e as decisões sobre a hora efetiva precedem a criação do contexto alterado. `app/api/views.py:514-629`, `app/api/views_core.py:497-617`.
- A gravação recebe os campos da batida, sem receber `contexto_anomalia`. Colisão e reutilização retornam sem emitir esse contexto. `app/api/views.py:660-692`, `app/api/views_core.py:648-680`.
- Na criação, o juiz preenche `data` ou retira a chave completa e o motivo correspondente. Só depois ocorre a entrega ao emissor. `app/api/views.py:738-760`, `app/api/views_core.py:726-748`.
- O emissor grava o contexto e gera perguntas. O leitor de `data_evento` trabalha com dia do fato e com a PK da última batida. `app/chamados/services/disputa_emissao.py:614-627,389-414,730-751`.

A saída órfã noturna, a diurna e a recebida dentro das 48h offline já recebiam a data final do juiz na BASE. A retirada da data provisória preserva esse resultado. `app/api/hora_do_aparelho.py:61-66`, `app/api/tests/test_dia_da_batida_f2.py:88-119`, `app/api/views.py:738-746`.

Na ausência de resposta do juiz, a batida permanece gravada e a hipótese de saída sem entrada sai do contexto. Uma exceção levantada pelo juiz pode interromper a resposta HTTP, risco já existente. A remoção desta fatia não cria esse caminho. `app/ponto/registro_batida.py:171-230`, `app/api/views.py:660-746`, `app/api/views_core.py:648-734`. Comportamento transacional sob todas as exceções em produção [nao verificado].

### F3 — desvio, abertura e abandono

O desvio utiliza minutos de relógio local desde a meia-noite da jornada. Uma volta às 02h do dia seguinte passa a valer 1560 minutos. O filtro físico de candidatas continua inclusivo nos dois extremos, com `hoje − 84 dias` até `hoje`. Assim, a janela de aquisição permanece civil e o agrupamento passa a ser por jornada. `app/chamados/services/desvio_escala.py:38-42,70-100`.

- Duas partes do mesmo dia entram no mesmo grupo. Sem dia julgado, a candidata é descartada. Sem marcos disponíveis, retorna `None`. `app/chamados/services/desvio_escala.py:54-98`.
- Os consumidores do desvio são o explicador e o flip automático. A causa e as notas do flip podem mudar, mas a seleção da batida para o flip precede a medição do desvio. `app/chamados/services/explicador.py:198-205`, `app/ponto/management/commands/flip_automatico.py:42-82`.
- Os três chamadores de `_eh_abertura` localizados foram atualizados. São o reconciliador e dois testes. `app/ponto/management/commands/reconciliar_fantasmas.py:105`, `app/escala/tests/test_abertura_dna.py:48`, `app/escala/tests/test_ancora_retroativa.py:128`.
- O abandono passa a produzir faltas a partir do dia seguinte à jornada, até ontem, inclusive. A alteração é compatível com L-085 e com o caso especificado no censo. O alcance de competência indicado em B4 exige resolução. `app/docs/LEIS.md:119`, `app/ponto/management/commands/marcar_abandono_provisorio.py:53-81`.

A falta provisória pode suspender cobranças por ausência aberta e alterar a célula, mesmo antes da decisão do DP. `app/ponto/turnos.py:2599-2609`, `app/ponto/signals.py:289-319`, `app/chamados/services/silencio_ausencia.py:60-96`.

### F4 — instrumentos

O DIFF soma rubricas por dia em horas, com intervalo de competência inclusivo. A lacuna irrecuperável de um período normal é declarada em quantidade de períodos e minutos trabalhados. A autópsia declara quantidade de blocos e minutos dos pares completos. `app/ponto/management/commands/diff_calculador.py:267-302,586-591`, `app/ponto/management/commands/e6_piso_autopsia.py:94-106,132-141`.

A saída antiga de ambos os instrumentos permanece reconhecível, acrescida dos contadores condicionais. Os dois comandos constam como atos de medição, e não encontrei leitor automático desses novos contadores nos chamadores pesquisados. Consumidores externos ou dinâmicos [nao verificado]. `app/config/crons.py:1129-1133,1163-1167`.

O DIFF conserva a autoridade do motor quando há publicação expressa. Em particular, o controle R2 exige preservar um dia publicado diferente do juiz histórico. `app/ponto/tests/test_instrumentos_dia_do_turno.py:125-135`.

## 5. Catracas

Executei os dois medidores estáticos em memória, sem Django e sem criação de arquivos. [nao verificado]

### Primeira catraca — correta

| Contagem | BASE, conforme censo fornecido | Árvore atual |
|---|---:|---:|
| J | 48 | **39** |
| P | 85 | **85** |
| E | 55 | **55** |

O detector oficial e o registro atual produziram diferenças vazias nos dois sentidos. As nove baixas correspondem às duas ocorrências de F1, duas de F2, três de F3 e duas de F4. As duas formas legadas retiradas correspondem ao DIFF e à autópsia. Os filtros P do desvio apenas mudaram de função. `app/ponto/tests/test_contract_no_batida_date.py:134-142,148-175,242-249,279-292,346-350,410-456`.

Nenhuma reclassificação J para P/E foi identificada no diff fornecido. `app/ponto/tests/test_contract_no_batida_date.py:410-456`.

### Segunda catraca — correta

| Registro | BASE fornecida | Atual |
|---|---:|---:|
| A1 | 6 | 6 |
| Pareadores | 9 | 9 |
| B1 | 51 | 48 |
| Derivações de dia | 54 | 51 |
| A2 menos A1 | 9 | 9 |
| B2 menos B1 | 126 | 121 |

As baixas B1 retiram três funções e quatro ocorrências. `assinaturas_do_colab` tinha duas, `medir_desvio` e `marcar_abandono_provisorio` tinham uma cada. As cinco baixas em `CLASSIFICAR` são as duas portas da API, `_eh_abertura`, `_dia_do` e a autópsia. `app/core/tests/test_medida_turno_do_par.py:131-132,191-311,314-412`.

Comparei números, identidades ordenadas, multiplicidades, `CLASSIFICAR` e composição com o resultado integral do medidor. Todos coincidiram. `app/core/medida_turno_do_par.py:335-454`, `app/core/tests/test_medida_turno_do_par.py:526-558,624-630`.

## 6. Dinheiro

- **F1.** O dinheiro do motor é consultado para classificar assinaturas. O leitor usado no cálculo de escala certa retorna antecipadamente por A2/A8, antes do trecho alterado. `app/escala/services/escala_certa.py:42`, `app/ponto/services/esmeril_espelho.py:107-111,167-194`.
- **F2.** A gravação e o agendamento financeiro da própria batida precedem a atribuição final da data do contexto. `app/ponto/registro_batida.py:222-230`, `app/api/views.py:660-746`, `app/api/views_core.py:648-734`.
- **F3.** Há alteração efetiva dos fatos persistidos, das células atingidas e potencialmente do fechamento. Faltas abertas não entram diretamente no dinheiro. Quando aprovadas, seus minutos são derivados do previsto e entram no contador de falta da folha. `app/ponto/turnos.py:2599-2609`, `app/ponto/models.py:892-903`, `app/folha/export.py:125-141`, `app/ponto/services/fechamento.py:1163-1165,1270`. O risco sobre exportadas está em B4.
- **F4.** A cópia alterada do resultado serve à medição local. A captura do fechamento substitui temporariamente `dia_pago.lavrar`, restaurando-o ao final. O caminho novo não entrega essa cópia à lavratura financeira. `app/ponto/management/commands/diff_calculador.py:127-145,296-302,346,452`.

Portanto, não é possível certificar impacto financeiro zero para F3. DIFF das competências 10, 11 e 12 [nao verificado].

## 7. Selos

| Fatia | Parecer |
|---|---|
| F1 | Os REDs mordem as datas e a cardinalidade de A1. O R4 de A6 cristaliza o contrato divergente de B1. A ausência de resposta concorrente não está coberta. `app/ponto/tests/test_esmeril_espelho.py:137-195`. |
| F2 | As caracterizações percorrem as duas portas reais. Os mutantes da data provisória mordem estruturalmente. Os da ausência da atribuição final e da retirada da chave mordem o comportamento. `app/api/tests/test_dia_da_batida_f2.py:65-158`. |
| F3 | R1/R2 comparam minutos e jornadas, R4 compara completude e R5 compara faltas persistidas. Faltam os casos de alimentação divergente e de competência exportada. `app/chamados/tests/test_desvio_escala.py:94-125`, `app/ponto/tests/test_completude_marcos_do_dia.py:70-99`, `app/ponto/tests/test_abandono_nucleo.py:83-105`. |
| F4 | Os REDs verificam destino dos minutos e declaração de lacuna. R4 injeta uma inconsistência na publicação do motor. É uma prova do tratamento da falha, cuja ocorrência pelo produtor real está [nao verificado]. `app/ponto/tests/test_instrumentos_dia_do_turno.py:114-166`. |

Os anexos x_5 e x_9 informam controles verdes e morte dos mutantes enumerados. A execução independente dessas baterias e da suíte completa está [nao verificado]. [nao verificado]

**Conclusão.** As baixas mecânicas são legítimas. Os quatro bloqueios são de comportamento e contrato. A árvore fornecida não contém metadados Git acessíveis, portanto usei x_1 para as comparações com a BASE. A identidade criptográfica da cópia está [nao verificado]. Nenhum arquivo foi alterado.

## 18/12 20:28 · sessao 0a7fd8317984 · MOTOR-LE-O-TURNO · verificador · origem=Code

RESUMO: bloqueia 3 | fila 7 | proximo: preservar a decisão da absorção, conferir a herança do dia pago e completar o DIFF financeiro | onde: app/ponto/turnos.py:1464-1511

Conferência estática da árvore disponível contra a main representada pelo diff x_1. Identidade Git do hash, execução dos REDs, mutantes, suíte inteira e DIFF de produção [nao verificado]. [nao verificado]

## 1. Achados do laudo anterior x_5

| Achado anterior | Situação atual | Evidência |
|---|---|---|
| BLOQUEIA 1 — pertença dos pares seguintes | Resolvido nas quatro geometrias indicadas pelo LAÇO. Permanece outra regressão pela absorção | `app/ponto/turnos.py:1506-1547` |
| BLOQUEIA 2 — HE paga sem decisão | Permanece. Acrescentaram-se controles que documentam o problema | `app/ponto/tests/test_teto_vira_aviso.py:593-656` |
| FILA 1 — carimbo perdido ao reparear | Permanece | `app/ponto/turnos.py:1307-1308` |
| FILA 2 — lavra parcial substitui retrato | Permanece | `app/ponto/management/commands/lavrar_teto_do_dia.py:33-36` |
| FILA 3 — comentários falsos | Parcialmente resolvida | `app/ponto/turnos.py:1445-1446`, `app/config/crons.py:556-558` |
| FILA 4 — dia do turno com marcos civis | Permanece | `app/ponto/turnos.py:1447-1469,208-219` |
| FILA 5 — excesso inferior a um minuto invisível | Permanece | `app/ponto/turnos.py:219` |

## 2. CLASSE, ORDEM E LIMITES

### BLOQUEIA 1 — A absorção pode eliminar outro par, inclusive diurno

A main separava pelo teto antes de chegar à pausa deslocada. A candidata permite que o excesso autorizado atravesse essa barreira, absorva duas batidas e execute `continue` **antes de registrar o pendente**. O adiamento do fecho ainda não protege essa trajetória. `app/ponto/turnos.py:1464-1495,1506-1508`.

Contraexemplo com vínculo contínuo, sem ata interveniente, intervalo cadastrado 01:00–02:00 e os seguintes marcos e batidas.

| Dia | Marcos | Batidas |
|---|---|---|
| D | 21:30–05:42 | 20:00 E |
| D+1 | 08:00–17:00 | 10:00 S, 10:30 E, 22:30 S |

Derivação de `app/ponto/turnos.py:85-89,1219-1241,1371-1398,1447-1495`.

- **Main:** o primeiro vão de 840 min excede 732. Separa e declara C9. O segundo par, de 720 min, cabe no teto diurno de 780.
- **Atual:** a exceção noturna permite absorver S das 10:00 e E das 10:30 como pausa deslocada. A última S produz um vão de 1.590 min, superior às 26 h. Separa sem C9. O68b recusa esse vão e O95 encontra E como última batida interna.

Resultado derivado de `app/ponto/turnos.py:1464-1518,1070-1087,1154-1174`.

**Consequência:** desaparecem o par diurno de 720 min e a C9 do primeiro excesso. Existe produtor de produção pela alimentação de DNA e template de `turnos_do_colab`, além da porta do motor. `app/ponto/turnos.py:1988-2001`, `app/ponto/motor_calculo_v2.py:511-553`.

Também há variante com o segundo par atravessando a meia-noite. S às 11:30, E às 13:30 em D+1 e S às 00:30 em D+2, cujo cadastro é 00:30–09:00. A main conserva o segundo par de 660 min. Na candidata, o primeiro excesso habilita a absorção e o teto da absorção encerra posteriormente a entrada aberta, deixando a última S órfã. `app/ponto/turnos.py:1371-1398,1483-1495`.

O próprio N8 demonstra que a trajetória da absorção mudou. Com E 20:00, S 10:00, E 10:30 e S 12:00, o teste exige agora um par de 960 min. Essa geometria foi expressamente incluída no LAÇO. As variantes acima demonstram o efeito adicional sobre pares fora da classe. `app/ponto/tests/test_teto_vira_aviso.py:230-241`.

Ocorrência na frota [nao verificado].

### Alcance direto da classe

| Geometria | Decisão |
|---|---|
| Teto 732, vão 733–1.560, jornada cruzada | Candidato ao fechamento final com aviso |
| Teto 732, vão 1.561 | Separa |
| Diurno 14:00–22:00, E 12:00 e S 01:00 | Continua separado pelo teto 720 |
| Sem marcos, folga sem marcos, 24x48 sem jornada declarada | Conserva envelope |
| Marcos iguais | `_teto_da_jornada` devolve `do_dia=False` |
| Previsto de 23 h, vão 1.561 | Fecha diretamente pelo teto 1.620 |

`app/ponto/turnos.py:85-89,1243-1252,1447-1472,1511-1513`.

A consulta do teto civil permanece. A consulta pelo dia da jornada foi acrescentada exclusivamente para autorizar a exceção. Em trajetória idêntica, isso protege os controles fora da classe. O BLOQUEIA 1 demonstra que a trajetória em si pode mudar. `app/ponto/turnos.py:1447-1464`.

O juiz da classe é o existente, inclusive sua definição de marcos iguais. A exclusão destes últimos vem de `do_dia`. `app/escala/servico_jornada.py:104-111`, `app/ponto/turnos.py:85-89,1461-1463`.

Os onze pares de origem e os três domingos representativos satisfazem o predicado nas geometrias da bateria. Seus fechamentos efetivos no histórico de produção [nao verificado]. `app/ponto/tests/test_teto_vira_aviso.py:22-75`.

### ORDEM

Para uma mesma trajetória, `_vespera_fecho` pode ser antecipada sem mudar seu valor. `_vespera` lê a entrada, os marcos e os turnos anteriores. O `append(b)` do fecho normal não altera esses insumos. Os ramos que modificam as batidas e consomem a saída terminam em `continue`. `app/ponto/turnos.py:1254-1263,1296-1303,1483-1513`.

A exceção passa a permitir uma trajetória que a main interrompia antes da pausa deslocada, conforme BLOQUEIA 1. `app/ponto/turnos.py:1464-1495`.

### LIMITES

| Guarda | Conferência |
|---|---|
| L-084 | Predicado circular e corte das duas pontas preservados no fecho. `app/ponto/turnos.py:334-346,1243-1252` |
| 26 h | Limite inclusivo da exceção preservado. `app/ponto/turnos.py:1451-1457` |
| O68b | Corpo preservado e executado antes da efetivação do pendente. `app/ponto/turnos.py:1015-1089,1522` |
| O95 | Corpo preservado e executado antes da efetivação. `app/ponto/turnos.py:1150-1175,1523` |
| Absorção | Guardas preservadas, alcançabilidade alterada. BLOQUEIA 1. `app/ponto/turnos.py:1464-1495` |
| Degenerado | Conserva a entrada corrente, declara a S órfã e continua. `app/ponto/turnos.py:1502-1505` |

O previsto de 23 h com vão de 1.561 min fecha pelo mesmo caminho nas duas versões. O teto é 1.620 min, a separação é falsa e o fecho normal ocorre antes de O68b. `app/ponto/turnos.py:85-89,1455,1511-1513`, `app/ponto/tests/test_teto_vira_aviso.py:121-129`.

## 3. FECHO FINAL

Os contraexemplos anteriores de pertença foram corrigidos porque o aberto e a órfã continuam ocupando seus dias durante o julgamento dos pares seguintes. O68b e O95 ainda podem consumir as pontas antes da efetivação. `app/ponto/turnos.py:1296-1303,1508-1547`.

Os controles específicos de O95 e O68b correspondem a essa ordem. `app/ponto/tests/test_teto_vira_aviso.py:243-268`.

### FILA 6 — Pendente descartado sem declaração de separado

Há um caminho explícito em que o pendente termina em silêncio. Se uma identidade aparece em mais de um turno, o `continue` abandona a decisão sem fechar nem declarar a separação. `app/ponto/turnos.py:1525-1542`.

Contraexemplo já escrito na bateria. E 17:30, sua cópia com mesmo PK e S 06:30. O resultado esperado contém entradas abertas, S órfã e nenhuma C9. O teste exige expressamente ausência do carimbo. `app/ponto/tests/test_teto_vira_aviso.py:270-285`.

A carga habitual lê as marcas gravadas e cria cópias por chamada de segmento. Um produtor de PK repetido dentro da mesma chamada de `parear_turnos` está [nao verificado]. `app/ponto/turnos.py:3197-3224,1988-1999`.

Com identidades únicas e ambas as pontas sobrevivendo nas formas exigidas, a efetivação ocorre. Quando uma recuperação consome uma ponta, a desistência é coerente com o contrato de sobrevivência. `app/ponto/turnos.py:1534-1547`.

O BLOQUEIA 1 fornece ainda uma perda de declaração **antes** da criação do pendente. `app/ponto/turnos.py:1492-1508`.

**Ordem da lista.** O fecho ocupa a posição do aberto e remove a posição da órfã. Os demais elementos mantêm sua ordem relativa, com deslocamento dos índices. `app/ponto/turnos.py:1543-1546`.

Leitores sensíveis à sequência:

- Adaptador dos períodos, que percorre os turnos na ordem fornecida. `app/ponto/adaptador_motor.py:36-86`.
- Último turno aberto vivo. `app/ponto/turnos.py:2005-2015`.
- Diagnóstico que apresenta a primeira entrada e a última saída. `app/ponto/services/diagnostico_escala.py:219`.

A porta por colaborador ordena novamente por `data_turno`. O motor ordena os períodos por instante da entrada quando passa pela composição da ata. `app/ponto/turnos.py:2002-2003`, `app/ponto/motor_calculo_v2.py:770-771`.

Não há retorno antecipado do corpo de `parear_turnos`. Seu retorno ocorre depois das recuperações e da efetivação. `app/ponto/turnos.py:1519-1550`.

## 4. CARIMBO

| Operação | Sítio |
|---|---|
| Escrita do atributo | `app/ponto/turnos.py:176-180` |
| Limpeza do atributo anterior | `app/ponto/turnos.py:1307-1308` |
| Declaração de separado | `app/ponto/turnos.py:1466-1467` |
| Declaração de fechado com aviso | `app/ponto/turnos.py:1547` |
| Leitura | `app/ponto/turnos.py:188-220` |
| Consumo pela lavra | `app/ponto/services/teto_na_lista.py:61-80` |

A leitura deduplica pela identidade das duas pontas, PK ou instância. Exige a sobrevivência do aberto e da órfã para separado, ou a entrada correspondente no turno fechado para aviso. As cópias por segmento preservam o PK. `app/ponto/turnos.py:183-219,1988-1999`.

A busca pelo atributo antigo `_separada_pelo_teto` nos arquivos Python de `app/` não encontrou ocorrências. O leitor atual é `app/ponto/turnos.py:201`.

**FILA 1 — Repareamento altera retroativamente o carimbo de um resultado conservado.**

Parear E 17:30 e S 06:30, guardar o resultado fechado com aviso e reparear as mesmas instâncias com cadastro corrigido. A limpeza apaga o atributo também da saída referenciada pelo resultado anterior. Um novo julgamento com outro teto pode igualmente substituir os fatos que aquele resultado antigo apresentava. `app/ponto/turnos.py:178-180,201,1307-1308`.

O teste verifica somente o segundo resultado. `app/ponto/tests/test_teto_vira_aviso.py:199-218`. Consumidor que retenha ambos os resultados dessa maneira [nao verificado].

## 5. DINHEIRO

### BLOQUEIA 2 — A pertença foi preservada no pareador, mas pode mudar no motor

Retomando exatamente a geometria do LAÇO:

| Dia | Batidas | Dia julgado atualmente |
|---|---|---|
| D | 14:00 E, D+1 04:30 S | D |
| D+1 | 05:00 E, 08:00 S | D+1 |

O teste pela porta `turnos_do_colab` exige 870 min em D e 180 min em D+1. `app/ponto/tests/test_teto_vira_aviso.py:456-487`.

Porém, o motor recebe agora a primeira saída às 04:30. O segundo período começa 30 min depois, dentro da herança de seis horas. Com vínculo contínuo, sem virada, a guarda de cobertura é falsa e `data_jornada` passa a ser `_prev_dj`, isto é, D. Na main, o primeiro período permanecia aberto e `_prev_fim` era `None`. `app/ponto/motor_calculo_v2.py:2639-2642,2663-2693,2707-2713`.

**Resultado:** o segundo par conserva D+1 no pareador, mas seus minutos são atribuídos a D no mapa financeiro. Esse mapa determina o corte da competência, a classificação do feriado e a lavratura diária. `app/ponto/motor_calculo_v2.py:2710-2720,2740-2745`, `app/ponto/services/dia_pago.py:197-210`.

Há produtor de produção. A conversão dos turnos conserva o período aberto na main e fornece a saída efetiva na candidata. `app/ponto/adaptador_motor.py:73-86`, `app/ponto/motor_calculo_v2.py:2601-2611`.

O teste novo termina antes dessa conferência financeira. `app/ponto/tests/test_teto_vira_aviso.py:478-487`. Reprodução integral e incidência na frota [nao verificado].

### BLOQUEIA 3 — Continua possível pagar HE nova sem decisão

Para E 17:30, S 06:30, previsto líquido 432 min e intrajornada suprimida de 60 min, a main mantém o par separado. A candidata fornece um período de 780 min ao motor. `app/ponto/turnos.py:1447-1472,1543-1547`.

| Configuração da janela | Base efetiva de HE | HE automática adicional |
|---|---:|---:|
| Integralmente ativa, piso zero, extra declarada zero | 492 min | 0 |
| Entrada ativa, saída desligada | 540 min | 48 HE50 |
| Desligada | 780 min | 120 HE50 + 168 HE100 |
| Sem vigência ou anterior à vigência | 780 min | 120 HE50 + 168 HE100 |

`app/ponto/motor_calculo_v2.py:1562-1567,1873-1878,1928-1948,1987-1992,3147-3162`.

Com a janela integral, os 240 min anteriores e os 48 posteriores são pendências. Há ainda 60 min de intrajornada indenizada em rubrica própria. `app/ponto/tests/test_teto_vira_aviso.py:519-536`, `app/ponto/motor_calculo_v2.py:3074-3094`.

O piso cadastrado e a extra declarada também permitem que minutos contem sem decisão individual. Por exemplo, piso de 60 permite os 48 min posteriores. A autorização pelo cadastro precisa entrar na análise financeira individual. `app/ponto/janela_he.py:127-136,197-200`.

### Contraexemplo com janela integralmente ativa

| Medida | Minutos |
|---|---:|
| E 00:00 e S 22:00 em D | 1.320 |
| Teto 21:30–05:42 | 732 |
| Distância circular da entrada ao marco | 150 |
| Distância ancorada da entrada | 1.290 |
| Distância ancorada da saída | 462 |

O pareador permite fechar porque sua L-084 circular exige ambas as pontas a mais de 180 min. O motor afasta a janela pela L-084 ancorada. `app/ponto/turnos.py:334-346,1243-1252`, `app/ponto/janela_he.py:20-70`, `app/ponto/motor_calculo_v2.py:1743-1758`.

Com os mesmos 432 min previstos e 60 indenizados, surgem **828 min de HE automática, 120 HE50 e 708 HE100**. O teste foi acrescentado nesta volta. `app/ponto/motor_calculo_v2.py:3147-3162`, `app/ponto/tests/test_teto_vira_aviso.py:627-656`.

O cadastro efetivo dos colaboradores alcançados, a vigência das janelas, as decisões vigentes e o saldo residual da frota [nao verificado].

### Dobra devida pelo ciclo

Na fixture N4, a dobra é 432 min, provenientes dos 492 min de base menos 60 indenizados. HE50 permanece zero. A dobra integra HE100 e deve ser excluída uma única vez no cálculo do residual exigido pelo aval. `app/ponto/tests/test_teto_vira_aviso.py:538-545`, `app/ponto/motor_calculo_v2.py:1994-2016,345-357`, `x_7_aval.txt:3`.

As quatro dobras mencionadas nos relatos anteriores e os respectivos 1.728 min efetivamente devidos na frota [nao verificado].

### Caminho até o gravado

| Etapa | Sítio |
|---|---|
| Pareamento e conversão em período | `app/ponto/motor_calculo_v2.py:551-579` |
| Dia da jornada e cálculo da rubrica | `app/ponto/motor_calculo_v2.py:2663-2745,3053-3162` |
| Publicação da pendência no espelho | `app/ponto/services/espelho.py:740-768,817,956-965` |
| Lavra da pendência | `app/ponto/services/he_pendente_lavrado.py:98-117` |
| Retenção por HE pendente | `app/folha/export.py:1128-1145` |
| Agregação mensal | `app/ponto/services/fechamento.py:1216-1223` |
| Lavratura diária | `app/ponto/services/fechamento.py:1461-1478` |
| Rubricas e gravação de DiaPago | `app/ponto/services/dia_pago.py:197-210,394-395` |
| Atualização de FechamentoMensal | `app/ponto/services/fechamento.py:1417-1427` |

Com janela desligada ou sem vigência, o espelho não constitui a pendência por esse caminho. A retenção por HE sem decisão não intercepta os 288 min decorrentes desse fechamento. `app/ponto/services/espelho.py:740-768`, `app/folha/export.py:1128-1145`.

### Competência exportada

**Sim, o gravado pode mudar.** O recálculo genérico permite escrita inclusive por evento, fora da guarda. A 09/2026 permanece guardada nas empresas que a exportaram. `app/ponto/services/fechamento.py:39-54,773-775,1417-1427,2266-2267`.

A L-113 autoriza o recálculo fora dessa guarda. A autorização para 10 e 11 consta de `app/docs/CORTES.md:714`, com o encaminhamento da diferença da 10 ao DP em `x_7_aval.txt:2`. A publicação de movimento exportado existe em `app/ponto/services/fechamento.py:1559-1560`.

Alteração efetiva de competência exportada, preservação material da 09 e entrega da lista ao DP [nao verificado].

O instrumento existente de DIFF parte dos colaboradores com `FechamentoMensal` gravado. Assim, sozinho, não comprova o universo exigido pelo LAÇO. `app/ponto/services/diff_frota.py:61-88`.

## 6. LISTA C9

| Exigência | Resultado |
|---|---|
| Contador | Um item por par, `total=len(itens)` e uma ocorrência por assinatura apresentada. `app/ponto/services/teto_na_lista.py:91`, `app/escala/services/cadastro_realidade.py:1130-1138` |
| Dono por competência | Insumos indexados pela competência do dia julgado e vínculo daquele dia. `app/ponto/services/teto_na_lista.py:62-80` |
| Juiz do dono | `e6_oraculo.InsumosDoDono.dono`. `app/ponto/management/commands/e6_oraculo.py:182-193` |
| Snapshot antigo | Cada item sem situação recebe `separado`. `app/ponto/services/teto_na_lista.py:111-123` |
| Idempotência sequencial | Chave histórica e `update_or_create` preservados. `app/ponto/services/teto_na_lista.py:101-108` |
| Português de usuário | As duas situações exigidas aparecem junto dos horários real e cadastrado. `app/escala/services/cadastro_realidade.py:427-441` |

A igualdade de ocorrências vale para o mesmo universo apresentado. Idempotência concorrente com `escopo_id=None` [nao verificado]. `app/inteligencia/models.py:89-105`.

**FILA 2 — Lavra parcial substitui retrato anterior.** Uma exceção em um colaborador retira todos os seus itens da nova medição. O comando grava antes de devolver erro. `app/ponto/services/teto_na_lista.py:81-93`, `app/ponto/management/commands/lavrar_teto_do_dia.py:33-36`.

**FILA 4 — Marcos civis associados ao dia da véspera.** Véspera 23:00–01:30, civil 04:00–06:00, E 00:00 e S 08:00. O aberto pertence à véspera, a separação usa teto civil 360 e a C9 apresenta o vínculo da véspera com os marcos civis. Herdado da main. `app/ponto/turnos.py:307-315,1447-1469,208-219`, `app/ponto/services/teto_na_lista.py:62-80`.

**FILA 5 — Excesso invisível no minuto apresentado.** E 17:30:00, S 05:42:01. O aviso existe, mas a lista exibe duração 732 min e teto 732 min. `app/ponto/turnos.py:1450-1457,219`, `app/escala/services/cadastro_realidade.py:438-440`.

**FILA 7 — Contador do snapshot e contador apresentado podem divergir.** Um snapshot com dois pares de duas empresas apresenta apenas uma ocorrência ao filtrar por uma empresa. A lista conta as assinaturas efetivamente exibidas. A igualdade absoluta depende de comparar universos equivalentes. Condição herdada da main. `app/escala/services/cadastro_realidade.py:1077-1079,1136-1138,1163-1170`.

## 7. Classes conhecidas de reprovação

| Classe | Veredito |
|---|---|
| Segundo juiz | A pergunta de classe usa a autoridade existente. `app/ponto/turnos.py:1453,1463` |
| Segundo escritor | O atributo conserva escritor único e a lavra utiliza o escritor histórico do snapshot. `app/ponto/turnos.py:176-180`, `app/ponto/services/teto_na_lista.py:101-108` |
| Relógio fora da borda | O fecho utiliza timestamps das batidas. A lavra captura um instante para o ato. `app/ponto/turnos.py:1447-1450`, `app/ponto/services/teto_na_lista.py:42-43` |
| Derivação paralela | Divergência entre dia julgado e dia posteriormente herdado pelo motor. BLOQUEIA 2. L-084 circular e ancorada produzem o BLOQUEIA 3 |
| Campo com dois significados | Marcos civis associados ao dia julgado. FILA 4 |
| Selo sem mordida | A bateria da pertença cobra o pareador, deixando descoberta a herança financeira. `app/ponto/tests/test_teto_vira_aviso.py:478-487` |

**FILA 3 — Documentação e comentários falsos.**

- O cron continua descrevendo C9 exclusivamente como pares separados. `app/config/crons.py:556-558`.
- Comentários ainda utilizam C9 como exemplo de cardinalidade por dia. `app/escala/services/cadastro_realidade.py:78,107,120`.
- O comentário afirma que o juiz da travessia garante marcos distintos, embora ele considere igualdade. `app/ponto/turnos.py:231-232`, `app/escala/servico_jornada.py:104-111`.
- A descrição de `_vespera` declara inalcançável o ramo do aberto, cuja preservação agora é justamente necessária aos casos de pertença do LAÇO. `app/ponto/turnos.py:1287-1299`, `app/ponto/tests/test_teto_vira_aviso.py:456-487`.

Os dois acertos de x_8 estão presentes. O registro de composição inclui `_identidade_batida` e a projeção civil inclui `data_local(orfa.saida.timestamp)`. São registros estruturais coerentes com o código. `app/core

[truncado em 20000 de 22943 caracteres]

## 18/12 20:21 · sessao 9c276023a047 · LIMPEZA-3-ORIGEM-1212-2010 · construtor · origem=Code

RESUMO: verde 0 | proximo: Code, opus final e APROVA-DIFF | onde: .claude/skills/raias-e-pouso/SKILL.md:74

### Regra acrescentada

> quem cria a copia nova de uma obra remove no mesmo ato as copias dela alem das 2 mais novas; o pouso remove todas as copias da obra pousada; antes, ref em refs/rescaldo; git worktree remove sem --force; sem script novo. PROIBIDO remover copia com processo vivo, copia suja, copia sem ref de volta, branch, volume ou dado de prod. [nao verificado]

`.claude/skills/raias-e-pouso/SKILL.md:75`. Nenhuma linha existente alterada.

### Testes [nao verificado]

- **RED** contra a skill da base, rc 1 pela ausência das cinco frases (`bin/tests/test_copias_por_obra.sh:12`).
- Selo novo verde, com três mutantes vermelhos. Seção apagada, limite trocado de 2 para 3 e frase do pouso apagada (`bin/tests/test_copias_por_obra.sh:47`).
- Selo de preservação verde, rc 0, 881 linhas congeladas e oito MORDE vermelhos (`bin/tests/test_claude_md_regras_preservadas.sh:223`).

O `.ref`, regenerado por `--escrever-linhas`, passou de 879 para 881 linhas. **Entraram 2, saíram 0** (`bin/tests/claude_md_linhas.ref:642`, `bin/tests/claude_md_linhas.ref:774`).

### Pendências

Suite integral, demais selos, certificação pelo Code, opus final e APROVA-DIFF [nao verificado]. [nao verificado]

Ato único fora do escopo desta volta [nao verificado].

Nenhum commit realizado. [nao verificado]

## 18/12 20:19 · sessao 8f4b3d7c6c30 · PISTA-PESO · verificador · origem=Code

RESUMO: vermelho | proximo: corrigir a reabertura na volta | onde: x_3_brief.md:23

**A. Conferência**

- Conferem o limite de parallel 8, as duas vagas atuais, o custo por entrada de `estado` e a ausência de admissão por peso. `bin/suite.sh:201-204,514-547`, `x_4_servidor.sh:38-43`, `x_5_roda.sh:26-36`.
- Conferem os quatro selos e sua classificação corrigida. `bin/codex_pergunta.sh:338-359`, `CLAUDE.md:297-307`.
- Carga, núcleos, memória, tempos, falso zero, tamanhos dos scripts, 5566 entradas e 1,7 GB: **[nao verificado]**. Isso não muda a necessidade da cura demonstrada pelo código.

**B. Escopo**

- A admissão, a retenção, a FIFO estrita e a entrega separada dos painéis cabem nos dois avais. `x_7_os_dois_avais.txt:1-2`, `.claude/skills/paradas-e-avais/SKILL.md:40-46`.
- **Bloqueio:** na volta, o servidor antigo aceita `pede` imediatamente após seu rename, mesmo com `fechada` presente. Contraria o caso de teste que exige entrada fechada durante a troca. O rename final precisa constituir a reabertura, após a conferência dos arquivos. `x_3_brief.md:23,47`, `x_4_servidor.sh:12-27`. [nao verificado]

**C. Lei**

- O rito pétreo e o contrato do cancelamento conferem. `CLAUDE.md:297-307`, `app/docs/RELATO-ARQUIVO.md:45752`.
- Falta explicitar a condição de desligamento exigida pelo contrato de instrumento. `app/docs/PISTA.md:174-179`, `x_3_brief.md:30`.

**D. Pronto**

Verificável por RED e mutantes, invariante de peso ≤ núcleos, hashes das duas instalações, timeout isolado dos painéis e quatro medidas por pista durante duas horas antes e depois. `x_1_aval.txt:1`, `x_3_brief.md:34-61`.

Resultados efetivos, instalação, igualdade dos scripts e cobertura dos 24 casos: **[nao verificado]**.

perguntas de lei: 0

## 18/12 20:19 · sessao 1c1320f99972 · PISTA-PESO · verificador · origem=Code

RESUMO: vermelho | proximo: corrigir o fechamento durante instalação e volta | onde: x_3_brief.md:23

**A. Conferência**

- O estado percorre `runs` inteiro, com dois processos por entrada terminada ou rodando e um por entrada na fila. A condição do aval para incluir retenção foi satisfeita. `x_4_servidor.sh:34-40`.
- Conferem o parallel padrão 8, as duas vagas atuais e a divisão fixa por dois. `x_4_servidor.sh:15-23`, `x_5_roda.sh:24-34`, `bin/suite.sh:514-547`.
- O PAREI citado em `RELATO:3` aparece na linha 5 fornecida em x_8. O item 12 de x_2 esclarece a diferença entre cópia e árvore viva. `x_8_contrato_e_corte.txt:3`.
- Cópia dos quatro arquivos, igualdade por diff, 2632/3461 bytes, 5566 entradas, 1,7 GB e demais medidas operacionais: [nao verificado]. Isso não muda a decisão de corrigir a admissão e a retenção, sustentada pelos scripts.

**B. Escopo**

A divisão do trabalho, incluindo os painéis como entrega separada da mesma obra, cabe nos dois avais. O cancela tem contrato próprio. `x_7_os_dois_avais.txt:1-2`, `app/docs/RELATO-ARQUIVO.md:45752`.

Restam duas divergências técnicas:

1. O servidor antigo ignora `fechada`. Entre sua reinstalação por rename e a conferência dos hashes, já aceita pedidos. O caso que exige entrada fechada durante a volta fica descoberto. `x_4_servidor.sh:11-27`, `x_3_brief.md:23,47`.
2. O cliente antigo aceita o ping ampliado e o estado preservado. Logo, reverter somente o cliente pode deixar as pistas elegíveis. Os dois atos de desligamento continuam necessários. `bin/suite.sh:501-516`, `x_3_brief.md:26,30`.

**C. Lei**

A retenção, a admissão por peso e o rito dos selos cabem no corte e na cláusula pétrea. A classificação dos dois selos fechados confere. `app/docs/LEIS.md:557`, `CLAUDE.md:293-305`, `bin/codex_pergunta.sh:344-358`, `bin/tests/test_suite_rota_pista.sh:44`, `bin/tests/test_acorda.sh:60-61`.

**D. Pronto**

Verificável por RED, mutantes, teste concorrente da instalação e volta, certificação inteira, hashes instalados e comparação das quatro medidas por pista, durante duas horas antes e depois. `x_3_brief.md:58-61`, `app/docs/CORTES.md:780` (x_8). Resultados efetivos [nao verificado].

perguntas de lei: 0. As pendências são de encaixe técnico. `.claude/skills/paradas-e-avais/SKILL.md:40-46`.

## 18/12 20:18 · sessao 43ee57d9cdda · LIMPEZA-3-ORIGEM-1212-2010 · verificador · origem=Code

RESUMO: verde | proximo: gravar recibo e abrir construtor_s1 | onde: app/docs/RELATO.md:10339

**A. Números.** Conferem 387 saídas (371 + 9 + 7), 50 restantes, 37,12 GiB liberados, 413 refs e 227 arquivos de patch. Das refs, 412 pertencem às cópias removidas e uma à cópia retida. [x_5_auditoria.txt:45-51; app/docs/RELATO.md:10339]

O destino da unidade restante de 494 − 56 − 437 é [nao verificado]. Está fora do lote autorizado neste aval.

**B. Execução.**

- Ref gravada e relida, patch guardado e guarda repetida antes da remoção. Auditoria com zero refs divergentes, objetos ruins ou patches faltantes. [ato5/ato.py:221-245; x_5_auditoria.txt:46-50]
- As 46 cópias de obras vivas e as quatro vetadas por propriedade do cache estão justificadas pela guarda exigida no aval. [app/docs/RELATO.md:10340]
- O recibo final contém motivos, refs, patches e disco antes/depois. [app/docs/RELATO.md:10339]

A equivalência integral com a guarda do ato4, o lançamento exato do ato7, a natureza de cada processo vivo e a correspondência integral dos patches com os arquivos originais estão [nao verificado]. A auditoria fornecida sustenta a decisão.

**C. Lei.** Sem oposição. O `!` autoriza o ato nos seus limites. A petreidade entrega a construção ao Codex, com opus final e APROVA-DIFF. [CLAUDE.md:210; CLAUDE.md:297-304; app/docs/CORTES.md:768]

**D. Brief.** Compatível. A regra permanente segue o aval de origem, com ref prévia, remoção sem `--force`, proteção das cópias sujas e selo. [x_4_brief.md:16-20; x_6_aval_de_origem_1212_2010.txt:1]

**E. Pronto.** Faltam linha na skill, selo verde, rito da petreidade e censo por obra comprovando até duas cópias por obra viva e zero por obra pousada. [x_6_aval_de_origem_1212_2010.txt:1; app/docs/BACKLOG.md:2970]

O censo final permanece [nao verificado]. É condição de conclusão da obra.

perguntas de lei: 0

## 18/12 20:16 · sessao f9ff67052374 · PISTA-PESO · verificador · origem=Code

RESUMO: vermelho | proximo: corrigir a drenagem dos pedidos e esperas antigos | onde: x_3_brief.md:23

**A. Conferência**

- Os 2632 e 3461 bytes conferem com os textos de x_4 e x_5. A igualdade entre as duas instalações, o `diff` e a origem dos quatro arquivos ficam [nao verificado].
- O estado percorre todo `runs`, com duas chamadas externas por entrada terminada ou rodando e uma por entrada na fila. A retenção está autorizada. `x_4_servidor.sh:34-40`.
- Há uma imprecisão restante. A roda pode interromper a varredura no primeiro antecessor vivo e depois esperar exclusivamente pelas travas. `x_5_roda.sh:13-35`, `x_3_brief.md:24`.
- Os cinco sítios de simulação e a classificação dos quatro selos conferem. A segunda volta pelo Codex é permitida pelo wrapper atual. `bin/tests/test_suite_rota_pista.sh:59,477`, `bin/tests/test_acorda.sh:386`, `bin/tests/test_suite_pista_c16.sh:89,365`, `bin/tests/test_suite_pouso_na_pista.sh:133`, `bin/codex_pergunta.sh:345-359`.
- A PETREA consta pousada em `da8da484c`. A indicação de `4ea9994d6` como commit do pouso diverge do registro, sem alterar a decisão sobre a segunda volta. `app/docs/RELATO.md:5111`, `x_2_texto_da_sessao.md:17`.

**B. Escopo**

A admissão por peso, FIFO estrita, retenção, versionamento e entrega separada dos painéis cabem nos dois avais. O contrato do cancela também está contemplado. `x_7_os_dois_avais.txt:1-2`, `app/docs/RELATO-ARQUIVO.md:45752`.

**Bloqueante técnico:** um `pede` antigo pode estar antes do `mkdir` durante a drenagem e lançar o executor novo depois da troca, sem peso gravado. Uma `espera` antiga também pode ficar bloqueada indefinidamente se a retenção mover sua pasta durante o `sleep`. A decisão 4 precisa contemplar ambas as chamadas antigas. `x_4_servidor.sh:11-33`, `x_3_brief.md:23-24`.

**C. Lei**

A cura dessa corrida é exigida pela LEI-AKITA 6. A decisão técnica cabe à sessão. O rito pétreo permanece obrigatório. `CLAUDE.md:24-25,293-307`, `.claude/skills/paradas-e-avais/SKILL.md:40-45`.

**D. Pronto**

Verificável pelos REDs, mutantes, prova de admissão concorrente, troca drenada, reversão, versão instalada e pelas quatro medidas por pista, 2 h antes e 2 h depois, registradas no RELATO. `x_3_brief.md:30,34-57`, `x_8_contrato_e_corte.txt:4`.

Os 5566 registros, 1,7 GB, dez núcleos, carga, memória, ociosidade, tempos de estado e falha do NOC ficam [nao verificado]. Nenhum altera a autorização da retenção, pois a varredura integral está comprovada. `x_4_servidor.sh:34-40`.

Os 24 REDs anexos e as medições completas ficam [nao verificado].

perguntas de lei: 0

## 18/12 20:15 · sessao 8f630cefe867 · PISTA-PESO · verificador · origem=Code

RESUMO: vermelho | proximo: fechar a janela da troca drenada | onde: x_3_brief.md:23

**A. Conferência**

- Confere o diagnóstico estrutural. Há duas vagas fixas, teto individual de 8, varredura integral de `runs` e custo de dois processos por entrada terminada ou em voo, um por entrada na fila. As correções de x_2 procedem. `x_4_servidor.sh:34-40`, `x_5_roda.sh:11-35`, `bin/suite.sh:201-204,514-547`.
- As cinco simulações do ping antigo e o mutante conferem. `bin/tests/test_suite_pista_c16.sh:89,365`, `bin/tests/test_suite_pouso_na_pista.sh:133`, `bin/tests/test_suite_rota_pista.sh:59,477`, `bin/tests/test_acorda.sh:386`.
- Núcleos efetivos, carga, memória, fila de CPU, tempos, falso zero do NOC, 5.566 entradas, 1,7 GB, tamanhos e identidade dos scripts [nao verificado]. Isso não invalida o diagnóstico estrutural.

**B. Escopo**

Os três itens do aval e a retenção permanecem contemplados. FIFO estrita é decisão técnica compatível com o aval. `x_7_os_dois_avais.txt:1-2`, `.claude/skills/paradas-e-avais/SKILL.md:40-46`.

Restam duas falhas no desenho:

1. Um `pede` antigo iniciado antes do rename pode criar sua pasta depois da conferência de drenagem. Na reversão, o servidor anterior também ignora `fechada`. A troca precisa cobrir pedidos antigos ainda em andamento. `x_3_brief.md:23`, `x_4_servidor.sh:11-27`.
2. A reserva do ID precisa consultar também `runs_antigos`. O formato sem ano permite colisão com recibo arquivado. `x_3_brief.md:24,29`, `x_4_servidor.sh:24-25`.

**C. Lei**

- A afirmação de que o wrapper recusaria os dois selos fechados está superada. O código atual permite sua construção pelo Codex, mediante rito pétreo. x_2 item 16 resolve a espera. `bin/codex_pergunta.sh:338-358,416`, `CLAUDE.md:293-305`.
- O contrato do cancela confere. O contrato e o corte novos foram fornecidos em x_8, cuja presença na árvore viva permanece [nao verificado]. `app/docs/RELATO-ARQUIVO.md:45752`, `app/docs/PISTA.md:174-180`.

**D. Pronto**

Verificável pelo selo de admissão, REDs e mutantes, bateria completa com os selos fechados ajustados, teste de timeout independente dos painéis, comparação dos hashes instalados e quatro medidas por pista nas duas janelas de 2 h. Resultados e os 24 casos do anexo mencionado [nao verificado]. `x_1_aval.txt:1`, `x_3_brief.md:56-58`, `CLAUDE.md:22-23,172-174,301-305`. [nao verificado]

perguntas de lei: 0

## 18/12 20:12 · sessao 70ce1d9b7f19 · LIMPEZA-3-ORIGEM-1212-2010 · verificador · origem=Code

RESUMO: vermelho | proximo: reconferir os vetos e completar o recibo do ato | onde: app/docs/RELATO.md:10440

**A. Números**

- Das 494 cópias, 56 saíram e 438 ficaram. As 437 do aval correspondem a 360 por commit fora de branch e 77 sujas. Uma adicional ficou abaixo do piso. (RELATO.md:10341) [nao verificado]
- Conferem 371 + 9 = 380 apagadas, 57 restantes, 405 refs e liberações de 35,83 e 0,72 GiB. (RELATO.md:10408,10440; x_3_ato.txt:329,377,379)
- O BACKLOG ainda registra espera pelo `!` e construção pelo opus, informações superadas. (x_2_registros.md:19; PROMPTS.md:4024; CLAUDE.md:297)

**B. Execução**

- **Refs:** criadas e relidas antes da remoção, incluindo pontas do reflog. (ato5/ato.py:84–102,221–230)
- **Patches:** gravados, conferidos por hash e comparados novamente. Os quatro caches são excluídos, assim como uma classe adicional de `__pycache__`. A checagem final compara o status, deixando uma janela para alteração de conteúdo. (ato5/ato.py:103–118,125–156,231–242)
- **Vetos:** 53 cópias ficaram por obra com processo vivo e quatro por pasta de outro dono. O segundo motivo excede o literal. A função `voo` também aceita qualquer processo que mencione a obra. (RELATO.md:10439–10440; ato5/ato.py:71–82,157–159)
- **Recibo:** faltam os totais de apagadas por motivo e a consolidação dos dois atos numa linha. (RELATO.md:10408,10440)

Correspondência integral do lote, integridade de cada ref e patch, função dos processos vetados e causa das dez mudanças intermediárias: [nao verificado]. Isso impede certificar integralmente o ato.

**C. Lei viva**

Nenhuma oposição ao ato autorizado foi encontrada. O `!` satisfaz a exigência de autorização e a L-004 exige cumprimento literal das condições. (LEIS.md:62,67; CLAUDE.md:189–192,204–211; CORTES.md:768)

**D. Brief**

- A referência a dois itens de x_1 está errada. A regra permanente vem do aval da origem, registrado em PROMPTS.md:3863. As proteções futuras constam também em RELATO.md:4842.
- Codex construtor e opus final com APROVA-DIFF conferem com a pétrea vigente. (CLAUDE.md:297–305)
- O literal completo do aval original de 12/12 está [nao verificado]. Isso impede certificar integralmente as palavras propostas no brief.

**E. Pronto**

- Resolver os vetos remanescentes e medir novamente o inventário: até duas cópias por obra viva e zero por obra pousada. (BACKLOG.md:2970; RELATO.md:10440)
- Pousar a regra e os selos verdes após a PUBLICADOR-NUMA-PASSADA, com APROVA-DIFF e primeiro efeito real registrado. (PROMPTS.md:3883; CLAUDE.md:301; .claude/skills/raias-e-pouso/SKILL.md:68–72)

perguntas de lei: 0

## 18/12 20:08 · sessao 4914f46965d2 · PISTA-PESO · leitura · origem=Code

RESUMO: bloqueia 5 | proximo: reduzir | onde: x_3_brief.md:20-31

## 1. Decisão pela lei viva

**DECIDIDO PELA LEI — PRINCIPIO e MENOS-E-MAIS: reduzir o escopo técnico da transição.** (CLAUDE.md:158-180)

Os cinco pares de laudos mostram convergência. As divergências anteriores foram sendo incorporadas ao brief. Os dois últimos furos atingem a concorrência entre executores e o cancelamento. Ambos admitem correção localizada. (x_3_brief.md:20-31, x_5_roda.sh:11-37,54-63)

O item (c) da LEI-PELO-CODEX exige contagens comprovadas para caracterizar automaticamente o laço. Os laudos fornecidos não apresentam essas contagens. O disparo automático fica [nao verificado]. (CLAUDE.md:213-221)

O problema operacional relatado é de 16 trabalhadores disputando 10 núcleos, com `estado` levando 32 segundos na pista3. A medição está no aval. Sua confirmação independente permanece [nao verificado]. O impacto em colaboradores e minutos por competência também permanece [nao verificado]. (x_1_aval.txt:1, app/docs/CORTES.md:717)

### O que sai

- A convivência entre executores antigos e novos. Retirar a decisão 4 e o correspondente caso de compatibilidade com jobs antigos em voo. Exigir drenagem completa para a instalação e a reversão. (x_3_brief.md:23,47)

Essa redução elimina uma família inteira de corridas entre dois mecanismos de admissão e dispensa presumir peso 8 para executores antigos que poderiam ter recebido qualquer peso de 1 a 8. (x_4_servidor.sh:15-27, x_5_roda.sh:25-37)

### O que fica

| Aval | Entrega preservada |
|---|---|
| PISTA-PESO-1812-1905, item 1 | Admissão por peso nas duas pistas e certificação em parallel 8. (x_7_os_dois_avais.txt:1) |
| Item 2 | NOC e vercodex em paralelo, timeout individual e indicação de ausência de resposta. (x_7_os_dois_avais.txt:1) |
| Item 3 | Servidor e executor versionados, instalados a partir do repositório. (x_7_os_dois_avais.txt:1) |
| Medição | Quatro medidas por pista, durante 2 h antes e 2 h depois. (x_7_os_dois_avais.txt:1) |
| PISTA-PESO-SCRIPTS-1812-1920 | Retenção, pois a condição de varredura integral está demonstrada. (x_7_os_dois_avais.txt:2, x_4_servidor.sh:34-40) |

FIFO, reserva atômica, identidade única dos jobs, adequação da rota e contrato do cancela permanecem necessários ao funcionamento coerente do instrumento. (x_3_brief.md:20-31, app/docs/RELATO-ARQUIVO.md:45752)

A redução respeita a origem, o escritor único e o escopo literal dos avais. A obra continua sujeita ao rito completo de concorrência e ao rito pétreo dos dois selos fechados. (CLAUDE.md:11-31,171-174,293-307, app/docs/LEIS.md:59-65,557)

## 2. Os dois furos do último par

### 2.1. Executor antigo na fila — procede

Em 10 núcleos, um executor novo reserva peso 8. Um executor antigo que permaneceu na fila pode adquirir `.trava.2` e iniciar outro peso 8, totalizando 16. A instalação dos arquivos novos não altera o executor antigo que já está rodando. (x_5_roda.sh:11-37)

**Texto para o brief:**

> Antes de instalar ou reverter, fechar a entrada de pedidos e drenar todos os executores, pedidos em publicação e containers da versão vigente.
> Trocar os arquivos e o cliente com a entrada fechada.
> Reabrir somente após conferir a instalação completa nas duas pistas. (x_3_brief.md:23,30)

**RED:** manter um executor antigo de peso 8 enfileirado e tentar instalar. A troca deve aguardar sua conclusão. Repetir na reversão com executor novo enfileirado. Nenhum pedido atravessa a barreira durante a troca. (x_5_roda.sh:11-37, x_3_brief.md:30)

### 2.2. Cancela entre a leitura do rc e o docker run — procede

O executor lê a ausência de `rc`. O cancela grava 130 e tenta matar um container ainda inexistente. O executor prossegue e cria o container depois do cancelamento. (x_4_servidor.sh:47-54, x_5_roda.sh:54-63)

**Texto para o brief:**

> Lançamento e cancela disputam a mesma exclusão por job até a confirmação do nascimento do container.
> Cancela impede definitivamente qualquer lançamento posterior e somente libera o peso após confirmar a saída do container.
> Se o nascimento ou a saída forem incertos, a reserva permanece. (x_3_brief.md:22,31)

**RED:** suspender o executor imediatamente após a última leitura de `rc`, cancelar e depois soltá-lo. O Docker falso deve registrar zero lançamentos posteriores. Inverter a ordem e provar que o cancela encerra o container antes de liberar o peso. (x_5_roda.sh:54-63)

## 3. Conferência integral do brief

### (a) O brief precisa decidir antes de construir — 5 bloqueios

| Nº | Lacuna e estado concreto que falha | Decisão necessária |
|---|---|---|
| 1 | Executor antigo enfileirado atravessa a troca e ignora a admissão nova. (x_3_brief.md:23,30, x_5_roda.sh:25-37) | Drenagem completa, conforme 2.1. |
| 2 | Cancelamento libera peso antes de um lançamento ainda possível. (x_3_brief.md:22,31, x_5_roda.sh:54-63) | Exclusão entre lançamento e cancela, conforme 2.2. |
| 3 | Container encerrado, banco não apagado. O cancelamento retorna erro, mas o brief não determina o estado seguinte, a resposta de `espera` nem como repetir a limpeza. (x_3_brief.md:31,43) | Fixar o estado de cancelamento pendente e a repetição da limpeza. O encerramento definitivo deve ser publicado uma vez. | [nao verificado]
| 4 | Em 10 núcleos, jobs de pesos 8 e 2 estão em voo, com tempos restantes diferentes. Os totais do ping são iguais se os pesos forem trocados entre eles, embora a espera por outro peso 8 seja diferente. (x_3_brief.md:26-27) | Escrever a fórmula da estimativa, sua precisão, o tratamento da insuficiência de dados e a comparação com o limite. Uma estimativa agregada simples é suficiente se sua regra for explícita. |
| 5 | Os 200 terminados mais novos podem estar cancelados. Arquivá-los pela regra atual pode deixar os oito últimos terminados visíveis fora de `runs`. (x_3_brief.md:24,31,46) | Definir se a retenção conta terminados visíveis ou todos os terminados, preservando os oito últimos visíveis no estado. |

Os cinco pontos são decisões técnicas pelas regras existentes. (CLAUDE.md:199-203)

### (b) O construtor e o verificador do diff resolvem com RED

São os seguintes os casos adicionais identificados na leitura do código e dos consumidores.

#### Admissão, identidade e concorrência

1. **Reserva parcialmente publicada.** O `pede` morre após criar a pasta e antes de escrever peso e ordem. RED com interrupção entre essas gravações. A pasta incompleta deve ter destino definido, sem furar a fila nem impedir seu andamento indefinidamente. (x_4_servidor.sh:24-27, x_3_brief.md:20-22) [nao verificado]

2. **Executor atrasado.** A pasta fica 60 s sem PID, recebe rc 130 e depois o executor finalmente nasce. RED provando que ele não recria nem reativa o job encerrado. (x_5_roda.sh:6-9,24, x_3_brief.md:21)

3. **PID reciclado.** Um executor morreu e outro processo recebeu seu PID. A verificação por `kill -0` pode considerar o dono vivo. RED com identidade de processo diferente, garantindo que ele nunca seja morto por engano. (x_5_roda.sh:9,18, x_4_servidor.sh:53)

4. **Docker retorna erro com container ainda vivo.** O executor atual prossegue até `fim` mesmo quando a remoção do container falha. RED com erro de transporte, container vivo e novo pedido disputando a capacidade. O peso permanece reservado. (x_5_roda.sh:58-73)

5. **Docker indisponível.** Distinguir ausência confirmada de container de falha ao consultá-lo. RED em que `inspect` falha por indisponibilidade e outro job tenta ocupar o peso supostamente livre. (x_5_roda.sh:65-67, x_3_brief.md:22)

6. **Publicação do término.** Atualmente `fim` escreve o rc antes de escrever o fim. O cancela também escreve rc antes da limpeza. RED com `espera`, retenção, término normal e cancelamento concorrentes. O rc terminal precisa representar um término consolidado. (x_5_roda.sh:8,68-73, x_4_servidor.sh:30-32,50-53)

7. **Colisão com o arquivo histórico.** Um ID já existe em `runs_antigos`, mas está livre em `runs`. `mkdir` apenas em `runs` aceitaria sua reutilização. RED com o mesmo SHA e segundo nos dois diretórios, incluindo a virada anual. (x_3_brief.md:24,29, x_4_servidor.sh:24-26)

8. **Falha de criação de pasta.** Permissão negada ou disco indisponível podem produzir um pedido sem pasta válida. RED exigindo recusa sem ID aceito e sem lançamento. (x_4_servidor.sh:24-27)

#### Cancelamento e histórico

9. **Validação exata do ID.** O servidor atual aceita `.` e `..` na gramática da porta e os interpola nos caminhos. RED com esses valores, prefixo, ID inexistente e ID válido. Preservar também a consulta a IDs antigos válidos, inclusive o sufixo de sete caracteres permitido pelo servidor atual. (x_4_servidor.sh:6,13-14,24,28-50)

10. **Limpeza concorrente.** Dois cancelamentos simultâneos, ou um cancelamento concorrente com a recuperação de dono morto, podem disputar o encerramento. RED exigindo uma transição terminal, limpeza repetível e nenhuma liberação duplicada de peso. (x_3_brief.md:22,31, x_5_roda.sh:8)

11. **Limpeza precisa dos bancos.** RED com banco principal, clones numerados e bancos de IDs semelhantes. Somente `test_<id>` e `test_<id>_N` do job alvo podem desaparecer. Simular também erro do comando SQL e verificar o retorno. (x_5_roda.sh:59, app/config/settings/ci.py:17, x_3_brief.md:31)

12. **Arquivo durante a leitura.** `espera` pode começar em `runs` e, antes de ler `rc`, o arquivador mover a pasta. O leitor ficaria esperando eternamente no caminho antigo. RED com rename intercalado na espera, no log e no cancela. (x_4_servidor.sh:28-32,41-50, x_3_brief.md:24)

13. **Retenção bloqueando a admissão.** Percorrer e mover milhares de pastas sob a trava de admissão pode atrasar o próprio pedido. RED instrumentando a duração da seção crítica e a chegada de um pedido durante o arquivamento. (x_3_brief.md:22,24)

14. **Reversão do histórico arquivado.** O servidor antigo procura exclusivamente em `runs`. A volta precisa restaurar a acessibilidade dos jobs movidos, sem sobrescrever registros. RED instalando a versão anterior sobre um HOME já submetido à retenção e consultando um job arquivado. (x_4_servidor.sh:28-50, x_3_brief.md:24,30)

#### Rota e recibos

15. **Cancelamento no consumidor.** `bin/suite.sh` exige cabeçalho de recibo e linha `imagem=`. A nova resposta `cancelado`, rc 130, cai na coleta incompleta e pode virar erro de infraestrutura. RED pela porta normal de `suite.sh`, verificando reconhecimento explícito do cancelamento sem repetir o job nem certificar a suite. (bin/suite.sh:685-755, x_3_brief.md:31)

16. **Peso maior que a capacidade do host.** Ainda que a estimativa de espera seja pequena, um job de peso 8 nunca cabe numa pista de 6 núcleos. RED exigindo inelegibilidade antes do `pede`, inclusive na tentativa da segunda pista. (bin/suite.sh:589-606,637-649, x_3_brief.md:22,27)

17. **Ping inválido.** Campos ausentes, repetidos, negativos ou ilegíveis não podem virar peso zero ou capacidade disponível. RED para cada classe e para falha de `nproc`. (x_3_brief.md:26-27, bin/suite.sh:501-516)

18. **Ping e estado de instantes diferentes.** Um job termina entre as duas consultas. Os pesos do ping podem referir-se a uma população diferente dos horários lidos em `estado`. RED verificando que a estimativa escolhida não produz número indevido nem falha aritmética. (bin/suite.sh:501-513,541-547)

19. **Limite fracionário.** O C16 prova que 1800 s entram e 1800,5 s são recusados. A mudança de fórmula precisa preservar o julgamento da fronteira e substituir o mutante correspondente. (bin/tests/test_suite_pista_c16.sh:225-233,365-366)

20. **Default remoto e local.** O cliente tem default local 4, mas omite `--parallel` no pedido remoto, cujo default é 8. RED para ambos os caminhos, preservando os pesos efetivamente passados ao executor. (bin/suite.sh:191,665-669, x_4_servidor.sh:15-23)

21. **Imagem trocada durante a preparação concorrente.** A trava `.prepara` é liberada antes do lançamento, que usa a tag `latest`. Outro executor pode carregar outra imagem nesse intervalo. RED simulando a troca da tag e verificando que as camadas certificadas correspondam à imagem realmente executada. (x_5_roda.sh:38-63, bin/pista_certifica.sh:48-56)

#### Instalação e selos

22. **Versão parcial instalada.** Trocar somente `pista.sh` ou somente `roda.sh` cria um par incoerente. RED da barreira de instalação e conferência determinística do digest dos dois arquivos. (x_3_brief.md:5,26,30)

23. **Fixtures coerentes com a capacidade.** Os quatro selos precisam fornecer pesos conforme cada cenário. A fixture de duas pistas chega a representar dois jobs simultâneos em oito núcleos, situação que deve ser reconstruída como cenário válido sob a nova admissão. (bin/tests/test_suite_rota_pista.sh:477-485, bin/tests/test_suite_pista_c16.sh:89-98, bin/tests/test_suite_pouso_na_pista.sh:133-140, bin/tests/test_acorda.sh:386-387)

24. **Âncoras dos mutantes.** Além do C16, o selo fechado da rota possui mutantes ancorados no fluxo de escolha da segunda pista e na coleta de recibos. Conferir as âncoras atingidas pelo diff, preservando as asserções na segunda volta pétrea. (bin/tests/test_suite_rota_pista.sh:721-746,830-839)

### (c) Já está coberto pelo brief

| Ponto | Prova documental |
|---|---|
| Admissão por peso, teto, rejeição acima dos núcleos e disputa da última folga | x_3_brief.md:20,22,35-38 |
| FIFO, pasta sem PID segurando a vez e virada do ano para jobs novos | x_3_brief.md:21,36,40,44 |
| Morte do executor e retenção do peso perante Docker sem resposta | x_3_brief.md:22,39 |
| Retenção sem apagar histórico e eliminação de processos por entrada | x_3_brief.md:24-25,46 |
| Colisão simultânea do mesmo SHA | x_3_brief.md:29,41 |
| Recusa do servidor antigo pela rota nova e data no final do ping | x_3_brief.md:26-27,48-49 |
| Contrato do cancela, identidade, trilha no servidor e no RELATO | x_3_brief.md:31,42-45, app/docs/RELATO-ARQUIVO.md:45752 |
| Manutenção das credenciais exclusivamente na pista | x_3_brief.md:28 |
| Certificador em somente leitura | bin/pista_certifica.sh:48-119 |
| Selo novo chamado pela régua existente | bin/regua.sh:134-145 |
| Segunda volta dos selos fechados após a PETREA, opus final e APROVA-DIFF | x_3_brief.md:52, CLAUDE.md:293-307 |

Duas correções textuais cabem junto da revisão. O desenho aponta para anexos com nomes trocados, enquanto os scripts fornecidos são x_4 e x_5. A afirmação de que cada job percorre toda a fila a cada cinco segundos precisa considerar a interrupção no primeiro antecessor vivo. (x_3_brief.md:5,24, x_5_roda.sh:14-22)

## 4. Fechamento da obra

- O corte está indexado em `app/docs/LEIS.md:557`. O registro do corte e do contrato consta do anexo x_8, com as referências `app/docs/CORTES.md:361,780` e `app/docs/RELATO.md:10450`. Sua presença na árvore viva permanece [nao verificado].
- A entrega do NOC e do vercodex pela sessão continua obrigatória, com teste de uma pista respondendo enquanto a outra estoura seu prazo. (x_7_os_dois_avais.txt:1) [nao verificado]
- As medições antes e depois, os hashes efetivamente instalados e os resultados RED, verde e mutantes permanecem [nao verificado]. (x_3_brief.md:30,52) [nao verificado]

**Perguntas de lei: 0.** Corrigir os cinco pontos de desenho de uma vez e entregar os casos da seção (b) ao construtor e ao verificador. (CLAUDE.md:199-221, app/docs/PISTA.md:174-180)

## 18/12 20:03 · sessao 19f7d443f1e3 · PISTA-PESO · verificador · origem=Code

RESUMO: vermelho | proximo: fechar a transicao entre os servidores antigo e novo e a corrida do cancela | onde: x_3_brief.md:22-23,31

**A. Conferência**

- LEI-AKITA 6 e teto de `parallel 8` conferem. `CLAUDE.md:24-25`, `app/docs/PROMPTS.md:2835`, `bin/suite.sh:201-204`.
- Confirmados o padrão remoto 8, as duas vagas fixas, a divisão por 2 e a varredura integral de `runs`, com duas chamadas externas por entrada terminada ou rodando e uma por entrada na fila. x_2 corrigiu essas referências. `x_4_servidor.sh:15-40`, `x_5_roda.sh:25-35`, `bin/suite.sh:514-547`.
- Os cinco simuladores de ping e a classificação dos dois selos fechados conferem com `bin/codex_pergunta.sh:293-303`, `bin/tests/test_suite_rota_pista.sh:59,477` e `bin/tests/test_acorda.sh:386`.
- Horário, núcleos, carga, fila de CPU, memória, tempos, queda do NOC, 5.566 entradas, 1,7 GB, tamanhos e igualdade dos scripts [nao verificado]. Esses números não mudam a decisão.

**B. Escopo**

A divisão em duas voltas, a retenção, a FIFO estrita e a entrega separada dos painéis cabem nos avais. O item dos painéis continua devido. `x_1_aval.txt:1`, `x_7_os_dois_avais.txt:2`, `x_2_texto_da_sessao.md:2-4,7`.

Restam dois furos técnicos:

- **Transição:** um runner antigo já na fila ainda pode adquirir `.trava.2` e iniciar sem respeitar a reserva nova. O brief cobre o antigo em voo, mas precisa garantir a admissão também durante instalação e reversão. `x_5_roda.sh:11-37`, `x_3_brief.md:22-23,30`.
- **Cancela:** existe intervalo entre a última leitura de `rc` e o `docker run`. O cancelamento precisa impedir que o runner lance posteriormente o container cujo peso foi liberado. Falta esse caso adversarial. `x_5_roda.sh:54-63`, `x_3_brief.md:31`.

**C. Lei**

O contrato e o corte fornecidos em x_8 são compatíveis com o rito pétreo e o contrato do cancela. Os dois furos acima exigem correção técnica pela admissão literal e pelo escritor único. `CLAUDE.md:24-32,293-307`, `app/docs/LEIS.md:140,557`, `app/docs/RELATO-ARQUIVO.md:45752`.

**D. Pronto**

Verificável por RED e mutantes, incluindo transição e cancelamento concorrente, soma dos pesos ≤ núcleos, versão instalada nas duas pistas, certificação em 8, painel com timeout individual e as quatro medidas por pista nas duas janelas de 2 h. `x_3_brief.md:20-31`, `x_1_aval.txt:1`. Execução e resultados [nao verificado].

perguntas de lei: 0

_4509 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
