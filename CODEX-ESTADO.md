# CODEX-ESTADO

> Ultima resposta processada: **21/12/2026 08:22** · publicado em **21/12/2026 08:22** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 21/12 08:22 · sessao 171134f2b893 · NOTURNO-NAO-APURADO · leitura · origem=Code

## BRIEF

**PAPEL:** construir.  
**OBRA:** NOTURNO-NAO-APURADO.  
**CONSTRUTOR:** Codex e5.  
**BASE:** MAIN `81417fa8f6c2d0d13fc89e499046abf32665fdc1`, hash informado no pedido [nao verificado] pelo Git local.  
**AVAL:** ORDEM-PRODUTO-2112-0815, item (2). **Teto de uma volta**, conforme x_4 e `app/docs/PROMPTS.md:4157`.

Reconstruir a cura pela regra vigente sobre a MAIN. A INTERVALO-PRE-ASSINALADO-CONTRATO encerrou sem pouso em 20/12 às 19:06. Seu código experimental não integra esta base. `app/docs/CORTES.md:386`.

### 1. O que aproveitar da e4

| Cura da e4 | Decisão sobre a MAIN |
|---|---|
| Mypy, quatro erros | Descartar o hunk de x_5 que introduz `Sequence`, `_TrechoDaJornada` e anotações para `pares_por_dia`, `trechos_abertos_por_dia` e `_intervalo_preparado`. A MAIN calcula o período diretamente em um único laço. Esses objetos intermediários pertenciam à INTERVALO. `app/ponto/motor_calculo_v2.py:2659`, `:2743`; `app/docs/RELATO.md:12652`. |
| Censo do juiz de escala | Preservar `TOMADORES = {}`. O tomador em `_cadastro_intervalo_da_jornada` era da INTERVALO. `app/escala/tests/test_contract_juiz_escala.py:70`, `:235`; `app/docs/RELATO.md:158`, `:12652`. |
| Catraca da composição | Preservar o registro da MAIN. As três funções acrescentadas em x_5 — `_pausas_do_dna`, `_pausas_nominais`, `cadastro_intervalo_do_dia` — pertenciam à composição experimental da INTERVALO. A MAIN usa `_time`, `intervalo_cadastrado` e `periodos_do_dia`. `app/core/tests/test_medida_turno_do_par.py:133`; `app/ponto/juiz_batida.py:136`, `:225`, `:267`. |
| Anti-vacuidade da API | Preservar inicialmente a fixture 19:00–07:01. A entrada já está no marco. A igualdade 11,0 = 11,0 também ocorreu na volta_c56 da INTERVALO. A MAIN documenta autoridade 12,02 e leitor 12,0 contra foto 11,0. Executar o selo. `app/api/tests/test_espelho_app_fonte_e_geometria.py:96`, `:115`, `:120`; `app/docs/RELATO.md:12672`. |
| Relógio riscado | Aproveitar a correção de x_5, com gabarito 735/366/0/0 e as duas pontas presentes, sem relógios riscados no turno que cruza. Esta é a correção da e4 atribuída à NOTURNO. `app/colaboradores/tests/test_relogio_riscado_calendario.py:141`, `:155`; `app/docs/RELATO.md:12652`, `:12673`. |

### 2. Alcance da construção e arquivos

**Regra autorizada**

- Folga trabalhada paga o adicional noturno das horas efetivamente trabalhadas, inclusive com HE recusada ou pendente. A decisão de HE conserva seu efeito sobre a HE. `app/docs/CORTES.md:755`; `app/docs/PROMPTS.md:299`.
- A entrada anterior ao marco tem o mesmo alcance da saída, exclusivamente no 12x36 e Comercial cujo turno previsto cruza a meia-noite. Vale para trabalhado e noturno. Partido permanece fora. Pontualidade pela lei de 01/10. `app/docs/CORTES.md:766`; `app/docs/PROMPTS.md:14`.
- O `!` do motor é exclusivamente NOTURNO-NAO-APURADO-V2-2311-1700, aplicado ao efeito dos dois cortes posteriores acima e à proteção do pagamento duplicado expressamente determinada para esta obra. `app/docs/PROMPTS.md:2838`, `:3969`, `:3980`; `app/docs/RELATO.md:13125`.

**ARQUIVOS: produção autorizada**

- `app/ponto/motor_calculo_v2.py`
- `app/ponto/calculador/alimentacao.py`
- `app/ponto/calculador/periodo.py`
- `app/ponto/janela_he.py`, somente se necessário no recorte da entrada já autorizado. `app/docs/CORTES.md:755`.

**Sítios da MAIN para a cura**

1. **Folga bloqueada.** `_dia_sem_previsto_fora_da_janela` recebe o período já calculado, zera suas rubricas e colapsa o carimbo para impedir que o oráculo libere HE indevida. Preservar exclusivamente o noturno devido da folga, empregando `_por_folga` e a medida noturna existente. Manter bloqueio da HE, pendência e demais rubricas conforme o cadastro e a decisão vigente. `app/ponto/motor_calculo_v2.py:1594`, `:1622`, `:1656`, `:1670`.

2. **Entrada.** Reutilizar o predicado da saída em `_saida_efetiva`, que já consulta `turno_cruza_meia_noite` e a habilitação do regime. Aplicar a recuperação da entrada em `_janela_do_par` com a mesma resposta da autoridade. Preservar piso, teto, vigência, extra fixa e classificação da HE. `app/ponto/motor_calculo_v2.py:1860`, `:1900`, `:1944`, `:1950`; `app/ponto/janela_he.py:107`.

3. **Base da HE.** Preservar a geometria recortada das duas pontas para medir a HE, inclusive quando somente a entrada é recuperada. O trabalhado e o noturno recebem o trecho autorizado pelo V2. Conferir os cálculos do 12x36, Comercial e o juiz de pontualidade, que ainda usa a entrada recortada. `app/ponto/motor_calculo_v2.py:1976`, `:1987`, `:3054`, `:3146`, `:3510`, `:3578`, `:3600`, `:3845`.

4. **Leitores.** A alimentação segmenta pelas pontas efetivas e pela base da HE. A releitura recalcula trabalho, intervalo e noturno. Ambos precisam conservar o significado das duas geometrias. Para a FT bloqueada, a alimentação deve transportar o noturno devido mesmo com o par colapsado, preservando outras parcelas do mesmo dia. `app/ponto/calculador/alimentacao.py:133`, `:157`, `:169`, `:370`, `:537`; `app/ponto/calculador/periodo.py:755`.

5. **Duplicação.** A soma do motor inclui todos os objetos de `periodos_ft`. A releitura já possui a identidade do par cru por jornada e o portão B-P4b. Impedir que a recuperação do noturno da folga produza duas parcelas pagáveis desde o motor, e conservar a deduplicação na releitura. `app/ponto/motor_calculo_v2.py:324`, `:342`, `:2776`; `app/ponto/calculador/periodo.py:707`, `:737`.

A projeção existente de `rubricas_ft` e a lavratura do adicional da folga já oferecem os caminhos de consumo. `app/ponto/calculador/regras.py:803`, `:977`; `app/ponto/services/dia_pago.py:238`, `:255`, `:281`.

**ARQUIVOS: testes autorizados** [nao verificado]

- `app/ponto/tests/test_he100_dia_sem_previsto.py` — folga bloqueada, autorizada e lavraturas motor/oráculo. `:69`, `:203`, `:214`.
- `app/ponto/tests/test_noturno_v4_janela_dia_do_turno.py` — entrada e jornada noturna. `:185`, `:191`.
- `app/ponto/tests/test_ramo2b_turno_que_cruza.py` — alcance, Comercial, Partido e DiaPago. `:243`, `:261`, `:279`, `:285`, `:291`.
- `app/ponto/tests/test_o280_bateria_da_lei.py` — I28, P4c e RED do par repetido em FT. `:5042`, `:5133`, `:5383`.
- `app/colaboradores/tests/test_relogio_riscado_calendario.py` — gabarito e apresentação das pontas. `:127`.

**ARQUIVOS: proibidos**

- `app/ponto/juiz_batida.py`, `app/ponto/turnos.py`, `app/core/juizes.py`, `app/escala/`, `app/chamados/` e demais caminhos de julgamento, escala e vínculo. `app/docs/CORTES.md:755`, `:766`; `app/docs/PROMPTS.md:4157`.
- `app/core/tests/test_medida_turno_do_par.py`, `app/escala/tests/test_contract_juiz_escala.py`, `app/core/tests/test_contract_mypy.py`, `app/mypy.ini` e `app/api/tests/test_espelho_app_fonte_e_geometria.py`. São controles a executar sobre a MAIN. `app/docs/RELATO.md:12652`, `:12672-12673`.
- `app/ponto/services/fechamento.py`, `app/ponto/services/dia_pago.py`, `app/ponto/calculador/regras.py` e escritores de folha. Os leitores existentes oferecem a passagem necessária à rubrica. `app/ponto/calculador/regras.py:977`; `app/ponto/services/dia_pago.py:238`.
- Qualquer outro arquivo de produção, instrumento, configuração ou dial, assim como competência exportada. Proibidos juiz novo, reforma de intervalo, mudança da decisão de HE e cura da atribuição D+1. `app/docs/CORTES.md:755`, `:766`; `app/docs/LEIS.md:140`; `app/docs/PROMPTS.md:4157`.

A emenda do item (1) da L-097 está autorizada para o pouso. `app/docs/CORTES.md:330`, `:755`. Nenhuma lei nova, conforme L-117. `app/docs/LEIS.md:140`.

### 3. REDs pela REGRA, antes do código

Escrever cadastro, batidas e resposta esperada antes da implementação, nos termos da L-110. `app/docs/LEIS.md:138`.

**Entrada, alcance e pontualidade**

| Caso | Resposta esperada pela regra |
|---|---|
| 12x36 previsto 23:00–05:00, batidas 22:30–04:30, sem pausa | 360 min trabalhados, 360 min noturnos de relógio, desconto de pontualidade zero. `app/docs/CORTES.md:766`; `app/docs/PROMPTS.md:14`. |
| Previsto 23:00–05:00, batidas 22:30–05:00, sem pausa, HE pendente ou recusada | 390 min trabalhados e noturnos de relógio, HE paga zero. Repetir em 12x36 e Comercial. `app/docs/CORTES.md:755`, `:766`. |
| Controle diurno 12x36, previsto 07:00–19:00, batidas 06:51–19:06, piso zero, HE pendente | 720 trabalhados, 15 fora da janela, dois relógios riscados. `app/colaboradores/tests/test_relogio_riscado_calendario.py:127`; `app/docs/CORTES.md:766`. |
| Partido previsto atravessando meia-noite | Entrada antecipada continua submetida ao recorte vigente. Preservar também o controle da saída. `app/ponto/tests/test_ramo2b_turno_que_cruza.py:146`, `:279`; `app/docs/CORTES.md:766`. |
| 12x36 previsto 16:00–04:00, batidas 15:51–04:06 | 735 trabalhados, 366 noturnos de relógio, zero minutos fora do trabalhado, HE paga zero. As pendências das pontas são 9 e 6 min. Nenhum relógio riscado nas três telas. `app/colaboradores/tests/test_relogio_riscado_calendario.py:141`, `:155`; `app/docs/CORTES.md:766`. |

A conversão da hora noturna segue a régua aplicável ao cadastro, inclusive CLT art. 73, art. 59-A, CCT e L-035/L-036. Preservar adicional, redução e prorrogação próprios de cada instrumento. `app/docs/LEIS.md:85-86`, `:667`, `:687`; `app/core/regua_cct.py:185`, `:470`.

**Folga trabalhada**

Caso sintético, folga com escala certa, janela vigente, par 22:00–02:00 e nenhuma pausa descontada. Com HE recusada e, separadamente, pendente, o adicional incide sobre 240 minutos noturnos de relógio. Em cadastro com fator 8/7, são `240 × 8/7` minutos legais. Em cadastro que afasta a redução, são 240 minutos legais. HE paga zero; previsto zero; bloqueio da FT e pendência conforme a decisão existente. `app/docs/CORTES.md:755`; `app/docs/LEIS.md:85-86`; `app/ponto/tests/test_he100_dia_sem_previsto.py:69`.

Cobrir também autorizado, folga diurna e feriado isolado sem folga como controles. Conferir a rubrica efetivamente lavrada no motor e no oráculo. `app/ponto/tests/test_he100_dia_sem_previsto.py:214`, `:220`; `app/ponto/services/dia_pago.py:238`, `:261`.

**RED obrigatório — col200, 30/10**

O registro da cópia descreve o mesmo par **02:00–06:00 devolvido duas vezes em FT**, sem batida repetida, faltando a entrada do turno. Os dois somavam zero. A recuperação da folga faria pagar 205 minutos duplicados. `app/docs/RELATO.md:13125`, `:14701`.

- Pela CLT art. 4, L-099 e L-110, a parcela física deve ser computada uma única vez. Para o valor registrado, **205 minutos uma vez, jamais 410**. `app/ponto/tests/test_o280_bateria_da_lei.py:5383`; `app/docs/RELATO.md:13125`; `app/docs/LEIS.md:124`, `:138`.
- Cadastro individual, pausa, unidade exata dos 205 minutos e decisão de HE desse dia [nao verificado]. Reproduzir a forma medida com fixture sintética declarada e gabarito calculado pela regra, usando dois objetos do mesmo par cru e da mesma jornada. `app/ponto/tests/test_o280_bateria_da_lei.py:5446`, `:5450`.
- Exigir o adicional uma única vez na soma do motor, na releitura e na lavratura. HE recusada ou pendente continua zero. A duplicação é ESTRUTURA, conforme o registro da obra. `app/ponto/motor_calculo_v2.py:342`; `app/ponto/calculador/periodo.py:737`; `app/ponto/services/dia_pago.py:238`; `app/docs/RELATO.md:13125`.
- Controle com dois pares físicos distintos, para que o portão não descarte trabalho legítimo. A identidade é o par cru no dia da jornada. `app/ponto/calculador/periodo.py:628`, `:713`, `:737`.

### 4. Os sete vizinhos da e3

Rejulgar pelo V2 os gabaritos que registravam a entrada recortada, conforme x_1.

| Teste na MAIN | Resposta pela regra | [nao verificado]
|---|---|
| `test_noturno_v4_janela_dia_do_turno.py:185`, `:191` | NOITE_COMUM 18:55–07:00, 725 min, fora 0; par 17:58–06:26, 748 min, fora 0; conservar o outro par de 295 min. `:82`, `:98`. |
| `test_ramo2b_turno_que_cruza.py:262` | RED6: 17:50–05:50, 720 trabalhados, 420 noturnos de relógio, fora 0, HE 0. `:109`. |
| `test_ramo2b_turno_que_cruza.py:265`, `:301` | RED7: 17:58–06:26, 748 trabalhados, 420 noturnos de relógio, fora 0, HE 0. DiaPago recebe `(748 + 295)/60` horas trabalhadas. `:113`, `:291`. |
| `test_o280_bateria_da_lei.py:5207` | I28: primeiro par 18:51–07:04 = 733 min; segundo 11 min; total 744. Conservar gêmeo HE11 e pino v2 HE0, dia, CxR e intra. `:5133`, `:5254`. |
| `test_o280_bateria_da_lei.py:5076` | P4c: no turno noturno 19:00–07:00, par 17:30–18:30 passa a ter 60 min trabalhados. Conservar o selo do portão de inversão usando caso diurno fora do alcance V2, com premissa que efetivamente inverta. `:5042`, `:5082`. |

Todos os novos gabaritos decorrem de `app/docs/CORTES.md:766`. Execução sobre a candidata e5 [nao verificado].

### 5. Mutantes da regra

Registrar os mutantes na abertura da construção.

| Mutante | RED que deve matar |
|---|---|
| Restaurar `e = e_anterior`, a entrada recortada | Entrada noturna recuperada; relógio voltaria a 726. `app/colaboradores/tests/test_relogio_riscado_calendario.py:155`. |
| Recuperar entrada também em turno que não cruza | Controle diurno perde os 15 min fora da janela. `app/colaboradores/tests/test_relogio_riscado_calendario.py:134`. |
| Recuperar entrada do Partido | Controle de alcance do Partido. `app/ponto/tests/test_ramo2b_turno_que_cruza.py:279`. |
| Usar a ponta recuperada na base da HE sem autorização | RED de HE pendente/recusada e controles de base. `app/ponto/motor_calculo_v2.py:1976`, `:3054`, `:3510`; `app/docs/CORTES.md:766`. |
| Usar trabalhado recortado no teto de pontualidade | 23:00–05:00 com 22:30–04:30, desconto devido zero. `app/docs/PROMPTS.md:14`; `app/docs/CORTES.md:766`. |
| Voltar a zerar o noturno na FT bloqueada | REDs de folga pendente e recusada. `app/ponto/motor_calculo_v2.py:1656`. |
| Liberar as demais rubricas junto com o noturno | RED de HE bloqueada. `app/ponto/tests/test_he100_dia_sem_previsto.py:69`. |
| Eliminar a passagem do adicional da FT bloqueada ao oráculo | Divergência entre as duas lavraduras. `app/ponto/calculador/alimentacao.py:370`, `:537`. |
| Retirar a proteção contra a cópia do par cru | RED nominal da FT paga duas vezes. `app/docs/RELATO.md:13125`; `app/ponto/calculador/periodo.py:737`. |

Aplicar RED-CERTO e testes de fatia. Executar os mutantes uma vez na cadeia que abre o opus final, pelo MUTANTE-SO-NO-FIM-1712-1745. `app/docs/CORTES.md:760`.

### 6. Rescaldo de x_3

Os quatro FAIL herdados da INTERVALO reapareceram juntos na volta_c56: mypy, tomador da geradora, composição congelada e anti-vacuidade 11,0 = 11,0. O registro posterior destinou essas quatro curas à INTERVALO c57 e somente o relógio à NOTURNO. `app/docs/RELATO.md:12652`, `:12672`, `:12673`, `:12678`.

