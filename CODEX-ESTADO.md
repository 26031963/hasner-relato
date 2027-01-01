# CODEX-ESTADO

> Ultima resposta processada: **01/01/2027 09:01** · publicado em **01/01/2027 09:02** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 01/01 09:01 · sessao 57c91ed52e4b · - · - · origem=Ronald (tmux)

- **E3-HASH-A2 — FATIA E2/O280.** A2 continua decidindo o status, sem integrar a impressão. Folga lançada após lavra `indefinida` pode deixar `escala_suspeita` quando deveria aparecer `folga`. O cron pula impressão igual até mudança de outro insumo. Caso produtivo [nao verificado], [nao medido]. Uma volta. Arquivo comum `app/ponto/services/cartorio.py:1657-1685`, `app/ponto/status_dia.py:145-148,178-185`, `app/docs/BACKLOG.md:1095`.
- **M2 — FECHAR.** Mutante ainda muda a versão inteira, mas golden testa diretamente o horizonte e a impressão do isento. Nenhum dano observado. `app/ponto/tests/test_e3_isento_na_impressao.py:52-56,78-101,239-248`.
- **M3 — JA FAZ.** Teste antigo substituído pelo selo de versões até a competência 10. `app/ponto/tests/test_e3_isento_na_impressao.py:103-107`.
- **M4 — FECHAR.** Quatro leitores crus restantes. A resposta atual equivale ao juiz, cuja fonte é a flag booleana. `app/ponto/services/cartorio.py:1010,1517,1545,2214`, `app/core/constants.py:13-18`, `app/colaboradores/models.py:296`.
- **M7 — FECHAR.** Exceção histórica é deliberada. Passado permanece foto até fato novo ou BACKFILL-UNICO. `app/docs/ADR/0003-celula-tres-naturezas.md:27-30`, `app/docs/CORTES.md:866`, `app/docs/LEIS.md:147`, `app/ponto/services/cartorio.py:576-581`.
- **M8 — FECHAR como obra independente.** Relavra desnecessária permanece possível: célula de outra competência atualiza marco do colaborador, pergunta fica stale, cron relavra mesmo veredito. Anexo, 02/11, uma pergunta p28416. Cron de cinco minutos, teto 500, só destinos vivos. `app/chamados/veredito_lavrado.py:151-233`, `app/chamados/management/commands/lavrar_perguntas_stale.py:51-90`, `app/docs/CRONS.md:27`.
- **E3-L02-PENDENTE — LISTA AO DP.** Status continua sem CXR, porém C12 lê a saída do motor lavrada em rotina diária desde 08/11. O caso de cadastro já chega à lista. Se for necessário integrar o status, fatia O280. `app/docs/LEIS.md:176`, `app/ponto/status_dia.py:115-165`, `app/ponto/services/cxr_na_lista.py:150-185`, `app/escala/services/cadastro_realidade.py:447-468`, `app/docs/CRONS.md:68`.

Sondas e referências de modelos encaminhadas ao agente principal. Nenhuma consulta executada, nenhuma alteração realizada.

## 01/01 09:01 · sessao ac27210cb9ff · - · - · origem=Ronald (tmux)

- **DST-2A** continua em `chamados/services/declaracao_texto.py:124` e `ponto/supra_juiz.py:360`. Limbo sem tipo vira `indefinido` no leitor e cala a declaração, embora C18 permita cobrar (`escala/services/leitor_celula.py:532-564`, `chamados/juizes.py:543-544`). O supra pode acusar parcial de célula `trabalha=False` com previsto positivo. Casos reais [nao verificado]. Declaração já incorporada à PIRÂMIDE em 23/12 (`app/docs/BACKLOG.md:1096`). **ESPERA PALAVRA**, `CORTES.md:4698,4705,5065`. Autoriza corrigir os dois leitores na fatia da obra dona?
- **E3-GRADE-SUBTIPO** vivo. Grade reduz subtipo a ausência (`escala/utils.py:1336-1356`), A2 define folga (`ponto/precedencia.py:78-79`) e status acusa ausência antes da guarda humana (`ponto/status_dia.py:141-149`). Repetir julgamento mantém a regra. Dona ESPINHA-E (`app/docs/GRADE-MESTRA.md:691`). Transportar faixa A2, preservar tipo financeiro; se mudar dinheiro, exige `!`. **FECHAR** independente sem caso medido, ou fatia da dona após medida. Teto proposto uma volta.
- **F1C4(1)** disparar e supra antigo :443 migraram (`disparar_perguntas_competencia.py:162-191`, `supra_juiz.py:575-579`), relatório principal usa D4 (`relatorios/furos.py:122-160`). Restam vigia `trabalha=True` (`vigia_de_hora.py:29`), textos/placar/passivo que achatam None (`dia_do_colab.py:136`, `relatorios/dia_da_frota.py:50`, `passivo_s84.py:96`). Registro de 20/12, 30 dias de um colaborador em 12 e 01, lista de cadastro (`BACKLOG.md:1088`), sonda original [nao verificado]. **LISTA AO DP** para esse limbo, demais divergências sem medida aguardam fatia da dona. Fila de vizinhos previstos e métricas de preenchimento possuem outra pergunta (`fila_por_causa.py:202-244`, `inteligencia/calculadores.py:11-23,52-56`, ADR0004:11-23).
- **F1C4(2) JA FAZ**, parcial cobra resto no C18 e supra (`juizes.py:516-544`, `supra_juiz.py:360,394-397`), residual DST acima.
- **F1C4(3) JA FAZ**, limbo cobra quando assinatura real; `cluster_espurio.py:23-39`, `detectar_intervalo_ausente.py:49-73`, testes `test_f1c4_3_emissores.py:132-155`. Cron alarme `config/crons.py:559,673,2204-2206`.
- **F1C4(4) JA FAZ**, testes de nascimento pergunta/Pauta DP `test_f1c4_3_emissores.py:201-218`, chamado cluster `test_varredura_cluster_evento.py:36-48`, vigia limbo `test_vigia_de_hora.py:184-207`. Registro sombra 23→1 chamado novo em 31/10 (`BACKLOG.md:1109`). Execução atual [nao verificado]. [nao verificado]

Sondas por `janela_fechamento(mes,ano,empresa)` (`ponto/janelas.py:66-69`) em `CelulaDia.objects.filter(colaborador__empresa=e,data__range=(ini,fim)).select_related('colaborador','colaborador__empresa')` (campos `escala/models.py:1978-1983,2077,2115`). Contar pares `(colaborador_id,data)` e IDs distintos:

- DST declaração: `J(c)!=(t!='trabalho' and not P(a))`, `a=c.ata or {}`, `t=a.get('tipo_dia') or ('trabalho' if c.trabalha else 'folga' if c.trabalha is False else 'indefinido')`, `J=dia_sem_trabalho`, `P=ausencia_parcial_cobra_o_resto`. Confirmar lâmpadas apagadas no leitor real, `declaracao_texto.py:91-148`.
- DST supra: `J(c)==(t=='trabalho' or (t=='ausencia' and bool(a.get('cobertura_parcial'))))`, refinar portão completo `supra_juiz.py:360-397`.
- E3: `ata__tipo_dia='ausencia',status_dia='ausencia'`, `f=fatos_do_dia(c.colaborador,c.data)`, `f['faixa']=='folga' and f['tipo_do_dia'] in ('folga_compensatoria','feriado_folga')` (`precedencia.py:274-289`).
- F1C4: `J(c)!=(not c.trabalha)` para textos/placar, intersectar com pares retornados por `passivo_s84.classificar()` para passivo (:62-105). Vigia `c.trabalha is not True and not J(c)`, confirmar por `marcos_vencidos` (`cartorio.py:937`). Intermitente `ata__sem_ancora=True`, vínculo vigente de ciclo intermitente, `_leitura_da_celula(c)` ou `furos_intervalo(c.colaborador,c.data,dias=1)`. Nascimento não tem medida retrospectiva específica [nao verificado].

## 01/01 09:01 · sessao c70df4c7cba2 · - · - · origem=Ronald (tmux)

- COL900 — **JA FAZ**. O103 fechada em 30/09 às 23:3x, com regeneração por dia, relavra e TXT idêntico da emp3. O105 guarda o saldo da emp2. Os 84 dias/7 pessoas eram uma medida histórica, posteriormente revista. `app/docs/BACKLOG.md:1445-1447`; `app/docs/RELATO-ARQUIVO.md:28738-28753`; `app/ponto/portas/celula.py:1489-1520`. Nova alteração de vínculo, célula ou exportada exige `!`.
- CDV R6 #4 e #5 — **LISTA AO DP**. Os dois diagnósticos ainda omitem códigos inválidos, mas a dona fechou em 13/12 com três colaboradores. A correspondência individual #4/#5 aos dois sítios está [nao verificado]. `app/colaboradores/services/cadastro.py:81-137`; `app/api/views_mensageria.py:1291-1302`; `app/docs/BACKLOG.md:2224`.
- CDV R6 #6 — **FECHAR**, absorvida em 18/12. Ainda existe chave crua ao copiloto, cinco ocorrências em outubro–dezembro, três cadastros destinados ao DP. Reabre com dez colaboradores. `mensageria/nucleo/ferramentas.py:1198-1204,1244-1252`; `app/docs/BACKLOG.md:2222`; `app/docs/RELATO.md:17010`.
- CDV R6 #7 — **FECHAR**, medida de zero colaboradores em 13/12. Ainda é possível a prévia prometer entrada para retenção cadastral, pela ausência de guarda do motivo. `app/folha/previa.py:123-129,181-184`; `app/docs/BACKLOG.md:2221`.

Sondas exatas encaminhadas ao agente principal. Medidas de 12/2026 e 01/2027 [nao verificado]. Nenhuma escrita ou teste executado. [nao verificado]

## 01/01 09:01 · sessao 47e696faced6 · - · - · origem=Ronald (tmux)

- **COPIAR-TIPO-PERDE-HORARIO — FECHAR.** Erro presente em `app/escala/services/cadastro_tipo.py:508-530`; a cópia completa existe em `:538-562`. Em 12/12, 11 cópias e zero colaboradores com perda provada. A dona TIPOESCALA-SEM-TRILHA também foi fechada. `app/docs/BACKLOG.md:837,882`.
- **LISTA-DE-QUARENTENA — FATIA DE QUARENTENA-DO-COLAB.** A lista depende do juiz e da entidade ainda ausentes. A tela atual consulta arquivamento por chamado. `app/chamados/views_arquivar.py:174-209`. Corte vigente `app/docs/CORTES.md:852,856`. Pergunta pendente sobre 16 versus 15 janelas registrada em `app/docs/RELATO-ARQUIVO.md:46482`.
- **E4-CAL-DIA-COM-FIM-LE-A-FOLHA — JA FAZ.** Calendário lê D4, que distingue trabalho encerrado sem certidão de falta decidida. `app/colaboradores/services/calendario.py:857-868`, `app/ponto/status_dia.py:329-340`. Pouso registrado em 03/11. `app/docs/RELATO-ARQUIVO.md:48021`.
- **E4-CALENDARIO-QUEM-PUBLICA-EH-TRABALHO — JA FAZ.** O predicado lê o status oficial. O campo `eh_trabalho` perdeu seu leitor. `app/colaboradores/services/calendario.py:93-111,912-914`. Medição de 03/11 de 3.041 para 4.453 ofertas, aceita pelo Ronald. `app/docs/RELATO-ARQUIVO.md:48021,48033`.

Sondas, modelos, exemplos e dependências encaminhados ao agente principal. Nenhuma obra independente indicada por esses quatro itens.

## 01/01 09:01 · sessao 1bd15ac1a69b · - · - · origem=Ronald (tmux)

- **LENVIVOS** — FECHAR. Divergência ainda existe, mas dano em produção não demonstrado. `cartorio.py:1648,1750,1765,1806`, `supra_juiz.py:394-396`.
- **MEMO-C6** — FECHAR como obra independente, anotação para próxima intervenção no C6. Contrato incompleto, sem caminho real demonstrado. `BACKLOG.md:1077`, `juizes.py:921-1004`.
- **PREFETCH** — JA FAZ. Julgamento atual mantém transação até terminar, regularização roda após commit. `processar_cartorio.py:69-71`, `cartorio.py:1077-1106,1280-1286`, `signals.py:134-158`. [nao verificado]
- **O172** — FECHAR. Impressão identifica insumos e comparação considera a própria célula. `cartorio.py:504-519,1501,1668`, `BACKLOG.md:1646`.

Sondas, exemplos e ressalvas encaminhados ao agente principal.

## 01/01 08:50 · sessao c0c4f7e3878b · ENTRADA-LOTE20-0101 · leitura · origem=Code

RESUMO: achado | proximo: nenhuma | onde: app/docs/BACKLOG.md:1361

Nenhuma obra independente reúne hoje medida suficiente, ausência de cruzamento e autorização. Há curas já pousadas e casos que pertencem a obras existentes. Os anexos foram lidos do texto fornecido, pois os arquivos correspondentes não estavam na cópia. Incidência atual em produção [nao verificado].

## Entrada das 12 linhas

**1. BO-TRI-R3-8 — FD6.** Vivo. 12x36 com dobra, pausa de 420 min, batidas 07:00–13:40 e 17:00–19:00. Regra 520−420=100 min HE100; motor paga 120; vigia encontra teto 100. Teste FD6 continua `expectedFailure`. Motor novo ainda depende da classificação da fatia 8, guardada. [nao medido] em produção. Fatia da FERIADO-12X36-PASSADA-POR-DIA, cruzando O280 pela bateria. Teto proposto de uma volta, após `!` próprio. A dona previa pergunta até 05/12. `app/ponto/motor_calculo_v2.py:3300–3304`, `app/folha/porta_export.py:321–378`, `app/ponto/tests/test_o280_bateria_da_lei.py:6408–6434`, `app/docs/BACKLOG.md:3001`, `app/docs/CORTES.md:4983–5005`.

