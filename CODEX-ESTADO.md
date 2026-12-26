# CODEX-ESTADO

> Ultima resposta processada: **26/12/2026 17:05** · publicado em **26/12/2026 17:08** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 26/12 17:05 · sessao 36f23baff581 · ESMERIL-DA-FABRICA · verificador · origem=Code

RESUMO: achado | bloqueia 0 | fila 5 | commit 3e8bec9eb8af280f210d9ad3e3d0f3cfe9c2f1d4 | proximo: juncao com a main, suite inteira, bateria de host, leitura final, pouso e semana de uma porta | onde: bin/tentativa.py:135

## 1. Bloqueio anterior — curado

A primeira coleta da porta fixa seu código. `None` representa exclusivamente a ausência dessa coleta. Após a atribuição, nenhuma passagem posterior pelo laço pode alterar o código. `bin/tentativa.py:124–137`.

| Ordem das coletas | Retorno do pai |
|---|---:|
| Porta 1, PID reutilizado sai 0 | 1 |
| Porta 0, PID reutilizado sai 1 | 0 |
| Órfão de outro PID sai antes da porta | Código da porta |
| Porta 90, PID reutilizado sai 0 | 90 |
| Porta nunca coletada pelo laço | 90 |

Os cinco resultados decorrem de `bin/tentativa.py:128–137`. Enquanto a porta original ainda pode ser coletada, seu PID continua reservado. A reutilização posterior à coleta encontra o código já fixado.

Não encontrei outra ordem normal de coleta capaz de trocar o código da porta. A reprodução com reutilização real de PID é relatada no aval. A prova desta volta usa a substituição de `waitpid`. `x_3_avais.txt:2–6`, `bin/tests/test_tentativa.sh:285–298`.

## 2. Regressões da cura

| Situação | Resultado |
|---|---|
| Porta sai 90 normalmente | Pai devolve 90. Fechamento íntegro com esse código produz estado vermelho. `bin/tentativa.py:91–121,128–137`. |
| Porta morre isoladamente por sinal | Pai converte o sinal em `128+sinal`. C20 confere KILL → 137. `bin/tentativa.py:136–137`, `bin/tests/test_tentativa.sh:284`. |
| Porta sai 75 | Continua `sem vez`, com rc 75 no lançador. `bin/tests/test_tentativa.sh:199–202`. |
| Stop, TERM ou KILL antes do nascimento da porta | Se atingirem o pai, fechamento por sinal e vermelho. Sem fechamento, `sem fim`. Ensaio específico nesse instante [nao verificado]. `bin/tentativa.py:73–121,124–127`. |
| Stop, TERM ou KILL com a porta viva | C2 e C3 conferem vermelho e fim por TERM. O ensaio específico de KILL nessa fase [nao verificado]. `bin/tests/test_tentativa.sh:169–181`. |
| Stop, TERM ou KILL depois da coleta da porta, com filho vivo | C16 exige rc 90, vermelho e fim cru por sinal nos três ramos. `bin/tests/test_tentativa.sh:161–178,248`. |
| Tempo estourado com descendente vivo | C9 exige `timeout/killed/TERM`, rc 90 e vermelho. `bin/tests/test_tentativa.sh:213–217`. |
| OOM após a coleta da porta | C18 exige rc 90, vermelho e `oom-kill`. `bin/tests/test_tentativa.sh:258–261`. |
| OOM antes do nascimento, na porta ou no próprio pai | A política de parada e a regra do verde permanecem iguais. Vítima, fechamento e código exato em cada instante [nao verificado]. `bin/tentativa.py:73–96,157–160`. |
| Intervenção quando todos já terminaram | Se o pai concluiu normalmente em 0 antes da intervenção, o verde é legítimo. Se a intervenção determinar seu fim por sinal, será vermelho quando registrado. O desempate na VM [nao verificado]. `bin/tentativa.py:73–75,131–137`. |

A cura mantém o retorno normal condicionado a `ChildProcessError`. Um descendente que nunca termina continua podendo segurar o verbo `pai` direto. Na unidade existe o teto de execução e a fase de parada de 60 segundos. Nenhuma dessas condições mudou nesta volta. `bin/tentativa.py:124–137,157–158`, `x_6_so_esta_volta.patch:5–21`.

Matar deliberadamente apenas o filho continua no buraco **13**. Pista e contêiner sobrevivente continuam nos buracos **4 e 5**. `x_2_desenho.md:214–229`.

## 3. C20 e C7

**C20 prova a origem pelo motivo certo.** Percorre `main()` → `pai()` diretamente, sem lançar unidade, sem `sudo` e sem precisar fabricar uma reutilização real de PID. O primeiro status vem de uma porta real. A segunda resposta usa seu mesmo PID e status zero. `bin/tests/test_tentativa.sh:285–295`, `bin/tentativa.py:203–207`.

As duas respostas precisam ser consumidas. Se o pai retornar após a primeira ou a segunda entrega do gerador, `gi_frame` ainda existe e o ensaio devolve 2. O terceiro pedido chega ao `waitpid` real, que encerra o gerador por ausência de filhos. O teste também exige stderr vazio, impedindo que uma exceção com traceback e rc 1 passe pelo resultado esperado. `bin/tests/test_tentativa.sh:39–43,289–298`.

Há uma limitação nos subcasos com retorno esperado 90. Se a primeira espera real já encontrar ausência de filhos, o gerador encerra sem entregar status e pode satisfazer esse retorno. O subcaso principal, com retorno esperado 1, falharia nessa situação. A implementação lida mantém o `Popen` vivo e fixa o primeiro status recebido. `bin/tests/test_tentativa.sh:285–298`, `bin/tentativa.py:127–137`.

O RED contra o código guardado e o P7 apresentam exatamente `rc esperado 1, veio 0`. `x_4_provas.txt:12,31,78`.

**C7 entrega a segunda prova do aval.** A porta falsa sai 1 dentro da unidade. O teste exige simultaneamente: [nao verificado]

- rc 1 do lançador;
- estado `vermelho`, com rc 1 da consulta;
- duas linhas no registro;
- fechamento `exit-code/exited/1`.

`bin/tests/test_tentativa.sh:45–75,199–205`.

### Bateria e dispensas

C20 está entre os seis casos executados antes da verificação obrigatória do barramento. Os 14 casos dependentes de systemd aparecem integralmente na linha `DISPENSADOS`. O coletor da bateria preserva essa linha no resumo verde. `bin/tests/test_tentativa.sh:300–310`, `bin/suite_impacto_host.sh:75–90`.

**Ressalva na prova fornecida:** a seção denominada “a bateria sem o systemd” contém os mesmos 20 verdes da VM e nenhuma linha `DISPENSADOS`. Essa saída não corresponde ao ramo sem barramento do código. A execução efetivamente sem barramento fica **[nao verificado]**. `x_4_provas.txt:55–76`, `bin/tests/test_tentativa.sh:301–310`.

A inclusão de C20 na bateria está entregue pelo código. A prova da bateria completa pertence ao próximo passo autorizado. `x_3_avais.txt:6,8–9` e emenda, itens (2) e (3).

## 4. Teto e força dos casos anteriores

| Arquivo | Contagem conferida | Teto |
|---|---:|---:|
| `bin/tentativa.py:221` | 221 | 225 |
| `bin/tests/test_tentativa.sh:310` | 310 | 310 |

O código ganhou uma linha. O selo ganhou vinte. As alterações são o novo caso, sua seleção, sua integração na bateria e o reforço de C7. Nenhuma asserção anterior foi removida ou afrouxada nesta volta. `x_6_so_esta_volta.patch:5–73`.

Os 19 casos anteriores e C20 aparecem verdes na prova da VM. `x_4_provas.txt:33–54`.

Permanecem as limitações anteriores de C2/C3 quanto ao nascimento da porta, de C9 quanto à prova explícita da coleta da porta e de C17 quanto à distinção entre fim do pai e fim do cgroup. A margem do teto de 53 segundos sob carga também permanece [nao verificado]. `bin/tests/test_tentativa.sh:4–5,52–65,169–181,213–217,249–257`.

## 5. Escopo

O diff desta volta apresenta somente `bin/tentativa.py` e `bin/tests/test_tentativa.sh`. O diff inteiro de pouso também contém o coletor da dispensa e seu teste, provenientes das voltas anteriores. `x_6_so_esta_volta.patch:1–73`, `x_1_diff.patch`, `bin/suite_impacto_host.sh:75–90`, `bin/tests/test_suite_impacto.py:761–789`.

A unidade criada é transitória, com `--collect`. A busca na cópia encontrou referências ao registro e ao supervisor concentradas na implementação, no selo e no coletor da sua dispensa. Nenhuma ligação operacional nova foi encontrada. `bin/tentativa.py:16–17,154–163`, `bin/tests/test_tentativa.sh:123–145`, `bin/suite_impacto_host.sh:75–78`.

A comparação independente dos objetos Git com `b60bd3341` está [nao verificado]. A cópia disponível veio sem o repositório Git. A comparação desta volta se sustenta em x_6 e no conteúdo conferido dos arquivos.

## 6. Os 25 defeitos plantados

O anexo contabiliza 19 defeitos de código e seis de teste ou integração. Todos aparecem mortos. A tabela distingue o motivo demonstrado pelo diagnóstico. `x_4_provas.txt:2–31`. [nao verificado]

| Defeito | Motivo da queda | Onde |
|---|---|---|
| T1 | Modo VM aceitando falta de barramento | `test_tentativa.sh:303–308` |
| T2 | Falta da dispensa ou de um dos seis verdes | `test_tentativa.sh:302–305` |
| T3 | C10 falho aceito como verde | `test_tentativa.sh:99–104,300–302` | [nao verificado]
| I1 | Dispensa de outro selo incluída | `test_suite_impacto.py:767–781` |
| I2 | Ordem ou composição incorreta do resumo | `test_suite_impacto.py:781` |
| I3 | Dispensa após o resumo final | `suite_impacto_host.sh:88–90` |
| M1 | Resultado inválido aceito como verde | `test_tentativa.sh:85–86,116–120` | [nao verificado]
| M2 | Forma inválida aceita como verde | `test_tentativa.sh:85–86,116–120` | [nao verificado]
| M3 | Código inválido aceito como verde | `test_tentativa.sh:85–86,116–120` | [nao verificado]
| M4 | Unidade ausente com abertura classificada incorretamente | `test_tentativa.sh:182–187` |
| M5 | Porta executada sem abertura gravada | `test_tentativa.sh:99–104` |
| M6 | TERM produzindo rc 0 | `test_tentativa.sh:169–180` |
| M7 | Código 75 perdendo `sem vez` | `test_tentativa.sh:199–202` |
| M8 | Morte do esperador impedindo o fechamento verde posterior | `test_tentativa.sh:206–212` | [nao verificado]
| M9 | Argumento secreto exposto no diário | `test_tentativa.sh:218–232` |
| N1 | Fechamento órfão aceito como verde | `test_tentativa.sh:92,116–120` | [nao verificado]
| N2 | Campo duplicado aceito como verde | `test_tentativa.sh:93,116–120` | [nao verificado]
| N3 | Abertura duplicada aceita como verde | `test_tentativa.sh:92,116–120` | [nao verificado]
| P1 | Stop após coleta da porta produzindo rc 0 | `test_tentativa.sh:161–178,248` |
| P2 | OOM produzindo rc 0 | `test_tentativa.sh:258–261` |
| P3 | Saída 255 perdida, retornando 90 | `test_tentativa.sh:263–267` |
| P4 | Stop após coleta da porta produzindo rc 0 | `test_tentativa.sh:161–178,248` |
| P5 | Stop após coleta da porta produzindo rc 0 | `test_tentativa.sh:161–178,248` |
| P6 | Saída 1 perdida, retornando 0 | `test_tentativa.sh:263–267` |
| P7 | Segunda coleta sobrescrevendo o código 1 | `test_tentativa.sh:285–298` |

As mensagens de M1–M3, N1–N3 e P7 identificam diretamente a condição violada. P1, P4 e P5 apresentam o mesmo diagnóstico. A alteração exata de cada mutante, sua aplicação individual e a distinção entre esses três estão [nao verificado], pois x_4 fornece resultados e mensagens, sem os respectivos patches.

### Defeito que escaparia

Uma trava escrita como `and not codigo` aceitaria sobrescrever a primeira coleta quando a porta saísse 0. C20 exercita reutilização após 1 e 90, mas seu caso de saída 0 tem somente a coleta real. Portanto, uma sequência **0 → 1** com PID reutilizado escaparia desse ensaio.

O código entregue usa corretamente `codigo is None`, que fecha essa sequência. A lacuna de cobertura fica na fila dos selos. A execução desse mutante adicional está [nao verificado]. `bin/tentativa.py:135–137`, `bin/tests/test_tentativa.sh:282–298`.

Também falta um ensaio determinístico em que um órfão de PID diferente seja coletado antes da porta. A comparação de PID no código cobre essa ordem. `bin/tentativa.py:131–137`.

## 7. Fila — cinco itens mantidos

Nenhum item anterior se tornou bloqueio pela alteração desta volta. O bloqueio da reutilização de PID foi curado e a prova pendente do pouso recebeu prazo explícito no novo aval. `CLAUDE.md:166–174`, `x_3_avais.txt:5–10`. [nao verificado]

1. **Leitores do registro.** Vocabulário dos códigos 2, 3 e 137, diferença entre resultado da unidade e código, limite do censo literal. O código 71 permanece no buraco **12**. Registro forjado permanece nos **10 e 11**. `bin/tentativa.py:83–121`, `bin/volta_intermediaria.sh:8–13`, `x_2_desenho.md:214–229`.
2. **Selos do ESMERIL.** Limitações anteriores, cobertura de 0 → 1, coleta anterior de órfão e inconsistência da transcrição sem barramento. `bin/tests/test_tentativa.sh:4–5,169–181,213–217,254–298`, `x_4_provas.txt:55–76`.
3. **Isolamento da volta e da inteira.** Descendência fora da unidade, pistas e contêineres, buracos **4 e 5**. `bin/tentativa.py:157–158`, `x_2_desenho.md:218–219`.
4. **Exposição da porta.** Ambiente selecionado e diagnósticos em falhas de lançamento. C11 cobre o argumento secreto em uma execução bem-sucedida. `bin/tentativa.py:154–163,215–217`, `bin/tests/test_tentativa.sh:218–232`.
5. **RUNNER-ORQUESTRADOR.** Semana de uma porta depois do pouso e os demais portões do aval. `app/docs/CORTES.md:827–831`, `x_3_avais.txt:10–11`.

## Próximo

Seguir a precedência da emenda das 16:57, aguardar a GAVETA na condição autorizada e executar a junção com a main, suite inteira, bateria de host, leitura final Opus com APROVA-DIFF e pouso próprio. A volta do meio foi dispensada. A semana de uma porta começa depois do pouso. A execução dessas etapas está [nao verificado]. `x_3_avais.txt:8–10` e emenda, itens (1)–(5). [nao verificado]

Leitura exclusivamente estática, com as provas da VM fornecidas. Uma janela de leitura de 146 linhas excedeu o limite solicitado de aproximadamente 120. `bin/tests/test_tentativa.sh:1–146`.

## 26/12 17:01 · sessao 07812121e09d · ESMERIL-DA-FABRICA · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 9 | proximo: verificador sobre 3e8bec9eb, respeitada a vez da VM | onde: x_1_aval.txt:5
ITENS: 1 verde | 2 verde | 3 verde | 4 verde | 5 verde | 6 verde [nao verificado]

**DIVERGENCIA**

Nenhuma regra viva contrariada sem dispensa expressa. O corte do Ronald vale como ordem nos seus limites (CLAUDE.md:212-215).

**OBSERVACAO**

1. **Item (1).** Fatia 1 do sigilo → GAVETA → registro → Haiku. Obra encerrada, estacionada em lei ou `!`, ou devolvida ao Ronald libera a seguinte. Confere com CLAUDE.md:191-198 e .claude/skills/fila-e-dossie/SKILL.md:12-13. Dependência real de código continua valendo (:35).

2. **Item (2).** Pode rodar o verificador já, com x_5, assim que houver disponibilidade conforme o item (1). A exigência anterior de ruff, volta e bateria está integralmente abrangida pela dispensa (CLAUDE.md:150-154; app/docs/CORTES.md:848-849). A inteira antes do **opus final** continua obrigatória (.claude/skills/cura-e-selos/SKILL.md:50-54).

3. **Item (3).** PROVA-POR-ENTRADA exige que a bateria de pre-opus e pouso «roda tudo, sempre» (app/docs/CORTES.md:1039). A bateria única integral satisfaz essa exigência. A reutilização na mesma árvore está expressamente autorizada pelo novo corte. O pouso próprio satisfaz a L-105 (app/docs/LEIS.md:133).

4. **Item (3).** Se a junção mudar a árvore, repetir também os casos da VM e os defeitos plantados pertinentes, conforme x_3:8 e app/docs/CORTES.md:1605,1685. Certificar a inteira com motivo de pouso, conferir os arquivos contra a candidata e obter APROVA-DIFF do diff efetivo (.claude/skills/suite-e-pistas/SKILL.md:46; .claude/skills/raias-e-pouso/SKILL.md:41-42; .claude/skills/codex-e-agentes/SKILL.md:28-34).

5. **Itens (4) e (5).** O retorno da REGRA DO TETO está confirmado: três baterias caíram dividindo a VM (app/docs/CORTES.md:1462,1469). Largada com carga de 1 min <5, VM exclusiva até o rc, uma repetição por queda de teto, com os números registrados (x_4, TXT-ECONOMIA-PRODUTO-V2).

6. **Itens (4) e (5).** Se sigilo ou GAVETA precisarem da VM antes da largada da bateria, têm precedência. Durante a bateria, esperam o rc; depois retomam a prioridade. O sigilo pronto pousa antes do registro. Entrada de código autorizada exige refazer suite e bateria uma vez, dentro das mesmas três horas. A segunda queda de infra, prazo vencido ou virada do dia devolve o registro ao Ronald (x_1_aval.txt:4,7-8). O ensaio do dia continua exigível (.claude/skills/raias-e-pouso/SKILL.md:18).

7. **Item (6).** A exceção temporal do Haiku está escrita: antes da janela conserva a vez, inclusive de pouso se estiver pronto. Durante a janela, construção nas pistas segue. Não encontrei ordem viva incompatível e não dispensada. DUAS-RESPOSTAS preserva a ordem anterior das telas; as outras três predecessoras da GAVETA já pousaram (app/docs/CORTES.md:2093,2192; app/docs/BACKLOG.md:3053,3057,3060).

8. **Proibido e Pronto.** Compatíveis com o escopo literal e o rito do pouso (CLAUDE.md:31-34; app/docs/CORTES.md:1688-1689). A exceção documental conserva a L-106 (app/docs/LEIS.md:134). Registrar o início da semana e medir o primeiro efeito real antes de marcar o instrumento FEITO (.claude/skills/raias-e-pouso/SKILL.md:68-72).

