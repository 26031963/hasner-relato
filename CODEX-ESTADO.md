# CODEX-ESTADO

> Ultima resposta processada: **13/12/2026 17:21** · publicado em **13/12/2026 17:23** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 13/12 17:21 · sessao d932dbfa67c9 · SELOS-DE-HOST-VERMELHOS-NO-MAIN · construtor · origem=Code

RESUMO: verde | proximo: Code conferir o RED e os mutantes, depois opus verificar | onde: app/docs/LEIS.md:434

Das 32 entradas do anexo, 20 passaram a remeter ao próprio corte no formato de `CORTE-CADERNO-1330-3-DONO-DO-DIA`, e 12 conservaram a referência original. O diff tem apenas essas 20 substituições. Todos os IDs, textos e números de lei foram preservados. Entrega sem commit. [app/docs/LEIS.md:397](/home/ronald/wt-codex-selos-de-host-vermelhos-no-main-171700/app/docs/LEIS.md:397), [app/docs/LEIS.md:487](/home/ronald/wt-codex-selos-de-host-vermelhos-no-main-171700/app/docs/LEIS.md:487) [nao verificado]

### Censo das 32 entradas

| Linha | ID | Veredito e motivo |
|---|---|---|
| `app/docs/LEIS.md:397` | `PROPORCAO-POR-RISCO` | **Próprio corte.** `main` classifica o diff e rejeita B indevida. O corte também determina a sequência de verificações e o smoke. `bin/selo_proporcao.py:163`, `app/docs/CORTES.json:1372` |
| `app/docs/LEIS.md:398` | `PROPORCAO-POR-RISCO-B3-RESPOSTA` | **Próprio corte.** `motivo_b` classifica um caminho com a lista recebida. O corte exige que todos os arquivos da obra passem e condiciona a ampliação da lista a novo corte. `bin/selo_proporcao.py:110`, `bin/selo_proporcao.py:151`, `app/docs/CORTES.json:1379` |
| `app/docs/LEIS.md:399` | `PROPORCAO-POR-RISCO-DOCS-E-PWA` | **Próprio corte.** `motivo_b` aplica listas recebidas. O corte nomeia a inclusão de `app/docs/*.md` e as três exceções de PWA. `bin/selo_proporcao.py:110`, `app/docs/CORTES.json:1386` |
| `app/docs/LEIS.md:403` | `O168-JUIZ-DO-VEREDITO` | **Próprio corte.** O método lista respostas sem veredito. O corte também determina que o CSF use esse predicado para decidir sobre o pai ou destino seguro. `app/chamados/models.py:2022`, `app/ponto/supra_juiz.py:728`, `app/docs/CORTES.json:1414` |
| `app/docs/LEIS.md:404` | `RESPOSTAS-COERENCIA-1.1` | **Mantém.** `estado_inicial` recebe ausência sem anexo em `aguardando_documento` quando o tipo exige o comprovante. `app/ponto/services/ausencia.py:926`, `app/docs/CORTES.json:1421` |
| `app/docs/LEIS.md:405` | `RESPOSTAS-COERENCIA-1.2` | **Próprio corte.** `vencendo` só aceita períodos adquiridos na janela. A classe `vencido` e sua exibição separada também fazem parte do corte. `app/ferias/models.py:255`, `app/ferias/views.py:37`, `app/docs/CORTES.json:1428` |
| `app/docs/LEIS.md:406` | `RESPOSTAS-COERENCIA-1.3` | **Mantém.** O juiz cobra uma fração de pelo menos 14 dias pelo máximo da lista. As demais frações entram na contagem, sem mínimo individual nesse predicado. `app/ferias/models.py:251`, `app/ferias/models.py:264`, `app/docs/CORTES.json:1435` |
| `app/docs/LEIS.md:419` | `E3-V10-DEGRAU-DONO-E-PORTA` | **Próprio corte.** `_portas_da_tarefa` escolhe dono e rota a partir de ações e ofertas já apuradas. O corte também fixa o juiz do vencimento e manda contar os dias sem porta. `app/chamados/services/tarefa_do_dia.py:790`, `app/docs/CORTES.json:1533` |
| `app/docs/LEIS.md:420` | `LU-01` | **Mantém.** `_portas_da_tarefa` seleciona a porta do chamado e publica o dono do residual `decidir` pela escada de verbos. `app/chamados/services/tarefa_do_dia.py:839`, `app/chamados/services/tarefa_do_dia.py:864`, `app/chamados/juizes.py:1917`, `app/docs/CORTES.json:1540` |
| `app/docs/LEIS.md:421` | `LU-02` | **Mantém.** Residuais históricos ou `None` ficam fora da seleção. Sem outra ação alcançável, a rota fica vazia. `app/chamados/services/verbos.py:18`, `app/chamados/services/tarefa_do_dia.py:833`, `app/docs/CORTES.json:1547` |
| `app/docs/LEIS.md:422` | `LU-03` | **Próprio corte.** A função publica a ação direta do admin como porta. O corte também manda o vigia ler o juiz para preencher seus baldes. `app/chamados/services/tarefa_do_dia.py:852`, `app/chamados/services/vigia_fio.py:644`, `app/docs/CORTES.json:1554` |
| `app/docs/LEIS.md:424` | `LU-05` | **Mantém.** `DONO_DO_FIO` põe `ninguem` no balde próprio `sem_acao_disponivel` da Folha. `app/folha/retrato_folha.py:228`, `app/docs/CORTES.json:1568` |
| `app/docs/LEIS.md:425` | `LU-06` | **Mantém.** O corte nomeia `particao_do_app` como regra única e remete a cura de resposta sem texto a outro corte. A partição lê o juiz da resposta. `app/chamados/services/pergunta_no_app.py:106`, `app/docs/CORTES.json:1575` |
| `app/docs/LEIS.md:426` | `LU-07` | **Mantém.** `_portas_da_tarefa` publica `porta_app` quando o dono é o colaborador. `app/chamados/services/tarefa_do_dia.py:844`, `app/docs/CORTES.json:1582` |
| `app/docs/LEIS.md:428` | `LU-09` | **Mantém.** O fluxo seleciona a pergunta pela `batida_origem` e trata a foto mesmo fora do prazo. `app/api/foto_recebida.py:38`, `app/api/foto_recebida.py:99`, `app/docs/CORTES.json:1596` |
| `app/docs/LEIS.md:434` | `LU-15` | **Próprio corte.** `q_dos_fatos` filtra perguntas por motivo, data e marco. O corte define a identidade do chamado pela chave do catálogo e pelo dia do fato. `app/chamados/models.py:3283`, `app/docs/CORTES.json:1638` |
| `app/docs/LEIS.md:440` | `LU-21` | **Mantém.** `recobrar_questionario` renova o prazo do chamado e registra a recobrança na auditoria. `app/chamados/services/disputa_emissao.py:1872`, `app/chamados/services/disputa_emissao.py:1889`, `app/docs/CORTES.json:1680` |
| `app/docs/LEIS.md:449` | `GRADE-FOLGA-JUIZ (GRADE-v5)` | **Próprio corte.** O predicado julga uma folga candidata. O corte também fixa o universo da pessoa e nomeia o juiz que seleciona a folga do dia. `app/ponto/precedencia.py:206`, `app/ponto/precedencia.py:212`, `app/docs/CORTES.json:1750` |
| `app/docs/LEIS.md:450` | `VETO-EC-NONE + JUIZ-MOTIVO-DO-VETO` | **Próprio corte.** `motivo_do_veto` devolve a razão do veto. O corte abrange cinco módulos, o efeito de cadastro e a passagem do ato humano com trilha. `app/ponto/services/furos_vetados.py:30`, `app/docs/CORTES.json:1757` |
| `app/docs/LEIS.md:452` | `E3-STATUS-JUIZ (ADR 0002 D4)` | **Mantém.** `status_do_dia_lavrado` delega ao mesmo juiz em lote a decisão entre o estado lavrado e o anterior ao encerramento. `app/ponto/status_dia.py:201`, `app/docs/CORTES.json:1778` |
| `app/docs/LEIS.md:453` | `FIO-E0-V4 (FIO-COM-ASSENTO-E0)` | **Próprio corte.** `tarefa_do_dia` responde por ações, donos e portas. O corte também condiciona a existência do juiz à retirada certificada dos cinco respondedores anteriores. `app/chamados/services/tarefa_do_dia.py:1240`, `app/docs/CORTES.json:1785` |
| `app/docs/LEIS.md:479` | `END-L1-1800` | **Mantém.** `botao_da_proposta` decide a oferta a partir da proposta e do vínculo, inclusive para propostas fora da C7. `app/escala/services/cadastro_realidade.py:907`, `app/docs/CORTES.json:1998` |
| `app/docs/LEIS.md:480` | `END-L2-1800` | **Próprio corte.** O predicado identifica o 6x1 com A2 ou A8. A ação no Plano de Folgas e a supressão do botão de troca são decididas pelos consumidores. `app/escala/services/cadastro_realidade.py:795`, `app/escala/services/cadastro_realidade.py:886`, `app/escala/services/cadastro_realidade.py:922`, `app/docs/CORTES.json:2005` |
| `app/docs/LEIS.md:492` | `LEI-RESOLVER-COM-PERGUNTA-ABERTA-2311-1306` | **Próprio corte.** `veredito_celula` executa o ato sob trava. O calendário decide a oferta do botão, que também faz parte do corte. `app/ponto/services/veredito_celula.py:349`, `app/colaboradores/services/calendario.py:96`, `app/docs/CORTES.json:2326` |
| `app/docs/LEIS.md:500` | `RESPOSTA-LEI-C20-PURO-2311-1450` | **Próprio corte.** A função confere a trava e relê o dono. O corte também muda o que o C20 consulta e situa a entrega depois da F5. `app/chamados/services/trava_do_colaborador.py:87`, `app/chamados/juizes.py:1174`, `app/docs/CORTES.json:2390` |
| `app/docs/LEIS.md:508` | `PARCIAL-BORDA-V2-2511` | **Próprio corte.** A função julga a borda da batida real pela direção. O corte também preserva a regra inclusiva do marco previsto e determina o uso do juiz pelo suprajuiz. `app/ponto/turnos.py:2743`, `app/docs/CORTES.json:2459` |
| `app/docs/LEIS.md:511` | `FOLGA-ALCANCA-O-DIA-0312-0950` | **Próprio corte.** `alterar_folga` é uma das portas. O corte abrange também `lancar_folga`, o DIFF antes da gravação e a decisão por competência. `app/escala/folgas.py:318`, `app/escala/folgas.py:422`, `app/docs/CORTES.json:2499` |
| `app/docs/LEIS.md:513` | `ESPELHO-ONLINE-0312-1810` | **Próprio corte.** O skill registra a premissa da folha on-line e os efeitos para o DP. O corte também decide três aplicações concretas, incluindo aviso e trilha no caso 8. `.claude/skills/dinheiro-e-exportacao/SKILL.md:25`, `app/docs/CORTES.json:2515` |
| `app/docs/LEIS.md:514` | `TELA-JUIZ-DESTINO-0312-2200` | **Próprio corte.** `destino_volta` valida o destino. O corte também manda todas as portas de volta e a ponte WebView consultarem o juiz. `app/core/respostas.py:80`, `app/core/views.py:1231`, `app/api/views.py:3007`, `app/docs/CORTES.json:2522` |
| `app/docs/LEIS.md:520` | `SELO-SO-QUANDO-MUDA-1212-0840` | **Próprio corte.** `escopo_host` decide o alcance da bateria intermediária. O corte também fixa a bateria completa no pouso e manda retirar a segunda execução do disjuntor. `bin/suite_impacto.py:199`, `app/docs/CORTES.json:2571` |
| `app/docs/LEIS.md:523` | `PETREA-CODEX-1212-0945` | **Próprio corte.** A cláusula atual incorpora a antecipação da reescrita pelo aval das 09:50. O prazo original das 09:45 fica registrado no próprio corte. `CLAUDE.md:293`, `CLAUDE.md:303`, `app/docs/CORTES.json:2595`, `app/docs/CORTES.json:2603` |
| `app/docs/LEIS.md:524` | `PETREA-CODEX-JA-1212-0950` | **Mantém.** A cláusula declara vigência imediata, aplica o marco de abertura das obras e cita DIETA-CODEX e HOOK-STOP-9G no rito anterior. `CLAUDE.md:297`, `CLAUDE.md:303`, `app/docs/CORTES.json:2603` |

### RED e verificações locais

- A checagem em memória acusou as 20 remissões na base e passou com a edição. Cada mutante restaurou, em uma cópia em memória, a antiga remissão `regra viva em ...` de uma única linha, preservando seu ID e as outras 19 correções. Cada mutante fez a checagem acusar exatamente a linha restaurada. Não há arquivo de teste novo na cópia. `app/docs/LEIS.md:397`, `app/docs/LEIS.md:434`, `app/docs/LEIS.md:492`, `app/docs/LEIS.md:523`
- Passaram na cópia `test_leis_indice`, `test_inventario_gerador` (28 + 2 testes) e `test_mapa_juizes`. O selo do índice verifica os IDs e por isso também passou na base. `bin/tests/test_leis_indice.sh:34`, `bin/tests/test_inventario_gerador.sh:6`, `bin/tests/test_mapa_juizes.sh:66`
- Certificação pelo Code e pelo opus, execução na main e dados de produção [nao verificado].

## 13/12 17:11 · sessao fb1d0d4cdc4c · PAR-PELO-TURNO · construtor · origem=Code

RESUMO: achado | proximo: Code rodar a suíte com Django e conferir os REDs pendentes | onde: app/chamados/veredito_lavrado.py:90

Ajustei somente os 14 arquivos de teste do brief. Os 377 métodos de teste foram preservados e os 14 arquivos compilam. O recorte direto sem banco passou com três testes. A suíte integral, os casos com banco e o Ruff ficam [nao verificado]. A rodada mais ampla encontrou `ModuleNotFoundError` para `django.db`. `app/ponto/tests/test_razao_sobra_c6_txt_sem_banco.py:14` · `app/ponto/tests/test_razao_sobra_c11_sem_banco.py:67` · `app/chamados/veredito_lavrado.py:90` · `app/core/tests/test_contract_esmeril.py:22`

