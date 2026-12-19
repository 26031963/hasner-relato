# CODEX-ESTADO

> Ultima resposta processada: **19/12/2026 02:50** · publicado em **19/12/2026 02:50** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 19/12 02:50 · sessao a8374a9f12dc · REGISTRO-LIMPO · leitura · origem=Code

RESUMO: achado 27 | proximo: medir condicoes de baixa pela L-118 | onde: app/docs/LEIS.md:141

## 1. Contagem conferida

O dicionário `PENDENTES` contém **242 entradas** nesta cópia.

| Família | Atual | Meu recorte | Sem conclusão no meu recorte | Fonte |
|---|---:|---:|---:|---|
| Tela | 108 | 108 | 2 | app/core/juizes.py:770–1062 |
| Feriado/prazo | 11 | 11 | 0 | app/core/juizes.py:494–515 |
| Portas | 123 | 62 | 54 | app/core/juizes.py:1073–1200 |
| Célula/precedência | 0 | 0 | 0 | app/core/juizes.py:405 |
| Turno/marcos | 0 | 0 | 0 | app/core/juizes.py:417 |
| Ausência/férias | 0 | 0 | 0 | app/core/juizes.py:460 |
| Chamado | 0 | 0 | 0 | app/core/juizes.py:491 |
| Fechamento | 0 | 0 | 0 | app/core/juizes.py:517 |
| Batida | 0 | 0 | 0 | app/core/juizes.py:1301 |
| Escala | 0 | 0 | 0 | app/core/juizes.py:1383 |
| **Total** | **242** | **181** | **56** | app/core/juizes.py:1516–1517 |

Adotei a primeira metade das 123 portas como os ordinais 01–62, deixando 63–123 para a outra metade. A identidade utilizada é arquivo e impressão, conforme `app/core/registro_baixa.py:44–53`.

A conta do laudo x_1 fecha quando discriminadas as portas cobertas dos demais superados.

| Família | Válidos | Superados | Portas cobertas segundo x_1 | Sem conclusão |
|---|---:|---:|---:|---:|
| Tela | 84 | 22 | 0 | 2 |
| Feriado/prazo | 9 | 2 | 0 | 0 |
| Portas | 12 | 0 | 2 | 109 |
| **Total** | **105** | **24** | **2** | **111** |

Fonte: anexo x_1 fornecido, §§3.4 e 4.3. A cobertura integral da PORT-111 original permanece [nao verificado].

As 36 baixas históricas já estão excluídas dos 242. A contagem do dicionário foi confirmada diretamente nesta cópia. A identidade Git do hash informado não pôde ser confirmada porque a cópia está sem repositório Git [nao verificado].

## 2. Os 56 pendentes sem conclusão

### Tela

| familia | pergunta | arquivo:linha lido | conclusao | prova |
|---|---|---|---|---|
| Tela-52 (original 58) | Número de tela sem autoridade declarada | app/inteligencia/resumo.py:10–15 | VALIDO | Seleciona autonomamente o último score por ano/mês. Continua sendo dívida declarada em `SEM_JUIZ`, conforme app/core/juizes.py:766–768. A existência do sítio basta para manter a dívida pela L-111, app/docs/LEIS.md:139. |
| Tela-58 (original 64) | Qual competência a tela mostra? | app/relatorios/views.py:1225–1256,1285 | VALIDO | Seleciona mês e ano civis antes de identificar a empresa. O PDF já respeita intervalo explícito ou janela da competência, app/relatorios/services.py:243–248. A seleção inicial permanece própria. |

Ressalva para Tela-52: a própria pergunta ainda carece de juiz declarado. O chamador efetivo da função está [nao verificado].

### Portas

A pergunta PT1, comum a todas as linhas abaixo, é **a porta de escrita tem uso humano e smoke de clique?** O juiz declarado é `core/portas_da_tela.py::censo`. `app/core/juizes.py:1070–1072`.

Nas portas classificadas VALIDO, a view e a rota continuam presentes. O smoke de clique específico permanece [nao verificado] após busca nas famílias de testes utilizadas pelo censo, `app/core/portas_da_tela.py:101–106,151`. Uso humano atual e resultado atual da execução dos testes também estão [nao verificado].

| familia | pergunta | arquivo:linha lido | conclusao | prova |
|---|---|---|---|---|
| Portas-04 | PT1 — detalhe_chamado_local | app/chamados/views.py:389–404 | VALIDO | POST roteador, app/chamados/urls.py:15. |
| Portas-05 | PT1 — conferir_data_pergunta | app/chamados/views.py:1325–1351 | VALIDO | Chama conferência da data do fato, app/chamados/urls.py:19. |
| Portas-06 | PT1 — adicionar_followup | app/chamados/views.py:304–335 | VALIDO | POST de followup, app/chamados/urls.py:13. |
| Portas-07 | PT1 — abrir_chamado | app/chamados/views.py:147–172 | VALIDO | POST de abertura, app/chamados/urls.py:11. |
| Portas-08 | PT1 — arquivar_chamado | app/chamados/views_arquivar.py:26–48 | VALIDO | POST de silenciamento, app/chamados/urls.py:29. |
| Portas-09 | PT1 — arquivar_lote | app/chamados/views_arquivar.py:105–135 | VALIDO | POST de arquivamento por seleção/idade, app/chamados/urls.py:31. |
| Portas-10 | PT1 — cobrar_dia_view | app/chamados/views_cobrar.py:326–350 | VALIDO | POST chama cobrança do dia, app/chamados/urls.py:35. |
| Portas-11 | PT1 — cobrar_massa | app/chamados/views_cobrar.py:61–81 | VALIDO | POST de cobrança em massa, app/chamados/urls.py:34. |
| Portas-12 | PT1 — abrir_chamado_rapido | app/chamados/views.py:996–1026 | VALIDO | Abertura e mensagem do DP, app/chamados/urls.py:43. |
| Portas-13 | PT1 — fio_colaborador | app/chamados/views.py:694–709 | VALIDO | Chama `processar_post_fio`, app/chamados/urls.py:22. |
| Portas-14 | PT1 — responder_pergunta_disputa | app/chamados/views.py:1266–1321 | VALIDO | POST de resposta, app/chamados/urls.py:18. |
| Portas-15 | PT1 — atribuir_chamado | app/chamados/views.py:1046–1075 | VALIDO | Assume/libera responsável, app/chamados/urls.py:44. |
| Portas-16 | PT1 — marcar_lidos_colaborador | app/chamados/views.py:1177–1189 | VALIDO | POST automático da tela, app/templates/chamados/meu_atendimento.html:170. |
| Portas-17 | PT1 — regularizacao_colab_responder | app/chamados/views_regularizacao.py:192–230 | VALIDO | Confirma, recusa ou materializa, app/chamados/urls.py:57. |
| Portas-18 | PT1 — regularizacao_enviar | app/chamados/views_regularizacao.py:158–188 | VALIDO | Envia lote, app/chamados/urls.py:56. |
| Portas-19 | PT1 — validar_inline | app/chamados/views_cobrar.py:145–174 | VALIDO | POST de validação, app/chamados/urls.py:36. |
| Portas-20 | PT1 — flip_batida_view | app/ponto/views.py:3523–3531 | VALIDO | Smoke verifica botão clicável e action. Submissão permanece [nao verificado]. app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:421–429,664–675. |
| Portas-21 | PT1 — aprovar_lote_justificativas | app/ponto/views.py:1841–1871 | VALIDO | Aprovação em lote, app/ponto/urls.py:41. |
| Portas-22 | PT1 — aprovar_justificativa | app/ponto/views.py:1999–2007 | VALIDO | Aprovação individual, app/ponto/urls.py:40. |
| Portas-23 | PT1 — veredito_celula_view | app/ponto/views.py:3601–3638 | VALIDO | POST chama resolução de horário, app/ponto/urls.py:58. |
| Portas-24 | PT1 — materializar_saida_retroativa | app/ponto/views.py:3369–3403 | VALIDO | POST de hora e motivo, app/ponto/urls.py:44. |
| Portas-25 | PT1 — rejeitar_lote_justificativas | app/ponto/views.py:1954–1979 | VALIDO | Rejeição em lote, app/ponto/urls.py:42. |
| Portas-27 | PT1 — editar_ausencia | app/ponto/views.py:3012–3040 | **PORTA COBERTA** | `test_salvar_atestado_como_falta_atualiza_efeito_chips_e_painel` clica, captura POST e comprova persistência via client. app/core/tests/test_smoke_clique_ausencia_efeito.py:96–107,158–169,210–217. |
| Portas-29 | PT1 — cancelar_ausencia_lote | app/ponto/views.py:2524–2558 | VALIDO | POST de cancelamento, app/ponto/urls.py:56. |
| Portas-30 | PT1 — rejeitar_ausencia | app/ponto/views.py:2927–2954 | VALIDO | POST de rejeição, app/ponto/urls.py:76. |
| Portas-31 | PT1 — anexar_documento_ausencia | app/ponto/views.py:2233–2255 | VALIDO | POST de arquivo, app/ponto/urls.py:73. |
| Portas-32 | PT1 — aprovar_ausencia_lote | app/ponto/views.py:2448–2472 | VALIDO | Chama `_a4_decidir` para aprovar, app/ponto/urls.py:54. |
| Portas-33 | PT1 — rejeitar_ausencia_lote | app/ponto/views.py:2489–2508 | VALIDO | Rejeição coletiva, app/ponto/urls.py:55. |
| Portas-34 | PT1 — submeter_ausencia | app/ponto/views.py:2703–2717 | VALIDO | POST do colaborador, app/ponto/urls.py:66. |
| Portas-36 | PT1 — vincular_posto | app/colaboradores/views.py:342–376 | VALIDO | Troca posto, app/colaboradores/urls.py:11. |
| Portas-37 | PT1 — wizard_salvar | app/escala/views_wizard.py:98–111 | VALIDO | Salva tipo. Smoke cobre prévia do wizard, app/escala/tests/test_smoke_clique_wizard_preview.py:164–195. |
| Portas-38 | PT1 — vincular_folga | app/colaboradores/views.py:220–246 | VALIDO | Troca calendário. Teste de UI cobre projeção do select, app/colaboradores/tests/test_ui_vinculo_mostra_calendario.py:411–429. |
| Portas-39 | PT1 — aplicar_folga_calendario | app/escala/views.py:611–655 | VALIDO | Troca calendário e relavra, app/escala/urls.py:39. |
| Portas-40 | PT1 — plano_folgas_toggle | app/escala/views_plano_folgas.py:135–177 | **PORTA COBERTA** | Smoke clica célula, FD e Aplicar, captura POST, reenvia e comprova gravação. app/folha/tests/test_raiz_disputa_col476.py:75–89,154–178,222–234. |
| Portas-41 | PT1 — escala_remove_colab | app/escala/views.py:491–510 | VALIDO | Encerra vínculo, app/escala/urls.py:33. |
| Portas-42 | PT1 — wizard_calendario_criar | app/escala/views_wizard.py:140–166 | VALIDO | Cadastro inline. Smoke encontrado usa outra rota, app/escala/tests/test_smoke_clique_folga_calendario.py:290–292. |
| Portas-43 | PT1 — responder pauta | app/pautas/views.py:109–115 | VALIDO | POST chama `sv.responder`. Smoke encontrado cobre criação, app/pautas/tests/test_smoke_clique_pauta_escrever.py:164. |
| Portas-45 | PT1 — corrigir_concluida_admin | app/ferias/views.py:421–453 | VALIDO | Cancelamento justificado, app/ferias/urls.py:20. |
| Portas-46 | PT1 — editar_datas_admin | app/ferias/views.py:471–511 | VALIDO | Correção de datas, app/ferias/urls.py:21. |
| Portas-47 | PT1 — editar_agendamento | app/ferias/views.py:708–744 | VALIDO | Remarca férias, app/ferias/urls.py:22. |
| Portas-48 | PT1 — agendamento_colab_responder | app/ferias/views.py:983–1006 | VALIDO | Registra resposta do colaborador, app/ferias/urls.py:26. |
| Portas-49 | PT1 — agendar_lote | app/ferias/views.py:639–690 | VALIDO | Agendamento em lote, app/ferias/urls.py:10. |
| Portas-50 | PT1 — cancelar_admin_massa | app/ferias/views.py:575–622 | VALIDO | Cancelamento em lote, app/ferias/urls.py:9. |
| Portas-51 | PT1 — agendar_ferias | app/ferias/views.py:289–315 | VALIDO | Efetiva agendamento, app/ferias/urls.py:16. |
| Portas-52 | PT1 — editar_periodo | app/ferias/views.py:884–900 | VALIDO | Edita período aquisitivo, app/ferias/urls.py:23. |
| Portas-53 | PT1 — excluir_periodo | app/ferias/views.py:915–932 | VALIDO | Exclui período, app/ferias/urls.py:24. |
| Portas-54 | PT1 — vender_dias | app/ferias/views.py:1024–1039 | VALIDO | Executa venda de dias, app/ferias/urls.py:17. |
| Portas-55 | PT1 — avaliar_solicitacao | app/ferias/views.py:795–819 | VALIDO | Aprova solicitação, app/ferias/urls.py:12. |
| Portas-56 | PT1 — espelho_lote | app/relatorios/views.py:1210–1259 | VALIDO | POST dispara pedido de PDF, app/relatorios/urls.py:30. |
| Portas-58 | PT1 — editar_integracao | app/folha/views.py:523–534 | VALIDO | Atualiza integração, app/folha/urls.py:18. |
| Portas-59 | PT1 — excluir_integracao | app/folha/views.py:537–548 | VALIDO | Exclui integração, app/folha/urls.py:19. |
| Portas-60 | PT1 — nova_integracao | app/folha/views.py:502–520 | VALIDO | Cria integração, app/folha/urls.py:17. |
| Portas-61 | PT1 — lista_rubricas | app/folha/views.py:33–58 | VALIDO | Vincula/desvincula evento, app/folha/urls.py:15. |
| Portas-62 | PT1 — confirmar_ciencia | app/holerite/views.py:1508–1538 | VALIDO | Grava ciência, app/holerite/urls.py:53. |

**Fechamento das 54 portas reavaliadas:** 52 VALIDO e 2 PORTA COBERTA, conforme as provas individuais acima.

Ressalvas:

- Portas-08 e 09 têm escrita e rota presentes. A oferta atual de seus botões ao humano está [nao verificado]. `app/chamados/views_arquivar.py:26–48,105–135`.
- Portas-27 e 40 têm cobertura do clique e verificação do POST capturado. Ambas utilizam client para completar a prova de persistência. Os testes estão citados nas respectivas linhas. A execução atual está [nao verificado]. [nao verificado]
- Portas-27 tem histórico de falha intermitente registrado em `app/docs/RELATO.md:2960,3210`.

## 3. Superados e a autorização de baixa

A L-118 exige condição de saída escrita em corte, mais quatro requisitos cumulativos.

1. Medição pela função real na frota inteira, declarando universo não vazio.
2. Número que satisfaça literalmente a condição.
3. Contador com valor esperado e teste que morde, introduzido no mesmo commit. [nao verificado]
4. Linha do RELATO com números e frase de reversão.

Fonte: `app/docs/LEIS.md:141` e `app/docs/PROMPTS.md:1194`. A O141 exige motivo e ponteiro para a baixa, `app/docs/BACKLOG.md:1591`.

Para a tabela seguinte, as condições documentais são:

- **T:** REGISTRO-TELA determina a saída quando o sítio passa a ler o juiz. A O31 manda agrupar as baixas por pergunta. `app/docs/TICKETS.md:1104`, `app/docs/CORTES.md:394`.
- **F:** a regra de dobra é disciplinada pela L-086. Uma condição de saída específica para as duas entradas remanescentes está [nao verificado]. `app/docs/LEIS.md:120`.
- **P:** a porta sai quando o smoke headless a clicar. `app/core/juizes.py:1065–1072`, `app/docs/TICKETS.md:1132`.