Executar os quatro selos na e5 e exigir ausência desses FAIL. Se houver erro novo de mypy causado pela implementação autorizada, curá-lo na origem. Preservar os gabaritos e contratos existentes. `app/core/tests/test_contract_mypy.py:19`, `:25`; `app/escala/tests/test_contract_juiz_escala.py:235`; `app/core/tests/test_medida_turno_do_par.py:488`; `app/api/tests/test_espelho_app_fonte_e_geometria.py:120`.

### 7. Arquivos em comum e espera

| Obra em voo | Arquivos em comum com a e5 |
|---|---|
| DIA grupo (a) — `disputa_emissao.py`, `escala/utils.py`, `vigia_pareador_celula.py`, `turnos.py` | Nenhum no escopo declarado da e5. Sítios da MAIN em `app/ponto/tests/test_contract_no_batida_date.py:172`, `:232`; `app/ponto/services/vigia_pareador_celula.py:111`; `app/ponto/turnos.py:1864`. |
| O50 | Nenhum entre os arquivos identificados da c21: `leitor_celula.py`, `supra_juiz.py`, `previsto_cego.py`. `app/docs/RELATO.md:1123`, `:1125`. |
| ESMERIL c420 | Nenhum. A fatia trata do selo `test_censo_antes_da_vaga.sh`. `app/docs/CORTES.md:932`. |
| RF2b | Nenhum comprovado pelos sítios registrados de fio e testes. Relação integral dos arquivos do diff RF2b [nao verificado]. `app/docs/RELATO.md:3`, `:1247`. |

**Espera da e5:** nenhuma dependência de pouso por arquivo comum comprovada entre essas quatro frentes. Respeitar a fila de vagas já despachadas, c420, ga, gb, gd e rf2b, e a precedência vigente. `app/docs/RELATO.md:1247`; `app/docs/CORTES.md:843`; x_4.

A futura fatia da DIA que toca o motor exige coordenação de junção pelo arquivo comum `motor_calculo_v2.py`. Seu `!` dos 14 sítios pertence à DIA. `app/docs/CORTES.md:928`.

### 8. Entrega e teto

Uma volta de construção e verificação sobre a MAIN. Entregar diff restrito, RED pela regra, recorte verde, mutantes mortos, inteira e evidências para opus final. O DIFF das competências 11 e 12 deve ser por colaborador e rubrica, exclusivamente em sombra, preservando a competência exportada. `app/docs/CORTES.md:755`, `:760`; `CLAUDE.md:307`. Medida de produção atual [nao verificado].

Se o teto terminar com vermelho ou achado, declarar o resultado e o sítio exato, conforme ORDEM-PRODUTO-2112-0815 (x_4; `app/docs/PROMPTS.md:4157`). Nenhuma ampliação de escopo ou lei nova. `app/docs/LEIS.md:140`.

**A PRIMEIRA linha do `r.md` é obrigatoriamente:**

`RESUMO: verde|vermelho|achado | proximo: <passo> | onde: arquivo:linha` [nao verificado]

## 21/12 08:22 · sessao 1d8e4eb14a9b · ORDEM-CADASTRO-CELULA · leitura · origem=Code

RESUMO: achado | proximo: construtor oc1, pela origem dos escritores, com reserva dos arquivos em comum | onde: app/ponto/portas/celula.py:267-357

## 1. Estado vivo

**A obra está solta e continua necessária.** A COMPETENCIA-PAGA-UM-JUIZ encerrou sem pouso. A ORDEM-CADASTRO-CELULA recebe suas travas e o K1, incluindo as três pendências do verificador m11. `app/docs/RELATO.md:1203`, `app/docs/BACKLOG.md:2217,2552`.

A cópia examinada está no diretório do hash informado. A identidade Git está [nao verificado], pois a cópia não contém `.git`.

### Escritores com a ordem já implantada

| Entrada | Ordem encontrada |
|---|---|
| Plano de folgas, individual e lote | Empresas por PK → Colaboradores por PK → vínculos. É o exemplo mais próximo do contrato da obra. `app/escala/views_plano_folgas.py:115-124,135-244`. |
| PAR relâmpago | Empresas por PK → Colaborador → Batidas por PK. `app/ponto/services/par_relampago_na_lista.py:172-188`. |
| Regeneração autorizada de exportada | Empresa → Colaborador → conferência da empresa → fechamento mensal. `app/ponto/portas/regen_exportada.py:146-159`. |
| Recálculo por evento | Empresa → Colaborador → releitura da empresa. `app/ponto/services/fechamento.py:2310-2331`. |
| Ausência | Empresa → Colaborador → ausência, quando entra sem a trava do colaborador. Há adiamento da lavra na entrada que já possui essa trava. `app/ponto/services/ausencia.py:115-140`. |
| TXT | Empresa antes da montagem e gravação da entrega, dentro do atomic. `app/folha/views.py:126-157,173-221`. |

As autoridades reutilizáveis já existem. `travar_entrega` adquire e registra a trava da Empresa, `exigir_entrega_travada` confere inclusive a ordem, e `PerguntaDisputa.trava_na_ordem` adquire a coleção de Colaboradores por PK antes das demais entidades do fio. `app/folha/export.py:599-665`, `app/chamados/models.py:3230-3309`.

### Escritores com ordem incompleta ou invertida

| Origem | Situação viva |
|---|---|
| `regenerar_celulas_vinculo` | Empresa → Colaborador somente quando há cobrança viva. A entrada pode chegar com vínculo ou célula já escritos ou travados. `app/ponto/portas/celula.py:267-284`. |
| `editar_dia` | Colaborador antes da célula, com consulta de competência anterior à aquisição. `app/ponto/portas/celula.py:707-737`. |
| Troca e permuta de plantão | Colaboradores antes das células e cartas, sem aquisição prévia de Empresa. `app/ponto/portas/celula.py:868-889,1159-1181`. |
| Cadastro futuro | Trava CelulaDia antes de regenerar. `app/ponto/services/cadastro_futuro.py:8-34,52-67`. |
| Folga manual, alteração e lote | Grava FolgaDia antes da regeneração, sem a ordem integral. `app/escala/folgas.py:348-361,425-470`. |
| Fotografia mensal de folgas | Trava vínculo antes de escrever fotografia e regenerar. `app/escala/folgas.py:171-177,209-234`. |
| Sincronização futura de calendário | Vínculo → célula → regeneração. `app/escala/folgas.py:667-689`. |
| Calendário em lote | Vínculos previamente carregados, gravados e regenerados sucessivamente no atomic. `app/escala/views.py:625-655`. |
| Reparentar folgas | Seleciona o destino antes da unidade atômica e escreve a folga antes de regenerar. `app/escala/folgas.py:520-592`. |
| Executor de vínculo | Atomic externo, com escritas anteriores à aquisição integral das travas. `app/colaboradores/services/vinculo.py:198-367`. |
| Trocar calendário do vínculo | Grava vínculo antes da fotografia. `app/colaboradores/services/vinculo.py:478-495`. |
| Fechar e reabrir vigência | Atualiza vigência antes da regeneração. `app/colaboradores/services/vinculo.py:660-692,757-780`. |
| Snapshot do vínculo | Vínculo → célula → regeneração. `app/colaboradores/services/vinculo.py:1053-1074`. |
| ESCALA-AUTO e desfazimento | Altera cadastro antes da ordem integral. `app/escala/services/escala_auto_executor.py:101-107,144-148`, `app/colaboradores/services/vinculo.py:1168-1177`. |
| Corrigir escala retroativa | Cria ou corrige vínculo antes da lavra. `app/colaboradores/management/commands/corrigir_escala_retroativa.py:197-245`. |
| Propagação de template | Grava template antes de percorrer os colaboradores e regenerar suas células. `app/escala/services/cadastro_tipo.py:309-384`. |
| Declaração de folga | Adquire Colaborador e prossegue para a escrita da folga. A regeneração pode pedir Empresa posteriormente. `app/chamados/services/validacao.py:589-597`, `app/ponto/services/declarar_dia.py:188-193`. |
| Desligamento | Adquire Colaboradores por PK e entidades do fio antes de fechar vínculos, sem Empresa. `app/colaboradores/services/desligamento.py:156-181,232`. |
| Transferência de empresa | Trava Colaborador, faltando a aquisição ordenada das empresas de origem e destino. `app/colaboradores/services/colaborador.py:70-91,152-161`. |

### Saldo recebido da COMPETENCIA

| Família herdada | Cura requerida |
|---|---|
| **B1 — origens** | Completar as entradas acima, incluindo os signals de vigência e âncora. A trava precisa anteceder o `save` que dispara o signal. `app/docs/RELATO.md:13-14,25`, `app/escala/signals.py:34-134`. |
| **B2 — transferência** | Adquirir origem e destino por PK antes do Colaborador, reler e conferir o universo. `app/docs/RELATO.md:21`, `app/colaboradores/services/colaborador.py:72-91,152-161`. |
| **B3 — publicador** | Coordenar a publicação do holerite pela Empresa, incluindo a releitura da titularidade. Hoje a trava demonstrada é do lote. `app/holerite/management/commands/processar_lote_holerite.py:124-147`. |
| **B5 — abandono** | Já adquire Empresas por PK. Falta garantir o universo ordenado dos Colaboradores e a releitura dos candidatos. `app/ponto/management/commands/marcar_abandono_provisorio.py:71-105`. |
| Cron `gerar_celulas` | Atomic abrangendo a frota, com regenerações sucessivas por colaborador. Existe o contraexemplo de Empresas adquiridas em ordem inversa. `app/ponto/management/commands/gerar_celulas.py:316-325,345-352`, `app/docs/RELATO.md:13`. |
| Cron `lavrar_foto_folgas` | Reproduz a aquisição vínculo → regeneração. `app/escala/management/commands/lavrar_foto_folgas.py:161-170`, `app/escala/folgas.py:171-177,231-234`. |
| Três caminhos | Feriado do posto, município do posto e signal de alteração/exclusão de feriado. `app/colaboradores/services/feriado_do_posto.py:364-372`, `app/colaboradores/services/estrutura.py:66-79`, `app/core/signals.py:28-43`. |

O ciclo estrutural já pode ser demonstrado pelas aquisições explícitas.

- Cadastro segura CelulaDia ou vínculo e pede Colaborador durante a regeneração. `app/ponto/services/cadastro_futuro.py:52-67`, `app/ponto/portas/celula.py:267-284`.
- Edição segura Colaborador e pede CelulaDia. `app/ponto/portas/celula.py:707-737`.

Ocorrência efetiva de deadlock em produção e censo universal das travas implícitas [nao verificado].

## 2. ENTRADA-DE-OBRA

| Pergunta | Resposta |
|---|---|
| **Já faz?** | Parcialmente. As autoridades de trava existem, mas a origem dos atos de cadastro ainda admite inversão de ordem. `app/folha/export.py:599-665`, `app/ponto/services/cadastro_futuro.py:52-67`. |
| **Quanto afeta?** | 15 colaboradores e 106 dia-colab contrafactuais na fatia f1. `app/docs/BACKLOG.md:2217`, `app/docs/RELATO.md:761,773`. |
| **Cabe na origem?** | Sim. Antecipar a aquisição das travas nas portas de escrita e regenerar com cadastro relido resolve a classe. `app/docs/BACKLOG.md:2217`, `CLAUDE.md:175-180`. |

A medida apresentada supera o limite de dez colaboradores da entrada. Dinheiro efetivamente alterado, incidência real das corridas e distribuição por competência [nao verificado]. `CLAUDE.md:233-238`.

A decisão original de entrada permanece válida. A dependência da COMPETENCIA morreu pelo encerramento, e os conflitos com a DIA são julgados pelos arquivos compartilhados. `app/docs/RELATO.md:1203`, `app/docs/CORTES.md:931`, `.claude/skills/raias-e-pouso/SKILL.md:36-39`.

**DECIDIDO PELA LEI L-001/L-007 e pelo contrato BACKLOG:2217: curar a classe na origem, reutilizando as autoridades de trava existentes | contestavel.** `app/docs/LEIS.md:59,65`.

## 3. Mínimo para soltar a FOLGA

A FOLGA precisa de duas garantias desta dona.

1. **B1 do ft6:** declaração de folga e Resolver compartilham a ordem Empresa → Colaborador → entidades do ato, com releitura de empresa, vínculo e jurisdição sob a trava. Hoje o Resolver começa pelo Colaborador, assim como a declaração. `app/ponto/services/veredito_celula.py:368-380`, `app/chamados/services/validacao.py:589-597`.

2. **B2 do ft6:** aprovação individual, aprovação em lote, tranca, TXT, publicação e marca de pagamento externo compartilham a serialização exigida pelo ato até o commit. Aprovação e tranca ainda apresentam escritas sem essa coordenação. `app/ponto/services/fechamento.py:1621-1661,1759-1811`, `app/folha/views.py:126-157`.

### K1 indispensável

O K6 vivo responde pela existência de exportação vigente. O K9 acrescenta a proteção por holerite publicado. A marca externa contratada ainda está pendente. `app/folha/export.py:668-741`, `app/docs/BACKLOG.md:2217,2552`.

A entrega do K1 deve cumprir:

- Cadastro pela tela, com trilha e desfazimento, para a competência 10 das empresas 2, 3 e 4. `app/docs/CORTES.md:657`.
- Cobertura histórica anterior a setembro de 2026 conforme o complemento registrado. `app/docs/BACKLOG.md:2552`.
- Carga e reversão com uma Empresa por transação, releitura sob trava e repetição segura. `app/docs/RELATO.md:9,1181`.
- Preservação das jurisdições do K6, F6, C20 e K9, consumindo a autoridade contratada para pagamento externo. `app/folha/export.py:668-741`, `app/ponto/janelas.py:87-104`, `app/chamados/juizes.py:1092-1106`.

O portão da LU2-06 também é saldo recebido. Os consumidores da espinha examinados ainda consultam a entrega por K6, e a prévia de cobrança apresenta somente exportada e sem data. `app/chamados/models.py:405-416`, `app/chamados/services/fio.py:1044-1058,1634-1645`, `app/chamados/views_cobrar.py:78-115`.

A FOLGA conserva suas próprias responsabilidades sobre natureza efetiva da folga, paridade, inversão das marcas, lavratura e exclusividade do POST avulso. A atribuição do dia e o universo apurável dependem da DIA. `app/escala/utils.py:1228-1253`, `app/ponto/turnos.py:2992-3054`, `app/ponto/services/veredito_celula.py:349-542`, `app/ponto/views.py:3564-3573`.

**Liberação mínima:** B1/B2 do ft6 certificados nas entradas compartilhadas, incluindo a proteção por pagamento externo. A homologação das entradas da DIA permanece condição própria da FOLGA. `app/docs/BACKLOG.md:1160,2217`, anexo `x_4_contrato_ft6_folga.md`, seção 2.

Os cinco dias de cinco colaboradores da competência 12 seguem imediatamente para a lista do DP, conforme o corte recebido. `x_2_aval_0815.txt:7`. Identificação individual desses dias [nao verificado].

## 4. Arquivos em comum com obras em voo

| Obra | Interseção e consequência |
|---|---|
| DIA (a) | `app/chamados/services/disputa_emissao.py:786-811`. Conferir interseção caso a adoção do K1 alcance esse consumidor. Outros arquivos exatos do grupo [nao verificado]. |
| DIA (b) | Possível interseção em `app/ponto/services/cartorio.py`. A lista integral do grupo está [nao verificado]. `app/docs/RELATO.md:1198`, `app/docs/CORTES.md:931`. |
| DIA (d) | **Conflito em `app/folha/export.py`**, sítio da DIA em `:478` e autoridade de travas em `:599-665`. `app/docs/RELATO.md:1203`. |
| DIA cl1 | **Conflito em `app/ponto/services/fechamento.py`**, apuração em `:167` e coordenação da aprovação/tranca em `:1621-1661,1759-1811`. `app/docs/CORTES.md:931`. |
| O50 c21 | Escopo registrado em `app/escala/services/leitor_celula.py`, `app/ponto/supra_juiz.py` e `app/escala/services/previsto_cego.py`. Interseção com o núcleo da oc1 [nao verificado]. `app/docs/RELATO.md:1123-1125,1258`. |
| ESMERIL c420 | Instrumento `bin/tests/test_censo_antes_da_vaga.sh:810`. Interseção com arquivos de produto da oc1 [nao verificado]. `app/docs/CORTES.md:932`. |
| RF2b | **Interseção em `app/chamados/services/fio.py`** quando a oc1 adaptar a espinha ao K1. `app/docs/RELATO.md:3,1203`. |
| NOTURNO | Escopo do motor em `app/ponto/motor_calculo_v2.py:1950`. Interseção com as origens de cadastro [nao verificado]. `app/docs/RELATO.md:12554,12652`. |

Os diffs integrais das cópias em voo estão [nao verificado]. A reserva deve ser feita por arquivo, incluindo testes, conforme `.claude/skills/raias-e-pouso/SKILL.md:36-39`.

## 5. Linha proposta do PROXIMO.md

> PROXIMO: construtor_oc1 → RED-CERTO + mutantes → verificador → junção + inteira + opus final | SOLTA pela ORDEM-PRODUTO-2112-0815 item (5) | TRAVA VIVA: fila de vaga c420/ga/gb/gd/rf2b, reserva de fechamento.py cl1, export.py gd e fio.py rf2b; conferir demais arquivos comuns antes da escrita | DONA DA DEPENDÊNCIA: FOLGA-TRABALHADA-RESOLVE.

Fundamento: `x_2_aval_0815.txt:7,9`, `app/docs/RELATO.md:1247`, `app/docs/CORTES.md:931`. A existência do novo PROXIMO.md está [nao verificado].

## BRIEF

**OBRA:** ORDEM-CADASTRO-CELULA  
**PAPEL:** construir  
**FATIA:** oc1  
**BASE:** main vigente na abertura, em cópia própria. `CLAUDE.md:31-32`.  
**RITO:** mão única, por concorrência e pelos caminhos tocados. `CLAUDE.md:159-174`.

### Escopo

Adquirir todas as Empresas necessárias, por PK crescente, depois todos os Colaboradores envolvidos, por PK crescente, antes da primeira escrita ou trava de vínculo, folga ou célula. Reler o universo sob as travas e regenerar com os objetos relidos. Reutilizar a autoridade de aquisição e conferência já existente. `app/docs/BACKLOG.md:2217`, `app/folha/export.py:599-665`, `app/chamados/models.py:3230-3309`.