| Bloco | Prova anterior → prova ajustada | Mutante |
|---|---|---|
| **D1 · col476 e folga 5a, 6 e K6** | A prévia e a guarda partiam de emissão sem conferência. As fixtures usam o escritor de teste existente para criar pedido concluído e carimbo da mesma tentativa, com versão reconhecida e lista vazia. A prévia ainda identifica o TXT vigente. A guarda ainda cobra o acervo intacto. `app/folha/tests/test_raiz_disputa_col476.py:281` · `app/escala/tests/test_folga_alcanca_o_dia.py:159` · `app/escala/tests/test_folga_alcanca_o_dia.py:241` · `app/escala/tests/test_folga_alcanca_o_dia.py:304` · `app/folha/porta_export.py:985` | Omitir a conferência volta à recusa antes do `create`, conforme a he_c35. `x_vermelhos_c35.txt:1` · `app/folha/models.py:179` |
| **D2 · ordem e carimbo** | A prova da view procurava a montagem no corpo antigo. Agora executa os caminhos de recusa e liberação até a delegação. A prova do carimbo segue o delegado e cobra os abertos gravados nos dois sentidos e a presença de registro. `app/folha/tests/test_porta_do_export.py:613` · `app/ponto/tests/test_razao_sobra_c6_txt_sem_banco.py:14` · `app/folha/views.py:136` · `app/folha/views.py:202` | Em memória, ignorar a recusa, ler os abertos da apuração ou admitir colaborador sem registro derrubou as provas. `app/folha/views.py:137` · `app/folha/views.py:205` · `app/folha/views.py:225` |
| **D3 · C13** | As provas exigiam que a falha da sombra subisse. Agora cobram registro da falha de alimentação ou escrita, rollback da sombra e preservação do mensal e da lavra `motor`. A falha do motor ainda propaga e desfaz a revisão. `app/ponto/tests/test_feriado_um_juiz.py:152` · `app/ponto/tests/test_feriado_um_juiz.py:259` · `app/ponto/tests/test_feriado_um_juiz.py:619` · `app/ponto/services/fechamento.py:1520` · `x_aval.txt:1` | Fazer a falha da sombra voltar a propagar, remover seu savepoint ou retirar o rollback do motor. Execução [nao verificado]. |
| **D4 · E9** | A foto esperava zero e um campo de aviso. Agora cobra `dias=None` e `datas=None` na foto e o colaborador sem dia julgado em `par_nao_medido`, ao lado de outro apto. `app/ponto/tests/test_par_pelo_turno_he_c28.py:182` · `app/folha/retrato_folha.py:1245` · `app/folha/porta_export.py:590` · `app/docs/LEIS.md:61` | Converter ausência em zero ou descartar o aviso sem data. Execução [nao verificado]. |
| **D5 · calendário** | O dublê devolvia nenhuma candidata. A fixture liga a produtora real e cobra 15 minutos riscados, zero sem risco e uma apuração. `app/ponto/tests/test_razao_sobra_c11_sem_banco.py:67` · `app/colaboradores/services/calendario.py:518` · `app/docs/LEIS.md:117` | Riscar sem recorte publicado ou informar 14 minutos derrubou a prova em memória. `app/colaboradores/services/calendario.py:760` |
| **D6 · col129** | A fixture antiga esperava `BATIDA` para E07/S17. Agora cobra o par fechado de 600 minutos, teto de 480 e C9. O caso da porta inclui E22 órfã e cobra somente a regularização. A geometria foi verificada com o juiz em memória. `app/ponto/tests/test_col129_teto_vira_lista.py:209` · `app/ponto/tests/test_col129_teto_vira_lista.py:223` · `app/ponto/turnos.py:1613` · `app/ponto/management/commands/e6_oraculo.py:198` | Suprimir C9 no par fechado ou devolver o wizard ao dono `BATIDA`. Execução pela lista [nao verificado]. `app/escala/services/cadastro_realidade.py:813` |
| **D7 · B27** | B27c rotulava por `pk` e falhava antes da conta. Agora usa `id` e mantém as 24 ordens, 540 minutos e pausa de 60. B-B27 volta a registrar o caso por `self.confere`, com as asserções de geometria e perguntas preservadas. `app/ponto/tests/test_o287_leg2_absurdos_do_esmeril.py:378` · `app/ponto/tests/test_o280_bateria_da_lei.py:4957` · `app/docs/LEIS.md:159` | Apagar o registro acusou `['B-B27']` na matriz extraída. Restaurar `b.pk` reproduz o erro descrito na he_c35. `app/ponto/tests/test_o280_bateria_da_lei.py:1084` · `x_vermelhos_c35.txt:1` |
| **D8 · Ruff** | As oito referências de laço agora são vinculadas nas funções e o import sem uso saiu. `app/ponto/tests/test_par_pelo_turno_he_c28.py:115` · `app/ponto/tests/test_par_pelo_turno_he_c29.py:83` · `app/ponto/tests/test_par_pelo_turno_p17.py:66` · `app/ponto/tests/test_par_pelo_turno_he_c35.py:15` | Restaurar as capturas livres e o import reintroduz os diagnósticos esperados `B023` e `F401`. Ruff [nao verificado]. `x_vermelhos_c35.txt:1` |
| **D9 · Partido** | Comparei com o corpo de hash `1ab73f3c…`. O Partido continua agrupando pelo dia julgado, consultando a pausa julgada por identidade, entregando o vão sem gozo à partição e lendo a cauda autorizada para HE. O único acréscimo publica a partição vazia no retorno aberto. Registrei `9014b54a…` após essa revisão. `app/ponto/motor_calculo_v2.py:3367` · `app/ponto/motor_calculo_v2.py:3409` · `app/ponto/motor_calculo_v2.py:3437` · `app/ponto/motor_calculo_v2.py:3596` · `app/ponto/tests/test_ramo2b_c2u_escopo.py:76` | Retirar `_publicar_particao(periodo, ())` restaurou exatamente o hash anterior e derrubou o selo extraído. `app/ponto/motor_calculo_v2.py:3372` |

A certificação da suíte e dos REDs segue com o Code e o opus verificador. `app/docs/LEIS.md:149`

## 13/12 17:10 · sessao 6d29eddf42ab · PAR-PELO-TURNO · construtor · origem=Code

RESUMO: bloqueia 2 | proximo: capturar o SQL do selo do calendário e rodar o mypy no ambiente do Code | onde: app/core/tests/test_selo_performance.py:409, app/core/tests/test_contract_mypy.py:19

- **Envelope C30/E2.** O adaptador vinculava ao envelope apenas os blocos exatos da pausa. Agora vincula também o fragmento contido, pelo instante e pela identidade da marca quando a ponta coincide. O RED cobra um único crédito de **480 min com 60 min de pausa**, mais **120 min** do par distinto no mesmo dia. O mensal consome esse vínculo no veto que já existe. `app/ponto/adaptador_motor.py:67,179` · `app/ponto/motor_calculo_v2.py:2708` · `app/ponto/tests/test_par_pelo_turno_he_c37.py:16`
- **Lâmpada B1.** Os dois montadores entregam ao construtor da coluna a ocorrência já casada. O cartório recebe `['pk', 4]` na lâmpada das **07:14**, sem novo pareamento. `app/escala/utils.py:315,663,709,830,1861` · `app/ponto/services/cartorio.py:751,764` · `app/ponto/tests/test_par_pelo_turno_he_c37.py:40`
- **Retrato de HE.** Retirei `avisos_he_do_par` do retrato. O RED de P5 cobra **43 min** em `pontas`, que é o campo lido pela Gestão. O RED c34 cobra identidade e instante no motor e no espelho, e confere os **240 min** na Gestão. `app/ponto/services/he_pendente_lavrado.py:94` · `app/ponto/services/gestao_he.py:147,223` · `app/ponto/janela_he.py:204` · `app/ponto/services/espelho.py:419` · `app/ponto/tests/test_par_pelo_turno_he_c34.py:17` · `app/ponto/tests/test_par_pelo_turno_he_c37.py:76`

**Bloqueios restantes**

- **Calendário.** O anexo registra **56 consultas para um teto de 55**. Na sonda em memória com a entrada órfã da fixture, o mensal solicitou uma leitura de `DecisaoHE` no início e fez zero leituras por dia. Essa solicitação nasce no motor, fora dos ARQUIVOS. A atribuição da 56ª consulta a essa leitura fica [nao verificado], pois a rota não pôde rodar com Django nesta cópia. `x_vermelhos_c35.txt:2` · `app/core/tests/test_selo_performance.py:257,314,409` · `app/colaboradores/services/calendario.py:697` · `app/ponto/services/espelho.py:382` · `app/ponto/motor_calculo_v2.py:1630,1645,2629`
- **Mypy.** A tentativa com `mypy.ini` retornou `No module named mypy`. O erro de tipagem e seu arquivo de origem ficam [nao verificado]. `app/mypy.ini:4` · `app/core/tests/test_contract_mypy.py:19`

**RED-CERTO.** Em memória, com as fronteiras de Django e ORM substituídas, passaram 19 testes selecionados. Cada RED novo falhou na base e com seu mutante pelo motivo esperado: crédito extra de 120 min, identidade ausente nos dois montadores e chave adicional no retrato, respectivamente. A suíte integral e o efeito em produção ficam [nao verificado]. A certificação cabe ao Code e ao opus. `app/ponto/tests/test_par_pelo_turno_he_c37.py:16,40,76` · `app/ponto/tests/test_par_pelo_turno_he_c30.py:242` · `app/ponto/tests/test_par_pelo_turno_he_c28.py:34` · `app/ponto/tests/test_par_pelo_turno_p5.py:10`

**Mutantes**, conferidos com `git apply --check` a partir da raiz da cópia. Cada bloco pode ser aplicado separadamente. `app/ponto/adaptador_motor.py:176` · `app/escala/utils.py:327` · `app/ponto/services/he_pendente_lavrado.py:103`

```diff
--- a/app/ponto/adaptador_motor.py
+++ b/app/ponto/adaptador_motor.py
@@ -176,11 +176,6 @@
                 continue
             if partido:
                 for par in _blocos_julgados(t, 'segunda_receita'):
-                    if par.identidade not in envelopes_registrados:
-                        for envelope in envelopes_com_blocos:
-                            if _fragmento_contido(par, envelope):
-                                periodos.envelopes_por_fragmento.setdefault(par.identidade, set()).add(
-                                    envelope.identidade)
                     if (periodos.envelopes_por_fragmento.get(par.identidade, set()) & vistos
                             or (par.identidade[1] is None and par.identidade[0] in marcas_julgadas)):
                         continue
```

```diff
--- a/app/escala/utils.py
+++ b/app/escala/utils.py
@@ -327,10 +327,6 @@
     delta = int(round((instante - dt_prev).total_seconds() / 60.0))
     celula = {'tipo': tipo_m, 'papel': tipo_m, 'hora': instante.strftime('%H:%M'),
               'delta': delta, 'status': status_do_delta(delta), 'tipo_real': tipo_real}
-    if len(loc) > 3 and loc[3] is not None:
-        from ponto.turnos import identidade_da_batida
-
-        celula['identidade_batida'] = identidade_da_batida(loc[3])
     if publicar_instante:
         celula['instante_batida'] = instante.isoformat()
     return celula
```

```diff
--- a/app/ponto/services/he_pendente_lavrado.py
+++ b/app/ponto/services/he_pendente_lavrado.py
@@ -103,6 +103,7 @@
                 'minutos': minutos_fora_do_dia(dia),
                 'pontas': [{campo: ponta.get(campo) for campo in ('hora', 'marco', 'minutos', 'sentido')}
                            for ponta in pontas],
+                'avisos_he_do_par': [dict(ponta) for ponta in pontas],
             })
     if dias:
         # O denominador da Gestão inclui todos os dias com batida na competência.
```

## 13/12 17:08 · sessao ad55b40a8fda · LOST-UPDATE-AUSENCIA · construtor · origem=Code

Implementei a c9 e registrei D1–D5 em [app/r.md](/home/ronald/wt-codex-lost-update-ausencia-125715/app/r.md:1). C4 e C7 usam o mesmo auxiliar, que configura `lock_timeout` de 1 s e `statement_timeout` de 6 s na conexão da thread, fecha a conexão e relança o erro ao teste. As esperas de C5 e do teste de trava já tinham limites, detalhados no relato. [Auxiliar](/home/ronald/wt-codex-lost-update-ausencia-125715/app/ponto/tests/test_lost_update_ausencia.py:46) · [Censo](/home/ronald/wt-codex-lost-update-ausencia-125715/app/r.md:9) [nao verificado]

O teste com conexão simulada passou com a c9 e falhou com o auxiliar antigo de C7. Os dois mutantes removem, separadamente, o `SET lock_timeout` e o `SET statement_timeout`. Ambos falharam na asserção que exige os dois comandos antes do ato. [Teste](/home/ronald/wt-codex-lost-update-ausencia-125715/app/ponto/tests/test_lost_update_ausencia.py:62) · [Resultado local](/home/ronald/wt-codex-lost-update-ausencia-125715/app/r.md:18) [nao verificado]

O Ruff retornou 127 porque o executável não estava disponível. O `55P03` do mutante 07 no PostgreSQL e a certificação RED-CERTO seguem [nao verificado]. [Pendências](/home/ronald/wt-codex-lost-update-ausencia-125715/app/r.md:19)

## 13/12 17:04 · sessao 648042968655 · LOST-UPDATE-AUSENCIA · leitura · origem=Code

RESUMO: achado | proximo: registrar complemento em MEDIR | onde: app/docs/BACKLOG.md:2658

**1. Dono.** `PISTA-CERTIFICA-POUSO` já prevê “fila com teto de tempo e cancelamento”. A classe entra como complemento dessa linha. `app/docs/BACKLOG.md:2658`

> | PISTA-CERTIFICA-POUSO | 11/12 16:49 ENTRADA-DE-OBRA: MEDIR; instrumento REGISTRADO + CENSO em curso (aval PISTA-CERTIFICA-POUSO 16/11 15:4x); contrato PISTA-2 nao muda; construcao so com aval novo citando o censo; padrao=n/a (instrumento); rota da pre-opus da espinha + leitura da trava entram aqui (C1 PISTA-VOLTOU 17/11 08:4x) | 3 pecas: imagem por DIGEST da VM a cada job; fila com teto de tempo e cancelamento; paridade digest+hash da arvore no inicio (falha fechada). Selo: MEDIDA-SUITE com hash e digest; contador pista 24 h. | censo FEITO 16/11: paridade parcial; faltam as 3 pecas; scripts da pista nao lidos (comando para Ronald no censo:17); construcao so com aval novo | ../logs/AVAIS-1515/pista_certifica_pouso_1611.txt | 16/11 |

**2. Já faz?** `suite.sh` deixa a duração pós-aceite sem teto no cliente. Os 30 min limitam a estimativa de fila, os 60 s limitam a chamada `pede`, e após o aceite `espera` só tem keepalive de SSH. `pista_certifica.sh` recebe o log e o recibo ao final e valida as provas. O teto no lançador remoto fica **[nao verificado]**. `bin/suite.sh:429`, `bin/suite.sh:547`, `bin/suite.sh:589`, `bin/suite.sh:670`, `bin/suite.sh:690`, `bin/suite.sh:716`, `bin/suite.sh:792`, `bin/pista_certifica.sh:29–36`, `bin/pista_certifica.sh:48–79`

**3. Quanto afeta.** Filtrei os recibos pelo campo `inicio`, de 06/12/2026 17:00 a 13/12/2026 17:00, e contei por host. Para cada recibo, comparei `fim − inicio` com `3.600 s`, usando `>` estrito. Nenhum passou de 1 h, então a lista de `(id, duração, rc)` fica vazia. `x_recibos.txt:110–2417` [nao verificado]

| Host | Com recibo | Mais de 1 h | Pedidos sem recibo |
|---|---:|---:|---:|
| `pista` | 403 | 0 | 16 |
| `pista3` | 1.904 | 0 | 23 |
| `?` | 1 | 0 | — |
| **Total** | **2.308** | **0** | **39** |

Para os pedidos sem recibo, usei o horário do ID para filtrar o aceite. Dos 39, **38 têm duração e desfecho [nao verificado]**. O outro é `1213153711_afa94a85`, da `pista3`, informado à parte como cancelado. A conta pelos horários informados é **16:58 − 15:37 = 81 min**. São **0 casos acima de 1 h com recibo + 1 cancelamento informado à parte**. O `rc`, o tempo efetivo de ocupação da vaga e a causa ficam **[nao verificado]**. `x_pedidos.txt:2–40`, `x_pedidos.txt:29`, `x_recibos.txt:110–2417`

