# CODEX-ESTADO

> Ultima resposta processada: **02/01/2027 12:10** · publicado em **02/01/2027 12:11** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 02/01 12:10 · sessao 59957ae588c3 · O280 · leitura · origem=Code

RESUMO: contrato pronto | perguntas 1 | proximo: topo do RELATO | onde: app/docs/RELATO.md:1

# O280 — Contrato da volta no mesmo dia

A fatia 13 permanece fechada. Até a troca, o v2 continua pagando. A volta exige ensaio próprio verde, conforme o aval x_1, item (3) h. `app/docs/CORTES.md:3926`

## 1. O que a troca muda no banco

- `DiaPago`: rubricas diárias, furos, procedência e ajustes mensais de DSR e banco de horas. Hoje convivem as versões `motor` e `oraculo`. `app/ponto/models.py:329-418`
- `FechamentoMensal`: rubricas, previsto, realizado, abonos, inconsistências e motivos de retenção. `app/ponto/services/fechamento.py:1424-1458`
- `RetratoFolha`: quem entra, quem fica retido, motivo, dono e dias da pendência. `app/folha/models.py:389-418`
- `MetricaSnapshot`: pendências de HE, carimbo da porta de exportação e estado da medição. `app/ponto/services/he_pendente_lavrado.py:238-257`, `app/folha/porta_export.py:948-956`
- Escopo inicial: 11 e 12/2026 e 01/2027, por empresa, conforme as competências efetivamente abertas e atingidas no dia da troca. Estado atual [nao verificado]. `app/docs/CORTES.md:1524-1525`
- Competência entregue, trancada, guardada ou com holerite publicado fica fora da escrita da troca e da volta. A 09 está na guarda. `app/docs/CORTES.md:1529`, `app/ponto/services/fechamento.py:39-53`

## 2. O que se fotografa antes

- Todos os campos dos mensais e dos dias pagos, incluindo ambas as versões, ajustes, carimbos e colaboradores ainda sem linha. `bin/snapshot_o263_comp10.py:97-149`
- Retratos de folha, pendências de HE, decisões vigentes e revogadas, carimbos da porta e registros de exportação. `app/folha/models.py:106-141`, `app/ponto/models.py:1378-1424`, `app/folha/models.py:448-474`
- Identidade e trilha dos fatos existentes, incluindo batidas, células, ausências, perguntas, decisões e pautas. `app/chamados/services/foto_e4b.py:258-320`
- Guardar em `logs/O280/volta/`, por tenant, empresa, competência, instante e commit, com arquivo exclusivo e SHA-256. Caminho proposto, baseado em `bin/snapshot_o263_comp10.py:70-73,143-154`.
- **Tamanho:** usando 577 pessoas do anexo x_1 como hipótese para três competências completas de 30/31/31 dias, aproximadamente 109.630 linhas diárias e de ajuste nas duas versões, mais 1.731 mensais. Quantidade efetiva [nao verificado]. `app/ponto/services/dia_pago.py:359-382`
- Conferir hash, leitura integral, campos, chaves únicas, universo inclusive sem mensal e contagens por empresa/competência. Ensaiar a restauração antes da troca. `bin/restore_o263_comp10.py:44-119`
- Guardar também os hashes integrais das competências excluídas e dos TXT entregues. `app/docs/CORTES.md:1530`, `app/folha/models.py:182-188`

## 3. Como se volta

**Escolha: reverter a árvore e recalcular pelo v2 com os fatos vigentes.** A fotografia serve de prova e reserva de recuperação. Restaurá-la cegamente perderia efeitos de atos posteriores. `app/ponto/services/fechamento.py:2322-2336`, `bin/restore_o263_comp10.py:159-169`

| Passo | Dono e execução | Tempo previsto |
|---|---|---|
| 1 | Code e DP suspendem emissão de TXT, rescisões e publicação de holerites no recorte. | 5 min [nao verificado] |
| 2 | Code drena escritores financeiros antigos, confere escopo e fotografa o estado na hora da falha. | 10 min [nao verificado] |
| 3 | Code executa `git revert` do commit da troca (`-m 1` se merge) e `bin/deploy.sh --sem-migrate`. | 10 min [nao verificado]. `CLAUDE.md:174`, `bin/deploy.sh:31` |
| 4 | Code regrava cada empresa/competência aberta com o escritor restaurado. | Cerca de 21 min por competência, incluindo medida da porta. `app/docs/CORTES.md:1524` |
| 5 | Code relavra pendências e retratos, confere fatos intervenientes e mede novamente a porta. | 15 min [nao verificado] |
| 6 | Code publica a prova de frota e DP libera a emissão. | 10 min [nao verificado] |

- Comando de recálculo: `manage.py tenant_command recalcular_fechamento --schema=<tenant> --mes M --ano A --empresa E --apply`, somente para o escopo conferido. `app/ponto/management/commands/recalcular_fechamento.py:111-115,194-218`
- A guarda atual permite recálculo de certas exportadas. Conferir novamente a entrega antes de cada escrita é indispensável. `app/ponto/services/fechamento.py:763-800`
- O deploy recarrega as três cascas por HUP gracioso e prova suas rotas. Os crons em curso sobrevivem ao HUP. `bin/deploy.sh:302-310,330-351,394-397`
- Batidas de chão continuam entrando. Suspender apenas a publicação financeira durante a reconciliação. A contenção dos escritores e a recuperação das batidas concorrentes precisam ser demonstradas no ensaio [nao verificado]. `CLAUDE.md:124-125`
- **Orçamento:** até duas horas para três competências, sujeito à cronometragem integral na sombra [nao verificado]. A troca precisa ocorrer com esse intervalo disponível no mesmo dia.
- Relavrar `lavrar_he_pendente` e `lavrar_retrato_folha` com empresa, mês, ano e `--apply` explícitos. `app/ponto/management/commands/lavrar_he_pendente.py:21-42`, `app/folha/management/commands/lavrar_retrato_folha.py:147-190`
- O restaurador O263 cobre mensal e diário, recusa alterações administrativas e pode excluir mensais nascidos depois da foto. Seu uso fica condicionado à ausência comprovada de fatos intervenientes. `bin/restore_o263_comp10.py:112-176`

## 4. O que nasceu no meio

- **Decisão humana de HE:** conservar autorização, recusa, autoria e minutos decididos. DP revisa eventual diferença no número apresentado. `app/ponto/models.py:1356-1395`
- **Recusa automática de HE:** rejulgar pelo v2 e pelas portas de revogar/recusar, mantendo a trilha. `app/ponto/portas/he.py:326-348,387-421,470-497`
- **Aprovação:** conservar status, autor, data e observação. DP recebe as rubricas alteradas para revisão. `app/ponto/services/fechamento.py:1406-1411,1647-1687`
- **Ajuste ou batida:** conservar o fato, a justificativa aprovada e sua autoria. Recalcular suas consequências e o ajuste mensal. `app/ponto/models.py:27-78,185-197`, `app/ponto/services/dia_pago.py:367-377`
- **Exportação feita durante a janela:** retirar a competência da volta automática, preservar TXT, participantes, conteúdo e hash. DP recebe os dois números e verifica o que chegou ao Domínio. `app/folha/models.py:106-141,182-208`, `.claude/skills/dinheiro-e-exportacao/SKILL.md:46-50`
- Eventual retificação segue autorização própria, autoria e motivo registrado. `app/folha/management/commands/regerar_txt_dominio.py:37-62,132-139`

## 5. Ensaio obrigatório da volta

1. Preparar `bin/sombra.sh --refazer` e conferir cobertura das janelas atingidas com `--cobre INI FIM`. `bin/sombra.sh:4-18`
2. Sob uma única trava da sombra, fotografar e calcular a frota pelo v2, com instante fixo. `bin/sombra.sh:587-596`
3. Aplicar a candidata da 13 no mesmo banco de ensaio. Gravar os números novos e simular os cinco tipos de ato interveniente acima. Roteiro dedicado [nao verificado].
4. Executar a volta pelo código e recalcular. Comparar o resultado com uma execução independente do v2 sobre os mesmos fatos finais e instante. `app/docs/CORTES.md:3934`
5. Conferir todas as rubricas, linhas ausentes e duplicadas, soma dia/mês, retratos, pendências, TXT, rescisão, espelho e hashes das excluídas. `CLAUDE.md:39-45`, `app/docs/CORTES.md:1530`
6. Repetir a volta para provar idempotência e cronometrar cada passo. `CLAUDE.md:42-43`

**Vermelho:** perda de fato humano, competência protegida alterada, número diferente do v2 sobre os mesmos fatos finais, falha de lavratura, divergência entre leitores, fotografia inválida ou prazo excedido. `CLAUDE.md:166-171`, `app/folha/porta_export.py:1247-1264`

O ensaio dedicado ainda não está comprovado [nao verificado]. Sem seu verde, a 13 continua fechada, conforme x_1, item (3) h. [nao verificado]

## 6. Até quando vale

Por competência, o primeiro ato de entrega, tranca ou publicação de holerite encerra a possibilidade de regravação automática. `app/docs/CORTES.md:1529`

O v2 e o commit de retorno permanecem disponíveis até o encerramento formal da janela global de volta, conforme x_1, item (3) h. [nao verificado]

## 7. Palavra do Ronald

**1.** A janela global termina com o aceite expresso da prova de frota pelo Ronald, antes de liberar a primeira emissão pelo motor novo? Recomendo esse marco. Prazo global escrito [nao verificado].

**Registro:** somente leitura. Nenhum arquivo alterado, nenhum banco consultado, nenhum ensaio executado.

## 02/01 12:10 · sessao e16adcdfda51 · - · - · origem=Ronald (tmux)

**13 decoradores executáveis, 9 do v2 e 4 da releitura v3.** As outras ocorrências são comentários e documentação. A porta antiga usa `get_motor().calcular_mes()` (bateria:145–172,1307–1314). A releitura usa `periodo.reler()` (bateria:3704–3719,4924–4946).

| Teste, linha | Resposta | Novo independente | Destino | [nao verificado]
|---|---|---|---|
| F2b, 1421 | 15 indenizados | Depende do default 60 e da marca L-031 | sai na 13 |
| F10h_INTERVALO, 1749 | 660 trabalhados, intra 0, dobra 660 | Conta o vão da mesma jornada | sai na 13 |
| F10h_PINADO, 1763 | Noturno 480/548,57; dobra 660, noturna 480 | Janela por jornada | sai na 13 |
| F7g, 1998 | Trabalho 660; noturno 480/548,57 | Janela por jornada, podendo ter dois blocos | sai na 13 |
| F7c, 2170 | Trabalho 270, pausa 60, HE 0 | Prova bateria:3722–3744 | sai na 13 |
| A6, 2374 | Pino antigo 0; regra atual 1020 com aviso | Prova bateria:6576; CORTES:1042 | sai na 13 |
| C6c, 3423 | 660, um turno fechado | Pareador recebe marcos e dispõe de fechamento posicional; fixture exata [nao verificado] | sai na 13 |
| v3 F2b, 3765 | 15 indenizados | Faixa implementada; default impede confirmar 15 | do novo |
| v3 F7e, 3963 | Trabalho 630, gozo 30, intra 30, HE 120 | H14 prova gozo e intra 30; restante [nao verificado] | do novo |
| v3 I28, 5458 | HE50 0 | Janela ancorada no dia julgado; fixture exata [nao verificado] | do novo |
| v3 B27, 5559 | 24 ordens, 540 sempre | Ordena e deduplica a entrada | do novo |
| FN2, 6433 | 530 trabalho, 420 intra, HE100 e noturna 110 | Passada global implementada; fixture 420 [nao verificado] | sai na 13 |
| FD6, 6462 | 520 trabalho, 420 intra, HE100 100 | Idem | sai na 13 |

Fontes do novo em `app/ponto/calculador/`: `intrajornada.py:25–37,51–57`, `noturno.py:16–38,63–76`, `he_diaria.py:26–34,108–119`, `dia_e_pares.py:22–47`, `pausa_janela.py:105–118`; H14 em `app/ponto/tests/test_v3_he_diaria_dos_julgados.py:121–125`.

Dos quatro novos, F7e está respondido por `app/docs/CORTES.md:3640` e L-031/032; I28 pela L-097 (`LEIS.md:117`); B27 pela propriedade P3 (`bateria:5561–5566`). **Uma questão de lei permanece, F2b**, sobre o default 60. `BACKLOG.md:1775` e `escala/models.py:164–168,300–309,987–990`. A faixa já tem prova de 15 sem cadastro e 60 com cadastro em `test_v3_intrajornada_julgada.py:76–86`.

## 02/01 12:10 · sessao 9da05cdbd503 · PIRAMIDE-DOS-JUIZES · verificador · origem=Code

RESUMO: achado | bloqueia 0 | fila 2 | proximo: registrar ressalvas e liberar | onde: app/chamados/services/fila_por_causa.py:248

1. **Vínculo e praça.** A condição consulta exatamente `feriado_vira_folga`, usando o vínculo da data do fato e o município do posto desse vínculo. `app/chamados/services/fila_por_causa.py:165–182,248`.

2. **Chave do mapa.** Todo par com dia apurado entra no mapa, inclusive quando o vínculo é inexistente, com valor `None`. Chamados sem dia dispensam a indexação. Solicitações continuam na gaveta própria. `app/escala/alimentacao.py:371–379`; `app/chamados/services/fila_por_causa.py:230–242`.

3. **Consultas.** O carregador já traz `tipo_escala` e `posto__municipio` por `select_related`. O predicado recebe um conjunto de feriados, mesmo quando vazio, evitando a consulta individual. `app/escala/alimentacao.py:158–170`; `app/escala/models.py:1666–1695`.

4. **Casos de fronteira.**

   - 12x36 e intermitente seguem para os degraus inferiores.
   - 5x2, 6x1 e semanal dependem de `trabalha_em_feriado`, inclusive aos sábados.
   - Feriado coincidente com folga ordinária ainda pode receber a causa do feriado. É comportamento do predicado autorizado, pois ele desconhece a folga ordinária.
   
   `app/escala/models.py:88,1662–1695`.

   As datas de início e término do vínculo são inclusivas. `app/escala/alimentacao.py:231–233,302–306`.

5. **Partição e leitores.** O diff fornecido preserva a precedência, as chaves, os rótulos e uma inserção por chamado. `app/chamados/services/fila_por_causa.py:96–113,224–295`. Quadro e `toques` conservam seus contratos, assim como placar, robô e os produtores de pauta. `app/chamados/services/fila_por_causa.py:298–355,371–433`; `app/core/management/commands/lavrar_badge_navbar.py:64`; `app/api/views_mensageria.py:1606`; `app/folha/management/commands/pre_fechamento.py:46`; `app/escala/services/fase_12x36.py:268`. A periodicidade diária da pauta da supervisão está [nao verificado].