Cobrir as origens enumeradas na seção 1, transferência, publicador, abandono, crons e três caminhos. Se a releitura revelar Empresa ou Colaborador novo, reiniciar a unidade transacional com o universo completo. Evitar aquisição tardia que reproduza o ciclo registrado. `app/docs/RELATO.md:13-14,21,25`.

**Preservar o comportamento do c30.** A trava necessária deve ser adquirida na origem. O ramo de regeneração sem cobrança viva conserva a ausência de despacho e de aquisição adicional própria da lavra. Adaptar o selo para distinguir essas duas responsabilidades. `app/ponto/tests/test_e4b_c5_sem_banco.py:1490-1512`, `app/chamados/tests/e4b_c7_mutantes.py:151-154`.

Incluir K1, a ordem da carga e reversão por Empresa e a fila recebida de C11/F1 e do portão LU2-06. A m11 guardada serve de referência histórica, com certificação refeita sobre a main. `app/docs/RELATO.md:9,1181,1203`.

### Arquivos de partida

Comece pelos recortes abaixo. Explore somente o que faltar, conforme `app/docs/CORTES.md:873`.

| Arquivos | Recorte |
|---|---|
| `app/ponto/portas/celula.py` | 267-357, 707-737, 868-889, 1159-1181 |
| `app/ponto/services/cadastro_futuro.py` | 8-67 |
| `app/escala/folgas.py` | 171-234, 348-361, 425-470, 520-689 |
| `app/colaboradores/services/vinculo.py` | 198-367, 478-495, 660-692, 757-780, 928-998, 1053-1074, 1168-1177 |
| `app/escala/services/cadastro_tipo.py` | 309-384 |
| `app/colaboradores/services/colaborador.py` | 70-91, 152-161 |
| `app/folha/export.py` | 599-741 |
| `app/ponto/services/fechamento.py` | 1621-1661, 1759-1811, 2310-2331 |
| `app/holerite/management/commands/processar_lote_holerite.py` | 124-147 |
| `app/ponto/management/commands/gerar_celulas.py` | 316-325, 345-352 |
| `app/ponto/management/commands/marcar_abandono_provisorio.py` | 71-105 |

Completar e reservar os caminhos residuais da seção 1. Conferir os arquivos comuns da seção 4 antes da escrita. `.claude/skills/raias-e-pouso/SKILL.md:36-39`.

### RED pela regra e mutantes

Casos propostos para escrever antes da cura, com execução pela porta real. `CLAUDE.md:22-29,159-174`.

| RED | Resposta exigida | Mutante que deve morrer |
|---|---|---|
| Cadastro futuro concorrente com edição da célula | Ambos progridem com ordem compatível e estado final serializável. `app/ponto/services/cadastro_futuro.py:52-67`, `app/ponto/portas/celula.py:707-737`. | Adquirir Colaborador depois de CelulaDia. |
| Lote de calendário/template, empresas e colaboradores em ordem inversa | Todo o universo de Empresas antecede o de Colaboradores, ambos por PK. `app/escala/views.py:625-655`, `app/escala/services/cadastro_tipo.py:342-373`. | Ordenar apenas os colaboradores; intercalar Empresa e Colaborador. |
| Transferência concorrente com regeneração | Origem e destino protegidos, cadastro relido, operação integral ou reiniciada. `app/colaboradores/services/colaborador.py:72-91,152-161`. | Trava somente do destino; reutilização de objeto antigo. |
| Cron de célula e fotografia de folga | Ausência do ciclo Empresa × Empresa e Empresa × vínculo. `app/ponto/management/commands/gerar_celulas.py:345-352`, `app/escala/folgas.py:171-177,231-234`. | Atomic da frota com aquisição sucessiva fora de ordem. |
| Sem cobrança viva | Cadastro protegido na origem; c29/c30 preservam comportamento da lavra. `app/ponto/tests/test_e4b_c5_sem_banco.py:1490-1512`. | Omitir trava da origem; duplicar trava ou despacho na regeneração. |
| Aprovação, tranca, publicação ou TXT vence a corrida com Resolver | Releitura sob trava impede o ato de correção indevido. `app/ponto/services/fechamento.py:1621-1661,1759-1811`, `app/folha/views.py:126-157`. | Consulta protetiva somente antes do atomic. |
| Carga K1 de E1/E2, falha em E2 e rerun | E1 concluída, E2 revertida integralmente, retomada sem duplicação de marca ou trilha. Repetir no desfazimento. `app/docs/RELATO.md:9,1181`. | Atomic global; trilha duplicada; manifestação de marca que não recebeu commit. |
| K1 e consumidores | Pagamento externo exerce a proteção contratada; entrega e holerite conservam seus significados. `app/docs/BACKLOG.md:2552`, `app/folha/export.py:668-741`. | Consumidor consulta somente K6; guarda F1 permite backfill de competência paga fora. |

Os testes de concorrência devem comprovar as fronteiras transacionais e a aquisição efetiva com `TransactionTestCase`, tomando como referência `app/escala/tests/test_atomicidade_plano_folgas.py:13-45`.

**RED da base por comportamento obrigatório.** A m11 encerrou por apresentar três erros de importação como RED. Reproduzir o defeito pela porta existente na base, com asserção da regra violada. `app/docs/RELATO.md:1203`, `CLAUDE.md:22-23`.

### PRONTO

- Censo das entradas e dos leitores coberto, travas certificadas e mutantes mortos. `CLAUDE.md:159-174`.
- Regressões de rollback, c29/c30 e guardas de exportação preservadas. `app/ponto/tests/test_cadastro_futuro_c3.py:111-195`, `app/ponto/tests/test_e4b_c5_sem_banco.py:1490-1512`.
- B1/B2 do ft6 demonstrados nas entradas compartilhadas. `app/ponto/services/veredito_celula.py:368-380`, `app/ponto/services/fechamento.py:1621-1661`.
- Portão LU2-06 conferido com destinos dos chamados, medida diante de 1.134/620 e hash da competência 09 preservado. `app/docs/CORTES.md:657`.
- Recorte, verificador Codex, junção sobre a main, inteira verde e opus final. `CLAUDE.md:171-174`, `.claude/skills/raias-e-pouso/SKILL.md:40-45`.

**Teto proposto para oc1:** uma fatia integral e uma volta de verificador, com reavaliação pela regra vigente se excedido. Teto anterior próprio da ORDEM-CADASTRO-CELULA [nao verificado]. `app/docs/CORTES.md:927`.

**PROIBIDO:** tocar dados de escala, vínculo ou competência exportada, ampliar a jurisdição dos juízes, alterar o motor ou introduzir lei nova. `x_2_aval_0815.txt:10`, `CLAUDE.md:189-203`, `app/docs/LEIS.md:140`.

Linha de commit proposta, conforme `CLAUDE.md:58-65` e `app/docs/GLOSSARIO.md:12`.

```text
LEI-AKITA: origem=escritores de cadastro e celula, testemunha=travar_entrega/trava_na_ordem, RED=ordem dos escritores e fronteiras transacionais, quem-mais-le=censo das entradas e consumidores, juizes novos=0, padrao=escritor unico
```

**Estado da leitura:** nenhum arquivo alterado. Testes, mutantes, dados de produção e diffs das cópias em voo [nao verificado]. Uma consulta de `app/folha/export.py:599-741` excedeu a janela solicitada, embora a saída tenha sido limitada a 115 linhas.

**Perguntas de lei: 0.** `app/docs/LEIS.md:59-65,140`.



[truncado em 20000 de 20154 caracteres]

## 21/12 08:21 · sessao 68af3a7fee9c · LOTE-CONHECE-A-IRMA · leitura · origem=Code

RESUMO: achado | proximo: despachar construtor l1 na vez da vaga | onde: app/chamados/services/validacao.py:1381

## 1. Arquivos em comum e precedência

**LOTE SOLTA.** Nenhum arquivo em comum identificado nos escopos de produção das obras em voo. O RELATO das 08:17 já registra essa liberação. (`app/docs/RELATO.md:1`, `x_3_aval_0815.txt:5`)

| Obra | Conferência |
|---|---|
| DIA (a) | Interseção vazia com os nove arquivos do patch x_4. A relação de dependência pelo juiz do turno permanece. (`app/ponto/registro_batida.py:57`, `x_4_diff_dia_ga.patch`, hunk `ponto/turnos.py:3024`) |
| DIA (b) | Nenhum sítio de produção em comum no mapa das classes. (`app/docs/RELATO.md:1173`, `app/docs/CORTES.md:931`) |
| DIA (d) | Trabalha em `folha/export.py`. (`app/docs/CORTES.md:931`) |
| DIA cl1d | Trabalha em `fechamento.py` e seu RED. (`app/docs/RELATO.md:1250–1251`) |
| O50 c21 | Produção em `leitor_celula.py`, `supra_juiz.py` e `previsto_cego.py`. Junção já registrada. (`app/docs/RELATO.md:1123–1125`, `:1258`) |
| ESMERIL c420 | Trabalha no selo `test_censo_antes_da_vaga.sh`. (`app/docs/CORTES.md:932`, `bin/tests/test_censo_antes_da_vaga.sh:810`) |
| RF2b | Trabalha na projeção do texto da resposta em `fio.py` e testes associados. (`app/docs/RELATO.md:3`, `:1228`) |

Os diffs integrais de (b), (d), cl1d, O50, c420 e RF2b, inclusive seus arquivos de teste, estão [nao verificado]. Os logs solicitados de `conferencia_0745` e `mapa_classes_b` foram conferidos pelas respectivas colheitas registradas. (`app/docs/RELATO.md:1247`, `:1172–1173`)

**Main:** P14 e O38 já pousaram, inclusive com alterações na família de validação. A construção deve partir da cópia atual, preservando esses pousos. (`app/docs/BACKLOG.md:1143`, `app/docs/RELATO.md:1214`, `:1229`, `CLAUDE.md:29–30`) A confirmação independente do hash `81417fa8f6c2d0d13fc89e499046abf32665fdc1` é [nao verificado], pois a cópia veio sem metadados Git.

**Despacho:** nenhuma trava de arquivo comprovada. Respeitar a fila das duas vagas e conferir novamente as interseções na junção. (`app/docs/RELATO.md:1247`, `x_3_aval_0815.txt:9`)

## 2. ENTRADA-DE-OBRA

**Já faz? Não.** Qualquer batida apurável dentro de ±60 minutos manda a pergunta para B, inclusive a irmã única. (`app/chamados/services/validacao.py:1380–1383`)

**Quanto afeta?** (`x_2_medida.txt:7–10`, dado fornecido)

- 50 perguntas de 27 colaboradores, acima do limiar de 10. (`CLAUDE.md:233–238`)
- 27,78% dos 180 conflitos e 1,98% do universo de 2.526 perguntas.
- 43 voltas e 7 saídas.
- Setembro 5, outubro 15, novembro 29, dezembro 1.
- Permanecem 130 conflitos das demais classes.

Dias distintos, quantidade efetivamente materializável e impacto monetário estão [nao verificado]. O lote também possui teto de 200 perguntas. (`app/chamados/services/validacao.py:1418–1446`)

**Cabe na origem? Sim.** A cura cabe no classificador existente, compartilhando a identidade da irmã que o materializador já conhece. (`app/chamados/services/validacao.py:1347–1383`, `app/chamados/services/materializacao.py:140–162`)

**DECIDIDO PELA LEI `app/docs/BACKLOG.md:2940`:** exatamente uma irmã gravada como única batida apurável próxima permite a classe A, satisfeitos os demais requisitos | contestavel.

A obra passa na ENTRADA-DE-OBRA. Pergunta de lei dispensada pela decisão escrita, conforme L-117. (`CLAUDE.md:193–203`, `:233–238`, `app/docs/LEIS.md:140`)

## BRIEF

**PAPEL: construir — LOTE-CONHECE-A-IRMA, l1.** Aplicar o contrato já decidido na origem da classificação. (`app/docs/BACKLOG.md:2940`)

### ARQUIVOS

| Arquivo | Trabalho |
|---|---|
| `app/chamados/services/validacao.py:1381` | Corrigir a classificação do conflito. |
| `app/chamados/services/materializacao.py:140` | Extrair e compartilhar a identidade da metade irmã, preservando a eleição para plantio. |
| `app/chamados/services/validacao.py:1179`, `:1272`, `:1314` | Adequar os textos ao critério vigente. |
| `app/templates/chamados/partials/_lote_preview.html:14` e `app/templates/chamados/painel_gestao.html:17` | Adequar a descrição do lote e retirar o valor obsoleto de 30 minutos, conforme a autoridade de `validacao.py:1298`. |
| `app/chamados/tests/test_fila_validar_lote.py:73` | RED da classificação e da porta real. |
| `app/chamados/tests/test_bug_par_projetado.py:175` | Regresso das guardas do par. |

### Contrato técnico

- Compartilhar os cinco critérios de identidade — PK distinto, mesma disputa, mesmo `data_evento`, motivo complementar e mesmo sufixo de `instancia_marco`. (`app/chamados/services/materializacao.py:137–162`)
- Preservar a elegibilidade própria do plantio, incluindo resposta vigente, ausência de materialização, pertencimento ao fato, exclusão de voo e `candidatas_lidas`. (`app/chamados/services/materializacao.py:140–162`)
- No lote, ler a irmã pelo elo `Batida.pergunta_origem`. Contar batidas físicas, inclusive quando duas apontam para a mesma pergunta. (`app/ponto/models.py:45–49`, `app/docs/BACKLOG.md:2940`)
- Preservar o universo apurável, a janela inclusiva de ±60 minutos, o instante do slot, o envelope e a resposta vigente. (`app/ponto/turnos.py:2992–3024`, `app/chamados/services/validacao.py:1367–1383`)
- Preservar a reclassificação sob a trava do colaborador e a decisão final do escritor. (`app/chamados/services/validacao.py:1235–1247`, `app/chamados/services/materializacao.py:1583–1671`)

### RED — resposta da regra antes do código

Todos os casos abaixo pressupõem resposta vigente, marco e envelope conformes.

| Caso | Resposta esperada |
|---|---|
| Nenhuma batida próxima | A |
| Uma única irmã pela identidade completa | A |
| Uma irmã exatamente a ±60 minutos | A |
| Uma irmã e outra batida apurável próxima | B |
| Duas irmãs gravadas, inclusive com o mesmo elo | B |
| Motivo complementar, outra pausa | B |
| Motivo complementar, outra disputa ou dia | B |
| Mesmo motivo ou batida sem elo de origem | B |
| Irmã e batida retratada | A |
| Apenas batida retratada | A |
| Batida alheia exatamente a ±60 minutos | B |
| Batida alheia a 60 minutos e 1 segundo | A |

Fundamento da matriz: `app/docs/BACKLOG.md:2940`, `app/chamados/services/materializacao.py:137–162`, `app/ponto/turnos.py:2992–3024`, `app/chamados/services/validacao.py:1370–1383`.

**Provas pela porta real:**

1. Espelho E 08:00, S 12:00, S 17:00. Resposta de volta às 13:00 e S 12:00 originada da saída da própria pausa. Esperado: A, validação, plantio E 13:00, irmã preservada e sequência E–S–E–S. (`app/chamados/services/materializacao.py:96–129`, `app/chamados/tests/test_fila_validar_lote.py:155–163`)
2. Após a prévia, nasce outra batida próxima, inclusive no intervalo entre a primeira classificação e a trava. Esperado: recusa do item sem plantio. (`app/chamados/services/validacao.py:1223–1247`)
3. Irmã única próxima, vizinha distante do mesmo tipo, marco apagado e ausência de preenchimento legítimo de furo. Esperado: classe A, recusa pelo escritor, validação devolvida e nenhuma nova batida. (`app/chamados/services/materializacao.py:1586–1660`, `app/chamados/services/validacao.py:286–313`, `:870–885`)
4. Intervalo noturno com instante do slot na madrugada seguinte. Esperado: classificação pela janela desse instante. (`app/chamados/services/validacao.py:1372–1383`)

### Mutantes

- Suprimir qualquer critério da identidade da irmã. (`app/chamados/services/materializacao.py:140–162`)
- Aceitar qualquer irmã próxima, ignorar outra batida ou deduplicar pelo elo da pergunta. (`app/docs/BACKLOG.md:2940`, `app/ponto/models.py:45–49`)
- Trocar limites inclusivos por estritos, incluir retratadas ou voltar à data civil para derivar o instante. (`app/ponto/turnos.py:2992–3024`, `app/chamados/services/validacao.py:1372–1383`)
- Silenciar falha da consulta. Adaptar o mock atual de `.exists()` à consulta efetivamente executada, preservando a prova de propagação de `DatabaseError`. (`app/chamados/tests/test_fila_validar_lote.py:113–126`)
- Retirar a reclassificação sob trava ou desarmar a guarda de paridade. (`app/chamados/services/validacao.py:1235–1247`, `app/chamados/tests/test_bug_par_projetado.py:175–203`)

### Leitores e escritores

- Fila, contador, prévia e chat. (`app/chamados/services/validacao.py:1432`, `app/chamados/views_cobrar.py:306`, `:371`, `:384`, `app/core/views_ia.py:140`)
- Fila da mensageria. (`app/api/views_mensageria.py:560`)
- Eleição para plantio e preservação de irmãs em voo. (`app/chamados/services/materializacao.py:206`, `:2323`)
- Executor comum, ação de validação e escritor da batida. (`app/chamados/services/validacao.py:1183`, `app/chamados/services/acoes_disputa.py:19`, `app/ponto/registro_batida.py:171`)

O CLI `validar_classe_a` usa outra classificação. (`app/chamados/management/commands/validar_classe_a.py:37–42`)

### LEI-AKITA proposta

`LEI-AKITA: origem=app/chamados/services/validacao.py:1381, testemunha=app/chamados/services/materializacao.py:140 + app/ponto/models.py:45 + app/ponto/turnos.py:2992, RED=app/chamados/tests/test_fila_validar_lote.py:73 (a construir), quem-mais-le=app/chamados/services/validacao.py:1223 + :1244 + :1432 + app/chamados/views_cobrar.py:384 + app/core/views_ia.py:140 + app/api/views_mensageria.py:560 + app/chamados/services/materializacao.py:206 + :2323, juizes novos=0, padrao=juiz unico`