**4. Cabe na origem?** Se a causa for espera por lock SQL, cabe `SET LOCAL lock_timeout` no próprio teste, como já se faz na cópia. Para avisar, dá para usar o `rodando desde` do `estado` que a rota já consulta. Para garantir a liberação da vaga, o teto precisa atuar no lançador remoto, com cancelamento e recibo. A causa deste caso e o suporte do lançador a esse teto ficam **[nao verificado]**. `app/chamados/tests/test_e4c_f5_plantio_concorrente.py:42–45`, `bin/suite.sh:501–509`, `bin/suite.sh:540–542`, `app/docs/BACKLOG.md:2658`

| PISTA-CERTIFICA-POUSO | MEDIR, complemento. 0/2.308 recibos >1 h, 1 cancelado à parte (81 min). Usar `estado` para aviso por idade, confirmar a causa e medir o teto no lançador. Pronto quando a expiração liberar a vaga e gerar recibo. `app/docs/BACKLOG.md:2658`, `x_recibos.txt:110–2417`, `x_pedidos.txt:29` |

## 13/12 17:02 · sessao 1861542efefb · LOST-UPDATE-AUSENCIA · verificador · origem=Code

RESUMO: verde | proximo: construir c9 e refazer o recorte_c8 | onde: x_brief_c9.md:21 [nao verificado]

1. **Aval.** A PARADA 6(a) só preaprova cancelar job de volta superada. Este job exigia a ordem específica de `x_aval.txt:2`. Nos trechos lidos, não encontrei conflito com lei ou outro aval. Há precedente de ordem específica para cancelar job pendurado e refazer o teste com limite. `.claude/skills/paradas-e-avais/SKILL.md:52`, `app/docs/PROMPTS.md:3481`, `CLAUDE.md:24`.

2. **Teste.** A leitura aponta `test_cron_escalona_duas_vencidas_quando_a_primeira_muda_de_empresa` pela causa do brief. O mutante trava o Colaborador antes de chegar ao gancho da Empresa. O `UPDATE` da outra conexão espera essa linha, e `result(timeout=12)` expira sem encerrar a thread que o executor aguarda. A identidade do teste na execução cancelada fica [nao verificado]. `x_brief_c9.md:8`, `x_c7.py.txt:51`, `x_c7.py.txt:195`, `app/chamados/models.py:3202`, `x_fatos.txt:61`.

   Nos outros casos dos quatro anexos, não encontrei espera de trava sem limite com o mutante 07. C4 já tem limites de 1 s para trava e 6 s por comando. C5 tem 8 s por comando e esperas de `Event` de até 12 s. `trava` tem 6 s por comando e esperas de `Event` de até 8 s. Os outros usos do auxiliar em C7 chamam `pg_terminate_backend` com 5 s de espera. `x_c4.py.txt:24`, `x_c5.py.txt:60`, `x_c5.py.txt:79`, `x_c5.py.txt:159`, `x_trava.py.txt:47`, `x_trava.py.txt:62`, `x_c7.py.txt:67`.

3. **Brief.** A cura fica nos testes da própria obra. O auxiliar leva o limite à conexão que disputa a trava e reaproveita os prazos já usados em C4. O recorte continua sendo a etapa seguinte exigida pelo aval. `x_brief_c9.md:6`, `x_brief_c9.md:21`, `x_c4.py.txt:28`, `x_aval.txt:3`. [nao verificado]

**À parte**

- Dono e contagem de jobs acima de 1 h nos últimos sete dias [nao verificado]. `x_aval.txt:4`.

## 13/12 17:01 · sessao 2aac61c27179 · PAR-PELO-TURNO · leitura · origem=Code

RESUMO: vermelho | bloqueia 11 | proximo: curar a seleção do envelope e fechar os selos, depois medir a suíte integral | onde: app/ponto/adaptador_motor.py:127

O recorte registrou **36 vermelhos em 981 testes**, com 27 falhas e 9 erros. Os 11 bloqueios contam causas agrupadas, conforme a coluna **Bloqueia**. A suíte integral verde segue exigida para o pouso. Efeito em produção, dinheiro gravado e alteração de competência exportada ficam [nao verificado]. O filtro de avisos sem data está fora desta triagem. [x_vermelhos_c35.txt:1–2, x_emenda_v3.txt:1, CLAUDE.md:164, app/relatorios/pdf_espelho.py:300]

`p/` abrevia `app/ponto/` e `f/` abrevia `app/folha/`. A origem temporal compara os blocos com a triagem da he_c32. [x_triagem_he_c32.md:1, x_vermelhos_c35.txt:2]

| Blocos | Causa e classe | O que a regra manda esperar → menor cura | Origem / bloqueia |
|---|---|---|---|
| **2 · C30 envelope, E2** | **REGRESSÃO de produção.** O adaptador vincula ao envelope só os blocos exatos derivados da pausa. O fragmento 08–10 de C30 e o 07–09 de E2 escapam do veto mensal. Produtor real da sobreposição [nao verificado]. [p/adaptador_motor.py:59,127,169, p/motor_calculo_v2.py:2708] | D4, C06b/C07 e P7 exigem um envelope de **480 min**, pausa julgada de **60** e crédito único, preservando pares distintos no dia. Corrigir o vínculo na seleção do adaptador e conferir o veto mensal. [p/tests/test_par_pelo_turno_he_c30.py:247–267, p/tests/test_par_pelo_turno_he_c28.py:38–52, app/docs/LEIS.md:159] | Dois blocos novos da causa C06b/C07 da c32. **Sim, PRONTO.** [x_triagem_he_c32.md:1, x_emenda_v3.txt:1] |
| **2 · ata B1, singular e por turno** | **REGRESSÃO de produção.** Os dois montadores passam pelo alinhador que deixa a identidade fora da coluna. O cartório já copia a identidade quando ela chega. [app/escala/utils.py:315,658,705,826,1857, p/services/cartorio.py:751,764] | LEI-AKITA 2 manda transportar `['pk', 4]` na ocorrência acesa de 07:14. Levar a identidade da batida já casada ao construtor da coluna em `app/escala/utils.py`. Gravação da fixture [nao verificado]. [CLAUDE.md:14, p/tests/test_atela_pergunta_sem_par.py:269–286, p/services/cartorio.py:1378,1615,2191] | **c32**, com a perda remanescente na grade após a cura do serializador. **Sim, dúvida na ata.** [x_triagem_he_c32.md:1, x_relatorio_he_c34.md:12, x_emenda_v3.txt:1] |
| **7 · seis C5/C6 do retrato e P5** | **TESTE com formato antigo.** A igualdade integral acusa a chave adicional `avisos_he_do_par`. A Gestão lê `pontas`, e o único leitor literal encontrado da chave nova do retrato é o RED c34. Leitor dinâmico [nao verificado]. [p/services/he_pendente_lavrado.py:94–106, p/services/gestao_he.py:147,223, p/tests/test_par_pelo_turno_he_c34.py:29–34] | L-097 e os cortes da recusa exigem **240 pendentes sem pagar** nos C5/C6 e **43 pendentes** no P5. Retirar a projeção órfã em `he_pendente_lavrado.py:106` e cobrar identidade e instante no motor e no espelho no RED c34. [app/docs/LEIS.md:117,139, app/docs/PROMPTS.md:3302–3303, x_contrato_v5_2.md:33, p/tests/test_feriado_um_juiz_porta.py:1517, p/tests/test_par_pelo_turno_p5.py:40] | A chave nasceu na **c34**. Os seis já falhavam por zero dias na c32. P5 entrou agora. **Sim, órfão da volta sai no mesmo commit.** [x_triagem_he_c32.md:1, x_emenda_v3.txt:1] |
| **3 · col476, folga 5a e 6/K6** | **TESTE com preparação antiga.** `registrar` é chamado sem conferência de hoje e recusa antes do `create`. [f/tests/test_raiz_disputa_col476.py:284, app/escala/tests/test_folga_alcanca_o_dia.py:158, f/models.py:179, f/porta_export.py:392–395] | Desde 11/2026, esperar recusa sem medição. Para preparar o TXT entregue, criar nas duas fixtures pedido concluído e carimbo da mesma tentativa, com versão reconhecida e `par_nao_medido=[]`. Preservar as provas de prévia e guarda da exportada. [f/porta_export.py:1493–1507, f/tests/test_porta_do_export.py:33–48, p/tests/test_par_pelo_turno_he_c30.py:70–80] | **c32. Sim, PRONTO das provas de emissão e guarda.** [x_triagem_he_c32.md:1, x_emenda_v3.txt:1] |
| **2 · ordem da view e carimbo em ambos os sentidos** | **TESTE com chamada antiga.** Um procura o `filter` no corpo antigo da view. O outro procura `with` no primeiro nível da AST. [f/tests/test_porta_do_export.py:610–617, p/tests/test_razao_sobra_c6_txt_sem_banco.py:45–62] | Cobrar a porta antes da montagem e o carimbo pelos abertos gravados nos dois sentidos. Corrigir as duas provas para seguir a delegação a `_gerar_txt_conferido` e o savepoint atual. [f/views.py:136–166,191–228, app/docs/LEIS.md:115] | **c32. Fila do instrumento.** [x_triagem_he_c32.md:1, x_emenda_v3.txt:1] |
| **2 · C13, alimentação e escrita da sombra** | **TESTE com expectativa antiga.** Ambos exigem exceção propagada da sombra após a mudança D4. [p/tests/test_feriado_um_juiz.py:152–158,247,630–635, p/services/fechamento.py:1530,1563–1585] | O aval manda registrar a falha e desfazer o savepoint da sombra, preservando mensal e lavra `motor`. Falha do motor ainda desfaz ambos. Corrigir os dois subcasos em `test_feriado_um_juiz.py`. O RED transacional de 240 min fica [nao verificado]. [x_aval.txt:1, p/services/fechamento.py:1520, p/tests/test_par_pelo_turno_he_c35.py:146] | Vermelhos **novos na c35**. **Fila do ajuste de teste.** [x_relatorio_he_c35.md:9, x_emenda_v3.txt:1] |
| **2 · C9 antecipação e pausa na cauda** | **FORA DO CONTRATO, sombra.** A alimentação usa o trabalhado ou corta na base, e a regra legada refaz a HE pelo previsto. A sombra retorna **3 h de HE100** e **0 h de HE50**, respectivamente. Insumos exatos da execução [nao verificado]. [p/calculador/alimentacao.py:165–171,612–613,641–650, p/calculador/regras.py:917–958, p/tests/test_feriado_um_juiz_porta.py:161] | L-095/L-097 e P3 cobram do motor **2 h HE50 e 2 h HE100** nos dois casos. Na raia da sombra, transportar as parcelas autorizadas em `alimentacao.py` e `regras.py`. O TXT prova transporte e bloqueio. [app/docs/LEIS.md:115,117, p/tests/test_feriado_um_juiz_porta.py:970–976,1026–1038, x_aval.txt:1] | Antecipação **c32**. Cauda já falhava na Gestão e agora chega à sombra. **Fila da sombra.** [x_triagem_he_c32.md:1, x_aval.txt:1] |
| **1 · F3b** | **FORA DO CONTRATO, releitura.** O dia só de FT pula a redistribuição e conserva `480/480/True` no período. As somas da rubrica já passaram com zero HE. [p/calculador/periodo.py:784–788,826–833, p/tests/test_o280_bateria_da_lei.py:4370–4376] | Corte de 19/09 e Súmula 146, conforme F3b, cobram **FT 480 e HE `0/0/False`** na releitura. Curar em `periodo.py`, distinguindo esse FT da dobra C9 autorizada de 540. [p/tests/test_o280_bateria_da_lei.py:4355–4365, p/tests/test_par_pelo_turno_he_c35.py:109–129] | Bloco **novo**. **Fila da releitura.** [x_triagem_he_c32.md:1, x_aval.txt:1] |
| **1 · B22** | **FORA DO CONTRATO na releitura. Causa desconhecida.** O contador só vê `periodos`. Se o aberto caiu em `periodos_ft` na rodada [nao verificado]. [p/tests/test_o280_bateria_da_lei.py:165–177, p/motor_calculo_v2.py:2913–2939] | L-088/L-115 cobram **um aberto, zero trabalhado e zero FT** no dia seguinte, com ID da marca. Rastrear juiz, resultado e releitura antes de definir o arquivo da cura. [p/tests/test_o287_leg2_absurdos_do_esmeril.py:209–214,251–257, app/docs/LEIS.md:122,158] | **c32. Fila da releitura.** [x_triagem_he_c32.md:1, x_aval.txt:1] |
| **1 · E9, cadastro zero** | **TESTE com expectativa antiga.** A foto devolve `dias=None` por falta de contagem e a montagem sequer publica a chave da asserção seguinte. [f/retrato_folha.py:1245–1275, p/tests/test_par_pelo_turno_he_c28.py:182–197] | L-003 exige **`None`** na foto. A fatia 1 cobra aviso sem data e **NÃO MEDIDO** na testemunha. Ajustar E9 em `test_par_pelo_turno_he_c28.py` e usar o RED c34 para o transporte. [app/docs/LEIS.md:61, x_contrato_v5_2.md:33, p/tests/test_par_pelo_turno_he_c34.py:57–81] | **c32. Fila da foto.** [x_triagem_he_c32.md:1, x_emenda_v3.txt:1] |
| **1 · calendário riscado** | **TESTE com fixture incompleta.** O mock de `marcar_pontas_fora` devolve `[]`, então o calendário fica sem candidata para consultar o recorte publicado. [app/chamados/tests/e3_lu3_apoio.py:116,133, app/colaboradores/services/calendario.py:518–527] | L-097 cobra **15 min riscados**, zero sem risco e uma só apuração. Ligar a produtora real ou fornecer sua candidata na fixture de `test_razao_sobra_c11_sem_banco.py`. Projeção de produção [nao verificado]. [app/docs/LEIS.md:117, p/tests/test_razao_sobra_c11_sem_banco.py:74–99, x_contrato_v5_2.md:32] | **c32. Fila da fatia 3.** [x_triagem_he_c32.md:1, x_emenda_v3.txt:1] |
| **2 · col129, dono BATIDA** | **TESTE com premissa antiga.** A fixture tem E07/S17. PAR-V6 fecha os 600 min abaixo de 26 h, sinaliza C9 acima de 480 e deixa a prova sem a órfã que sustentaria `BATIDA`. [p/tests/test_col129_teto_vira_lista.py:174,197–220, p/turnos.py:1613–1620, p/management/commands/e6_oraculo.py:98–110,198–212] | Cobrar o par fechado nessa fixture. Para provar a porta `BATIDA`, montar órfã real em `test_col129_teto_vira_lista.py` e cobrar apenas regularização. [app/docs/PROMPTS.md:1480,2852, app/docs/LEIS.md:124, app/escala/services/cadastro_realidade.py:813–825] | **c32**, causa localizada nesta leitura. **Fila do teste.** [x_triagem_he_c32.md:1, x_emenda_v3.txt:1] |
| **1 · B27c, permutações** | **TESTE com fixture incompatível.** `_B` fornece `id` e o rótulo do subteste acessa `pk` antes da conta. [p/tests/test_o280_bateria_da_lei.py:105, p/tests/test_o287_leg2_absurdos_do_esmeril.py:378–387] | P10 cobra **24 ordens, 540 trabalhados e pausa 60**. Usar `b.id` para rotular no teste. [p/tests/test_o287_leg2_absurdos_do_esmeril.py:378–387] | **c32. Fila da fixture.** [x_triagem_he_c32.md:1, x_emenda_v3.txt:1] |
| **1 · matriz B-B27** | **GERADO, catraca de cobertura.** As 24 permutações existem, mas os testes deixaram de registrar o caso declarado `B-B27` no corpo que a matriz inspeciona. [p/tests/test_o280_bateria_da_lei.py:868,1073–1085,4957–4972] | L-114 exige exercício reconhecido. Usar `self.confere('B-B27', …)` na prova existente em `test_o280_bateria_da_lei.py`, preservando as asserções de geometria e perguntas. [app/docs/LEIS.md:159, p/tests/test_o280_bateria_da_lei.py:4957–4972] | **c32. Sim, PRONTO.** [x_triagem_he_c32.md:1, x_emenda_v3.txt:1] |
| **1 · desempenho do calendário** | **REGRESSÃO de desempenho. Causa desconhecida.** A rota fez **56 consultas**, teto **55**. A consulta excedente [nao verificado]. [app/core/tests/test_selo_performance.py:349–355,409–413] | C8 manda conservar o teto sem justificativa escrita. Capturar a consulta excedente na rota e corrigir sua origem, ainda [nao verificado]. [PLANO_PISCADA.md:10–14, app/colaboradores/views.py:2045] | **c32. Sim, dúvida e selo.** [x_triagem_he_c32.md:1, x_emenda_v3.txt:1] |
| **1 · Ruff** | **GERADO, estilo.** Oito `B023` herdados e um `F401` novo, `SEGUINTE`. [x_vermelhos_c35.txt:2, p/tests/test_par_pelo_turno_he_c35.py:15] | Esperar `rc=0`. Vincular variáveis em `test_par_pelo_turno_he_c28.py:115`, `test_par_pelo_turno_he_c29.py:84–88` e `test_par_pelo_turno_p17.py:66`. Remover o import em `test_par_pelo_turno_he_c35.py:15`. [app/core/tests/test_contract_esmeril.py:22–24] | **c32 + c35. Sim, selo.** [x_triagem_he_c32.md:1, x_emenda_v3.txt:1] |
| **1 · mypy** | **GERADO, tipo. Causa desconhecida.** O recorte traz `rc=1` e notas, com diagnóstico cortado pelo selo. [app/core/tests/test_contract_mypy.py:19–26] | Esperar `rc=0` com a configuração vigente. Colher o erro integral e corrigir no arquivo de origem [nao verificado]. [app/core/tests/test_contract_mypy.py:19–26] | **c32. Sim, selo e dúvida.** [x_triagem_he_c32.md:1, x_emenda_v3.txt:1] |
| **1 · hash do Partido** | **GERADO, corpo congelado.** O hash de `MotorTurnoPartido` diverge do corpo registrado. [p/tests/test_ramo2b_c2u_escopo.py:76–85, p/motor_calculo_v2.py:3349] | O controle exige hash do corpo revisado, com dia julgado, pausa, vão e cauda conforme C17/L-097. Registrar o hash em `test_ramo2b_c2u_escopo.py` depois de revisar a seleção. [p/tests/test_ramo2b_c2u_escopo.py:76–85, app/docs/LEIS.md:117] | **Novo. Sim, selo.** [x_triagem_he_c32.md:1, x_emenda_v3.txt:1] |
| **2 · composição e CLASSIFICAR** | **GERADO, catracas.** A composição medida mudou com as funções de identidade. `CLASSIFICAR` acrescenta `segmentos_do_motor` e `reler` a A2−A1. [app/core/medida_turno_do_par.py:391–400,442–453, app/core/tests/test_medida_turno_do_par.py:140,330] | Conferir o censo e registrar ambos no mesmo commit em `test_medida_turno_do_par.py`, preservando os limites oficiais. [app/core/tests/test_medida_turno_do_par.py:510–514,638–644] | **c32. Sim, PRONTO.** [x_triagem_he_c32.md:1, x_emenda_v3.txt:1] |
| **2 · diagrama e mutante** | **GERADO, mapa.** As duas checagens acusam `MAPA.md`, inclusive após restaurar o mutante. Mudança exata que alterou o mapa [nao verificado]. [app/core/tests/test_selo_diagrama_do_codigo.py:44–47,85–98] | Esperar igualdade com a árvore final. Regenerar `app/docs/MAPA.md` pelo gerador oficial e conferir o selo. [app/core/management/commands/gerar_diagrama.py:858–865,920–934] | **c32. Sim, selo.** [x_triagem_he_c32.md:1, x_emenda_v3.txt:1] |