6. **Passivo.** O diff x_4 retira exclusivamente a linha identificada. O contador permanece derivado da lista, com teto preexistente de 15, e a retirada elimina a isenção do arquivo na varredura de violações. `app/core/juizes.py:482,1495`; `app/ponto/tests/test_contract_juiz_feriado.py:106–118`; `app/ponto/tests/test_contract_juiz_celula.py:48–59`. Comparação independente contra a BASE [nao verificado].

7. **Prova.** O teste cobre o plantão, o vínculo histórico, a escala semanal, a ausência de vínculo, a soma e a igualdade de consultas entre uma e quatro pessoas. Os cinco mutantes foram derrubados segundo x_6. Os três controles de abrangência geográfica permanecem. `app/chamados/tests/test_fila_por_causa.py:185–212,313–341`.

8. **Fila de ressalvas.**

   - **F1 — Contagem.** O diff x_4 contém 8 entradas de produto e 38 de teste, dentro dos tetos. A entrega x_5 informa 39 de teste. O `numstat` independente está [nao verificado]. [nao verificado]
   - **F2 — Imprecisão da mensagem do commit.** A afirmação sobre quem tinha trabalho previsto exige a interpretação do predicado autorizado. O próprio teste cria células com `trabalha=True` que permanecem em `feriado_nao_lido`. Cabe precisar a redação, sem alterar a regra aprovada. `app/chamados/tests/test_fila_por_causa.py:260,329,339`.

Quantidade efetiva de chamados que mudarão de causa em produção [nao verificado].

## 02/01 12:09 · sessao 9ea8e63479e3 · - · - · origem=Ronald (tmux)

- `app/escala/utils.py:2395-2425` lê apenas a primeira pausa, assim como as portas antigas da v3 em `app/ponto/calculador/periodo.py:515-522` e `alimentacao.py:643`. O cadastro da porta nova já contempla ambas, por `cadastro.py:73-83`, usando sua duração acumulada e bruto menos previsto.
- A falha restante está em `pausa_janela.py:77-94,103-104`: encontrar uma pausa batida impede examinar as ausentes e atribui fonte `batida` ao conjunto. `intrajornada.py:48-60` passa a indenizar toda a supressão mesmo com a flag desligada. Registrado em `app/docs/BACKLOG.md:3597`.
- Reutilizar as posições já julgadas da ata (`app/ponto/juiz_batida.py:225-274,321-392`), incluindo pausas abaixo do piso e descansos da mesma jornada (`app/ponto/turnos.py:499-565`, `pausa_janela.py:81-84`). Para duas declaradas e uma efetivamente ausente, flag False gera dúvida específica e retém a diferença de HE e indenização. Flag True mantém a conta de supressão. Preservar a distinção de pausa curta, L-031, `app/docs/LEIS.md:79-80`. A causa já chega à lavratura e retém a diferença pelo caminho `intrajornada.py:74-95`, `he_diaria.py:135-179`, `lavratura_dia.py:107-114`.
- Estimativa de 18–30 linhas de produto e 35–55 de testes [nao verificado]. A função atual do v2 fica intacta. [nao verificado]
- Testes com fixture existente 08–19, pausas 12–13 e 16–16:15 (`app/ponto/tests/test_o280_bateria_da_lei.py:1219-1225,6731`):
  - Ambas batidas, qualquer flag: previsto 585, trabalho 585, indenização e HE zero.
  - Só primeira, flag True: trabalho 600, devido 75, gozado 60, indenização/devolução 15, HE excedente zero.
  - Só segunda, flag True: trabalho 645, gozado 15, indenização/devolução 60, HE excedente zero.
  - Uma ausente, flag False: dúvida, ausência sem HE nem indenização afirmadas.
  - Uma única pausa cadastrada de 60, batida 60/20/50: indenização respectivamente 0/40/0, qualquer flag. Guardas existentes em `app/ponto/tests/test_v3_intrajornada_julgada.py:90-119`.
- O caso real col221 consta do anexo x_1, item (3)e. Batidas e resultado individual [nao verificado].

## 02/01 12:09 · sessao 5e583f75f487 · O280 · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 10 | proximo: concluir a leitura do passo 3 antes da 11a | onde: app/docs/LEIS.md:138

**Conferência do aval e do roteiro**

- **(1)** Lista única, três partes, fontes e donos conferem. O mapa já estava previsto. (app/docs/CORTES.md:3944).
- **(2)** A emenda da porta da troca confere. (x_1_aval.txt:6,20).
- **(3)a)** Pela medida informada, 7 pessoas em novembro, 5 em dezembro, B5 e B8 zerados. Ambos os meses abaixo do limite. Recontagem independente [nao verificado].
- **(3)b)** Prova da extra recusada sem reflexo corretamente incluída. (app/docs/CORTES.md:4989).
- **(3)c–g)** Leituras, condições e cinco casos reais conferem. Confirmadas 13 marcas de falha esperada. (x_1_aval.txt:10–14; app/ponto/tests/test_o280_bateria_da_lei.py:1420–6461).
- **(3)h)** Fotografia, prazo, ensaio e preservação do motor velho conferem. (x_1_aval.txt:15).
- **(4)** Ordem 11b, fatia pequena, 12. Tetos 60/120, duas voltas e guarda com AVISO conferem. (x_1_aval.txt:16).
- **(5)** Ordem corrigida. Leitura da lei antes do construtor, cinco RED, lista única, tetos 280/340, duas voltas e retorno ao Ronald conferem. (app/docs/LEIS.md:138; x_1_aval.txt:17).
- **(6), (7) e Proibido:** integralmente contemplados. (x_1_aval.txt:18–22).

**Observações para a execução**

1. Gravar o mapa no commit do marco. (app/docs/LEIS.md:134).
2. Manter as propriedades fixas e os portões de pouso de cada fatia. (CLAUDE.md:39,166). [nao verificado]
3. Registrar se a recontagem usou mês civil ou competência e os minutos afetados. (app/docs/LEIS.md:125; CLAUDE.md:233).
4. Preservar o teto diário cadastrado e a tolerância consumida pelo noturno e pela HE. Art. 58 §1 integral [nao verificado]. (app/docs/CORTES.md:4640; app/ponto/calculador/noturno.py:72; app/ponto/calculador/he_diaria.py:132).
5. Na segunda pausa, respeitar também a ressalva SDF. (app/docs/LEIS.md:81).
6. Contrato da volta no topo do RELATO. Ensaio verde obrigatório antes da abertura da 13. (x_1_aval.txt:15,23). [nao verificado]
7. Dúvidas sem resposta sobem juntas, numeradas, com candidatas lidas e custos. Preservar a resposta atual enquanto não houver corte. (CLAUDE.md:203–227).
8. Preservar os testes verdes respaldados pela regra. Eventual resposta errada segue a L-110. (app/docs/LEIS.md:138).
9. Explicitar selo LEI-AKITA no commit, B3 e igualdade campo a campo do fechamento, espelho e TXT nas quatro competências. (CLAUDE.md:60; .claude/skills/paradas-e-avais/SKILL.md:21; app/docs/CORTES.md:3934).
10. Conferir a frequência dos AVISOS da 11/12 contra o aval anterior, cujo literal está [nao verificado].

**Referências:** nenhuma renomeação demonstrada. Mapa, tolerância e indenização de 4 a 6 horas confirmados. (app/docs/CORTES.md:3944; app/docs/PROMPTS.md:3636,1221). Peça f11g, logs recentes e avais de janeiro na cópia [nao verificado].

## 02/01 12:09 · sessao eb9fe2dd405f · - · - · origem=Ronald (tmux)

**Item (3) d) — fatia 10 responde parcialmente.**

A regra escrita manda a justificativa aprovada abonar `max(0, previsto − todo trabalho do dia)`, inclusive quando falta a saída informada, sem perda de DSR. `app/docs/CORTES.md:922`

- B09, com trabalho determinado, já responde: 480 − 120 = **360 minutos abonados**, sem falta, desconto de pontualidade ou furo. `app/ponto/tests/test_v3_lavratura_dia.py:66-71,115-118`
- Col428, 25/09: 660 − 589 = **71 minutos**. A fórmula nova existe, mas a reprodução integral desse caso no novo está [nao verificado]. `app/ponto/tests/test_v3_justificativa_ate_previsto.py:84-99,113-118`
- Col789, 11/10: 440 − 0 = **440 minutos**. A entrada sem saída continua aberta, e o caso B09 aberto afirma expressamente abono `None`. `app/ponto/tests/test_v3_justificativa_ate_previsto.py:60-82,102-111`; `app/ponto/tests/test_v3_lavratura_dia.py:71`

O defeito restante está em `app/ponto/calculador/noturno.py:51-52,70-72` e `app/ponto/calculador/lavratura_dia.py:60,87`. Trabalho indeterminado deixa o saldo abonável indeterminado, apesar da aprovação.

Proposta para a fatia pequena: aproveitar a dispensa já julgada na ata (`app/escala/services/leitor_celula.py:134-145`) e o trabalho conhecido dos pares fechados (`app/ponto/calculador/pontualidade.py:126-153`). Abonar somente o saldo quando a saída faltante estiver efetivamente dispensada. Preservar dúvida nas demais situações. Estimativa de 8–15 linhas de produto e 15–25 de teste [nao verificado].

A soma mensal já consome o abono do dia. `app/ponto/calculador/fechamento.py:27,58,114`. O DSR não recebe falta descoberta no aberto aprovado, mas pode permanecer indeterminado pelo trabalho semanal desconhecido. `app/ponto/calculador/lavratura_dia.py:111`; `app/ponto/calculador/ajustes_semanais.py:138-149`.

## 02/01 12:07 · sessao 98c117851d34 · SOMBRA-MEMORIA-COMPARTILHADA · verificador · origem=Code

RESUMO: vermelho | divergencias 4 | proximo: corrigir os caminhos de fecho e repetir o ensaio | onde: x_3_troca.txt:42-496

**Os quatro pontos da 5ª rodada**

- D1. Parcial. A espera agora recalcula os trechos com a vigia ligada, mas uma queda durante `encerra_vigia()` pode deixar rotinas sem esperar. x_3_troca.txt:174-194,434-447,490-493.
- D2. Fechou. Segundos e rotinas usam `trechos()`. x_3_troca.txt:188,422-447.
- D3. Parcial. Religa a vigia e espera as rotinas, mas permanece um caminho de erro incompleto. x_3_troca.txt:42-57.
- D4. Fechou imediatamente após religar a rede. Permanece uma brecha nas conferências posteriores. x_3_troca.txt:457-460,473-474.

**O que segura hoje**

1. **(e)** D1: uma queda na última pergunta pode provocar a volta e atingir novas rotinas depois da espera de 900 segundos. A lista final não espera essas rotinas terminarem. x_3_troca.txt:490-496.
2. **(d/e)** D3: `caiu()` pode conservar os 512 MB sem conferir serviços, batida ou executar o vigia das pautas. Se o erro original estiver em `quedas()`, o próprio tratamento repete a função defeituosa. x_3_troca.txt:48-57.
3. **(d)** Ao vencerem os 120 segundos, `volta()` ainda espera `foto()`, cujo teto é de 60 segundos, antes de restaurar o arquivo. x_3_troca.txt:33-39,77-80,287-289,381-386.
4. **(c)** D4: diferença de configuração detectada nas conferências posteriores somente produz erro no resultado. Pode deixar o banco novo diferente do autorizado. x_3_troca.txt:439-447,473-474,491-496.

**Demais conferências**

- (a) Reserva, trava e releitura dos impedimentos contempladas. x_6_lancador.txt:10-20; x_3_troca.txt:327-350.
- (b) Duas cópias integrais, conferência, hora e tamanho contemplados. x_3_troca.txt:138-155.
- Nenhum comando explícito apaga volume, baixa versão ou recria outro serviço. Janela e marca exclusiva contempladas. x_3_troca.txt:168-171,345-350.
- (d/e) Batida verdadeira e vigia pela porta dos crons contemplados no caminho normal. x_3_troca.txt:481-489; bin/cron_run.sh:11-25.

**Observações**

- Ensaio a 256 MB com vigia completo, reserva efetiva e publicação do AVISO [nao verificado].
- Os anexos `x_*` estão ausentes da cópia. Conferência feita pelo dado raspado.
- A revisão vermelha impede a largada. x_6_lancador.txt:8-9.

## 02/01 12:07 · sessao 53edfdf90627 · O280 · leitura · origem=Code

RESUMO: achado 4 do novo, 9 do velho | proximo: confirmar o cadastro dos 60 min, fechar d) e e), reapontar a bateria | onde: app/ponto/tests/test_o280_bateria_da_lei.py:1420

## 1. Os 13 casos

Há **13 decoradores ativos**, entre 15 ocorrências textuais. As outras duas são comentários sobre o funcionamento dos pinos. B:50,1351.

Referências abreviadas: `B` = `app/ponto/tests/test_o280_bateria_da_lei.py`; `C` = `app/ponto/calculador/`.

`rodar` chama o VELHO por `get_motor().calcular_mes()`. `v3` e `v3c` chamam o VELHO e depois `periodo.reler()`. A porta independente atual é `fechar_mes_v3`. B:1307,145,3704,4924; C/fechamento.py:120.