9. **Conferência numérica.** Bate: hash 3e8bec9eb, rc=0 às 15:50:19, colhido às 15:52, 20/20 casos, 19+6=25 defeitos, 221/225 e 310/310 linhas, ruff=0. A linha do sigilo às 16:13 também bate (x_5, prova_reg6/r.rc:1; RELATO:24088,24106).

**NAO VERIFICADO**

- Registro dos cinco avais recentes de 26/12 ausentes do CORTES da cópia, considerados pelos anexos fornecidos. [nao verificado]
- Conteúdo integral da candidata, execução original da prova da VM, disponibilidade atual da VM e futuros recibos de pouso. [nao verificado] [nao verificado]

## 26/12 17:00 · sessao e9b102bcec83 · CHAMADO-INTERNO-NA-GAVETA-DO-COLAB · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 9 | proximo: abrir fatia 2 na vez do A5 | onde: app/chamados/services/pergunta_no_app.py:145

**DIVERGENCIA**

Nenhuma. O corte resolve integralmente o A2, inclusive a restrição anterior sobre as chaves de `/api/me/`. CLAUDE.md:211-215; app/docs/CORTES.md:1875-1882; x_1_aval.txt:1.

**OBSERVACAO**

1. A conta de chamados não lidos é única nos dois kernels. app/chamados/services/pergunta_no_app.py:145-161; app/api/views.py:323-327; app/api/views_core.py:309-313.
2. Responder DP mantém precedência e conta independente. O Pronto sobre desaparecer a bolinha refere-se à bolinha vermelha, na ausência de perguntas pendentes. app/chamados/services/pergunta_no_app.py:143-156.
3. O GET de chamados do app conta mensagens não lidas por chamado separadamente. app/api/views.py:1112-1137.
4. Meu Atendimento conta chamados não lidos por aba e total; os cartões também verificam mensagens individualmente. app/chamados/views.py:698-745; app/templates/chamados/partials/_card_atendimento.html:53-61.
5. O painel administrativo lê a mesma bolinha. Sua aba Mensagens tem outra soma; a Central conta mensagens do colaborador para o DP. app/colaboradores/views.py:1166-1170; app/templates/colaboradores/partials/painel_colaborador.html:39,196; app/chamados/services/painel.py:364-371.
6. Dashboard atual e Android 35 exibem Avisos pela conta de perguntas; Chamados segue sem número. O template antigo ainda referencia `chamados_nao_lidos`. app/core/views.py:253-273; app/api/painel_do_app.py:49-50; app/templates/core/dashboard_colaborador.html:90-91.
7. O context processor conta fila de chamados, com autoridade própria dessa finalidade. app/core/context_processors.py:59-90,185-189.
8. IMPACTO confere com o anexo, 41 chamados de 40 pessoas, portanto até 40 colabs. A alteração restrita tem 0 min e nenhuma competência. x_4_nao_lidos_por_motivo.md:11; app/chamados/services/pergunta_no_app.py:145-161.
9. Proibido e Pronto cabem juntos na fatia 2, preservando o universo dos comuns e reutilizando a exclusão dos internos. A vez do A5 é válida. app/chamados/services/janela_colab.py:30-37; CLAUDE.md:211-215; x_2_aval_que_este_responde.txt:6-9.

**NAO VERIFICADO**

- Produção, quantidade efetiva de bolinhas vermelhas afetadas, código nativo, vagas e cruzamentos das cópias vivas. [nao verificado]
- Registro dos dois cortes de 26/12 à tarde na cópia. Considerados pelos anexos fornecidos. [nao verificado]

## 26/12 16:57 · sessao c7341a67e07c · CHAMADO-INTERNO-NA-GAVETA-DO-COLAB · construtor · origem=Code

RESUMO: verde | bloqueia 0 | proximo: Code certificar recorte e mutantes | onde: app/chamados/views.py:248

- Detalhe por ticket volta a ter o redirecionamento local como primeiro `if`, preservando a recusa 404. `app/chamados/views.py:253`.
- Detalhe local passa a classe ao `get_object_or_404` para gestores e o universo do titular para os demais. `app/chamados/views.py:389`.
- Teste novo cobre os seis módulos internos e chamados comuns, exigindo 404, ausência de gravação e nenhuma chamada ao GLPI. `app/chamados/tests/test_chamado_interno_colab.py:185`.
- Mutantes propostos: substituir o universo filtrado pelo queryset irrestrito no detalhe por ticket e pela classe irrestrita no detalhe local. A morte dos mutantes está [nao verificado].
- Os dois testes vizinhos permanecem intactos. `app/core/tests/test_selo_volta_ao_contexto.py:608`, `app/ponto/tests/test_saida_noturna_c48_sem_banco.py:243`.
- Sintaxe conferida em memória e diff restrito aos dois arquivos autorizados. Suíte e caso 4389 pela porta real [nao verificado]. [nao verificado]

LEI-AKITA: origem=app/chamados/services/janela_colab.py:49, testemunha=universo acessível ao titular, RED=app/chamados/tests/test_chamado_interno_colab.py:185, quem-mais-le=app/chamados/views.py:251,390, juizes novos=0, padrao=juiz unico.

## 26/12 16:45 · sessao 72b43bb89b8c · PWA-CIRCULO-TEXTO-INTERVALO · verificador · origem=Code

RESUMO: achado | bloqueia 0 | fila 2 | commit d641278ccefdd3a7bf6d86e991a7a67357b1b9d0 | proximo: conferir fonte ampliada | onde: app/core/tests/test_circulo_de_bater_geometria.py:22

**1. Caso de origem**

- A cura limita o texto a 104 px, centraliza e preserva a fonte de 15 px e o círculo de 132 px. `app/templates/core/dashboard_colaborador_v2.html:32-38`
- As três frases possíveis estão cobertas nas larguras de 360 e 412 px, nas duas telas. A execução fornecida passou. `app/ponto/services/tela_de_bater.py:29-33` · `x_4_testes_e_defeitos.txt:1`

**2. Regressões**

- O diff preserva destino do clique, nome acessível, cores e autoridade do texto. `app/templates/core/dashboard_colaborador_v2.html:31-38`
- A aparência no aplicativo nativo permanece [nao verificado].

**3. Qualidade do teste** [nao verificado]

- Mede geometria real no Chromium, com os quatro cantos de cada linha dentro do raio útil. `app/core/tests/test_circulo_de_bater_geometria.py:27-43,121-131`
- RED e mutantes de centralização, fonte menor e linha única falharam. As mensagens individuais das falhas estão [nao verificado]. `x_4_testes_e_defeitos.txt:2-7`
- O relógio das views está fixado. `app/core/tests/test_circulo_de_bater_geometria.py:98-103`
- **Fila 1:** a sonda varia a família tipográfica, mas não amplia a fonte nem confirma qual fonte foi efetivamente utilizada. Também não verifica visibilidade ou recorte por ancestrais. `app/core/tests/test_circulo_de_bater_geometria.py:22-55`

**4. Leis e demais leitores**

- Nenhuma nova infração às LEIS-UI identificada no diff. A autoridade única do texto continua preservada. `app/docs/LEIS-UI.md:23-29` · `app/ponto/services/tela_de_bater.py:29-33`
- O segundo template foi medido e passou. Ambos estendem literalmente `base.html`. `app/templates/ponto/bater_ponto_v2.html:1,116` · `app/templates/core/dashboard_colaborador_v2.html:1` · `x_4_testes_e_defeitos.txt:1`
- **Fila 2:** infração preexistente à L10 pelos emojis de câmera e localização, fora do círculo. `app/docs/LEIS-UI.md:120-121` · `app/templates/ponto/bater_ponto_v2.html:90,98`

Hash conferido independentemente [nao verificado]. A cópia não contém metadados Git acessíveis. Nenhum teste foi reexecutado. [nao verificado]

## 26/12 16:44 · sessao 3f70af30fe67 · CHAMADO-INTERNO-NA-GAVETA-DO-COLAB · construtor · origem=Code

RESUMO: achado | bloqueia 0 | proximo: Code executar RED-CERTO, mutantes e suite | onde: app/chamados/services/janela_colab.py:49

**Decisões implementadas**

- Autoridade única `chamados_do_colab`, reutilizando `MODULOS_INTERNOS`, inclusive na lista de trabalho. `app/chamados/services/janela_colab.py:49`
- Gaveta, total e filtros de datas respeitam o universo permitido, inclusive para titular gestor. `app/chamados/views_arquivar.py:208`
- Detalhes local e por ticket recusam internos com 404, antes do redirecionamento ou da gravação. `app/chamados/views.py:253,393`
- Mensagem por ticket e lista parcial respeitam o mesmo filtro. `app/chamados/views.py:310,346`
- Anexo exige acesso ao chamado pelo titular comum, preservando a autorização administrativa `ver_relatorios`. `app/relatorios/views.py:1093`
- Dez testes novos com relógio fixo, os seis módulos, controles comuns antigos e arquivados. Os três testes anteriores foram preservados. `app/chamados/tests/test_chamado_interno_colab.py:47,69`

**Mutantes para o Code**

| Mutante | Teste que deve rejeitá-lo | [nao verificado]
|---|---|
| Remover a exclusão em `chamados_do_colab` | `test_lista_de_trabalho_preserva_janela_silencio_ordem_e_consultas_e_gaveta_so_comuns` — linha 328 |
| Restaurar consulta crua na gaveta | `test_gaveta_html_total_e_datas_so_comuns_tambem_para_titular_gestor` — linha 131 |
| Restaurar consulta crua no detalhe local | `test_detalhe_local_get_e_post_404_sem_mensagem_nem_estado_gravado` — linha 138 |
| Restaurar consulta crua no detalhe por ticket | Testes das linhas 155 e 183 | [nao verificado]
| Restaurar consulta crua na mensagem por ticket | Teste da linha 196 | [nao verificado]
| Restaurar consulta crua na lista parcial | Teste da linha 215 | [nao verificado]
| Restaurar consulta crua no anexo | Teste da linha 235 | [nao verificado]

Todos os testes citados estão em `app/chamados/tests/test_chamado_interno_colab.py`. RED, mutantes e controles administrativos em execução [nao verificado].

**Censo adicional**

- A verificação pública de autenticidade por hash apresenta metadados do PDF. O alcance por titulares de chamados internos está [nao verificado]. `app/chamados/views.py:1293`, `app/templates/chamados/verificar_pdf.html:37`

**Entrega**

Sintaxe Python e `git diff --check` conferidos. Ruff indisponível localmente. Suíte, caso 4389 e resultado em produção [nao verificado]. [nao verificado]

LEI-AKITA: origem=app/chamados/services/janela_colab.py:49, testemunha=chamados_do_colab, RED=app/chamados/tests/test_chamado_interno_colab.py:69, quem-mais-le=x_2 seção 2, juizes novos=0, padrao=juiz unico.

## 26/12 16:43 · sessao 66a6c7dcea68 · HAIKU-OPERADOR-PERGUNTA · construtor · origem=Code

RESUMO: verde | proximo: Code conferir RED, mutantes e suíte; leitura final do Opus | onde: app/core/views_ia.py:947

- **B01:** Desempate limitado aos candidatos oferecidos, com visibilidade revalidada e prioridade da ação explícita. RED em `app/core/tests/test_ia_catalogo_chat.py:258,288,733`. Mutantes propostos: retornar `None` na recusa, remover o limite das referências ou inverter a prioridade da ação.
- **B02:** Histórico restaurado ao envio, com retirada individual das perguntas do catálogo. RED em `app/core/tests/test_smoke_clique_ia_perguntar.py:218,284,327,384,406`. Mutantes propostos: atrasar a gravação, remover perguntas pelo texto ou descartar erros gerais.
- **B04:** Parâmetros canônicos preservados na recusa parcial do arquivo. RED em `app/core/tests/test_ia_catalogo_arquivo.py:552`. Mutante proposto: retirar `guardado=True`.
- **B05:** Ausências calculadas pelo dia da resposta, inclusive com período explícito. RED em `app/core/tests/test_ia_catalogo_arquivo.py:144`. Mutante proposto: voltar a usar o dia do clique.
- **B07:** As quatro menções de anexo preservam as ações. Pedidos efetivos de relatório mantêm a precedência. Matriz integral em `app/core/tests/test_ia_catalogo_chat.py:616`. Mutantes propostos: retirar a exclusão das menções ou eliminar a exceção do relatório.

As tabelas de verbos e gatilhos conferem com x_4, inclusive na ordem. `app/core/intake.py:145,167`.

**Resultado após a cura:** sintaxe Python conferida por AST. RED, verde funcional, mutantes e suíte [nao verificado], conforme o rito reservado ao Code e ao Opus. [nao verificado]

## 26/12 16:37 · sessao ba2efb229854 · CHAMADOS-NAO-LIDO-FORA-DA-TELA · leitura · origem=Code

RESUMO: verde | proximo: construir depois da A2, da LISTA e da fatia 1 da velocidade, teto de 2 voltas | onde: app/chamados/services/pergunta_no_app.py:145

# CONTRATO — CHAMADOS-NAO-LIDO-FORA-DA-TELA

## 1. RESULTADO

- A gaveta Arquivados mostra primeiro os chamados com mensagem nova escrita pelo DP, de qualquer data. `app/chamados/views_arquivar.py:197` — x_1_aval.txt, item B.
- Abrir a conversa marca suas mensagens como lidas. `app/chamados/services/nota.py:126`
- O ícone Chamados no aplicativo e na PWA mostra quantas conversas ainda precisam ser lidas. `app/api/painel_do_app.py:50`, `app/templates/core/dashboard_colaborador_v2.html:82`
- Cada conversa lida reduz o número até zero. Mensagens automáticas e históricos de autoria indeterminada ficam disponíveis para consulta. `app/chamados/models.py:1887` — x_1_aval.txt, item B.

## 2. O NÚMERO

**Fonte única:** ampliar a conta existente em `projecao_do_app`, reutilizando o universo do titular entregue pela A1. Unidade de contagem = chamado distinto com pelo menos uma mensagem humana do DP, escrita após o pouso, ainda não lida. `app/chamados/services/pergunta_no_app.py:131-161`, `app/chamados/services/janela_colab.py:49`

Hoje exige `VIVOS`. Pelo aval B, retirar essa restrição: encerrados, arquivados e antigos acessíveis também contam quando satisfazem o predicado. Encerrar uma conversa não equivale a lê-la. `app/chamados/catalogo/motor.py:24-31`, `app/chamados/services/pergunta_no_app.py:145`

| Leitor | Hoje | Contrato |
|---|---|---|
| App 34 e iPhone | Chaves antigas de `/api/me/` | Exposição condicionada ao caminho comprovado até a gaveta. `app/docs/CORTES.md:1875` |
| App 35 | Chamados com número zero | Número único em `painel`. `app/api/painel_do_app.py:50` |
| PWA | Ícone sem número | Mesmo número recebido pela view. `app/core/views.py:253`, `app/templates/core/dashboard_colaborador_v2.html:82` |
| `/api/me/` | Projeção comum | Mesma autoridade nos dois kernels. `app/api/views.py:323`, `app/api/views_core.py:309` |
| Painel do colaborador | Badge com prioridade para perguntas | Preserva apresentação e prioridade, lendo a conta corrigida. `app/colaboradores/views.py:1169`, `app/templates/colaboradores/partials/painel_colaborador.html:195` |
| Abas de Chamados | Contagem própria | Leem subconjuntos da mesma seleção de não lidos. `app/chamados/views.py:698-745` |

O badge administrativo é de outra finalidade, alimentado pela fila de decisão. `app/core/context_processors.py:185`, `app/templates/base.html:173`

**Gaveta:** seção superior com todos os não lidos elegíveis, inclusive os da lista corrente. A busca por datas e o limite atual de 50 aplicam-se ao histórico de consulta, garantindo acesso a todos os marcados. `app/chamados/views_arquivar.py:207-220`

**Com ticket:** conta pelas mensagens locais de `FollowupChamado`. Corrigir o link da gaveta, que hoje aponta sempre para `detalhe_local`, cuja consulta exige ausência de ticket. Abrir pelo detalhe GLPI e apresentar as mensagens locais do titular, pois hoje esse detalhe carrega os followups do GLPI. `app/templates/chamados/partials/_meus_arquivados.html:29`, `app/chamados/views.py:270-297,396`

**Encerrado:** abre no detalhe correspondente, local ou GLPI, e pode ser lido sem reabertura. `app/chamados/views.py:247,392,586`

Impacto informado em x_2: 273 chamados fora da lista, 194 pessoas, sendo 173 antigos, 59 arquivados e 41 internos. Quantidade efetiva de mensagens humanas e número após o pouso [nao verificado]. [nao verificado]

## 3. CARIMBO DE LIDO

O GET `/api/chamados/v2/` seleciona os chamados da janela, mas carimba todas as mensagens do colaborador antes de montar a resposta. `app/api/views.py:1006,1031,1113`

Contrato:

- Materializar a resposta e recolher os IDs das mensagens efetivamente serializadas.
- Carimbar exclusivamente esses IDs, pelo escritor `nota.marcar_lidas`, com a guarda do titular herdada da A2.
- Devolver na mesma resposta `chamados_nao_lidos` calculado após o carimbo. Os campos por cartão conservam a informação de novidade da fotografia entregue.
- Mensagem gravada concorrentemente após a fotografia permanece não lida. `app/api/views.py:1113-1175`, `app/chamados/services/nota.py:126-133`

**Versões e caminho até a gaveta:**

- Android 35 entra pela página `/chamados/meu-atendimento/`, cujo botão Arquivados abre a gaveta. `app/api/painel_do_app.py:50`, `app/templates/chamados/meu_atendimento.html:45`
- A API atende uma tela nativa de Chamados. A versão 34 efetivamente chamar `/api/chamados/v2/`, e o iPhone chamar essa mesma porta, estão [nao verificado]. `app/api/views.py:1033`
- Existe a ponte autenticada para ambos chegarem à página web: `/api/webview/token/`, com `next=/chamados/meu-atendimento/`, seguida de `/webview/entrar/`. `app/api/views.py:2996-3022`, `app/core/views.py:1241-1259`
- A existência de botão ou navegação utilizável nessa direção nos dois binários antigos está [nao verificado].
- Para cliente legado sem percurso comprovado, suprimir o número de mensagens nas chaves de apresentação legadas, usando zero no campo numérico e preservando o badge de perguntas. É supressão de apresentação da conta única. O app 35 recebe a conta pelo `painel`. `app/docs/CORTES.md:1781,1874-1877`, `app/api/views.py:368-383`

A supressão precisa ser comprovada nas chaves efetivamente consumidas pelos clientes antigos. O código dos binários está fora desta cópia. `app/docs/CORTES.md:1781`

## 4. MENSAGEM NOVA DE CHAMADO JÁ VISTO

`chamLidos` guarda o ID do chamado permanentemente no navegador. Uma mensagem nova no mesmo chamado não produz ID novo. Além disso, o navegador registra o chamado como visto sem esperar o sucesso do POST. `app/templates/chamados/meu_atendimento.html:161-177`

