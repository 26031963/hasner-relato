# CODEX-ESTADO

> Ultima resposta processada: **02/01/2027 12:22** · publicado em **02/01/2027 12:22** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 02/01 12:22 · sessao 39a02fa03a02 · O-PROJECOES · leitura · origem=Code

RESUMO: achado 4 | proximo: construtor do arquivo de teste | onde: app/chamados/services/lista_resolver_lavrada.py:138

**Achados**

1. `--pessoa` reconstrói o alcance individual, mas lê a fila e o retrato de HE da frota inteira. O teste existente confirma essa leitura global. `app/chamados/tests/test_resolver_lavrado.py:810`.
2. Cada uma das três vigias consulta os chamados vivos de hoje e ontem de todas as empresas. `app/ponto/services/vigia_de_hora.py:159`.
3. O teto de 500 impede a relavra de uma pergunta por pessoa numa única rodada dos três tamanhos. `app/chamados/management/commands/lavrar_perguntas_stale.py:63`.
4. As ausências e a vigia precisam de entrada faltante, enquanto o alerta crítico precisa de entrada existente e saída faltante. O plantio precisa de variantes independentes. `app/ponto/management/commands/detectar_ausencias.py:398`, `app/ponto/management/commands/processar_alertas_turno.py:94`.

O aval é compatível com o papel de leitura e o padrão da obra. `.claude/skills/codex-e-agentes/SKILL.md:16`, `CLAUDE.md:325`, `app/docs/PLANO-PADROES.md:11`. Registro dos dois avais de 02/01 no CORTES.md da cópia [nao verificado].

## 1. reconstruir_lista_resolver — 600 s

- **Leitura:** ChamadoColaborador vivo de qualquer idade, DisputaSupervisao, PerguntaDisputa, DecisaoPergunta, Colaborador, Empresa, Posto, Praca. Particiona toda a fila antes do recorte. `app/chamados/services/resolver.py:42`, `:65`, `:151`, `:242`, `app/chamados/services/raiox.py:72`.
- Lê MetricaSnapshot de HE da competência corrente e anterior ainda aberta, DecisaoHE vigente, exportações e competências pagas. `app/ponto/services/gestao_he.py:69`, `:412`, `:502`, `app/ponto/services/he_pendente_lavrado.py:261`, `:330`, `app/folha/services/competencia_paga.py:30`.
- Para os casos selecionados, lê batidas históricas, perguntas, decisões, ausências, células, vínculos, testemunhas do marco e PerguntaNoAparelho. Carga de perguntas por mês do fato, com margem e histórico de turnos. `app/chamados/juizes.py:181`, `:2657`, `:2825`, `app/chamados/services/carga_pergunta_viva.py:67`, `app/chamados/services/resolver_caso.py:521`, `app/chamados/services/pergunta_no_aparelho.py:59`.
- **Grava:** CasoResolverLavrado em lotes de 50 pessoas, exclui excedentes, publica AvisoResolver de controle, confirma avisos pendentes/falhos e purga confirmados há sete dias. `app/chamados/services/lista_resolver_lavrada.py:32`, `:248`, `:273`, `:407`, `:474`.
- **Custo:** proporcional aos casos, perguntas e dias de HE. Ordenações crescem acima de uma passada linear. A seleção de testemunhas em memória pode cruzar perguntas × batidas do lote. Trava e controle têm custo fixo. `app/chamados/services/lista_resolver_lavrada.py:138`, `:205`, `app/chamados/services/carga_pergunta_viva.py:20`, `:185`.
- **Mínimo adicional:** retrato HE já publicado para todos, com dia acima do limite e sem decisão vigente. Perguntas datadas, respostas e testemunhas reais. Plantar fotografia anterior, avisos e divergências para exercitar atualização, exclusão e confirmação. `app/ponto/services/gestao_he.py:412`, `app/chamados/services/lista_resolver_lavrada.py:205`, `:453`.
- Guardas: trava ocupada retorna OCUPADO, transação externa ou competência inválida levanta erro, ausência de retrato elimina HE, fonte vazia elimina lotes, chaves duplicadas impedem publicação. `app/chamados/services/lista_resolver_lavrada.py:46`, `:430`, `:471`, `app/chamados/services/resolver.py:73`.
- **Chamada:** `call_command('reconstruir_lista_resolver','--apply')` e `call_command('reconstruir_lista_resolver','--apply',pessoa=pk)`. Advisory lock por schema, transação própria REPEATABLE READ, stdout JSON e filtro de logging. Envio direto ou processo filho [nao verificado]. `app/config/crons.py:434`, `app/chamados/management/commands/reconstruir_lista_resolver.py:16`, `:53`, `app/chamados/services/lista_resolver_lavrada.py:442`.

**Individual:** `_alcances` fecha transitivamente ChamadoColaborador, PerguntaDisputa e CasoResolverLavrado. Pode incluir outras pessoas vinculadas. A partição de chamados e a leitura de HE continuam globais. O filtro por pessoa vem depois. Medir a mesma pessoa, com o mesmo acervo próprio, nos três tamanhos e registrar esse crescimento no AVISO. `app/chamados/services/lista_resolver_lavrada.py:93`, `:138`, `:448`, `app/chamados/services/resolver.py:42`, `:159`.

## 2. lavrar_perguntas_stale — 300 s

- **Leitura:** perguntas apontadas a chamados vivos, de qualquer idade. Cinco consultas agregam os maiores marcos históricos de Batida, CelulaDia e PerguntaDisputa dos respectivos colaboradores, limitados ao instante medido. `app/chamados/management/commands/lavrar_perguntas_stale.py:56`, `app/chamados/veredito_lavrado.py:151`, `:177`, `:191`, `:202`.
- Por pergunta escolhida, o juiz lê DecisaoPergunta, escala/vínculo, célula, batidas vinculadas ou no slot ±20 minutos, turno do dia do fato e LogAuditoria de retratação. O pareamento pode alcançar todo o histórico. `app/chamados/juizes.py:270`, `:323`, `:396`, `:466`, `:780`, `app/ponto/turnos.py:3261`.
- **Grava:** veredito_lavrado, julgado_em e janela_expira_em. O `post_save` ainda chama o fechamento de beco após commit, relendo disputa e suas perguntas/decisões e eventualmente fechando-a. Os três campos da lavra não acordam diretamente o outbox. `app/chamados/veredito_lavrado.py:263`, `app/chamados/signals.py:254`, `:282`, `app/chamados/models.py:4038`, `app/chamados/services/becos.py:25`, `:80`.
- **Custo:** varredura integral proporcional ao acervo vivo, cinco agregações de marcos e até 500 julgamentos por rodada. Relavras sucessivas de perguntas da mesma disputa podem repetir a leitura de suas irmãs. `app/chamados/services/raiox.py:36`, `app/chamados/management/commands/lavrar_perguntas_stale.py:85`, `app/chamados/services/becos.py:30`.
- **Mínimo adicional:** pelo menos uma pergunta stale por pessoa, destinada a chamado vivo, de hora respondida com slot derivável e sem batida correspondente. Carimbo vazio ou antigo garante candidatura. Pergunta de escolha pode terminar pelo carimbo sem alcançar o caminho caro. `app/chamados/services/raiox.py:42`, `app/chamados/juizes.py:821`, `:903`.
- **Teto:** 500 por padrão, escolha crescente de PK pela ordenação do modelo, `stale[:teto]`. Sobra informada antes das escritas: `max(S−500,0)`. `app/chamados/models.py:4459`, `app/chamados/management/commands/lavrar_perguntas_stale.py:36`, `:63`.
- Para S stale, mínimo de `ceil(S/500)` rodadas sem fatos novos. Com uma por pessoa, são 2, 4 e 10 rodadas para 600, 1.800 e 5.000. Recontar após cada rodada, pois o sinal de beco pode alterar o universo. `app/chamados/services/raiox.py:36`, `app/chamados/signals.py:254`.
- Congelar relógio e drenar até a varredura devolver zero, mantendo chamados vivos. Medir então a rodada vazia, que ainda paga a varredura e contagens. Guardas são universo vazio, alvo vazio e ausência de `--apply`. `app/chamados/management/commands/lavrar_perguntas_stale.py:68`, `:78`.
- **Chamada:** `call_command('lavrar_perguntas_stale','--apply')`. Manter sinais e commits reais. Stdout e logging, atomic por save. Trava geral, envio direto ou processo filho [nao verificado]. `app/config/crons.py:450`, `app/chamados/models.py:4365`.