| Teste | Resposta da regra, motor exercido e destino | [nao verificado]
|---|---|
| `test_F2b_PINADO_o_intervalo_de_15_min_da_faixa_4h_6h_e_suprimido` | 15 min no gabarito. VELHO, `rodar`. Novo depende da decisão sobre os 60 de fábrica. **do novo**. B:1420,1450; C/intrajornada.py:36. |
| `test_F10h_INTERVALO_a_pausa_entre_pares_nao_e_suprimida` | Trabalho 660, intra 0, dobra 660. VELHO, `rodar`. Novo soma o descanso entre blocos da mesma jornada. **sai na 13**. B:1748,1710; C/intrajornada.py:26-27. |
| `test_F10h_PINADO_a_cauda_do_feriado_leva_a_prorrogacao_da_jornada` | Noturno 480/548,57 legais, HE100 noturna 480. VELHO, `rodar`. Novo prorroga pela jornada. **sai na 13**. B:1762; C/noturno.py:16-38. |
| `test_F7g_PINADO_a_prorrogacao_e_da_jornada_nao_do_turno_pareado` | Trabalho 660, noturno 480/548,57; VELHO, `rodar`. Novo agrupa pela identidade da jornada. **sai na 13**. B:1997,1965; C/noturno.py:61-77. |
| `test_F7c_PINADO_o_mesmo_dia_no_12x36_paga_a_pausa_como_trabalho` | Trabalho 270, pausa descontada 60, HE zero. VELHO, `rodar`. Novo já tem prova correspondente. **sai na 13**. B:2169,3725,6730. |
| `test_A6_PINADO_o_par_alem_do_teto_do_dia_NAO_fecha` | Gabarito antigo: zero trabalho, turno aberto. VELHO, `rodar`. Lei posterior: 1.020 min com aviso, pois 960 deixou de cortar o par. Novo segue o corte posterior. **sai na 13**, com gabarito atualizado. B:2373; app/docs/CORTES.md:1042,3178; C/dia_e_pares.py:55-57. |
| `test_C6c_PINADO_a_lei_pede_que_o_dia_pague_660` | L-115, trabalho 660, turno fechado. VELHO, `rodar`. Novo tem o leitor da saída posicional. Resultado exato [nao verificado]. **sai na 13**, mediante prova. B:3422; app/ponto/turnos.py:942,1067-1095. |
| `test_v3_F2b_PINADO_a_faixa_de_4h_6h_espera_a_DECISAO_DE_CADASTRO` | 15 min no gabarito. NOVO, `v3` por releitura. Ainda contém o portão de 360; a fatia 6 já o eliminou, mas recebe o cadastro de 60. **do novo**. B:3764; C/periodo.py:329; C/intrajornada.py:36. |
| `test_v3_F7e_PINADO_o_descanso_que_HOUVE_nao_se_indeniza` | Trabalho 630, gozado 30, indenizado 30, HE 120. NOVO, `v3`, com geometria herdada. A fatia 6 soma o vão julgado da mesma jornada. **sai na 13**. B:3962; C/intrajornada.py:26-27; app/docs/CORTES.md:3640. |
| `test_v3_B_I28_PINADO_o_minuto_fora_do_marco_nao_gera_HE` | HE50 zero. NOVO, `v3c`, com janela herdada. Fatia 3 já ancora pelo dia julgado e recorta a base da HE. **sai na 13**. B:5457; C/pausa_janela.py:53-75,111-120. |
| `test_v3_B_B27_PINADO_a_ordem_da_lista_nao_muda_o_dia` | 540 min nas 24 ordens. NOVO, `v3c`, com limpeza herdada. Entrada independente ordena as marcas antes do pareamento. **sai na 13**. B:5558; C/dia_e_pares.py:22-41. |
| `test_FN2_os_diurnos_que_saem_sao_os_do_DIA_antes_do_noturno_de_qualquer_par` | Gabarito: trabalho 530, intra 420, dobra 110, HE100 noturna 110. VELHO, `rodar`. Novo acerta a ordem diurno/noturno, mas o gabarito integral precisa de prova. **do novo**. B:6432; C/he_diaria.py:26-34,110. |
| `test_FD6_12x36_o_suprimido_maior_que_o_par_sai_da_dobra_do_DIA` | Gabarito: trabalho 520, intra 420, dobra 100. VELHO, `rodar`. Novo tem a passada integral, mas falta provar os 420 de suprimido. **do novo**. B:6461; C/intrajornada.py:26-49; C/he_diaria.py:110. |

**Destino proposto:** 9 saem na 13 e 4 ficam na conta do novo, incluindo dois pinos do mesmo F2b. A execução integral dos casos na porta independente permanece [nao verificado].

## 2. Lei escrita e pergunta ao Ronald

- **F2b, dois pinos:** INTRA-4H-A-6H-INDENIZA já decide `max(cadastro, piso)` e tolerância de 10 min. A fatia 6 já possui gabaritos de 360 min com cadastro zero → 15 e cadastro 60 → 60, ambos com escala indenizável. app/docs/BACKLOG.md:1775; app/ponto/tests/test_v3_intrajornada_julgada.py:76-88.
- **FN2 e FD6:** a passada por dia está decidida. A ressalva é que os testes injetam 420 pelo perfil antigo e usam vãos superiores a três horas. O novo pode reconhecer esses blocos como uma jornada e computar o descanso no gozo. O valor integral precisa ser conferido pela regra vigente da jornada antes de reapontar os testes. B:6443,6470; app/docs/BACKLOG.md:3003; app/docs/CORTES.md:3640; C/intrajornada.py:26-27.

**Onde nascem os 60 minutos**

- Modelo: `PositiveSmallIntegerField(default=60)`. app/escala/models.py:168.
- Migration: acrescentou o campo com `default=60`. app/escala/migrations/0018_escala_universal_intervalo.py:12-17.
- Formulário: apresenta o valor existente; vazio na criação grava 60, vazio na edição conserva o anterior. app/templates/escala/wizard_tipo_escala.html:96-100.
- Escritor: somente substitui o valor quando recebe dígitos. app/escala/services/cadastro_tipo.py:243-251.
- O modo `duracao` é derivado da ausência dos horários fixos. Ele, sozinho, não comprova digitação. app/escala/models.py:300-310,987.

O inteiro persistido não distingue 60 digitado de 60 herdado. A existência de histórico capaz de recuperar essa origem está [nao verificado].

**Pergunta única de lei, 2 pinos, 1 caso distinto:** Ronald, os 60 minutos herdados automaticamente contam como cadastro para o `max(cadastro, piso)` na faixa superior a 4h até 6h, ou devem aguardar confirmação do DP, prevalecendo os 15 minutos do piso até essa confirmação? A marca de indenização continua decidida pela L-031. B:3764-3790; app/docs/LEIS.md:79-80. Quantidade atual de pessoas atingidas [nao verificado].

## 3. Justificativa aprovada — item d)

**A fatia 10 resolve parcialmente. Ainda precisa de cura.**

- A aprovação entra em `fatos.justificadas`; o abono integral recebe `max(0, previsto − trabalho)`. C/pontualidade.py:55; C/lavratura_dia.py:60-62,87.
- B09, turno fechado: 480 − 120 = **360 abonados**, sem falta, atraso ou antecipada. app/ponto/tests/test_v3_lavratura_dia.py:69.
- B09, turno aberto com justificativa aprovada: o próprio teste ainda exige `trabalho=None`, `abono=None`, embora o realizado seja zero. app/ponto/tests/test_v3_lavratura_dia.py:71.
- É a figura de col789, 11/10: **440 − 0 = 440**. O teste antigo permanece pinado e o gêmeo registra zero abonado. app/ponto/tests/test_v3_justificativa_ate_previsto.py:103-111.
- Col428, 25/09: pelo gabarito de 589 realizados, **660 − 589 = 71**. A fatia 10 tem a fórmula para trabalho conhecido; o resultado exato nessa fixture, com segundos, está [nao verificado]. app/ponto/tests/test_v3_justificativa_ate_previsto.py:114-118.

**Cura proposta:** na lavratura, reconhecer a aprovação com turno aberto e usar somente o trabalho fechado já conhecido, preservando outras dúvidas reais. Completar o saldo sem inventar saída, conforme app/docs/CORTES.md:922. Estimativa de 8–15 linhas de produto e 20–30 de teste [nao verificado].

## 4. Segunda pausa — item e)

A primeira pausa isolada é lida em `app/escala/utils.py:2416-2425`, usada pelo v2 em `app/ponto/motor_calculo_v2.py:1580-1585`. O leitor antigo do calculador também a usa em C/periodo.py:517-522 e C/alimentacao.py:643.

**A fatia 4 atual já lê as duas:** `pausas_do_dia`, soma do cadastro e diferença entre bruto e previsto. C/cadastro.py:72-83. Há teste de 720 − 170 = 550. app/ponto/tests/test_v3_cadastro_por_dia.py:62.

O defeito restante está em dois pontos:

- Uma pausa batida impede a avaliação das demais pausas fixas. C/pausa_janela.py:76-93.
- A fonte global vira `batida`; a intrajornada só pede confirmação quando todas as fontes são `sem pausa julgada`. Uma pausa ausente pode, portanto, ser indenizada mesmo com a escala desmarcada. C/pausa_janela.py:107-108; C/intrajornada.py:51-57.

**Menor desenho:** usar a cadeia existente de todas as pausas e os descansos julgados, identificando a pausa sem registro. Com a marca desligada, publicar dúvida; ligada, aproveitar o cálculo existente de suprimido e devolução. A guarda atua somente quando há mais de uma pausa declarada. C/pausa_janela.py:76-108; C/intrajornada.py:49-60; app/escala/utils.py:354.

Casos propostos sobre a fixture DOIS, 08h–19h, pausas de 60 e 15 min, previsto 585 (B:1219-1224):

| Caso | Resposta esperada pela L-031 |
|---|---|
| Primeira batida, segunda ausente, desmarcada | Dúvida sobre os 15 min, sem indenização ou HE definitiva. |
| Primeira batida, segunda ausente, marcada | Trabalho 600, indeniza 15, devolve 15 ao limite, HE zero. |
| Segunda batida, primeira ausente, marcada | Trabalho 645, indeniza 60, devolve 60, HE zero. |
| Ambas batidas integralmente | Trabalho 585, indenização e HE zero. |
| Primeira de 49 min, segunda de 15 | Indeniza 11, independentemente da marca. |
| Primeira de 50 min, segunda de 15 | Suprimido 10, indenização zero. |
| Dia cadastrado com uma única pausa | Mesmos resultados anteriores. |

Fonte dos gabaritos propostos: app/docs/LEIS.md:79-80; C/intrajornada.py:49-60,96.

**Estimativa total de d) e e):** 28–45 linhas de produto e 65–90 de teste [nao verificado]. Cabe propor a fatia pequena, usando o leitor atual, sem alterar `app/escala/utils.py`. Os horários reais de col221 e o impacto em produção permanecem [nao verificado].

## 02/01 12:05 · sessao e0dccdc72d89 · O280 · leitura · origem=Code

RESUMO: contrato pronto | perguntas 1 | proximo: topo do RELATO | onde: app/docs/RELATO.md:5

# O280 — Contrato da volta no mesmo dia

**Premissa:** a fatia 13 continua fechada. Até a troca autorizada pelo Ronald, quem paga é o v2. (`app/docs/CORTES.md:4985,5011`, anexo x_1)

## 1. O que a troca muda no banco

- **DiaPago:** dinheiro diário, ajuste mensal, rubricas, furos e procedência da versão que paga. (`app/ponto/models.py:319-418`)
- **FechamentoMensal:** valores mensais, previsto, realizado, DSR, banco de horas e motivos de retenção. (`app/ponto/services/fechamento.py:1424-1454`)
- **RetratoFolha:** fotografia das pessoas aptas ou retidas e respectivas causas. (`app/folha/models.py:389-450`)
- **Pendências:** projeções de HE, Cadastro × Realidade, furos e lista Resolver. (`app/ponto/services/he_pendente_lavrado.py:238-265`, `app/ponto/services/cxr_na_lista.py:142-155`, `app/escala/models.py:2183-2196`, `app/chamados/models.py:5652-5718`)
- Escopo: todas as competências abertas atingidas, incluindo 11 e 12/2026 e 01/2027, por empresa. A situação efetiva de cada uma está [nao verificado].
- Ficam intactas as entregues, guardadas, trancadas e com pagamento ou holerite publicado, inclusive os recortes já entregues por rescisão. (`.claude/skills/dinheiro-e-exportacao/SKILL.md:30-45`, `app/folha/services/rescisao_veredito.py:168-225`)
- A guarda genérica é insuficiente para cumprir esse contrato. A L-113 permite recálculo de exportadas fora da guarda específica. A troca tem de delimitar expressamente as abertas. (`app/ponto/services/fechamento.py:755-800`)

## 2. O que se fotografa antes

- Todas as linhas de DiaPago, nas duas versões, FechamentoMensal, retratos e pendências derivadas, incluindo identidades, carimbos e registros ausentes. (`app/ponto/models.py:319-418,424-505`, `bin/snapshot_o263_comp10.py:97-154`)
- Inventário de decisões, aprovações, batidas, ajustes, eventos pendentes e exportações, para identificar atos posteriores à foto. (`app/ponto/models.py:1348-1424`, `app/escala/models.py:2149-2179`, `app/folha/models.py:106-141`)
- Foto em `logs/O280/volta/`, com tenant, empresa, competência, instante, commit, contagem e SHA-256. Segunda cópia durável proposta [nao verificado]. (`.claude/skills/dinheiro-e-exportacao/SKILL.md:20-22`, `bin/snapshot_o263_comp10.py:196-202`)
- Tamanho indicativo: os 14.819 dias com batida fornecidos equivaleriam a 29.638 linhas em duas versões. Acrescentando ajustes e mensais das 577 pessoas em ambos os meses, aproximadamente 33.100 linhas. (`app/ponto/models.py:319-330`, anexo x_1)
- Incluindo todos os dias civis de novembro a janeiro, sob a mesma hipótese de população, aproximadamente 111 mil linhas, antes das projeções. Contagem real e tamanho em bytes [nao verificado].
- A foto presta se puder ser relida, se as contagens e hashes conferirem, se todas as chaves resolverem e se o ensaio de restauração reproduzir o conteúdo fotografado. (`bin/restore_o263_comp10.py:112-176`)
- O instrumento O263 cobre mensal e diário. Sua extensão aos demais dados da O280 precisa ser provada antes da troca. (`bin/snapshot_o263_comp10.py:97-154`)

## 3. Como se volta

**Escolha: recalcular pelo v2 com os fatos vigentes.** O escritor preserva os atos administrativos e recompõe mensal e diário. A foto integral fica como recurso de emergência, condicionado à ausência de atos posteriores que seriam perdidos. (`app/ponto/services/fechamento.py:1405-1515`, `bin/restore_o263_comp10.py:112-176`)

| Passo | Responsável | Tempo estimado |
|---|---|---|
| Suspender emissões, delimitar abertas, fotografar estado do incidente e drenar escritores em curso | Sessão e DP | 5–10 min [nao verificado] |
| `git revert <commit-da-troca>` e `bin/deploy.sh --sem-migrate` | Sessão | 5–10 min [nao verificado] |
| Regravar competências abertas pelo v2 | Sessão | 21 min/competência nas quatro empresas |
| Relavrar projeções, conferir hashes e liberar a folha | Sessão e DP | 10–15 min [nao verificado] |

Fontes dos passos: `CLAUDE.md:174-176`, `bin/deploy.sh:30-42,302-396`, `.claude/skills/dinheiro-e-exportacao/SKILL.md:30-35`.

- **Orçamento:** aproximadamente duas horas para três competências. Duração efetiva da volta [nao verificado].
- O commit da troca deve ser reversível isoladamente. O código do v2 permanece na árvore durante toda a garantia. (`CLAUDE.md:174`, anexo x_1, item 3h) [nao verificado]
- Executar `recalcular_fechamento --empresa E --mes M --ano A --apply` para cada recorte autorizado, pelo tenant correspondente. (`app/ponto/management/commands/recalcular_fechamento.py:112-130,194-218`)
- Reconferir entrega antes da escrita. A ausência de `--motivo-exportada` não constitui proteção suficiente. (`app/ponto/services/fechamento.py:755-800`)
- Relavrar retrato e Resolver pelos comandos escopados. HE pendente e CxR exigem prova adicional de escopo e efeitos sobre decisões automáticas. (`app/folha/management/commands/lavrar_retrato_folha.py:147-190`, `app/chamados/management/commands/reconstruir_lista_resolver.py:50-80`, `app/ponto/services/he_pendente_lavrado.py:186-215`)
- Durante a volta, ficam indisponíveis emissão mensal, rescisão e confirmação de números afetados. A recepção de batidas continua. (`CLAUDE.md:124-125`, `app/ponto/registro_batida.py:241-286`)
- O mecanismo de suspensão dos escritores financeiros sem interromper batidas ainda precisa ser demonstrado [nao verificado]. O HUP não interrompe comandos em execução. (`bin/deploy.sh:38-42`)

