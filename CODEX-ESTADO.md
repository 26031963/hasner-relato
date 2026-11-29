# CODEX-ESTADO

> Ultima resposta processada: **29/11/2026 10:49** · publicado em **29/11/2026 10:49** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 29/11 10:49 · sessao 59c43bea7216 · FIM-DE-SEMANA-JA-OS-6-DO-RETRATO · sonda · origem=Code

Rodei a sonda anexa como está. A execução local parou em `ModuleNotFoundError: No module named 'django.core'`, antes de abrir o shell ou consultar o banco. A análise usa a saída raspada fornecida e o código da cópia. `app/manage.py:11`.

1. **A guarda que mantém o 36424 vivo na decisão sondada é `_gate_pergunta_viva`.** A pergunta **52715**, ancorada no 36424, continua viva pelo C6 mesmo com o chamado projetado como `resolvido`. A competência do fato está aberta e o plano devolve `reatas=None`. A guarda retorna `False`. Qual entrada de produção chegou à guarda numa passada anterior **[nao verificado]**. `app/chamados/models.py:368–414,429–450,708–712`.

2. **`_decisao_do_fechamento` recusa.** A matriz permite `em_analise → resolvido`, e as guardas de premissa e de conversa passam. A decisão completa devolve `None` pelo motivo `pergunta_viva_na_competencia_aberta`. A 52715 está sem resposta, sem validação e sem materialização. Seu marco `fim` está aceso, mas o degrau que usa essa evidência antes do veredito exige materialização. O degrau seguinte lê `cobranca_indevida` em `VEREDITOS_ACUSAM` e mantém a pergunta viva. Esse mesmo veredito exclui a 52715 do seletor E2. `app/chamados/catalogo/motor.py:110–117`, `app/chamados/models.py:691–712,441–450`, `app/chamados/juizes.py:1502–1524,1547–1570`, `app/chamados/reconciliador.py:747–762`, `app/escala/models.py:1780`.

3. **A lavra atual retém 01/11.** O retentor entra no ramo `c.veredito in CelulaDia.VEREDITOS_ACUSAM`. O único protesto, `COBRANCA_SEM_FURO`, fica fora das duas isenções desse ramo. O dia sai como `espelho_cobranca_indevida` e o export retorna `fora / furo_espelho`. `app/folha/export.py:1282–1297,1409–1431,1086–1091`, `app/ponto/supra_juiz.py:47–49`, `app/escala/models.py:1780`.

4. **Quantos dos 25 SC-A repetem esse predicado: [nao verificado].** O BACKLOG registra 25 colab-dia na medição de abertura. A sonda avalia a guarda e o plano C6 apenas para o 36424. `app/docs/BACKLOG.md:2414`, anexo `r.md`, seção 2 **[nao verificado]** na cópia.

### Entrega ao construtor

**Sítio mínimo proposto:** a seleção `_protesta` do cartório e o encaminhamento já existente para **lavra → E2 → `reconciliar` → rejulgamento**. O caso chega com `marcos_acesos=None` porque o chamado `turno_aberto/saida_pendente` carece de marcos nomeados no contexto. O recorte a tratar é o chamado com dia forte, premissa de turno morto no catálogo e prova positiva, pelo juiz do marco, de que o `fim` da pergunta ancorada está aceso na ata do próprio julgamento. Encaminhar esse caso pela sequência existente permite que E2 leia a nova lavra antes de a porta conferir C6. A eficácia desse ajuste em execução está **[nao verificado]**. `app/ponto/services/lastro.py:62–79,170–181`, `app/chamados/reconciliador.py:248–265`, `app/chamados/juizes.py:974–1021`, `app/ponto/services/cartorio.py:1469–1507,1575–1578,1019–1049`.

**RED 1 ajustado.** Reproduzir o 36424 vivo e na fila, sem marcos nomeados, com as quatro lâmpadas acesas, lavra `cobranca_indevida / COBRANCA_SEM_FURO` e uma 52715 equivalente, sem resposta nem materialização, em disputa já fechada. Antes de julgar, exigir `fato_do_marco_no_espelho=True`, `e2_aptidao=False`, C6 vivo no pós-estado, `reatas=None` e recusa da porta. Rodar `julgar_celula(..., apply_=True, forcar=True)` e exigir que a nova lavra preceda o carimbo E2, que a pergunta deixe de estar viva antes da gravação de `resolvido/sistema` e que 01/11 saia da retenção em `o_que_segura` e no retrato montado. Repetir o julgamento e conferir que a trilha de fechamento não duplica. Execução do RED **[nao verificado]**. `app/ponto/services/cartorio.py:2078–2115,1019–1049`, `app/chamados/reconciliador.py:695–707,747–762`, `app/chamados/models.py:368–450,661–695`, `app/chamados/catalogo/motor.py:95`, `app/folha/fora_da_folha.py:295–319`, `app/folha/retrato_folha.py:1191–1213`.

## 29/11 10:47 · sessao 6dceed679b06 · FERIADO-L097-MOTOR · verificador · origem=Code

**BLOQUEIA a c5.** A distinção `None` × `{}` fecha o achado do motor, e o evento respeita a guarda de 09/2026 entregue. O bloqueio está na publicação do retrato: o dry-run e o apply dão respostas diferentes para o mesmo feriado, a revogação já gravada impede que uma repetição recupere uma relavra que falhou, e uma medição parcial passa a carimbar a foto inteira como recente. `app/ponto/motor_calculo_v2.py:1561–1578,1613–1649` · `app/ponto/services/fechamento.py:640–658,721–724,1951–1967` · `app/ponto/portas/he.py:496–525` · `app/ponto/services/he_pendente_lavrado.py:151–182,193–215`

### 1. `None` × `{}` — SEM ACHADO

**Todo escritor e leitor de `_he_decisoes`.** Em produção, `_carregar_decisoes_he` é o único escritor. Marca `_he_decisoes_lidas=True` na primeira entrada, inicia o mapa em `None`, escreve `{data: estado}` quando a consulta a `vigentes()` responde, inclusive `{}` se vier vazia, e conserva `None` na falta de ID ou na exceção. O próprio carregador lê `_he_decisoes_lidas`. Os dois leitores do mapa são `_janela_do_dia`, que trata ambos como ausência de autorização, e `_dia_sem_previsto_fora_da_janela`, que exige mapa respondido para liberar o feriado de folga certa. Os três escritores de teste são os stubs de `setattr` nas linhas 533, 560 e 573. `app/ponto/motor_calculo_v2.py:1561–1578,1613–1648,1816–1828` · `app/ponto/tests/test_feriado_um_juiz_porta.py:532–573`

**Sem colaborador, nenhum caminho encontrado passa a bloquear o que pagava.** O fechamento por fatia e a passada órfã passam ID. Espelho, esmeril, PDF e comandos que chamam diretamente o mensal também passam ID. Sem ID explícito, o carregador ainda tenta o ID do vínculo. Sem ambos, o previsto normalmente responde `None` e a L-097 sai antes de consultar o mapa. Mesmo forçando previsto zero em memória, a exceção de feriado fica dentro de `_cid is not None`: o par de 240 min ficou bloqueado tanto no ramo c4, com `{}`, quanto no c5, com `None`. Com ID e consulta vazia, os dois liberaram os 240 min. Com ID e falha injetada, só a c5 os bloqueou. Ocorrência dessa falha e valores afetados em produção [nao verificado]. `app/ponto/services/fechamento.py:344–349,932–934` · `app/ponto/services/espelho.py:1220–1221` · `app/ponto/services/esmeril_espelho.py:174–175` · `app/relatorios/pdf_espelho.py:434–437` · `app/relatorios/management/commands/diff_extrato_parcial.py:68–69` · `app/ponto/management/commands/diff_espelho_alimentacao.py:58–59` · `app/ponto/management/commands/vigiar_motor_autoridade.py:58–59` · `app/ponto/motor_calculo_v2.py:1391–1400,1564–1578,1606–1649`

**FILA — memo por instância.** O mensal reinicia os memos vizinhos, mas deixa `_he_decisoes_lidas` e `_he_decisoes` na instância. Um segundo cálculo no mesmo motor pode herdar tanto o mapa quanto uma falha de leitura. O comportamento já existia na c4. Reuso entre colaboradores nos caminhos de produção examinados [nao verificado]. `app/ponto/motor_calculo_v2.py:1561–1578,2480–2509` · `app/ponto/services/fechamento.py:331–349`

### 2. Revogação, guarda e retrato

| Item | Veredito |
|---|---|
| **09/2026 entregue** | **SEM ACHADO.** A porta agenda o evento no commit. A competência vem do dia do fato pela janela da empresa. A guarda consulta a entrega vigente via K6 e pula o colaborador antes da escrita do mensal ou de `DiaPago`. O retorno zero também impede o callback do retrato. A decisão pode ser revogada e a guarda pode registrar sua própria trilha. O comando explícito `lavrar_he_pendente --mes 9 --ano 2026 --apply` ainda pode gravar o snapshot de Gestão pela rota de lote. Os valores e hashes de produção ficam [nao verificado]. `app/ponto/portas/he.py:515–525` · `app/ponto/services/fechamento.py:37–43,640–658,721–724,971–1003,1410–1433,1645–1667,1739–1749,1951–1970` · `app/ponto/management/commands/lavrar_he_pendente.py:34–39,62–73` |
| **Um escritor do retrato** | **SEM ACHADO na escrita ORM.** `he_pendente_lavrado.lavrar` é o único ponto que persiste a chave `he_pendente`. O lote entrega o retrato inteiro. O callback lê a foto existente sob trava, troca a linha do colaborador, recalcula dois totais e chama o mesmo escritor. Sem foto existente, o callback retorna. `app/ponto/services/he_pendente_lavrado.py:25,166–215` · `app/ponto/management/commands/lavrar_he_pendente.py:62–73` |
| **Duas chamadas, um estado e uma trilha** | **SEM ACHADO para a repetição da porta após sucesso.** A primeira chamada marca a linha, tenta uma trilha de revogação e agenda um evento. A segunda encontra a mesma linha fora de `vigentes()` e retorna `ja revogada` antes das três ações. A prova em memória contou um callback e uma trilha. Auditoria persistida é best-effort. Dois comandos de lote completos podem mudar `recusas_revogadas` de `1` para `0` e atualizar `calculado_em`, pois esses campos descrevem a execução da lavra. `app/ponto/portas/he.py:417–435,488–525` · `app/core/auditoria.py:17–30` · `app/ponto/tests/test_o273_recusa_do_sistema_envelhece.py:199–208` · `app/ponto/services/he_pendente_lavrado.py:135–182` · `app/inteligencia/models.py:95–96` |
| **Recuperação após falha** | **BLOQUEIA.** A revogação já está em commit quando a lavra roda. Se a lavra do motor falhar, o mensal é revertido e o evento recebe zero. O lote ainda pode medir as pontas com a decisão já revogada e publicar zero pendências enquanto a folha conserva o valor anterior. Se falhar apenas o callback, a folha e o retrato também podem divergir. Repetir a porta retorna `ja revogada` e não agenda recuperação. Verifiquei em memória a sequência do evento com retorno zero e com falha no callback. Ocorrência em produção [nao verificado]. `app/ponto/services/fechamento.py:1292–1301,1338–1342,1397–1409,1430–1433,1951–1970` · `app/ponto/services/he_pendente_lavrado.py:151–167` · `app/ponto/management/commands/lavrar_he_pendente.py:62–71` · `app/ponto/portas/he.py:496–525` |
| **Dry-run e apply** | **BLOQUEIA.** O dry-run retorna `revogada=True` antes de escrever. O lote retira a decisão do mapa local e mede de novo. O motor ainda lê a recusa vigente no banco. Na prova em memória do feriado de 240 min, o dry-run produziu **1 dia, 1 pendência, 1 revogação projetada**. Com apply, produziu **0 dias, 0 pendências, 1 revogação**. O dry-run existente cobra a contagem de revogações, sem cobrar o retrato resultante. `app/ponto/portas/he.py:512–525` · `app/ponto/management/commands/lavrar_he_pendente.py:54–66` · `app/ponto/services/he_pendente_lavrado.py:151–167` · `app/ponto/motor_calculo_v2.py:1574–1576,1645–1649` · `app/ponto/tests/test_o273_recusa_do_sistema_envelhece.py:380–387` |

### 3. REDs e mutantes

**FILA — execução integral.** Executei em memória os trechos da cópia para o carregador, a guarda do par, a segunda medição, a porta e o agendamento, com dependências simuladas. O diff c5 fornecido traz os testes, sem definição ou resultado de mutantes c5. A tabela nomeia a mutação conferida e distingue o que executei do que li na asserção. Suite Django, mutantes integrais contra banco de teste e refs Git `923ed1ad7..HEAD` [nao verificado].

| RED ou selo | Veredito e mordida |
|---|---|
| **c5 — falha em `vigentes()`** | **SEM ACHADO na mordida.** Remover `self._he_decisoes is not None` liberou os 240 min em memória, como no ramo c4. A primeira asserção do RED exige `(0, 240)`. As seguintes cobram a pendência, o mensal e o retrato. O stub falha a consulta do motor e deixa disponível a consulta do espelho. `app/ponto/motor_calculo_v2.py:1645–1666` · `app/ponto/tests/test_feriado_um_juiz_porta.py:821–851` |
| **c5 — revogar pela porta** | **SEM ACHADO na mordida.** Suprimir o evento deixou zero callbacks em memória. O RED, por leitura, então falha nas 4 h que exige do mensal e de `DiaPago`. O mutante que mantém o evento e suprimiu o callback do retrato deixaria a foto anterior com um dia, contra a asserção de zero. `app/ponto/portas/he.py:525` · `app/ponto/services/fechamento.py:1951–1956` · `app/ponto/tests/test_feriado_um_juiz_porta.py:67–92,855–897` |
| **c5 — lavrador mede depois da revogação** | **SEM ACHADO na mordida.** Remover a segunda medição produziu em memória **1 dia, 1 pendência, 1 revogação**, contra **0, 0, 1** da c5. O RED cobra esse efeito antes dos callbacks externos. `app/ponto/services/he_pendente_lavrado.py:151–167` · `app/ponto/tests/test_feriado_um_juiz_porta.py:899–912` |
| **O273 — guarda 09 entregue** | **SEM ACHADO na asserção.** Suprimir o evento elimina o aviso de bloqueio exigido. Pular a guarda elimina o aviso ou permite alterar os registros que o teste compara campo a campo. O caso cobre `FechamentoMensal` e `DiaPago`. `app/ponto/tests/test_o273_recusa_do_sistema_envelhece.py:246–268` · `app/ponto/services/fechamento.py:640–658,721–724,1410–1424` |
| **O273 — selo AST da porta** | **BLOQUEIA como prova de ordem ou unicidade do ato.** Mata a remoção dos nomes `_marcar_revogada` e `recalcular_por_evento`, além das escritas diretas nomeadas na asserção. Sobrevive a inverter as duas chamadas, duplicar a chamada do evento ou retirar `apos_lavra`. O RED da Gestão cobre esse último mutante pelo conteúdo. `app/ponto/tests/test_o273_recusa_do_sistema_envelhece.py:401–412` · `app/ponto/tests/test_feriado_um_juiz_porta.py:876–897` |
| **Quatro REDs c4 citados no laudo** | **SEM ACHADO na leitura das asserções.** Voltar a ler recusas revogadas ou ignorar `nao` derruba uma das duas fases do primeiro. Usar a data civil derruba a cauda da virada. Suprimir a troca de estado ou o evento de autorizar derruba o terceiro. Retirar só o retorno antecipado de `autorizado` pode sobreviver nesse feriado. Usar os 30 min da decisão como teto do motor ou como minutos da linha derruba o quarto, que cobra 240. `app/ponto/tests/test_feriado_um_juiz_porta.py:714–819` · `app/ponto/motor_calculo_v2.py:1613–1649` · `app/ponto/portas/he.py:75–86,206–231` |

### 4. Classes de reprovação

| Classe | Veredito |
|---|---|
| Segundo juiz, segundo escritor fora da porta e derivação paralela | **SEM ACHADO nas regras e na persistência.** A porta conserva `vigentes()` e `acima_do_limite`. O motor conserva os juízes de turno, escala certa e feriado. Lote e callback usam `dias_na_janela`, `minutos_fora_do_dia`, `_linha_do_colaborador` e `lavrar`. A divergência do dry-run vem de aplicar a revogação ao mapa e conservar a decisão na fonte que o motor consulta. `app/ponto/portas/he.py:130–148,488–525` · `app/ponto/motor_calculo_v2.py:1624–1648` · `app/ponto/services/he_pendente_lavrado.py:56–117,151–215` |
| Relógio fora da borda | **SEM ACHADO no predicado de dinheiro.** O lote passa o mesmo instante às duas medições. O callback captura o instante do seu próprio ato de leitura. O problema do relógio publicado está no significado de `calculado_em`. `app/ponto/services/he_pendente_lavrado.py:130–145,155–162,193–215` · `app/ponto/services/espelho.py:1306–1310` |
| Ordem de trava | **SEM ACHADO de inversão. BLOQUEIA a serialização do retrato.** A porta trava `DecisaoHE`, encerra o atomic e só depois o evento pode chegar ao lock do snapshot. Já o lote mede fora desse lock e escreve a foto inteira no fim. Sequência admitida pelo código: A mede com a recusa, B revoga e atualiza a foto, A recebe `ja revogada`, pula a segunda medição e grava a foto antiga sobre a atualização de B. Reproduzi em memória o ramo de A, que reteve o dia e a decisão antigos. Ocorrência concorrente em produção [nao verificado]. `app/ponto/portas/he.py:439–440,488–525` · `app/ponto/services/fechamento.py:1951–1970` · `app/ponto/services/he_pendente_lavrado.py:147–182,193–215` · `app/ponto/management/commands/lavrar_he_pendente.py:48–71` |
| Campo com dois significados | **BLOQUEIA.** `calculado_em` indicava a hora da foto da empresa. Agora o `auto_now` também avança quando só um colaborador é medido, mantendo os demais e os contadores `erros` e `recusas_revogadas` da foto anterior. Tela e PDF exibem esse horário para o retrato inteiro. O vigia de ponta pequena usa a data para aceitar a foto como sendo de hoje. `app/inteligencia/models.py:95–96` · `app/ponto/services/he_pendente_lavrado.py:166–182,204–229,264–273` · `app/ponto/views.py:846–850,978–983` · `app/ponto/management/commands/recusar_ponta_pequena.py:66–79` |
| `except` novo | **SEM ACHADO de captura adicional.** A captura do motor já existia e agora conserva `None`. A captura da medição foi movida para `medir` e alcança as duas passadas. O `except` existente do evento ganhou alcance sobre `apos_lavra`, com a falha de recuperação descrita no item 2. `app/ponto/motor_calculo_v2.py:1564–1578` · `app/ponto/services/he_pendente_lavrado.py:138–145,155–162` · `app/ponto/services/fechamento.py:1951–1967` |
| Herança D+1 | **FILA.** O laço ainda pode atribuir o par a D pelo vão de 6 h. A exceção exige identidade com o dia do turno e a obra própria segue registrada com dois `expectedFailure`. `app/ponto/motor_calculo_v2.py:1638–1648,2600–2609,2657–2661` · `app/ponto/tests/test_feriado_um_juiz_porta.py:1120,1147` · `app/docs/BACKLOG.md:2212` |

### Censo de escrita e leitura dos campos do diff

| Campo ou parâmetro | Quem escreve e quem lê |
|---|---|
| `DecisaoHE.colaborador_id`, `data`, `estado`, `origem`, `motivo`, `minutos_na_decisao` | `_gravar` cria a chave e grava decisão, autoria e foto. `decidir_he` e `recusar_ponta_pequena` chegam por ele. A revogação lê a chave e os campos da recusa sob trava. O motor lê `data/estado` vigentes. Lote e callback indexam por colaborador e data e entregam `estado` ao retrato. Gestão lê os estados vivos e agrega os minutos da decisão para a faixa de ciência. Espelho e portão TXT leem o mapa vivo da Gestão. `app/ponto/portas/he.py:59–86,195–208,351–390,488–518` · `app/ponto/motor_calculo_v2.py:1574–1576` · `app/ponto/management/commands/lavrar_he_pendente.py:43–49` · `app/ponto/services/he_pendente_lavrado.py:94–105,204–207` · `app/ponto/services/gestao_he.py:69–128` · `app/ponto/services/espelho.py:939–948` · `app/folha/porta_export.py:695–704` |
| `revogada_em`, `revogada_motivo`, `minutos_na_revogacao`, `atualizada_em`, trilha | `_marcar_revogada` grava a marca, o motivo e os minutos atuais. `_gravar` limpa os três campos ao reativar a linha. `vigentes()` lê `revogada_em`. O marcador entrega os valores de antes e depois a `registrar_log`, que delega a `core.observ.evento`. O teste lê os campos da linha e da trilha. `app/ponto/portas/he.py:75–86,130–148,417–435` · `app/ponto/models.py:1251–1267,1336–1357` · `app/core/auditoria.py:8–30` · `app/ponto/tests/test_o273_recusa_do_sistema_envelhece.py:125–148` |
| `colaborador`, `data` do fato, `minutos`, `limite`, `dry_run`, `revogada`, `motivo`, `apos_lavra` | O comando lê `Empresa.limite_decisao_he_min` e passa o limite, a data e os minutos do espelho à porta. A porta interpreta o limite e produz `revogada`, que o lote lê. `--apply` controla `dry_run`. A porta também fornece `motivo` e `apos_lavra`; o evento lê o motivo para log e o retorno da lavra para chamar o callback com colaborador, mês e ano. `app/colaboradores/models.py:79–86` · `app/colaboradores/admin.py:7–19` · `app/ponto/management/commands/lavrar_he_pendente.py:21–25,43–66` · `app/ponto/portas/he.py:481–526` · `app/ponto/services/fechamento.py:1941–1970` |
| ID, dia do par, folga, previsto, ciclo, minutos e pontas | Os chamadores do mensal fornecem ID e vínculo. O laço do motor escreve `_colab_do_calculo`, `_ec`, `_folga_do_par` e o dia de jornada. O mapa de entradas projeta `Turno.data_turno`. A guarda lê esses insumos, o previsto da escala e o ciclo cadastrado. Ao bloquear, ela zera as rubricas do par, acumula `minutos_fora_janela`, colapsa a saída efetiva e publica `dia/hora/minutos`. O oráculo lê o par efetivo. O espelho escreve `he_fora_da_janela` e `batidas`, e o retrato lê as pontas e soma minutos pela função comum. `app/ponto/motor_calculo_v2.py:961–972,1013–1028,1367–1424,1598–1666,2480–2509,2597–2661,2918–2920,3818` · `app/escala/services/cadastro_tipo.py:153–177` · `app/ponto/calculador/alimentacao.py:73–123` · `app/ponto/services/espelho.py:735–790` · `app/ponto/services/he_pendente_lavrado.py:56–111` |
| `detalhe`: `competencia/data_ini/data_ref`, `colabs`, `colab/nome/dias/dias_trabalhados/minutos/sem_decisao`, `data/estado/pontas`, `hora/marco/minutos/sentido`, `dias/pendentes/erros/recusas_revogadas` | `apurar` escreve janela e contadores do lote. `_linha_do_colaborador` projeta cadastro, dias com batida, pontas e decisão vigente. `_totais_do_retrato` escreve `dias/pendentes`. O callback lê o JSON e substitui `colabs/dias/pendentes`. Gestão lê janela, linhas, dias e minutos, sobrepõe o estado vivo e recalcula os totais exibidos. Tela, PDF, seleção em lote, badge e vigia consomem essas projeções. O comando imprime os contadores da apuração. `app/ponto/services/he_pendente_lavrado.py:94–167,199–229` · `app/ponto/services/gestao_he.py:261–346,426–433,488–505` · `app/ponto/views.py:820–849,948–983` · `app/ponto/management/commands/recusar_ponta_pequena.py:66–100` · `app/ponto/management/commands/lavrar_he_pendente.py:62–73` |
| `MetricaSnapshot` e gravado da folha | `lavrar` persiste `chave/escopo/escopo_id/data_ini/data_ref`, `numerador/denominador/valor` e `detalhe`. O model carimba `calculado_em`. `_snapshots_da_janela`, `ler` e `relavrar_colaborador` leem a chave, o JSON e o carimbo conforme o ato. Na folha, `recalcular_fechamento_mes` escreve as rubricas do mensal e chama `dia_pago.lavrar` para as versões diárias. `fechamento_lido`, exportação e leitores de `DiaPago` consomem as respectivas projeções. A entrega é gravada por `ExportacaoDominio` e lida pelo K6 para o veto de 09. `app/ponto/services/he_pendente_lavrado.py:170–229` · `app/inteligencia/models.py:87–105` · `app/ponto/services/fechamento.py:1238–1383,1896–1904` · `app/ponto/services/dia_pago.py:372–396,583–596` · `app/folha/models.py:143–162,175–190` · `app/folha/export.py:661–695,1018–1064` |

## 29/11 10:45 · sessao c701f5822e59 · FIM-DE-SEMANA-JA-OS-6-DO-RETRATO · leitura · origem=Code

# DOSSIE-ANTES-DO-CONSTRUTOR — col246 · 01/11/2026

**O cartório deve encaminhar o chamado `36424` a `ChamadoColaborador.reconciliar()`.** A porta consulta `_decisao_do_fechamento` e, se autorizada, chama o escritor canônico `_gravar_estado`, que persiste `status_local='resolvido'` com `via_encerramento='sistema'`. **A guarda que efetivamente manteve `36424` vivo está [nao verificado].** O anexo mostra o resultado da retenção, sem os insumos ou o resultado de uma tentativa de fechamento. `app/ponto/services/cartorio.py:1618–1630`, `app/chamados/models.py:213–257,304–308,661–716`, `app/chamados/catalogo/motor.py:95,110–117`, anexo `r.md`, `sonda.py:59,73–74`.

## 1. Caminho e guardas candidatas

A foto fornecida traz a célula `136215` com quatro lâmpadas acesas, `COBRANCA_SEM_FURO`, `status_dia=ok` e o chamado `36424` vivo com verbo `cobrar`. O rótulo gravado na célula é `cobranca_indevida`. `espelho_cobranca_indevida` é o motivo que o retentor publica. A folha ainda trata esse veredito como acusatório, enquanto D4 pode publicar `ok` para o mesmo veredito. O calendário lê D4 e exige `falta`, `irregular`, `aberto` ou `sem_certidao` para oferecer **Resolver dia**. Anexo `r.md`, `sonda.py:59,73–74`; contagem de lâmpadas informada no enunciado **[nao verificado]** na cópia. `app/escala/models.py:1624,1780–1781`, `app/folha/export.py:1409–1431`, `app/ponto/status_dia.py:157–163`, `app/colaboradores/services/calendario.py:94–104,695–697,809–813`.

### Entradas que podem tentar o fechamento