## 3. detectar_ausencias — 300 s

- **Leitura:** Colaborador ativo, Empresa ativa/em rollout, User com login numérico de 11 dígitos, vínculo vigente. Hoje e ontem: CelulaDia, EscalaColaborador, TipoEscala, FolgaDia, feriados, Ausencia, OrdemSubstituicao, chamado do dia. `app/colaboradores/queries.py:20`, `:55`, `app/ponto/management/commands/detectar_ausencias.py:100`, `:137`, `:339`, `:368`.
- Pareamento lê Batida apurável histórica inteira, células e vínculos na extensão histórica. O repasse lê chamados de cobrança da pessoa sem limite de idade e perguntas/disputas relacionadas. `app/ponto/turnos.py:3261`, `app/ponto/management/commands/detectar_ausencias.py:808`, `app/chamados/services/disputa_emissao.py:1070`.
- **Grava:** chamados, trilhas, EventoCelula, DisputaSupervisao e PerguntaDisputa. Pode fechar chamados, ocorrências e pautas. `app/chamados/models.py:1065`, `app/chamados/services/disputa_emissao.py:1183`, `:1404`, `app/ponto/management/commands/detectar_ausencias.py:845`.
- **Custo:** linear em pessoas com histórico fixo. Segmentos de vínculo × batidas e procura em turnos acumulados podem crescer acima de linear no histórico. Repasse transitivo limitado a 128 passadas. `app/ponto/turnos.py:1298`, `:1314`, `:2072`, `app/chamados/services/disputa_emissao.py:1068`.
- **Mínimo adicional:** turno válido, histórico de adesão, dia trabalhado, ata com lâmpada de entrada apagada, sem batida nem chamado batida_ausente daquele dia. Sem isenção, cobertura, substituição, feriado impeditivo, régua degenerada ou competência entregue. `app/ponto/management/commands/detectar_ausencias.py:100`, `:308`, `:349`, `:368`, `:429`, `:607`, `:750`, `app/chamados/services/disputa_emissao.py:1009`.
- **Hora:** entrada inventada 07:05, medir 07:37 (+32 min), calma 06:57, véspera encerrada. Todos precisam de entrada prevista já vencida e turno ainda aberto. O teto é inclusivo aos 30 min. `app/ponto/services/cartorio.py:934`, `app/ponto/management/commands/detectar_ausencias.py:465`.
- Guardas adicionais: escala/horário ausente, limbo, dia sem trabalho, entrada presente, chamado preexistente em qualquer estado e dry-run. Ata sem lâmpada pode impedir a fabricação da pergunta. `app/ponto/management/commands/detectar_ausencias.py:179`, `:308`, `:398`, `:429`, `app/chamados/services/disputa_emissao.py:1009`.
- **Chamada:** `call_command('detectar_ausencias')`. Push supervisão e colaborador, trava transacional por pessoa e repasse. Cobertura: IDs avaliados, abertos e perguntas nascidas. `app/config/crons.py:420`, `app/ponto/management/commands/detectar_ausencias.py:460`, `:790`, `:808`, `app/chamados/models.py:1001`.

## 4. processar_alertas_turno — 300 s

- **Leitura:** ativos com empresa ativa, usuário numérico e onboarding completo. Batida desde agora−36h. Recomposição TurnoMaterializado de D−2 a D+1 lê histórico apurável inteiro, células, DNA e vínculos. `app/colaboradores/queries.py:20`, `:37`, `app/ponto/management/commands/processar_alertas_turno.py:49`, `:59`, `app/ponto/turnos.py:3261`.
- Depois lê TurnoMaterializado desde a data de agora−36h, Ausencia, escala, AlertaTurno, chamados do turno e cobrança histórica da pessoa no repasse. `app/ponto/management/commands/processar_alertas_turno.py:75`, `:96`, `:153`, `:304`, `:371`.
- **Grava:** TurnoMaterializado por delete/bulk_create, EventoCelula no fechamento, ChamadoColaborador, AlertaTurno, Justificativa, disputa, perguntas e trilhas. `app/ponto/nucleo.py:60`, `:89`, `app/ponto/management/commands/processar_alertas_turno.py:304`, `:324`, `:392`.
- **Custo:** linear em pessoas e turnos com histórico fixo, multiplicado por segmentos × batidas, reprocessamento dos chamados órfãos e destinatários das notificações. `app/ponto/turnos.py:2073`, `app/chamados/services/disputa_emissao.py:1186`, `app/chamados/push_utils.py:89`.
- **Mínimo adicional:** onboarding, entrada e intervalos completos quando previstos, saída final ausente; escala rígida com `permite_hora_extra=False`, ausência de alerta pos_20 e chamado crítico do dia. Sem isenção, ausência, célula absolutória ou competência entregue. `app/ponto/management/commands/processar_alertas_turno.py:81`, `:96`, `:106`, `:134`, `:304`, `app/chamados/models.py:1065`.
- **Hora:** saída prevista 19:05, medir 19:25 (+20), calma 19:35 (+30). O juiz aceita pos_20 ±240 s. Às 19:35 ainda recompõe e percorre turnos, sem lembrete. `app/ponto/turnos.py:3677`, `app/ponto/management/commands/processar_alertas_turno.py:121`.
- Guardas: turno fechado vai ao reconciliador, entrada ausente, fim indefinido, janela vazia, HE permitida, alerta duplicado, porta recusada, repasse vazio e justificativa existente. `app/ponto/management/commands/processar_alertas_turno.py:83`, `:94`, `:106`, `:121`, `:304`, `:371`, `:392`.
- **Chamada:** `call_command('processar_alertas_turno')`. Cobertura de N IDs em recompute, pos_20, chamado e justificativa. Webpush direto importa `pywebpush.webpush` dentro do método; este é o dublê adicional obrigatório. `app/config/crons.py:418`, `app/ponto/management/commands/processar_alertas_turno.py:247`, `:286`, `app/ponto/tests/test_alertas_turno.py:192`.

## 5. vigia_de_hora — 600 s por empresa