Padrão existente em `app/docs/GLOSSARIO.md:12` e `app/docs/PLANO-PADROES.md:55–67`.

**Portão:** RED-CERTO, mutantes, inteira da cópia, contador de irmã ambígua na sombra antes do pouso e opus final. (`app/docs/BACKLOG.md:2940`, `app/docs/LEIS.md:149`) Execuções e resultados [nao verificado].

perguntas de lei: 0 (`app/docs/BACKLOG.md:2940`)

Exigir de mim: a **PRIMEIRA linha do r.md** é `RESUMO: verde|vermelho|achado | proximo: <passo> | onde: arquivo:linha`. [nao verificado]

## 21/12 08:21 · sessao cee657f6b5b2 · - · - · origem=Ronald (tmux)

**Travas herdadas da COMPETENCIA:** B1 abrange as dez entradas, dois crons, quatro entradas residuais e três caminhos adicionais. B2 abrange transferência, B3 publicação de holerite e B5 abandono provisório. A divisão e a transferência integral estão registradas em `app/docs/RELATO.md:13-14,21,25`.

- A transferência por cadastro grava `empresa_id` pela porta `salvar_inteiro`, que trava somente o colaborador. Deve adquirir origem e destino por PK antes de reler o colaborador. `app/colaboradores/views.py:1432,1458-1465`, `app/colaboradores/services/colaborador.py:72-91,152-161`.
- O publicador trava o lote quando marca publicado, após a gravação dos documentos em outro atomic. `app/holerite/management/commands/processar_lote_holerite.py:124-147`, `app/holerite/motor.py:409-436`.
- O abandono já trava todas as Empresas candidatas por PK. Falta demonstrar a ordenação de todos os colaboradores e a releitura após as travas. `app/ponto/management/commands/marcar_abandono_provisorio.py:22,71-105`.
- O cron de células percorre colaboradores num atomic global e também cria células sem trava prévia dos colaboradores. `app/ponto/management/commands/gerar_celulas.py:316-325,345-352`, `app/ponto/portas/celula.py:1415-1491`.
- O cron da foto adquire vínculo antes de regenerar. `app/escala/management/commands/lavrar_foto_folgas.py:161-170`, `app/escala/folgas.py:171-177,231-234`.
- Trocas e permutas travam colaboradores e cartas antes das células, sem Empresa no topo. `app/ponto/portas/celula.py:862-888,1152-1183`.
- Aplicação coletiva de calendário, correção retroativa e reparentar folga ainda escrevem antes da regeneração sem adquirir Empresa e colaboradores no topo. `app/escala/views.py:625-655`, `app/colaboradores/management/commands/corrigir_escala_retroativa.py:192-244`, `app/escala/folgas.py:534-547,562-576`.

**Mínimo para a FOLGA:** a declaração concorre com o Resolver, que atualmente inicia pela trava do colaborador. As duas entradas precisam compartilhar a ordenação Empresa → Colaborador, com releitura da natureza e jurisdição. `app/chamados/services/validacao.py:589-597`, `app/ponto/services/declarar_dia.py:188-193`, `app/ponto/services/veredito_celula.py:368-401`.

A aprovação individual, aprovação em lote e tranca atualmente não compartilham a trava da entrega. `app/ponto/services/fechamento.py:1621-1661,1759-1790`, `app/ponto/views.py:1283-1344,1385-1393,1487-1543`. A entrada necessária deve serializar esses atos com a correção, TXT, publicação e marca paga fora. A infraestrutura existente é `app/folha/export.py:599-665`, `app/chamados/models.py:3230-3309`, e o padrão Empresa → Colaborador → Batida `app/ponto/services/par_relampago_na_lista.py:172-188`.

**K1:** herança autorizada, guardada na m11 sem pouso. Cadastro da competência 10 das empresas 2/3/4 pela tela, trilha, desfazimento, carga histórica anteriores a 09/2026. Carga e desfazimento por Empresa, uma transação por vez. `app/docs/BACKLOG.md:2552`, `app/docs/CORTES.md:657`, `app/docs/RELATO.md:1170-1171,1203`. O duplo K10/K6 C11 e F1 e o portão LU2-06 continuam como saldo documentado. O destino dos chamados, medida 1.134/620 e hash da competência 09 estão [nao verificado].

**RED obrigatório:** comportamento pela porta real na base, com rollback, aquisição por PK, transferências concorrentes, precedência da proteção sobre a correção e liberação efetiva de trava entre Empresas da carga. A prova anterior por erro de import foi expressamente reprovada. `app/docs/RELATO.md:1203`, `CLAUDE.md:158-174`. Execução dos REDs, mutantes e certificação do censo global [nao verificado].

## 21/12 08:21 · sessao 9bdd1a7810cc · - · - · origem=Ronald (tmux)

- O laço da MAIN calcula cada período diretamente e não contém a implementação de pausas preparadas da INTERVALO da qual dependiam as quatro correções mypy de e4. `app/ponto/motor_calculo_v2.py:2659`, `:2743`
- A composição congelada não contém as três funções acrescentadas por e4. O juiz calcula as pausas internamente. Não importar aquelas funções nem alterar a catraca por causa delas. `app/core/tests/test_medida_turno_do_par.py:133`, `app/ponto/juiz_batida.py:267`
- O censo da MAIN espera zero tomadores. Manter o gabarito. `app/escala/tests/test_contract_juiz_escala.py:70`, `:125`
- Aplicar o predicado existente da cauda às duas pontas de 12x36 e Comercial, separando entrada integral da entrada da base HE, inclusive nos leitores e no julgamento da pontualidade comercial. `app/ponto/motor_calculo_v2.py:1944`, `:1950`, `:3057`, `:3513`, `:3600`, `app/ponto/calculador/alimentacao.py:169`, `app/ponto/calculador/periodo.py:759`
- Preservar o adicional noturno na folga bloqueada sem liberar as demais rubricas bloqueadas. Preservar também na releitura e na projeção da partição FT. `app/ponto/motor_calculo_v2.py:1656`, `app/ponto/calculador/periodo.py:774`, `app/ponto/calculador/alimentacao.py:371`
- Deduplicar exclusivamente a parcela recuperada, pela identidade dia e par cru, ainda no motor. O total v2 soma ambos os objetos, e o deduplicador existente da releitura cobre o par colapsado. `app/ponto/motor_calculo_v2.py:342`, `app/ponto/calculador/periodo.py:692`, `:737`
- RED do par de 30/10, 02:00–06:00, devolvido duas vezes apesar de inexistir batida duplicada. Adicional de 205 minutos uma vez, jamais 410. Unidade exata e cadastro da pausa [nao verificado]. `app/docs/RELATO.md:13125`

## 21/12 08:20 · sessao 075d54618fa1 · - · - · origem=Ronald (tmux)

**Achado:** a ordem está presente no Plano de Folgas confirmado, porém ainda falta nas origens compartilhadas. A regeneração adquire Empresa e Colaborador somente quando há cobrança viva, potencialmente depois de escritas e travas de vínculo ou célula. `app/escala/views_plano_folgas.py:115-124`, `app/ponto/portas/celula.py:267-284`.

| Escritor | Estado na cópia |
|---|---|
| Plano de Folgas avulso/lote | Empresas ordenadas → colaboradores ordenados → vínculos relidos. Revalidação de empresa transferida precisa de prova. `app/escala/views_plano_folgas.py:115-124,135-174,182-244` |
| Edição de dia | Colaborador → célula. Guarda exportada consultada anteriormente. `app/ponto/portas/celula.py:707-737` |
| Troca e permuta | Colaboradores por PK → cartas → células. Empresa ausente. `app/ponto/portas/celula.py:868-889,1159-1181` |
| Vínculo | Escrita antes da aquisição pela regeneração. `app/colaboradores/services/vinculo.py:198-226,244-367` |
| Fechar vigência | UPDATE antes do suplemento futuro. `app/colaboradores/services/vinculo.py:660-692` |
| Calendário no vínculo | SAVE antes da sincronização. `app/colaboradores/services/vinculo.py:478-495` |
| Snapshot e desfazer ajuste | Vínculo → célula, sem aquisição prévia de Empresa/Colaborador. `app/colaboradores/services/vinculo.py:1053-1074,1168-1177` |
| Folga manual, alteração e lote | Foto gravada antes da regeneração. `app/escala/folgas.py:350-361,425-470` |
| Declaração e validação | Colaborador ou universo do fio adquiridos antes da declaração. Empresa ausente. `app/ponto/services/declarar_dia.py:180-194`, `app/chamados/services/validacao.py:589-597` |
| Foto mensal/futura | Trava vínculo inicialmente. Futura trava células e continua com objeto anterior. `app/escala/folgas.py:173-175,209-234,667-689` |
| Cadastro futuro | Células por `(colaborador,data)` antes de regenerar. `app/ponto/services/cadastro_futuro.py:8-34,52-67` |
| Template | SAVE antes da propagação. Laço passado ordenado por colaborador, futuro sem ordenação global das Empresas. `app/escala/services/cadastro_tipo.py:309-329,342-384` |
| ESCALA-AUTO | Alteração/desfazimento precede regeneração. `app/escala/services/escala_auto_executor.py:101-107,144-148` |
| Desligamento | Colaboradores ordenados e universo de atendimento antes de fechar vínculos. Empresa ausente nessa entrada. `app/colaboradores/services/desligamento.py:156-181,232` |
| Cron de células | Atomic da frota, regen individual por colaborador; gerador cria células sem aquisição prévia. `app/ponto/management/commands/gerar_celulas.py:316-325,345-352`, `app/ponto/portas/celula.py:1436-1498` |

Entradas adicionais comprovadas são o calendário aplicado ao tipo em lote, reparentamento de folgas, correção retroativa, sinais após SAVE e alteração da flag de feriado. `app/escala/views.py:625-655`, `app/escala/folgas.py:520-592`, `app/colaboradores/management/commands/corrigir_escala_retroativa.py:197-245`, `app/escala/signals.py:34-83,86-134`, `app/colaboradores/services/vinculo.py:897-998`.

**REDs e controles existentes**

- Plano de Folgas testa Empresa → Colaborador → vínculo em `TransactionTestCase`. Ampliar para várias empresas, vários colaboradores e transferência concorrente. `app/escala/tests/test_atomicidade_plano_folgas.py:13-45`.
- Snapshot testa vínculo → célula. Precisa cobrir a coordenação anterior à primeira trava. `app/ponto/tests/test_cadastro_futuro_c3.py:272-283`.
- c29 preserva ausência de despacho desnecessário ao cartório. c30 verifica ausência de trava de colaborador no ramo sem cobrança. Distinguir aquisição obrigatória na origem da aquisição tardia ou redundante na regeneração, preservando a guarda de custo. `app/ponto/tests/test_e4b_c5_sem_banco.py:1490-1512`, `app/chamados/tests/e4b_c7_mutantes.py:151-154`.
- Preservar rollback de vínculo, template e município. `app/ponto/tests/test_cadastro_futuro_c3.py:111-195`.

A ordem canônica e as autoridades existentes estão em `app/folha/export.py:599-665` e `app/chamados/models.py:3239-3306`. O saldo herdado, incluindo os dois crons, entradas residuais e aquisição tardia após transferência consta de `app/docs/RELATO.md:12-13,25`.

Execução dos testes, cobertura universal e frequência real de concorrências [nao verificado]. Nenhum arquivo alterado. [nao verificado]

## 21/12 08:20 · sessao baadfd203cc3 · - · - · origem=Ronald (tmux)

### Arquivos em comum e trava viva

| Obra em voo | Conflito com oc1 |
|---|---|
| DIA grupo (a) | `app/chamados/services/disputa_emissao.py:786-811`. O grupo também tem terceiro sítio, cuja atribuição exata está [nao verificado]. Censo em `app/ponto/tests/test_contract_no_batida_date.py:172-174,233-238`. |
| DIA grupo (b) | `credito_parcial.py` espera `fechamento.py`. A lista integral do diff do grupo está [nao verificado]. `app/docs/CORTES.md:931`. |
| DIA grupo (d) | **Conflito direto:** `app/folha/export.py:478` é o sítio da DIA, e `:599-665` é a autoridade de trava necessária a oc1. `app/docs/RELATO.md:1203`. |
| DIA cl1 | **Conflito direto:** `app/ponto/services/fechamento.py:167` é a fatia cl1, e `:1621-1661,1759-1811` são escritores recebidos em B2. `app/docs/RELATO.md:5`. |
| O50 c21 | Escopo registrado em `app/escala/services/leitor_celula.py:38`, `app/ponto/supra_juiz.py:215` e `app/escala/services/previsto_cego.py:127`. Não há conflito demonstrado com o núcleo de oc1. Junção e inteira em voo, conforme `app/docs/RELATO.md:1123-1125,1258`. |
| ESMERIL c420 | Instrumento `bin/tests/test_censo_antes_da_vaga.sh:810`, sem interseção demonstrada no produto. `app/docs/CORTES.md:932`. |
| RF2b | Conflito caso oc1 migre o consumidor K1 em `app/chamados/services/fio.py`. RF2b recua a leitura do texto do ato e remove teste órfão em `app/folha/tests/test_os6_botao_do_dia_c6.py`. `app/docs/RELATO.md:3,1228`. |
| NOTURNO | Escopo em `app/ponto/motor_calculo_v2.py:1950`, sem interseção demonstrada com as origens de cadastro. `app/docs/RELATO.md:12554,12652`. |

Os diffs integrais das cópias em voo estão [nao verificado]. A trava se julga por arquivo em comum, conforme `.claude/skills/raias-e-pouso/SKILL.md:36-39`.

**Rito obrigatório:** mão única, RED primeiro pela porta real, censo, mutantes, verificador Codex, inteira verde e opus final. `CLAUDE.md:159-174`. A referência vigente do portão LU2-06 é `app/docs/CORTES.md:657`. Moratória mantida pela `app/docs/LEIS.md:140`.

## 21/12 08:19 · sessao 712c4954e0e6 · - · - · origem=Ronald (tmux)

- **Regra:** a entrada anterior ao marco conta no trabalhado e no noturno em 12x36 e Comercial que cruzam a meia-noite. HE conserva sua decisão própria. Folga trabalhada paga adicional noturno mesmo quando HE foi recusada ou está pendente. `app/docs/CORTES.md:755,766`. CLT art. 73, CCT cl. 38-d e leis L-035/L-036 preservam a régua cadastrada. `app/docs/LEIS.md:85-86,667,687`.
- **REDs:** turno 23–05 com batidas 22:30–04:30, sem pausa, entrega 360 minutos trabalhados e noturnos de relógio e desconto zero. `app/docs/RELATO.md:171`, `app/docs/PROMPTS.md:14`. Controles diurno e Partido devem conservar recorte. `app/ponto/tests/test_ramo2b_turno_que_cruza.py:87-89,146-154`.
- **Par duplicado:** em 30/10, o cálculo devolve duas vezes 02:00–06:00, sem batida repetida e faltando a entrada do turno. O registro aponta risco de pagar 205 minutos duas vezes após a cura. Esperado 205 uma vez, jamais 410. Cadastro, pausa, unidade exata do noturno e decisão individual [nao verificado]. `app/docs/RELATO.md:13125`. A chave física do par e a deduplicação existente estão descritas em `app/ponto/calculador/periodo.py:707-744`. A soma real inclui FT em `app/ponto/motor_calculo_v2.py:342`.
- **Vizinhos:** NOITE_COMUM passa a 725/0, col1010 passa a 748/0, RED6 passa a 720/0/420/0/0, RED7 DiaPago passa a `(748+295)/60`, preservando HE zero. `app/ponto/tests/test_noturno_v4_janela_dia_do_turno.py:82-108`, `app/ponto/tests/test_ramo2b_turno_que_cruza.py:109-120,291-302`. I28 passa a 744 trabalhados na releitura, mantendo seu gêmeo HE11 e pino v2 HE0. `app/ponto/tests/test_o280_bateria_da_lei.py:5133-5246,5254-5272`. P4c deixa de inverter pela regra V2. Preservar a prova do portão com fixture diurno 07–19, 05:30–06:30, e testar separadamente o turno noturno com 60 minutos efetivos. `app/ponto/tests/test_o280_bateria_da_lei.py:1243-1246,5042-5082`. Execução [nao verificado].
- **Mutantes:** restaurar corte da entrada, alargar a diurno/Partido, pagar HE sem autorização, usar trabalhado recortado no teto, zerar noturno em folga pendente/recusada, contabilizar cópia do par duplicado. Regras em `app/docs/CORTES.md:755,766`, `app/docs/PROMPTS.md:14`, `app/docs/RELATO.md:13125`. Mutantes rodam uma vez na cadeia do opus final. `app/docs/CORTES.md:760`. A regra precede o código. `app/docs/LEIS.md:138`. Nenhuma lei nova. `app/docs/LEIS.md:140`.

## 21/12 08:19 · sessao fa3e2040aa7b · - · - · origem=Ronald (tmux)

- Quatro falhas herdadas da INTERVALO, inclusive a anti-vacuidade da API, estão registradas em `app/docs/RELATO.md:12652`, `:12672`, `:12673` e `:12678`. Somente o ajuste do relógio pertence à NOTURNO.
- A MAIN mantém `TOMADORES = {}` em `app/escala/tests/test_contract_juiz_escala.py:70` e exige igualdade em `:235`. A composição registrada permanece em `app/core/tests/test_medida_turno_do_par.py:133`, com catraca em `:488`. Preservar ambos.
- A fixture da API já entra às 19h, no marco, com saída 07h01 e autoridade documentada de 12,02 contra foto 11,0. Preservá-la e executar o selo novamente. `app/api/tests/test_espelho_app_fonte_e_geometria.py:96`, `:115`, `:120`.
- Nenhuma sobreposição comprovada entre o e5 mínimo e DIA grupo (a), O50, c420 ou RF2b. Os sítios da DIA estão em `app/ponto/tests/test_contract_no_batida_date.py:172`, `:232`, `app/ponto/services/vigia_pareador_celula.py:111` e `app/ponto/turnos.py:1864`. O50 está registrado em `app/docs/RELATO.md:1125`, c420 em `app/docs/CORTES.md:932` e RF2b em `app/docs/CORTES.md:931`, com despacho em `app/docs/RELATO.md:1247`. Diff integral das obras em voo [nao verificado].
- O e5 deve respeitar a fila de vagas já despachadas e a precedência de instrumento, sem adicionar dependência de pouso por arquivo comum. `app/docs/RELATO.md:1247`, `app/docs/CORTES.md:843`.