## 4. O que nasceu no meio

- **Decisão de HE:** conservar decisão, autoria e minutos apresentados. Diferença entre a decisão e a conta v2 vai para revisão do DP. (`app/ponto/portas/he.py:187-199,224-259`)
- **Aprovação:** conservar status, autor, data e observação. Apresentar ao DP os números alterados. (`app/ponto/services/fechamento.py:1405-1454`)
- **Ajuste e justificativa:** conservar o ato aprovado e recalcular suas consequências. (`app/ponto/services/justificativa.py:357-411`)
- **Batida:** conservar todas as marcas recebidas e reconciliar os eventos pendentes antes de liberar a folha. (`app/ponto/registro_batida.py:241-286`, `app/escala/models.py:2149-2179`)
- **TXT ou rescisão já emitidos:** preservar conteúdo, hash e trilha. Excluir o recorte entregue da regravação e apresentar ao DP o exportado e o devido pelo v2. (`app/folha/models.py:182-201`, `app/folha/services/rescisao_emissao.py:94-116`, `app/docs/LEIS.md:127`)

## 5. Ensaio obrigatório na sombra

1. Preparar `bin/sombra.sh --refazer`, com cobertura das competências e semanas de fronteira. (`CLAUDE.md:159`, `bin/sombra.sh:4-29`)
2. Fotografar o estado v2, os recortes protegidos e os resultados dos leitores reais. (`app/ponto/management/commands/recalcular_fechamento.py:64-92`)
3. Exercitar a candidata da troca. Simular uma rodada sem atos novos e outra com HE, aprovação, ajuste, batida e tentativa de exportação. (`CLAUDE.md:22-23`, anexo x_3)
4. Reverter a candidata e recalcular pelo v2 **no mesmo banco**, com o mesmo instante de referência, sem restaurar o banco entre as etapas. (`bin/sombra.sh:587-628`)
5. Comparar cada rubrica, dia, ajuste, mensal, retenção e papel com a resposta v2 para os mesmos fatos. Conferir também a segunda execução, pela idempotência. (`CLAUDE.md:14-16,39-45`)
6. Exigir hashes idênticos dos protegidos, conservação dos atos novos, prova da frota inteira, medida da porta e duração dentro da janela. (`.claude/skills/dinheiro-e-exportacao/SKILL.md:20-35`)
7. **VERMELHO:** qualquer dinheiro divergente, ato perdido, escrita em entregue, emissão concorrente indevida, lavratura incompleta, leitor divergente ou tempo excedido. (`CLAUDE.md:166-176`)
8. O ensaio certifica a reversão. A certificação do v3 continua pela bateria da regra. Sem ensaio de volta verde, a 13 não abre. (`CLAUDE.md:39-60`, anexo x_1, item 3h) [nao verificado]

## 6. Até quando vale

Proposta: a garantia integral termina na primeira entrega de números do v3, após aceite do Ronald. A partir desse fato, a reversão financeira fica limitada às abertas e as diferenças das entregues seguem ao DP. Marco de encerramento específico [nao verificado]. (`app/folha/export.py:726-764`, `app/docs/LEIS.md:127`)

## 7. Palavra do Ronald

**1.** Confirma que a janela de volta termina com a primeira entrega do v3, reservando duas horas no dia da troca e mantendo as emissões suspensas até seu aceite? Prazo e condição de encerramento [nao verificado].

**Estado:** contrato em papel. Nenhum arquivo alterado. Execução da reversão, tempos reais e ensaio verde [nao verificado]. [nao verificado]

## 02/01 12:05 · sessao 2818126c5a29 · - · - · origem=Ronald (tmux)

- A troca e a volta devem respeitar a fronteira por empresa e competência. Excluir entregues, trancadas, guardadas, holerites publicados e competências pagas externamente. A situação efetiva da 12/2026 está [nao verificado]. `.claude/skills/dinheiro-e-exportacao/SKILL.md:19-34`, `app/folha/export.py:726-798`, `app/folha/services/competencia_paga.py:23-64`, `app/docs/CORTES.md:3407`.
- Conservar atos administrativos, decisões de HE, justificativas, ajustes e batidas. Recalcular pelos fatos vigentes com o v2. O recálculo preserva carimbos de aprovação, e os minutos da decisão de HE constituem fotografia da decisão humana. `app/ponto/services/fechamento.py:1405-1430`, `app/ponto/portas/he.py:187-259`, `app/ponto/services/justificativa.py:357-411`.
- Recepção de batida permanece disponível. A lei veda barrá-la, inclusive quando falha o recálculo. `CLAUDE.md:124-125`, `app/ponto/registro_batida.py:235-284`.
- Refazer projeções `RetratoFolha`, HE e `CasoResolverLavrado`. Atenção ao reconstruir Resolver, cujo filtro expande o recorte para todas as chaves da pessoa, inclusive outras competências. CxR também grava fotografia global. Exigir prova de preservação de segmentos protegidos. `app/folha/management/commands/lavrar_retrato_folha.py:145-192`, `app/ponto/services/he_pendente_lavrado.py:186-265`, `app/chamados/services/lista_resolver_lavrada.py:455-481`, `app/ponto/services/cxr_na_lista.py:142-155`.
- Suspender emissões de TXT mensal e rescisório durante a janela de retorno. A rescisão pode nascer mesmo com a competência mensal aberta. Se escapar um TXT, conservar arquivo, hash e trilha, congelar o recorte entregue e apresentar diferenças ao DP. `app/folha/services/rescisao_veredito.py:168-225`, `app/folha/services/rescisao_emissao.py:94-116`, `app/folha/models.py:106-128,182-199`.
- A trava existente de entrega funciona até o commit de uma transação e serializa revisão de batidas. Uma chave operacional persistente exclusiva para impedir TXT durante a troca está [nao verificado]. `app/folha/export.py:657-677`.
- Propor fim da garantia por aceite expresso de Ronald após a prova final, antes da primeira entrega com números v3. O prazo literal de extinção da volta permanece [nao verificado].

Nenhum arquivo foi alterado e nenhum ensaio executado.

## 02/01 12:05 · sessao f15e6ae225f1 · O280 · verificador · origem=Code

RESUMO: vermelho | divergencias 1 | proximo: leituras independentes e antecipar as dúvidas de lei da 11a | onde: app/docs/LEIS.md:138

**Divergência no roteiro**

- Item **(5)**, passos 3 e 4: a L-110 exige resolver pela lei ou encaminhar as dúvidas pertinentes antes de construir. O roteiro colocou essa leitura depois da construção. A emenda do aval altera apenas a bateria que abre a troca. (app/docs/LEIS.md:138, x_1_aval.txt:20).

**Conferência dos demais itens**

- (1) Lista única, três partes, donos e fontes corretos. O mapa entra no commit do marco. (app/docs/CORTES.md:3944, app/docs/LEIS.md:134).
- (2) A emenda da porta confere. Explicitar as propriedades fixas e os portões de pouso de cada fatia. (CLAUDE.md:39,166). [nao verificado]
- (3)a) B5, B8, limite mensal e encaminhamento ao DP conferem. A nova contagem está [nao verificado].
- (3)b) Prova da extra recusada sem reflexo incluída corretamente. (app/docs/CORTES.md:4989).
- (3)c) Preservar o teto diário cadastrado, inclusive no turno partido, e a resposta consumida pelo noturno e pela HE. O art. 58 §1 integral está [nao verificado]. (app/docs/PROMPTS.md:3636, app/ponto/calculador/noturno.py:72, app/ponto/calculador/he_diaria.py:132).
- (3)d) Conferir a fatia 10 antes de construir. A regra da justificativa já existe. (app/docs/BACKLOG.md:792).
- (3)e) Aplicar a L-031 à pausa faltante, incluindo a ressalva SDF. Preservar a função antiga. (app/docs/LEIS.md:79–81, app/escala/utils.py:2395).
- (3)f) Os cinco casos e a inclusão dos de outubro conferem. (x_1_aval.txt:13).
- (3)g) Confirmadas 13 marcas de falha esperada. A regra dos dias de 4 a 6 horas existe. (app/ponto/tests/test_o280_bateria_da_lei.py:1420–6461, app/docs/PROMPTS.md:1221).
- (3)h) Falta explicitar o contrato no topo do RELATO e o ensaio de volta verde como condição da 13. (x_1_aval.txt:15,23). [nao verificado]
- (4) Ordem, tetos, duas voltas e guarda com AVISO conferem. (x_1_aval.txt:16).
- (5) Tetos, raiz única, dependências e retorno ao Ronald conferem. Preservar as respostas certas da tabela. Teste eventualmente baseado em resposta errada deve seguir a L-110. (x_1_aval.txt:17, app/docs/LEIS.md:138).
- (6), (7) e todos os proibidos estão contemplados. (x_1_aval.txt:18–22).
- Rito: falta explicitar o selo LEI-AKITA no commit e a permanência do portão B3. (CLAUDE.md:60, .claude/skills/paradas-e-avais/SKILL.md:21).
- Dinheiro: conferir também fechamento, espelho e TXT, campo a campo, nas quatro competências. (app/docs/CORTES.md:3934).
- Referências anteriores confirmadas, sem renomeação demonstrada. A peça f11g, os logs recentes, os avais de 02/01 e a frequência de AVISO da 11/12 na árvore atual ficam [nao verificado].

O item (5) aguarda a correção da ordem indicada. Os demais itens independentes podem seguir. (CLAUDE.md:194–210).

## 02/01 12:05 · sessao cf4b690d4fa6 · O280 · leitura · origem=Code

RESUMO: nao manda | proximo: pedido ao construtor | onde: app/ponto/calculador/pontualidade.py:181-185

**1. Autoridades lidas**

- **CLT, art. 58, §1 — nao manda.** A cópia registra os trechos «nao excedentes de cinco minutos» e «observado o limite maximo de dez minutos diarios». A redação integral do artigo está [nao verificado]. `app/ponto/tests/test_o280_bateria_da_lei.py:3452-3454`.
- **L-084 — nao fala.** «entrada E saida, as DUAS, a mais de 3 h dos seus marcos = o TURNO INTEIRO esta em outro horario». «UMA ponta longe desconta normalmente». `app/docs/LEIS.md:118`.
- **L-093 — nao fala.** «`atraso + saida antecipada` do DIA nunca passam de `(previsto do dia - trabalhado do dia)`». Estabelece o teto do desconto. `app/docs/LEIS.md:113`.
- **TOLERANCIA-PELO-CADASTRO — nao manda.** «atraso e HE leem a MESMA regra do cadastro Sindicato.tolerancia_marcacao_min e tolerancia_dia_min». «Sindicato sem valor = lei (5/10)». `app/docs/PROMPTS.md:3636`.
- Sua reafirmação diz «por marcacao e por dia». `app/docs/CORTES.md:4640`.

**2. Turno partido**

- CLT, L-084 e L-093 não especificam o tratamento das duas pontas intermediárias nos trechos localizados. `app/ponto/tests/test_o280_bateria_da_lei.py:3452-3454`, `app/docs/LEIS.md:113,118`.
- TOLERANCIA-PELO-CADASTRO proíbe expressamente «tolerancia "por turno" (outra fatia)». O limite permanece diário. `app/docs/PROMPTS.md:3636`.
- O aval x_1, item (3)c, resolve expressamente as pontas de cada bloco. O código já reconhece como pontas a saída do primeiro bloco e a entrada do segundo quando o vão cadastrado supera 120 minutos. `app/escala/servico_jornada.py:114,130-157`, `app/ponto/calculador/pontualidade.py:101-107`.

**3. Mecanismo atual e leitores**

- `_pontas` registra todo delta em `variacoes`, antes de distinguir se o marco é ponta ou pausa. `app/ponto/calculador/pontualidade.py:95-108`.
- `pontualidade_dos_julgados` calcula o máximo individual e a soma absoluta de todas as variações. `tolerada=True` esvazia as listas de atraso e antecipada. `app/ponto/calculador/pontualidade.py:180-190`.
- O resultado publica `variacoes` e `tolerada` conjuntamente. `app/ponto/calculador/pontualidade.py:18,205`.
- **Volta da pausa:** `noturno_dos_julgados` usa ambos para remontar o início do trecho trabalhado ao marco cadastrado. Isso altera trabalho e noturno. `app/ponto/calculador/noturno.py:29-38,67-77`.
- **Perdão da HE:** `he_diaria` retorna resultado zerado quando `p.tolerada` e o excesso cabe na soma das variações. `app/ponto/calculador/he_diaria.py:121,148-150`.
- **HE semanal:** `noturno` também publica os trechos tolerados, descontados do excedente semanal. `app/ponto/calculador/noturno.py:107-116`, `app/ponto/calculador/ajustes_semanais.py:32-40,97`.
- **Lavratura:** existe um leitor adicional. A composição do previsto usa `p.tolerada` para reconhecer o saldo perdoado. Sem tratá-lo, o atraso removido pode reaparecer como descoberto/furo. `app/ponto/calculador/lavratura_dia.py:81,92-111`.

**4. Pedido mínimo ao construtor**

- Em `Pontualidade`, acrescentar `variacoes_pontas` e `tolerada_pontas`. Inicializar também nas respostas pendentes e zeradas. `app/ponto/calculador/pontualidade.py:18,128-129`.
- Em `_pontas`, recolher as variações das pontas usando o booleano `ponta` que já existe. Reutilizar o alinhamento atual. `app/ponto/calculador/pontualidade.py:95-108`.
- Aplicar a mesma régua cadastrada às duas coleções. Usar `tolerada_pontas` para o perdão de atraso/antecipada, com um único teto diário. Conservar cobertura, crédito e L-093. `app/ponto/calculador/pontualidade.py:180-205`.
- Preservar `variacoes` e `tolerada` integrais para noturno, HE diária e semanal. `app/ponto/calculador/noturno.py:73,108-116`, `app/ponto/calculador/he_diaria.py:149`.
- Na lavratura, quando somente as pontas forem toleradas, reconhecer o resíduo positivo até os minutos de pontualidade perdoados. Preservar eventual déficit da duração da pausa e o tratamento atual do excedente. `app/ponto/calculador/lavratura_dia.py:92-111`.
- Estimativa para c) de 20–30 linhas de produto e 50–75 de teste [nao verificado]. Aproveitar os cenários de `app/ponto/tests/test_o280_bateria_da_lei.py:6865-6928` e `app/ponto/tests/test_v3_noturno_dos_julgados.py:26-64`.
- Padrão **Single Source of Truth**, reutilizando a classificação existente. `app/docs/GLOSSARIO.md:11`, `app/ponto/calculador/pontualidade.py:101`.