- **Leitura:** ChamadoColaborador batida_ausente vivo de hoje/ontem global, CelulaDia trabalhando de hoje/ontem da empresa. O cartório lê cadastro, vínculos, batidas D−1 a D+2 e adesão/pareamento histórico, ausências, chamados, perguntas e decisões. `app/ponto/services/vigia_de_hora.py:23`, `:159`, `app/ponto/services/cartorio.py:133`, `:1380`, `:1440`, `:1610`, `app/ponto/turnos.py:3261`.
- **Grava:** célula, ata, veredito, carimbos, chamados, perguntas, reconciliações e eventos. Custo linear por pessoa com histórico fixo, cruzamentos de chamados do dia e histórico de batidas. Trava por empresa tem custo fixo. `app/ponto/services/cartorio.py:1158`, `:1847`, `:1996`, `:2209`, `app/ponto/services/vigia_de_hora.py:144`.
- **Mínimo e hora:** 07:38 (+33 min da entrada 07:05), calma 06:58. Célula de hoje com DNA, sem carimbo atual, histórico anterior apurável e nenhuma batida apurável desde 04:05 até o corte. Chamado vivo do dia também força passagem mesmo com batidas suficientes. `app/ponto/services/vigia_de_hora.py:70`, `:165`, `:176`, `app/ponto/services/cartorio.py:1440`.
- Guardas: `em_curso`, desligado/isento, ontem fora da janela de encerramento+60 min, nenhum marco vencido, batidas suficientes, impressão igual, sem grade, competência entregue, adiamento pela ordem de travas. `app/ponto/services/vigia_de_hora.py:54`, `:146`, `:167`, `:176`, `app/ponto/services/cartorio.py:1673`, `:1680`, `:2440`.
- Ramo adicional de prazo: todos marcos vencidos, lê EventoCelula e DecisaoHE. Exige limite HE positivo, ativo, célula julgada, competência aberta, turno encerrado, sem decisão nem evento válido após encerramento. Exercitável com pares completos no fim+33 min. `app/ponto/services/vigia_de_hora.py:88`, `:106`, `:174`, `app/ponto/services/ponta_pequena.py:39`.
- **Chamada:** `call_command('vigia_de_hora','--apply',empresa=emp.pk)`. A grade expande três empresas com passo zero. `app/config/crons.py:17`, `:423`, `:2041`.
- `TransactionTestCase`, plantio confirmado em autocommit, três fios em `ThreadPoolExecutor(3)`, `Barrier(3)`, conexão própria por fio, fechamento em `finally`, patches e relógio comuns instalados antes da largada. Medir cada empresa e o tempo até todas terminarem. `app/chamados/tests/test_resolver_lavrado.py:119`, `:127`, `app/ponto/services/vigia_de_hora.py:144`, `:189`. Execução concorrente do novo ensaio [nao verificado].

## 6. Dublês e desenho do arquivo

- Para as três rotinas de relógio, usar `chamados.fcm_utils.push_fcm` com retorno de sucesso e `pywebpush.webpush`, preservando leitura de subscriptions, grupos e setores. O dublê do x_3 em `chamados.push_utils._enviar_push_usuario` também funciona, mas suprime essa leitura. Plantar token fictício, subscription ativa e destinatário de supervisão por empresa. `app/chamados/fcm_utils.py:49`, `:108`, `app/chamados/push_utils.py:12`, `:89`.
- FCM real lê arquivo de credencial e usa rede. Webpush usa rede. Os comandos escrevem stdout; a grade redireciona para arquivos de log. Processo filho interno [nao verificado]. `app/chamados/fcm_utils.py:10`, `:88`, `app/chamados/push_utils.py:40`, `app/config/crons.py:2047`.
- As cinco entradas da grade são diárias, sem restrição semanal. Para as três temporais, o dia precisa ser trabalhado segundo o vínculo/célula. Teto global de envio não identificado nos laços diretos; existem deduplicação por alerta, ausência de canal e silêncio de push. `app/config/crons.py:418`, `:420`, `:423`, `:434`, `:450`, `app/ponto/management/commands/processar_alertas_turno.py:304`, `app/chamados/services/disputa_emissao.py:2065`.
- Horários e composição da maior turma real [nao verificado]. Sincronizar o horário das turmas inventadas para alcançar todos. Plantios independentes, inclusive entre pico e calma, com batidas e carimbos temporais até o instante congelado. `app/ponto/services/cartorio.py:954`, `app/ponto/turnos.py:3677`.

**Ampliação do x_3, item 9 — orçamento estimado [nao verificado]:**

| Método | Acréscimo de linhas |
|---|---:|
| `plantar_cadastro` — onboarding e canais fictícios | 8 |
| `preparar_hoje(rotina, instante)` — variantes de células, batidas e atas | 27 |
| `preparar` — retrato HE, stale e fotografia anterior | 12 |
| `medir` — intervalos por comando, relógio, argumentos e dublês | 15 |
| `drenar_stale` — sobra, rodadas e rodada vazia | 15 |
| `medir_vigias` — largada simultânea, consultas por conexão | 23 |
| `test_cenario_e_cobertura` — testemunhas das cinco e individual | 19 |
| **Acréscimo / total estimado** | **119 / 314** |

Manter os três tamanhos e métodos `ensaio_`, com relógio monotônico real, plantio fora da medida e contador SQL por conexão. `app/chamados/tests/test_resolver_lavrado.py:873`, `app/chamados/tests/e4b_c4_medir_queries.py:49`. Se ultrapassar 320 linhas, retirar primeiro o ensaio adicional do ramo de prazo pós-saída da vigia. Preservar as doze medidas, pico/cal­ma, individual e drenagem exigidos pelo aval. Programa: zero linhas. Cabimento efetivo e faixas de quebra [nao verificado].

## 02/01 12:21 · sessao ff593e7e880f · SOMBRA-MEMORIA-COMPARTILHADA · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 4 | proximo: comprovar o ensaio a 256 MB e conferir os impedimentos | onde: x_3_troca.txt:121-138 [nao verificado]

**Quatro pontos da 6ª rodada**

1. Fechou. Os segundos são calculados ao encerrar a vigia. Outra espera de até 900 s recolhe as rotinas restantes e identifica as ainda vivas. x_3_troca.txt:177-197,505-511.
2. Fechou. Garante a conferência do banco ou a volta, registra as pendências manuais e mantém a vigia por mais 600 s. x_3_troca.txt:42-60.
3. Fechou. Restaura o arquivo guardado antes da inspeção, limitada a 10 s. x_3_troca.txt:376-393.
4. Fechou. Duas leituras divergentes provocam a volta, inclusive na foto final, religando a vigia. Ensaio da mudança do teto de memória confirmado. x_3_troca.txt:421-426,445-454; x_5_ensaio.txt:89-97.

**Conferência do aval**

- (a) Reserva, trava e impedimentos contemplados. x_6_lancador.txt:10-20; bin/sombra_trava.sh:21-39; x_3_troca.txt:330-353.
- (b) Duas cópias integrais, conferência por `pg_restore -l`, número de tabelas, hora e tamanho. x_3_troca.txt:141-158.
- (c) Configuração comparada, arquivo guardado, recriação exclusiva do banco, sem baixar imagem nem apagar volume. x_3_troca.txt:171-174,230-256,323-327.
- (d) Vigia independente, prazo de 120 s, volta automática, serviços e batida verdadeira contemplados. x_3_troca.txt:278-296,376-393,480-502.
- (e) Vigia das pautas pela porta dos crons, segundos e identificação das rotinas contemplados. x_3_troca.txt:503-511; bin/cron_run.sh:9-14.
- Janela e ato único protegidos. x_3_troca.txt:330-353; x_4_alvo.txt:25-27.

**Observações**

1. Ensaio obrigatório a 256 MB com vigia completo [nao verificado]. A guarda impede a troca sem o resultado exigido. x_3_troca.txt:135-138.
2. Se a própria volta terminar sem resposta, a contagem ainda pode avançar depois do encerramento da vigia. Caso excepcional para conferência manual. x_3_troca.txt:396-408,458-463.
3. Reserva efetiva, impedimentos vazios, cópias concluídas e publicação do AVISO à noite [nao verificado].
4. Anexos ausentes da cópia. Conferência feita pelo dado raspado. Igualdade com o roteiro de produção [nao verificado]. O lançador exige essa igualdade. x_6_lancador.txt:9.

**Segura a largada:** faltar qualquer condição obrigatória, especialmente a prova do ensaio a 256 MB. x_1_aval.txt:3; x_3_troca.txt:135-138,342-349.

## 02/01 12:20 · sessao 5e648228110b · - · - · origem=Ronald (tmux)

Filas conferidas nas linhas 1785, 3597 e 3616 de `app/docs/BACKLOG.md`. Os resultados detalhados, pendências consolidadas e provas dos casos fechados foram enviados ao agente principal.

A execução da bateria permanece [nao verificado]. O histórico Git está indisponível nesta cópia [nao verificado]. Nenhum arquivo foi modificado.

## 02/01 12:20 · sessao 38f1ff0cf564 · - · - · origem=Ronald (tmux)