## 21/12 08:19 · sessao d314b053f217 · - · - · origem=Ronald (tmux)

**BRIEF técnico para l1**

- Corrigir `classe_do_lote` na origem da classificação (`app/chamados/services/validacao.py:1347–1383`), reaproveitando a identidade de irmã de `app/chamados/services/materializacao.py:137–161`. Preservar os filtros de elegibilidade do plantio, inclusive resposta vigente, ausência de materialização, pertencimento ao fato, exclusão de voo e `candidatas_lidas`.
- Exatamente uma batida irmã apurável entra na exceção. Contar batidas, inclusive duas ligadas à mesma pergunta de origem. `app/docs/BACKLOG.md:2940`, `app/ponto/models.py:45–49`.
- Adequar textos da recusa, classificação e interface. `app/chamados/services/validacao.py:1179`, `:1272`, `:1314`, `app/templates/chamados/partials/_lote_preview.html:14`, `app/templates/chamados/painel_gestao.html:17`.

**Respostas esperadas antes do código**

| Caso | Resultado |
|---|---|
| Nenhuma próxima | A |
| Exatamente uma irmã | A |
| Irmã exatamente a ±60 min | A |
| Irmã e batida retratada | A |
| Só batida retratada | A |
| Irmã e outra batida apurável | B |
| Duas batidas ligadas à mesma irmã | B |
| Outra disputa, dia, motivo, sufixo ou PK igual | B |
| Batida próxima sem elo | B |
| Batida alheia exatamente a ±60 min | B |
| Batida alheia a 60 min + 1 s | A |

Fundamento da matriz: `app/docs/BACKLOG.md:2940`, `app/chamados/services/materializacao.py:137–161`, `app/chamados/services/validacao.py:1370–1383`, `app/ponto/turnos.py:2992–3024`.

Provar pelo POST real da prévia que a irmã única entra no lote, a metade faltante grava e a irmã permanece intacta. Inserir uma batida alheia entre prévia e execução, inclusive entre a recusa barata e a classificação sob trava, e exigir recusa sem escrita. Demonstrar também que a irmã única admite a classificação A quando a paridade permanece quebrada, mas o materializador recusa o plantio. `app/chamados/tests/test_fila_validar_lote.py:155–163`, `app/chamados/services/validacao.py:1223–1247`, `app/chamados/services/materializacao.py:1583–1671`.

**Mutantes a matar**

- Retirar cada critério da identidade, aceitar qualquer irmã próxima ou ignorar a segunda batida. `app/chamados/services/materializacao.py:137–161`, `app/docs/BACKLOG.md:2940`.
- Deduplicar pelo elo de origem, excluir os limites de 60 minutos, incluir retratadas ou usar instante civil em lugar do slot. `app/ponto/models.py:45–49`, `app/ponto/turnos.py:2992–3024`, `app/chamados/services/validacao.py:1372–1383`.
- Suprimir a propagação de `DatabaseError`, retirar a reclassificação sob trava ou desarmar a paridade. `app/chamados/tests/test_fila_validar_lote.py:113–126`, `app/chamados/services/validacao.py:1235–1247`, `app/chamados/tests/test_bug_par_projetado.py:175–203`.

O teste de falha de consulta usa atualmente `.exists()`. Adaptar o mock à consulta efetivamente avaliada, preservando a prova da propagação da exceção. `app/chamados/tests/test_fila_validar_lote.py:113–126`.

Preservar as regressões de eleição de irmãs respondidas e ambíguas (`app/chamados/tests/test_bug_par_projetado.py:1362–1401`) e o vínculo do texto da recusa com o envelope vigente (`app/chamados/tests/test_ui_resposta_diz_o_que_e.py:459–474`).

O contador `irma ambigua` na sombra antes é pedido explícito em `app/docs/BACKLOG.md:2940`. Sua execução e os RED/mutantes permanecem [nao verificado].

## 21/12 08:19 · sessao 6b388d0fc251 · - · - · origem=Ronald (tmux)

**LOTE solta.** O RELATO das 08:17 registra a liberação, conforme o corte 0815. Não encontrei interseção nos arquivos de produção declarados pelas obras em voo. (`app/docs/RELATO.md:1`, `:1173`, `:1125`, `:1245–1249`)

| Obra | Conferência |
|---|---|
| DIA (a) | Nove arquivos no patch fornecido, nenhum dos seis arquivos do contrato LOTE. O `turnos.py` é dependência funcional, exigindo prova após junção. (`app/ponto/tests/test_contract_no_batida_date.py:172–238`) |
| DIA (b)/(d)/cl1 | Nenhum sítio J mapeado em `validacao.py` ou `materializacao.py`. O grupo (d) toca `export.py`, cl1d toca `fechamento.py`. (`app/docs/RELATO.md:1172–1173`, `:1250–1251`, `app/docs/CORTES.md:931`) |
| O50 c21 | Três arquivos de produção, `leitor_celula.py`, `supra_juiz.py`, `previsto_cego.py`. (`app/docs/RELATO.md:1123–1125`) |
| ESMERIL c420 | Selo `bin/tests/test_censo_antes_da_vaga.sh:810`. (`app/docs/CORTES.md:932`) |
| RF2b | `fio.py`, projeção da resposta e testes associados; nenhum sítio conhecido em comum. (`app/docs/RELATO.md:3`, `:1211–1212`, `:1228`) |

Os diffs integrais de (b)/(d)/cl1, O50, ESMERIL e RF2b, assim como os logs citados, estão [nao verificado]. A cópia não contém metadados Git para confirmação independente do hash [nao verificado].

P14 e O38 já pousaram. (`app/docs/BACKLOG.md:1143`, `app/docs/RELATO.md:1229`) A construção do LOTE fica liberada, respeitada a fila das duas vagas. (`app/docs/RELATO.md:1247`)

## 21/12 08:19 · sessao bcb879e7d0b8 · - · - · origem=Ronald (tmux)

**ENTRADA-DE-OBRA — aprovada quanto aos três critérios**, com quantidade de dias ainda [nao verificado].

- **Já faz? Não.** Qualquer batida apurável próxima retorna B, inclusive a irmã única. A exceção está expressamente decidida no BACKLOG atual, linha 2940. (`app/chamados/services/validacao.py:1380-1383`, `app/docs/BACKLOG.md:2940`)
- **Quanto afeta?** 50 perguntas, 27 colaboradores, 43 voltas e 7 saídas. São 27,78% dos 180 conflitos e 1,98% do universo de 2.526 perguntas. Supera o limiar de 10 colaboradores. Dias distintos, quantas efetivamente gravarão e impacto monetário [nao verificado]. (`x_2_medida.txt:7-10`, anexo fornecido, `CLAUDE.md:233-238`)
- **Cabe na origem? Sim.** Alterar `classe_do_lote` e compartilhar a identidade da irmã já implementada pelo materializador, preservando as respectivas elegibilidades, a janela inclusiva e o universo apurável. (`app/chamados/services/validacao.py:1347-1383`, `app/chamados/services/materializacao.py:137-161`, `app/ponto/models.py:45`, `app/ponto/turnos.py:2992-3024`)

**DECIDIDO PELA LEI `app/docs/BACKLOG.md:2940`:** exatamente uma batida próxima ligada à irmã pelo `pergunta_origem` permite classe A, cumpridos os demais requisitos. Multiplicidade ou outra batida próxima mantém B. Perguntas de lei: zero. A L-117 permanece respeitada. (`CLAUDE.md:193-203`, `app/docs/LEIS.md:140`)

Linha proposta para o construtor:

`LEI-AKITA: origem=app/chamados/services/validacao.py:1381, testemunha=app/chamados/services/materializacao.py:140 + app/ponto/models.py:45 + app/ponto/turnos.py:2992, RED=app/chamados/tests/test_fila_validar_lote.py:73 (a construir), quem-mais-le=app/chamados/services/validacao.py:1223 + :1244 + :1432; app/chamados/views_cobrar.py:306 + :371 + :384; app/core/views_ia.py:140; app/api/views_mensageria.py:560; app/chamados/services/materializacao.py:206 + :2323, juizes novos=0, padrao=juiz unico`

O padrão consta em `app/docs/GLOSSARIO.md:12` e seu uso é autorizado por `app/docs/PLANO-PADROES.md:55-67`. RED e mutantes, inteira da cópia, opus final e pouso pelo Code seguem `app/docs/LEIS.md:149`.

## 21/12 08:16 · sessao 8b02b7b43933 · FOLGA-TRABALHADA-RESOLVE · leitura · origem=Code

RESUMO: verde | proximo: rodar a sonda | onde: app/ponto/services/fechamento.py:648