Cura: retirar essa autoridade do `localStorage`. A fotografia das mensagens novas vem do servidor; a aba visível confirma os IDs das mensagens apresentadas. Repetição é idempotente. As portas unitária e em lote devem aceitar a fotografia de mensagens, restringida ao universo do titular, evitando carimbar mensagens que chegaram depois dela. `app/chamados/views.py:1245-1269`, `app/chamados/services/nota.py:126`

O cartão já apresenta mensagens novas fora da conversa recolhida. Seu marcador passa a ler o mesmo predicado da conta. `app/templates/chamados/partials/_card_atendimento.html:53-65`

## 5. ESCRITORES DE MENSAGEM DP/RH

Censo dos 18 sítios encontrados no código de produção:

| Escritor | Natureza |
|---|---|
| `app/chamados/views.py:1103` — mensagem rápida | Pessoa |
| `app/chamados/services/fio.py:1085` — resposta DP | Pessoa |
| `app/chamados/services/acoes_chamado.py:304` — resposta livre do gestor | Pessoa |
| `app/colaboradores/views.py:2355` — benefício avaliado | Pessoa quando há resposta digitada; sistema quando usa texto automático |
| `app/chamados/views_arquivar.py:49` — arquivamento | Sistema |
| `app/chamados/views_arquivar.py:100` — resgate | Sistema |
| `app/chamados/views.py:1588` — questionário reaberto | Sistema |
| `app/chamados/services/acoes_chamado.py:72` — exceção aprovada | Sistema |
| `app/chamados/services/acoes_chamado.py:229` — geofence autorizado | Sistema |
| `app/chamados/services/acoes_chamado.py:286` — geofence recusado | Sistema |
| `app/chamados/services/acoes_disputa.py:449` — horário corrigido | Sistema |
| `app/chamados/services/validacao.py:1090` — resposta recusada | Sistema |
| `app/chamados/services/disputa_emissao.py:2021` — recobrança | Sistema |
| `app/chamados/services/cobranca.py:185` — cobrança | Sistema |
| `app/chamados/views_cobrar.py:63` — cobrança push | Sistema |
| `app/chamados/views_cobrar.py:146` — cobrança push em massa | Sistema |
| `app/chamados/management/commands/arquivar_sem_dia_irrecuperavel.py:103` — arquivo em lote | Sistema |
| `app/chamados/management/commands/arquivar_competencia_encerrada.py:299` — arquivo em lote | Sistema |

Textos de registro automático continuam classificados como sistema mesmo quando incluem motivo informado pelo operador. A classificação deve nascer em cada chamada da porta única de escrita. `app/chamados/services/nota.py:75-103`

## 6. ESTADO E MARCA DO POUSO [nao verificado]

**Sim, uma migration.** Proposta de campo `origem_mensagem_dp` em `FollowupChamado`, com valores fechados `pessoa`, `sistema` e `NULL` para legado. `app/chamados/models.py:1887-1928`

- A migration deixa todos os registros históricos com `NULL`. Essa é a marca persistida da fronteira do pouso, sem data literal nem reescrita de mensagens. [nao verificado]
- A porta `anexar_ocorrencia` exige classificação explícita para toda nova nota `dp_rh`. O número entra em serviço quando os escritores atualizados estiverem ativos. `app/chamados/services/nota.py:75-103`
- Legado permanece consultável na gaveta, sem entrar no número, inclusive quando o chamado ainda estiver na lista corrente. `app/chamados/views_arquivar.py:207`
- `autor_user` pode ser nulo ou identificar quem disparou ação automática. `evento_chave` identifica deduplicação e pode faltar em notas automáticas. O argumento `tipo` hoje não é persistido. Nenhum deles resolve sozinho a autoria. `app/chamados/models.py:1896,1911`, `app/chamados/services/nota.py:86-101`
- Reutilizar `lido_colaborador_em` e o escritor existente. Zero estado adicional de leitura. `app/chamados/models.py:1899`, `app/chamados/services/nota.py:126`

## 7. RED PELAS PORTAS REAIS

| Porta e caso | Defeito a plantar |
|---|---|
| Gaveta → detalhe → dashboard: antigo com mais de 50 recentes, número 1 → 0 | Aplicar limite ou datas antes dos marcados. `app/chamados/views_arquivar.py:207-219` |
| `/api/me/` nos dois kernels, painel e PWA: duas mensagens no mesmo chamado, encerrado, arquivado e interno | Contar mensagens, restaurar `VIVOS` ou usar universo cru. `app/chamados/services/pergunta_no_app.py:145` |
| Detalhe de chamado com ticket, inclusive colisão entre PK local e ticket | Link local indevido ou carimbo de mensagem ausente da conversa. `app/chamados/views.py:247-297` |
| GET nativo: mensagem entregue, antiga fora da resposta e mensagem concorrente | Restaurar carimbo global ou carimbar por chamado inteiro. `app/api/views.py:1031,1113` |
| Navegador: ver chamado, receber segunda mensagem e abrir novamente; simular falha do POST | Restaurar `chamLidos` ou confirmar antes do sucesso. `app/templates/chamados/meu_atendimento.html:164-178` |
| Cada uma das 18 portas escritoras, com usuário DP autenticado | Classificar toda nota `dp_rh` como humana ou deduzir pelo texto. `app/chamados/services/nota.py:86-103` |
| Migration sobre histórico misto, seguida de nova resposta humana | Preencher legado como humano ou aceitar nova nota DP sem classificação. `app/chamados/models.py:1895-1917` |
| App legado sem caminho à gaveta e app 35 com caminho | Exibir número inalcançável ou perder o número do 35. `app/api/painel_do_app.py:50`, `app/docs/CORTES.md:1874` |

Controles obrigatórios: os seis módulos internos, outro titular, pergunta de Avisos ligada a interno e operação administrativa. `app/chamados/services/janela_colab.py:30-37`, `app/docs/CORTES.md:1882`

## 8. ARQUIVOS, DEPENDÊNCIAS E APETITE

- `janela_colab.py`, `views_arquivar.py`, `views.py`, `api/views.py`, `pergunta_no_app.py` e `acoes_chamado.py` cruzam A1/A2. Construir sobre a base já integrada, conforme x_1. `app/chamados/services/janela_colab.py:49`
- `fio.py` cruza a CENTRAL-DE-ACAO-GAVETA e é consumido pela LISTA. Alterar a declaração de autoria na porta de mensagem sobre a versão integrada. `app/docs/CORTES.md:2042-2047,2133`, `app/chamados/services/fio.py:1085`
- `models.py`, migration, `nota.py` e os escritores da seção 5 formam a alteração de estado. `app/core/portas.py:243`
- Os dois kernels da API, `painel_do_app.py`, `core/views.py`, templates dos ícones, gaveta, cartões e detalhe são os leitores a ajustar. `app/docs/CORTES.md:1874-1876`
- Interseção efetiva com diffs das demais cópias [nao verificado].

**Cabe em até duas voltas, como estimativa [nao verificado].** Uma fatia integrada. A primeira exclusão de escopo é habilitar o badge nos clientes legados sem navegação comprovada. O restante constitui o aceite obrigatório do B. Bloqueio na segunda volta retorna ao Ronald, conforme x_1.

Migration torna a obra mão única: RED antecedente, mutantes mortos, suite inteira, verificador Codex, opus final e APROVA-DIFF. `CLAUDE.md:163-177`, `.claude/skills/codex-e-agentes/SKILL.md:23-31`

**LEI-AKITA:** origem=`pergunta_no_app.py:145`, testemunha=universo A1, RED=seção 7, quem-mais-le=seções 2 e 8, juízes novos=0, padrão=juiz único/escritor único. `CLAUDE.md:63`, `app/docs/GLOSSARIO.md:12`

## 9. PERGUNTAS DE LEI PARA RONALD

**Zero.** O aval B resolve o alcance, a autoria e a condição de zerar. A migration e o tratamento compatível dos clientes são decisões técnicas. `.claude/skills/paradas-e-avais/SKILL.md:41-46`

Conferência do contrato contra as leis consultadas sem divergência identificada. A restauração do número emenda expressamente a suspensão anterior. `app/docs/CORTES.md:1874-1882`, `CLAUDE.md:203-208`

## 26/12 16:35 · sessao 4d9b5fa8332b · CHAMADO-INTERNO-NA-GAVETA-DO-COLAB · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 5 | proximo: registrar reconferencia e ABRE A1; B so contrato | onde: CLAUDE.md:239 [nao verificado]
ITENS: A1 verde | A2 fechada | A3 verde | A4 verde | A5 verde | B verde [nao verificado]

**DIVERGENCIA**

Nenhuma no escopo aberto. A divergencia de A2 permanece estacionada (anexo x_5_como_se_cumpre.txt:3-9).

**OBSERVACAO**

1. A1, isoladamente, preserva todas as chaves de `/api/me/`. A contagem e o badge independem de `janela_colab.py` (`app/chamados/services/pergunta_no_app.py:143-162`, `app/api/views.py:323-384`, `app/api/views_core.py:309-368`).
2. O corte anterior proibe mudar `chamados_visiveis_colab`. A1 autoriza expressamente sua refatoracao, preservando o universo da lista de trabalho (`app/docs/CORTES.md:1881`, anexo `x_1_aval.txt:5`, `CLAUDE.md:211-215`).
3. A frase ”o item sem divergencia segue” autoriza a separacao, mas o portao AVAL-CONFERIDO continua exigindo recibo valido desta reconferencia antes do construtor (`CLAUDE.md:239-242`, `bin/disjuntor.py:3395-3397`).
4. A3 e A4 seguem verdes. Preservam Avisos e os portoes de verificacao (`app/docs/CORTES.md:1882`, `CLAUDE.md:175-178`).
5. A5 e B seguem verdes. A prioridade foi expressamente alterada e o contrato de B permanece em leitura (anexo `x_1_aval.txt:9-10`, `CLAUDE.md:211-215`).

**NAO VERIFICADO**

- Recibo efetivamente gravado, vagas, diffs das outras copias e producao [nao verificado].

## 26/12 16:32 · sessao 7ec05afb18e8 · CHAMADO-INTERNO-NA-GAVETA-DO-COLAB · verificador · origem=Code

RESUMO: vermelho | divergencias 1 | observacoes 7 | proximo: ABRE fatia 1; devolver A2 ao Ronald | onde: app/chamados/services/pergunta_no_app.py:151
ITENS: A1 verde | A2 vermelho | A3 verde | A4 verde | A5 verde | B verde [nao verificado]

## DIVERGENCIA

- **A2 — A emenda de `/api/me/` precisa abranger também `chamados_badge`.** O aval diz “emenda so nisso o item (4)”. A regra vigente exige que as demais chaves conservem seus valores (`app/docs/CORTES.md:1875,1881`). Entretanto, `chamados_badge` deriva de `chamados_nao_lidos` e necessariamente muda quando a contagem diminui e não há perguntas pendentes (`app/chamados/services/pergunta_no_app.py:151-156`). O painel administrativo também lê essa projeção (`app/colaboradores/views.py:1169`). Preservar a contagem antiga ali contrariaria o juiz único (`CLAUDE.md:14-16`). A emenda precisa autorizar expressamente esse efeito.

## OBSERVACAO

1. **A1 pode começar imediatamente.** O corte tem autoridade para alterar escopo e ordem (`CLAUDE.md:211-215`). A dependência com a GAVETA está no tratamento administrativo de `processar_post_fio` (`app/docs/CORTES.md:2042,2047`).

2. **As portas de A1 existem.** Gaveta, detalhe local, detalhe por ticket, lista parcial, mensagem por ticket e anexo. A lista principal e o GET nativo já excluem internos. Na conferência das rotas, nenhuma porta adicional de leitura pelo titular foi localizada (`app/chamados/urls.py:13-38`, `app/relatorios/urls.py:27`, `app/api/views.py:1006`).

3. **A1 — cuidado com a fronteira.** O universo-base deve incluir os arquivados comuns. O filtro de silêncio pertence à lista de trabalho. A guarda por ticket deve anteceder também o redirecionamento local. Preserve a permissão específica do anexo, `ver_relatorios` (`app/chamados/services/janela_colab.py:69-72`, `app/chamados/views.py:248-267`, `app/relatorios/views.py:21-24,1090-1097`).

4. **A3 — a resposta permanece disponível.** Avisos consulta as perguntas independentemente dos chamados. As portas HTML e API respondem pela identidade e vitalidade da pergunta. A proteção dos chamados pode ser aplicada sem fechar essas portas (`app/chamados/views.py:652-658,1366-1402`, `app/api/views.py:2586-2604`). É exatamente o exigido pelo corte anterior (`app/docs/CORTES.md:1882`). A cobrança recebe texto de cadastro sem consultar o conteúdo da conversa (`app/comunicados/services.py:85-100`).

5. **A4 — APROVA-DIFF.** Sem `bin/`, migration ou pétrea, o juiz retorna `guardado=nenhum` e dispensa mecanicamente o recibo. A leitura final pelo opus continua exigida pelo novo aval, com a inteira verde e o caso de origem conferido (`bin/disjuntor.py:2601-2605,2664-2666,4937-4942`, `CLAUDE.md:46-49`).

6. **A5 — prioridade válida, respeitadas as travas.** O corte altera a ordem anterior. Continuam aplicáveis o teto de vagas, um run por banco, a exclusividade da bateria de host e a certificação da árvore que pousa (`CLAUDE.md:146-154,211-215`, `app/docs/CORTES.md:1462`, `.claude/skills/raias-e-pouso/SKILL.md:41-49`). Pouso próprio é compatível com o rito.

7. **B — o contrato é necessário.** A gaveta atualmente limita a 50 e aponta todos os registros ao detalhe local. `chamLidos` guarda IDs de chamados, e notas automáticas podem ter autoria `dp_rh`. São precisamente os pontos que o contrato precisa resolver antes de construir (`app/chamados/views_arquivar.py:218`, `app/templates/chamados/partials/_meus_arquivados.html:29`, `app/templates/chamados/meu_atendimento.html:164-177`, `app/chamados/views_arquivar.py:46-49`). A devolução do número está autorizada quando o colaborador puder zerá-lo (`app/docs/CORTES.md:1874,1880`).

## NAO VERIFICADO

- Diff das cópias vivas, disponibilidade efetiva das vagas e baterias.
- Percurso nativo da versão 34 e do iPhone.
- Medidas de produção e conteúdo individual dos chamados.
- Registros posteriores de 26/12 ausentes desta cópia, considerados conforme os anexos fornecidos.

Todos [nao verificado] independentemente.

## 26/12 16:29 · sessao e14125b33853 · CENTRAL-DE-ACAO-GAVETA · construtor · origem=Code

RESUMO: achado | proximo: Code conferir a premissa de D-2 e certificar a suite | onde: app/chamados/services/acoes_chamado.py:24

- **D-1 — Feito.** Os dois imports retornaram ao topo (`fio.py:234`).
- **D-2 — Feito, com achado.** Mantidos os imports locais (`fio.py:946-947`) e `_ac_geo.MODULOS_GPS` (`fio.py:919`). A constante nasce nesta obra (`acoes_chamado.py:24`) e está ausente no commit informado de produção, `49a1e6b1`.
- **D-3 — Varredura.** Nenhum outro import tardio de produção pede símbolo novo. Há um em teste (`test_resolver_atos.py:577`), excluído pelo selo (`bin/import_tardio_contra_o_ar.py:166`). O import do topo não fecha ciclo de inicialização (`acoes_chamado.py:342-373`).

**Selo isolado** (`bin/tests/test_import_tardio_contra_o_ar.sh:23-44`).

- RED na BASE, 2 acusados.
- Após a cura, rc 0, **OK e MORDE**, 6900 imports tardios, zero acusados.
- Mutante descrito em `fio.py:234`: retirar os dois nomes do topo e restituir os imports locais, reproduzindo o RED da BASE.

Suite e comportamento em execução [nao verificado]. [nao verificado]

## 26/12 16:26 · sessao e2aa3054469b · HAIKU-OPERADOR-PERGUNTA · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 1 | proximo: registrar reconferencia verde e seguir ultima volta | onde: CLAUDE.md:238-241 [nao verificado]

## DIVERGENCIA

Nenhuma. D01 permanece resolvida. D02 foi corrigida sem ampliar nem encolher o aceite do Ronald. `CLAUDE.md:31,162-174`; `x_5_como_se_cumpre_o_item_8.txt:5-13`.

## OBSERVACAO

O item (2) corrigido abrange todas as respostas marcadas como catálogo, inclusive `catalogo_erro_transitorio` e `catalogo_pedido_ilegivel`, preservando o comportamento dos erros gerais. Nenhuma nova divergência na EXECUCAO. `x_1_aval.txt:6`; `x_5_como_se_cumpre_o_item_8.txt:13`; `app/core/views_ia.py:1055-1082`.

## NAO VERIFICADO

Implementação, novos REDs e recibo da reconferência pelo wrapper. [nao verificado]

## 26/12 16:20 · sessao 9932219cb317 · ESMERIL-DA-FABRICA · leitura · origem=Code

RESUMO: achado | bloqueia 0 | proximo: armar construtor atras do pouso do registro | onde: bin/acorda.py:215-245

# A. Desenho da fatia 1

### 1. Identidade

A identidade lógica deve reunir **obra, autorização do plano, SHA, geração, etapa e gatilho**. A sessão declara uma identidade imutável da autorização no plano. A ACORDA guarda essa identidade na reserva, junto de um `passo` exclusivo daquela reserva. (`bin/acorda.py:44-78,222-245`)

**Não precisa mudar `bin/tentativa.py`.** Basta reservar antecipadamente um `passo` como `orq-<uuid>` e passá-lo ao registro. A recuperação procura exatamente `(obra, passo)`, exige uma única abertura e verifica tipo, árvore e evidência. O identificador individual encontrado passa a integrar a trilha. O registro admite duas tentativas com o mesmo `passo`, portanto a unicidade precisa ser garantida pela ACORDA. (`x_3_registro_em_prova.py:138-162`)

### 2. Estados da reserva

Proposta de transições, fundamentada em `bin/acorda.py:215-245`, `bin/rc_sem_colher.py:351-410` e `x_3_registro_em_prova.py:44-121`.

| Trilha | Registro | ACORDA | Acorda? |
|---|---|---|---|
| Sem reserva | Desconhecida | Admitir e reservar | Não |
| Reservada | Desconhecida | Despachar sob exclusão da própria reserva, após reconferir ausência de abertura | Não |
| Reservada ou vinculada | Rodando | Vincular, se necessário, e esperar | Não |
| Reservada ou vinculada | Verde íntegro | Conferir identidade e aceite, encaminhar próximo passo autorizado | Não, se houver próximo passo despachável | [nao verificado]
| Reservada ou vinculada | Sem vez | Preservar 75 e reconsiderar pelo juiz do recurso | Se exigir decisão |
| Reservada ou vinculada | Vermelho | Publicar código e evidência | Sim |
| Reservada ou vinculada | Sem fim | Conciliar unidade e eventual recibo remoto; dúvida persistente vira divergência | Sim, se persistir |
| Vinculada | Desconhecida | Divergência, sem repetir | Sim |
| Sem reserva | Tentativa existente | Não adotar tentativa alheia | Sim, quando houver conflito com plano armado |
| Consumida | Mesmo verde íntegro | Reconhecer consumo anterior | Não | [nao verificado]
| Consumida | Qualquer estado contraditório | Divergência | Sim |