**2. BO-TRI-R2-1 — L097.** Vivo apesar do pouso da dona em 29/11. Folga de feriado elegível, 6x1, janela ativa, 07:00–11:00, limite 240. Regra 240 HE100; recusa automática vigente produz zero. Recusa administrativa e automática revogada continuam bloqueando. Motor novo também perde a distinção de origem. Bateria caso 22 cobre feriado recusado, sem distinguir as duas origens. [nao medido] para este defeito. A cura anterior mediu +62,40 h em nove pessoas na comp 10. Uma volta proposta, `!` motor, fatia da dona e cruzamento O280. `app/docs/LEIS.md:117`, `app/docs/RELATO.md:17779,17785`, `app/ponto/motor_calculo_v2.py:1655–1676,1735–1750`, `app/ponto/calculador/pausa_janela.py:72–74`, `app/ponto/tests/test_o280_bateria_da_lei.py:6689`, `app/docs/BACKLOG.md:2381`.

**3. BO-TRI-R2-2 — O214.** Vivo. Mesmo cadastro e batidas do item 2. A porta grava recusa automática sem recalcular; 240→0 min na apuração seguinte, conforme ensaio de 02/12. A origem é a mesma do item 2. A bateria O273 exercita recusa/envelhecimento, sem esse feriado. [nao medido] em produção. Fatia da O214 com a cura da L097 na origem; uma volta compartilhada, `!` motor. `app/ponto/portas/he.py:418–421`, `app/ponto/motor_calculo_v2.py:1735–1750`, `app/ponto/tests/test_o280_bateria_da_lei.py:2816–2837`, `app/docs/BACKLOG.md:1345,1363`.

**4. BO-TRI-R4-3 — O24.** Vivo na resposta da tela, embora a dona tenha marca de baixa em 07/12. Um colaborador vetado, zero processados, HTTP 204 com sucesso. O serviço já oferece `retornar_barrados=True` e registra o veto; a view descarta os motivos. Rubricas não mudam neste caso. O contrato L-007 exige resposta de recusa com trilha. Bateria O280 específica [nao verificado]. [nao medido] em produção. Fatia da O24, uma volta proposta, usando o retorno existente; cruza O280 pelo serviço de fechamento se este for alterado. A ordem original exige CARTÃO=ESPELHO 6/6. `app/ponto/views.py:1255–1282`, `app/ponto/services/fechamento.py:1597–1634`, `app/core/respostas.py:147–162`, `app/docs/CORTES.md:703`, `app/docs/BACKLOG.md:1504`.

**5. V3-MOTOR-FERIADO-HE100-NOTURNA.** Pousado em 07/11, `8ba232561`. Caso F11, 6x1 partido, feriado, 21:00–00:00: HE100 180 min, parte noturna 120 min. Antes zero; hoje o ramo da dobra escreve 120. Novo motor calcula a parte noturna quando recebe a cota HE100; sem cota declara indefinição. Medida original 01/11: dez pessoas; em 19/12 restavam divergências motor/oráculo em 6/9/1 dias nas comps 10/11/12, com cobertura parcial. Isso não prova retorno do defeito. Zero voltas novas. `app/docs/BACKLOG.md:2337,2585`, `app/ponto/motor_calculo_v2.py:2102–2124,3562–3578`, `app/ponto/services/fechamento.py:1235–1258`, `app/ponto/calculador/noturno.py:57–67`, `app/ponto/tests/test_o280_bateria_da_lei.py:1802–1821`.

**6. V3-NOTURNO-RECORTE-LONGO.** Vivo. Plantão 24h, 00:00–00:00, prorrogação ligada, sem pausa: regra 1.440 min relógio; função atual 1.560. Acima de 26h retorna zero, limite também observado pelo pareador. Motor novo une as janelas; B14 específico, com pausa de 60 min, espera 1.380. Bateria O280 A7/A7b cobre fronteira de 26h. Medida 19/12: zero pares acima de 26h, cobertura parcial; duplicação de 24h [nao medido]. Aval de 06/11 liberava o item após medida, mas saiu da grade em 11/12. Uma volta proposta, confirmar `!` para retomar. `app/ponto/motor_calculo_v2.py:82–118`, `app/ponto/calculador/noturno.py:24–55`, `app/ponto/tests/test_v3_noturno_dos_julgados.py:100`, `app/ponto/tests/test_o280_bateria_da_lei.py:2432–2446`, `app/docs/BACKLOG.md:1142,2337,2585`, `app/docs/PROMPTS.md:1921`.

**7. V3-P5-PRORROGACAO-POR-INTERVALO.** Pousado em 01/11, `16c27de8`, impacto medido zero. Turno 22:00–07:00, pausa 05:30–06:30, prorrogação: antes 540 min noturnos de relógio, regra e resultado atual 480. Novo motor também desconta a pausa dentro da janela. Bateria F7f/F7g cobre pausa atravessando 05:00; teste P5 específico exercita a parte menor que o todo. Zero voltas. `app/docs/RELATO-ARQUIVO.md:54915–54922`, `app/ponto/motor_calculo_v2.py:141–195`, `app/ponto/calculador/noturno.py:143–160`, `app/ponto/tests/test_o280_bateria_da_lei.py:1970–2015`, `app/ponto/tests/test_v3_parei_p5_parte_menor_que_todo.py:67–83`.

**8. V3-LAVRAR-ATRASO-CREDITO.** Vivo na testemunha lateral. 12x36 07:00–19:00, batidas 07:30–19:00, abono parcial sem período de 30 min. Regra zero atraso; mensal e DiaPago motor zero; DiaPago oráculo 30. Novo motor abate crédito, bateria B09. [nao medido] em produção. Fecha a entrada independente, mantendo o caso da troca O280. Corte de 29/12 proíbe alterar a lavra lateral neste bloco. Zero voltas independentes. `app/ponto/services/dia_pago.py:278–285,339–345`, `app/ponto/tests/test_abono_parcial_abate_a_ponta.py:235–248`, `app/ponto/calculador/pontualidade.py:150–151`, `app/ponto/tests/test_o280_bateria_da_lei.py:6881–6886`, `app/docs/CORTES.md:3931`.

**9. DEGRAU-HE-100-CADASTRO.** Aberto. Hoje, 150 min de HE ordinária dão 120 a 50% e 30 a 100%, nos dois motores. A convenção aplicável ainda precisa determinar o degrau cadastrado. Bateria 119/120/121 verifica a soma. Dano [nao medido]. L-006 exige cadastro com leitor e UI. Corte de 31/12 mantém 120 na O280 e reserva cadastro, tela e migration à linha própria. Duas voltas propostas, `!` motor e migration; cruzamento `calculador/periodo.py` e `regras.py`. `app/docs/LEIS.md:64`, `app/docs/BACKLOG.md:1056`, `app/docs/CORTES.md:4992`, `app/ponto/motor_calculo_v2.py:3905–3906`, `app/ponto/calculador/periodo.py:164–170,376–387`, `app/ponto/tests/test_o280_bateria_da_lei.py:4058–4081`.

**10. [nome]-NOTURNO-DIA-CIVIL.**
- (1) Emissor absorvido pela E1. A medida de 29/10 encontrou 1.342 perguntas D+1 até 26/10 e constatou cessação naquele levantamento. Hoje a abertura exige dia do turno julgado. Incidência posterior [nao verificado]. Bateria O280 específica [nao verificado]. Corte DIA-FECHA-PELO-CADASTRO de 29/12 congela a cobrança na virada até nova palavra. Zero voltas. `app/docs/RELATO-ARQUIVO.md:49104`, `app/docs/BACKLOG.md:2327`, `app/chamados/models.py:3449–3464,3532–3581`, `app/docs/CORTES.md:3688–3701`.
- (2) Batidas plantadas: 19, sendo 11 caudas legítimas e oito candidatas à conferência. Col960, 12x36 18:30–06:30, pergunta 38542, batida 116594 em folga. Dano em minutos [nao medido]; nenhum dos motores corrige a procedência da marca. Lista ao DP/admin pela porta de retratação existente. Zero voltas. `app/docs/BACKLOG.md:1236`, `app/docs/RELATO-ARQUIVO.md:49104`, `app/ponto/management/commands/vigia_plantio_overnight.py:19–99`, `app/ponto/urls.py:67`.

**11. O277.**
- (1) Intermitente já corrigido, pouso 18/11. Feriado nacional, 07:00–19:00: 720 min trabalhados, zero dobra. Novo motor também injeta calendário vazio. Bateria específica O280 para dobra intermitente [nao verificado]; teste próprio existente. Zero voltas. `app/docs/BACKLOG.md:2565`, `app/ponto/motor_calculo_v2.py:1087–1098,4071–4076`, `app/ponto/calculador/cadastro.py:82–85`, `app/ponto/tests/test_s6_intermitente_feriado.py:1–35`.
- (2) SDF continua aberto. Em SDF semanal, 07:00–11:00 de feriado, trabalho elegível sem suprimido: corte manda 240 trabalhados e zero dobra; pelo ramo atual de dobra, 240 HE100 (caso deduzido do código). O cadastro SDF pousado em 31/12 resolve a pausa, ainda sem leitor da dobra no motor velho ou novo. Bateria específica [nao verificado]. A medida antiga de 35,64 h/3 pessoas na comp 10 precisa ser refeita. O275 retida; corte de 20/11 manda registrar e construir somente com aval próprio, censo e após F5/CADEIA/FERIADO. Uma volta proposta, `!` motor/cadastro. **Autoriza liberar a fatia SDF da O277 depois de resolver a O275 e medir o universo, sim ou não?** `app/docs/CORTES.md:978`, `app/docs/BACKLOG.md:1780,1782,2980`, `app/ponto/motor_calculo_v2.py:3830–3853,4188–4189`, `app/ponto/calculador/cadastro.py:82–89`, `app/ponto/calculador/intrajornada.py:40–42`.
- (3) Leitores e cartão: F3 ainda registra dois leitores com literal 12x36. O cartão já lê os eventos da Folha, mas a promessa de dobra acompanha a autoridade incorreta para SDF. Mesma fatia, sem juiz novo nem ampliação do frozenset. `app/core/juizes.py:511–514`, `app/folha/export.py:500`, `app/core/regua_cct.py:506`, `app/relatorios/cartao_pela_celula.py:77–95`, `app/docs/BACKLOG.md:1782`.

**12. TETO-PAUSA-POR-DURACAO.** Pousado `d45c06645`, fechado 23/12. Comp 12: nove pessoas, 56 dias, 2.267→813 min; dois dias ao DP. Comp 11: lista revista de 14 pessoas. Caso 08:00–17:00, pausa por duração 60, marcas 08:20/12:00/12:30/16:40: 470 trabalhados, previsto líquido 480, teto 10, atraso/antecipada 5+5. Hoje os dois motores aplicam o teto. Bateria B14/B20. Corte inicial de 22/12 e emenda posterior regravaram a 11. Zero voltas novas. `app/docs/BACKLOG.md:2976`, `app/docs/CORTES.md:1247–1258,1524`, `app/ponto/motor_calculo_v2.py:1395–1429`, `app/ponto/calculador/pontualidade.py:140–148`, `app/ponto/tests/test_o280_bateria_da_lei.py:6912–6917`.

## Sondas de produção propostas, somente leitura

Repetir para `(mes,ano) in [(11,2026),(12,2026),(1,2027)]`. Contar pessoas distintas, pares `(colaborador_id,data)` distintos e soma dos minutos afetados. Janeiro será parcial. Ausências de resposta ficam em cobertura própria. Conferir o filtro causal em toda a competência e na anterior, conforme `CLAUDE.md:264–271`.

**Base comum:** `D(v)=DiaPago.objects.filter(mes=m,ano=a,tipo='dia',versao=v)`. Chave `(colaborador_id,data)`. Para conta viva, iterar `universo_da_competencia(m,a)`; `i,f=janela_fechamento(m,a,c.empresa)`; `A=autoridade_do_periodo(c,i,f,competencia=(a,m))`; `R=A.resultado`; agrupar períodos por `R.dia_da_jornada[id(p)]`, dentro de `i,f`. `app/ponto/models.py:320–345`, `app/ponto/services/fechamento.py:511–572`, `app/ponto/janelas.py:66–69`, `app/ponto/services/espelho.py:997–1026,1057–1080`.