```python
# Executar no ambiente Django inicializado, pelo leitor da sombra.
# Resultado da execução: [nao verificado].

import datetime as dt
import json
import logging
import signal
import sys

from collections import Counter, defaultdict
from contextlib import redirect_stdout, redirect_stderr
from copy import copy
from decimal import Decimal
from types import SimpleNamespace
from unittest.mock import patch


def medir():
    ANO, MES = 2026, 12
    INI = dt.date(2026, 11, 21)
    FIM = dt.date(2026, 12, 20)
    UM = dt.timedelta(days=1)
    NV = '[nao verificado]'
    RUBRICAS = ('200', '243', 'trabalhadas')

    saida = sys.stdout
    falhas = Counter()
    erros = Counter()
    erros_internos = Counter()
    excecoes_motor = Counter()
    alvos = set()
    emitidos = set()
    comparados = set()
    exportacoes = {}
    varredura_finalizada = False

    class Prazo(BaseException):
        pass

    class Indeterminado(Exception):
        pass

    class HipoteseNaoConsumida(Exception):
        pass

    class Mudo:
        def write(self, texto):
            return len(texto)

        def flush(self):
            pass

    class Coletor(logging.Handler):
        def emit(self, registro):
            if registro.exc_info and registro.exc_info[0]:
                erros_internos[registro.exc_info[0].__name__] += 1
            elif registro.levelno >= logging.ERROR:
                erros_internos['ErroDeLogSemClasse'] += 1

    def emitir(registro, **campos):
        print(json.dumps(
            {'registro': registro, **campos},
            ensure_ascii=False,
            allow_nan=False,
        ), file=saida, flush=True)

    def parar(*_):
        raise Prazo()

    # Mesmo controle de falhas engolidas de x_1.
    # app/core/observ.py:60
    def ler(etapa, funcao):
        antes = engolidos()['total']
        logs_antes = sum(erros_internos.values())
        try:
            with transaction.atomic():
                resposta = funcao()
                if (
                    engolidos()['total'] != antes
                    or sum(erros_internos.values()) != logs_antes
                    or connection.needs_rollback
                ):
                    raise Indeterminado()
            return resposta
        except Exception as exc:
            falhas[etapa] += 1
            erros[type(exc).__name__] += 1
            return NV

    def instante(dia):
        return timezone.make_aware(
            dt.datetime.combine(dia, dt.time.min)
        )

    # app/ponto/turnos.py:2992,3295,3380
    # app/escala/utils.py:2488
    # app/ponto/catalogo/vereditos.py:16
    def identificar(c):
        ini, fim = janela_fechamento(MES, ANO, c.empresa)

        carga = turnos.CargaDaJanela(
            [c], ini, fim, dias_anteriores=1,
        )
        mapa = carga.dia_das_batidas(c, ate=agora)
        historico = carga._batidas_lidas.get(agora, {}).get(c.pk, [])

        if set(mapa) - {b.pk for b in historico}:
            raise Indeterminado()

        grupos = defaultdict(list)
        for b in historico:
            d = mapa.get(b.pk)
            if d is not None and INI <= d <= FIM and ini <= d <= fim:
                grupos[d].append(b)

        if not grupos:
            return []

        marcas = sorted(
            {
                b.pk: b
                for t in carga.turnos(c, ate=agora)
                for b in t.batidas
            }.values(),
            key=lambda b: (b.timestamp, b.pk),
        )

        grade = grade_espelho_janela(
            c, marcas, ini, fim, agora=agora, carga=carga,
        )['dias']

        if len(grade) != (fim - ini).days + 1:
            raise Indeterminado()

        celulas = CelulaDia.objects.filter(
            colaborador=c, data__range=(ini, fim),
        )
        humanas = datas_com_decisao_humana(celulas)
        por_dia = {
            cel.data: cel
            for cel in celulas
        }

        resultado = []
        for d, bs in sorted(grupos.items()):
            bs.sort(key=lambda b: (b.timestamp, b.pk))
            tipo = grade[(fim - d).days].get('tipo_dia')

            if not tipo:
                raise Indeterminado()

            if tipo != 'folga' or d in humanas or len(bs) % 2:
                continue

            alteracoes = {
                b.pk: ('E' if i % 2 == 0 else 'S', b.timestamp)
                for i, b in enumerate(bs)
                if b.tipo != ('E' if i % 2 == 0 else 'S')
            }

            if alteracoes:
                resultado.append({
                    'dia': d,
                    'batidas': bs,
                    'alteracoes': alteracoes,
                    'celula': por_dia.get(d),
                    'janela': (ini, fim),
                })

        return resultado

    def algum(valores):
        if True in valores:
            return True
        if NV in valores:
            return NV
        return False

    # app/folha/models.py:75
    # app/folha/export.py:668
    def exportacao_12(eid):
        if eid not in exportacoes:
            exportacoes[eid] = ler('exportacao_12', lambda: {
                'existe_registro': ExportacaoDominio.objects.filter(
                    empresa_id=eid, mes=MES, ano=ANO,
                ).exists(),
                'vigente': competencia_entregue(eid, MES, ANO),
            })
        return exportacoes[eid]

    # app/ponto/janelas.py:87
    # app/chamados/juizes.py:1092
    # app/escala/alimentacao.py:301
    # app/folha/export.py:668,709
    def guardas(c, r):
        dias = {r['dia']}
        dias |= {timezone.localdate(b.timestamp) for b in r['batidas']}

        detalhes = []
        empresas = {c.empresa_id}

        def estado(empresa, d, origem):
            cc = copy(c)
            cc.empresa = empresa

            fim = janela_atual(d, empresa)[1]
            ts = timezone.make_aware(
                dt.datetime.combine(d, dt.time(12))
            )

            return {
                'data': d.isoformat(),
                'origem': origem,
                'empresa_id': empresa.pk,
                'entregue': competencia_entregue(
                    empresa.pk, fim.month, fim.year,
                ),
                'fechada': bool(competencia_fechada(
                    cc, ts, data_turno=d,
                )),
                'trancada': dia_da_pergunta_trancado(
                    colaborador=cc, dia=d,
                ),
                'fechada_para_celula': competencia_fechada_para_celula(
                    empresa.pk, fim.month, fim.year,
                    colaborador_id=c.pk,
                ),
            }

        for d in sorted(dias):
            detalhes.append(estado(c.empresa, d, 'atual'))
            v = vinculo_do_dia_carregado(c.pk, d)

            if v is None:
                detalhes.append({
                    'data': d.isoformat(),
                    'origem': 'historica',
                    'empresa_id': NV,
                    'entregue': NV,
                    'fechada': NV,
                    'trancada': NV,
                    'fechada_para_celula': NV,
                })
            else:
                empresa = v.posto.empresa
                empresas.add(empresa.pk)
                detalhes.append(estado(empresa, d, 'historica'))

        agregado = {
            chave: algum([x[chave] for x in detalhes])
            for chave in (
                'entregue', 'fechada', 'trancada',
                'fechada_para_celula',
            )
        }
        protegida_x1 = algum([
            agregado['entregue'],
            agregado['fechada'],
            agregado['trancada'],
        ])

        return {
            **agregado,
            'protegida_x1': protegida_x1,
            'protegida': algum([
                protegida_x1, agregado['fechada_para_celula'],
            ]),
            'detalhes': detalhes,
            'exportacoes_12': {
                eid: exportacao_12(eid) for eid in sorted(empresas)
            },
        }

    # app/ponto/services/gestao_he.py:69,98
    # app/ponto/models.py:1315,1322
    def estado_he(c, d):
        vivo = estado_por_dia([c.pk], d, d)
        linha = DecisaoHE.objects.filter(
            colaborador=c, data=d,
        ).values('estado', 'origem', 'revogada_em').first()

        return {
            'estado_vigente': estado_do_dia(vivo, c.pk, d),
            'estado_registrado': linha['estado'] if linha else None,
            'origem': linha['origem'] if linha else None,
            'revogada': bool(linha['revogada_em']) if linha else False,
        }

    def minutos(horas):
        valor = Decimal(str(horas)) * Decimal(60)
        if not valor.is_finite():
            raise Indeterminado()
        return valor

    # Mesmo vetor de x_1, pela rubrica efetiva da empresa.
    # app/folha/export.py:388,421,1154
    def vetor(fech, rubricas):
        if fech is None:
            return {k: NV for k in RUBRICAS}

        valores = defaultdict(Decimal)
        faltantes = 0

        for evento, horas in eventos_do_fechamento_da_competencia(fech):
            if not horas:
                continue

            rub = rubricas.get(evento)
            if (
                rub is None
                or rub.tipo != 'horas'
                or not rub.codigo_fopag.isascii()
                or not rub.codigo_fopag.isdigit()
            ):
                faltantes += 1
                continue

            valores[int(rub.codigo_fopag)] += minutos(horas)

        def n(v):
            return float(v.quantize(Decimal('0.0001')))

        return {
            '200': NV if faltantes else n(valores[200]),
            '243': NV if faltantes else n(valores[243]),
            'trabalhadas': n(minutos(fech.horas_trabalhadas)),
            'eventos_sem_rubrica_mensuravel': faltantes,
        }

    # Projeção exclusivamente em memória dos campos diários consumidos
    # pelo exportador. Reproduz a aritmética da linha DiaPago do motor.
    # app/ponto/services/dia_pago.py:109,139,191-298
    # app/ponto/services/fechamento.py:1450-1486
    def projetar_dia(c, d, insumos):
        resultado = insumos['resultado']
        mapa = resultado.dia_da_jornada

        campos = {
            'horas_trabalhadas': 'minutos_trabalhados',
            'horas_noturnas': 'minutos_noturnos_legais',
            'horas_extras_50': 'minutos_extra_50',
            'horas_extras_100': 'minutos_extra_100',
            'horas_extras_100_feriado': 'minutos_extra_100_feriado',
            'horas_intra_indenizada': 'minutos_intrajornada_indenizada',
            'horas_saida_antecipada': 'minutos_saida_antecipada',
        }
        h = dict.fromkeys(campos, 0.0)
        h['horas_folga_trabalhada'] = 0.0
        h['horas_atraso'] = 0.0
        presente = False

        for p in resultado.periodos:
            if _dia_de(p, mapa) == d:
                presente = True
                for campo, atributo in campos.items():
                    h[campo] += (getattr(p, atributo) or 0) / 60

        for lista, campo in (
            ('_ft_certa', 'horas_folga_trabalhada'),
            ('_ft_sem_escala', 'horas_trabalhadas'),
        ):
            for p in insumos[lista]:
                if _dia_de(p, mapa) == d:
                    presente = True
                    h[campo] += (p.minutos_trabalhados or 0) / 60
                    h['horas_noturnas'] += (p.minutos_noturnos_legais or 0) / 60
                    h['horas_intra_indenizada'] += (
                        p.minutos_intrajornada_indenizada or 0
                    ) / 60

        for (p, _, legais), dobra, _ in dobra_da_folga_feriado(
            insumos['_ft_feriado'], mapa,
        ):
            if _dia_de(p, mapa) == d:
                presente = True
                h['horas_extras_100'] += dobra / 60
                h['horas_extras_100_feriado'] += dobra / 60
                h['horas_noturnas'] += (legais or 0) / 60
                h['horas_intra_indenizada'] += (
                    p.minutos_intrajornada_indenizada or 0
                ) / 60

        atraso = insumos['_atrasos_dia'].get(d, 0) or 0
        credito = insumos['_creditos_dia'].get(d, 0) or 0

        h['horas_atraso'] += max(atraso - min(atraso, credito), 0) / 60
        h['horas_trabalhadas'] += (
            insumos['_orfaos_por_dia'].get(d, 0) or 0
        ) / 60

        presente = presente or any(
            d in insumos[chave] for chave in (
                '_atrasos_dia', '_orfaos_por_dia',
                '_faltas_por_dia', '_abono_dia',
                '_prev_dia_m', '_real_dia_m',
                '_furos_afirmaveis',
            )
        )

        if not presente:
            return None

        return SimpleNamespace(
            colaborador=c, mes=MES, ano=ANO, **h,
        )

    # Captura os insumos da mesma passagem do motor de x_1.
    # app/ponto/services/fechamento.py:648,746,1371,1606
    def calcular(c, d, rubricas):
        captura = {}
        chaves = (
            'resultado', '_ft_certa', '_ft_feriado',
            '_ft_sem_escala', '_orfaos_por_dia',
            '_atrasos_dia', '_creditos_dia',
            '_faltas_por_dia', '_abono_dia',
            '_prev_dia_m', '_real_dia_m', '_furos_afirmaveis',
        )
        excecoes_antes = sum(excecoes_motor.values())

        def local(frame, evento, arg):
            if evento == 'exception':
                classe = arg[0]
                if not issubclass(
                    classe, (StopIteration, GeneratorExit, Prazo),
                ):
                    excecoes_motor[classe.__name__] += 1

            elif evento == 'return':
                for chave in chaves:
                    if chave in frame.f_locals:
                        captura[chave] = frame.f_locals[chave]
            return local

        def rastrear(frame, evento, arg):
            if (
                evento == 'call'
                and frame.f_code is recalcular_fechamento_mes.__code__
            ):
                frame.f_trace_lines = False
                return local
            return None

        anterior = sys.gettrace()
        try:
            sys.settrace(rastrear)
            f = recalcular_fechamento_mes(
                MES, ANO,
                colaborador_ids=[c.pk],
                somente_leitura=True,
                lavrar_dias_pagos=False,
                calcular_devido=True,
                retornar_objeto=True,
                propagar_falha=True,
                agora=agora,
            ).get(c.pk)
        finally:
            sys.settrace(anterior)

        if f is None or sum(excecoes_motor.values()) != excecoes_antes:
            raise Indeterminado()

        return {
            'mensal': vetor(f, rubricas),
            'dia': ler('projecao_dia', lambda: vetor(
                projetar_dia(c, d, captura), rubricas,
            )),
            'grade_indeterminada': any(
                getattr(f, campo) is None
                for campo in (
                    'minutos_previstos',
                    'minutos_realizados',
                    'minutos_abonados',
                )
            ),
        }

    # Hipótese E,S,E,S de x_1, limitada às PKs deste dia-alvo.
    # app/ponto/turnos.py:2992
    # app/ponto/services/fechamento.py:868-870
    def calcular_ordenado(c, r, rubricas):
        alteracoes = r['alteracoes']
        li, lf = limites_das_batidas_da_apuracao(*r['janela'])
        recebidas = set()
        real_bap = turnos.batidas_apuraveis

        def bap(colab, ini=None, fim=None, *, batidas=None):
            resposta = real_bap(colab, ini, fim, batidas=batidas)
            carga_motor = (
                getattr(colab, 'pk', colab) == c.pk
                and ini == li and fim == lf
            )

            def copiar(b):
                if b.pk in alteracoes:
                    if carga_motor:
                        recebidas.add(b.pk)
                    copia = copy(b)
                    copia.tipo = alteracoes[b.pk][0]
                    return copia
                return b

            if batidas is not None:
                return [copiar(b) for b in resposta]

            class Copiadas(resposta._iterable_class):
                def __iter__(self):
                    for b in super().__iter__():
                        yield copiar(b)

            resposta._iterable_class = Copiadas
            return resposta

        with patch.object(turnos, 'batidas_apuraveis', bap):
            resposta = calcular(c, r['dia'], rubricas)

        if not set(alteracoes).issubset(recebidas):
            raise HipoteseNaoConsumida()

        return resposta

    def comparar(g, a, o):
        def obter(v, codigo):
            return v.get(codigo, NV) if isinstance(v, dict) else NV

        return {
            codigo: {
                'gravado': obter(g, codigo),
                'devido_atual': obter(a, codigo),
                'devido_ordenado': obter(o, codigo),
            }
            for codigo in RUBRICAS
        }

    # app/ponto/models.py:286,330,403
    def financeiro(c, r):
        d = r['dia']
        rubricas = _rubricas_map(c.empresa)

        gravado = ler('mensal_gravado', lambda: vetor(
            FechamentoMensal.objects.filter(
                colaborador=c, mes=MES, ano=ANO,
            ).first(),
            rubricas,
        ))

        gravado_dia = ler('dia_gravado', lambda: vetor(
            DiaPago.objects.filter(
                colaborador=c, mes=MES, ano=ANO,
                data=d, tipo=DiaPago.TIPO_DIA, versao='motor',
            ).first(),
            rubricas,
        ))

        atual = ordenado = NV

        if r['janela'] == (INI, FIM):
            atual = ler('devido_atual', lambda: calcular(
                c, d, rubricas,
            ))
            ordenado = ler('devido_ordenado', lambda: calcular_ordenado(
                c, r, rubricas,
            ))

        def parte(resposta, chave):
            return resposta[chave] if isinstance(resposta, dict) else NV

        mensal = comparar(
            gravado, parte(atual, 'mensal'), parte(ordenado, 'mensal'),
        )
        diario = comparar(
            gravado_dia, parte(atual, 'dia'), parte(ordenado, 'dia'),
        )

        return {
            'minutos_competencia': mensal,
            'minutos_dia': diario,
            'grade_indeterminada_atual': parte(
                atual, 'grade_indeterminada',
            ),
            'grade_indeterminada_ordenada': parte(
                ordenado, 'grade_indeterminada',
            ),
        }

    def executar():
        ini, fim = turnos.janela_com_pad(INI, FIM)

        ids = list(
            turnos.batidas_apuraveis(None)
            .filter(
                timestamp__gte=instante(ini),
                timestamp__lt=instante(fim + UM),
                timestamp__lte=agora,
            )
            .order_by('colaborador_id')
            .values_list('colaborador_id', flat=True)
            .distinct()
        )

        for cid in ids:
            c = ler('colaborador', lambda: Colaborador.objects
                    .select_related('empresa').get(pk=cid))
            if c == NV:
                continue

            rows = ler('identificacao', lambda: identificar(c))
            if rows == NV:
                continue

            for r in rows:
                d = r['dia']
                alvos.add((cid, d))
                cel = r['celula']

                g = ler('guardas', lambda: guardas(c, r))
                he = ler('decisao_he', lambda: estado_he(c, d))
                f = ler('financeiro', lambda: financeiro(c, r))

                if f != NV and all(
                    v != NV
                    for rubrica in f['minutos_dia'].values()
                    for v in rubrica.values()
                ):
                    comparados.add((cid, d))

                emitir(
                    'DP_comp12',
                    colaborad

[truncado em 20000 de 26205 caracteres]

## 21/12 08:16 · sessao ff4209db4abe · ESMERIL-DA-FABRICA · construtor · origem=Code

**ESMERIL-DA-FABRICA — censo_420: selo verde, meta de tempo não atingida.** [nao verificado]

Alterei exclusivamente `bin/tests/test_censo_antes_da_vaga.sh`, com reaproveitamento dos payloads, preparação dos avais e execução das sondas pelo forno existente. (`:635,727,1532,1809,2164,2265`)

| Medição | Origem | Controle | Mutantes mortos | Tempo | RC |
|---|---:|---:|---:|---:|---:|
| Base | 8 | 8 | 168 | 389,67 s | 0 |
| Curado | 8 | 8 | 168 | 601,84 s | 0 |

Fontes: `censo-validacao.log:14-20` e `bin/tests/test_censo_antes_da_vaga.sh:34,156-161`.

A carga inicial foi de 8,51 na base e 16,19 na candidata. A equivalência das condições de carga ficou **[nao verificado]**. (`censo-validacao.log:19,27`)

**RED comprovado:** substituí `brief.md` por `brief_ruim.md` na devolução do payload reutilizado. O controle falhou em `agent-aval-sem-confere-nega`, e o selo inteiro saiu rc 2. A candidata limpa foi restaurada. (`censo-red.log:5,180-182`; `censo-validacao.log:25`)

- `bash -n` verde. Shellcheck indisponível. (`censo-validacao.log:1-2,26`) [nao verificado]
- Tabela dos 168 mutantes idêntica à base. (`censo-validacao.log:6`)
- SHA-256 do arquivo entregue: `cc745c79bebd2929a47a47759a019723cab284586733b1d5b6d555f276e20f0f`. (`censo-validacao.log:4`)

O commit fica reservado ao wrapper pela proibição expressa nas REGRAS. SHA do commit **[nao verificado]**. [nao verificado]

**Encerrado conforme D4**, pois a medição integral superou 360 s. Certificação e pouso pendentes **[nao verificado]**. [nao verificado]

## 21/12 08:16 · sessao 414100bd9c97 · BO-ROTULO-FILA-DO-VERIF-RF2 · construtor · origem=Code

## RF2 — cura construída, certificação pendente

**Base conferida:** `4d7a522c175e33f4605d5f97ec75756ad5f20d67`. Árvore `a3f751dcf74afc91d59f9c2d7ae025db6b05f757`.

Somente os três arquivos autorizados foram alterados.

- Texto vigente da projeção, instante do ato e instância ORM preservada. (`app/chamados/services/fio.py:314–330`)
- RED pelo GET, com controle de textos divergentes, julgamento C6 e validação pelo ato. (`app/api/tests/test_rotulo_da_espera_no_app.py:206–260`)
- Convergência no GET seguinte à janela consulta–prefetch, tanto na resposta quanto na correção. (`app/api/tests/test_rotulo_da_espera_no_app.py:534–602`)
- Órfão `perguntas_julgadas` removido, preservadas as três asserções. (`app/folha/tests/test_os6_botao_do_dia_c6.py:319–326`)

## Evidências de execução

Prova complementar em memória, executando os corpos reais da redução, do wrapper e da espera. (`app/chamados/models.py:5024–5077,5150–5163`, `app/chamados/services/fio.py:252–264,314–330`)

| Execução | Casos | Falhas | RC |
|---|---:|---:|---:|
| Base | 7 | 5 | 1 |
| Cura | 7 | 0 | 0 |
| Mutante | 7 | 5 | 1 |

**Mutante M1:** restaurar `return self._leitura.resposta_colab` em `app/chamados/services/fio.py:326`. Executado em memória. Reproduziu as cinco falhas da base, incluindo `07:13` entregue quando a projeção estava vazia.

**RED pelo GET e módulos:** [nao verificado]. A tentativa antes da cura e a execução posterior dos sete módulos pararam na importação do Django.

```bash
PYTHONDONTWRITEBYTECODE=1 python3 manage.py test \
  api.tests.test_rotulo_da_espera_no_app \
  chamados.tests.test_e4c_f2_leitura_do_ato \
  chamados.tests.test_e4c_f5_opus_models \
  folha.tests.test_os6_botao_do_dia_c6 \
  api.tests.test_chamados_v2_destino \
  api.tests.test_f2_teto_consultas_app \
  api.tests.test_hx_api_chamado_vivo \
  --settings=config.settings_test
```

Resultado: `ModuleNotFoundError: No module named 'django.core'`, rc 1. (`app/manage.py:11–16`)

Ruff: `command not found`, rc 127 [nao verificado]. Compilação em memória dos três Python e `git diff --check` passaram.

## Censo dos leitores

- GET do app, janela, C6, espera e correção. (`app/chamados/services/janela_colab.py:94–99`, `app/chamados/services/pergunta_no_app.py:86–89`, `app/api/views.py:1098,1124,1152`, `app/chamados/juizes.py:1599`)
- Web, fio administrativo e modelo conservam o caminho de carga convencional. (`app/chamados/views.py:235`, `app/chamados/services/fio.py:349–351,517,567`, `app/chamados/models.py:2725`)
- Aviso, cobrança e consulta avulsa conservam a consulta convencional. (`app/chamados/services/aviso_pendencia.py:9`, `app/chamados/services/cobranca.py:48`, `app/api/views.py:2471`)

## Entrega à sessão coordenadora

Linha para o corpo do commit, conforme `CLAUDE.md:55–65` e `app/docs/GLOSSARIO.md:11`.

```text
LEI-AKITA: origem=chamados/services/fio.py:325, testemunha=DecisaoPergunta.composta, RED=test_RED_RF2_GET_le_instante_do_ato_e_texto_da_projecao, quem-mais-le=GET app/web/C6/janela/fio/cobranca/aviso, juizes novos=0, padrao=Single Source of Truth
```

Registrar na E4D a janela consulta–prefetch aceita pelo aval 2112-0745. (`app/docs/BACKLOG.md:2433`)

Novo SHA, RED-CERTO pelo GET, inteira e opus final permanecem **[nao verificado]**, sujeitos à execução pelo Code. O commit ficou a cargo do wrapper, conforme as restrições expressas do despacho. [nao verificado]

## 21/12 08:13 · sessao 4a64ebd5a5b7 · NOTURNO-NAO-APURADO · leitura · origem=Code

RESUMO: verde | proximo: rodar a sonda | onde: app/ponto/services/fechamento.py:648

```python
import json
from collections import Counter, defaultdict
from contextlib import ExitStack
from datetime import timedelta
from types import SimpleNamespace
from unittest.mock import patch

from django.db import connection, transaction
from django.utils import timezone

from escala.servico_jornada import turno_cruza_meia_noite
from escala.utils import marcos_dna_periodo
from folha.export import _rubricas_map
from folha.models import ExportacaoDominio
from ponto import motor_calculo_v2 as motor
from ponto.calculador.nucleo import periodos_do_resultado
from ponto.calculador.regras import particionar_ft
from ponto.janelas import janela_fechamento, periodo_apuracao
from ponto.models import DiaPago, FechamentoMensal
from ponto.services import fechamento
from ponto.turnos import _data_do_turno

MES, ANO = 12, 2026
INI, FIM = periodo_apuracao(MES, ANO, 21)
EPS = 0.00001
MINIMO_LEGAL = 0.6  # 0,01 hora; app/docs/RELATO.md:13115

FONTE_REGRA = (
    "app/docs/CORTES.md:755; app/docs/CORTES.md:766; "
    "app/ponto/motor_calculo_v2.py:1089"
)


def emitir(tipo, dados, fonte):
    print(tipo, json.dumps(
        dict(dados, fonte=fonte),
        ensure_ascii=False, default=str, sort_keys=True,
    ))


def suspeita_d1(m, dia, p):
    # Triagem conservadora pela geometria da vespera.
    # app/ponto/turnos.py:255 e :1241.
    _, dia_juiz = m._dia_do_turno_do_par(p.entrada)
    if dia_juiz is not None and dia_juiz != dia:
        return "D+1: divergencia de dia do turno [nao verificado]"

    if p.saida is None or timezone.localdate(p.entrada) != dia:
        return None

    ontem = dia - timedelta(days=1)
    previsto = m._previsto_do_dia(ontem)
    if previsto is None:
        return "insumo da vespera indisponivel [nao verificado]"
    if previsto <= 0:
        return None

    marcos = marcos_dna_periodo(
        m._colab_do_calculo, ontem, ontem,
        celulas=m.celulas_alimentadas,
    ).get(ontem)

    if not marcos:
        leitor = getattr(m, "_marcos_do_dia_fn", None)
        marcos = leitor(ontem) if callable(leitor) else None

    if not marcos or not all(marcos[:2]):
        return "marcos da vespera indisponiveis [nao verificado]"

    if turno_cruza_meia_noite(*marcos[:2]):
        dia_geometrico = _data_do_turno(
            SimpleNamespace(timestamp=p.entrada),
            marcos[:2],
            SimpleNamespace(timestamp=p.saida),
        )
        if dia_geometrico == ontem:
            return "D+1: possivel fragmento da vespera [nao verificado]"

    return None