Para a volta, retirar o vencimento da reserva em `bin/rc_sem_colher.py:358-368`. Para os demais passos, conservar exatamente a regra atual.

### 3. Recuperação

| Instante da queda | Disco | Passagem seguinte |
|---|---|---|
| Antes da reserva | Plano autorizado | Admissão normal |
| Reserva antes da abertura | Reserva com identidade exclusiva | Executor serializado reconfere o registro antes de abrir |
| Abertura antes do vínculo | Reserva e `abriu` | Recupera a tentativa por igualdade de identificadores |
| Fechamento antes do consumo | Reserva e `fechou` | Confere resultado, publica recibo e retoma consumo |
| Consumo antes da confirmação do sucessor | Consumo e intenção duráveis | Reconcilia o despacho, sem repetir GO incerto |

A trava da reserva deve alcançar o lançador, inclusive na janela em que a ACORDA morre antes de confirmar GO. Ausência de abertura durante um lançamento ainda vivo não autoriza repetição. (`bin/acorda.py:195-212,218-245`; `x_3_registro_em_prova.py:138-162`)

### 4. Plano

Acrescentar ao `PROXIMO.md` uma declaração explícita `- volta:` com etapa, identidade da autorização, cópia, base, saída e teto. Ela identifica uma etapa de `lanca` ou da cadeia existente. A ACORDA chama a porta registrada com argumentos estruturados. Os leitores atuais do plano são a própria ACORDA, o juiz da espera e `colher_rc.py`. (`bin/acorda.py:34-105`; `bin/rc_sem_colher.py:343-349,376-410,548-560`; `bin/colher_rc.py:108-125`)

### 5. Consumo e espera

O juiz continua sendo `bin/rc_sem_colher.py`, especialmente `Acorda.consumiu`, `vai_consumir`, `colheu` e `main`. O consumo da volta passa a ser reconhecido pela identidade exata na trilha. (`bin/rc_sem_colher.py:386-410,883-926`)

A ACORDA publica o `r.rc` compatível, derivado do fechamento registrado e vinculado à tentativa, para conservar a espera única. É necessário porque a volta escreve `.log` e `.fim`, enquanto a espera pergunta novamente ao juiz quando aparece `.rc`. (`bin/volta_intermediaria.sh:105-110`; `bin/disjuntor.py:4035-4038`)

### 6. Persistência

**Cabe na trilha existente.** Acrescentar eventos próprios da volta ao TSV de sete colunas, com identidade, vínculo, resultado e consumo no campo de detalhe. Um escritor da trilha, a ACORDA, e leitores compartilhados. O registro conserva seus escritores próprios. (`bin/acorda.py:109-113,218-245`; `bin/rc_sem_colher.py:279-310`; `x_3_registro_em_prova.py:32-41,83-88`)

---

# B. Matriz de casos vermelhos

Os selos abaixo são destinos propostos. A falha indicada corresponde à leitura do código atual, sem execução de testes. [nao verificado] [nao verificado]

**Legenda:** A = `bin/tests/test_acorda.sh`, J = `bin/tests/test_rc_sem_colher.sh`, C = `bin/tests/test_colher_rc.sh`, T = `bin/tests/test_tentativa.sh` após o pouso.

| Caso | Montagem em raiz própria | Resultado exigido | Lacuna atual | Selo / systemd |
|---|---|---|---|---|
| B01 — Dois despachantes | Duas passagens simultâneas, mesmo plano de volta | Uma reserva válida, uma abertura, uma execução | A trava existente protege GO, mas não vincula tentativa registrada. `bin/acorda.py:218-245` | A / não |
| B02 — Queda antes da abertura | Matar após reserva, antes de GO, incluindo corrida com executor atrasado | Uma abertura total, recuperável pela reserva | Reserva atual expira em 180 s. `bin/rc_sem_colher.py:358-368` | A / não |
| B03 — Queda após abertura | Matar despachante antes de gravar vínculo, com unidade viva | Recuperar a tentativa original mesmo depois de 180 s | A trilha guarda PID e caminhos. `bin/acorda.py:242-245` | A / sim |
| B04 — Recibo órfão, antigo ou outra árvore | Plantar fechamento sem abertura, recibo de outra autorização, SHA diferente e `r.rc` anterior | Nenhum avanço, divergência identificada | `_passo` aceita existência de recibo e `_zero` lê o código. `bin/acorda.py:81-105` | A + J / não |
| B05 — Abertura sem fechamento | Registro com abertura; unidade viva, ausente e consulta indisponível | Distinguir rodando de sem fim; sem novo lançamento incerto | A ACORDA ainda não consulta `estado`. `bin/acorda.py:215-245`; `x_3_registro_em_prova.py:99-121` | A / sim, além do teste sintético |
| B06 — Duplicidade ou corrupção | Dois fechamentos, duas aberturas candidatas, linha truncada, campo duplicado | Impedir consumo e acordar por divergência | A ACORDA não lê a integridade do registro. `bin/acorda.py:227-245` | A + J / não |
| B07 — Código original | Porta sai 1 e deixa descendente que termina 0 | Fechamento e recibo continuam 1; nenhuma etapa seguinte | O executor atual descarta o RC recebido do titular. `bin/acorda.py:206-210` | A + T / sim |
| B08 — Cliente morto, pista possível | Saída contém host, ID e SHA do pedido; cliente local morre | Consultar o mesmo recibo; impedir repetição e verde inferido | A identificação remota existe na suite, mas inexiste reconciliação na ACORDA. `bin/suite.sh:669-678,716-782` | A / não, SSH simulado |
| B09 — Falta de vaga | Ocupar a lease real da fixture, depois liberá-la | Nada abre enquanto ocupada; abertura única quando admitida | O portão atual existe, mas falta integração da reserva da volta. `bin/acorda.py:147-192,239-245` | A / não |
| B10 — Sem vez e limite | Registro fecha 75, com controles 1, 3 e 71; decisão de limite entregue pelo juiz | Preservar falta de vez; nenhuma promoção a verde ou vermelho de prova | O caminho atual não interpreta o fechamento registrado. `bin/volta_intermediaria.sh:88-103`; `bin/acorda.py:206-210` | A + J / não |
| B11 — Colheita interrompida | Interromper antes e depois da publicação do recibo, do consumo e da publicação do próximo plano | Retomada idempotente, plano utilizável e consumo único | A colheita atual usa caminho e mtime. `bin/colher_rc.py:94-125,155-168` | A + C / não |
| B12 — Obra encerrada ou verificador bloqueado | Encerrar a obra durante a tentativa; armar sucessor interditado pelo juiz | Entregar decisão à sessão, preservar evidência e dependentes | A seleção da ACORDA percorre planos armados sem ligação ao resultado registrado. `bin/acorda.py:93-105,233-245`; `bin/rc_sem_colher.py:448-462,630-676` | A + J / não |
| B13 — Origem verde | Volta registrada verde e próximo passo mecânico já autorizado | Sucessor abre uma vez; espera real chega ao teto sem listar essa obra | A colheita atual depende de `LANCADO` e hora do `.rc`. `bin/rc_sem_colher.py:386-410` | A + J / não e confirmação na VM |
| B14 — Origem vermelha | Volta registrada fecha 1 durante a espera | A sessão acorda com tentativa, código e caminho da evidência; sucessor não abre | O registro não produz o `.rc` esperado pelo vigia. `bin/volta_intermediaria.sh:105-110`; `bin/disjuntor.py:4035-4038` | A + J / não e confirmação na VM |
| B15 — Pausa antes do despacho | Plano armado e `logs/acorda/pausada` presente | Zero aberturas e zero pedidos | O controle direto já existe; falta provar a porta registrada. `bin/acorda.py:218-221` | A / não |
| B16 — Pausa após despacho | Unidade iniciada, portão da pista ainda não chamado; pausar e testar também pausa seguida de soltura | Recusa 71, zero pedidos e zero fallback à VM | O controle direto já existe; a unidade precisa receber `ACORDA_GERACAO`. `bin/suite.sh:417-430,829-832` | A / sim |
| B17 — SHA fora do plano | Cópia com SHA diferente do autorizado, chamada pela unidade | Recusa 71, zero pedidos | A unidade só repassa variáveis explicitamente nomeadas. `bin/suite.sh:420-422`; `x_3_registro_em_prova.py:153-162` | A / sim |

B13–B14 correspondem às duas metades do CASO-DE-ORIGEM. B15–B17 correspondem aos três casos obrigatórios do item (5). (`x_1_aval.txt:3,8`)

## Particularidades que os casos precisam provar

- **Vaga durante a execução:** o titular atual mata o grupo executor se perder o pipe. A unidade do registro vive em outra sessão, portanto B03 precisa medir também a continuidade da lease durante a queda da ACORDA. A correção deve permanecer na ACORDA, usando o protocolo existente de admissão. (`bin/codex_admissao.py:148-165,295-306`; `bin/acorda.py:195-212`; `x_3_registro_em_prova.py:153-162`)
- **Espera realmente exercitada:** B13 e B14 precisam começar com a espera em curso, sem outro `.rc` recente que disfarce a falta de sinal da volta. (`bin/disjuntor.py:4035-4038`; `bin/tests/test_rc_sem_colher.sh:1079-1111`)
- **Pausa com trabalho em voo:** reconciliar e disponibilizar a colheita mesmo com a pausa presente. Hoje `_passagem` retorna imediatamente ao encontrá-la. (`bin/acorda.py:220-221`; `x_1_aval.txt:8`)
- **Fechamento duplicado:** a classificação textual de `estado` pode ser `vermelho` quando há dois fechamentos. O consumidor deve reconhecer a duplicidade como divergência. (`x_3_registro_em_prova.py:65-75,91-121`)
- **Censo do registro:** o C15 de x_4 rejeita leitores novos de `registro.jsonl`. Seu inventário precisa passar a admitir exclusivamente o leitor contratado, conservando o caso que pega leitor clandestino. (`x_4_teste_do_registro.sh:120-148`)
- **Regressões obrigatórias:** os selos `test_suite_pista_c16.sh`, de recibo e coleta, e `test_suite_rota_pista.sh`, de rota, trava e recusa, permanecem verdes. (`bin/tests/test_suite_pista_c16.sh:190-284`; `bin/tests/test_suite_rota_pista.sh:674-714`)

O limite de uso do Codex permanece sob seu juiz. Nesta fatia, B10 prova a preservação da decisão recebida, sem construir um classificador de cota. (`x_1_aval.txt:11`; `bin/volta_intermediaria.sh:94-103`)

---

# C. Defeitos plantados

Proposta de **20 defeitos**, cada qual retirando uma regra da construção. Os resultados da aplicação dos mutantes estão [nao verificado].

| Nº | Defeito plantado | Caso que pega |
|---:|---|---|
| 1 | Retirar a exclusão entre despachantes | B01 |
| 2 | Gravar a reserva depois do GO | B02 |
| 3 | Autorizar repetição quando passam 180 s | B03 |
| 4 | Reabrir quando existe lançador ainda entre reserva e abertura | B02 |
| 5 | Vincular pelo horário ou somente pela obra | B04 |
| 6 | Aceitar tentativa de outro SHA | B04 |
| 7 | Aceitar fechamento sem abertura | B04 |
| 8 | Tratar unidade viva como sem fim apta a repetição | B05 |
| 9 | Aceitar dois fechamentos | B06 |
| 10 | Aceitar registro parcialmente ilegível | B06 |
| 11 | Usar retorno do lançador ou do último descendente como verde | B07 | [nao verificado]
| 12 | Liberar a lease enquanto a unidade continua viva após queda da ACORDA | B03 |
| 13 | Repetir pedido remoto sem consultar o ID aceito | B08 |
| 14 | Despachar sem admissão | B09 |
| 15 | Transformar 75 em sucesso ou vermelho de prova | B10 |
| 16 | Consumir novamente após interrupção | B11 |
| 17 | Avançar após encerramento ou bloqueio | B12 |
| 18 | Calar vermelho ou acordar verde já consumido | B13–B14 | [nao verificado]
| 19 | Ignorar pausa ou omitir `ACORDA_GERACAO` | B15–B16 |
| 20 | Omitir `ACORDA_SHA` | B17 |

Âncoras das regras atacadas: `bin/acorda.py:93-113,147-245`; `bin/rc_sem_colher.py:287-410`; `bin/colher_rc.py:137-168`; `bin/suite.sh:417-430,669-782`; `x_3_registro_em_prova.py:44-162`.

---

# D. Tamanho

Estimativa de linhas novas ou alteradas, sem contar releitura de linhas intactas. [nao verificado]

| Arquivo | Código | Teste | [nao verificado]
|---|---:|---:|
| `bin/acorda.py` | 180–230 | — |
| `bin/rc_sem_colher.py` | 140–190 | — |
| `bin/colher_rc.py` | 15–35 | — |
| `bin/tests/test_acorda.sh` | — | 230–300 |
| `bin/tests/test_rc_sem_colher.sh` | — | 120–170 |
| `bin/tests/test_colher_rc.sh` | — | 60–90 |
| `bin/tests/test_tentativa.sh` | — | 15–25 |
| **Total** | **335–455** | **425–585** |

**Cabe em duas voltas, como orçamento de construção.** [nao verificado]

- Volta 1: casos vermelhos, implementação integral da porta e seus selos, inclusive consumo pela espera.
- Volta 2: cura dos bloqueios confirmados pelo verificador e repetição dos portões.

O ponto de maior risco é a duração da lease sob queda entre GO e confirmação. Se a prova demonstrar que a solução exige mudar o titular, a fronteira a devolver é `bin/codex_admissao.py:148-165,295-306`. Se não for possível despertar pela publicação do recibo existente, a fronteira é `bin/disjuntor.py:4035-4038`. Nenhuma dessas alterações integra o pedido. (`x_1_aval.txt:5,8,10-11`)

---

# E. Pedido do construtor

```
leitores:
- bin/acorda.py:44-105,215-245 — plano, gatilho e despacho.
- bin/rc_sem_colher.py:229-276,287-410,548-560,630-676,883-926
  — trilha, plano, consumo e juiz da espera.
- bin/colher_rc.py:86-125,137-168 — publicação e colheita.
- bin/disjuntor.py:4025-4038,4268-4298 — espera única.
- bin/hook_stop_fila1.py:1732-1801 — juízes existentes.
- bin/rito.py:46-53,108 — leitor e porta de colheita.
- bin/suite.sh:417-430,560-575,669-782,825-835
  — geração, SHA, recibo remoto e recusa.
- bin/tentativa.py — interface do anexo x_3:44-121,138-168,
  reconferir na base pousada.

escritores:
- bin/acorda.py:109-113,218-245 — reserva, vínculo, resultado,
  projeção do recibo e consumo da volta.
- bin/colher_rc.py:66-84,155-168 — PROXIMO e marca V6.
- bin/pausar.sh:33-41,74-91 — pausa e geração.
- bin/codex_pergunta.sh:646-675 — plano legado.
- bin/volta_intermediaria.sh:105-110 — log, fim e código da porta.
- x_3_registro_em_prova.py:32-41,83-88,138-168
  — abertura e fechamento da tentativa.

leis lidas:
- CLAUDE.md:162-178 — princípio, RED e portões.
- CLAUDE.md:292-310 — espera única.
- CLAUDE.md:344-357 — rito da pétrea.
- app/docs/CORTES.md:878-881 — orquestrador e fronteiras.
- app/docs/CORTES.md:1572-1588,1679-1692 — registro novo.
- .claude/skills/cura-e-selos/SKILL.md:13-57 — cura e selos.
- .claude/skills/codex-e-agentes/SKILL.md:22-23,43-70
  — construção, entrega, vaga e resumo.
- .claude/skills/fila-e-dossie/SKILL.md:32-36 — dossiê.
- .claude/skills/raias-e-pouso/SKILL.md:36-50 — cópia e pouso.
- x_1_aval.txt:3-13 — contrato aprovado e emendas.

decisoes:
- Identidade declarada no plano e reserva exclusiva, com passo
  reservado pelo chamador. bin/acorda.py:44-78,242-245;
  x_3_registro_em_prova.py:138-162.
- Persistência na trilha existente. bin/acorda.py:109-113.
- Consumo exato reconhecido pelo juiz da espera.
  bin/rc_sem_colher.py:386-410.
- Aproveitamento da admissão existente.
  bin/acorda.py:147-212.
- A espera recebe o resultado pela publicação do recibo convencional.
  bin/disjuntor.py:4035-4038.
- Pausa antes do despacho e pulso de geração até a pista.
  bin/pausar.sh:74-91; bin/suite.sh:417-430.

perguntas de lei: 0
```

**OBRA:** ESMERIL-DA-FABRICA  
**PAPEL:** construir  
**FATIA:** 1 — orquestrador, somente volta  
**BASE:** @H@  
**COPIA:** @W@

Objetivo aprovado pelo RUNNER-ORQUESTRADOR-DUAS-RESPOSTAS-2612-1550. A construção abre depois do pouso do registro, em vaga livre, sobre a main daquele dia. O pouso espera a semana aprovada. Teto de duas voltas de construção. (`x_1_aval.txt:4-5,9-10`) [nao verificado]

### Arquivos autorizados

- `bin/acorda.py`
- `bin/rc_sem_colher.py`
- `bin/colher_rc.py`
- `bin/tests/test_acorda.sh`
- `bin/tests/test_rc_sem_colher.sh`
- `bin/tests/test_colher_rc.sh`
- `bin/tests/test_tentativa.sh`, exclusivamente para atualizar o censo C15 e provar os leitores autorizados.

Fronteiras fundamentadas em `bin/acorda.py:215-245`, `bin/rc_sem_colher.py:351-410`, `bin/colher_rc.py:137-168` e `x_4_teste_do_registro.sh:120-148`.

### Ordem do trabalho