| Item | Consulta ou comparação pela função real |
|---|---|
| 1 | `he_acima_do_teto_por_dia(R.periodos,i,f,dia_da_jornada=R.dia_da_jornada,previsto_do_dia=...,declarado_do_dia=...)`, usando `minutos_previstos_do_dia` e `intervalo_declarado_do_dia` com `A.celulas`. Filtrar 12x36 em dobra pelo vínculo do dia; somar `he_min-teto_he`. Conferir diferenças menores pelo `dobra_sem_o_suprimido` sem arredondamento. `app/folha/porta_export.py:321–378,591–598` |
| 2–3 | `DecisaoHE.objects.vigentes().filter(colaborador=c,data__range=(i,f),origem='sistema',estado='nao')`. Comparar `A` normal e nova leitura retirando apenas essas datas do mapa `_he_decisoes` em memória, preservando revogadas e admin. Somar diferença pela função `dobra_da_folga_feriado(particionar_ft(...)[1],R.dia_da_jornada)` por dia. Falha transitória histórica da O214 [nao verificado]. `app/ponto/models.py:1354–1404`, `app/ponto/motor_calculo_v2.py:1655–1676`, `app/ponto/calculador/regras.py:418–482`, `app/ponto/services/dia_pago.py:126–144` |
| 4 | `LogAuditoria.objects.filter(acao='recalculo_barrado_guarda',descricao__startswith=f'{m:02d}/{a} ').values_list('valor_depois',flat=True)`. Contar chamadas e união de `colaboradores`; lista de cada registro limitada a 200. Origem específica na tela, dias e minutos [nao verificado]; a guarda atual contém somente 09/2026. `app/core/models.py:349–370`, `app/ponto/services/fechamento.py:39–54,70–74,1597–1609` |
| 5 | `D('motor').filter(horas_extras_100_feriado__gt=0,horas_noturnas__gt=0,horas_extras_100_noturna=0)`. Conferir dobra integral sem suprimido; minutos devidos `60*horas_noturnas/fator` conforme régua do dia. Demais casos pela dobra real. `app/ponto/models.py:331–345,379`, `app/core/regua_cct.py:470–495` |
| 6 | Nos pares fechados, comparar `minutos_noturnos(e,s,True)` com `minutos_noturnos_dos_intervalos(e,s,((e,s),),True)` quando a régua do dia tem prorrogação. Somar diferenças positivas; pares acima de 26h e turnos sem fechamento em separado. `app/ponto/motor_calculo_v2.py:82–118,141–195` |
| 7 | Nos mesmos pares, comparar `minutos_noturnos_dos_intervalos(e,s,p.intervalos_do_motor,True)` com a soma de `minutos_noturnos` dos intervalos recortados. Delta positivo mede a antiga perda de desconto. `app/ponto/motor_calculo_v2.py:121–195,255–257` |
| 8 | Cruzar `D('motor')` e `D('oraculo')` pela chave; filtrar `motor.detalhe.get('credito_parcial_min',0)>0` e atraso oráculo maior. Somar `60*(oraculo.horas_atraso-motor.horas_atraso)`, confrontando com o crédito. `app/ponto/models.py:320–340,383`, `app/ponto/services/dia_pago.py:278–285` |
| 9 | Por dia da base comum, somar `p.minutos_extra_50+p.minutos_extra_100-p.minutos_extra_100_feriado`, excluindo `p.folga_trabalhada`. Estratificar até/acima de 120, por régua e decisão `DecisaoHE`. Conta minutos expostos; diferença devida depende do cadastro futuro. `app/ponto/motor_calculo_v2.py:3620–3621,3905–3906`, `app/ponto/models.py:1357–1404` |
| 10 | `PerguntaDisputa.objects.filter(conversa=False,celula__trabalha=False,tipo_resposta='hora',data_evento__isnull=False)`; conferir turno anterior e dia julgado. `Batida.objects.filter(pergunta_origem__in=qs,pergunta_origem__validada_em__isnull=False,aprovada=True,retratada_em__isnull=True)`. Conferir com os dois leitores de `vigia_plantio_overnight`, agrupar por `competencia_do_fato`. Minutos de dano exigem julgamento das jornadas completas. `app/chamados/models.py:3037–3077`, `app/escala/models.py:1978–1997`, `app/ponto/models.py:27–46,68–72`, `app/ponto/services/fechamento.py:2015–2022` |
| 11 | `D('motor').filter(horas_extras_100_feriado__gt=0)`; cruzar `vinculo_do_dia` e `feriados_do_colab`, ciclo intermitente ou `ec.intervalo_pago_na_parcela_sdf_do_dia(d,celulas=A.celulas)`. Somar `60*horas_extras_100_feriado`. Conferir mês entregue por `ExportacaoDominio.objects.filter(mes=m,ano=a,invalidada_em__isnull=True)` e `agregar_export_dominio(conteudo.splitlines())`. TXT não contém dia; marca SDF histórica [nao verificado]. `app/escala/models.py:1511–1522`, `app/folha/models.py:106–127`, `app/folha/export.py:371–381` |
| 12 | Duas passadas da base comum, atual e com `_pausa_duracao_para_teto` retornando zero apenas em memória. Filtrar `p.pausa_duracao_teto_min>0`; comparar atraso após crédito parcial e saída antecipada por dia. Confrontar saldo com `D('motor')`. `app/ponto/motor_calculo_v2.py:1164–1218,1395–1429`, `app/ponto/services/fechamento.py:1280–1287` |

## Cruzamentos e parada

O280 tem as fatias 8 e 10 guardadas; a 9 não abriu. Os cruzamentos relevantes são `app/ponto/calculador/`, `app/ponto/services/fechamento.py`, `app/ponto/services/dia_pago.py` e a bateria O280. A lavra lateral e o motor pagador estão protegidos pelo corte de 29/12. `app/docs/CORTES.md:3931,4982–5006`, `app/docs/BACKLOG.md:1785`.

Nos demais grupos guardados citados pelo pedido, cruzamento direto adicional [nao verificado]. A troca de posto consta como pousada em 31/12. `app/docs/BACKLOG.md:897,2434,3126,3135`.

## Fecho

| Linha do BACKLOG | Item | Saída | Motivo | Onde |
|---|---|---|---|---|
| BO-TRI-R3-8 | FD6 | FATIA DE FERIADO-12X36-PASSADA-POR-DIA | Dobra excede teto; exige ! próprio | app/docs/BACKLOG.md:3001 |
| BO-TRI-R2-1 | Recusa vigente | FATIA DE FERIADO-L097-MOTOR | Sistema recusa feriado elegível indevidamente | app/ponto/motor_calculo_v2.py:1735 |
| BO-TRI-R2-2 | O214 | FATIA DE O214 | Mesma origem da perda de HE100 | app/ponto/portas/he.py:418 |
| BO-TRI-R4-3 | Resposta | FATIA DE O24 | Veto aparece como sucesso | app/ponto/views.py:1282 |
| V3-MOTOR-FERIADO | HE100 noturna | JA FAZ | Cura pousada | app/docs/BACKLOG.md:2337 |
| V3-NOTURNO | Recorte longo | ESPERA ! | Reabrir após medir duplicação | app/docs/BACKLOG.md:1142,2585 |
| V3-P5 | Intervalo | JA FAZ | Cura pousada, janela comum | app/docs/RELATO-ARQUIVO.md:54915 |
| V3-LAVRAR | Crédito | FECHAR | Pagador correto; caso reservado à O280 | app/docs/CORTES.md:3931 |
| DEGRAU-HE-100 | Cadastro | ESPERA ! | Cadastro e migration próprios | app/docs/CORTES.md:4992 |
| NOTURNO-DIA-CIVIL | 1. Emissão | JA FAZ | Emissor usa dia julgado | app/chamados/models.py:3449 |
| NOTURNO-DIA-CIVIL | 2. Batidas | LISTA AO DP | Conferência e retratação pela tela | app/docs/BACKLOG.md:1236 |
| O277 | 1. Intermitente | JA FAZ | Calendário vazio respeitado | app/docs/BACKLOG.md:2565 |
| O277 | 2. SDF | ESPERA PALAVRA | Depende do aval próprio da O275 | app/docs/CORTES.md:978 |
| O277 | 3. Leitores | FATIA DE O277 | Mesma autoridade de dobra e cartão | app/core/juizes.py:513 |
| TETO-PAUSA | Pontualidade | JA FAZ | Cura já pousada | app/docs/BACKLOG.md:2976 |

**Nenhum pedido de construtor abre nesta entrada.** As fatias de feriado devem seguir com suas donas, sem duplicar a cura da L097. As medidas pendentes e os tetos ainda não autorizados impedem uma abertura independente. `CLAUDE.md:255–283`.

## 01/01 08:47 · sessao 7fc5e2f73b37 · - · - · origem=Ronald (tmux)

- **FD6 — FATIA DE FERIADO-12X36-PASSADA-POR-DIA**, exige `!`. Permanece o erro de 120 contra 100 minutos. A bateria declara a falha esperada e mede o comportamento atual. `app/ponto/tests/test_o280_bateria_da_lei.py:6408–6434`, `app/ponto/motor_calculo_v2.py:3300–3304`, `app/docs/BACKLOG.md:3001`. Motor novo ainda sem resposta autônoma para HE de feriado, `app/ponto/calculador/noturno.py:57–66`.
- **L097/O214 — FATIA DE FERIADO-L097-MOTOR/O214**, exige `!`. Recusa automática vigente ainda bloqueia 240 minutos elegíveis, e a porta automática grava sem recalcular. O motor novo repete o predicado. `app/ponto/motor_calculo_v2.py:1669–1676,1735–1750`, `app/ponto/portas/he.py:418–421`, `app/ponto/calculador/dia_e_pares.py:90–92`, `app/ponto/calculador/pausa_janela.py:72–74`. A lei distingue recusa administrativa e revogação automática, `app/docs/RELATO.md:17779,17785`. Incidência atual [nao medido].
- **O277 intermitente — JA FAZ**, cura no ar desde 18/11. Feriado nacional 07–19 conserva 720 minutos trabalhados, zero dobra. `app/docs/BACKLOG.md:2565`, `app/ponto/tests/test_s6_intermitente_feriado.py:1–35`, `app/ponto/motor_calculo_v2.py:1087–1098,4071–4076`. Novo motor também injeta feriados vazios, `app/ponto/calculador/cadastro.py:82–85`.
- **O277 SDF — ESPERA PALAVRA**. O275 retida em pergunta de lei, `app/docs/BACKLOG.md:1780`, `app/docs/CORTES.md:978`. O cadastro SDF de 31/12 resolve intrajornada, ainda sem leitor para dobra, `app/docs/BACKLOG.md:2980`, `app/ponto/calculador/intrajornada.py:40–42`, `app/ponto/motor_calculo_v2.py:4188–4189`. Libera O277 após resolver O275, com cadastro e sonda, sim ou não?
- **Sondas:** encaminhadas ao agente principal com assinaturas, campos, janela de competência, agrupamento por colab-dia e comparação somente em memória. O TXT permite total por matrícula/rubrica, e `DiaPago` permite estratificação diária. `app/folha/export.py:371–380`, `app/ponto/models.py:323–338`. A causalidade histórica da recusa O214 e a marca SDF anterior ao cadastro permanecem [nao verificado].

O280, fatia 8, permanece guardada em 01/01, após esgotar suas voltas. `app/docs/RELATO.md:7,11–12`, `app/docs/CORTES.md:4983–5005`.

## 01/01 08:47 · sessao 7463583eaadc · - · - · origem=Ronald (tmux)

- **V3-MOTOR-FERIADO-HE100-NOTURNA — JA FAZ.** Cura de 07/11, `8ba232561`. Exemplo NPART 6x1, feriado, E21h/S00h, HE100 180 min, HE100 noturna 120 min, antes zero. Motor atual `motor_calculo_v2.py:2102-2124`, fechamento `:1235-1258`, bateria `test_o280_bateria_da_lei.py:1802-1821,1845-1932`. Motor novo calcula o subconjunto quando recebe cotas, deixando feriado sem cota pendente (calculador/noturno.py:57-67,147-160). Medida 19/12 de 6/9/1 dias divergentes entre motor e oráculo em 10/11/12, cobertura parcial de 167/120/35 erros, sem provar regressão da cura (BACKLOG.md:2585).
- **V3-NOTURNO-RECORTE-LONGO — ESPERA !.** Motor atual ainda soma 1560 min no par 00h–00h, regra 1440, com prorrogação. Acima de 26h retorna zero e o pareador deve deixar aberto (`motor_calculo_v2.py:82-118`, bateria `:2432-2446`). Motor novo une janelas e deduz pausas (`calculador/noturno.py:24-35,47-55`), B14 do `test_v3_noturno_dos_julgados.py:100` prova 1380 min com pausa de 60. Medida de 19/12 acima de 26h = zero, cobertura parcial, incidência da duplicação [nao verificado]. Aval histórico exige medir antes da cura (PROMPTS.md:1921-1922, BACKLOG.md:2337). Literal específico de espera em CORTES [nao verificado].
- **V3-P5-PRORROGACAO-POR-INTERVALO — JA FAZ.** Pouso `16c27de8` em 01/11, impacto zero (RELATO-ARQUIVO.md:54915-54922). Turno 22h–07h, pausa 05:30–06:30, prorrogação, hora60, antes 540 min, regra e atual 480 (`motor_calculo_v2.py:141-195,1100-1121`). Novo B01 de `test_v3_noturno_dos_julgados.py:86`, bateria O280 F4d `:4520-4536` e F7f/g `:1970-2015`.
- **V3-LAVRAR-ATRASO-CREDITO — FECHAR entrada independente, caso da O280.** Cadastro 12x36 07h–19h, batidas 07:30–19h, declaração paga sem período de 30 min. FM e motor lavrado zero, oráculo lateral 30 (`test_abono_parcial_abate_a_ponta.py:235-248`). Erro permanece em `dia_pago.py:278-285,339-345`, porém o motor novo desconta o crédito (`calculador/pontualidade.py:150-151`, bateria B09 `:6881-6886`). Incidência [nao medido], pagamento errado [nao verificado]. O280 tem corte proibindo modificar a lavra lateral antes da troca (CORTES.md:3931).

## 01/01 08:47 · sessao cae3e8c66e5b · - · - · origem=Ronald (tmux)

- **DEGRAU-HE-100-CADASTRO — ESPERA !.** Continua em fila própria. O motor atual e o novo repartem, por exemplo, 150 minutos ordinários de HE em 120 a 50% e 30 a 100%. A convenção permanece autorizada até existir cadastro próprio. A bateria confirma a soma, sem certificar o degrau. Impacto [nao medido]. Cruzamento com O280 em `calculador/periodo.py` e `regras.py`; cadastro requer tela e migration. `app/docs/BACKLOG.md:1056`, `app/docs/CORTES.md:4992`, `app/ponto/motor_calculo_v2.py:3905`, `app/ponto/calculador/periodo.py:376`, `app/ponto/tests/test_o280_bateria_da_lei.py:4058`.
- **NOTURNO-DIA-CIVIL — LISTA AO DP/admin.** Emissão absorvida pela E1. A medição de 29/10 encontrou 1.342 perguntas e confirmou cessação da classe. Das 19 batidas plantadas, 11 eram caudas legítimas e oito candidatas à conferência individual. Minutos [nao medido]. A pergunta datada atual passa pelo juiz do turno e pela célula correspondente. O corte de 29/12 congela a cobrança na virada até nova palavra. `app/docs/RELATO-ARQUIVO.md:49104`, `app/docs/BACKLOG.md:2327`, `app/chamados/models.py:3449`, `app/chamados/models.py:3532`, `app/docs/CORTES.md:3688`.
- **TETO-PAUSA-POR-DURACAO — JA FAZ.** Cura pousada em `d45c06645`. Comp 12, nove pessoas, 56 dias recalculados, 2.267→813 minutos. Dois dias encaminhados ao DP. A comp 11 teve 14 pessoas na lista revisada. Hoje ambos os motores descontam a duração elegível do previsto antes do teto. Bateria B14/B20 testa o caso de 08:00–17:00, pausa cadastrada de 60 min, batidas 08:20/12:00/12:30/16:40, 470 minutos reais, teto de dez minutos e desconto de 5+5. `app/docs/BACKLOG.md:2976`, `app/docs/CORTES.md:1247`, `app/ponto/motor_calculo_v2.py:1164`, `app/ponto/motor_calculo_v2.py:1420`, `app/ponto/calculador/pontualidade.py:140`, `app/ponto/tests/test_o280_bateria_da_lei.py:6912`.

Consultas de leitura e referências dos modelos encaminhadas ao agente principal. Nenhuma execução em produção.