As quatro faltas indicadas por **1–4** abaixo correspondem à medição de frota, resultado literal, contador no mesmo commit e RELATO com reversão. Para cada linha, esses requisitos cumulativos estão [nao verificado]. [nao verificado]

### Os 24 SUPERADOS do laudo, ainda registrados

Mantive a identificação semântica do laudo e conferi separadamente as condições de baixa. Nos casos reancorados ou com cura parcial, a ressalva aparece expressamente.

| ID atual (original) | Registro | Condição escrita e função real identificada | Condições faltantes |
|---|---|---|---|
| Tela-01 (01) | app/core/juizes.py:771 | T. LED consulta `turno_aberto_de`, app/colaboradores/painel_cell.py:68–70. Última batida continua consultada para exibição. Pedido histórico de baixa em app/docs/RELATO-ARQUIVO.md:16338. | 1–4 |
| Tela-04 (05) | app/core/juizes.py:783 | T. Badge lê lavra/fila, app/core/context_processors.py:131–152. | 1–4 |
| Tela-14 (16) | app/core/juizes.py:803 | T. `bloqueios_para_fechar` lê janela e partição, app/chamados/services/fila_por_causa.py:349–379. | 1–4 |
| Tela-20 (23) | app/core/juizes.py:815 | T. PDF formata ranking recebido, app/relatorios/views.py:1740–1749. | 1–4 |
| Tela-32 (36) | app/core/juizes.py:839 | T. Prontidão consulta `janela_anterior` e `classificar_export`, app/inteligencia/calculadores.py:181–210. Registro histórico em app/docs/RELATO-ARQUIVO.md:16341. | 1–4 |
| Tela-33 (37) | app/core/juizes.py:841 | T. Fechamento lê janela e serviço de fechamento, app/ponto/views.py:1002–1027. | 1–4 |
| Tela-46 (52) | app/core/juizes.py:883 | T. API arredonda resultado recebido do espelho, app/api/views.py:1411–1415. | 1–4 |
| Tela-47 (53) | app/core/juizes.py:888 | T. Calendário consome D4, app/colaboradores/services/calendario.py:719–720,779–780. Registro expressamente reancorado à espera da L-118, app/core/juizes.py:885–889. | 1–4 |
| Tela-49 (55) | app/core/juizes.py:899 | T. Drawer lê contexto do calendário, app/colaboradores/services/drawer.py:115–127. Registro assinala cura incompleta, app/core/juizes.py:898. | 1–4 |
| Tela-53 (59) | app/core/juizes.py:910 | T. Espelho consome D4, app/ponto/services/espelho.py:174–185. Reancoragem explícita, app/core/juizes.py:907–911. | 1–4 |
| Tela-57 (63) | app/core/juizes.py:939 | T. PDF consome resumo e totais do espelho, app/relatorios/pdf_espelho.py:240–248,292. | 1–4 |
| Tela-75 (82) | app/core/juizes.py:981 | T. Lê fechamentos da competência corrente por empresa, app/inteligencia/views.py:113–124. | 1–4 |
| Tela-78 (85) | app/core/juizes.py:987 | T. Consome `PlacarNavbar`, app/inteligencia/views.py:101–105 e app/core/management/commands/lavrar_badge_navbar.py:80–83. | 1–4 |
| Tela-80 (87) | app/core/juizes.py:991 | T. Produtor lê grade e contagem comum, app/inteligencia/calculadores.py:126–153. | 1–4 |
| Tela-84 (91) | app/core/juizes.py:999 | T. View lê `ultimo_lavrado`, app/api/views_mensageria.py:1687–1711. Corte da fase em app/docs/PROMPTS.md:1686. Baixa expressamente aguardando O141/L-118 em app/docs/BACKLOG.md:1972. | 1–4 |
| Tela-86 (93) | app/core/juizes.py:1003 | T. Impressão localiza docstring. Serviço de histórico efetivo em app/api/views_mensageria.py:2176–2215. | 1–4 |
| Tela-87 (94) | app/core/juizes.py:1005 | T. Repassa chamados vivos do histórico, app/api/views_mensageria.py:2211–2213. | 1–4 |
| Tela-88 (95) | app/core/juizes.py:1007 | T. Classe e delta vêm do juiz, app/api/views_mensageria.py:559–560, app/chamados/juizes.py:2282–2300. | 1–4 |
| Tela-95 (104) | app/core/juizes.py:1027 | T. Rota antiga redireciona, app/escala/views.py:663–672. | 1–4 |
| Tela-96 (105) | app/core/juizes.py:1029 | T. `competencias_recentes` lê `janela_anterior`, app/holerite/matriz.py:24–49. Universo multiempresa [nao verificado]. | 1–4 |
| Tela-100 (109) | app/core/juizes.py:1037 | T. View consulta autoridade de vencimento, app/relatorios/views.py:425–427. | 1–4 |
| Tela-105 (114) | app/core/juizes.py:1047 | T. Relatório lê `afastamentos_no_dia`, app/relatorios/views.py:462–478. | 1–4 |
| Feriado-02 (04) | app/core/juizes.py:505 | F. Ramos consultam `_feriado_dobra_no_dia`, app/ponto/motor_calculo_v2.py:1017–1037,3383–3407,3557–3575. | 1–4 |
| Feriado-03 (05) | app/core/juizes.py:506 | F. Comercial consulta `_feriado_dobra_no_dia`, app/ponto/motor_calculo_v2.py:3646–3673. | 1–4 |

Há cortes de obra adicionais para a migração do calendário e do espelho, `app/docs/PROMPTS.md:1776,1779–1783,1842`, com pousos registrados em `app/docs/RELATO-ARQUIVO.md:48021,47968`. Uma condição literal de baixa por entrada, acompanhada da medição exigida pela L-118, permanece [nao verificado].

Para Feriado-02 e 03 existe um selo AST que exige zero violações e pelo menos quatro chamadas guardadas, com mutantes que mordem. `app/ponto/tests/test_selo_l086_feriado_previsto_nao_dobra.py:385–425`. O universo da medida desse selo é código. A medição da frota inteira e o nascimento do contador no commit da baixa estão [nao verificado].

**Baixáveis sem nova pergunta pela L-118 entre esses 24: zero demonstrados.** `app/docs/LEIS.md:141`.

### Portas cobertas e suas condições de baixa

Incluo as duas citadas no laudo e as duas descobertas nesta leitura.

| ID atual | Condição | Evidência de cobertura | Condições faltantes para L-118 |
|---|---|---|---|
| Portas-01 | P | Smoke do fio/geofence, app/core/tests/test_smoke_chromium_fio_geofence.py:159–175. | 1–4 |
| Portas-27 | P | Clique de editar ausência, POST capturado e persistência, app/core/tests/test_smoke_clique_ausencia_efeito.py:96–107,158–169,210–217. | 1–4 |
| Portas-40 | P | Clique no plano de folgas e gravação, app/folha/tests/test_raiz_disputa_col476.py:75–89,154–178,222–234. | 1–4 |
| Portas-110 (original 111, fora do meu recorte) | P | Smoke de edição de sindicato, app/core/tests/test_smoke_clique_sindicato_p5h.py:139–181. Cadastro novo também está registrado na mesma entrada, app/core/juizes.py:1183. Sua cobertura está [nao verificado]. | Cobertura integral, 1–4 |

O censo existente é a função real que identifica as portas. Sua contagem de smoke utiliza o nome ou prefixo textual da rota. `app/core/portas_da_tela.py:130–151`. O clique específico foi verificado nos testes citados. Medição atual do universo humano pelo censo, resultado de execução e contador da condição de baixa estão [nao verificado].

## 4. O selo que guarda a contagem

| Família | Guarda atual | Contagem | Achado |
|---|---|---:|---|
| Tela | `test_o_contador_e_o_tamanho_da_lista`, app/core/tests/test_contract_juiz_tela.py:56–90 | 108 | Teto 110, folga de 2. |
| Feriado/prazo | `test_o_contador_e_o_tamanho_da_lista`, app/ponto/tests/test_contract_juiz_feriado.py:96–110 | 11 | Teto 15, folga de 4. |
| Portas | `test_MORDE_a_familia_existe_com_juiz`, app/core/tests/test_contract_portas.py:15–17 | 123 | Exige quantidade maior que 100. Uma lista com 100 portas faria esse teste falhar. |

Há três limitações concretas:

- O contador geral devolve o tamanho do registro, `app/core/juizes.py:1511–1517`. Portanto, as comparações com `len(pend)` acompanham automaticamente as remoções.
- Os selos de existência verificam a impressão textual. Uma impressão preservada após migração pode passar pelo teste. `app/core/tests/test_contract_juiz_tela.py:34–39`, `app/ponto/tests/te

[truncado em 20000 de 21326 caracteres]

## 19/12 02:50 · sessao b4b7f0b103d7 · - · - · origem=Ronald (tmux)

**Portas atuais 103–123:** 19 anteriormente inconclusivas, com 18 VÁLIDAS e 1 SUPERADA. Duas já examinadas pelo laudo. Registro em `app/core/juizes.py:1176–1196`.

| Porta | Sítio | Conclusão | Prova |
|---|---|---|---|
| 103 | `app/colaboradores/views.py:153` | VÁLIDO | Grava isenção na linha 184. |
| 104 | `app/colaboradores/views.py:693` | VÁLIDO | Vincula posto na linha 710. |
| 105 | `app/colaboradores/views.py:723` | VÁLIDO | Remove posto na linha 737. |
| 106 | `app/colaboradores/views.py:943` | VÁLIDO | Grava estado ativo na linha 960. |
| 107 | `app/colaboradores/views.py:613` | VÁLIDO | Cria ou edita praça nas linhas 635–638. |
| 108 | `app/core/views_config.py:156` | VÁLIDO | Importa feriados na linha 167. O smoke do formulário exclui expressamente outras portas em `app/core/tests/test_smoke_clique_feriado_form.py:157–169`. |
| 109 | `app/core/views_config.py:483` | SUPERADO | Recusa POST nas linhas 489–495. Formulário somente GET em `app/templates/core/config/parametros.html:8,23`. |
| 110 | `app/core/views_config.py:261` | Amostra anterior, cobertura parcial | Edição por clique comprovada em `app/core/tests/test_smoke_clique_sindicato_p5h.py:139–169`. Cadastro novo usa POST direto nas linhas 173–181. |
| 111 | `app/inteligencia/views.py:419` | VÁLIDO | Atualiza alerta na linha 424. |
| 112 | `app/inteligencia/views.py:432` | VÁLIDO | Atualiza todos na linha 437. |
| 113 | `app/core/views.py:1088` | VÁLIDO | Grava aceite na linha 1096. |
| 114 | `app/core/views.py:468` | VÁLIDO | Grava conclusão na linha 484. |
| 115 | `app/core/views.py:1105` | VÁLIDO | Salva contato na linha 1126. |
| 116 | `app/core/views.py:1059` | VÁLIDO | Salva permissões na linha 1080. |
| 117 | `app/core/views.py:1028` | VÁLIDO | Salva selfie nas linhas 1049–1051. |
| 118 | `app/ponto/views.py:261` | VÁLIDO | Registra batida na linha 368. Teste de navegador intercepta API distinta em `app/ponto/tests/test_camera_alternativa_previa.py:59–64,112–127`. |
| 119 | `app/ponto/views.py:3300` | VÁLIDO | Designa cobertura na linha 3311. |
| 120 | `app/ponto/views.py:3157` | VÁLIDO | Anexa foto na linha 3165. Chamador atual de tela [nao verificado]. |
| 121 | `app/ponto/views.py:444` | VÁLIDO | Aprova ou apaga batida nas linhas 482–490. |
| 122 | `app/ponto/views.py:2026` | VÁLIDO | Grava negativa na linha 2050. |
| 123 | `app/ponto/views.py:3416` | VÁLIDO, amostra anterior | Regulariza turno na linha 3478. |

Smokes específicos das portas válidas acima [nao verificado].

**109, baixa sem pergunta bloqueada.** Corte da retirada dos parâmetros em `app/docs/PROMPTS.md:358` e `app/docs/CORTES.md:408`. DIFF histórico de dinheiro zero, 568 colaboradores × 24 campos, registrado em `app/docs/RELATO-ARQUIVO.md:30151–30165,30193–30216`. Medição atual da condição específica da porta pela função real do censo, contador específico no mesmo commit e frase de reversão no RELATO [nao verificado]. O selo de parâmetros mede outra condição em `app/core/tests/test_contract_configuracao_nao_mente.py:230–254`.

**Selo de portas:** `app/core/tests/test_contract_portas.py:15–27` exige mais de 100 pendentes, impressão existente e ordem. Permite o registro desatualizado de uma view que recusa POST. O próprio censo detecta POST por sintaxe em `app/core/portas_da_tela.py:55–77` e smoke por correspondência textual na linha 151.

## 19/12 02:50 · sessao a9f01ddc1697 · - · - · origem=Ronald (tmux)

**Medição pronta para o dossiê, sem execução.**

- Medir ausências aprovadas pelo `datas_de_abono_com_batidas`, sobre `ausencias_vigentes`, recortando pela `janela_fechamento` de cada empresa. Contar lançamentos, colaboradores distintos e pares colaborador/dia de turno. `app/ponto/services/ausencia.py:251`, `app/ponto/turnos.py:3474`, `app/ponto/janelas.py:66`
- A atribuição histórica por porta é parcial. Resolver avulso e lote compartilham trilha, PWA e API compartilham produtor, aprovação individual e lote compartilham transição. Os eventos específicos permitem identificar Haiku, edição pelo DP e aprovação individual com confirmação. `app/ponto/services/veredito_celula.py:532`, `app/ponto/services/ausencia.py:720`, `app/ponto/services/ausencia.py:1167`, `app/core/views_ia.py:1007`, `app/ponto/views.py:3067`, `app/ponto/views.py:2882`
- O script agregado enviado ao agente principal usa as funções reais e transação PostgreSQL somente leitura, seguindo o envelope da casa. `bin/sonda_leitura.sh:4`, `app/chamados/tests/cef_c3_sonda.py:22`
- Exportação vigente e divergência do TXT podem ser consultadas pelas respectivas autoridades. A responsabilidade financeira do abono e os números por porta em novembro e dezembro permanecem [nao verificado]. `app/folha/export.py:668`, `app/folha/export.py:743`
- Os itens 1–5 da fila têm evidência técnica para a fatia 2. Os itens 6–8 abrangem a mecânica comum dos contadores e mensageria, indicada como esmeril no anexo x_3. `app/ponto/services/ausencia.py:267`, `app/ponto/services/ausencia.py:75`, `app/ponto/views.py:3679`, `app/ponto/turnos.py:2922`, `app/ponto/services/vigia_ausencia.py:54`, `app/pautas/semanal.py:245`, `app/api/views_mensageria.py:1441`

Nenhum arquivo criado, alterado ou apagado.

## 19/12 02:49 · sessao dd1f57e74799 · - · - · origem=Ronald (tmux)

**Censo concluído na cópia.** O nascimento de `Ausencia` converge em `criar_ausencia`, mas aprovação, edição e cura de faixa possuem escritores próprios no mesmo serviço. O selo estrutural declara a allowlist vazia. `app/ponto/services/ausencia.py:348`, `app/ponto/services/ausencia.py:755`, `app/ponto/services/ausencia.py:1223`, `app/ponto/services/ausencia.py:1957`, `app/ponto/tests/test_chokepoint_ausencia_gate.py:52`

- **Resolver avulso e Haiku** já apresentam o aviso. **Resolver lote** já consulta o juiz, mas descarta o conteúdo das ações bem-sucedidas na resposta agregada. `app/ponto/services/veredito_celula.py:538`, `app/core/views_ia.py:1009`, `app/ponto/views.py:3654`, `app/ponto/views.py:3674`
- **Lançamento DP, aprovação individual e lote, edição de tipo/faixa e período parcial** precisam consumir o juiz no resultado dos atos bem-sucedidos. `app/ponto/views.py:2637`, `app/ponto/views.py:2876`, `app/ponto/views.py:2470`, `app/ponto/views.py:3053`, `app/ponto/views.py:2920`
- **PWA, API, anexo e reabertura** deixam a ausência aguardando decisão ou documento. O juiz retorna lista vazia para esses estados. O aviso cabe na aprovação posterior. `app/ponto/views.py:2772`, `app/api/views.py:1793`, `app/ponto/services/ausencia.py:1072`, `app/ponto/services/ausencia.py:1199`, `app/ponto/services/ausencia.py:1535`, `app/ponto/services/ausencia.py:253`
- **Commands de cura e rederivação** alteram registros existentes, podendo apresentar o aviso no stdout após aplicação bem-sucedida. `app/ponto/management/commands/curar_ausencia_sem_fim.py:50`, `app/ponto/management/commands/rederivar_minutos_h06_comp11.py:171`, `app/ponto/management/commands/rederivar_minutos_h06_comp11.py:277`
- **Regularização web e APIs, abandono provisório e declaração de falta** registram falta. **Férias** ficam explicitamente fora do predicado da fatia 1. `app/ponto/services/regularizacao.py:116`, `app/api/views.py:2878`, `app/api/views_core.py:1164`, `app/ponto/management/commands/marcar_abandono_provisorio.py:76`, `app/ponto/services/declarar_dia.py:215`, `app/ponto/services/ausencia.py:261`

Command genérico de lançamento de abono, escrita operacional externa à cópia e atribuição histórica exata por porta permanecem [nao verificado]. A auditoria registra o objeto e a transição, porém seu modelo não possui campo de rota. `app/core/models.py:285`, `app/ponto/services/ausencia.py:719`, `app/ponto/services/ausencia.py:1167`

## 19/12 02:49 · sessao 6a7f44c3e19c · - · - · origem=Ronald (tmux)

**Obras e cruzamentos**

| Obra | Cruzamento comprovado |
|---|---|
| DIA-DA-BATIDA-JUIZ-UNICO | Reaberta para zerar 48 sítios de dívida. `api/views.py` consta na catraca pelo `api_bater_ponto`. Os sítios de `turnos.py` estão classificados P/E. `app/docs/BACKLOG.md:1925`, `app/ponto/tests/test_contract_no_batida_date.py:151-159`, `:389-405`, `:445` |
| APP-MENSAGENS-MSG-0 | Compartilha `api/views.py` e `ponto/views.py`, embora trabalhe nas portas de justificativa. Há instrução explícita de espera por arquivo comum. `app/docs/BACKLOG.md:2693`, `app/docs/RELATO.md:10399` |
| BO-ROTULO-TERCEIRO-VOCABULARIO | Fatia anterior tocou `templates/ponto/partials/painel_justificativa.html` e pousou. Fatia atual trata resumo/detalhe/lista e aponta `folha/retrato_folha.py`. Arquivo compartilhado obrigatório com esta fatia [nao verificado]. `app/docs/RELATO.md:9725`, `:9807`, `:10442`, `:10484` |
| INTERVALO-PRE-ASSINALADO-CONTRATO | Refatoração no juiz `periodos_do_dia`, compartilhando `turnos.py` com MOTOR. `app/docs/BACKLOG.md:2903`, `app/docs/PROMPTS.md:4013`, `app/docs/RELATO.md:10338` |
| MOTOR-LE-O-TURNO | `turnos.py`, particularmente a atribuição da jornada que cruza meia-noite. `app/docs/BACKLOG.md:2538`, `app/docs/RELATO.md:10338` |
| COMPETENCIA-PAGA-UM-JUIZ | Já registra alteração de `ausencia.py` e selo zero SQL na competência 09. Sua fila inclui aviso ao DP com dois números para ausência criada/aprovada em competência entregue. `app/docs/RELATO.md:2638`, `:2642`, `app/docs/BACKLOG.md:2531` |

**Fila x_3**

- Entram 1–4, com reuso/custo da leitura comum, duração de travas, entrega real do aviso no lote e teste do fim indeterminado. Anexo x_3:2907. [nao verificado]
- O item 5 pede o recorte temporal explícito do mesmo juiz. O vigia atualmente mede segunda a domingo da semana anterior. Mudança da janela semanal requer medida e justificativa própria. `app/ponto/services/vigia_ausencia.py:54-75`, `CLAUDE.md:233-238`.
- Ficam no esmeril 6–8. A falha de uma ausência interrompe o contador `vigia_ausencia.py:61-63`, a revisão geral captura falhas por família `app/api/views_mensageria.py:2235-2240`. Comparação semanal exclusivamente por números `app/pautas/semanal.py:245-253`. APIs perdem `ocorrencias` em `app/api/views_mensageria.py:1441-1443`, `:2245-2246`. Rótulos obsoletos em `:1424`, `:1445`, `mensageria/nucleo/ferramentas.py:916-917`, `:1680`, `:1685`, `mensageria/nucleo/core_client.py:207`. Cron atual documentado em `app/config/crons.py:789`.
- Item 9: quatro leitores indiretos encontrados em `mensageria/nucleo/core_client.py:206-208`, `:287-289`, `mensageria/nucleo/ferramentas.py:929-937`, `:1675-1692`. Correspondência literal com os quatro omitidos do laudo [nao verificado].
- Item 10: usar referência ao aval raspado em `app/docs/PROMPTS.md:3418`, sem reproduzir o literal pessoal.

**Leis:** L-001 origem, L-002 testemunha lê, L-004 escopo, L-007 escritor único, L-025 universo, L-085 jornada pertence ao início, L-099 dados para lista do admin, L-110 casos pela regra, L-113 ausência de trava financeira (`app/docs/LEIS.md:59`, `:60`, `:62`, `:65`, `:76`, `:119`, `:124`, `:138`, `:160`). B-B21 determina abono apenas do previsto descoberto (`app/docs/PROMPTS.md:1370`). O aval do aviso informativo consta em `:3418`, `:3927`.

**Zero perguntas de lei.** A falha técnica da consulta é tratada no mesmo atomic da fatia 1, decisão documentada em `app/docs/RELATO.md:6032`, `:6037` e selada em `app/ponto/tests/test_veredito_view.py:164`, `:194`, `app/core/tests/test_haiku_cirurgico.py:176`. A existência de marcas nunca recusa a operação.

O critério abaixo de dez colaboradores e sem dinheiro errado exportado está em `CLAUDE.md:233-238`. A classificação mão única está em `:159-174`. Template base, service worker ou `static/js/` exigem smoke de clique nas duas cascas pela L-072, `app/docs/LEIS.md:101`. Nenhum desses arquivos é necessário pelo desenho com os retornos já existentes.

## 19/12 02:48 · sessao 1f68ab01300f · - · - · origem=Ronald (tmux)

Portas 83–102: **20 VÁLIDOS, 0 SUPERADOS, 0 PORTAS COBERTAS**, sendo 19 novas conclusões e uma já confirmada pelo laudo. `app/core/juizes.py:1156–1175`.

| Atual | Sítio lido | Prova |
|---:|---|---|
| 83 | `app/colaboradores/views.py:3115` | Cria regularização, linha 3150. |
| 84 | `app/colaboradores/views.py:1566` | Executa desligamento, linha 1573. |
| 85 | `app/colaboradores/views.py:1545` | Executa reativação, linha 1556. |
| 86 | `app/core/views.py:272` | Troca senha, linha 292. |
| 87 | `app/colaboradores/views.py:1747` | Salva conta, linha 1774. |
| 88 | `app/colaboradores/views.py:1702` | Define senha temporária, linha 1722. |
| 89 | `app/colaboradores/views.py:1660` | Dispara onboarding, linha 1669. |
| 90 | `app/colaboradores/views.py:2268` | Cria linha de transporte, linha 2281. |
| 91 | `app/colaboradores/views.py:1603` | Altera perfil, linha 1613. |
| 92 | `app/colaboradores/views.py:1637` | Reseta onboarding, linha 1649. |
| 93 | `app/colaboradores/views.py:1729` | Alterna acesso, linha 1737. |
| 94 | `app/colaboradores/views.py:1490` | Salva posto, linha 1516. |
| 95 | `app/colaboradores/views.py:2021` | Cancela benefício, linha 2028. |
| 96 | `app/colaboradores/views.py:1964` | Cria benefícios em lote, linha 1993. |
| 97 | `app/colaboradores/views.py:1913` | Cria benefício, linha 1940. |
| 98 | `app/colaboradores/views.py:2205` | Conclui solicitação, linha 2246. |
| 99 | `app/colaboradores/views.py:2119` | Registra solicitação, linha 2148. |
| 100 | `app/colaboradores/views.py:2309` | Salva configuração VA, linha 2325. |
| 101 | `app/colaboradores/views.py:1680` | Grava onboarding em massa, linha 1691. |
| 102 | `app/colaboradores/views.py:540` | Atualiza e cadastra empresa, linhas 576 e 587. Já confirmado pelo laudo. |

Todas mantêm rotas de escrita (`app/colaboradores/urls.py:28–29,51–80,87`; `app/core/urls.py:25`). Chamadores de tela de 95 e 101 [nao verificado]. Smoke específico e execução atual [nao verificado], após busca dos testes segundo `app/core/portas_da_tela.py:101–106`. O reconhecimento de prefixos pelo censo (`app/core/portas_da_tela.py:151`) pode atribuir cobertura sem clique específico.

## 19/12 02:48 · sessao 2e5196a158a8 · - · - · origem=Ronald (tmux)

Portas atuais 62–82, em `app/core/juizes.py:1135–1155`: **21 válidas no critério estático do censo, incluindo as três já decididas pelo laudo (70, 75, 78)**.

Os 18 casos sem conclusão foram verificados. Nenhum smoke de clique específico foi demonstrado. A execução dos testes e o uso humano atual permanecem [nao verificado]. [nao verificado]

Duas ressalvas de classificação:

- 63, `ver_holerite_erro`, recebe beacon automático e grava auditoria. `app/holerite/views.py:1361–1385`, `app/templates/holerite/ver.html:86–108`.
- 64, `drawer_celula`, lê o parâmetro POST `modo` exclusivamente para renderização. `app/holerite/views.py:414–432,457–458,501–545`. Ambos permanecem reconhecidos pelo critério estático do censo, que considera a presença de `request.POST`. `app/core/portas_da_tela.py:55–62`; `app/docs/CENSO_PORTAS.md:87–88`.

As provas individuais e os respectivos formulários foram encaminhados ao agente principal. Nenhuma baixa demonstrada nesta fatia.

## 19/12 02:47 · sessao 85154cb14aaf · - · - · origem=Ronald (tmux)

Portas atuais 01–31, conforme `app/core/juizes.py:1074–1104`.

- 5 com conclusão anterior: 01 COBERTA, 02, 03, 26, 28 VALIDAS.
- 26 inconclusivas reavaliadas: **25 VALIDAS, 1 PORTA COBERTA, 0 SUPERADAS**.

| família | pergunta/sítio | arquivo:linha lido | conclusão | prova |
|---|---|---|---|---|
| Portas 04 | detalhe_chamado_local | app/chamados/views.py:389–404 | VALIDO | POST roteador, app/chamados/urls.py:15 |
| Portas 05 | conferir_data_pergunta | app/chamados/views.py:1325–1351 | VALIDO | chama conferir_data_do_fato, app/chamados/urls.py:19 |
| Portas 06 | adicionar_followup | app/chamados/views.py:304–335 | VALIDO | POST GLPI, app/chamados/urls.py:13 |
| Portas 07 | abrir_chamado | app/chamados/views.py:147–172 | VALIDO | POST abertura, app/chamados/urls.py:11 |
| Portas 08 | arquivar_chamado | app/chamados/views_arquivar.py:26–48 | VALIDO | POST silencia, app/chamados/urls.py:29 |
| Portas 09 | arquivar_lote | app/chamados/views_arquivar.py:105–135 | VALIDO | POST corte de idade, app/chamados/urls.py:31 |
| Portas 10 | cobrar_dia_view | app/chamados/views_cobrar.py:326–350 | VALIDO | POST cobrar_dia, app/chamados/urls.py:35 |
| Portas 11 | cobrar_massa | app/chamados/views_cobrar.py:61–81 | VALIDO | POST seleção cobrança, app/chamados/urls.py:34 |
| Portas 12 | abrir_chamado_rapido | app/chamados/views.py:996–1026 | VALIDO | Abre/anexa mensagem, app/chamados/urls.py:43 |
| Portas 13 | fio_colaborador | app/chamados/views.py:694–709 | VALIDO | POST processar_post_fio, app/chamados/urls.py:22 |
| Portas 14 | responder_pergunta_disputa | app/chamados/views.py:1266–1321 | VALIDO | POST resposta, app/chamados/urls.py:18 |
| Portas 15 | atribuir_chamado | app/chamados/views.py:1046–1075 | VALIDO | Assume/libera responsável, app/chamados/urls.py:44 |
| Portas 16 | marcar_lidos_colaborador | app/chamados/views.py:1177–1189 | VALIDO | POST na tela, app/templates/chamados/meu_atendimento.html:170 |
| Portas 17 | regularizacao_colab_responder | app/chamados/views_regularizacao.py:192–230 | VALIDO | Recusa/confirma/materializa, app/chamados/urls.py:57 |
| Portas 18 | regularizacao_enviar | app/chamados/views_regularizacao.py:158–188 | VALIDO | Envia lote, app/chamados/urls.py:56 |
| Portas 19 | validar_inline | app/chamados/views_cobrar.py:145–174 | VALIDO | POST validação, app/chamados/urls.py:36 |
| Portas 20 | flip_batida_view | app/ponto/views.py:3523–3531 | VALIDO | Teste verifica botão clicável e action, submissão [nao verificado]. app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:421–429,674 |
| Portas 21 | aprovar_lote_justificativas | app/ponto/views.py:1841–1871 | VALIDO | POST ids/aprovação, app/ponto/urls.py:41 |
| Portas 22 | aprovar_justificativa | app/ponto/views.py:1999–2007 | VALIDO | Aprovação individual, app/ponto/urls.py:40 |
| Portas 23 | veredito_celula_view | app/ponto/views.py:3601–3638 | VALIDO | POST colab/datas e resolver_horario, app/ponto/urls.py:58 |
| Portas 24 | materializar_saida_retroativa | app/ponto/views.py:3369–3403 | VALIDO | POST hora/motivo, app/ponto/urls.py:44 |
| Portas 25 | rejeitar_lote_justificativas | app/ponto/views.py:1954–1979 | VALIDO | POST rejeição, app/ponto/urls.py:42 |
| Portas 27 | editar_ausencia | app/ponto/views.py:3012–3040 | PORTA COBERTA | `test_salvar_atestado_como_falta_atualiza_efeito_chips_e_painel`: clique Chromium captura POST específico, client comprova persistência. app/core/tests/test_smoke_clique_ausencia_efeito.py:96–107,158–169,210–217 |
| Portas 29 | cancelar_ausencia_lote | app/ponto/views.py:2524–2558 | VALIDO | Decisão rejeitada/cancelamento, app/ponto/urls.py:56 |
| Portas 30 | rejeitar_ausencia | app/ponto/views.py:2927–2954 | VALIDO | POST rejeição, app/ponto/urls.py:76 |
| Portas 31 | anexar_documento_ausencia | app/ponto/views.py:2233–2255 | VALIDO | POST arquivo, app/ponto/urls.py:73 |

A pergunta comum consta em `app/core/juizes.py:1070–1072`. Nas portas válidas, o smoke de clique específico permanece [nao verificado] após busca pelas famílias enumeradas em `app/core/portas_da_tela.py:101–106`. Uso atual, execução atual dos testes e oferta humana atual das portas 08 e 09 estão [nao verificado]. A porta 27 possui histórico de flake documentado em `app/docs/RELATO.md:2960,3210`.

## 19/12 02:47 · sessao 947cde8c1c48 · - · - · origem=Ronald (tmux)

Tela tem 108 registros e feriado/prazo tem 11. Os dois inconclusivos de tela permanecem válidos, totalizando 86 válidos e 22 superados. Feriado/prazo tem 9 válidos e 2 superados. `app/core/juizes.py:494–515,770–1062`.

| família | pergunta | arquivo:linha lido | conclusão | prova |
|---|---|---|---|---|
| tela-52 | Score atual | `app/inteligencia/resumo.py:10–15` | VALIDO | Seleciona autonomamente o último score gravado. Pergunta ainda em SEM_JUIZ (`app/core/juizes.py:766–768`). L-111 mantém a dívida enquanto existir o sítio (`app/docs/LEIS.md:139`). |
| tela-58 | Competência da tela | `app/relatorios/views.py:1225–1256,1285` | VALIDO | Default e seleção de mês/ano civis. O serviço de PDF já respeita as datas explícitas ou o juiz da janela (`app/relatorios/services.py:243–248`). |

Nenhum dos 24 superados demonstrou conjuntamente as condições necessárias à baixa sem pergunta. `app/docs/LEIS.md:141`. As evidências individuais e os cortes históricos encontrados foram encaminhados ao agente principal.

## 19/12 02:47 · sessao fa97cfee5ccd · - · - · origem=Ronald (tmux)

Portas atuais 32–62, `app/core/juizes.py:1105–1135`: 31 registros, dos quais três já amostrados pelo laudo (35, 44, 57).

Das 28 inconclusivas, 27 são **VÁLIDO** e uma **PORTA COBERTA**, a 40 (`plano_folgas_toggle`). O smoke clica e captura o POST, reenvia-o e confirma a gravação. `app/folha/tests/test_raiz_disputa_col476.py:75–89,154–178,222–234`; `app/templates/escala/plano_folgas.html:195–203,238–249`.

Total da faixa: 30 válidas, uma coberta. Resultado atual da execução dos testes e uso humano [nao verificado]. Evidências individuais encaminhadas ao agente principal. [nao verificado]

## 19/12 02:46 · sessao d6a81d050f0f · REGISTRO-LIMPO · leitura · origem=Code

RESUMO: achado 9 | proximo: rodar as sondas parciais em leitura e encaminhar os deltas restantes à sombra | onde: app/docs/CORTES.md:724

Das 18 dívidas, 9 admitem medição parcial pela autoridade existente. Execução, tempo de processamento, hash da cópia, FP/FN e impacto financeiro em produção [nao verificado].

| linha | obra | medida no script? | se nao, por que e onde se mede (sombra com motor, reproducao de porta, trilha inexistente) |
|---|---|---|---|
| 2079 | V3-ALIMENTACAO-VAZIA | Não | Sombra com motor e lavratura. `app/ponto/calculador/alimentacao.py:416`, `app/ponto/services/dia_pago.py:394` |
| 2091 | MODO-COMUM-PASSE-LIVRE-PELO-DIA | Parcial | Retenção pela vigência reconstruível da trilha. `app/colaboradores/views.py:191`, `app/folha/export.py:1356` |
| 2135 | REG-EXTERNA-FATO-DE-CHAO | Parcial | Exposição de batidas institucionais posteriores ao TXT vigente. Pauta e diferença financeira exigem reprodução. `app/chamados/services/regularizacao_ext.py:67`, `app/folha/export.py:668` |
| 2137 | NOTURNO-A-ACHADOS-OPUS-V10B | Não | Sombra com motor, recortes e pontas efetivas. `app/ponto/motor_calculo_v2.py:1950`, `:2663` |
| 2139 | PARTIDO-HE-NOTURNA-SAIDA-BRUTA | Não | Sombra com motor. O juiz precisa dos insumos por período. `app/ponto/motor_calculo_v2.py:430`, `:1127` |
| 2141 | INTERVALO-12X36-PAUSA-ENTRE-PARES | Não | Sombra com motor. `app/ponto/motor_calculo_v2.py:3072` |
| 2151 | E1-PREVISAO-24H | Parcial | Cadeia do DNA superior a 24 h e validação de intervalo dos tipos atuais. Veredito integral pendente. `app/escala/utils.py:354`, `app/escala/models.py:625`, `:1782` |
| 2155 | E1-INTERMITENTE-PAR-LONGO | Parcial | Pares fechados superiores a 24 h. Faixa até 26 h autorizada. `app/ponto/turnos.py:390`, `:1440`, `app/docs/CORTES.md:721` |
| 2163 | MESA-VALIDA-SEM-BATIDA | Parcial | Aplicação declarada com slot atualmente sem testemunha. Retorno histórico da porta exige reprodução. `app/chamados/services/materializacao.py:968`, `app/chamados/juizes.py:756` |
| 2170 | PORTA-DO-RESOLVER-CONFERE-OFERTA | Não | Reprodução do POST. Oferta histórica [nao verificado]. `app/ponto/services/veredito_celula.py:349`, `app/colaboradores/services/calendario.py:96` |
| 2358 | FDS-C6-ESC12-SAIDA-NA-PAUSA | Parcial | Turno aberto com saída absorvida pelo template, em folga cujo DNA não contém pausa. `app/ponto/turnos.py:1217`, `:1363` |
| 2405 | INVENTARIO-CLASSES-SEM-OBRA-T2 | Parcial | ESC-12 e AUS-03 no 12x36. CMP-14 exige sombra com motor. `app/escala/utils.py:1274`, `app/ponto/motor_calculo_v2.py:3756` |
| 2410 | RELAVRA-11-DOS-50 | Não | Reprodução da relavratura, foto e reversão em sombra. `app/ponto/management/commands/recalcular_fechamento.py:57`, `:130` |
| 2416 | E4D-CONTRATO-ATO-FUTURO | Sim | Divergência entre horizontes do juiz real e da tarefa. `app/chamados/models.py:5023`, `app/chamados/services/tarefa_do_dia.py:387` |
| 2475 | INVALIDAR-PREVISTO-ALCANCA-EXPORTADA | Não | Reprodução da invalidação. Trilha específica da alteração do carimbo ausente nesse escritor. `app/ponto/services/fechamento.py:2019`, `app/escala/signals.py:137` |
| 2512 | PORTA-EXPORT-FOTO-NAO-INVALIDA | Não | Reprodução da porta em sombra com nova medição dos insumos. `app/folha/porta_export.py:540`, `:784`, `:1367` |
| 2536 | V2-I2-FILA | Não | Sombra com motor, testemunhas e esmeril. `app/ponto/motor_calculo_v2.py:1127`, `app/ponto/services/esmeril_espelho.py:155` |
| 2596 | E4B-FILA-OPUS-C14 | Parcial | Planejamento real da recusa, com `executar=False`. Escrita da Pauta e backfill exigem reprodução. `app/chamados/services/disputa_emissao.py:2082`, `app/chamados/services/fecho_runtime.py:118` |

O campo `exportada_errada` fica `nao_medido`. O juiz `txt_vigente_x_gravado` compara o TXT vigente com o gravado atual. A atribuição da divergência à causa e aos insumos da exportação permanece [nao verificado]. `app/folha/export.py:743`, `app/docs/CORTES.md:724`.

```python
# REGISTRO-LIMPO — medida em leitura, pelo bin/sonda_leitura.sh.
# Universo integral: app/ponto/services/fechamento.py:505.
# Estratificação: app/docs/CORTES.md:724.
# Comps 10, 11 e 12; períodos históricos e anteriores quando pertinentes.
# Contagens parciais têm o recorte explícito em obs.
# Minutos financeiros, erro causal no TXT e FP/FN: [nao verificado].