1. Reconferir a interface de `bin/tentativa.py` da base @H@ contra x_3 e x_4. Conferir as leis e o censo de leitores e escritores. (`.claude/skills/cura-e-selos/SKILL.md:13-34`)
2. Escrever e demonstrar os casos vermelhos pelo motivo certo, começando por B13 e B14, o CASO-DE-ORIGEM. (`CLAUDE.md:162-178`; `x_1_aval.txt:3`)
3. Introduzir a declaração explícita da volta no plano e a identidade durável da reserva. Conservar o comportamento dos planos legados. (`bin/acorda.py:34-105`)
4. Reservar sob `lanca.lock`. Usar um `passo` exclusivo, persistido antes de GO. Serializar a abertura por reserva, reconferindo o registro dentro dessa exclusão. (`bin/acorda.py:218-245`; `x_3_registro_em_prova.py:138-162`)
5. Despachar pela admissão existente, usando a interface equivalente a `tentativa.py lanca --obra ... --passo ... --tipo volta --arvore ... --teto ... --env ACORDA_GERACAO --env ACORDA_SHA -- <copia> <base> <saida>`. O `--pasta` deve apontar para a raiz da porta autorizada. (`bin/acorda.py:147-212,238-245`; `bin/volta_intermediaria.sh:35-42`; `x_3_registro_em_prova.py:138-162`)
6. Recuperar reserva, unidade e fechamento sem correlação temporal. Em caso de retorno ambíguo da pista, consultar o host e ID aceitos pela porta existente. Sem prova conclusiva, entregar divergência. (`bin/suite.sh:669-782`; `x_3_registro_em_prova.py:99-121`)
7. Publicar o recibo da volta atomicamente, com identidade e evidência. Persistir o consumo e a intenção do sucessor antes de permitir seu despacho. Uma confirmação incerta de GO do sucessor exige reconciliação ou divergência. (`bin/colher_rc.py:66-84`; `bin/acorda.py:242-245`)
8. Integrar `Acorda.consumiu`, `vai_consumir`, `colheu` e os demais pontos necessários da mesma fotografia do juiz. Verde com sucessor consumido cala. Vermelho e divergência acordam com evidência, inclusive quando a volta produziu um fechamento sem `.rc` legado. (`bin/rc_sem_colher.py:229-276,386-410,487-501,883-926`)
9. Demonstrar todos os selos, defeitos plantados e controles legados, incluindo os testes de pausa e SHA através da unidade registrada. (`x_1_aval.txt:8,10`) [nao verificado]

A recuperação da volta não depende de o relógio passar de 180 s. A condição legada permanece nos demais passos. (`bin/rc_sem_colher.py:358-368`)

### Casos obrigatórios

- B01 — Dois despachantes, uma abertura.
- B02 — Queda após reserva e antes da abertura, incluindo corrida com lançador atrasado.
- B03 — Queda após abertura e antes do vínculo, com recuperação da unidade e continuidade da vaga.
- B04 — Recibo órfão, antigo, de outra autorização ou árvore.
- B05 — Aber

[truncado em 20000 de 23171 caracteres]

## 26/12 16:19 · sessao 481b43ab8791 · ESMERIL-DA-FABRICA · leitura · origem=Code

RESUMO: achado | proximo: Ronald autorizar a fatia 2 com o escopo abaixo | onde: bin/codex_pergunta.sh:1218-1242

# ESMERIL-DA-FABRICA — Brief da fatia 2

**Recomendo supervisionar o Codex por fora, conservando o wrapper e o Stop.** O registro novo consegue colher o término da unidade. A ACORDA precisa acrescentar a identidade da tarefa, interpretar a evidência e consultar os aceites existentes antes de avançar. (`x_3_registro_em_prova.py:124-168`, `bin/acorda.py:81-105,215-245`)

A construção permanece condicionada a novo aval do Ronald. A relevância da porta vem das 57 tarefas do Codex entre as 131 colheitas da amostra aproximada de 26/12. (`x_1_aval.txt:6-7`)

## 1. O caminho

Proposta de ampliar as portas admitidas por `tentativa.py`, lançando o wrapper da árvore viva sob a mesma supervisão externa da volta. (`x_3_registro_em_prova.py:17,138-162`)

| Papel | Caminho pelo registro |
|---|---|
| Leitura | ACORDA → registro → wrapper `CODEX_PAPEL=leitura` → cópia por hash → resposta. `bin/codex_pergunta.sh:914-939,1157-1160` |
| Censo | Mesmo caminho, com `CODEX_PAPEL=censo` e prova de espera existente. `bin/hook_stop_fila1.py:863-922` |
| Verificador | Mesmo caminho, com `CODEX_PAPEL=verificador` e identidade do laudo. `bin/codex_pergunta.sh:1246-1259` |
| Sonda | Mesmo caminho, passando pela preparação e raspagem dos dados antes do Codex. `bin/codex_pergunta.sh:940-955` |
| Construtor | Registro → wrapper `--construtor <wt>` → juiz do censo → admissão → titular da vaga → executor. `bin/codex_pergunta.sh:703-770`, `bin/codex_admissao.py:224-306` |

### O que o supervisor precisa preservar

- **Vaga:** o construtor tem a vaga e a worktree presas por descritores. O titular transmite os descritores ao executor por `pass_fds`. A ACORDA não deve tomar outra vaga de construtor para lançar essa porta. (`bin/codex_admissao.py:224-271,295-306`, `bin/acorda.py:147-193`)
- **Cópia:** os quatro papéis leitores usam `git archive`, cópia protegida contra escrita e sandbox `read-only`. O construtor usa a worktree autenticada e revalidada. (`bin/codex_pergunta.sh:703-722,914-939,1097-1160`)
- **Conta do Codex:** o wrapper chama `codex` pelo PATH, sem seleção explícita de conta no argumento. A unidade deve conservar o usuário, a configuração e o ambiente necessários da chamada original. A equivalência efetiva das credenciais sob systemd [nao verificado]. (`bin/codex_pergunta.sh:1145-1159`, `x_3_registro_em_prova.py:152-162`)
- **Saídas:** permanecem sob `logs/` da árvore viva. O `.out` do registro é evidência adicional, vinculada ao `r.md`, `.id`, `.jsonl`, `.err` e RC da tarefa correspondente. (`bin/codex_pergunta.sh:227-261,1063-1072,1246-1259`, `x_3_registro_em_prova.py:138-162`)

| Papel | Teto atual do executor |
|---|---:|
| Leitura, censo e sonda | 1.179 s |
| Verificador | 657 s |
| Construtor | 1.929 s |

Fonte dos tetos: `bin/codex_pergunta.sh:151-165,1140-1158`.

O teto da unidade precisa considerar também a preparação da cópia, a raspagem, a espera por slot e o fechamento. Os papéis leitores têm espera potencialmente ilimitada pelo gate. O teto total adequado por papel [nao verificado]. (`bin/codex_pergunta.sh:1002-1060`)

**Quando a unidade é parada**, a vaga deve ficar presa até o último processo que conserva seu descritor terminar. O supervisor usa `ExitType=cgroup` e um pai que espera os descendentes. O ensaio dessa composição com o titular real do Codex ainda está [nao verificado]. (`bin/codex_admissao.py:295-306`, `x_3_registro_em_prova.py:124-135,153-162`)

## 2. O motivo

O contrato novo registra o RC bruto. Hoje seu leitor chama qualquer fechamento com 75 de `sem vez`. Isso é insuficiente para decidir o destino de uma tarefa do Codex. (`x_3_registro_em_prova.py:91-121`)

| Motivo existente | Papel | Conduta proposta |
|---|---|---|
| `SEM_VAGA` | Construtor | Reconsiderar quando houver vaga. |
| `META_OCUPADA` | Construtor | Reconsiderar pela admissão. |
| `PAUSADO` | Construtor | Aguardar retirada da pausa. |
| `ESPERA_SLOT` | Construtor | Reconsiderar quando houver slot. |
| `LIMITE` | Todos | Acordar a sessão com a evidência. |
| 75 sem motivo comprovado | Possível nos quatro papéis leitores | Acordar por divergência. |

Fontes: `bin/codex_pergunta.sh:522-535,745-770,1006-1030,1099-1101,1218-1242`.

O wrapper já emite outros motivos, entre eles `PRE_CHECK`, `PORTAO`, `MESMA_WT`, `REVALIDACAO`, `INVENTARIO`, `LEASE_PERDIDA`, `FALHA_TRILHA`, `FALHA_OPERACIONAL`, `TIMEOUT` e `SINAL`. (`bin/codex_pergunta.sh:522-535,761-771,1103-1119,1203-1242`)

Há três lacunas concretas:

- O marcador `CODEX_RESULTADO rc=... motivo=...` é próprio do construtor. Os leitores detectam `LIMITE`, mas podem devolver 75 sem motivo comprovado. (`bin/codex_pergunta.sh:522-535,873-889,1218-1242`)
- Existem recusas anteriores à instalação do trap que emite o marcador. (`bin/codex_pergunta.sh:118-191,606-607`)
- A linha `fim` da trilha pode publicar RC zero e uma falha posterior fazer o wrapper devolver RC 3. (`bin/codex_pergunta.sh:871-884`)

A ACORDA deve correlacionar o motivo emitido pela porta com o fechamento definitivo da tentativa. Evidência insuficiente ou contraditória gera divergência. A decisão sobre cota, troca de conta ou uso de Sonnet continua com a sessão pela conduta vigente. (`bin/codex_pergunta.sh:1218-1242`, `CLAUDE.md:337-340`, `app/docs/CORTES.md:878-881`)

## 3. O que o veredito diz

Hoje a ACORDA verifica RC zero e, em uma situação específica, consulta o juiz de mão dupla. Ainda precisa receber o veredito do Codex para decidir o avanço. (`bin/acorda.py:81-105`)

A regra escrita distingue `verde`, `achado`, `bloqueia N` e `vermelho`. Na verificação, portão ainda pendente deve aparecer em `proximo:`. (`.claude/skills/codex-e-agentes/SKILL.md:61-69`)

| Papel | Abre sozinho | Acorda a sessão e juiz responsável |
|---|---|---|
| Leitura | Verde, com resposta íntegra e próximo passo mecânico previamente autorizado. | Achado, vermelho, decisão de lei ou conferência que exige aplicação. `CLAUDE.md:208-217` | [nao verificado]
| Censo | Verde, satisfeitos os aceites previamente exigidos. | Censo que exige conferir amostra, completar dossiê ou responder lei. O juiz da entrada do construtor é `disjuntor.py --censo`. `bin/disjuntor.py:4850-4894`, `.claude/skills/fila-e-dossie/SKILL.md:32-35` |
| Verificador | Verde, com fila zero e próximo portão mecânico armado. | Achado, bloqueio, vermelho, laço ou pouso. A sessão julga os achados e o disjuntor registra a triagem. `.claude/skills/cura-e-selos/SKILL.md:38-57`, `bin/disjuntor.py:1678-1729` |
| Sonda | Verde, quando existe próximo passo mecânico autorizado e a evidência satisfaz o aceite previsto. | Achado de produção, decisão de impacto ou lei. A raspagem é julgada pelo wrapper. `bin/codex_pergunta.sh:940-955`, `CLAUDE.md:218-236,328-340` |
| Construtor | Verde, com inventário aceito, identidade íntegra e árvore do próximo passo comprovada. | Recusa, falha, bloqueio, árvore nova ainda sem aceite ou pouso. `bin/codex_pergunta.sh:1203-1259`, `.claude/skills/cura-e-selos/SKILL.md:38-57` |

Em conferência de aval, o juiz específico continua sendo `grava_confere`, que comprova autoria, identidade, hash, chamada e veredito. (`bin/disjuntor.py:3595-3741`)

A palavra `proximo:` é informação do laudo. O plano autorizado determina o que pode ser lançado. (`bin/acorda.py:44-105`, `.claude/skills/codex-e-agentes/SKILL.md:61-69`)

## 4. Precisa mexer no wrapper ou no Stop?

| Arquivo | Resposta recomendada | Motivo |
|---|---|---|
| `bin/codex_pergunta.sh` | **Não** | O supervisor externo consegue colher o RC verdadeiro. Os motivos inequívocos existentes permitem encaminhamento, e os ambíguos acordam a sessão. `x_3_registro_em_prova.py:124-168`, `bin/codex_pergunta.sh:1218-1242` |
| `bin/hook_stop_fila1.py` | **Não** | A prova atual reconhece o wrapper vivo pela raiz, UID, obra, papel e identidade do processo. A unidade deve manter essas condições. `bin/hook_stop_fila1.py:863-922,965-1020` |

Há duas condições para sustentar esse desenho:

1. **Autorização da chamada:** a execução pelo cron precisa consultar o juiz existente `codex_decide`, com a invocação efetivamente reconhecida e seus argumentos vinculados ao plano. O hook atual recebe comandos do PreToolUse, e sua aprovação não nasce automaticamente da unidade systemd. (`bin/disjuntor.py:2978-2986,3066-3105,4331-4374`)
2. **Sinal da espera:** o fechamento no JSONL sozinho não provoca a reconsulta imediata do juiz. Proponho um aviso próprio de decisão pendente em `logs/acorda/aviso.rc`, reconhecido pelo `rc_sem_colher`, preservando o formato da espera única. O encaixe depende de prova [nao verificado]. (`bin/disjuntor.py:4025-4038`, `bin/rc_sem_colher.py:159,242,345`)

Se for exigido motivo estruturado em toda saída dos cinco papéis, **sim**, será necessário alterar o wrapper. Se for exigida a substituição da prova `/proc` pela leitura do registro, **sim**, será necessário alterar o Stop. (`bin/codex_pergunta.sh:606-607,889,1235-1242`, `bin/hook_stop_fila1.py:867-922`)

A **CLÁUSULA PÉTREA** exige, em qualquer desses casos, Codex construtor, mão única, conferência final completa pelo opus e `APROVA-DIFF` antes do merge. O mesmo rito vale se for necessário alterar o disjuntor. (`CLAUDE.md:344-357`)

### A diferença para a fatia b antiga

A antiga fatia b previa gravação dos motivos dentro do wrapper e substituição da prova de censo no Stop. Tinha 34 casos vermelhos contratados. (`app/docs/CORTES.md:1396-1404`, `app/docs/RELATO.md:1302-1314`)

O redesenho passou a prever supervisão de fora e classificação posterior da causa. É esse desenho que recomendo seguir. (`app/docs/CORTES.md:1577`, `x_1_aval.txt:4`)

## 5. Arquivos, linhas e tamanho

Estimativa após a conclusão da fatia 1, desde que sua identidade e seu mecanismo de recuperação possam ser reaproveitados.

| Arquivo | Pontos candidatos | Linhas estimadas |
|---|---|---:|
| `bin/tentativa.py` | Ampliação das portas, ambiente e chamada externa. `x_3_registro_em_prova.py:17,138-162,183-192` | 30–60 |
| `bin/acorda.py` | Plano tipado, admissão por porta, vínculo e despacho. `:44-105,147-245` | 100–150 |
| `bin/rc_sem_colher.py` | Consumo por identidade, divergências e aviso. `:351-410,465-501,630-676` | 80–120 |
| `bin/colher_rc.py` e persistência da fatia 1 | Publicação e consumo idempotentes. `:66-168` | 40–70 |

**Total estimado de código: 250–400 linhas.** [nao verificado]

| Testes | Pontos reaproveitáveis | [nao verificado]
|---|---|
| `bin/tests/test_tentativa.sh` | Casos do anexo x_4, acrescentando a porta Codex e a lease real. |
| `bin/tests/test_acorda.sh` | `:123-270,417-519,723-811` |
| `bin/tests/test_rc_sem_colher.sh` | `:951-961,1060-1118` |
| `bin/tests/test_colher_rc.sh` | `:315-454,501-522` |

**Total estimado de testes: 300–500 linhas novas ou alteradas.** [nao verificado] [nao verificado]

## 6. Casos vermelhos

Cada caso abaixo é uma proposta de prova para a construção futura.

| Regra | O que montar → o que esperar |
|---|---|
| 1. Cinco papéis | Uma chamada por papel → identidade, ambiente e fechamento correspondentes. `bin/codex_pergunta.sh:144-165,1140-1160` |
| 2. Despacho único | Duas ACORDA concorrentes → uma tentativa por passo autorizado. `bin/acorda.py:215-245` |
| 3. Queda na confirmação | Matar despachante após abertura da tentativa e passar 180 s → recuperar a existente. `bin/rc_sem_colher.py:351-410` |
| 4. Admissão | Construtor com uma vaga disponível → uma única lease, tomada pelo wrapper. `bin/codex_admissao.py:224-306` |
| 5. Unidade parada | Parar a unidade com titular e executor vivos → fechamento sem verde e vaga livre após término dos detentores. `x_3_registro_em_prova.py:124-162` | [nao verificado]
| 6. Cliente morto | Matar somente o despachante → unidade continua identificada e sem duplicação. `x_3_registro_em_prova.py:99-121,153-162` |
| 7. Teto | Executor ou descendente excede o teto → término comprovado, avanço impedido. `x_3_registro_em_prova.py:155-162` |
| 8. Sem vaga × limite | Produzir os dois RC 75 → primeiro reconsidera a vaga, segundo acorda a sessão. `bin/codex_pergunta.sh:522-535,1218-1242` |
| 9. Motivo ausente | Leitor devolve 75 sem motivo → divergência. `bin/codex_pergunta.sh:1235-1242` |
| 10. Trilha enganosa | Publicar `fim` com RC zero e falhar a escrita posterior → preservar o RC 3 definitivo. `bin/codex_pergunta.sh:871-884` |
| 11. Resposta velha ou trocada | RC zero acompanhado de `.id` antigo, SHA diferente ou resposta de outro papel → impedir avanço. `bin/codex_pergunta.sh:1246-1259` |
| 12. Registro defeituoso | Fechamento duplicado, abertura órfã ou linha ilegível → impedir avanço e fornecer evidência. `x_3_registro_em_prova.py:44-75` |
| 13. RC zero, laudo vermelho | Construtor ou verificador com RC zero e `RESUMO: vermelho` → acordar. `.claude/skills/codex-e-agentes/SKILL.md:61-69` |
| 14. Achado ou bloqueio | Verificador devolve fila positiva ou bloqueio → triagem pela sessão. `.claude/skills/cura-e-selos/SKILL.md:38-57` |
| 15. Portão pendente | Verificador verde com inteira ainda pendente → exigir do plano o portão restante. `.claude/skills/codex-e-agentes/SKILL.md:66-67` |
| 16. Censo insuficiente | Censo verde com brief incompleto → juiz recusa construtor. `bin/disjuntor.py:4850-4894` |
| 17. Censo morto | Registro antigo de censo, PID morto ou papel diferente → Stop recusa prova de espera. `bin/hook_stop_fila1.py:863-922` |
| 18. Autorização | Armar chamada que viola anexo enxuto ou cujo comando não é reconhecido → impedir despacho. `bin/disjuntor.py:3066-3105` |
| 19. SHA do construtor | Construtor termina produzindo árvore diferente, sem aceite do novo SHA → acordar. `bin/acorda.py:44-78,233-245` |
| 20. Colheita interrompida | Cair entre consumo e publicação do próximo plano → recuperar sem consumir duas vezes. `bin/colher_rc.py:104-168` |
| 21. Obra encerrada | Encerrar a obra antes de terminar a tarefa → reconsiderar dependentes e impedir abertura indevida. `bin/rc_sem_colher.py:630-676` |
| 22. Pausa | Pausar antes do despacho ou após o lançamento → impedir novo despacho e conservar a evidência para a sessão. `bin/acorda.py:215-245` |
| 23. Fechamento sem `r.rc` | Parar a unidade antes da publicação do RC ordinário → juiz da espera reconhece a pendência. `bin/disjuntor.py:4025-4038` |
| 24. Fronteira da cópia | Tentar acessar registro, plano ou trilha da árvore viva a partir de ensaio → isolamento preservado. `x_1_aval.txt:11` |

**Caso de origem proposto:** um construtor Codex terminou com RC zero, `RESUMO: verde`, árvore aceita e volta já armada → a ACORDA abre a volta uma única vez, sem acordar a sessão. Caso real individual correspondente [nao verificado]. (`x_1_aval.txt:3,6-7`, `bin/acorda.py:81-105`)