- Obras com registro próprio no BACKLOG: O284 (1793), O287 (1796), O300 (1809), O304 (1813), O316 (1825), O-DIA-PAGO S5 (1305), V3-RETOMA e suas filas (1133–1146), V3-BATERIA-DE-CASOS-PELA-REGRA-SALDO (1787), V3-AUTORIDADE2-DIVERGE (2118), V3-ALIMENTACAO-VAZIA (2119), DEGRAU-HE-100-CADASTRO (1056), VAO-DA-JORNADA-JUIZ (2446), DIA-DA-BATIDA-JUIZ-UNICO (1951), gestão HE (1468,1470,1483) e APOSENTA-ORACULO (2981).
- Fechados desde 29/12: V3-LAVRAR-ATRASO-CREDITO (BACKLOG:1044), V3-NOTURNO-RECORTE-LONGO (BACKLOG:1142), caminho independente de dia e pares (`dia_e_pares.py:20–69`), alimentação de cadastro (`cadastro.py:27–86`), janela de HE (`pausa_janela.py:61–130`), extra declarada com atraso compensando (`he_diaria.py:132–168`), lavratura sem pares e crédito (`lavratura_dia.py:45–87`, salvo justificativa com turno aberto).
- Saldo do banco de horas e média mensal 12x36 seguem sem resposta (`fechamento.py:115–117`, `CORTES.md:4999–5002`). I19 segue na conferência de lastro do esmeril (`RELATO-ARQUIVO.md:392,762–765`). I25 fica para a troca, com 51 testes mapeados e 33 guardas vivas (`RELATO-ARQUIVO.md:1234–1238`). [nao verificado]
- O DIFF normal permanece no caminho anterior (`diff_calculador.py:80–102`), enquanto a porta nova está separada (`diff_calculador.py:25,76–82`). A fatia 12 deve provar as rubricas e os leitores pela nova autoridade.
- A aprovação dos testes e o histórico Git estão [nao verificado]. A cópia não contém metadados Git. Nenhum arquivo alterado. [nao verificado]

## 02/01 12:20 · sessao 7f7400b780d7 · O-PROJECOES · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 8 | proximo: estudo das cinco rotinas | onde: app/config/crons.py:418

**a) Conferência item por item**

- **1. Registro:** compatível com os anexos. Registro de 02/01 na cópia e linha diária do RELATO [nao verificado].
- **2. Estudo:** leitura preparatória autorizada, separada do estudo das sete (x_1_aval.txt:9).
- **3. Construção:** teto de 320 linhas, duas voltas e zero código de programa expressamente autorizados (x_1_aval.txt:10–12).
- **4. Medição:** intervalos de 300 e 600 segundos conferidos. As três empresas da vigia largam juntas (app/config/crons.py:418–451).
- **5. Aviso:** ordenação pelas faixas de quebra e adiamento das quatro outras rotinas conferem (x_1_aval.txt:9–13).
- L-117, L-121 e as leis de UI respeitadas pela natureza exclusivamente experimental da etapa (app/docs/LEIS.md:140,144; app/docs/LEIS-UI.md:203).
- Rito de construção, volta intermediária, verificador independente e suite compatível (CLAUDE.md:150–178; .claude/skills/cura-e-selos/SKILL.md:37–55).

**b) Observações**

1. Os avais de 02/01 e o C81 no ar [nao verificado]. BACKLOG e PLANO-PADROES ainda mostram o registro anterior na cópia (app/docs/BACKLOG.md:830; app/docs/PLANO-PADROES.md:11).
2. Passo 2 acrescenta o roteiro detalhado do estudo, decisão técnica permitida (.claude/skills/paradas-e-avais/SKILL.md:45).
3. Passo 3 acrescenta a exigência de arquivo único. O ensaio explícito e o relógio monotônico seguem o precedente (app/chamados/tests/test_resolver_lavrado.py:873–894).
4. Passo 4 remete corretamente ao aval anterior. Permanecem consultas sem limite, memória do banco e programa, processo próprio, teto de 60 minutos e marcação de concorrência externa (x_2_aval_que_ele_completa.txt:14–16).
5. As proporções de chamados, perguntas, eventos e tamanho das turmas não constam dos anexos [nao verificado]. O cenário de ausências exige empresa em rollout e vínculo vigente, e o de alertas exige onboarding completo e turno aberto (app/colaboradores/queries.py:37–69; app/ponto/management/commands/processar_alertas_turno.py:81–134).
6. A pesquisa por pessoa pode crescer com a frota, pois ainda carrega a HE geral (app/chamados/services/lista_resolver_lavrada.py:138–145; app/docs/CORTES.md:3486–3487).
7. As durações fornecidas em x_4 são posteriores às guardadas na cópia. Os intervalos de quebra conferem (app/config/crons_duracao.json:18,46,62,108; app/config/crons.py:418–451).

**c) Efeitos externos**

8. O dublê de envio precisa abranger supervisão, colaborador, Web Push e FCM. O `--sem-push` da vigia sozinho não cobre o FCM da disputa (app/ponto/services/vigia_de_hora.py:153–157; app/chamados/services/disputa_emissao.py:2076–2093; app/ponto/management/commands/processar_alertas_turno.py:247–298,360).

As cinco têm `depende=()` e dispensam arquivo de sinal. Chamar diretamente os comandos com os argumentos da grade evita as escritas do envelope de produção em arquivos de marcação e placar (app/config/crons.py:418–451; bin/cron_run.sh:6–25). Outros efeitos externos indiretos [nao verificado].

## 02/01 12:20 · sessao 623eb814ff34 · - · - · origem=Ronald (tmux)

- Bloqueios da 11a, 11b, fatia pequena, 12, quatro pinos novos e ensaio de retorno conferidos por leitura e enviados ao agente principal.
- Col349 deve preservar 357 minutos comprovados com dia aberto. Col577 deve preservar 438 minutos, incluindo o caso noturno correspondente. (app/docs/PROMPTS.md:1358)
- Os quatro pinos do calculador novo continuam presentes. (app/ponto/tests/test_o280_bateria_da_lei.py:3764,3962,5457,5558)
- A justificativa aprovada com turno aberto continua deixando o abono indeterminado. (app/ponto/tests/test_v3_lavratura_dia.py:71)
- Os resultados dos testes continuam [nao verificado]. A cópia não contém metadados Git acessíveis. Nenhum arquivo foi alterado. [nao verificado]

## 02/01 12:19 · sessao 8cba64d7c3da · - · - · origem=Ronald (tmux)

**detectar_ausencias — 300 s.** `call_command('detectar_ausencias')`. `app/config/crons.py:420`.

- Lê pessoas ativas em empresa ativa, rollout, usuário numérico de 11 dígitos e vínculo vigente. Percorre hoje e ontem; células, escalas, folgas, feriados, ausências, substituições, chamados e perguntas. O pareamento lê histórico apurável inteiro, células e vínculos da extensão histórica, com margem. `app/colaboradores/queries.py:20,55`, `app/ponto/management/commands/detectar_ausencias.py:100,137,339,368`, `app/ponto/turnos.py:3261`.
- Grava ChamadoColaborador, LogAuditoria, EventoCelula, DisputaSupervisao e PerguntaDisputa, podendo reconciliar chamados com pauta e ocorrência. Travas transacionais por pessoa e repasse. `app/chamados/models.py:1001,1065`, `app/chamados/services/disputa_emissao.py:1183,1286,1404`, `app/ponto/management/commands/detectar_ausencias.py:845`.
- Linear em pessoas com históricos proporcionais fixos. Por histórico, cada segmento do vínculo filtra todas as batidas, e o pareador pode percorrer turnos acumulados para cada batida. `app/ponto/turnos.py:1298,1314,2072,2083`.
- Mínimo adicional: escala saudável, dia trabalhado, célula com ata e entrada apagada, competência aberta, nenhuma batida de entrada ou chamado `batida_ausente` daquele dia, histórico anterior apurável. Sem cobertura, substituição, isenção ou feriado que suprima jornada. `app/ponto/management/commands/detectar_ausencias.py:100,308,349,368,429,607,625,641,676,750`, `app/chamados/services/disputa_emissao.py:1009,1404`.
- Hora cara: 07:31–07:35 para turno iniciado às 07:00 e encerrado às 19:00, todos com entrada vencida e sem batida até o corte. Hora calma: 07:20, véspera encerrada. O teto é 30 minutos inclusive, e dia encerrado impede cobrança. `app/ponto/services/cartorio.py:934`, `app/ponto/turnos.py:2195`, `app/ponto/tests/test_prazo4_gate_de_instante.py:72`.
- Push de supervisão no ciclo não flexível e de colaborador no novo fio. Dublês `chamados.push_utils._enviar_push_usuario` e `chamados.fcm_utils.push_fcm`, plantando setor/grupo/usuário supervisor e token fictício. FCM real abre arquivo de credencial e usa rede. `app/ponto/management/commands/detectar_ausencias.py:790,808`, `app/chamados/push_utils.py:89`, `app/chamados/services/disputa_emissao.py:2065`, `app/chamados/fcm_utils.py:10,49,108`. Processo filho [nao verificado].
- Cobertura: contar pessoas efetivamente avaliadas, chamados abertos e perguntas criadas. Todos os N precisam pertencer à turma elegível no instante congelado. `app/ponto/management/commands/detectar_ausencias.py:326,444,460`.