**Paralelo.** Seleção, identidade da ata, retirada da chave do retrato, fixtures de emissão, provas estruturais do TXT, C13, col129, calendário riscado e matriz têm arquivos de cura distintos. Dividem arquivo os dois registros da catraca, E9 e Ruff em `test_par_pelo_turno_he_c28.py`, e B27c e a eventual adequação da fixture de B22 em `test_o287_leg2_absurdos_do_esmeril.py`. Hash, censo e mapa devem ser conferidos sobre a árvore curada. Sobreposição com mypy, a consulta extra e a origem de B22 [nao verificado]. [p/adaptador_motor.py:127, app/escala/utils.py:315, p/services/he_pendente_lavrado.py:106, f/tests/test_raiz_disputa_col476.py:284, app/escala/tests/test_folga_alcanca_o_dia.py:158, f/tests/test_porta_do_export.py:616, p/tests/test_razao_sobra_c6_txt_sem_banco.py:48, p/tests/test_feriado_um_juiz.py:633, p/tests/test_col129_teto_vira_lista.py:213, p/tests/test_razao_sobra_c11_sem_banco.py:74, p/tests/test_o280_bateria_da_lei.py:4957, app/core/tests/test_medida_turno_do_par.py:510,638, p/tests/test_par_pelo_turno_he_c28.py:115,196, p/tests/test_o287_leg2_absurdos_do_esmeril.py:256,383, p/tests/test_ramo2b_c2u_escopo.py:85, app/core/management/commands/gerar_diagrama.py:861]

## 13/12 16:59 · sessao 709ee6c264c8 · - · - · origem=Ronald (tmux)

- **2 Col129 — TESTE, herdado.** A fixture tem E07/S17, 600 min diante do teto de 480. O PAR-V6 fecha o par dentro de 26 h e carimba C9. O teste pressupõe que o teto separou a saída. `ESTRUTURA` é o resultado observado para o par fechado com duas marcas. A prova da porta `BATIDA` precisa de uma fixture com órfã real. A cura fica no teste. Fila pelo achado. [app/ponto/tests/test_col129_teto_vira_lista.py:174] [app/ponto/tests/test_col129_teto_vira_lista.py:197] [app/docs/PROMPTS.md:1480] [app/docs/PROMPTS.md:2852] [app/ponto/turnos.py:1462] [app/ponto/turnos.py:1617] [app/ponto/management/commands/e6_oraculo.py:104] [app/escala/services/cadastro_realidade.py:821] [nao verificado]
- **1 desempenho — selo, herdado, bloqueia.** Calendário fez 56 consultas e o teto é 55. Causa da consulta extra [nao verificado]. Capturar SQL no segundo acesso e curar na origem. [app/core/tests/test_selo_performance.py:257] [app/core/tests/test_selo_performance.py:340] [app/core/tests/test_selo_performance.py:413] [PLANO_PISCADA.md:10] [x_emenda_v3.txt:1]
- **1 Ruff — GERADO, bloqueia.** Vincular as variáveis dos oito `B023` herdados e remover o import `SEGUINTE` novo. O selo exige retorno zero. [app/ponto/tests/test_par_pelo_turno_he_c28.py:115] [app/ponto/tests/test_par_pelo_turno_he_c29.py:84] [app/ponto/tests/test_par_pelo_turno_p17.py:66] [app/ponto/tests/test_par_pelo_turno_he_c35.py:15] [app/core/tests/test_contract_esmeril.py:24]
- **1 mypy — GERADO, herdado, bloqueia.** Retorno 1, causa [nao verificado]. Obter diagnóstico completo e curar na origem, preservando o contrato de retorno zero. [app/core/tests/test_contract_mypy.py:19] [x_emenda_v3.txt:1]
- **2 composição e CLASSIFICAR — GERADO, herdado, bloqueia.** O censo lido em memória confirma que a composição perde `folgas_do_periodo` e `_geometria_do_plantao`, ganha `copiar_batida_para_parear` e `identidade_da_batida`. A2−A1 ganha `segmentos_do_motor` e `reler`. Os totais 8/52 e A1/B1 5/49 conferem. Revisar e registrar ambos no mesmo arquivo e commit. [app/core/medida_turno_do_par.py:391] [app/core/medida_turno_do_par.py:442] [app/core/tests/test_medida_turno_do_par.py:39] [app/core/tests/test_medida_turno_do_par.py:138] [app/core/tests/test_medida_turno_do_par.py:330] [app/core/tests/test_medida_turno_do_par.py:638] [nao verificado]
- **2 diagrama — GERADO, herdado, bloqueia.** Um `MAPA.md` desatualizado derruba a comparação normal e a checagem após restaurar o mutante. Regenerar pelo gerador oficial. A diferença exata [nao verificado]. [app/core/tests/test_selo_diagrama_do_codigo.py:44] [app/core/tests/test_selo_diagrama_do_codigo.py:85] [app/core/management/commands/gerar_diagrama.py:920] [bin/gerar_diagrama.py:15]

Ruff divide `test_par_pelo_turno_he_c28.py` com qualquer ajuste de prova de E2 ou E9. Composição e CLASSIFICAR dividem `test_medida_turno_do_par.py`. Diagrama tem saída própria, mas sua conferência e a do censo dependem da árvore final. [app/ponto/tests/test_par_pelo_turno_he_c28.py:52] [app/ponto/tests/test_par_pelo_turno_he_c28.py:115] [app/ponto/tests/test_par_pelo_turno_he_c28.py:196] [app/core/tests/test_medida_turno_do_par.py:140] [app/core/tests/test_medida_turno_do_par.py:330] [app/core/management/commands/gerar_diagrama.py:861] [app/core/medida_turno_do_par.py:458]

## 13/12 16:59 · sessao 09528b00e462 · - · - · origem=Ronald (tmux)

| Blocos | Causa, regra e cura |
|---:|---|
| 7 | **TESTE com formato antigo.** C5/C6 param ao comparar o retrato inteiro, e P5 para na mesma comparação. `pontas` conserva 240 ou 43 minutos e aparece a chave aditiva `avisos_he_do_par`. C5/C6 já falhavam na c32 ao receber zero dias. A divergência de formato e o vermelho de P5 aparecem nesta volta. L-097 e os cortes da recusa mandam preservar a pendência e a decisão. P9 cobra IDs na publicação do par. A projeção extra no retrato só tem leitura literal no RED novo da c34. A menor cura conforme a lista fechada é retirar essa projeção e manter a prova dos IDs no motor e no espelho. [app/ponto/services/he_pendente_lavrado.py:94–106, app/ponto/tests/test_feriado_um_juiz_porta.py:1517, app/ponto/tests/test_par_pelo_turno_p5.py:33–41, app/ponto/tests/test_par_pelo_turno_he_c34.py:29–34, app/docs/LEIS.md:117, app/docs/PROMPTS.md:3302–3303, x_contrato_v5_2.md:1] |
| 2 | **TESTE com regra antiga, novo na c35.** C13 exige propagar duas falhas da sombra. O aval manda registrar a falha, desfazer só o savepoint da sombra e conservar mensal e lavra do motor, também com `propagar_falha=True`. Ajustar `test_feriado_um_juiz.py`, preservando a asserção de rollback integral quando é o motor que falha. A execução do RED transacional de 240 minutos segue [nao verificado]. [app/ponto/tests/test_feriado_um_juiz.py:152–158,247,630–635, app/ponto/services/fechamento.py:1520,1530,1563–1585, app/ponto/tests/test_par_pelo_turno_he_c35.py:146, x_aval.txt:1] |
| 2 | **FORA DO CONTRATO, fila da sombra.** A leitura usa o trabalhado integral na antecipação e recorta à base quando a cauda vem na saída. O cálculo legado aplica o previsto sobre esse insumo, enquanto os totais de HE publicados só alimentam o split noturno. Isso explica 3 h de HE100 em vez de 2 h na antecipação e 0 h de HE50 em vez de 2 h na cauda. Os insumos efetivos da rodada ficam [nao verificado]. A menor cura na sombra seria transportar as parcelas autorizadas e publicadas em `alimentacao.py` e `regras.py`. A bateria pela regra cobra 2 h de HE50 e 2 h de HE100 do motor nos dois casos. O primeiro é herdado. O segundo já era vermelho na Gestão e agora chega à divergência da sombra. [app/ponto/calculador/alimentacao.py:165–171,612–613,641–650, app/ponto/calculador/regras.py:721,884–886,917–958, app/ponto/tests/test_feriado_um_juiz_porta.py:161,970–976,1026–1038, app/docs/LEIS.md:115,117, x_aval.txt:1] |
| 1 | **TESTE com expectativa antiga, herdado.** E9 deve esperar `dias=None` no `cadastro_zero` pela L-003 e pela definição da fonte. A foto sequer publica a chave da asserção seguinte. Cobrar o aviso sem data e `NÃO MEDIDO` na testemunha da c34. Cura em `test_par_pelo_turno_he_c28.py`, também tocado pelo Ruff. [app/ponto/tests/test_par_pelo_turno_he_c28.py:182–197, app/folha/retrato_folha.py:1209–1211,1245–1275, app/ponto/tests/test_par_pelo_turno_he_c34.py:57–81, app/docs/LEIS.md:61] |
| 1 | **TESTE com fixture incompleta, herdado.** O calendário recebe o mapa de recortes só quando há candidata da grade. A fixture substitui `marcar_pontas_fora` por mock vazio e o teste só prepara a grade e o resultado do motor. Ajustar `test_razao_sobra_c11_sem_banco.py` para fornecer a candidata na forma real e cobrar riscado aos 15 minutos, zero sem riscado e uma apuração. A projeção real pertence à fatia 3 e ocorrência em produção fica [nao verificado]. [app/chamados/tests/e3_lu3_apoio.py:116,133, app/ponto/tests/test_razao_sobra_c11_sem_banco.py:74–99, app/colaboradores/services/calendario.py:518–527,693–704,759, app/ponto/janela_he.py:315–321, app/docs/LEIS.md:117] |

As curas no retrato, C13 e fixture do calendário podem correr em paralelo. Se a cura de C5/C6 for feita na asserção, ela divide `test_feriado_um_juiz_porta.py` com a adequação da prova das duas divergências da sombra. [app/ponto/services/he_pendente_lavrado.py:106, app/ponto/tests/test_feriado_um_juiz.py:633, app/ponto/tests/test_razao_sobra_c11_sem_banco.py:74, app/ponto/tests/test_feriado_um_juiz_porta.py:161,1517]

## 13/12 16:59 · sessao 26c9e6eabf88 · SELOS-DE-HOST-VERMELHOS-NO-MAIN · verificador · origem=Code

RESUMO: bloqueia 1 | fila 2 | proximo: corrigir os remetimentos do índice | onde: app/docs/LEIS.md:434

**BLOQUEIA**

1. **Remetimentos do índice.** `LU-15` decide a identidade do chamado pela chave do catálogo e pelo dia do fato, mas remete a um filtro de **perguntas** por motivo, data e marco. `LEI-RESOLVER-COM-PERGUNTA-ABERTA` remete só à execução do ato. A oferta do botão, que o corte também decide, está no calendário. As duas entradas podem remeter ao próprio corte. `app/docs/LEIS.md:434`, `app/docs/CORTES.json:1638`, `app/chamados/models.py:3283`, `app/docs/LEIS.md:492`, `app/docs/CORTES.json:2326`, `app/ponto/services/veredito_celula.py:349`, `app/colaboradores/services/calendario.py:96`