import io
import logging
from collections import defaultdict
from contextlib import redirect_stdout, redirect_stderr
from copy import copy
from datetime import date, timedelta
from functools import lru_cache

from django.db.models import Q, Prefetch
from django.utils import timezone

logging.disable(logging.CRITICAL)

AGORA = timezone.now()
HOJE = timezone.localtime(AGORA).date()
UM_DIA = timedelta(days=1)
BASE = {(2026, m) for m in (10, 11, 12)}


@lru_cache(maxsize=1)
def exportacoes_vigentes():
    # anotar_vigencia(regs): app/folha/models.py:203.
    # competencia_entregue(empresa_id, mes, ano, registro=False,
    #     *, exportacoes=None): app/folha/export.py:668.
    from folha.models import ExportacaoDominio, anotar_vigencia
    from folha.export import competencia_entregue

    registros = anotar_vigencia(list(
        ExportacaoDominio.objects.only(
            "pk", "empresa_id", "mes", "ano",
            "gerado_em", "invalidada_em",
        )
    ))
    grupos = defaultdict(list)
    for r in registros:
        grupos[(r.empresa_id, r.mes, r.ano)].append(r)

    vigentes = {}
    for chave, regs in grupos.items():
        vig = competencia_entregue(
            *chave, registro=True, exportacoes=regs
        )
        if vig is not None:
            vigentes[chave] = vig
    return vigentes


def periodos_exportados():
    comps = {
        (ano, mes)
        for _, mes, ano in exportacoes_vigentes()
        if ano == 2026
    }
    anteriores = {
        date(ano, mes, 1) - UM_DIA
        for ano, mes in comps
    }
    return comps | {(d.year, d.month) for d in anteriores}


class Competencia:
    def __init__(self, ano, mes):
        # universo_da_competencia(mes, ano, empresa_id=None):
        # app/ponto/services/fechamento.py:505.
        # janela_fechamento(mes, ano, empresa=None):
        # app/ponto/janelas.py:64.
        from ponto.services.fechamento import universo_da_competencia
        from ponto.janelas import janela_fechamento

        self.ano = ano
        self.mes = mes
        self.colabs = list(
            universo_da_competencia(mes, ano)
            .select_related("empresa").order_by("pk")
        )
        self.por_id = {c.pk: c for c in self.colabs}
        self.ids = list(self.por_id)
        self.janelas = {}
        self.grupos = defaultdict(list)
        self._cargas = {}

        for c in self.colabs:
            janela = janela_fechamento(mes, ano, c.empresa)
            self.janelas[c.pk] = janela
            self.grupos[janela].append(c)

        if self.ids:
            self.ini = min(i for i, _ in self.grupos)
            self.fim = max(f for _, f in self.grupos)

    def contem(self, cid, dia):
        if dia is None or cid not in self.janelas:
            return False
        ini, fim = self.janelas[cid]
        return ini <= dia <= fim

    def cargas(self):
        # CargaDaJanela(colaboradores, ini, fim, *, dias_anteriores=0):
        # app/ponto/turnos.py:3304.
        from ponto.turnos import CargaDaJanela

        for janela, cs in self.grupos.items():
            ini, fim = janela
            if janela not in self._cargas:
                self._cargas[janela] = CargaDaJanela(cs, ini, fim)
            yield ini, fim, cs, self._cargas[janela]


def perguntas_da_competencia(ctx, **filtros):
    # Identidade e campos: app/chamados/models.py:3005.
    # _dia_de_turno_da_pergunta(p): app/chamados/juizes.py:351.
    from chamados.models import PerguntaDisputa, DecisaoPergunta
    from chamados.juizes import _dia_de_turno_da_pergunta

    qs = (
        PerguntaDisputa.objects.filter(
            colaborador_id__in=ctx.ids,
            conversa=False,
            data_evento__range=(ctx.ini, ctx.fim),
            **filtros,
        )
        .select_related(
            "disputa__colaborador__empresa",
            "disputa__chamado",
            "chamado_destino",
            "celula",
        )
        .prefetch_related(Prefetch(
            "decisoes",
            queryset=DecisaoPergunta.objects.select_related(
                "absorcao_ausencia"
            ),
        ))
        .distinct()
    )
    return [
        p for p in qs
        if ctx.contem(p.colaborador_id, _dia_de_turno_da_pergunta(p))
    ]


def medir_2091(ctx):
    # LogAuditoria: app/core/models.py:285.
    # Escrita estruturada da flag: app/colaboradores/views.py:191-194.
    # isento_ponto(colab): app/core/constants.py:13.
    # motivos_retencao_celula(colab, ini, fim, hoje=None,
    #     com_dias=False): app/folha/export.py:1356.
    from core.models import LogAuditoria
    from core.constants import isento_ponto
    from folha.export import motivos_retencao_celula
    from colaboradores.services.desligamento import esta_desligado

    trilhas = defaultdict(list)
    qs = (
        LogAuditoria.objects.filter(
            modelo="Colaborador",
            objeto_id__in=ctx.ids,
            criado_em__lte=AGORA,
        )
        .filter(
            Q(valor_antes__has_key="isento_ponto")
            | Q(valor_depois__has_key="isento_ponto")
            | Q(descricao__startswith="Passe livre (isencao Art.62): ")
        )
        .order_by("objeto_id", "-criado_em", "-pk")
        .values_list(
            "objeto_id", "criado_em",
            "valor_antes__isento_ponto",
            "valor_depois__isento_ponto",
        )
    )
    for cid, quando, antes, depois in qs:
        trilhas[cid].append((
            timezone.localtime(quando).date(), antes, depois
        ))

    atingidos = set()
    indeterminados = 0

    for c in ctx.colabs:
        if esta_desligado(c):
            continue

        ini, fim = ctx.janelas[c.pk]
        ini = max(ini, c.data_admissao or ini)
        fim = min(fim, c.data_demissao or fim, HOJE - UM_DIA)

        eventos = trilhas[c.pk]
        atual = isento_ponto(c)
        estado = atual if eventos else None
        pos = 0
        dias_causa = set()
        d = fim

        while d >= ini:
            while pos < len(eventos) and eventos[pos][0] > d:
                _, antes, depois = eventos[pos]
                if (
                    type(antes) is bool
                    and type(depois) is bool
                    and estado is not None
                    and estado == depois
                ):
                    estado = antes
                else:
                    estado = None
                pos += 1

            if (
                estado is None
                or (pos < len(eventos) and eventos[pos][0] == d)
            ):
                indeterminados += 1
            elif estado != atual:
                dias_causa.add(d)
            d -= UM_DIA

        if not dias_causa:
            continue

        outro = copy(c)
        outro.isento_ponto = not atual

        _, a = motivos_retencao_celula(
            c, ini, fim, hoje=HOJE, com_dias=True
        )
        _, b = motivos_retencao_celula(
            outro, ini, fim, hoje=HOJE, com_dias=True
        )
        mudaram = (
            {r["data"] for r in a} ^ {r["data"] for r in b}
        ) & dias_causa

        atingidos.update((c.pk, d) for d in mudaram)

    # Completude da trilha best-effort: [nao verificado].
    return atingidos, f"retencao_trilha_condicional,indet={indeterminados}"


def medir_2135(ctx):
    # RegularizacaoItemBatida: app/chamados/models.py:5521.
    # Origem institucional: app/chamados/services/regularizacao_ext.py:67.
    # Batida.criado_em: app/ponto/models.py:84.
    # dias_das_batidas_identificadas(batidas):
    # app/ponto/turnos.py:3057.
    from chamados.models import RegularizacaoItemBatida
    from ponto.turnos import dias_das_batidas_identificadas

    vigentes = exportacoes_vigentes()
    por_colab = {
        c.pk: vigentes.get((c.empresa_id, ctx.mes, ctx.ano))
        for c in ctx.colabs
    }
    ids = [cid for cid, exp in por_colab.items() if exp is not None]

    itens = RegularizacaoItemBatida.objects.filter(
        regularizacao__colaborador_id__in=ids,
        regularizacao__status__in=("confirmada", "materializada"),
        acao="adicionar",
    ).select_related(
        "regularizacao", "batida_entrada", "batida_saida"
    )

    candidatas = {}
    for item in itens:
        cid = item.regularizacao.colaborador_id
        exp = por_colab[cid]
        for b in (item.batida_entrada, item.batida_saida):
            if (
                b is not None
                and b.colaborador_id == cid
                and b.origem == "reg_externa"
                and b.criado_em > exp.gerado_em
            ):
                candidatas[b.pk] = b

    mapa = (
        dias_das_batidas_identificadas(list(candidatas.values()))
        if candidatas else {}
    )
    atingidos = set()
    marcas = 0
    sem_dia = 0

    for pk, b in candidatas.items():
        d = mapa.get(pk)
        if d is None:
            sem_dia += 1
        elif ctx.contem(b.colaborador_id, d):
            atingidos.add((b.colaborador_id, d))
            marcas += 1

    return atingidos, f"exposicao_pos_txt={marcas},sem_dia={sem_dia}"