## 7. Cabe em duas voltas?

**Sim, como estimativa**, com o desenho externo e encaminhamento conservador das situações ambíguas.

- **Volta 1:** cinco papéis, admissão, supervisão, identidade e recuperação.
- **Volta 2:** vereditos, consumo, integração com a espera e provas adversariais.

A estimativa depende do reaproveitamento da fatia 1 e da possibilidade de preservar os juízes atuais. [nao verificado]

Se forem exigidas cobertura estruturada de todos os motivos e migração da prova de censo, recomendo repartir esse trabalho em fatia pétrea própria, com novo teto autorizado, conforme o precedente da antiga fatia b. (`app/docs/CORTES.md:1398-1404`)

## 8. O que reaproveita e o que precisa nascer certo na fatia 1

| Reaproveita | Cuidado desde agora |
|---|---|
| Reserva lógica e identidade | A identidade precisa admitir portas diferentes. Hoje o registro gera a tentativa dentro de `lanca`. `x_3_registro_em_prova.py:138-148` |
| Recuperação após queda | Recuperar pelo vínculo inequívoco. Obra, passo e horário isoladamente podem identificar mais de uma tentativa. `x_3_registro_em_prova.py:138-148`, `bin/rc_sem_colher.py:351-410` |
| Despachante único e pausa | Admitir mecanismos de vaga próprios de cada porta. `bin/acorda.py:147-245` |
| Consumo único | Permitir que cada porta consulte seu aceite específico antes do consumo. `bin/acorda.py:81-105` |
| Publicação de planos | Preservar a recusa de sobrescrever plano utilizável. `bin/colher_rc.py:104-135` |
| Reconhecimento pela espera | Admitir conclusão cuja evidência não seja exclusivamente um `r.rc` de volta. `bin/rc_sem_colher.py:351-410` |

**O ponto mais importante é o SHA.** A volta comprova uma árvore existente. Um construtor pode produzir outra árvore. A fatia 1 deve permitir distinguir a árvore de entrada da árvore aceita para o dependente. Hoje o plano carrega um SHA único, e a troca automática de SHA existe no `--encadeia`, vedado pelo aval. (`bin/acorda.py:44-78,233-245`, `bin/codex_pergunta.sh:677-697,1260-1265`, `x_1_aval.txt:11`)

Se a fatia 1 fixar a admissão da volta, o RC zero e o caminho do recibo como mecanismos universais, a fatia 2 terá de refazer o despacho e parte do consumo. (`bin/acorda.py:81-105,147-212`, `bin/rc_sem_colher.py:351-410`)

## 9. Perguntas para o Ronald

**1. Na fatia 2, toda chamada do Codex deve passar pelo registro, inclusive as chamadas avulsas da sessão?**

- **(a)** Sim. Cobre os cinco papéis e exige adaptar também a forma de lançamento das chamadas avulsas.
- **(b)** Começar pelas chamadas armadas na ACORDA. Menor alcance e menor custo de entrada.

**Recomendo (a).** A diferença de custo e a proporção de chamadas avulsas nas 57 colheitas [nao verificado].

Lei lida: `app/docs/CORTES.md:878-881` e `x_1_aval.txt:7-9`. O aval determina explicitamente a cobertura de todas as voltas pelo registro, mas deixa a contratação da porta Codex para esta leitura.

**2. É suficiente a fatia 2 acordar a sessão quando o motivo da saída for ambíguo, ou ela já deve completar a emissão dos motivos nos cinco papéis?**

- **(a)** Acordar por divergência. Permite manter o teto estimado de duas voltas.
- **(b)** Completar os motivos dentro do wrapper. Acrescenta construção pétrea, selos e revisão final própria.

**Recomendo (a).** O custo adicional de (b) [nao verificado].

Lei lida: `app/docs/CORTES.md:1396-1404,1577` e `x_1_aval.txt:4,7`. O corte antigo previa a gravação interna dos motivos. O redesenho admite classificação posterior, e o aval atual reserva a construção da fatia 2 para nova decisão.

---

**Fecho:** leitura concluída. Nenhum arquivo criado, editado ou apagado. Nenhuma suite, selo ou sonda executada. Efetividade em produção, tetos finais da unidade e cumprimento do orçamento de duas voltas [nao verificado]. [nao verificado]

## 26/12 16:19 · sessao 0733df14d9e5 · CHAMADO-INTERNO-NA-GAVETA-DO-COLAB · sonda · origem=Code

RESUMO: achado | bloqueia 1 | proximo: ABRE construtor com teto de 2 voltas | onde: app/chamados/views_arquivar.py:208

## 1. ENTRADA-DE-OBRA

**(1) JA FAZ OU E PRODUCAO?** Defeito de sistema. A lista exclui os seis módulos internos, mas a gaveta calcula o complemento dessa lista sobre todos os chamados do colaborador. O detalhe local confere somente a titularidade. (`app/chamados/services/janela_colab.py:30`, `app/chamados/views_arquivar.py:207`, `app/chamados/views.py:396`)

**(2) QUANTO AFETA?** Segundo a sonda fornecida de 26/12, Juliani:

| Módulo | Chamados internos | Pessoas |
|---|---:|---:|
| sem_previsao_escala | 451 | 226 |
| ancora_limbo | 210 | 81 |
| sem_batidas_mes | 174 | 162 |
| regua_suspeita | 145 | 109 |
| desligamento_revisao | 21 | 17 |
| regua_degenerada | 3 | 3 |

Fonte: sonda anexa ao pedido, identificada por `bc64f5de61726730`. Execução independentemente confirmada [nao verificado].

- **410 pessoas com login** alcançam chamados internos na primeira página. São 514 pessoas com internos no universo completo. A divisão das 410 por módulo e quantas das 17 de desligamento aparecem na primeira página estão [nao verificado].
- Os 1.004 chamados sem ticket são alcançáveis pelo detalhe local. A sonda informa 107 vivos, 89 mensagens do DP carimbadas como lidas por 56 pessoas e 68 mensagens escritas por 44 pessoas. A porta responsável por cada carimbo [nao verificado]. (`app/chamados/views.py:396`, `app/api/views.py:1031`)
- A regra dos dez colaboradores trata da entrada de obra por impacto, dias e minutos por competência. Ela não autoriza mostrar informação interna. O texto diz que vale para toda abertura, sem exceção expressa para privacidade. Esta obra já supera o limiar. (`CLAUDE.md:264`)

**(3) CABE EM SAIDA QUE JA EXISTE?** Não. Cadastro, aviso ou lista ao DP deixam abertas as portas de acesso pelo colaborador. A correção cabe no juiz existente. (`CLAUDE.md:270`, `app/chamados/services/janela_colab.py:49`)

**(4) DEPENDE DE JUIZ EM OBRA?**

| Obra | Interseção |
|---|---|
| CENTRAL-DE-ACAO-GAVETA | Sim, `services/fio.py::processar_post_fio`, inclusive ordem de encerramento e aviso. (`app/docs/CORTES.md:2042`, `app/docs/CORTES.md:2047`) |
| CENTRAL-DE-ACAO-LISTA | Seu contrato altera a apresentação e leitura da Resolver administrativa. Dependência do juiz de visibilidade do colaborador [nao verificado]. (`app/docs/CORTES.md:2118`, `app/docs/CORTES.md:2133`) |

**ABRE.** A autoridade a corrigir é a visibilidade do colaborador. A construção deve ser encaixada depois da GAVETA no trecho compartilhado de `processar_post_fio`. O diff efetivo das outras cópias está [nao verificado]. (`CLAUDE.md:273`, `app/docs/BACKLOG.md:3049`)

**(5) APETITE.** Proposta de uma fatia, com teto de duas voltas após a primeira leitura do verificador. (`CLAUDE.md:277`)

## 2. A CLASSE

### Portas de leitura

| Rota | Função | Exclui internos? |
|---|---|---|
| `/chamados/meu-atendimento/` | `meu_atendimento` | Sim, via juiz da janela. `app/chamados/views.py:687` |
| `/chamados/meus-arquivados/` | `meus_arquivados` | **Não.** Inclui-os pelo complemento. `app/chamados/views_arquivar.py:207` |
| `/chamados/local/<id>/` | `detalhe_chamado_local` | **Não.** Confere dono e ausência de ticket. `app/chamados/views.py:396` |
| `/chamados/<ticket>/` | `detalhe_chamado` | **Não.** Confere dono do ticket; também redireciona para o detalhe local. `app/chamados/views.py:247` |
| `/chamados/partial/lista/` | `partial_lista_chamados` | **Não.** Busca tickets do titular. `app/chamados/views.py:359` |
| `/api/chamados/v2/` GET | `api_chamados_v2` | Sim, na seleção dos chamados devolvidos. `app/api/views.py:1006` |
| `/api/chamados/` | `api_chamados` | Desativada, HTTP 410. `app/api/views.py:875` |
| `/api/me/` | `api_me`, ambos os kernels | **Não**, no contador de chamados não lidos. `app/api/views.py:323`, `app/api/views_core.py:309`, `app/chamados/services/pergunta_no_app.py:145` |
| `/chamados/meu-atendimento/`, contadores das abas | `meu_atendimento` | Sim, conta os cartões da lista já filtrada. `app/chamados/views.py:687`, `app/chamados/views.py:698` |
| `/`, contador global de contexto | `_badge_colab` | **Não.** Usa a fila administrativa por colaborador. Exibição efetiva desse badge [nao verificado]. `app/core/context_processors.py:185` |
| `/`, painel principal PWA | `dashboard` | Mostra número de perguntas pendentes e atalhos. `app/core/views.py:253`, `app/templates/core/dashboard_colaborador_v2.html:74` |
| `/api/me/`, painel Android 35 | `tela_do_app` | Ícone Chamados sem número; Avisos conta perguntas. `app/api/painel_do_app.py:49` |
| `/relatorios/espelho/followup/<id>/baixar/` | `baixar_espelho_followup` | **Não.** Permite ao titular baixar anexo diretamente. `app/relatorios/views.py:1077` |

### Portas de gravação

| Rota | Função | Exclui internos? |
|---|---|---|
| `/chamados/local/<id>/` POST | `detalhe_chamado_local` → `acao_resposta_livre` | **Não.** Pode gravar mensagem do colaborador. `app/chamados/views.py:584`, `app/chamados/services/acoes_chamado.py:304` |
| `/chamados/<ticket>/followup/` | `adicionar_followup` | **Não.** Confere titularidade e grava followup no GLPI. `app/chamados/views.py:307` |
| `/chamados/local/<id>/responder/` | `responder_chamado_colaborador` | **Não.** Confere dono e entra na porta de resposta, inclusive tardia. `app/chamados/views.py:1163` |
| `/api/chamados/v2/` POST | `api_chamados_v2` | **Não.** Busca por PK e colaborador antes de gravar. `app/api/views.py:980` |
| `/chamados/local/<id>/lido/` | `marcar_lido_colaborador` | **Não.** Apenas titularidade. `app/chamados/views.py:1250` |
| `/chamados/marcar-lidos/` | `marcar_lidos_colaborador` | **Não.** Titularidade e IDs fornecidos. `app/chamados/views.py:1267` |
| `/api/chamados/v2/` GET, efeito de escrita | `api_chamados_v2` | **Não.** Carimba todas as mensagens do DP do colaborador, inclusive as de chamados que a própria resposta excluiu. `app/api/views.py:1031` |
| `/chamados/disputa/<id>/solicitar-correcao/` e equivalente `/api/disputa/` | `solicitar_correcao_disputa`, `api_solicitar_correcao_disputa` | Filtro de titularidade e disponibilidade de correção, sem exclusão explícita de internos na seleção dos cartões. `app/chamados/models.py:2708` |

### Push e portas administrativas [nao verificado]

| Rota ou origem | Função | Exclui internos? |
|---|---|---|
| POST do detalhe local pelo DP | `acao_resposta_livre` | **Não.** Envia título e até 80 caracteres da mensagem por Web Push e FCM. `app/chamados/services/acoes_chamado.py:311` |
| POST do fio administrativo | `processar_post_fio` | **Não.** Envia trecho da resposta do DP pelos dois canais. `app/chamados/services/fio.py:1095` |
| `/chamados/cobrar/<id>/` | `cobrar_chamado` | **Não explicitamente.** Aplica guardas de área, folha e frequência. `app/chamados/views_cobrar.py:24` |
| `/chamados/cobrar/massa/` | `cobrar_massa` | **Não explicitamente.** Cabe filtrar o universo da cobrança antes da prévia e do envio. `app/chamados/views_cobrar.py:100` |
| `/chamados/local/<id>/painel/` | `painel_chamado_turno` | Porta reservada ao gestor. `app/chamados/views.py:380` |
| `/chamados/` e `/chamados/painel/` | `painel_gestao` | Universo administrativo. `app/chamados/views.py:824` |
| `/colaboradores/<id>/painel/` | `painel_colaborador` | Exige permissão `ver_cadastro`. Lê chamados e mensagens. `app/colaboradores/views.py:1144` |

Os transportes Web Push e FCM recebem colaborador, título e corpo, sem receber o chamado. A guarda deve ocorrer enquanto o produtor ainda possui a referência ao chamado. (`app/chamados/push_utils.py:114`, `app/chamados/fcm_utils.py:101`)

### Exceção expressamente autorizada

`/chamados/avisos/`, `/api/disputa/perguntas/` e as respectivas portas de resposta podem apresentar e receber **a pergunta** vinculada a chamado interno. O chamado em si permanece reservado. A API de perguntas também fornece identificadores do destino, reforçando a necessidade de proteger o acesso direto pelo ID. (`app/chamados/views.py:636`, `app/api/views.py:2497`, `app/api/views.py:2559`, `app/docs/CORTES.md:1882`)

## 3. HÁ LEI OU CORTE?

**Há corte mandando ocultar o chamado interno.**

- Regra de 10/08: a ação de cadastro é do admin. (`app/chamados/services/janela_colab.py:18`)
- Regra de 19/08: o cadastro é o acusado, o chamado nunca deve ir ao fio do colaborador. (`app/chamados/services/janela_colab.py:31`)
- Corte `AVISOS-ENTRA-JUSTIFICAR-SAI-V2-2512-0245`: exige que a pergunta possa ser respondida mesmo vinculada a chamado interno, **“sem mostrar nada do chamado interno”**. (`app/docs/CORTES.md:1882`, `app/docs/LEIS.md:743`)
- O BACKLOG registra a obra de mensagens não lidas fora da tela como separada e ainda sem construção. (`app/docs/BACKLOG.md:3040`)
- O teste existente verifica a exclusão da lista principal, deixando a gaveta e as demais portas sem essa prova. (`app/chamados/tests/test_chamado_interno_colab.py:38`)

Em `LEIS.md`, `CORTES.md`, `BACKLOG.md` e `JUIZES.md`, autorização para exibir chamados internos especificamente na gaveta [nao verificado].

**DECIDIDO PELA LEI AVISOS-ENTRA-JUSTIFICAR-SAI-V2-2512-0245: ocultar o chamado interno, preservar a pergunta | contestavel.** (`app/docs/CORTES.md:1882`)

## 4. O QUE A PESSOA VÊ HOJE

A gaveta mostra `titulo`, ou `assunto` quando vazio, limitado a 52 caracteres. O detalhe mostra assunto, descrição e conteúdo dos followups. (`app/templates/chamados/partials/_meus_arquivados.html:32`, `app/templates/chamados/detalhe_local.html:38`, `app/templates/chamados/detalhe_local.html:78`, `app/templates/chamados/detalhe_local.html:116`)

| Módulo | Título e conteúdo identificáveis pelo código |
|---|---|
| `sem_previsao_escala` | **LIMBO-FOLGAS**, template sem folga definida. Descrição indica defeito de cadastro, sugestão de folga e ação administrativa. Há também **Grade nao materializada: cobranca de ponto suspensa** e **Nunca bateu ponto — adesao pendente**, que informa posto, telefone, marcos faltantes e providências do supervisor/RH. `app/ponto/management/commands/detectar_ausencias.py:196`, `app/ponto/management/commands/detectar_ausencias.py:521`, `app/chamados/services/limbo_folgas.py:41`, `app/chamados/services/adesao.py:14`, `app/chamados/services/adesao.py:78` |
| `ancora_limbo` | **Sem ancora desde DD/MM/AAAA**. Detalhe informa início da escala, ausência de fase declarada, impossibilidade de calcular calendário e instruções ao RH. `app/ponto/management/commands/detectar_ausencias.py:276` |
| `regua_degenerada` | **REGUA DEGENERADA: template X nao serve de regua**. Informa horários degenerados, suspensão de cobranças e instruções para corrigir o template. `app/escala/regua_defesa.py:56` |
| `regua_suspeita` | Rótulo administrativo **Cadastro: escala nao descreve o real**. Emissor antigo aposentado. Título e descrição exatos dos registros históricos [nao verificado]. `app/chamados/services/desenlace.py:24`, `app/escala/regua_defesa.py:545` |
| `sem_batidas_mes` | Emissor aposentado em 02/07. Título e descrição exatos dos registros históricos [nao verificado]. `app/ponto/services/fechamento.py:1386` |
| `desligamento_revisao` | O código histórico preservado contém **Desligamento \<nome> \<data>**. A descrição registrava data, responsável pela execução, motivo informado, encerramento de chamados/disputas e pedido de resposta oficial para auditoria. `app/chamados/tests/e4b_c12_base.json:14` |

**Desligamento revela informação administrativa sensível.** O emissor histórico gravava explicitamente decisão, motivo e autoria do desligamento. A implementação atual do desligamento registra essas informações no histórico administrativo. A sonda não contém os textos efetivamente gravados nos 21 chamados, portanto seu conteúdo individual está [nao verificado]. (`app/chamados/tests/e4b_c12_base.json:14`, `app/colaboradores/services/desligamento.py:258`)

## 5. A CURA NA ORIGEM

1. Extrair em `janela_colab.py` o universo-base dos chamados acessíveis ao titular, usando exclusivamente `MODULOS_INTERNOS`. (`app/chamados/services/janela_colab.py:30`)
2. Fazer `chamados_visiveis_colab` derivar desse universo a lista de trabalho. (`app/chamados/services/janela_colab.py:49`)
3. Calcular a gaveta pelo universo-base menos a lista, antes da contagem, datas e limite de 50. (`app/chamados/views_arquivar.py:207`)
4. Usar o mesmo universo para detalhe local, GLPI, anexos, respostas e correção por cartão. (`app/chamados/views.py:247`, `app/relatorios/views.py:1085`, `app/chamados/models.py:2708`)
5. Usá-lo nos contadores e carimbos de leitura, inclusive no GET nativo. (`app/chamados/services/pergunta_no_app.py:145`, `app/api/views.py:1031`)
6. Consultá-lo antes de emitir push de mensagem ou cobrança de chamado ao titular. (`app/chamados/services/fio.py:1095`, `app/chamados/views_cobrar.py:52`)
7. Preservar perguntas e respostas de Avisos pelo juiz próprio. (`app/docs/CORTES.md:1882`)
8. Preservar universo, histórico e poderes administrativos. O fio administrativo continua vendo tudo. (`app/chamados/services/fio.py:574`)
9. RED pelas rotas reais, para os seis módulos, com controles positivos de chamado comum arquivado, antigo e atual. (`CLAUDE.md:22`)
10. Padrão `juiz unico`, zero juízes novos. (`app/docs/GLOSSARIO.md:12`, `CLAUDE.md:66`)