**FILA**

1. Uma entrada inteira dentro de comentário ainda satisfaz o selo. A limitação é herdada. A checagem do destino das setas saiu por decisão do laço. `bin/tests/test_leis_indice.sh:37`, `x_laco.md:12`
2. `nascente` rejeita duplicatas no formato usado pelas tabelas. Em memória, aceitou uma segunda declaração HTML sem aspas, forma sem produtor encontrado. O leitor herdado do campo `lei` também aceitou pergunta duplicada na FILA. `app/folha/tests/_inventario_bateria.py:41`, `app/folha/tests/_inventario_bateria.py:80`, `app/folha/tests/_inventario_bateria.py:131`, `app/docs/FILA.md:65`

**Conferido.** Os três bloqueios anteriores foram tratados. FOL‑07 confere a rubrica e a data de `montar_bloco_falta`, FOL‑14 confere a vigência por `competencia_entregue` e Dono do Dia remete ao próprio corte. Os patches ficam fora do commit por decisão da sessão. O diff acrescenta 138 entradas ao índice e preserva o texto e a numeração das leis. O filtro genérico saiu. Sobrou o `PYTHONDONTWRITEBYTECODE` no selo. `app/folha/tests/test_inventario_folha.py:231`, `app/folha/tests/test_inventario_folha.py:437`, `app/docs/LEIS.md:487`, `x_brief_m4.md:24`, `app/docs/LEIS.md:397`, `app/docs/LEIS.md:574`, `bin/tests/test_leis_indice.sh:16`

As 65 nascentes resolvem. As quatro baterias escrevem `nascente`, gerador e censo leem pelo resolvedor comum, e o `relato` publica a emissão e os docs. O selo lê os IDs do índice. O gerador do mapa lê o motivo de `SEM_JUIZ`, e os leitores de produção encontrados usam as chaves. O mapa regenerado bate byte a byte. `app/ponto/tests/test_inventario_escala.py:254`, `app/ponto/tests/test_inventario_ausencia.py:148`, `app/folha/tests/test_inventario_folha.py:221`, `app/folha/tests/test_inventario_competencia.py:430`, `bin/gerar_inventario.py:265`, `app/folha/tests/_inventario_c3_mutantes.py:132`, `bin/relato.sh:175`, `bin/relato.sh:232`, `bin/tests/test_leis_indice.sh:52`, `app/core/juizes.py:1239`, `app/core/management/commands/gerar_diagrama.py:753`, `bin/gerar_mapa_juizes.py:48`

Os três selos passaram na cópia. Em memória, o mutante 01 deu `OK` indevido, o 02 aceitou a duplicata, o 03 caiu por âncora ausente e os mutantes 04–06 acusaram os IDs retirados do índice. Main, banco, produção, logs dos patches e ato das 81 cópias [nao verificado]. `bin/tests/test_inventario_gerador.sh:6`, `bin/tests/test_mapa_juizes.sh:66`, `bin/tests/test_grade_fonte_em_dados.py:738`, `bin/tests/test_grade_fonte_em_dados.py:993`, `bin/gerar_inventario.py:265`, `bin/tests/test_leis_indice.sh:52`

## 13/12 16:58 · sessao e691076e7058 · ACORDA-NA-PORTA-USO · verificador · origem=Code

RESUMO: bloqueia 7 | fila 2 | proximo: corrigir a cadeia e repetir o aceite real | onde: bin/acorda.py:267

**BLOQUEIA**

1. **RED-CERTO.** RED e mutantes recebem o SHA limpo da cura e rodam recortes comuns da suite. A falha esperada sai `1` e interrompe a cadeia antes dos mutantes. O selo da fase A entrega `0` pelo dublê. `bin/acorda.py:67` · `bin/acorda.py:267` · `bin/acorda.py:472` · `bin/suite.sh:799` · `bin/tests/test_acorda.sh:864`
2. **Transição sem devolução.** Em memória, uma fase A ainda sem gatilho deixou publicar C com recibo de outra volta e outro SHA. O token confere o texto anterior, mas a guarda só barra `pendente` e `aguarda_recibo`. `bin/colher_rc.py:87` · `bin/colher_rc.py:121` · `bin/colher_rc.py:139`
3. **I1/I3, juiz aprova plano que a ACORDA recusa.** `--confere` aceita quebra de linha entre elos. A porta grava a cadeia literalmente e pode anunciar `sim`. O leitor pega só a primeira linha de `- cadeia:`. Confirmei a divergência em memória. `bin/acorda.py:142` · `bin/acorda.py:170` · `bin/codex_pergunta.sh:601` · `bin/codex_pergunta.sh:1192`
4. **I6 e diagnóstico incompletos.** Uma chamada encadeada com pergunta ilegível sai antes do trap e fica sem `CODEX_ARMADO`. A recusa inicial da gramática cita a etapa e a causa. Se o lançador mudar depois dessa checagem, a porta ainda pode armar e `_plano` descarta o motivo. `bin/codex_pergunta.sh:127` · `bin/codex_pergunta.sh:557` · `bin/codex_pergunta.sh:587` · `bin/codex_pergunta.sh:1066` · `bin/acorda.py:184`
5. **Trilha pode adotar recibo antigo ou rejeitar recibo novo.** O leitor usa o par de caminhos e trunca a publicação ao segundo, sem conferir o SHA gravado. Em memória, aceitou par anterior à publicação no mesmo segundo. Também rejeitou recibo já pronto quando o `LANCADO`, gravado depois do GO, caiu no segundo seguinte. `bin/acorda.py:283` · `bin/acorda.py:300` · `bin/acorda.py:490` · `bin/rc_sem_colher.py:304`
6. **O teto pode vencer em silêncio.** Sem gatilho, sai `DEVOLVIDO motivo=prazo_publicacao` na trilha, mas `OBRA PARADA` exige o arquivo e a Espera Única volta a consultar por `.rc`. O cron ainda mede o teto antes de reler e revalidar o plano, deixando trabalho entre a checagem e o GO. `bin/acorda.py:272` · `bin/acorda.py:455` · `bin/acorda.py:476` · `bin/rc_sem_colher.py:687` · `bin/disjuntor.py:3929`
7. **A volta troca infra 71 por vermelho 1.** A suite sem pista recusa com `71`, sem VM. A volta converte esse código em `1`. A ACORDA pode recuperar a causa pelo log, mas publica `rc=1`. `bin/suite.sh:829` · `bin/volta_intermediaria.sh:44` · `bin/volta_intermediaria.sh:62` · `bin/acorda.py:230` · `bin/acorda.py:406`

**FILA**

- Trilha sem quebra final trava os disparos seguintes, embora o leitor a ignore. Com dono vivo segurando `lanca.lock`, ACORDA e colheita esperam sem teto. São comportamentos herdados. `bin/acorda.py:439` · `bin/acorda.py:451` · `bin/colher_rc.py:176` · `bin/rc_sem_colher.py:300`
- Meta ocupada faz a sondagem da lease retornar falso e pode listar obra viva como ociosa se faltarem os outros sinais. `bin/rc_sem_colher.py:785` · `bin/rc_sem_colher.py:850`

**Fronteiras e selos.** A porta escreve `estado`, `quem`, `travada por`, `lanca`, `sha` e `cadeia`. A colheita preserva o armado e publica o candidato na transição. `_plano` lê os seis campos. A sessão fornece o gatilho, a ACORDA publica os recibos de etapa e o wrapper escreve o sidecar da resposta. `_recibo`, `_zero` e `_rc_de` interpretam o rc separadamente. A trilha usa caminhos relativos à raiz e hora local em segundos. V6 usa caminho relativo à obra e minuto local do mtime. `_trilha` usa hora, evento e caminhos, e a ACORDA lê o detalhe de `DEVOLVIDO` para deduplicar. PID, geração e SHA da trilha ficam fora da prova de consumo. `bin/codex_pergunta.sh:599` · `bin/codex_pergunta.sh:828` · `bin/colher_rc.py:87` · `bin/colher_rc.py:112` · `bin/acorda.py:164` · `bin/acorda.py:195` · `bin/acorda.py:309` · `bin/acorda.py:451` · `bin/rc_sem_colher.py:219` · `bin/rc_sem_colher.py:293` · `bin/rc_sem_colher.py:319`

O lock serializa passagens, e os caminhos completos distinguem obras com nomes parecidos. Morte entre reserva e lançamento deixa reserva sem prova. Após `LANCADO`, sem recibo, espera até o prazo. O recibo da ACORDA é publicado inteiro por link. Arquivo de plano e marca têm renames separados. Arquivamento da mensagem antes de armar, JUIZ-FECHADA, PROIBIDOS e B3 no merge conferem pelo diff e código. `bin/acorda.py:297` · `bin/acorda.py:404` · `bin/acorda.py:439` · `bin/acorda.py:490` · `bin/colher_rc.py:180` · `bin/codex_pergunta.sh:277` · `bin/codex_pergunta.sh:646` · `bin/disjuntor.py:2400`

Passaram os nove casos de cadeia e a colheita em memória. O positivo da porta perdeu a leitura do plano completo por `_plano`; a junção real confere só a cadeia. O selo novo entra na bateria de host. Selos integrais, mordida dos mutantes, formas atuais em `logs/`, órfãos restantes, cron/F2 em uso e aceite real em 2 h com `armadas > 0`, `LANCADO > 0` e devolução: [nao verificado]. `bin/tests/test_acorda_cadeia_v2.sh:245` · `bin/tests/test_colher_rc.sh:721` · `bin/tests/test_codex_pergunta.sh:1219` · `bin/tests/test_codex_pergunta.sh:1330` · `bin/suite_impacto_host.sh:7` · `app/docs/BACKLOG.md:2539`

## 13/12 16:58 · sessao e5f0b5bc6994 · - · - · origem=Ronald (tmux)

| Blocos | Causa, regra e cura |
|---|---|
| 2 — seleção C30 e E2 | **Regressão de produção no caminho do mensal**, com produtor real da sobreposição [nao verificado]. O adaptador só liga ao envelope os blocos que coincidem por completo com os recortes derivados da pausa. O fragmento 08–10 de C30 tem IDs próprios. O bloco 07–09 de E2 compartilha a entrada, mas termina antes da primeira pausa. Os dois escapam do veto. D4, C06b/C07 e P7 exigem um envelope de 480, com pausa 60 onde julgada. Corrigir o vínculo na seleção do adaptador e manter o veto no mensal. Bloqueia pela prova obrigatória. Dois blocos novos da família já vista na c32. [app/ponto/adaptador_motor.py:59,127,169; app/ponto/motor_calculo_v2.py:2708; app/ponto/tests/test_par_pelo_turno_he_c30.py:247; app/ponto/tests/test_par_pelo_turno_he_c28.py:38; x_triagem_he_c32.md] |
| 1 — B27c | **Teste com fixture incompatível**, herdado. `_B` tem `id`, e o `subTest` acessa `pk` antes de executar. Usar `id` para rotular a permutação, preservando os 24 casos com 540 trabalhados, pausa de 60 e zero indenização/abertos, P10. Resultado após corrigir a fixture [nao verificado]. [app/ponto/tests/test_o280_bateria_da_lei.py:105; app/ponto/tests/test_o287_leg2_absurdos_do_esmeril.py:378] |
| 1 — cobertura B-B27 | **Gerado, catraca da matriz**, herdado. Declarado `mes`, sem exercício reconhecido no corpo da bateria. Exercitar de fato o caso de invariância da ordem no arquivo da matriz. Bloqueia por PRONTO, L-114. [app/ponto/tests/test_o280_bateria_da_lei.py:868,1073; app/docs/LEIS.md:159; app/docs/PROMPTS.md:1250] |
| 1 — hash Partido | **Gerado, composição congelada**, novo. O teste compara o hash do corpo da classe inteira, e o corpo mudou. Após validar D2/F11 e revisar o corpo autorizado, registrar seu hash em `test_ramo2b_c2u_escopo.py`, preservando comportamento L-097/C17. [app/ponto/tests/test_ramo2b_c2u_escopo.py:76; app/ponto/motor_calculo_v2.py:3349; app/docs/LEIS.md:117] |
| 1 — F3b | **Fora do contrato, releitura**, bloco novo. O motor escreve a dobra individual de 480, o mensal deixa o FT fora da soma, e a releitura pula o dia só de FT preservando os campos individuais. Corte de 19/09 e Súmula 146 conforme F3b exigem FT 480 e HE individual 0/0/False na releitura. A cura local distingue a folga comum do F3b da dobra C9 autorizada de 540 que o D6(c) manda preservar. Fila pelo aval da sombra. [app/ponto/motor_calculo_v2.py:3691,3739; app/ponto/calculador/periodo.py:785,825; app/ponto/tests/test_o280_bateria_da_lei.py:4355; app/ponto/tests/test_par_pelo_turno_he_c35.py:109; x_aval.txt:1] |
| 1 — B22 | **Fora do contrato no empacotamento observado da releitura**, herdado. Causa da contagem [nao verificado]. Hipótese verificável é o aberto cair em `periodos_ft` no dia de folga do 12x36, enquanto a métrica conta só `periodos`. Diagnosticar essa passagem antes de mexer na expectativa de um aberto, zero trabalho/FT e identidade da última marca, L-088/L-115. A segunda asserção também acessa `.pk` de uma `_B` que só oferece `id`. [app/ponto/tests/test_o287_leg2_absurdos_do_esmeril.py:232,245; app/ponto/tests/test_o280_bateria_da_lei.py:105,165,1120; app/escala/models.py:1300; app/ponto/motor_calculo_v2.py:2868,2913; app/docs/LEIS.md:122,158] |

## 13/12 16:56 · sessao e89533f73fc2 · PAR-PELO-TURNO · construtor · origem=Code

RESUMO: verde | proximo: Code certifica a suíte e os REDs, opus verifica | onde: app/relatorios/pdf_espelho.py:300

O coletor mensal preserva o aviso sem dia e continua excluindo avisos datados fora da janela. O PDF exibe o rótulo completo publicado pelo motor em um parágrafo próprio, sem o corte de 40 caracteres do cabeçalho. O filtro de sobras usa o ID da batida e já aceita o aviso sem dia. A porta do TXT chama o mesmo coletor. [pdf_espelho.py:300](/home/ronald/wt-codex-par-pelo-turno-165300/app/relatorios/pdf_espelho.py:300) · [pdf_espelho.py:387](/home/ronald/wt-codex-par-pelo-turno-165300/app/relatorios/pdf_espelho.py:387) · [espelho.py:247](/home/ronald/wt-codex-par-pelo-turno-165300/app/ponto/services/espelho.py:247) · [porta_export.py:623](/home/ronald/wt-codex-par-pelo-turno-165300/app/folha/porta_export.py:623) [nao verificado]

**RED-CERTO em memória.** Com substitutos para Django e ReportLab, a base falhou com `TypeError` no coletor e com a ausência do rótulo no desenho. Os dois testes passaram com a cura. Cada mutante reproduziu apenas a falha correspondente e passou em `git apply --check`. Suíte integral, PDF renderizado com ReportLab e execução da porta do TXT [nao verificado]. [Teste do coletor](/home/ronald/wt-codex-par-pelo-turno-165300/app/ponto/tests/test_par_pelo_turno_he_c36.py:24) · [Teste do desenho](/home/ronald/wt-codex-par-pelo-turno-165300/app/ponto/tests/test_par_pelo_turno_he_c36.py:47) [nao verificado]