**Testes RED propostos — minutos, régua 5/10** [nao verificado]

| Caso | Resposta esperada |
|---|---|
| col28, 08/11/2026 | Atraso 0, antecipada 0, demais rubricas iguais. Horários exatos [nao verificado]. Anexo x_1, caso de origem. |
| 08:04–12:30 / 13:30–17:00 | 0/0, pontas 4, soma integral 64, trabalho 476. `pontualidade.py:181-190` |
| 08:06–12:00 / 13:00–17:00 | 6/0. `test_o280_bateria_da_lei.py:6911` |
| 08:05–12:00 / 13:00–16:55 | 0/0. `test_o280_bateria_da_lei.py:6912` |
| Partido 08:02–11:58 / 15:02–18:58 | Soma 8, 0/0. `pontualidade.py:101-107,181-185` |
| Partido 08:03–11:57 / 15:03–18:58 | Soma 11, atraso 6, antecipada 5. `test_o280_bateria_da_lei.py:6912` |
| Noturno 22:04–02:30 / 03:30–06:00 | 0/0, trabalho 416, noturno e HE preservados. `noturno.py:29-38,73-77` |

Cenários novos derivados por leitura, execução [nao verificado].

**5. Contraexemplo à alteração do campo compartilhado**

Cadastro 22:00–06:00, pausa 02:00–03:00. Batidas 22:00–02:30 / 03:30–06:00. O trabalho real é 420 minutos. Se apenas a flag compartilhada passar a ignorar a pausa, `retorno` deslocará 03:30 para 03:00, produzindo **450 minutos de trabalho, 30 indevidos**, com reflexo no noturno. `app/ponto/calculador/noturno.py:29-38,73-77`. Execução [nao verificado].

O campo separado é necessário. A prova deve morder tanto a cobrança indevida das pontas quanto a alteração indevida do noturno e da HE. `app/ponto/calculador/pontualidade.py:183-185`, `app/ponto/calculador/he_diaria.py:149`, `app/docs/LEIS.md:138,159`.

## 02/01 12:05 · sessao 7bd523a42436 · - · - · origem=Ronald (tmux)

- A troca alcança `DiaPago` (dia e ajuste, versões e procedência), `FechamentoMensal` (rubricas, prontidão e causas), `RetratoFolha` (retenções) e `CasoResolverLavrado` (pendências e HE). Fontes: `app/ponto/models.py:319-418,424-505`, `app/folha/models.py:389-474`, `app/chamados/models.py:5652-5719`.
- Escopo exclusivo das competências abertas atingidas, sem TXT vigente, tranca, guarda ou holerite publicado. O juiz de entregue é K6. A guarda genérica não basta para proteger todas as entregues. `.claude/skills/dinheiro-e-exportacao/SKILL.md:30-45`, `app/folha/export.py:726-798`, `app/ponto/services/fechamento.py:763-784`.
- Foto anterior em `logs/`, por empresa, competência, colaborador, versão, incluindo ausentes, administração, carimbos, retratos, pendências e hashes das entregues. `bin/snapshot_o263_comp10.py:18-26,97-154`. A foto O263 não cobre todas essas tabelas e seu executável exige banco de produção (`:44-67`). Armazenamento durável adicional é necessário planejar, pois logs antigos se perderam (`app/docs/CORTES.md:3800`).
- Hipótese de 577 pessoas em nov/dez, 14.819 dias com batida fornecidos: 29.638 linhas indicativas nas duas versões, mais ajustes e FM. Envelope de 73.856 linhas DP+FM considerando todos os dias civis e ajustes. Para nov/dez/jan, 111.361 linhas sob mesma hipótese. Contagem real, bytes, janelas e universo [nao verificado]. `app/ponto/models.py:319-330`.
- Volta preferencial por recálculo v2 com fatos vigentes e escopo explicitamente revalidado. O escritor conserva aprovação/status/observação e lavra FM/DP no mesmo atomic (`app/ponto/services/fechamento.py:1405-1515`). O restore O263 recusa alterações administrativas, remove FM surgido após fotografia e substitui DP (`bin/restore_o263_comp10.py:112-176`), portanto devolver a foto somente em recorte sem atos supervenientes.
- Comandos escopados `recalcular_fechamento`, `lavrar_retrato_folha`, `reconstruir_lista_resolver`, com `--empresa`, `--mes`, `--ano`, `--apply`. `app/ponto/management/commands/recalcular_fechamento.py:112-130`, `app/folha/management/commands/lavrar_retrato_folha.py:147-190`, `app/chamados/management/commands/reconstruir_lista_resolver.py:50-80`. Dry do primeiro apenas fotografa, não simula (`:23,210`).
- Decisão de HE, aprovação, batida, ajuste, célula editada e eventos sobrevivem. Pendências são rederivadas e divergências levam ao DP. `app/ponto/models.py:27-84,141-203,1348-1424`, `app/escala/models.py:1936-1944,2149-2179`.
- Exportação intermediária não pode ser apagada nem ter hash/conteúdo alterado. `app/folha/models.py:106-141,182-201`, `.claude/skills/dinheiro-e-exportacao/SKILL.md:46-50`. Suspender emissão durante janela reversível é proposta. Marco final da reversibilidade requer palavra do Ronald, pois prazo escrito [nao verificado].
- Referência histórica de 21 min por competência nas quatro empresas, incluindo regravação e medida da porta. Aproximadamente 63 min para três competências, além de reverter/deploy/foto/checagens. `.claude/skills/dinheiro-e-exportacao/SKILL.md:30-35`. Tempo real [nao verificado].

## 02/01 12:04 · sessao 38213be36c68 · - · - · origem=Ronald (tmux)

- Volta pelo `git revert` do commit exclusivo da troca e `bin/deploy.sh --sem-migrate`, com ensaio do dia verde, três HUP graciosos, confirmação da substituição dos workers e das três rotas. `.claude/skills/raias-e-pouso/SKILL.md:62-64`, `bin/deploy.sh:144-147,302-351,360-396`.
- Regravar por empresa e competência aberta pelo comando `recalcular_fechamento --mes M --ano A --empresa E --apply`. O dry apenas conta. O arquivo JSON produzido depois do apply pode falhar sem desfazer o recálculo, exigindo fotografia independente anterior. `app/ponto/management/commands/recalcular_fechamento.py:108-131,194-246`.
- Atenção: omitir `--motivo-exportada` não protege competência entregue comum. A L-113 revogou essa recusa e a guarda específica atual contém setembro. A F13 precisa provar proteção integral do seu escopo e impedir corrida com exportação. `app/ponto/services/fechamento.py:33-51,709-726,761-800,1123-1158`.
- O orçamento documentado é 21 min por competência nas quatro empresas, incluindo medida da porta. Três competências representam 63 min estimados. Tempo efetivo da volta [nao verificado]. `app/docs/CORTES.md:1524-1528`.
- Preservar entrada de batidas, drenar escritores antigos e conter emissão/aprovação de folha durante a reconciliação. HUP não interrompe comandos em curso. Mecanismo operacional completo [nao verificado]. `app/docs/LEIS.md:78`, `bin/deploy.sh:302-310`, `app/ponto/services/fechamento.py:2390-2437`.
- Ensaio com `--refazer`, `--cobre`, `--conferir`, trava externa `--com-a-sombra` e três árvores indicadas por `SOMBRA_ARVORE` nas chamadas `--rodar`. Mesmo banco e instante. Cada chamada repõe a lavra do esmeril e seu hash deve permanecer igual entre pernas; restaurar o banco entre troca e volta falsearia a prova. `bin/sombra.sh:4-29,136-166,173-195,219-231,587-628`.
- Encerramento da volta plena proposto no primeiro TXT vigente ou holerite entregue produzido pelo V3. Isso exige confirmação de Ronald, pois prazo específico não localizado [nao verificado]. `app/folha/export.py:726-759`, `app/docs/CORTES.md:1524-1532`.

## 02/01 12:03 · sessao 9ff14dd3599c · O280 · sonda · origem=Code

RESUMO: zero | proximo: a 11a segue | onde: app/ponto/calculador/ajustes_semanais.py:161

1. **Horista:** `tipo_ciclo` ou `tipo_base` igual a `intermitente`. `app/ponto/calculador/regras.py:386`
   - Exclui semanas com qualquer ciclo 12x36, 24x48 ou SDF. `app/ponto/calculador/ajustes_semanais.py:19`, `app/escala/models.py:461`
   - A fórmula exige descanso conservado, dois repousos e todos os vínculos da semana horistas. `app/ponto/calculador/ajustes_semanais.py:152–162`

2. **Sonda:** zero pessoas, zero vínculos e zero dias no recorte solicitado. Universo de 895 vínculos, 578 pessoas com batida e 54.772 batidas.
   - Dos 9 vínculos horistas, todos são intermitentes e 8 pessoas têm batida. Fonte: dado raspado. [nao verificado]

3. **Os critérios divergem.** O motor admite o ciclo intermitente no filtro semanal. `app/escala/models.py:461`
   - A sonda aponta uma pessoa com vínculo de outro tipo e batida. Identidade e data da troca [nao verificado].
   - O motor resolve o vínculo pela célula geradora de cada dia. `app/escala/alimentacao.py:289–306`
   - Semana com vínculos horista e não horista impede a fórmula. `app/ponto/calculador/ajustes_semanais.py:148–162`

O zero vale para o recorte do aval. Quantas das oito pessoas efetivamente alcançam a fórmula semanal do motor e em quantos dias [nao verificado].

## 02/01 12:02 · sessao b8ee97cc653f · O280 · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 12 | proximo: leitura e contagem do item (5) | onde: CLAUDE.md:39 [nao verificado]

**Conferência do aval e ajustes na execução**

1. **Lista:** faltou atribuir dono a cada pendência. O documento entra no mesmo commit do marco, conforme app/docs/LEIS.md:124 e :134.
2. **Porta:** a emenda permite a bateria dos casos que seguram. Permanecem as propriedades fixas e os portões de pouso de cada fatia. (CLAUDE.md:39 e :166). [nao verificado]
3. **(3)a:** explicitar que B5 e B8 seguram se aparecerem em batida real. As demais sobras, até 10 pessoas por mês, saem como dúvida para o DP. (x_1_aval.txt:8, anexo).
4. **(3)b:** faltou inteiramente no roteiro a prova de que a extra recusada não retorna pelo reflexo no descanso. (x_1_aval.txt:9, anexo).
5. **(3)c:** preservar a conta atual do noturno e da HE, inclusive a tolerância diária. Os dois leitores foram confirmados. (app/ponto/calculador/noturno.py:72 e he_diaria.py:132). Texto integral do art. 58 §1 [nao verificado].
6. **(3)d/e/g:** rito correto. A segunda pausa segue a L-031, com a distinção pelo cadastro. Existem 13 marcas de falha esperada. (app/docs/LEIS.md:79; app/ponto/tests/test_o280_bateria_da_lei.py:1420). Classificação na árvore atual [nao verificado].
7. **(3)f:** conservar os cinco casos na bateria da 12, inclusive os de outubro. Inclusão efetiva nos arquivos de casos [nao verificado].
8. **(3)h:** explicitar fotografia anterior, prazo de retorno, ensaio e permanência do motor velho. A 13 exige ensaio de retorno verde. (x_1_aval.txt:15, anexo). [nao verificado]
9. **(4):** ordem e tetos conferem. Faltou guardar com AVISO se estourar e exigir o caso col28 verde com as demais rubricas iguais. (x_1_aval.txt:4, :16 e :23, anexo). [nao verificado]
10. **(5):** as duas saídas conferem. Faltou continuar a tabela de cada minuto por decisão, sem segurar a 11a. A contagem de horistas ainda é [nao verificado]. (x_1_aval.txt:17, anexo).
11. **(6)/(7):** registrar novas pendências na parte posterior à troca e manter a linha diária com os nomes. (x_1_aval.txt:18–19, anexo).
12. **Proibido:** explicitar troca de pagador, abertura da 13, escrita em competência entregue, lei nova, migration, juiz novo e retenção de comboio montado. (x_1_aval.txt:22, anexo).

**Rito:** conferir dinheiro nas quatro competências antes e depois de cada pouso, com o mesmo banco e relógio. O restante do rito apresentado confere. (app/docs/CORTES.md:3934; .claude/skills/suite-e-pistas/SKILL.md:21; .claude/skills/codex-e-agentes/SKILL.md:30).

**Referências:** MAPA-MOTOR-V3 já era entrega prevista (app/docs/CORTES.md:3944). TOLERANCIA-PELO-CADASTRO e INTRA-4H-A-6H-INDENIZA existem (app/docs/PROMPTS.md:3636 e :1221). Nenhuma renomeação demonstrada.

Os três anexos foram lidos pelo texto fornecido. As referências de 02/01, os logs, a peça f11g e a regra de AVISO das fatias 11/12 na árvore mais recente ficam [nao verificado].

## 02/01 12:01 · sessao 76dfc2a2aade · SOMBRA-MEMORIA-COMPARTILHADA · verificador · origem=Code

RESUMO: vermelho | divergencias 4 | proximo: corrigir a vigia e repetir o ensaio | onde: x_3_troca.txt:169-478

**Os seis pontos da 4ª rodada**

1. Fechou a releitura combinada. `processos()` é chamado novamente junto ao ato. x_3_troca.txt:326-335.
2. Fechou o caso ensaiado. A rede voltou no contêiner anterior. x_5_ensaio.txt:20-91.
3. Fechou. A vigia manda voltar independentemente das conferências. x_3_troca.txt:275-288.
4. **Não fechou (D1).** `quedas()` guarda os trechos antes de esperar, mas `visto` é registrado depois. Uma queda durante essa espera pode ficar fora da lista. A segunda espera também ocorre com a vigia desligada. x_3_troca.txt:169-189,470-475.
5. **Não fechou (D2).** As religadas entram na soma dos segundos, mas ficam fora da apuração das rotinas caídas. x_3_troca.txt:172,417-429.
6. **Não fechou (D3).** `caiu` registra os segundos antes da espera das rotinas e termina sem encerrar a vigia. Se a exceção ocorrer após desligá-la, a própria volta fica sem acompanhamento. x_3_troca.txt:42-52,294-300,373-377.

**Demais conferências**

