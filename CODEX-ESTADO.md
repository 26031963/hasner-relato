# CODEX-ESTADO

> Ultima resposta processada: **02/12/2026 23:56** · publicado em **02/12/2026 23:59** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 02/12 23:56 · sessao 2e65550a3e5e · RAMO2-HERANCA-VAO · construtor · origem=Code

**RAMO2-HERANCA-VAO c20** — Diff na cópia, sobre `3b1896fa8`. Troquei os dois selos AST por testes de comportamento da L-085. O brief veda `git commit` e a sessão fica com a gravação. [teste:15](/home/ronald/wt-codex-ramo2-heranca-vao-000938/app/ponto/tests/test_noturno_v8_ft_no_dia_da_lavra.py:15) · [L-085](/home/ronald/wt-codex-ramo2-heranca-vao-000938/app/docs/LEIS.md:117) · [CLAUDE.md:387](/home/ronald/wt-codex-ramo2-heranca-vao-000938/CLAUDE.md:387)

| Item | Sítio | RED | Mutante | rc |
|---|---|---|---|---|
| 1. Escala certa | [teste:37](/home/ronald/wt-codex-ramo2-heranca-vao-000938/app/ponto/tests/test_noturno_v8_ft_no_dia_da_lavra.py:37) | A certeza vale só na véspera. O mutante joga a FT em comum e falha na classificação. [assert:43](/home/ronald/wt-codex-ramo2-heranca-vao-000938/app/ponto/tests/test_noturno_v8_ft_no_dia_da_lavra.py:43) | M1 | c19 `0`, M1 `1` | [nao verificado]
| 2. Feriado vira folga | [teste:46](/home/ronald/wt-codex-ramo2-heranca-vao-000938/app/ponto/tests/test_noturno_v8_ft_no_dia_da_lavra.py:46) | Só a data civil é feriado. O mutante promove a FT a feriado e falha na classificação. [assert:52](/home/ronald/wt-codex-ramo2-heranca-vao-000938/app/ponto/tests/test_noturno_v8_ft_no_dia_da_lavra.py:52) | M1 | c19 `0`, M1 `1` | [nao verificado]

**M1** troca em memória `resultado.dia_da_jornada[id(p)]` por `p.entrada.date()`. Na execução isolada, com substitutos apenas para os imports de Django usados pelos dois casos, a c19 passou `2/2` e o mutante produziu `2` falhas de asserção, zero erros. [regras.py:406](/home/ronald/wt-codex-ramo2-heranca-vao-000938/app/ponto/calculador/regras.py:406) [nao verificado]

**FILA** — A tentativa dos três módulos retornou `rc 1` por falta de `django.conf` e `django.core`. Rodada completa [nao verificado]. Ficam a certificação pelo Code, a verificação pelo opus e o `!` do Ronald para o campo de `ResultadoMes`. [motor_calculo_v2.py:14](/home/ronald/wt-codex-ramo2-heranca-vao-000938/app/ponto/motor_calculo_v2.py:14) · [comando:28](/home/ronald/wt-codex-ramo2-heranca-vao-000938/app/ponto/management/commands/aplicar_09_he_intra.py:28) · [CLAUDE.md:387](/home/ronald/wt-codex-ramo2-heranca-vao-000938/CLAUDE.md:387) · [ResultadoMes:269](/home/ronald/wt-codex-ramo2-heranca-vao-000938/app/ponto/motor_calculo_v2.py:269)

## 02/12 23:54 · sessao 9e0601f9a534 · RITO-DOIS-NIVEIS · leitura · origem=Code

Triagem da cópia `ba5074c67`. As provas executáveis usaram as funções da cópia com entradas sintéticas e dependências de banco substituídas em memória. `git log -S/-L` falhou porque a cópia veio sem `.git`. Os hashes de cura abaixo vêm do `RELATO.md`. Ancestralidade Git e incidência em produção [nao verificado].

| Rodada | # | Existe no HEAD da cópia? | Obra dona | Balde | Dinheiro | Prova |
|---:|---:|---|---|---|---|---|
| 3 | 6 | Não na 09. Cura `6a5519ebd`. | `FERIADO-SEM-LIMITE-DO-SUPRIMIDO` | já curado | Sim, TXT | A montagem real em memória, com 12x36 sem cláusula de dobra, emitiu `0201=200` na 09 guardada e `0201=200`, `0200=2000` na 11 aberta. A 09 volta ao histórico também no export. A guarda sintética de competência ≥11 tem fila própria. `app/folha/export.py:388–397,822–843,1138–1143` · `app/ponto/services/fechamento.py:37–43,611` · `app/ponto/calculador/regras.py:401–405` · `app/docs/RELATO.md:16302,16420,17067` · `app/docs/BACKLOG.md:1954,2052`. |
| 3 | 8 | Sim | `FERIADO-12X36-PASSADA-POR-DIA` | bug | Sim, HE100 e portão do TXT | No FD6, `calcular_mes` devolveu 120 min de HE100 e a função que o vigia usa para o teto devolveu 100 min sobre os mesmos períodos. A divergência entra nas falhas da porta. `app/ponto/tests/test_o280_bateria_da_lei.py:6238–6262` · `app/ponto/motor_calculo_v2.py:753–794,3012–3019` · `app/folha/porta_export.py:573–580,702–710` · `app/docs/BACKLOG.md:2738`. |
| 2 | 1 | Sim | `FERIADO-L097-MOTOR` | bug | Sim, HE100 | Com recusa automática **vigente**, o motor devolveu 0 min de HE100 no caso elegível que dava 240 min sem decisão. O corte posterior explicita manter o bloqueio da recusa **revogada por envelhecimento**. `app/ponto/motor_calculo_v2.py:1575–1584,1645–1654` · `app/docs/PROMPTS.md:3176` · `app/docs/RELATO.md:175,181` · `app/docs/BACKLOG.md:2232`. |
| 2 | 2 | Sim | `O214` | bug | Sim, HE100 | A porta aceitou 240 min, gravou `nao` do sistema em memória e fez zero chamadas de recálculo. A apuração seguinte caiu de 240 para 0 min de HE100. `app/ponto/portas/he.py:316–319,388–391,514–519` · `app/ponto/services/fechamento.py:1076–1089` · `app/docs/BACKLOG.md:1313`. |
| 2 | 6 | Sim, a interrupção. O atomic por empresa foi removido na c11 `b6a1f1f8f`. | `FERIADO-L097-FILA-OPUS-FINAL` | bug | Sim, portão do TXT se ligado | A exceção da revogação ainda escapa e impede a revisão das empresas seguintes. No ensaio, a segunda empresa ficou com a recusa vigente e o portão deixou o dia passar. `app/ponto/services/he_pendente_lavrado.py:162–165,184–212,222–233` · `app/ponto/management/commands/lavrar_he_pendente.py:34–45` · `app/folha/porta_export.py:205–242,695–706` · `app/docs/RELATO.md:17320,16472` · `app/docs/BACKLOG.md:2532`. |
| 8 | 5 | Sim | `E4C-F8-FILA-POS-POUSO` | bug | Sim, pode chegar à apuração pelo `--apply`. Delta de valor [nao verificado]. | `fila_flip_recusas` incluiu uma batida com validação posterior a `agora`. O comando pode aplicar a troca de tipo e recompor turnos. `app/ponto/services/flip_auto.py:126–140,248–265,282–310` · `app/chamados/models.py:3734–3766` · `app/ponto/management/commands/flip_automatico.py:33–52,63–70` · `app/ponto/services/flip_batida.py:37–55` · `app/docs/BACKLOG.md:2327`. |
| 3 | 1 | Sim, no comando genérico | `H12H06-B-PAUTA-08` | doc | Não, saída da Pauta | `_medir` real, na 09 entregue, devolveu PAGO=2 h, DEVIDO=2 h e `sem_movimento`. O aval B reserva a Pauta da 09 guardada à REGEN e manda a leitura comum devolver o gravado. A ajuda do comando ainda descreve DEVIDO como a conta de hoje para a exportada. `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:1–13,130–141,220–227` · `app/ponto/services/fechamento.py:659–676` · `app/docs/PROMPTS.md:3272` · `app/docs/BACKLOG.md:2019`. |
| 3 | 2 | Sim, no DIFF genérico | `O99` | doc | Não, saída do DIFF | `medir` e `somar` reais devolveram `2/2/2` e zero deltas na 09 guardada, mesmo após mudar a entrada sintética. O aval B reserva esse DIFF à REGEN. O contrato no módulo segue descrevendo HOJE e NOVO como duas apurações do motor. `app/ponto/services/diff_frota.py:1–22,84–98,101–126` · `app/docs/PROMPTS.md:3272` · `app/docs/RELATO-ARQUIVO.md:1804,1876–1883` · `app/docs/BACKLOG.md:1395`. |
| 3 | 3 | Não. Cura `6a5519ebd`. | `BUG-HE-INTRA-DOBRADA` | já curado | Não, contador | O contador sobe somente quando `restaurar_fechamento` devolve campos escritos. O comando mostra o motivo da recusa. `app/ponto/management/commands/aplicar_09_he_intra.py:147–154,192` · `app/docs/RELATO.md:16302` · `app/docs/BACKLOG.md:1256,1953`. |
| 3 | 4 | Sim, veto vigente e ajuda antiga | `O68` | doc | Não | `--reverter` real devolveu `REVERTIDOS 0` e mostrou 1 campo ainda divergente, de 2 h no snapshot para 3 h no gravado sintético. A ajuda promete restaurar os 26 campos. O aval veda restauração na 09. `app/ponto/management/commands/desvio_o68b.py:38–49,192–215` · `app/docs/RELATO.md:16243` · `app/docs/BACKLOG.md:1499`. |
| 3 | 5 | Sim, os dois critérios | `COMPETENCIA-PAGA-UM-JUIZ` | falso | Não | Com linha de guarda e K6 aberto, a consulta real da guarda devolveu `[]`, enquanto a restauração devolveu `([], 'linha_da_guarda')`. Os dois cortes autorizam o recálculo com K6 aberto e vedam a restauração na 09. `app/ponto/services/fechamento.py:640–655,1494–1508,1688–1700` · `app/docs/RELATO.md:216,16243` · `app/docs/BACKLOG.md:2377`. |
| 3 | 9 | Omissão histórica. Mensagem Git [nao verificado]. | `FERIADO-SEM-LIMITE-DO-SUPRIMIDO` | doc | Não | O censo da c11n citado no anexo omite leitores da restauração. A cópia contém os leitores em `app/ponto/management/commands/aplicar_09_corte_b.py:249,296` · `app/ponto/management/commands/desvio_o68b.py:197` · `app/ponto/management/commands/diff_reclassificar_partido.py:285`. Contrato do censo em `CLAUDE.md:57–59` · dono em `app/docs/BACKLOG.md:2052`. |
| 4 | 1 | Histórico da c11o. Mensagem Git [nao verificado]. | `FERIADO-SEM-LIMITE-DO-SUPRIMIDO` | doc | Não | O `RED=` reproduzido no anexo indica uma contagem de vermelhos. O contrato pede o nome do teste. O `RELATO` registra a c11o como só testes e nomeia os REDs na volta seguinte. `CLAUDE.md:57–59` · `app/docs/RELATO.md:16273,16374` · `app/docs/BACKLOG.md:2052`. |
| 4 | 3 | Sim | `O24` | bug | Não, resposta da tela | Com um colaborador vetado, o POST HTMX real devolveu 204 e toast de sucesso, `Recalculo concluido: 0 colaboradores processados.` A trilha genérica capturou o veto. O cartão chama o mesmo helper do TXT por outra entrada. `app/ponto/views.py:1258–1285` · `app/ponto/services/fechamento.py:1410–1433` · `app/core/respostas.py:41–66` · `app/relatorios/cartao_pela_celula.py:89–95` · `app/folha/export.py:388–397,822,836` · `app/docs/BACKLOG.md:1448`. |
| 4 | 8 | Sim, `[]` continua previsto. Sinalização do apply curada em `6a5519ebd`. | `FERIADO-SEM-LIMITE-DO-SUPRIMIDO` | falso | Não | O retorno padrão da restauração na 09 é `[]` por contrato. Com `retornar_motivo=True`, devolve `([], 'linha_da_guarda')`, que o apply agora lê. `app/ponto/services/fechamento.py:1494–1508` · `app/ponto/management/commands/aplicar_09_he_intra.py:147–154` · `app/docs/RELATO.md:16243,16302` · `app/docs/BACKLOG.md:2052`. |
| 2 | 4 | Sim, na redação | `FERIADO-L097-MOTOR` | doc | Não | A emenda já diz que o feriado elegível paga direto. A equivalência geral entre `Não` e padrão ficou no texto, sem a ressalva da recusa administrativa do feriado. `app/docs/LEIS.md:115` · `app/docs/PROMPTS.md:3251` · `app/docs/RELATO.md:181` · `app/docs/BACKLOG.md:2232`. |
| 2 | 5 | Sim, no comentário | `FERIADO-L097-MOTOR` | doc | Não | O comentário descreve `== 'autorizado'` nas vigentes. O motor também decide por `'nao'` e carrega recusas do sistema revogadas. `app/ponto/models.py:1338–1353` · `app/ponto/motor_calculo_v2.py:1575–1582,1645–1647` · `app/docs/BACKLOG.md:2232`. |
| 8 | 1 | Sim. A cura posterior atribuída à OS6 no anexo está [nao verificado]. | `E4C-F8-FILA-POS-POUSO` | bug | Não demonstrado [nao verificado] | O slot reduz a sequência inteira. Com recusa e nova resposta posteriores ao horizonte, devolveu `VETO_TEMPORAL` e a testemunha devolveu `False`, embora a leitura no instante conservasse a resposta anterior. `app/chamados/juizes.py:369–402,805–815,1502–1505` · `app/chamados/models.py:4587–4614,4701–4709` · `app/docs/BACKLOG.md:2327`. |
| 8 | 2 | Sim, o corte duplicado | `E4C-F8-FILA-POS-POUSO` | nao verificavel | Não demonstrado [nao verificado] | Nos casos exercitados com recusa e nova resposta futuras, a tarefa e a leitura conservaram a mesma resposta. Saída divergente [nao verificado]. `app/chamados/services/tarefa_do_dia.py:400–443,482` · `app/chamados/models.py:4600–4614` · `app/docs/BACKLOG.md:2327`. |
| 8 | 3 | Sim, os dois caminhos | `E4C-F8-FILA-POS-POUSO` | nao verificavel | Não demonstrado [nao verificado] | Ambos chamam `composta(agora=...)`. O corte extra do calendário só alteraria o instante da resposta se ele fosse futuro, condição que a leitura já exclui. Divergência do predicado comum [nao verificado]. `app/colaboradores/services/calendario.py:494–512` · `app/escala/services/cadastro_realidade.py:574–583` · `app/chamados/models.py:4611–4614` · `app/docs/BACKLOG.md:2327`. |
| 8 | 4 | Sim, a anotação SQL e o dublê | `E4C-F8` | nao verificavel | Não, legenda de procedência | A anotação compartilha as fontes SQL do predicado booleano e escolhe instante e autor. A matriz exercita cinco casos de procedência, e o teste sem banco substitui a anotação. Divergência com a leitura Python [nao verificado]. `app/chamados/models.py:3751–3788` · `app/chamados/tests/test_e4c_f8_matriz.py:39–65` · `app/chamados/tests/test_e4c_f8_sem_banco.py:115–123` · `app/ponto/services/procedencia_batida.py:54–87` · `app/docs/BACKLOG.md:2326`. |

### FILA DE BO

- **`BO-FERIADO-12X36-PASSADA-POR-DIA-FD6`** · No 12x36 com dobra, perfil de intervalo de 420 min e batidas 07:00–13:40 e 17:00–19:00, o corte FERIADO-C1-LEIS-2511 manda descontar o suprimido do dia inteiro. São 520 − 420 = **100 min** de HE100. `calcular_mes` devolveu **120 min** e a função usada no vigia devolveu teto **100**. **RED** exigir 100 min na HE100 do FD6 e zero ocorrência de `minuto_em_duas_rubricas` para o caso. `app/docs/PROMPTS.md:2956` · `app/ponto/tests/test_o280_bateria_da_lei.py:6238–6262` · `app/ponto/motor_calculo_v2.py:3012–3019` · `app/folha/porta_export.py:573–580`.
- **`BO-FERIADO-L097-MOTOR-RECUSA-SISTEMA-VIGENTE`** · Folga elegível em feriado, escala 6x1, janela ativa, batidas 07:00–11:00 e limite cadastrado de 240 min. Pela L-097 emendada e pelo corte da recusa administrativa, cabem **240 min de HE100** sem recusa do admin. O motor devolveu **0** com recusa automática vigente, e a reavaliação respondeu `ainda cabe no limite`. **RED** exigir 240 min com recusa do sistema vigente e manter o controle com recusa do admin. `app/docs/LEIS.md:115` · `app/docs/RELATO.md:175,181` · `app/ponto/tests/test_feriado_l097_c11.py:19–27,102–121,211–258` · `app/ponto/motor_calculo_v2.py:1575–1584,1645–1654` · `app/ponto/portas/he.py:514–516`.
- **`BO-O214-RECUSA-MUDA-HE`** · No mesmo feriado, uma falha transitória na leitura das decisões fez o espelho mostrar 240 min de ponta. A porta aceitou `{'recusada': True, 'ja_decidido': None, 'minutos': 240}` e fez zero chamadas de recálculo. Restabelecida a consulta, a HE100 apurada caiu de **240 para 0 min**. **RED** exigir identidade da rubrica antes e depois da recusa automática, conforme o contrato da O214. `app/docs/BACKLOG.md:1313` · `app/ponto/services/espelho.py:763–768` · `app/ponto/portas/he.py:316–319,388–391` · `app/ponto/motor_calculo_v2.py:1561–1584,1645–1654`.
- **`BO-FERIADO-L097-FILA-OPUS-FINAL-LOTE-INTERROMPIDO`** · Duas empresas, limite de 15 min e recusas automáticas lavradas com 12 min. Com 40 min no espelho, a O273 manda devolver o dia à decisão humana. Com falha de lavra simulada na primeira empresa, o comando lançou `evento revogar_recusa_do_sistema sem lavra`, visitou só a primeira e publicou zero retratos. Isolada, a segunda empresa concluiu a revisão e o filtro real do TXT passou de `[]` para o dia pendente. **RED** exigir rollback do ato que falhou, revisão da segunda empresa e veto do TXT nela com a trava ligada. `app/docs/BACKLOG.md:1704,2532` · `app/ponto/portas/he.py:520–529` · `app/ponto/services/he_pendente_lavrado.py:162–165,184–212` · `app/ponto/services/fechamento.py:1952–1959` · `app/ponto/management/commands/lavrar_he_pendente.py:34–45` · `app/folha/porta_export.py:205–242,695–706`.
- **`BO-E4C-F8-FILA-POS-POUSO-FLIP-FUTURO`** · Às 15:00 UTC de 17/11/2026, uma validação às 15:01 UTC está fora do horizonte da fila. A leitura devolveu validação `None` e `fila_flip_recusas` devolveu a candidata `#13 S→E`. Os métodos reais de construção do filtro foram executados com avaliação do ORM em memória. SQL em banco [nao verificado]. **RED** excluir a validação futura, incluir a validação exatamente às 15:00 e conservar a validação anterior quando só uma devolução futura a compensa. `app/ponto/services/flip_auto.py:126–140,248–253` · `app/chamados/models.py:3734–3766,4587–4614`.
- **`BO-O24-VETO-MUDO`** · POST HTMX de recálculo na 09 entregue, com um colaborador e veto `competencia_entregue`. Pelo contrato de recusa crítica, a tela deve mostrar o motivo e registrar a recusa. O HEAD devolveu `tipo=sucesso` com zero processados e zero registros pelo envelope de recusa crítica. **RED** exigir toast `erro` com o motivo da guarda e um registro de recusa com usuário e motivo quando todo o pedido for vetado. `app/ponto/views.py:1284–1285` · `app/ponto/services/fechamento.py:721–724,1430–1433` · `app/core/recusa_critica.py:3–14,32–34` · `app/core/respostas.py:41–66`.
- **`BO-E4C-F8-FILA-POS-POUSO-SLOT-HORIZONTE`** · Às 15:00 UTC de 17/11/2026, vale a resposta das 14:40 UTC que declara 07:13 local, com uma batida `E` plantada nesse horário e sem retratação. Uma recusa às 15:20 UTC e outra resposta igual às 15:40 UTC ficam depois do horizonte. A leitura no instante conservou a resposta das 14:40. `_slot_esperado` devolveu `VETO_TEMPORAL` e a testemunha devolveu `False`. Sem os atos futuros, o controle devolveu `SLOT` e `True`. **RED** exigir o mesmo slot e a mesma testemunha positiva nas duas sequências. `app/docs/LEIS.md:100,151` · `app/chamados/juizes.py:369–402,805–815,1502–1505` · `app/chamados/models.py:4587–4614,4701–4709`.

## 02/12 23:54 · sessao 337ab24e2ba2 · RITO-DOIS-NIVEIS · leitura · origem=Code

**RITO-DOIS-NIVEIS — 20 adicionais triados nas rodadas 1, 5, 6, 7 e 9.** A coluna «Existe?» se refere à cópia identificada como `ba5074c67`. A cópia veio sem `.git`, então a identidade com `main` e a confirmação dos commits de cura por `git log -S/-L` ficam [nao verificado]. Os hashes de cura abaixo são os registrados no `RELATO`. `app/docs/RELATO.md:15411,16264,16636,17172`

**Dinheiro:** nenhum defeito provado neste lote alterou uma saída financeira. Na rodada 6, os defeitos estão nos diagnósticos e na prévia. O exportador continuou devolvendo `fora / codigo_dominio_invalido` para `VIGIA` na execução em memória. As chamadas usaram os corpos das funções da cópia, entradas em memória e dublês para as dependências externas. Efeito em produção [nao verificado]. `app/folha/export.py:819–836,984–989` · `app/folha/previa.py:28–32,117–121` · `app/colaboradores/services/cadastro.py:119–139` · `app/api/views_mensageria.py:1275–1296` · `mensageria/nucleo/ferramentas.py:1233–1270`

| Rodada | # Sonnet | Existe? | Obra dona | Balde | Dinheiro | Prova arquivo:linha |
|---|---|---|---|---|---|---|
| 1 | 1 | Leitores sim. A omissão é do censo histórico, cuja revisão exata fica [nao verificado]. | `FAXINA-E-N4` | doc | não | O monitor lê `vagas.log`. `_confere` e `titular` percorrem `UNIVERSO`. `bin/codex_vagas_estado.py:18–53` · `bin/codex_admissao.py:194–215,224–250` · `app/docs/BACKLOG.md:2217` |
| 1 | 2 | Sim, a atribuição dos mutantes ao selo novo continua sem correspondência na lista do selo. | `FAXINA-E-N4` | doc | não | Os oito mutantes estão enumerados. `4→3` é `adm:teto` em outro selo, que também contém o caso da quarta vaga. Mutante específico de pular a vaga 4 [nao verificado]. `bin/tests/test_teto_construtores_fonte_unica.sh:59–75` · `bin/tests/test_codex_n_vagas.sh:325–335,1210` · `app/docs/BACKLOG.md:2217` |
| 1 | 3 | Não. O `RELATO` atribui a emenda ao merge `4c9321cdc`. | `FAXINA-E-N4` | já curado | não | A L-126 vigente diz `1..N` até o teto da constante. `app/docs/LEIS.md:147` · `app/docs/RELATO.md:16636` · `app/docs/BACKLOG.md:2217` |
| 1 | 4 | Sim, a faixa é checada nos dois pontos do wrapper e no Python. | `FAXINA-E-N4` | doc | não | Executei `n_fora` e as duas guardas Bash com a mesma amostra. As três aceitaram `1`–`4` e recusaram os demais dígitos, vazio, `04`, espaços, quebra de linha e dígito não ASCII testados. `bin/codex_admissao.py:54–68` · `bin/codex_pergunta.sh:544–550,947–949` · `app/docs/BACKLOG.md:2217` |
| 1 | 6 | Não como desacordo vigente. A constante existe e o aval posterior a autoriza. | `FAXINA-E-N4` | já curado | não | O aval antigo pedia universo derivado da conf. `N4-CONTRATO-V2-2911-1855` passou a pedir teto 4 por constante. O pouso registrado foi `4c9321cdc`. `app/docs/PROMPTS.md:3066,3310` · `bin/codex_admissao.py:51–55` · `bin/codex_vagas.conf:1` · `app/docs/RELATO.md:16636` · `app/docs/BACKLOG.md:2217` |
| 5 | 3 | Leitores sim. O `RELATO` registra revisão da LEI-AKITA em `20f48ef4a`. A inclusão nominal dos dois leitores no censo revisto fica [nao verificado]. | `E4D-CONTRATO-ROTA-B` | doc | não | Os sítios da API e do cartão seguem presentes. `app/api/views.py:1163–1165` · `app/templates/chamados/partials/_card_atendimento.html:106` · `app/docs/RELATO.md:16090,16281` · `app/docs/BACKLOG.md:831` |
| 5 | 6 | Sim. A tela e a propriedade do modelo devolvem rótulos de fontes diferentes. | `E4D-CONTRATO-ROTA-B` | doc | não | Em memória, o adaptador devolveu `17:00` da projeção e a propriedade devolveu `17:15` do ato. O teste da tela exige explicitamente esse comportamento para as duas fontes. `app/chamados/services/apresentacao_resposta.py:38–49` · `app/chamados/models.py:4040–4045,4701–4709` · `app/chamados/tests/test_ui_resposta_diz_o_que_e.py:360–373` · `app/docs/BACKLOG.md:831,2274` |
| 5 | 7 | Sim em `/api/chamados/v2/`. O outro leitor já serializa o par da composta. | `E4D-CONTRATO-ROTA-B` | **bug** | não | No GET real com entradas em memória, o JSON devolveu o carimbo da coluna, `17:00 UTC`. A leitura composta devolveu o instante vigente, `17:15 UTC`. `app/api/views.py:1160–1167,2579–2588` · `app/chamados/services/pergunta_no_app.py:80–92` · `app/chamados/tests/test_e4c_f5_voltaB_sitios.py:117–124` · `app/docs/LEIS.md:151` · `app/docs/BACKLOG.md:831` |
| 5 | 8 | Sim, para exibição do carimbo e uso do texto cru como valor padrão. | `E4D-CONTRATO-ROTA-B` | não verificável | não | A função real confirmou resposta enviada e a composta devolveu `17:15 UTC`, enquanto o campo servido ao template tinha `17:00 UTC`. A renderização do cartão para esse caso fica [nao verificado]. `app/chamados/services/fio.py:213–225,454–460` · `app/templates/chamados/partials/_card_atendimento.html:94–106,143,394` · `app/docs/BACKLOG.md:831` |
| 5 | 9 | Sim, os dois templates conservam `default:perg`. | `E4D-CONTRATO-ROTA-B` | doc | não | Há testes para HTML novo com worker legado e para Python novo com HTML legado. Prazo de retirada e falha fora da janela de deploy [nao verificado]. `app/templates/chamados/partials/_pergunta_card.html:23–36` · `app/templates/chamados/partials/modal_fio.html:158–160,219–225` · `app/chamados/tests/test_e4d_contrato_rota_b_deploy.py:133–166` · `app/docs/BACKLOG.md:831` |
| 5 | 10 | Sim, as chaves aparecem na raiz e em `classificacao`. | `E4D-CONTRATO-ROTA-B` | doc | não | As duas formas usam a mesma classificação em cache. O teste exige valores iguais e uma única chamada ao classificador. `app/chamados/templatetags/chamados_tags.py:146–168` · `app/chamados/tests/test_ui_resposta_diz_o_que_e.py:379–398` · `app/docs/BACKLOG.md:831` |
| 5 | 11 | Sim, o modal repete o literal nesse estado. | `E4D-CONTRATO-ROTA-B` | doc | não | O produtor e o modal usam hoje a mesma frase para `aguarda_validacao`. `app/chamados/services/explicador.py:107–111` · `app/templates/chamados/partials/modal_fio.html:478–484` · `app/docs/BACKLOG.md:831` |
| 6 | 1 | Leitores sim. A omissão é do censo histórico. Sua revisão exata fica [nao verificado]. | `CODIGO-DOMINIO-VALIDO` | doc | não | A lista de fechamento e os leitores de `MOTIVO_RH` permanecem. D1–D4 constam no BACKLOG. `app/ponto/services/fechamento_lista.py:25–29` · `app/folha/views.py:15–18,416,885–886` · `app/docs/BACKLOG.md:2089–2093` |
| 6 | 4 | Sim. | `CDV-D4-CONTADOR-FALTANTE` | **bug** | não | `contador` devolveu `travam_a_folha=0` e `trava_folha=False` para o cadastro com `VIGIA`. `classificar_export` devolveu `fora / codigo_dominio_invalido`. `app/colaboradores/services/cadastro.py:84–97,119–139` · `app/folha/export.py:980–989` · `app/docs/BACKLOG.md:2093` |
| 6 | 5 | Sim. | `CDV-D4-CONTADOR-FALTANTE` | **bug** | não | `_cadastro_incompleto` devolveu `quantos=0, lista=[]` para o mesmo cadastro retido pelo exportador. `app/api/views_mensageria.py:1275–1288` · `app/folha/export.py:980–989` · `app/docs/BACKLOG.md:2093` |
| 6 | 6 | Sim. | `CDV-D2-ROTULO-MENSAGERIA` | **bug** | não | `prontidao_da_folha` devolveu a chave crua `codigo_dominio_invalido` no motivo entregue ao copiloto. O produtor tem o rótulo `Código Domínio inválido`. `mensageria/nucleo/ferramentas.py:1198–1203,1247–1253,1264–1268` · `app/folha/views.py:15–18` · `app/docs/BACKLOG.md:2091` |
| 6 | 7 | Sim. | `CDV-D1-PREVIA-PASSARIA` | **bug** | não | `montar_previa` devolveu `passaria a entrar` e `mudariam_de_lado=1`. Após resolver o dia em memória, `classificar_export` manteve `fora / codigo_dominio_invalido`. `app/folha/previa.py:97–121,133,150–174` · `app/folha/export.py:984–989` · `app/docs/BACKLOG.md:2090` |
| 7 | 2 | Não. A volta c2 `73464f2fd` registra a ampliação da guarda. O pouso `c833c0c83` depois retirou a proibição de escrever testes. | `CODEX-CONSTROI-MOTOR` | já curado | não | O selo atual tem casos explícitos para `tests.py` e `tests_*.py`, hoje de aceite conforme o contrato vigente. `app/docs/RELATO.md:275,15411,16264` · `app/docs/LEIS.md:147` · `bin/codex_pergunta.sh:258–269` · `bin/tests/test_codex_pergunta.sh:431–437,993–999` · `app/docs/BACKLOG.md:2291` |
| 9 | s/n · Itens 1 e 3 | Não no teste. O `RELATO` atribui a correção a `0a518024f`. | `AUSENCIA-EFEITO-PELO-ESTADO` | já curado | não | O teste atual ancora o retorno da recusa antes de `replaceState` e `reload`. A omissão no censo da c1 é histórica. `app/ponto/tests/test_aus_salvar_erro.py:64–78` · `app/docs/RELATO.md:17070,17172,17183` · `app/docs/BACKLOG.md:846` |
| 9 | s/n · Cobertura | Sim, o smoke deixa o toast após o GET sem asserção. | `AUSENCIA-EFEITO-POS-SALVAR-FILA` | doc | não | O smoke confere `HX-Trigger` no POST. A sonda do navegador mede lista e painel. A chamada que repõe o toast continua no template. Execução visual no navegador [nao verificado]. `app/core/tests/test_smoke_clique_ausencia_efeito.py:35–47,138–141,175–199` · `app/templates/ponto/ausencias.html:203–213,259–268` · `app/docs/BACKLOG.md:847` |