**Mutantes para o `r.md`**, aplicáveis separadamente sobre a entrega.

1. Remover a guarda `None` restaura a comparação entre `date` e `None`. [pdf_espelho.py:302](/home/ronald/wt-codex-par-pelo-turno-165300/app/relatorios/pdf_espelho.py:302)

```diff
--- a/app/relatorios/pdf_espelho.py
+++ b/app/relatorios/pdf_espelho.py
@@ -301,3 +301,3 @@
             (a for a in resultado.anomalias
-             if a.dia_turno is None or data_ini <= a.dia_turno <= fim_dos_cards), dias),
+             if data_ini <= a.dia_turno <= fim_dos_cards), dias),
         'entradas_turno_aberto': set().union(*(dia['entradas_turno_aberto'] for dia in dias)),
```

2. Remover o parágrafo do aviso sem dia faz a causa publicada sumir do desenho. [pdf_espelho.py:394](/home/ronald/wt-codex-par-pelo-turno-165300/app/relatorios/pdf_espelho.py:394) [nao verificado]

```diff
--- a/app/relatorios/pdf_espelho.py
+++ b/app/relatorios/pdf_espelho.py
@@ -393,5 +393,2 @@
     story.append(_t_tit)
-    for aviso in anomalias:
-        if aviso.dia_turno is None:
-            story.append(Paragraph(escape(getattr(aviso, 'rotulo', str(aviso))), style_alerta))
 
```

## 13/12 16:52 · sessao 2e45585f7135 · TELA-DIZ-TIPO-DO-TOQUE · verificador · origem=Code

RESUMO: verde | fila 3 | proximo: liberar c2 | onde: app/templates/ponto/bater_ponto_v2.html:175

**BLOQUEIA — 0**

- O bloqueio da c1 fechou. “Este toque não foi registrado.” fala da tentativa atual. A frase da API vem intacta e fala da marca anterior. Nas duas views, `ignorada_intervalo` só sai quando a porta recusa a colisão antes do `create`. Uma marca reaproveitada sai como `ja_registrada`. `app/templates/ponto/bater_ponto_v2.html:175` · `app/api/views_core.py:664` · `app/api/views.py:675` · `app/ponto/registro_batida.py:219` · `app/ponto/services/resposta_batida.py:22`
- Sem regressão da volta em `ok`, `ja_registrada`, confirmação indeterminada, erro HTTP ou offline. O rótulo 2xx e o toast HTTP usam `textContent`. O `innerHTML` da confirmação recebe só o ícone. `app/templates/ponto/bater_ponto_v2.html:154` · `app/templates/ponto/bater_ponto_v2.html:169` · `app/templates/ponto/bater_ponto_v2.html:371` · `app/templates/core/_dialogo.html:37`
- O RED fecha nas duas cascas pela leitura do código. A c1 e M1 perdem a recusa. M2 acrescenta recusa à repetição. M3 pinta `E` de laranja. M4 dá check aos três corpos sem mensagem. Na main são sete falhas por casca: cor e texto do sucesso, dois avisos fixos e três status conhecidos sem mensagem. A candidata passou no recorte. O significado de `volta rc=0`, os valores das asserções e a reexecução independente ficam [nao verificado]. `x_red.txt:1` · `x_red.txt:3` · `x_red.txt:18` · `app/ponto/tests/test_tela_diz_o_que_o_servidor_disse.py:141` · `app/ponto/tests/test_tela_diz_o_que_o_servidor_disse.py:153`

**FILA — 3 da main**

- Acentos ausentes na frase de conflito. `app/api/views_core.py:674` · `app/api/views.py:685`
- Replay offline retira a pendência em 2xx sem mostrar o desfecho individual. `app/static/pwa.js:158`
- Confirmação online omite o aviso e os metadados da disputa. `app/api/views_core.py:800` · `app/templates/ponto/bater_ponto_v2.html:173`

## 13/12 16:50 · sessao d428c2d9662e · LIMPEZA-3-DISCO-1212-1318 · verificador · origem=Code

RESUMO: verde | proximo: seco com lista e bytes no RELATO | onde: bin/retencao_disco.py:562

- O diff tira a trava por obra e preserva uso recente, hash desconhecido, chamada aberta com PID vivo, worktrees, mtime e processo legível. Na ação, preserva a igualdade ao Git e `alguem_dentro`. O diff fica restrito ao `codex_ws` e ao selo, sem veto, contagem ou grupo por processo ilegível. `bin/retencao_disco.py:226`, `:228`, `:232`, `:234`, `:293`, `:307`, `:316`, `:535`.
- Só o plano lia `obras_do` e `uso_obra`. A passada usa `fim` e repassa o retorno ao plano. O selo lê `uso`, `abertos` e `fim`. `bin/retencao_disco.py:228`, `:532`, `:534`, `:537`, `bin/tests/test_disco_estado.sh:323`, `:343`.
- O selo exige que `OBRAV` entre no plano e saia no apply. O mutante `ws_obra` repassa a data da chamada recente de outro hash da mesma obra e volta a prender `OBRAV`. A transcrição registra verde na cópia, vermelho na main e três falhas com o mutante. `bin/tests/test_disco_estado.sh:312`, `:315`, `:332`, `:374`, `:707`, `x_resultado.txt:2`, `:3`, `:4`.

Achado à parte

- O mutante depende da ordem das linhas. No caso do selo, a chamada recente vem por último. `bin/tests/test_disco_estado.sh:312`, `:315`, `:707`.

Vínculo Git da cópia ao commit, reexecução local do selo, seco no RELATO, apply e df de produção [nao verificado]. [nao verificado]

## 13/12 16:50 · sessao b92647c02fde · PAR-PELO-TURNO · construtor · origem=Code

RESUMO: vermelho | proximo: Code rodar D4, D5 e a suíte integral, depois verificação do opus | onde: app/ponto/tests/test_par_pelo_turno_he_c35.py:131

Na base `3e7a96c313caaf4be6ab0d58173a2401263694ea`, o ensaio local com dependências do Django substituídas em memória rodou **99 testes sem falhas**. Os seis testes novos de releitura e sombra falharam nas asserções esperadas contra o código da base. M3–M12 também falharam nas asserções esperadas. Os 12 diffs passaram em `git apply --check`. D4, D5 e a suíte integral ficam **[nao verificado]**. A execução direta parou na importação de `django.db`. [app/ponto/tests/test_par_pelo_turno_he_c35.py:35] [app/ponto/tests/test_par_pelo_turno_he_c35.py:131] [app/requirements.txt:13]

### Causas e curas

| Decisão | Causa e cura |
|---|---|
| D4 | O savepoint já isolava a sombra, mas `propagar_falha=True` devolvia a exceção técnica à revisão. A falha da sombra segue registrada com o motivo no log do fechamento. A falha do motor continua marcando rollback. O teste pela porta mensal cobra **240 minutos** no `DiaPago` do motor e no mensal após a falha da sombra, além do rollback de ambos quando falha a lavra do motor. Execução transacional **[nao verificado]**. [app/ponto/services/fechamento.py:1520] [app/ponto/services/fechamento.py:1530] [app/ponto/services/fechamento.py:1572] [app/ponto/tests/test_par_pelo_turno_he_c35.py:146] | [nao verificado]
| D1 | Os 49 blocos da triagem passavam a base sem a pausa correspondente. As chamadas de dia sem cauda passaram a omitir os dois argumentos. A guarda de produção continua exigindo o par, e os gabaritos de efeito foram preservados. [x_vermelhos_c32.txt:6] [app/ponto/calculador/regras.py:726] [app/ponto/tests/test_s5b_regra_pontualidade.py:205] |
| D2 | As chamadas com `cadastro_x_realidade={}` passaram à assinatura atual. O aviso L-084 efetivamente publicado chega à sombra com **zero desconto**. A indenização explícita volta a ser transportada em minutos, distinguindo **zero publicado** de **publicação ausente**. Os testes de base e de períodos leem os argumentos recebidos e o resultado do motor. [app/docs/LEIS.md:115] [app/docs/LEIS.md:118] [app/ponto/calculador/regras.py:708] [app/ponto/calculador/alimentacao.py:594] [app/ponto/tests/test_ramo2b_c2_base_da_he.py:526] | [nao verificado]
| D3 | A releitura conserva **100 trabalhados e 20 descontados**, a indenização **0/30**, a HE automática **0** no C9 retido e a dobra autorizada de **540**. A sombra lê a pausa da partição, visita o bloqueado com **zero** e conserva o veto do C9. O caso de sombra com **810 trabalhados, HE 0 e intra 0** preserva o gabarito existente da sombra. [app/ponto/calculador/periodo.py:756] [app/ponto/calculador/periodo.py:831] [app/ponto/calculador/alimentacao.py:35] [app/ponto/calculador/alimentacao.py:541] [app/ponto/calculador/alimentacao.py:606] [app/ponto/tests/test_par_pelo_turno_p18.py:40] |
| D5 | O rótulo do par sem data perdia `causa`. O fechamento transporta a causa no aviso usado pela linha retida e pela foto. O RED cobra `dia do par`, **480/480** preservados e nenhuma escrita na chamada de leitura. Execução dessa prova **[nao verificado]**. [app/ponto/services/fechamento.py:984] [app/ponto/services/fechamento.py:1195] [app/ponto/tests/test_par_pelo_turno_he_c35.py:131] [app/ponto/tests/test_par_pelo_turno_he_c25.py:374] |
| D6 | O teste de col129 passa a cobrar o par fechado com as duas marcas, o dia julgado e o C9. Pelo PAR-V6, **780 < 26 × 60 = 1.560** fecha o par, e **780 > 492 + 240 = 732** sinaliza C9. Esta foi a mudança de gabarito. [app/docs/PROMPTS.md:2852] [app/ponto/turnos.py:1613] [app/ponto/tests/test_col129_par_separado_pelo_teto.py:56] | [nao verificado]

### Testes alterados [nao verificado]

| Teste ou grupo | Mudança na chamada ou na prova | [nao verificado]
|---|---|
| `test_bob_b2_abono_feriado_guarda`, `test_feriado_um_juiz`, `test_v3_dobra_sem_noturna`, `test_v3_parei_p5_parte_menor_que_todo` | Omitiram base e pausa da base nos dias sem cauda. [app/ponto/tests/test_bob_b2_abono_feriado_guarda.py:225] [app/ponto/tests/test_feriado_um_juiz.py:784] [app/ponto/tests/test_v3_dobra_sem_noturna.py:40] [app/ponto/tests/test_v3_parei_p5_parte_menor_que_todo.py:54] |
| `test_s5b_regra_pontualidade`, `test_s5b_split_noturno_tem_um_dono` | Omitiram o par de argumentos onde a jornada é integral. As chamadas de pontualidade saíram do `cadastro_x_realidade={}` antigo. As chamadas de indenização explícita passaram a usar minutos ou `None`. [app/ponto/tests/test_s5b_regra_pontualidade.py:38] [app/ponto/tests/test_s5b_regra_pontualidade.py:205] [app/ponto/tests/test_s5b_regra_pontualidade.py:434] [app/ponto/tests/test_s5b_split_noturno_tem_um_dono.py:194] |
| `test_o271_pontualidade_no_comercial`, `test_ramo2b_c2h_saida` | O primeiro usa o dia julgado e `intervalo_marcos` na assinatura atual. O segundo conserva **610/60** do mesmo recorte e usa a chamada atual para o caso de pausa integral, cujo gabarito de indenização segue em zero. [app/ponto/tests/test_o271_pontualidade_no_comercial.py:215] [app/ponto/tests/test_ramo2b_c2h_saida.py:184] |
| `test_par_pelo_turno_p27`, `test_par_pelo_turno_p18` | P27 distingue `None` de `0` e usa os períodos do resultado. P18 perdeu um import sem uso e conserva os gabaritos do motor e da sombra. [app/ponto/tests/test_par_pelo_turno_p27.py:23] [app/ponto/tests/test_par_pelo_turno_p27.py:51] [app/ponto/tests/test_par_pelo_turno_p18.py:3] [app/ponto/tests/test_par_pelo_turno_p18.py:40] |
| `test_ramo2b_c2_base_da_he`, `test_ramo2b_c2u_escopo`, `test_motor_partido_dia_do_turno` | A base e o gozo são conferidos nos argumentos de `do_dia`. Os períodos vêm do resultado e do mapa de jornada. A fixture das pontas publica a partição e os efetivos. O semanal continua comparando o resultado inteiro, os subtotais e os insumos da sombra. [app/ponto/tests/test_ramo2b_c2_base_da_he.py:341] [app/ponto/tests/test_ramo2b_c2_base_da_he.py:526] [app/ponto/tests/test_ramo2b_c2_base_da_he.py:827] [app/ponto/tests/test_ramo2b_c2u_escopo.py:55] [app/ponto/tests/test_motor_partido_dia_do_turno.py:209] |
| `test_col129_par_separado_pelo_teto`, `test_par_pelo_turno_he_c35` | Col129 aplica a conta D6. C35 reúne as provas novas de sombra, releitura, backfill e rollback. [app/ponto/tests/test_col129_par_separado_pelo_teto.py:56] [app/ponto/tests/test_par_pelo_turno_he_c35.py:35] [app/ponto/tests/test_par_pelo_turno_he_c35.py:131] |

### Vermelhos e dúvidas

- A confirmar na suíte, pelo caminho original da c32, estão as lavras de `test_motor_publica_desconto_e_indeniza_nas_duas_flags`, `test_RED_pausa_na_cauda_com_declarado_60_HE_0_intra_60_no_oraculo`, os casos A6/A6b da bateria e os testes de sombra da porta de feriado. O ensaio em memória cobriu os gabaritos locais correspondentes. [app/ponto/tests/test_par_pelo_turno_p18.py:14] [app/ponto/tests/test_ramo2b_c2_base_da_he.py:336] [app/ponto/tests/test_o280_bateria_da_lei.py:1275] [app/ponto/tests/test_feriado_um_juiz_porta.py:810] [app/ponto/tests/test_feriado_um_juiz_porta.py:1986] [nao verificado] [nao verificado]
- Seguem em aberto `test_l2_a_resposta_da_lei_caso_a_caso` no B22, `test_RED_c9_antecipacao_noturna_autorizada_conserva_adicional_ate_o_txt` e o F11. Os tracebacks mostram, respectivamente, **zero aberto ante um**, **3 h ante 2 h** na sombra e **zero ante 180 min**. A causa decisiva desses três casos fica **[nao verificado]**. [app/ponto/tests/test_o287_leg2_absurdos_do_esmeril.py:255] [app/ponto/tests/test_feriado_um_juiz_porta.py:161] [app/ponto/tests/test_o280_bateria_da_lei.py:1682]
- Os demais grupos da c32, incluindo crédito único, espelho e férias, porta do TXT, ata, DNA, lista de dono, calendário e selos, aguardam a medição da árvore reunida. Os **161 vermelhos** são da c32. A contagem após esta entrega e o impacto em produção ficam **[nao verificado]**. [x_vermelhos_c32.txt:1] [app/ponto/tests/test_par_pelo_turno_he_c21.py:44] [app/ponto/tests/test_bateria_bo0611_05_ferias_desligado.py:668]

### Mutantes para o `r.md`

Cada bloco se aplica separadamente sobre a entrega. M1 e M2 passaram na checagem de aplicação. O resultado dinâmico deles fica **[nao verificado]**. [app/ponto/tests/test_par_pelo_turno_he_c35.py:131]