- **(a)** Reserva, trava e impedimentos contemplados. x_6_lancador.txt:10-20; x_3_troca.txt:113-130.
- **(b)** As duas cópias integrais, conferência, hora e tamanho estão contemplados. x_3_troca.txt:133-150.
- **(c) D4.** Se a conferência final detectar configuração diferente da autorizada, o roteiro registra erro, mas pode deixar o banco novo nessa condição. x_3_troca.txt:395-402,453-454,472-478.
- **(d/e)** Batida verdadeira e vigia pela porta dos crons contempladas no percurso normal. x_3_troca.txt:461-469; x_4_alvo.txt:56-58; bin/cron_run.sh:11-25.
- Nenhum comando explícito apaga volume, baixa versão ou recria outro serviço. Janela e marca exclusiva contempladas. x_3_troca.txt:163-166,314-337.

**Observações**

- O ensaio a 256 MB com vigia completo permanece [nao verificado].
- A dupla recusa de rede deixa comando pronto para recuperação. x_3_troca.txt:345-377.
- Reserva efetiva às 20:30 e publicação do AVISO no RELATO [nao verificado].
- Arquivos `x_*` ausentes da raiz da cópia. Revisão feita pelos anexos raspados.

**A revisão vermelha impede a largada.** x_6_lancador.txt:8-9.

## 02/01 11:53 · sessao 3d8f781d4da0 · O-PROJECOES · sonda · origem=Code

RESUMO: achado 2 | proximo: construtor do arquivo de teste | onde: app/chamados/tests/test_resolver_lavrado.py:873

**Achados da sonda**

- A proporção fornecida de células é 52,12 por ativo em 30 dias. Uma pessoa admite somente uma célula por dia. O cenário de 30 dias deve ter 30 células por pessoa, registrando essa diferença de população na medida. `app/escala/models.py:2137`.
- O x_3 fornecido é de 02/01/2027. O JSON desta cópia é de 12/12/2026. Para os tempos históricos abaixo, prevalece o anexo fornecido. `app/config/crons_duracao.json:127`.
- O ensaio cabe no mandato de medir com dados inventados, pelo papel construtor e pelo molde já existente. `.claude/skills/codex-e-agentes/SKILL.md:16`, `app/chamados/tests/test_resolver_lavrado.py:873`.

## 1–4. As sete rotinas

**lavrar_badge_navbar — 298 s / intervalo 300 s.** Tempo do x_3 [nao verificado]. Grade `app/config/crons.py:436`.

- Lê ChamadoColaborador vivo de qualquer idade, DisputaSupervisao, PerguntaDisputa, DecisaoPergunta, FollowupChamado e LogAuditoria. Atividade humana nas janelas hoje, 48h, 72h e 7 dias. `app/chamados/services/painel.py:209`, `app/chamados/services/verbos.py:287`, `app/chamados/services/raiox.py:72`.
- Particiona a fila lendo Colaborador, Empresa, CelulaDia trabalhando, Batida apurável desde o chamado mais antigo menos 60 dias, vínculos, feriados e a lavra da fase. `app/chamados/services/fila_por_causa.py:63`, `:142`.
- Grava uma PlacarNavbar, pk=1. Custo proporcional aos chamados, perguntas, batidas e extensão histórica. Há ordenações e consultas por fatos além das passadas em lote. `app/chamados/management/commands/lavrar_badge_navbar.py:38`, `:59`, `:81`, `:92`.
- Cenário mínimo por pessoa: chamado aberto ou em análise, sem silêncio futuro, data do fato, célula, disputa e perguntas vinculadas. Para exercitar aceite, cobrança recente, usuário e resposta posterior. Sem cobranças, esse ramo devolve zeros cedo. `app/chamados/services/painel.py:162`, `app/chamados/services/verbos.py:315`.
- `call_command('lavrar_badge_navbar', '--apply')`. E/S direta de stdout e gravação ORM. Processo filho ou envio direto [nao verificado]. `app/chamados/management/commands/lavrar_badge_navbar.py:23`.

**lavrar_placar_situacional — 30 s / intervalo 300 s.** Tempo do x_3 [nao verificado]. Grade `app/config/crons.py:430`.

- Lê Colaborador, Empresa, Posto, User, EscalaColaborador vigente hoje, DeviceColaborador ativo, TokenAcessoWeb sem limite temporal, PushSubscription ativa, DisputaSupervisao aberta, Justificativa pendente, Batida histórica para adesão e dos últimos 7 dias. `app/colaboradores/queries.py:20`, `:55`, `app/colaboradores/services/situacional.py:30`, `:126`.
- Para turno aberto, lê células, vínculos e batidas na janela de três dias. Consultas em lote, montagem proporcional às pessoas e insumos. Grava Empresa+1 PlacarSituacional e remove placares obsoletos. `app/ponto/turnos.py:2488`, `app/core/management/commands/lavrar_placar_situacional.py:55`, `:100`.
- Mínimo indispensável: ativo, empresa ativa e em rollout, **usuário com login de 11 dígitos**, escala vigente hoje. Ajudante `pessoa()` sozinho não garante usuário. Plantar dispositivos, batidas recentes e coordenadas para alcançar os demais ramos. `app/colaboradores/queries.py:20`, `:55`, `app/chamados/tests/test_resolver.py:59`.
- `call_command('lavrar_placar_situacional', '--apply')`. Transação própria para publicação. E/S direta de stdout. Envio ou processo filho [nao verificado]. `app/core/management/commands/lavrar_placar_situacional.py:98`.

**consumir_eventos_celula — 88 s / intervalo 60 s.** Tempo do x_3 [nao verificado]. Grade `app/config/crons.py:454`.

- Lê EventoCelula pendente com tentativas<5, criado até o início da rodada. Lotes de 500, prazo de 45 s conferido ao terminar cada lote, exclusão dos processados anteriores a 7 dias. `app/chamados/reconciliador.py:1541`, `:1579`, `:1654`.
- Por colaborador relê chamados vivos, células, perguntas, disputas, decisões, batidas, turnos, vínculos e justificativas conforme a premissa. Rejunta, retrata, fecha, fabrica perguntas e decide ponta pequena. `app/chamados/reconciliador.py:1260`, `:1770`, `app/chamados/rejuncao.py:98`, `app/ponto/services/ponta_pequena.py:110`.
- Grava chamados, perguntas, disputas, followups, trilhas, decisões e baixa/tentativas dos eventos. Pedido financeiro acrescenta recálculo de fechamento. Custo por eventos, pessoas atingidas e acervo vivo de cada pessoa. `app/chamados/reconciliador.py:1687`, `:1739`, `:1770`.
- Mínimo: cada pessoa com evento pendente ligado a célula existente e chamados/perguntas dos fatos. Incluir células acusadoras e absolutórias, dias encerrados, competência aberta e empresa com limite positivo de HE. `app/ponto/portas/celula.py:1729`, `app/chamados/reconciliador.py:1816`, `app/ponto/services/ponta_pequena.py:110`.
- Guardas: trava advisory por schema ocupada, `--semear`, fila vazia, eventos mortos, posteriores ao corte, adiados e teto de tempo. Contabilizar todas. `app/chamados/management/commands/consumir_eventos_celula.py:19`, `app/chamados/reconciliador.py:1557`, `:1680`.
- Aos minutos divisíveis por cinco, chama também o retrato por fato: lê RetratoFolha, fechamentos e eventos, refaz até 150 candidatos e grava RetratoFolha. Preparar fotos anteriores e fatos novos para medir esse ramo. `app/chamados/management/commands/consumir_eventos_celula.py:40`, `app/folha/management/commands/lavrar_retrato_folha.py:72`.
- `call_command('consumir_eventos_celula')`. Transações próprias por grupo e baixa; `atomic(durable=True)` para pedido de recálculo. Dublês de envio abaixo. `app/chamados/reconciliador.py:1697`, `:1748`.

**lavrar_he_pendente — 3765 s / teto 3600 s.** Tempo do x_3 [nao verificado]. Grade `app/config/crons.py:1713`.

- Lê todas as empresas ativas, pessoas ativas, decisões HE vigentes e competência corrente mais anterior enquanto não exportada. Chama o espelho para cada pessoa-competência. `app/ponto/management/commands/lavrar_he_pendente.py:31`, `app/ponto/services/he_pendente_lavrado.py:125`, `:217`, `:330`.
- Espelho lê batidas apuráveis, células/DNA/atas, vínculos, TipoEscala, FolgaDia, ausências, feriados, convenções, carga semanal, parâmetros, AgendaBloco, DiaPago e fechamento. A janela visual pode começar antes da competência, com batidas nas bordas −1/+1 dia. `app/ponto/services/espelho.py:20`, `:425`, `:1057`, `:1331`, `app/core/regua_cct.py:243`, `:332`, `:531`.
- Grava MetricaSnapshot por empresa-competência. Pode revogar DecisaoHE do sistema e recalcular FechamentoMensal/DiaPago. Revisão dos candidatos seguida da publicação completa; repete se as decisões mudarem. `app/ponto/services/he_pendente_lavrado.py:186`, `:225`, `:238`, `app/ponto/portas/he.py:470`, `:558`.
- Mínimo: escala com horários e células válidas, empresa com janela HE ativa desde antes dos fatos, batidas fora da janela; candidatos com recusa do sistema e ponta atualmente acima do limite. Plantar nos dois lados da virada. `app/ponto/services/espelho.py:451`, `:756`, `app/ponto/services/he_pendente_lavrado.py:98`, `:195`.
- Guardas: empresa inativa, pessoa inativa, anterior exportada, ausência de ponta, falha de espelho. Custo proporcional a pessoas × competências × extensão visual, com releitura nos casos de revogação. `app/ponto/services/he_pendente_lavrado.py:145`, `:195`, `:330`.
- `call_command('lavrar_he_pendente', '--apply')`. Trava de publicação e transações próprias. Processo filho/envio direto [nao verificado]. `app/ponto/services/he_pendente_lavrado.py:225`, `:268`.

**processar_cartorio — 760 s / teto 3600 s.** Tempo do x_3 [nao verificado]. Grade `app/config/crons.py:697`.

- Lê todas as CelulaDia passadas da empresa, sem piso temporal e sem filtro de situação. Por pessoa lê cadastro, vínculos, batidas desde primeira célula−1 até última+2 dias inclusive, adesão histórica, grade, ausências, chamados e perguntas. `app/ponto/management/commands/processar_cartorio.py:51`, `app/ponto/services/cartorio.py:1288`, `:1378`, `:1440`, `:1610`.
- Grava veredito, ata, impressão, julgada_em e insumos da célula; pode emitir/reconciliar chamados, perguntas, justificativas e eventos. Releitura após emissão ou reconciliação. `app/ponto/services/cartorio.py:1130`, `:1176`, `:2209`, `app/ponto/portas/celula.py:1872`, `:2043`.
- Custo maior que uma passada simples: cada dia filtra a lista de batidas da pessoa inteira, podendo crescer como dias × batidas; cresce linearmente em pessoas com histórico fixo. `app/ponto/services/cartorio.py:1610`.
- Mínimo: células passadas **sem carimbo**, vínculo vigente na data, ao menos uma batida apurável na vida, dias encerrados com pares completos e incompletos, sem competência entregue. Evitar isenção, limbo, igualdade de impressão e ausência de grade. `app/ponto/services/cartorio.py:1432`, `:1446`, `:1637`, `:1673`.
- `call_command('processar_cartorio', '--apply', empresa=emp.pk)` para cada empresa operacional. Limite zero, sem `--forcar`. Transação e trava por pessoa. Medir cada empresa e o total da frota. `app/config/crons.py:17`, `:2041`, `app/ponto/management/commands/processar_cartorio.py:25`, `app/ponto/services/cartorio.py:1070`.
- Emissão pode chamar `chamados.push_utils.push_supervisao`, importado dentro do emissor. `app/ponto/management/commands/detectar_ausencias.py:790`.

**lavrar_cxr_do_motor — 1800 s / teto 3600 s.** Tempo do x_3 [nao verificado]. Grade `app/config/crons.py:1940`.

- Lê todas as empresas e pessoas com Batida em cada uma das duas competências, inclusive exportada. Chama o espelho (insumos descritos em HE) e o carregador do dono, que relê batidas, turnos, cadastro e lavra de fase. `app/ponto/services/cxr_na_lista.py:28`, `:62`, `app/ponto/management/commands/e6_oraculo.py:118`.
- Grava uma MetricaSnapshot diária com itens e pares cobertos. Custo por pessoa-competência, dias do espelho e divergências; deduplicação por busca em lista pode ser quadrática nos itens da pessoa. `app/ponto/services/cxr_na_lista.py:99`, `:113`, `:142`.
- Mínimo: batida em ambas as competências para todos, células e escala com divergência real. Replicar o padrão do teste que faz entrada antecipada acima do teto. Sem batida, pessoa excluída; sem divergência, não abre o carregador do dono. `app/ponto/tests/test_cxr_tela_le_o_motor.py:52`, `app/ponto/services/cxr_na_lista.py:68`.
- `call_command('lavrar_cxr_do_motor', '--apply')`. Conferir `cobertos`, `universo=2*N` e erros zero. E/S direta de stdout; processo filho/envio [nao verificado]. `app/ponto/management/commands/lavrar_cxr_do_motor.py:27`, `app/ponto/services/cxr_na_lista.py:125`.

**vigiar_fio_morto — 693 s / teto 3600 s.** Tempo do x_3 [nao verificado]. Grade `app/config/crons.py:1878`.

- Censo: chamados vivos de qualquer idade com célula apontada e veredito acusador; perguntas, decisões, vínculos, batidas, ausências, cadastro e travas do dia pela carga da tarefa. `app/chamados/services/vigia_fio.py:298`, `:366`, `app/chamados/services/tarefa_do_dia.py:556`.
- Alcance: empresas visíveis em rollout, competências corrente e anterior não exportada, FechamentoMensal, exportações, células que retêm folha e respectivos chamados/perguntas. Lê também a lista Cadastro x Realidade. `app/chamados/services/vigia_fio.py:168`, `:526`, `app/folha/fora_da_folha.py:131`, `app/folha/export.py:955`.
- Censos adicionais: PerguntaDisputa/DecisaoPergunta históricas, Pauta, batidas atrasadas, Justificativa, Ausencia, PeriodoAquisitivo, AgendamentoFerias e ToqueMarcacao de ontem. `app/chamados/management/commands/vigiar_fio_morto.py:195`, `:280`, `app/ponto/livro_marcacao.py:63`, `app/ferias/services.py:116`.
- Mínimo: por pessoa, célula acusadora passada com chamado de furo ligado, outra célula retendo folha, código numérico de folha, fechamento existente, competência aberta e perguntas reais. Incluir dias sem pergunta e outros com fio vivo. Molde `app/chamados/tests/test_o261e_f5_alcance.py:42`.
- Guardas: ausência de chamados com célula, nenhuma lâmpada acesa, alcance vazio, empresa invisível/fora do rollout, competência entregue e falta de fechamento. O custo depende do acervo histórico e dos dias retidos; parte das consultas é em lote. `app/chamados/services/vigia_fio.py:362`, `:575`, `:598`.
- Grava carimbo JSON em disco, usando `os.replace`. `call_command('vigiar_fio_morto','--alarme','--alarme-passivo')`. Capturar `SystemExit(2)` como resultado e conferir cobertura. Usar `override_settings(VIGIA_FIO_CARIMBO=...)`, caminho temporário já previsto no CI. `app/chamados/management/commands/vigiar_fio_morto.py:123`, `:320`, `app/config/settings/ci.py:33`.