def medir_2151(ctx):
    # celulas_do_periodo(colaborador_ids, data_ini, data_fim):
    # app/escala/alimentacao.py:54.
    # marcos_dna_periodo(colab_id, ini, fim, celulas=None):
    # app/escala/utils.py:85.
    # pausas_dna_periodo(colab_id, ini, fim, celulas=None):
    # app/escala/utils.py:28.
    # cadeia_do_dia(dia, marcos, pausas): app/escala/utils.py:354.
    # TipoEscala._validar_intervalo_dentro_do_turno(self):
    # app/escala/models.py:625, chamado em :365.
    from django.core.exceptions import ValidationError
    from escala.alimentacao import celulas_do_periodo
    from escala.models import TipoEscala
    from escala.utils import (
        cadeia_do_dia, marcos_dna_periodo, pausas_dna_periodo
    )

    cels = celulas_do_periodo(ctx.ids, ctx.ini, ctx.fim)
    grupos = defaultdict(dict)
    for chave, cel in cels.items():
        grupos[chave[0]][chave] = cel

    atingidos = set()
    tipos = set()
    sem_cadeia = 0

    for cid, mapa in grupos.items():
        ini, fim = ctx.janelas[cid]
        marcos = marcos_dna_periodo(cid, ini, fim, celulas=mapa)
        pausas = pausas_dna_periodo(cid, ini, fim, celulas=mapa)

        for (_, d), cel in mapa.items():
            if not ctx.contem(cid, d) or cel.trabalha is not True:
                continue

            if cel.escala_geradora_id:
                tipos.add(cel.escala_geradora.tipo_escala_id)

            cadeia = cadeia_do_dia(
                d, marcos.get(d), pausas.get(d, ())
            )
            if not cadeia:
                sem_cadeia += 1
            elif cadeia[-1][1] - cadeia[0][1] > timedelta(hours=24):
                atingidos.add((cid, d))

    invalidos = 0
    for te in TipoEscala.objects.filter(pk__in=tipos):
        try:
            te._validar_intervalo_dentro_do_turno()
        except ValidationError:
            invalidos += 1

    return atingidos, (
        f"dna_gt24,tipos_atuais_intervalo_invalido={invalidos},"
        f"sem_cadeia={sem_cadeia}"
    )


def medir_2155(ctx):
    # CargaDaJanela.turnos(self, colab, *, ate=None):
    # app/ponto/turnos.py:3354.
    # CargaDaJanela.vinculo(self, colab, data): :3385.
    # Turno: app/ponto/turnos.py:43.
    # ENVELOPE_FECHO_SEGUNDOS: app/ponto/turnos.py:390.
    # Limiar de 24 h: app/docs/BACKLOG.md:2155.
    from escala.models import TipoEscala
    from ponto.turnos import ENVELOPE_FECHO_SEGUNDOS

    atingidos = set()
    ate_teto = acima_teto = 0

    for _, _, cs, carga in ctx.cargas():
        for c in cs:
            for t in carga.turnos(c, ate=AGORA):
                if not t.entrada or not t.saida or len(t.batidas) != 2:
                    continue
                ec = carga.vinculo(c, t.data_turno)
                if (
                    ec is None
                    or ec.tipo_escala.tipo_ciclo
                    != TipoEscala.CICLO_INTERMITENTE
                ):
                    continue

                dur = (t.saida.timestamp - t.entrada.timestamp).total_seconds()
                if dur <= 24 * 3600:
                    continue

                atingidos.add((c.pk, t.data_turno))
                if dur <= ENVELOPE_FECHO_SEGUNDOS:
                    ate_teto += 1
                else:
                    acima_teto += 1

    return atingidos, (
        f"pares_fechados,24a26_autorizados={ate_teto},"
        f"acima26_aceitos={acima_teto}"
    )


def medir_2163(ctx):
    # estado_aplicacao_pergunta(disputa, p):
    # app/chamados/services/materializacao.py:968.
    # DecisaoPergunta.composta(p, *, agora=None):
    # app/chamados/models.py:5149.
    # _decisao_materializacao_de_fato(p, hoje=None, *,
    #     carga=None, agora=None): app/chamados/juizes.py:756.
    # carga_da_tarefa(colaboradores, ini, fim, agora, *,
    #     pela_guarda=False): app/chamados/services/tarefa_do_dia.py:1259.
    # carga_da_vida(tarefa, perguntas):
    # app/chamados/services/carga_pergunta_viva.py:67.
    from chamados.models import DecisaoPergunta
    from chamados.services.materializacao import estado_aplicacao_pergunta
    from chamados.juizes import (
        _decisao_materializacao_de_fato, _dia_de_turno_da_pergunta
    )
    from chamados.services.tarefa_do_dia import carga_da_tarefa
    from chamados.services.carga_pergunta_viva import carga_da_vida

    ps = perguntas_da_competencia(
        ctx, tipo_resposta="hora", materializada_em__lte=AGORA
    )
    por_janela = defaultdict(list)

    for p in ps:
        leitura = DecisaoPergunta.composta(p, agora=AGORA)
        estado = estado_aplicacao_pergunta(p.disputa, p) or {}
        if leitura.validada_em is not None and estado.get("estado") == "aplicada": [nao verificado]
            por_janela[ctx.janelas[p.colaborador_id]].append(p)

    atingidos = set()
    n = 0

    for (ini, fim), candidatas in por_janela.items():
        ids = {p.colaborador_id for p in candidatas}
        tarefa = carga_da_tarefa(
            [ctx.por_id[cid] for cid in ids], ini, fim, AGORA
        )
        vida = carga_da_vida(tarefa, candidatas)

        for p in candidatas:
            ok, ramo, _ = _decisao_materializacao_de_fato(
                p, hoje=HOJE, carga=vida, agora=AGORA
            )
            if not ok and ramo == "slot_sem_lastro":
                atingidos.add((
                    p.colaborador_id, _dia_de_turno_da_pergunta(p)
                ))
                n += 1

    return atingidos, f"aplicada_sem_slot_atual={n}" [nao verificado]