**M1** relança a falha da sombra na revisão. [app/ponto/services/fechamento.py:1573]

```diff
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -1573,2 +1573,4 @@
                                         colab.pk, mes, ano, _e_or)
+                                    if propagar_falha and falha_lavra is None:
+                                        falha_lavra = _e_or
                 if falha_lavra is None and not somente_leitura and avisar_dp:
```

**M2** suprime a causa no aviso sem dia. [app/ponto/services/fechamento.py:984]

```diff
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -983,4 +983,3 @@
         vereditos_ausentes = [a for a in resultado.anomalias if isinstance(a, VereditoAusente)]
-        avisos_sem_veredito = [a.rotulo if a.dia_turno is not None else f'{a.rotulo} ({a.causa})'
-                               for a in vereditos_ausentes]
+        avisos_sem_veredito = [a.rotulo for a in vereditos_ausentes]
         dias_sem_veredito = {a.dia_turno for a in vereditos_ausentes if a.dia_turno is not None}
```

**M3** reabre o desconto legado e troca **100/20** por **85/35**. [app/ponto/tests/test_par_pelo_turno_he_c35.py:89]

```diff
--- a/app/ponto/calculador/periodo.py
+++ b/app/ponto/calculador/periodo.py
@@ -755,3 +755,5 @@
                 # L-032 e L-095. A partição já publica trabalho e desconto.
-                d = DiaV3(minutos_trabalhados=p.minutos_trabalhados, intra_descontada=desconto)
+                d = periodo_do_dia(e, s_, p.intervalos_do_motor, regua, dia)
+                p.minutos_trabalhados = d.minutos_trabalhados
+                p.intra_descontada = d.intra_descontada
             else:
```

**M4** refaz a indenização e troca **30** por **0**. [app/ponto/tests/test_par_pelo_turno_he_c35.py:89]

```diff
--- a/app/ponto/calculador/periodo.py
+++ b/app/ponto/calculador/periodo.py
@@ -756,2 +756,4 @@
                 d = DiaV3(minutos_trabalhados=p.minutos_trabalhados, intra_descontada=desconto)
+                p.minutos_intrajornada_indenizada = periodo_do_dia(
+                    e, s_, intervalos, regua, dia).minutos_intrajornada_indenizada
             else:
```

**M5** torna o C9 retido elegível e gera **120 min de HE**. [app/ponto/tests/test_par_pelo_turno_he_c35.py:109]

```diff
--- a/app/ponto/calculador/periodo.py
+++ b/app/ponto/calculador/periodo.py
@@ -834,3 +834,3 @@
         # PAR v5.2 D1b. A retenção mantém a geometria e veda a HE automática.
-        _elegiveis = [p for p, _ in _trabalho if getattr(p, 'estado_par', 'normal') == 'normal']
+        _elegiveis = [p for p, _ in _trabalho]
         if not _elegiveis:
```

**M6** zera a dobra de **540 min** no período de folga. [app/ponto/tests/test_par_pelo_turno_he_c35.py:109]

```diff
--- a/app/ponto/calculador/periodo.py
+++ b/app/ponto/calculador/periodo.py
@@ -784,2 +784,4 @@
             _tem_dobra |= bool(p.minutos_extra_100_feriado)
+            if _ft:
+                p.minutos_extra_100_feriado = 0.0
             (_folga if _ft else _trabalho).append((p, d))
```

**M7** ignora a publicação explícita e afirma **60 min** onde a indenização está sem publicação. [app/ponto/tests/test_par_pelo_turno_p27.py:51]

```diff
--- a/app/ponto/calculador/regras.py
+++ b/app/ponto/calculador/regras.py
@@ -716,2 +716,3 @@
     """
+    intra_publicada = ...
     trab = float(minutos_trabalhados or 0)
```

**M8** perde o aviso L-084 e cobra **20 min**. [app/ponto/tests/test_par_pelo_turno_he_c35.py:79]

```diff
--- a/app/ponto/calculador/alimentacao.py
+++ b/app/ponto/calculador/alimentacao.py
@@ -593,3 +593,3 @@
                 'tipo_escala declarado pelo chamador', c.pk, k, _e_vd)
-        _cxr = _cxr_por_dia.get(k)
+        _cxr = None
         _pont = [] if _cxr else list(_pont_por_dia.get(k) or ()) or None
```

**M9** volta ao intervalo legado e inclui no trabalho a pausa **08:00–08:20**. [app/ponto/tests/test_par_pelo_turno_he_c35.py:35]

```diff
--- a/app/ponto/calculador/alimentacao.py
+++ b/app/ponto/calculador/alimentacao.py
@@ -37,5 +37,3 @@
     desconto = float(getattr(periodo, 'intra_descontada', 0) or 0)
-    particao = getattr(periodo, 'particao_do_par', ())
-    pausas = (tuple((t.inicio, t.fim) for t in particao if t.pausa_descontada) if particao
-              else getattr(periodo, 'intervalos_do_motor', ()) or ())
+    pausas = getattr(periodo, 'intervalos_do_motor', ()) or ()
     return desconto, pausas if desconto > 0 else ()
```

**M10** trata uma saída integral publicada como cauda. [app/ponto/tests/test_par_pelo_turno_he_c35.py:35] [nao verificado]

```diff
--- a/app/ponto/calculador/alimentacao.py
+++ b/app/ponto/calculador/alimentacao.py
@@ -165,3 +165,3 @@
         _s_he = getattr(p, 'saida_da_base_da_he', None)
-        if _s_he is None or _s_he >= s:
+        if _s_he is None:
             out['pares_base_da_he'].extend(_segs)
```

**M11** deixa de contar e visitar o dia bloqueado. [app/ponto/tests/test_par_pelo_turno_he_c35.py:50]

```diff
--- a/app/ponto/calculador/alimentacao.py
+++ b/app/ponto/calculador/alimentacao.py
@@ -126,5 +126,2 @@
                 tuple(getattr(p, 'intervalos_do_motor', ()) or ()))
-        if getattr(p, 'estado_par', None) == 'bloqueado':
-            _mais('par_bloqueado_sem_previsto')
-            continue
         if s is None:
@@ -540,5 +537,3 @@
         estado = getattr(periodo, 'estado_par', 'normal')
-        if estado == 'bloqueado':
-            _bloq.add(dia)
-        elif estado == 'retido_c9':
+        if estado == 'retido_c9':
             _retidos.add(dia)
```

**M12** perde a retenção na sombra e troca **810/0/0** por **810/60/30** em trabalho, HE50 e indenização. [app/ponto/tests/test_par_pelo_turno_he_c35.py:62]

```diff
--- a/app/ponto/calculador/alimentacao.py
+++ b/app/ponto/calculador/alimentacao.py
@@ -542,4 +542,2 @@
             _bloq.add(dia)
-        elif estado == 'retido_c9':
-            _retidos.add(dia)
     _itens += [(_kd, 0.0) for _kd in sorted(_bloq) if _kd not in _ja]
```

## 13/12 16:49 · sessao 08ea72770d96 · PAR-PELO-TURNO · construtor · origem=Code

RESUMO: bloqueia 4 | proximo: Code medir a suíte integral e conferir os REDs | onde: app/relatorios/pdf_espelho.py:300

### Curas entregues

| Causa | Cura e prova |
|---|---|
| **D1 — HE publicada sumia no espelho e na Gestão** | O motor já publicava a medida líquida, a identidade e o instante do par. O espelho passou a ler essa publicação e a pintar pelo recorte publicado. A Gestão conserva a forma de `pontas` usada pelo calendário e pelo resumo e leva os registros completos em `avisos_he_do_par`. O RED acompanha **240 min** do motor até a Gestão. PDF e porta TXT também leem `he_fora_da_janela`. `app/ponto/motor_calculo_v2.py:2160`, `app/ponto/janela_he.py:197`, `app/ponto/services/espelho.py:419`, `app/ponto/services/he_pendente_lavrado.py:103`, `app/ponto/services/gestao_he.py:147`, `app/relatorios/pdf_espelho.py:628`, `app/folha/porta_export.py:190`, `app/ponto/tests/test_par_pelo_turno_he_c34.py:17` |
| **D2 — Cobertura do dia descartava pares distintos e o mensal creditava envelope e blocos** | O adaptador registra quais IDs de bloco pertencem ao envelope. O mensal usa essa relação para vetar o crédito duplo. Os REDs cobram dois pares de **120 min** no mesmo dia e um envelope de **480 min com pausa de 60**, creditado uma vez. `app/ponto/adaptador_motor.py:129`, `app/ponto/adaptador_motor.py:159`, `app/ponto/motor_calculo_v2.py:2710`, `app/ponto/tests/test_par_pelo_turno_he_c34.py:36` |
| **D3 — Dia desconhecido entrava na comparação e perdia a causa no aviso** | O espelho e os medidores só comparam datas conhecidas. O aviso mensal leva `dia do par` com data ausente. O RED passa pela medição do TXT com uma linha `cadastro_zero` sem data e outro colaborador apto. O fechamento existente consome o rótulo. `app/ponto/services/espelho.py:241`, `app/ponto/services/he_pendente_lavrado.py:83`, `app/ponto/services/ponta_pequena.py:74`, `app/ponto/motor_calculo_v2.py:159`, `app/ponto/services/fechamento.py:1194`, `app/ponto/tests/test_par_pelo_turno_he_c34.py:57` |
| **D4 — O TXT preenchia lacunas com dia civil, trabalhado ou lista vazia** | O motor distingue base ausente de zero medido. A porta usa dia e base publicados e lê as listas por `periodos_do_resultado`. Ausência chega a `par_nao_medido`; zero publicado conserva o valor. O diagnóstico de teto existente usa esses dados publicados. `app/ponto/motor_calculo_v2.py:249`, `app/ponto/motor_calculo_v2.py:2152`, `app/folha/porta_export.py:345`, `app/folha/porta_export.py:398`, `app/folha/porta_export.py:676`, `app/ponto/tests/test_par_pelo_turno_he_c34.py:89` |
| **D5 — Célula sem marcos desaparecia na carga da lista** | O carregador usa o mapa que conserva a célula com quatro bordas nulas. O template preenche os dias sem célula. Os dois subcasos de C9 e o p14 caso 7 passaram no recorte em memória. No p14, a célula sem bordas da véspera deixava o juiz herdar os marcos noturnos do template. `app/ponto/turnos.py:1306`, `app/ponto/turnos.py:1627`, `app/ponto/turnos.py:2142`, `app/ponto/turnos.py:3417`, `app/ponto/tests/test_par_pelo_turno_he_c34.py:116`, `app/ponto/tests/test_par_pelo_turno_p14.py:63` |
| **D6 — O serializador descartava a identidade da lâmpada** | As duas formas de montar a ata agora carregam `['pk', 4]` quando a coluna acesa já traz essa identidade. `app/ponto/services/cartorio.py:750`, `app/ponto/services/cartorio.py:764`, `app/ponto/tests/test_par_pelo_turno_he_c34.py:137` |
| **D7 — F11, primeiro bloco do Partido no feriado** | O juiz geral já reconhecia a marca de meia-noite como fecho parcial. A montagem mantinha o envelope aberto mesmo quando a receita do Partido confirmava o bloco pelos mesmos IDs. A seleção agora leva o bloco fechado à apuração. O RED cobra **180 trabalhados, 180 de dobra, 120 noturnos e 120 de HE100 noturna**. `app/ponto/adaptador_motor.py:142`, `app/ponto/tests/test_par_pelo_turno_he_c34.py:149` |

### Vermelhos e dúvidas que sobram

- **F1/F2 de férias.** A igualdade cobre porta, admin e apuração. O trecho recebido não mostra o primeiro campo divergente. A correção do transporte atende à divergência exibida em F1s/F2s, de **120 e 600 min**. O resultado dos oito blocos após a cura fica [nao verificado]. `app/ponto/tests/test_bateria_bo0611_05_ferias_desligado.py:636`, `app/ponto/tests/test_bateria_bo0611_05_ferias_desligado.py:666`, `app/ponto/tests/test_bateria_bo0611_05_ferias_desligado.py:676`
- **col129, ESTRUTURA × BATIDA.** Com 07h–17h e cadastro 08h–12h, o juiz em memória devolveu par fechado, C9 e **600 contra teto 480**. O predicado de batida solta exige turno aberto e o ramo residual do dono retorna `ESTRUTURA`. A lavra da fixture inteira fica [nao verificado]. `app/ponto/tests/test_col129_teto_vira_lista.py:170`, `app/ponto/turnos.py:204`, `app/ponto/management/commands/e6_oraculo.py:104`, `app/ponto/management/commands/e6_oraculo.py:208`
- **Calendário, 56 consultas para teto 55.** O selo captura a rota inteira. A consulta excedente fica [nao verificado]. `app/core/tests/test_selo_performance.py:340`, `app/core/tests/test_selo_performance.py:409`
- **PDF com aviso sem data.** O filtro do PDF ainda compara `a.dia_turno` diretamente com datas. Esse arquivo está fora da lista autorizada e o TXT também chama o coletor do PDF para linhas aptas. `app/relatorios/pdf_espelho.py:299`, `app/folha/porta_export.py:624`

**Execução local.** Passaram **28 testes em memória**, incluindo os oito REDs novos, C06b/C07, os subcasos P17 da lista, p14 casos 6–7 e a testemunha do TXT. As 14 variantes exercitadas em memória falharam nas respectivas provas. A execução usou substitutos locais para dependências do Django e de I/O. A suíte integral, os 37 blocos da triagem de HE, os selos herdados e as pendências da sombra, do fechamento e dos testes da outra cópia ficam [nao verificado]. A certificação cabe ao Code e ao opus. `app/ponto/tests/test_par_pelo_turno_he_c34.py:16`, `app/ponto/tests/test_par_pelo_turno_he_c21.py:115`, `app/ponto/tests/test_par_pelo_turno_p17.py:49`, `app/ponto/tests/test_ramo2b_porta_7a_testemunha.py:43`, `x_triagem_he_c32.md:1`

### Mutantes para o r.md

Cada bloco é independente e pode ser aplicado com `git apply` a partir de `app/`. Os testes-alvo estão em `app/ponto/tests/test_par_pelo_turno_he_c34.py:17`.

**D1 — Apagar as pontas publicadas no espelho.** [nao verificado]

```diff
--- a/ponto/services/espelho.py
+++ b/ponto/services/espelho.py
@@ -687,2 +687,2 @@
-        _he_pendencias = pontas_publicadas.get(data, [])
+        _he_pendencias = []
         recortes_do_dia = recortes_publicados.get(data, {})
```

**D2 — Voltar a cobrir o dia inteiro na seleção do Partido.**

```diff
--- a/ponto/adaptador_motor.py
+++ b/ponto/adaptador_motor.py
@@ -167,2 +167,4 @@
             if partido:
+                if any(j.data_turno == t.data_turno and j.saida is not None for j in fonte):
+                    continue
                 for par in _blocos_julgados(t, 'segunda_receita'):
```

**D2 — Apagar o vínculo entre fragmento e envelope no mensal.**

```diff
--- a/ponto/motor_calculo_v2.py
+++ b/ponto/motor_calculo_v2.py
@@ -2711,5 +2711,4 @@
         fragmentos = {p.identidade for p in periodos if (
-            envelopes_fechados.intersection(periodos.envelopes_por_fragmento.get(p.identidade, ()))
-            or (p.identidade in turnos_por_par and p.identidade != turnos_por_par[p.identidade].identidade
-                and turnos_por_par[p.identidade].identidade in envelopes_fechados))}
+            p.identidade in turnos_por_par and p.identidade != turnos_por_par[p.identidade].identidade
+            and turnos_por_par[p.identidade].identidade in envelopes_fechados)}
         periodos.descartar(fragmentos, pausas_dos_pares)
```