**Guardas e dublês comuns**

- Chamar os comandos diretamente no banco de teste. O envelope encadeado usa flock, carimbo de execução diária e espera pelos arquivos do gatilho; pode sair sem executar. As raízes da grade são diárias, sem filtro semanal nessas sete entradas. `bin/encadeado.sh:79`, `app/config/crons.py:2033`.
- Dublês nos pontos de envio `chamados.push_utils._enviar_push_usuario` e `chamados.fcm_utils.push_fcm`, mantendo o restante do caminho real. Os emissores importam `push_colaborador`, `push_supervisao` e `push_fcm_colaborador`. `app/chamados/push_utils.py:12`, `:89`, `:114`, `app/chamados/fcm_utils.py:49`, `:108`, `app/chamados/services/disputa_emissao.py:2065`.
- Usar `TransactionTestCase`, dados confirmados antes da medição, um processo por rotina/tamanho. Processos internos adicionais nas sete rotinas [nao verificado]. Molde `app/chamados/tests/test_resolver_lavrado.py:127`.

## 5. Proporções

Todos os números abaixo são divisões das contagens fornecidas por **566 ativos**. A distribuição efetiva das linhas entre ativos e demais pessoas é [nao verificado].

| Grandeza | Linhas/ativo |
|---|---:|
| Chamados na fila | 11,083 |
| Pessoas com fila | 99,29% |
| Perguntas vivas / totais / 30 dias | 43,141 / 132,371 / 29,659 |
| Chamados totais / 30 dias | 85,283 / 12,216 |
| Disputas / decisões / followups em 30 dias | 14,677 / 33,753 / 36,496 |
| Eventos criados em 24h / pior hora | 7,943 / 1,019 |
| Eventos processados em 24h / pior hora | 7,892 / 1,002 |
| Eventos recalculados em 24h / pior hora | 0,0088 / 0,0035 |
| Batidas / células em 30 dias | 46,306 / 52,117 |
| Turnos / DiaPago / fechamentos em 30 dias | 14,823 / 63,512 / 1,300 |
| EscalaColaborador / HistoricoVinculo | 3,011 / 5,860 |
| Postos / empresas | 0,417 / 0,0124 |
| Ausências / justificativas / decisões HE em 30 dias | 0,965 / 1,489 / 7,380 |

Fila por módulo, linhas por ativo, calculadas do dado raspado [nao verificado]:

- batida_ausente 8,205; turno_aberto 0,852; disputa_supervisao 0,629; gps_fora_geofence 0,433; chamados 0,417.
- sem_previsao_escala 0,145; ausencia_colab 0,117; turno_aberto_24h 0,095; disputa_supervisao_manual 0,076; par_relampago 0,046.
- colaborador_em_ferias 0,0124; geofence e cluster_batida_espuria 0,0106 cada; desligamento_revisao 0,0088; ping_geo_fora e justificativa_colab 0,0071 cada.
- agenda_dia e justificativa 0,0035 cada; beneficio, acesso_bloqueado e regularizacao_externa 0,0018 cada.

A 5.000 ativos, alvos de 55.415 chamados na fila, 215.707 perguntas vivas, 231.528 batidas/mês e 5.097 eventos na rajada de uma hora. A quantidade pendente simultânea em produção é [nao verificado]. Manter sete empresas cadastradas e três em operação reproduz a cardinalidade da grade. `app/config/crons.py:17`.

## 6. Plantio

- Ajudante existente `povoar(ec, faixa, horas)` usa `bulk_create` de células com `montar_dna` e batidas. Ampliar para lotes de pessoas, aproveitando a mesma montagem. `app/chamados/tests/test_escala_botao_admin.py:14`.
- DNA por dia com geradora vigente, marcos, pausas e lâmpadas pela autoridade da escala. O gerador da casa já carrega células em lotes de 500, mas cria individualmente. `app/ponto/management/commands/gerar_celulas.py:73`, `app/ponto/portas/celula.py:1641`.
- `bulk_create` deixa de disparar signals, inclusive materialização de turno e julgamento da célula. Completar com `recompute_turnos`, lavras necessárias e `recalcular_fechamento_mes` antes da medição. Semear explicitamente eventos e preservar células sem carimbo para o cartório. `app/ponto/signals.py:1`, `:168`, `app/ponto/nucleo.py:40`, `app/ponto/services/fechamento.py:654`.
- Preparar 30 dias por ativo, atravessando virada de competência, com histórico adicional somente se declarado no cenário. A proporção de células dos anexos excede essa capacidade mensal. `app/escala/models.py:2137`.

## 7–8. Memória e consultas

- Programa: `resource.getrusage(resource.RUSAGE_SELF).ru_maxrss` antes/depois, KiB em Linux [nao verificado]. Usar processo fresco depois do plantio para atribuir o pico à rotina.
- O banco local de teste nasce com `POSTGRES_USER` igual ao usuário padrão do CI. A pista usa `pista_db` e `env_pista`. Privilégio efetivo de superusuário na pista, imagem e funcionamento de `pg_read_file('/sys/fs/cgroup/memory.peak')` [nao verificado]. `bin/db_teste.sh:23`, `:55`, `app/config/settings/ci.py:10`, `bin/pista_roda.sh:54`, `:84`.
- Segunda opção: medir externamente o cgroup do `pista_db`, amostrando `memory.current` durante a rodada, ou `docker stats`, registrando pico, base e concorrência. Disponibilidade na pista [nao verificado].
- `CaptureQueriesContext` usa o deque do Django, cujo limite habitual é 9.000 consultas [nao verificado na dependência instalada]. A versão fixada na cópia é Django 5.2.14. `app/requirements.txt:13`.
- Contador sem teto: `connection.execute_wrapper` com inteiro incrementado a cada chamada e retorno de `execute(sql, params, many, context)`. A casa possui esse molde em `app/chamados/tests/e4b_c4_medir_queries.py:49` e `app/escala/management/commands/hub_smoke.py:109`.

## 9. Desenho de um arquivo, até 200 linhas

Proposta `app/chamados/tests/test_projecoes_escala.py` [nao verificado, arquivo a criar pelo construtor]. Orçamento estimado de 195 linhas, usando `TransactionTestCase` e métodos `ensaio_` explicitamente chamados, como `app/chamados/tests/test_resolver_lavrado.py:873`.

| Método | Responsabilidade | Linhas estimadas |
|---|---|---:|
| `plantar_cadastro(n)` | Empresas, postos, usuários, pessoas e vínculos inventados | 25 |
| `plantar_mes()` | DNA, células e batidas em lotes, materializar turnos e pagamentos | 35 |
| `plantar_fila()` | Distribuir módulos por maiores restos, perguntas, eventos e estados | 35 |
| `preparar(rotina)` | Estado específico, competências, retrato anterior, carimbos | 20 |
| `medir(rotina)` | Relógio monotônico real, consultas sem teto, RSS, envio simulado, saídas, teto 3600 s | 30 |
| `test_cenario_e_cobertura` | Cenário pequeno, conferir proporções e percursos abaixo | 30 |
| `ensaio_600`, `ensaio_1800`, `ensaio_5000` | Um label e rotina por pedido de pista | 20 |

O teste pequeno deve conferir IDs efetivamente percorridos por spies com `wraps` e pelos efeitos gravados: fila e badge, total situacional N, união de pessoas dos eventos baixados, espelhos HE, células julgadas, CXR `cobertos`, dias com lâmpada acesa e alcance. Conferir falhas e guardas antes de aceitar os tempos. Referências das testemunhas: `app/core/management/commands/lavrar_placar_situacional.py:87`, `app/chamados/reconciliador.py:1697`, `app/ponto/services/he_pendente_lavrado.py:156`, `app/ponto/services/cartorio.py:2209`, `app/ponto/services/cxr_na_lista.py:125`, `app/chamados/services/vigia_fio.py:366`.

Cada pedido pela pista com `--parallel 1`, label explícito, banco próprio e plantio fora do cronômetro. Medir consumidor até drenar, anotando cada rodada, pendentes e mortos. Usar relógio de prazo real mesmo com data congelada. `bin/pista_roda.sh:82`, `app/chamados/reconciliador.py:1737`, `app/chamados/tests/test_resolver_lavrado.py:890`.

Pelo x_3, os candidatos imediatos à quebra são HE e consumidor, com badge a 2 segundos do intervalo. A faixa de pessoas em que quebram continua [nao verificado] até a execução dos ensaios.

## 02/01 11:50 · sessao 6c1bf0f002cc · SOMBRA-MEMORIA-COMPARTILHADA · verificador · origem=Code

RESUMO: vermelho | divergencias 6 | proximo: corrigir e repetir o ensaio | onde: x_3_troca.txt:44-492

**LAÇO: mesma classe? SIM.** As três rodadas repetem problemas de recuperação do banco e medição da indisponibilidade. x_10_conferencia_anterior.md:6-12,32-36,57-61.

**DECIDIDO PELA LEI — PARADA 3: redesenhar somente a vigia**, mantendo uma única pergunta ao banco e um prazo comum, inclusive durante as demais conferências. Impacto declarado de 0 colabs e 0 minutos de folha. CLAUDE.md:222-235,263-279; x_1_aval.txt:11.

**Divergências que seguram hoje**

1. **(a)** Os impedimentos são conferidos antes do ato, sem exclusão mútua com apply direto de folha ou deploy. Um comando pode começar nesse intervalo. x_3_troca.txt:93-128,328-339; x_6_lancador.txt:18-20. [nao verificado]
2. **(c)** A volta também pode deixar a rede desligada. O próprio ensaio terminou com `errado: ['redes']`. x_3_troca.txt:351-378; x_5_ensaio.txt:78-88.
3. **(d)** Com a porta aberta e a consulta muda, `segura` começa os 120 segundos na próxima chamada. As conferências intermediárias podem consumir dezenas de segundos antes disso. x_3_troca.txt:397-399,455-463.
4. **(d)** A última pergunta de `encerra_sonda` continua sendo pela porta. Uma consulta que cale nesse instante pode passar. Depois, `quedas` ainda pode esperar 15 minutos com a sonda desligada. x_3_troca.txt:184-186,416-428,487-491.
5. **(e)** Uma indisponibilidade SQL entre duas chamadas de `segura` pode ficar inteiramente fora da contagem. O AVISO pode omitir segundos e rotinas caídas. x_3_troca.txt:196-203,287-290,381-399.
6. **(c/d/e)** `caiu` pode manter os 512 MB somente porque o banco responde, mesmo antes da reconexão da rede e das demais conferências obrigatórias. Também concede cinco segundos adicionais após o prazo vencido. x_3_troca.txt:44-55,443-450.

**Demais pontos**

- (b) As duas cópias integrais, conferências, horas e tamanhos estão contemplados. x_3_troca.txt:131-148.
- Nenhum comando explícito apaga volume, baixa versão ou recria outro serviço. A janela inicial e a marca exclusiva impedem repetir o ato pelo roteiro. x_3_troca.txt:168-171,316-343; x_4_alvo.txt:24-26.
- A consulta da próxima batida e a execução do vigia pela porta dos crons estão contempladas. x_4_alvo.txt:56-58; x_3_troca.txt:473-486; bin/cron_run.sh:22-25.

**Observações**

- Às 11:44 ainda havia três impedimentos, inclusive `reavaliar_ausencias_feriado`. x_5_ensaio.txt:96-98.
- Ensaio efetivo a 256 MB com vigia completo, reserva às 20:30 e publicação do AVISO no RELATO [nao verificado].
- Anexos examinados pelo dado raspado fornecido. Os arquivos `x_*` não estavam disponíveis na raiz da cópia.

**A revisão vermelha impede a largada.** x_6_lancador.txt:8-9.

## 02/01 11:48 · sessao 451c2f18db8d · O280 · leitura · origem=Code

RESUMO: achado 5 | proximo: levar a tabela ao Ronald | onde: app/ponto/calculador/noturno.py:117

**O280 — leitura do motor novo.** Recomendo a correção da raiz antes da troca do motor. Os cinco achados abaixo incluem os três trazidos nos anexos, com uma divergência na reprodução aritmética do terceiro, e dois vizinhos da mesma família. `he_diaria.py:170-180`, `noturno.py:99-120`, `ajustes_semanais.py:118-161`, `fechamento.py:59-67`.

## 1. Tabela de quem conta cada minuto

Referências abreviadas, válidas para todas as células.

| Referência | Arquivo |
|---|---|
| H, N, S, F | `app/ponto/calculador/he_diaria.py`, `noturno.py`, `ajustes_semanais.py`, `fechamento.py` |
| I, J, P | `app/ponto/calculador/intrajornada.py`, `pausa_janela.py`, `pontualidade.py` |
| L, C, A | `app/docs/LEIS.md`, `CORTES.md`, `PROMPTS.md` |

**Leis aplicáveis**

- **L1** — L-097, entrada, saída, autorização, recusa e espera. `L:117`.
- **L2** — L-093 e L-084, teto da pontualidade sobre todo o trabalho real. `L:113,118`, `C:4993`.
- **L3** — CLT art. 71 §4, L-031, L-131 e proibição de duplicidade HE/intrajornada. `L:79-81,154`, `A:215-216`.
- **L4** — CLT art. 58 §1, tolerância de 5 por marcação e 10 por dia, salvo cadastro convencional. `C:4640`.
- **L5** — L-086, L-097, dobra pelo ciclo, recusa administrativa prevalece e folga tem rubrica própria. `L:117,120`, `A:299,3143,3251`.
- **L6** — Extra declarada pela escala já está autorizada. `A:1103`.
- **L7** — Excedente semanal em minutos legais, últimos trechos elegíveis, sem repetir pagamento diário. CLT art. 73 §1 e Portaria 2.041. `C:4997-5003`.
- **L8** — Portaria 2.041 art. 11 §§4 e 7, Súmula 172, descanso do horista pelas horas normais e reflexo pelas extras decididas. `C:3883,4989,4999`.
- **L9** — CLT art. 73, Súmula 60 II, L-035, CCT PR000251 cl. 10 e 38. `L:85,978,998`, `C:4991`.

**Como ler as células.** A sequência de dez posições é:

`trabalhado / noturno / HE dia / espera / espera noturna / abate atraso / HE semana / reflexo / base horista / indenização`