## 01/01 08:39 · sessao 218532f031c2 · ENTRADA-LOTE19-0101 · leitura · origem=Code

RESUMO: achado | proximo: nenhuma | onde: app/ponto/portas/regen_exportada.py:318

**ENTRADA-LOTE19-0101 — 01/01/2027**

O `x_1_linhas.md` está ausente na cópia. Usei o anexo fornecido. A confirmação independente do hash e do estado em produção fica [nao verificado].

**Regra aplicada:** menos de 10 colaboradores, sem dinheiro errado exportado, segue para saída existente. Juiz em obra vira fatia da dona. Motor v2, escala, vínculo e gravado exportado exigem `!` — CLAUDE.md:193-196,255-283; app/docs/CORTES.md:1042,1205.

### Conferência das 11 linhas

**1. REVERSAO-ANTES-DA-TRAVA-FICA.** Vivo. Os dois comandos ainda escrevem a reversão antes da releitura sob trava, que pode abortar. app/chamados/management/commands/bug_par_103.py:103-113; app/chamados/management/commands/estoque_l130_instante_sem_texto.py:65-111.

- 17/11: nenhum órfão efetivamente contado [nao medido]. Sonda: cruzar os JSON de reversão com `LogAuditoria.objects.filter(modelo='PerguntaDisputa',acao__in=['bug_par_103_devolvida','l130_instante_sem_texto_devolvida'],objeto_id__in=pks,criado_em__gte=quando)`. Contar colaborador e `data_evento` pela PerguntaDisputa. Falta identificador inequívoco da execução. Teto zero. Corte literal de espera [nao verificado]. app/docs/BACKLOG.md:1073; app/core/models.py:349.

**2. PORTAO-DE-FATURAMENTO.** A retenção e o detalhamento leem `motivos_retencao_celula`. A porta `editar_dia` existe, mas usa os marcos do vínculo da data. A tela de feriado permite mudar trabalho/folga. app/folha/export.py:1574; app/folha/fora_da_folha.py:121; app/ponto/portas/celula.py:696; app/ponto/views.py:3741.

- 29/10: um colaborador, um dia. A pergunta de ordem foi respondida pela saída de ausência parcial, quando correspondente ao fato. O DP dispõe de edição do período. As duas obras associadas foram fechadas em 11/12. Teto zero; nova exceção de escala exigiria `!`. app/docs/RELATO-ARQUIVO.md:49100; app/docs/BACKLOG.md:838,1233,1722; app/ponto/views.py:2894; app/docs/CORTES.md:823,858.
- Sonda: `CelulaDia.objects.filter(data__range=(ini,fim),veredito='furo')`, cruzada com `motivos_retencao_celula(...,com_dias=True)` e `ausencia_cobre(colab,data,para='cobranca')`. A autorização real de turno precisa de confirmação administrativa [nao verificado]. app/folha/export.py:1427; app/ponto/turnos.py:2807.

**3. BO-INSS.** Pousada em 25/10. Os dois leitores usam `grade_da_celula`, que transporta `cobertura_parcial` da ata lavrada pelo cartório. Uma autoridade. app/ponto/management/commands/supra_juiz.py:126,188; app/ponto/management/commands/emitir_furo_retroativo.py:69,104; app/escala/services/leitor_celula.py:565-593; app/ponto/services/cartorio.py:808.

- 25/10: dois dos nove dias convergiram, seis sem causa medida. Resíduo atual [nao medido]. Sonda pelas mesmas chamadas de `classificar_dia`, em `CelulaDia` da competência com cobertura aprovada, comparando a ata e os códigos emitidos. Teto zero. app/docs/BACKLOG.md:1260; app/ponto/management/commands/supra_juiz.py:190.

**4. VEREDITO-VELHO-APOS-REGEN.** Fechada. A impressão inclui DNA e marcos. A lavra idempotente preserva a data do veredito. app/ponto/services/cartorio.py:518,1657-1685; app/ponto/portas/celula.py:1936-1956.

- 30/09: contador inicial de 109 células invalidado pela conferência posterior: 207 carimbos antigos, 168 com marcos iguais, 39 diferentes com impressão divergente. Sonda residual: `CelulaDia.objects.filter(data__lt=hoje,veredito_em__lt=F('regenerada_em'))`, cruzar geometria e impressão pela chamada real do cartório em DRY. Teto zero. app/docs/BACKLOG.md:1318; app/docs/RELATO-ARQUIVO.md:19733; app/ponto/management/commands/processar_cartorio.py:49.

**5. O238.**
- (1) O carimbo continua significando escrita. Os leitores de frescor fazem essa pergunta. As duas listas de exclusão do hash continuam iguais. O219 já pousou. 10/10: 123/125 carimbos, quatro competências, um falso negativo na 09. Consumidor atual que confunda carimbo com número [nao verificado]. Sonda: `FechamentoMensal.objects.filter(colaborador__empresa_id=emp,mes=m,ano=a)`, comparar `foto(emp,m,a)`, `hash_do_gravado(colab,m,a)` e carimbos entre duas leituras. Teto zero. app/ponto/services/fechamento.py:2118; app/folha/retrato_folha.py:1706; app/ponto/management/commands/carimbo_gravado.py:29,55; app/ponto/portas/regen_exportada.py:37,56; app/docs/BACKLOG.md:1388,1396.
- Corte PREVISTO-DOIS-INVALIDADORES-1812-2316 autorizou somente os dois invalidadores. Os casos de corrida e aprovação/reabertura ficaram registrados até caso real medido. app/docs/CORTES.md:1094.
- (2) Defeito vivo: a trilha `regen_em_exportada` declara FechamentoMensal e grava ID do colaborador. O ato irmão usa `mensal.pk`. 10/10: sete registros, sem dinheiro errado provado. Sonda: `LogAuditoria.objects.filter(acao='regen_em_exportada',modelo='FechamentoMensal')`; cruzar `objeto_id` e competência da descrição com `FechamentoMensal.objects.get(colaborador_id=...,mes=...,ano=...)`; contar PKs divergentes, pessoas e datas descritas. Teto zero pela entrada. app/ponto/portas/regen_exportada.py:179,318-329; app/docs/BACKLOG.md:1396.

**6. O108.** Os três reparos estão incorporados à autoridade comum. Admin, app e PDF chamam `espelho_do_colab`. app/ponto/views.py:165; app/api/views.py:1347; app/relatorios/pdf_espelho.py:240; app/ponto/services/espelho.py:1335.
- (1) Previsto: `previstas_do_periodo` alimenta `datas_previstas_trabalho`. app/ponto/services/espelho.py:1154,1202.
- (2) Vínculo: carrega vínculos do período, seleciona por data e apura por fatia. app/ponto/services/espelho.py:1140-1152,1257.
- (3) Ausências: usa efeitos, justificadas e suprimidos. app/ponto/services/espelho.py:1155-1157,1201,1220.
- 01/10: DIFF D, 340 colaboradores com furo alterado, 160 com abono, 862 comparados, zero alteração de dinheiro. De 570 vínculos examinados, 87 múltiplos e 10 ativos fora da janela. Teto zero nos três. A espera do antigo `!` não impede reconhecer a implementação presente. app/docs/BACKLOG.md:1442.

**7. PREVISTO-EM-DUAS-[nome].**
- Principal: ainda há dois caminhos. O teto consulta `minutos_previstos_do_dia`. O DiaPago recebe o previsto da grade, que prefere a ata. A grade calcula por marcos e, no intermitente, usa realizado. 01/10: col221, 660 contra 139 minutos. Causa atual [nao verificado]. app/ponto/motor_calculo_v2.py:1236,1497; app/escala/services/leitor_celula.py:535-558; app/ponto/services/dia_pago.py:386; app/escala/utils.py:1794,2257; app/docs/BACKLOG.md:1475.
- Sonda: `universo_da_competencia(m,a)` e `janela_fechamento`; confrontar `minutos_previstos_do_dia(c,d)`, `por_dia_da_grade(grade_da_celula(c,ini,fim))[1].get(d,0)` e `DiaPago.objects.filter(colaborador=c,mes=m,ano=a,tipo=DiaPago.TIPO_DIA,versao='motor',data=d)`. Separar SUPRIME, intermitentes, dias em curso e falta de lavra. Contar pessoas, dias e minutos divergentes. app/ponto/services/fechamento.py:511; app/ponto/services/dia_pago.py:386-420.
- Dona: O280, que consome o mesmo juiz em `app/ponto/calculador/alimentacao.py:642`. Teto proposto: uma leitura e uma volta de bateria, condicionada à medida. Próximo bloco depende da palavra do Ronald; alteração do v2 exige `!`. **Autoriza incluir o caso na próxima fatia da O280?** app/docs/CORTES.md:4982-5011; app/docs/LEIS.md:75.
- Irmão `somente_leitura`: já faz. `recalcular_fechamento_mes(m,a,somente_leitura=True,lavrar_dias_pagos=False,calcular_devido=True,retornar_objeto=True)` mede inclusive competência guardada sem escrita. Teto zero. app/ponto/services/fechamento.py:663-679,755-773.

**8. JANELA-DA-AUTORIDADE-PERDE-O-DIA-20.** Fechada. Espelho e fechamento usam a mesma janela ampliada somente para buscar batidas. 02/10: último dia aberto 92→13; total 420→330; delta financeiro zero. app/ponto/janelas.py:9-18; app/ponto/services/espelho.py:1107; app/ponto/services/fechamento.py:884; app/docs/BACKLOG.md:1490.
- Resíduo: a porta do export ainda passa `fim+1` e depois recorta os dias. Dano [nao medido]. Sonda: comparar `dias_fora_do_dia_pago(c,m,a,ini,fim)` com a autoridade chamada usando `fim` exato, confrontando `DiaPago` da competência pela função `pago_do_dia`. Teto zero até prova. app/folha/porta_export.py:26,77,102-127.

**9. O171.** Arquivada como feita em 18/12. A lavra de ata/veredito agora emite evento e solicita recálculo. 04/10: col369, três dias, +189 minutos na ata, mensal permaneceu 2310. Atual [nao verificado]. Sonda: `FechamentoMensal.objects.filter(mes=10,ano=2026)` comparado à leitura devida descrita no item 7. Teto zero; divergência entregue vai ao DP. app/ponto/portas/celula.py:1784-1803; app/ponto/services/fechamento.py:2394-2420; app/docs/BACKLOG.md:1645; app/docs/CORTES.md:1091.

**10. BUG-DIA-SEM-SAIDA.**
- (1) LIMBO protegido enquanto filho permanece no defeito. 22/10: 56 pais reparados, zero de 608 exportados. Saldo de 25 sem pai encaminhado à fila; F3 registra 24 sem pai na lista posteriormente, sem prova de identidade entre populações. app/chamados/services/limbo_folgas.py:215-249; app/docs/BACKLOG.md:1716,2102.
- (2) Calendário e oferta da porta leem o mesmo predicado de Resolver dia. 22/10: vigia pendente 381→573 na sombra. app/colaboradores/services/calendario.py:93-111,332-371; app/templates/colaboradores/partials/_calendario_grade.html:159; app/docs/BACKLOG.md:1716.
- (3) Três ausências aguardando decisão, 14 dias, em 22/10. Há balde próprio para o DP. Resíduo [nao medido]: `vigia_fio.censo_alcance(agora=agora,competencia=(m,a),limite=1000000)` cruzado com `dias_que_seguram(emp,m,a,hoje=hoje)`, retidos de 1–3 dias, motivos `espelho_furo`/`espelho_indefinida`. Teto zero. app/chamados/services/vigia_fio.py:252-270,524-705; app/docs/BACKLOG.md:1716.

**11. BUG-RETRATO-VELHO-NA-TELA.**
- (a) Feito: 22/10, 612 linhas e zero divergências. Escritor canônico segue consumindo a classificação da folha. app/folha/management/commands/lavrar_retrato_folha.py:156-191; app/folha/retrato_folha.py:1436; app/docs/BACKLOG.md:1717.
- (b) Feito: frescor é lido pela tela. Na gestão atual aparece na hora e no título. app/folha/views_gestao.py:321-341; app/templates/folha/_gestao_barra.html:6; app/folha/retrato_folha.py:1663.
- (c) Absorvido por RETRATO-POR-EVENTO, registrado no ar em 31/12. Corte de 30/12 reabriu a obra, substituindo a espera do 20/20. A emenda autorizou refazer somente linhas afetadas e deixou fatos sem registro para a manhã. Teto cumprido segundo o registro. app/docs/CORTES.md:4308-4325,4357,4557; app/docs/BACKLOG.md:2846; app/folha/management/commands/lavrar_retrato_folha.py:72-146.
- Sonda residual (a–c): `RetratoFolha.objects.filter(empresa=e,mes=m,ano=a)`, comparar `linhas` por colaborador com `montar_linhas` no mesmo instante. Contar pessoas/datas divergentes, separando fatos registrados, conta por refazer e fatos sem registro. app/folha/retrato_folha.py:1436.
- (d) Os três feriados com defeito da quarta lâmpada têm cura no cartório. Os dois legítimos seguem ao DP, inclusive o complemento HJ-012-U2, col239. 22/10: três de cinco estruturais, dois legítimos. Sonda: `CelulaDia.objects.filter(data=date(2026,10,12))`, `dia_sem_trabalho(cel)` e `motivos_retencao_celula(...,com_dias=True)`. app/ponto/services/cartorio.py:1726-1740; app/chamados/juizes.py:529; app/folha/export.py:1492; app/docs/BACKLOG.md:1717.
- (e) O relato arquivado registra col255, um dia BATIDA, e col673, zero divergências. O anexo não confirma essa medição posterior [nao verificado]. Sonda: `InsumosDoDono(c,ini,fim,hoje,agora=agora).dono(data)` para os dias retidos. Teto zero. app/docs/RELATO-ARQUIVO.md:51293; app/ponto/management/commands/e6_oraculo.py:195-213.

### Cruzamentos

- O280/motor novo: O108, PREVISTO, O171, JANELA, O238(1), BO-INSS e VEREDITO compartilham arquivos de `app/ponto/services/` citados acima. O280 guardada: app/docs/BACKLOG.md:1785.
- A data da lista da Folha compartilha `app/folha/retrato_folha.py:1663` com BUG-RETRATO e o leitor de frescor de O238(1).
- Coincidência adicional com alterações guardadas de PILULA, gaveta de ausência, HAIKU, PIRAMIDE, atos de gestão e troca de posto [nao verificado]. Nenhuma construção independente proposta.