| Entrada | Predicado que seleciona ou exclui `36424` |
|---|---|
| **Cartório, por marco** | O chamado precisa estar no grupo `FURO_MODULES` do dia pela chave declarada do módulo e em `VIVOS`. O julgamento de escrita pode pular pela impressão em dia, salvo `forcar`. Na passada efetiva, o chamado deixa de protestar se `dia_sem_trabalho` ou `marcos_acesos is True`. Havendo fio vivo entre os chamados sem protesto, o lote adiado segue **lavra → E2 → `reconciliar` → rejulgamento**. Os demais candidatos seguem pela porta na própria passada. Há também o ramo em que todos os marcos nomeados desapareceram da ata. `app/ponto/services/cartorio.py:131–157,1019–1049,1418–1452,1498–1507,1554–1617`. |
| **Cartório, pelo protesto do julgamento** | `apply_` e `cods` desta passada contém `COBRANCA_SEM_FURO` ou `COBRANCA_EM_DIA_SEM_TRABALHO`. Tenta `reconciliar` nos `vivos` remanescentes. Para produzir `COBRANCA_SEM_FURO`, o classificador exige dia de trabalho, previsto positivo, realizado ≥ previsto, todos os marcos casados e algum chamado protestando. Os quatro marcos acesos, por si, deixam em aberto se os marcos **nomeados no chamado** casam por hora e tipo. `app/ponto/services/cartorio.py:1498–1516,1618–1630`, `app/ponto/supra_juiz.py:471–484`, `app/ponto/services/lastro.py:62–95,153–181`. |
| **`supra_juiz --executar`, pela lavra** | Colaborador ativo da empresa, com batida na janela de carga, dia dentro da janela julgada e chamado de `FURO_MODULES` vivo naquele dia. Exige lavra `cobranca_indevida` com código reconhecido, `pode_executar_csf=True` e ausência de cobrança órfã por reescrita do dia. Passando, chama `retratador → reconciliar`. **Em 29/11 o executor padrão exclui 01/11 pela janela**, para qualquer corte admitido de 2 a 28. O cron da competência encerrada é de alarme. Execução ou recusa em rodada anterior **[nao verificado]**. `app/config/crons.py:599–604`, `app/ponto/janelas.py:24–33,36–63`, `app/ponto/management/commands/supra_juiz.py:85–118,190–215,239–290`. |
| **Outbox `EventoCelula`** | A retratação por absolvição exige chamado vivo de `MODULOS_DE_TURNO`, dia identificável, veredito preenchido **fora** de `VEREDITOS_ACUSAM` e zero marcos pendentes. Logo, **a lavra medida `cobranca_indevida` exclui essa entrada específica**. E2 também exclui perguntas ligadas a essa lavra do seletor `celula_absolveu`. No mesmo consumidor, a entrada por **lastro** é distinta: `batida_ausente` em `qs_na_fila`, com `marcos_acesos is True`; a entrada por **premissa morta** exige veredito do catálogo em escopo e `viva=False`. Ambas chegam a `reconciliar`. Módulo, evento e execução para `36424` **[nao verificado]**. `app/chamados/reconciliador.py:742–794,1083–1153,1513–1533,1600–1619`, `app/escala/models.py:1780`, `app/ponto/services/lastro.py:364–401`. |
| **Fechamento da disputa de origem** | C7 ordinário exige zero respostas sem veredito e zero perguntas vivas por C6. O signal S88, quando a disputa existente salva `fechada_em` e aponta para um pai ainda não encerrado, delega a `reconciliar`. Disputa de origem e desfecho de `36424` **[nao verificado]**. `app/chamados/models.py:2011–2044,2191–2195`, `app/chamados/signals.py:19–46`. |

### Recusas depois da seleção

| Ordem | Guarda e predicado |
|---|---|
| 1 | **Matriz.** Releitura do `status_local`. `decidir(estado, 'RECONCILIAR')` permite `aberto`, `em_analise` e `registrado`, todos com destino `resolvido`; os demais dão no-op. `app/chamados/models.py:691–695,761–781`, `app/chamados/catalogo/motor.py:110–117,158–164`. |
| 2 | **Premissa do fechamento.** A guarda aceita chamado fora do universo de furo ou sem dia forte. No universo com dia forte, aceita premissa regularizada para `'folha'`, agrupamento sob pai vivo do mesmo colaborador ou outro sobrevivente escolhido por C8. Caso contrário, recusa com `dia_furado_para_a_folha`. O coletor consulta justificativa aprovada, lavra admin, dia sem trabalho com a ressalva `turno_aberto*`, marcos acesos/inexistentes, ausência e ata, e depois os fatos de jornada nos recuos. Uma órfã na ata também pode manter `_celula_furada=True` se a escala for confiável. O C8 escolhe por `-criado_em, -pk` no mesmo colab-dia. `app/chamados/models.py:783–837,875–896,1310–1382`, `app/chamados/juizes.py:508–569,2355–2371`. |
| 3 | **Conversa do pai.** Aplica a `categoria='disputa_supervisao'`. Recusa se há resposta sem veredito em disputa de origem ou em pergunta que aponta ao chamado. A leitura composta exige instante de resposta e texto, sem validação e sem materialização. Este predicado ignora a tranca. O `supra_juiz` consulta a mesma lista antes de retratar, inclusive para chamado de destino comum. `app/chamados/models.py:718–759,2011–2036`, `app/ponto/supra_juiz.py:552–588`, `app/ponto/management/commands/supra_juiz.py:257–263`. |
| 4 | **Pergunta viva ancorada.** Na travessia `VIVOS → TERMINAIS`, lê perguntas sem validação pelo ato, ancoradas pelo destino ou pelo pai quando o destino é nulo. Entre as de competência com `competencia_do_dia_entregue(...) is False`, roda C6 no **pós-estado**. Recusa com `pergunta_viva_na_competencia_aberta` se alguma viva não puder ser reatada pelo C8 e por `resolvedora_valida`. No C6, a lavra acusatória pode manter viva uma pergunta sem resposta que tenha chegado ao degrau da célula. Uma resposta também pode manter C6 vivo se diverge da lâmpada ou a concordância é indeterminada, na ausência de decisão admin do dia. `_gravar_estado` repete a proteção como invariante. `app/chamados/models.py:219–239,349–414,429–464`, `app/chamados/juizes.py:1502–1570,2417–2475`. |
| Antes/depois da porta, em S128 | **Retração.** Antes da porta, `retencao_da_retratacao` barra irmã creditada com resposta ainda não consumida, ou outra justificativa pendente durante ato de aprovação. Durante a escrita, a cerca desfaz **todo** o ato se uma porta de pergunta efetivamente tocada vetar por competência entregue ou dia indecidível. O dry de `reconciliar` responde pelos gates do chamado. O resultado da cerca depende das escritas que o ato real alcançaria. `app/chamados/reconciliador.py:440–463,558–621`, `app/chamados/juizes.py:2183–2222`, `app/chamados/services/fio.py:1470–1491,1536–1592`. |

## 2. SONDA de leitura

Entrada por stdin no shell Django da cópia, no schema do retrato. A transação SQL é `REPEATABLE READ READ ONLY` e termina em `ROLLBACK`. Ela fica fora de `transaction.atomic()` do Django para a decisão real usar a releitura simples, sem `trava_na_ordem`. O PK do usuário de sistema é buscado por `SELECT` e injetado na tranca para evitar o fallback `get_or_create`. A sonda imprime a decisão da porta, o retorno separado da matriz, o plano em memória, C6 e os insumos observáveis. Ela consulta o estado disponível no momento da execução. Os insumos em memória de uma passada histórica do cartório e o resultado de um ato cercado continuam **[nao verificado]**. Execução da sonda em banco **[nao verificado]**. `app/config/settings/prod.py:9–11`, `app/chamados/models.py:677–716,761–781`, `app/chamados/juizes.py:1257–1265,1311–1335`, `app/core/utils.py:6–18`, `app/ponto/services/cartorio.py:1469–1474,1552–1553`, `app/chamados/services/fio.py:1483–1491`.

```bash
cd app && python3 -B manage.py shell <<'PY'
from datetime import date
from pprint import pprint

from django.contrib.auth.models import User
from django.db import connection
from django.db.models import Q
from django.utils import timezone

from chamados.catalogo.modulos import CALADOS_POR_ISENCAO, data_do_chamado
from chamados.catalogo.motor import VIVOS, decidir
from chamados.juizes import (
    _dia_de_turno_da_pergunta, _resposta_concorda_com_a_luz,
    cobranca_viva_do_dia, dia_da_pergunta_trancado, dia_do_fato,
    dia_sem_trabalho, fato_do_marco_no_espelho, fio_vivo,
    pergunta_respondida, pergunta_viva, tranca_em_lote,
)
from chamados.models import ChamadoColaborador, DecisaoPergunta, DisputaSupervisao, PerguntaDisputa
from chamados.reconciliador import (
    MODULOS_DE_TURNO, _absolvido_pela_celula, _veredito_premissa,
    perguntas_absolvidas_pela_celula, retencao_da_retratacao,
)
from chamados.services.fio import chamado_que_lista, dias_das_perguntas, veto_de_competencia
from chamados.services.painel import qs_na_fila
from chamados.services.vigia_fio import competencia_do_dia_entregue
from colaboradores.services.calendario import resolver_dia_oferecido_nas_datas
from escala.models import CelulaDia, EventoCelula
from escala.services.regeneracao import carimbos_de_reescrita, cobranca_orfa, janelas_de_regeneracao
from folha.fora_da_folha import o_que_segura
from ponto.janelas import janela_atual
from ponto.management.commands.supra_juiz import _CODS_COBRANCA_INDEVIDA
from ponto.services.cartorio import chamados_que_falam_de_batida
from ponto.services.lastro import marcos_acesos, marcos_inexistentes, marcos_pendentes
from ponto.supra_juiz import perguntas_que_seguram_csf
from ponto.turnos import ausencia_cobre

def sondar():
    dia = date(2026, 11, 1)
    agora = timezone.now()
    ch = ChamadoColaborador.objects.select_related(
        'colaborador__empresa', 'celula', 'justificativa_relacionada'
    ).get(pk=36424)
    c = ch.colaborador
    cel = CelulaDia.objects.get(pk=136215, colaborador_id=c.pk, data=dia)
    ctx = ch.contexto_json or {}
    forte = dia_do_fato(ch, fortes=True)
    base = ChamadoColaborador.objects.filter(pk=ch.pk)
    dia_catalogo = data_do_chamado(ch.modulo_origem, ctx)
    pprint({'chamado': ch.pk, 'colaborador': c.pk, 'empresa': c.empresa_id,
            'situacao': c.situacao, 'agora': agora, 'status_local': ch.status_local,
            'vivo': ch.status_local in VIVOS, 'resolvido_em': ch.resolvido_em,
            'via_encerramento': ch.via_encerramento, 'criado_em': ch.criado_em,
            'silenciado_ate': ch.silenciado_ate,
            'na_fila': qs_na_fila(_base=base, agora=agora).exists(),
            'modulo': ch.modulo_origem, 'categoria': ch.categoria,
            'subcategoria': ch.subcategoria, 'celula_fk': ch.celula_id,
            'dia_catalogo': dia_catalogo, 'dia_forte': forte, 'dia_amplo': dia_do_fato(ch),
            'contexto': {k: ctx.get(k) for k in (
                'data_turno', 'marcos_faltantes', 'horario_previsto',
                'agrupado_em', 'entrada_timestamp', 'batida_id')},
            'justificativa': ch.justificativa_relacionada_id,
            'status_justificativa': getattr(ch.justificativa_relacionada, 'status', None)})

    ata = cel.ata or {}
    pprint({'celula': cel.pk, 'veredito': cel.veredito, 'via': cel.veredito_via,
            'veredito_em': cel.veredito_em, 'protestos': cel.protestos,
            'julgada_em': cel.julgada_em, 'impressao_gravada': cel.impressao,
            'status_dia': cel.status_dia, 'trabalha': cel.trabalha,
            'ata': {k: ata.get(k) for k in (
                'tipo_dia', 'cobertura_parcial', 'lampadas', 'n_orfas',
                'n_celulas', 'n_missing', 'minutos_previstos', 'minutos_realizados')},
            'sem_trabalho': dia_sem_trabalho(cel), 'pendentes': marcos_pendentes(cel),
            'marcos_acesos': marcos_acesos(ch, cel),
            'marcos_inexistentes': marcos_inexistentes(ch, cel)})
    for efeito in ('folha', 'cobranca'):
        cobertura = ausencia_cobre(c, forte, para=efeito) if forte else None
        pprint({'efeito': efeito, 'ausencia': getattr(cobertura, 'pk', None),
                'status': getattr(cobertura, 'status', None)})
    grupo = chamados_que_falam_de_batida(c).get(dia.isoformat(), ())
    carimbos = carimbos_de_reescrita(c.pk, dias=[dia]).get(dia, {})
    absolvido = _absolvido_pela_celula(ch)
    pprint({'grupo_cartorio': [(x.pk, x.status_local) for x in grupo],
            'fio_destino_c6': fio_vivo(ch.perguntas_que_resolvem.all()),
            'janela_supra_hoje': janela_atual(timezone.localdate(agora), c.empresa),
            'janela_supra_2911': janela_atual(date(2026, 11, 29), c.empresa),
            'codigos_csf': sorted(_CODS_COBRANCA_INDEVIDA.intersection(cel.protestos or ())),
            'reescrita': carimbos,
            'cobranca_orfa': cobranca_orfa(janelas_de_regeneracao(c.pk), ch, **carimbos),
            'modulo_de_turno': ch.modulo_origem in MODULOS_DE_TURNO,
            'absolvicao_de_turno': (absolvido[0], absolvido[1].pk) if absolvido else None,
            'premissa_catalogo': _veredito_premissa(ch)})
    pprint({'eventos_recentes': list(EventoCelula.objects.filter(colaborador_id=c.pk, data=dia)
            .order_by('-pk').values('id', 'celula_id', 'criado_em', 'processado_em', 'tentativas')[:10])})

    ds = DisputaSupervisao.objects.filter(
        Q(chamado_id=ch.pk) | Q(perguntas__chamado_destino_id=ch.pk)
    ).distinct().order_by('pk')
    e2 = {p.pk for p in perguntas_absolvidas_pela_celula(c)}
    for d in ds:
        ps = list(d.perguntas.select_related('celula', 'chamado_destino').prefetch_related('decisoes').order_by('pk'))
        pprint({'disputa': d.pk, 'pai': d.chamado_id, 'fechada_em': d.fechada_em,
                'c7_pode_fechar': d.pode_fechar(perguntas=ps),
                'sem_veredito': [p.pk for p in d.respostas_sem_veredito(perguntas=ps)]})
        for p, dias in dias_das_perguntas(ps):
            lido = DecisaoPergunta.composta(p)
            respondida = pergunta_respondida(lido)
            pprint({'pergunta': p.pk, 'ancora': chamado_que_lista(p, d),
                    'destino': p.chamado_destino_id, 'estado_destino': getattr(p.chamado_destino, 'status_local', None),
                    'celula': p.celula_id, 'veredito': getattr(p.celula, 'veredito', None),
                    'via_veredito': getattr(p.celula, 'veredito_via', None),
                    'data_evento': p.data_evento, 'dia_do_turno': _dia_de_turno_da_pergunta(p),
                    'motivo': p.motivo, 'marco': p.instancia_marco, 'conversa': p.conversa,
                    'batida_origem': p.batida_origem_id, 'tipo_resposta': p.tipo_resposta,
                    'colunas': (p.respondida_em, p.validada_em),
                    'instantes_do_ato': (lido.respondida_em, lido.validada_em),
                    'texto_preenchido': bool((lido.resposta_colab or '').strip()),
                    'materializada_em': lido.materializada_em, 'via_resolucao': lido.via_resolucao,
                    'trancada': dia_da_pergunta_trancado(p),
                    'entregue_data_evento': competencia_do_dia_entregue(p.data_evento, d.colaborador.empresa),
                    'veto_se_tocada_em_ato_cercado': veto_de_competencia(d.colaborador.empresa, dias, {}) if dias else False,
                    'marco_no_espelho': fato_do_marco_no_espelho(p),
                    'resposta_concorda_com_luz': _resposta_concorda_com_a_luz(p) if respondida else None,
                    'c6': pergunta_viva(p), 'e2_aptidao': p.pk in e2})

    motor = decidir(ch.status_local, 'RECONCILIAR')
    decisao = ch._decisao_do_fechamento(registrar=False)
    sobrevivente = cobranca_viva_do_dia(c, CALADOS_POR_ISENCAO, forte) if forte else None
    pprint({'motor': motor, 'decisao_reconciliar': decisao,
            'premissa_da_porta': ch._gate_premissa_do_fechamento(registrar=False),
            'regularizada_para_folha': ch.premissa_regularizada(para='folha'),
            'agrupado_sob_pai_vivo': ch.agrupado_sob_pai_vivo(),
            'c8_sobrevivente': getattr(sobrevivente, 'pk', None),
            'passa_conversa_do_pai': ch._gate_conversa_do_pai(registrar=False),
            'perguntas_que_seguram_csf': perguntas_que_seguram_csf(ch),
            'retencao_s128_fora_de_aprovacao': retencao_da_retratacao(ch)})
    if motor.permitido:
        vivas, reatas = ch._plano_pergunta_viva(motor.novo_estado)
        pprint({'c6_vivas_ancoradas_no_pos_estado': [p.pk for p in vivas],
                'reatas': None if reatas is None else [(p.pk, x.pk) for p, x in reatas]})
    ret = o_que_segura(c, 11, 2026, agora=agora)
    pprint({'status_export': ret['entra'], 'motivo_export': ret['motivo'],
            'retencao_do_dia': [d for d in ret['dias'] if d['data'] == dia.isoformat()],
            'resolver_dia': resolver_dia_oferecido_nas_datas(c, [dia], agora=agora)[dia]})

if connection.vendor != 'postgresql' or not connection.get_autocommit() or connection.in_atomic_block:
    raise RuntimeError('A sonda exige uma sessão PostgreSQL nova em autocommit Django.')

with connection.cursor() as cur:
    cur.execute('BEGIN ISOLATION LEVEL REPEATABLE READ READ ONLY')
    try:
        cur.execute('SHOW transaction_read_only')
        if cur.fetchone()[0] != 'on':
            raise RuntimeError('Transação de leitura não confirmada.')
        sistema_pk = User.objects.values_list('pk', flat=True).get(username='sistema')
        with tranca_em_lote(sistema_pk=sistema_pk):
            sondar()
        cur.execute('SELECT 1')
    finally:
        cur.execute('ROLLBACK')
PY
```

## 3. Censo, contrato e entrega ao construtor

**Mapa curto.** Batida e grade alimentam o cartório → a porta da célula lavra ata, protestos, veredito e D4 → o cartório ou consumidor chama a porta de estado → o status alimenta fila, fio e a impressão do rejulgamento → o retentor lê a **nova lavra** → a tarefa do dia fornece o destino do chamado ao retrato. Mudar `status_local` pode retirar o link da fila. Para cair a retenção do dia, a nova lavra precisa sair do ramo que retém. A foto do anexo mostra um caso. O BACKLOG registra 25 colab-dia SC-A na medição de abertura. Contagem atual da classe **[nao verificado]**. `app/ponto/services/cartorio.py:1187–1206,1431–1449,1908`, `app/ponto/portas/celula.py:1069–1083,1218`, `app/chamados/signals.py:180–218`, `app/folha/export.py:1409–1431`, `app/chamados/services/tarefa_do_dia.py:689–703`, `app/folha/portas_retencao.py:17–22,92–94`, `app/folha/retrato_folha.py:1191–1213,1280–1281`, `app/docs/BACKLOG.md:2079,2414`.

| Campos | Quem escreve | Quem lê neste caminho |
|---|---|---|
| `ChamadoColaborador.status_local`, `resolvido_em`, `via_encerramento` | Estado inicial por `abrir`/`criar`. Transição persistida por `_gravar_estado`, chamado por `reconciliar`, `_aplicar`, `cancelar`, `analisar`, `reabrir`, `encerrar` e `encerrar_por_competencia_trancada`. `_vivas_entre` projeta e restaura `status_local` em memória. `app/chamados/models.py:213–265,304–308,374–390,466–469,661–675,839–872,999–1037,1120–1161,1508,1784,1804`; selo `app/chamados/tests/test_selo_status_so_pelas_portas.py:27–52`. | A decisão relê a coluna. Cartório lê `VIVOS` e inclui `pk:status_local` na impressão. Outbox, supra e C8 selecionam vivos

[truncado em 20000 de 30630 caracteres]

## 29/11 10:40 · sessao eeba4983fd41 · FERIADO-L097-MOTOR · construtor · origem=Code

Implementei os dois reparos da c5 na cópia `923ed1ad7`.

1. **Falha na consulta de HE.** O motor distingue uma consulta que falhou de uma consulta bem-sucedida sem decisão. A falha mantém o bloqueio total do feriado em folga certa. Os retornos de `autorizado` e folga incerta seguem no mesmo ponto. [Carregamento](ponto/motor_calculo_v2.py:1561) · [Guarda](ponto/motor_calculo_v2.py:1613)
   - **RED:** injeta falha em `vigentes()` e exige 240 min bloqueados no motor e publicados na Gestão. **Mutante:** remover `self._he_decisoes is not None` da exceção do feriado. O par volta a pagar e os 240 min somem da publicação. [Teste](ponto/tests/test_feriado_um_juiz_porta.py:821)

2. **Revogação.** A porta aciona o mesmo `recalcular_por_evento` de `decidir_he`. Após a lavra, o evento atualiza o retrato existente da Gestão para o colaborador. O lavrador também mede de novo as pontas após a revogação. A guarda de 09/2026 entregue continua no escritor canônico. [Porta](ponto/portas/he.py:515) · [Evento](ponto/services/fechamento.py:1941) · [Retrato](ponto/services/he_pendente_lavrado.py:155) · [Guarda](ponto/services/fechamento.py:640)
   - **RED da porta:** revoga pela porta real e exige 4 h no mensal e nas duas versões de `DiaPago`, além da retirada dos 240 min da Gestão. **Mutantes:** remover a chamada ao evento deixa o gravado zerado. Remover só o callback deixa a pendência velha na Gestão. [Teste](ponto/tests/test_feriado_um_juiz_porta.py:876)
   - **RED do lavrador:** exige que o retrato publicado pelo comando já saia sem a pendência. **Mutante:** remover a segunda medição faz o comando republicar os 240 min como `sem_decisao`. [Teste](ponto/tests/test_feriado_um_juiz_porta.py:899)
   - **Selo O273 atualizado:** exige que o evento alcance a guarda de 09/2026 entregue e compara todos os campos do mensal e das lavras antes e depois. Remover a chamada ao evento derruba a asserção da guarda. [Teste](ponto/tests/test_o273_recusa_do_sistema_envelhece.py:246)

**Arquivos tocados:** `ponto/motor_calculo_v2.py:1561`, `ponto/portas/he.py:440`, `ponto/services/fechamento.py:1941`, `ponto/services/he_pendente_lavrado.py:94`, `ponto/tests/test_feriado_um_juiz_porta.py:821` e `ponto/tests/test_o273_recusa_do_sistema_envelhece.py:246`.

As catracas estruturais rodaram em memória com um dublê de `SimpleTestCase`, com 39 testes aprovados. Suite Django, REDs integrados, mutantes na suite e gravado de produção ficam [nao verificado]. A certificação cabe ao Code e ao Opus verificador. [Catraca de turno](core/tests/test_medida_turno_do_par.py:566) · [Catraca de leitores](ponto/tests/test_s3_leitor_nao_chama_motor.py:238) · [Rito](../CLAUDE.md:387)

## 29/11 10:36 · sessao 4bdbabfd23c3 · RAIZ-DA-DISPUTA-17-SEM-PORTA · sonda · origem=Code

A saída da volta 2 chegou a `FIM` sem erro visível. As duas linhas constam do Retrato 10, com `lavrado_em=2026-11-29 06:50:57.328838-03:00`. O código de saída está **[nao verificado]**. As referências a `sonda_leitura` contam a partir do cabeçalho do trecho raspado. `sonda_leitura:1–20`

### 1. Lavra e porta causal

Pelo lavrador da cópia, os dois baldes exibidos correspondem a linhas com `status=fora`, `motivo=furo_espelho` e `acoes=[]`. Esses campos são reconstruídos pelo código. O JSON bruto das linhas está **[nao verificado]**. `app/folha/export.py:1086–1091` `app/folha/retrato_folha.py:388–413,1256–1268` `app/folha/fora_da_folha.py:95–100,230–249` `app/chamados/services/tarefa_do_dia.py:785–831`

| Caso | Dono e porta da lavra | Retenção na leitura atual |
|---|---|---|
| **col265 · 31/10** | `dono=nao_sei`, balde `sem_leitura_sistema`. `portas=[]`, sem porta causal publicada. `destinos_retencao` bruto **[nao verificado]**. `sonda_leitura:5` `app/folha/retrato_folha.py:230–231,473–486` | `espelho_cobrado`. O RELATO identifica a `52184` como `passivo_sem_linha`. A tarefa atual segue sem rota e traz `cobrar` no `36213`. O código exclui esse verbo da escolha da rota. `sonda_leitura:6–10` `app/docs/RELATO.md:15076,15081` `app/chamados/services/tarefa_do_dia.py:153–158,774–786` |
| **col476 · 25/10** | `dono=ninguem`, balde `sem_acao_disponivel`. **Plano de Folgas** é a porta causal exibida. Pelo renderizador, há um destino gravado com `tela=plano_folgas` e `motivo=espelho_indefinida`. O conteúdo completo de `destinos_retencao` está **[nao verificado]**. `sonda_leitura:12` `app/folha/retrato_folha.py:230–231,473–486` `app/folha/portas_retencao.py:87–90,109–111,206–222` | `espelho_indefinida`, com protesto `PREVISTO_COM_DIA_INDEFINIDO`. A tarefa atual retorna `fio=nada` e `PORTA_PUBLICADA=None`. `sonda_leitura:13–14` |

### 2. Perguntas e B2

| Caso | PK e C6 na leitura atual | Entre as 17 do B2 e classe |
|---|---|---|
| **col265 · 31/10** | `52174=False`, `52184=True`, `52362=True`. `sonda_leitura:9–11` | **[nao verificado]** para os três PKs. |
| **col476 · 25/10** | `50044=True`, `50127=True`, `50128=True`, `50129=True`. `sonda_leitura:16–19` | **[nao verificado]** para os quatro PKs. |

A `52184` é a única que, pelos campos impressos agora, atende ao recorte de destino, validação e materialização nulos e via vazia. As sete vieram com `reate=False`, e o seletor exige disputa aberta. O vínculo histórico de cada PK com o B2 permanece **[nao verificado]**. `r.md:45` `sonda_leitura:9–11,16–19` `app/chamados/reconciliador.py:1654–1661` `app/docs/RELATO.md:14639–14656`

### 3. Linhas para o `PROXIMO.md`

- **col265 · 31/10 · ESTRUTURA** — Provar a porta de decisão da `52184` e restabelecer a leitura do fio. Depois, conferir o `36213` pela tela do chamado e medir o efeito na nova lavra. `app/folha/fora_da_folha.py:48–66` `app/docs/RELATO.md:15076,15081–15083` `r.md:56`
- **col476 · 25/10 · CADASTRO (DP/admin)** — Conferir a escala de 25/10 no **Plano de Folgas** publicado, corrigir o cadastro do dia pela tela conforme o fato apurado e conferir o protesto e os quatro C6 após a relavra. Ajuste específico **[nao verificado]**. `sonda_leitura:12–19` `app/ponto/supra_juiz.py:35–39` `app/docs/RELATO.md:15079,15083` `app/escala/views_plano_folgas.py:98–139`

## 29/11 10:36 · sessao 27c335b6a42e · FIM-DE-SEMANA-JA-OS-6-DO-RETRATO · sonda · origem=Code

A saída da volta 2 traz as três linhas gravadas, as três montagens em memória e os cinco resultados do calendário. Os sete `ERROR tipo_marco_divergente` registram desacordo entre marcos faltantes e ata (`S × E` ou `E × S`). O código cria a exceção para o log e retorna em seguida. O `NoneType: None` vem do `exc_info=True` sem exceção ativa. Código de saída da sonda **[nao verificado]**. `sonda.py:54` e `sonda.py:70` no bloco Python do anexo, `app/chamados/services/materializacao.py:595`, `app/core/observ.py:73`.

### Lavra × memória

A lavra encontrada tem `lavrado_em=2026-11-29 06:50:57.328838-03:00`. A montagem usou `agora=2026-11-29 13:33:51.536936+00:00` e ficou em memória, com `lavrado_em=None`. Os campos comparados coincidem nas três linhas. Em ambas as leituras, as três têm `status=fora`, `motivo=furo_espelho`, `dono=ninguem` e `acoes=[]`. `sonda.py:31`, `sonda.py:42`, `sonda.py:59`, `app/folha/models.py:356`, `app/folha/retrato_folha.py:1256`.

| Caso | `destinos_retencao` iguais no gravado e na memória | “O que destrava” |
|---|---|---|
| **col246 · 01/11** | `data=2026-11-01`, `tela=chamado`, `id=36424`, `motivo=espelho_cobranca_indevida` | **Conferir chamado**. `sonda.py:59`, `app/folha/portas_retencao.py:92`. |
| **col327 · 10/11** | `data=2026-11-10`, `tela=ausencia`, `id=327`, `motivo=espelho_indefinida` | **Conferir ausência**, filtrada para col327 e 10/11. `sonda.py:59`, `app/folha/portas_retencao.py:33`, `app/folha/portas_retencao.py:162`. |
| **col97 · 01/11, 03/11 e 19/11** | `tela=vinculo`, `id=97`, `motivo=espelho_indefinida`, uma entrada por dia. A linha completa tem dez entradas, nos dias ímpares de 01 a 19/11. | **Vínculo da escala**. `sonda.py:59`, `app/folha/portas_retencao.py:47`, `app/folha/portas_retencao.py:128`. |

Nas três linhas, `dono=ninguem` aparece como **Sem ação disponível**. Os links acima vêm de `destinos_retencao` e aparecem em **O que destrava**. `sonda.py:59`, `app/folha/retrato_folha.py:230`, `app/folha/retrato_folha.py:1038`, `app/folha/retrato_folha.py:1122`.