def apurar(colab, agora):
    intervalos = {}
    janelas = {}
    mudancas = {}
    apuracoes = []

    bloquear = motor.MotorBase._dia_sem_previsto_fora_da_janela
    janela_original = motor.MotorBase._janela_do_dia
    compor = fechamento.apurar_por_fatia

    def observar_janela(self, entrada, saida=None):
        j = janela_original(self, entrada, saida)
        janelas[id(self), entrada, saida] = (self, j)
        return j

    def observar_periodo(original):
        def calcular(self, entrada, saida, intervalos=(), **kwargs):
            pausas = tuple(intervalos or ())
            p = original(self, entrada, saida, pausas, **kwargs)
            registro_pausas[id(p)] = (p, pausas)
            return p
        return calcular

    registro_pausas = intervalos

    def observar_bloqueio(self, dia, entrada, p):
        antes = len(self._sem_previsto_fora)
        legal = float(p.minutos_noturnos_legais or 0)
        e, s = p.efetivo_entrada, p.efetivo_saida

        bloquear(self, dia, entrada, p)

        motivos = []
        if len(self._sem_previsto_fora) != antes:
            if self.eh_feriado(dia):
                return
            caso, novo = "folga", legal
        else:
            if not (p.entrada and e and s
                    and p.entrada < e and p.entrada < s):
                return

            caso, novo = "entrada", None
            registro = intervalos.get(id(p))
            janela = janelas.get((id(self), p.entrada, p.saida))
            j = janela[1] if janela and janela[0] is self else None

            if j is None:
                motivos.append("janela original indisponivel")
            else:
                if j["dia"] != dia:
                    motivos.append("D+1: dia da janela diverge da apuracao")
                if not (
                    isinstance(self, (motor.Motor12x36, motor.MotorComercial))
                    and self.CAUDA_DO_TURNO_QUE_CRUZA_NO_TRABALHADO
                    and turno_cruza_meia_noite(j["hi"], j["hf"])
                ):
                    motivos.append("fora do alcance do aval 1915")

            if registro and registro[0] is p:
                pausas = self._intervalos_na_janela(
                    p.entrada, s, registro[1],
                )
                _, novo = self.calcular_noturnas(p.entrada, s, pausas)
            else:
                motivos.append("pausa original indisponivel")

        decisoes = getattr(self, "_he_decisoes", None)
        estado = (
            "incerto" if decisoes is None
            else decisoes.get(dia) or "pendente"
        )

        if estado not in ("nao", "pendente"):
            motivos.append("decisao HE incerta ou incompatível")

        # Analisa a vespera somente para candidatos a deficit.
        if novo is None or novo - float(p.minutos_noturnos_legais or 0) > EPS:
            risco = suspeita_d1(self, dia, p)
            if risco:
                motivos.append(risco)

        mudancas[id(p)] = {
            "periodo": p,
            "caso": caso,
            "novo": novo,
            "estado": estado,
            "fator": self.fator_hora_noturna,
            "motivos": motivos,
        }

    def observar_composicao(*args, **kwargs):
        ap = compor(*args, **kwargs)
        if (args[0].pk == colab.pk
                and kwargs.get("competencia") == (ANO, MES)
                and kwargs.get("carregar_bordas_da_geometria")):
            apuracoes.append(ap)
        return ap

    with ExitStack() as patches:
        for classe in (
            motor.Motor12x36,
            motor.MotorTurnoPartido,
            motor.MotorComercial,
        ):
            patches.enter_context(patch.object(
                classe, "calcular_periodo",
                observar_periodo(classe.calcular_periodo),
            ))

        patches.enter_context(patch.object(
            motor.MotorBase, "_janela_do_dia", observar_janela,
        ))
        patches.enter_context(patch.object(
            motor.MotorBase, "_dia_sem_previsto_fora_da_janela",
            observar_bloqueio,
        ))
        patches.enter_context(patch.object(
            fechamento, "apurar_por_fatia", observar_composicao,
        ))

        mensais = fechamento.recalcular_fechamento_mes(
            MES, ANO,
            empresa_id=colab.empresa_id,
            colaborador_ids=[colab.pk],
            somente_leitura=True,
            lavrar_dias_pagos=False,
            retornar_objeto=True,
            calcular_devido=True,
            propagar_falha=True,
            agora=agora,
        )

    if colab.pk not in mensais or len(apuracoes) != 1:
        return None

    return mensais[colab.pk], apuracoes[0], mudancas


def linhas(colab, leitura, rubrica):
    mensal, ap, mudancas = leitura
    r = ap.resultado

    _, feriados, _ = particionar_ft(
        colab, r, ap.contexto_por_periodo_ft, {},
        competencia=(ANO, MES),
    )
    promovido = {
        id(f.periodo): f.minutos_noturnos_legais for f in feriados
    }

    por_dia = defaultdict(list)
    atuais = defaultdict(float)
    pares = Counter()

    for p in periodos_do_resultado(r):
        dia = r.dia_da_jornada[id(p)]
        por_dia[dia].append(p)
        atuais[dia] += float(
            promovido.get(id(p), p.minutos_noturnos_legais) or 0
        )
        if p.saida is not None:
            pares[p.entrada, p.saida] += 1

    lavra = defaultdict(list)
    for dia, tipo, horas in DiaPago.objects.filter(
        colaborador=colab, mes=MES, ano=ANO, versao="motor",
    ).values_list("data", "tipo", "horas_noturnas"):
        if tipo == DiaPago.TIPO_DIA:
            lavra[dia].append(float(horas or 0) * 60)

    gravado = FechamentoMensal.objects.filter(
        colaborador=colab, mes=MES, ano=ANO,
    ).first()

    total_lavra = round(sum(sum(v) for v in lavra.values()) / 60, 2)
    concilia_mes = (
        gravado is not None
        and abs(total_lavra - float(gravado.horas_noturnas or 0)) < EPS
        and abs(total_lavra - float(mensal.horas_noturnas or 0)) < EPS
    )

    for dia, ps in sorted(por_dia.items()):
        if not INI <= dia <= FIM:
            continue

        candidatos = [
            (p, mudancas[id(p)]) for p in ps if id(p) in mudancas
        ]
        if not candidatos:
            continue

        motivos = {
            motivo
            for _, m in candidatos
            for motivo in m["motivos"]
        }
        admin = set()

        fechados = sorted(
            (p.entrada, p.saida) for p in ps if p.saida is not None
        )

        if any(p.turno_aberto or p.saida is None for p in ps):
            admin.add("par aberto: conferir batida faltante")

        if (any(pares[par] > 1 for par in fechados)
                or any(s > e2 for (_, s), (e2, _) in
                       zip(fechados, fechados[1:]))):
            admin.add(
                "par repetido ou sobreposto: conferir batidas e pareamento"
            )

        if any(id(p) in promovido for p, _ in candidatos):
            motivos.add("promocao de feriado")

        pago = lavra[dia][0] if len(lavra[dia]) == 1 else None
        if (pago is None or abs(pago - atuais[dia]) >= EPS
                or not concilia_mes):
            motivos.add("DiaPago/mensal sem conciliacao")

        codigo = getattr(rubrica, "codigo_fopag", None)
        if not codigo or getattr(rubrica, "tipo", None) != "horas":
            motivos.add("rubrica adicional_noturno ausente ou unidade invalida")

        delta = relogio = None
        if all(m["novo"] is not None for _, m in candidatos):
            parcelas = [
                (float(m["novo"]) - float(p.minutos_noturnos_legais or 0),
                 m["fator"])
                for p, m in candidatos
            ]
            delta = sum(v for v, _ in parcelas)
            relogio = sum(v / fator for v, fator in parcelas)
            if any(v < -EPS for v, _ in parcelas):
                motivos.add("variacao negativa no candidato")
        else:
            motivos.add("deficit nao quantificavel")

        if delta is not None and abs(delta) < EPS and not (motivos or admin):
            continue

        # Categorias mutuamente exclusivas por colaborador e dia.
        # app/docs/CORTES.md:755; app/docs/PROMPTS.md:3992.
        motivos.update(admin)
        confirmado = None

        if any(m.startswith("D+1:") for m in motivos):
            categoria = "EXCLUIDO"
        elif admin:
            categoria = "ADMIN BATIDA L-099"
        elif motivos:
            categoria = "EXCLUIDO"
        elif delta <= EPS:
            continue
        elif delta + EPS < MINIMO_LEGAL:
            categoria = "EXCLUIDO"
            motivos.add("abaixo de 0,01 hora")
            confirmado = delta
        else:
            categoria = "DP"
            confirmado = delta

        yield {
            "categoria": categoria,
            "colab_id": colab.pk,
            "empresa_id": colab.empresa_id,
            "data": dia,
            "rubrica": codigo,
            "casos": sorted({m["caso"] for _, m in candidatos}),
            "he": sorted({m["estado"] for _, m in candidatos}),
            "motivos": sorted(motivos),
            "minutos_legais": confirmado,
            "minutos_relogio": relogio if confirmado is not None else None,
            "estimativa_bruta_nao_confirmada": (
                delta if confirmado is None else None
            ),
        }


def resumo(registros):
    confirmados = [
        x["minutos_legais"] for x in registros
        if x["minutos_legais"] is not None
    ]
    estimativas = [
        x["estimativa_bruta_nao_confirmada"] for x in registros
        if x["estimativa_bruta_nao_confirmada"] is not None
    ]
    return {
        "linhas_colab_dia": len(registros),
        "colabs_distintos": len({x["colab_id"] for x in registros}),
        "linhas_deficit_confirmado": len(confirmados),
        "minutos_legais_confirmados": round(sum(confirmados), 6),
        "linhas_com_estimativa_nao_confirmada": len(estimativas),
        "minutos_legais_estimativa_bruta": (
            round(sum(estimativas), 6) if estimativas else None
        ),
        "linhas_sem_estimativa": (
            len(registros) - len(confirmados) - len(estimativas)
        ),
    }


def main():
    if connection.settings_dict["NAME"] != "sombra":
        raise SystemExit("Esta sonda exige o banco sombra.")

    agora = timezone.now()
    registros = []
    sem_apuracao = []
    rubricas = {}

    with transaction.atomic():
        with connection.cursor() as cursor:
            cursor.execute(
                "SET TRANSACTION ISOLATION LEVEL REPEATABLE READ, READ ONLY"
            )

        exportacoes = list(ExportacaoDominio.objects.filter(
            mes=MES, ano=ANO,
        ).values_list("pk", "empresa_id"))

        emitir("EXP", {
            "mes": MES,
            "ano": ANO,
            "existe": bool(exportacoes),
            "quantidade": len(exportacoes),
            "id_empresa": exportacoes,
        }, "app/folha/models.py:75")

        colabs = list(fechamento.universo_da_competencia(
            MES, ANO,
        ).select_related("empresa").order_by("pk"))

        for colab in colabs:
            empresa_id = colab.empresa_id

            if janela_fechamento(MES, ANO, colab.empresa) != (INI, FIM):
                sem_apuracao.append(colab.pk)
                emitir("SEM_APURACAO", {
                    "colab_id": colab.pk,
                    "motivo": "corte da empresa diverge de 21",
                }, "app/ponto/janelas.py:66")
                continue

            if empresa_id not in rubricas:
                rubricas[empresa_id] = _rubricas_map(
                    colab.empresa
                ).get("adicional_noturno")

                rub = rubricas[empresa_id]
                emitir("RUB", {
                    "empresa_id": empresa_id,
                    "codigo": getattr(rub, "codigo_fopag", None),
                    "tipo": getattr(rub, "tipo", None),
                }, "app/folha/export.py:1154")

            try:
                with transaction.atomic():
                    leitura = apurar(colab, agora)
                    if leitura is not None:
                        registros.extend(list(linhas(
                            colab, leitura, rubricas[empresa_id],
                        )))
            except Exception as exc:
                sem_apuracao.append(colab.pk)
                emitir("SEM_APURACAO", {
                    "colab_id": colab.pk,
                    "motivo": type(exc).__name__,
                    "estado": "[nao verificado]",
                }, "app/ponto/services/fechamento.py:1562")
                continue

            if leitura is None:
                sem_apuracao.append(colab.pk)
                emitir("SEM_APURACAO", {
                    "colab_id": colab.pk,
                    "motivo": "apuracao indisponivel [nao verificado]",
                }, "app/ponto/services/fechamento.py:991")

        grupos = defaultdict(list)
        excluidos = defaultdict(list)

        for x in registros:
            grupos[x["categoria"]].append(x)
            if x["categoria"] == "EXCLUIDO":
                excluidos[tuple(x["motivos"])].append(x)

        emitir("COBERTURA", {
            "inicio": INI,
            "fim": FIM,
            "universo": len(colabs),
            "apurados": len(colabs) - len(sem_apuracao),
            "sem_apuracao": len(sem_apuracao),
            "estado": "incompleto" if sem_apuracao else "medido",
        }, "app/ponto/services/fechamento.py:505")

        emitir("TOTAL", resumo(registros), FONTE_REGRA)

        for categoria in ("DP", "ADMIN BATIDA L-099", "EXCLUIDO"):
            emitir("CONTAGEM", dict(
                resumo(grupos[categoria]), categoria=categoria,
            ), "app/docs/PROMPTS.md:3992; app/docs/LEIS.md:124")

        for motivos, itens in sorted(excluidos.items()):
            emitir("CONTAGEM_EXCLUIDOS", dict(
                resumo(itens), motivos=motivos,
            ), FONTE_REGRA)

        for x in sorted(registros, key=lambda v: (
            v["categoria"], v["empresa_id"], v["colab_id"], v["data"],
        )):
            saida = dict(x)
            for campo in (
                "minutos_legais",
                "minutos_relogio",
                "estimativa_bruta_nao_confirmada",
            ):
                if saida[campo] is not None:
                    saida[campo] = round(saida[campo], 6)

            if x["categoria"] == "DP":
                saida["reconferir_he_antes_de_lancar"] = True

            emitir(x["categoria"], saida, FONTE_REGRA)