### Fecho

| BACKLOG | Item | Saída | Motivo | Referência |
|---|---|---|---|---|
| REVERSAO | único | FECHAR | Risco no código, órfão real não demonstrado | app/chamados/management/commands/estoque_l130_instante_sem_texto.py:65 |
| PORTAO | único | LISTA AO DP | Caso singular com saída administrativa registrada | app/docs/RELATO-ARQUIVO.md:49100 |
| BO-INSS | único | JA FAZ | Leitores transportam cobertura lavrada | app/escala/services/leitor_celula.py:569 |
| VEREDITO-VELHO | único | FECHAR | Diagnóstico inicial refutado | app/docs/BACKLOG.md:1318 |
| O238 | 1 | FECHAR | Contador morto, listas de exclusão coincidem | app/ponto/management/commands/carimbo_gravado.py:29 |
| O238 | 2 | FECHAR | Sete trilhas, sem dinheiro errado demonstrado | app/ponto/portas/regen_exportada.py:318 |
| O108 | 1 | JA FAZ | Previsto integra autoridade comum | app/ponto/services/espelho.py:1202 |
| O108 | 2 | JA FAZ | Vínculos do período alimentam fatias | app/ponto/services/espelho.py:1257 |
| O108 | 3 | JA FAZ | Efeitos das ausências incorporados | app/ponto/services/espelho.py:1155 |
| PREVISTO | principal | ESPERA PALAVRA | Caso da O280, próximo bloco aguarda aval | app/docs/CORTES.md:4982 |
| PREVISTO | guarda | JA FAZ | Leitura devida sem escrita | app/ponto/services/fechamento.py:755 |
| JANELA | principal | JA FAZ | Limites de busca compartilhados | app/ponto/janelas.py:9 |
| JANELA | resíduo | FECHAR | Dano atual não medido | app/folha/porta_export.py:77 |
| O171 | único | JA FAZ | Lavra dispara recálculo | app/ponto/portas/celula.py:1803 |
| BUG-DIA | 1 | JA FAZ | LIMBO preserva filhos no defeito | app/chamados/services/limbo_folgas.py:215 |
| BUG-DIA | 2 | JA FAZ | Oferta usa predicado comum | app/colaboradores/services/calendario.py:332 |
| BUG-DIA | 3 | LISTA AO DP | Ausências aguardam decisão | app/chamados/services/vigia_fio.py:252 |
| BUG-RETRATO | a–b | JA FAZ | Lavratura e frescor presentes | app/folha/views_gestao.py:321 |
| BUG-RETRATO | c | JA FAZ | Absorvido por RETRATO-POR-EVENTO | app/docs/BACKLOG.md:2846 |
| BUG-RETRATO | d | JA FAZ | Cartório lê juiz de dia sem trabalho | app/ponto/services/cartorio.py:1726 |
| BUG-RETRATO | complemento | LISTA AO DP | Cobrança legítima registrada | app/docs/BACKLOG.md:1717 |
| BUG-RETRATO | e | LISTA AO DP | Conferir divergência pelo dono real | app/docs/RELATO-ARQUIVO.md:51293 |

**Nenhuma obra independente abre.** O próximo passo é a sonda do PREVISTO, para a dona O280, respeitando o corte vigente. CLAUDE.md:262-283; app/docs/CORTES.md:4982-5011.

## 01/01 08:37 · sessao 05498e442a9c · - · - · origem=Ronald (tmux)

- **REVERSAO-ANTES-DA-TRAVA-FICA — FECHAR.** Defeito ainda possível. Os arquivos são gravados antes da trava e da releitura que pode abortar: `app/chamados/management/commands/bug_par_103.py:103`, `estoque_l130_instante_sem_texto.py:65,73,97`. Órfãos efetivamente produzidos [nao medido]. Sonda compara os JSON de reversão com `LogAuditoria.filter(modelo='PerguntaDisputa', acao__in=('bug_par_103_devolvida','l130_instante_sem_texto_devolvida'), objeto_id__in=pks, criado_em__gte=quando)` e conta colaborador/dia via `PerguntaDisputa`. Falta identificador da execução para correspondência inequívoca. Os testes `test_f1nova_b2_leitores.py:322,386` simulam aborto e conferem apenas o banco. O aval foi registrado como fila em `app/docs/RELATO-ARQUIVO.md:45071`. Corte literal [nao verificado].
- **BO-INSS — JA FAZ.** Grade escreve pelo juiz `app/ponto/turnos.py:2807`, `app/escala/utils.py:1295,1315,1357`. Cartório lavra em `app/ponto/services/cartorio.py:808`; leitor transporta a ata em `app/escala/services/leitor_celula.py:569`. Os dois comandos leem `grade_da_celula`, respectivamente `supra_juiz.py:126,188` e `emitir_furo_retroativo.py:69,104`. Fechada 25/10, 2 de 9 convergiram, resíduo de 6 sem causa medida, `app/docs/BACKLOG.md:1260`. Lei L-089, AKITA 2.
- **VEREDITO-VELHO-APOS-REGEN — FECHAR.** Em 30/09, 207 carimbos anteriores à regeneração, 168 marcos iguais, 39 marcos diferentes com impressão divergente, zero diferentes com impressão igual (`app/docs/RELATO-ARQUIVO.md:19733`). Impressão inclui DNA em `app/ponto/services/cartorio.py:518`, gate em `:1657,1682`. Lavra idempotente conserva relógio em `app/ponto/portas/celula.py:1939,1955`; carimbo de insumos em `:2043`. Cartório 06:27 (`app/config/crons.py:697`), todas células passadas (`app/ponto/management/commands/processar_cartorio.py:49`). Sonda usa `CelulaDia.filter(data__lt=hoje,veredito_em__lt=F('regenerada_em'))`, verifica geometria e julgamento pela chamada real em modo DRY. Fila existente `app/escala/services/regeneracao.py:158` usa `cobranca_orfa:141`. Lei L-020.
- **O238(1) — FECHAR.** Contador histórico 123/125 em 10/10, sem prova de consumidor que hoje confunda toque com mudança numérica. `invalidar_previsto` carimba expressamente, exclui competências guardadas, trancadas ou holerite (`app/ponto/services/fechamento.py:2118,2048`). Leitores de frescor usam hora de escrita (`app/folha/retrato_folha.py:1706`, `app/folha/management/commands/lavrar_retrato_folha.py:65`). `carimbo_gravado.py:29,55` e `regen_exportada.py:37,56` mantêm exclusões idênticas. `lavrar_dias_pagos.py:68` conserva carimbos para outra pergunta, integridade da escrita. CORTES:1094 limitou o `!` de 18/12 aos dois invalidadores; restante fica sem construtor até caso real medido.
- **O238(2) — FECHAR pela entrada.** Divergência continua em `app/ponto/portas/regen_exportada.py:318` (`FechamentoMensal` + `colaborador.pk`), enquanto ato irmão correto usa `mensal.pk` em `:179`. Sete linhas medidas em 10/10 (`app/docs/BACKLOG.md:1396`), sem dinheiro errado provado. Sonda `LogAuditoria.objects.filter(acao='regen_em_exportada',modelo='FechamentoMensal')`, cruzar `objeto_id` como colaborador e competência da descrição com `FechamentoMensal.objects.get(colaborador_id=...,mes=...,ano=...)`; contar divergência de PK, colabs e intervalo descrito. Teto zero voltas agora, retificação histórica exige `!`. Critério de entrada `CLAUDE.md:262-270`.

Nenhuma obra independente abre neste grupo.

## 01/01 08:37 · sessao 285177e2d571 · - · - · origem=Ronald (tmux)

- **O171 — JA FAZ.** Arquivada como feita em 18/12 (BACKLOG.md:1645). A lavra de ata ou veredito agora dispara recálculo pelo evento (ponto/portas/celula.py:1784-1803). Fechamento gravado pela mesma porta (ponto/services/fechamento.py:2394-2420). Teto zero.
- **BUG-DIA-SEM-SAIDA (1) e (2) — JA FAZ.** A guarda protege o LIMBO com filhos ainda no defeito (chamados/services/limbo_folgas.py:215-249), e a oferta de Resolver dia lê status lavrado (colaboradores/services/calendario.py:93-111,1067).
- **(3) — LISTA AO DP.** Ausências aguardando decisão têm balde próprio (chamados/services/vigia_fio.py:252-270). Resíduo atual [nao medido]. Sonda `censo_alcance(agora=agora, competencia=(mes,ano), limite=1000000)` (vigia_fio.py:524-705).
- **BUG-RETRATO (a), (b), (c) — JA FAZ.** Cura por evento no ar em 31/12 (BACKLOG.md:2846), escritor único (folha/management/commands/lavrar_retrato_folha.py:72-146). Folha exibe hora e aviso no título (templates/folha/_gestao_barra.html:6-7).
- **(d) — JA FAZ / LISTA AO DP.** Cartório lê o juiz de dia sem trabalho (ponto/services/cartorio.py:1726-1740); casos legítimos permanecem no DP. `espelho_cobrado` identifica retenção, não atribui dono estrutural (folha/export.py:1492-1500).
- **(e) — LISTA AO DP / FECHAR.** Registro histórico aponta col255 BATIDA e col673 sem divergência (RELATO-ARQUIVO.md:51293). Sonda atual pelo juiz `InsumosDoDono.dono(data)` (ponto/management/commands/e6_oraculo.py:195-213).

Nenhuma obra independente demonstrada nesses três itens.

## 01/01 08:36 · sessao b4ad13f54a8a · - · - · origem=Ronald (tmux)

- **O108 (1, 2 e 3) — JA FAZ.** Admin, aplicativo e PDF chamam `espelho_do_colab` (`app/ponto/views.py:165`, `app/api/views.py:1347`, `app/relatorios/pdf_espelho.py:240-243`). Previsto, vínculos do período, faltias e efeitos de ausências entram pela autoridade comum (`app/ponto/services/espelho.py:1140-1157,1201-1202,1257`). DIFF histórico em 01/10: 340 colaboradores com furo alterado, 160 com abono, 862 comparados. Zero alteração de dinheiro (`app/docs/BACKLOG.md:1442`). Teto zero.

- **PREVISTO-EM-DUAS-[nome] — FATIA DE O280.** Teto consulta o juiz em `app/ponto/motor_calculo_v2.py:1236-1243,1497-1511`; grade prefere a ata em `app/escala/services/leitor_celula.py:535-558`; `DiaPago` lê essa grade em `app/ponto/services/dia_pago.py:386-420`. O motor novo também consome o juiz (`app/ponto/calculador/alimentacao.py:642`). A grade calcula pelos marcos antes de observar batidas (`app/escala/utils.py:1794-1813`), salvo intermitente (`:2257-2259`). O histórico de 660 contra 139 em 01/10 é de uma pessoa (`app/docs/BACKLOG.md:1475`), a causa atual permanece [nao verificado]. Sonda enviada ao coordenador. Teto proposto de uma leitura e uma volta de bateria, condicionada à medida. Alterações no v2 aguardam `!` (`CLAUDE.md:123`, `app/docs/CORTES.md:5009`). Leis L-024, L-093, L-095.

- **PREVISTO, guarda somente leitura — JA FAZ.** `app/ponto/services/fechamento.py:755-773,801-815` consulta exportadas e registra trilha exclusivamente quando grava. A medida devida usa `recalcular_fechamento_mes(mes,ano,somente_leitura=True,lavrar_dias_pagos=False,calcular_devido=True,retornar_objeto=True)` (`:678-679`). Teto zero.

- **JANELA-DA-AUTORIDADE — JA FAZ.** Espelho e folha usam `limites_das_batidas_da_apuracao`, ±1 dia somente na busca (`app/ponto/services/espelho.py:1107`, `app/ponto/services/fechamento.py:884`, `app/ponto/janelas.py:9-18`). Histórico de 02/10, último dia aberto 92→13 colaboradores, total 420→330, dinheiro delta zero (`app/docs/BACKLOG.md:1490`). Residual da testemunha `app/folha/porta_export.py:77` ainda passa `fim+1`, mas restringe a comparação em `:115-117`. Dano residual [nao medido]. Sonda enviada ao coordenador. Nenhuma obra independente até dano provado.

## 01/01 08:25 · sessao 9a3f5832043d · ENTRADA-LOTE18-0101 · leitura · origem=Code

RESUMO: achado | proximo: nenhuma obra independente; medir os resíduos e respeitar os cortes | onde: CLAUDE.md:255-283

Leitura da cópia concluída. Git, produção, logs e anexo x_3_feriado [nao verificado]. Os números abaixo são os históricos fornecidos.

**Regra de entrada.** Menos de 10 colaboradores, sem dinheiro errado exportado, leva à lista ou aviso. Só ESTRUTURA vira construção. Tocar motor, gravado exportado, escala ou vínculo exige `!`. Teto zero para entradas fechadas. `CLAUDE.md:193-196,255-283`, `app/docs/LEIS.md:124`, `app/docs/CORTES.md:1205`.

## 1. Guarda da competência 09 — BACKLOG:2751

Continua aberta, parcialmente absorvida. O censo de 28/11 encontrou A=11, B=5, C=56 sítios. Afetados atuais [nao medido]. A guarda continua condicionada à entrega e sua saída exige DIFF, reversão e Pauta DP dos 64. `app/ponto/services/fechamento.py:35-49,1956-1968`.