### Calendário efetivo e vínculo do dia

Nos cinco dias, `pode_ultimo_recurso=True` e `resolver_dia_oferecido=False`. Todos são anteriores a hoje. A condição que falha é `status in STATUS_QUE_PEDEM_DECISAO`, cujo conjunto é `falta`, `irregular`, `aberto`, `sem_certidao`. `sonda.py:74`, `app/colaboradores/services/calendario.py:94`, `app/colaboradores/services/calendario.py:117`, `app/colaboradores/services/calendario.py:809`.

| Caso | Status efetivo | Resolver dia | Vínculo do dia |
|---|---|---|---|
| **col246 · 01/11** | `ok` | `False` | `212` |
| **col327 · 10/11** | `escala_suspeita` | `False` | `285` |
| **col97 · 01/11** | `escala_suspeita` | `False` | `None` |
| **col97 · 03/11** | `escala_suspeita` | `False` | `None` |
| **col97 · 19/11** | `escala_suspeita` | `False` | `None` |

Fonte das cinco linhas: `sonda.py:73`, `app/colaboradores/services/calendario.py:696`, `app/ponto/turnos.py:3142`, `app/escala/alimentacao.py:269`.

### PROXIMO.md

A **E4C/OS6** acompanha retentor × oferta nos três casos. `app/docs/BACKLOG.md:2079`.

- **col246 · 01/11 — E4B-SCA-25-COBRANCA-INDEVIDA.** Identificar a guarda que manteve o chamado `36424` vivo **[nao verificado]**, corrigir pelo reconciliador canônico e conferir a saída da retenção após rejulgamento. `app/docs/BACKLOG.md:2414`, `app/chamados/models.py:683`, `app/ponto/services/cartorio.py:1618`.
- **col327 · 10/11 — RETRATO-PORTA-PELO-MOTIVO, ampliação da FDS-FERIAS-COM-BATIDA-PORTA, com ato do DP.** Abrir **Conferir ausência**, localizar a parcial do dia, declarar o período e conferir a retenção na próxima leitura. `app/docs/BACKLOG.md:2229`, `app/docs/PROMPTS.md:3279`, `app/ponto/views.py:2836`.
- **col97 · 01/11, 03/11 e 19/11 — RETRATO-PORTA-PELO-MOTIVO, ampliação da FDS-FERIAS-COM-BATIDA-PORTA, com ato do DP.** Abrir **Vínculo da escala**, regularizar a vigência que deve cobrir os dias e conferir `vinculo_do_dia` e a retenção na próxima leitura. `app/docs/BACKLOG.md:2229`, `app/docs/PROMPTS.md:3222`, `app/escala/alimentacao.py:269`.

## 29/11 10:34 · sessao 743fc259df36 · RAIZ-DA-DISPUTA-17-SEM-PORTA · sonda · origem=Code

# RAIZ-DA-DISPUTA-17-SEM-PORTA

O aval **OS5-NA-FRENTE-2911-1030** coloca a obra logo depois da PAR na raia PRODUTO. A sonda confirma que os dois dias ainda tinham retenção na leitura feita, mas trouxe **zero linhas do Retrato para ambos** e nenhum vínculo entre suas perguntas e as 17 da autópsia. O caso de 31/10 de col265 está homologado para a obra, e o de 25/10 de col476 já está atribuído a ela no RELATO. A participação de seus PKs no lote histórico de 17 permanece **[nao verificado]**. `os5_na_frente_2911_1030.txt:1` `sonda_leitura:18–42` `app/docs/BACKLOG.md:2071,2079` `app/docs/RELATO.md:15076,15079`

## 1. Mapa das portas

O reate procura uma resolvedora usando a data da pergunta. Pode ligar a pergunta a um chamado vivo, costurá-la a um histórico elegível e chamar o S128, ou tentar c1 e c2 quando o histórico fica vazio. O S128 tem um ramo por destino e outro sem credor vivo. Ambos preservam o juízo do C6. O evento da célula tem duas portas próprias, a retratação `celula_absolveu` e o fecho pela lâmpada do marco perguntado. `app/chamados/reconciliador.py:1640–1661,1711–1826,695–707,1508–1525` `app/chamados/services/disputa_emissao.py:2044–2048,2093–2124,2164–2206`

| Grupo do B2 | Onde trava |
|---|---|
| **Classes 1–2 · 5 perguntas** | O seletor do reate requer disputa aberta. O S128 exclui disputa fechada tanto na seleção por destino quanto no fecho sem credor. O fecho `fantasma` pela lâmpada também seleciona abertas. O fio do admin pode mostrar a viva e, quando ela tem resposta e cartão alcançável, oferecer **Validar** sem reabrir a disputa. Um veredito explícito do admin sobre o dia é outra porta. O alcance individual dessas portas nas cinco é **[nao verificado]**. `r2.md:27` `app/chamados/reconciliador.py:1166–1173,1654–1661` `app/chamados/services/disputa_emissao.py:2044–2048,2164–2187` `app/chamados/services/fio.py:306–324,733–771` `app/ponto/services/veredito_celula.py:178–202` |
| **Classes 13 e 28 · 11 perguntas** | O B2 as encontrou vivas, fora do reate e sem FK. A falta da FK deixa `fato_do_marco_no_espelho` sem prova e exclui a pergunta da seleção para `celula_absolveu`. O S128 sem credor admite ausência de FK, mas pula a viva pelo C6. A primeira guarda do reate por PK e o desdobramento das 11 entre as duas classes estão **[nao verificado]**. `r2.md:29` `app/chamados/juizes.py:982–998` `app/chamados/reconciliador.py:740–762,1654–1661` `app/chamados/services/disputa_emissao.py:2173–2187` |
| **Classe 79 · 1 pergunta** | Entra no reate, com histórico vazio. O c1 recusa enquanto o C6 a dá por viva. A lâmpada fica sem prova pela FK nula. O c2 consulta a célula por **colaborador e dia** e pode costurar em chamado vivo da chave ou reemitir se as guardas passarem. O resultado do c2 está **[nao verificado]**. `r2.md:37` `app/chamados/reconciliador.py:400–402,956–1012,1766–1779` `app/chamados/juizes.py:982–998` |

### Os dois casos da OS5

| Caso | O que a sonda mostrou | O que a cópia documenta |
|---|---|---|
| **col265 · 31/10** | Célula `135811`, `espelho_cobrado`, `irregular`, quatro lâmpadas acesas e `orfas=[]` na ata. Tarefa `nao_sei=True`, sem rota, com verbo `cobrar` em `36213`. Zero linhas no Retrato consultado. `sonda_leitura:18–21` | O RELATO aponta a `52184` como `passivo_sem_linha`. Esse ramo da tarefa devolve desconhecimento sem ação, e `cobrar` sozinho não publica rota. O laudo homologa o dia para a obra. Classe da `52184` no B2 e sua situação na rodada atual **[nao verificado]**. `app/docs/RELATO.md:15076,15081` `app/chamados/services/tarefa_do_dia.py:143–158,821–834` `app/docs/BACKLOG.md:2071,2079` |
| **col476 · 25/10** | Célula `122565`, `espelho_indefinida`, `escala_suspeita`, protesto `PREVISTO_COM_DIA_INDEFINIDO`, quatro lâmpadas apagadas. Tarefa `nada`, `nao_sei=False`, sem rota e sem verbos. Zero linhas no Retrato consultado. `sonda_leitura:37–40` | O RELATO aponta `50044/50127/50128/50129` fora das pendentes do app e registra escala do dia como rota de **CADASTRO**. A tabela da retenção pode projetar vínculo, agenda ou plano de folgas conforme os insumos. FK, estado atual e classe B2 desses PKs, bem como a porta efetivamente publicada na lavra das 06:50, **[nao verificado]**. `app/docs/RELATO.md:15079,15083` `app/folha/portas_retencao.py:37–60,87–90` |

`orfas=[]` nas duas atas descreve a ata da célula. A presença de perguntas órfãs exige consultar `PerguntaDisputa`, e a associação com as 17 exige os PKs da autópsia. `app/chamados/models.py:2709–2728` `app/chamados/reconciliador.py:1640–1661` `app/docs/RELATO.md:14639–14651`

## 2. Censo do estado

O censo abaixo cobre as portas de escrita e os consumidores de decisão para **FK de célula, destino, carimbo, sequência de decisão e fecho da disputa**. A lista exata de arquivos do futuro diff está **[nao verificado]**. `app/chamados/models.py:2191–2199,2716–2728,3420–3426,3600–3607,4789–4832` `app/docs/RELATO.md:15221`

| Estado ou decisão | Escritores e entradas de escrita | Leitores da decisão |
|---|---|---|
| **Célula e destino da pergunta** | `abrir`/`abrir_conversa` → `_nascer` no nascimento e reúso. `_nascer` pode completar a FK no reúso. `reapontar_resolvedora` escreve o destino e relavra a projeção. `rechavear_data_evento` escreve dia e FK no mesmo ato. A FK também admite `SET_NULL` quando a célula é excluída. `app/chamados/models.py:2716–2722,3080–3132,3202–3205,3271–3292,3312–3336` `app/chamados/services/fio.py:1082–1095,1191–1208` | C6, prova da lâmpada, juiz da resolvedora, identidade da pergunta, reate, S128, fio, carga da tarefa e outbox. O consumidor de rejunção religa a FK do **chamado**. `app/chamados/juizes.py:674–708,982–998,1502–1592,2417` `app/chamados/models.py:3035–3051` `app/chamados/reconciliador.py:1508–1515,1654–1661` `app/chamados/services/disputa_emissao.py:2044–2048` `app/chamados/services/fio.py:297–324` `app/chamados/services/tarefa_do_dia.py:536–553` `app/chamados/signals.py:255` |
| **Carimbo, via e ato da pergunta** | `_escrever_carimbo`, pelas portas `carimbar`, `carimbar_identidade` e `descarimbar`. `descarimbar_em_lote` escreve o trio em lote. Há dois escritores específicos da via isolada, `encerrar_por_fato_no_espelho` e `relavra_via.relavrar`. `DecisaoPergunta.registrar` insere a sequência e, quando recebe projeção, grava ambas no mesmo ato. `validar_pergunta` é a porta do ato de validar. `app/chamados/models.py:3420–3426,3542–3598,3637–3686,4789–4832` `app/chamados/services/relavra_via.py:106–135` `app/chamados/services/validacao.py:164–182,711–737` | `DecisaoPergunta.composta`, `estado`, C6, C7 e `respostas_sem_veredito`, fila e gates do chamado, app, tarefa, calendário, vigia, outbox e Folha pela tarefa publicada. `app/chamados/models.py:332–401,1991–2044,3343–3362,4661–4670` `app/chamados/juizes.py:1502–1595` `app/chamados/services/pergunta_no_app.py:48–92` `app/chamados/services/tarefa_do_dia.py:536–553,625–642` `app/colaboradores/services/calendario.py:97–150,774` `app/chamados/services/vigia_fio.py:746–768` `app/chamados/signals.py:230–273` `app/folha/fora_da_folha.py:230–251,302–319` |
| **Fecho e reabertura da disputa** | `DisputaSupervisao.fechar` escreve o fecho, ator, resolução e motivo. C7, desligamento, tranca, S128, materializador e reconciliador chegam pela porta. `reabrir_admin` e `reabrir_sistema` limpam o fecho. `reabrir_por_colab` corrige questionário de disputa aberta. `app/chamados/models.py:2046–2209,2388–2486` `app/chamados/services/competencia_trancada.py:221–235` `app/chamados/services/disputa_emissao.py:2220–2231` `app/chamados/services/materializacao.py:2164–2181` `app/chamados/reconciliador.py:706–723,1303–1316` `app/colaboradores/services/desligamento.py:158–167` | Emissão e repasse, reate, S128, beco, materialização, ações de validar/reabrir, fio, partição do app e vigia. O `post_save` do fecho também acorda o pai, a regularização e o materializador. `app/chamados/services/disputa_emissao.py:541,992,1111,2044–2048,2164–2169` `app/chamados/reconciliador.py:1654–1661` `app/chamados/services/becos.py:25–35,56–61` `app/chamados/services/acoes_disputa.py:242–279` `app/chamados/services/fio.py:306–324,739–771` `app/chamados/services/pergunta_no_app.py:80–92` `app/chamados/services/vigia_fio.py:746–768` `app/chamados/signals.py:20–51,123–168` |

**Juízes a conservar.** Vida da pergunta → C6 `pergunta_viva`, com `q_vivas` como pré-filtro. Pode fechar → C7 `DisputaSupervisao.pode_fechar`. Resposta sem veredito → `DisputaSupervisao.respostas_sem_veredito`. Respondida → C21 `pergunta_respondida`. Dia trancado → C20 `dia_da_pergunta_trancado`. Destino admissível → `resolvedora_valida`. Disputa do fio → `_disputa_do_chamado`. Ação exigível do dia → C19 `tarefa_do_dia`. Competência entregue → K6 `competencia_entregue`. O C6 e o C7 constam do registro vivo, e a tabela de consulta nomeia as portas de validação, fio, tarefa, tranca e resposta. `app/core/juizes.py:292–316` `app/docs/JUIZES.md:38–43,62–65,81–113` `app/chamados/juizes.py:2417` `app/chamados/models.py:3758–3808`

## 3. Leis herdadas

- **L-007 e LEI-AKITA 7.** Um escritor canônico por estado, com guarda e trilha de ator, antes/depois e motivo. Exceção entra por porta separada com trilha. O ato relê as guardas sob a ordem de trava **Colaborador → Disputa → Chamado → Pergunta**. `app/docs/LEIS.md:65` `CLAUDE.md:32–36,180–183` `app/chamados/models.py:2141–2169,3130–3154`
- **L-020 e L-061.** Dia e marcos vêm da célula soberana. O evento da lavra fornece a prova, e seus consumidores leem a lâmpada. A regeneração de passado errado por cadastro tem porta formal. `app/docs/LEIS.md:71,95` `CLAUDE.md:152–160,173–177`
- **C6, C7 e FIO-LE-O-JUIZ.** Chamado encerrado, sozinho, é insuficiente para carimbar pergunta. O fecho comum exige ausência de viva e de resposta sem veredito. O admin pode validar a viva alcançável de disputa fechada sem reabertura em lote e sem push. Motivo novo, quando for a classe da F1, segue o corte da reabertura da discussão original. `app/docs/CORTES.md:415,459,470,613–614,618` `app/chamados/models.py:2038–2061`
- **L-099, L-051, L-092/L-113 e L-130.** Cadastro e batida têm suas portas de dado. A tranca e a cerca de competência entregue são consultadas no ato aplicável. O gravado da exportação é preservado. Resposta válida tem instante e texto, com trilha para a decisão. `app/docs/LEIS.md:92,122,125,151,155` `app/chamados/services/fio.py:1470–1495,1536–1598`

## 4. Contrato de entrada e REDs

**Fonte e unidade.** A autópsia B2 mede por PK de `PerguntaDisputa`, com corte `data_evento >= 21/10/2026`, destino, validação e materialização nulos e via vazia. Ela preserva disputas fechadas no universo e achou 1.895 perguntas, contra 1.890 do aval. As 17 são o recorte histórico das classes 1–2, 13, 28 e 79. Os PKs completos, a divisão interna das classes agregadas e a causa da diferença de cinco estão **[nao verificado]**. Para o Retrato, a unidade de apresentação é colaborador por empresa e competência. A prova de retenção e porta é colaborador × dia do turno. `r2.md:3–38` `app/docs/RELATO.md:14639–14656` `app/folha/retrato_folha.py:1191–1205,1256–1268` `app/folha/export.py:1300–1319`

**Alcance proposto.** Ler o fato por colaborador e dia do turno, com `conversa=False`, sequência de decisão e célula soberana. Testar o ramo estrutural com dados de cadastro e de batida como controles. A FK nula admite conversa, célula ausente ou vínculo perdido, então a identidade do fato precisa ser provada antes de qualquer costura. O acervo usa a cerca já existente, e o mesmo evento repetido deve produzir o mesmo estado e uma única trilha. `app/chamados/models.py:2716–2718,3035–3047,3200–3205` `app/chamados/services/fio.py:1185–1208,1470–1495` `app/docs/LEIS.md:122` `CLAUDE.md:180–183`

| RED descrito | Entrada → resultado a exigir |
|---|---|
| **1–2 · fechada com viva** | Reproduzir o resíduo com destino nulo e C6 vivo. Provar que reate e S128 atuais deixam a pergunta em pé. Exercitar a ação efetiva do admin para a respondida alcançável, preservando fecho, texto e trilha. Para a muda sem prova, exigir ausência de carimbo automático e de push. `app/chamados/reconciliador.py:1654–1661` `app/chamados/services/disputa_emissao.py:2044–2048,2164–2187` `app/chamados/services/fio.py:733–771` `app/docs/CORTES.md:459,470` |
| **13 e 28 · sem FK, fora do reate** | Duas variantes, célula soberana comprovada para o mesmo fato e célula inexistente ou de outro dia. Na primeira, provar o vínculo pela porta do fato e repetir o evento sem duplicar trilha. Na segunda, conservar ausência de prova, sem carimbo nem chamado fabricado. Incluir conversa como controle. `app/chamados/juizes.py:674–708,982–998` `app/chamados/models.py:3200–3205,3271–3292` `app/chamados/services/fio.py:1191–1208` |
| **79 · sem FK, no reate** | Histórico vazio e C6 vivo. Exercitar c1 recusando e c2 consultando por colaborador/dia. Separar chamado vivo da chave, ausência de protesto cobrante e veto do emissor. Provar que a FK nula sozinha não decide o c2. `app/chamados/reconciliador.py:400–402,956–1022,1766–1779` |
| **col265 · 31/10** | Reproduzir `espelho_cobrado` com `passivo_sem_linha` e verbo residual `cobrar`. Exigir ação que resolva a causa documentada da `52184`, ou o testemunho de desconhecimento enquanto a prova faltar. O aceite é a linha da nova lavra e o balde caindo pelo efeito observado. `app/docs/RELATO.md:15076,15081` `app/chamados/services/tarefa_do_dia.py:143–158,821–834` `os5_na_frente_2911_1030.txt:1` |
| **col476 · 25/10** | Reproduzir `espelho_indefinida` com `PREVISTO_COM_DIA_INDEFINIDO`. Provar a ação de cadastro datada que o projetor oferece e seu efeito na célula após o ato de cadastro. Medir também o C6 dos quatro PKs citados. O teste deve falhar se o balde cair só por mudar o rótulo ou esconder a pergunta. `app/docs/RELATO.md:15079,15333` `app/folha/portas_retencao.py:37–60,87–90` `app/folha/export.py:1300–1319` |
| **Guardas comuns** | Resposta sem veredito, dia trancado, competência entregue, célula de outro colaborador e corrida entre seleção e ato. Repetir a entrada depois do primeiro ato e verificar estado, trilha e ausência de duplicata. `app/chamados/models.py:2038–2064,2141–2169,3141–3149,4789–4832` `app/chamados/services/fio.py:1470–1495` |

## 5. Padrão, mão e arquivos em voo

**`padrao=Single Writer Principle`**, com a porta aplicando os juízes existentes, o **Policy Enforcement Point** do GLOSSARIO. O recorte registrado aponta `app/chamados/models.py` e `app/chamados/services/fio.py`. Rodei `bin/mao_unica.py` nessa família de caminhos, incluindo `reconciliador.py`, `services/disputa_emissao.py` e o caminho previsto de teste. O resultado foi **MAO DUPLA**. Um diff que toque `app/ponto/services/veredito_celula.py`, `app/folha/retrato_folha.py` ou migration passa a **MAO UNICA**. A classificação definitiva depende dos caminhos finais **[nao verificado]**. `app/docs/GLOSSARIO.md:11–12,33` `app/docs/PLANO-PADROES.md:53–67` `app/docs/RELATO.md:15221` `bin/mao_unica.py:22–34,198–237`

| Obra | Interseção para a raia |
|---|---|
| **DESLIGADO-PORTA-DO-CHAMADO** | Colisão direta em `app/chamados/models.py`. A outra ponta está em `app/colaboradores/services/desligamento.py`. A obra já tem a exceção com trilha para viva de disputa fechada no ato do desligamento. O RELATO registra espera dessa fatia pelo arquivo comum, e a cópia ainda registra a DESLIGADO em andamento. `app/docs/BACKLOG.md:2221` `app/docs/RELATO.md:15221,16070,16078–16081` |
| **C7-TELA-ADMIN-ENCERRA** | Colisão em `app/chamados/models.py`. A c4 também tocou `chamados/juizes.py`, a view e o teste C7. A c6 saiu da vaga pela lei do instante do silêncio e pelo B3. Conferir o diff ao retomar a raia. `app/docs/RELATO.md:15880–15881,15919–15924,16007` `CLAUDE.md:323–325` |
| **PAR-PELO-TURNO e RETRATO-PORTA-PELO-MOTIVO** | A PAR precede esta obra pelo aval. A fatia do Retrato já registra col476 entre os casos do projetor por motivo. Usar o projetor na prova e conferir interseções pelo diff da base de abertura. `os5_na_frente_2911_1030.txt:1` `app/docs/BACKLOG.md:2058,2229` `app/folha/portas_retencao.py:37–60,87–90` `CLAUDE.md:323–325` |

## 6. Perguntas de lei

**0 — abre pela lei existente.** O censo anterior registrou `Lei 0` para o mesmo recorte. A identificação nominal, a elegibilidade do c2 na classe 79 e a prova da porta em cada caso são pendências de evidência. A abertura de construção segue a precedência da PAR e a disponibilidade do arquivo comum com DESLIGADO. `app/docs/RELATO.md:14649–14656,15221,16078–16081` `os5_na_frente_2911_1030.txt:1` `CLAUDE.md:323–325,456–459`

## Sonda de conferência

Os registros `tipo_marco_divergente` são diagnósticos emitidos com uma `Exception` construída para o log. A função retorna em seguida, e a saída entregue chegou a `FIM`. O código de saída dessa rodada e o `lavrado_em` consultado estão **[nao verificado]**. A sonda complementar imprime o carimbo real da lavra, lê os casos pela porta do Retrato e cruza os PKs com o estado atual. Para afirmar classe **histórica**, o mapa precisa dos PKs da saída original B2. Sintaxe conferida, execução contra Django/banco **[nao verificado]**. `sonda_leitura:3–42` `app/chamados/services/materializacao.py:595–603` `app/core/observ.py:73–82` `app/folha/retrato_folha.py:505–530,967–990,1025–1090` `app/folha/export.py:1300–1319` `app/chamados/services/tarefa_do_dia.py:821–852`