## 02/01 12:19 · sessao 7277a8fe6e68 · - · - · origem=Ronald (tmux)

- **processar_alertas_turno**: `call_command('processar_alertas_turno')`, intervalo 300 s. `app/config/crons.py:418`.
- Seleciona ativos em empresa ativa, usuário numérico de 11 dígitos e onboarding completo. Busca batidas das últimas 36 h e recompõe turnos de D−2 a D+1. A recomposição lê todo o histórico de batidas apuráveis, células, DNA e vínculos, apesar do recorte de gravação. `app/colaboradores/queries.py:20`, `:37`, `app/ponto/management/commands/processar_alertas_turno.py:49`, `app/ponto/turnos.py:3261`.
- Grava TurnoMaterializado e, quando encerra turno anteriormente aberto, EventoCelula. No ramo crítico grava ChamadoColaborador, AlertaTurno, Justificativa, disputa, perguntas e trilhas. `app/ponto/nucleo.py:60`, `app/ponto/management/commands/processar_alertas_turno.py:304`, `:324`, `:371`, `:392`.
- Custo linear em pessoas com histórico fixo. Segmentos de vínculo × batidas e releitura do histórico por chamado órfão multiplicam o custo. `app/ponto/turnos.py:2048`, `:2073`, `app/chamados/services/disputa_emissao.py:787`, `:1186`.
- Plantar todos com onboarding, escala válida, sem isenção, ausência ou HE permitida, entrada e intervalo completo quando previsto, sem saída final. Evitar alerta pos_20 já registrado, chamado crítico preexistente, célula absolutória, régua vetada e competência entregue. `app/ponto/management/commands/processar_alertas_turno.py:81`, `:96`, `:106`, `:121`, `:134`, `:304`, `app/chamados/models.py:1002`, `:1065`, `app/chamados/reconciliador.py:562`.
- Turma inventada 07–19h, medir 19:20 e 19:30. O juiz admite +20 ±240 s, portanto 19:20 percorre o ramo crítico e 19:30 recompõe e percorre turnos sem emitir lembrete. O teste existente comprova a emissão às 19:20. `app/ponto/turnos.py:3677`, `app/ponto/tests/test_alertas_turno.py:192`, `app/ponto/tests/test_selo_idempotencia_porta_turno.py:97`.
- Envio direto exige dublê adicional `pywebpush.webpush`, importado dentro de `_enviar_push`; reutilizar `chamados.fcm_utils.push_fcm` e o dublê de supervisão do x_3. Plantar subscription e token fictícios. Trava transacional por pessoa e ordem C→D→Ch→P no repasse. `app/ponto/management/commands/processar_alertas_turno.py:247`, `:286`, `app/chamados/fcm_utils.py:108`, `app/chamados/push_utils.py:89`, `app/chamados/models.py:998`, `app/chamados/services/disputa_emissao.py:1179`.
- Conferir cobertura dos N IDs em AlertaTurno pos_20, chamados turno_aberto, justificativas e recomputações. `app/ponto/tests/test_selo_idempotencia_porta_turno.py:59`, `:97`.

## 02/01 12:19 · sessao b16bbb8f8cd8 · - · - · origem=Ronald (tmux)

- **vigia_de_hora**, intervalo 600 s, três empresas simultâneas. `app/config/crons.py:17,423,2041`.
- Lê chamados vivos `batida_ausente` de hoje/ontem de **todas as empresas** em cada execução, e células de trabalho hoje/ontem da empresa solicitada. `app/ponto/services/vigia_de_hora.py:23,159,165`.
- O juiz lê batidas históricas, células, vínculos, ausências, chamados históricos de ponto, perguntas/decisões. Grava veredito, ata, carimbos, chamados, perguntas e eventos. Custo linear com histórico constante, além de operações cruzadas entre listas de chamados do dia. `app/ponto/turnos.py:3261`, `app/ponto/services/cartorio.py:133,1380,1440,1847,1996,2209`.
- Pico: entrada +35 min, célula trabalhando, nenhuma batida de hoje desde três horas antes da entrada, adesão histórica, sem carimbo atual, sem cobertura. Alternativamente, chamado vivo do dia obriga julgamento mesmo com batida. Hora calma: entrada +20 min. `app/ponto/services/cartorio.py:934,1440`, `app/ponto/services/vigia_de_hora.py:70,167,176,179`, `app/ponto/tests/test_vigia_de_hora.py:47,69`.
- Ramo adicional de prazo exige todos os marcos vencidos e turno encerrado, empresa com limite HE positivo, pessoa ativa, célula julgada, competência aberta, sem decisão vigente nem evento válido posterior ao encerramento. Testar saída +35 min com pares completos. `app/ponto/services/vigia_de_hora.py:106,174`, `app/ponto/services/ponta_pequena.py:39`.
- Executar três `call_command('vigia_de_hora','--apply',empresa=pk)` em fios com `Barrier(3)`, conexões próprias e dados previamente confirmados em `TransactionTestCase`. Trava advisory por empresa. Patches de envio compartilhados fora dos fios em `chamados.push_utils._enviar_push_usuario` e `chamados.fcm_utils.push_fcm`. `app/ponto/management/commands/vigia_de_hora.py:17`, `app/ponto/services/vigia_de_hora.py:146,153,189`, `app/chamados/tests/test_resolver_lavrado.py:119`, `app/chamados/push_utils.py:12`, `app/chamados/fcm_utils.py:49`.
- Arquivos ou subprocessos próprios [nao verificado]. O comando reporta no stdout. `app/ponto/management/commands/vigia_de_hora.py:27`.

## 02/01 12:13 · sessao b8ef24b5254f · SOMBRA-MEMORIA-COMPARTILHADA · leitura · origem=Code

RESUMO: reduz | proximo: fechar os quatro pontos com conferencia assistida e repetir o ensaio | onde: x_3_troca.txt:439

**a/b) Julgamento dos quatro pontos**

1. **Exigência do aval.** “Quais rotinas cairam nesse instante” (x_4_aval.txt:7). A queda na última pergunta já foi ensaiada (x_5_ensaio.txt:11).
   A proposta basta se congelar os segundos e os trechos na saída da vigia, esperar até 900 segundos e entregar à mão a conclusão das rotinas ainda vivas. x_3_troca.txt:169-194,490-496.

2. **Exigência quanto às conferências.** “A proxima batida de verdade gravada” e “roda o vigia das pautas” (x_4_aval.txt:6-7). A recuperação automática de uma segunda exceção é dispensável.
   A proposta basta se a sessão assumir imediatamente as conferências pendentes, inclusive a vigilância do banco e o prazo de reversão. x_3_troca.txt:42-57.