| Sítios do censo original | Situação na cópia |
|---|---|
| A01–07 | Mensal, frota, DiaPago delegado, restauração, botão, evento e comando protegidos pelo mensal. `app/ponto/services/fechamento.py:575-590,782-815,1124-1150,1754,2323`; `app/ponto/management/commands/recalcular_fechamento.py:194-224`. |
| A08–11 | Veredito velho, corte B e reclassificação exigem sombra; reclassificação ganhou veto antes do cadastro. `app/ponto/management/commands/celula_veredito_velho.py:59-70`, `aplicar_09_corte_b.py:187-192`, `diff_reclassificar_partido.py:233-259`. |
| B01–05 | Regeneração formal, geração TXT, registrar, invalidar e regerar TXT são portas previstas. `CLAUDE.md:472-486`, `app/folha/models.py:182-231`. |
| C01–06 | Detector, estoque, ratificar, restaurar, manter e lavrar par-relâmpago. K6 impede lavra entregue; revisão consulta guarda humana. `app/ponto/services/par_relampago_na_lista.py:121,225-260,327-347`. |
| C07–10 | Apurar furo tem autorização específica histórica; retratar exportada ganhou guarda; lavrar dias delega. `app/ponto/services/dia_pago.py:519-529,669-750`. |
| C11–17 | Aplicar HE intra, folga sumida, desvio O68b, plano B, dois DIFFs de janela HE e aplicar janela total. Este último ainda grava cadastro antes do recálculo. `app/ponto/management/commands/aplicar_janela_he_total.py:108-146`, `app/ponto/services/diff_frota.py:70-97`. |
| C18–24 | DIFF passivo S84 e col900 fazem mutações em rollback; simulador e zerador limitados a ensaio; dois scripts históricos ausentes [nao verificado]; Pauta trava mensal para conferir hash. `app/ponto/services/diff_frota.py:70-97`, `app/folha/management/commands/simular_folha.py:111-124`, `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:205`. |
| C25–31 | Aprovar individual/lote, reabrir individual/lote/período gravam estado; invalidar previsto e fechamento ganharam guarda. `app/ponto/services/fechamento.py:1647-1701,1817-1838,2118-2177`. |
| C32–37 | Atualizar empresa/admin, salvar tipo/admin, excluir tipo e materializar passivo: cadastro ou fato por portas próprias. `app/colaboradores/services/estrutura.py:88-99`, `app/escala/services/cadastro_tipo.py:392-408,493-535`, `app/chamados/services/passivo_validado.py:443`. |
| C38–43 | Lavrar, mudar estado, pedir, travar linha, cunhar e concluir selo TXT são estados/projeções. `app/folha/porta_export.py:793,1048-1066,1105,1135-1146,1267-1280`. |
| C44–56 | HE pendente, furo sem canal, CXR, teto, foto folgas, fase 12x36, previsto cego, vigência impossível, esmeril, cadastro futuro, métricas, vínculo divergente e fase conflitante lavram projeções. Alcance atual individual [nao verificado]. `app/inteligencia/metricas.py:36-59`, `app/docs/BACKLOG.md:2751`. |

**Complemento do censo, ausente da contagem de novembro:**

- Folha: restauração exata do previsto protegida, lista de participantes TXT, trancar período, marcar/desfazer pagamento externo e lavrar retrato. `app/ponto/portas/regen_exportada.py:122-171`, `app/folha/models.py:233-244`, `app/ponto/services/fechamento.py:1785-1838`, `app/folha/services/competencia_paga.py:94-134`, `app/folha/management/commands/lavrar_retrato_folha.py:116,188`.
- Batida: registrar, anotar, retratar, restaurar, apagar, anexar foto, semear e apagar em ensaio. Fato de chão entra; mensal posterior consulta guarda. `app/ponto/registro_batida.py:171-249,337-509`.
- Célula, geração: regenerar vínculo/dia e reverter consultam K6 ou guarda humana. `gerar_celulas_periodo` ainda pode criar célula ausente ou preencher DNA passado. `app/ponto/portas/celula.py:279-287,1489-1590,1694-1723`.
- Célula, edição: editar dia, trocar plantão, permutar e desfazer permuta consultam as barreiras próprias. `app/ponto/portas/celula.py:746-774,950-977,1099-1111,1310-1335,1445-1469`.
- Célula, lavra e carimbo: lavrar veredito, salvar/emitir, emitir evento, baixar pedido, desfazer futura, carimbar, precedência, insumos em lote e gravar furos. Sem guarda direta nesses escritores. Inventário declarado em `app/ponto/portas/celula.py:81-96,1729-2130`.
- Total atualizado de todos os escritores alcançando a 09 [nao verificado]. Os 56 históricos não equivalem a 56 defeitos. `app/docs/BACKLOG.md:2751`.

**Saída:** ESPERA !. Uma volta proposta de leitura para medir caminhos efetivamente alcançados, colaboradores, dias e minutos. Cruza motor novo em `app/ponto/services/fechamento.py` e `dia_pago.py`. A parte de travas pertence ao MAPA-TRAVAS, cujo corte permite mapa, depois contrato, depois cura. `app/docs/CORTES.md:1189-1194,1230`. Pergunta: autoriza a cura dos escritores comprovadamente fora da guarda após a medida?

## 2. Demais entradas

- **FERIADO(a), BACKLOG:2284.** Reabrir PK antigo permanece e distingue-se do nascimento novo previsto no teste. Dano [nao medido]. Sonda: desfazimentos com volta=início e chave divergente. Cruza troca de posto em `app/colaboradores/services/vinculo.py:1303-1330`; dado de vínculo exige `!`. `app/colaboradores/tests/test_feriado_por_posto.py:677-683`.
- **FERIADO(b).** Vigência sem trilha ainda aceita log genérico por PK ou colaborador, por compatibilidade histórica. Há contador existente. Falsas absolvições [nao medido]; comparar último ato e vigência efetiva. `app/escala/services/vigencia_sem_trilha.py:12-57`, `app/config/crons.py:568-569`.
- **FERIADO(c).** Signal ainda lê relógio próprio. Impacto [nao medido]; medir atos atravessando meia-noite e células divergentes. Cruza vínculo e regeneração. `app/escala/signals.py:67,119`, `app/colaboradores/services/vinculo.py:241,330`, `app/docs/LEIS.md:152`.
- **Encerrar perguntas, BACKLOG:3464.** Continua manual e escreve dentro de atomic, sem a trava canônica. Uso/dano [nao medido]; sonda eventos `pergunta_encerrada_por_fato` contra fato final. `app/chamados/management/commands/encerrar_perguntas_com_fato.py:67-77`, `app/chamados/models.py:3255-3282,4143-4152`.
- **Aplicação CCT, BACKLOG:1866.** Cálculo correto: CLT devolve piso legal antes de consultar aplicação, inclusive no motor. Medida de 19/10: uma linha às 10:54, zero às 18:12; autor e estado atual [nao verificado]. `app/core/regua_cct.py:420-439,511-550`, `app/core/tests/test_regua_pela_empresa.py:139-153`.
- **Aplicação CCT, cadastro.** A porta permite aquela combinação, mas a tela já explica o efeito e permite desativar. Contador específico não localizado [nao verificado]. Sonda mínima: aplicações ativas em empresas `regime_trabalhista != 'cct'`, esperado zero. Cabe na lista existente, dono CADASTRO. `app/core/services/aplicacao_convencao.py:101-152`, `app/templates/core/config/aplicacoes.html:39-49`, `app/docs/LEIS.md:124`.
- **Lote vaza, BACKLOG:1933.** Em 27/10, uma linha diária, col922, 21/09, 0 contra 7,86 horas, FM igual. Hoje há mapas por pessoa e motor por fatia; cura específica [nao verificado]. Sonda: lote versus solo pela função real, ordem invertida, mesmas entradas. Cabe na bateria O280; arquivo comum `app/ponto/services/fechamento.py:853-873,955-1016`.
- **Carimbo desmentido, BACKLOG:1840.** Em 19/10, 86/1420 perguntas, 41 colaboradores. Hoje seletor exclui veredito nulo/vazio, e rejulgamento desfaz carimbo sem lastro pelo C6. Absorção parcial. `app/chamados/reconciliador.py:799-859`, `app/chamados/services/fabrica_da_celula.py:190-211`, `relavra_via.py:171-266`.
- **Carimbo, dono.** Candidatas (i) rejulgamento e (ii) carimbo indevido: dono [nao medido]. Comparar `veredito_em` e `materializada_em` nas 86, confirmar pelo juiz. Já existe vigia por competência e lista ao admin para disputa fechada. `app/chamados/services/vigia_fio.py:752-775,805-867`, `app/docs/CORTES.md:831`.
- **COBPARC, BACKLOG:1011, dispensa.** Escritor compartilhado e testes de justificativa existem. `app/ponto/services/cartorio.py:857-895,1487,1631`, `app/ponto/tests/test_ausencia_ata_dispensa.py:179-183`.
- **COBPARC, sem_marcos.** Resíduo possível em dia totalmente justificado. [nao medido]; estratificar rótulo pelo calculador real. Cruza Pirâmide pelo portão de métrica. `app/inteligencia/calculadores.py:50-66,146-157`, `app/docs/BACKLOG.md:1012`.
- **COBPARC, denominador.** API lê último snapshot; ruptura histórica [nao medido]. Comparar numerador/denominador antes/depois de 02/11. `app/api/views_mensageria.py:613-642`.
- **COBPARC, calendário.** Absorvido pelo D4, pousado em 03/11. `app/colaboradores/services/calendario.py:655-657,927-929`, `app/docs/BACKLOG.md:1030`.
- **COBPARC, propositor.** Dispensa ainda entra na coleção de casadas. Uso/dano [nao medido]; medir `SEM_HORA_NA_ATA` em dispensadas. Instrumento de sombra. `app/ponto/propositor.py:34-54`, `app/config/crons.py:1594`.
- **COBPARC, janela HE.** Dispensa sem delta dá zero. Dano [nao medido]; comparar pendências reais em dias dispensados. `app/ponto/janela_he.py:269-294`.
- **COBPARC, retenção.** Diferença deliberada: ausência aberta segura cobrança; folha exige efeito aprovado. Diferença quantitativa [nao medido]. `app/chamados/juizes.py:564-585`, `app/ponto/turnos.py:2733-2742`.
- **Relógio, BACKLOG:1013.** Estacionada em 02/11, volta 4, censo 28→0 na raia guardada. Impacto [nao medido]. No HEAD ainda há relógio fora do ato. Cruza motor novo em `app/ponto/services/cartorio.py:103-108,387-405,459`. GRADE manda concluir provas, dono Code, destrava nada. Uma volta proposta somente de provas da cópia. `app/docs/GRADE-MESTRA.md:1819`, `app/docs/PROMPTS.md:1811`. Literal no CORTES [nao verificado].
- **D5, BACKLOG:1022.** Via nula ainda pode provocar lavra completa. Zero células na sombra 06–09, em 02/11. Cruza cartório do motor novo. `app/ponto/services/cartorio.py:1499-1504,1668-1671`, `app/ponto/portas/celula.py:1936-1958`.
- **O30-D, BACKLOG:2721.** Porta protege falha própria, mas rollback externo após retorno pode deixar anexo. Dinheiro zero, órfãos [nao medido]; sonda arquivos sem referência há mais de 24h, quantidade e bytes. `app/ponto/services/ausencia.py:492-518,737-778`.
- **O30-D, corte.** RESPOSTAS-2811-1335(5), 28/11: “sem varredor novo agora”. Prazo final [nao verificado]. Produtor indicado exclui mídia atualmente. `app/docs/RELATO.md:17841,17936`, `bin/retencao_disco.py:35-36,78`. Literal no CORTES [nao verificado]. Autoriza acrescentar somente a lista de anexos órfãos ao produtor existente?
- **Passivo(a), BACKLOG:3429.** Em 20/10, segunda corrida plantou uma batida e seis perguntas mudaram de classe. Hoje há reconferência sob trava, mas classificação antecede o plantio do grupo. Recorrência [nao medido]; comparar dois atos idênticos em ensaio. `app/chamados/services/passivo_validado.py:359-405,428-451,623-641`.
- **Passivo(b).** Em 20/10, 65 contadas contra 64 escritas, uma em colaborador de teste. Juiz atual reconhece batida vinculada no slot, mas contador ainda aceita retorno de materialização com reuso. Sonda: plantada versus PKs novos por ato. `app/chamados/juizes.py:834-849`, `app/chamados/services/materializacao.py:2328-2343`, `app/chamados/services/passivo_validado.py:627-644`. Frota afetada [nao medido].

Cruzamentos adicionais com HAIKU, gestão de campo, data da lista Folha e arquivos da moldura da gaveta [nao verificado]. O item O30 trata armazenamento, e o corte da gaveta restringe sua intervenção à interface. `app/docs/CORTES.md:5078`.

## Fecho

| BACKLOG | Item | Saída | Motivo | Onde |
|---|---|---|---|---|
| 2751 | Guarda 09 | ESPERA ! | Guarda vigente, alcance residual precisa de medida | `fechamento.py:39` |
| 2284 | a | FECHAR | Reabertura prevista, dano não medido | `vinculo.py:1303` |
| 2284 | b | FECHAR | Heurística histórica com contador existente | `vigencia_sem_trilha.py:43` |
| 2284 | c | FECHAR | Relógios distintos, impacto não medido | `signals.py:119` |
| 3464 | Trava | FECHAR | Comando manual, dano não provado | `encerrar_perguntas_com_fato.py:67` |
| 1866 | CCT | JA FAZ | Piso legal prevalece, cadastro corrigível pela tela | `regua_cct.py:421` |
| 1933 | Lote | FATIA DE O280 | Caso cabe na bateria do motor novo | `fechamento.py:1007` |
| 1840 | Carimbo | LISTA AO DP | Porta de correção existe, dono residual por medir | `vigia_fio.py:805` |
| 1011 | Dispensa | JA FAZ | Escritor compartilhado e teste existente | `cartorio.py:885` | [nao verificado]
| 1011 | Sem marcos | FECHAR | Dano não medido | `calculadores.py:146` |
| 1011 | Denominador | FECHAR | Ruptura histórica não medida | `views_mensageria.py:613` |
| 1011 | Calendário | JA FAZ | D4 absorveu o achado | `calendario.py:927` |
| 1011 | Propositor | FECHAR | Instrumento de sombra sem dano provado | `propositor.py:34` |
| 1011 | Janela HE | FECHAR | Impacto não medido | `janela_he.py:269` |
| 1011 | Retenção | JA FAZ | Finalidades têm efeitos distintos previstos | `juizes.py:564` |
| 1013 | Relógio | FATIA DE COBERTURA-PARCIAL-UM-JUIZ | Há cópia guardada com provas pendentes | `GRADE-MESTRA.md:1819` |
| 1022 | D5 | FECHAR | Zero células afetadas na medida histórica | `BACKLOG.md:1022` |
| 2721 | Anexo | ESPERA PALAVRA | Corte suspendeu novo varredor | `RELATO.md:17841` |
| 3429 | a | LISTA AO DP | Uma batida adicional, sem dinheiro errado demonstrado | `BACKLOG.md:3429` |
| 3429 | b | FECHAR | Um caso de teste, frota não medida | `BACKLOG.md:3429` | [nao verificado]