**D3 — Voltar a comparar a data ausente.**

```diff
--- a/ponto/services/espelho.py
+++ b/ponto/services/espelho.py
@@ -243,2 +243,2 @@
     return {a.dia_turno for a in anomalias
-            if a.dia_turno is not None and data_ini <= a.dia_turno <= data_fim}
+            if data_ini <= a.dia_turno <= data_fim}
```

**D4 — Voltar a usar o trabalhado no lugar da base ausente ou zero.**

```diff
--- a/folha/porta_export.py
+++ b/folha/porta_export.py
@@ -352,5 +352,4 @@
         _base = getattr(_p, 'minutos_base_da_he', None)
-        if _base is None:
-            dias_sem_base.add(_k)
-            continue
+        if _base is None or _base == 0:
+            _base = _p.minutos_trabalhados
         _a = _por_dia.setdefault(_k, [0.0, 0.0, 0.0, []])
```

**D5 — Voltar ao mapa que omite células sem marcos.**

```diff
--- a/ponto/turnos.py
+++ b/ponto/turnos.py
@@ -3416,3 +3416,4 @@
         cels = {d: c for d, c in celulas[cid].items() if min_cel <= d <= max_cel}
-        dna = marcos_dna_do_pareamento(cid, min_cel, max_cel, celulas={(cid, d): c for d, c in cels.items()})
+        from escala.utils import marcos_dna_periodo
+        dna = marcos_dna_periodo(cid, min_cel, max_cel, celulas={(cid, d): c for d, c in cels.items()})
         turnos = _turnos_do_colab_puro(cid, inicio, ultimo, batidas, cels, escalas_ata.get(cid, ()),
```

**D6 — Omitir a identidade da lâmpada na projeção pelo DNA.**

```diff
--- a/ponto/services/cartorio.py
+++ b/ponto/services/cartorio.py
@@ -750,4 +750,2 @@
                   'tipo_real': x.get('tipo_real') if _acesa else None}
-            if _acesa and x.get('identidade_batida') is not None:
-                _l['identidade_batida'] = list(x['identidade_batida'])
             _carimbar_isencao(_l, x)
```

**F11 — Apagar a seleção do fecho confirmado pelas duas receitas.**

```diff
--- a/ponto/adaptador_motor.py
+++ b/ponto/adaptador_motor.py
@@ -146,7 +146,2 @@
                 periodos.fechos_do_aberto.append(fecho)
-        if (partido and fecho is not None and fecho.identidade in identidade_da_segunda
-                and fecho.identidade[1] == identidade_da_batida(t.batidas[-1])):
-            # O fim que o juiz geral já reconheceu é a saída do bloco do Partido.
-            acrescentar(fecho)
-            continue
         if not propostas_para_ata:
```

Também falharam isoladamente os mutantes que esvaziam `avisos_he_do_par` na Gestão, tiram a causa do rótulo mensal, removem a guarda de `None` do medidor da ponta pequena, iniciam a base com `0.0`, tratam lista ausente como limpa e restauram o dia civil de reserva. `app/ponto/services/he_pendente_lavrado.py:106`, `app/ponto/motor_calculo_v2.py:166`, `app/ponto/services/ponta_pequena.py:74`, `app/ponto/motor_calculo_v2.py:249`, `app/folha/porta_export.py:410`, `app/folha/porta_export.py:349`

## 13/12 16:49 · sessao 56b207f54ff1 · SELOS-DE-HOST-VERMELHOS-NO-MAIN · construtor · origem=Code

RESUMO: verde | proximo: certificação pelo Code e verificação pelo opus | onde: app/docs/LEIS.md:487

- **D1 — FOL-07.** A nascente passou para `montar_bloco_falta`, que gera a rubrica e a data conferidas pelo caso. `app/folha/tests/test_inventario_folha.py:221`, `app/folha/tests/test_inventario_folha.py:231`, `app/folha/export.py:215`
- **D2 — FOL-14.** A nascente passou para `competencia_entregue`. O caso consulta a cópia antes e depois da reemissão e confere que o registro novo é o único vigente. `app/folha/tests/test_inventario_folha.py:360`, `app/folha/tests/test_inventario_folha.py:407`, `app/folha/tests/test_inventario_folha.py:437`, `app/folha/export.py:668`
- **D3 — Dono do dia.** O ID remete ao próprio corte, no formato de `RESOLVER-B3-0312-1325`. O corte deixa a escolha da autoridade para o brief de construção. `app/docs/LEIS.md:487`, `app/docs/LEIS.md:512`, `app/docs/CORTES.json:2198`
- **D4 — Revisão das 138 entradas.** Corrigi mais duas referências no mesmo formato. `CORTE-CADERNO-1330-4-FERIADO-SO-SEMANAL` cita 6x1 e 5x2 e manda conferir no brief a cobertura da FERIADO-POR-POSTO. O símbolo apontado também inclui o ciclo distinto `semanal`. `BATERIA-4O-PARAMETRO-2611` registra a meta das quatro famílias em `RESULTADOS`, onde o estado da bateria consta como parcial. `app/docs/LEIS.md:488`, `app/docs/CORTES.json:2206`, `app/escala/models.py:31`, `app/docs/LEIS.md:509`, `app/docs/CORTES.json:2468`, `app/core/placar_estrutural.py:74`
- **D5 — Diff e RED.** O diff contém duas nascentes e três linhas do índice. Em memória, restaurar cada referência antiga fez a respectiva checagem falhar. Renomear cada função-alvo gerou `âncora ausente` no gerador e no censo. Apagar cada uma das três entradas fez o selo acusar o ID ausente. `app/folha/tests/test_inventario_folha.py:221`, `app/folha/tests/test_inventario_folha.py:360`, `app/docs/LEIS.md:487`, `app/docs/LEIS.md:509`, `bin/gerar_inventario.py:265`, `app/folha/tests/_inventario_c3_mutantes.py:132`, `bin/tests/test_leis_indice.sh:52`

Na cópia, passaram os selos do índice e do mapa e os 30 testes do selo do gerador. Suite com banco, main, produção e certificação pelo Code e pelo opus [nao verificado]. `bin/tests/test_leis_indice.sh:92`, `bin/tests/test_mapa_juizes.sh:66`, `bin/tests/test_inventario_gerador.sh:6`

## 13/12 16:42 · sessao 7b3e5f97b3d4 · ESPURIA-TELA-RETRATADA-UM-JEITO · construtor · origem=Code

RESUMO: bloqueia 1 | proximo: autorizar o ajuste do registro da catraca e rodar a régua | onde: app/core/tests/test_medida_turno_do_par.py:130

- **D1 · Grade do Resolver.** `values_list()` devolvia uma lista no dublê da grade, e o `.first()` seguinte quebrava. A busca agora chama `.first()` diretamente sobre a consulta filtrada e ordenada. Seleciona até uma batida na janela, com uma consulta e sem materializar o histórico. As asserções da grade ficaram intactas. O mesmo leitor atende calendário, espelho web e PDF. A rescisão fornece a projeção crua que já carregou. `app/ponto/tests/test_resolver_passa_na_frente.py:41`, `app/ponto/tests/test_resolver_f1a_grade.py:148`, `app/ponto/services/marcacao_exibida.py:20`, `app/colaboradores/services/calendario.py:361`, `app/ponto/services/espelho.py:182`, `app/relatorios/pdf_espelho.py:261`.
- **D2 · Saída das 02h na rescisão.** A porta real sempre acrescenta `saldo_banco` antes de chamar o renderizador. O serviço fornece o campo inclusive quando ainda não há fechamento. O teste agora prepara o campo pelo mesmo serviço, preservando as asserções da virada. `app/folha/views_rescisao.py:100`, `app/relatorios/services.py:110`, `app/relatorios/pdf_espelho.py:741`, `app/folha/services/rescisao.py:71`, `app/ponto/tests/test_retratada_um_jeito.py:64`, `app/ponto/tests/test_retratada_um_jeito.py:186`.
- **D3 · Duas marcas às 08h.** A viva sem previsto sai como sobra vinculada na faixa e no card do espelho. No PDF, ela aparece no texto cinza como `*08:00`, na mesma célula em que a retratada aparece como `08:00 (Marcação retratada)`. O teste procurava a viva entre os triângulos das marcas do turno. Agora confere sua PK na sobra, uma ocorrência de cada marca no texto e a igualdade da apuração. O desenho isolado confirmou as duas ocorrências. `app/escala/utils.py:1981`, `app/ponto/services/espelho.py:774`, `app/templates/ponto/espelho.html:162`, `app/templates/ponto/espelho.html:264`, `app/relatorios/pdf_espelho.py:573`, `app/ponto/tests/test_retratada_um_jeito.py:153`.

**Catraca pendente.** O censo reproduziu a baixa de 55 para 54 derivações e de 52 para 51 em B1. `contexto_calendario` perde uma ocorrência B1 e entra em `B2_menos_B1` após a remoção do agrupamento civil na c1. Os seis testes da catraca passaram com esses ajustes somente em memória. O registro em disco está fora dos arquivos autorizados. A mesma baixa também derruba o selo dependente de `chamados`. `app/core/tests/test_medida_turno_do_par.py:130`, `app/core/tests/test_medida_turno_do_par.py:209`, `app/core/tests/test_medida_turno_do_par.py:275`, `app/core/tests/test_medida_turno_do_par.py:330`, `app/chamados/tests/test_e3_c8c_sem_banco.py:153`.

**Mutante novo · D1.** Restaura `.values_list()` antes de `.first()`. O trecho de carga da grade passou com a cura e reproduziu `AttributeError: 'list' object has no attribute 'first'` com o mutante em memória. Patch conferido com `git apply --check` na raiz. `app/ponto/services/marcacao_exibida.py:23`, `app/ponto/tests/test_resolver_f1a_grade.py:148`.

```diff
diff --git a/app/ponto/services/marcacao_exibida.py b/app/ponto/services/marcacao_exibida.py
--- a/app/ponto/services/marcacao_exibida.py
+++ b/app/ponto/services/marcacao_exibida.py
@@ -20,7 +20,7 @@ def retratadas_por_dia(colab, ini, fim, *, marcacoes_cruas=None):
         candidata = Batida.objects.filter(
             colaborador_id=getattr(colab, 'pk', colab), retratada_em__isnull=False,
             timestamp__gte=inicio, timestamp__lt=limite,
-        ).order_by('pk').first()
+        ).order_by('pk').values_list('pk', flat=True).first()
         if candidata is None:
             return {}
         from ponto.turnos import marcacoes_cruas_por_dia
```

Passaram os 15 testes do Resolver F1-a e os 11 testes estáticos do contrato de data civil, estes com `unittest` no lugar da classe de teste do Django. A grade completa, os testes com banco, o teto de consultas, os seis mutantes da c1 e a régua inteira ficam [nao verificado]. `app/ponto/tests/test_resolver_f1a.py:62`, `app/ponto/tests/test_contract_no_batida_date.py:465`, `app/core/tests/test_selo_performance.py:432`.

## 13/12 16:42 · sessao e4eefb478af7 · ESPURIA-TELA-RETRATADA-UM-JEITO · construtor · origem=Code

RESUMO: verde | proximo: verificação pelo Code e pelo opus verificador | onde: app/core/tests/test_medida_turno_do_par.py:30

Atualizei somente o histórico e os registros da catraca. A lógica dos testes e da medida ficou intacta. [Histórico](/home/ronald/wt-codex-espuria-tela-retratada-um-jeito-163800/app/core/tests/test_medida_turno_do_par.py:30) · [Registros](/home/ronald/wt-codex-espuria-tela-retratada-um-jeito-163800/app/core/tests/test_medida_turno_do_par.py:131) [nao verificado]

### Medida antes da edição

| Item | Base `bb45bd176` | Cópia |
|---|---:|---:|
| Pareadores / ocorrências | 9 / 9 | 9 / 9 |
| Derivações de dia / ocorrências | 55 / 109 | 54 / 108 |
| A1 / ocorrências | 6 / 6 | 6 / 6 |
| A2 / ocorrências | 15 / 16 | 15 / 16 |
| B1 / ocorrências | 52 / 106 | 51 / 105 |
| B2 / ocorrências | 172 / 261 | 172 / 260 |
| Sítios nomeados | 3 | 3 |
| Funções na composição | 54 | 54 |
| `A2_menos_A1` | 9 | 9 |
| `B2_menos_B1` | 120 | 121 |
| Arquivos medidos | 799 | 800 |

[Instrumento da medida](/home/ronald/wt-codex-espuria-tela-retratada-um-jeito-163800/app/core/medida_turno_do_par.py:335)

- A única saída de B1 foi `contexto_calendario`, pela remoção de `localdate(_b.timestamp)` em `bb45bd176:app/colaboradores/services/calendario.py:378`. A função entrou em `B2_menos_B1` porque ainda calcula a data de `hoje`. No espelho, só mudaram as linhas das ocorrências já medidas. [Delegação](/home/ronald/wt-codex-espuria-tela-retratada-um-jeito-163800/app/colaboradores/services/calendario.py:361) · [Data de hoje](/home/ronald/wt-codex-espuria-tela-retratada-um-jeito-163800/app/colaboradores/services/calendario.py:297) · [Espelho](/home/ronald/wt-codex-espuria-tela-retratada-um-jeito-163800/app/ponto/services/espelho.py:1074)
- O arquivo novo entrou no universo sem acrescentar uma derivação. `retratadas_por_dia` usa os limites de instante para buscar candidatas e conserva as chaves de dia do mapa publicado por `marcacoes_cruas_por_dia`. [Leitor](/home/ronald/wt-codex-espuria-tela-retratada-um-jeito-163800/app/ponto/services/marcacao_exibida.py:16) · [Mapa publicado](/home/ronald/wt-codex-espuria-tela-retratada-um-jeito-163800/app/ponto/turnos.py:3126) [nao verificado]

### Receita sem banco e RED

- **Antes da edição:** 43 testes, 6 falhas, rc 1. O registro ainda exigia 55 derivações e uma ocorrência de `contexto_calendario` em B1. A publicação dos candidatos também divergia. [Catracas](/home/ronald/wt-codex-espuria-tela-retratada-um-jeito-163800/app/core/tests/test_medida_turno_do_par.py:532) · [Candidatos](/home/ronald/wt-codex-espuria-tela-retratada-um-jeito-163800/app/core/tests/test_medida_turno_do_par.py:630) [nao verificado]
- **Depois da edição:** 43 testes passaram em 74,419 s, rc 0. [Receita do cabeçalho](/home/ronald/wt-codex-espuria-tela-retratada-um-jeito-163800/app/core/tests/test_medida_turno_do_par.py:44) [nao verificado]
- **Mutante em memória:** reagrupei as retratadas com `timezone.localdate(_b.timestamp)`. Os três testes existentes selecionados falharam, rc 1. O total subiu de 54 para 55, a ocorrência B1 reapareceu e `contexto_calendario` saiu de `B2_menos_B1`. [Ponto da mutação](/home/ronald/wt-codex-espuria-tela-retratada-um-jeito-163800/app/colaboradores/services/calendario.py:362) [nao verificado]

Selo de `chamados`, suíte integral e certificação [nao verificado]. [nao verificado]

_3053 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