3. **Exigência do aval.** “Se em 2 minutos o banco nao responder, volta o arquivo guardado” (x_4_aval.txt:6).
   Dez segundos ainda antecedem a restauração. A menor troca é restaurar primeiro o arquivo guardado e depois fazer a inspeção limitada a dez segundos. x_3_troca.txt:381-386.

4. **Exigência do aval.** “A unica diferenca e a memoria compartilhada do banco” (x_4_aval.txt:5).
   A proposta basta se incluir a foto final, religando a vigia antes da reversão quando necessário e aguardando sua conclusão. A trava de volta única já existe. x_3_troca.txt:374-395,434-447.

**c) Critério de parada da próxima revisão**

Deve segurar:

- Qualquer violação comprovada das condições, proibições ou entregas obrigatórias do item (1). x_4_aval.txt:2-8,12-13.
- Caminho que deixe configuração indevida, reversão atrasada ou conferência obrigatória esquecida. CLAUDE.md:166-171.
- Ausência do ensaio completo a 256 MB com vigia das pautas, ainda [nao verificado]. x_4_aval.txt:3.

Cabe em aviso e conferência humana:

- Segunda exceção, indisponibilidade da inspeção e rotina ainda viva após a espera, com pendência explícita e responsável presente. x_4_aval.txt:2,5-7.
- Automação adicional para casuísmo sem benefício demonstrado. CLAUDE.md:179-184,272-273.

**d) DECIDIDO PELA LEI — PARADA 3: reduzir a automação do fecho.**

O impacto declarado é zero colaboradores e zero minutos (x_4_aval.txt:11). A medição independente pela função real permanece [nao verificado]. O teto contratual de voltas também está [nao verificado].

Preservar integralmente o ato autorizado e seus requisitos, com os quatro acertos mínimos e recuperação excepcional assistida. MENOS-E-MAIS e o LAÇO sustentam essa redução. CLAUDE.md:179-184,228-233,250-253.

Encerrar as revisões quando esses critérios estiverem satisfeitos e o ensaio obrigatório estiver verde. CLAUDE.md:166-171. [nao verificado]

## 02/01 12:12 · sessao b663b192fb60 · O280 · leitura · origem=Code

RESUMO: respondidas 1 | sem lei 4 | proximo: construir a raiz e devolver as quatro lacunas | onde: app/docs/CORTES.md:4989

### D1 — Extra legal dentro da grade do turno partido

- **Respondida.** L-097: “nenhuma HE nasce sozinha.” Ronald reafirma essa regra incluindo a HE noturna no levantamento de todas as fontes de extra. `app/docs/LEIS.md:117`, `app/docs/PROMPTS.md:1076`.
- A exceção expressa é “a extra declarada na escala”, que dispensa autorização administrativa. `app/docs/PROMPTS.md:1103`.
- Candidatas insuficientes: o parecer de 29/07 estabelece a unidade legal e o teto de 480 minutos, sem dispensar autorização. L-035 estabelece a prorrogação noturna. O corte de 31/12 trata da autorização semanal. `app/core/regua_cct.py:447-449`, `app/docs/LEIS.md:85`, `app/docs/CORTES.md:5003`.
- Motor novo: pode pagar o excedente legal sem decisão e até com consulta indisponível. Diverge da L-097. `app/ponto/calculador/he_diaria.py:137-155`.
- **Raiz:** pode sair aplicando a lei escrita ao atributo de autorização. `app/ponto/calculador/he_diaria.py:144`.

### D2 — Pausa indenizada e feriado na base normal do horista

- **Nenhuma responde à inclusão na base normal.** `app/docs/CORTES.md:4989,4999`.
- L-031 decide quanto indenizar. L-131 decide em qual período colocar a indenização. A cláusula 35 decide sua base remuneratória. Nenhuma classifica o minuto para o descanso do horista. `app/docs/LEIS.md:80,154,995`.
- REGRA-51-A exclui expressamente a dobra do feriado do **reflexo das extras**, sem decidir sua inclusão nas horas normais. `app/docs/CORTES.md:3883`.
- O corte sobre intermitentes determina “sem feriado-100 automatico”, restringindo a ocorrência do segundo caso. `app/docs/PROMPTS.md:1239`.
- Motor novo: abaixo da carga semanal e sem outras extras, conserva os minutos indenizados e os da dobra na base normal. A fórmula desconta o maior entre o excedente bruto e as extras contabilizadas. `app/ponto/calculador/ajustes_semanais.py:118-124,161`.
- **Pergunta:** horista, quatro dias de 480 min e um dia de grade 08–17, pausa 12–13, batidas 08/12/12:30/17. Os 30 minutos indenizados entram no descanso? **A)** 405 min. **B)** 400 min. `app/docs/CORTES.md:4989`, `app/docs/LEIS.md:80`. Caso sintético [nao verificado].
- Havendo dobra devida, quatro dias de 480 e um feriado de 480: **A)** 400 min. **B)** 320 min. Aplicabilidade a horistas reais [nao verificado].
- Afetados: horistas nessas situações. Quantidade em produção [nao verificado].
- **Raiz:** pode sair com a inclusão atual guardada. A resposta modifica a elegibilidade do trecho para a base normal. `app/ponto/calculador/ajustes_semanais.py:161`.

### D3 — Folga trabalhada, reflexo e parcela noturna

- **Nenhuma responde integralmente.** O adicional noturno já está decidido: “Folga trabalhada paga o adicional noturno das horas trabalhadas, com a HE recusada ou pendente [...] a decisao de HE so decide a HE.” `app/docs/CORTES.md:1036`.
- FOLGA-TRABALHADA-NAO-APAGA-RUBRICA garante o adicional sobre a folga, sem determinar seu reflexo ou a publicação separada da parcela noturna da FT pendente. `app/docs/PROMPTS.md:299`.
- REGRA-51-A exclui especificamente o feriado. A Portaria e o corte de 31/12 definem o reflexo das extras decididas, sem mencionar a FT. `app/docs/CORTES.md:3883,4989`.
- Motor novo: exclui FT do reflexo e mantém o adicional noturno trabalhado. Publica a quantidade total de FT à espera, sem publicar sua parcela noturna separadamente. `app/ponto/calculador/ajustes_semanais.py:118-124`, `app/ponto/calculador/noturno.py:74-77`, `app/ponto/calculador/he_diaria.py:77-79,111-114`.
- **Pergunta 1:** sábado de folga, batidas 08–12, autorizado, descanso conservado. Os 240 min de FT geram reflexo? **A)** zero. **B)** 40 min. `app/docs/CORTES.md:4989`. Caso sintético [nao verificado].
- **Pergunta 2:** folga, batidas 22–00, sem decisão. Mostrar **A)** 120 min de FT pendentes ou **B)** os mesmos 120 min, identificando separadamente os 120 noturnos? O adicional noturno efetivo já é devido nas duas opções. `app/docs/CORTES.md:1036`, `app/ponto/calculador/he_diaria.py:77-79`. Caso sintético [nao verificado].
- Afetados: trabalhadores em folga comum. Quantidade em produção [nao verificado].
- **Raiz:** pode sair preservando a resposta atual, com os atributos de reflexo e parcela noturna da FT disponíveis. `app/ponto/calculador/he_diaria.py:119`, `app/ponto/calculador/ajustes_semanais.py:120`.

### D4 — Adicional do excedente exclusivamente semanal na CCT