**Nenhuma obra independente abre neste lote.** Portanto, nenhum pedido de construtor novo. `CLAUDE.md:255-283`.

## 01/01 08:23 · sessao 411c80641d9f · - · - · origem=Ronald (tmux)

GUARDA-09-TODO-ESCRITOR permanece aberta com alcance alterado após novembro. O número histórico de 56 sítios C não representa impacto em colaboradores ou dinheiro. Impacto atual [nao medido]. Guarda vigente e condição de saída em `app/ponto/services/fechamento.py:35–45`.

- Mensal, restore, retrato e invalidação consultam a guarda. `fechamento.py:782–815,1124–1150,1754,2118–2135,2177`; `dia_pago.py:519–529`.
- Cadastro da janela HE ainda precede o recálculo. `aplicar_janela_he_total.py:116–146`.
- Gerador de células pode criar ausentes ou preencher DNA passado antes de a guarda atuar no mensal. `app/ponto/portas/celula.py:1694–1723`.
- O inventário completo dos verbos de célula está declarado em `app/ponto/portas/celula.py:81–96`; foram enviados ao responsável os caminhos específicos com e sem consulta.
- Os arquivos históricos `restore_badge_linha_09_10.py` e `relavrar_o120_col221_09.py` não existem na cópia pesquisada.
- O corte MAPA-TRAVAS manda apenas ler e elaborar contrato antes da cura, preservando a batida de chão. `app/docs/CORTES.md:1189–1194`. A L-113 permite recálculo fora da guarda e aviso ao DP. `app/docs/LEIS.md:161`.

**Saída proposta: ESPERA !**, uma volta de leitura para delimitar os efeitos comprovados da guarda. A parte referente à ordem de travas pertence ao MAPA-TRAVAS. Alterações em competência guardada dependem do Ronald. `app/docs/CORTES.md:1230,3384`.

## 01/01 08:22 · sessao f5881fd23054 · - · - · origem=Ronald (tmux)

- **COBPARC-ROTULO-FILA-V2** — registrada em `app/docs/BACKLOG.md:1011`.
  - **Escritor de dispensa e teste — JA FAZ.** `cartorio.py:857-895,1487,1631`, com teste nos dois ramos em `app/ponto/tests/test_ausencia_ata_dispensa.py:179-183`.
  - **Rótulo sem_marcos — FECHAR.** Ainda pode incluir trabalho justificado sem batidas. Sonda mínima pelos calculadores reais, estratificando `justificado`. [nao medido]. O portão da métrica já pertence à Pirâmide. `app/inteligencia/calculadores.py:50-66,146-157`, `app/escala/utils.py:1387-1392`, `app/docs/BACKLOG.md:1012`.
  - **Denominador histórico — FECHAR.** API consome somente fotografia mais recente. Ruptura histórica [nao medido]. Sonda mínima dos numeradores e denominadores antes/depois de 02/11. `app/api/views_mensageria.py:613-642`.
  - **Calendário — JA FAZ.** Juízo próprio removido e D4 consumido, E4 L1 pousada em 03/11. `app/colaboradores/services/calendario.py:655-657,927-929`, `app/docs/BACKLOG.md:1030`.
  - **Propositor — FECHAR.** Dispensa entra nas casadas e pode tornar dia não avaliável. Único chamador localizado é instrumento da sombra sem cron. Sonda mínima pelo `dia_degenerado` sobre dias dispensados. [nao medido]. `app/ponto/propositor.py:34-54`, `app/config/crons.py:1594`.
  - **Janela HE — FECHAR.** Dispensa sem delta resulta em zero. Sonda mínima comparando pendências reais nos dias dispensados. [nao medido]. `app/ponto/janela_he.py:269-294`.
  - **Retenção — JA FAZ.** Ausência aberta cala cobrança, enquanto folha exige efeito aprovado. Diferença quantitativa [nao medido]. `app/chamados/juizes.py:564-585`, `app/ponto/turnos.py:2733-2742`.
- **COBPARC-FILA-RELOGIO — FATIA DE COBERTURA-PARCIAL-UM-JUIZ.** Defeito subsiste fora do julgamento em `app/ponto/services/cartorio.py:103-108,387-405,459`, `app/ponto/services/cluster_espurio.py:156-171` e `app/chamados/services/disputa_emissao.py:1030-1056`. Na raia guardada, censo 28→0 sítios na volta 4, 02/11, mas impacto [nao medido]. A próxima ação registrada é concluir provas quando abrir vaga, dono Code. `app/docs/GRADE-MESTRA.md:1819`, `app/docs/RELATO-ARQUIVO.md:48579`. O aval de estacionamento consta em `app/docs/PROMPTS.md:1811`; literal correspondente no CORTES [nao verificado]. O padrão já existe, L-128 em `app/docs/LEIS.md:152`. Cruza `app/ponto/services/cartorio.py` com motor novo. Teto proposto de uma volta para provas da cópia guardada, sem novo código.
- **D5-VIA-NULA — FECHAR.** Defeito potencial continua em `app/ponto/services/cartorio.py:995-1010,1499-1504,1668-1671` e `app/ponto/portas/celula.py:1936-1958`. Zero células afetadas na sombra 06–09, medida de 02/11. `app/docs/BACKLOG.md:1022`. Competência entregue exige `!` para qualquer alteração do gravado. `CLAUDE.md:193-196`. Teto zero, sem caso produtivo comprovado.

## 01/01 08:21 · sessao 0f5e449ade3d · - · - · origem=Ronald (tmux)

- **FERIADO V2(a) — FECHAR.** `app/colaboradores/services/vinculo.py:1303-1318` restaura o vínculo antigo. A regra da marca rege o nascimento de vínculo, conforme `app/colaboradores/tests/test_feriado_por_posto.py:677-683`. Caso prejudicado [nao medido]. Sonda: desfazimentos com retorno ao início e chave divergente da marca. Cruza a troca de posto em `app/docs/CORTES.md:4453-4454`.
- **FERIADO V2(b) — FECHAR.** `app/escala/services/vigencia_sem_trilha.py:43-57` aceita trilha genérica. A compatibilidade histórica é deliberada, com 626 IDs ambíguos, conforme `app/escala/services/vigencia_sem_trilha.py:12-24`. Contador existente em `app/config/crons.py:568-569`. Falsas absolvições [nao medido]. Sonda: comparar conteúdo do último ato com a vigência atual. L-007 em `app/docs/LEIS.md:65`.
- **FERIADO V2(c) — FECHAR.** O relógio é lido na borda em `app/colaboradores/services/vinculo.py:241`, mas o save de `:330` aciona leituras próprias em `app/escala/signals.py:67,119`. L-128 em `app/docs/LEIS.md:152`. Sonda: atos que atravessaram meia-noite e diferenças de células. Impacto [nao medido]. Teto dos três: zero voltas agora.
- **ENCERRAR-PERGUNTAS — FECHAR.** Defeito estrutural ainda existe. O comando usa atomic sem trava em `app/chamados/management/commands/encerrar_perguntas_com_fato.py:67-77`, salva por `app/chamados/models.py:4143-4152`. Trava canônica em `app/chamados/models.py:3255-3282`. Comando manual, fora da rotina, conforme `app/config/crons.py:1477-1482`. Uso e dano [nao medido]. Sonda: eventos `pergunta_encerrada_por_fato` e divergência do fato final. Teto zero.
- **O30 D — ESPERA PALAVRA.** A proteção da porta principal está em `app/ponto/services/ausencia.py:492-518`, mas rollback posterior do chamador ainda pode deixar arquivo. RED histórico, zero dinheiro e decisão registrada em `app/docs/RELATO.md:17936`. A ordem de 28/11 diz “sem varredor novo agora” (`app/docs/RELATO.md:17841`). O produtor candidato exclui mídia hoje (`bin/retencao_disco.py:35-36,78`). Corte específico no CORTES.md [nao verificado]. Sonda: anexos sem referência há mais de 24h, contagem e bytes. Casos atuais [nao medido]. Teto zero até resposta. Autoriza acrescentar ao produtor existente somente uma lista de anexos órfãos, sem exclusão? Apagar depende de `!`, conforme `app/docs/BACKLOG.md:3432`.

## 01/01 08:14 · sessao 1927e5194c7f · ENTRADA-LOTE17-0101 · leitura · origem=Code

RESUMO: achado | proximo: nenhuma | onde: app/docs/BACKLOG.md:1358

Das seis provas antigas, quatro ainda apresentam o defeito descrito e duas foram curadas. Nenhuma justifica abrir obra independente com a medida disponível. `CLAUDE.md:255-283`

A identificação Git da cópia e a conferência independente das sondas anexadas estão [nao verificado].

## 1. BO-ABONO-PARCIAL-MADRUGADA-D1

- **(0–1)** Vivo. A parcial entra pela chave D+1, mas o v2 e o S5 consultam D. Continuam descontando 360 minutos quando deveriam descontar 240. Alcança a rubrica 8069 do TXT. `app/ponto/services/credito_parcial.py:28-31,61-70`, `app/ponto/motor_calculo_v2.py:1357-1368`, `app/folha/export.py:462-475`
- A cura registrada em `6366cf8e0` permanece ausente desse caminho. O motor novo já resolve a madrugada pela interseção dos períodos. L-085/L-093. `app/docs/RELATO.md:14802`, `app/ponto/calculador/pontualidade.py:135-151`, `app/ponto/tests/test_o280_bateria_da_lei.py:6930-6935`, `app/docs/LEIS.md:113,119`
- **(2–3)** Sonda fornecida de 02/12: zero casos no recorte. Demais competências [nao medido]. Sonda mínima por jornada noturna com parcial D+1, pessoas, dias e minutos descontados. Lançamento incorreto em D cabe em orientação de cadastro. `app/docs/BACKLOG.md:1358`, `app/docs/PROMPTS.md:3074`
- **(4–6)** Fatia da ABONO-X-SAIDA-ANTECIPADA. Cruza O280 em `app/ponto/services/credito_parcial.py`. Teto proposto de uma volta após medir. O `!` existente tem os limites da dona; novas alterações fora deles exigem autorização. `app/docs/BACKLOG.md:2360`, `app/docs/PROMPTS.md:3442`, `CLAUDE.md:193-197`

## 2. BO-V3-PONTUALIDADE-SEM-PARCIAIS

- **(0–1)** Curado. `pontualidade_no_dia` passou a exigir e repassar as parciais, inclusive pelo `reler`. O controle com 120 minutos integralmente abonados resulta em zero pela regra. `app/ponto/calculador/periodo.py:433-475,586-589,835-840`
- **(2–6)** Prova antiga de 02/12, 120 minutos sintéticos. Produção [nao medido]. Sonda mínima pelo mesmo controle na bateria O280. Cruza `app/ponto/calculador/periodo.py` com O280, que ainda não paga. JA FAZ, zero voltas, nenhum `!` pendente para esta entrada. `app/docs/BACKLOG.md:1359`, `app/docs/CORTES.md:4632-4650`

## 3. BO-LAVRA-ORACULO-PARCIAL-SEM-PERIODO

- **(0–1)** Vivo na lavra lateral S5. O crédito de 30 minutos zera o atraso, mas a rubrica do oráculo sobrescreve esse zero com 30. O FM e a lavra motor dão zero. O teste ainda fixa a divergência. `app/ponto/services/dia_pago.py:280-285,341-350`, `app/ponto/services/fechamento.py:1284-1289,1470-1499`, `app/ponto/tests/test_abono_parcial_abate_a_ponta.py:235-249`
- **(2–3)** Controle sintético de 02/12. Produção [nao medido]. Sonda mínima comparando atrasos líquidos nas duas lavras com crédito sem período. Os leitores atuais usam motor. `app/ponto/services/dia_pago.py:917-940`
- **(4–6)** O280 cruza `app/ponto/services/dia_pago.py` e o teste citado. O cálculo novo já aplica o crédito e o corte exclui a versão lateral dessa fatia. FECHAR a entrada, zero voltas. `app/ponto/calculador/pontualidade.py:150-151`, `app/docs/CORTES.md:4632-4650`

## 4. BO-TRI-R2-6-L097-PORTAO-TXT

- **(0–1)** Vivo. Com recusa automática de 12 minutos, limite 15 e novo excesso de 40, a revogação é chamada. Se falhar a lavra, a exceção ainda encerra o comando antes da segunda empresa. A recusa vigente pode deixar o colaborador passar no TXT v2. L-097 emendada retém individualmente. `app/ponto/services/he_pendente_lavrado.py:164-212`, `app/ponto/management/commands/lavrar_he_pendente.py:34-45`, `app/folha/porta_export.py:231-242`, `app/docs/LEIS.md:117`
- **(2–3)** Dano do lote interrompido em produção [nao medido]. Sonda mínima de falhas de revogação, empresas seguintes omitidas e elegibilidade indevida no TXT por competência. A dona passou pela peneira de 19/12 com saída por aviso. `app/docs/BACKLOG.md:2753`, `app/docs/RELATO.md:6337`
- **(4–6)** Cruza o caminho do motor novo em `app/ponto/services/fechamento.py`. A eventual cura local cabe no comando, cuja colisão exata com cópia guardada está [nao verificado]. FECHAR a entrada sem medida do defeito. Zero voltas agora. `CLAUDE.md:266-273`

## 5. BO-TRI-R8-5-E4C-F8-APPLY

- **(0)** O `PAREI !` de 04/12 foi respondido pelo QUATRO-0412-1310, item 2. A dona pousou em 05/12, `cbbf2c37b`. A porta atual consulta a guarda da competência. Aplicação efetiva dos 42 [nao verificado]. `app/docs/RELATO.md:12761`, `app/docs/BACKLOG.md:2528`, `app/ponto/management/commands/backfill_fio_morto_e4b.py:385-399`
- **(1)** O defeito do flip continua. Às 15:00, a validação de 15:01 entra porque o filtro recebe `desde`, mas omite `agora`. O apply altera o tipo, recompõe turnos e pode recalcular pelo v2. `app/ponto/services/flip_auto.py:133-150`, `app/chamados/models.py:4199-4235`, `app/ponto/services/flip_batida.py:81-115`, `app/ponto/registro_batida.py:379-396`
- **(2–3)** Em 04/12, 42 passivos da comp 11, sendo 34/8/0 por empresa e 26 retendo folha. Esse número mede o passivo. Flip futuro e delta financeiro [nao medido]. Sonda mínima comparando candidatos com e sem horizonte temporal. `app/docs/BACKLOG.md:1365`
- **(4–6)** Cruza motor novo em `app/ponto/services/fechamento.py`. Uma cura local caberia em `flip_auto.py`; colisão exata guardada [nao verificado]. FECHAR construção sem caso real demonstrado do flip. Zero voltas. Novo apply em competência exportada exige `!`. `app/docs/LEIS.md:102`, `CLAUDE.md:193-197`