```python
from datetime import date

from django.db import connection, transaction
from django.utils import timezone

from chamados.juizes import fato_do_marco_no_espelho, pergunta_viva
from chamados.models import DecisaoPergunta, PerguntaDisputa
from chamados.reconciliador import perguntas_orfas_reatavies
from chamados.services.tarefa_do_dia import carga_da_tarefa, porta_da_tarefa
from escala.models import CelulaDia
from folha.export import motivos_retencao_celula
from folha.models import RetratoFolha
from folha.retrato_folha import dono_da_linha, linha_do_colab, portas_da_linha
from ponto.janelas import janela_fechamento

CASOS = (
    ('col265', date(2026, 10, 31), 135811, (52184,)),
    ('col476', date(2026, 10, 25), 122565, (50044, 50127, 50128, 50129)),
)
CLASSE_HISTORICA = {}  # mapa pergunta_id -> classe da saída original do B2

with transaction.atomic():
    with connection.cursor() as cursor:
        cursor.execute('SET TRANSACTION ISOLATION LEVEL REPEATABLE READ, READ ONLY')
    agora = timezone.now()
    retrato = RetratoFolha.objects.filter(empresa_id=2, mes=11, ano=2026).first()
    lavra = timezone.localtime(retrato.lavrado_em) if retrato else None
    print('RETRATO', retrato.pk if retrato else None, 'lavrado_em', lavra)
    print('LEITURA_ATUAL', timezone.localtime(agora))

    for alias, dia, cel_pk, pks_relato in CASOS:
        cel = CelulaDia.objects.select_related('colaborador__empresa').get(pk=cel_pk)
        colab = cel.colaborador
        if cel.data != dia or colab.empresa_id != 2:
            raise ValueError(f'{alias}: célula fora do dia ou da empresa esperados')
        ini, fim = janela_fechamento(11, 2026, colab.empresa)
        if not ini <= dia <= fim:
            raise ValueError(f'{alias}: dia fora da janela da competência 11/2026')

        linha = linha_do_colab(retrato, colab.pk)
        print(alias, 'RETRATO_LINHA', None if linha is None else {
            'balde': dono_da_linha(linha, hoje=lavra.date()),
            'datas': linha.get('datas'),
            'sem_leitura': linha.get('dias_sem_leitura'),
            'sem_porta': linha.get('dias_sem_porta'),
            'portas': [p['rotulo'] for p in portas_da_linha(linha)],
        })

        _, retidos = motivos_retencao_celula(
            colab, ini, fim, hoje=timezone.localdate(agora), com_dias=True,
        )
        tarefa = carga_da_tarefa([colab], ini, fim, agora).tarefa(colab, dia)
        print(alias, 'RETENCAO_ATUAL', [d for d in retidos if d['data'] == dia])
        print(alias, 'TAREFA_ATUAL', {
            k: tarefa[k] for k in ('fio', 'nao_sei', 'razao', 'rota', 'verbos')
        }, 'PORTA_PUBLICADA', porta_da_tarefa(tarefa))


[truncado em 20000 de 22129 caracteres]

## 29/11 10:33 · sessao 916f465148c2 · FIM-DE-SEMANA-JA-OS-6-DO-RETRATO · sonda · origem=Code

A sonda respondeu pelo retentor e pela carga, mas ficou incompleta no passo decisivo. Registrou `linhas_no_retrato=0` para os três colaboradores e deixou de mostrar `portas_da_linha`, `o_que_fazer` e a oferta do calendário por dia. O aval relata os três no balde `sem_acao_disponivel` da lavra das 06:50. A causa do desencontro e as portas efetivamente gravadas nessa lavra ficam **[nao verificado]**. A cópia local veio sem metadados Git para confirmar o hash informado. **[nao verificado]**

Os `ERROR tipo_marco_divergente` registram desacordo entre o tipo inferido pelos marcos faltantes e pela ata, `S × E` ou `E × S`. O código constrói a exceção para registrá-la e retorna em seguida. O `NoneType: None` é compatível com o logger usando `exc_info=True` fora de uma exceção ativa. A associação desses IDs aos cinco dias fica **[nao verificado]**. `app/chamados/services/materializacao.py:595`, `app/core/observ.py:73`.

## 1. Retentor, carga e portas previstas pela cópia

O retentor inclui `cobranca_indevida` e `indefinida` em `VEREDITOS_ACUSAM`. Para esses protestos, as exceções de protesto não cobrável e de furo só da pausa deixam a retenção de pé. A saída por dia carrega data, motivo, célula, veredito e protestos. `app/escala/models.py:1780`, `app/ponto/supra_juiz.py:47`, `app/folha/export.py:1395`, `app/folha/export.py:1409`, `app/folha/export.py:1430`.

Nos cinco dias, a carga anexa trouxe `fio=nada`, `nao_sei=False`, `razao=''` e `rota=None`. Para essa combinação, `porta_da_tarefa` retorna `None`. `cobrar` fica de fora das ações residuais que dão dono à tarefa, mas o ID fica em `chamados_do_colab`, que o projetor de cobrança lê separadamente. `app/chamados/services/tarefa_do_dia.py:697`, `app/chamados/services/tarefa_do_dia.py:774`, `app/chamados/services/tarefa_do_dia.py:831`, `app/chamados/juizes.py:1790`.

| Caso | Retentor e carga no anexo | Destino que a cópia projeta em uma nova montagem |
|---|---|---|
| **col246 · 01/11** | `136215`, `espelho_cobranca_indevida`, `COBRANCA_SEM_FURO`. Quatro lâmpadas acesas, `status_dia=ok`, verbo `36424: cobrar`. | **Conferir chamado** `36424`. O motivo lê `chamados_do_colab` mesmo com `rota=None`. A tela de destino abre o chamado e seus follow-ups. `app/folha/portas_retencao.py:17`, `app/folha/portas_retencao.py:92`, `app/chamados/views.py:347`. |
| **col327 · 10/11** | `122970`, `espelho_indefinida`, `PARCIAL_SEM_PERIODO`, `status_dia=escala_suspeita`, verbos `{}`. | **Conferir ausência**, lista filtrada por colaborador e **10/11**. O protesto publicado pelo retentor basta para esse destino. O aval manda endereçar o dia, e a lista permite localizar o lançamento para declarar o período. `app/folha/portas_retencao.py:33`, `app/folha/portas_retencao.py:73`, `app/folha/portas_retencao.py:162`, `app/docs/PROMPTS.md:3279`, `app/ponto/views.py:2836`. |
| **col97 · 01/11, 03/11 e 19/11** | `140958`, `140960`, `140976`, todas `indefinida` e `escala_suspeita`. O trecho visível da retenção mostra `PREVISTO_COM_DIA_INDEFINIDO` em 01 e 03. A entrada detalhada de 19 ficou truncada **[nao verificado]**. Só 03 tem verbo, `36659: cobrar`. | **Vínculo da escala** por dia se a célula da carga corresponder à do retentor e `carga.vinculo` devolver `None`. Com vínculo, o mesmo protesto pode apontar para **Plano de Folgas** em ciclo 12×36, 24×48 ou 6×1, ou **Editar o dia da agenda**. A homologação registra vínculo encerrado depois de 30/10 como cenário de col97. O vínculo retornado pela carga da sonda fica **[nao verificado]**. `app/folha/portas_retencao.py:25`, `app/folha/portas_retencao.py:37`, `app/docs/PROMPTS.md:3222`, `app/folha/tests/test_retrato_porta_pelo_motivo.py:187`. |

A montagem grava `destinos_retencao` separadamente do fio. `portas_da_linha` renderiza esses destinos e usa as ações da tarefa para os dias restantes. `o_que_fazer` usa o rótulo da porta causal em **O que destrava** quando ela existe. O balde segue o fio gravado. Se todos os dias retidos tiverem `nada`, o grupo é D, o fio gravado é `ninguem` e, havendo dia passado, o balde é `sem_acao_disponivel`. Assim, pela regra atual, o balde pode coexistir com um link causal. `app/folha/fora_da_folha.py:103`, `app/folha/fora_da_folha.py:230`, `app/folha/retrato_folha.py:216`, `app/folha/retrato_folha.py:505`, `app/folha/retrato_folha.py:1038`, `app/folha/retrato_folha.py:1122`, `app/folha/retrato_folha.py:1267`, `app/folha/retrato_folha.py:1280`.

## 2. Onde o Resolver dia perde a oferta

**O retentor pergunta se o veredito da célula acusa e passa pelas exceções. O calendário pergunta se o status do dia admite uma decisão de último recurso.** A oferta exige data anterior a hoje, data anterior ao início da competência corrente, ausência de pergunta viva **com resposta** pelo C6 e status em `falta`, `irregular`, `aberto` ou `sem_certidao`. Exercitei o predicado da cópia com `pode_ultimo_recurso=True` e os status lavrados do anexo. `ok` e `escala_suspeita` deram `False` nos cinco dias. O status efetivo do calendário ainda precisa ser lido, pois o D4 pode devolver `aberto` pelo relógio antes de ler a lavra. `app/folha/export.py:1409`, `app/colaboradores/services/calendario.py:94`, `app/colaboradores/services/calendario.py:117`, `app/colaboradores/services/calendario.py:491`, `app/colaboradores/services/calendario.py:696`, `app/ponto/status_dia.py:278`.

A carga consulta a mesma oferta em lote nos dias elegíveis sem rota. Só uma oferta positiva publica `resolver_dia` como `admin/porta_acao`. A view do calendário monta o contexto e dá `pode_veredito` mediante permissão. O template exige os dois sinais para renderizar a ação. `app/chamados/services/tarefa_do_dia.py:714`, `app/chamados/services/tarefa_do_dia.py:793`, `app/colaboradores/views.py:2016`, `app/colaboradores/views.py:2028`, `app/templates/colaboradores/partials/_calendario_grade.html:138`.

O POST é outra etapa. Sua view valida permissão, data e veredito e chama o serviço. Para `trabalhou`, o serviço simula a grade, recusa `tipo_dia != 'trabalho'` e aceita um dia já perfeito sem plantar batida. Se a simulação dos dias de col327 e col97 devolver respectivamente `ausencia` e `folga`, a recusa é nessa guarda. Para col246, se devolver trabalho perfeito, o serviço segue para o fecho do fio e a lavra humana. `faltou` e `justificado` passam pelo escritor de ausência. Resultado real de simulação, POST ou fecho para qualquer dos cinco dias **[nao verificado]**. `app/ponto/views.py:3517`, `app/ponto/views.py:3544`, `app/ponto/services/veredito_celula.py:243`, `app/ponto/services/veredito_celula.py:314`, `app/ponto/services/veredito_celula.py:336`, `app/ponto/services/veredito_celula.py:351`.

## 3. Donos, padrão e REDs

A **E4C é dona do acompanhamento OS6 retentor × oferta** para os três, conforme a linha da obra. A **RAIZ-DA-DISPUTA-17-SEM-PORTA** tem a classe das perguntas órfãs e, no aval anexo, col265 e col476. Nos três casos desta leitura, a correção de cada causa já tem endereço documentado. `app/docs/BACKLOG.md:2079`, `app/docs/BACKLOG.md:2071`.

- **Cobrança sem furo → E4B-SCA-25-COBRANCA-INDEVIDA.** O backlog nomeia col246 como caso literal. A classe é cobrança de turno ainda viva com o fato já satisfeito. O cartório tenta reconciliar e agenda rejulgamento se o fecho ocorrer. A guarda exata que segurou `36424` fica **[nao verificado]**. **RED proposto:** dia completo com cobrança indevida elegível deve encerrar pela porta canônica e parar de reter após rejulgamento. Cobrança com marco realmente faltante ou pergunta protegida deve conservar a guarda aplicável. `app/docs/BACKLOG.md:2414`, `app/ponto/supra_juiz.py:476`, `app/ponto/services/cartorio.py:1618`, `app/chamados/models.py:683`.
- **Cadastro que impede julgar o dia → RETRATO-PORTA-PELO-MOTIVO**, ampliação da **FDS-FERIAS-COM-BATIDA-PORTA**. A projeção encaminha parcial sem período à lista de ausências e célula indefinida sem vínculo válido ao painel de vínculo. O DP corrige o fato pelas portas existentes. A identidade da ausência que gerou o protesto tem fila própria, **B5-F4-DONA-DO-PROTESTO**. **REDs:** parcial com ação concorrente ou FK atual trocada mantém o link do colaborador-dia. Célula de trabalho sem vínculo vigente mantém a porta de vínculo com e sem batida órfã. Com vínculo válido, o destino segue o ciclo. Esses são contratos da montagem, com casos já codificados na cópia. `app/docs/BACKLOG.md:2229`, `app/docs/BACKLOG.md:2507`, `app/docs/LEIS.md:122`, `app/folha/tests/test_retrato_porta_pelo_motivo.py:174`, `app/folha/tests/test_retrato_porta_pelo_motivo.py:187`, `app/folha/tests/test_retrato_porta_pelo_motivo.py:339`.
- **RED de integração da OS6:** uma linha com destino causal e `fio=nada` deve mostrar o destino em **O que destrava**. Um dia passado `irregular` que satisfaça o último recurso continua oferecendo Resolver dia. Os casos `ok` e `escala_suspeita` com o mesmo contexto exercitam a negativa. Isso realiza **fonte única / um juiz por pergunta**, com a porta aplicando a decisão, e **CQRS com projeção reconstruível** no retrato. O critério do fim de semana exige que a porta resolva a causa e que a sonda confira uma lavra posterior ao pouso. `app/folha/retrato_folha.py:1122`, `app/colaboradores/services/calendario.py:94`, `app/docs/GLOSSARIO.md:11`, `app/docs/GLOSSARIO.md:25`, `app/docs/GLOSSARIO.md:33`, `app/docs/PLANO-PADROES.md:28`, `app/docs/BACKLOG.md:2225`.

## 4. Quem escreve e quem lê

| Campo usado | Escrita e leitura no caminho da cura |
|---|---|
| `CelulaDia.veredito`, `protestos`, `veredito_via`, `veredito_em`, `ata`, `status_dia`, `status_rotulo` | O cartório fornece códigos, ata e fatos. A porta `lavrar_veredito` grava, inclusive quando chamada pelo ato humano. O retentor lê veredito e protestos, o D4 lê status e rótulo, a carga lê a grade fundada na célula e `decisao_do_dia` lê via e instante. `app/ponto/services/cartorio.py:1905`, `app/ponto/portas/celula.py:1046`, `app/ponto/portas/celula.py:1127`, `app/ponto/services/veredito_celula.py:356`, `app/folha/export.py:1409`, `app/ponto/status_dia.py:286`, `app/chamados/services/tarefa_do_dia.py:645`, `app/ponto/services/veredito_celula.py:104`. |
| `ChamadoColaborador.status_local`, `resolvido_em`, `via_encerramento` | `reconciliar` pede a decisão ao motor e despacha para `_gravar_estado`. A guarda lê o estado corrente e a carga lê a fila e seus verbos. `verbos`, `chamados_do_colab`, `fio`, `rota` e `acao` são saídas em memória da tarefa, lidas pelo projetor e pela Folha. `app/chamados/models.py:240`, `app/chamados/models.py:661`, `app/chamados/models.py:683`, `app/chamados/services/tarefa_do_dia.py:688`, `app/chamados/services/tarefa_do_dia.py:817`, `app/folha/portas_retencao.py:17`, `app/folha/fora_da_folha.py:79`. |
| `Ausencia.hora_ini`, `hora_fim`, `atualizado_em` | O DP envia pela tela. `decidir` aplica o par, salva, registra a trilha e acorda a projeção. `periodo_da_parcial_no_dia` lê as horas. O link do retrato usa o protesto publicado e o colaborador-dia. `app/ponto/views.py:2836`, `app/ponto/services/ausencia.py:1051`, `app/ponto/services/ausencia.py:1099`, `app/ponto/services/ausencia.py:1123`, `app/ponto/turnos.py:2653`, `app/folha/portas_retencao.py:33`. |
| Vigência e tipo do vínculo, `CelulaDia.escala_geradora` e `dna.tipo_ciclo` | O serviço de vínculo cria, atualiza ou encerra a vigência. As portas da célula geram, regeneram ou editam geradora e DNA. A carga chama `vinculo_do_dia`, que verifica a vigência da geradora. O projetor consulta o ciclo do DNA ou do tipo de escala do vínculo quando precisa escolher a tela. `app/colaboradores/services/vinculo.py:275`, `app/colaboradores/services/vinculo.py:828`, `app/ponto/portas/celula.py:294`, `app/ponto/portas/celula.py:656`, `app/ponto/portas/celula.py:949`, `app/ponto/turnos.py:3142`, `app/escala/alimentacao.py:269`, `app/folha/portas_retencao.py:47`. |
| `RetratoFolha.linhas`, `lavrado_em` | `montar_linhas` compõe `colab`, `status`, `motivo`, `datas`, `dono`, `tipo`, `acoes`, `motivos_por_dia` e `destinos_retencao` a partir da Folha. O comando de lavra grava a projeção. O drawer lê por `linha_do_colab`, `portas_da_linha` e `o_que_fazer`. `app/folha/retrato_folha.py:1233`, `app/folha/retrato_folha.py:1256`, `app/folha/retrato_folha.py:1276`, `app/folha/management/commands/lavrar_retrato_folha.py:77`, `app/colaboradores/views.py:1019`. |

## Sonda corrigida

O script abaixo usa a FK das células fornecidas para localizar as pessoas, imprime a lavra encontrada e compara suas linhas com `montar_linhas` em memória. Também imprime o status efetivo, o último recurso e a oferta que o calendário entrega ao template. É para a sessão Django de leitura do tenant, com transação PostgreSQL `READ ONLY`. A execução em produção e a causa do `linhas_no_retrato=0` original ficam **[nao verificado]**. `app/folha/models.py:293`, `app/folha/retrato_folha.py:967`, `app/folha/retrato_folha.py:1191`, `app/colaboradores/services/calendario.py:809`.

```python
from datetime import date
from pprint import pprint

from django.db import connection, transaction
from django.utils import timezone

from colaboradores.models import Empresa
from colaboradores.services.calendario import contexto_calendario
from escala.models import CelulaDia
from folha.export import motivos_retencao_celula
from folha.fora_da_folha import _carga
from folha.models import RetratoFolha
from folha.retrato_folha import linha_do_colab, montar_linhas, o_que_fazer, portas_da_linha
from ponto.janelas import janela_atual, janela_fechamento

alvos = {
    "col246": {1: 136215},
    "col327": {10: 122970},
    "col97": {1: 140958, 3: 140960, 19: 140976},
}
chaves_linha = (
    "status", "motivo", "dono", "tipo", "datas", "acoes",
    "dias_sem_porta", "motivos_por_dia", "destinos_retencao",
)
erros = []

with transaction.atomic(durable=True):
    with connection.cursor() as cursor:
        cursor.execute("SET TRANSACTION ISOLATION LEVEL REPEATABLE READ, READ ONLY")

    agora = timezone.now()
    hoje = timezone.localdate(agora)
    emp = Empresa.objects.get(pk=2)
    ini, fim = janela_fechamento(11, 2026, emp)
    foto = RetratoFolha.objects.filter(empresa=emp, mes=11, ano=2026).first()
    lavra = timezone.localtime(foto.lavrado_em) if foto and foto.lavrado_em else None
    print("AGORA", agora, "COMP11", (ini, fim), "CORRENTE", janela_atual(hoje, emp))
    print("LAVRA ENCONTRADA", lavra)
    if lavra is None or lavra.strftime("%Y-%m-%d %H:%M") != "2026-11-29 06:50":
        erros.append("a lavra solicitada das 06:50 não está no registro encontrado")

    atual = RetratoFolha(linhas=montar_linhas(emp, 11, 2026, agora=agora, hoje=hoje))
    for alias, pks in alvos.items():
        dias = {date(2026, 11, n): pk for n, pk in pks.items()}
        cels = CelulaDia.objects.select_related("colaborador__empresa").in_bulk(pks.values())
        if any(pk not in cels or cels[pk].data != d for d, pk in dias.items()):
            erros.append(f"{alias}: célula ausente ou data divergente")
            continue
        colab = cels[next(iter(pks.values()))].colaborador
        if colab.empresa_id != emp.pk or any(c.colaborador_id != colab.pk for c in cels.values()):
            erros.append(f"{alias}: colaborador ou empresa divergente")
            continue

        for fonte, retrato in (("gravado encontrado", foto), ("montagem atual", atual)):
            linha = linha_do_colab(retrato, colab.pk)
            if linha is None:
                erros.append(f"{alias}: linha ausente em {fonte}")
                continue
            pprint((alias, fonte, {k: linha.get(k) for k in chaves_linha},
                    portas_da_linha(linha), o_que_fazer(linha, hoje=hoje)))

        _, retidos = motivos_retencao_celula(colab, ini, fim, hoje=hoje, com_dias=True)
        retidos = {r["data"]: r for r in retidos}
        carga = _carga([colab], ini, fim, agora)
        ctx = contexto_calendario(colab, {
            "modo": "custom", "data_ini": min(dias).isoformat(),
            "data_fim": max(dias).isoformat(), "mes": "11", "ano": "2026",
        }, agora=agora)
        calendario = {x["data"]: x for x in ctx["dias"]}
        for d, pk in dias.items():
            cel, cal = cels[pk], calendario.get(d)
            tarefa = carga.tarefa(colab, d) if ini <= d <= fim else {}
            vinculo = carga.vinculo(colab, d) if ini <= d <= fim else None
            pprint((alias, d, retidos.get(d), cel.status_dia,
                    getattr(vinculo, "pk", None),
                    {k: tarefa.get(k) for k in ("fio", "nao_sei", "razao", "rota",
                                               "acao", "verbos", "chamados_do_colab")},
                    {k: (cal or {}).get(k) for k in ("status", "pode_ultimo_recurso",
                                                    "resolver_dia_oferecido")}))
            if cal is None or cal.get("resolver_dia_oferecido") is None:
                erros.append(f"{alias} {d}: calendário sem resposta de oferta")

if erros:
    raise SystemExit("\n".join(erros))