main()
```

**Diferenças para x_1**

- Competência 12/2026, universo integral do fechamento e janela de 21/11 a 20/12. `app/ponto/janelas.py:22`, `app/ponto/services/fechamento.py:505`.
- Removidos os PKs e as exclusões nominais da competência anterior. D+1 passa por triagem conservadora pela geometria da véspera. A atribuição definitiva permanece [nao verificado]. `app/ponto/turnos.py:255`.
- Aplicado o alcance do aval 1915 e mantido o mínimo de 0,01 hora legal. `app/docs/CORTES.md:766`, `app/docs/RELATO.md:13115`.
- Par aberto, repetido ou sobreposto encaminhado para conferência administrativa, inclusive possível duplicação estrutural. `app/docs/PROMPTS.md:3992`, `app/docs/RELATO.md:13116`.
- Rubrica resolvida por empresa, contagens por destino e consulta `ExportacaoDominio` da competência 12. `app/folha/export.py:1154`, `app/folha/models.py:75`.
- Roteiro elaborado somente por leitura. Quantidades, exportação existente e execução na sombra [nao verificado].

## 21/12 08:12 · sessao 1ee39cfa5cfe · DIA-DA-BATIDA-JUIZ-UNICO · verificador · origem=Code

RESUMO: limpo | bloqueia 0 | fila 0 | proximo: liberar cl1d | onde: app/ponto/services/fechamento.py:319

**1. Bloqueio curado.** O juiz do dia recebe `escalas_ata=None` e volta a ler os vínculos geradores das células, inclusive os do pad. O motor conserva sua alimentação explícita e seu teto. (`fechamento.py:276-290,318-324,463-464`; `turnos.py:1596-1607,1905`).

- Partido: teto de 0 h, com os dois períodos preservados. (`motor_calculo_v2.py:3172`; `test_premarcacao_sem_marcos.py:314-327`).
- Plantão: teto de 8 h preservado. (`motor_calculo_v2.py:3806`).
- 12x36: teto de 3 h e controle de 420 minutos preservados. (`motor_calculo_v2.py:826,3024`; `test_premarcacao_sem_marcos.py:233,576-581`).

Igualdade monetária integral em produção [nao verificado].

**2. RED correto e mutante morto.** O teste usa a geradora encerrada em 20/10, presente na célula do pad e ausente da lista de vínculos passada à competência. Confere os papéis e a recusa tanto do juiz do dia quanto do motor. (`test_premarcacao_sem_marcos.py:243-288`). [nao verificado]

- Controle: 357 testes verdes. (`x_4_placar.txt:1`). [nao verificado]
- RED: falha nominal no teste exigido. (`x_4_placar.txt:2`). [nao verificado]
- M_ata: falha nominal no mesmo teste. (`x_4_placar.txt:3`). [nao verificado]
- Volta integral: 21.141 testes, zero vermelhos, zero fora da catraca, Ruff verde. (`x_5_volta.txt:1`). [nao verificado]

A revisão efetivamente usada na execução do RED é identificada pelo enunciado. Sua confirmação independente [nao verificado].

**3. Escopo atendido conforme a entrega.** A cura e o novo RED correspondem ao corte literal da cl1d. (`fechamento.py:319`; `test_premarcacao_sem_marcos.py:235-288`; `x_2_construtor.md:3-5,44`). O diff isolado contra a cl1c [nao verificado], pois a cópia carece de metadados Git.

| Medida | Resultado | Evidência |
|---|---:|---|
| Dívida J | 29 | `test_contract_no_batida_date.py:173-344,409` |
| Catraca | 47 | `test_medida_turno_do_par.py:131` |
| B1 de `apurar_por_fatia` | 1 | `test_medida_turno_do_par.py:294` |

**4. Dinheiro.** Há um caminho de alteração potencial em relação à base, decorrente da cura original da cl1. Na sobreposição A/B/A, o filtro pela jornada recupera o par de 468 minutos para D. Essa apuração alimenta o fechamento mensal e a lavratura de DiaPago. (`fechamento.py:452-455,1048-1051,1462-1469,1507-1509`; `test_composicao_de_fatias_e_total.py:335-374`).

Nenhuma regressão monetária adicional identificada na cura da cl1d. Impacto monetário efetivo em produção [nao verificado].

**Veredito:** o bloqueio da cl1c está resolvido e o placar fornecido satisfaz o recorte da última volta. (`fechamento.py:319`; `x_4_placar.txt:1-3`; `x_5_volta.txt:1`).

## 21/12 08:12 · sessao 5e788c014c3d · ORDEM-VIVA-1912-1012 · leitura · origem=Code

RESUMO: diverge 3 | proximo: colher O50, despachar as listas e corrigir as tres travas omitidas | onde: app/docs/RELATO.md:1150,1726,1689; app/docs/CORTES.md:931

## Divergências de fundo — 3

1. **FOLGA-TRABALHADA-RESOLVE** espera também a DIA-DA-BATIDA-JUIZ-UNICO. A ORDEM-CADASTRO-CELULA recebeu a parte das travas da COMPETENCIA, mas a dependência da DIA continua. `app/docs/RELATO.md:1726,1202`

2. **ATA-X-TURNO-PAUSA** espera também a fatia da entrada única do juiz da DIA. O contrato do acusador registra expressamente essa dependência. `app/docs/RELATO.md:1689`

3. **EC141** tem passo próprio de leitura e construção suspensa. A comp 01 foi decidida pelo cadastro, com nova sonda em 05/01 e eventual saldo devolvido ao Ronald. Falta explicitar essa condição na raia nova. `app/docs/CORTES.md:929,931`

## Contagem e redação

- A raia anterior tem efetivamente quatro obras. A nova tem onze. `app/docs/BACKLOG.md:9`; `x_1_aval_0815.txt:2`.
- Na VAO, cabe preservar a ressalva de que o sítio `:2691` já passou para a DIA. O restante permanece na ESMERIL-V2 até o 20/20. `app/docs/BACKLOG.md:2416`
- As menções antigas à INTERVALO na EC141 e à COMPETENCIA na FOLGA precisam ser atualizadas conforme os cortes posteriores. `app/docs/BACKLOG.md:2026,1160`; `app/docs/CORTES.md:929,931`

## 1. Conferência dos fatos

| Fato | Resultado | Lastro |
|---|---|---|
| COMPETENCIA encerrada às 02:12 | Confere. Sem pouso. | `app/docs/RELATO.md:1202` |
| VAO estacionada | Confere, com a ressalva do sítio `:2691`. | `app/docs/BACKLOG.md:2416` |
| NOTURNO solta desde 20/12 19:06 | Confere. | `app/docs/CORTES.md:925` |
| e4 sobre a INTERVALO | Confere. Patch guardado sem commit, com falhas herdadas da INTERVALO. | `app/docs/RELATO.md:12643,12664` |
| P14 e O38 pousadas | Confere. Às 03:06 e 03:55, respectivamente. | `app/docs/BACKLOG.md:1143,1500` |
| ABSOLVIDA e BUG-ORFAO no emissor | Confere a origem da cura. | `app/docs/RELATO.md:1772,1926` |
| ORDEM-CADASTRO sem PROXIMO | O anexo x_3 omite esse arquivo. Inexistência em produção [nao verificado]. | |
| `!` da NOTURNO | Existe. A reconstrução está autorizada dentro do escopo dos cortes citados. | `app/docs/PROMPTS.md:2838`; `app/docs/CORTES.md:755,766` |

Quanto à O50, o erro do módulo inexistente e o relançamento das 00:44 estão registrados. O `bloqueia 0` das 00:50, a ausência do novo `r.rc` e sua causa dependem do dado do aval e do laudo original [nao verificado]. `app/docs/RELATO.md:1133,1150`

## 2. LOTE — solta

Nenhum dos 16 sítios registrados da DIA fora do motor pertence a `validacao.py` ou `materializacao.py`. Também não aparece interseção com os escopos documentados da O50, c420 e RF2b. `app/docs/RELATO.md:1172,1124`; `app/docs/CORTES.md:931,932`

O juiz que o contrato da LOTE consome já existe. `app/docs/RELATO.md:1720`; `app/ponto/turnos.py:3070`

**Nenhum grupo da DIA demonstrado como impedimento.** A exclusividade dos dois arquivos no contrato da LOTE e os diffs completos das obras em voo ficam [nao verificado].

## 3. BUG-ORFAO — entrada única

A fatia é **MOTOR-LE-O-TURNO**, incorporada como k/N da DIA-DA-BATIDA-JUIZ-UNICO. Unifica a entrada do juiz usada pelo espelho, fechamento e C9, com os casos da MOTOR como portão.

Estado: pendente, depois das classes fora do motor e antes dos 14 sítios do motor. `app/docs/CORTES.md:855-856,928`; `app/docs/RELATO.md:1192`

Os dois sítios de `disputa_emissao.py` estão registrados na dívida J. A atribuição específica ao grupo (a) consta do aval fornecido, com seu contrato integral [nao verificado]. `app/ponto/tests/test_contract_no_batida_date.py:172-174`

## 4. A-TELA-PARTE-2 — continua travada

A leitura `at1`, colhida às 19:27, decidiu que o botão Resolver dia e o texto do calendário dividem juiz com a FOLGA, tornando A-TELA uma fatia posterior ao pouso dela. `app/docs/RELATO.md:3595`

O contrato da FOLGA exige precisamente a alteração da oferta desse botão. O código concentra a decisão em `resolver_dia_oferecido`, consumida pelo calendário e pelo template. `app/docs/BACKLOG.md:1160,2187`; `app/colaboradores/services/calendario.py:93-105,897-901`; `app/templates/colaboradores/partials/_calendario_grade.html:154`

Dossiê original em `logs/` [nao verificado].

## 5. Travas da raia nova

| Obra | Travada por | Lastro |
|---|---|---|
| DIA-DA-BATIDA-JUIZ-UNICO | Pré-requisito: colheita cl1d, grupos em curso e vaga para os restantes. | `app/docs/RELATO.md:1246`; `app/docs/CORTES.md:931` |
| O50-CELULA-APOS-DESLIGAMENTO | Nada para colher pelo laudo, conforme item (1). | `x_1_aval_0815.txt:3`; `app/docs/RELATO.md:1150` |
| NOTURNO-NAO-APURADO | Vaga de construtor. Lista liberada. | `app/docs/CORTES.md:925`; `x_1_aval_0815.txt:4` |
| LOTE-CONHECE-A-IRMA | Vaga. | `app/docs/RELATO.md:1172,1246` |
| ABSOLVIDA-PELA-FOLGA | Pré-requisito: grupo (a) da DIA. | `x_1_aval_0815.txt:6`; `app/docs/RELATO.md:1772` |
| BUG-ORFAO-COM-PAR | Pré-requisito: grupo (a) e entrada única da DIA. | `x_1_aval_0815.txt:6`; `app/docs/CORTES.md:856` |
| ORDEM-CADASTRO-CELULA | Vaga. | `app/docs/BACKLOG.md:2217`; `app/docs/CORTES.md:931` |
| FOLGA-TRABALHADA-RESOLVE | Pré-requisito: ORDEM-CADASTRO-CELULA e DIA. | `app/docs/RELATO.md:1202,1726` |
| A-TELA-PARTE-2 | Pré-requisito: FOLGA. | `app/docs/RELATO.md:3595` |
| ATA-X-TURNO-PAUSA | Pré-requisito: NOTURNO e entrada única da DIA. | `x_1_aval_0815.txt:8`; `app/docs/RELATO.md:1689` |
| EC141-JORNADA-42H-1012-1110 | Pré-requisito: roteiro da lista DP. Lei: construção suspensa, ressonda em 05/01. | `app/docs/RELATO.md:1246`; `app/docs/CORTES.md:929,931` |

As travas declaradas mortas conferem. A jan4 encerrou sem pouso, a INTERVALO encerrou e a COMPETENCIA transferiu K1 à ORDEM-CADASTRO. `app/docs/RELATO.md:1146,1202`; `app/docs/CORTES.md:925`

## 6. Colisão com a lei

Nenhuma colisão demonstrada, respeitados os limites seguintes.

- **PRECEDENCIA:** SELOS-LENTOS, B3, ESMERIL e PISTA-PESO conservam prioridade nas vagas elegíveis. `app/docs/CORTES.md:843`
- **PROIBIDOS:** motor somente no `!` específico. Exportada, escala e vínculo sujeitos à PARADA 2. As listas seguem liberadas. `CLAUDE.md:119,190-193`
- **PETREA:** c420 exige mão única, opus final e `APROVA-DIFF`, já registrados no despacho. `CLAUDE.md:301-303`; `app/docs/RELATO.md:1245`
- **VAGAS:** duas, conforme configuração da cópia. `bin/codex_vagas.conf:1`
- **L-117:** as correções decorrem dos contratos e cortes existentes. `app/docs/LEIS.md:140`

**Limite da conferência:** laudos originais, diffs das cópias em voo, contagens atuais de produção e arquivos de `logs/` [nao verificado]. Nenhum arquivo foi alterado.

## 21/12 08:10 · sessao 98d982ab14f3 · DIA-DA-BATIDA-JUIZ-UNICO · construtor · origem=Code

**Cura B1 entregue na cópia autorizada**, sobre a base `5a7e7f6c67165aa3a22b6d55a1c6550c042a6632`, nos nove arquivos previstos.

### Resultado

- **Disputa:** a cobrança segue o dia do turno julgado, inclusive quando ambas as batidas ocorrem na madrugada seguinte. `app/chamados/services/disputa_emissao.py:810`
- **Grade e vigia:** as sobras seguem o mapa por identidade da batida, inclusive nas bordas da janela. `app/escala/utils.py:1970`, `app/ponto/services/vigia_pareador_celula.py:90`
- **Catracas:** dívida J de **30 para 27**. Pareadores permanecem em 9 e derivações de dia passam de 47 para 46. `app/ponto/tests/test_contract_no_batida_date.py:406`, `app/core/tests/test_medida_turno_do_par.py:133`

### RED e mutantes

Execução em memória, com os corpos reais do código e alimentação controlada.

| Execução | Falhas | Erros | RC |
|---|---:|---:|---:|
| Base | 11 | 0 | 1 |
| Cura | 0 | 0 | 0 |
| Disputa pela data civil | 2 | 0 | 1 |
| Grade pela data civil | 10 | 0 | 1 |
| Sobra alinhada pela data civil | 2 | 0 | 1 |
| Reconciliação pela data civil | 2 | 0 | 1 |
| Vigia pela data civil | 1 | 0 | 1 |
| Supressão do mapa julgado | 10 | 0 | 1 |
| Supressão da publicação em lote | 5 | 0 | 1 |
| Supressão da publicação avulsa | 5 | 0 | 1 |

Testemunhas em `app/chamados/tests/test_cross_meianoite_nucleo.py:58`, `app/escala/tests/test_razao_sobra_fonte.py:85` e `app/ponto/tests/test_vigia_pareador_celula.py:17`.

As duas catracas passaram em memória, **54 testes verdes**, com os detectores e critérios originais. `app/core/tests/test_medida_turno_do_par.py:519`, `app/ponto/tests/test_contract_no_batida_date.py:427`

### Censo de leitores

Disputa, cartório, fechamento, espelho, calendário, PDF, simulação e reconciliador da grade. `app/chamados/services/disputa_emissao.py:879`, `app/ponto/services/cartorio.py:1388`, `app/ponto/services/fechamento.py:600`, `app/ponto/services/espelho.py:512`, `app/colaboradores/services/calendario.py:447`, `app/relatorios/pdf_espelho.py:280`, `app/ponto/services/simular_dia.py:7`, `app/ponto/management/commands/reconciliar_grade.py:117`

`LEI-AKITA: origem=disputa_emissao.py:786 e escala/utils.py:1960, testemunha=dia_das_batidas e Turno.data_turno, RED=DiaDaCobrancaTest/DiaDaSobraTest/VigiaDiaJulgadoTest, quem-mais-le=censo acima, juizes novos=0, padrao=juiz unico`

### Pendências de certificação

- Ruff indisponível no ambiente. Sintaxe dos nove Python e `git diff --check` passaram.
- Módulos Django completos bloqueados pela ausência de `django.test`. [nao verificado]
- DIFF monetário das competências 10, 11 e 12 depende do banco, vedado neste despacho. [nao verificado]
- Commit reservado ao wrapper pela proibição expressa de `git commit`. SHA do commit final e homologação Code/opus [nao verificado]. [nao verificado]

**Perguntas de lei abertas: 0.**

## 21/12 08:10 · sessao 58e8d3992337 · FOLGA-TRABALHADA-RESOLVE · leitura · origem=Code

RESUMO: achado | proximo: identificar nominalmente os 5 dias de 5 colabs da comp 12 para lançamento pelo DP | onde: x_2_medida.txt:21,28

### (a) Contagem confirmada

Na competência 12/2026, a medida registra:

- 7 dias com pares fora da ordem, envolvendo 6 colaboradores.
- **5 dias sem veredito humano, de 5 colaboradores distintos.**
- 2 dias com veredito humano.
- 5 de 5 dias-alvo medidos.

`x_1_contrato_ft6.md:21`, `x_2_medida.txt:21,28`.

A ausência de veredito humano da célula e o estado da decisão de HE são perguntas diferentes. O estado individual da HE está [nao verificado]. `app/ponto/portas/he.py:178-189`.

### (b) Lista do DP — 21/11 a 20/12/2026

| Caso | ID colab | Data | Minutos devidos | Rubrica | Unidade |
|---|---|---|---|---|---|
| 1 | [nao verificado] | [nao verificado] | [nao verificado] | 0200* | Horas decimais |
| 2 | [nao verificado] | [nao verificado] | [nao verificado] | 0200* | Horas decimais |
| 3 | [nao verificado] | [nao verificado] | [nao verificado] | 0200* | Horas decimais |
| 4 | [nao verificado] | [nao verificado] | [nao verificado] | 0200* | Horas decimais |
| 5 | [nao verificado] | [nao verificado] | [nao verificado] | 0200* | Horas decimais |

Os cinco registros são posições na lista pendente de identificação. Os anexos fornecem contagens e totais financeiros agregados. `x_2_medida.txt:21,28,65-77`.

\* Rubrica padrão da folga trabalhada remunerada a 100%. O enquadramento individual e a configuração efetiva da rubrica por empresa estão [nao verificado]. `app/folha/migrations/0008_folga_trabalhada_rubrica_200.py:1-10`, `app/folha/export.py:1154-1161`.

**Caminho do dinheiro no código**

- Motor: `resultado.periodos_ft`, campo `minutos_trabalhados`. `app/ponto/motor_calculo_v2.py:2752-2778`.
- Partição pela escala certa, feriado e regime. `app/ponto/calculador/regras.py:370-455`.
- Fechamento: `horas_folga_trabalhada = round(soma_minutos / 60, 2)`. `app/ponto/services/fechamento.py:1243-1244`.
- Exportação: evento `folga_trabalhada_diurna`, rubrica padrão 200, formatada como 0200, em horas centesimais no TXT. `app/folha/export.py:34-45,458-460,840-849`.

**Regra aplicável, conforme registrada na cópia**

- Repouso trabalhado sem compensação: remuneração em dobro, conforme CLT art. 67, Lei 605/49 e Súmula 146, com L-086. `app/docs/FILA.md:19`, `app/docs/LEIS.md:120`.
- Folga com escala certa: adicional de 100%. Sem escala certa, no caso de folga comum, as horas entram em trabalhadas sem esse adicional. `app/ponto/calculador/regras.py:370-377`, `app/ponto/services/fechamento.py:1243-1252`.
- Noturno e intrajornada devidos seguem suas regras próprias, inclusive CLT arts. 71 e 73, CCT cl. 38-d quando aplicável, L-036 e L-084. `app/ponto/services/dia_pago.py:215-244`, `app/docs/LEIS.md:86,118`, `app/docs/PROMPTS.md:299`.

**Limite da medida financeira**

| Indicador da ordenação simulada | Delta em minutos | Fonte |
|---|---:|---|
| Horas trabalhadas, líquido | +548,4 | `x_2_medida.txt:77` |
| Empresa 2 — rubrica 200 | 0 | `x_2_medida.txt:67` |
| Empresa 2 — rubrica 243 | −49,8 | `x_2_medida.txt:68` |
| Empresa 3 — rubrica 200 | −49,2 | `x_2_medida.txt:70` |

O acréscimo de 548,4 minutos em trabalhadas é uma diferença agregada da simulação, envolvendo três colaboradores. Os minutos efetivamente lançáveis para cada um dos cinco casos estão [nao verificado]. `x_2_medida.txt:77`.

### (c) Risco de pagamento duplicado

**Existe risco.** A cura permitirá corrigir os pares mediante ato administrativo, e a autorização de HE pode liberar os minutos bloqueados pela L-097 e disparar novo cálculo da competência. `app/docs/BACKLOG.md:1160`, `app/ponto/motor_calculo_v2.py:1627-1629,1656-1675`, `app/ponto/portas/he.py:249-251`.

O DP deve conciliar o lançamento manual com a rubrica posteriormente apurada, por colaborador e dia, antes do pagamento. A L-095 exige uma única lavratura financeira, e o exportador mantém a folga separada das demais HE para evitar duplicidade. `app/docs/LEIS.md:115`, `app/folha/export.py:454-460`.

### (d) A competência 12 já foi exportada?

- **Na medida fornecida:** nenhum dos sete dias com pares fora da ordem estava entregue ou protegido. `x_2_medida.txt:21`.
- **Exportação vigente da competência inteira, no momento atual:** [nao verificado]. A confirmação depende do registro `ExportacaoDominio` vigente por empresa, mês e ano, consultado pela autoridade K6. `app/folha/export.py:668-709`.

**Pendência para o DP:** obter os cinco pares `(colaborador_id, data)`, suas batidas, minutos apurados, estado da HE e rubrica efetiva. Esses dados individuais estão [nao verificado].

_6085 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