- **Nenhuma responde para toda CCT.** `app/docs/CORTES.md:4995-5003`.
- PR000251, cláusula 37, trata da compensação e dos limites da jornada. PR000573, cláusula 9, remete os adicionais à legislação vigente. O percentual mínimo de 50% está documentado, sem imposição do degrau de 120 minutos. `app/docs/LEIS.md:997,1023`, `app/ponto/calculador/periodo.py:163-170`.
- O corte de 31/12 mantém o degrau diário e define a unidade e seleção do excedente semanal, sem estabelecer sua classe. `app/docs/CORTES.md:4995,4997-5003`.
- Há precedente escrito de HE50 na régua semanal de 44 horas, atribuído a Ronald e ao advogado em 29/07. Seu alcance à nova regra semanal convencional permanece sem resposta expressa. `app/ponto/motor_calculo_v2.py:3583-3586,3624-3647`, `app/ponto/tests/test_regua_excedente.py:76-79`.
- Motor novo: calcula a quantidade, mas deixa a classe convencional indeterminada e as rubricas mensais em dúvida. `app/ponto/calculador/ajustes_semanais.py:96-114`, `app/ponto/calculador/fechamento.py:88-95`.
- **Pergunta:** carga de 42h, seg–sex 08–17 com pausa 12–13, sábado 08–13:15 com pausa 10–10:15, batidas nos marcos e decisões autorizadas. Das 45h trabalhadas, sobram 180 min semanais. **A)** 180 a 50%. **B)** 120 a 50% e 60 a 100%. `app/docs/CORTES.md:4995,5003`. Caso sintético [nao verificado].
- Afetados: empregados em CCT com excedente exclusivamente semanal, fora das exclusões 12x36 e SDF. Quantidade [nao verificado]. `app/docs/CORTES.md:5001-5002`.
- **Raiz:** pode sair conservando a classe indeterminada. A resposta posterior classifica os trechos semanais já selecionados. `app/ponto/calculador/ajustes_semanais.py:98-114`.

### D5 — Trabalho recusado acima da carga semanal na base do horista

- **Nenhuma responde à fronteira da carga semanal.** `app/docs/CORTES.md:4989,5003`.
- L-097 determina que a saída tardia continua trabalhada, independentemente da decisão da extra. O corte de 31/12 determina o descanso pelas horas normais e exige decisão para pagar HE. Nenhum explicita a classificação normal do excedente recusado. `app/docs/LEIS.md:117`, `app/docs/CORTES.md:4989,5003`.
- L-093 limita descontos de pontualidade pelo trabalho efetivo. Seu objeto é a pontualidade. `app/docs/LEIS.md:113`.
- Motor novo: mantém o trabalho e impede o pagamento da extra recusada, mas desconta o excedente semanal bruto da base normal. `app/ponto/calculador/ajustes_semanais.py:96-114,161`.
- **Pergunta:** horista, carga 2.520 min, cinco dias de grade 08–17 com pausa 12–13. Um dia sai às 20h, com os 180 minutos recusados. Dos 2.580 trabalhados, 60 ultrapassam a carga. **A)** descanso de 430 min, incluindo o trabalho recusado. **B)** 420 min, excluindo o excedente bruto. O motor dá B. `app/ponto/calculador/ajustes_semanais.py:161`. Caso sintético [nao verificado].
- Afetados: horistas com trabalho recusado acima da carga semanal. Quantidade [nao verificado].
- **Raiz:** pode sair guardando B. A resposta altera a participação dos trechos recusados na base normal. `app/ponto/calculador/ajustes_semanais.py:161`.

**Conclusão:** as quatro lacunas podem permanecer com as respostas atuais identificadas enquanto se constrói a lista única. D1 tem resposta escrita e deve respeitá-la. A separação entre espera, retenção semanal e classificação remuneratória permite corrigir os cinco defeitos da tabela independentemente dessas escolhas. `app/ponto/calculador/he_diaria.py:170-180`, `app/ponto/calculador/noturno.py:107-120`, `app/ponto/calculador/ajustes_semanais.py:31-40,161`.

Originais das convenções em `app/docs/cct` indisponíveis. Conferência convencional limitada ao catálogo de `app/docs/LEIS.md:968-1065`. Incidência em produção e execução dos testes [nao verificado].

## 02/01 12:11 · sessao d6d58fc3d46a · O280 · leitura · origem=Code

RESUMO: achado 4 do novo, 9 do velho | proximo: decidir a origem dos 60 min e fechar d/e | onde: app/ponto/tests/test_o280_bateria_da_lei.py:3764

## 1. Os 13 casos de falha esperada

Contei **13 decoradores executáveis**. Há 15 ocorrências de `unittest.expectedFailure`, duas delas explicativas, nas linhas 50 e 1351. O pino cobra a resposta da lei e tem um gêmeo que caracteriza o defeito. `app/ponto/tests/test_o280_bateria_da_lei.py:50-65`