`+` sim, `–` não, `?` falta lei, `p` espera decisão, `c` consulta indisponível, `a` abate somente pelo teto da L-093, `s` participa se houver excedente semanal elegível, `h` entra enquanto hora normal. `D` significa HE50 na CLT e degrau 120/50–100 na CCT. `C` significa CERTO por leitura, `E` ERRADO, `L` FALTA LEI. `=` significa que o motor acompanha a regra da célula.

### Minutos diurnos

| Tipo e referências da regra/motor | Autorizado | Recusado | Sem decisão | Decisão indisponível |
|---|---|---|---|---|
| **1. Entrada antecipada**, turno sem cruzar meia-noite. L1,L2,L8. J:110-130, H:132-155 | `+ – D – – a – + – –` C= | `– – – – – a – – – –` C= | `– – – p – a – p – –` C=¹ | `– – – c – a – c – –` C=¹ |
| **1b. Entrada em turno que cruza meia-noite**. Mesmas fontes | `+ – D – – a – + – –` C= | `+ – – – – a – – h –` C= | `+ – – p – a – p – –` C= | `+ – – c – a – c – –` C= |
| **2. Saída tardia, sem atraso**. L1,L7,L8. H:143-180, N:107-120 | `+ – D – – – – + – –` C= | `+ – – – – – – – h –` C= | `+ – – p – – – p – –` C=¹ | `+ – – c – – – c – –` C=¹ |
| **3. Saída 60 após o marco, atraso 40**. L1,L2,L8. H:143-180, N:117, S:118-161 | `+ – D20 – – a s40 +20 h40 –` C= | `+ – – – – a – – h60 –` C= | `+ – – p20 – a – p20 h40 –` **E1**, motor exclui 60 da base | `+ – – c20 – a – c20 h40 –` **E1**, mesma exclusão |
| **4. Pausa indenizada, sem ponta**. L3,L8. I:25-59,96-99, H:143,171, S:35-39 | `+ – – – – a – – ? +` L² | Igual L² | Igual L² | Igual se piso conhecido. Se depender da decisão, indenização indeterminada. C |
| **5. Pausa indenizada junto com ponta**. L1,L3,L7. H:170-180, N:100-117, S:35-39 | Pausa = 4, ponta = 2. C quanto à separação em valores | Pausa = 4, ponta = 2 recusada. **E2**, semana perde minutos adicionais | Pausa = 4, ponta = 2 à espera. **E2/E3**, retenção e atribuição erradas | Igual à anterior, estado consulta. **E2/E3**, se quantidade conhecida |
| **6. Tolerância válida no dia**. L1,L4. P:181-185, H:149-150, N:108-116 | `+ – – – – – – – h –` C= | Igual, entrada excluída segue 1. C | Igual, entrada excluída segue 1. C | Igual, entrada excluída segue 1. C |
| **7. Folga comum trabalhada**. L5,L7,L8. H:98-119, F:68-73, S:118-124 | `+ – FT – – – – ? ? –` L³ | `+ – – – – – – – h –` C= | `+ – – pFT – – – – ? –` L³ | `+ – – cFT – – – – ? –` L³ |
| **8. Feriado com dobra devida**. L3,L5,L8. H:98-119 | `+ – 100F – – – – – ? –` L² | `+ – – – – – – – h –` C= | Igual ao autorizado, escala certa. L² | `+ – – c100F – – – – ? –` L² |
| **9. Extra declarada, efetivamente trabalhada**. L6,L8. J:75, H:129-169 | `+ – D – – a – + – –` C= | Igual C= | Igual C= | Igual C=, ressalvada pausa dependente da consulta |
| **10. Excedente somente semanal**. L7,L8. S:96-114,145-161 | `+ – – – – – s + – –` C CLT; L⁴ CCT | `+ – – – – – – – ? –` L⁵ | `+ – – p – – s p – –` C CLT; L⁴ CCT | Igual, `c` no lugar de `p`. C CLT; L⁴ CCT |

¹ Há perda de fração à espera na composição mensal, detalhada no achado E5. `F:66-67`.

² A indenização é devida independentemente da autorização da HE quando o piso é conhecido. A inclusão do minuto indenizado ou da dobra na base normal do horista merece a pergunta D2. O motor conserva esses minutos no trabalhado bruto e usa a fórmula de `S:161`.

³ FT é folga trabalhada, rubrica própria. Na lavratura existe trabalho efetivo, mas o mês o desloca para FT quando autorizado ou pendente. O intermitente tem retorno de trabalho comum. `H:96-97`, `F:68-73`, `test_o280_fechamento.py:150-156`.

### 11. Os mesmos minutos quando noturnos

As demais oito posições das células anteriores permanecem válidas. A tabela abaixo explicita `noturno / espera noturna`, inclusive para prorrogação. L9, `N:16-38,73-77`.

| Tipo | Autorizado | Recusado | Sem decisão | Decisão indisponível |
|---|---|---|---|---|
| 11.1 Entrada de turno que não cruza | `+ / –` C | `– / –` C | `– / p` **E4**, pode responder sem número | `– / c` **E4** |
| 11.1b Entrada de turno que cruza | `+ / –` C | `+ / –` C | `+ / p` C | `+ / c` C |
| 11.2 Saída tardia | `+ / –` C | `+ / –` C | `+ / p` C¹ | `+ / c` C¹ |
| 11.3 Saída com atraso | `+ / –` C | `+ / –` C | `+ / p20` C na parcela noturna, **E1** no descanso | `+ / c20` idem |
| 11.4 Pausa indenizada trabalhada | `+ / –` C | `+ / –` C | `+ / –` C | `+ / –` C |
| 11.5 Pausa indenizada com ponta | `+ / –` C | `+ / –` C no noturno; **E2** na semana | `+ / p` **E3**, atribuição pode trocar dia por noite | `+ / c` **E3** |
| 11.6 Tolerância | `+ / –` C | Conforme entrada/saída, C | Igual C | Igual C |
| 11.7 Folga trabalhada | `+ / –` C | `+ / –` C | `+ / ?` L³ | `+ / ?` L³ |
| 11.8 Feriado com dobra | `+ / –` C | `+ / –` C | `+ / –` C | `+ / c100F` C |
| 11.9 Extra declarada | `+ / –` C | `+ / –` C | `+ / –` C | `+ / –` C |
| 11.10 Excedente semanal | `+ / –` C | `+ / –` C | `+ / p` C CLT; L⁴ CCT | `+ / c` C CLT; L⁴ CCT |

- **CLT comum após 05h**, havendo trabalho entre 00h e 05h, mantém as duas posições noturnas. CLT 12x36 e CCT sem prorrogação zeram ambas após 05h. `L:85`, `C:4991`, `N:16-27`.
- O trabalho noturno usa hora reduzida de 52min30s, salvo afastamento pela régua. As cotas diárias conservam sua unidade, as semanais usam minutos legais. `H:137-141`, `N:76-77`, `S:27-40`. PR000573 tem hora de 60 minutos expressa, mas o motor semanal declara dúvida por cadastro insuficiente. `L:1024`, `C:4997`, `S:67-69`.

## A. Células ERRADO

**E1 — 3 e 11.3, sem decisão ou consulta indisponível. Mesmo minuto confundido entre retenção semanal e espera efetiva.**

- Grade 08–17, pausa 12–13. Batidas 08:00/12:00/13:40/18:00. Quatro dias de 480. Trabalho semanal 2.420, espera 20. Regra do descanso `(2420−20)/6 = 400`. Motor desconta 60 e responde **393,33**. Medida x_5. `N:117`, `S:118-124,161`, `C:4989`.
- À noite, o mesmo defeito dá **403,809524** contra **411,428571**, conforme x_2 e x_5. Os 40 minutos indevidamente descontados valem 45,714286 legais. `S:27-28,123,161`.
- A correção das duas linhas do noturno à espera está presente na cópia. O teste exige 20 de espera, todos noturnos. `H:176-177`, `test_v3_ajustes_semanais.py:158-161`. Execução independente [nao verificado]. [nao verificado]

**E2 — 5, pausa indenizada com ponta recusada. Mesma raiz.**

- CCT sem prorrogação. Grade 00:30–05:00, pausa 02:00–02:15, batidas 00:00/06:00. Quatro outros dias de 570, carga 2.520.
- Regra: `330+270/7+2280−2520−60 = 68,571429` de extra semanal. Motor: **51,428571**, pois os 15 minutos de indenização são retirados da ponta e a retenção busca mais 15 noturnos dentro da grade. `H:26-34,170-174`, `S:31-40,96-114`. Caso x_3/x_4, conta manual.

**E3 — 5 e 11.5, pausa indenizada com ponta sem decisão. Mesma raiz.**

- x_3 informa 45 à espera, parte noturna indeterminada, com resposta proposta de zero noturno. Há uma divergência no caso escrito. Com o cadastro e as batidas de E2, a expressão da cópia produz `270−255−15+90 = 90` à espera. E, se a espera for efetivamente 45 com a retenção descrita em x_4, o recorte atual seleciona os 45 posteriores às 05:15 e responde zero noturno. `H:129-155,170-180`. A reprodução exata de 45/indeterminado [nao verificado].
- O defeito permanece demonstrável pelo vizinho já presente nos testes. CCT sem prorrogação, grade 22–05, pausa 02–03, batidas 22:00/06:00. Espera 60, todos posteriores às 05h pela regra. O motor desloca a indenização para 05–06 e retém 04–05, atribuindo **60 noturnos à espera**. `H:26-34,170-177`, `test_v3_ajustes_semanais.py:121-125`. Conta manual [nao verificado] por execução. [nao verificado]

**E4 — 11.1, entrada excluída do trabalhado desaparece da localização da espera. Mesma raiz.**

- CCT sem prorrogação, grade 05–14, pausa 09–10. Batidas 04:00/09:00/10:00/14:00, sem decisão. Pela L-097, 480 trabalhados e 60 à espera, estes inteiramente na faixa noturna se autorizados. O motor conserva os 60 à espera, mas perde o trecho físico e responde parcela noturna indeterminada. `J:121-130`, `H:145-155,173-178`. Conta manual [nao verificado] por execução.

**E5 — Espera fracionária na passagem do degrau de 120 minutos. Mesma família, falha adicional no leitor mensal.**

- CCT, grade 08–17 com uma hora de pausa, saída 19:00:00,500 sem decisão. Regra: espera de 120 minutos a 50% e 0,5 segundo a 100%. O dia conserva ambos. O fechamento descarta a segunda quantidade pelo limiar de um segundo e deixa 120 minutos publicados à espera. L-110 exige que as partes somem o total. `L:138`, `C:4995`, `H:175-180`, `F:66-67`, `P:73`. Conta manual [nao verificado] por execução. [nao verificado]

### Os 403,33 e 410 da recusa

**Corretos no cenário fornecido**, com semana abaixo do limite e descanso conservado. A saída recusada continua trabalhada pela L-097, embora não seja HE.

- Com atraso de 40 e saída 60 depois, `2420/6 = 403,33`.
- Sem atraso e saída 60 depois, `2460/6 = 410`.

O teste existente também fixa o equivalente noturno, incluindo hora recusada na base normal do horista. `L:117`, `C:4989`, `S:118-124,161`, `test_v3_ajustes_semanais.py:277-281`. A situação acima da carga semanal é a pergunta D5. [nao verificado]

## B. A raiz

Hoje o motor constrói representações diferentes do mesmo tempo:

- `HE.cotas`, `HE.retidos` e `HE.esperas`. `H:12-15,170-180`.
- `TrabalhoSemana.trechos`, `indenizados` e `tolerados`, mais `Noturno.pendentes`. `N:10-14,100-120`.
- A semana volta a cruzar trabalho, cotas, indenizados e retidos. O descanso usa outra união. `S:31-40,118-124`.
- O mês ainda aplica um filtro próprio às quantidades à espera. `F:59-67`.

**Um conjunto único de trechos fecha a raiz dos cinco achados**, desde que cada trecho guarde jornada, início, fim, unidade, trabalho efetivo, condição noturna, origem, decisão, rubrica e elegibilidade semanal. Retenção semanal e espera líquida precisam ser atributos distintos. A seleção deve acontecer uma vez, preservando inclusive a entrada excluída do trabalhado. Proposta [nao verificado], fundamentada em `H:12-15,170-180`, `N:107-120`, `S:31-40`.

As perguntas de lei continuam necessárias. A representação única permitirá aplicar as respostas sem repetir a classificação.

## C. Duas opções para o Ronald

| Opção | Tamanho estimado | Risco |
|---|---|---|
| **1. Corrigir a raiz — recomendada** | 180–280 linhas de produto, 220–340 de teste. Quatro arquivos principais H/N/S/F e quatro arquivos de teste. | Maior durante a construção. Menor risco de recorrência, porque todos os leitores recebem os mesmos trechos. | [nao verificado]
| **2. Remendar as células erradas** | 25–45 linhas de produto, 70–120 de teste, nos mesmos quatro arquivos de produto. | Menor alteração imediata. Maior risco de outra divergência entre o dia, semana, descanso e mês. | [nao verificado]

Estimativas [nao verificado]. A raiz elimina a construção independente de `retidos`, `pendentes` e a segunda escolha dos trechos indenizados. `Cotas` e os totais tornam-se projeções do conjunto único. `H:170-180`, `N:100-120`, `S:31-40`.

A prova precisa cobrir as quatro decisões, as partes diurnas e noturnas, as duas unidades de tempo e a conservação das somas. L-095, L-110. `L:115,138`.

## D. Perguntas de lei

- **D1 —** No turno partido convencional, o excedente legal dentro da grade pode nascer como HE sem decisão administrativa? `H:137-144` permite. L-097 e `C:5003` exigem decisão, mas não explicitam essa particularidade da hora reduzida.
- **D2 —** Minuto trabalhado e indenizado pela pausa, ou pago na dobra do feriado, compõe as horas normais do descanso do horista? L-031 e `C:4989,4999` resolvem indenização e fórmula, mas não essa classificação.
- **D3 —** Folga trabalhada comum integra o reflexo das extras no descanso? E precisa publicar sua parcela noturna à espera separadamente? `A:299` garante adicional noturno, enquanto `C:3883,4989` exclui expressamente a dobra do feriado. Falta resposta expressa para FT.
- **D4 —** Qual adicional rege o excedente exclusivamente semanal na CCT? `C:4995-5003` fixa o degrau diário e a unidade semanal, mas não a classe semanal convencional.
- **D5 —** Minuto recusado e trabalhado que ultrapassa também a carga semanal entra na base do horista? A L-097 mantém o trabalho, e `C:4989` fala em horas normais. Falta resolver essa fronteira. `S:161` atualmente desconta o excedente bruto.

**Limites da leitura:** ocorrência e impacto em produção [nao verificado]. Hash Git [nao verificado], pois a cópia não contém `.git`. Nenhum arquivo alterado, nenhum teste executado. Pelo item 2 de x_1, a peça deve permanecer guardada até a decisão do Ronald. [nao verificado]

_3601 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