### FILA DE BO

- **`BO-E4D-CONTRATO-ROTA-B-API-CARIMBO`** (5 #7). Pela L-130, o app usa a resposta vigente. O código admite leitura de passivo com carimbo anterior na coluna. **RED** — no GET de disputa aberta com coluna às `17:00 UTC` e ato vigente às `17:15 UTC`, exigir `perguntas_disputa[0].respondida_em` às `17:15 UTC`. A função real devolveu `17:00 UTC`. `app/docs/LEIS.md:151` · `app/chamados/tests/test_e4c_f5_voltaB_sitios.py:117–124` · `app/chamados/services/pergunta_no_app.py:80–92` · `app/api/views.py:1148–1167`
- **`BO-CDV-D4-CONTADOR-FALTANTE-CADASTRO`** (6 #4). O código `VIGIA` retém o cadastro na regra do exportador. **RED** — contar um colaborador ativo com esse código e exigir `travam_a_folha=1` e `trava_folha=True` na linha. A função real devolveu `0` e `False`. `app/docs/PROMPTS.md:3198` · `app/docs/BACKLOG.md:2093` · `app/folha/export.py:984–989` · `app/colaboradores/services/cadastro.py:119–139`
- **`BO-CDV-D4-CONTADOR-FALTANTE-API`** (6 #5). O diagnóstico da API deve contar o cadastro que a regra do exportador bloqueia. **RED** — passar um único ativo, não isento, com `VIGIA`, e exigir uma ocorrência no diagnóstico de código que trava a folha. A função real devolveu zero e lista vazia. `app/docs/BACKLOG.md:2093` · `app/api/views_mensageria.py:1275–1288` · `app/folha/export.py:984–989`
- **`BO-CDV-D2-ROTULO-MENSAGERIA-CHAVE-CRUA`** (6 #6). A prontidão deve entregar ao copiloto o rótulo do produtor. **RED** — fornecer um retrato com `codigo_dominio_invalido` e exigir `Código Domínio inválido` em `o_que_trava`. A função real devolveu a chave crua. `app/docs/BACKLOG.md:2091` · `app/folha/views.py:15–18` · `mensageria/nucleo/ferramentas.py:1247–1253,1264–1268`
- **`BO-CDV-D1-PREVIA-PASSARIA-CADASTRO`** (6 #7). Cobrir todos os dias apontados pela prévia deixa intacta a retenção por código inválido. **RED** — usar um ativo com `VIGIA`, batida apurável e um dia retido coberto pela proposta. Exigir `continua fora` e `mudariam_de_lado=0`. A função real devolveu `passaria a entrar` e `1`. O exportador seguiu devolvendo `fora / codigo_dominio_invalido` após a resolução do dia em memória. `app/docs/BACKLOG.md:2090` · `app/folha/previa.py:97–121,133,150–174` · `app/folha/export.py:984–989`

## 02/12 23:54 · sessao 2e32f7fd132e · - · - · origem=Ronald (tmux)

| Rodada | # | Existe? | Obra dona | Balde | Dinheiro | Prova |
|---|---:|---|---|---|---|---|
| 3 | 8 | Sim | `FERIADO-12X36-PASSADA-POR-DIA` | bug | sim | `app/docs/BACKLOG.md:2738`, `app/docs/PROMPTS.md:2956`, `app/ponto/tests/test_o280_bateria_da_lei.py:6238–6262`, `app/ponto/motor_calculo_v2.py:2950–3019`, `app/folha/porta_export.py:573–580,704–710`. |
| 3 | 3 | Não | `BUG-HE-INTRA-DOBRADA` | já curado | não | `app/docs/BACKLOG.md:1256`, `app/docs/RELATO.md:16302` atribui a `6a5519ebd`. O comando real devolveu `APLICADO: 0 colaborador(es) escritos` e o motivo `linha_da_guarda`. `app/ponto/management/commands/aplicar_09_he_intra.py:147–154,192`. |
| 3 | 4 | Sim | `O68` | doc | não | `--reverter` promete restaurar 26 campos. Veto posterior da 09 é explícito. Em memória, snapshot 2 h de HE100 noturna, gravado 3 h. Comando devolveu `None`, `REVERTIDOS 0` e 1 campo ainda divergente, preservando 3 h. `app/docs/BACKLOG.md:1499`, `app/docs/RELATO.md:16243`, `app/ponto/management/commands/desvio_o68b.py:38–49,192–215`. |
| 3 | 5 | Sim, as duas condições | `COMPETENCIA-PAGA-UM-JUIZ` | falso como defeito | não | Regra A07 permite recalcular com K6 aberto. O veto de restauração da 09 está escrito separadamente. Em memória, helper com `exportadas=[]` devolveu `[]`; restauração devolveu `([], 'linha_da_guarda')`. `app/docs/BACKLOG.md:2377`, `app/docs/RELATO.md:216,16243`, `app/ponto/services/fechamento.py:1494–1508,1688–1700`. |
| 3 | 9 | Histórico | `FERIADO-SEM-LIMITE-DO-SUPRIMIDO` | doc | não | Anexo `r.md`, rodada 3 #9, atribui omissão a `7e9508de5`. O campo `quem-mais-le` está em `CLAUDE.md:22–23,57–59`. O HEAD contém os chamadores `app/ponto/management/commands/aplicar_09_corte_b.py:249,296`, `app/ponto/management/commands/diff_reclassificar_partido.py:285`, `app/ponto/management/commands/desvio_o68b.py:197`, `app/ponto/management/commands/aplicar_09_he_intra.py:147`. |
| 4 | 1 | Histórico | `FERIADO-SEM-LIMITE-DO-SUPRIMIDO` | doc | não | `RED=<teste>` é exigido em `CLAUDE.md:57–59`. O anexo `sonnet.md`, rodada 4 #1, registra a contagem genérica. `app/docs/RELATO.md:16273` confirma que a c11o era só testes e `:16374` nomeia os REDs na c11p. |
| 4 | 3 | Sim | `O24` | bug no feedback | não | POST HTMX real, com um colaborador vetado na 09 entregue, devolveu `204`, `showToast.tipo=sucesso`, texto `Recalculo concluido: 0 colaboradores processados.` e nenhuma chamada ao registrador de recusa crítica. O recálculo produz motivo `competencia_entregue`. O cartão e o TXT usam o mesmo helper de rubricas, com pré-cálculo no TXT. `app/docs/BACKLOG.md:1448`, `app/ponto/views.py:1258–1285`, `app/ponto/services/fechamento.py:721–724,1430–1433`, `app/core/recusa_critica.py:3–14,32–34`, `app/core/respostas.py:41–55,63–66`, `app/relatorios/cartao_pela_celula.py:89–95`, `app/folha/export.py:388–397,822,836`. |
| 4 | 8 | Sim, veto vigente | `FERIADO-SEM-LIMITE-DO-SUPRIMIDO` | falso como defeito | não | `[]` é a recusa deliberada. O comando agora recebe e apresenta o motivo por `6a5519ebd`. `app/docs/BACKLOG.md:2052`, `app/docs/RELATO.md:16243,16302`, `app/ponto/services/fechamento.py:1494–1508`, `app/ponto/management/commands/aplicar_09_he_intra.py:147–154`. |

**FILA DE BO**

- `BO-FERIADO-12X36-PASSADA-POR-DIA-FD6`. No feriado em dobra, 12x36, intra de 420 min e batidas 07:00–13:40 e 17:00–19:00, o corte manda aplicar o suprimido ao dia inteiro. Resultado devido `520−420=100` min. `get_motor` e `calcular_mes` reais devolveram 120 min de HE100/HE100-feriado, e o helper real do vigia devolveu teto 100 com os mesmos períodos. RED espera 100 min nas rubricas e nenhuma entrada em `minuto_em_duas_rubricas`. `app/docs/PROMPTS.md:2956`, `app/ponto/tests/test_o280_bateria_da_lei.py:6238–6262`, `app/ponto/motor_calculo_v2.py:2465–2469,2950–3019,3741–3752`, `app/folha/porta_export.py:573–580,704–710`.
- `BO-O24-VETO-MUDO`. POST HTMX do administrador para empresa com um colaborador vetado na 09 entregue. O contrato da recusa crítica exige motivo e usa `erro` para ação integralmente recusada. RED espera `showToast.tipo=erro`, motivo da recusa e registro da recusa crítica. O HEAD entrega sucesso com 0 processados e só a trilha genérica da guarda. `app/core/recusa_critica.py:3–14,32–34,70–85`, `app/core/respostas.py:41–55,63–66`, `app/ponto/views.py:1284–1285`, `app/ponto/services/fechamento.py:1410–1433`.

`git log -S/-L` indisponível porque a cópia não é um repositório Git. O hash `6a5519ebd` vem de `app/docs/RELATO.md:16302,16420,17067`. Sondas em memória executaram os corpos reais com substituição das fronteiras de ORM/HTTP, sem banco e sem escrita. Execuções em produção [nao verificado].

## 02/12 23:53 · sessao 11e025af1c86 · CUSTO-DE-COORDENACAO-OBRA-PRONTA-ACORDA · leitura · origem=Code

## D. APTO COM AJUSTES

O aval autoriza os dois cortes que o v4 precisa fazer na regra vigente. Antes de construir, o contrato precisa fechar quatro pontos:

1. **Pousar o corte inteiro.** Atualizar RAIAS 3, CODEX 1 na skill, o recado de RED do wrapper, a ficha ACORDA e os selos acoplados. Incluir `bin/tests/claude_md_linhas.ref` na lista de arquivos do v4. O selo da ENXUTO congela as linhas que serão alteradas e exige atualizar a referência no mesmo commit. Registrar as cinco linhas revisadas no RELATO antes da construção. `app/docs/PROMPTS.md:3364` · `CLAUDE.md:198–212,238–244` · `.claude/skills/codex-e-agentes/SKILL.md:21–28` · `bin/codex_pergunta.sh:811` · `app/docs/BACKLOG.md:2299` · `bin/tests/test_claude_md_regras_preservadas.sh:116–138` · `app/docs/PISTA.md:174–179`
2. **Fechar a entrega e a retomada.** Fixar a leitura do registro depois da inscrição também na retomada. Definir como o mesmo ID impede repetir o encaminhamento se a sessão cair entre registrá-lo e confirmar. Demonstrar rearme após timeout sem turno vazio, inclusive com sessão disponível e nenhuma obra admitida. O settings versionado ainda carece dessa ligação. `.claude/settings.json:3–73` · `bin/disjuntor.py:2767–2787` · `app/docs/RELATO.md:66` · `app/docs/PISTA.md:175–177`
3. **Fechar a identidade na borda de lançamento.** A reserva do piloto precisa chegar à prova de início efetivo e ao recibo. Cobrir a janela entre autorização e `GO` e o envio à pista sem ID devolvido. Hoje a meta-trava é solta antes do `GO` e a falta de ID no `pede` pode iniciar a rota VM dentro da própria chamada. Ler `ROTA VM` no fim chega tarde para impedir esse segundo lançamento. `bin/codex_pergunta.sh:659–668,938–984` · `bin/codex_admissao.py:288–306` · `bin/suite.sh:441–453,501–507,559–570`
4. **Fechar prova, triagem e vaga nas portas existentes.** Tratar candidato sem delta em `app/` com prova de host explícita. Ligar a chamada interna à mesma decisão de anexos e varredura B3. Fazer as contagens novas lerem a triagem conferida e avaliar disponibilidade também quando a obra se torna apta com a vaga já livre. A admissão continua com a sessão. `bin/volta_intermediaria.sh:19–46` · `bin/suite.sh:195–216` · `bin/disjuntor.py:1184–1206,2340–2379,3090–3102` · `bin/codex_pergunta.sh:579–584` · `.claude/skills/fila-e-dossie/SKILL.md:15–27`

Usei `ba5074c67` e o deploy de 02/12 às 23:46 como dados fornecidos. A cópia disponível veio sem metadados Git, então a identidade do commit e o recibo desse deploy estão **[nao verificado]**. O RELATO registra a ENXUTO pousada com deploy `rc 0` e ainda mostra a reprovação anterior da árvore de merge da B3-SOLTA. A cópia já contém a porta de soltura do B3 e a assinatura unificada de `_esperando_com_prova`. `app/docs/RELATO.md:3–8` · `bin/disjuntor.py:1398–1439` · `bin/hook_stop_fila1.py:896`

## A. Onde o desenho falha contra o código atual

| Decisão da §1 | Sítio e diferença na cópia |
|---|---|
| **1. Despertar e retomada** | **RAIAS 3 fica em `CLAUDE.md:189–212`**, com a espera em `:198–212`. O mapa aponta para o próprio CLAUDE e a skill `raias-e-pouso` remete de volta a ele. O selo procura o bloco uma única vez no conjunto CLAUDE + skills. A espera viva ainda consulta `rc_sem_colher` e acorda no primeiro `.rc` ou em 300 s. `OCIOSA` e `RC SEM PROXIMA` ainda entram no `rc 3` do leitor. A ficha chama o segundo caso de `OBRA PARADA`. O settings tem Stop, SessionStart para `compact`/`clear` e PreToolUse. `asyncRewake` aparece como leitura documentada no RELATO. O v4 precisa instalar a borda por decisão e atualizar asserções e recados que ainda exigem a forma antiga. `CLAUDE.md:109,189–212` · `.claude/skills/raias-e-pouso/SKILL.md:28–32` · `bin/disjuntor.py:2767–2798` · `bin/rc_sem_colher.py:441–467` · `app/docs/BACKLOG.md:2299` · `.claude/settings.json:3–73` · `app/docs/RELATO.md:66,75` · `bin/tests/test_agente_no_modelo.sh:328–364` |
| **2. Identidade e recuperação** | Existem ID próprio do construtor, inventário, `.rc` terminal correlacionado, `CODEX_RESULTADO` e `.id` da resposta bem-sucedida. O `iniciou` marca autorização sob a meta. O titular emite `PID` após criar o executor e o wrapper descarta esse campo. A pista devolve outro ID, posterior ao envio. Falta vincular essas bordas à reserva do piloto e ao consumo único. O leitor atual escolhe o `.rc` mais novo e cruza caminho e `HH:MM`, o que serve à consulta proposta. `bin/codex_pergunta.sh:659–668,715–744,960–984,1005–1038,1070–1085` · `bin/codex_admissao.py:288–306` · `bin/suite.sh:441–453` · `bin/rc_sem_colher.py:135–181` |
| **3. Árvore e selos de host** | Os vizinhos leem `base..HEAD` em `app/`, excluem `app/docs/` e acrescentam selos globais. Na volta intermediária, os comandos vêm da raiz do script, o ruff vê `.py` tocados de `app/` e o único selo de host explícito é o do disjuntor. Logo, passar a candidata em `--dir` não vincula por si os selos à sua árvore nem cobre um delta só em `bin/` ou `.claude/`. A rota também admite foto de `app/` sujo. O verificador arquiva o hash informado. No pouso, a certificação vigente e `APROVA-DIFF` conferem objetos diferentes da prontidão da candidata. O digest recai sobre o diff que efetivamente pousa, exclui `app/docs/` e exige recibo de cada `OBRA:` quando o merge toca `bin/` ou migrations. O commit da candidata só pode vir após o inventário do construtor, que recusa `HEAD` alterado durante a chamada. `bin/vizinhos_da_volta.py:25–30,126–132` · `bin/volta_intermediaria.sh:12–46` · `bin/suite.sh:195–216,418–453` · `bin/codex_pergunta.sh:332–342,768–785` · `bin/pista_certifica.sh:2–18` · `bin/commit_msg.sh:20–41` · `bin/disjuntor.py:1949–1966,2029–2069` |
| **4. Porta da chamada direta** | ANEXO-ENXUTO e a varredura B3 estão no caminho do PreToolUse. Ele lê a invocação textual e o transcript do payload. O wrapper resolve os anexos e já tem a porta de censo antes da vaga, alimentada pela pergunta e pelos anexos reais. Falta a entrada comum para a chamada interna e a prova de procedência do contexto quando o piloto chama fora da sessão. B3 armado já permite a chamada Codex verificador. A decisão sobre merge segue em outra porta. `bin/disjuntor.py:2239–2254,2340–2379,3078–3102,3161–3200` · `bin/codex_pergunta.sh:148–150,579–584` · `bin/commit_msg.sh:29–41` |
| **5. RED, triagem e aprovação** | **CODEX 1 e a regra operacional de `CODEX-FAZ-TUDO-2811-1735` moram em `.claude/skills/codex-e-agentes/SKILL.md:16–28`, sobretudo `:21–23`.** `CLAUDE.md:110` aponta para a skill e `:223–226` conserva a remissão em CODEX 2. A skill e o cabeçalho do wrapper ainda dão ao Code a conferência do motivo do RED e do mutante. Já existe a porta de triagem do B3, que verifica `.id`, papel e SHA e grava o veredito da chamada. Ela não executa o RED mecânico nem substitui a conferência de arquivo:linha e o rito de descarte. `CLAUDE.md:110,223–226` · `.claude/skills/codex-e-agentes/SKILL.md:16–28` · `bin/codex_pergunta.sh:811` · `bin/disjuntor.py:1143–1206` · `.claude/skills/cura-e-selos/SKILL.md:35–48` |
| **6. Contagens e destinatários** | B3 arma em **1** reprovação final ou **3** chamadas Codex verificador triadas procedentes. A trilha atual grava um veredito por chamada, sem a classe `regra + predicado` do v4. Os limiares do piloto e o débito no primeiro lançamento efetivo são acréscimos. A soltura vigente distingue `DESENHO` do Ronald e `ERRO-BOBO` de verificador final novo e independente, vinculado à árvore. A porta avisa em MÃO DUPLA e aplica o veto B3 em MÃO ÚNICA. Os recados de disparo ainda dizem que a próxima verificação é negada, embora o PreToolUse permita a volta. `bin/disjuntor.py:140–143,1184–1206,1376–1439,1883–1892,2072–2075,3090–3112` · `.claude/skills/paradas-e-avais/SKILL.md:20–28` |
| **7. Vaga de outro produtor** | Existem o flock, a meta-trava, a gêmea legada e a checagem de capacidade. O leitor atual sonda sem bloquear e por obra. `fechou` é escrito com a lease ainda presa. O watcher geral e seu evento de soltura são novos. O contrato precisa cobrir vaga já livre quando surge obra apta e mais de uma vaga livre, sem tomar a sondagem como reserva. A sessão revalida e registra `PUXADA`, seguindo também `DEPENDENCIA-PUXA`. `bin/codex_pergunta.sh:495–532,598–625` · `bin/codex_admissao.py:179–215,224–279,295–307` · `bin/rc_sem_colher.py:260–269,303–319` · `.claude/skills/fila-e-dossie/SKILL.md:15–26` |
| **8. Pausa do piloto** | `pausar.sh` já grava dono, motivo e saída. A meta-trava e a geração existentes aplicam-se a `codex-construtor`. O wrapper reconfere a pausa sob a meta, solta a meta e depois envia `GO`. A suite tem portas distintas para envio à pista e execução local. A geração e a autorização de início do piloto precisam alcançar essas bordas e as de RED, verificador e selos. O rito de cancelamento existente é o de volta superada. `bin/pausar.sh:17–30,39–74` · `bin/codex_pergunta.sh:938–989` · `bin/suite.sh:441–453,559–570` · `.claude/skills/paradas-e-avais/SKILL.md:36–42` |

**Lista fechada e selos.** `bin/acorda.py` é um caminho proposto, fora dos 12 do `JUIZ-FECHADA` e das quatro `OPUS_CONSTROI_TAGS`. É **Codex construtor via wrapper**. `rc_sem_colher.py`, `pausar.sh`, `volta_intermediaria.sh` e `suite.sh` também são `bin/` comum. `CLAUDE.md` é vedado ao Codex, mas sozinho não abre construtor Opus. O pacote fechado do v4 já tem caminhos que abrem essa porta. `CLAUDE.md:223–229` · `bin/codex_pergunta.sh:258–288,332–342` · `bin/disjuntor.py:2759–2766,2935–2957`

Os **sete selos da §3 existem e caem na lista fechada**, pelo texto desta cópia. O inventário considera também o texto da base. O selo de B3-SOLTA e o selo de preservação da ENXUTO também existem. O de preservação exige atualizar a referência já citada, que contém os hashes das linhas de RAIAS 3 e CODEX 1 a mudar. `bin/codex_pergunta.sh:278–288,332–335` · `bin/tests/test_agente_no_modelo.sh:7` · `bin/tests/test_rc_sem_colher.sh:3` · `bin/tests/test_disjuntor.sh:2` · `bin/tests/test_codex_pergunta.sh:16` · `bin/tests/test_codex_n_vagas.sh:3–4` · `bin/tests/test_volta_intermediaria_rc.sh:4` · `bin/tests/test_suite_rota_pista.sh:79` · `bin/tests/test_b3_solta_sozinho.sh:2,13` · `bin/tests/test_claude_md_regras_preservadas.sh:116–138` · `bin/tests/claude_md_linhas.ref:221,281`

| Linha da §2 | O que já existe e o que falta |
|---|---|
| **1. Quem chama** | A conduta de `PUXADA` e a divisão wrapper/lista fechada existem. Falta ligar uma admissão registrada ao encadeamento daquela obra. `.claude/skills/fila-e-dossie/SKILL.md:15–27` · `CLAUDE.md:219–229` · `bin/codex_pergunta.sh:278–288,579–584` |
| **2. Quem espera** | A sessão ainda tem a espera por `.rc`. A conferência do laudo e a ordem suite inteira → final estão escritas. Registro, confirmação, retomada e aceite mecânico são o corte e a implementação do piloto. `CLAUDE.md:198–212` · `app/docs/PROMPTS.md:3364` · `.claude/skills/codex-e-agentes/SKILL.md:21–23` · `.claude/skills/cura-e-selos/SKILL.md:35–48` |
| **3. Falha e limite** | O wrapper declara tetos de **1.929 s / 657 s / 1.179 s** por papel, com orçamentos em sequência. Há motivos distintos para contenção, falha e lease perdida. A reconciliação do piloto e os dois limiares novos ainda precisam de estado próprio, mantendo B3, CODEX 5(d) e L-126. `bin/codex_pergunta.sh:132–145,447–460` · `bin/disjuntor.py:140–143,1376–1398` · `.claude/skills/cura-e-selos/SKILL.md:42–48` · `app/docs/LEIS.md:147` |
| **4. Como se mede** | Há início/fim de chamadas, abriu/fechou de vagas, `PUXADA` no RELATO e tempo da volta intermediária. Esses sítios permitem amostras históricas. Faltam publicação, confirmação, turno por ID e estado da sessão para medir perdas, duplicatas e as duas latências do piloto. `bin/codex_pergunta.sh:495–500,659–665,729–734,772–773` · `bin/volta_intermediaria.sh:49–53` · `app/docs/RELATO.md:62–64` · `app/docs/PISTA.md:174–179` |
| **5. Quem desliga** | Há formato e trilha de pausa, além da conduta de reversão. Falta a pausa própria que ordena todos os lançamentos do piloto e preserva a coleta em voo. `bin/pausar.sh:8–30,39–74` · `.claude/skills/paradas-e-avais/SKILL.md:36–42` · `CLAUDE.md:155–163` · `app/docs/LEIS.md:131–133` |

## B. Qual resposta contraria a lei

**Nenhuma contradição residual confirmada no desenho, aplicados os cortes explícitos do aval.** As duas divergências literais e as demais regras conferidas são estas. `app/docs/PROMPTS.md:3364` · `CLAUDE.md:238–244`

- **§1.1 e §2.2 — “A primeira DECISÃO PENDENTE abre a borda.”** Contraria a redação atual do primeiro `.rc` ou cinco minutos. O item (1) do aval autoriza trocar essa redação e a ficha ACORDA no mesmo pouso. Permanecem a recusa de polling por turno, a coleta da pista e o Stop como aviso de fila. `CLAUDE.md:198–212` · `app/docs/BACKLOG.md:2299` · `app/docs/PROMPTS.md:3364` · `app/docs/CORTES.md:627–628`
- **§1.5 e §2.2 — “O script aceita somente o RED mecânico.”** Contraria a atribuição atual da conferência do motivo e do mutante à sessão. O item (2) do aval autoriza a mudança. O v4 conserva RED primeiro, conferência de laudo usado em decisão, triagem, Opus verificador do RED e final. `CLAUDE.md:22–23,110` · `.claude/skills/codex-e-agentes/SKILL.md:21–23` · `.claude/skills/cura-e-selos/SKILL.md:35–48` · `app/docs/LEIS.md:147` · `app/docs/PROMPTS.md:3364`
- **§1.6 e §2.3 — “Segunda reprovação procedente da mesma classe → Ronald. Três voltas sem repetição → sessão.”** Conferi os destinatários contra o item (4) do aval, PARADA 4, CODEX 5(d) e L-126. A segunda procedente já é a borda. “Após oportunidade de cura” precisa preservar essa contagem. O corte de 24/11 localizado em CORTES trata especificamente do NOTURNO. O encaminhamento geral do piloto consta do aval fornecido. `app/docs/PROMPTS.md:3364` · `app/docs/CORTES.md:644` · `.claude/skills/paradas-e-avais/SKILL.md:19–28` · `.claude/skills/cura-e-selos/SKILL.md:42–48` · `app/docs/LEIS.md:147`
- **§1.3, §1.4, §1.7, §1.8 e §3.** Conferi escopo literal, escritor único, construção em cópia, suite verde antes do pouso, porteira `APROVA-DIFF`, pouso próprio do instrumento, lista fechada, Stop como aviso, admissão pela sessão, pausa com trilha e cancelamento de volta superada. `ROTA VM` deixa pendente a prova de prontidão proposta. A certificação vigente do pouso continua com a rota VM quando a pista não certifica. O corte do VIGIA-DO-TMUX tem escopo próprio. `CLAUDE.md:26–34,155–163,219–229` · `app/docs/LEIS.md:131–133,137–138` · `app/docs/CORTES.md:627–632` · `bin/pista_certifica.sh:13–18` · `.claude/skills/codex-e-agentes/SKILL.md:24–39` · `.claude/skills/fila-e-dossie/SKILL.md:15–27` · `.claude/skills/paradas-e-avais/SKILL.md:36–48`

## C. O que já dá para medir por leitura e o que exige ensaio

| Item da §4 | Leitura agora | Evidência pendente |
|---|---|---|
| **Base e pré-requisitos** | O texto da ENXUTO, o registro do seu pouso, a porta B3-SOLTA e a assinatura unificada estão na cópia. `CLAUDE.md:109–110,189–212` · `app/docs/RELATO.md:3–8` · `bin/disjuntor.py:1398–1439` · `bin/hook_stop_fila1.py:896` | Hash, árvore Git e recibo do merge/deploy de 23:46 exigem metadados e recibo do repositório autorizado **[nao verificado]**. |
| **Despertar nativo** | A espera atual fixa **300 s**, com intervalos de **5 s**, e recusa a **3ª** consulta do mesmo alvo em **10 min**. O RELATO registra `exit 2`, timeout e teto documentado de **8** despertares seguidos. `.claude/settings.json:3–73` · `bin/disjuntor.py:2753–2755,2767–2787,3021–3036` · `app/docs/RELATO.md:66` | Versão instalada, settings efetivos, filtro e comportamento real **[nao verificado]**. O ensaio deve cobrir sinal antes, durante e depois de armar, vários IDs, timeout com rearme, fechamento antes da confirmação e retomada sem repetir encaminhamento. |
| **Vida do produtor, soltura e c12** | A cópia declara **4** vagas e **30 s** de meta. `fechou` precede a soltura. EOF antes do `GO` libera a lease. EOF com executor vivo encerra o executor no caminho do titular. O executor recebe os descritores, portanto a prova de vaga é o flock, com a gêmea legada. `bin/codex_vagas.conf:1–2` · `bin/codex_pergunta.sh:495–532,541–550` · `bin/codex_admissao.py:224–257,272–307` | Chamadores vivos, sobrevivência real e units c12 instaladas/ativas **[nao verificado]**. O ensaio precisa medir `fechou → flock livre → decisão → PUXADA` com produtor externo, EOF, morte sem `fechou`, descendente com FD, gêmea legada e disputa. A necessidade de desativar c12 depende do inventário da instalação **[nao verificado]**. |
| **Linha de base e provas do piloto** | Há amostras registradas de `PUXADA` e de retomada. O leitor atual usa **600 s** para OCIOSA e **900 s** para SEM PRÓXIMA, contados do fim do minuto da marca neste último caso. A volta imprime `tempo_s`. O Stop tanto libera normalmente quanto pode falhar aberto com saída silenciosa. A trilha distingue os caminhos. `app/docs/RELATO.md:9,62–64` · `bin/rc_sem_colher.py:97–99,198–219,355–375` · `bin/volta_intermediaria.sh:49–53` · `bin/hook_stop_fila1.py:143–153,1878–1889` | Série comparável, tempos, perdas, duplicatas, turnos por `.rc` e resultados dos selos **[nao verificado]**. Ensaiar queda entre reserva, início e recibo, pausa antes do `GO`, laudo sem triagem, resposta incerta da pista, SHA divergente e delta só protegido. Para o Stop, exigir na trilha o caminho limpo esperado. `bin/codex_pergunta.sh:938–984` · `bin/suite.sh:446–507` · `bin/disjuntor.py:1184–1206` · `bin/hook_stop_fila1.py:1878–1889` |

## 02/12 23:52 · sessao 8a101a9e610a · RAMO2-HERANCA-VAO · leitura · origem=Code

| Falha | Causa arq:linha | Dono | Balde | Cura |
|---|---|---|---|---|
| `test_MORDE_escala_certa_da_folga_le_o_dia_da_lavra` | O `setUp` exige o import de `_dia_de`. A c19 passou a ler `resultado.dia_da_jornada[id(p)]` e já entrega esse dia à consulta histórica. `app/ponto/tests/test_noturno_v8_ft_no_dia_da_lavra.py:47` · `app/ponto/calculador/regras.py:406` · `app/ponto/calculador/regras.py:412` | **c19 sozinha**. Mesma falha AST em `3b1896fa8:app/ponto/tests/test_noturno_v8_ft_no_dia_da_lavra.py:47`. | **Teste de caracterização invertida**. O import era a implementação antiga. A regra do dia de início segue sendo a L-085. `app/docs/LEIS.md:117` | **Teste**, em `app/ponto/tests/test_noturno_v8_ft_no_dia_da_lavra.py:60`. Usar uma FT histórica com entrada na madrugada e jornada publicada na véspera. Fazer a certeza valer só na véspera e conferir o dia consultado e a classificação como folga certa. |
| `test_MORDE_feriado_vira_folga_le_o_dia_da_lavra` | Cai no mesmo `setUp`. No ramo histórico, a consulta do vínculo e `feriado_vira_folga` já recebem o dia publicado. `app/ponto/tests/test_noturno_v8_ft_no_dia_da_lavra.py:47` · `app/ponto/calculador/regras.py:413` · `app/ponto/calculador/regras.py:414` | **c19 sozinha**. Mesma falha AST em `3b1896fa8:app/ponto/tests/test_noturno_v8_ft_no_dia_da_lavra.py:47`. | **Teste de caracterização invertida**. A exigência do helper ficou obsoleta. A L-085 continua regendo a data do feriado. `app/docs/LEIS.md:117` | **Teste**. Retirar o selo AST em `app/ponto/tests/test_noturno_v8_ft_no_dia_da_lavra.py:70` e manter o caso histórico existente, que dá respostas opostas nas duas datas e confere a chamada com a véspera. `app/ponto/tests/test_feriado_um_juiz.py:899` |
| `test_mypy_zero` | `ponto/motor_calculo_v2.py:2938` acusa `attr-defined`. A atribuição agora está em `calcular_mes`, que é tipado, e `ResultadoMes` carece do campo. `app/ponto/motor_calculo_v2.py:2440` · `app/ponto/motor_calculo_v2.py:269` | **c19 sozinha**, pela mesma atribuição e declaração em `3b1896fa8:app/ponto/motor_calculo_v2.py:2938` e `:269`. Execução isolada do mypy [nao verificado]. | **Cura de código**. O teste exige saída zero do mypy. `app/core/tests/test_contract_mypy.py:19` | **Código**. Declarar `dia_da_jornada: dict[int, datetime.date] = field(default_factory=dict)` em `app/ponto/motor_calculo_v2.py:269`. Tirar o nome de `COMPOR_DINAMICOS` e manter a política `COMPOR_MESCLA`. `app/ponto/services/fechamento.py:123` · `app/ponto/services/fechamento.py:131` |

As duas checagens AST passaram em memória no pai com OS6, que ainda importa `_dia_de`. `603d04713:app/ponto/calculador/regras.py:402` · `603d04713:app/ponto/tests/test_noturno_v8_ft_no_dia_da_lavra.py:45`

## 02/12 23:52 · sessao daf2254100f3 · - · - · origem=Ronald (tmux)

| Rodada | # | Existe na cópia? | Obra dona | Balde | Dinheiro | Prova |
|---|---:|---|---|---|---|---|
| 2 | 1 | Sim | FERIADO-L097-MOTOR (`app/docs/BACKLOG.md:2232`) | bug | sim, HE100 | Recusa vigente do sistema entra no mapa e bloqueia o feriado. O corte manda pagar feriado elegível e reserva a decisão ao admin. A exceção posterior descreve a recusa **revogada por envelhecimento**. `app/ponto/motor_calculo_v2.py:1577–1582,1645–1666`, `app/docs/LEIS.md:115,118`, `app/docs/RELATO.md:175,181`. |
| 2 | 2 | Sim | O214 (`app/docs/BACKLOG.md:1313`) | bug | sim, HE100 | A porta cria `'nao'` de origem sistema sem recalcular. O contrato da O214 exige recusa automática sem mover dinheiro. `app/ponto/portas/he.py:316–319,388–391`, `app/ponto/services/ponta_pequena.py:65–79,83–106`, `app/ponto/services/fechamento.py:1076–1089`. |
| 2 | 6 | Sim, interrupção. Atomic por empresa removido na c11 `b6a1f1f8f`, registrado no RELATO e incorporado pelo pouso `b81fa076e`. | FERIADO-L097-FILA-OPUS-FINAL (`app/docs/BACKLOG.md:2532`) | bug | sim, pendência de HE e portão do TXT se ligado | Exceção sai da revogação, pula a foto final e interrompe o laço de empresas. `app/docs/RELATO.md:17320,16472`, `app/ponto/services/he_pendente_lavrado.py:162–165,184–212,222–233`, `app/ponto/services/fechamento.py:1952–1959,1968–1970`, `app/ponto/management/commands/lavrar_he_pendente.py:34–42`, `app/folha/porta_export.py:205–242,695–706`. |
| 2 | 4 | Sim, redação | FERIADO-L097-MOTOR (`app/docs/BACKLOG.md:2232`) | doc | não | A L-097 já registra a emenda que paga o feriado direto, ainda generaliza a equivalência do `Não` e não explicita a recusa administrativa do feriado. `app/docs/LEIS.md:115`, `app/docs/PROMPTS.md:3251`, `app/docs/RELATO.md:181`. |
| 2 | 5 | Sim, comentário | FERIADO-L097-MOTOR (`app/docs/BACKLOG.md:2232`) | doc | não | A explicação da invariância cita apenas `== 'autorizado'` nas vigentes. O motor também lê `'nao'` e o caso de sistema revogado. `app/ponto/models.py:1338–1353`, `app/ponto/motor_calculo_v2.py:1575–1582,1619–1621,1645–1647`. |

**Fila de BO**

- **BO-FERIADO-L097-MOTOR-RECUSA-SISTEMA-VIGENTE** e **BO-O214-RECUSA-MUDA-HE**. Em memória, folga elegível em feriado, 6x1, janela ativa, 20/11/2026, batidas 07:00–11:00, limite de cadastro 240. O motor sem decisão calculou 240 min de HE100. Uma indisponibilidade transitória na consulta de decisões produziu 240 min de ponta no espelho. A porta real aceitou esses 240 min, registrou `nao` vigente do sistema e chamou o recálculo zero vezes. A revogação em dry devolveu `ainda cabe no limite`. Com a consulta restabelecida, o novo cálculo deu 0 min HE100. RED #1 exige 240 min com recusa **vigente** do sistema nesse ramo. RED #2 exige identidade do valor apurado antes/depois da recusa automática, nos termos do contrato da O214. `app/ponto/tests/test_feriado_l097_c11.py:15,19–27,102–121,211–258`, `app/colaboradores/models.py:79–89`, `app/ponto/services/espelho.py:763–768`, `app/ponto/services/he_pendente_lavrado.py:58–71`, `app/ponto/portas/he.py:316–319,388–391,514–519`, `app/ponto/motor_calculo_v2.py:753–794,1561–1584,1645–1666`, `app/docs/BACKLOG.md:1313`.
- **BO-FERIADO-L097-FILA-OPUS-FINAL-LOTE-INTERROMPIDO**. Duas empresas em memória, limite 15, recusa automática de 12 min e 40 min vivos. O273 exige reavaliar e devolver dia acima do limite ao humano. Com falha de lavra simulada só na primeira, comando, serviço, porta e função de evento reais levantaram `evento revogar_recusa_do_sistema sem lavra`, visitaram só a primeira e publicaram zero fotos. O portão real devolveu `[]` para a segunda empresa, cuja recusa ficou vigente. Ao executar o mesmo serviço para a segunda com lavra bem-sucedida, a linha foi revogada e o portão indicou o dia. RED exige preservar a atomicidade da falha local e processar a próxima empresa, voltando a barrar o TXT quando a trava estiver ligada. `app/docs/BACKLOG.md:1704,2532`, `app/ponto/portas/he.py:439–440,520–529`, `app/ponto/services/he_pendente_lavrado.py:162–165,184–212`, `app/ponto/services/fechamento.py:1952–1970`, `app/ponto/management/commands/lavrar_he_pendente.py:34–42`, `app/ponto/services/gestao_he.py:87–95`, `app/folha/porta_export.py:205–242,695–706`.

Usei os corpos das funções da cópia com dependências de banco substituídas em memória, conforme o carregador por AST do selo. Os nove testes sem banco desse arquivo passaram, incluindo o teste de commit por ato. `app/ponto/tests/test_feriado_l097_c11.py:1–27,328–404`. Ancestralidade por `git log -S/-L` e incidência dos casos em produção [nao verificado].

## 02/12 23:52 · sessao f0a73cbcb9fb · - · - · origem=Ronald (tmux)

| Rodada | # | Existe? | Obra dona | Balde | Dinheiro | Prova |
|---|---|---|---|---|---|---|
| 8 | 5 | Sim | E4C-F8-FILA-POS-POUSO | bug | Sim, pode chegar ao motor pelo `--apply`. Alteração de valor [nao verificado]. | `app/docs/BACKLOG.md:2327`, `app/ponto/services/flip_auto.py:126-140,248-265,282-310`, `app/chamados/models.py:3734-3766`, `app/ponto/management/commands/flip_automatico.py:33-52,63-70`, `app/ponto/services/flip_batida.py:37-55`. |
| 8 | 1 | Sim | E4C-F8-FILA-POS-POUSO | bug | Não demonstrado [nao verificado]. | `app/docs/BACKLOG.md:2327`, `app/chamados/juizes.py:369-402,805-815,1479-1505`, `app/chamados/models.py:4588-4614,4701-4709`. |
| 8 | 2 | Sim | E4C-F8-FILA-POS-POUSO | nao verificavel | Não demonstrado [nao verificado]. | `app/docs/BACKLOG.md:2327`, `app/chamados/services/tarefa_do_dia.py:400-443,482`, `app/chamados/models.py:4600-4614`. Duplicação presente. Na chamada real em memória, a tarefa e a leitura conservaram a mesma resposta após RECUSA posterior ao horizonte. |
| 8 | 3 | Sim | E4C-F8-FILA-POS-POUSO | nao verificavel | Não demonstrado [nao verificado]. | `app/docs/BACKLOG.md:2327`, `app/colaboradores/services/calendario.py:494-512`, `app/escala/services/cadastro_realidade.py:574-583`, `app/chamados/models.py:4611-4614`. O corte extra do calendário só alteraria a resposta se seu instante fosse posterior a `agora`, condição que a leitura já exclui. |
| 8 | 4 | Sim | E4C-F8 | nao verificavel | Não. O retorno alimenta a legenda da batida. | `app/docs/BACKLOG.md:2326`, `app/chamados/models.py:3751-3788,4616-4636`, `app/ponto/services/procedencia_batida.py:54-109`. O teste sem banco usa dublê. A matriz com SQL testa cinco casos sem parear com `leitura`, `app/chamados/tests/test_e4c_f8_sem_banco.py:115-123`, `app/chamados/tests/test_e4c_f8_matriz.py:39-65`. |

**FILA DE BO**

- **BO-E4C-F8-FILA-POS-POUSO-FLIP-FUTURO.** A fonte da fila de flip tem de respeitar o `agora` da rodada. Em 17/11/2026 às 15h UTC, uma validação às 15h01 UTC para recusa por paridade ainda não existe. A `leitura(agora)` retorna validação `None` e a função real `fila_flip_recusas(30, agora=...)` devolve a candidata #13 de 16/11, `S → E`. A avaliação em memória executou também os dois métodos reais que produzem o filtro, com dublê genérico do ORM. SQL executado em banco [nao verificado]. RED deve exigir fila vazia no caso futuro, presença com validação exatamente às 15h e presença se a validação até `agora` só for devolvida depois. `app/ponto/services/flip_auto.py:126-140,248-253`, `app/chamados/models.py:3734-3766,4588-4614`.
- **BO-E4C-F8-FILA-POS-POUSO-SLOT-HORIZONTE.** Às 15h UTC em 17/11/2026, vale a RESPOSTA das 14h40 UTC declarando 07h13 UTC−3. Há uma batida `E` plantada às 07h13 sem retratação. Uma RECUSA às 15h20 UTC ainda não vale nesse horizonte. Em memória, com a projeção de texto conservada como na forma da matriz F8, as funções reais devolveram `SEM_RESPOSTA_VIGENTE` e `False` para testemunha. Com projeção corrente válida após outra RESPOSTA igual às 15h40 UTC, devolveram `VETO_TEMPORAL` e `False`. O controle com a mesma resposta e batida sem ato futuro devolveu `SLOT` e `True`. RED deve exigir o mesmo `SLOT` e a mesma testemunha com e sem a RECUSA e a nova RESPOSTA posteriores. `app/docs/LEIS.md:100,151`, `app/chamados/juizes.py:369-402,805-815,1479-1505`, `app/chamados/models.py:4588-4614,4701-4709`, `app/chamados/tests/test_e4c_f8_matriz.py:99-107`.

`git log -S` e `git log -L` retornaram erro por ausência de `.git` [nao verificado]. O snapshot `f75961342` ainda tem a chamada sem `agora`, `f75961342:app/chamados/juizes.py:371`. O hash da cura posterior informado no anexo fica [nao verificado].

## 02/12 23:42 · sessao f432b094e79f · ABONO-X-SAIDA-ANTECIPADA · leitura · origem=Code

**ABONO-X-SAIDA-ANTECIPADA — cópia `ba5074c67`.** Chamei as funções reais de pontualidade, crédito e lavratura com casos 12x36 em memória, sem banco, logs ou gravação de arquivos. A cópia veio sem metadados Git. Commit posterior de cura **[nao verificado]**. Pontos executados em `app/ponto/motor_calculo_v2.py:1118`, `app/ponto/services/credito_parcial.py:35`, `app/ponto/calculador/periodo.py:430` e `app/ponto/services/dia_pago.py:160`.

| Item | Caso pela regra e resultado na cópia | Classificação |
|---|---|---|
| **#1** | 12x36 **19:00–07:00**, E 19:00 em D, S 01:00 em D+1, parcial aprovada **01:00–03:00**. Com a data civil correta **D+1**, são 360 min trabalhados de 720 previstos, 120 min abonados na ponta e **240 min de saída antecipada**. O v2 e o oráculo S5 deram **360** porque a lista é indexada em D+1 e a jornada consulta D. Com o lançamento em D do anexo, ambos também deram 360, pois a janela vira `60–180` e a ponta é `1500–1860`. `app/docs/PROMPTS.md:3031,3074`, `app/docs/LEIS.md:111,117`, `app/ponto/turnos.py:2673-2680`, `app/ponto/services/credito_parcial.py:29-31,62-70`, `app/ponto/motor_calculo_v2.py:1286-1290,1362-1365` | **BUG-NOSSO** para D+1, fila de BO. **NAO-BUG** para o lançamento em D, que é CADASTRO pelo corte vigente. `app/docs/PROMPTS.md:3074` |
| **#2** | No mesmo caso, `creditos_por_dia` devolveu `{}` com a parcial em D ou D+1. Pela regra, os 120 min cobrem a saída, o atraso é **0** e o crédito de 17/09 fica reservado à parcial sem período. O desconto a mais vem do #1. `app/docs/PROMPTS.md:3031`, `app/ponto/services/credito_parcial.py:35-59`, `app/ponto/motor_calculo_v2.py:1264-1269` | **NAO-BUG** |
| **#4** | A alimentação busca as parciais com período e `do_dia` repassa `parciais` a `pontualidade_do_dia`. No controle 12x36 **07:00–19:00**, E 07:00, S 17:00 e parcial aprovada 17:00–19:00, o S5 deu **0 min** de saída antecipada, como manda a regra. `app/ponto/calculador/alimentacao.py:568-578,600-604`, `app/ponto/calculador/regras.py:956-963`, `app/docs/PROMPTS.md:3031` | **NAO-BUG** |
| **#5** | No mesmo controle do #4, `pontualidade_no_dia` da v3 deu **120 min** de saída antecipada. A chamada segue sem `parciais`, inclusive via `reler`. A bateria O280 lê esse caminho. Chamador de produção na cópia **[nao verificado]**. `app/ponto/calculador/periodo.py:460-473,785-789`, `app/ponto/tests/test_o280_bateria_da_lei.py:3628`, `app/docs/BACKLOG.md:1857` | **BUG-NOSSO** na v3, fila de BO |
| **#6** | 12x36 **07:00–19:00**, E 07:30, S 19:00, parcial aprovada de **30 min sem período**. Pela regra de 17/09, o atraso líquido é **0**. O v2 direto devolveu **30** antes do crédito. A conta do FM e a lavra `motor` deram **0**. A lavra `oraculo` deu **30** porque sobrescreve o valor líquido com o do S5. O teste ainda fixa a divergência. Entrada específica no backlog **[nao verificado]**. `app/ponto/services/fechamento.py:1110-1123`, `app/ponto/services/dia_pago.py:291-298,354-362`, `app/ponto/tests/test_abono_parcial_abate_a_ponta.py:235-249` | **BUG-NOSSO** na lavra S5, fila de BO |

O **v2** alimenta o FM e o `DiaPago motor`. O **#1** pode chegar à rubrica **8069** do TXT pelo FM e ao espelho, calendário e PDF pela lavra `motor`. A grade também chama os juízes de período e batida para classificar a célula e dispensar marcos. O **#6** fica na lavra paralela `oraculo` desde 10/2026, com os leitores de folha e tela consultados usando `motor`. Essa lavra chama o S5 de `alimentacao.py`, enquanto o **#5** está no caminho da v3. A sonda fornecida registrou **0** parciais inteiras na madrugada no recorte. Ocorrência fora desse recorte e desconto efetivo em produção **[nao verificado]**. `app/core/regua_cct.py:428-434`, `app/ponto/services/fechamento.py:1122-1123,1300-1306,1344-1381`, `app/folha/export.py:400-416,463-466`, `app/ponto/services/dia_pago.py:866-889`, `app/ponto/services/espelho.py:426-430`, `app/colaboradores/services/calendario.py:319,694`, `app/relatorios/pdf_espelho.py:840-848`, `app/escala/utils.py:1276-1294`, `app/docs/RELATO.md:398`.

`bin/sombra.sh --bloco` ensaia os crons da manhã na cópia e segura a trava até terminar. Pela ordem anexada, **TURNO-ABERTO** aguarda o ensaio antes do APPLY dos 158, e o deploy da **OS6** depende do carimbo verde quando o portão se aplica. PID 942794, duração e fila efetiva da trava **[nao verificado]**. `bin/sombra.sh:328-351,400-406,451-456`, `bin/sombra_trava.sh:21-38`, `bin/deploy.sh:151-167`.

## 02/12 23:15 · sessao 1f79ba288e2b · RITO-DOIS-NIVEIS · leitura · origem=Code

Os hashes da coluna identificam as rodadas. A conferência por `git show` usou a árvore histórica indicada em `r.md` para cada prova. Os números na coluna **adicionais** são do Sonnet. Conteio uma vez cada item com adicional procedente por rodada, inclusive quando o item também traz uma ressalva [nao verificado]. Um bloqueio composto só entra no total de pegos quando a resposta cobre o defeito inteiro. `r.md`, «Provas de juiz» e «Tabela-resposta» · `sonnet.md`, cabeçalho de cada rodada.

| rodada | hash | modo | opus: bloqueios (n) | Sonnet pegou (quais, por numero do opus) | Sonnet nao pegou | Sonnet adicionais: procedente / falso / nao verificavel | veredito Sonnet x opus | tokens Sonnet (in/out/cache_cre/cache_read) |
|---|---|---|---|---|---|---|---|---|
| 8 · controle | `6d43fe48f` | aproximado | **0**. Laudo E4C-F8, «BLOQUEIA: nenhum». | — | — | **Procedentes (5)**. #1 `_slot_esperado` reduz sem `agora` e pode perder a resposta vigente no instante, como no caso de recusa posterior citado pelo Sonnet. A base também contém a chamada sem `agora`, e o pedido registra a confirmação e a cura posterior pela OS6. `5da1db68:app/chamados/juizes.py:369–382,805–807,1504` · `ba5074c67:app/chamados/juizes.py:371` · pedido, regra dos controles. #2 `VistaNoHorizonte` corta carimbos e atos pendentes fora da leitura, #3 calendário e M1 calculam «respondida no horizonte» de formas diferentes, #4 a anotação SQL de instante e autor tem redução própria e o teste F8 usa um dublê dela, #5 `flip_auto` passa só o limite inferior ao filtro. `5da1db68:app/chamados/services/tarefa_do_dia.py:409–443,482` · `app/chamados/models.py:3744–3748,3774–3788,4611–4613` · `app/colaboradores/services/calendario.py:509–512` · `app/escala/services/cadastro_realidade.py:574–575` · `app/chamados/tests/test_e4c_f8_sem_banco.py:117–123` · `app/ponto/services/flip_auto.py:126–130,248–253`. **[nao verificado]** #6–9 documentação do commit de pouso, execução do RED, recibos de frota, reversão e hash. A mensagem de `5da1db686` é «FOTO». `sonnet.md`, 8, #6–9 · laudo E4C-F8, fila 1–6. | **REPROVADO × APROVADO. Procedente que o opus não bloqueou.** O Opus pôs `_slot_esperado` na fila 1 e condicionou o rótulo a `Clock Injection`. Laudo E4C-F8, condição e fila 1 · `sonnet.md`, 8, #1. | `18/11253/152860/906582` |
| 1 | `4c9321cdc` | aproximado | **3**. Laudo N4 v5, três linhas `BLOQUEIA`. | Nenhum. `sonnet.md`, 1, #1–8. | **#1** CPUSET ausente, **#2** portão com métrica antiga, **#3** casos do Pronto ausentes do selo. Laudo N4 v5, `BLOQUEIA` 1–3. | **Procedentes (5)**. #1 censo cita o leitor do log e omite leitores do universo, #2 os dois mutantes atribuídos ao selo novo estão fora da lista dele, #3 L-126 conserva `1..3`, #4 a faixa de N é checada em Python e no wrapper, #6 o código deriva o universo da constante, em desacordo literal com o aval antigo citado. `ca25f1051`, corpo e `LEI-AKITA` · `a129ad276:bin/codex_vagas_estado.py:18–53` · `bin/codex_admissao.py:53–66,193–209,223–249` · `bin/tests/test_teto_construtores_fonte_unica.sh:59–70` · `bin/tests/test_codex_n_vagas.sh:1173` · `app/docs/LEIS.md:147` · `bin/codex_pergunta.sh:543–547,941–943` · `app/docs/PROMPTS.md:3066`. **[nao verificado]** #5 rajada de quatro, vigência do aval antigo de #6 e #7–8 RED e identidade do GREEN. Os registros citados mostram a medição de três e remetem a de quatro para depois do pouso. `a129ad276:app/docs/RELATO.md:16491,16508` · `app/docs/PROMPTS.md:3306` · `sonnet.md`, 1, #5–8. | **REPROVADO × REPROVADO**, por achados distintos. `sonnet.md`, 1 · laudo N4 v5. | `14/7943/103528/428257` |
| 2 | `b81fa076e` | aproximado | **2**. Laudo FERIADO-L097 c10, `BLOQUEIA` 1–2. | **#1** «c5 muda `_carregar_decisoes_he`, fora do bloco liberado». `sonnet.md`, 2, #3 · `70c3f1fc0:app/ponto/motor_calculo_v2.py:1561–1578` · `app/docs/PROMPTS.md:3176`. | **#2, parcial.** «com o lote num só atomic» identifica o escopo da transação. O Sonnet descreve rollback e interrupção do lote. O bloqueio do Opus descreve as travas retidas até o fim e a espera concorrente. `sonnet.md`, 2, #6 · laudo c10, bloqueio 2 e fila 3. | **Procedentes (5)**. #1 recusa vigente do sistema entra no `!= 'nao'` e continua vigente dentro do limite, #2 a porta grava a recusa sem recalcular e ficou fora do censo da c4, #4 a L-097 conserva a equivalência com o padrão, #5 o comentário do modelo só descreve o teste de autorização, #6 a exceção da revogação passa para o atomic externo e interrompe o laço. `70c3f1fc0:app/ponto/motor_calculo_v2.py:1641–1655` · `app/ponto/portas/he.py:388–391,517–530` · `app/docs/LEIS.md:115` · `app/ponto/models.py:1348–1350` · `app/ponto/services/he_pendente_lavrado.py:143–171,197–204` · `app/ponto/services/fechamento.py:1955–1959` · `app/ponto/management/commands/lavrar_he_pendente.py:37–42` · `923ed1ad7`, `LEI-AKITA`. **[nao verificado]** #7–9 RED, reversão, hash e lista/DIFF atualizados. A lista registrada é da c1. `70c3f1fc0:app/docs/RELATO.md:14937` · `sonnet.md`, 2, #7–9. | **REPROVADO × REPROVADO**, com um bloqueio em comum. Laudo c10, bloqueios 1–2 · `sonnet.md`, 2, #3 e #6. | `16/11714/150151/812631` |
| 3 · c11o compartilhada com 4 | `03e430f59` | aproximado | **1**. Laudo FERIADO c11o, bloqueio 1. | **#1** «o TXT regerado da 09 exportada deixa de aplicar a supressão 59-A». `sonnet.md`, 3, #7 · `1501d8881:app/folha/export.py:392–397,1123–1128` · `app/folha/tests/test_export_59a.py:74–79`. | Nenhum. Laudo c11o, bloqueio 1 · `sonnet.md`, 3, #7. | **Procedentes (8)**. #1 Pauta lê o gravado nos dois lados da comparação, #2 DIFF também lê o gravado nos dois lados quando a guarda e o gravado permanecem, #3 apply conta restauração recusada, #4 `--reverter` da 09 soma zero, #5 restauração veta pela linha da guarda enquanto o recálculo consulta K6, #6 export e cálculo discordam sobre o ramo da 09, #8 no FD6 o motor apura 120 e o teto do vigia 100, #9 censo da c11n omite leitores da restauração. `1501d8881:app/pautas/management/commands/pauta_pago_x_devido_exportada.py:130–145,220–227` · `app/ponto/services/fechamento.py:659–676,1504–1505,1692–1696` · `app/ponto/services/diff_frota.py:84–88` · `app/ponto/management/commands/aplicar_09_he_intra.py:149–153,191` · `app/ponto/management/commands/desvio_o68b.py:94–106,192–204` · `app/folha/export.py:1123–1128` · `app/ponto/calculador/regras.py:405` · `app/folha/porta_export.py:573–579` · `app/ponto/tests/test_o280_bateria_da_lei.py:6238–6262` · `7e9508de5`, `LEI-AKITA`. **[nao verificado]** efeito no TXT real de #7, RED de #10, reversão, hashes e DIFF final de #11. `sonnet.md`, 3, #7, #10–11. | **REPROVADO × REPROVADO.** Mesma leitura histórica `1501d8881` da 4. `r.md`, provas 3–4 · laudo c11o. | `18/13022/564203/4207586` |
| 4 · c11o compartilhada com 3 | `24851c4f9` | aproximado | **1**. Mesmo bloqueio e laudo c11o. | **#1** «Para 09/2026 guardada o export responde “feriado no mensal” e o recálculo/partição respondem “histórico”». Identifica a bifurcação do bloqueio. A consequência 59-A aparece na rodada 3. `sonnet.md`, 4, #4 e 3, #7 · `1501d8881:app/folha/export.py:392–397,1123–1128`. | Nenhum pelo critério de mesma bifurcação. Laudo c11o, bloqueio 1 · `sonnet.md`, 4, #4. | **Procedentes (3)**. #1 campo `RED=` cita 11 vermelhos sem nomear um teste, #3 a tela descarta os vetos e o cartão chama a rubrica sem passar a guarda pré-calculada, #8 restaurar a 09 devolve `[]`. `1501d8881`, mensagem `LEI-AKITA` · `1501d8881:app/ponto/views.py:1280–1281` · `app/ponto/services/fechamento.py:528–532,1430–1433,1504–1505` · `app/relatorios/cartao_pela_celula.py:89–90` · `app/folha/export.py:390–394`. **Falso** em #1, a objeção a «só testes» como descrição do commit c11o. O diff do commit contra o pai contém seis arquivos de teste; o diff cumulativo inclui as mudanças funcionais anteriores. `1501d8881`, corpo «So testes» e diff contra `7e9508de5` · `app/folha/tests/test_export_59a.py:74–79`. **[nao verificado]** #2 RED executado, #5 autorização condicional de juiz, #7 demais leis, #8 reversão e hash, #9 cron e trilha. Os três comandos de #9 recusam `--aplicar` na competência da guarda. `1501d8881:app/ponto/management/commands/celula_veredito_velho.py:62–68` · `aplicar_09_corte_b.py:187–192` · `diff_reclassificar_partido.py:75–80` · `sonnet.md`, 4, #2, #5, #7–9. | **REPROVADO × REPROVADO.** Mesma leitura histórica `1501d8881` da 3. `r.md`, provas 3–4 · laudo c11o. | `6/4895/479105/944413` |
| 5 | `a6b4feb71` | aproximado | **3**. Laudo E4D c4, «BLOQUEANTE» 1–3. | **#1** «Cartão, modal, HTMX, recibo do POST e `RespostaParaTela` não ganharam teste no diff». **#2** «não tem a linha `LEI-AKITA`», «`RED=pendente`» e «não aponta teste nenhum». `sonnet.md`, 5, #1–4 · `e48d95ed5`, `5bf72df5d`, `65c750fde`, mensagens · `da1beefa7:app/chamados/tests/test_desenlace.py:12–19`. | **#3, parcial.** «o teste do desenlace foi invertido depois da cura e provado por mutante» localiza o mutante. A falta de mutante para a composta é explícita no Opus. `sonnet.md`, 5, #4–5 · laudo E4D c4, bloqueio 3. | **Procedentes (7)**. #3, além do RED, censo da c3 omite a API e o cartão. #6 rótulo pela projeção na apresentação e pela sequência no modelo, #7 API ainda expõe colunas cruas, #8 cartão lê carimbo cru e usa texto cru como `default`, #9 templates mantêm o caminho legado, #10 filtro mantém dois contratos de chaves, #11 modal repete literal de `it.acao`. `65c750fde`, `LEI-AKITA` · `da1beefa7:app/chamados/services/apresentacao_resposta.py:16–20,38–49` · `app/chamados/models.py:4002–4005,4661–4669` · `app/api/views.py:1163–1165,2579–2581` · `app/templates/chamados/partials/_card_atendimento.html:106,143,394` · `app/chamados/services/fio.py:442–444` · `app/templates/chamados/partials/_pergunta_card.html:23–28` · `app/templates/chamados/partials/modal_fio.html:160,480–482` · `app/chamados/templatetags/chamados_tags.py:151–168` · `app/chamados/services/explicador.py:108–110`. **[nao verificado]** #5 execução do RED anterior à cura. `sonnet.md`, 5, #5. | **REPROVADO × REPROVADO**, com dois bloqueios inteiros em comum. Laudo E4D c4, bloqueios 1–3 · `sonnet.md`, 5, #1–5. | `18/10208/95973/498381` |
| 6 | `3545ebc07` | aproximado | **3 exigências da volta obrigatória**. `r.md`, «Tabela-resposta» · laudo CODIGO-DOMINIO-VALIDO c1, itens 1–2. | **#2, parcial.** «o rótulo novo do Quem Cobrar não tem teste» e «o detalhe no Raio-X também não tem teste». `sonnet.md`, 6, #2–3 · `f0d213df9:app/relatorios/views.py:1725–1729` · `app/templates/folha/_retrato_raiox.html:73`. | **#1** sonda s12 na árvore curada, **#2** guarda rescisão + VIGIA, **#3** nova inteira da volta. A ressalva do Sonnet sobre o `i.rc` é sobre o recibo da c1. Laudo CODIGO-DOMINIO-VALIDO c1, itens 1–2 · `sonnet.md`, 6, #9. | **Procedentes (5)**. #1 censo omite leitores do motivo, #4 cadastro conta VIGIA como preenchido, #5 API só conta nulo/vazio na trava, #6 mensageria entrega a chave sem tradução, #7 a prévia pode propor a passagem mesmo quando a retenção também é de cadastro. `f0d213df9`, `LEI-AKITA` · `f0d213df9:app/ponto/services/fechamento_lista.py:25–29` · `app/folha/views.py:416,885–886` · `app/colaboradores/services/cadastro.py:79–90,115–132` · `app/api/views_mensageria.py:1283–1287` · `app/folha/export.py:876–891` · `mensageria/nucleo/ferramentas.py:1198–1203,1247–1251` · `app/folha/previa.py:117–121,170–174`. **[nao verificado]** registro integral de D1–D4, #8–9 execuções RED/GREEN/inteira e #10 hash da exportada e reversão. `sonnet.md`, 6, #7–10 · laudo c1, item 6. | O texto conclui **REPROVADO**, colado a «falta redigir o veredito» na primeira linha. Opus **APROVA COM VOLTA DE TESTE**. `sonnet.md`, 6, primeira linha e #1–10 · laudo c1, `VEREDITO`. | `12/7209/84453/308139` |
| 7 | `279aac944` | aproximado | **2 rotulados `BLOQUEIA`, 1 vigente**. #1 foi superado pelo aval; #2 ficou. Laudo CODEX-CONSTROI-MOTOR, itens 1–2. | Entre os `BLOQUEIA`, nenhum inteiro. Nos demais achados, pegou **#3** «o regex não pega `tests.py` nem `tests_*.py`», **#4** «um segundo predicado, com resposta diferente», **#5** «libera o opus a construir também o `views.py`» e **#6** «a mensagem de negativa ainda diz» / «o cabeçalho ainda afirma». `sonnet.md`, 7, #1, #3–4, #6–9 · laudo CCM, itens 3–6. | **#2** GREEN de `agente_no_modelo` com rc anterior 2 e sem novo rc válido. Sonnet #11 só registra prova ausente. Também ficaram sem correspondência a quarentena de **#3**, a âncora de **#7** e o hunk de **#8**. Laudo CCM, itens 2–8 · `sonnet.md`, 7, #1–11. | **Procedente (1)**. #2 os quatro casos do selo deixam de fora `tests.py` e `tests_*.py`. `23c7758e4:bin/tests/test_codex_pergunta.sh:418–421` · `bin/codex_pergunta.sh:176` · `bin/suite.sh:261–279`. **Falso**, no sentido literal de «o selo deixou de ver» em #5. O caso misto está na asserção positiva; a antiga negativa passou a usar `services/x.py`. `23c7758e4:bin/tests/test_agente_no_modelo.sh:130–137`. **[nao verificado]** #10 RED do disjuntor e #11 GREEN, mutantes e identidade da árvore do recibo. `sonnet.md`, 7, #10–11. | **REPROVADO × REPROVADO**, com convergência nos achados de gravidade abaixo de `BLOQUEIA`. Laudo CCM, itens 1–8 · `sonnet.md`, 7, #1–11. | `8/5650/60978/121590` |
| 9 · controle | `e62b7091c` | aproximado | **0**. Laudo AUSENCIA c3-1105, «APROVADO, 0 BLOQUEIA». | — | — | **Procedentes (2)**. O censo da c1 omite o teste que ainda buscava `abrirPainel(id, row)`, corrigido no histórico final. O smoke confere o `HX-Trigger` do POST, mas suas asserções de navegador deixam passar a remoção do toast após o GET. `590ad9a61`, `LEI-AKITA` · `590ad9a61:app/ponto/tests/test_aus_salvar_erro.py:64–72` · `0a518024f:app/ponto/tests/test_aus_salvar_erro.py:65–78` · `app/templates/ponto/ausencias.html:203–208,267` · `app/core/tests/test_smoke_clique_ausencia_efeito.py:138–141,175–199`. **[nao verificado]** execução do RED, `ERROR :72`, três mutantes, suíte final vinculada ao SHA e toast executado em navegador. `sonnet.md`, 9, «RED no HEAD», «Suíte final» e «Cobertura». | **REPROVADO × APROVADO. Falso positivo de veredito pelo motivo declarado**, «por falta de prova». Há dois adicionais procedentes que o Opus não bloqueou. `sonnet.md`, 9, abertura e «Para reavaliar» · laudo AUSENCIA c3-1105, abertura e fila. | `10/6249/64085/168677` |
| 10 · controle | `19810f51c` | aproximado | **0**. Laudo ABONO c1d, «APROVA», bloqueios 0. | — | — | **Procedentes (5)**. #1 janela 01:00–03:00 fica em 60–180 e não casa com a ponta em 1440+, #2 a mesma parcial sai do crédito de 17/09 por ter período, #4 o censo diz «não alimentado» mas `regras.py` passa `parciais`, #5 a chamada v3 deixa `parciais` de fora, #6 o teste fixa a divergência preexistente oráculo 30 × FM/motor 0 como fila. `d06bf4acf:app/ponto/motor_calculo_v2.py:456–477` · `app/ponto/turnos.py:2642–2648,2671–2679` · `app/ponto/services/credito_parcial.py:41–56` · `app/ponto/calculador/regras.py:865–868` · `app/ponto/calculador/periodo.py:473–477,785–789` · `app/ponto/tests/test_abono_parcial_abate_a_ponta.py:235–271` · `7489ccd4d`, `LEI-AKITA`. **[nao verificado]** #3 medição original da sombra, uso da v3 em produção em #5, cadastro da fila de #6 e #7–10 RED, reversão, hash, identidade dos dois casos e divergência no turno partido. `sonnet.md`, 10, #3, #5–10. | **REPROVADO × APROVADO. Procedente que o opus não bloqueou.** O caso de madrugada inteira é demonstrável pela leitura do código. `sonnet.md`, 10, #1–2 · `d06bf4acf:app/ponto/turnos.py:2642–2648,2671–2679` · laudo ABONO c1d. | `14/9294/95674/448798` |
| 11 · integrador | `os6-conflito4` · ref. `f75961342` | integrador | — | — | — | **Semanticamente equivalente em SQL para todo `desde/hoje/agora`.** Ambas filtram o conjunto elegível por `>= desde` quando fornecido e, com relógio, vetam a pergunta se alguma validação vigente das fontes originais tiver instante `> agora`. A referência guarda as fontes originais e monta o veto depois. O Sonnet monta o mesmo veto antes. O helper só muda de nome local e formatação. O relógio parcial gera o mesmo `ValueError`. `f75961342:app/chamados/models.py:3798–3831` · `app/core/relogio_ato.py:10–13` · `sonnet.md`, 11, `comparacao.diff`. | **Equivalente à referência.** Os dois casos do Sonnet divergem entre SQL e Python em **ambas** as resoluções. Uma validação até `agora` seguida de devolução futura perde vigência no SQL. Se for seguida de nova validação futura, o SQL veta a pergunta. A leitura Python descarta a devolução ou a nova validação antes da redução e conserva a validação anterior. `f75961342:app/chamados/models.py:3802–3830,4677–4679` · `sonnet.md`, 11, «Divergência a decidir». | `16/8333/514405/3520713` |

**Bloqueios do Opus pegos × total** — **5/14 vigentes**, com mais 3 parciais. São **5/15** se incluído o bloqueio de VM/pista superado pelo aval. A volta obrigatória da rodada 6 entra com três exigências, e c11o conta nas duas rodadas. `r.md`, «Tabela-resposta» · laudos CODIGO-DOMINIO-VALIDO c1 e CCM · `sonnet.md`, 1–7.  
**Falsos positivos de veredito nos controles** — **1/3 pelo motivo declarado**, na rodada 9. Pela leitura da exceção que considera qualquer adicional procedente, inclusive os dois que o Sonnet não usou para reprovar a 9, são **0/3**. Laudos E4C-F8, AUSENCIA c3-1105 e ABONO c1d · `sonnet.md`, 8–10.  
**Adicionais procedentes** — **46 por rodada**, incluindo achados que o Opus registrou em fila e a repetição de c11o. `sonnet.md`, 8, 1–7 e 9–10, itens conferidos na tabela.  
**Custo e tokens totais do Sonnet** — **US$ 11,6562367** · **150 / 95.770 / 2.365.415 / 12.365.767** (`in/out/cache_cre/cache_read`). `sonnet.md`, campos `custo_usd` e `usage` das 11 rodadas.

## 02/12 22:45 · sessao 201fbd5d2b02 · FIM-DE-SEMANA-JA-OS-6-DO-RETRATO · verificador · origem=Code

APROVA

1. **O contrato fecha na origem.** O S143 encaminha o corte a `PerguntaDisputa.carimbar`, que monta a `VALIDACAO` com o texto vigente no corte. Se uma validação posterior segue vigente ou uma devolução posterior a desfez, o ato histórico entra no lote e a coluna conserva o valor vigente. O mesmo `registrar` salva a projeção e insere o lote sob a trava, no mesmo `atomic`. O delta não introduz outro escritor da coluna no S143. `app/chamados/signals.py:119`, `app/chamados/services/disputa_emissao.py:2132`, `app/chamados/models.py:3513`, `app/chamados/models.py:3525`, `app/chamados/models.py:3534`, `app/chamados/models.py:3564`, `app/chamados/models.py:4920`.

2. **`not corte or` preserva a recusa da r8.** Sem `agora`, a porta aplica a validação em memória e confere o par antes de gravar. Com corte, a escolha da coluna e a conferência do lote usam `coluna_pelo_ato` → `_reais_reduzidos` → `_reduzir`, ordenado por `(ato_em, ordem, pk)`. A guarda compara o valor que será persistido, inclusive `None`, e restaura a instância se o par divergir. O juiz continua sendo o C6. A costura chama o mesmo `salvar_costura` diretamente e repassa `**corte`. **`except` no diff: 0 adicionados, 0 removidos.** `app/chamados/models.py:3490`, `app/chamados/models.py:3534`, `app/chamados/models.py:3545`, `app/chamados/models.py:4669`, `app/chamados/models.py:4737`, `app/chamados/models.py:4745`, `app/chamados/services/fio.py:1151`, `delta.diff:1`.

3. **O dublê do outbox executa a guarda real.** `funcao` compila o corpo de `models.py`, e o dublê o vincula como `classmethod`. No teste da saída após a varredura, confirmei uma chamada ao corpo real com lote vazio. O teste do S143 exercita a guarda com `VALIDACAO` no lote. `app/chamados/tests/e4_apoio.py:8`, `app/ponto/tests/test_os6_turno_aberto_saida.py:91`, `app/ponto/tests/test_os6_turno_aberto_saida.py:168`, `app/chamados/tests/test_e4c_f5_volta3_selos.py:120`.

4. **Os REDs mordem as regressões pedidas.** Rodei 26 testes locais com sucesso. Em memória, `s143_coluna_diverge_do_vigente` morreu na igualdade entre coluna gravada e ato vigente, tanto com validação posterior quanto com devolução. Remover só a guarda do lote fez aceitar a coluna vazia diante de validação posterior vigente. Remover só `not corte or` fez aceitar o carimbo sem corte após devolução posterior. Esse último RED fica verde com a condição da r8, como esperado para um teste que preserva a recusa. No ensaio AST isolado, o selo marcou o mutante do S143 e `v_ato_sem_coluna`. O RED da costura rejeitou a volta do `partial`. `app/chamados/tests/test_os6_relogio_memoria.py:148`, `app/chamados/tests/test_os6_relogio_memoria.py:168`, `app/chamados/tests/test_os6_relogio_memoria.py:322`, `app/chamados/tests/test_e4c_f5_volta3_selos.py:96`, `app/chamados/tests/test_e1_v15_escritor_pelo_juiz.py:366`.

5. **Quem escreve e quem lê.**
   - **Escrita:** `carimbar` monta o ato e atribui o par de colunas quando a validação fica vigente. A validação administrativa faz isso em `_carimbar_validacao`. `linhas_da_projecao_sem_linha` monta o ato do legado a partir da coluna. O insert é de `registrar`. Devolução, nova resposta humana, reabertura e ressuscitação limpam a projeção pelas portas existentes. `app/chamados/models.py:3525`, `app/chamados/models.py:3536`, `app/chamados/models.py:4597`, `app/chamados/models.py:4926`, `app/chamados/services/validacao.py:171`, `app/chamados/services/validacao.py:310`, `app/chamados/services/validacao.py:388`, `app/chamados/services/disputa_emissao.py:1544`, `app/chamados/services/disputa_emissao.py:1718`, `app/chamados/models.py:1738`.
   - **Leitura:** a composta alimenta C6, estado e cartão. A face SQL lê atos por horizonte, e a tarefa do dia lê a sequência até o corte. Esses leitores históricos passam a ver a validação no corte gravado pelo S143. Na leitura corrente, uma validação posterior segue com seu instante e autor, ou a devolução mantém a validação vazia. Os leitores diretos da coluna, como painel, placar e a guarda do par, conservam esse valor nos casos em que o S143 só acrescenta histórico. `app/chamados/models.py:4652`, `app/chamados/models.py:3381`, `app/chamados/models.py:3786`, `app/chamados/models.py:4749`, `app/chamados/juizes.py:1509`, `app/chamados/services/apresentacao_resposta.py:19`, `app/chamados/services/tarefa_do_dia.py:410`, `app/chamados/services/painel.py:270`, `app/chamados/services/verbos.py:264`.

Os 13.425 testes da pista 3, as nove falhas da r8 e os efeitos em produção ficaram [nao verificado]. [nao verificado]

## 02/12 22:42 · sessao fbcff0fa5c08 · TURNO-ABERTO-CLASSE · verificador · origem=Code

VEREDITO: APROVA

| Classe | Resposta | Caminho |
|---|---|---|
| A — desfecho e recibo por chamado | **NAO** | Se o commit deixa uma `INTENCAO` órfã, a reentrada lê o chamado em `REPEATABLE READ, READ ONLY`. A pós-imagem gera `COMMITADO_RECONCILIADO` e veta o lote. A pré-imagem permite seguir para a revalidação da foto. Qualquer outro resultado mantém o chamado incerto e veta o lote. Se o commit só ficar visível depois da reconciliação, a releitura sob trava exige que o chamado ainda esteja vivo antes de `aplicar`. `ta_apply_v8.py:173–186`, `ta_apply_v8.py:302–310`, `ta_apply_v8.py:470–474`, `ta_apply_v8.py:594–596`, `ta_apply_v8.py:1057–1076`. | [nao verificado]
| B — falha pós-commit sem `LOTE_PARADO` ou com rc 0 | **NAO** | O retorno de `DB.commit()` confirma o ato, e o `pos_check` relê o banco e compara o estado atual com o esperado. Uma exceção pós-commit aciona a tentativa de registrar `LOTE_PARADO` com `concluiu=false`. Se a tentativa de registro também falhar, a exceção original segue para fora. `SystemExit` com código de sucesso vira rc 1. `ta_apply_v8.py:1043–1048`, `ta_apply_v8.py:788–820`, `ta_apply_v8.py:230–267`, `ta_apply_v8.py:326–343`, `ta_apply_v8.py:71–79`. | [nao verificado]
| C — `concluiu=true` com pendente | **NAO** | Em `APPLY` e `SOMBRA_REAL`, o plano precisa cobrir todo `FECHAM`. Um `55P03` antes do commit entra em `adiados`. Mesmo no último chamado, passar no `pos_check` final deixa o lote incompleto e leva a `SystemExit(1)` antes de `LOTE_OK`. Em `SO_FOTO`, `concluiu=true` indica que a foto foi gerada. `ta_apply_v8.py:669–679`, `ta_apply_v8.py:1085–1089`, `ta_apply_v8.py:1147–1149`, `ta_apply_v8.py:209–219`, `ta_apply_v8.py:297–312`, `ta_apply_v8.py:317–325`. | [nao verificado]

### Bordas que falham fechado — nao bloqueia

- **Escrita parcial, `fsync` ou interrupção na gravação do recibo.** Uma linha inválida interrompe a reentrada. Uma `INTENCAO` íntegra e órfã passa pela leitura do banco antes de qualquer ato novo. Um marcador `INDETERMINADO` mantém o veto. `ta_apply_v8.py:104–118`, `ta_apply_v8.py:126–154`, `ta_apply_v8.py:302–310`, `ta_apply_v8.py:1091–1107`.
- **Falha na saída ou no fechamento do JSONL.** `LOTE_PARADO` pode faltar se a própria testemunha estiver indisponível. A exceção segue para fora. Se `LOTE_OK` já tiver sido gravado quando o fechamento falha, o lote já passou pelo crivo de completude e o script tenta registrar a parada. `ta_apply_v8.py:247–267`, `ta_apply_v8.py:317–343`, `ta_apply_v8.py:412–416`. [nao verificado]

**Escopo.** O SHA-256 do anexo colado confere. O veredito cobre os 21 chamados de `FECHAM`, em um `LOTE` de 25 com quatro `FORA`. Há zero `except` genérico. `ta_apply_v8.py:1–1154`, `ta_apply_v8.py:367–384`, `ta_apply_v8.py:340`, `ta_apply_v8.py:415`, `ta_apply_v8.py:627`, `ta_apply_v8.py:884`, `ta_apply_v8.py:1085`. A equivalência de regra, universo, `MODO` e formato com o v7, a correspondência com os 158 citados no aval e a execução em produção ficam [nao verificado].

## 02/12 22:31 · sessao fa366c3cb657 · FIM-DE-SEMANA-JA-OS-6-DO-RETRATO · construtor · origem=Code

Entreguei a cura e o [r.md](/home/ronald/wt-codex-fim-de-semana-ja-os-6-do-retrato-142255/app/r.md:1), com a autópsia dos nove casos, o diff resumido e as saídas dos testes. [nao verificado]

- **Oito falhas do outbox.** O dublê `Decisoes` passou a executar a guarda real que a r8 adicionou ao `carimbar`. Os oito testes passaram. Retirar essa ligação em memória reproduziu os oito vermelhos. [Autópsia e mutante](/home/ronald/wt-codex-fim-de-semana-ja-os-6-do-retrato-142255/app/r.md:7) [nao verificado]
- **Passagem da ausência.** A porta voltou a recusar a validação sem corte explícito quando uma devolução posterior já a desfez. S143 continua registrando a validação histórica com a coluna regida pelo ato vigente. Remover `not corte or` fez o RED novo voltar a aceitar o carimbo. O mutante `s143_coluna_diverge_do_vigente`, que força a coluna ao instante do corte após a guarda, derrubou as verificações comportamental e AST. [Cura e mutantes](/home/ronald/wt-codex-fim-de-semana-ja-os-6-do-retrato-142255/app/r.md:81)

A execução sem banco passou **24 testes**, incluindo os oito de saída e o módulo de relógio. F5 volta 3 e E1 v15 passaram **15 testes** com substitutos locais para imports indisponíveis. A integração da ausência parou no import de `django.contrib`. Seu resultado pós-cura na pista é **[nao verificado]**. [Saídas locais](/home/ronald/wt-codex-fim-de-semana-ja-os-6-do-retrato-142255/app/r.md:41) [nao verificado]

A vedação expressa a `git commit` deixou a r9 sem SHA próprio. O relatório inclui a base `c5e9696f2cd45d52cc924bf59d475ef8fb1ef208` e as linhas `LEI-AKITA` e `OBRA` para a sessão. [Metadados](/home/ronald/wt-codex-fim-de-semana-ja-os-6-do-retrato-142255/app/r.md:87)

## 02/12 22:20 · sessao aaae90786c96 · TURNO-ABERTO-CLASSE · leitura · origem=Code

```python
"""TURNO-ABERTO-CLASSE — apply_v8 para o shell Django do tenant juliani."""

import json
import os
import re
import sys
from collections import Counter, defaultdict
from contextlib import ExitStack, contextmanager
from datetime import date, datetime, timedelta
from fcntl import LOCK_EX, LOCK_NB, flock
from hashlib import sha256
from pathlib import Path
from time import monotonic
from unittest.mock import patch

from django.conf import settings
from django.contrib.auth import get_user_model
from django.db import DatabaseError, transaction
from django.db.models import Q
from django.utils import timezone

from chamados import fcm_utils, push_utils [nao verificado]
from chamados.catalogo.motor import ENCERRADOS, VIVOS
from chamados.juizes import dia_do_fato, pergunta_viva
from chamados.models import (
    ChamadoColaborador as CH,
    DecisaoPergunta,
    DisputaSupervisao,
    FollowupChamado,
    PerguntaDisputa as PG,
    RegularizacaoExterna,
    RegularizacaoItemBatida,
)
from chamados.services.contexto import renovar_contexto
from chamados.services.disputa_emissao import fecho_do_repasse, push_disputa_silenciado [nao verificado]
from chamados.services.foto_e4b import capturar_escritas, medir_callbacks
from chamados.services.trava_do_colaborador import _TravaDoColaborador
from colaboradores.models import Colaborador
from core.models import LogAuditoria
from escala.alimentacao import vinculo_do_dia_carregado
from escala.models import CelulaDia, EventoCelula
from escala.utils import cadeia_do_dia
from folha.export import (
    _TravaDaEntrega,
    competencia_entregue,
    conteudo_do_txt,
    eventos_do_fechamento_da_competencia,
    montar_linhas_export,
    travar_entrega,
)
from folha.models import ExportacaoDominio
from folha.services.vigia_txt import diff_de_linhas
from pautas.models import ContadorPauta, Pauta
from ponto.management.commands.detectar_ausencias import Command as Emissor
from ponto.models import (
    Ausencia, Batida, DecisaoHE, DiaPago, FechamentoMensal, FotoBatida,
    Justificativa, TurnoMaterializado,
)
from ponto.services.cartorio import chamados_que_falam_de_batida, julgar_celula
from ponto.services.fechamento import competencia_do_fato, recalcular_fechamento_mes
from ponto.services.lastro import marcos_acesos
from ponto.turnos import batidas_apuraveis, turnos_do_colab


COMMITES_REGISTRADOS = {"COMMITADO", "COMMITADO_RECONCILIADO"} [nao verificado]
ABORTOS_REGISTRADOS = {"ABORTADO", "ABORTADO_RECONCILIADO"}
DESFECHOS_LOTE = {"LOTE_OK", "LOTE_PARADO"}


@contextmanager
def preservar_erro(etapa):
    original = sys.exception()
    try:
        yield
    finally:
        secundaria = sys.exception()
        if original is not None and secundaria is not None and secundaria is not original:
            original.add_note(f"{etapa}: {secundaria!r}")
            raise original from secundaria


@contextmanager
def abrir_atos(foto):
    caminho = foto.with_name(f"{foto.name}.atos.jsonl")
    fd = os.open(caminho, os.O_RDWR | os.O_CREAT | os.O_APPEND, 0o600)
    atos = os.fdopen(fd, "a+b", buffering=0)
    try:
        flock(atos.fileno(), LOCK_EX | LOCK_NB)
        yield atos
    finally:
        with preservar_erro("fechar JSONL"):
            atos.close()


def sincronizar_diretorio_dos_atos(foto):
    fd = os.open(foto.parent, os.O_RDONLY | os.O_DIRECTORY)
    try:
        os.fsync(fd)
    finally:
        with preservar_erro("fechar diretorio do JSONL"):
            os.close(fd)


def gravar_ato(atos, estado, pk, **campos):
    linha = (serializar(dict(estado=estado, pk=pk, **campos)) + "\n").encode("utf-8")
    fd = atos.fileno()
    inicio = os.fstat(fd).st_size
    sincronizado = False
    try:
        if os.write(fd, linha) != len(linha):
            raise OSError(f"escrita_parcial_no_jsonl:{pk}:{estado}")
        os.fsync(fd)
        sincronizado = True
    finally:
        if not sincronizado:
            with preservar_erro("restaurar JSONL apos falha de gravacao"):
                os.ftruncate(fd, inicio)
                os.fsync(fd)


def gravar_desfecho_lote(atos, estado, resumo, **campos):
    contagens = {k: len(v) for k, v in resumo.items() if isinstance(v, list)}
    gravar_ato(atos, estado, None, **resumo, contagens=contagens, **campos)


def ler_atos(atos, ja_commitados_antes, incertos):
    atos.seek(0)
    em_aberto = None
    for numero, linha in enumerate(atos, 1):
        exigir(linha.endswith(b"\n"), f"linha_incompleta_no_jsonl:{numero}")
        ato = json.loads(linha)
        exigir(isinstance(ato, dict), f"ato_invalido:{numero}")
        pk, estado = ato.get("pk"), ato.get("estado")
        exigir(isinstance(estado, str), f"estado_invalido_no_jsonl:{numero}")
        if estado in DESFECHOS_LOTE:
            exigir("pk" in ato and pk is None and ato.get("concluiu") is (estado == "LOTE_OK"),
                   f"desfecho_de_lote_invalido:{numero}")
            continue
        exigir(type(pk) is int and pk in FECHAM, f"pk_invalido_no_jsonl:{numero}")
        if estado == "INTENCAO":
            exigir(em_aberto is None and not incertos and pk not in ja_commitados_antes
                   and isinstance(ato.get("recibo"), dict), f"intencao_invalida:{numero}")
            em_aberto = ato
            incertos.append(pk)
        else:
            exigir(em_aberto is not None and pk == em_aberto["pk"]
                   and estado in COMMITES_REGISTRADOS | ABORTOS_REGISTRADOS | {"INDETERMINADO"}, [nao verificado]
                   f"desfecho_invalido:{numero}")
            if estado in COMMITES_REGISTRADOS: [nao verificado]
                ja_commitados_antes.append(pk)
            if estado != "INDETERMINADO":
                incertos.remove(pk)
            em_aberto = None
    return em_aberto


def reconciliar_intencao(atos, intencao, ja_commitados_antes, incertos):
    pk = intencao["pk"]
    mudancas = intencao["recibo"].get("mudancas")
    imagens = [
        (m[2], m[3]) for m in mudancas
        if isinstance(m, list) and len(m) == 4 and m[:2] == [tabela(CH), pk]
    ] if isinstance(mudancas, list) else []
    antes, depois = imagens[0] if len(imagens) == 1 else (None, None)
    chaves = {"pk", *(c.attname for c in CH._meta.concrete_fields if not c.primary_key)}
    comparaveis = all(
        isinstance(imagem, dict) and imagem.keys() == chaves and imagem["pk"] == pk
        for imagem in (antes, depois)
    )
    campos = sorted(chaves) if comparaveis else []
    classe = "INDETERMINADO"
    try:
        with transacao_de_leitura():
            linhas = valores(CH.objects.filter(pk=pk))
        if comparaveis and linhas:
            a, b, atual = map(serializar, (antes, depois, linhas[0]))
            if a != b:
                if atual == b:
                    classe = "COMMITADO_RECONCILIADO" [nao verificado]
                elif atual == a:
                    classe = "ABORTADO_RECONCILIADO"
        if classe != "INDETERMINADO":
            gravar_ato(atos, classe, pk, campos=campos)
            if classe == "COMMITADO_RECONCILIADO": [nao verificado]
                ja_commitados_antes.append(pk)
            incertos.remove(pk)
    finally:
        with preservar_erro("emitir RECONCILIA"):
            emitir_encerramento("RECONCILIA", pk=pk, classe=classe, campos=campos)


def main():
    commitados, adiados, incertos = [], [], [] [nao verificado]
    ja_commitados_antes = []
    contexto_pos = {}
    arquivo = atos = None
    erro_incompleto = None
    dps_iniciados = encerrou = incompleto = parada_iniciada = False

    def conferir_pos(esperado, inseridos, ch, fase):
        pos_check_ok = False
        try:
            pos_check(banco, agora, base, esperado, inseridos, ch, fase)
            pos_check_ok = True
        finally:
            if not pos_check_ok:
                contexto_pos.update(ch=ch, fase=fase)

    def resumir(concluiu):
        feitos = [recibo["dp"]["ch"] for recibo in commitados] [nao verificado]
        pendentes = [] if MODO == "SO_FOTO" else sorted(
            FECHAM - set(feitos) - set(ja_commitados_antes) - set(incertos)
        )
        incompleto = bool(adiados or incertos or pendentes)
        return dict(
            modo=MODO, concluiu=concluiu and not incompleto,
            commitados=feitos, ja_commitados_antes=ja_commitados_antes, [nao verificado]
            adiados=adiados, commit_indeterminado=incertos, pendentes=pendentes, [nao verificado]
        ), incompleto

    def emitir_dps():
        for recibo in commitados: [nao verificado]
            emitir_encerramento("DP", **recibo["dp"])

    def emitir_resumo(resumo, incompleto):
        if incompleto:
            emitir_encerramento("LOTE_INCOMPLETO", **resumo)
        emitir_encerramento("RESUMO", **resumo)

    def parar(saida_atos, erro):
        nonlocal incompleto, parada_iniciada
        parada_iniciada = True
        resumo, incompleto = resumir(False)
        campos = {}
        if contexto_pos:
            motivo = f"pos_check:{type(erro).__name__}"
            campos = contexto_pos
        elif erro is erro_incompleto and erro is not None:
            motivo = "lote_incompleto"
        elif isinstance(erro, Fora):
            motivo = str(erro)
        elif isinstance(erro, DatabaseError):
            motivo = "erro_banco"
            campos = dict(sqlstate=estado_sql(erro), tipo=type(erro).__name__)
        else:
            motivo = type(erro).__name__
        try:
            if saida_atos is not None:
                with preservar_erro("gravar LOTE_PARADO"):
                    gravar_desfecho_lote(saida_atos, "LOTE_PARADO", resumo, motivo=motivo, **campos)
        finally:
            with preservar_erro("emitir encerramento de falha"):
                try:
                    if erro is not erro_incompleto or erro is None:
                        emitir_encerramento(
                            "LOTE_PARADO", modo=MODO, motivo=motivo, concluiu=False,
                            commitados=resumo["commitados"], ja_commitados_antes=ja_commitados_antes, [nao verificado]
                            commit_indeterminado=incertos, **campos, [nao verificado]
                        )
                finally:
                    try:
                        if not dps_iniciados:
                            with preservar_erro("emitir DP"):
                                emitir_dps()
                    finally:
                        with preservar_erro("emitir RESUMO"):
                            emitir_resumo(resumo, incompleto)

    try:
        try:
            with ExitStack() as recursos:
                try:
                    try:
                        banco = envelope()
                        agora = timezone.now()
                        with patch.object(timezone, "now", new=lambda: agora):
                            arquivo = REVERSAO_PROD
                            if MODO == "SOMBRA_REAL":
                                carimbo = agora.strftime("%Y%m%dT%H%M%S%f")
                                arquivo = (
                                    Path("/sombra/TURNO-ABERTO-CLASSE")
                                    / f"reversao_comp11_v5_{carimbo}.json"
                                )
                            if MODO in {"SOMBRA_REAL", "SO_FOTO"}:
                                arquivo.parent.mkdir(parents=True, mode=0o700, exist_ok=True)
                            else:
                                guardada = json.loads(arquivo.read_text(encoding="utf-8"))

                            atos = recursos.enter_context(abrir_atos(arquivo))
                            sincronizar_diretorio_dos_atos(arquivo)
                            if MODO == "SOMBRA_REAL":
                                with transacao_de_leitura():
                                    foto_sombra = foto_reversao(banco)
                                gravar_foto(arquivo, foto_sombra)
                                guardada = json.loads(arquivo.read_text(encoding="utf-8"))

                            if MODO == "SO_FOTO":
                                base = leitura_global(banco, agora, pre=True)
                                conferir_base(base)
                                gravar_foto(arquivo, base["foto"])
                            else:
                                orfa = ler_atos(atos, ja_commitados_antes, incertos)
                                if orfa is not None:
                                    reconciliar_intencao(atos, orfa, ja_commitados_antes, incertos)
                                exigir(not ja_commitados_antes and not incertos, "foto_com_atos_anteriores")
                                base = leitura_global(banco, agora, pre=True)
                                conferir_base(base)
                                conferir_foto_guardada(guardada, base["foto"])
                                emitir("FOTO_REVALIDADA", arquivo=arquivo, modo=MODO)
                                executar_lote(
                                    agora, arquivo, atos, base, commitados, adiados, incertos, conferir_pos, [nao verificado]
                                )
                    finally:
                        with preservar_erro("fechar conexao Django"):
                            DB.close()

                    resumo, incompleto = resumir(True)
                    dps_iniciados = True
                    emitir_dps()
                    if incompleto:
                        erro_incompleto = SystemExit(1)
                        raise erro_incompleto
                    gravar_desfecho_lote(atos, "LOTE_OK", resumo)
                    emitir_resumo(resumo, incompleto)
                    encerrou = True
                finally:
                    erro = sys.exception()
                    if not encerrou or erro is not None:
                        with preservar_erro("encerrar lote"):
                            parar(atos, erro)
        finally:
            erro = sys.exception()
            if erro is not None and atos is not None and not parada_iniciada:
                with preservar_erro("registrar parada na saida do JSONL"):
                    if atos.closed:
                        with abrir_atos(arquivo) as reabertos:
                            parar(reabertos, erro)
                    else:
                        parar(atos, erro)
    except SystemExit as erro:
        if incompleto or erro.code is None or isinstance(erro.code, int) and erro.code % 256 == 0:
            erro.code = 1
        raise


DB = transaction.get_connection()
SOMBRA = bool(getattr(settings, "HASNER_SOMBRA", False))
MODO = os.environ.get("TURNO_ABERTO_MODO", "SOMBRA_REAL" if SOMBRA else "SO_FOTO")
REVERSAO_PROD = Path("/app/logs/TURNO-ABERTO-CLASSE/reversao_comp11_v5.json")
COMP11 = (11, 2026)
COMP12 = (12, 2026)
EMPRESAS = (2, 3)
EMPRESAS_PROTEGIDAS = (2, 3, 4)
LIMITE_S = 5.0
UM_DIA = timedelta(days=1)
VINTE_HORAS = timedelta(hours=20)
POUSO_C20 = date(2026, 11, 5)
BORDA = date(2026, 11, 20)
TIPOS = ("turno_aberto", "saida_pendente")
CLASSE = (
    Q(modulo_origem__in=TIPOS) | Q(categoria__in=TIPOS)
    | Q(subcategoria="saida_pendente")
)
HORA_VALIDA = re.compile(r"(?:[01]\d|2[0-3]):[0-5]\d")

# Recibo raspado do anexo. ch -> empresa, colaborador, célula, batida S.
LOTE = {
    36171: (2, 826, 124826, 142541), 36213: (2, 265, 135811, 142974),
    36612: (3, 171, 140339, 143937), 36824: (2, 788, 129211, 145274),
    37274: (3, 165, 128345, 147476), 37387: (2, 941, 130040, 154093),
    37586: (2, 833, 129545, 148489), 37589: (2, 869, 129483, 148500),
    38278: (2, 670, 138363, 150949), 38289: (2, 877, 129951, 151471),
    38343: (2, 296, 137154, 151774), 38536: (2, 340, 132928, 152740),
    38675: (2, 1003, 142995, 152912), 38693: (2, 428, 134428, 152940),
    38947: (2, 1038, 144142, 154805), 39041: (2, 833, 129552, 154852),
    39044: (2, 869, 129490, 154917), 39045: (2, 985, 127393, 154859),
    39078: (2, 947, 129831, 163479), 39085: (2, 877, 129955, 155369),
    39679: (2, 934, 130423, 158366), 39755: (2, 55, 136821, 158438),
    39759: (2, 670, 138371, 158929), 39760: (2, 947, 129835, 159568),
    40131: (2, 983, 127895, 160838),
}
FORA_ESPERADO = {36171, 36213, 36612, 36824}
FECHAM = set(LOTE) - FORA_ESPERADO
COLABS = sorted({cid for _, cid, _, _ in LOTE.values()})
HASH_RECIBO = {
    (2, 9): "f59f45f0929fcf2ad826c40d5e3cfc62f4fbfd27fd74d3c0f4dbad4b340256d0",
    (2, 10): "14aaf408f4b01807d841db08e683e61952f864678102ad6ad2697f1df2984579",
    (3, 9): "49235d96bbea93b2eb6fcf0c4671ba04a3dd5c2d8b15f6bc1f0216be90fd872c",
    (3, 10): "99407f8af06485f41961713fee8a62fdea608af44679f2d51bca0f9d1316ec79",
    (4, 9): "e5b9fe7172f6f8c6314e75e4a72776ef155c21f25ffe57156ad815ccf3a66e81",
    (4, 10): "41cfba0fa5898e7bf4b96a017ec7953b7f552fc6f8cd5a801af7fa478d254fb4",
}


class Fora(RuntimeError):
    pass


def exigir(condicao, motivo):
    if not condicao:
        raise Fora(motivo)


def serializar(objeto):
    return json.dumps(objeto, default=str, ensure_ascii=False, sort_keys=True)


def emitir(tag, **campos):
    print(f"{tag} {serializar(campos)}", flush=True)


def emitir_encerramento(tag, **campos):
    try:
        emitir(tag, **campos)
    except (OSError, ValueError):
        print(f"{tag} {serializar(campos)}", file=sys.stderr, flush=True)


def digest(texto):
    return sha256(texto.encode("utf-8")).hexdigest()


def tabela(modelo):
    return modelo._meta.db_table


INSERCAO = {tabela(m) for m in (DecisaoPergunta, FollowupChamado, EventoCelula, LogAuditoria)}
ATUALIZACAO = {tabela(m) for m in (CH, PG, DisputaSupervisao, CelulaDia, Justificativa)}
VOLATEIS = {tabela(EventoCelula), tabela(LogAuditoria)}

# Campos que o consumidor do outbox escreve após o commit. [nao verificado]
# app/chamados/reconciliador.py:1549, app/chamados/reconciliador.py:1557
CAMPOS_CONSUMIDOR = {"processado_em", "tentativas", "erro"}


def valores(qs):
    campos = [campo.attname for campo in qs.model._meta.concrete_fields if not campo.primary_key]
    return list(qs.order_by("pk").values("pk", *campos))


def sql(comando):
    with DB.cursor() as cursor:
        cursor.execute(comando)
        if cursor.description is not None:
            return cursor.fetchone()
    return None


def estado_sql(erro):
    return getattr(erro.__cause__, "sqlstate", None) or getattr(erro, "sqlstate", None)


def envelope():
    exigir(MODO in {"SOMBRA_REAL", "SO_FOTO", "APPLY"}, "modo_invalido")
    exigir(not DB.in_atomic_block and DB.get_autocommit(), "transacao_externa")
    exigir(DB.vendor == "postgresql" and DB.schema_name == "juliani", "tenant_invalido")
    usar_sombra = MODO == "SOMBRA_REAL"
    host, banco = ("sombra_db", "sombra") if usar_sombra else ("saas_db", "saas_hasner")
    cfg = DB.settings_dict
    exigir(SOMBRA == usar_sombra and (cfg["HOST"], cfg["NAME"]) == (host, banco),
           "configuracao_fora_do_envelope")
    exigir(sql("SELECT current_database(), current_schema()") == (banco, "juliani"),
           "banco_ou_schema_real")
    exigir(int(sql("SHOW server_version_num")[0]) >= 170000, "exige_postgresql_17")
    exigir(len(FECHAM) == 21 and len(COLABS) == 20, "recibo_invalido")
    return banco


@contextmanager
def transacao_de_leitura():
    sql("SET SESSION transaction_timeout = '60s'")
    with transaction.atomic(durable=True):
        sql("SET TRANSACTION ISOLATION LEVEL REPEATABLE READ, READ ONLY")
        yield


def consultas_do_fio(cids):
    ch = CH.objects.filter(colaborador_id__in=cids)
    pg = PG.objects.filter(
        Q(colaborador_id__in=cids) | Q(disputa__colaborador_id__in=cids)
        | Q(chamado_destino_id__in=ch.values("pk"))
    )
    return {
        CH: ch,
        PG: pg,
        DisputaSupervisao: DisputaSupervisao.objects.filter(
            Q(colaborador_id__in=cids) | Q(chamado_id__in=ch.values("pk"))
            | Q(pk__in=pg.values("disputa_id"))
        ),
        DecisaoPergunta: DecisaoPergunta.objects.filter(pergunta_id__in=pg.values("pk")),
        FollowupChamado: FollowupChamado.objects.filter(c

[truncado em 20000 de 51595 caracteres]

## 02/12 22:08 · sessao a702c8f5c6b0 · TURNO-ABERTO-CLASSE · verificador · origem=Code

BLOQUEIA 3 para PROD

**1. Os três bloqueios da v6 foram corrigidos em parte.**

1. **`COMMITADO` durável antes de avançar.** A v7 só inclui o chamado em `commitados` depois que a gravação de `COMMITADO` retorna do `fsync`. Se essa gravação falha, o lote para e o chamado entra em `commit_indeterminado`. O bloqueio original persiste: se `commit_real()` retorna, o `fsync` de `COMMITADO` falha e a truncagem de recuperação funciona, o banco já confirmou o ato e o JSONL volta a conter só `INTENCAO`. `ta_apply_v7.py:383–398`, `ta_apply_v7.py:897–902`, `ta_apply_v7.py:945–955`, `ta_apply_v7.py:987–1004` [nao verificado]
2. **Falha depois do último commit.** O caso da v6 foi corrigido. Se `TRAVA` levanta `SystemExit(0)`, a v7 tenta emitir `LOTE_PARADO` e `RESUMO` com `concluiu=false` e muda o código para `1`. A garantia de **sempre** emitir `LOTE_PARADO` ainda falha. Se stdout e stderr falham, o evento pode faltar. Mesmo com a saída disponível, um `KeyboardInterrupt` após `encerrou = True`, antes de `main` retornar, passa sem `LOTE_PARADO` e pode deixar o `RESUMO` já emitido com `concluiu=true`. `ta_apply_v7.py:202–210`, `ta_apply_v7.py:968–972`, `ta_apply_v7.py:1025–1029`, `ta_apply_v7.py:1095–1123` [nao verificado]
3. **Rollback antes do commit.** O caso de `37274` a `5,1 s` foi corrigido se o JSONL aceita o desfecho. A guarda dispara antes do commit, o `finally` grava `ABORTADO` e o leitor retira o chamado dos incertos. Se a gravação de `ABORTADO` falha e a truncagem funciona, sobra `INTENCAO`. A execução corrente classifica o chamado como pendente, mas a próxima o classifica como indeterminado. Também há uma janela de interrupção entre o retorno da gravação de `INTENCAO` e `intencao_gravada = True`. `ta_apply_v7.py:383–422`, `ta_apply_v7.py:935–960`, `ta_apply_v7.py:1040–1050` [nao verificado]

**2. O diff muda regra de negócio, universo, modo ou formato de `RESUMO`/`DP`? Não.** Os anexos mantêm a seleção do lote, os vetos de negócio, as portas de escrita e os campos de `RESUMO` e `DP`. `TURNO_ABERTO_MODO` continua com padrão `SOMBRA_REAL` na sombra e `SO_FOTO` fora. `LOTE_PARADO` ganha `concluiu` e `commit_indeterminado`. `ta_apply_v6.py:140–178`, `ta_apply_v6.py:435–517`, `ta_apply_v6.py:758–877`, `ta_apply_v6.py:986–995`, `ta_apply_v6.py:1057–1072`, `ta_apply_v7.py:140–178`, `ta_apply_v7.py:446–528`, `ta_apply_v7.py:769–888`, `ta_apply_v7.py:1013–1059` [nao verificado]

**3. Exceção engolida ou `rc 0` com pendência?** Nos ramos explícitos novos, não. Os `except` são tipados. `55P03` antes do commit continua marcando `adiados`, e o encerramento com adiado, incerto ou pendente força código `1`. Uma falha de gravação no `finally` pode substituir o erro original, por exemplo quando `ABORTADO` falha após o veto de tempo. O lote ainda termina em erro. `ta_apply_v7.py:383–398`, `ta_apply_v7.py:935–960`, `ta_apply_v7.py:1040–1059`, `ta_apply_v7.py:1100–1123` [nao verificado]

**4. Reentrada com a mesma foto**

| Histórico do chamado | Classificação na reentrada |
|---|---|
| `INTENCAO` sem desfecho | `commit_indeterminado`. Veta novo APPLY com a foto. `ta_apply_v7.py:410–414`, `ta_apply_v7.py:1081–1089` | [nao verificado]
| `INTENCAO` + `COMMITADO` | `ja_commitados_antes`. Veta novo APPLY com a foto. `ta_apply_v7.py:415–422`, `ta_apply_v7.py:1081–1089` | [nao verificado]
| `INTENCAO` + `ABORTADO` | Pendente até ser aplicado. O par por si só permite nova tentativa, sujeita à revalidação da foto e ao restante do histórico. `ta_apply_v7.py:415–422`, `ta_apply_v7.py:1040–1050`, `ta_apply_v7.py:1081–1089` | [nao verificado]
| `INTENCAO` + `INDETERMINADO` | `commit_indeterminado`. Veta novo APPLY com a foto. `ta_apply_v7.py:410–422`, `ta_apply_v7.py:1081–1089` | [nao verificado]

As quatro classificações estão corretas para o que consta no JSONL. Uma intenção sem desfecho deixa incerto tanto o commit confirmado cujo recibo falhou quanto o rollback cujo `ABORTADO` falhou. O leitor também rejeita uma nova `INTENCAO` se a anterior continua incerta. `ta_apply_v7.py:401–422`, `ta_apply_v7.py:945–960` [nao verificado]

**5. Escrita fora de `MODO=APPLY`?** No banco de PROD, não pelo fluxo do script. `SO_FOTO` usa transação `READ ONLY`, e `SOMBRA_REAL` exige o banco da sombra. No filesystem de PROD, sim. `SO_FOTO` cria e sincroniza a foto em `/app/logs/TURNO-ABERTO-CLASSE/reversao_comp11_v5.json`. `ta_apply_v7.py:140–143`, `ta_apply_v7.py:247–268`, `ta_apply_v7.py:350–364`, `ta_apply_v7.py:1064–1091`

Identidade dos anexos com o hash informado e execução da v7 em sombra ou PROD [nao verificado].

## 02/12 22:06 · sessao c4a1509181b4 · FIM-DE-SEMANA-JA-OS-6-DO-RETRATO · construtor · origem=Code

A r8 está na cópia, sobre `58ebf7de`. O S143 registra a `VALIDACAO` no instante do corte e preserva `validada_em` e `validada_por` quando a validação posterior segue vigente. Se a coluna já diverge do ato vigente, o carimbo recusa antes de gravar. O `DecisaoPergunta.registrar` continua executando o save e o insert sob a mesma trava. [chamados/models.py:3523](/home/ronald/wt-codex-fim-de-semana-ja-os-6-do-retrato-142255/app/chamados/models.py:3523) [chamados/models.py:4918](/home/ronald/wt-codex-fim-de-semana-ja-os-6-do-retrato-142255/app/chamados/models.py:4918)

| Causa | Sítio | Cura | Prova |
|---|---|---|---|
| O selo exigia que cada `VALIDACAO` tivesse o instante da coluna. A r7 também aceitava o lote com coluna vazia e validação posterior vigente. | `PerguntaDisputa.carimbar` e selo F5 | Reduz o lote por `(ato_em, ordem, pk)` e confere o valor que ficará gravado, inclusive `None`. O selo conserva a verificação do save pareado para a validação direta. | Na r7 e sem a guarda, o selo AST acusa `carimbar`, e o caso da coluna vazia retorna `(1, None)` em vez de `(0, 'par_ato_coluna')`. [chamados/models.py:4660](/home/ronald/wt-codex-fim-de-semana-ja-os-6-do-retrato-142255/app/chamados/models.py:4660) [chamados/tests/test_e4c_f5_volta3_selos.py:52](/home/ronald/wt-codex-fim-de-semana-ja-os-6-do-retrato-142255/app/chamados/tests/test_e4c_f5_volta3_selos.py:52) [chamados/tests/test_os6_relogio_memoria.py:148](/home/ronald/wt-codex-fim-de-semana-ja-os-6-do-retrato-142255/app/chamados/tests/test_os6_relogio_memoria.py:148) |
| O selo precisava detectar uma divergência mesmo com o ato histórico efetivamente inserido. | S143, imediatamente antes de `registrar` | A prova executa o `registrar` real em memória e compara as linhas inseridas e a coluna persistida pelo dublê. | O mutante acrescenta `validada_em = quando` e inclui a coluna no save depois da guarda. O selo AST fica vermelho. Na execução, a coluna grava `01:00 UTC` quando o vigente pede `01:01 UTC` ou `None`. O mutante antigo `v_ato_sem_coluna` continua acusando `_carimbar_validacao`. [chamados/tests/test_e4c_f5_volta3_selos.py:76](/home/ronald/wt-codex-fim-de-semana-ja-os-6-do-retrato-142255/app/chamados/tests/test_e4c_f5_volta3_selos.py:76) [chamados/tests/test_os6_relogio_memoria.py:155](/home/ronald/wt-codex-fim-de-semana-ja-os-6-do-retrato-142255/app/chamados/tests/test_os6_relogio_memoria.py:155) |
| O `partial` da r7 escondia a origem da chamada do AST. Os dois ramos anteriores já convergiam para o mesmo `p.save` em `salvar_costura`. | `reapontar_resolvedora` | Uma chamada direta a `salvar_costura(..., **corte)` reúne os dois ramos na origem. | A catraca vê duas referências na r7. O mutante `escritor = salvar_costura` seguido de `escritor(...)` dá `0 != 1` chamadas diretas. O mutante antigo de `bulk_update(data_evento)` continua detectado. [chamados/services/fio.py:983](/home/ronald/wt-codex-fim-de-semana-ja-os-6-do-retrato-142255/app/chamados/services/fio.py:983) [chamados/services/fio.py:1151](/home/ronald/wt-codex-fim-de-semana-ja-os-6-do-retrato-142255/app/chamados/services/fio.py:1151) [chamados/tests/test_e1_v15_escritor_pelo_juiz.py:366](/home/ronald/wt-codex-fim-de-semana-ja-os-6-do-retrato-142255/app/chamados/tests/test_e1_v15_escritor_pelo_juiz.py:366) |

### RED-CERTO local

```bash
PYTHONDONTWRITEBYTECODE=1 python3 -m unittest \
  chamados.tests.test_os6_relogio_memoria \
  chamados.tests.test_raiz_disputa_costura \
  chamados.tests.test_e4_c20.Contrato20Test.test_reapontamento_acorda_origem_depois_do_save \
  chamados.tests.test_e4c_f5_volta3_selos.SelosVolta3Test.test_RED_s143_coluna_gravada_e_a_projecao_da_validacao_vigente

PYTHONDONTWRITEBYTECODE=1 F5_VOLTA3_MUTANTE=s143_coluna_diverge_do_vigente \
  python3 -m unittest \
  chamados.tests.test_e4c_f5_volta3_selos.SelosVolta3Test.test_RED_s143_coluna_gravada_e_a_projecao_da_validacao_vigente
```

O primeiro comando deu `Ran 21 tests / OK`. O segundo deu `Ran 1 test / FAILED (failures=2)`, pelas duas divergências de coluna. [chamados/tests/test_os6_relogio_memoria.py:168](/home/ronald/wt-codex-fim-de-semana-ja-os-6-do-retrato-142255/app/chamados/tests/test_os6_relogio_memoria.py:168)

Na execução dos selos por AST e `unittest`, com fonte sobreposta em memória via `PYTHONDONTWRITEBYTECODE=1 python3 - <modo>`, `cura` deu `27 OK`, `r7` e `sem_guarda` deram três falhas cada, e `s143_coluna_diverge_do_vigente` deu três falhas em dois testes. `sem_texto_no_corte`, que força `self.resposta_colab`, derrubou os três cenários existentes do S143 por gravar o texto posterior ou inserir uma validação sem resposta no corte. [chamados/tests/test_e4c_f5_volta3_selos.py:96](/home/ronald/wt-codex-fim-de-semana-ja-os-6-do-retrato-142255/app/chamados/tests/test_e4c_f5_volta3_selos.py:96) [chamados/tests/test_os6_relogio_memoria.py:313](/home/ronald/wt-codex-fim-de-semana-ja-os-6-do-retrato-142255/app/chamados/tests/test_os6_relogio_memoria.py:313) [nao verificado]

**Arquivos tocados**

- `chamados/models.py:3534`
- `chamados/services/fio.py:1151`
- `chamados/tests/test_e1_v15_escritor_pelo_juiz.py:366`
- `chamados/tests/test_e4c_f5_volta3_selos.py:13`
- `chamados/tests/test_os6_relogio_memoria.py:56`

**Recorte da sessão**, a partir de `app/`. [bin/suite.sh:25](/home/ronald/wt-codex-fim-de-semana-ja-os-6-do-retrato-142255/bin/suite.sh:25) [nao verificado]

```bash
PYTHONDONTWRITEBYTECODE=1 bash ../bin/suite.sh --dir "$PWD/.." --only "chamados ponto core"
```

O recorte completo está **[nao verificado]**. O `manage.py` local parou no import de `django.core`. Uma rodada ampliada em memória encontrou dois erros de import, ambos reproduzidos com o fonte da r7. A checagem da Raia 1 encontrou os pousos da F5-INSTANTE e da F8 na ancestralidade da cópia. O estado atual de outras raias está **[nao verificado]**. A certificação segue com o Code e o opus. [app/manage.py:11](/home/ronald/wt-codex-fim-de-semana-ja-os-6-do-retrato-142255/app/manage.py:11) [chamados/tests/test_e4b_c4_tranca_memoria.py:145](/home/ronald/wt-codex-fim-de-semana-ja-os-6-do-retrato-142255/app/chamados/tests/test_e4b_c4_tranca_memoria.py:145) [chamados/tests/test_e4_c20.py:93](/home/ronald/wt-codex-fim-de-semana-ja-os-6-do-retrato-142255/app/chamados/tests/test_e4_c20.py:93) [CLAUDE.md:324](/home/ronald/wt-codex-fim-de-semana-ja-os-6-do-retrato-142255/CLAUDE.md:324) [CLAUDE.md:388](/home/ronald/wt-codex-fim-de-semana-ja-os-6-do-retrato-142255/CLAUDE.md:388)

## 02/12 22:04 · sessao 917c0af1ab15 · TURNO-ABERTO-CLASSE · leitura · origem=Code

```python
# Histórico da v6 | Pontos alterados em relação ao anexo ta_apply_v5.py:
# - Imports, saída de encerramento e JSONL de atos (ta_apply_v5.py:182,
#   ta_apply_v5.py:323). O primeiro APPLY cria o JSONL ao lado da foto
#   existente. SOMBRA_REAL usa o mesmo caminho a partir da sua própria foto.
# - Recibo e desfecho do ato antes da saída unitária (ta_apply_v5.py:811,
#   ta_apply_v5.py:848, ta_apply_v5.py:857, ta_apply_v5.py:875). O recibo
#   da INTENCAO inclui as preimagens, pós-imagens e IDs em recibo["mudancas"]
#   e os IDs do chamado e seus alvos em recibo["dp"].
# - Guarda do pós-check e rc de SystemExit (ta_apply_v5.py:899,
#   ta_apply_v5.py:934, ta_apply_v5.py:944).
# - Leitura antecipada do histórico e conclusão do lote (ta_apply_v5.py:905,
#   ta_apply_v5.py:927, ta_apply_v5.py:933, ta_apply_v5.py:948).
#   Um prefixo confirmado entra em ja_commitados_antes. Uma intenção sem
#   desfecho entra em commit_indeterminado. A reentrada mantém a validação [nao verificado]
#   original da foto e veta novo APPLY com atos anteriores. Em SO_FOTO,
#   pendentes é vazio porque o modo termina na gravação da foto.
# - Identidade byte a byte do anexo com o SHA-256 informado e execução
#   integral da v7 em Django, sombra ou PROD [nao verificado].
"""
TURNO-ABERTO-CLASSE — apply_v7 para o shell Django do tenant juliani.

1. O snapshot() executa SELECT pg_current_snapshot()::text. O selo vem da
   transação externa em REPEATABLE READ. A comparação final vem da conexão
   observadora, depois do rollback do savepoint da compensação e antes do
   rollback externo. (ta_ensaio5.py:1149, ensaio6.py:280, ensaio6.py:283,
   ensaio6.py:332, ensaio6.py:350, ensaio6.py:354, ensaio6.py:355)

   O observador recebe metadados de visibilidade MVCC, no formato
   xmin:xmax:xip_list. O DML do ato ainda pertence à transação externa
   aberta nessa comparação. A hipótese para a diferença é o próprio
   rollback de uma subtransação que recebeu XID avançar o horizonte que
   o observador lê. A saída traz o DML da compensação e a desigualdade,
   mas os dois selos e o componente que mudou são [nao verificado].
   (ta_ensaio6c.out:58, ta_ensaio6c.out:60, ta_ensaio6c.out:65,
   ensaio6.py:350, ensaio6.py:354)

2. O pós-check global roda após cada commit, fora da transação do ato e [nao verificado]
   antes do próximo chamado. Cada prova compara o prefixo commitado com [nao verificado]
   a mesma base do lote. Assim, um desvio interrompe o próximo chamado.
   O K6 da empresa do chamado é conferido sob sua trava de entrega.
   (CLAUDE.md:293, CLAUDE.md:484, CLAUDE.md:486,
   app/folha/export.py:599, app/folha/export.py:661, app/folha/views.py:135)

3. A guarda usa transaction_timeout de sessão de 4900 ms para o ato,
   lock_timeout local de 250 ms e monotonic do pedido de travar_entrega
   até o retorno do commit. O limite de servidor e o tempo observado [nao verificado]
   pelo cliente têm fronteiras distintas. Um retorno de commit com [nao verificado]
   medida >= 5 s entra na lista de commitados e interrompe o lote [nao verificado]
   após a conferência. Latência real da v5 em sombra e prod
   [nao verificado]. (ta_ensaio6c.out:56, ta_ensaio6c.out:63,
   app/folha/export.py:599)

4. Há recibo de reversão por chamado. Reabrir passa por vetos e, quando
   autorizado, leva a em_analise. Retirar contexto só retira chaves
   nomeadas. O cartório julga os insumos correntes. No 37274, o ensaio
   registrou reabriu=false e resíduos no chamado, na pergunta, na célula,
   na auditoria e no outbox. A alteração de Justificativa nos demais
   chamados é [nao verificado]. A porta de rejeição pode gravar status
   e descrição, que o recibo inclui se mudarem.
   (app/chamados/models.py:1456, app/chamados/models.py:1505,
   app/chamados/catalogo/motor.py:113, app/chamados/services/contexto.py:108,
   app/ponto/services/cartorio.py:2078, app/ponto/services/justificativa.py:351,
   ta_ensaio6c.out:58, ta_ensaio6c.out:61)

Escolhas da v5. Em prod, SO_FOTO cria reversao_comp11_v5.json com
exclusividade e APPLY lê esse mesmo arquivo. O modo padrão na sombra
é SOMBRA_REAL, que gera sua foto em /sombra e entra no caminho de APPLY.
TURNO_ABERTO_MODO=APPLY seleciona a escrita em prod. A sombra usa o banco
descartável de bin/sombra.sh --refazer. O relógio de negócio Django é
fixado no agora do lote, inclusive para o motor de folha que lê
timezone.now internamente. O relatório de reversão inclui valores
internos de campos alterados. Execução e validação da v5 em banco
[nao verificado]. (bin/sombra.sh:4, bin/sombra.sh:72, bin/sombra.sh:190,
bin/sombra.sh:490, app/ponto/services/fechamento.py:717,
app/chamados/services/foto_e4b.py:187)
"""

import json
import os
import re
import sys
from collections import Counter, defaultdict
from contextlib import contextmanager
from datetime import date, datetime, timedelta
from fcntl import LOCK_EX, LOCK_NB, flock
from hashlib import sha256
from pathlib import Path
from time import monotonic
from unittest.mock import patch

from django.conf import settings
from django.contrib.auth import get_user_model
from django.db import DatabaseError, transaction
from django.db.models import Q
from django.utils import timezone

from chamados import fcm_utils, push_utils [nao verificado]
from chamados.catalogo.motor import ENCERRADOS, VIVOS
from chamados.juizes import dia_do_fato, pergunta_viva
from chamados.models import (
    ChamadoColaborador as CH,
    DecisaoPergunta,
    DisputaSupervisao,
    FollowupChamado,
    PerguntaDisputa as PG,
    RegularizacaoExterna,
    RegularizacaoItemBatida,
)
from chamados.services.contexto import renovar_contexto
from chamados.services.disputa_emissao import fecho_do_repasse, push_disputa_silenciado [nao verificado]
from chamados.services.foto_e4b import capturar_escritas, medir_callbacks
from chamados.services.trava_do_colaborador import _TravaDoColaborador
from colaboradores.models import Colaborador
from core.models import LogAuditoria
from escala.alimentacao import vinculo_do_dia_carregado
from escala.models import CelulaDia, EventoCelula
from escala.utils import cadeia_do_dia
from folha.export import (
    _TravaDaEntrega,
    competencia_entregue,
    conteudo_do_txt,
    eventos_do_fechamento_da_competencia,
    montar_linhas_export,
    travar_entrega,
)
from folha.models import ExportacaoDominio
from folha.services.vigia_txt import diff_de_linhas
from pautas.models import ContadorPauta, Pauta
from ponto.management.commands.detectar_ausencias import Command as Emissor
from ponto.models import (
    Ausencia, Batida, DecisaoHE, DiaPago, FechamentoMensal, FotoBatida,
    Justificativa, TurnoMaterializado,
)
from ponto.services.cartorio import chamados_que_falam_de_batida, julgar_celula
from ponto.services.fechamento import competencia_do_fato, recalcular_fechamento_mes
from ponto.services.lastro import marcos_acesos
from ponto.turnos import batidas_apuraveis, turnos_do_colab


DB = transaction.get_connection()
SOMBRA = bool(getattr(settings, "HASNER_SOMBRA", False))
MODO = os.environ.get("TURNO_ABERTO_MODO", "SOMBRA_REAL" if SOMBRA else "SO_FOTO")
REVERSAO_PROD = Path("/app/logs/TURNO-ABERTO-CLASSE/reversao_comp11_v5.json")
COMP11 = (11, 2026)
COMP12 = (12, 2026)
EMPRESAS = (2, 3)
EMPRESAS_PROTEGIDAS = (2, 3, 4)
LIMITE_S = 5.0
UM_DIA = timedelta(days=1)
VINTE_HORAS = timedelta(hours=20)
POUSO_C20 = date(2026, 11, 5)
BORDA = date(2026, 11, 20)
TIPOS = ("turno_aberto", "saida_pendente")
CLASSE = (
    Q(modulo_origem__in=TIPOS) | Q(categoria__in=TIPOS)
    | Q(subcategoria="saida_pendente")
)
HORA_VALIDA = re.compile(r"(?:[01]\d|2[0-3]):[0-5]\d")

# Recibo raspado do anexo. ch -> empresa, colaborador, célula, batida S.
LOTE = {
    36171: (2, 826, 124826, 142541), 36213: (2, 265, 135811, 142974),
    36612: (3, 171, 140339, 143937), 36824: (2, 788, 129211, 145274),
    37274: (3, 165, 128345, 147476), 37387: (2, 941, 130040, 154093),
    37586: (2, 833, 129545, 148489), 37589: (2, 869, 129483, 148500),
    38278: (2, 670, 138363, 150949), 38289: (2, 877, 129951, 151471),
    38343: (2, 296, 137154, 151774), 38536: (2, 340, 132928, 152740),
    38675: (2, 1003, 142995, 152912), 38693: (2, 428, 134428, 152940),
    38947: (2, 1038, 144142, 154805), 39041: (2, 833, 129552, 154852),
    39044: (2, 869, 129490, 154917), 39045: (2, 985, 127393, 154859),
    39078: (2, 947, 129831, 163479), 39085: (2, 877, 129955, 155369),
    39679: (2, 934, 130423, 158366), 39755: (2, 55, 136821, 158438),
    39759: (2, 670, 138371, 158929), 39760: (2, 947, 129835, 159568),
    40131: (2, 983, 127895, 160838),
}
FORA_ESPERADO = {36171, 36213, 36612, 36824}
FECHAM = set(LOTE) - FORA_ESPERADO
COLABS = sorted({cid for _, cid, _, _ in LOTE.values()})
HASH_RECIBO = {
    (2, 9): "f59f45f0929fcf2ad826c40d5e3cfc62f4fbfd27fd74d3c0f4dbad4b340256d0",
    (2, 10): "14aaf408f4b01807d841db08e683e61952f864678102ad6ad2697f1df2984579",
    (3, 9): "49235d96bbea93b2eb6fcf0c4671ba04a3dd5c2d8b15f6bc1f0216be90fd872c",
    (3, 10): "99407f8af06485f41961713fee8a62fdea608af44679f2d51bca0f9d1316ec79",
    (4, 9): "e5b9fe7172f6f8c6314e75e4a72776ef155c21f25ffe57156ad815ccf3a66e81",
    (4, 10): "41cfba0fa5898e7bf4b96a017ec7953b7f552fc6f8cd5a801af7fa478d254fb4",
}


class Fora(RuntimeError):
    pass


def exigir(condicao, motivo):
    if not condicao:
        raise Fora(motivo)


def serializar(objeto):
    return json.dumps(objeto, default=str, ensure_ascii=False, sort_keys=True)


def emitir(tag, **campos):
    print(f"{tag} {serializar(campos)}", flush=True)


def emitir_encerramento(tag, **campos):
    try:
        emitir(tag, **campos)
    except (OSError, ValueError):
        print(f"{tag} {serializar(campos)}", file=sys.stderr, flush=True)


def digest(texto):
    return sha256(texto.encode("utf-8")).hexdigest()


def tabela(modelo):
    return modelo._meta.db_table


INSERCAO = {tabela(m) for m in (DecisaoPergunta, FollowupChamado, EventoCelula, LogAuditoria)}
ATUALIZACAO = {tabela(m) for m in (CH, PG, DisputaSupervisao, CelulaDia, Justificativa)}
VOLATEIS = {tabela(EventoCelula), tabela(LogAuditoria)}

# Campos que o consumidor do outbox escreve após o commit. [nao verificado]
# app/chamados/reconciliador.py:1549, app/chamados/reconciliador.py:1557
CAMPOS_CONSUMIDOR = {"processado_em", "tentativas", "erro"}


def valores(qs):
    campos = [campo.attname for campo in qs.model._meta.concrete_fields if not campo.primary_key]
    return list(qs.order_by("pk").values("pk", *campos))


def sql(comando):
    with DB.cursor() as cursor:
        cursor.execute(comando)
        if cursor.description is not None:
            return cursor.fetchone()
    return None


def estado_sql(erro):
    return getattr(erro.__cause__, "sqlstate", None) or getattr(erro, "sqlstate", None)


def envelope():
    exigir(MODO in {"SOMBRA_REAL", "SO_FOTO", "APPLY"}, "modo_invalido")
    exigir(not DB.in_atomic_block and DB.get_autocommit(), "transacao_externa")
    exigir(DB.vendor == "postgresql" and DB.schema_name == "juliani", "tenant_invalido")
    usar_sombra = MODO == "SOMBRA_REAL"
    host, banco = ("sombra_db", "sombra") if usar_sombra else ("saas_db", "saas_hasner")
    cfg = DB.settings_dict
    exigir(SOMBRA == usar_sombra and (cfg["HOST"], cfg["NAME"]) == (host, banco),
           "configuracao_fora_do_envelope")
    exigir(sql("SELECT current_database(), current_schema()") == (banco, "juliani"),
           "banco_ou_schema_real")
    exigir(int(sql("SHOW server_version_num")[0]) >= 170000, "exige_postgresql_17")
    exigir(len(FECHAM) == 21 and len(COLABS) == 20, "recibo_invalido")
    return banco


@contextmanager
def transacao_de_leitura():
    sql("SET SESSION transaction_timeout = '60s'")
    with transaction.atomic(durable=True):
        sql("SET TRANSACTION ISOLATION LEVEL REPEATABLE READ, READ ONLY")
        yield


def consultas_do_fio(cids):
    ch = CH.objects.filter(colaborador_id__in=cids)
    pg = PG.objects.filter(
        Q(colaborador_id__in=cids) | Q(disputa__colaborador_id__in=cids)
        | Q(chamado_destino_id__in=ch.values("pk"))
    )
    return {
        CH: ch,
        PG: pg,
        DisputaSupervisao: DisputaSupervisao.objects.filter(
            Q(colaborador_id__in=cids) | Q(chamado_id__in=ch.values("pk"))
            | Q(pk__in=pg.values("disputa_id"))
        ),
        DecisaoPergunta: DecisaoPergunta.objects.filter(pergunta_id__in=pg.values("pk")),
        FollowupChamado: FollowupChamado.objects.filter(chamado_id__in=ch.values("pk")),
        Justificativa: Justificativa.objects.filter(
            Q(colaborador_id__in=cids) | Q(chamado_origem_id__in=ch.values("pk"))
            | Q(pk__in=ch.values("justificativa_relacionada_id"))
        ),
    }


def fotografar(consultas):
    sujeitos = Q(pk__in=[])
    for modelo, qs in consultas.items():
        sujeitos |= Q(modelo=modelo.__name__, objeto_id__in=qs.values("pk"))
    consultas = {**consultas, LogAuditoria: LogAuditoria.objects.filter(sujeitos)}
    return json.loads(serializar({tabela(m): valores(qs) for m, qs in consultas.items()}))


def indexar(tabelas):
    return {nome: {r["pk"]: r for r in linhas} for nome, linhas in tabelas.items()}


def foto_unitaria(cid):
    qs = consultas_do_fio([cid])
    qs.update({m: m.objects.filter(colaborador_id=cid) for m in (Batida, CelulaDia, EventoCelula)})
    return indexar(fotografar(qs))


def foto_reversao(banco):
    qs = consultas_do_fio(COLABS)
    ancora = (
        Q(ancora_tipo="colab", ancora_id__in=[str(cid) for cid in COLABS])
        | Q(ancora_tipo="chamado", ancora_id__in=[
            str(pk) for pk in qs[CH].values_list("pk", flat=True)
        ])
        | Q(ancora_tipo="competencia", ancora_id__in=[f"{emp}:2026-11" for emp in EMPRESAS])
    )
    for cid in COLABS:
        ancora |= Q(ancora_tipo="dia", ancora_id__startswith=f"{cid}:")
    pautas = Pauta.objects.filter(ancora)
    destinos = Q(departamento="dp", user__isnull=True)
    for dep, uid in pautas.values_list("destinatario_departamento", "destinatario_user_id"):
        destinos |= Q(departamento=dep, user_id=uid)

    qs.update({m: m.objects.filter(colaborador_id__in=COLABS) for m in (
        Batida, Ausencia, TurnoMaterializado, RegularizacaoExterna, DecisaoHE,
        DiaPago, FechamentoMensal, CelulaDia, EventoCelula,
    )})
    qs.update({
        FotoBatida: FotoBatida.objects.filter(batida__colaborador_id__in=COLABS),
        RegularizacaoItemBatida: RegularizacaoItemBatida.objects.filter(
            regularizacao__colaborador_id__in=COLABS),
        ExportacaoDominio: ExportacaoDominio.objects.filter(empresa_id__in=EMPRESAS_PROTEGIDAS),
        Pauta: pautas,
        ContadorPauta: ContadorPauta.objects.filter(destinos),
    })
    return {
        "banco": banco,
        "schema": DB.schema_name,
        "comp": list(COMP11),
        "lote": [[pk, *LOTE[pk]] for pk in sorted(LOTE)],
        "usuario_sistema": list(get_user_model().objects.filter(username="sistema")
                                .order_by("pk").values("pk", "username")),
        "tabelas": fotografar(qs),
    }


def gravar_foto(caminho, foto):
    caminho.parent.mkdir(parents=True, mode=0o700, exist_ok=True)
    fd = os.open(caminho, os.O_WRONLY | os.O_CREAT | os.O_EXCL, 0o600)
    with os.fdopen(fd, "w", encoding="utf-8") as arquivo:
        arquivo.write(serializar(foto) + "\n")
        arquivo.flush()
        os.fsync(arquivo.fileno())
    for diretorio in (caminho.parent, caminho.parent.parent):
        fd = os.open(diretorio, os.O_RDONLY | os.O_DIRECTORY)
        try:
            os.fsync(fd)
        finally:
            os.close(fd)
    emitir("REVERSAO", modo=MODO, arquivo=caminho)


@contextmanager
def abrir_atos(foto):
    caminho = foto.with_name(f"{foto.name}.atos.jsonl")
    fd = os.open(caminho, os.O_RDWR | os.O_CREAT | os.O_APPEND, 0o600)
    with os.fdopen(fd, "a+b") as atos:
        flock(atos.fileno(), LOCK_EX | LOCK_NB)
        yield atos


def sincronizar_diretorio_dos_atos(foto):
    fd = os.open(foto.parent, os.O_RDONLY | os.O_DIRECTORY)
    try:
        os.fsync(fd)
    finally:
        os.close(fd)


def gravar_ato(atos, estado, pk, **campos):
    linha = (serializar(dict(estado=estado, pk=pk, **campos)) + "\n").encode("utf-8")
    fd = atos.fileno()
    inicio = os.fstat(fd).st_size
    sincronizado = False
    try:
        # A escrita direta evita que o fechamento repita uma escrita falha.
        if os.write(fd, linha) != len(linha):
            raise OSError(f"escrita_parcial_no_jsonl:{pk}:{estado}")
        atos.flush()
        os.fsync(fd)
        sincronizado = True
    finally:
        if not sincronizado:
            os.ftruncate(fd, inicio)
            os.fsync(fd)


def ler_atos(atos, ja_commitados_antes, incertos):
    atos.seek(0)
    em_aberto = None
    for numero, linha in enumerate(atos, 1):
        exigir(linha.endswith(b"\n"), f"linha_incompleta_no_jsonl:{numero}")
        ato = json.loads(linha)
        exigir(isinstance(ato, dict), f"ato_invalido:{numero}")
        pk, estado = ato.get("pk"), ato.get("estado")
        exigir(type(pk) is int and pk in FECHAM, f"pk_invalido_no_jsonl:{numero}")
        if estado == "INTENCAO":
            exigir(em_aberto is None and not incertos and pk not in ja_commitados_antes
                   and isinstance(ato.get("recibo"), dict), f"intencao_invalida:{numero}")
            em_aberto = pk
            incertos.append(pk)
        else:
            exigir(estado in ("COMMITADO", "INDETERMINADO", "ABORTADO") and pk == em_aberto, [nao verificado]
                   f"desfecho_invalido:{numero}")
            if estado == "COMMITADO": [nao verificado]
                ja_commitados_antes.append(pk)
            if estado in ("COMMITADO", "ABORTADO"): [nao verificado]
                incertos.remove(pk)
            em_aberto = None


def conferir_foto_guardada(guardada, atual):
    exigir(isinstance(guardada, dict) and guardada.keys() == atual.keys(),
           "estrutura_da_foto")
    for campo in atual.keys() - {"tabelas"}:
        exigir(guardada[campo] == atual[campo], f"foto_divergiu:{campo}")
    a, b = guardada["tabelas"], atual["tabelas"]
    exigir(isinstance(a, dict) and a.keys() == b.keys(), "tabelas_da_foto")
    for nome in sorted(b.keys() - VOLATEIS):
        exigir(a[nome] == b[nome], f"foto_desatualizada:{nome}")


def hhmm(instante):
    return timezone.localtime(instante).strftime("%H:%M")


def hora_nomeada(marco):
    if isinstance(marco, dict) and marco.get("tipo") in ("E", "S"):
        hora = str(marco.get("hora", ""))[:5]
        if HORA_VALIDA.fullmatch(hora):
            return f"{marco['tipo']}@{hora}"
    return None


def provar_chamado(ch, pk, agora):
    emp, cid, cel_pk, saida_pk = LOTE[pk]
    exigir(ch is not None and ch.status_local in VIVOS, f"alvo_ausente_ou_nao_vivo:{pk}")
    exigir((ch.colaborador.empresa_id, ch.colaborador_id) == (emp, cid),
           f"dono_divergiu:{pk}")
    dia = dia_do_fato(ch)
    exigir(dia is not None, f"dia_sem_ancora:{pk}")
    ctx = ch.contexto_json or {}
    raw = ctx.get("entrada_timestamp")
    marcos = ctx.get("marcos_faltantes")
    nomeados = [h for m in marcos if (h := hora_nomeada(m))] if isinstance(marcos, list) else []
    turnos = [
        t for t in turnos_do_colab(ch.colaborador, dia - UM_DIA, dia + UM_DIA)
        if t.data_turno == dia
    ]

    leis = []
    criado = timezone.localtime(ch.criado_em).date()
    if not nomeados and criado <= POUSO_C20:
        classe = "legado_pre_C20" if criado < POUSO_C20 else "transicao_C20"
        leis.append(f"lei1_{classe}_sem_marco")
    if not raw and len(turnos) >= 2:
        leis.append("lei2_dois_ou_mais_turnos_sem_entrada_declarada")
    if leis:
        if pk == 36213:
            leis.append("8069_sem_lastro_pela_regra_do_dia")
        return None, leis

    exigir(pk in FECHAM, f"fora_esperado_passou_nas_leis:{pk}")
    batidas = batidas_apuraveis(ch.colaborador, fim=agora)
    if raw:
        try:
            instante = datetime.fromisoformat(raw)
      

[truncado em 20000 de 50029 caracteres]

## 02/12 22:01 · sessao 955090aade09 · CUSTO-DE-COORDENACAO-OBRA-PRONTA-ACORDA · leitura · origem=Code

## 1. BLOQUEIA → decisão do v4 → sítio

O v4 aplica as cinco respostas do aval `ACORDA-V3-LEI-0212-2150`. A construção fica condicionada aos pousos de ENXUTO e B3-SOLTA. A cópia registra o pouso de ENXUTO e a reprovação da árvore de merge de B3-SOLTA. O pouso posterior de B3-SOLTA é [nao verificado]. `app/docs/PROMPTS.md:3364` · `app/docs/RELATO.md:3–8`

| BLOQUEIA | Decisão de desenho | Sítio na cópia |
|---|---|---|
| **1. Despertar e retomada** | A primeira **DECISÃO PENDENTE** abre a borda. O script grava a decisão com ID estável antes de sinalizar. Um consumidor por sessão se inscreve no evento **antes** de ler o registro, cobrindo a publicação durante o armamento. O handler `asyncRewake`, armado pela admissão ou retomada explícita, agrupa IDs e entrega o aviso. A sessão confirma por ID depois de registrar o encaminhamento. Timeout, entrega incerta e fechamento preservam os IDs sem confirmação. Na retomada, a sessão reconcilia esses IDs antes de rearmar. `OCIOSA` e `PARADA` passam a consulta sob demanda. No mesmo pouso, alinhar RAIAS 3, a ficha ACORDA, `ESPERA_UNICA`, os recados e os selos. Preservar a recusa de polling e a coleta de recibo da pista. | `bin/disjuntor.py:2144–2151,2373–2413` · `.claude/settings.json:3–13,34–73` · `CLAUDE.md:198–212` · `app/docs/BACKLOG.md:2299` · `bin/tests/test_agente_no_modelo.sh:313–326` · `app/docs/RELATO.md:66` |
| **2. Identidade e recuperação** | O script é o único escritor do estado do piloto. Antes de lançar, reserva `obra + volta + etapa + ID de execução`, com base, cópia, insumos e caminhos exclusivos. O produtor vincula a esse ID o início efetivo e o recibo terminal. Para o construtor, reconciliar ID da chamada, retorno, `CODEX_RESULTADO`, inventário aceito e soltura das leases. Para o verificador, conferir término, papel, hash de entrada e SHA da resposta. Para a pista, conferir ID do job, SHA, recibo e log. Registrar o consumo uma vez sob a trava da obra. Após queda, execução viva se aguarda, execução terminal se reconcilia e reserva comprovadamente sem execução pode ser retomada na mesma volta. Estado ambíguo conserva a reserva e impede relance, inclusive se a pista puder ter aceitado o pedido. O `.rc` mais recente e `HH:MM` servem à consulta. | `bin/rc_sem_colher.py:135–181,424–467` · `bin/codex_pergunta.sh:659–668,715–744,1070–1085` · `bin/codex_admissao.py:301–307` · `bin/suite.sh:446–498` |
| **3. Árvore e selos de host** | Depois do fecho do construtor e do inventário, congelar uma candidata **commitada**, com SHA e árvore completos e checkout limpo. Usar esse mesmo SHA no recorte, no wrapper verificador e na inteira pré-Opus. Calcular os labels de `base..SHA` no `app/` e executar a porta da volta intermediária a partir da própria candidata, com ruff, selo do disjuntor e selos de host dos sítios protegidos tocados, inclusive `bin/` e `.claude/`. Cada prova registra árvore, comando, resultado e, na pista, job e recibo. Mudança de árvore invalida as provas de prontidão. `ROTA VM`, recibo incompleto ou SHA divergente deixam a candidata pendente. A árvore de pouso passa pela certificação vigente e pelo `APROVA-DIFF` guardado do diff que efetivamente pousa. | `bin/vizinhos_da_volta.py:25–30,126–132` · `bin/volta_intermediaria.sh:12–34` · `bin/suite.sh:195–216,418–439,446–507` · `bin/codex_pergunta.sh:768–785` · `bin/pista_certifica.sh:2–17` · `bin/disjuntor.py:1310–1321,1449–1455` |
| **4. Porta da chamada direta** | Extrair para o disjuntor uma entrada comum usada pelo `PreToolUse` e pelo wrapper nas chamadas internas do piloto. Julgar o papel, a obra, a volta e os anexos **efetivos**, mantendo a varredura B3 no verificador e a recusa com trilha de `ANEXO-ENXUTO`. Vincular a varredura ao transcript confiável da sessão ou à reconciliação comprovada de seus finais. Contexto exigido ilegível fica pendente. B3 armado continua permitindo a volta Codex verificador e produz seu efeito na porta de merge. O censo do construtor continua no wrapper, antes da vaga, com a pergunta e os anexos reais. | `bin/disjuntor.py:844–858,1084–1090,1721–1760,2434–2469` · `bin/codex_pergunta.sh:579–584` |
| **5. RED, triagem e aprovação** | **O script aceita somente o RED mecânico:** base cai pela asserção esperada, candidata passa e mutante que retira só a regra cai pela mesma asserção. Falha de preparo ou prova incompleta deixa a etapa pendente. O script pode colher e validar a identidade de um laudo. Cura, descarte e escalada baseados nele exigem conferência do Code no arquivo:linha e triagem pelo rito de **CODEX 4 e 5(b)**. Até receber essa entrada, o script conserva o laudo e publica a decisão de triagem se necessária. Descarte ganha motivo e segue ao Opus ou à lista do que falta, conforme o rito. Seguem a aprovação do Opus verificador do RED, o Opus final quando exigido e a conferência da sessão em `CANDIDATA PRONTA`, MÃO ÚNICA e lei. | `app/docs/PROMPTS.md:3364` · `.claude/skills/codex-e-agentes/SKILL.md:21–33` · `.claude/skills/cura-e-selos/SKILL.md:35–48` · `bin/disjuntor.py:879–923,2975–2978` |
| **6. Contagens e destinatários** | **Segunda reprovação procedente da mesma classe → Ronald. Três voltas sem repetição → sessão.** Classe vem da triagem conferida e é identificada pela regra e pelo predicado da falha. Contar uma ocorrência por classe por execução distinta, após oportunidade de cura. Debitar uma volta no primeiro lançamento efetivo daquela volta, inicial incluída. Contenção anterior à execução preserva a vez. Continuação autorizada conserva o histórico. As bordas **somam-se** ao B3, que arma na primeira reprovação final ou na terceira chamada Codex verificador triada procedente, bloqueia merge de MÃO ÚNICA e avisa em MÃO DUPLA. O piloto conserva a porta vigente de liberação do B3. Seguem também **CODEX 5(d)**, mais de três voltas Codex quando o PRINCÍPIO exige Opus, e **L-126**, construtor Opus com postmortem na segunda reprovação final quando aplicável. Seguem os encaminhamentos vigentes de achado menor e falha de desenho. | `app/docs/PROMPTS.md:3364` · `bin/disjuntor.py:134–137,879–884,1000–1049,1299–1332` · `.claude/skills/cura-e-selos/SKILL.md:42–53` · `.claude/skills/paradas-e-avais/SKILL.md:19–24` · `app/docs/LEIS.md:147` |
| **7. Vaga de outro produtor** | O observador do piloto roda fora da sessão e acompanha as **leases do repositório**, inclusive as de produtores alheios ao piloto. A espera bloqueante pela soltura do flock fornece um evento mesmo sem `fechou`. A sondagem solta o descritor antes de disputar a meta, e a foto sob a meta reconfere inodes, capacidade e a gêmea legada. Se houver vaga efetiva e obra apta na ORDEM VIVA, com dossiê e pré-requisito pousado, publicar uma decisão por borda de disponibilidade, deduplicada no registro. Revalidar a vaga na admissão. **Publicar a decisão não é `PUXADA`. Com a sessão disponível, ela puxa a obra apta NA HORA e registra `PUXADA <obra> -> vaga k`.** Com a sessão fechada, a decisão fica gravada para a retomada. O script encadeia só dentro da obra já admitida. | `bin/codex_pergunta.sh:495–532,598–625` · `bin/codex_admissao.py:166–176,186–215,224–279,301–307` · `bin/rc_sem_colher.py:260–269,303–336` · `.claude/skills/fila-e-dossie/SKILL.md:15–26` |
| **8. Pausa do piloto** | Ronald publica pausa própria do piloto, com dono, motivo e saída, usando o formato de `pausar.sh`. Pausa e autorização de início se ordenam pela mesma trava do piloto. Revalidar a geração na admissão e no último ponto de lançamento do construtor, RED, verificador, selos e suite, inclusive após espera por slot e antes do `GO` ou do envio à pista. Quem já cruzou a borda de lançamento termina e tem o recibo colhido, sem abrir etapa seguinte. Cancelamento fica no rito de volta superada, com identidade e trilha. Ao soltar, reconciliar antes de voltar a lançar. A pausa global de construtores mantém sua porta própria. | `bin/pausar.sh:17–30,39–74` · `bin/codex_pergunta.sh:534–552,938–989` · `bin/suite.sh:443–453` · `.claude/skills/paradas-e-avais/SKILL.md:32–42` |

## 2. As cinco linhas do CONTRATO-DE-INSTRUMENTO

1. **CONTRATO-DE-INSTRUMENTO — Quem chama.** A sessão admite e registra a `PUXADA` da obra apta da ORDEM VIVA na hora. O script encadeia etapas só dentro dessa admissão. O Codex constrói pelo wrapper no escopo permitido. A lista fechada é do Opus. `.claude/skills/fila-e-dossie/SKILL.md:15–27` · `CLAUDE.md:219–229` · `bin/codex_pergunta.sh:278–288`
2. **CONTRATO-DE-INSTRUMENTO — Quem espera.** O script espera os produtores e valida seus recibos. A sessão acorda pela primeira decisão pendente, confirma o ID e recupera pendências gravadas ao retomar. O script aceita o RED mecânico. O Code confere laudo usado em decisão, candidata pronta, MÃO ÚNICA e lei. Seguem o Opus verificador do RED e o Opus final. `app/docs/RELATO.md:66` · `app/docs/PROMPTS.md:3364` · `.claude/skills/codex-e-agentes/SKILL.md:21–33` · `.claude/skills/cura-e-selos/SKILL.md:35–48`
3. **CONTRATO-DE-INSTRUMENTO — Falha e limite.** Segunda procedente da mesma classe vai ao Ronald. Três voltas sem repetição vão à sessão. Valem também B3, CODEX 5(d) e L-126. Aplicam-se os prazos e motivos das portas. Timeout ou prova ausente, incompleta ou divergente exige reconciliação antes de avançar ou relançar. `app/docs/PROMPTS.md:3364` · `bin/codex_pergunta.sh:132–143,447–460` · `bin/disjuntor.py:1000–1049` · `.claude/skills/cura-e-selos/SKILL.md:42–48` · `app/docs/LEIS.md:147`
4. **CONTRATO-DE-INSTRUMENTO — Como se mede.** Por obra, registrar voltas, turnos por decisão, perdas, duplicatas e turnos por `.rc` intermediário. Medir separadamente publicação até confirmação e vaga efetivamente livre com obra apta até `PUXADA`, distinguindo sessão disponível e fechada. Esperado no piloto: zero perda, duplicata ou turno por `.rc` e puxada na hora com sessão disponível. `app/docs/PISTA.md:174–179` · `.claude/skills/fila-e-dossie/SKILL.md:15–20` · `app/docs/PROMPTS.md:3364`
5. **CONTRATO-DE-INSTRUMENTO — Quem desliga.** Ronald pausa o piloto com dono, motivo e condição de saída e decide a reversão do pouso próprio se houver perda, duplicata ou turno indevido. A pausa fecha admissões e lançamentos, preserva a coleta em voo e exige reconciliação antes de religar. `bin/pausar.sh:8–20,55–74` · `.claude/skills/paradas-e-avais/SKILL.md:32–42` · `app/docs/PISTA.md:174–179`

## 3. Arquivos previstos para a construção

- **Opus, lista fechada.** `bin/disjuntor.py`, `bin/codex_pergunta.sh`, `bin/codex_admissao.py`, `bin/hook_stop_fila1.py`, `.claude/settings.json`, `CLAUDE.md` e `.claude/skills/codex-e-agentes/SKILL.md`. Selos acoplados: `bin/tests/test_agente_no_modelo.sh`, `bin/tests/test_rc_sem_colher.sh`, `bin/tests/test_disjuntor.sh`, `bin/tests/test_codex_pergunta.sh`, `bin/tests/test_codex_n_vagas.sh`, `bin/tests/test_volta_intermediaria_rc.sh` e `bin/tests/test_suite_rota_pista.sh`. O juiz classifica o selo pelo texto da base **ou** da candidata. `CLAUDE.md:219–229` · `.claude/skills/codex-e-agentes/SKILL.md:24–36` · `bin/codex_pergunta.sh:278–288`
- **Codex construtor, via wrapper.** `bin/acorda.py` é o nome proposto para o executor, registro e consumidor do piloto. `bin/rc_sem_colher.py` fica com a consulta, `bin/pausar.sh` recebe a pausa do piloto, e `bin/volta_intermediaria.sh` e `bin/suite.sh` recebem a amarração da prova e da autorização de lançamento. `CLAUDE.md:223–229` · `bin/rc_sem_colher.py:424–467` · `bin/pausar.sh:55–74` · `bin/volta_intermediaria.sh:19–34` · `bin/suite.sh:418–453`
- **Registros da sessão no mesmo pouso.** `app/docs/BACKLOG.md` recebe o corte da ficha ACORDA. `app/docs/RELATO.md` recebe as cinco linhas revisadas e a trilha do contrato. A sessão confere o v4 pelo rito de instrumento antes de construir. `app/docs/BACKLOG.md:2299` · `app/docs/PISTA.md:174–180` · `.claude/skills/fila-e-dossie/SKILL.md:27`

## 4. [nao verificado] e como medir antes de construir

- **Base e pré-requisito.** A identidade Git exata da cópia e o pouso posterior de B3-SOLTA são [nao verificado]. Conferir no repositório autorizado o commit-base após os dois pousos, o recibo do merge de B3-SOLTA e os sítios vigentes. A cópia já mostra RAIAS 3 em `CLAUDE.md:198–212` e CODEX 1 na skill. `app/docs/RELATO.md:3–8` · `app/docs/PROMPTS.md:3364` · `.claude/skills/codex-e-agentes/SKILL.md:16–28`
- **Despertar nativo.** Versão instalada, settings efetivos, filtro do hook, teto de despertares e rearme após timeout são [nao verificado]. Ensaiar o mecanismo nativo em sessão descartável, com sinal antes, durante e depois do armamento, vários IDs, timeout em sessão ociosa, fechamento antes da confirmação e retomada. Medir o turno efetivo por ID. A retomada cobre a persistência. A entrega durante a ociosidade após expiração depende de demonstrar rearme sem turno vazio. `.claude/settings.json:3–73` · `app/docs/RELATO.md:66`
- **Vida do produtor, soltura e corte c12.** Sobrevivência fora da sessão, sinal geral de soltura e units c12 ativas são [nao verificado]. Inventariar os chamadores vivos e, em ensaio isolado, observar produtor externo, EOF normal, morte sem `fechou`, descendente ainda com o flock, gêmea legada e disputa pela vaga. Medir `fechou → flock livre → decisão → PUXADA` e provar que o observador não segura a vaga. Se houver despachante c12 instalado, identificar sua desativação e reconciliar o voo legado no mesmo corte. `bin/codex_pergunta.sh:495–532,598–625` · `bin/codex_admissao.py:224–279,301–307` · `app/docs/RELATO.md:59–75`
- **Linha de base e provas do piloto.** A série de tempos, perdas e duplicatas é [nao verificado]. Antes do patch, levantar os tempos com a trilha existente e reproduzir os controles das portas atuais em cópia isolada. Os selos do v4 devem cobrir queda entre reserva, lançamento e recibo, pausa antes do `GO`, laudo sem triagem, `ROTA VM`, árvore divergente e alteração só em arquivo protegido. O controle do Stop exige trilha de caminho limpo, pois `rc 0` e stdout vazio também cabem na falha aberta. `app/docs/PISTA.md:174–179` · `bin/volta_intermediaria.sh:19–46` · `bin/suite.sh:446–507` · `bin/hook_stop_fila1.py:1676–1710,1817–1820`

## 02/12 21:57 · sessao 798807cc088a · CUSTO-DE-COORDENACAO-OBRA-PRONTA-ACORDA · verificador · origem=Code

## P1. Onde o desenho falha contra o código atual

1. **BLOQUEIA — Despertar e retomada.** O v3 exige que a primeira decisão pendente acorde a sessão, inclusive se for publicada durante o armamento. Hoje a espera tira uma foto inicial, faz `find` de qualquer `*.rc` por `ctime` a cada 5 s por até 300 s e termina com o status do juiz inicial, inclusive após timeout. Os settings da cópia registram um Stop síncrono e `SessionStart` só para `compact` e `clear`. Faltam a borda por ID de decisão, a confirmação de consumo e o caminho de recuperação após timeout ou fechamento. A entrega pelo `asyncRewake` na instalação é [nao verificado]. `bin/disjuntor.py:2144–2151` · `.claude/settings.json:3–13,34–73` · `app/docs/RELATO.md:66`

2. **BLOQUEIA — Identidade da execução e recuperação.** O v3 supõe que pode retomar pela chave obra + volta + etapa + execução. `rc_sem_colher.py` escolhe o `.rc` mais novo por obra e usa caminho e `HH:MM` para conferir a marca no RELATO. O wrapper emite `.rc` próprio só para o construtor, quando chegou ao caminho elegível do trap, e `.id` no sucesso com SHA **da resposta**. O `.rc` sai antes do fechamento do pipe do titular e do `CODEX_RESULTADO`. Nenhum desses sinais sozinho comprova a execução, a árvore candidata e a soltura da vaga que o v3 precisa reconciliar antes de relançar. `bin/rc_sem_colher.py:135–181,424–467` · `bin/codex_pergunta.sh:715–744,1070–1085`

3. **BLOQUEIA — Árvore provada e selos de host.** O v3 exige recorte, laudo e inteira da mesma candidata. `--volta` calcula labels pelo diff de `app/` até o `HEAD`, enquanto a pista pode testar uma foto do `app/` sujo sobre esse `HEAD`, deixando de fora alterações não commitadas em `bin/` e `.claude/`. O verificador do wrapper lê o commit passado por hash. Além disso, chamar `suite.sh` diretamente pula o ruff e o selo do disjuntor que a porta da volta intermediária chama à parte. Uma suite verde pode, portanto, deixar de provar o delta protegido da própria ACORDA. A inteira da candidata também precisa permanecer distinta da certificação da árvore de pouso e do `APROVA-DIFF` guardado. `bin/vizinhos_da_volta.py:25–30,126–132` · `bin/suite.sh:195–216,418–439,453–498` · `bin/codex_pergunta.sh:768–785` · `bin/volta_intermediaria.sh:19–34` · `bin/pista_certifica.sh:2–17` · `bin/disjuntor.py:1310–1321,1449–1455`

4. **BLOQUEIA — Porta da chamada direta.** O v3 supõe que chamar o wrapper por dentro do script conserva as mesmas guardas. O censo do construtor de fato roda dentro do wrapper. Já a varredura B3 da chamada de verificador e a guarda `ANEXO-ENXUTO` rodam no `PreToolUse`, que examina o texto do Bash apresentado pela sessão. Uma chamada interna ao wrapper precisa ter um caminho explícito para essas guardas. `bin/codex_pergunta.sh:579–584` · `bin/disjuntor.py:1744–1760,2434–2447,2457–2469`

5. **BLOQUEIA — RED mecânico, triagem e aprovação.** O desenho deixa um laudo intermediário disparar cura ou escalada automática. A triagem atual confere papel, sidecar e SHA da resposta e recebe `procedente` ou `descartado` do chamador. Ela não valida o achado nem conhece sua classe. O aval delega o RED mecânico e preserva o Opus verificador. Usar afirmações intermediárias do Codex para decidir uma cura exige resolver também a conferência do Code prevista em CODEX 4 e 5(b). `bin/disjuntor.py:879–923,2975–2978` · `.claude/skills/codex-e-agentes/SKILL.md:21–23` · `.claude/skills/cura-e-selos/SKILL.md:35–46` · `app/docs/PROMPTS.md:3364`

6. **BLOQUEIA — Três contagens com efeitos diferentes.** O v3 conta duas reprovações procedentes da mesma classe e três voltas automáticas totais. O B3 arma na primeira reprovação final ou na terceira chamada Codex verificador triada como procedente, quaisquer que sejam as classes. Ele trava o merge de MÃO ÚNICA, com aviso em MÃO DUPLA. Já CODEX 5(d) escala **depois de mais de três** voltas quando o PRINCÍPIO exige Opus. A transição do v3 precisa publicar a decisão da sessão no teto sem apagar o B3, sem liberar merge por conta própria e sem tornar 5(d) inalcançável numa continuação autorizada. `bin/disjuntor.py:134–137,879–884,1000–1049,1299–1332` · `.claude/skills/cura-e-selos/SKILL.md:42–48` · `app/docs/CORTES.md:628`

7. **BLOQUEIA — Vaga livre de outro produtor.** O término de um filho próprio não cobre a vaga que outro produtor soltou. No construtor Codex, `fechou` é gravado ainda com a lease presa. O titular solta no EOF, e a admissão reconfere os flocks. O v3 ainda precisa ligar essa soltura à prova de obra apta e à publicação única, inclusive enquanto a sessão estiver fechada. Um evento geral de vaga efetivamente livre e a sobrevivência do produtor à sessão fechada são [nao verificado]. `bin/codex_pergunta.sh:495–532,598–625` · `bin/codex_admissao.py:166–176,260–279,301–307` · `.claude/skills/fila-e-dossie/SKILL.md:15–20`

8. **BLOQUEIA — Pausa do piloto.** `pausar.sh` grava dono, motivo e saída. A integração especial existente é a pausa de **todos os construtores Codex do repositório**, que o wrapper reconfere antes do `GO`. Ela não é a porta de admissão do piloto nem cobre RED, verificação e suite. O contrato do v3 precisa definir onde a pausa impede novas admissões e lançamentos e como preserva ou encerra o que já está em voo. `bin/pausar.sh:17–30,55–74` · `bin/codex_pergunta.sh:534–552,938–968`

- **MENOR — Ajustes no mapa do código.** O Stop usa `text=True` sem `errors='replace'` e converte erro de leitura em “checador não rodou”. A prova de `ESPERANDO` já é compartilhada com a consulta, com `memoriza=False`. Para o selo do Stop, `rc 0` e stdout vazio também cabem na falha aberta. Na suite, `ROTA VM` pode ocorrer antes do aceite ou após recusa sem execução. O v3 já manda conservar a candidata pendente nesse caso. Timer e service da c12 em produção [nao verificado]. `bin/hook_stop_fila1.py:143–153,896–906,1676–1710,1817–1820` · `bin/rc_sem_colher.py:322–336` · `bin/suite.sh:446–478,501–507`

## P2. Respostas do Ronald contra as regras vigentes

| Resposta | Confronto e efeito do aval |
|---|---|
| **1** | **Contraria com corte literal para o mesmo pouso.** RAIAS 3 manda acordar no primeiro `.rc` ou em cinco minutos, colher e despachar. A ficha exige despertar por ociosidade, prevê `OBRA PARADA` e veda instrumento novo. A resposta troca o gatilho por decisão e passa OCIOSA/PARADA a diagnóstico. O corte ainda precisa aparecer nos sítios vigentes e no selo que compara o texto com `ESPERA_UNICA`. `CLAUDE.md:198–212` · `app/docs/BACKLOG.md:2299` · `bin/tests/test_agente_no_modelo.sh:313–326` |
| **2** | **Corte literal de CODEX 1.** A skill ainda atribui à sessão conferir o motivo do RED e o mutante. A resposta delega o aceite mecânico e conserva o Opus verificador e o final. **Contraria sem corte explícito de CODEX 4 e 5(b)** se a restrição da conferência à candidata pronta, MÃO ÚNICA e lei for usada para deixar o script decidir, por laudo intermediário, uma cura ou escalada. Essas linhas ainda exigem conferir a evidência antes de usá-la na decisão. `.claude/skills/codex-e-agentes/SKILL.md:21–33` · `.claude/skills/cura-e-selos/SKILL.md:35–48` |
| **3** | **Compatível.** A lista fechada continua com o Opus, incluindo o wrapper, o disjuntor, o Stop e os selos que os nomeiam. `CLAUDE.md:223–229` · `.claude/skills/codex-e-agentes/SKILL.md:24–28` · `bin/codex_pergunta.sh:278–288` |
| **4** | **Corte literal para as duas novas bordas do piloto.** A segunda procedente da mesma classe vai ao Ronald, e três voltas sem repetição vão à sessão. A resposta preserva expressamente CODEX 5(d). O aval de 24/11 no CORTES confirma a segunda reprovação da mesma classe **para o NOTURNO**. A formulação geral atribuída a 24/11 está no anexo e sua fonte independente é [nao verificado]. Interpretar as duas bordas como substituição do B3, de 5(d) ou da passagem ao construtor Opus com postmortem após a segunda reprovação final da L-126, quando aplicável, contraria essas regras **sem corte**. `app/docs/CORTES.md:628–629,644` · `app/docs/LEIS.md:147` · `.claude/skills/paradas-e-avais/SKILL.md:19–24` · `.claude/skills/cura-e-selos/SKILL.md:44–53` |
| **5** | **Compatível quanto à autoria da admissão.** A sessão continua admitindo e registrando a `PUXADA`. A resposta autoriza literalmente guardar a decisão para a retomada com a sessão fechada. Se publicar a decisão passar a valer como puxada, ou autorizar adiá-la com a sessão disponível, contraria **sem corte** a obrigação de puxar a obra apta `NA HORA`. A resposta mantém VAGA-NUNCA-OCIOSA. `.claude/skills/fila-e-dossie/SKILL.md:15–20` · `app/docs/PROMPTS.md:3364` |

## P3. As cinco linhas no RELATO

**BLOQUEIA — O contrato solicitado está ausente da cópia.** A busca pelo prefixo exato retornou zero linhas. O RELATO registra o aval, remete as cinco linhas ao rascunho e ainda traz a pergunta de lei. Isso não cumpre o registro de cinco linhas no próprio RELATO exigido antes da construção. `app/docs/RELATO.md:7,131–132,187` · `app/docs/PISTA.md:174–180` · `.claude/skills/fila-e-dossie/SKILL.md:27`

As cinco linhas **do anexo** também precisam de ajuste antes de valerem como transcrição do aval. “Quem chama” preserva a admissão pela sessão e a lista fechada. “Quem espera” descreve o mecanismo, mas não fixa onde ficam a conferência e os dois papéis do Opus. “Falha e limite” omite os destinatários distintos no segundo achado da classe e no teto. “Medida” propõe critérios do piloto. “Quem desliga” propõe pausa e reversão. Esses dois últimos itens pertencem ao contrato de instrumento, mas seus detalhes não são respostas 1–5. `app/docs/RELATO.md:132,187` · `app/docs/PROMPTS.md:3364` · `app/docs/PISTA.md:174–179` · `.claude/skills/codex-e-agentes/SKILL.md:21–33`

A condição de início continua aberta no registro. O RELATO anota o pouso da ENXUTO e a reprovação da árvore de merge da B3-SOLTA, com cura e novo Opus final pendentes. Pouso posterior da B3-SOLTA e identidade Git exata da cópia [nao verificado]. `app/docs/RELATO.md:3,7–8` · `app/docs/PROMPTS.md:3364`

BLOQUEIA 9

## 02/12 21:51 · sessao 4be4d373e9ea · TURNO-ABERTO-CLASSE · verificador · origem=Code

**BLOQUEIA 3 para PROD.** Um commit confirmado pode ficar sem o desfecho durável no JSONL. Uma falha após o último commit pode sair com código 0, sem `LOTE_PARADO` e com `concluiu=false`. Um rollback decidido antes do commit pode deixar uma `INTENCAO` que a reentrada classifica como commit indeterminado. `ta_apply_v6.py:886–891`, `ta_apply_v6.py:925–949`, `ta_apply_v6.py:1032–1079` [nao verificado]

A numeração abaixo segue o anexo colado. A identidade byte a byte com `2185ac1f…`, o resultado de `SOMBRA_REAL` v6 e o comportamento observado em PROD ficam [nao verificado]. `ta_apply_v6.py:17–18`

## 1. Os três bloqueios da v5, refeitos contra a v6

| Bloqueio da v5 | Resultado na v6 |
|---|---|
| **1. Commit sem recibo gravado** | **Fecha o caso original.** Se o commit de `37274` retorna e o stdout falha em `TRAVA`, `DML` ou `REVERSAO_PENDENTE`, o JSONL já recebeu `INTENCAO` com o recibo completo e `COMMITADO`. **Bloqueio 1 da v6:** se a escrita de `COMMITADO` falha antes de acrescentar a linha, o banco já confirmou `37274`, mas o JSONL fica só com `INTENCAO`. As preimagens, pós-imagens e IDs estão preservados. O desfecho confirmado pode faltar, ficar truncado ou ficar sem confirmação de durabilidade. A execução corrente já pode listar o chamado como commitado, enquanto a reentrada o trata como indeterminado. `ta_apply_v6.py:383–411`, `ta_apply_v6.py:850–877`, `ta_apply_v6.py:886–891`, `ta_apply_v6.py:925–959` | [nao verificado]
| **2. Falha pós-commit sem `LOTE_PARADO`** | **Fecha os dois exemplos dentro de `pos_check`.** `TypeError` gera `LOTE_PARADO` e propaga. `SystemExit(0)` gera `LOTE_PARADO` e passa a código 1. **Bloqueio 2 da v6:** se `SystemExit(0)` ocorre em `emitir("TRAVA")` do último chamado, depois de gravar `COMMITADO`, a checagem final nem começa. O handler de `main` deixa a exceção passar. Como todos já constam em `commitados`, `incompleto` é falso e o código 0 sobrevive. Sai `RESUMO concluiu=false`, sem `LOTE_PARADO`. `ta_apply_v6.py:937–950`, `ta_apply_v6.py:978–982`, `ta_apply_v6.py:997–1011`, `ta_apply_v6.py:1044–1079` | [nao verificado]
| **3. `concluiu=true` com pendente** | **Fecha.** Refeito com `55P03` na trava de `40131`, o último chamado entra em `adiados` e em `pendentes`. Mesmo que o pós-check final do prefixo passe, saem `LOTE_INCOMPLETO` e `RESUMO concluiu=false`, com `SystemExit(1)`. A expressão de `concluiu` também exclui qualquer `incerto`. `ta_apply_v6.py:900–902`, `ta_apply_v6.py:927–944`, `ta_apply_v6.py:968–980`, `ta_apply_v6.py:1057–1079` |

**Bloqueio 3 da v6 — rollback conhecido vira indeterminado na reentrada.** Em `37274`, deixe a gravação e o `fsync` de `INTENCAO` terminarem com o tempo observado já em `5,1 s`. A guarda seguinte levanta `Fora` antes de chamar o commit. O ato reverte e o resumo corrente põe `37274` em `pendentes`. O JSONL fica com `INTENCAO` sem desfecho. Ao reler a mesma foto, a v6 põe `37274` em `commit_indeterminado` e veta o APPLY mesmo se o banco ainda corresponder à foto. O leitor só aceita `COMMITADO` e `INDETERMINADO` como desfechos. `ta_apply_v6.py:383–411`, `ta_apply_v6.py:919–938`, `ta_apply_v6.py:1032–1038`, `ta_apply_v6.py:1057–1065` [nao verificado]

## 2. Banco, foto e JSONL por ramo

Em APPLY, o JSON de reversão é a foto inicial, aberta para leitura. As gravações por chamado vão ao arquivo irmão `<nome-da-foto>.atos.jsonl`. Cada ato tem seu próprio `atomic`, então os commits anteriores permanecem quando o chamado corrente falha. `ta_apply_v6.py:367–388`, `ta_apply_v6.py:893–895`, `ta_apply_v6.py:969–982`, `ta_apply_v6.py:1032–1043` [nao verificado]

| Ramo | Banco e JSONL do chamado corrente |
|---|---|
| `55P03` após `pedido`, antes de iniciar commit | Rollback do ato, sem recibo unitário nesse caminho de trava. Entra em `adiados`, emite `ADIADO` e o lote pode tentar o próximo. A cerca preserva o `55P03` capturado mesmo se uma porta interna o engolir. `55P03` fora dessa condição segue como erro de banco ou, se o commit já iniciou, como tentativa indeterminada. `ta_apply_v6.py:725–732`, `ta_apply_v6.py:748–755`, `ta_apply_v6.py:900–902`, `ta_apply_v6.py:927–944` | [nao verificado]
| Timeout ou veto antes do commit | `transaction_timeout=4900ms` e `statement_timeout=4s` são limites do servidor. Um erro de banco que chega ao script antes do commit para o lote, salvo o ramo específico de `55P03`. Se falhar o próprio `SET SESSION`, ainda não há `TRAVA` unitária. Vetos da cerca, do fecho, do delta ou da fila revertem o ato antes de `INTENCAO`. Se falhar a guarda de `5 s` depois do `fsync`, sobra a intenção do bloqueio 3. A cerca memoriza especificamente `55P03`. Uma dependência pode capturar outro erro, cabendo às verificações seguintes vetar o estado resultante. `ta_apply_v6.py:725–755`, `ta_apply_v6.py:782–847`, `ta_apply_v6.py:893–938`, `ta_apply_v6.py:1045–1054`, `app/chamados/signals.py:112–119` |
| Erro ou interrupção durante o commit, antes de registrar seu retorno | O resultado no banco é indeterminado para o script. A `INTENCAO` já foi sincronizada. O `finally` acrescenta o PK a `incertos` e tenta gravar `INDETERMINADO`. Se essa gravação falhar, o desfecho pode faltar ou ficar incompleto. Se o commit retorna e a duração medida é `>= 5 s`, o ato permanece confirmado e o lote para depois do pós-check, se chegar a essa guarda. `ta_apply_v6.py:886–891`, `ta_apply_v6.py:925–938`, `ta_apply_v6.py:973–982` | [nao verificado]
| `TypeError`, outro erro, `SystemExit` ou `KeyboardInterrupt` dentro de `pos_check` | Os atos confirmados e seus desfechos permanecem. A guarda tenta `LOTE_PARADO` com classe da exceção, chamado e fase. A exceção propaga, com normalização de `SystemExit` que representaria código 0. O resumo, se emitido, tem `concluiu=false`, inclusive se a falha for no pós-check do último chamado e todos os atos estiverem commitados. `ta_apply_v6.py:937–938`, `ta_apply_v6.py:978–982`, `ta_apply_v6.py:997–1011`, `ta_apply_v6.py:1044–1076` | [nao verificado]
| `OSError` de arquivo ou saída | Na abertura, no `flock` ou no `fsync` do diretório do JSONL, o lote ainda não começou. Na escrita de `INTENCAO`, o ato reverte e a linha pode estar ausente, parcial ou completa sem confirmação de durabilidade. Na escrita de `COMMITADO`, vale o bloqueio 1. Se falhar a criação da foto em `SO_FOTO` ou `SOMBRA_REAL`, nenhum ato terá sido aplicado e a foto pode estar ausente, parcial ou completa. Para mensagens de encerramento há fallback de stdout para stderr em `OSError` ou `ValueError`. Se ambos falham, a mensagem pode faltar e `DB.close()` ainda é tentado pelo `finally` interno. `ta_apply_v6.py:206–210`, `ta_apply_v6.py:350–388`, `ta_apply_v6.py:925–959`, `ta_apply_v6.py:1018–1043`, `ta_apply_v6.py:1045–1076` | [nao verificado]
| `SystemExit` ou `KeyboardInterrupt` fora de `pos_check` | Antes da tentativa de commit, o ato reverte, com possível `INTENCAO` se já escrita. Durante a tentativa, vale o ramo indeterminado. Após confirmação, o commit permanece e o JSONL depende de onde ocorreu a interrupção. O handler externo não captura essas classes para emitir `LOTE_PARADO`. Se há pendência, `finally` tenta `LOTE_INCOMPLETO` e força código 1 para `SystemExit`. Uma interrupção entre atribuir `fim_commit` e acrescentar o recibo à lista ainda permite `COMMITADO` no JSONL com o PK aparecendo como pendente no resumo corrente. `ta_apply_v6.py:886–891`, `ta_apply_v6.py:925–949`, `ta_apply_v6.py:1045–1076` | [nao verificado]

**Resposta direta.** O caminho de commit exige o recibo prévio sincronizado em `INTENCAO`, mas pode deixar **commit confirmado sem desfecho durável**. O script só escreve `COMMITADO` após o retorno de `commit_real()`. A fórmula de `concluiu` impede `true` com adiado, indeterminado ou pendente. `ta_apply_v6.py:383–388`, `ta_apply_v6.py:886–891`, `ta_apply_v6.py:925–938`, `ta_apply_v6.py:1057–1065` [nao verificado]

## 3. Reentrada com a mesma foto

- **Zero DML do ato, zero segunda trilha e zero retomada do restante** quando já há histórico. O script lê o JSONL sob `flock` exclusivo antes da preparação global. Um par `INTENCAO` + `COMMITADO` põe o PK em `ja_commitados_antes`. Se `37274` segue encerrado, a preparação para em `alvo_ausente_ou_nao_vivo:37274`, antes da comparação da foto e de `executar_lote`. Mesmo que a preparação e a comparação passem, `foto_com_atos_anteriores` veta a execução. `ta_apply_v6.py:367–372`, `ta_apply_v6.py:391–411`, `ta_apply_v6.py:437–439`, `ta_apply_v6.py:509–517`, `ta_apply_v6.py:1032–1043`, `app/chamados/catalogo/motor.py:24–30`
- `INTENCAO` sem desfecho e `INTENCAO` seguida de `INDETERMINADO` ficam ambas em `commit_indeterminado`. O arquivo distingue as duas formas pela presença da segunda linha. O resumo as reúne e o leitor não resolve o resultado pelo banco. Uma linha sem `\n` veta a leitura. Se a intenção anterior já foi lida, o PK fica em `incertos` mesmo com o veto no desfecho truncado. `ta_apply_v6.py:391–411`, `ta_apply_v6.py:1032–1038`, `ta_apply_v6.py:1057–1065` [nao verificado]

## 4. Escritor, exceções, relógio e SQL

- **Nenhum novo escritor de domínio apareceu no caminho da v6.** `aplicar` continua chamando `renovar_contexto` e `julgar_celula`. A cerca existe durante `aplicar`, observa DML por verbo e tabela, vigia push e emissão, executa apenas callbacks reconhecidos e preserva o primeiro veto. O fecho posterior confere estado encerrado, identidade e vivacidade das perguntas e lastro da saída. O delta confere preimagens, alvos e inventário de trilha. Para `CH`, `PG` e `CelulaDia`, o delta delimita as linhas. Para `Justificativa`, também delimita as colunas. A atribuição de cada comando efetivo a uma porta em `SOMBRA_REAL` v6 fica [nao verificado]. `CLAUDE.md:32`, `ta_apply_v5.py:637–699`, `ta_apply_v6.py:712–755`, `ta_apply_v6.py:758–839`, `ta_apply_v6.py:916–925`, `app/chamados/services/foto_e4b.py:51–84`
- **Exceções.** O script usa `except` tipados. A cobertura ampla do pós-check vem de `finally`. Há `except Exception` nas dependências, por exemplo no S143, na lavra da pergunta, na precedência do cartório e no recálculo. `ta_apply_v6.py:206–210`, `ta_apply_v6.py:725–732`, `ta_apply_v6.py:927–932`, `ta_apply_v6.py:997–1011`, `ta_apply_v6.py:1045–1054`, `app/chamados/signals.py:118`, `app/chamados/veredito_lavrado.py:265`, `app/ponto/services/cartorio.py:2127`, `app/ponto/services/fechamento.py:1401`
- **Relógios.** O script captura `timezone.now()` uma vez e fixa a função durante o lote. `monotonic()` continua real e inclui o tempo de persistir `INTENCAO` na medição até o retorno do commit. Os timeouts correm no servidor. Há também relógio de banco fora do patch se houver inserção de `DecisaoPergunta`: `entrada_em` usa `db_default=Now()`. A ocorrência dessa inserção no lote v6 fica [nao verificado]. `ta_apply_v6.py:886–900`, `ta_apply_v6.py:925–938`, `ta_apply_v6.py:1015–1016`, `app/ponto/services/fechamento.py:717`, `app/chamados/models.py:4445–4463`, `app/chamados/models.py:4867–4868`
- **SQL explícito.** Um `cursor.execute`, em `sql()`. Os nove comandos são `SELECT current_database(), current_schema()`, `SHOW server_version_num`, `SET SESSION transaction_timeout` de `60s` e de `4900ms`, os dois `SET TRANSACTION` (`REPEATABLE READ, READ ONLY` e `READ COMMITTED`), os dois `SET LOCAL` de timeout e `SET CONSTRAINTS ALL IMMEDIATE`. Este último atua na transação do chamado e força a checagem das constraints diferidas. O caminho de folha usa recálculo somente-leitura e montagem em memória. `ta_apply_v6.py:237`, `ta_apply_v6.py:256–267`, `ta_apply_v6.py:536–566`, `ta_apply_v6.py:748`, `ta_apply_v6.py:893–898`, `app/ponto/services/fechamento.py:613`, `app/folha/export.py:795`

## 5. Quem escreve e quem lê os campos no app

A tabela rastreia os campos alcançáveis pelas portas do ato. O conjunto efetivamente alterado por chamado em v6 fica [nao verificado]. `JUIZES.md` indica as autoridades de decisão e remete ao código vivo. `ta_apply_v6.py:807–839`, `ta_apply_v6.py:850–877`, `app/docs/JUIZES.md:7–15`

| Campos | Escritor e leitores |
|---|---|
| **Chamado — `contexto_json.marcos_faltantes`, `atualizado_em`** | `renovar_contexto` grava o JSON e inclui `atualizado_em`. `lastro.marcos_acesos` lê os marcos e a ata. O painel lê `atualizado_em` na versão do placar. O cartório pode chamar `_espelhar_marcos`, que usa a mesma porta e pode gravar também `_marco_por`. Leitor de `_marco_por` neste fluxo [nao verificado]. `app/chamados/services/contexto.py:52`, `app/chamados/services/contexto.py:82–105`, `app/chamados/models.py:80`, `app/ponto/services/lastro.py:75`, `app/ponto/services/lastro.py:170–180`, `app/chamados/services/painel.py:65`, `app/ponto/management/commands/detectar_ausencias.py:544–568` |
| **Chamado — `status_local`, `resolvido_em`, `via_encerramento`, `atualizado_em`, `urgencia`, `urgencia_original`** | O cartório chama `reconciliar`, que consulta `decidir` e grava via `_gravar_estado`. O par de urgência entra quando há rebaixamento. S143 e a fila leem `status_local`, `verbos` lê `resolvido_em`, I16 lê `via_encerramento`, e a própria transição lê o par de urgência para restaurá-lo. É a autoridade de Chamados indicada em `JUIZES.md`. `app/ponto/services/cartorio.py:1587`, `app/chamados/models.py:240–265`, `app/chamados/models.py:304–308`, `app/chamados/models.py:479–493`, `app/chamados/models.py:661–694`, `app/chamados/signals.py:91–105`, `app/chamados/services/painel.py:188–190`, `app/chamados/services/verbos.py:253–262`, `app/chamados/management/commands/auditar_invariantes_chamados.py:1077–1078`, `app/docs/JUIZES.md:37`, `app/docs/JUIZES.md:62–66` |
| **Pergunta — `materializada_em`, `materializada_por_id`, `via_resolucao`, condicionalmente `respondida_em`, `validada_em`, `validada_por_id`; lavra `veredito_lavrado`, `julgado_em`, `janela_expira_em`** | S143 e a absolvição pela célula usam `carimbar`. S143 pode pedir `resposta='validar'` e relavra. `veredito_lavrado.lavrar` escreve o trio da lavra. C6, histórico e validação leem o carimbo e a resposta projetada, o placar lê `validada_por_id` e a tarefa do dia lê a lavra via `esta_stale`. A autoridade de validação em `JUIZES.md` distingue o ato de validar dos demais escritores de `validada_em`. `app/chamados/services/disputa_emissao.py:2120–2125`, `app/chamados/reconciliador.py:699`, `app/chamados/models.py:3467–3529`, `app/chamados/veredito_lavrado.py:213–234`, `app/chamados/veredito_lavrado.py:270–275`, `app/chamados/juizes.py:1502–1553`, `app/chamados/services/historico.py:96–111`, `app/chamados/services/validacao.py:381–382`, `app/chamados/services/verbos.py:263–270`, `app/chamados/services/tarefa_do_dia.py:486–489`, `app/docs/JUIZES.md:38–39`, `app/docs/JUIZES.md:81–87` |
| **Sequência `DecisaoPergunta` — pergunta, `ato`, `ato_em`, `ato_por_id`, `ato_texto`, `ato_motivo`, `resposta_mantem_validacao` e metadados de entrada** | Se o carimbo produz atos, grava por `DecisaoPergunta.registrar`. `leitura` reduz a sequência para resposta e validação, e `divergencia_ato_x_coluna` lê os metadados de entrada. `JUIZES.md` aponta a sequência como insumo da tarefa do dia. `app/chamados/models.py:3484–3529`, `app/chamados/models.py:4415–4463`, `app/chamados/models.py:4587–4614`, `app/chamados/models.py:4648`, `app/chamados/models.py:4829–4868`, `app/docs/JUIZES.md:81–87` |
| **Célula — `veredito`, `veredito_via`, `veredito_em`, `protestos`, `ata`, `status_dia`, `status_rotulo`** | O cartório fornece os fatos. A porta da célula lavra os campos e persiste via `salvar_e_emitir`. `fatos_do_dia` fornece a precedência e `carimbar_precedencia` a grava na ata. Lastro lê as lâmpadas, folha lê veredito e protestos, o serviço de veredito lê via e instante, e `status_do_dia_lavrado` lê status e rótulo. `app/ponto/services/cartorio.py:1905–1931`, `app/ponto/services/cartorio.py:2065–2074`, `app/ponto/portas/celula.py:994–1003`, `app/ponto/portas/celula.py:1046–1066`, `app/ponto/portas/celula.py:1127–1142`, `app/ponto/portas/celula.py:1242–1254`, `app/ponto/services/lastro.py:82–94`, `app/folha/export.py:1422–1432`, `app/ponto/services/veredito_celula.py:104–111`, `app/ponto/status_dia.py:286–289`, `app/docs/JUIZES.md:127–134` |
| **Célula — `julgada_em`, `impressao`, `ausencia_id`, `tem_entrada`, `tem_saida`, `insumos_em`** | `carimbar` grava com os campos da lavra. O cartório lê `julgada_em` e `impressao` para decidir se a célula já está em dia. O vigia B5 lê os campos de ausência, batida e insumos. `app/ponto/portas/celula.py:1218–1238`, `app/ponto/services/cartorio.py:1443`, `app/ponto/management/commands/vigia_b5_ausencia.py:55–80` |
| **Justificativa — `status`, `descricao`; nota no fio** | `rejeitar_justificativas_dos_chamados` grava os dois campos no fecho elegível. A seleção de pendentes lê `status`, e o painel lê ambos. `nota.anexar_ocorrencia` grava a nota com chamado, autoria, conteúdo, hash e chave de evento, conforme o ramo. Histórico e tela leem a nota, e a própria porta lê a chave para deduplicar. `app/ponto/services/cartorio.py:48–56`, `app/ponto/services/cartorio.py:1587–1592`, `app/ponto/services/justificativa.py:279–288`, `app/ponto/services/justificativa.py:351–353`, `app/templates/ponto/partials/painel_justificativa.html:9`, `app/templates/ponto/partials/painel_justificativa.html:33–36`, `app/chamados/services/nota.py:75–109`, `app/chamados/services/historico.py:80–85`, `app/templates/chamados/detalhe_local.html:90–111` |
| **Outbox `EventoCelula` e `LogAuditoria`** | `emitir_evento_celula` insere célula, colaborador e data, com timestamp e defaults do modelo. O consumidor lê a fila por `processado_em`, `tentativas` e `criado_em`, agrupa por colaborador, usa a data nos serviços e grava `processado_em`, `tentativas` e `erro` em transação própria. Na auditoria, `core.observ.evento` insere usuário, ação, modelo, objeto, descrição, antes/depois, IP e ator. Tela, histórico e leitores de trilha consomem esses campos. `app/ponto/portas/celula.py:981–1003`, `app/chamados/models.py:3622–3639`, `app/escala/models.py:1871–1877`, `app/chamados/reconciliador.py:1389–1392`, `app/chamados/reconciliador.py:1493–1500`, `app/chamados/reconciliador.py:1549–1557`, `app/chamados/rejuncao.py:130`, `app/core/observ.py:127–153`, `app/core/models.py:295–307`, `app/templates/core/log_auditoria.html:55–74`, `app/chamados/services/historico.py:86–95`, `app/ponto/services/veredito_celula.py:115–122`, `app/ponto/services/flip_batida.py:89` |

**Disputa é um caso de veto.** A cerca permite `UPDATE` em `DisputaSupervisao`, e o S143 pode chegar à porta canônica `DisputaSupervisao.fechar`, que grava `fechada_em`, `fechada_por`, `resolucao` e `motivo_fechamento`. Uma mudança líquida nessa tabela é vetada pelo delta antes do commit, pois ela não está entre os alvos atualizáveis do ato. O juiz de fechamento da disputa é `pode_fechar`, como indica `JUIZES.md`. `ta_apply_v6.py:221–223`, `ta_apply_v6.py:807–839`, `app/chamados/services/disputa_emissao.py:2219–2231`, `app/chamados/models.py:2038`, `app/chamados/models.py:2191–2195`, `app/docs/JUIZES.md:65`

_9681 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