Referências abreviadas: **B** = `app/ponto/tests/test_o280_bateria_da_lei.py`, **C/** = `app/ponto/calculador/`, **T/** = `app/ponto/tests/`.

`rodar` chama `motor_calculo_v2.get_motor().calcular_mes()`; `v3` e `v3c` chamam o velho e depois `periodo.reler()`. A porta independente mais recente é `fechar_mes_v3`. B:145-172,1307-1314,3704-3719,4924-4946; C/fechamento.py:120-141.

Veredictos abaixo por leitura. Execução dos testes e números individuais na produção [nao verificado]. [nao verificado]

| Teste | Resposta da regra | Quem falha | Novo independente | Destino | [nao verificado]
|---|---|---|---|---|
| `test_F2b_PINADO_o_intervalo_de_15_min_da_faixa_4h_6h_e_suprimido` | 15 min de piso, respeitado o cadastro | VELHO, `rodar` | Faixa implementada, origem do 60 pendente | sai na 13. B:1420; C/intrajornada.py:30-37 |
| `test_F10h_INTERVALO_a_pausa_entre_pares_nao_e_suprimida` | Trabalho 660, intra 0, dobra 660 | VELHO, `rodar` | Sim, se reconhecida a mesma jornada | sai na 13. B:1748; C/intrajornada.py:26-29; C/he_diaria.py:110 |
| `test_F10h_PINADO_a_cauda_do_feriado_leva_a_prorrogacao_da_jornada` | Noturno 480/548,57, dobra 660, HE noturna 480 | VELHO, `rodar` | Prorrogação pela jornada implementada | sai na 13. B:1762; C/noturno.py:16-38 |
| `test_F7g_PINADO_a_prorrogacao_e_da_jornada_nao_do_turno_pareado` | Trabalho 660, noturno 480/548,57 | VELHO, `rodar` | Sim, por identidade da jornada; pode haver dois blocos | sai na 13. B:1997; C/noturno.py:63-76 |
| `test_F7c_PINADO_o_mesmo_dia_no_12x36_paga_a_pausa_como_trabalho` | Trabalho 270, pausa 60, HE 0 | VELHO, `rodar` | Sim, caso equivalente escrito | sai na 13. B:2169,3722-3744; T/test_v3_intrajornada_julgada.py:121-122 |
| `test_A6_PINADO_o_par_alem_do_teto_do_dia_NAO_fecha` | Pino antigo cobra zero aberto; lei vigente manda 1.020 min fechados com aviso | VELHO, `rodar` | Sim, pela lei vigente | sai na 13, corrigindo a expectativa. B:2373,6576; app/docs/CORTES.md:1042 |
| `test_C6c_PINADO_a_lei_pede_que_o_dia_pague_660` | 660 trabalhados, turno fechado pela saída posicional | VELHO, `rodar` | Fecho posicional disponível; fixture exata [nao verificado] | sai na 13. B:3422; C/dia_e_pares.py:34-40; app/ponto/turnos.py:1067-1075 |
| `test_v3_F2b_PINADO_a_faixa_de_4h_6h_espera_a_DECISAO_DE_CADASTRO` | 15 ou maior cadastro | NOVO, `v3/reler` | Aritmética pronta; definição do cadastro pendente | do novo. B:3764; T/test_v3_intrajornada_julgada.py:76-88 |
| `test_v3_F7e_PINADO_o_descanso_que_HOUVE_nao_se_indeniza` | Trabalho 630, descanso 30, intra 30, HE 120 | NOVO, `v3/reler` | Gozo e indenização corrigidos; HE exata [nao verificado] | do novo. B:3962; T/test_v3_he_diaria_dos_julgados.py:121-125 |
| `test_v3_B_I28_PINADO_o_minuto_fora_do_marco_nao_gera_HE` | HE50 zero | NOVO, `v3c/reler` | Recorte dos dois pares pelo dia correto implementado | do novo. B:5457,6754; C/pausa_janela.py:109-120 |
| `test_v3_B_B27_PINADO_a_ordem_da_lista_nao_muda_o_dia` | As 24 ordens dão 540 min e um mesmo dia | NOVO, `v3c/reler` | Sim, ordena a entrada; há teste de inversão | do novo. B:5558,6659-6660; C/dia_e_pares.py:22-27 |
| `test_FN2_os_diurnos_que_saem_sao_os_do_DIA_antes_do_noturno_de_qualquer_par` | Trabalho 530, intra 420, HE100 e HE100 noturna 110 | VELHO, `rodar` | Desconto diurno primeiro implementado; fixture integral [nao verificado] | sai na 13. B:6432; C/he_diaria.py:26-34,110 |
| `test_FD6_12x36_o_suprimido_maior_que_o_par_sai_da_dobra_do_DIA` | Trabalho 520, intra 420, dobra 100 | VELHO, `rodar` | Desconto sobre a jornada implementado; fixture integral [nao verificado] | sai na 13. B:6461; C/he_diaria.py:110 |

## 2. Lei dos quatro casos do novo

- **F2b:** INTRA-4H-A-6H-INDENIZA, de 13/10, já manda `max(cadastro, piso)` e tolerância de 10 minutos. A fatia 6 tem testes de 360 minutos com cadastro zero → 15, cadastro 60 → 60. `app/docs/PROMPTS.md:1221`; `app/docs/BACKLOG.md:1775`; T/test_v3_intrajornada_julgada.py:76-88.
- **F7e:** L-031/L-032 e o corte das seis horas respondem à continuidade da jornada e ao descanso efetivamente gozado. `app/docs/LEIS.md:79-82`; `app/docs/CORTES.md:3640`.
- **I28:** L-097 responde HE zero fora do marco sem autorização; L-085 determina o dia da jornada. `app/docs/LEIS.md:117,119`.
- **B27:** propriedade P3, independência da ordem das batidas. B:5559-5585; `CLAUDE.md:39-45`.

**Uma pergunta de lei, atingindo um dos quatro casos do novo e seu gêmeo velho.** Os 60 minutos que vieram automaticamente do modelo devem contar como cadastro para O270, ou somente uma duração efetivamente declarada pelo responsável? B:3768-3785; `app/docs/BACKLOG.md:1775`.

Onde nasce o 60:

- Modelo: `TipoEscala.intervalo_duracao_min`, `default=60`. `app/escala/models.py:168`.
- Migration: adicionou o campo com esse mesmo default. `app/escala/migrations/0018_escala_universal_intervalo.py:13-17`.
- Formulário: criar com campo vazio grava 60, editar vazio conserva o valor, digitar zero declara zero. `app/templates/escala/wizard_tipo_escala.html:96-100`.
- Escritor: só substitui a duração quando recebe dígitos. Portanto 60 digitado e 60 herdado chegam ao mesmo campo com o mesmo valor. `app/escala/services/cadastro_tipo.py:243-251`.

Uma janela fixa tem marcos que comprovam a duração. Para duração sem horário, seria necessário registro explícito da origem ou confirmação pelo administrador. A identificação retrospectiva de todos os 60 digitados está [nao verificado]. `app/ponto/juiz_batida.py:152-160`; `app/escala/services/cadastro_tipo.py:329-338,401-425`.

**Outra atualização já decidida:** F7g e F10h têm resposta expressa de Ronald desde 07/11, com prorrogação na mesma jornada. `app/docs/PROMPTS.md:1937`.

## 3. Justificativa aprovada — fatia 10

**Resolve parcialmente. Ainda entra na fatia pequena.**

A lei manda abonar `max(0, previsto − trabalho do dia)`, inclusive no esqueci-saída aprovado sem saída informada. `app/docs/CORTES.md:922`.

- B09: 480 previstos − 120 trabalhados = **360 abonados**, falta e descontos zero. T/test_v3_lavratura_dia.py:66-71.
- Col428, 25/09: 660 − 589 = **71 abonados**. A fórmula existe no novo; reprodução integral [nao verificado]. T/test_v3_justificativa_ate_previsto.py:84-99,113-118; C/lavratura_dia.py:60-87.
- Col789, 11/10: 440 − 0 = **440 abonados**. O novo ainda deixa abono indeterminado quando a saída está aberta. Seu teste B09 aberto afirma expressamente `trabalho=None, abono=None`. T/test_v3_justificativa_ate_previsto.py:60-82,102-111; T/test_v3_lavratura_dia.py:71.

Falta aproveitar a dispensa efetivamente aprovada na ata e somar os pares confirmados para calcular o saldo abonável, inclusive quando não existe par fechado. Preservar o tratamento pendente/rejeitado e as demais dúvidas. C/pontualidade.py:51-57,126-153; C/lavratura_dia.py:59-87; `app/escala/services/leitor_celula.py:134-145`.

Estimativa **8–15 linhas de produto e 15–25 de teste** [nao verificado]. A soma mensal já consome o abono diário. C/fechamento.py:58,114.

## 4. Segunda pausa

**O defeito está localizado.**

- `app/escala/utils.py:2395-2425` lê apenas `hii/hfi` da primeira pausa. As portas antigas do novo ainda usam essa função. C/periodo.py:515-522; C/alimentacao.py:643.
- O cadastro da porta nova já conhece todas as pausas e calcula a duração declarada pelo bruto menos previsto. C/cadastro.py:73-83.
- O defeito remanescente está no `any(batidas)`, que impede examinar a pausa ausente, e na fonte única `batida`, que esconde essa ausência. C/pausa_janela.py:77-94,107-108.
- A intrajornada acaba tratando a diferença inteira como supressão indenizável mesmo com a escala desmarcada. C/intrajornada.py:48-60. Ambas as pendências estão registradas em `app/docs/BACKLOG.md:3597`.

**Menor desenho:** usar os papéis da ata já julgados para identificar qual pausa ocorreu, distinguindo pausa curta de pausa ausente. Havendo segunda pausa faltante e flag False, emitir dúvida específica e reter a diferença de indenização e HE. Com flag True, manter a conta do suprimido. Reutilizar a autoridade atual, sem alterar `escala/utils.py`. `app/ponto/juiz_batida.py:225-274,321-392`; C/intrajornada.py:74-95; `app/docs/LEIS.md:79-80`.

Casos de teste propostos, usando o cadastro existente de 08–19, pausas 12–13 e 16–16:15, previsto 585. B:1219-1225,6731. [nao verificado]

| Caso | Resposta pela L-031 |
|---|---|
| Ambas batidas | Trabalho 585, intra 0, HE 0 |
| Só primeira, marcada | Trabalho 600, intra 15, HE 0 |
| Só segunda, marcada | Trabalho 645, intra 60, HE 0 |
| Uma ausente, desmarcada | Dúvida sobre a pausa ausente, sem afirmar pagamento por ela |
| Uma batida curta e outra ausente | Distinguir a supressão conhecida da ausência em dúvida |
| Uma pausa única de 60, batida de 60/20/50 | Indeniza respectivamente 0/40/0, qualquer flag |

Lastro dos casos: `app/docs/LEIS.md:79-80`; T/test_v3_intrajornada_julgada.py:90-119; C/intrajornada.py:89-95.

Estimativa **18–30 linhas de produto e 35–55 de teste** [nao verificado]. Com a justificativa, subtotal de 26–45 e 50–80 linhas [nao verificado], ainda sujeito ao item (3)c dentro do teto conjunto do aval x_1. [nao verificado]

Col221 é o caso indicado no anexo x_1(3)e. Horários, dias atingidos e minutos individuais [nao verificado].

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

_3613 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