def esc12(ctx):
    # Carimbo real da absorção: app/ponto/turnos.py:1363-1379.
    # marcos_do_template(te): app/ponto/turnos.py:1513.
    # data_local(ts): app/ponto/turnos.py:52.
    # CelulaDia.marcos_presentes(marcos): app/escala/models.py:1831.
    from ponto.turnos import marcos_do_template, data_local
    from escala.models import CelulaDia

    chaves_pausa = {
        k for par in CelulaDia.PARES_PAUSA_DNA for k in par
    }
    atingidos = set()

    for _, _, cs, carga in ctx.cargas():
        for c in cs:
            for t in carga.turnos(c, ate=AGORA):
                if (
                    not t.aberto
                    or t.entrada is None
                    or t.saida is not None
                    or len(t.batidas) != 2
                ):
                    continue

                e, s = t.batidas
                if (
                    e.pk != t.entrada.pk
                    or e.tipo != "E"
                    or s.tipo != "S"
                    or s.is_intervalo
                    or getattr(s, "_intra_ata", False)
                    or not getattr(s, "_intra_dur", False)
                    or data_local(e.timestamp) != t.data_turno
                    or

[truncado em 20000 de 30068 caracteres]

## 19/12 02:45 · sessao 9692a41f7c66 · DIA-DA-BATIDA-JUIZ-UNICO · leitura · origem=Code

RESUMO: achado 1 | proximo: executar as duas coletas na sombra | onde: app/ponto/services/fechamento.py:2171

O fechamento devolve 26 campos, incluindo mês e ano. Os demais são referências de folha em horas, minutos, dias e contagens. O impacto final em R$ depende do cálculo da folha Domínio e permanece [nao verificado]. (`app/ponto/management/commands/aplicar_09_corte_b.py:71-78`, `app/folha/export.py:419-475`).

**Conferências da cópia**

- A leitura usa o fechamento real, inclusive nas competências guardadas, com `calcular_devido=True`. `app/ponto/services/fechamento.py:648-678,792-810`
- O juiz de exportação e de guarda aceita o escopo explícito de todas as empresas. A guarda da cópia contém somente setembro de 2026. `app/ponto/services/fechamento.py:39-53,1867-1944`
- As empresas efetivamente exportadas em outubro, novembro e dezembro na sombra estão [nao verificado].
- O diário será capturado da apuração real, pelo dia da jornada. Minutos órfãos recuperados posteriormente no fechamento podem ficar fora desse diário. `app/ponto/services/fechamento.py:991-998,1065-1084,1248-1250`
- Eventuais campos de grade `None` serão preservados e contabilizados como lacuna. `app/ponto/services/fechamento.py:1360-1371`

### 1. coleta.py

```python
# coleta.py
import json
import logging
import sys
import traceback
from collections import defaultdict
from datetime import datetime
from decimal import Decimal
from unittest.mock import patch

ALVO = ("2026-10", "2026-11", "2026-12")
AGORA = "2026-12-19T02:00:00-03:00"

# app/ponto/services/fechamento.py:2171-2175
# app/ponto/management/commands/aplicar_09_corte_b.py:71-78
CAMPOS = (
    "mes",
    "ano",
    "horas_trabalhadas",
    "horas_noturnas",
    "horas_extras",
    "horas_extras_50",
    "horas_extras_50_noturna",
    "horas_extras_100",
    "horas_extras_100_feriado",
    "horas_extras_100_noturna",
    "horas_folga_trabalhada",
    "horas_atraso",
    "horas_saida_antecipada",
    "horas_falta",
    "horas_intra_indenizada",
    "turnos_abertos",
    "minutos_previstos",
    "dias_incertos",
    "minutos_abonados",
    "minutos_realizados",
    "dias_previstos",
    "semanas_dsr_ok",
    "semanas_dsr_perdido",
    "horas_reflexo_dsr",
    "saldo_banco_horas",
    "inconsistencias",
)


def decimal_exato(valor):
    if isinstance(valor, bool) or not isinstance(
        valor, (Decimal, float, int)
    ):
        raise TypeError("Valor numerico inesperado")

    numero = Decimal(str(valor))
    if not numero.is_finite():
        raise ValueError("Valor numerico nao finito")

    return numero


def guardar_valores(linha, mes, ano):
    if set(linha) != set(CAMPOS):
        raise ValueError("Campos do fechamento divergentes")

    if linha["mes"] != mes or linha["ano"] != ano:
        raise ValueError("Competencia divergente")

    # Preserva todos os campos, inclusive os None da grade.
    # app/ponto/services/fechamento.py:1360-1379
    return {
        campo: (
            None if linha[campo] is None
            else str(decimal_exato(linha[campo]))
        )
        for campo in CAMPOS
    }


def coletar():
    from django.db import connection, transaction
    from django_tenants.utils import schema_context

    from colaboradores.models import Empresa
    from ponto.calculador.nucleo import periodos_do_resultado
    from ponto.janelas import janela_fechamento
    from ponto.services import fechamento

    agora = datetime.fromisoformat(AGORA)

    dados = {
        "agora": AGORA,
        "campos": list(CAMPOS),
        "escopos": {},
    }

    # Mesma protecao transacional do anexo x_1.
    with schema_context("juliani"), transaction.atomic():
        with connection.cursor() as cur:
            cur.execute(
                "SET TRANSACTION ISOLATION LEVEL "
                "REPEATABLE READ, READ ONLY"
            )
            cur.execute(
                "SELECT current_database(), "
                "current_schema(), current_user"
            )

            if cur.fetchone() != ("sombra", "juliani", "leitor"):
                raise RuntimeError("Banco, schema ou role incorretos")

            cur.execute("SHOW transaction_read_only")
            if cur.fetchone() != ("on",):
                raise RuntimeError("Transacao permite escrita")

        empresas = list(Empresa.objects.all().order_by("pk"))
        empresa_ids = [emp.pk for emp in empresas]

        for comp in ALVO:
            ano, mes = map(int, comp.split("-"))

            # Juiz da casa, incluindo empresas inativas
            # mediante IDs explicitos.
            # app/ponto/services/fechamento.py:1867-1889
            exportadas = set(
                fechamento.empresas_exportadas_no_escopo(
                    mes, ano, empresa_ids=empresa_ids,
                )
            )

            # app/ponto/services/fechamento.py:1932-1944
            guardadas = set(
                fechamento.empresas_com_competencia_guardada(
                    mes,
                    ano,
                    empresa_ids=empresa_ids,
                    exportadas=exportadas,
                )
            )

            dados["escopos"][comp] = {}

            for emp in empresas:
                ini, fim = janela_fechamento(mes, ano, emp)

                # Universo oficial da competencia.
                # app/ponto/services/fechamento.py:505-568
                universo = set(
                    fechamento.universo_da_competencia(
                        mes, ano, emp.pk,
                    ).values_list("pk", flat=True)
                )

                observadas = {}
                apurar_real = fechamento.apurar_por_fatia

                # Assinatura real em fechamento.py:167-169.
                # Chamada do escritor real em fechamento.py:991-998.
                def observar(colab, *args, **kwargs):
                    ap = apurar_real(colab, *args, **kwargs)

                    if colab.pk in observadas:
                        raise RuntimeError("Apuracao duplicada")

                    minutos = defaultdict(Decimal)
                    r = ap.resultado

                    # Inclui periodos normais e folgas trabalhadas.
                    # app/ponto/calculador/nucleo.py:395-405
                    # app/ponto/motor_calculo_v2.py:213,313
                    for p in periodos_do_resultado(r):
                        dia = r.dia_da_jornada[id(p)]

                        if not ini <= dia <= fim:
                            raise ValueError("Jornada fora da janela")

                        minutos[dia.isoformat()] += decimal_exato(
                            p.minutos_trabalhados
                        )

                    observadas[colab.pk] = {
                        "dias_cobertos": sorted(
                            d.isoformat() for d in ap.dias_cobertos
                        ),
                        "minutos_trabalhados_por_dia": {
                            dia: str(valor)
                            for dia, valor in sorted(minutos.items())
                        },
                    }

                    return ap

                with patch.object(
                    fechamento, "apurar_por_fatia", new=observar
                ):
                    # app/ponto/services/fechamento.py:648-678
                    # app/ponto/services/fechamento.py:746-762
                    # app/ponto/services/fechamento.py:792-810
                    calculado = (
                        fechamento.recalcular_fechamento_mes(
                            mes,
                            ano,
                            empresa_id=emp.pk,
                            colaborador_ids=sorted(universo),
                            somente_leitura=True,
                            lavrar_dias_pagos=False,
                            calcular_devido=True,
                            propagar_falha=True,
                            agora=agora,
                        )
                        if universo else {}
                    )

                if set(calculado) - universo:
                    raise ValueError("Fechamento fora do universo")

                if set(observadas) - universo:
                    raise ValueError("Apuracao fora do universo")

                escopo = {
                    "ini": ini.isoformat(),
                    "fim": fim.isoformat(),
                    "exportada": emp.pk in exportadas,
                    "guardada": emp.pk in guardadas,
                    "universo": sorted(universo),
                    "linhas": {},
                }

                for cid, linha in sorted(calculado.items()):
                    escopo["linhas"][str(cid)] = {
                        "valores": guardar_valores(linha, mes, ano),
                        "jornada": observadas.get(cid),
                    }

                dados["escopos"][comp][str(emp.pk)] = escopo

    return dados


def main():
    # Evita incluir mensagens internas potencialmente pessoais.
    logging.disable(logging.CRITICAL)

    try:
        dados = coletar()
        serializado = json.dumps(
            dados, sort_keys=True, allow_nan=False
        )
    except Exception as erro:
        # Falha explicita, com tipo e localizacao, sem texto pessoal.
        print("ERRO_COLETA", type(erro).__name__, file=sys.stderr)
        for quadro in traceback.extract_tb(erro.__traceback__):
            print(
                f"{quadro.filename}:{quadro.lineno}",
                file=sys.stderr,
            )
        raise SystemExit(1) from None

    print("COLETA " + serializado, flush=True)
    print("FIM", flush=True)


main()
```

### 2. compara.py

Tolerância absoluta inferior a `0.000000001` na unidade original de cada campo. Os decimais são comparados sem conversão para `float`. Isso preserva inclusive a precisão de quatro casas de `horas_reflexo_dsr`. (`app/ponto/services/fechamento.py:1376-1377`).

```python
# compara.py
import json
import sys
from decimal import Decimal

ALVO = ("2026-10", "2026-11", "2026-12")
AGORA = "2026-12-19T02:00:00-03:00"
TOLERANCIA = Decimal("0.000000001")

ONDE = "app/ponto/services/fechamento.py:2171"


def exigir(condicao, motivo):
    if not condicao:
        raise ValueError(motivo)


def ler(caminho):
    coleta = None
    fim = False

    with open(caminho, encoding="utf-8") as arquivo:
        for linha in arquivo:
            if linha.startswith("COLETA "):
                exigir(coleta is None and not fim, "COLETA duplicada")
                coleta = json.loads(linha[7:])

            elif linha.strip() == "FIM":
                exigir(coleta is not None and not fim, "FIM invalido")
                fim = True

    exigir(coleta is not None and fim, "Coleta incompleta")

    exigir(
        set(coleta) == {"agora", "campos", "escopos"},
        "Chaves da coleta divergentes",
    )
    exigir(coleta["agora"] == AGORA, "Instante divergente")
    exigir(
        set(coleta["escopos"]) == set(ALVO),
        "Competencias divergentes",
    )

    campos = coleta["campos"]
    exigir(len(set(campos)) == len(campos), "Campos duplicados")
    exigir({"mes", "ano"} <= set(campos), "Identidade ausente")

    chaves_escopo = {
        "ini", "fim", "exportada", "guardada",
        "universo", "linhas",
    }

    empresas = set(coleta["escopos"][ALVO[0]])

    for comp in ALVO:
        escopos = coleta["escopos"][comp]

        exigir(
            set(escopos) == empresas,
            "Lista de empresas incompleta na coleta",
        )

        ano, mes = map(int, comp.split("-"))
        vistos = set()

        for eid, escopo in escopos.items():
            exigir(set(escopo) == chaves_escopo, "Escopo invalido")

            ids = escopo["universo"]
            universo = {str(cid) for cid in ids}

            exigir(len(universo) == len(ids), "Universo duplicado")
            exigir(not vistos & universo, "Colaborador duplicado")
            vistos.update(universo)

            exigir(
                set(escopo["linhas"]) <= universo,
                "Linha fora do universo",
            )

            for registro in escopo["linhas"].values():
                exigir(
                    set(registro) == {"valores", "jornada"},
                    "Chaves do registro divergentes",
                )

                valores = registro["valores"]
                exigir(
                    set(valores) == set(campos),
                    "Rubricas divergentes",
                )

                exigir(
                    Decimal(valores["mes"]) == mes
                    and Decimal(valores["ano"]) == ano,
                    "Competencia da linha divergente",
                )

                for valor in valores.values():
                    if valor is not None:
                        exigir(
                            isinstance(valor, str)
                            and Decimal(valor).is_finite(),
                            "Valor numerico invalido",
                        )

    return coleta


def unidade(campo):
    if campo.startswith("horas_") or campo == "saldo_banco_horas":
        return "horas"
    if campo.startswith("minutos_"):
        return "minutos"
    if campo.startswith("dias_"):
        return "dias"
    if campo.startswith("semanas_"):
        return "semanas"
    return "contagem"


def chave_caso(caso):
    return (
        -abs(Decimal(caso["delta"])),
        caso["empresa"],
        caso["id"],
    )


def comparar(base, nova):
    exigir(
        set(base["campos"]) == set(nova["campos"]),
        "Rubricas diferentes entre as arvores",
    )

    campos = sorted(set(base["campos"]) - {"mes", "ano"})

    saida = {
        "agora": AGORA,
        "tolerancia": str(TOLERANCIA),
        "escopos": [],
        "lacunas": [],
        "exportadas_alteradas": [],
        "competencias": {
            comp: {
                campo: {
                    "unidade": unidade(campo),
                    "casos": [],
                }
                for campo in campos
            }
            for comp in ALVO
        },
    }

    lacunas = saida["lacunas"]
    sem_leitura = {"base": set(), "nova": set()}
    mudaram = set()
    sem_mudanca = set()
    pessoas_com_lacuna = set()

    for comp in ALVO:
        eb = base["escopos"][comp]
        en = nova["escopos"][comp]

        for eid in sorted(eb.keys() | en.keys(), key=int):
            a = eb.get(eid)
            b = en.get(eid)

            ub = set(a["universo"]) if a else set()
            un = set(b["universo"]) if b else set()
            la = a["linhas"] if a else {}
            lb = b["linhas"] if b else {}

            exportada = {
                "base": a["exportada"] if a else None,
                "nova": b["exportada"] if b else None,
            }

            guardada = {
                "base": a["guardada"] if a else None,
                "nova": b["guardada"] if b else None,
            }

            saida["escopos"].append({
                "competencia": comp,
                "empresa": int(eid),
                "exportada": exportada,
                "guardada": guardada,
                "universo_base": len(ub),
                "universo_nova": len(un),
                "somente_base": sorted(ub - un),
                "somente_nova": sorted(un - ub),
            })

            janela_igual = (
                a is not None and b is not None
                and (a["ini"], a["fim"]) == (b["ini"], b["fim"])
            )

            if not janela_igual:
                lacunas.append({
                    "competencia": comp,
                    "empresa": int(eid),
                    "motivo": "escopo_ou_janela_divergente",
                })

            if ub != un:
                lacunas.append({
                    "competencia": comp,
                    "empresa": int(eid),
                    "motivo": "universo_divergente",
                    "somente_base": sorted(ub - un),
                    "somente_nova": sorted(un - ub),
                })

            for cid in sorted(ub | un):
                chave = (comp, int(eid), cid)
                identidade = {
                    "id": cid,
                    "empresa": int(eid),
                    "competencia": comp,
                }

                ra = la.get(str(cid))
                rb = lb.get(str(cid))

                faltantes = []

                if ra is None:
                    sem_leitura["base"].add(chave)
                    faltantes.append("base")

                if rb is None:
                    sem_leitura["nova"].add(chave)
                    faltantes.append("nova")

                if faltantes:
                    lacunas.append({
                        **identidade,
                        "motivo": "sem_leitura",
                        "lados": faltantes,
                    })
                    pessoas_com_lacuna.add(cid)
                    continue

                if not janela_igual:
                    pessoas_com_lacuna.add(cid)
                    continue

                inicio_lacunas = len(lacunas)
                mudou = False

                for lado, registro in (("base", ra), ("nova", rb)):
                    if registro["jornada"] is None:
                        lacunas.append({
                            **identidade,
                            "motivo": "sem_apuracao_observada",
                            "lado": lado,
                        })

                for campo in campos:
                    va = ra["valores"][campo]
                    vb = rb["valores"][campo]

                    if va is None or vb is None:
                        lacunas.append({
                            **identidade,
                            "motivo": "campo_indisponivel",
                            "rubrica": campo,
                            "antes": va,
                            "depois": vb,
                        })
                        continue

                    delta = Decimal(vb) - Decimal(va)

                    if abs(delta) < TOLERANCIA:
                        continue

                    mudou = True

                    caso = {
                        **identidade,
                        "rubrica": campo,
                        "antes": va,
                        "depois": vb,
                        "delta": str(delta),
                    }

                    saida["competencias"][comp][campo][
                        "casos"
                    ].append(caso)

                    if exportada["base"] or exportada["nova"]:
                        saida["exportadas_alteradas"].append({
                            **caso,
                            "exportada": exportada,
                            "guardada": guardada,
                        })

                if mudou:
                    mudaram.add(chave)

                if len(lacunas) != inicio_lacunas:
                    pessoas_com_lacuna.add(cid)
                elif not mudou:
                    sem_mudanca.add(chave)

    for rubricas in saida["competencias"].values():
        for resultado in rubricas.values():
            casos = resultado["casos"]
            casos.sort(key=chave_caso)

            deltas = [Decimal(c["delta"]) for c in casos]

            resultado["colaboradores_mudam"] = len({
                c["id"] for c in casos
            })
            resultado["soma_sobe"] = str(
                sum((d for d in deltas if d > 0), Decimal(0))
            )
            resultado["soma_desce"] = str(
                sum((-d for d in deltas if d < 0), Decimal(0))
            )
            resultado["maiores_15"] = casos[:15]

    saida["exportadas_alteradas"].sort(key=chave_caso)

    ids_mudaram = {cid for _, _, cid in mudaram}
    ids_sem_mudanca = {cid for _, _, cid in sem_mudanca}
    faltantes = sem_leitura["base"] | sem_leitura["nova"]

    saida["total"] = {
        "colaborador_competencia_mudam": len(mudaram),
        "col

[truncado em 20000 de 23464 caracteres]

## 19/12 02:44 · sessao a661beac6978 · REGISTRO-LIMPO · leitura · origem=Code

RESUMO: achado 18 | proximo: rodar as 7 sondas parciais em leitura | onde: app/docs/CORTES.md:724

| linha | obra | medida no script? | se nao, por que e onde se mede (sombra com motor, reproducao de porta, trilha inexistente) |
|---:|---|---|---|
| 2193 | [nome]-PRECEDENCIA-FERIADO-EDITADA | Sim, dias com precedência divergente | Dinheiro na sombra. `app/ponto/precedencia.py:358-418` |
| 2254 | LASTRO-FAIXA-SEM-DEFAULT | Sim, catálogo e incidência efetiva | Dinheiro na sombra. `app/ponto/precedencia.py:52-79,408` |
| 2830 | FAIXA-NO-CADASTRO | Parcial, mesma incidência da 2254 | Efeito da futura faixa cadastrada [nao verificado]. `app/docs/BACKLOG.md:2830` |
| 1706 | CARIMBO-SEM-VIGENCIA | Não | Relavra na sombra. Trilha histórica de vigência incompleta. `app/escala/services/vigencia_sem_trilha.py:1-30` |
| 2699 | B5-F4-DONA-DO-PROTESTO | Não | Reprodução do backfill. Identidade anterior da cobertura [nao verificado]. `app/ponto/portas/celula.py:1856-1876` |
| 2844 | TIPO-ATA-12-CHAVES-B | Parcial, lâmpadas de fatos reais sem instante com fuso | Demais chaves [nao verificado]. `app/ponto/services/cartorio.py:744-756` |
| 2700 | GUARDA-09-TODO-ESCRITOR | Não | Reprodução dos escritores na sombra, considerando a exceção histórica da apuração de furo. `app/ponto/services/dia_pago.py:631-719` |
| 2799 | H12H06-B-FILA-OPUS | Parcial, carimbos futuros e precoces | Demais subitens na sombra. `app/ponto/models.py:472`, `app/docs/BACKLOG.md:2799` |
| 2266 | FOLHA-JULGA-DIA-ORFAO-COL741 | Não | Sombra com motor. O estoque O85 mede pagamento de órfãos e a divergência efetiva entre leitores permanece [nao verificado]. `app/ponto/services/dia_pago.py:300-303`, `app/ponto/services/espelho.py:798-804` |
| 2241 | PONTA-ACHADOS-OPUS-V4 | Não | Sombra e reprodução de concorrência. Eventos baixados são expurgados. `app/ponto/services/he_pendente_lavrado.py:85-90`, `app/chamados/reconciliador.py:1631` |
| 1522 | K6-SITIOS-FORA-DO-CARTORIO | Não | Reprodução das portas. Trilha integral dos atos [nao verificado]. `app/chamados/services/materializacao.py:1375-1397` |
| 2195 | [nome]-VIEW-EMPRESAS-VISIVEIS | Não | Reprodução das views. Visibilidade histórica no instante do ato [nao verificado]. `app/colaboradores/queries.py:78-87`, `app/ponto/portas/celula.py:758-776` |
| 1549 | O67b | Parcial, item 9 | Itens 6 a 8 na sombra. `app/ponto/services/dia_decidido.py:485,543-556`, `app/relatorios/pdf_espelho.py:636-646` |
| 2782 | PWA-FILA-OFFLINE-400 | Não | Trilha inexistente dos descartes e reprodução das falhas HTTP. `app/static/pwa.js:166-175`, `app/templates/ponto/bater_ponto_v2.html:366-381` |
| 2692 | TRIAGEM-OFFLINE-SEM-CAMERA | Não | Reprodução do clique offline. A perda precede o enfileiramento. `app/templates/ponto/triagem/apto.html:242-282` |
| 2718 | TRIAGEM-OFFLINE-FILA | Não | Reprodução da sincronização. Valores originais omitidos indisponíveis. `app/static/pwa.js:107-158` |
| 1930 | ATA-X-TURNO-PAUSA | Não | Sombra com motor para reproduzir o alinhamento e classificar pela L-084. `app/escala/utils.py:617-656` |
| 1941 | VINCULO-DE-HOJE-FORA-DO-CENSO | Parcial, dias excluídos do drawer apesar de vínculo válido | Demais leitores na sombra. `app/colaboradores/services/drawer.py:114-126`, `app/escala/alimentacao.py:240` |

As medidas de minutos divergentes e a certificação final FP/FN da FOLHA-ESTRATIFICA permanecem [nao verificado]. O script mede a incidência observável pelas funções reais e consulta a existência de entrega vigente. (`app/docs/CORTES.md:724`, `app/folha/export.py:668`)

Execução e duração em produção [nao verificado].

```python
from collections import defaultdict
from contextlib import redirect_stdout, redirect_stderr
from datetime import datetime, timedelta
from functools import lru_cache
import logging


PADRAO = {(11, 2026), (12, 2026)}

OBRAS = {
    2193: "[nome]-PRECEDENCIA-FERIADO-EDITADA",
    2254: "LASTRO-FAIXA-SEM-DEFAULT",
    2830: "FAIXA-NO-CADASTRO",
    2844: "TIPO-ATA-12-CHAVES-B",
    2799: "H12H06-B-FILA-OPUS",
    1549: "O67b",
    1941: "VINCULO-DE-HOJE-FORA-DO-CENSO",
}


class Descarte:
    def write(self, texto):
        return len(texto)

    def flush(self):
        pass


@lru_cache(maxsize=1)
def hoje():
    from django.utils import timezone

    return timezone.localdate()


@lru_cache(maxsize=1)
def universo(mes, ano):
    # app/ponto/services/fechamento.py:505
    from ponto.services.fechamento import universo_da_competencia

    # app/ponto/janelas.py:66
    from ponto.janelas import janela_fechamento

    colabs = list(
        universo_da_competencia(mes, ano)
        .select_related("empresa")
        .order_by("pk")
    )
    janelas = {
        c.pk: janela_fechamento(mes, ano, c.empresa)
        for c in colabs
    }
    return colabs, janelas


def dias_inclusivos(inicio, fim):
    for n in range((fim - inicio).days + 1):
        yield inicio + timedelta(days=n)


def resultado(pares, obs):
    return {cid for cid, _ in pares}, len(pares), obs


@lru_cache(maxsize=1)
def carga(mes, ano):
    # app/escala/alimentacao.py:54,83,107
    from escala.alimentacao import (
        celulas_do_periodo,
        escalas_do_periodo_por_colab,
        folgas_do_periodo,
    )

    colabs, janelas = universo(mes, ano)
    inicio = min(i for i, f in janelas.values())
    fim = max(f for i, f in janelas.values())

    celulas = celulas_do_periodo(
        [c.pk for c in colabs], inicio, fim
    )

    por_colab = defaultdict(dict)
    for chave, celula in celulas.items():
        por_colab[chave[0]][chave] = celula

    geradoras = {
        cel.escala_geradora_id
        for cel in celulas.values()
        if cel.escala_geradora_id is not None
    }

    vinculos = escalas_do_periodo_por_colab(
        [c.pk for c in colabs],
        inicio,
        fim,
        mais=list(geradoras),
    )

    folgas = folgas_do_periodo(
        list({
            v.pk
            for lista in vinculos.values()
            for v in lista
        }),
        inicio,
        fim,
    )

    return celulas, por_colab, vinculos, folgas


@lru_cache(maxsize=1)
def fatos_da_competencia(mes, ano):
    # app/core/feriados.py:96,135
    from core.feriados import carregar, feriados_do_colab

    # app/ponto/precedencia.py:259
    from ponto.precedencia import fatos_do_periodo

    colabs, janelas = universo(mes, ano)
    _, por_colab, vinculos, folgas = carga(mes, ano)

    inicio = min(i for i, f in janelas.values())
    fim = max(f for i, f in janelas.values())
    feriados = carregar(inicio, fim)

    fatos = {}
    for c in colabs:
        i, f = janelas[c.pk]
        cs = por_colab.get(c.pk, {})
        vs = vinculos.get(c.pk, [])

        feriados_dia = feriados_do_colab(
            c, i, f,
            carregados=feriados,
            vinculos=vs,
            celulas=cs,
        )

        fatos[c.pk] = fatos_do_periodo(
            c, i, f,
            feriados=feriados_dia,
            vinculos=vs,
            folgas_foto=folgas,
            celulas_geradoras=cs,
        )

    return fatos


def medir_2193(mes, ano):
    # Juiz de vínculo: app/escala/alimentacao.py:240
    from escala.alimentacao import vinculo_do_dia

    # Origem/trabalha: app/escala/models.py:1841-1850
    # Resposta do juiz: app/ponto/precedencia.py:358-418
    celulas, por_colab, vinculos, _ = carga(mes, ano)
    fatos = fatos_da_competencia(mes, ano)

    candidatos = set()
    atingidos = set()

    for cid, dias in fatos.items():
        cs = por_colab.get(cid, {})
        vs = vinculos.get(cid, [])

        for dia, fato in dias.items():
            cel = celulas.get((cid, dia))

            if not cel or cel.origem != "editada":
                continue
            if cel.trabalha is not True:
                continue
            if vinculo_do_dia(
                cid, dia, vs, celulas=cs
            ) is None:
                continue

            if fato["fatos"]["feriado"]:
                candidatos.add((cid, dia))

            if (
                fato["faixa"] == "feriado"
                and "trabalho" in fato["suprimidos"]
            ):
                atingidos.add((cid, dia))

    return resultado(
        atingidos,
        f"fp_filtro={len(candidatos - atingidos)},"
        f"fn_filtro={len(atingidos - candidatos)}",
    )


@lru_cache(maxsize=1)
def incidencia_sem_faixa(mes, ano):
    # app/ponto/models.py:583-615
    from ponto.models import TipoAusencia

    # Mapa e juiz reais: app/ponto/precedencia.py:52-79
    from ponto.precedencia import _FAIXA_DE_TIPO, faixa_de

    ativos = set(
        TipoAusencia.objects.filter(ativo=True)
        .values_list("codigo", flat=True)
    )

    respostas = {tipo: faixa_de(tipo) for tipo in ativos}
    fora = ativos.difference(_FAIXA_DE_TIPO)

    fallback = {
        tipo
        for tipo in fora
        if respostas[tipo] == "atestado"
    }

    fatos = fatos_da_competencia(mes, ano)
    atingidos = set()
    tipos_incidentes = set()

    # Lista de ausências efetivamente incidentes:
    # app/ponto/precedencia.py:408
    for cid, dias in fatos.items():
        for dia, fato in dias.items():
            incidentes = (
                set(fato["fatos"]["ausencias"]) & fallback
            )
            if incidentes:
                atingidos.add((cid, dia))
                tipos_incidentes.update(incidentes)

    return (
        atingidos,
        len(ativos),
        len(fora),
        len(fallback),
        len(tipos_incidentes),
    )


def medir_2254(mes, ano):
    pares, ativos, fora, fallback, incidentes = (
        incidencia_sem_faixa(mes, ano)
    )
    return resultado(
        pares,
        f"ativos={ativos},sem_faixa={fora},"
        f"fallback_atestado={fallback},incidentes={incidentes}",
    )


def medir_2830(mes, ano):
    # Causa compartilhada com 2254:
    # app/docs/BACKLOG.md:2254,2830
    pares, ativos, fora, _, incidentes = (
        incidencia_sem_faixa(mes, ano)
    )
    return resultado(
        pares,
        f"mesma_causa_2254,ativos={ativos},"
        f"sem_faixa={fora},incidentes={incidentes}",
    )


def instante_com_fuso(valor):
    # Validação do formato, conforme o contrato da chave:
    # app/ponto/services/cartorio.py:744-756
    if not isinstance(valor, str):
        return False

    try:
        instante = datetime.fromisoformat(
            valor.replace("Z", "+00:00")
        )
        return instante.utcoffset() is not None
    except ValueError:
        return False


def medir_2844(mes, ano):
    # estado_da_lampada(lampada, *, somente_lavrado=True)
    # app/ponto/marcos.py:20-29
    from ponto.marcos import estado_da_lampada

    # app/ponto/models.py:12-16
    from ponto.models import Batida

    _, janelas = universo(mes, ano)
    celulas, _, _, _ = carga(mes, ano)

    atingidos = set()
    quantidade = 0
    tipos_reais = dict(Batida.TIPO_CHOICES)

    for (cid, dia), cel in celulas.items():
        inicio, fim = janelas[cid]
        if not inicio <= dia <= fim:
            continue

        # Escritor das lâmpadas: cartorio.py:744-756
        for lampada in (cel.ata or {}).get("lampadas") or []:
            if not isinstance(lampada, dict):
                continue
            if estado_da_lampada(lampada) is not True:
                continue
            if lampada.get("tipo_real") not in tipos_reais:
                continue
            if lampada.get("isencao") or lampada.get("dispensada"):
                continue

            luz = lampada.get("luz")
            if luz and not instante_com_fuso(luz):
                atingidos.add((cid, dia))
                quantidade += 1

    return resultado(
        atingidos,
        f"lampadas_sem_instante={quantidade}",
    )


def medir_2799(mes, ano):
    # app/ponto/models.py:403-474
    from ponto.models import FechamentoMensal
    from django.utils import timezone

    colabs, janelas = universo(mes, ano)

    carimbos = (
        FechamentoMensal.objects.filter(
            mes=mes,
            ano=ano,
            colaborador_id__in=[c.pk for c in colabs],
            derivado_em__isnull=False,
        )
        .values_list("colaborador_id", "derivado_em")
    )

    futuros = set()
    precoces = set()

    for cid, derivado_em in carimbos:
        inicio, _ = janelas[cid]

        data_carimbo = (
            timezone.localtime(derivado_em).date()
            if timezone.is_aware(derivado_em)
            else derivado_em.date()
        )

        # Janela real da competência: app/ponto/janelas.py:66
        if inicio > hoje():
            futuros.add(cid)

        if inicio > data_carimbo:
            precoces.add(cid)

    afetados = futuros | precoces

    # Dias abrangidos pelas janelas dos carimbos encontrados.
    # Impacto diário em dinheiro: [nao verificado].
    dias = sum(
        (janelas[cid][1] - janelas[cid][0]).days + 1
        for cid in afetados
    )

    return (
        afetados,
        dias,
        f"carimbos_futuros={len(futuros)},"
        f"carimbos_precoces={len(precoces)},"
        "dias=cobertura_das_janelas",
    )


def medir_1549(mes, ano):
    # CargaDaJanela(colaboradores, ini, fim, *, dias_anteriores=0)
    # cobertura(self, colab, para) -> {data: Ausencia}
    # app/ponto/turnos.py:3295,3404-3415
    from ponto.turnos import CargaDaJanela

    # app/ponto/models.py:316-372
    from ponto.models import DiaPago

    # rotulo_de(ausencia): app/ponto/services/dia_decidido.py:543
    from ponto.services.dia_decidido import rotulo_de

    # ate_ontem(data_fim, *, hoje)
    # app/relatorios/cartao_pela_celula.py:37-39
    from relatorios.cartao_pela_celula import ate_ontem

    colabs, janelas = universo(mes, ano)
    fatos = fatos_da_competencia(mes, ano)

    inicio = min(i for i, f in janelas.values())
    fim = max(f for i, f in janelas.values())

    carga_periodo = CargaDaJanela(colabs, inicio, fim)

    # Leitura do estoque lavrado.
    # app/ponto/services/dia_pago.py:726-740
    linhas = {
        (cid, dia): minutos
        for cid, dia, minutos in (
            DiaPago.objects.filter(
                mes=mes,
                ano=ano,
                versao="motor",
                tipo=DiaPago.TIPO_DIA,
                colaborador_id__in=[c.pk for c in colabs],
            )
            .values_list(
                "colaborador_id", "data", "minutos_abonados"
            )
        )
    }

    atingidos = set()
    sem_linha = set()
    rotulos = {}

    for c in colabs:
        i, f = janelas[c.pk]
        f = ate_ontem(f, hoje=hoje())

        for dia, ausencia in carga_periodo.cobertura(
            c, "folha"
        ).items():

            if not i <= dia <= f or ausencia.tipo != "atestado":
                continue

            fato = fatos[c.pk].get(dia)
            if not fato:
                continue

            # app/ponto/precedencia.py:383-411
            if (
                fato["tipo_do_dia"] != "atestado"
                or "folga" not in fato["suprimidos"]
                or fato["fatos"]["feriado"]
            ):
                continue

            if ausencia.pk not in rotulos:
                rotulos[ausencia.pk] = rotulo_de(ausencia)

            # Palavra usada pelo PDF:
            # app/relatorios/pdf_espelho.py:636-646
            if not rotulos[ausencia.pk].endswith("(abonado)"):
                continue

            chave = (c.pk, dia)
            if chave not in linhas:
                sem_linha.add(chave)
            elif linhas[chave] == 0:
                atingidos.add(chave)

    return resultado(
        atingidos,
        f"item9_rotulo_abonado_abono_zero,"
        f"sem_linha_lavrada={len(sem_linha)}",
    )


def medir_1941(mes, ano):
    # piso_visual(colaborador, hoje)
    # app/ponto/services/espelho.py:17-53
    from ponto.services.espelho import piso_visual

    # app/ponto/janelas.py:72,78
    from ponto.janelas import janela_atual, janela_anterior

    # app/escala/alimentacao.py:240
    from escala.alimentacao import vinculo_do_dia

    # app/core/constants.py:5
    from core.constants import DATA_INICIO_OPERACAO

    colabs, janelas = universo(mes, ano)
    _, por_colab, vinculos, _ = carga(mes, ano)

    atingidos = set()
    dias_examinados = 0

    for c in colabs:
        i, f = janelas[c.pk]

        # Alcance efetivo do drawer:
        # app/colaboradores/services/drawer.py:114-126
        anterior = janela_anterior(hoje(), c.empresa)
        atual = janela_atual(hoje(), c.empresa)

        inicio = max(i, anterior[0], DATA_INICIO_OPERACAO)
        fim = min(f, atual[1], hoje())

        if inicio > fim:
            continue

        piso = piso_visual(c, hoje())
        cs = por_colab.get(c.pk, {})
        vs = vinculos.get(c.pk, [])

        for dia in dias_inclusivos(inicio, fim):
            dias_examinados += 1

            if dia >= piso:
                continue

            if vinculo_do_dia(
                c.pk, dia, vs, celulas=cs
            ) is not None:
                atingidos.add((c.pk, dia))

    return resultado(
        atingidos,
        f"drawer_vinculo_valido_excluido,"
        f"dias_examinados={dias_examinados}",
    )


@lru_cache(maxsize=1)
def exportada_errada(mes, ano):
    # ExportacaoDominio: app/folha/models.py:75-104
    # anotar_vigencia(regs): app/folha/models.py:203-222
    from folha.models import ExportacaoDominio, anotar_vigencia

    # competencia_entregue(empresa_id, mes, ano, registro=False,
    #                      *, exportacoes=None)
    # app/folha/export.py:668-706
    from folha.export import competencia_entregue

    registros = anotar_vigencia(list(
        ExportacaoDominio.objects.filter(mes=mes, ano=ano)
        .only(
            "pk", "empresa_id", "mes", "ano",
            "gerado_em", "invalidada_em",
        )
        .order_by()
    ))

    grupos = defaultdict(list)
    for r in registros:
        grupos[r.empresa_id].append(r)

    for empresa_id, grupo in grupos.items():
        if competencia_entregue(
            empresa_id, mes, ano,
            registro=True,
            exportacoes=grupo,
        ) is not None:
            # Atribuição monetária à causa: [nao verificado].
            return "nao_medido"

    # Nenhuma entrega vigente nessa competência.
    return "nao"


def competencias_2799():
    # app/ponto/models.py:403-474
    from ponto.models import FechamentoMensal

    comps = PADRAO | {(5, 2026), (6, 2026)}

    carimbadas = (
        FechamentoMensal.objects
        .filter(ano__gte=2026, derivado_em__isnull=False)
        .order_by()
        .values_list("mes", "ano")
        .distinct()
    )

    for mes, ano in carimbadas:
        if (ano, mes) >= (2026, 12):
            comps.add((mes, ano))
            anterior = (
                (12, ano - 1) if mes == 1 else (mes - 1, ano)
            )
            comps.add(anterior)

    return comps


def executar(linha, funcao, mes, ano, amostras):
    prefixo = (
        f"MEDIDA {linha} {OBRAS[linha]} comp={mes:02d}/{ano}"
    )

    try:
        with redirect_stdout(Descarte()), redirect_stderr(Descarte()):
            colabs, _ = universo(mes, ano)

            if colabs:
                ids, dias, obs = funcao(mes, ano)
                exportada = exportada_errada(mes, ano)

        if not colabs:
            print(f"{prefixo} universo=SEM UNIVERSO")
            return

        # Limite acumulado de 10 IDs distintos por dívida.
        restantes = 10 - len(amostras[linha])
        novos = sorted(ids - amostras[linha])[:restantes]
        amostras[linha].update(novos)

        if novos:
            obs += ",ids=" + ",".join(str(int(pk)) for pk in novos)

        print(
            f"{prefixo} universo={len(colabs)} "
            f"colabs={len(ids)} dias={dias} "
            f"minutos=nao_medido exportada_errada={exportada} "
            f"obs={obs}"
        )

    except Exception as erro:
        print(f"ERRO {linha} {type(erro).__name__}")


def principal():
    logging.disable(logging.CRITICAL)

    try:
        with redirect_stdout

[truncado em 20000 de 21101 caracteres]

## 19/12 02:43 · sessao 9504d6467f33 · SELOS-LENTOS-CENSO-300 · verificador · origem=Code

RESUMO: vermelho | proximo: resolver o alcance da reabertura por lei | onde: app/docs/PROMPTS.md:3998

**A. Conferência do aval**

- Confirmados 86 de 86, com um vermelho herdado, e pouso em `8338ce24e`, às 12:44:43 (x_3, PROXIMO de 12:17 e registro do pouso). A íntegra dos respectivos recibos está [nao verificado].
- Mapa entregue às 12:50, rc=0, bloqueia 0. Congelamento registrado. A fatia seguinte recebeu corte próprio. `app/docs/BACKLOG.md:2965`, `app/docs/CORTES.md:729`.
- Os seis componentes citados existem. `bin/disjuntor.py:2`, `bin/hook_stop_fila1.py:2`, `bin/codex_pergunta.sh:2`, `bin/rc_sem_colher.py:2`, `bin/suite.sh:2`, `bin/acorda.py:2`.
- Cobertura integral dos oito tipos de job, sete dias, seis conceitos e classificação das peças [nao verificado]. O corpo do mapa não foi fornecido.

**B. Alcance do PROIBIDO**

**A sessao nao abre o construtor.** O item 1 de x_1 autorizou seguir o pouso em curso, já consumado. O PROIBIDO está redigido sem ressalva que autorize nova construção da SELOS. Estender essa autorização à volta posterior exige resolver seu alcance literal. `x_1_aval.txt:2–7`, `CLAUDE.md:31`, `app/docs/LEIS.md:62`.

Há uma lacuna sobre reabertura autônoma. A obra está **NO AR**, estado terminal pelo juiz existente. `app/docs/BACKLOG.md:1528` (recorte x_3), `bin/hook_stop_fila1.py:66`, `:157–178`.

**perguntas de lei: 1**

1. Pode reabrir essa obra de instrumento já pousada para os três barateamentos?

   - SELOS-LENTOS-JA e CURAS-PELO-OPUS autorizam expressamente o barateamento Git, já aplicado. Não explicitam a volta posterior. `app/docs/CORTES.md:727`, `app/docs/PROMPTS.md:3983`, `bin/disjuntor.py:1498–1523`.
   - TRES-LEIS altera a ordem e as tentativas da n9. `app/docs/PROMPTS.md:3982`.
   - B3-SOLTA-PRAZO-CUMPRIDO delimita a p9 à cura do vermelho da p8b. A autorização adicional para SELOS permanece [nao verificado].
   - A moratória preserva obras em comboio e admite exceção por bug provado que trave pouso de produto. Seu encerramento e essa condição no caso atual estão [nao verificado]. `app/docs/BACKLOG.md:3326–3328`, `app/docs/PROMPTS.md:3870`.
   - A autonomia geral autoriza curas, mas a reabertura após pouso sob este corte continua sem resposta expressa. `app/docs/LEIS.md:66`, `CLAUDE.md:25–31`.

**C. Leis vivas**

O congelamento original da 3b foi parcialmente corrigido pelo RUNNER-ORQUESTRADOR, agora condicionado ao pouso do registro do job. `app/docs/CORTES.md:735–739`.

O rito proposto em x_2 respeita os requisitos de mão única, opus final e preservação dos mutantes. Isso não resolve a autorização de escopo. `CLAUDE.md:301`, `app/docs/CORTES.md:720`.

**D. PRONTO**

- Mapa entregue. Completude das partes (a), (b) e (c) [nao verificado].
- SELOS ainda fora da meta. O dado fornecido registra 423,4 s, excedendo em 3,4 s o teto vigente de 420 s. `logs/B3-SOLTA-INSTAVEL/mede_censo_p9/r.rc:1` (x_3), `bin/suite_impacto_host.sh:25–26`.
- PRONTO original verificável por oito origens, oito controles e 168 mutantes mortos em até 300 s, com folga medida na VM, seguido da n9 verde. `bin/tests/test_censo_antes_da_vaga.sh:34`, `:157–161`, `app/docs/BACKLOG.md:1528`, `app/docs/CORTES.md:727`.

Os ganhos dos três barateamentos e a identidade Git da cópia estão [nao verificado]. Essas lacunas não alteram a decisão de manter o construtor fechado.

## 19/12 02:42 · sessao f7ebb528f408 · - · - · origem=Ronald (tmux)

- A apuração real pode ser observada com `patch.object(fechamento, "apurar_por_fatia", new=observar)`. O observador chama a função original, captura `resultado` e `dias_cobertos`, e retorna a mesma apuração. `app/ponto/services/fechamento.py:85-99,167-169,991-998`.
- O agrupamento diário usa `resultado.dia_da_jornada[id(p)]` e `p.minutos_trabalhados`, incluindo folgas trabalhadas e períodos abertos. Períodos abertos podem conter minutos creditados de pares fechados. `app/ponto/calculador/nucleo.py:367-372,395-405`, `app/ponto/motor_calculo_v2.py:213,313,2797-2857`.
- Os períodos são recortados pela data da jornada antes de serem classificados como normais ou folga trabalhada. `app/ponto/motor_calculo_v2.py:2708-2716,2742-2745,2776-2778`.
- O diário da apuração possui limites de cobertura. O fechamento recupera minutos órfãos posteriormente e classifica as folgas para compor as rubricas finais. `app/ponto/services/fechamento.py:1065-1084,1215-1255`.
- `propagar_falha=True` relança erros do colaborador. A grade tem tratamento interno que pode produzir `None`, valor que precisa ser preservado. `app/ponto/services/fechamento.py:1354-1373,1573-1579`.
- Os registros de sucesso examinados carregam identificadores, sem nomes. Exceções internas do motor podem registrar tracebacks, cujo conteúdo pessoal permanece [não verificado]. `app/ponto/services/fechamento.py:1083-1084,1254-1255`, `app/ponto/motor_calculo_v2.py:667-669,1428-1430,1502-1506,1537-1541`.
- Compatibilidade da outra árvore e execução na sombra permanecem [não verificado].

## 19/12 02:42 · sessao 0eceb590e2b7 · - · - · origem=Ronald (tmux)

- `recalcular_fechamento_mes` aceita todos os parâmetros do modelo, com `somente_leitura=True`, `lavrar_dias_pagos=False`, `calcular_devido=True`, `propagar_falha=True` e `agora` fixo. `app/ponto/services/fechamento.py:648–653,746,792,1389,1573–1579`.
- O retorno padrão contém exatamente 26 chaves numéricas, incluindo mês e ano. `app/ponto/management/commands/aplicar_09_corte_b.py:71–78`, `app/ponto/services/fechamento.py:2171–2175`.
- Cinco campos podem retornar `None` quando a grade não responde. Preserve esse estado e contabilize a indisponibilidade. `app/ponto/services/fechamento.py:1360–1371`.
- `inconsistencias` contém uma contagem inteira. `app/ponto/services/fechamento.py:1373,1379`.
- A guarda vigente no código da cópia inclui somente setembro de 2026. Exportação efetiva das empresas nas três competências solicitadas [nao verificado]. `app/ponto/services/fechamento.py:39–53,1867–1889,1932–1944`.
- O fechamento retorna horas, minutos e contagens. O TXT encaminha quantidades ao Domínio, que calcula reflexos de DSR. O impacto monetário em reais permanece [nao verificado]. `app/ponto/models.py:417–474`, `app/folha/export.py:34–43,419–476,843–853`.

Todos os arquivos permaneceram intactos. Uma janela de leitura teve 129 linhas, excedendo ligeiramente a meta de aproximadamente 120.

## 19/12 02:42 · sessao 364ced0766f3 · - · - · origem=Ronald (tmux)

- `empresas_exportadas_no_escopo(mes, ano, empresa_ids=ids)` consulta o juiz K6 e aceita IDs explícitos, incluindo empresas inativas. Cite `app/ponto/services/fechamento.py:1867-1911`.
- O predicado K6 exige TXT vigente sem invalidação. Cite `app/folha/export.py:668-706`.
- `empresas_com_competencia_guardada(mes, ano, empresa_ids=ids, exportadas=exportadas)` determina quais empresas estão efetivamente guardadas. Cite `app/ponto/services/fechamento.py:1932-1944`.
- A guarda da cópia contém somente setembro de 2026. Outubro, novembro e dezembro estão fora dela. Cite `app/ponto/services/fechamento.py:39-53`.
- `calcular_devido=True` com leitura pura permite calcular até competências guardadas, medindo o devido hipotético. Cite `app/ponto/services/fechamento.py:648-678,746-762,792-810`.
- As exportações efetivas da sombra estão [não verificado].
- O fechamento retorna 26 campos, incluindo mês, ano e quantitativos em horas, minutos, dias e contagens. Cite `app/ponto/management/commands/aplicar_09_corte_b.py:71-78`, `app/ponto/services/fechamento.py:2171-2175`. O impacto em reais está [não verificado]. O Domínio calcula reflexos da folha. Cite `app/folha/export.py:419-475`.

## 19/12 02:41 · sessao 01a96a46a392 · BO-ROTULO-TERCEIRO-VOCABULARIO · construtor · origem=Code

RESUMO: achado 0 | proximo: Code executar RED-CERTO, suite e mutantes | onde: app/escala/services/cadastro_realidade.py:1222

## Cura

- Supressão pela identidade medida em `ecs_a11` e pelo mês civil de `medido_ate`. Retirada a consulta ao vínculo vigente no fim medido. `app/escala/services/cadastro_realidade.py:1027,1134-1139,1222-1226`.
- Ajustados os controles de identidade desconhecida. `app/folha/tests/test_dono_cadastral_do_dia.py:527-530,738-765`.

## RED

- `test_a11_datada_representa_lavra_apos_troca_retroativa_no_fim_medido` exige exclusivamente a datada de A, seu endereço e uma ocorrência no placar. `app/folha/tests/test_dono_cadastral_do_dia.py:579-616`.
- `test_a11_datada_representa_lavra_apos_encerrar_vinculo_sem_sucessor` exige exclusivamente a datada após o encerramento de A. `app/folha/tests/test_dono_cadastral_do_dia.py:618-635`.
- Ajustado `test_a11_datada_representa_agregada_do_mes_e_vinculo_medidos` para exigir ambas quando falta `ecs_a11`. `app/folha/tests/test_dono_cadastral_do_dia.py:520-535`.

## Mutantes

Cada diff foi conferido individualmente com `git apply --check`. A execução dos respectivos testes está [nao verificado]. [nao verificado]

### M1 — Restaurar a exigência do vínculo vigente no fim medido

Deve morrer nos dois RED novos. `app/folha/tests/test_dono_cadastral_do_dia.py:579,618`.

```diff
--- a/app/escala/services/cadastro_realidade.py
+++ b/app/escala/services/cadastro_realidade.py
@@ -1219,8 +1219,11 @@
                 continue
             if cod == 'A11':
                 da_lavra.add(cid)
+                from escala.alimentacao import vinculo_do_dia_carregado
                 ec_medido = (d.get('ecs_a11') or {}).get(str(cid))
-                if ec_medido is not None and mes_da_lavra is not None and any(
+                ec_da_lavra = (getattr(vinculo_do_dia_carregado(cid, dia_da_lavra), 'pk', None)
+                               if dia_da_lavra is not None else None)
+                if ec_medido is not None and ec_medido == ec_da_lavra and mes_da_lavra is not None and any(
                         a['codigo'] == 'A11' and a['ec_do_dia'] == ec_medido
                         and a['data'][:7] == mes_da_lavra for a in cad.get(cid, ())):
                     continue
```

### M2 — Ignorar a igualdade do EC

Deve morrer em `test_a11_agregada_do_vinculo_de_ontem_e_datada_do_novo`. `app/folha/tests/test_dono_cadastral_do_dia.py:511`.

```diff
--- a/app/escala/services/cadastro_realidade.py
+++ b/app/escala/services/cadastro_realidade.py
@@ -1221,7 +1221,7 @@
                 da_lavra.add(cid)
                 ec_medido = (d.get('ecs_a11') or {}).get(str(cid))
                 if ec_medido is not None and mes_da_lavra is not None and any(
-                        a['codigo'] == 'A11' and a['ec_do_dia'] == ec_medido
+                        a['codigo'] == 'A11'
                         and a['data'][:7] == mes_da_lavra for a in cad.get(cid, ())):
                     continue
                 _e = por_cod.setdefault(cod, {'colabs': set(), 'ocorrencias': 0})
```

### M3 — Ignorar a igualdade do mês

Deve morrer em `test_a11_agregada_e_datada_do_mes_anterior_do_mesmo_vinculo`. `app/folha/tests/test_dono_cadastral_do_dia.py:501`.

```diff
--- a/app/escala/services/cadastro_realidade.py
+++ b/app/escala/services/cadastro_realidade.py
@@ -1221,8 +1221,7 @@
                 da_lavra.add(cid)
                 ec_medido = (d.get('ecs_a11') or {}).get(str(cid))
                 if ec_medido is not None and mes_da_lavra is not None and any(
-                        a['codigo'] == 'A11' and a['ec_do_dia'] == ec_medido
-                        and a['data'][:7] == mes_da_lavra for a in cad.get(cid, ())):
+                        a['codigo'] == 'A11' and a['ec_do_dia'] == ec_medido for a in cad.get(cid, ())):
                     continue
                 _e = por_cod.setdefault(cod, {'colabs': set(), 'ocorrencias': 0})
                 _e['colabs'].add(cid)
```

### M4 — Inferir o EC ausente pelo cadastro atual

Deve morrer em `test_a11_datada_representa_agregada_do_mes_e_vinculo_medidos`. `app/folha/tests/test_dono_cadastral_do_dia.py:528-530`.

```diff
--- a/app/escala/services/cadastro_realidade.py
+++ b/app/escala/services/cadastro_realidade.py
@@ -1220,6 +1220,9 @@
             if cod == 'A11':
                 da_lavra.add(cid)
                 ec_medido = (d.get('ecs_a11') or {}).get(str(cid))
+                if ec_medido is None and dia_da_lavra is not None:
+                    from escala.alimentacao import vinculo_do_dia_carregado
+                    ec_medido = getattr(vinculo_do_dia_carregado(cid, dia_da_lavra), 'pk', None)
                 if ec_medido is not None and mes_da_lavra is not None and any(
                         a['codigo'] == 'A11' and a['ec_do_dia'] == ec_medido
                         and a['data'][:7] == mes_da_lavra for a in cad.get(cid, ())):
```

## Entrega

- [r.md](/tmp/tmp.FJHngBzV9N/r.md) com o relato e os quatro mutantes.
- Validação sintática e `git diff --check` concluídos nos dois arquivos autorizados.
- RED, suíte e execução dos mutantes reservados à certificação pelo Code [nao verificado]. [nao verificado]

## 19/12 02:41 · sessao db53be6e1a13 · - · - · origem=Ronald (tmux)

O item 9 da O67b é mensurável em leitura mediante cobertura aprovada de atestado, folga suprimida pelo juiz de precedência, rótulo real de abono e linha diária lavrada com zero minutos abonados. O PDF utiliza esse mesmo rótulo. `app/ponto/precedencia.py:383-411`, `app/ponto/services/dia_decidido.py:485,543-556`, `app/relatorios/pdf_espelho.py:176-249,636-646`.

O código proposto foi enviado ao agente principal. Os demais itens dependem da sombra.

## 19/12 02:40 · sessao db53be6e1a13 · - · - · origem=Ronald (tmux)

- **2799 — parcial verificável.** Carimbos de competências futuras mediante `FechamentoMensal.derivado_em` e `janela_fechamento`. app/ponto/models.py:403-474, app/ponto/janelas.py:66.
- **1941 — parcial verificável.** O drawer eleva efetivamente seu limite inferior pelo `piso_visual`. Confrontar os dias excluídos com `vinculo_do_dia`, utilizando alimentação em lote. app/colaboradores/services/drawer.py:114-126, app/ponto/services/espelho.py:17-53, app/escala/alimentacao.py:54-164,240-300.
- **1549 — item 9 verificável.** Confrontar `rotulo_de` sobre atestado incidente em folga com abono lavrado igual a zero. app/ponto/services/dia_decidido.py:485,543-556, app/ponto/precedencia.py:358-411, app/ponto/services/dia_pago.py:726-740, app/relatorios/pdf_espelho.py:636-646.
- **2266 — sombra.** O estoque O85 tem minutos identificáveis, mas o espelho já lê a linha paga. app/ponto/services/dia_pago.py:300-303, app/ponto/services/espelho.py:798-804.
- **2241 — sombra e trilha incompleta.** A apuração dos minutos chama o espelho, enquanto eventos processados são expurgados. app/ponto/services/he_pendente_lavrado.py:85-90, app/chamados/reconciliador.py:1631.
- **1930 — sombra.** A prova causal exige reproduzir o alinhamento com a classificação L-084. app/escala/utils.py:617-656.

_4757 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