## 6. BO-TRI-R8-1-E4C-F8

- **(0–1)** Curado pela OS6, pousada em 04/12. O slot agora chama `composta` com `agora`. A sequência é recortada antes da redução. No exemplo antigo, conserva a resposta anterior e produz SLOT/Testemunha verdadeira. L-073/L-130. `app/docs/RELATO.md:14827`, `app/chamados/juizes.py:394-421,833-846`, `app/chamados/models.py:5058-5089`, `app/docs/LEIS.md:102,153`
- **(2–6)** Prova sintética de 02/12. Dano financeiro [nao verificado]. Teste existente cobre o horizonte. JA FAZ, zero voltas, sem necessidade de alterar arquivo guardado ou solicitar `!`. `app/chamados/tests/test_e4c_f8_fila_pos_pouso.py:125-142`, `app/docs/BACKLOG.md:2226`

## 7. RESOLVER-TOTAL-DE-COBRANCAS

- **(0–2)** Registrada. O Raio-X ainda usa `placar_aceite`, que conta envios e respostas posteriores à cobrança mais recente, hoje e em sete dias. A Resolver não entrega esses totais ao template. Uso desses números [nao medido]. `app/folha/views_retrato.py:581-596`, `app/chamados/services/verbos.py:287-361`, `app/chamados/views_resolver.py:505-525`
- **(3–5)** Cabe no leitor existente, com apresentação na Resolver. Arquivos candidatos: `app/chamados/views_resolver.py` e `app/templates/chamados/resolver.html`. Colisão com cópias guardadas [nao verificado]. Teto agora zero. `app/docs/CORTES.md:3845`
- **(6)** FOLHA-FOCO-NO-TXT-2912-1935 ordena registrar sem construir, sem data de liberação. ESPERA PALAVRA. **Autoriza levar à Resolver os totais existentes de cobranças enviadas e respondidas?** `app/docs/CORTES.md:3845`, `app/docs/BACKLOG.md:3133`

## 8. FRAC5-FILA

- **(0,2,4–6), comuns aos cinco itens.** Em 13/12, 40 colaboradores, zero fracionamentos irregulares. Decisão de aviso e lista ao DP permanece. FRAC5-MINIMO-5 guarda a cura e os cinco achados desde 14/11; pouso somente por novo corte, reconfirmado em 24/12. Cruza o juiz consumido pelo Haiku em `app/core/intake.py:32-36` e a ausência em `app/ponto/services/ausencia.py:1614-1651`. Zero voltas agora. `app/docs/BACKLOG.md:805-807`, `app/docs/CORTES.md:889`
- **Item 1.** Remarcar continua sem aplicar o juiz completo do fracionamento. LISTA AO DP. `app/ferias/services.py:718-762`
- **Item 2.** Cancelar pode retirar a única fração de 14 dias. LISTA AO DP. `app/ferias/services.py:661-708`
- **Item 3.** Histórico preserva o fato consumado e dispensa validar fracionamento. Cabe no aviso ao DP. `app/ferias/services.py:511-562`
- **Item 4.** A consulta duplicada permanece, mas ambas usam os mesmos estados e juiz. Dano [nao verificado]. FECHAR. `app/ferias/models.py:363-376`, `app/ferias/situacao.py:115-122`
- **Item 5.** `clean` confere dias e datas; `save` não o chama. As portas usuais calculam a duração. Caso irregular [nao medido]. FECHAR a entrada. `app/ferias/models.py:380-388,446-451`, `app/ferias/services.py:533,572,733`
- Sonda mínima dos itens 1–3 pelo juiz de fracionamento; item 4 pela igualdade dos universos; item 5 por dias gravados versus duração inclusiva. `app/ferias/models.py:266-275,384`, `app/ferias/situacao.py:223-246`
- Para construir ou pousar a cura guardada, a pergunta é **Autoriza retomar a FRAC5-MINIMO-5 com os cinco achados?** `app/docs/CORTES.md:889`

## 9. CASO-07-10 — validação divergente do espelho

- **(0–2)** Linha ainda pendente de medida em 17/12. O261 foi fechada e O306 pousou em outubro. A cura deste caso específico está [nao verificado]. `app/docs/BACKLOG.md:1713,1815,3425`
- Sonda mínima por ID da pergunta. Conferir resposta e decisão, carimbo de validação, instante derivado no plantio, batida gravada e hora exibida. `app/chamados/services/validacao.py:169-184`, `app/chamados/services/materializacao.py:689-785,1753`, `app/ponto/registro_batida.py:230-236`, `app/ponto/services/espelho.py:795-810`
- **(3–6)** Complemento de O261/O306 somente para medir. Cruza a leitura do espelho em `app/ponto/services/espelho.py`, no escopo do motor novo. Zero voltas de construção. A ordem é depois do export; cumprimento efetivo dessa condição [nao verificado]. Correção por script proibida; tocar gravado exportado exige `!`. `app/docs/PROMPTS.md:1296`, `app/docs/BACKLOG.md:3425`, `CLAUDE.md:193-197`

## 10. COL30-FORA-DOS-TRES-CONJUNTOS-DA-FOLHA

- **(0–2)** Vivo como portão de re-lavra. Foto 10/2026 de 19/10, uma pessoa ausente dos três conjuntos nos dois cenários. O gravado da comp 06 move −15,19 h; dano efetivo no TXT da 10 [nao verificado]. `app/docs/BACKLOG.md:1867`
- O código admite a ausência de sinal. A foto parte do FM gravado ou do universo recalculado. Além disso, `entra` pode produzir nenhuma rubrica, enquanto `fora` e `retidos` só incluem quem recebeu status diferente de `entra`. `app/folha/management/commands/simular_folha.py:65-91,115-158`, `app/folha/export.py:865-869,909-934,982-1019`
- **(3–6)** LISTA AO DP com sonda prévia. Comparar universo da competência, empresa, FM, classificação, status e rubricas emitíveis. Cruza motor novo em `app/ponto/services/fechamento.py` e `app/folha/export.py`. Zero voltas de construção até provar a causa. Re-lavra exportada ou mudança de vínculo exige `!`. `app/ponto/services/fechamento.py:511-574`, `CLAUDE.md:193-197`

## Fecho

| BACKLOG | Item | Saída | Motivo | Arquivo:linha |
|---|---|---|---|---|
| BO-ABONO-PARCIAL-MADRUGADA-D1 | 1 | FATIA DE ABONO-X-SAIDA-ANTECIPADA | Erro v2 ainda vivo, dona existente | `app/ponto/motor_calculo_v2.py:1357` |
| BO-V3-PONTUALIDADE-SEM-PARCIAIS | 5 | JA FAZ | Parciais agora repassadas | `app/ponto/calculador/periodo.py:473` |
| BO-LAVRA-ORACULO-PARCIAL-SEM-PERIODO | 6 | FECHAR | Lavra lateral divergente; cálculo novo correto | `app/docs/CORTES.md:4636` |
| BO-TRI-R2-6-L097-PORTAO-TXT | 6 | FECHAR | Interrupção viva, incidência real sem medida | `app/ponto/management/commands/lavrar_he_pendente.py:34` |
| BO-TRI-R8-5-E4C-F8-APPLY | 5 | FECHAR | Flip futuro ainda possível; dano real sem medida | `app/ponto/services/flip_auto.py:133` |
| BO-TRI-R8-1-E4C-F8 | 1 | JA FAZ | OS6 respeita horizonte | `app/docs/RELATO.md:14827` |
| RESOLVER-TOTAL-DE-COBRANCAS | único | ESPERA PALAVRA | Corte só autoriza registro | `app/docs/CORTES.md:3845` |
| FRAC5-FILA | 1 | LISTA AO DP | Remarcação escapa do juiz | `app/ferias/services.py:718` |
| FRAC5-FILA | 2 | LISTA AO DP | Cancelamento pode invalidar fracionamento | `app/ferias/services.py:661` |
| FRAC5-FILA | 3 | LISTA AO DP | Histórico preservado e conferido | `app/ferias/services.py:511` |
| FRAC5-FILA | 4 | FECHAR | Consultas equivalentes, dano sem prova | `app/ferias/situacao.py:115` |
| FRAC5-FILA | 5 | FECHAR | Portas usuais coerentes, nenhuma ocorrência medida | `app/ferias/models.py:380` |
| CASO-07-10 | único | FATIA DE O261/O306 | Complemento exclusivamente para medir | `app/docs/BACKLOG.md:3425` |
| COL30-FORA-DOS-TRES-CONJUNTOS-DA-FOLHA | único | LISTA AO DP | Localizar ausência de sinal antes da re-lavra | `app/docs/BACKLOG.md:1867` |

**Nenhuma obra independente abre.** Portanto, nenhum pedido de construtor nesta entrada. `CLAUDE.md:255-283`

## 01/01 08:12 · sessao cd37342cf37b · - · - · origem=Ronald (tmux)

- **R2-6 L097 — FECHAR com aviso.** A interrupção persiste. A falha desfaz a revogação individual e interrompe as empresas seguintes. Desde 17/12, o efeito no TXT é deixar potencialmente passar o colaborador cuja recusa venceu. A dona foi para aviso em 19/12, sem obra. Impacto específico [nao medido]. `app/ponto/services/he_pendente_lavrado.py:164-175,195-212`; `app/ponto/management/commands/lavrar_he_pendente.py:34-45`; `app/folha/export.py:1186-1226`; `app/docs/CORTES.md:1032`; `app/docs/BACKLOG.md:2753`.

- **R8-5 E4C — FECHAR a entrada do flip, guarda existente JA FAZ.** A seleção ainda omite `agora` e admite validação futura. Pode chegar ao cálculo v2 mediante o flip automático. A medida dos 42 passivos em 04/12 não mede esse defeito. O antigo PAREI foi respondido às 13:10, e a porta corrigida pousou em 05/12. Apply efetivo [nao verificado]. `app/ponto/services/flip_auto.py:133-150`; `app/chamados/models.py:4199-4235`; `app/config/crons.py:782`; `app/ponto/registro_batida.py:379-397`; `app/docs/RELATO.md:12761`; `app/docs/BACKLOG.md:2528`; `app/chamados/management/commands/backfill_fio_morto_e4b.py:385-399`.

- **R8-1 E4C — JA FAZ.** Curado pela OS6, registro explícito. O slot lê a resposta vigente às 15:00, conserva 07:13 e encontra a batida plantada. As decisões posteriores são excluídas antes da redução. Teto zero. `app/docs/RELATO.md:14827`; `app/docs/BACKLOG.md:2226`; `app/chamados/juizes.py:394-421,833-846`; `app/chamados/models.py:5058-5089,5184-5197`.

O arquivo comum no caminho dos dois primeiros BOs e da O280 é `app/ponto/services/fechamento.py`, registrado em `app/docs/BACKLOG.md:1785`. A cura na origem, caso a medição justifique reabrir, cabe respectivamente no comandador do lote e em `flip_auto.py`, uma volta cada, sem modificar o motor. Atos sobre competência exportada exigem `!`, conforme `CLAUDE.md:193-195`.

## 01/01 08:12 · sessao 9a55a85f29c5 · - · - · origem=Ronald (tmux)

- **BO-ABONO-PARCIAL-MADRUGADA-D1:** Continua vivo no v2 e S5, com 360 em vez de 240 minutos. A parcial é indexada na data civil D+1 e buscada somente em D (`credito_parcial.py:28-31,61-70`, `motor_calculo_v2.py:1357-1368,1442-1459`); alcança FM/TXT (`fechamento.py:1284-1289`, `export.py:462-478,524-527`). A cura de 03/12 ficou na cópia `6366cf8e0` (`RELATO.md:14802`), ausente neste código. O novo motor já mede o abono pela interseção dos instantes (`pontualidade.py:20-39,86-90,135-151`; teste O280:6930-6935). Em 02/12, zero casos no recorte fornecido, demais competências [nao medido]. Sonda mínima: parciais aprovadas em D+1 sobre jornada noturna, minutos descontados por competência. **FATIA DE ABONO-X-SAIDA-ANTECIPADA** (`BACKLOG.md:2360`), 1 volta proposta, autorização do motor condicionada (`PROMPTS.md:3031,3442`; `CLAUDE.md:123`). Cruza O280 em `credito_parcial.py`. L-085 e L-093 (`LEIS.md:119,113`).

- **BO-V3-PONTUALIDADE-SEM-PARCIAIS:** **JA FAZ**. Agora `pontualidade_no_dia` exige e repassa `parciais`, inclusive por `reler` (`periodo.py:433-475,542,586-589,835-840`). Prova de passagem em `test_ramo2b_c2h_saida.py:285-303`; motor novo usa interseção (`pontualidade.py:135-151`). Controle de 02/12: 120 históricos, zero pela regra; produção [nao medido]. Cruza O280 em `periodo.py` e sua bateria (`CORTES.md:4650`). Zero voltas.

- **BO-LAVRA-ORACULO-PARCIAL-SEM-PERIODO:** S5 permanece errado: 30 minutos de atraso sobrescrevem o zero líquido (`dia_pago.py:280-285,341-350`; `fechamento.py:1526-1554`; teste `test_abono_parcial_abate_a_ponta.py:235-249`). FM e lavra motor dão zero (`fechamento.py:1284-1289,1470-1499`). Leitores padrão usam motor (`dia_pago.py:917-940`); o motor novo aplica crédito no dia (`pontualidade.py:150-151`). Controle de 02/12, produção [nao medido]. **FECHAR** a entrada independente, absorvida pelo caminho correto da O280; o corte do segundo bloco exclui a versão lateral (`CORTES.md:4632-4648`), que não paga. Zero voltas. [nao verificado]

_2836 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