```

## 5. Perguntas de lei abertas

**0 — abre a repetição da sonda e os REDs das portas já homologadas.** A lei da parcial, o destino do dia sem vínculo e o limite do último recurso têm resposta na cópia. Se a sonda mostrar destino eficaz com fio `ninguem`, a divergência passa a ser entre a meta operacional e o significado atual do balde. A adoção de outro significado fica **[nao verificado]**. `app/docs/PROMPTS.md:3222`, `app/docs/PROMPTS.md:3279`, `app/colaboradores/services/calendario.py:94`, `app/folha/retrato_folha.py:230`, `app/docs/BACKLOG.md:2225`.

## PROXIMO.md

- **col246 · 01/11 — E4C/OS6 acompanha, E4B-SCA-25 cura a cobrança.** Repetir a leitura da lavra e identificar a guarda do fecho de `36424`. Selar o RED de cobrança sem furo com fecho e rejulgamento pela porta. `app/docs/BACKLOG.md:2079`, `app/docs/BACKLOG.md:2414`, `app/chamados/models.py:683`, `app/ponto/services/cartorio.py:1618`.
- **col327 · 10/11 — RETRATO-PORTA-PELO-MOTIVO e DP.** Conferir **Conferir ausência** para o colaborador-dia na lavra. Com o lançamento identificado, o DP declara o período pela tela e a sonda confere de novo a retenção. `app/docs/PROMPTS.md:3279`, `app/folha/tests/test_retrato_porta_pelo_motivo.py:174`, `app/ponto/views.py:2836`.
- **col97 · 01/11, 03/11 e 19/11 — RETRATO-PORTA-PELO-MOTIVO e DP.** Ler o vínculo vigente e o destino nos três dias, incluindo o protesto de 19/11. Confirmada a falta de vínculo, encaminhar ao painel de vínculo e conferir depois a saída pelo retentor. `app/docs/PROMPTS.md:3222`, `app/escala/alimentacao.py:269`, `app/folha/portas_retencao.py:37`, `app/folha/export.py:1300`.

## ESTADO do BACKLOG
OS6 em leitura. Oferta explicada pela cópia. Portas da lavra 06:50 [nao verificado]. E4B-SCA-25 para a cobrança e RETRATO-PORTA-PELO-MOTIVO para ausência e vínculo. `app/docs/BACKLOG.md:2079`, `app/docs/BACKLOG.md:2229`, `app/docs/BACKLOG.md:2414`.

## 29/11 10:29 · sessao 33df0ee07dc7 · DESLIGADO-PORTA-DO-CHAMADO · construtor · origem=Code

**C17.** Reancorei o S20 em `transicionar_com_pauta(chamado, novo, autor, ato=chamado.encerrar)`. Confirmei que a c15 passou a calcular `novo` com `decidir(..., 'ENCERRAR')`, enquanto o mapa ainda procurava a chamada com `'fechado'`. Alterei apenas o campo `novo` do mapa, preservando o ID, a função e a porta. [desligamento.py:296](/home/ronald/wt-codex-desligado-porta-do-chamado-090726/app/colaboradores/services/desligamento.py:296) · [e4b_c12_sitios.json:158](/home/ronald/wt-codex-desligado-porta-do-chamado-090726/app/chamados/tests/e4b_c12_sitios.json:158) [nao verificado]

- **Testes sem banco.** Rodei `chamados.tests.test_e4b_c12_selo` e `chamados.tests.test_e4b_c12_base_sitio_mudou`. Antes do ajuste, reproduzi as cinco falhas do anexo, uma pela contagem zero da âncora e quatro por `sitio S20 ausente`. Depois, os 17 testes passaram. [test_e4b_c12_selo.py:21](/home/ronald/wt-codex-desligado-porta-do-chamado-090726/app/chamados/tests/test_e4b_c12_selo.py:21) · [test_e4b_c12_base_sitio_mudou.py:36](/home/ronald/wt-codex-desligado-porta-do-chamado-090726/app/chamados/tests/test_e4b_c12_base_sitio_mudou.py:36) [nao verificado]
- **Mutante.** Rodei `chamados.tests.e4b_c12_verificar --mutante S20`. Ele substitui em memória a chamada da linha 297 por `chamado.encerrar()`. O selo voltou a vermelho apenas no subteste S20, com `Gate fora da porta` e `rc=1`. [e4b_c12_verificar.py:284](/home/ronald/wt-codex-desligado-porta-do-chamado-090726/app/chamados/tests/e4b_c12_verificar.py:284) · [test_e4b_c12_selo.py:28](/home/ronald/wt-codex-desligado-porta-do-chamado-090726/app/chamados/tests/test_e4b_c12_selo.py:28) [nao verificado]
- **Busca.** O `git grep` encontrou a âncora antiga apenas no S20. A ocorrência de `'fechado'` no selo O168 faz parte de um mutante sintético que verifica a contagem de chamadas por função. [e4b_c12_sitios.json:163](/home/ronald/wt-codex-desligado-porta-do-chamado-090726/app/chamados/tests/e4b_c12_sitios.json:163) · [test_o168_fechadores_fora_do_gate.py:274](/home/ronald/wt-codex-desligado-porta-do-chamado-090726/app/chamados/tests/test_o168_fechadores_fora_do_gate.py:274)

**[nao verificado]** Suíte inteira da c17, execução com banco, produção e certificação pelo Code e pelo opus verificador. [nao verificado]

## 29/11 10:18 · sessao 876ef01ba3be · AUSENCIA-EFEITO-PELO-ESTADO · verificador · origem=Code

**SEM ACHADO no fluxo pedido, pela leitura do código.** Após o POST bem-sucedido, `location.reload()` pede a mesma URL. A view volta a produzir a linha, os chips e o recorte por efeito. O JS guarda o ID e o aviso para reabrir o painel se a linha ainda estiver no recorte. O formulário **Filtrar** envia o `efeito` ativo no GET, junto com `status`. `app/templates/ponto/ausencias.html:71–76,202–213,257–270` · `app/ponto/views.py:2288–2320,2342–2367`

**BLOQUEIA o pouso pela evidência disponível.** RED executado, GREEN, smoke dos dois usuários do driver e inteira da pista 3 neste hash estão **[nao verificado]**. A revisão foi somente leitura, e a inteira verde é requisito do rito. `CLAUDE.md:197–198,433–446` [nao verificado]

## 1. Quem escreve e quem lê — SEM ACHADO

| Campo ou valor | Escritores e leitores |
|---|---|
| `history.state.ausenciaEditada` | O sucesso de `salvarAusencia` grava `{id, toast}` preservando as outras chaves. No `DOMContentLoaded`, o template lê e remove a chave, exibe o aviso e procura o `data-id` da linha. O ID vem do formulário do painel e o toast vem de `HX-Trigger`, escrito por `resposta_acao`. A sonda também chama `replaceState` para colocar a URL de teste no documento inicial. O HTMX tem seu próprio uso de `history.state` via `{htmx:true}` e `popstate`. `app/templates/ponto/ausencias.html:144–147,202–213,257–268` · `app/templates/ponto/partials/painel_ausencia.html:148` · `app/core/respostas.py:50–66` · `app/core/tests/test_smoke_clique_ausencia_efeito.py:66–81` · `app/core/tests/vendor/htmx-1.9.10.min.js:1` |
| `?efeito=` e `filtro_efeito` | Os chips de efeito escrevem `abona`, `desconta` ou `suprime` no link. Os chips de status e o formulário GET propagam o valor ativo. `lista_ausencias` lê a query, valida pelo mapa `APRESENTACAO_AUSENCIA`, normaliza desconhecidos para `None` e publica `filtro_efeito`. A view usa o filtro normalizado para recortar a lista e contar os chips de status. O template o lê para montar links, marcar o chip ativo e preencher o campo oculto. `app/templates/ponto/ausencias.html:48–76` · `app/ponto/views.py:2261–2275,2288–2320,2365` · `app/ponto/services/dia_decidido.py:80–85` |
| Efeito da linha e contadores | `veredito_do_tipo` dá prioridade a `rejeitada` e consulta `efeito_vigente` para os demais estados. A view chama esse núcleo pelo par `(tipo, status)` para chips e recorte, e por `veredito_de(a)` para a linha. A view escreve `veredito_da_ausencia` e `apresentacao` no objeto de tela. A célula lê o veredito para `data-value` e estilo, e o mapa para texto e ajuda. A tabela compartilhada lê `data-value` para largura e ordenação, e a sonda lê valor, texto e contadores. `app/ponto/services/dia_decidido.py:511–539` · `app/ponto/views.py:2202–2203,2310–2320,2351–2352` · `app/templates/ponto/ausencias.html:48–67,159` · `app/static/js/hasner-table.js:31–38,189–207` · `app/core/tests/test_smoke_clique_ausencia_efeito.py:27–46` |

## 2. Classes de reprovação

- **Segundo juiz, relógio e campo com dois significados — SEM ACHADO.** A autoridade registrada é `efeito_vigente`. O veredito visual aplica o estado do registro e delega o efeito do tipo a essa autoridade. O template pinta o valor recebido, e o JS pós-POST só guarda ID e toast e recarrega. O valor da URL, o veredito da linha e o efeito cadastral têm campos próprios. O relógio do mês padrão já está na entrada da view, e o prazo de 30 s é do driver de teste. `app/core/juizes.py:260–265` · `app/ponto/services/dia_decidido.py:80–85,511–539` · `app/ponto/views.py:2210–2213,2348–2352` · `app/templates/ponto/ausencias.html:159,267–268` · `app/core/tests/smoke_feriado_chromium.js:112–120`
- **Derivação paralela — FILA preexistente.** Lista e chips compartilham os pares julgados. Os três chips ainda repetem literalmente os tokens que o mapa do juiz publica. A linha nova do formulário propaga o valor validado pela view. `app/ponto/views.py:2265–2267,2288–2320` · `app/ponto/services/dia_decidido.py:80–85` · `app/templates/ponto/ausencias.html:65–76`
- **`except` novo — SEM ACHADO. Tratamento de erro — FILA.** O `.catch` do template já existia e agora também alcança `replaceState` e `reload`, executados após a resposta de sucesso. Uma exceção nesse trecho recebe a mensagem “nada foi salvo”. Ocorrência no navegador **[nao verificado]**. O driver acrescenta tratamento das rejeições de CDP no modo de recarga. `app/templates/ponto/ausencias.html:257–270` · `app/ponto/views.py:2987–2996` · `app/core/tests/smoke_feriado_chromium.js:58–65`
- **Selo/RED — SEM ACHADO de vacuidade na leitura.** Cada teste tem um mutante identificável pelas asserções. A execução dos mutantes está **[nao verificado]**. `CLAUDE.md:197–198` [nao verificado]
  - **Atualiza efeito, chips e painel.** Restaurar a edição local sem recarga deixa `abonado / ABONA` onde o teste exige `descontado / DESCONTA`. Recarregar sem reabrir o painel cai nas asserções do painel e do tipo. `app/core/tests/test_smoke_clique_ausencia_efeito.py:175–182`
  - **Retira a linha de `?efeito=abona`.** Restaurar a edição local deixa a linha presente. Recarregar sem o recorte falha na URL esperada ou na ausência da linha. O teste também exige chip Abona ativo, lista vazia e painel fechado. `app/core/tests/test_smoke_clique_ausencia_efeito.py:169–192`
  - **Filtrar conserva efeito e status.** Remover o `hidden` de `efeito` derruba a última asserção. Remover o de `status` derruba a anterior. Este teste verifica o HTML do formulário. Nos dois smokes de clique, o cliente Django faz o POST real no banco de teste, e o navegador recebe o `204` preparado quando clica. A rejeitada já tem testes próprios para célula, chip e recorte. `app/core/tests/test_smoke_clique_ausencia_efeito.py:69–86,132–162,194–199` · `app/ponto/tests/test_ausencia_efeito_pelo_estado.py:132–161`

## 3. Driver compartilhado — SEM ACHADO antes da medição, FILA no diagnóstico final

O usuário de feriado passa até `arquivoRespostas` e deixa `urlRecarga` ausente. Segue aceitando `pronto` diretamente, usa o timeout original e mantém `encerrando` falso. A asserção do feriado continua exigindo `motivo` vazio, `pronto` verdadeiro e console limpo. `app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:561–586` · `app/core/tests/smoke_feriado_chromium.js:10,34–42,54–65,112–133`

Na ausência, um `exit` **reportado antes do resultado** rejeita os pendentes e emite `fim` com `motivo`, que o teste reprova. A aceitação de `pronto` exige um GET `Document` para a URL esperada. Se vence o prazo sem esse GET, a sonda pode devolver a medição antiga sem `motivo`, mas ela ainda falha nas asserções. **FILA:** vale o primeiro `fim`. Uma falha entregue depois do resultado escolhido pode perder o diagnóstico, inclusive no fechamento intencional. Isso não transforma uma execução sem a medição final em verde. `app/core/tests/smoke_feriado_chromium.js:34–65,78–84,112–133` · `app/core/tests/test_smoke_clique_ausencia_efeito.py:165–192`

## 4. Escopo e aval — SEM ACHADO

Os três blobs presentes na cópia conferem com os identificadores do diff anexo. O diff toca o template filho `ausencias.html`, cria o teste de tela e altera o driver em `core/tests`. O **PAREI** do aval por alteração em `static/js` ou template base não dispara. O grafo da tela passa por `lista_ausencias → ausencias.html → base.html`, que fornece o toast e o drawer. A abrangência do intervalo Git além do anexo está **[nao verificado]**. `app/templates/ponto/ausencias.html:1,76,202,267` · `app/core/tests/test_smoke_clique_ausencia_efeito.py:97` · `app/core/tests/smoke_feriado_chromium.js:10` · `app/ponto/views.py:2353` · `app/templates/base.html:388,399` · `CLAUDE.md:206–207`

Fora do diff, `criar_ausencia` grava `tipo`, datas e status inicial. `editar_ausencia_registro` grava tipo e datas e reavalia o status quando a ausência está aberta. `mudar_estado` grava as transições usadas por decisão, anexo, prazo e reabertura. O cancelamento do agendamento tem a escrita específica de status para férias derivadas. O cadastro de tipos envia `efeito` por POST a `gravar_tipo_ausencia`, e o catálogo vigente lê `TipoAusencia.efeito`. `app/ponto/services/ausencia.py:483–486,559–562,648–692,955–988,1033–1035,1088,1180,1320,1494–1498,1761–1774` · `app/ponto/views_tipos_ausencia.py:64–94` · `app/ponto/catalogo/ausencias.py:249–251,267–295`

Na outra ponta, o calendário escreve o deep-link `registro`, a view o lê para selecionar o PK, e o template o usa na abertura direta. A rota do painel busca o registro e renderiza o formulário que chama `salvarAusencia`. Esses são os leitores e escritores externos à mudança que ligam a recarga à linha e ao painel. `app/templates/colaboradores/partials/_calendario_grade.html:103` · `app/ponto/views.py:2100–2116,2217–2235,2973–2982` · `app/templates/ponto/ausencias.html:210–225` · `app/templates/ponto/partials/painel_ausencia.html:148–167`

## 29/11 10:16 · sessao 5932d3f325dd · RAMO2-B-EM-TURNO-QUE-CRUZA · leitura · origem=Code

## 1. Estado por volta

**A última volta é a c2x, `d63a32aec0ff01e4909cef1801f4490723736aca`. O laudo vigente é REPROVADO pela L-111.** O `green3` passou em 796/796 testes, com três falhas esperadas. O `rc 0` do verificador registra a conclusão da execução. O parecer tem um bloqueio aberto. `wts.txt:6`, `wt_log.txt:1`, `relato_linhas.txt:14890,14894`, `r.md:1–3`

| Volta | Cura e resultado |
|---|---|
| **c2t-a `cec6c7af4`** | Restringiu o `<=` para a pausa colada à entrada recortada aos dias com cauda. Acrescentou os REDs do Plantão e do banco semanal Comercial. A volta tratava o achado do opus anterior de que a igualdade alcançava também os dias sem cauda. `wt_log.txt:7`, `app/ponto/calculador/alimentacao.py:145–154`, `app/ponto/tests/test_ramo2b_c2t_escopo.py:36–51`, `app/ponto/tests/test_ramo2b_c2t_motor.py:14,39` |
| **c2t-b `1f9541e71`** | Plantão voltou a parar no marco. O banco semanal Comercial passou a ler a base recortada da HE. O opus final reprovou a catraca, `_lim_dia` e `_dia_j` fora do `!`, e a cauda herdada pelo Intermitente. `wt_log.txt:6`, `app/ponto/tests/test_ramo2b_c2t_motor.py:14,39`, `relato_linhas.txt:14723` |
| **c2u `b4432cb58`** | Alimentação e releitura passaram a compartilhar o gatilho da pausa descontada pelo motor. A porta do export passou a ler o dia por `_dia_de`, inclusive para resultado vazio e período sem chave no mapa. Entraram catraca e REDs de escopo. Laudo autônomo da c2u [nao verificado]. `wt_log.txt:5`, `app/ponto/calculador/alimentacao.py:35–39`, `app/ponto/calculador/periodo.py:755–760`, `app/folha/porta_export.py:342–346`, `app/ponto/tests/test_ramo2b_c2u_export.py:15,22` |
| **c2v `368363b16`** | Restaurou o limite Comercial de 480 min no caso de virada, a pontualidade da base e o Intermitente no marco. Remapeou a catraca. O aval 1610 manteve fora os itens 3/4/7 discutidos na volta, incluindo a herança de 6 h. O recorte r7 rodou 8.131 testes e falhou em dois pontos, o corpo do Partido fora da base e o Ruff B023. `wt_log.txt:4`, `app/ponto/tests/test_ramo2b_c2v_borda.py:17–30`, `relato_linhas.txt:14813,14832,14852–14853,14863` |
| **c2w `570e13f24`** | Corrigiu o B023 ligando `previsto` ao argumento padrão da lambda. O laudo mostrou que restaurar só o Partido quebraria o desempacotamento da janela, que ainda devolvia cinco valores. `wt_log.txt:3`, `app/ponto/tests/test_ramo2b_c2u_escopo.py:56`, `relato_linhas.txt:14859–14862` |
| **c2x `d63a32aec`** | Restaurou Partido e PartidoNoturno de `59600163c`. A janela passou a devolver quatro valores por padrão e cinco por opção explícita. 12x36 e Comercial pedem a opção. Plantão e Intermitente reutilizam a chamada com a flag desligada. O verificador aceitou a aridade, os corpos contra a base histórica, a catraca 9→9 e 80→80 e o delta com zero `except`. Reprovou o órfão da L-111. `app/ponto/motor_calculo_v2.py:1919–1947,2987,3132,3470,3775,3798,3823,3841`, `app/ponto/tests/test_ramo2b_c2u_escopo.py:72–79`, `r.md:3,9–24,33` |

## 2. O que falta para o pouso [nao verificado]

1. **Fechar a L-111 na c2y.** O Partido voltou a somar `legais - relógio` diretamente. `_ganho_noturno_da_base_da_he` ficou com chamada só de teste e o campo perdeu seu leitor de negócio, embora o cálculo e a escrita continuem. Retirar função, campo e cálculo, registrar a lápide e ajustar no mesmo commit a porta de escrita, seus chamadores e os testes que sustentam o órfão. Preservar a base em minutos e seu instante de saída. [L-111](/home/ronald/codex_ws/d63a32aec0ff01e4909cef1801f4490723736aca/app/docs/LEIS.md:137), `app/ponto/motor_calculo_v2.py:244–246,267–271,293–297,1950–1979,2783–2788,3382`, `app/ponto/tests/test_ramo2b_c2_base_da_he.py:387–402,547,661`, `relato_linhas.txt:14894`
2. **Incorporar PAUSA-NA-BORDA-DO-PAR pelo aval 0950.** A cópia ainda usa `_ini < _a` no dia sem cauda e mantém o par vazio na base da HE. Medir `intra_quebrada_difere_da_descontada` na sombra da 11, provar as duas bordas com REDs e fazer a cura única pedida pela fatia. A célula antiga do BACKLOG ainda a coloca depois do pouso. `espurias_na_ordem_2911_0950.txt:1`, `app/docs/BACKLOG.md:2161`, `app/ponto/calculador/alimentacao.py:145–157,174,183–187`
3. **Fechar o RED-CERTO e colher novo laudo.** Contra c2w, o teste sem opção falhou pelos cinco valores e o teste com opção deu `TypeError` pela assinatura antiga. O caso comportamental do Partido passou no antecessor e mordeu o mutante que ignora a opção, mudando `(720, 540, 30)` para `(750, 570, 0)`. O mutante inverso mordeu no 12x36. Para a nova volta, registrar o vermelho pelo motivo esperado, o verde, a mordida dos mutantes e a revisão do delta e dos leitores. Essa prova no novo SHA está [nao verificado]. `r.md:24–26`, `app/ponto/tests/test_ramo2b_c2x_janela.py:28–51`, `CLAUDE.md:28–29,421–431`
4. **Rodar a inteira no candidato integrado e colher o opus final depois do verde.** O `green2` foi superado pelo recorte `green3`. Inteira certificada e opus final aprovando a nova árvore estão [nao verificado]. `relato_linhas.txt:14890,14901–14902,14919`, `CLAUDE.md:257–264,347–353,421–431` [nao verificado]
5. **Publicar o DIFF antecipado da frota da comp. 11 na sombra**, por colaborador e rubrica, com gravado, motor atual e candidato. Para a cura da cauda, o alvo é turno previsto que cruza e saída pós-marco, com **col1010 em 05/11: +26,2 min** como caso-prova e exportadas intactas. Medir o efeito da fatia da borda no mesmo candidato. Delta fora do critério do `!` pede `PAREI` com a tabela. Resultado final [nao verificado]. `app/docs/PROMPTS.md:3052`, `app/docs/BACKLOG.md:2159,2161`, `app/ponto/services/diff_frota.py:7–25,101–106`, `CLAUDE.md:448–467`
6. **Preparar a reversão antes do apply 11 e fechar o mesmo marco.** Guardar snapshot por colaborador, conferir a competência pela autoridade de entrega, aplicar pela porta de recálculo dentro do escopo medido e publicar a prova de frota posterior e os hashes antes/depois das exportadas. O gravado da 09 está protegido pelo aval. O PRONTO inclui pouso, apply, reversão, frota e homologação em `logs/RAMO2-CRUZA/HOMOLOGA-2611/`. Execução e homologação final [nao verificado]. `app/docs/BACKLOG.md:2159`, `app/docs/PROMPTS.md:3032,3042`, `app/folha/export.py:565–583`, `app/ponto/management/commands/recalcular_fechamento.py:117–146`, `CLAUDE.md:453–457`, `espurias_na_ordem_2911_0950.txt:1`

## 3. Deriva e cópias superadas

O **main local** aponta para `bafb36d5b`. A base comum é `59600163c`, com 27 commits exclusivos da cópia e 365 do main local. A referência local `origin/main` aponta para `6810e7343`. A ponta remota atual está [nao verificado]. Na comparação por caminhos, 8 dos 29 arquivos da obra também mudaram no main. O pouso FERIADO-SEM-LIMITE já alterou inclusive a dobra dentro de `MotorTurnoPartido`. O selo da c2x compara com `59600163c`. Na integração, preservar o Partido do main que receber a obra e conferir o selo contra essa base. `/home/ronald/saas-hasner/.git/refs/heads/main:1`, `/home/ronald/saas-hasner/.git/refs/remotes/origin/main:1`, `wt_log.txt:16–17`, `03e430f59:app/ponto/motor_calculo_v2.py:3286`, `app/ponto/tests/test_ramo2b_c2u_escopo.py:72–79`

| Obra | Cruzamento a conferir |
|---|---|
| **FERIADO-L097-MOTOR** | O delta da c4 `923ed1ad7` tem dois arquivos em comum com RAMO2-B, `app/ponto/motor_calculo_v2.py` e `app/core/tests/test_medida_turno_do_par.py`. O aval põe L097 antes de RAMO2-B e atribui o motor ao Codex. `923ed1ad7:app/ponto/motor_calculo_v2.py:1572`, `923ed1ad7:app/core/tests/test_medida_turno_do_par.py:253`, `relato_linhas.txt:15927,16010`, `par_na_frente_2911_0945.txt:1`, `espurias_na_ordem_2911_0950.txt:1` |
| **PAR-PELO-TURNO** | A c1v17 altera `turnos.py`, que o motor da RAMO2-B consulta para obter o dia do turno. `turnos.py` fica fora do delta da RAMO2-B. Os arquivos em comum são `test_medida_turno_do_par.py`, `folha/porta_export.py` e `test_o280_bateria_da_lei.py`. `relato_linhas.txt:16099`, `app/ponto/motor_calculo_v2.py:933–950,2557–2565`, `app/core/tests/test_medida_turno_do_par.py:351`, `app/folha/porta_export.py:342–346`, `app/ponto/tests/test_o280_bateria_da_lei.py:3792` |
| **RAMO2-HERANCA-VAO** | Mesmo `motor_calculo_v2.py`, em `MotorBase.calcular_mes`. A cópia ainda permite que o vão de até 6 h sobreponha o dia do juiz antes do filtro da competência. A HERANCA vem depois da RAMO2-B e tem cura e prova próprias. `app/ponto/motor_calculo_v2.py:2481,2615–2648`, `relato_linhas.txt:14863,15265`, `espurias_na_ordem_2911_0950.txt:1` |

**As outras 11 cópias estão superadas como base de trabalho.** Todos os SHAs listados são ancestrais da `-221946`. Podem sair da lista ativa:

- As três de `1f9541e71` (`diff-ramo2-c2t-085210`, `wt-codex-ramo2-b-em-turno-que-cruza-111717`, `wt-ramo2-c2t-mut-084458`) e as duas do DIFF histórico (`diff-ramo2-main-062726`, `diff-ramo2-obra-062726`). `wts.txt:1–4,10`, `wt_log.txt:6,10,17`
- `wt-codex-ramo2-b-em-turno-que-cruza-163306`, `wt-ramo2-c2l-base-030507`, `wt-ramo2-c2m-base-030256`, `wt-ramo2-c2p-mut-060049`, `wt-ramo2b-c1-133041` e `wt-ramo2b-c2f-mut-161814`. Limpeza local e eventual evidência exclusiva dessas cópias estão [nao verificado] para descarte físico. `wts.txt:5–12`, `wt_log.txt:11–17`

## 4. O que a PAR precisa

**O pouso da RAMO2-B cumpre um pré-requisito. O verde dos dois REDs no candidato integrado está [nao verificado].** Na c1v17 `bd059925e`, C9 × L-084 foi curado e os REDs **07:00→01:00** e **col129 15→16/11** seguiram vermelhos, aguardando a RAMO2-B. O RED **4b** espera a HERANCA. O merge de integração da PAR espera os dois pousos no main e o rearme do B3 por Ronald. `relato_linhas.txt:15265,16088–16089,16099`, anexo `PROXIMO.md:3–10`

- **07:00→01:00.** A retenção da cauda pela c2x exige que o **turno previsto** cruze, além da opção e da flag do motor. As pontas reais por si só não demonstram essa condição. O RED da PAR ainda precisa conferir a classificação dos **300 min** na Gestão de HE. `app/ponto/motor_calculo_v2.py:1909–1922`, `app/escala/servico_jornada.py:104–111`, `app/docs/LEIS.md:115`, anexo `PROXIMO.md:9`
- **col129.** A PAR precisa fechar o par e provar o noturno pela régua vigente, incluindo a prorrogação pós-05h. A triagem registra o corte por duração no grupo 17:30→06:30. O teste de cauda da RAMO2-B, com col1010, prova um caso diferente. `app/docs/RELATO.md:613–615`, `app/docs/CORTES.md:638`, `app/ponto/tests/test_ramo2b_turno_que_cruza.py:264–268,291–302`, anexo `PROXIMO.md:10`

## 5. Perguntas de lei abertas

0. **Abre a c2y.** O dossiê registra zero perguntas de lei para a fatia. A L-111 decide a remoção do órfão. A L-097(b), a pausa declarada de 60 min e a exclusão do Partido já têm decisão. O banco semanal Comercial pela base recortada foi registrado como decidido pela L-097, contestável. `app/docs/RELATO.md:163,188`, `app/docs/LEIS.md:115,137`, `app/docs/PROMPTS.md:3071,3087`, `relato_linhas.txt:14832`
1. **Em fila ESTRUTURA, fora da c2y:** o gatilho de 6 h do art. 71 usa jornada bruta ou líquida? O exemplo registrado tem 370 min brutos, 20 min de pausa e 350 min líquidos, com 40 min de indenização no motor e zero no oráculo. Resposta posterior [nao verificado]. `app/docs/RELATO.md:127`

## PROXIMO.md

Retomar a **c2y pelo Codex**, depois da L097 conforme o aval 0950. Levar `d63a32aec` à base de integração, preservar as mudanças do FERIADO no Partido, eliminar o órfão da L-111 no mesmo commit e incorporar **PAUSA-NA-BORDA-DO-PAR**. Fechar RED-CERTO e revisão do delta antes da inteira e do opus final. `wt_log.txt:1`, `espurias_na_ordem_2911_0950.txt:1`, `par_na_frente_2911_0945.txt:1`, `relato_linhas.txt:14894`, `app/docs/LEIS.md:137`, `app/docs/BACKLOG.md:2161`, `CLAUDE.md:421–431`

## ESTADO do BACKLOG

c2x d63a32aec REPROVADO (L-111). c2y Codex após L097, com PAUSA-NA-BORDA. Faltam RED-CERTO, inteira, opus final, DIFF 11, pouso, reversão, apply, frota e HOM. PAR espera RAMO2-B + HERANÇA. relato_linhas.txt:14894,15265; BACKLOG.md:2159; aval 0950:1.

## 29/11 10:14 · sessao 533dcdef3075 · - · - · origem=Ronald (tmux)

**c2x `d63a32aec` é a última volta, com laudo REPROVADO por L-111.** O green3 registrou 796/796 testes, com três falhas esperadas. O `rc 0` do verificador indica que a execução terminou. (`wt_log.txt:1`, `relato_linhas.txt:14890`, `relato_linhas.txt:14894`, `r.md:1`)

| Volta | Cura e veredito |
|---|---|
| c2t-a `cec6c7af4` | Restringiu o `<=` da pausa colada à entrada ao dia de jornada com cauda. Incluiu REDs do Plantão e do banco Comercial. (`wt_log.txt:7`, `app/ponto/tests/test_ramo2b_c2t_escopo.py:37`, `app/ponto/tests/test_ramo2b_c2t_motor.py:14`) |
| c2t-b `1f9541e71` | Plantão parou no marco e o banco semanal Comercial passou a ler a base recortada. Opus reprovou catraca, `_lim_dia` e `_dia_j` fora do `!`, e cauda herdada pelo Intermitente. (`wt_log.txt:6`, `app/ponto/tests/test_ramo2b_c2t_motor.py:33`, `app/ponto/tests/test_ramo2b_c2t_motor.py:50`, `relato_linhas.txt:14723`) |
| c2u `b4432cb58` | Alimentação e releitura passaram a compartilhar o gatilho de desconto do motor, a porta da exportação passou a ler o dia por `_dia_de` e entraram REDs de escopo. Laudo individual [nao verificado]. (`wt_log.txt:5`, `app/ponto/calculador/alimentacao.py:35`, `app/ponto/calculador/periodo.py:755`, `app/folha/porta_export.py:342`, `app/ponto/tests/test_ramo2b_c2u_escopo.py:31`) |
| c2v `368363b16` | Voltou ao limite Comercial de 480 para a virada, restaurou pontualidade e comportamento do Intermitente e remapeou catraca. Itens 3/4/7 ficaram fora pelo aval LEIS-2711-1610. O recorte r7 rodou 8.131 testes, com duas falhas. O Partido ainda divergia do corpo da base, por `_s_he` e `_trabalhado_da_base_da_he`, e o Ruff acusou B023. (`wt_log.txt:4`, `relato_linhas.txt:14813`, `relato_linhas.txt:14832`, `relato_linhas.txt:14852`, `app/ponto/tests/test_ramo2b_c2v_borda.py:17`) |
| c2w `570e13f24` | Curou B023 ligando `previsto` ao argumento default da lambda. O laudo identificou que só restaurar o Partido deixaria o desempacotamento incompatível com os cinco valores da janela. (`wt_log.txt:3`, `relato_linhas.txt:14859`, `app/ponto/tests/test_ramo2b_c2u_escopo.py:56`) |
| c2x `d63a32aec` | Restaurou Partido e PartidoNoturno da base histórica `59600163c`, com SHA-256 conferidos contra o selo. A janela retorna quatro valores no padrão, cinco com opção explícita. 12x36 e Comercial pedem a opção. Plantão e Intermitente chegam pela mesma chamada, com a flag desativada. (`app/ponto/motor_calculo_v2.py:1919`, `app/ponto/motor_calculo_v2.py:1941`, `app/ponto/motor_calculo_v2.py:2987`, `app/ponto/motor_calculo_v2.py:3105`, `app/ponto/motor_calculo_v2.py:3132`, `app/ponto/motor_calculo_v2.py:3470`, `app/ponto/motor_calculo_v2.py:3775`, `app/ponto/motor_calculo_v2.py:3823`, `app/ponto/motor_calculo_v2.py:3841`, `app/ponto/tests/test_ramo2b_c2u_escopo.py:72`) |

- **Bloqueio c2y.** A soma mensal direta do Partido deixou `_ganho_noturno_da_base_da_he` com chamada só de teste. O campo ainda recebe o cálculo da base. L-111 pede remoção e lápide no mesmo commit, com os testes que sustentam o órfão. Revisar também o contrato do escritor, que guarda três campos juntos, as chamadas de reset e crédito, e os testes de escritor único. (`app/ponto/motor_calculo_v2.py:246`, `app/ponto/motor_calculo_v2.py:293`, `app/ponto/motor_calculo_v2.py:1950`, `app/ponto/motor_calculo_v2.py:1978`, `app/ponto/motor_calculo_v2.py:2783`, `app/ponto/motor_calculo_v2.py:3382`, `app/ponto/tests/test_ramo2b_c2_base_da_he.py:387`, `app/ponto/tests/test_ramo2b_c2_base_da_he.py:402`, `app/ponto/tests/test_ramo2b_c2_base_da_he.py:671`, `app/docs/LEIS.md:137`)
- **RED-CERTO.** O laudo provou a aridade contra c2w e os dois sentidos do mutante. A janela sem opção retornava cinco, a chamada com opção dava `TypeError` e o comportamento do Partido passava no antecessor. Ele mordeu quando a opção foi ignorada, com `(720,540,30)` → `(750,570,0)`. A prova formal para o novo SHA segue [nao verificado]. (`r.md:24`, `r.md:25`, `r.md:26`, `app/ponto/tests/test_ramo2b_c2x_janela.py:28`, `app/ponto/tests/test_ramo2b_c2x_janela.py:44`, `CLAUDE.md:28`, `CLAUDE.md:260`)
- **Aceite.** Revisão do delta, mutante e censo, inteira do candidato, opus final, DIFF de frota comp 11 antecipado por ser motor, reversão antes do apply, exportadas intactas com hashes antes/depois, prova de frota no mesmo marco e homologação. O critério financeiro da fatia original só admite saída pós-marco de turno que cruza e espera +26,2 min no col1010 de 05/11. O aval 0950 inclui PAUSA-NA-BORDA-DO-PAR, cujo PRONTO pede contador de divergência medido na sombra, dois REDs e cura única das bordas. Produção [nao verificado]. (`CLAUDE.md:257`, `CLAUDE.md:448`, `app/docs/PROMPTS.md:3052`, `app/docs/BACKLOG.md:2159`, `app/docs/BACKLOG.md:2161`, `espurias_na_ordem_2911_0950.txt:1`)
- **Leis.** Zero perguntas novas impedem abrir c2y. L-111 decide a remoção. O RELATO considera o banco Comercial pela base recortada decidido pela L-097, contestável, apesar do comentário antigo no motor. A questão histórica sobre o limiar bruto ou líquido de 6 h do Art. 71 segue como fila estrutural, com resposta posterior [nao verificado]. A herança de 6 h ficou fora pelo aval e continua visível no motor. (`app/docs/LEIS.md:137`, `app/docs/RELATO.md:127`, `app/docs/RELATO.md:163`, `app/ponto/motor_calculo_v2.py:2619`, `app/ponto/motor_calculo_v2.py:3586`, `relato_linhas.txt:14832`)

## 29/11 10:13 · sessao af717ba6bb82 · - · - · origem=Ronald (tmux)

A cópia `wt-codex-ramo2-b-em-turno-que-cruza-221946` está limpa em `d63a32aec`. Todos os oito SHAs distintos das outras onze cópias listadas são ancestrais da ponta. Elas estão superadas para retomar a construção. Estado local e evidência exclusiva de cada cópia antiga [nao verificado]. `wts.txt:1–12`, `wt_log.txt:1–17`, `app/docs/RELATO.md:48,107`, `app/docs/PROMPTS.md:3049,3051,3053`.

A base histórica é `59600163c`. O selo do Partido compara as classes a essa base. L097 divide o motor com RAMO2-B nas rotas que aplicam recorte/base da HE. HERANCA divide o motor no `MotorBase.calcular_mes`, onde o vão de até 6 h pode trocar o dono e a borda pode descartar o par. O diff de RAMO2-B desde a base não inclui `turnos.py`. PAR altera esse arquivo e a integração precisa conferir o mapa de dias consumido pelo motor e os sítios da catraca. `wt_log.txt:16–17`, `app/ponto/tests/test_ramo2b_c2u_escopo.py:72–79`, `app/ponto/motor_calculo_v2.py:1874,1924,2557–2565,2616–2648`, `app/core/tests/test_medida_turno_do_par.py:351`, anexo `RELATO.md:14863,16099`.

O aval 0950 põe PAR primeiro para preparar sua integração, L097 antes de RAMO2-B, e HERANCA depois. RAMO2-B leva a fatia PAUSA-NA-BORDA-DO-PAR. A cópia ainda exige `_ini < _a` sem cauda, declara divergência no contador e conserva o par vazio na base. Os dois controles c2t preservam o caso sem cauda. Anexo `espurias_na_ordem_2911_0950.txt:1`, anexo `par_na_frente_2911_0945.txt:1`, `app/docs/BACKLOG.md:2161`, `app/ponto/calculador/alimentacao.py:145–157,174,183–187`, `app/ponto/tests/test_ramo2b_c2t_escopo.py:36–51`.

Para o PRONTO, DIFF de frota antecipado da comp. 11 em sombra com gravado/hoje/novo e rubricas por colaborador. O alvo é somente cruzamento com saída depois do marco, com exportadas intactas e col1010 05/11 em +26,2 min. A fixture arredondada prova 26 min e a chegada ao DiaPago. O mesmo marco exige reversão antes do apply 11, hashes antes/depois das exportadas, prova de frota posterior e homologação em `logs/RAMO2-CRUZA/HOMOLOGA-2611/`. Execução final desses atos [nao verificado]. `app/ponto/services/diff_frota.py:1–25,45–98,101–106`, `app/ponto/tests/test_ramo2b_turno_que_cruza.py:113–121,291–302`, `app/docs/PROMPTS.md:3032,3042,3052,3065`, `app/docs/BACKLOG.md:2159`, `CLAUDE.md:448–457`.

## 29/11 10:12 · sessao e40c257373b4 · - · - · origem=Ronald (tmux)

O anexo `RELATO.md:16099` registra a PAR c1v17 `bd059925e` com C9 × L‑084 curado. Os REDs 07:00→01:00 e col129 seguem vermelhos e dependem da RAMO2‑B. O 4b depende da HERANÇA, pois a cópia ainda substitui o dia do juiz pelo do período anterior se o vão for de até 6 h, antes de aplicar os limites da competência. `app/ponto/motor_calculo_v2.py:2615–2625,2639–2648`

O pouso isolado da RAMO2‑B não demonstra verde para os dois REDs. A cauda só entra pelo c2x se o **turno previsto** cruza, com opção e flag habilitadas. Se 07:00→01:00 é apenas o par real sobre uma escala diurna, o caso fica fora dessa cura. O fixture c1v17 e a classificação dos 300 min depois da integração estão [nao verificado]. `app/ponto/motor_calculo_v2.py:1899–1922,1939–1947`, `app/escala/servico_jornada.py:104–111`, anexo `PROXIMO.md:9`

Para col129, o pareamento da PAR precisa fechar a jornada e a integração precisa apurar o noturno pela régua vigente, incluindo pós‑05h. A triagem documenta a recusa pelo teto antigo para o grupo de batidas 17:30→06:30. O resultado financeiro do caso de 15→16/11 integrado está [nao verificado]. `app/docs/RELATO.md:613–615`, `app/docs/PROMPTS.md:2852`, `app/docs/CORTES.md:638`, `app/core/regua_cct.py:153–173`, anexo `PROXIMO.md:10`

0. Perguntas de lei abertas. O dossiê registra zero. A L‑111 já manda retirar o juiz órfão e seus testes. A pausa de 60 min, o Partido intocado e o limite comercial de 480 já têm resposta. A extensão aos turnos previstos que não cruzam requer `!` próprio e sonda posterior. `app/docs/RELATO.md:164,188`, `app/docs/LEIS.md:137`, `app/docs/PROMPTS.md:3071,3087`, anexo `RELATO.md:14832`

## 29/11 10:12 · sessao b921fb644071 · AUSENCIA-EFEITO-PELO-ESTADO · construtor · origem=Code

O smoke de ausência agora aguarda o GET de documento na mesma URL e mede a tela no novo `load`. Se o painel reabrir, aguarda também o formulário. As asserções continuam exigindo `DESCONTA`, chips `Abona 0 / Desconta 1` e painel aberto com tipo `falta`. [Driver:54](/home/ronald/wt-codex-ausencia-efeito-pelo-estado-091509/app/core/tests/smoke_feriado_chromium.js:54) · [Teste:59](/home/ronald/wt-codex-ausencia-efeito-pelo-estado-091509/app/core/tests/test_smoke_clique_ausencia_efeito.py:59) · [Teste:175](/home/ronald/wt-codex-ausencia-efeito-pelo-estado-091509/app/core/tests/test_smoke_clique_ausencia_efeito.py:175) [nao verificado]

No caso que falhou, o novo documento encontra a linha e reabre o painel com outro `fetch`. O driver antigo chamava `kill()` ao receber a medição e rejeitava os comandos CDP ainda pendentes no evento `exit`. Simulei esse fechamento com um `Fetch` pendente e reproduzi `Chromium encerrou (0)`. A origem exata da saída no job `1129092731_590ad9a6` segue [nao verificado]. A correção trata as respostas pendentes durante o fechamento iniciado pelo próprio driver e ainda acusa saída prematura. [Template:213](/home/ronald/wt-codex-ausencia-efeito-pelo-estado-091509/app/templates/ponto/ausencias.html:213) · [Drawer:19](/home/ronald/wt-codex-ausencia-efeito-pelo-estado-091509/app/templates/core/_drawer_generico.html:19) · [Driver:34](/home/ronald/wt-codex-ausencia-efeito-pelo-estado-091509/app/core/tests/smoke_feriado_chromium.js:34) · [Driver:58](/home/ronald/wt-codex-ausencia-efeito-pelo-estado-091509/app/core/tests/smoke_feriado_chromium.js:58) · [Driver:128](/home/ronald/wt-codex-ausencia-efeito-pelo-estado-091509/app/core/tests/smoke_feriado_chromium.js:128)

A recarga já é disparada pelo template após o POST bem-sucedido, por isso o ajuste ficou no teste e no driver. O outro usuário do driver é `test_smoke_clique_feriado_vira_trabalho.py`, que continua chamando sem o argumento opcional. [Template:257](/home/ronald/wt-codex-ausencia-efeito-pelo-estado-091509/app/templates/ponto/ausencias.html:257) · [Feriado:566](/home/ronald/wt-codex-ausencia-efeito-pelo-estado-091509/app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:566) [nao verificado]

**RED-CERTO**

| Mutante | Falha esperada |
|---|---|
| Remover `location.reload()` do sucesso do POST | A lista antiga ainda mostra `ABONA` quando o teste exige `DESCONTA`. [Teste:177](/home/ronald/wt-codex-ausencia-efeito-pelo-estado-091509/app/core/tests/test_smoke_clique_ausencia_efeito.py:177) | [nao verificado]
| Remover a mesma chamada com `?efeito=abona` ativo | A linha continua visível quando o teste exige que ela saia do recorte. [Teste:186](/home/ronald/wt-codex-ausencia-efeito-pelo-estado-091509/app/core/tests/test_smoke_clique_ausencia_efeito.py:186) | [nao verificado]
| Remover o campo oculto `efeito` do formulário **Filtrar** | A asserção deixa de encontrar `efeito=abona`. [Template:76](/home/ronald/wt-codex-ausencia-efeito-pelo-estado-091509/app/templates/ponto/ausencias.html:76) · [Teste:199](/home/ronald/wt-codex-ausencia-efeito-pelo-estado-091509/app/core/tests/test_smoke_clique_ausencia_efeito.py:199) | [nao verificado]

Conferi os dois caminhos de save em simulação com o template anterior à c1 e com o mutante sem recarga. Conferi a presença do campo `efeito` no código do formulário. Suíte Django/Chromium, RED na pista e certificação pelo Code e pelo opus seguem [nao verificado]. [Sonda:59](/home/ronald/wt-codex-ausencia-efeito-pelo-estado-091509/app/core/tests/test_smoke_clique_ausencia_efeito.py:59) · [Template:76](/home/ronald/wt-codex-ausencia-efeito-pelo-estado-091509/app/templates/ponto/ausencias.html:76) [nao verificado]

**Arquivos tocados**

- [app/core/tests/smoke_feriado_chromium.js](/home/ronald/wt-codex-ausencia-efeito-pelo-estado-091509/app/core/tests/smoke_feriado_chromium.js:10)
- [app/core/tests/test_smoke_clique_ausencia_efeito.py](/home/ronald/wt-codex-ausencia-efeito-pelo-estado-091509/app/core/tests/test_smoke_clique_ausencia_efeito.py:35)

## 29/11 10:10 · sessao 8da2541ba93a · DESLIGADO-PORTA-DO-CHAMADO · verificador · origem=Code

**Veredito do delta c14 → c16: nenhum BLOQUEIA identificado.** Os sete arquivos alterados batem com os blobs do anexo `delta_c14_c16.patch`. A identidade do commit completo fica **[nao verificado]** porque a cópia veio sem metadados Git. [nao verificado]

### 1. FILA — passivo só-dry

Na cópia, `reparar_passivo_desligamento` faz consultas e escreve em `stdout`. Sem opção ou com `--dry`, lista os elegíveis. `--apply` e `--reverter` ficam ocultos na ajuda e são recusados com `CommandError` para `DESLIGADO-PORTA-DE-REVERSAO` antes da consulta de candidatos. A leitura de foto, a transação e a trava da reversão saíram. O teste verifica que as opções recusadas jamais chegam ao filtro. `app/chamados/management/commands/reparar_passivo_desligamento.py:59`, `app/chamados/management/commands/reparar_passivo_desligamento.py:75`, `app/chamados/management/commands/reparar_passivo_desligamento.py:92`, `app/chamados/tests/test_desligado_c10_sem_banco.py:520`, `delta_c14_c16.patch:1`.

O item 3 do aval põe a reversão em fila. O cadastro fora de pipeline ainda descreve a conferência da foto e a recusa antiga do apply, e o BACKLOG ainda descreve o escopo anterior. Os **437 chamados de 259 desligados** são o registro histórico anexado. Estoque atual e condição de zero vivos **[nao verificado]**. `b3_leis_e_ordem_2911_0850.txt:1`, `app/config/crons.py:769`, `app/docs/BACKLOG.md:2215`.

### 2. SEM ACHADO — mesma fonte, com diferenças explícitas de alcance

Ambos partem de `universo_da_cascata(..., incluir_ancoradas=True)` e chamam `plano_das_perguntas_desligamento`. Para estrangeiras, o plano toma o destino de `decidir(..., 'ENCERRAR')` e usa `_vivas_ancoradas(novo)`. O gate chega à mesma `_vivas_entre`, que confere âncora, competência aberta e C6 no pós-estado. A consulta mais ampla `ancoradas()` serve à descoberta dos donos para a trava. A seleção estrangeira independente do c14 saiu. `app/chamados/management/commands/reparar_passivo_desligamento.py:59`, `app/colaboradores/services/desligamento.py:178`, `app/colaboradores/services/desligamento.py:229`, `app/colaboradores/services/desligamento.py:271`, `app/colaboradores/services/desligamento.py:305`, `app/chamados/models.py:372`, `app/chamados/models.py:404`, `app/chamados/models.py:429`, `app/chamados/models.py:465`.

Os resultados completos têm diferenças. O dry exclui fios protegidos pelo I5f e inclui as perguntas das disputas próprias abertas no plano. O executor relê sob trava, trata os residuais e delega o fechamento das próprias abertas a `DisputaSupervisao.fechar`, que chama o mesmo seletor residual com `incluir_aberta=True, ignorar_tranca=False`. O RED da estrangeira sem dia confirma chamado `31` listado, disputa `9` e pergunta `7` ausentes. `app/chamados/management/commands/reparar_passivo_desligamento.py:42`, `app/chamados/management/commands/reparar_passivo_desligamento.py:59`, `app/colaboradores/services/desligamento.py:257`, `app/colaboradores/services/desligamento.py:291`, `app/colaboradores/services/desligamento.py:331`, `app/chamados/models.py:2237`, `app/chamados/tests/test_desligado_c10_sem_banco.py:513`.

### 3. FILA — corrida 27 fora da efetivação

Na efetivação, a primeira trava pega o desligado e os donos das disputas candidatas, **inclusive os de âncoras validadas**, por PK crescente. A devolução em lote toma a trava do dono da pergunta antes de registrar o ato e limpar a validação. Isso serializa a devolução desse dono com a leitura do gate da cascata. A releitura recusa e faz rollback se encontrar um dono ausente da primeira trava. O segundo lote pega disputas, chamados e perguntas nessa ordem. `app/colaboradores/services/desligamento.py:90`, `app/colaboradores/services/desligamento.py:102`, `app/colaboradores/services/desligamento.py:178`, `app/colaboradores/services/desligamento.py:229`, `app/colaboradores/services/desligamento.py:257`, `app/chamados/models.py:3122`, `app/chamados/services/disputa_emissao.py:1696`, `app/chamados/services/disputa_emissao.py:1718`, `app/chamados/services/disputa_emissao.py:1737`.

A trava cobre as linhas enumeradas. `encerrar()` avulso, `cancelar()`, `reconciliar()`, `encerrar_por_competencia_trancada()` e a transição humana continuam tomando a trava do **dono do chamado**, sem a coleta dos donos estrangeiros da cascata. O gate de sistema entrega ao escritor a lista já lida, que pode ter excluído a pergunta então validada. Esse é o resíduo estrutural da c14. Os dois REDs simulam a corrida e falham quando o mutante exclui validadas da trava. Serialização em PostgreSQL e estoque de âncoras estrangeiras **[nao verificado]**. `app/chamados/models.py:148`, `app/chamados/models.py:262`, `app/chamados/models.py:398`, `app/chamados/models.py:436`, `app/chamados/models.py:698`, `app/chamados/models.py:798`, `app/chamados/models.py:876`, `app/chamados/models.py:1893`, `app/chamados/tests/test_desligado_c10_sem_banco.py:406`, `app/chamados/tests/test_desligado_c10_sem_banco.py:429`, `c14/opus5d/r.md:4`.

### 4. SEM ACHADO — B5 morde a chave publicada nos dois kernels [nao verificado]

O teste chama cada kernel com a porta aceitando e recusando a disputa, renderiza a resposta e afirma `em_disputa` e `motivos_disputa` no JSON. Executei os dois corpos e o teste em memória com renderizador substituto. Cada mutante que altera somente a publicação para `False` falhou no aceite do próprio kernel, em `False is not True`. Execução com DRF real **[nao verificado]**. `app/api/views.py:768`, `app/api/views.py:820`, `app/api/views_core.py:762`, `app/api/views_core.py:814`, `app/chamados/tests/test_desligado_c6_portas.py:252`, `app/chamados/tests/test_desligado_c6_portas.py:288`, `app/chamados/tests/desligado_porta_do_chamado_mutantes.py:145`.

### 5. SEM ACHADO — escritores e leitores

| Campo | Quem escreve | Quem lê |
|---|---|---|
| `Colaborador.pk`, `situacao` | Cadastro insere. Efetivação grava `desligado`. Reativação grava `ativo`. `app/colaboradores/services/colaborador.py:204`, `app/colaboradores/services/desligamento.py:155`, `app/colaboradores/services/desligamento.py:353` | Comando seleciona e publica PK. `esta_desligado` lê situação. A trava lê ambos. `app/chamados/management/commands/reparar_passivo_desligamento.py:84`, `app/chamados/management/commands/reparar_passivo_desligamento.py:103`, `app/colaboradores/services/desligamento.py:30`, `app/chamados/models.py:3131` |
| `ChamadoColaborador.pk`, `colaborador_id`, `status_local`, `via_encerramento` | `abrir` insere. `_gravar_estado` persiste estado e via. `app/chamados/models.py:1232`, `app/chamados/models.py:274`, `app/chamados/models.py:291`, `app/chamados/models.py:348` | Comando e I5f filtram dono, estado e PK. Universo exclui a via de competência trancada. Plano entrega o estado ao catálogo e ao gate. `app/chamados/management/commands/reparar_passivo_desligamento.py:24`, `app/chamados/management/commands/reparar_passivo_desligamento.py:84`, `app/colaboradores/services/desligamento.py:240`, `app/colaboradores/services/desligamento.py:313`, `app/chamados/models.py:472` |
| `ChamadoColaborador.resolvido_em`, `atualizado_em`, `urgencia`, `urgencia_original` | `_gravar_estado` carimba ou limpa e chama o rebaixamento. `atualizado_em` tem `auto_now`. `app/chamados/models.py:80`, `app/chamados/models.py:274`, `app/chamados/models.py:288`, `app/chamados/models.py:516` | A transição preserva o instante e restaura a urgência quando cabe. A porta recarrega os campos. A foto removida também os lia. `app/chamados/models.py:288`, `app/chamados/models.py:816`, `delta_c14_c16.patch:1` |
| `DisputaSupervisao.pk`, `colaborador_id`, `chamado_id`, `fechada_em`, `fechada_por_id`, `resolucao`, `motivo_fechamento`, `reaberturas_admin` | Emissão insere com dono e pai. `fechar` grava o fechamento. Reaberturas limpam o fechamento. `reabrir_admin` incrementa o contador. `app/chamados/services/disputa_emissao.py:603`, `app/chamados/models.py:2342`, `app/chamados/models.py:2562`, `app/chamados/models.py:2586` | I5f lê PK e pai. Candidatas, trava e plano leem dono, pai e fechamento. A guarda de idempotência lê autor, resolução e motivo. `reabrir_admin` lê o contador. `app/chamados/management/commands/reparar_passivo_desligamento.py:45`, `app/colaboradores/services/desligamento.py:220`, `app/colaboradores/services/desligamento.py:310`, `app/chamados/models.py:2210`, `app/chamados/models.py:3141`, `app/chamados/models.py:2553` |
| `PerguntaDisputa.pk`, `disputa_id`, `chamado_destino_id`, `data_evento`, `celula_id` | `_nascer` insere com disputa, destino e célula. `reapontar_resolvedora` muda o destino. `gravar_dia_do_fato` atribui a data. A costura pode atualizar a célula. `app/chamados/models.py:3486`, `app/chamados/services/fio.py:950`, `app/chamados/services/fio.py:1085`, `app/chamados/services/fio.py:1198` | I5f, seleção de candidatas, trava e gate leem essas chaves. A competência usa `data_evento`. C6 e o outbox leem a célula. `app/chamados/management/commands/reparar_passivo_desligamento.py:45`, `app/colaboradores/services/desligamento.py:220`, `app/colaboradores/services/desligamento.py:257`, `app/chamados/models.py:416`, `app/chamados/models.py:3786`, `app/chamados/juizes.py:1523` |
| `PerguntaDisputa.respondida_em`, `resposta_colab`, `validada_em`, `validada_por_id` | Resposta grava o par e pode limpar validação. A porta de validação carimba. Devolução e reabertura limpam pela porta e registram os atos. `app/chamados/services/disputa_emissao.py:1550`, `app/chamados/services/validacao.py:164`, `app/chamados/services/validacao.py:307`, `app/chamados/services/disputa_emissao.py:1684` | `DecisaoPergunta.leitura/composta` fornece os instantes e o texto para os leitores. C6, C21, `respostas_sem_veredito` e a face SQL consomem a leitura correspondente. `app/chamados/models.py:2155`, `app/chamados/models.py:3916`, `app/chamados/models.py:4739`, `app/chamados/models.py:4851`, `app/chamados/juizes.py:1506`, `app/chamados/juizes.py:1651` |
| `PerguntaDisputa.materializada_em`, `materializada_por_id`, `via_resolucao`, `recusa_do_carimbo` | `fechar_por_desligamento` chama `carimbar`, que monta e grava o carimbo. `descarimbar_em_lote` limpa o trio. `carimbar` atribui a recusa em memória. `app/chamados/models.py:3527`, `app/chamados/models.py:3594`, `app/chamados/models.py:3672`, `app/chamados/models.py:3698`, `app/chamados/models.py:3850` | Cascata lê a via para auditar, o instante para `SILENCIO` e a recusa para retornar o erro. A leitura composta e C6 consomem o carimbo. A própria porta lê o autor na foto anterior. `app/colaboradores/services/desligamento.py:274`, `app/chamados/models.py:3638`, `app/chamados/models.py:4857`, `app/chamados/juizes.py:1509` |
| `PerguntaDisputa.veredito_lavrado`, `julgado_em`, `janela_expira_em` | `lavrar` grava. A transição de chamado pode acioná-la pela relavra S2. `app/chamados/veredito_lavrado.py:275`, `app/chamados/models.py:355` | O leitor de validade da lavra lê os três. A foto removida também os lia. `app/chamados/veredito_lavrado.py:224`, `delta_c14_c16.patch:1` |
| `DecisaoPergunta.pk`, `pergunta_id`, `ato`, `ato_em`, `ato_por`, `ato_texto`, `ato_motivo`, `resposta_mantem_validacao` | As portas fornecem o ato. Cascata e fechamento de disputa montam `SILENCIO`. `registrar` persiste. `app/colaboradores/services/desligamento.py:280`, `app/chamados/models.py:2321`, `app/chamados/models.py:5018` | Leitura sequencial e face SQL leem vínculo, desempate, ato, instante, texto e efeito sobre a validação. O `ultima_decisao_id` removido da foto era `Max(decisoes__pk)`. `app/chamados/models.py:3916`, `app/chamados/models.py:4725`, `app/chamados/models.py:4752`, `delta_c14_c16.patch:1` |
| `LogAuditoria.pk`, `acao`, `modelo`, `objeto_id`, `usuario_id`, `criado_em`, `valor_antes`, `valor_depois` | `_gravar_estado` fornece `status_local` e `motivo_reabertura`. A efetivação fornece `executado_em`. `evento` assina `autor_reabertura_id` e insere a linha. `criado_em` é automático em `core/models.py:307`. `app/chamados/models.py:340`, `app/colaboradores/services/desligamento.py:192`, `app/core/auditoria.py:22`, `app/core/observ.py:111`, `app/core/observ.py:146`, `app/core/models.py:307` | `_i5f` lê a efetivação e compara `criado_em`. `trilha_reabertura` lê a última entrada em VIVOS e sua assinatura. O vigia usa esses mesmos leitores. `app/chamados/management/commands/reparar_passivo_desligamento.py:24`, `app/chamados/services/trilha_reabertura.py:5`, `app/chamados/services/trilha_reabertura.py:14`, `app/chamados/management/commands/auditar_invariantes_chamados.py:671` |
| JSON `em_disputa`, `motivos_disputa` e saída do dry | Os kernels publicam o retorno da porta e os motivos. O comando publica PKs, motivo I5f e total. `app/api/views.py:820`, `app/api/views_core.py:814`, `app/chamados/management/commands/reparar_passivo_desligamento.py:90`, `app/chamados/management/commands/reparar_passivo_desligamento.py:95` | B5 lê o JSON renderizado. Os REDs do dry leem `stdout`. Consumidor externo do JSON **[nao verificado]**. `app/chamados/tests/test_desligado_c6_portas.py:292`, `app/chamados/tests/test_desligado_c10_sem_banco.py:499`, `app/chamados/tests/test_desligado_porta_do_chamado.py:705` |

### 6. FILA — ordem e escopo herdados

- **Juiz, escritor e derivação: SEM ACHADO no delta.** O plano usa o catálogo, o gate, C6 e C21. O carimbo, o fechamento da disputa, o estado do chamado e a nota continuam entrando pelas portas existentes. `app/core/juizes.py:293`, `app/core/juizes.py:298`, `app/core/juizes.py:313`, `app/colaboradores/services/desligamento.py:274`, `app/colaboradores/services/desligamento.py:291`, `app/colaboradores/services/desligamento.py:305`, `app/chamados/models.py:2238`.
- **Relógio e RED: SEM ACHADO novo.** O delta usa o instante existente do carimbo para `SILENCIO`. O relógio interno da janela do C6 é herdado. Os mutantes do dry, recusa dos modos, corrida 27, B5 e destino literal morreram nas asserções correspondentes. `app/colaboradores/services/desligamento.py:280`, `app/chamados/juizes.py:633`, `app/chamados/models.py:3636`, `app/chamados/tests/desligado_porta_do_chamado_mutantes.py:132`.
- **Ordem e significado: FILA.** A lacuna dos demais fechadores é a do item 3. O conjunto herdado `_COLAB_EM_CASCATA` inclui donos estrangeiros, agora também descobertos por âncoras validadas. Ele é lido para calar receivers de disputa, chamado e pergunta e para preservar a lavra trancada. Neste fluxo, o plano só fecha disputa própria, o universo de chamados é do desligado e uma pergunta estrangeira só recebe carimbo se entrar pelo gate. O alcance extra do contexto merece a fila já apontada. `app/colaboradores/services/desligamento.py:229`, `app/colaboradores/services/desligamento.py:240`, `app/colaboradores/services/desligamento.py:265`, `app/colaboradores/services/desligamento.py:310`, `app/chamados/signals.py:32`, `app/chamados/signals.py:111`, `app/chamados/signals.py:244`, `app/chamados/signals.py:275`, `app/chamados/veredito_lavrado.py:261`.

### 7. SEM ACHADO — `except` e testes [nao verificado]

Zero `except` acrescentados ou removidos no delta total. A comparação c14 → c16 mostra a retirada do teste da foto de reversão junto com a funcionalidade. O teste I5f via `call_command` continua presente. O novo teste da recusa exige mensagem, zero consultas e opções ocultas. Os **23 testes sem banco** de C10, C12 e âncoras passaram na cópia. I5f com banco e suíte integral **[nao verificado]**. `delta_c14_c16.patch:1`, `app/chamados/tests/test_desligado_porta_do_chamado.py:689`, `app/chamados/tests/test_desligado_c10_sem_banco.py:520`, `app/chamados/tests/test_desligado_c6_c12.py:26`, `app/chamados/tests/test_desligado_porta_do_chamado_mutantes.py:10`.

## 29/11 10:07 · sessao d6edf17cb1d5 · PAR-PELO-TURNO · construtor · origem=Code

Corrigi o **C9 × L-084** sobre `aebeee441`. O pareador julga as pontas do dia depois dos fechos O68b e O95. Se a L-084 descrever o dia como fora do cadastro, o C9 é retirado e os pares continuam fechados. A correção reutiliza o limiar do motor e a saída posicional. `app/ponto/turnos.py:172–210,1551–1556` · `app/ponto/motor_calculo_v2.py:2046–2060`

**Arquivos tocados** · [turnos.py:172](/home/ronald/wt-codex-par-pelo-turno-111717/app/ponto/turnos.py:172), [test_par_pelo_turno_c1v17.py:59](/home/ronald/wt-codex-par-pelo-turno-111717/app/ponto/tests/test_par_pelo_turno_c1v17.py:59) e [test_medida_turno_do_par.py:108](/home/ronald/wt-codex-par-pelo-turno-111717/app/core/tests/test_medida_turno_do_par.py:108). O diff tem **0 `except` novos**. A cópia segue sobre `aebeee441`, sem merge e sem operação de escrita no banco.

### RED → mutante

| Caso | Resultado no `aebeee441` | Mutante |
|---|---|---|
| **C9 com vários pares** | Com desvio de 3 h exatas na primeira ponta do dia, o par longo fecha com C9. Com 3 h + 1 s e a outra ponta também distante, a base ainda publica C9. A correção passou. `app/ponto/tests/test_par_pelo_turno_c1v17.py:93–115` | Trocar `return _aplicar_l084_do_dia_a_c9(turnos)` por `return turnos`. Rodei em memória e o C9 indevido voltou. `app/ponto/turnos.py:1556` |
| **4b, dois donos na folha** | A carga real da folha deu **16 h em 20/10 e 0 h em 21/10**. O teste exige **8 h em cada dono**. O controle de pausa declarada manteve **8 h no primeiro dono e 0 h no seguinte**. Aguarda `RAMO2-HERANCA-VAO`. `app/ponto/tests/test_par_pelo_turno_c1v17.py:59–91` | Restaurar a herança incondicional do dia anterior para qualquer vão de `0 <= gap <= 6 h`. `app/ponto/motor_calculo_v2.py:2516–2536` |
| **07:00 → 01:00, Gestão de HE** | Com marco de ensaio às 20:00, o par fechou com C9, **1.080 min trabalhados** e **180 min noturnos**. A Gestão recebeu lista vazia e a folha apurou **300 min de HE automática**. O teste exige esses 300 min como pendência. Aguarda `RAMO2-B` para o turno que não cruza no cadastro. `app/ponto/tests/test_par_pelo_turno_c1v17.py:117–149` · `app/docs/PROMPTS.md:3065` | Restaurar o retorno da saída pós-virada com zero minutos para classificação e deixar a cauda entrar no excedente automático. `app/ponto/janela_he.py:188–199` · `app/ponto/motor_calculo_v2.py:2953–2970` |
| **Col129, 15 → 16/11** | Com CCT de ensaio vigente que concede prorrogação, a base apurou **462 min de relógio**, ante **510 min** esperados. O controle sem prorrogação deu **420 min** e a leitura do dia seguinte deu **0 h noturnas**. Aguarda `RAMO2-B` para o turno que cruza. `app/ponto/tests/test_par_pelo_turno_c1v17.py:151–186` | Voltar a recortar a saída de 06:30 no marco de 05:42 antes de calcular o noturno. `app/ponto/motor_calculo_v2.py:1854–1863,2872–2905` |

Os quatro testes novos falharam na base com **6 falhas de asserção e 0 erros**. Com a cura, ficaram **3 testes vermelhos**, com os pré-requisitos nas docstrings. A execução dos mutantes sobre as três curas pendentes está **[nao verificado]**. A certificação cabe ao Code e ao opus verificador. `app/ponto/tests/test_par_pelo_turno_c1v17.py:59–186`

### Quem escreve e quem lê

| Campo | Escritor e leitores |
|---|---|
| `Turno.data_turno`, `entrada`, `saida`, `batidas`, `aberto` e `c9` | `_mk` monta o turno e recebe o C9 de `_c9_do_par`. `_aplicar_l084_do_dia_a_c9` pode limpar só `c9`. `_borda_posicional` lê as marcas e as bordas. `pares_separados_pelo_teto` lê o carimbo, confere os PKs e entrega `hi`, `hf`, `vao_min` e `teto_min` a `teto_na_lista.medir`. Cadastro × Realidade lê o retrato lavrado. `app/ponto/turnos.py:172–230,329–358,688–755` · `app/ponto/services/teto_na_lista.py:51–67,91–105` · `app/escala/services/cadastro_realidade.py:425–429` |
| `Batida.pk`, `timestamp` e marcos `hi`/`hf` | A inserção pela porta `registrar_batida` grava o instante e recebe a identidade da linha. `_chave_batida` lê o PK e a L-084 lê os instantes. `montar_dna` produz os marcos congelados e `marcos_dna_periodo` os entrega ao pareador. `app/ponto/registro_batida.py:118,171–178` · `app/ponto/turnos.py:167–188,352` · `app/ponto/management/commands/gerar_celulas.py:73,104` · `app/escala/utils.py:84` |
| `dia_da_jornada`, `horas_trabalhadas`, `minutos_trabalhados`, `minutos_extra` e minutos noturnos | O motor escreve os períodos e o mapa de dias. O fechamento compõe o mapa por fatia e escreve `FechamentoMensal.horas_trabalhadas`. DiaPago, espelho e cartão leem os valores pelas portas existentes. `app/ponto/motor_calculo_v2.py:1038,1117–1119,2898–2970` · `app/ponto/services/fechamento.py:315–321,897–898` · `app/ponto/services/dia_pago.py:174–181` · `app/ponto/services/espelho.py:50` · `app/relatorios/cartao_pela_celula.py:111` |
| Pendência de HE e régua noturna | `espelho.montar_dias` publica `he_fora_da_janela`. `he_pendente_lavrado` soma os minutos e grava o retrato que a Gestão lê. O cadastro do sindicato grava vigência e prorrogação. `regua_para` seleciona a aplicação e `get_motor_cct` entrega a cláusula ao motor. `app/ponto/services/espelho.py:789` · `app/ponto/services/he_pendente_lavrado.py:138–159,183–212` · `app/ponto/services/gestao_he.py:428–434` · `app/core/views_config.py:290–323` · `app/core/regua_cct.py:231–275,428–466` |

### Verificação local e pista

- **Sem banco**, com dublês de infraestrutura, passaram **63 testes do recorte**, **27 complementares** e **35 da catraca**. Revalidei 4c em **0,00 h**, dia por PK na borda, segunda virada, corte por instante no PDF, espelho e GET, e crédito noturno único. Os controles de limiar estrito, **26 h**, **26 h + 1 s**, pausa real e jornadas distintas também passaram. `app/ponto/tests/test_par_c1v8_reds.py:117,162,202` · `app/ponto/tests/test_par_pelo_turno_c1v11.py:166,184` · `app/ponto/tests/test_par_pelo_turno_c1v12.py:63` · `app/ponto/tests/test_par_pelo_turno.py:303,313,408,420,435,561` · `app/core/tests/test_medida_turno_do_par.py:506`
- **Ficam para a pista** os três testes de `ParPeloTurnoFinanceiroTest`, incluindo a guarda do TXT e do gravado da 09, e os cinco de `ParPeloTurnoC1v6LeitoresTest`, incluindo 4c e segunda virada no cartão. O gravado real da 09, a CCT efetiva do col129, a matriz dos 29 casos, o diff da competência 11 e a suíte integrada seguem **[nao verificado]**. `app/ponto/tests/test_par_pelo_turno.py:598,637,657,687` · `app/relatorios/tests/test_par_pelo_turno_c1v6_pdf.py:14,51,59,72,100,121`

## 29/11 10:02 · sessao bcce2cb4cf7f · DESLIGADO-PORTA-DO-CHAMADO · construtor · origem=Code

A c16 deixa `reparar_passivo_desligamento` em **só‑dry**. A ajuda exibe `--dry`. `--apply` e `--reverter` são reconhecidos para devolver `CommandError` com a fila `DESLIGADO-PORTA-DE-REVERSAO`, antes da consulta de candidatos. Retirei os caminhos de escrita, as fotos, os dois testes da reversão antiga e seu mutante. A lápide L‑111 ficou junto à recusa. `chamados/management/commands/reparar_passivo_desligamento.py:75`, `chamados/tests/test_desligado_c10_sem_banco.py:520`, `chamados/tests/test_desligado_porta_do_chamado.py:689`, `chamados/tests/desligado_porta_do_chamado_mutantes.py:136`.

O `--dry` continua chamando o plano compartilhado com o executor e usando `_vivas_ancoradas` para as perguntas estrangeiras. A trava por PK do dono estrangeiro na corrida 27, o B5 do JSON publicado nos dois kernels e o RED do destino `fechado` pelo catálogo independem dos modos retirados. `chamados/management/commands/reparar_passivo_desligamento.py:59`, `colaboradores/services/desligamento.py:102`, `colaboradores/services/desligamento.py:229`, `colaboradores/services/desligamento.py:271`, `colaboradores/services/desligamento.py:313`, `chamados/tests/test_desligado_c6_portas.py:252`.

### Campos do comando

A única saída que o comando escreve é `stdout`. Ele publica os PKs, os motivos I5f e o total de elegíveis. Os testes leem essa saída. `chamados/management/commands/reparar_passivo_desligamento.py:90`, `chamados/management/commands/reparar_passivo_desligamento.py:95`, `chamados/tests/test_desligado_c10_sem_banco.py:499`, `chamados/tests/test_desligado_porta_do_chamado.py:705`.

| Campos | Quem escreve | Quem lê no dry |
|---|---|---|
| `Colaborador.pk`, `situacao` | O cadastro insere o colaborador. `executar_desligamento` grava a situação. `colaboradores/services/colaborador.py:206`, `colaboradores/services/desligamento.py:155` | `handle`, `_tratar` e `esta_desligado`. `chamados/management/commands/reparar_passivo_desligamento.py:84`, `chamados/management/commands/reparar_passivo_desligamento.py:92`, `colaboradores/services/desligamento.py:39` |
| `ChamadoColaborador.pk`, `colaborador_id`, `status_local`, `via_encerramento` | `abrir` insere o chamado com dono e estado. `_gravar_estado` grava estado e via. `chamados/models.py:1232`, `chamados/models.py:274`, `chamados/models.py:291` | `handle`, `_i5f`, `universo_da_cascata` e o plano compartilhado. `chamados/management/commands/reparar_passivo_desligamento.py:25`, `chamados/management/commands/reparar_passivo_desligamento.py:85`, `colaboradores/services/desligamento.py:240`, `colaboradores/services/desligamento.py:313` |
| `DisputaSupervisao.pk`, `colaborador_id`, `chamado_id`, `fechada_em` | A emissão insere a disputa com dono e chamado. `fechar` carimba `fechada_em` e as portas de reabertura a limpam. `chamados/services/disputa_emissao.py:603`, `chamados/models.py:2342`, `chamados/models.py:2562`, `chamados/models.py:2586` | `_excluir_fios_i5f`, a seleção de candidatas e o plano compartilhado. `chamados/management/commands/reparar_passivo_desligamento.py:45`, `colaboradores/services/desligamento.py:220`, `colaboradores/services/desligamento.py:318` |
| `PerguntaDisputa.pk`, `disputa_id`, `chamado_destino_id`, `data_evento` | `_nascer` insere a pergunta. `reapontar_resolvedora` atualiza o destino. `gravar_dia_do_fato` atribui o dia. `chamados/models.py:3486`, `chamados/services/fio.py:1085`, `chamados/services/fio.py:950` | `_excluir_fios_i5f`, o plano e `_vivas_ancoradas` leem a âncora e o dia. `chamados/management/commands/reparar_passivo_desligamento.py:45`, `colaboradores/services/desligamento.py:315`, `chamados/models.py:416` |
| `LogAuditoria.pk`, `acao`, `modelo`, `objeto_id`, `criado_em`, `usuario_id`, `valor_antes.status_local`, `valor_depois.{status_local,motivo_reabertura,autor_reabertura_id,executado_em}` | `_gravar_estado` fornece estado e motivo. O desligamento fornece `executado_em`. `evento` assina a reabertura e insere a linha, com `criado_em` automático. `chamados/models.py:340`, `colaboradores/services/desligamento.py:193`, `core/observ.py:111`, `core/observ.py:146`, `core/observ.py:160`, `core/models.py:333` | `_i5f`, `ultimas_reaberturas` e `reabertura_assinada`. `chamados/management/commands/reparar_passivo_desligamento.py:24`, `chamados/services/trilha_reabertura.py:5`, `chamados/services/trilha_reabertura.py:14` |

A seleção delegada lê validação e resposta pela sequência gravada por `DecisaoPergunta.registrar` e pelo texto da projeção gravado na resposta. A leitura composta inclui `materializada_em` e `via_resolucao`, atribuídos pela porta de carimbo. `chamados/models.py:2155`, `chamados/models.py:3916`, `chamados/models.py:4851`, `chamados/models.py:5018`, `chamados/services/disputa_emissao.py:1551`, `chamados/models.py:3594`.

### Testes sem banco e REDs [nao verificado]

Passaram **23 testes** no recorte C10, C12 e âncoras dos mutantes. Também passaram **2 testes B5** com os kernels carregados em memória e renderizador JSON substituto, e **4 testes** do contrato de status com `SimpleTestCase` substituído. O diff passou em `git diff --check` e contém **0 `except` adicionados e 0 removidos** nos quatro arquivos listados abaixo. `chamados/tests/test_desligado_c10_sem_banco.py:153`, `chamados/tests/test_desligado_c6_c12.py:26`, `chamados/tests/test_desligado_porta_do_chamado_mutantes.py:10`, `chamados/tests/test_desligado_c6_portas.py:210`, `chamados/tests/test_contract_status_literal.py:49`.

- **Recusa dos modos antigos.** Na c15, `--apply` entrou na consulta, `--reverter` devolveu a mensagem antiga e a ajuda expôs os modos. O mutante troca a condição da guarda por `if False`. Os dois argumentos então chegam à consulta e o novo teste falha nos dois casos. `chamados/tests/test_desligado_c10_sem_banco.py:520`, `chamados/tests/desligado_porta_do_chamado_mutantes.py:136`.
- **Seleção do dry.** Trocar `_vivas_ancoradas(novo)` por `_ancoradas()` inclui indevidamente a disputa `9` e a pergunta `7` sem dia. `chamados/tests/test_desligado_c10_sem_banco.py:513`, `chamados/tests/desligado_porta_do_chamado_mutantes.py:132`.
- **Corrida 27.** Trocar `ancoradas` por `ancoradas_nao_validadas` na seleção dos donos faz o primeiro RED recusar por fio alterado e o segundo perder a validação depois da leitura do gate. `chamados/tests/test_desligado_c10_sem_banco.py:406`, `chamados/tests/test_desligado_c10_sem_banco.py:429`, `chamados/tests/desligado_porta_do_chamado_mutantes.py:141`.
- **B5.** Publicar `False` em `em_disputa` faz o cenário de aceite falhar no JSON, separadamente em cada kernel. `api/views.py:820`, `api/views_core.py:814`, `chamados/tests/test_desligado_c6_portas.py:292`, `chamados/tests/desligado_porta_do_chamado_mutantes.py:145`.
- **Catálogo.** Fixar `'fechado'` na seleção estrangeira, quando a fixture faz o catálogo devolver `cancelado`, deixa a pergunta sem carimbo e faz o gate recusar o chamado `31`. `chamados/tests/test_desligado_c10_sem_banco.py:384`, `chamados/tests/desligado_porta_do_chamado_mutantes.py:151`.

### Arquivos tocados

- `chamados/management/commands/reparar_passivo_desligamento.py:72`
- `chamados/tests/test_desligado_c10_sem_banco.py:488`
- `chamados/tests/test_desligado_porta_do_chamado.py:689`
- `chamados/tests/desligado_porta_do_chamado_mutantes.py:136`

O cadastro fora de pipeline ainda descreve a conferência da foto em `--reverter`. `config/crons.py:770`. A execução via Django/DRF real, o I5f com banco, a serialização em PostgreSQL, o estoque atual e o requisito de zero chamados vivos em produção ficam **[nao verificado]**. A certificação pelo Code e pelo opus verificador fica **[nao verificado]**.

## 29/11 09:58 · sessao 45dfe1246290 · RAZAO-DA-SOBRA · leitura · origem=Code

# Dossiê — RAZAO-DA-SOBRA, 29/11

**Veredito.** O `main` `6810e7343acd54fb5cde5c57e2c51a9b322b0a7c` ainda grava a sobra como `HH:MM` e contagem. A cópia `raia/razao-da-sobra-094857`, `2ce5e49b5` sobre `59600163c`, acrescenta seis módulos de teste. Os melhores REDs ainda apontam para lacunas do `main`, em especial a ata entregue ao primeiro consumidor, a identidade da ocorrência e a guarda temporal. Outros param na ausência de uma função, cobram uma fronteira de 10 s cuja autoridade ficou [nao verificado], ou exercitam o repasse fora da cerca que a lei escolheu. **Zero perguntas de lei abertas. A obra segue em leitura e aguarda a vez do aval de 09:50.** `app/ponto/services/cartorio.py:749,1470,1906,2104` · `app/docs/RELATO.md:375,14763,14785,15397` · `espurias_na_ordem_2911_0950.txt:1`

Conferi os objetos Git e os diffs em leitura, extraí a busca AST do selo e chamei os dois juízes puros da parcial com a fixture. A execução dos seis módulos contra o `main`, o traceback do erro da VM e o estado de produção fora do dado raspado ficam [nao verificado]. `app/ponto/turnos.py:2653,2683` · cópia `app/ponto/tests/test_razao_sobra_leitores.py:51` · `app/docs/RELATO.md:14785`

## 1. Mapa curto e o que envelheceu desde 26/11

O caminho é **`Batida` apurável → grade e linha dona → ata em memória → veredito e emissão → porta da célula → ata persistida → leitores**. `classificar_orfas` continua definida, com **zero chamador de produção encontrado** na busca do símbolo. A grade e o pareador importam `JANELA_CLUSTER_MIN`. A porta única `sobras_da_ata`, a lavra `razoes_orfas` e o contador `sobras_sem_razao` no `main` são **nao achado**. O supra recebe a ata em memória antes do veredito, e o cartório volta a montar a ata na escrita. Essa é a fronteira que o RED de primeira lavra precisa cobrir. `app/escala/orfa_classe.py:28,53` · `app/escala/utils.py:504` · `app/ponto/turnos.py:1581,2941` · `app/ponto/services/cartorio.py:749,1470,1505,1906` · `app/escala/services/leitor_celula.py:180,420`

**Uso medido pelo material fornecido.** B1 chamou `classificar_orfas` sobre o insumo reconstruído da ata da competência 11. Foram **1.307 ocorrências**, incluindo 15 de empresa de teste: 660 `folga_desmentida`, 540 `geometria`, 105 `indefinida` e 2 `eco_cluster`. A outra leitura da mesma contagem, pelo pareador e pela lista CxR, publicou 456 jornadas adicionais, 453 pausas com origem não medida, 199 de cadastro, 136 abertos, 36 sem batida pelo minuto, 20 saídas sem entrada, 7 ambiguidades e zero residual. A rodada v3 da raia teve **2.231 com razão em 2.233 sobras**, embora o contador de atas incompletas desse zero. Frequência e distribuição no `main` de 29/11 [nao verificado]. `app/docs/RELATO.md:2695,2696` · `DOSSIE.md` anexo §1(c) · `a4a9b6bfe:app/ponto/services/cartorio.py:1038`

| Sítio | Delta `c314c099f` → `6810e7343` e consequência |
|---|---|
| **Grade, leitor, cartório e template** | `utils.py`, `orfa_classe.py`, `leitor_celula.py`, `supra_juiz.py` e o template têm o mesmo conteúdo nos dois commits. O delta do cartório é o comentário sobre C13. Continuam vigentes a direção por ocorrência da parcial, a ata em memória, a deduplicação dos contadores e `protestos` lido da coluna ao final. O dossiê acertou esses pontos do `main` de 26/11. `app/escala/utils.py:1177,1272,1883,2022` · `app/escala/services/leitor_celula.py:420` · `app/ponto/services/cartorio.py:1118,1190,1470,1930` · `app/templates/ponto/espelho.html:242` |
| **Turnos e C13** | Pousou **PAR-RELAMPAGO-A-LISTA-DO-ADMIN** `e216b756a`. `par_completo` passou a exigir `agora`, pode devolver o dia do turno e verifica se os dois PKs estão no mesmo turno encerrado. Há reapresentação em memória de retratada para a revisão histórica do C13. O detector lavra sinal para o admin. Envelheceram a descrição do detector como retratador vigente e a assinatura antiga do carregador. O pouso de **PAR-PELO-TURNO** é outro item. `app/docs/RELATO.md:299,15249` · `app/ponto/turnos.py:1849,1919,2193,2206,2229,3015` · `app/core/juizes.py:245,1232` |
| **Desenho A, C6/C20 e outbox** | PORTA-CONFERE-TRAVA `eb76e7be7` entregou a empresa relida pela porta sob a trava. O C20 lê a instância recebida e usa a estampa como chave de memo. E4C-F5-INSTANTE `eb3611186` levou a projeção de resposta/carimbo ao `DecisaoPergunta.registrar(..., projecao=...)`, que acorda a célula pelo ato. O receiver evita duplicar esse despertar. E4D mudou a rota de reabrir do fio. O censo pré-F5 dos escritores e a prova antiga de ordem/cache precisam ser atualizados. `app/docs/RELATO.md:151,15592,15950` · `app/chamados/juizes.py:1084,1113,1166` · `app/chamados/reconciliador.py:1267` · `app/chamados/models.py:4789,4821` · `app/chamados/signals.py:255` · `app/chamados/services/fio.py:793` |
| **Dinheiro, espelho e PDF** | Pousaram ABONO-X-SAIDA-ANTECIPADA, FERIADO-UM-JUIZ e FERIADO-SEM-LIMITE-DO-SUPRIMIDO. `autoridade_do_periodo` passou a receber competência e a transportar contexto de FT e de dia. O PDF separou o badge de HE 100% feriado. A retenção ganhou um laço compartilhado com o informativo de rescisão. O PDF continua juntando `HH:MM` de toda a janela para decidir se suprime turno aberto. A prova antiga de dinheiro/retenção precisa da base nova. `app/docs/RELATO.md:190,15368,16006` · `app/ponto/motor_calculo_v2.py:453,753,1928` · `app/ponto/services/espelho.py:1009,1200,1232` · `app/relatorios/pdf_espelho.py:472,513,771` · `app/folha/export.py:1300,1368,1422` |
| **Integração da raia antiga** | O `merge-tree` de três árvores em leitura confirmou os **seis conflitos** de 26/11 e hoje apontou **sete**. Aos conflitos em `CORTES.md`, `CORTES.json`, `test_medida_turno_do_par.py`, `utils.py`, `cartorio.py` e `test_e3_nb_impressao_memoria.py` soma-se `turnos.py`. O mesmo exame para `reds1` mostrou só as seis adições. A raia antiga continua referência de desenho: sua lavra serializa hora/razão/falha/marca CxR, e a junção por instante ainda pode perder a identidade. `DOSSIE.md` anexo §2 · `app/docs/CORTES.md:648` · `app/core/tests/test_medida_turno_do_par.py:536` · `app/ponto/tests/test_e3_nb_impressao_memoria.py:168` · `app/ponto/turnos.py:1849,2193` · `a4a9b6bfe:app/escala/orfa_classe.py:59,82` · `a4a9b6bfe:app/ponto/services/cartorio.py:977,1001` · `app/docs/RELATO.md:14763` |

## 2. Censo de escritores e leitores no hash pedido

**Escritores**

| Campo ou saída | Escrita |
|---|---|
| `dia.orfas` e direção por ocorrência | `_match_marcos`, legado, pontas/intervalo sem coluna e conservação S133. A reconciliação retira da lista uma ocorrência que voltou ao marco. Folga lançada e overlays aplicáveis limpam a lista. `app/escala/utils.py:595,628,674,779,818,983,1174,1252,1296,1747,1782,1808,1883,2022` |
| `ata.orfas`, `ata.n_orfas`, lâmpadas e parcial | `ata_do_dia` monta os campos. Cartório usa a montagem no ramo normal, no `nunca_bateu` e no caminho de status. `lavrar_veredito` e `carimbar` persistem pela porta, `salvar_e_emitir` publica o evento e `carimbar_precedencia` atualiza o dict da ata. `app/ponto/services/cartorio.py:749,785,953,1281,1323,1470,1906,1930` · `app/escala/models.py:1832` · `app/ponto/portas/celula.py:994,1069,1101,1128,1218,1242` |
| Projeções e agregados | `grade_da_celula` projeta horas/contagem legada. A grade visual e o espelho projetam `orfas_grade`. O cluster grava uma lista no contexto do chamado. `FuroDiario.orfas` é outro agregado, gravado pela porta a partir do lote de métricas. `app/escala/services/leitor_celula.py:180,420` · `app/escala/utils.py:1099,1131` · `app/ponto/services/espelho.py:703,862` · `app/ponto/services/cluster_espurio.py:211` · `app/escala/services/furos_diarios.py:22,107` · `app/ponto/portas/celula.py:1278,1298` |
| Fio, K6 e relógio do ato | `julgar_colab` instala a ata e o relógio do ato e encadeia E2, fecho, fábrica e releitura. E2 carimba pela porta existente. Fábrica pode descarimbar antes de emitir. `_nascer` resolve a unidade efetiva e chega ao `INSERT`. `executar_sob_cerca` já tem estado de veto e savepoint. `DecisaoPergunta.registrar` grava atos e projeção. `app/ponto/services/cartorio.py:1014,1026,1034,1073,1107,1474` · `app/chamados/reconciliador.py:629` · `app/chamados/services/fabrica_da_celula.py:178,208` · `app/chamados/models.py:3129,3178,3326,4789` · `app/chamados/services/fio.py:1536,1564` |
| Razão e contadores propostos | Escritor de `razoes_orfas` e publicador de `sobras_sem_razao` no `main`: **nao achado**. A raia de referência tem `_lavrar_razoes_sobras`, `medir_razoes_sobras` e `atas_no_horizonte_sem_razao`. O último aceita falha explícita e usa `n_orfas > len(orfas)` na conferência. `app/ponto/services/cartorio.py:749,2022` · `a4a9b6bfe:app/ponto/services/cartorio.py:962,1004,1038` |

**Leitores**

- **Ata e apresentação:** `_orfas_da_ata` → `grade_da_celula` → espelho → template. Calendário usa conjunto por dia. PDF consulta a grade em dois pontos e o cartão por célula também tem leitura direta. `app/escala/services/leitor_celula.py:180,420` · `app/ponto/services/espelho.py:703,862` · `app/templates/ponto/espelho.html:151,242` · `app/colaboradores/services/calendario.py:409` · `app/relatorios/pdf_espelho.py:174,477,552,607` · `app/relatorios/cartao_pela_celula.py:292`
- **Julgamento, chamado e parcial:** `classificar_dia` lê presença e sobra. `_celula_furada` consulta a ata. Declaração lê a grade via `_marcos_faltantes`. Materialização junta horas de marco e de sobra. Cluster lê lista e lâmpadas. `batidas_reais_do_dia` lê hora e direção para a parcial. `app/ponto/supra_juiz.py:392,527` · `app/chamados/juizes.py:559` · `app/chamados/services/declaracao_texto.py:87` · `app/chamados/services/materializacao.py:464` · `app/ponto/services/cluster_espurio.py:29` · `app/ponto/turnos.py:2714,2745`
- **Efeito em folha:** projeção da ata → `grade_do_fechamento`; `classificar_causa` usa sobra em trabalho e em folga; supra → protesto lavrado → retenção. Esses são os três caminhos com efeito registrados no censo histórico. `por_dia_da_grade` é o ponto de comparação do controle de dinheiro em `reds1`. `app/folha/export.py:329,1422,1444` · `app/folha/causas.py:43,100` · `app/ponto/services/dia_pago.py:399` · `app/docs/RELATO.md:2761` · cópia `app/ponto/tests/test_razao_sobra_leitores.py:174`
- **Geometria e vigias:** `periodos_do_dia`, status, bordas do realizado, simulador, propositor e comando de reorganização. `furos_diarios`, esmeril, tripwire, detector de relâmpago e vigia pareador/célula leem presença, hora ou agregado. Snapshot nominal em `bin` lê ata fora do runtime. `app/ponto/juiz_batida.py:165` · `app/ponto/status_dia.py:188` · `app/ponto/services/bordas_realizado.py:49` · `app/ponto/services/simular_dia.py:12` · `app/ponto/propositor.py:39` · `app/ponto/management/commands/propor_reorganizacao.py:104` · `app/escala/services/furos_diarios.py:22,136,184` · `app/ponto/services/esmeril_espelho.py:130` · `app/ponto/management/commands/tripwire_celulas.py:264` · `app/ponto/management/commands/detectar_par_relampago.py:93` · `app/ponto/services/vigia_pareador_celula.py:74` · `bin/snapshot_o118_col221.py:32`
- **Autoridades do desenho A:** K6 é `competencia_entregue`, com adaptação de empresa/dia em `competencia_do_dia_entregue`. C6 é `pergunta_viva`, lida pelo gate e pelo tripwire de mudança de estado. Fábrica e repasse leem a ata ou a unidade que vão escrever. O relógio do ato já fica acessível no cartório. O recenso integral pós-F5 dos 64 sítios, por escritor e entrada, **nao achado**. `app/folha/export.py:661` · `app/chamados/services/vigia_fio.py:833` · `app/chamados/juizes.py:914` · `app/chamados/models.py:213,368,429` · `app/chamados/services/fabrica_da_celula.py:92,178` · `app/chamados/services/disputa_emissao.py:1041` · `app/ponto/services/cartorio.py:67,101` · `app/docs/BACKLOG.md:1485`

**Tamanho da busca.** A AST de `reds1` encontrou **21 expressões em 14 dos 16 arquivos listados**. Aplicada aos demais Python sob `app/`, fora de testes e migrations, encontrou **30 expressões em 12 arquivos**, entre elas produtores, leituras internas e homônimos. Por exemplo, o calendário é leitor real fora da lista, e `gerar_diagrama.py` usa a mesma chave para outro assunto. Os **49 acessos / 29 funções / 24 arquivos** são do censo histórico com outro filtro. Acessos dinâmicos e exaustividade semântica [nao verificado]. Cópia `app/ponto/tests/test_razao_sobra_leitores.py:30,51,74` · `app/colaboradores/services/calendario.py:409` · `app/core/management/commands/gerar_diagrama.py:783,854` · `app/docs/RELATO.md:2761`

## 3. Leis herdadas

- **Fonte, porta e corte.** L-001, L-002, L-007, L-011, L-061 e L-111. O aval 1910 manda sair da fonte com instante e razão. O 1010 fixa dia sem trabalho → rajada → papel do pareador, com CxR lido. A resposta 2320 manda ler a geometria existente, mantém o residual `FORA_DA_ESCALA_SEM_ENQUADRAMENTO` e veda distância nova. No marco, incorporar ou retirar `classificar_orfas` e registrar o juiz. `app/docs/LEIS.md:59,60,65,69,95,137` · `app/docs/BACKLOG.md:2130,2314` · `app/docs/RELATO.md:2754` · `app/docs/PROMPTS.md:2579,2592,2616`
- **Geometria e parcial.** L-025, L-032, L-073, L-084, L-085, L-087 e L-115 protegem universo, pausa, relógio, cadastro e dia do turno. `PARCIAL-BORDA-V2-2511` mantém o marco previsto inclusivo e julga a batida efetiva pela direção no minuto da borda. L-125 mantém a vida do chamado de cluster pelo lastro. `app/docs/LEIS.md:76,80,100,116,117,119,146,153` · `app/docs/CORTES.md:648`
- **Foto, projeção e dinheiro.** L-037/L-038 ligam cartão e espelho. L-090 recorta pela competência da empresa. L-095/L-097 guardam a lavra de dinheiro e a decisão de HE, com a emenda RAMO2(b) na saída. L-124 mantém a foto anterior até fato novo e reserva um backfill. K6 do ato cercado usa TXT vigente. O recálculo geral segue a L-113 e a guarda declarada, que no código contém a comp. 09/2026. `app/docs/LEIS.md:85,86,113,115,123,125,145,155` · `app/folha/export.py:661` · `app/ponto/services/fechamento.py:37` · `app/docs/BACKLOG.md:1485`
- **Prova.** L-003, L-099, L-110 e L-114 pedem função real, caso pela regra, identidade entre leitores, soma e idempotência. L-126 emendada e o rito RED-CERTO exigem motivo da falha, mutante correspondente e verificação final. `app/docs/LEIS.md:61,122,136,147,154` · `CLAUDE.md:386` · `bin/codex_pergunta.sh:651`

## 4. Contrato de entrada

- **Fonte e unidade.** Uma ocorrência de batida apurável que sobrou na grade final, com PK, instante completo, direção e linha dona. `HH:MM` é a projeção visual. Casamento e ponta sem coluna herdam a linha produtora. A sobra residual da conservação entra pela data civil. A relação com o turno vem do pareador. A retirada de uma ponta tem de identificar a mesma ocorrência que voltou ao marco. `app/escala/utils.py:595,1177,1747,1782,1861,1883,2022` · `app/ponto/turnos.py:1849` · `app/docs/BACKLOG.md:2130`
- **Universo e exclusões.** Colaborador × linha julgada, com as ocorrências finais em sua multiplicidade. O cartório carrega batidas com margem em torno das células e passa a janela à grade. Retratada fica fora da apuração, pendente de DP entra. A grade deduplica marcações do mesmo tipo com diferença estritamente menor que dez minutos. Marcos ocupados, pontas reconciliadas e ocorrências limpas por overlay saem do universo final. A marcação crua mantém o recorte de exibição da L-025. `app/ponto/services/cartorio.py:1187,1196` · `app/ponto/turnos.py:2941` · `app/escala/utils.py:1252,1296,1371,2022,2377` · `app/docs/LEIS.md:76`
- **Escala e competência.** A geradora da célula vence na escolha do vínculo. Sem geradora, vale a vigência. Marcos vêm do DNA da linha. `dia_sem_trabalho` lê a célula e a ata do ato, com a exceção da parcial. O juízo de borda da parcial tem precisão em minuto e recebe direção. O instante completo continua necessário para identificar a sobra. CxR vem da lavra da competência da empresa, com desconhecido distinto de falso. `app/escala/alimentacao.py:228` · `app/escala/models.py:1069` · `app/chamados/juizes.py:478,490` · `app/ponto/turnos.py:2683` · `app/ponto/janelas.py:60` · `app/ponto/services/cxr_na_lista.py:165`

## 5. Matriz de transições e mordida dos `reds1`

**Placar registrado em 27/11:** 52 testes, 30 falhas, 1 erro e 5 pulos na VM. As falhas incluem subtestes. A avaliação abaixo é estática no `main` atual. O teste que deu `ERROR`, a sua causa e a lista de falhas no hash de hoje ficam [nao verificado]. O harness pula mutantes cuja âncora depende da cura. `app/docs/RELATO.md:14783,14785` · cópia `app/chamados/tests/test_razao_sobra_mutantes.py:28,73`

| RED e entrada | Resultado pela regra e avaliação |
|---|---|
| **R1 — opostas e pausa.** 5x2, 08–17, E 08:00 e S +8/+10/+11 s. Controle 08E, 12:30S, 12:30:08E, 17S com pausa 12–13. | A opção 1A admite `BATIDA_REPETIDA` por proximidade e conserva a pausa reconhecida. O controle cobra **480 min trabalhados e 60 de pausa**. Os três REDs de razão param no `callable` antes de produzir a grade e só consultam o PK da S. A transição **10→11 s** é expectativa do teste. O limite de geometria encontrado é **60 s**, e a janela de cluster encontrada é **15 min**. Autoridade específica para usar 10 s como corte da razão [nao verificado]. Cópia `app/escala/tests/test_razao_sobra_fonte.py:55,75,90,107,116` · `app/docs/RELATO.md:375` · `app/escala/orfa_classe.py:28` · `app/ponto/turnos.py:117` · `app/ponto/management/commands/detectar_par_relampago.py:11,13` |
| **R2 — foto anterior.** 5x2, 03/08, ata `12:00, 12:00`, sem identificação recuperável na fixture. | Duas ocorrências preservadas, duas razões desconhecidas e ambiguidade de diagnóstico no minuto. Os dois REDs novos param na ausência das interfaces. O controle já cobra a foto intacta. Falta controle de duas ocorrências com o mesmo minuto **e identidades recuperáveis**, para separar coincidência visual de ambiguidade histórica. Cópia `app/escala/tests/test_razao_sobra_fonte.py:35,132,140,153` · `app/docs/RELATO.md:375` · `app/docs/LEIS.md:145` |
| **V1 — identidade e meia-noite.** 5x2, 08–17, dois PKs em D 23:59:42, outro em D 23:59:59 e um em D+1 00:00:20. | Para as ocorrências que sobrarem, cobrar PK, instante, linha e razão individual. O RED hoje aponta para a falta de payload. Ele assume quatro sobras sem primeiro provar o conjunto legado na fixture. Para o caso noturno distinto, 21–06 e só S D+1 09:00:10, cobrar a razão `SAIDA_SEM_ENTRADA` quando o pareador der esse papel e conservar a linha da sobra residual. A prova ponta a ponta dessa combinação em `reds1` é **nao achado**. Cópia `app/escala/tests/test_razao_sobra_fonte.py:166` · `app/escala/utils.py:1371,1883` · `app/ponto/turnos.py:1495` · `DOSSIE.md` anexo §6 |
| **V1 — papéis, folga e CxR.** Folga de ciclo com E 14:03:21/S 15:03:39. Trabalho 09–17 com uma E avulsa ou uma S avulsa. Trabalho 08–17 com dois pares fora dos marcos, 03–04 e 21–22, em dia da lista CxR. | Folga → `TRABALHO_EM_DIA_SEM_TRABALHO`. E aberta → `TURNO_ABERTO`. S sem entrada → `SAIDA_SEM_ENTRADA`. Par fechado → papel de período adicional e testemunha CxR lida. A fixture CxR de `reds1` exige **rótulos diferentes para cada par** apesar de plantar uma marca **do dia**. A autoridade que discrimina qual dos pares recebe `PERIODO_FORA_ESCALA_CADASTRO` [nao verificado]. Cobrar o papel de cada par e a marca, além do residual explícito quando couber. Cópia `app/escala/tests/test_razao_sobra_fonte.py:186` · `a4a9b6bfe:app/escala/orfa_classe.py:66,73,82` · `app/docs/RELATO.md:2754` · `app/docs/LEIS.md:116` |
| **V2 — primeira ata, contadores e retirada.** 5x2 com 08E, 17S e 22:51:23S. Variante 08E, 18:59:45S e 18:59:59E. | O primeiro supra recebe a ocorrência completa. A porta persiste a mesma razão. Com a mesma janela e relógio, duas relavras mantêm ata, impressão e protestos. A soma por razão é `n_orfas`. A retirada da S conserva a E do mesmo minuto. A primeira ata é RED pelo motivo certo em leitura. O RED de retirada tem uma guarda de fixture na lâmpada, que precisa passar antes da asserção de identidade. A ausência dos contadores morde publicação, e

[truncado em 20000 de 32999 caracteres]

## 29/11 09:57 · sessao 331c99c08fb5 · MOTOR-LE-O-TURNO · leitura · origem=Code

# DOSSIE — MOTOR-LE-O-TURNO

**A obra cabe no Codex construtor e deve abrir depois de PAR-PELO-TURNO e DIA-DA-BATIDA-JUIZ-UNICO.** O juiz que o motor precisa consumir já existe. A dependência de código é sobre qual geometria e qual atribuição de dia chegam à base da construção, com sobreposição em `turnos.py` e rebase explícito da F4e sobre PAR. API nova indispensável: não achada. A cópia conserva o marcador 09:05. A ordem usada neste dossiê é a do aval 09:50 fornecido. O marcador movido, o `verordem` verde e a identidade Git de `6810e7343acd54fb5cde5c57e2c51a9b322b0a7c` como HEAD de `main` ficam [nao verificado]. `espurias_na_ordem_2911_0950.txt:1`, `app/docs/BACKLOG.md:8,1938`, `app/docs/RELATO.md:14082`, `app/core/juizes.py:216`, `CLAUDE.md:381–385,456–459`.

## 1. Mapa curto

| Parte | O que a cópia já faz e o que falta |
|---|---|
| **Instrumento** | Pousou em separado. O medidor e a catraca estão na árvore, com publicação no ESTADO. Rodei a função real do instrumento em leitura. Em **785 arquivos**, com **zero ilegíveis**, deu **9 pareadores e 81 derivações de dia**, meta 0/0. A1/A2/B1/B2 = **6/15/78/191**. As três ocorrências nomeadas são as duas entradas do motor e a herança por vão. As diferenças A2−A1 e B2−B1, **9 e 113**, são itens a classificar. A contagem é de código por AST. `app/docs/BACKLOG.md:2361`, `app/core/medida_turno_do_par.py:10–19,32–62,426–454`, `bin/turno_do_par_estado.py:28–43`, `bin/gerar_estado.py:313–318`. |
| **Fatia 1 PAR** | `JUIZ-DO-PAR-DUAS-ENTRADAS` tem pouso registrado em `b3bf529e`, com cura na origem do casamento da ata e resíduo explícito. `MOTOR-PASSA-O-TURNO-A-VOLTA` segue aberto. A volta ainda recebe um par isolado. `TURNO-ABERTO-DIA-CHEIO` do col882 segue aberto. Já há crédito parcial de aberto por pares comprovados, ainda alimentado pelos turnos internos do motor. A migração integral continua pendente, pois o motor monta períodos por uma entrada e busca o dia por outra. `app/docs/CORTES.md:461`, `app/docs/BACKLOG.md:895,933,2170,3055`, `app/ponto/motor_calculo_v2.py:480–558,944–972,2294–2309,2697–2749`. |
| **Fatia 2 DIA** | Já pousaram a âncora da janela e usos da dobra pelo dia do mapa interno no NOTURNO-A, o item 2 de `FERIADO-HE100-NOTURNA` e o desconto P5 da pausa na janela noturna. A cópia ainda tem data civil sem chave, herança de 0–6 h por cima do mapa, dia paralelo no Partido e no DSR, e pontas diferentes na alimentação de `he_noturna`. F7g/F10h, N-PRORROG, B-SPLIT, a unificação de Partido, `DiaPago` e a chave diária de `horas_do_dia` continuam no escopo. A fatia DIA-DO-PAR está registrada, com `_vespera` ainda barrando a véspera aberta e sem bordas. `app/docs/BACKLOG.md:2023,2025,2170,2360`, `app/docs/RELATO.md:5453,12985–12994`, `app/ponto/turnos.py:1295–1302`, `app/ponto/motor_calculo_v2.py:1013–1028,2585–2594,2822–2830,3110–3148`, `app/ponto/services/dia_pago.py:109–132`. |

**Caminho real.** O fechamento carrega batidas e células, recorta por vínculo e chama `calcular_mes`. O motor produz períodos e mapa de dia, o fechamento mescla as fatias, a partição de folga trabalhada pode reatribuir o dia e `DiaPago.lavrar` grava as rubricas. A folha lê o mensal e a lavra. No espelho, o realizado já lê `turnos_do_colab`, e o dia da marcação tem projeção por PK. A migração atravessa a geometria, a atribuição de rubricas e a persistência da chave diária. `app/ponto/services/fechamento.py:176,344–375,737–744,1084–1085,1300–1317`, `app/ponto/calculador/regras.py:398–464`, `app/ponto/services/dia_pago.py:377–395`, `app/folha/porta_export.py:70–121,273`, `app/ponto/services/espelho.py:464–465,625–628`.

**Uso medido no material fornecido.** A sonda C1 chamou as funções reais em sombra e registrou **382 dias com as mesmas pontas e 20 divergentes de 402**. Nos 20, as classes se sobrepõem: virada/outro dia 14, aberto/saída órfã 11, entrada repetida 8, saída após marco 8. O anexo registra ainda **23 pares na 11 e 10 na 10** na divergência de dia da fatia DIA-DO-PAR, e **11 colab-dia com 103–418 min no espelho** apesar dos dois insumos vazios da sonda E6. Causa individual desses 11, volume atual de chamadas e impacto atual por rubrica [nao verificado]. `app/docs/RELATO.md:676,2579,2584`, `app/docs/BACKLOG.md:2025,2360`.

## 2. Censo de escritores e leitores

| Campo ou função | Quem produz ou escreve | Quem lê ou deriva em paralelo |
|---|---|---|
| `Batida.timestamp`, `tipo`, `retratada_em` | Criação e retratação/restauro pela porta `app/ponto/registro_batida.py:118,170–177,287–305`. A cópia de reapresentação histórica é em memória. `app/ponto/turnos.py:1920–1928`. | Universo `batidas_apuraveis`, casca singular, lote, fechamento e E6. A casca singular aplica o filtro diretamente. `app/ponto/turnos.py:1867–1871,2941–2968,3100–3109`, `app/ponto/services/fechamento.py:737–738`, `app/ponto/management/commands/e6_oraculo.py:149–154`. |
| `CelulaDia.dna`, `trabalha`, `escala_geradora`, `ata` e marcos | Geração, edição e regeneração pela porta da célula. Cartório produz a ata e entrega à lavra do veredito. `app/ponto/portas/celula.py:112,579,765,899,1069–1128`, `app/ponto/services/cartorio.py:1470,1908`. | `vinculo_do_dia`, `EC.marcos_do_dia`, DNA do período, papel da ata, grade e montagem do motor. A volta ainda repassa as pontas isoladas ao alinhamento de marcos. `app/escala/alimentacao.py:228`, `app/escala/models.py:1109`, `app/escala/utils.py:84,1625–1627,1952`, `app/ponto/turnos.py:1565,1940–1952`, `app/ponto/motor_calculo_v2.py:499–529,2294–2309`, `app/escala/regua_defesa.py:462–498`. |
| `Turno.data_turno`, pontas, pausas, aberto | `_data_do_turno` e `_mk` produzem `Turno`. O corpo comum de `turnos_do_colab` e `CargaDaJanela.turnos` fornece vínculo, DNA, papel e última batida ao pareador. `app/ponto/turnos.py:43,248–324,1192,1253,1850–1928,1931–2010,3112–3129`. | Realizado, dias encerrados, par completo, espelho, grade, calendário, app, PDF, triagem, chamados, vigias e materialização leem o turno diretamente ou pelo lote. `app/ponto/turnos.py:707–780,2141–2225`, `app/ponto/services/espelho.py:625–628`, `app/escala/utils.py:1625–1627,1952`, `app/colaboradores/services/calendario.py:250`, `app/api/views.py:1447–1452,1497`, `app/relatorios/pdf_espelho.py:451`, `app/ponto/services/triagem_batida.py:553`, `app/chamados/services/disputa_emissao.py:722`, `app/chamados/services/materializacao.py:400,514`, `app/ponto/nucleo.py:40–66`. |
| `DiaDoTurno` da marcação, por PK | `dia_das_batidas` projeta `data_turno` das marcas reclamadas e dia local das restantes. `dia_do_turno_da_batida` é o recorte singular. `app/ponto/turnos.py:2971–3045,3137–3142`. | Espelho, triagem, par relâmpago, fio e migração de `data_evento`. Esse contrato também responde pela marca sem turno. `app/ponto/services/espelho.py:464–465`, `app/ponto/services/triagem_batida.py:728`, `app/ponto/services/par_relampago_na_lista.py:96–101`, `app/chamados/services/fio.py:1811–1827`, `app/chamados/management/commands/migrar_data_evento_dia_do_turno.py:133–160`. |
| `PeriodoCalculo`, `_dia_turno_juiz_calc`, `ResultadoMes.dia_da_jornada` | `turnos_via_autoridade` → adaptador → `_periodos_pelo_marco` gera ou substitui períodos. `_turnos_do_juiz` → `turnos_de_batidas` produz em separado o mapa por instante de E, sem papel da ata nessa entrada. Base, Partido e Comercial atribuem o dia aos períodos. Fechamento mescla por `id(p)` e `particionar_ft` também escreve na chave. `app/ponto/motor_calculo_v2.py:480–558,561–724,944–972,1167–1169,2582–2646,3110–3148,3507–3512`, `app/ponto/adaptador_motor.py:13–45`, `app/ponto/turnos.py:1517–1535`, `app/ponto/services/fechamento.py:361–375`, `app/ponto/calculador/regras.py:427–442`. | Janela HE e dobra, pontualidade, competência, folga, falta, semana/DSR, calculador e borda do feriado do fechamento. Permanecem consumidores de dia civil em pontualidade, reflexo DSR, crédito O85, conferência de export e resumo provisório. `app/ponto/motor_calculo_v2.py:1692–1696,2239,2615–2635,2822–2830,2984,3447,3628–3676`, `app/ponto/services/fechamento.py:155–173,943–947`, `app/ponto/calculador/alimentacao.py:73–108,239,353–387,529`, `app/ponto/calculador/periodo.py:539–592`, `app/folha/porta_export.py:106–108,545`, `app/ponto/services/espelho.py:84,440`. |
| `he_noturna`, FT, `DiaPago` e `FechamentoMensal` | `he_noturna` concentra a conta de split. Motor entrega pontas cruas e os ramos do calculador entregam cruas ou efetivas. Fechamento grava o mensal e chama a mesma lavra para as versões motor e oráculo. `DiaPago` tem portas próprias de retrato e ajuste de furo exportado. `app/ponto/motor_calculo_v2.py:409–450,1101–1116`, `app/ponto/calculador/regras.py:391–395,419,449–464`, `app/ponto/services/fechamento.py:1051,1245,1300–1317,1364–1375`, `app/ponto/services/dia_pago.py:377–395,571–578,704–706`. | `_dia_de` lê a chave e ainda devolve data civil na ausência dela. Alimenta períodos normais, FT, dobra e comparadores. Espelho, calendário, app, PDF, gestão de HE e folha leem a lavra. `app/ponto/services/dia_pago.py:109–132,151,198,250,262,276`, `app/ponto/services/espelho.py:420–422`, `app/colaboradores/services/calendario.py:319,689`, `app/api/views.py:1452`, `app/relatorios/pdf_espelho.py:840,904`, `app/ponto/services/gestao_he.py:256–278`, `app/folha/porta_export.py:108,273,339`. |
| `horas_do_dia` do E6 e dono | O comando ainda chama `minutos_do_oraculo(ts)` sem pares. O caminho por sequência agrupa pelo dia civil do primeiro instante. Os turnos canônicos são carregados em outra consulta, e `dono_da_divergencia` consome a sequência diária. `app/ponto/management/commands/e6_oraculo.py:53–107,149–159,182–195`, `app/ponto/calculador/nucleo.py:42–64,229–246`. | A chave diária é complemento desta obra. No caso col841 ela muda o dono observado. A versão `oraculo` da lavra é outro caminho, abastecido pelo calculador no fechamento. `app/docs/RELATO.md:2579,2584`, `app/docs/BACKLOG.md:2360`, `app/ponto/services/fechamento.py:1364–1375`. |

## 3. Leis herdadas

- **L-085 e L-087.** O dia é o do início do plantão, inclusive para feriado, domingo, semana e DSR. Em apuração, o instante vem da marca e o papel vem da ata contra o DNA. O aval de 24/11 atribui à obra a correção da cauda verdadeira de 07:32. `app/docs/LEIS.md:117,119`, `app/docs/RELATO.md:641`, `app/docs/BACKLOG.md:2360`, `espurias_na_ordem_2911_0950.txt:1`.
- **L-020, L-024, L-025, L-030 e L-073.** Célula/DNA congelados e grade como fonte de previsto. Apuração lê marcas vigentes. Preservar as marcas originais e usar instante ou fato encerrado na borda temporal. R1 V3 manda ler vigentes e a razão da trilha. Retratação por espúria/engano, sozinha, dá zero prova positiva de continuidade. `app/docs/LEIS.md:71,75–78,100`, `app/docs/RELATO.md:318`, `app/docs/BACKLOG.md:2025`, `app/docs/PROMPTS.md:3037–3038`.
- **Pausa, noturno e HE.** Pausa fechada é intrajornada da mesma jornada no F7g. Pausa batida conta como batida. Sem batida de intervalo e com pausa cadastrada, o V2 manda deduzir o cadastrado, intra zero e sem cobrança. L-115 dá papel posicional à última marca após pausa fechada. L-035/036 governam prorrogação e fator pelo cadastro. Pela emenda da L-097, o trecho trabalhado após a saída conta em trabalhado e noturno, com a HE classificada para decisão. A dobra segue o dia do turno e a régua do ciclo. `app/docs/LEIS.md:79–84,115,118,153`, `app/docs/CORTES.md:416`, `app/docs/PROMPTS.md:1937,1943`, `app/docs/BACKLOG.md:2695`, `app/docs/RELATO.md:318`.
- **L-084, L-093 e L-099.** Duas pontas a mais de 3 h dos marcos levam a CADASTRO x REALIDADE, com trabalhado preservado. O teto de pontualidade usa previsto e trabalhado do dia. Divergência sob o mesmo cadastro e marcas é candidata a ESTRUTURA. CADASTRO e BATIDA têm saída pela lista do admin. `app/docs/LEIS.md:111,116,122`, `CLAUDE.md:180–184`, `app/docs/BACKLOG.md:2360`.
- **Lavratura e dinheiro.** L-095, L-110, L-114 e L-121 pedem lavra coerente, bateria pela regra, DIFF de impacto por rubrica/dono e reconstrução pela porta no alcance autorizado. O recorte NOTURNO-A vale da 11 em diante e manda 09/10 para relatório à Pauta DP, sem retificação. O aval 09:50 proíbe tocar o gravado da 09. A guarda genérica atual tem 09/2026, e a retirada da 10 da guarda genérica convive com o recorte específico da obra. `app/docs/LEIS.md:113,125,136,142,145,154–156`, `app/docs/RELATO.md:641`, `app/ponto/services/fechamento.py:37–50`, `espurias_na_ordem_2911_0950.txt:1`.

## 4. Contrato de entrada

| Dimensão | Contrato |
|---|---|
| **Fonte** | Colaborador e empresa, vínculo do dia, `CelulaDia` com marcos congelados e ata, batidas ordenadas e régua do motor para CCT, feriado e janela de HE. O turno entrega identificação das marcas, papéis, pontas, pausas, aberto/fechado e `data_turno`. A entrada para a obra é essa resposta de turno, com a mesma carga na lavra, no motor e no calculador. `app/ponto/turnos.py:43,1850–1928,1931–2010`, `app/escala/alimentacao.py:228`, `app/core/regua_cct.py:1`, `app/docs/BACKLOG.md:2360`. |
| **Unidade e janela** | Instante com fuso e PK da marca, par de instantes com vínculo ao turno, e colab-dia de início como unidade de competência e rubrica. A saída em memória usa minutos, com campos de dinheiro convertidos em horas decimais na lavra. Competência vem do corte da empresa. A casca do juiz carrega de `ini−2d` a `fim+1d` e retorna `data_turno` em `[ini,fim]`. O fechamento tem recorte próprio por fatia, com contexto vizinho. `app/docs/LEIS.md:103,117,123`, `app/ponto/janelas.py:10–65`, `app/ponto/turnos.py:1834–1852,1985–2008,3034–3045`, `app/ponto/services/fechamento.py:257–315,733–738`, `app/ponto/services/dia_pago.py:197–209,276–281,316–323`. |
| **Universo e exclusões** | Apuração exclui retratadas e inclui marca vigente pendente de DP. Reapresentação histórica é consulta explícita em memória. A exibição conserva o registro original. Sem vínculo é classe CADASTRO conforme a lei da casa. Turno aberto ou órfão conserva seu estado, e crédito de trabalho exige par ou efeito declarado pela regra. A seleção mensal inclui desligados cuja demissão alcança o início da janela. `app/ponto/turnos.py:1920–1928,2941–2968`, `app/docs/LEIS.md:76,120,122`, `app/docs/BACKLOG.md:1541`, `app/ponto/motor_calculo_v2.py:2697–2749`, `app/ponto/services/fechamento.py:490–507`. |
| **Escala e medição** | Uma carga por janela/lote e o mesmo corpo de pareamento para singular e lote. Comparar janela inteira, recorte de um dia e fatias de vínculo, incluindo virada e troca de competência. `turno_invariante` já faz a comparação estreita/larga. DIFF 10+11 por rubrica e dono deve usar `recalcular_fechamento_mes(somente_leitura=True)`. Chamadas diretas ou sintéticas do motor sem colaborador têm degradação civil hoje. O contrato delas precisa de controle próprio na bateria. `app/ponto/turnos.py:3062–3129`, `app/ponto/turno_leitura.py:58–102`, `app/ponto/services/diff_frota.py:21,84–89`, `app/ponto/motor_calculo_v2.py:1013–1028`, `app/docs/BACKLOG.md:2360`. |

## 5. Matriz de transições e REDs descritos

Valores brutos abaixo são de geometria. Onde a prova pede uma rubrica, a fixture explicita a condição de cadastro ou da régua que a decide. Casos descritos para a abertura, sem execução de bateria com banco. `app/docs/LEIS.md:136,154`, `CLAUDE.md:456–458`.

| RED | Cadastro e batidas | Valor ou transição pela regra |
|---|---|---|
| **PAR 1 — volta real e caso oposto** | Fixture de ata com marcos 10:00/12:00/13:00/18:20. E07:05:16, S11:00:08, E11:30:46, S14:00:04. Controle com marcos 10:00/13:00/14:00/22:00 e apenas E13:44:02, S14:42:26. | No primeiro, E11:30 ocupa a volta e vale **0 min de atraso de cabeça nessa marca**. No controle, as duas pontas passam de 3 h, ficam **58,4 min brutos**, pontualidade **0**, dono CADASTRO. Mata a chamada que infere volta só pelas duas pontas do período. `app/escala/tests/test_juiz_do_par_ata_casa_pelo_turno.py:101–118,234–238,301–316`, `app/docs/LEIS.md:116,119`. |
| **PAR 2 — col882 aberto** | Fixture sintética em minutos, inspirada no registro local. Previsto 660, E10:50, S10:55, E15:05, S16:05, E22:50. | Dois pares fechados dão **65 min brutos**. A última E fica aberta e acrescenta **0 min**. Mata o fechamento artificial de um dia inteiro. Cadastro efetivo, segundos e líquido de produção [nao verificado]. `app/docs/BACKLOG.md:2170,3055`, `app/docs/RELATO.md:5523`, `app/ponto/calculador/nucleo.py:235–246`. |
| **PAR/DIA 3 — col174 14/11 e a volta verdadeira** | Nominal do anexo. DNA 21:00/02:00/03:00/05:00, E18:31, S04:30, E05:30, S06:33. Controle O93 com cadastro noturno 18:59–07:00 e retorno E02:00, S07:00. Segundo controle com E05:52, S18:00. | Com o cadastro registrado de col174, cobrar **599 min brutos em D e 63 em D+1**, com o mesmo dono de dia no motor e na lavra. No retorno real, os **300 min** ficam no plantão anterior. No turno novo, os **728 min** ficam no próprio dia. As cifras de HE/intra do laudo de col174 são comparação e o líquido pela regra [nao verificado]. `app/docs/BACKLOG.md:2360`, `app/ponto/tests/test_o93_dia_da_jornada.py:43–117`, `app/docs/LEIS.md:117,122,136`. |
| **DIA 4 — cauda 07:32, competência e Partido** | Fixture B-I28 12x36 19–07, E18:51, S07:04, E07:32, S07:43, com cauda da mesma jornada. Variar D no último dia da competência. Controle Partido com duas jornadas declaradas, E20–S23 em D e E03–S07 em D+1. | A cauda de **11 min** tem dono D, passa pela L-097 no dia D e dá **0 HE automática**. A competência seguinte recebe **0 min dessa cauda**. No controle, **180 min em D e 240 em D+1**, ainda que o vão seja 4 h. Mata `.date()` da cauda e a herança por vão quando o juiz separou. `app/ponto/tests/test_o280_bateria_da_lei.py:5120–5128,5237–5255`, `app/ponto/tests/test_dupla_contagem_dia20.py:21–44`, `app/docs/BACKLOG.md:2221,2360`, `app/docs/LEIS.md:115,117`. |
| **DIA 5 — F7g, F10h e controle** | 12x36 19–07, CCT concede prorrogação e hora reduzida. E19:00, S04:30, E05:30, S07:00. Variar feriado com dobra em D, e depois só em D+1. Controle F10i E19:00, S23:30, E05:00, S07:00. | F7g dá **660 trabalhados, 480 noturnos de relógio e 548,57 legais**, todos em D. Com dobra elegível em D, F10h dá **660 HE100 feriado**, **480 HE100 noturna** e **0 intra** com a pausa gozada. A cura da intra entre pares tem obra própria. Se só D+1 é feriado, a virada gera **0 HE100 feriado** para a cauda de D. F10i dá **390 trabalhados, 90 noturnos de relógio e 102,86 legais**, com **0 noturno na cauda**. `app/docs/PROMPTS.md:1937`, `app/ponto/tests/test_o280_bateria_da_lei.py:1625–1694,1696–1716,1883–1936`, `app/docs/LEIS.md:83–84,117`, `app/docs/BACKLOG.md:2034`. |
| **DIA 6 — N-PRORROG e B-SPLIT** | Fixture sintética com jornada E19–S01/E02–S07, pausa 60, e 120 min de HE já classificada no trecho 05–07. Variar CCT com e sem prorrogação. Para split, usar trecho canônico 04:40–05:10 com 30 min de HE100 já classificados e sem prorrogação. | No primeiro, **660 trabalhados**, **480 noturnos de relógio** no cenário com prorrogação e **120 min HE noturna** no trecho 05–07, que passam a **0** no controle sem prorrogação. No split, ambos os leitores devem dar **20 min HE100 noturna** com as mesmas pontas. Mata a prorrogação reiniciada dentro da peça de HE e a escolha de pontas pelo leitor. Col865 12/10 é o aceite nominal com DP. **5.16 × 3.10** são comparadores registrados, gabarito nominal [nao verificado]. `app/docs/LEIS.md:83,136`, `app/docs/PROMPTS.md:1937–1943`, `app/ponto/motor_calculo_v2.py:409–450,1101–1116`, `app/ponto/calculador/regras.py:391–395,449–464`, `app/docs/RELATO.md:6621`. |
| **DIA 7 — véspera, retratação e pausa pré-assinalada** | Col1010 04–05/11 com trilha “Espúria / engano”; col922 28–29/10 com vizinho ímpar. Controle sintético 19–07, pausa cadastrada 60, só E19 e S07 vigentes e sem batida de intervalo. | Col1010 permanece BATIDA, com encaminhamento nominal e sem continuidade automática. Col922 29/10 conserva o dono BATIDA da origem e os **402,1 min** registrados pela regra no anexo. No controle, **660 trabalhados, 0 intra indenizada e 0 cobrança de pausa**, com as marcas 

[truncado em 20000 de 28135 caracteres]

_9146 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