## 6. PEDIDO DO CONSTRUTOR

**PAPEL:** construtor  
**OBRA:** CHAMADO-INTERNO-NA-GAVETA-DO-COLAB  
**APETITE:** uma fatia, duas voltas após a primeira leitura do verificador. (`CLAUDE.md:277`)

**CASO-DE-ORIGEM:** col43, chamado 4389, `desligamento_revisao`, medido na sonda de 26/12/2026, data de abertura e competência [nao verificado]. Ao autenticar como titular, o chamado fica inacessível pela gaveta, URL direta, API, anexos e portas de mensagem. O DP mantém acesso. (`app/chamados/services/janela_colab.py:36`, `app/docs/CORTES.md:1882`)

**ARQUIVOS**

- `app/chamados/services/janela_colab.py:49`
- `app/chamados/views_arquivar.py:197`
- `app/chamados/views.py:247`
- `app/chamados/services/fio.py:1095`
- `app/chamados/services/acoes_chamado.py:295`
- `app/chamados/services/pergunta_no_app.py:131`
- `app/chamados/views_cobrar.py:24`
- `app/chamados/models.py:2708`
- `app/api/views.py:962`
- `app/core/context_processors.py:185`
- `app/relatorios/views.py:1077`
- `app/chamados/tests/test_chamado_interno_colab.py:38`

**Decisões**

- Uma autoridade de acesso do titular, derivada da lista já existente em `MODULOS_INTERNOS`. (`app/chamados/services/janela_colab.py:30`)
- Resposta livre e marcação de lido exigem acesso ao chamado. Pergunta de Avisos conserva seu regime próprio. (`app/docs/CORTES.md:1882`)
- Preservar escrita administrativa e suprimir a divulgação do chamado interno ao colaborador. Encaixar o código compartilhado após a CENTRAL-DE-ACAO-GAVETA. (`app/docs/CORTES.md:2042`, `app/docs/CORTES.md:2047`)

**RED**

| Teste pela porta real | Resultado exigido | [nao verificado]
|---|---|
| Gaveta com os seis módulos e chamados públicos antigos | Nenhum interno no HTML, total ou paginação. `app/chamados/views_arquivar.py:217` |
| URLs diretas local, GLPI e anexo | Acesso recusado ao titular de interno e a outro colaborador. `app/chamados/views.py:396`, `app/relatorios/views.py:1077` |
| GET nativo e `/api/me/` | Nenhum chamado interno serializado, contado ou marcado como lido. `app/api/views.py:1006`, `app/api/views.py:1031` |
| Responder por HTML ou API | Recusa antes da gravação, sem nota, reabertura ou push. `app/chamados/views.py:1163`, `app/api/views.py:980` |
| Marcar lido unitário e lote misto | Cada interno conserva seu carimbo anterior. `app/chamados/views.py:1252`, `app/chamados/views.py:1267` |
| DP envia mensagem ou cobrança | Interno permanece no histórico administrativo sem push ao colaborador. Chamado público conserva o envio. `app/chamados/services/acoes_chamado.py:311`, `app/chamados/views_cobrar.py:52` |
| Avisos com pergunta viva vinculada a interno | Pergunta disponível e respondível, sem exposição do chamado. `app/docs/CORTES.md:1882` |
| Controle administrativo | DP continua vendo e operando os seis módulos. `app/chamados/services/fio.py:574` |

Mutantes obrigatórios: retirar a exclusão da autoridade, usar o queryset cru na gaveta, retirar a guarda do detalhe, do POST e do push, e restaurar o carimbo global da API. Cada mutante deve morrer pelo RED correspondente. (`CLAUDE.md:22`) [nao verificado]

**leitores:** lista principal, gaveta, detalhe local, GLPI, anexo, API, contadores, seleção de cartões corrigíveis e produtores de aviso. (`app/chamados/services/janela_colab.py:12`, censo da seção 2)

**escritores:** `nota.anexar_ocorrencia`, `nota.marcar_lidas`, portas existentes de resposta, correção e GLPI. Reutilizar os escritores existentes. (`app/chamados/services/nota.py:75`, `app/chamados/services/nota.py:126`, `app/chamados/models.py:2731`, `app/chamados/views.py:337`)

**Perguntas de lei:** nenhuma para a ocultação do chamado interno. O corte de 25/12 já responde. (`app/docs/CORTES.md:1882`)

**PROIBIDO:** segunda lista de módulos, juiz novo, apagar chamados, reescrever mensagens históricas, alterar cálculo, impedir resposta legítima a Avisos ou modificar a Resolver fora da proteção do destinatário. (`CLAUDE.md:10`, `CLAUDE.md:75`, `app/docs/CORTES.md:1882`)

**ENTREGA:** RED antecedente, cura em cópia, mutantes mortos, suite inteira verde, verificador e opus final. Caso de origem conferido pela porta real antes do pouso. (`CLAUDE.md:22`, `CLAUDE.md:46`, `app/docs/LEIS.md:149`)

**LEI-AKITA:** origem=janela_colab.py:30, testemunha=universo acessível ao titular, RED=portas reais, quem-mais-le=censo da seção 2, juizes novos=0, padrao=juiz unico. (`CLAUDE.md:63`)

## 26/12 16:17 · sessao 7b0e143ccc37 · HAIKU-OPERADOR-PERGUNTA · verificador · origem=Code

RESUMO: vermelho | divergencias 1 | observacoes 2 | proximo: acertar a EXECUCAO do item (2) e reconferir | onde: CLAUDE.md:31

## DIVERGENCIA

**D02 — Item (2), histórico.** O x_5 exclui genericamente “erro” das respostas do catálogo. O aval manda retirar a pergunta sempre que a resposta vier marcada como do catálogo. `x_5_como_se_cumpre_o_item_8.txt:13`, `x_1_aval.txt:6`.

O código distingue `catalogo_erro_transitorio` e `catalogo_pedido_ilegivel` dos erros gerais. Ambos são respostas identificadas do catálogo, inclusive nos testes existentes. `app/core/views_ia.py:1069-1082`, `app/core/tests/test_ia_catalogo_chat.py:648-663`.

A exclusão genérica amplia o aceite do Ronald, contrariando **“ESCOPO DO AVAL E' LITERAL”**. `CLAUDE.md:31`.

A correção é restringir a exceção aos erros gerais do chat e às interrupções anteriores à resposta do catálogo. `x_1_aval.txt:6`.

## OBSERVACAO

1. **D01 resolvida.** O x_5 restabelece os bloqueios do PRINCÍPIO e a L-111, preserva as aceitações expressas e o teto. A decisão pela lei escrita tem autorização em `CLAUDE.md:200-207,238-241`. A madrugada real continua expressamente dispensada como portão. `x_1_aval.txt:12`, `app/docs/LEIS.md:139`.

2. **Itens (1) e (5).** A precedência da ação explícita está correta. A presença isolada de um verbo não basta para caracterizar uma ação. “Quero [nome completo oferecido]” continua sendo escolha quando nenhum assunto foi pedido. `app/core/intake.py:167-172,224-243`, `x_1_aval.txt:5`. As demais decisões de execução do x_5 são compatíveis com as curas conferidas em x_6.

## NAO VERIFICADO

Implementação futura do x_5, novos REDs e recibo da reconferência pelo wrapper. [nao verificado]

## 26/12 16:17 · sessao 0cacf0524e3e · - · - · origem=Ronald (tmux)

A porta do Codex pode preservar o Stop e o disjuntor mediante supervisão externa e manutenção das provas atuais.

- **Espera e censo:** o Stop reconhece o wrapper vivo pela raiz, UID, obra, papel `leitura|censo` e identidade do processo. A unidade transitória deve preservar essas condições. Depois do término, o juiz da espera precisa reconhecer o consumo registrado. `bin/hook_stop_fila1.py:863-922,965-1020`.
- **Sinal de conclusão:** sem publicação de `*.rc`, o fechamento no JSONL não desperta imediatamente a espera atual. Ela consulta o juiz inicialmente, após alterações de `*.rc` ou retorna à sessão pelo teto de 300 segundos. `bin/disjuntor.py:4025-4038`.
- **Anexo enxuto:** a ACORDA pode reutilizar `codex_decide(cmd, agora, transcript_path=None)` antes do lançamento. A função verifica a invocação textual sem estado próprio. É necessário comprovar que reconheceu efetivamente a chamada, pois nenhuma invocação reconhecida também resulta em `None`. A identidade e o consumo único ficam na ACORDA. `bin/disjuntor.py:2978-2986,3066-3105`.
- **Construtor:** o juiz de censo permanece `disjuntor.py --censo`, executado pelo wrapper antes da vaga. Aprovação do brief e lançamento efetivo são fatos distintos. `bin/disjuntor.py:4850-4894,4631-4644`.
- **Verificador:** a sessão confirma achados e registra triagem pelo escritor existente. `--grava-confere` julga a primeira linha e verifica autoria, identidade, hash e chamada quando se trata de conferência de aval. `bin/disjuntor.py:1678-1729,3595-3683,3686-3741`; `.claude/skills/cura-e-selos/SKILL.md:38-57`.
- **Veredito:** verde permite o passo mecânico previamente autorizado, satisfeitos seus aceites. Achado, bloqueia, vermelho e decisões de lei, `!` ou pouso exigem a sessão. Portão pendente não equivale a vermelho. `.claude/skills/codex-e-agentes/SKILL.md:61-71`.
- **Cota:** não existe freio geral automático por percentual. As condutas de limite e troca de conta têm cortes temporários, portanto devem permanecer sob decisão da sessão. `bin/disjuntor.py:160-162,2815-2834,2925-2932`; `app/docs/CORTES.md:1661-1668,1710-1718,2061-2064`.

Nenhum teste, selo ou sonda executado. Efetividade do desenho em produção [nao verificado]. [nao verificado]

## 26/12 16:17 · sessao ae4f1ccae7b2 · - · - · origem=Ronald (tmux)

**A fatia 2 precisa separar admissão, resultado da execução e aceite do próximo passo.** Hoje a ACORDA reserva vaga para todo lançador e descarta o RC recebido do titular. Para Codex, a proposta é o registro supervisionar diretamente o wrapper, cuja admissão permanece própria. (`bin/acorda.py:147-212,215-245`; `x_3_registro_em_prova.py:153-162`)

### Pontos de construção

- Aproveitar trava, pausa e geração da ACORDA. Identificar cada tentativa antes do lançamento, eliminando a possibilidade de repetir apenas pelo vencimento dos 180 segundos. (`bin/acorda.py:215-245`; `bin/rc_sem_colher.py:351-410`)
- Separar SHA de entrada e SHA de saída. O plano atual tem um SHA único. A troca automática após o commit existe na porta `--encadeia`, vedada pelo aval. O construtor precisa de aceite do SHA produzido antes que um dependente seja autorizado. (`bin/acorda.py:44-78,233-245`; `bin/codex_pergunta.sh:677-697,1260-1265`; `x_1_aval.txt`)
- Estender o juiz da espera para consumir resultados associados à identidade da tentativa e ao veredito autorizado. Hoje o consumo aceita exclusivamente RC zero, inclusive por promessa de lançamento. (`bin/rc_sem_colher.py:386-410`)
- Preservar publicação atômica, recusa de substituir plano utilizável e idempotência da colheita. (`bin/colher_rc.py:66-84,104-168`)
- Proposta de aviso de tentativa encerrada sem `r.rc` em `logs/acorda/aviso.rc`. O arquivo sinalizaria mudança ao laço existente, e o juiz consultaria a pendência durável. Essa pasta fica fora do universo de obras. (`bin/disjuntor.py:4035-4037`; `bin/rc_sem_colher.py:159,242,345`). A solução depende de prova [nao verificado].

### Provas reaproveitáveis

- Queda durante GO e concorrência. `bin/tests/test_acorda.sh:123-270`.
- Pausa e transporte do SHA. `bin/tests/test_acorda.sh:417-519`.
- Cadeias, verificador e recibo alheio. `bin/tests/test_acorda.sh:723-811`.
- Reserva antiga, recibo tardio e colheita interrompida. `bin/tests/test_colher_rc.sh:315-454,501-522`.
- Espera com consumo, falha e pendência vencida. `bin/tests/test_rc_sem_colher.sh:951-961,1060-1118`.

Estimativa após a fatia 1, com identidade e ponte de espera generalizadas desde o início, de 250–400 linhas de código e 300–500 de testes [nao verificado]. [nao verificado]

Nenhum arquivo alterado e nenhuma prova executada.

## 26/12 16:16 · sessao 4b03c3cdd1ad · - · - · origem=Ronald (tmux)

**Supervisão externa viável**, com chamada ao wrapper da árvore viva. Para distinguir uniformemente todos os motivos de saída, será necessária alteração do wrapper caso não se aceite devolver os casos ambíguos à sessão. (`bin/codex_pergunta.sh:111-148,522-535,873-889,1218-1242`)

- Os quatro papéis leitores usam a cópia por hash, criada com `git archive`, protegida contra escrita e executada em sandbox `read-only`. O construtor usa worktree autenticada, inventariada e revalidada, com sandbox `workspace-write`. (`bin/codex_pergunta.sh:703-722,794-799,914-939,1097-1160`)
- O construtor conserva a lease da vaga e da worktree por descritores herdados pelo executor. Todos os papéis usam os slots do Codex. A parada da unidade deve alcançar todos os descendentes e a vaga somente fica livre quando fechar a última descrição. Prova na VM dessa composição [nao verificado]. (`bin/codex_admissao.py:224-271,295-306`; `bin/codex_pergunta.sh:1000-1060`; `x_3_registro_em_prova.py:155-162`)
- Os tetos do CLI são 1.929 s para construtor, 657 s para verificador e 1.179 s para leitura, censo e sonda. Esperas anteriores têm orçamento separado. O teto total da unidade requer definição própria. (`bin/codex_pergunta.sh:151-165,1002-1060,1140-1158`)
- A invocação usa `codex` no PATH, sem selecionar explicitamente conta ou credencial. A identidade efetiva da conta no systemd [nao verificado]. (`bin/codex_pergunta.sh:1145-1159`)
- O registro deve vincular sua identidade à resposta, ao hash, ao papel e à identidade da chamada do wrapper. A resposta promovida possui `.id` com obra, papel, hash, PID, fim e SHA do conteúdo. Apenas o construtor publica `.rc`. (`bin/codex_pergunta.sh:865-880,1163-1177,1246-1259`)
- `75 SEM_VAGA`, `META_OCUPADA`, `PAUSADO` e `ESPERA_SLOT` preservam a vez do construtor. `75 LIMITE` encaminha ao caminho anterior, sem repetição. Todos os papéis detectam limite, mas somente o construtor emite o motivo estruturado e normaliza o 75 bruto sem evidência para 1. Os leitores podem retornar 75 sem motivo comprovado. (`bin/codex_pergunta.sh:522-535,873-889,1218-1242`)
- Recusas iniciais precedem o trap que emite `CODEX_RESULTADO`. O fechamento do supervisor precisa prevalecer sobre a trilha anterior, pois a escrita do `.rc` pode alterar o retorno após a publicação da linha `fim` no log. (`bin/codex_pergunta.sh:118-191,606-607,871-884`)
- O wrapper garante a proveniência da resposta, mas não interpreta `RESUMO`. O `--encadeia` pode armar o passo com RC zero independentemente do veredito textual e deve ficar fora desta construção. (`bin/codex_pergunta.sh:1246-1269`)

Nenhuma prova foi executada e nenhum arquivo foi alterado.

## 26/12 16:15 · sessao 3b946eeb1fac · HAIKU-OPERADOR-PERGUNTA · leitura · origem=Code

RESUMO: bloqueia 6 | proximo: despachar o construtor app/ e a lista da sessao | onde: app/core/views_ia.py:950

# A. PEDIDO DO CONSTRUTOR

PAPEL: construir  
OBRA: HAIKU-OPERADOR-PERGUNTA, etapa 1, fatia 1 de 2, volta 3 de 3, a ULTIMA.  
APETITE: 1 passada, curta.  
BASE: @H@. COPIA: @W@ (HEAD = BASE, limpa).  
LEIA: x_1_aval.txt, x_4_intake_da_base.py e x_5_tela_e_intake_desde_a_base.patch.

ARQUIVOS: app/core/views_ia.py, app/core/ia_catalogo.py, app/core/intake.py, app/templates/core/_copiloto.html, app/core/tests/test_ia_catalogo_chat.py, app/core/tests/test_ia_catalogo_arquivo.py, app/core/tests/test_smoke_clique_ia_perguntar.py

CASO-DE-ORIGEM: o admin recebe dois candidatos, um deles sai do universo que pode ver, e ele responde com o nome completo dessa pessoa. O catálogo recusa a escolha e encerra o turno sem chamar o serviço geral. Hoje esse percurso pode chegar à chamada de `/api/perguntar/`. `app/core/views_ia.py:928-979,1019-1054`.

decisoes:

- **X-1. (1) B01 — Limite do desempate.** A sessão `pendencia_ia_catalogo_v2` guarda `pedido`, `escolhas`, `indice`, `refs` e, quando necessário, `refs_pessoas`. Faltam os nomes dos candidatos efetivamente oferecidos. Guarde, na mesma pendência do servidor, o nome cadastral associado a cada referência oferecida, na ordem em que apareceu. A sessão é mantida no banco. Não acrescente esses nomes ao histórico persistente do navegador, ao pedido do modelo ou à auditoria. `app/core/views_ia.py:905,928-935`; `app/core/ia_catalogo.py:1100-1115`; `app/config/settings/base.py:143`.

  A classificação da resposta à escolha deve acontecer antes da busca. Use estas regras:

  | Resposta com escolha aberta | Comportamento exigido |
  |---|---|
  | Número correspondente a candidato ainda visível | Resolve o candidato oferecido naquela posição. |
  | Número fora da lista, inclusive zero | Recusa no catálogo. |
  | CPF cru ou formatado | Busca exclusivamente entre as referências oferecidas ainda visíveis. Se não encontrar, recusa. |
  | Nome de candidato oferecido, completo ou parcial, sem outro assunto | Resolve exclusivamente entre os candidatos oferecidos, revalidando a visibilidade. |
  | Nome oferecido acompanhado de expressão de escolha, como «É a Maria Souza, por favor» | Mesmo comportamento da escolha nominal. |
  | Nome oferecido acompanhado de assunto novo, como «Como está a fila da Maria Souza?» | Encerra a pendência e segue o percurso anterior da pergunta nova. |
  | Nome de pessoa que nunca foi oferecida, sem CPF | Pergunta nova, conforme o aval. |

  A comparação nominal usa as palavras do nome, sem caixa, acento ou conectivos, preservando o desempate parcial existente. Identifique o nome pelas palavras dos candidatos guardados e examine o restante da frase para distinguir uma expressão de escolha de um pedido sobre outro assunto. A comparação deve funcionar mesmo que o candidato tenha desaparecido da visibilidade atual. Nome de duas letras sozinho, como `Vi`, fica fora desta volta. `app/core/busca.py:59-67,119-158`; `app/core/tests/test_ia_catalogo_chat.py:205-246`.

  Para candidato nominal oferecido que deixou de estar visível, use a frase **«Não encontrei ninguém com esse nome entre as pessoas que você pode ver.»** Para número inválido ou CPF sem candidato visível entre os oferecidos, use **«A pessoa escolhida não está entre os candidatos visíveis.»** Ambas passam por `recusar` e `_responder_catalogo`, retornando `motivo=catalogo_recusado` e `transitorio=True`. A primeira frase é a redação proposta para realizar o caso de origem do aval. `app/core/ia_catalogo.py:824-826,937-948`; `app/core/views_ia.py:942-943,964-974`.

  Reconfira `faltam_acoes` antes de consultar pessoas e mantenha `get_colaboradores_visiveis(...).filter(pk__in=refs)` como limite da resolução. Ao chamar `consultar`, mantenha o índice em desempate restrito às referências oferecidas. Preserve os filtros, o período e os demais nomes do pedido. `app/core/views_ia.py:953-979`; `app/core/ia_catalogo.py:993-1009,1060-1089`.

  **RED pela porta:** ampliar `test_escolha_revalida_visibilidade` e `test_desempate_busca_so_nas_refs_ainda_visiveis`. Obter os dois candidatos por POST real, retirar um da visibilidade do supervisor e, em pendências renovadas, responder pelo nome completo, nome com expressão de escolha, número e CPF. Incluir CPF de uma terceira pessoa que continua visível, mas nunca foi candidata, e número fora da lista. Usar `svc.assert_not_called()` sobre `_chamar_servico` em cada escolha e conferir a recusa, a auditoria e a ausência de dados da pessoa retirada. Manter os testes de escolha válida, ambiguidade parcial e pergunta nova. Ajustar a lista de chaves esperadas em `test_sessao_so_parametros_e_escolhas` para conferir o novo campo exclusivamente na sessão. `app/core/tests/test_ia_catalogo_chat.py:63-75,186-265,519-529,615-643`.

- **X-2. (2) B02 — Histórico.** Voltar a registrar a pergunta no `hxIaFio` imediatamente ao enviar. Depois, tratar o resultado do POST conforme a tabela.

  | Instante | Conteúdo de `hxIaFio` |
  |---|---|
  | Enviar | Histórico anterior mais a pergunta recém-enviada. |
  | Resposta marcada `transitorio` | Retirar exatamente aquela pergunta guardada. A resposta fica apenas no fio aberto. |
  | Resposta normal | Pergunta já guardada mais a resposta, uma vez cada. |
  | Erro de conexão do navegador | Pergunta já guardada mais a bolha de erro. |

  A remoção precisa identificar a ocorrência enviada, inclusive se houver pergunta anterior com texto igual. Conservar o formato `{q,t,c}`, o limite de 40 turnos guardados, o fio em memória de seis turnos e a restauração imediata. A saída da página antes da resposta conserva a pergunta enviada. O contrato `transitorio` existente também continua valendo para a falha do interpretador devolvida em JSON pelo servidor. `app/templates/core/_copiloto.html:140-172,214-235`; `app/core/views_ia.py:1055-1082`.

  **RED pelo navegador:** em `test_restaura_conversa_imediatamente_com_fetch_pendente`, inverter a asserção de `pendente` para exigir a pergunta nova guardada. Em `test_transitorio_fica_no_fio_e_nao_no_navegador`, exigir a pergunta durante a espera, sua retirada ao concluir e a persistência única do turno normal seguinte. Estender `test_MORDE_enter_aguarda_resposta_ou_erro_preservando_a_proxima_pergunta` para conferir `hxIaFio` após erro real do fetch e após resposta normal. Incluir pergunta repetida. Preservar `test_falha_do_interpretador_nao_grava_pergunta_pessoal` e o smoke de baixar e recarregar. `app/core/tests/test_smoke_clique_ia_perguntar.py:215-234,272-382,426-541`.

- **X-3. (3) B04 — Parâmetros da recusa parcial.** A menor alteração está na chamada de `_recorte_auditavel` em `consultar`. Para pedido recuperado da sessão no clique de arquivo, habilitar `guardado=True`, como já ocorre na recusa inicial de arquivo conhecido. O nome canônico de posto, praça ou empresa deve sobreviver à falta de uma ação. A condição pode usar conjuntamente `formato_arquivo is not None` e `dia_da_resposta is not None`, parâmetros fornecidos pela porta do arquivo a partir da sessão. Conservar a proteção contra texto arbitrário vindo de pedidos externos. Usar o escritor `_auditar` existente. `app/core/ia_catalogo.py:916-941,1012-1034`; `app/relatorios/views.py:1553-1577`.

  **RED pela porta:** ampliar `test_recusa_arquivo_conhecido_mantem_parametros_sem_nome`. Primeiro obter a URL por uma consulta autorizada com pessoa, tipo, posto nominal, período e colunas. Retirar `ver_ausencias`, mantendo `ver_cadastro`, e baixar. Depois retirar as demais ações e repetir. Ambas as recusas devem ser HTTP 403, sem arquivo, com uma linha de auditoria por tentativa e os mesmos parâmetros, inclusive posto canônico, quantidade de pessoas, período, formato efetivo, colunas, dia da resposta e ação faltante. Conferir ausência de nomes de pessoas e CPF. Manter a prova de que o leitor não é chamado. `app/core/tests/test_ia_catalogo_arquivo.py:181-201,534-560`; `app/core/ia_catalogo.py:891-907`.

  É particularmente importante preservar `test_recusas_auditam_uma_vez_com_motivo_e_parametros_seguros`, que fornece `formato_arquivo` diretamente junto de um pedido com texto arbitrário. O formato sozinho não prova a origem canônica do pedido. `app/core/tests/test_ia_catalogo.py:1123-1143`.

- **X-4. (4) B05 — Dia da conta de ausência.** Em `consultar`, estender a escolha de `dia_leitura` para usar `dia_da_resposta` também no assunto `ausencia`, inclusive quando existe período explícito. Preservar a condição atual da escala sem período. O parâmetro já é guardado na resposta e recuperado no clique, portanto basta alterar a seleção do dia entregue ao leitor. `app/core/views_ia.py:920-926`; `app/relatorios/views.py:1554-1557,1574-1575`; `app/core/ia_catalogo.py:1128-1131`.

  **RED pela porta:** montar afastamento aberto iniciado em 15/11/2026 e responder em 26/12/2026. Sem período, conferir 42 dias. Baixar PDF e CSV em 27/12 e exigir os mesmos 42 dias. Repetir para período de 01/12 a 31/12, exigindo 26 dias dentro da janela e a declaração até 26/12. Conferir também período encerrado em 20/12. Comparar resposta, abertura e linhas dos arquivos. A marca de consulta do arquivo continua indicando o dia do clique. A permissão, a visibilidade e os registros continuam sendo relidos naquele clique. `app/core/ia_catalogo.py:238-242,283-287`; `app/core/tests/test_ia_catalogo_arquivo.py:144-163,203-222,430-447,573-587`.

- **X-5. (5) B07 — Ação com anexo.** Corrigir `pede_relatorio` para que as quatro formas abaixo não contem como pedido de arquivo.

  - `o arquivo esta anexado`
  - `segue o arquivo`
  - `arquivo em anexo`
  - `com o arquivo anexado`

  A comparação deve reconhecer também a escrita acentuada e em maiúsculas. Desconsiderar a menção ao anexo apenas para decidir se há pedido de relatório. Preservar a frase original para a leitura dos campos da ação. Uma frase da base que abre uma ação continua abrindo a mesma intenção. `app/core/intake.py:212-241`; x_4 e x_5 fornecidos.

  **Tabela inteira para o teste.** Ler por código `_PEDE_ACAO` e `_GATILHOS` de x_4. O patch x_5 mostra que os dois conjuntos originais foram preservados. A matriz deve percorrer todos os verbos e todos os gatilhos individuais das sete intenções, na ordem declarada. `app/core/intake.py:145-172`.

  A extração da tabela de referência pode ser feita diretamente sobre o texto Python de x_4:

  ```python
  arvore = ast.parse(texto_da_base)
  tabela = {
      no.targets[0].id: ast.literal_eval(no.value)
      for no in arvore.body
      if isinstance(no, ast.Assign)
      and isinstance(no.targets[0], ast.Name)
      and no.targets[0].id in {"_PEDE_ACAO", "_GATILHOS"}
  }
  ```

  Conferir os valores extraídos contra as tabelas importadas de `core.intake`. Gerar a matriz do teste por iteração sobre essas tabelas, sem transcrever verbos ou gatilhos e sem introduzir dependência de Git na execução do teste. [nao verificado]

  Para cada verbo e cada gatilho, calcular a intenção esperada pela ordem e pelas guardas da base, antes de acrescentar as quatro formas. Há combinações em que a primeira intenção encontrada difere da chave do gatilho usado para montar a frase. A prova deve exigir a intenção que a base efetivamente escolheria. `app/core/intake.py:145-172,177-191,224-241`; x_4, função `intencao_da_frase`.

  **Exceção:** havendo pedido efetivo de relatório, lista ou arquivo de um dos quatro assuntos, prevalece o catálogo, inclusive quando a frase contém verbo de ação e uma das quatro menções de anexo. Preservar também os pedidos de formato e as continuações já atendidas. Exemplos de controle são «me passa o relatório de atestados da Maria» e «troque a escala do João e me dê um relatório de escalas». O segundo deve ir ao catálogo pela exceção. `app/docs/CORTES.md:2098`; `app/core/tests/test_ia_catalogo_chat.py:132-185,387-399`.

  **RED pela porta:** substituir a expectativa invertida de `test_todos_os_verbos_de_acao_com_anexo`. Cruzar a tabela integral com as quatro formas, verificar `intencao_da_frase` e realizar o POST autenticado para cada combinação reconhecida pela base. Começar cada caso com ação e proposta limpas. Montar frases com dados faltantes para conferir a intenção registrada na sessão, a resposta `intake_*` e `svc.assert_not_called()`. Incluir o caso de origem «passa para a escala 12x36 do João, o arquivo está anexado». Para a exceção, exigir chamada ao serviço e resposta do catálogo, preservando uma ação anterior aberta. `app/core/tests/test_ia_catalogo_chat.py:557-569`; `app/core/views_ia.py:317-336,463-502,1026-1054`.

leitores:

- `app/core/views_ia.py:950-979` lê a pendência de escolha, incluindo o novo nome associado à referência oferecida.
- `app/core/views_ia.py:1035-1046` lê a classificação de ação e de pedido de relatório.
- `app/templates/core/_copiloto.html:140-172,214-235` lê `hxIaFio` e o JSON de `ia_perguntar`.
- `app/relatorios/views.py:1553-1575` lê o pedido canônico e o dia da resposta guardados na sessão.
- `app/core/ia_catalogo.py:1020-1034,1128-1131` lê os parâmetros de auditoria e a referência temporal da consulta.

escritores:

- `app/core/views_ia.py:908-935` continua sendo o escritor do pedido, pendência e parâmetros do arquivo na sessão.
- `app/templates/core/_copiloto.html:144-172,214-235` grava e retira turnos de `hxIaFio`.
- `app/core/ia_catalogo.py:891-907` continua sendo o escritor único da auditoria, com `estrito=True`.

RED

- X-1: `test_escolha_revalida_visibilidade` ampliado e nova cobertura de número inválido, CPF externo e nome com assunto novo. `app/core/tests/test_ia_catalogo_chat.py:258,630`.
- X-2: restauração com fetch pendente, transitoriedade e conclusão por erro. `app/core/tests/test_smoke_clique_ia_perguntar.py:215,272,313`.
- X-3: recusa parcial comparada à total. `app/core/tests/test_ia_catalogo_arquivo.py:181,534`.
- X-4: ausência aberta baixada no dia seguinte, com e sem período. `app/core/tests/test_ia_catalogo_arquivo.py:144,430,573`.
- X-5: matriz integral de ações da base com as quatro formas e exceção de relatório. `app/core/tests/test_ia_catalogo_chat.py:132,146,557`.

ENTREGA

Primeira linha do r.md: `RESUMO: verde|vermelho|achado|bloqueia N | proximo: <passo> | onde: arquivo:linha`. Depois, uma linha por decisão, identificando arquivo, teste RED, resultado após a cura e defeito plantado que o teste pegou. Se uma decisão estiver errada diante do código, registrar a divergência com arquivo e linha. `.claude/skills/codex-e-agentes/SKILL.md:61-69`.

perguntas de lei: 0

PROIBIDO: arquivo fora de ARQUIVOS; outro ponto além dos cinco de app/ desta volta; alterar o chat geral, sua busca, o modelo, ponto/, folha/, migration ou o mecanismo de confirmação das ações; guardar CPF na pendência; aceitar dado médico livre na auditoria; executar suite, selo ou sonda; criar `__pycache__`; usar `py_compile`; commit; except genérico novo. Datas fixas nos testes. Texto de tela em português simples, com acento. Preservar o Proibido do V2. `app/docs/CORTES.md:2097-2108`.

# B. LISTA DA SESSÃO

## (1) B01 — Relatório de escala

**Alteração.** `mensageria/nucleo/catalogo.py:25-29,165-186`.

Na precedência de pedido de relatório, lista ou arquivo, considerar `_ASSUNTO`, que inclui escala e cadastro por termos gerais de colaborador. Hoje a comparação anterior a `_SEGUE_COMO_HOJE` usa `_ASSUNTO_DA_PESSOA`, que exclui esses termos.

Aplicar a ampliação somente à precedência do pedido de relatório. Preservar as restrições de procedimento e de assunto do chat anterior.

**RED:**

- Acrescentar «Relatório de escalas do Ponto Azul» a `test_vai_ao_catalogo`. `mensageria/nucleo/tests/test_catalogo.py:119`.
- Pela API real usada por `ApiTests._post`, exigir `catalogo=True`, um pedido de escala e nenhuma chamada a `pergunta_de_rota` ou `contexto_do_chat`. `mensageria/nucleo/tests/test_catalogo.py:182-199`; `mensageria/nucleo/views.py:145-153`.
- Preservar «relatório de HE de quem voltou de férias» no chat anterior. `mensageria/nucleo/tests/test_catalogo.py:87`.

**Frase antiga do golden ameaçada:** «qual a escala do Thiago?», caso `copiloto_homonimo`. Uma ampliação indiscriminada de `_ASSUNTO_DA_PESSOA` faria essa pergunta mudar de destino. O teste que conserva os 68 casos antigos deve continuar passando. `eval/golden.py:325-326`; `eval/test_catalogo.py:38-44`; `mensageria/nucleo/catalogo.py:184-186`.

## (5) B07 — Menção de anexo na mensageria

**Alteração.** `mensageria/nucleo/catalogo.py:27-29,170-186`.

Existe um lado da mensageria: `_LISTA` reconhece `arquiv` independentemente de ser pedido ou menção ao anexo. Desconsiderar as quatro expressões de X-5 ao avaliar a presença de pedido de arquivo. Conservar a frase original no prompt e no diário.

A proteção integral das ações da base pertence ao intake do core, que atua antes da chamada à mensageria. `app/core/views_ia.py:1035-1054`.

**RED:**

- Em `test_segue_como_hoje`, cruzar «qual a escala do Thiago?» com as quatro formas. Exigir o destino que a frase tinha sem o anexo.
- Em `test_vai_ao_catalogo`, cruzar um pedido explícito de relatório de escala com as mesmas quatro formas. Exigir catálogo.
- Repetir os controles pela API real, conferindo os respectivos caminhos com e sem carregamento de contexto geral. `mensageria/nucleo/tests/test_catalogo.py:119-127,182-199,299-303`.

## X-6. (7) B13 — Exame

**Alteração 1.** `eval/juiz.py:248-286`.

Na comparação de `periodo`, exigir `type(v) is int` para `inicio_dia`, `fim_dia`, `mes` e `ano`, inclusive nos períodos dentro de `por_assunto`, quando presentes. Preservar os formatos absolutos e `None`. O core já exige inteiros para os campos numéricos. `app/core/ia_catalogo.py:47-72,868-877`.

**RED:** ampliar `test_forma_errada_e_erro_e_nao_queda` com um período esperado de dias 13 a 22 e os valores devolvidos `13.0` e `22.0`. Exigir erro identificado por `periodo`. Conferir também `mes` e `ano` decimais equivalentes aos inteiros esperados. Confirmar que o período inteiro correto continua aceito. `eval/test_catalogo.py:89-96`; `eval/golden.py:14-18`.

**Alteração 2.** `eval/juiz.py:303-309`.

O julgamento determinístico de mudança de destino deve ocorrer quando existe `pedido` **ou** `catalogo is True`. Uma pergunta antiga marcada como catálogo sem pedido recebe `pedido_errado`, inclusive na falha do interpretador. Perguntas novas sem pedido continuam sendo erro.

**RED:** ampliar `test_pedido_vazio_tambem_mudou_de_destino` com pergunta antiga recebendo `{"catalogo": true, "motivo": "pedido_ilegivel"}`, sem chave `pedido`. Repetir com `erro_transitorio`. Exigir `pedido_errado` e que o juiz externo não seja chamado. Preservar a cobertura existente de pedido vazio. `eval/test_catalogo.py:111-125`; `mensageria/nucleo/catalogo.py:264-267`.

# C. CONTRATO ENTRE OS DOIS LADOS

Nenhum campo novo precisa atravessar a fronteira entre app/ e mensageria/. As alterações dependem destes contratos existentes.

| Campo ou comportamento | Escritor e leitor |
|---|---|
| `catalogo`, descritor dos assuntos | Core envia e mensageria lê. `app/core/views_ia.py:1050-1051`; `mensageria/nucleo/catalogo.py:241-256`. |
| `catalogo=True`, inclusive sem pedido | Mensageria devolve. Core audita e produz a resposta transitória. Eval julga o destino. `mensageria/nucleo/catalogo.py:264-267`; `app/core/views_ia.py:1068-1082`; `eval/juiz.py:303-309`. |
| `pedido.periodo` | Mensageria devolve o período. Core exige a forma válida e valores inteiros. Eval deve conferir a mesma forma. `app/core/ia_catalogo.py:47-72`; `eval/juiz.py:270-286`. |
| Menção de anexo e pedido de relatório | O significado das quatro formas deve coincidir nos dois classificadores. A ação reconhecida é resolvida pelo core e um pedido efetivo segue à mensageria. `app/core/intake.py:212-241`; `mensageria/nucleo/catalogo.py:165-186`. |
| `transitorio=True` | Contrato interno de app/, entre o servidor e o navegador. `app/core/views_ia.py:942-943`; `app/templates/core/_copiloto.html:227-234`. |

O novo campo com os nomes dos candidatos, os parâ

[truncado em 20000 de 25148 caracteres]

_7182 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
