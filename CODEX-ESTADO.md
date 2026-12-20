# CODEX-ESTADO

> Ultima resposta processada: **20/12/2026 07:18** · publicado em **20/12/2026 07:19** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 20/12 07:18 · sessao 58cbd022ffcb · PISTA-PESO · verificador · origem=Code

RESUMO: bloqueia 2 | fila 8 | proximo: fechar a classificacao pre-lancamento e proteger os recibos na volta | onde: bin/pista_roda.sh:83

## BLOQUEIO — 2

### B1. Falha comprovadamente anterior ao lançamento ainda pode prender a reserva

A c7 corrigiu os dois caminhos específicos identificados na c6, mas deixou uma classe de falhas escapar do tratamento de infraestrutura. `bin/pista_roda.sh:75-90,142-154`.

Intercalamento pela porta real, com dublê:

1. `pede` aceita o pedido e o executor reserva o peso.
2. O primeiro SSH de `prepara()` devolve bytes inválidos para a codificação usada por `check_output(text=True)`.
3. A decodificação levanta `UnicodeDecodeError`, subclasse de `ValueError`.
4. O tratamento de `suite()` deixa essa exceção escapar. [nao verificado]
5. O tratamento externo grava reserva inconclusiva, sem publicar rc, embora sequer tenha tentado criar o worktree. `bin/pista_roda.sh:31-58,75-84,142-154`.

A mesma classe de falha na consulta de `nproc` após o aceite pode abandonar a cabeça da fila antes da admissão. `bin/pista.sh:85-93`, `bin/pista_roda.sh:127-140`.

**Correção mínima:** tratar a falha de decodificação no próprio trecho anterior ao lançamento e na consulta de capacidade, permitindo concluir rc 71. A execução desse RED está [nao verificado].

### B2. A volta pode devolver um recibo anterior como resultado de um pedido novo

O servidor novo antecipa segundos para produzir IDs exclusivos. O predecessor restaurado calcula novamente o ID pelo relógio e usa `mkdir -p`, mesmo quando a pasta já existe. `bin/pista.sh:151-159`, `x_5_servidor_atual.sh:24-27`.

O próprio caso16 permite construir o intercalamento:

1. Concluir o pedido `novo`.
2. Executar `--volta` e restaurar o predecessor.
3. Fazer o relógio do dublê coincidir com o segundo do ID `novo`.
4. Pedir novamente o mesmo SHA.

O predecessor devolve o ID existente. Seu executor trunca `roda.out`, substitui `pid` e encontra o rc anterior. `espera` devolve imediatamente o recibo antigo. `bin/tests/test_pista_admissao.sh:739-756`, `x_6_roda_atual.sh:6-9,24-25`, `x_5_servidor_atual.sh:28-33`.

Com o mesmo SHA, ID e provas válidas, o consumidor pode aceitar aquele verde como resultado do pedido novo. `bin/suite.sh:670-678,792-797`.

**Correção mínima:** estabelecer na volta uma proteção efetiva contra reutilização dos IDs restaurados antes de reabrir a entrada. A simples conferência do inventário é insuficiente. Acrescentar ao caso16 um pedido após a restauração, com colisão deliberada. Execução e ocorrência real [nao verificado].

## 1. Os seis bloqueios da c6

| Bloqueio de x_7 | Julgamento |
|---|---|
| B1 — diagnóstico quebra o parser | **Fechado.** O diagnóstico passou para a porta específica. O caso17 executa a função real do cliente. `bin/pista.sh:188-213`, `bin/tests/test_pista_admissao.sh:759-784`. |
| B2 — falha anterior ao lançamento prende peso | **Aberto residualmente.** Fetch recusado e abertura do log foram corrigidos. Persiste o caminho do B1 deste laudo. `bin/pista_roda.sh:75-90,142-154`. |
| B3 — resposta conserva a exclusão | **Fechado.** As seis portas emitem suas respostas depois de soltar a trava. `bin/pista.sh:173,210-250,265-273,314`. |
| B4 — SHA7 e histórico legado | **Fechado conforme a decisão D4.** SHA7 aceito, ID novo compatível e histórico consultável pelo ID original. `bin/pista.sh:77-82,131-159,206-209`. |
| B5 — barreira de instalação | **Fechado no escopo do brief c7.** O fechamento da geração nova está implementado e o caso21 exercita o produtor suspenso. A contenção antiga ficou expressamente com o operador. A integridade da volta ainda tem o B2 deste laudo. `bin/pista.sh:146-148,275-302`, `bin/tests/test_pista_admissao.sh:899-934`. |
| B6 — selo verde sem caso | **Fechado.** Nomes desconhecidos e argumento vazio são recusados. Sem argumentos, executa os 22 casos. `bin/tests/test_pista_admissao.sh:937-958`. |

**Regressão específica da c7 sobre a c6:** `estado argumento` antes era tolerado e agora devolve 64. Há referência a essa forma no selo do disjuntor, mas seu uso como consumidor efetivo da pista está [nao verificado]. A mudança cabe na fila de compatibilidade. `bin/pista.sh:317-320`, `bin/tests/test_agente_no_modelo.sh:323`.

## 2. Decisões D1 a D6

| Decisão | Julgamento | Evidência |
|---|---|---|
| D1 | **Cumprida** | `bin/pista.sh:188-213`, `bin/tests/test_pista_admissao.sh:759-784`. |
| D2 | **Parcial** | Os caminhos exigidos pelo caso18 estão corrigidos. Permanece B1 deste laudo. `bin/pista_roda.sh:75-90,142-154`. |
| D3 | **Cumprida** | Emissão fora da exclusão e caso19 cobrindo as seis portas. `bin/pista.sh:173-273,309-314`, `bin/tests/test_pista_admissao.sh:810-875`. |
| D4 | **Cumprida** | Aceitação SHA7, seleção dos oito considerando legados e consulta histórica. `bin/pista.sh:77-82,131-159,206-209`. |
| D5 | **Cumprida na exigência literal do brief** | Marcador, recusa na publicação, migração e volta fechadas. Segurança integral da volta depende da correção adicional B2. `bin/pista.sh:146-148,275-302`, `bin/tests/test_pista_admissao.sh:899-934`. |
| D6 | **Cumprida** | `bin/tests/test_pista_admissao.sh:937-958`. |

### Consequências para os consumidores

- O zero acrescentado ao SHA7 integra apenas o ID. O SHA original segue para o Git, ambiente e recibo. O cliente ordinário trabalha com SHA completo e exige correspondência com seus oito primeiros caracteres. `bin/pista.sh:153-168`, `bin/pista_roda.sh:54-58,94-98,117`, `bin/suite.sh:665-672`.
- O certificador exige SHA40. O leitor de impacto aceita o ID como identificador opaco. `bin/pista_certifica.sh:30-31,61-63`, `bin/suite_impacto_estado.py:47-58`.
- Com um legado entre os oito terminados, aparecem sete linhas compatíveis. O cliente usa até cinco IDs recentes, portanto um único legado nessa situação conserva a quantidade necessária. Com vários legados, pode perder amostras suficientes e recusar uma pista ocupada por falta de medida. `bin/pista.sh:206-209`, `bin/suite.sh:518-539`.

O censo externo x_a não foi incluído no dado recebido. Eventuais consumidores que extraem o SHA diretamente do ID estão [nao verificado].

### Mecanismos que podem sair

O subprocesso `date` pode ser substituído pelo relógio Python, que já existe no servidor. Também é possível simplificar o cálculo de `.ordem`, preservando a ordem monotônica entre publicações. `bin/pista.sh:40-41,151-161`.

O marcador `.fechada`, a identidade do dono e a publicação indivisível têm função concreta no contrato reduzido. `bin/pista.sh:57-65,146-173,279-302`.

## 3. Reserva e FIFO

**Capacidade constante, geração nova isolada:** a soma dos pesos reservados respeita o limite. Conferência da cabeça, soma e gravação de `inicio` acontecem sob a mesma trava. `bin/pista.sh:73-74,99-102,177-185`, `bin/pista_roda.sh:127-139`.

A FIFO segue a ordem de publicação, inclusive na virada do ano. Uma chegada anterior pela rede pode publicar depois de outra. `bin/pista.sh:146-185`.

Existem situações de parada indefinida:

| Situação | Efeito |
|---|---|
| Dono morto na cabeça da fila | Nenhum pedido posterior ultrapassa. `bin/pista.sh:177-181`. |
| Dono morto em voo | O peso continua contado. `bin/pista.sh:73-74,99-102`. |
| Docker inconclusivo | Reserva retida. `bin/pista_roda.sh:101-105,149-154`. |
| Limpeza ou prune recusados | Reserva retida. `bin/pista_roda.sh:65-72,142-154`. |
| Comando externo indefinidamente bloqueado | Executor pode permanecer vivo sem progresso. `bin/pista_roda.sh:31-58,100-103`. |

O operador descobre abandonos mediante `estado --diagnostico`. O estado ordinário fica limpo para o cliente. `espera` permanece esperando e inexiste aviso automático nesses caminhos. `bin/pista.sh:188-233`.

A recuperação administrativa foi mantida no saldo autorizado. Sua execução nas pistas está [nao verificado]. `app/docs/BACKLOG.md:2919`.

Se os núcleos diminuírem durante uma execução, o peso anteriormente reservado pode superar a capacidade nova. A próxima admissão consulta novamente a capacidade. `bin/pista_roda.sh:131-139`.

## 4. Exclusão e prazo

Docker, Git e limpeza de worktree estão fora de `.admissao`. A preparação e o prune usam `.prepara`. O kill também acontece depois da liberação da exclusão. `bin/pista_roda.sh:35-118,142-148`, `bin/pista.sh:253-273`.

Permanecem operações de filesystem, arquivamento e publicação de diretório temporário sob admissão. `bin/pista.sh:113-128,161-173`.

**O prazo do cliente ainda não está garantido:**

- Cada executor pendente consulta `nproc` sob exclusão, mesmo fora da cabeça da fila, com timeout individual de dois segundos. Diversas consultas lentas consecutivas podem consumir o prazo do cliente. `bin/pista_roda.sh:127-140`, `bin/pista.sh:85-93`.
- `pede` chama `date` sem timeout sob a exclusão. `bin/pista.sh:146-159`.
- `ping` e `estado` percorrem os diretórios correntes. O histórico arquivado sai dessa varredura, mas os abandonados permanecem nela. `bin/pista.sh:69-74,188-205,309-313`.

Os prazos do cliente são 30 segundos para ping e estado e 60 para pedido. Os casos13, 14 e 19 exercitam respectivamente Docker lento, retenção de 5.566 recibos sintéticos e saída bloqueada com 300 abandonados. Latência efetiva nas pistas sob carga [nao verificado]. `bin/suite.sh:429,501-505`, `bin/tests/test_pista_admissao.sh:463-518,810-875`.

## 5. Vereditos recebidos hoje

| Resultado | Interpretação |
|---|---|
| Verde com provas completas | Aceitável pelo cliente e, no pouso, pelo certificador. `bin/suite.sh:783-797`. |
| Vermelho comprovado | Retorna 1. `bin/suite.sh:799-802`. |
| Cancelado com rc 130 e texto `cancelado` | O cliente acaba classificando como infraestrutura 71 pela ausência do recibo completo. `bin/pista_roda.sh:115-116`, `bin/suite.sh:725-748,410`. |
| Infraestrutura conhecida, rc 71 | Encerra a coleta como infraestrutura. `bin/suite.sh:732-748`. |
| Reserva inconclusiva | Continua esperando. `bin/pista.sh:216-233`. |

Um término espontâneo 137, sem OOM, pode virar 130 se o marcador de cancelamento for gravado depois da saída do container e antes da classificação. O kill confirmado sequer é condição dessa classificação. Trata-se do saldo do pouso próprio do cancela. `bin/pista.sh:260-273`, `bin/pista_roda.sh:103-116`.

Existe ainda a classificação do cliente de rc 3 e 75 como 1, além do caminho de vermelho de pouso baseado em `FAILED`, `Ran` e SHA. São comportamentos do cliente atual. `bin/suite.sh:799-809`.

O certificador exige identidade, SHA, rc zero, OOM zero e provas da inteira. A reutilização de recibo descrita no B2 é a exceção relevante para a integridade dessa identidade. `bin/pista_certifica.sh:48-111`.

## 6. Comparação com o par atual

| Aspecto | Resultado |
|---|---|
| CPU e memória | Mantidos `--cpus par` e `--memory 6g`. `x_6_roda_atual.sh:58`, `bin/pista_roda.sh:92-93`. |
| Rede e credenciais | Mantidos `pista_net` e `env_pista` no host. `x_6_roda_atual.sh:58-59`, `bin/pista_roda.sh:93-94`. |
| Variáveis | Mantidas `REGUA_DB`, `PYTHONDONTWRITEBYTECODE` e as cinco `HASNER_*`. `x_6_roda_atual.sh:59-60`, `bin/pista_roda.sh:94-96`. |
| Montagens | Mantidas app e staticfiles somente leitura. `x_6_roda_atual.sh:61`, `bin/pista_roda.sh:97`. |
| Shm e ulimits | Ambos usam os padrões do Docker. `x_6_roda_atual.sh:58-63`, `bin/pista_roda.sh:92-99`. |
| Imagem | A execução nova usa o ID da imagem previamente conferida. `bin/pista_roda.sh:39-53,98`. |
| Vagas | Saem `PISTA_VAGAS`, `.trava.N` e `vaga`, substituídos pela reserva ponderada. `x_6_roda_atual.sh:25-35`, `bin/pista.sh:177-185`. |
| Destacamento | `setsid nohup` passa a `start_new_session=True`. Desaparece a imunidade explícita a SIGHUP. `x_5_servidor_atual.sh:26`, `bin/pista.sh:166-168`. |
| Identidade | `pid` passa a `dono`, contendo PID, boot e instante de nascimento. `x_6_roda_atual.sh:9`, `bin/pista.sh:57-65`. |
| Log | Captura direta preservada. A pesquisa dos sessenta erros percorre o arquivo inteiro. `x_5_servidor_atual.sh:45-46`, `bin/pista.sh:236-250`. |
| Mensagens | Desaparece a linha de digests local/VM. Falhas de preparação 70, 72, 73, 74 e 75 podem passar a 71. `x_6_roda_atual.sh:38-56`, `bin/pista_roda.sh:35-90`. |
| Ping | Prefixo preservado, pesos acrescentados e data final repetida. `bin/pista.sh:309-314`. |
| ID | Colisões evitadas nas duas raízes, segundos incrementados e SHA7 preenchido com zero. `bin/pista.sh:151-159`. |
| Cancela | Fila termina em 130 sob exclusão. Em voo, a reserva é conservada até conclusão pelo executor. `bin/pista.sh:253-273`. |

O paralelo padrão oito permanece, inclusive quando o cliente omite o argumento. `bin/pista.sh:135-140`, `bin/suite.sh:665`.

## 7. Instalação, arquivo e volta

O marcador é suficiente para os produtores da geração nova enquanto a entrada permanece fechada. O caso21 prova a recusa antes da publicação na migração e na volta. `bin/pista.sh:146-148`, `bin/tests/test_pista_admissao.sh:899-934`.

Para a geração antiga, o caso16 injeta uma trava herdável no produtor selecionado. Isso prova a propriedade da trava simulada, inclusive através de `setsid`, e a necessidade de uma barreira anterior à publicação. `bin/tests/test_pista_admissao.sh:700-729`.

A pausa do ACORDA cobre sua geração e sua porta de lançamento. Chamadas diretas, canais SSH e processos locais exigem a conferência administrativa prevista na entrega. `bin/pausar.sh:34-42,74-91`, `bin/acorda.py:218-245`, `bin/suite.sh:417-429`.

A abrangência efetiva do recusador e a enumeração integral dos produtores antigos estão [nao verificado].

O arquivamento e `--volta` conferem colisões antes de renomear diretórios. `espera` e `log` mantêm o descritor aberto durante uma movimentação concorrente. Uma interrupção pode dividir o histórico entre as duas raízes, permitindo retomar a operação fechada. `bin/pista.sh:113-128,216-250,293-302`.

O risco de reutilização posterior pelo predecessor é o B2 deste laudo.

## 8. Selo e mutantes

Há cobertura estrutural dos 16 casos anteriores:

| Propriedade | Caso atual |
|---|---|
| Peso, concorrência, FIFO, capacidade variável e falha normal de nproc | 01–05. `bin/tests/test_pista_admissao.sh:280-354`. |
| ID exclusivo, dono suspenso, PID reciclado, morto e cancelamento | 06–09. `bin/tests/test_pista_admissao.sh:357-421`. |
| Falha anterior ao run, run inconclusivo, recibo, log e prune | 10–12 e 18. `bin/tests/test_pista_admissao.sh:424-460,786-807`. |
| Consultas perante Docker lento e histórico extenso | 13–14 e 19. `bin/tests/test_pista_admissao.sh:463-518,810-875`. |
| Arquivamento concorrente, legado, instalação e volta | 15–16, 20–21. `bin/tests/test_pista_admissao.sh:520-554,690-756,877-934`. |

O mecanismo antigo de `create/start` saiu do escopo. A propriedade remanescente de conservar peso diante de um lançamento inconclusivo segue exercitada pelo caso10. `bin/pista_roda.sh:100-105`, `bin/tests/test_pista_admissao.sh:424-434`, `app/docs/BACKLOG.md:2919`.

**Lacunas:**

- O caso20 chama o parser real, mas permanece no ramo de vaga imediata. A estimativa baseada nos recibos terminados fica sem exercício nesse caso. `bin/tests/test_pista_admissao.sh:759-769,877-896`, `bin/suite.sh:514-539`.
- O caso16 consulta recibos depois da volta, mas deixa de pedir um novo job sob o predecessor restaurado. `bin/tests/test_pista_admissao.sh:751-756`.
- O selo básico de verde/vermelho deixa de exercitar o certificador real e OOM verdadeiro. `bin/tests/test_pista_admissao.sh:437-449`.
- Os tetos de 15 segundos podem causar oscilação por carga. No caso19, a leitura integral do pipe acontece antes do `wait(timeout=15)`, podendo também esperar indefinidamente. `bin/tests/test_pista_admissao.sh:120-124,841-843`.
- `mata()` usa pidfd e confere boot e nascimento. `encerra()` usa somente a coincidência do HOME temporário para determinar pertencimento. Um processo alheio que compartilhasse esse HOME seria atingido. Ocorrência [nao verificado]. `bin/tests/test_pista_admissao.sh:245-277`.

A c10 contém a guarda `${W:?}` na fixture do predecessor, conforme solicitado. `bin/tests/test_pista_admissao.sh:667`. A execução do selo de guarda está [nao verificado].

O anexo x_b está ausente. Assim, os mutantes específicos que deixaram de aplicar, seus resultados e a razão efetiva de cada RED estão [nao verificado].

## 9. SSH, HOME e versões

A entrada continua interpretando `SSH_ORIGINAL_COMMAND`, aceita as chamadas remotas da gramática e distingue os verbos administrativos locais. `bin/pista.sh:275-325`.

O cabeçalho aceita execução pelo shell e carregamento Python. O executor carrega obrigatoriamente o servidor instalado em `$HOME/pista/pista.sh`, exigindo instalação coerente do par. `bin/pista.sh:1-6,20`, `bin/pista_roda.sh:1-6,17-23`.

O produto requer pelo menos Python 3.7, incluindo `time.time_ns()` e `subprocess` com `text=True`. O selo requer adicionalmente Python 3.9 e suporte do kernel a pidfd. `bin/pista.sh:86,160`, `bin/tests/test_pista_admissao.sh:247-254`.

O comando forçado, HOME efetivo, versões de Bash e Python e kernel disponíveis nas duas pistas estão [nao verificado].

## FILA — 8

| Item | Correção mínima |
|---|---|
| F1. Cancelamento e classificação causal | Confirmar interrupção antes de atribuir 130, incluindo cancelamento entre preparação e run. Pouso próprio. `bin/pista.sh:260-273`, `bin/pista_roda.sh:79-116`. |
| F2. Cliente e painéis | Estimativa ponderada, amostras legadas, classificação de cancelamento e pista sem resposta. Pouso B e saldo dos painéis. `bin/suite.sh:501-547,725-748`, `x_4_avais.txt:1`. |
| F3. Reserva inconclusiva | Preservar a prova de término antes de eventual falha no `docker rm` e indicar executor vivo sem progresso. `bin/pista_roda.sh:103-118,142-154`. |
| F4. Prazo da admissão | Remover subprocesso `date` e consultas de capacidade desnecessárias dos pedidos fora da cabeça, preservando o tratamento de peso impossível. `bin/pista.sh:151-159`, `bin/pista_roda.sh:127-140`. |
| F5. Custo do log | Encerrar a busca após sessenta erros e evitar carregar todo `roda.out` para devolver cinco linhas. `bin/pista.sh:233,242-250`. |
| F6. Precisão do selo | Exercitar estimativa ocupada, OOM, certificador e distinguir timeout de falha da propriedade. `bin/tests/test_pista_admissao.sh:120-124,437-449,759-769,841-843`. |
| F7. Isolamento do selo | Restringir a limpeza a processos comprovadamente pertencentes à execução. `bin/tests/test_pista_admissao.sh:258-277`. |
| F8. Compatibilidade restante | Conferir nomes históricos fora da expressão de ID, tolerância anterior de `estado` e comportamento perante SIGHUP. `bin/pista.sh:69,317-320,166-168`, `x_5_servidor_atual.sh:26,34-40`. |

**Veredito:** a admissão ponderada central está correta sob capacidade constante e geração isolada. Restam dois bloqueios de conclusão e preservação dos recibos. `bin/pista.sh:177-185`, `bin/pista_roda.sh:75-90,142-154`, `x_5_servidor_atual.sh:24-33`.

Identidade Git da cópia, execução independente dos selos e mutantes, instalação, volta real e medições de duas horas por pista [nao verificado]. A cópia não apresentava metadados Git acessíveis. A verificação foi exclusivamente por leitura.

## 20/12 07:17 · sessao 3cdc760dfcf8 · COMPETENCIA-PAGA-UM-JUIZ · construtor · origem=Code

RESUMO: verde | proximo: Code executar RED, mutante e suite, seguido da verificacao opus | onde: app/ponto/tests/test_ponta_pequena_na_borda.py:39

### D1 — Cura

Adicionado `travar_entrega(cls.emp.pk)` em `setUpTestData`, seguindo o padrão da fixture irmã. A Empresa fica travada antes da execução do vigia.

- Alteração em `app/ponto/tests/test_ponta_pequena_na_borda.py:36-39`.
- Padrão existente em `app/ponto/tests/test_ponta_pequena_prazo_evento.py:65-68`.

### D2 — Escopo e produção

O diff contém somente três linhas adicionadas à fixture. Todas as asserções foram preservadas (`app/ponto/tests/test_ponta_pequena_na_borda.py:36-39`).

Os chamadores de produção conferidos respeitam o contrato.

- Consumidor adquire Empresa, depois dono, e chama a decisão (`app/chamados/reconciliador.py:1722-1727`).
- Vigia chama a porta exclusivamente com `dry_run=True` (`app/ponto/management/commands/recusar_ponta_pequena.py:99-100`).

### D3 — Quem mais faz seco seguido de escrita

Encontrado um outro teste, `ConsumidoresCompetenciaPagaTest.test_T3_ponta_leitura_dry_e_escrita_concordam`. [nao verificado]

- Executa seco e escrita nas linhas 133-135 e novamente nas linhas 143-144.
- Sua fixture já chama `export.travar_entrega(cls.emp.pk)` na linha 67, garantindo a precedência da Empresa.

Todas essas referências estão em `app/folha/tests/test_consumidores_competencia_paga.py`.

O `VigiaDoComandoTest` executa a sequência inversa, decisão seguida de vigia (`app/ponto/tests/test_o214_ponta_pequena.py:547-548`).

### RED-CERTO

- **RED observado:** `EntregaNaoTravada`, conforme anexo `x_1_vermelho_m3.txt:9720-9723`.
- **Mutante:** remover a chamada `travar_entrega(cls.emp.pk)` em `app/ponto/tests/test_ponta_pequena_na_borda.py:39`. Espera-se reproduzir a exceção na decisão da linha 90. Execução do mutante [nao verificado].
- **Sintaxe:** `python3 -m py_compile` retornou código 0 para o arquivo alterado.
- **Suite Django:** [nao verificado], conforme instrução de não executá-la. [nao verificado]

LEI-AKITA: origem=fixture `CompetenciaAnteriorNaoEntregueTest` (linha 35), testemunha=`app/folha/export.py:650`, RED=`x_1_vermelho_m3.txt:9723`, quem-mais-le=D3, juizes novos=0, padrao=Single Writer Principle.

Certificação funcional pendente do Code e do opus verificador.

## 20/12 06:56 · sessao f0b4cfc54b99 · ORFAS-FILA-DO-VERIFICADOR · verificador · origem=Code

RESUMO: achado | bloqueia 0 | fila 2 | proximo: tratar acao vazia e medir consulta DISTINCT | onde: app/core/views.py:728

## 1. Escritores, leitores e significado de `LogAuditoria.acao`

**Escritor operacional:** `evento` recebe o verbo livre e o grava diretamente. `evento_kw` e `registrar_log` delegam a escrita à mesma porta. (`app/core/observ.py:94,138-162`, `app/core/auditoria.py:19-22`)

Há três escritores históricos em migrations, todos gravando `editar`. O contrato do escritor único exclui migrations e testes expressamente. (`app/ponto/migrations/0057_a4_backfill_pendente.py:44-45`, `app/ponto/migrations/0058_a4_relogio_recomeca.py:43-44`, `app/ponto/migrations/0059_a4_d0_no_primeiro_dia_do_cron.py:37-38`, `app/core/tests/test_contract_trilha.py:23,57-59`)

Exemplos de produtores dos verbos livres mencionados no brief

- `veredito_celula` — `app/ponto/portas/celula.py:1734`.
- `anexar_foto_batida` — `app/ponto/registro_batida.py:454,464`.
- `pergunta_emitida` — `app/chamados/models.py:3693`.

**Censo dos leitores localizados**

| Finalidade | Onde |
|---|---|
| Seletor, filtro e apresentação da auditoria | `app/core/views.py:705-706,728-734`, `app/templates/core/log_auditoria.html:25-26,56-68` |
| Tranca e vigência de perguntas | `app/chamados/juizes.py:303,1475-1479`, `app/chamados/services/carga_pergunta_viva.py:106-107` |
| Deduplicação de atos e recusas | `app/chamados/models.py:455-458,1273,1300,3649`, `app/chamados/reconciliador.py:509,529` |
| Histórico, abertura e cobrança | `app/chamados/services/historico.py:86-95`, `app/chamados/views.py:619-625`, `app/chamados/services/verbos.py:304`, `app/chamados/services/trilha_reabertura.py:67-68` |
| Retração, flip e decisões sobre batidas | `app/ponto/services/retratar_humano.py:47,81,103,234`, `app/ponto/services/flip_batida.py:87,101`, `app/ponto/services/par_relampago_na_lista.py:30-56`, `app/ponto/portas/celula.py:1198-1216` |
| Regeneração, folgas e vínculo | `app/escala/services/regeneracao.py:58-59`, `app/escala/folgas.py:550-551`, `app/colaboradores/views.py:320-325` |
| Veredito, fechamento e férias | `app/ponto/services/veredito_celula.py:116`, `app/ponto/services/fechamento.py:73`, `app/ferias/services.py:215-217` |
| Contadores e vigias | `app/core/portas_da_tela.py:179-181`, `app/core/intake_conversa.py:116`, `app/chamados/services/vigia_loop.py:28-29,114` |
| Canal, materialização e notificações | `app/chamados/canal.py:35`, `app/chamados/services/materializacao.py:2553-2554`, `app/api/views.py:1900-1903` |

**O significado exige contexto.** `ACOES` declara sete escolhas, enquanto o escritor aceita verbos livres de até 64 caracteres. (`app/core/models.py:286-296`, `app/core/observ.py:138-152`)

O exemplo mais relevante é `veredito_celula`, usado tanto na lavra quanto no ato administrativo. O juiz da tranca distingue esses atos pela assinatura em `valor_depois`, verificando `via` ou a presença de `acoes`. A obra apenas apresenta o identificador comum no seletor. (`app/ponto/portas/celula.py:1734-1738`, `app/ponto/services/veredito_celula.py:532-534`, `app/chamados/juizes.py:1475-1479`, `app/core/views.py:728-734`)

## 2. Seletor e casos de borda

| Caso | Resultado na cópia | Onde |
|---|---|---|
| Trilha vazia, sem GET | Somente “Todas as ações” | `app/core/views.py:728-734`, `app/templates/core/log_auditoria.html:24-27` |
| Verbo conhecido | Código com rótulo de `ACOES` | `app/core/views.py:733-734` |
| Verbo desconhecido | Próprio verbo como rótulo, uma vez por valor distinto | `app/core/views.py:728-734` |
| Verbo vazio gravado | Uma opção adicional sem texto, com `value=""` | `app/core/views.py:728-734`, `app/templates/core/log_auditoria.html:24-26` |
| GET com verbo ausente da trilha | Opção acrescentada ao final e selecionada, zero registros | `app/core/views.py:705-706,731-734`, `app/templates/core/log_auditoria.html:26` |

As sete opções fixas da main deixam de aparecer quando estão ausentes da trilha e do GET. A ordenação passa a ser pelo código do verbo. Ambos os comportamentos decorrem de D1. (`x_7_delta.patch`, `app/core/models.py:286-294`, `app/core/views.py:729-734`)

### FILA 1 — Verbo vazio colide com o filtro universal

**Contraexemplo:** uma trilha contendo `evento('', 'CelulaDia', 1, estrito=True)` produz a opção “Todas as ações” e outra opção vazia, ambas com `value=""`. Ao selecionar a segunda, o GET vazio vira `None` e a consulta devolve todos os registros. (`app/core/observ.py:138-152`, `app/core/models.py:296`, `app/core/views.py:695,705-706,734`, `app/templates/core/log_auditoria.html:24-26`)

O cenário é demonstrável estaticamente. Existência de linhas vazias ou de produtor operacional que envie esse verbo em produção: **[nao verificado]**.

Destino da fila: definir o tratamento do verbo vazio e acrescentar teste para a colisão. [nao verificado]

## 3. Consulta adicional e índices

A obra acrescenta uma consulta equivalente a:

```sql
SELECT DISTINCT acao
FROM core_logauditoria
ORDER BY acao;
```

Ela percorre o universo da trilha independentemente dos filtros da página e do limite de 500 registros. (`app/core/views.py:701-730`)

Os índices declarados são:

- `(modelo, objeto_id)`.
- `(usuario, criado_em)`.

Nenhum contém `acao`. A consulta anterior de modelos distintos dispõe do primeiro índice, cujo prefixo é `modelo`. (`app/core/models.py:313-316`, `app/core/migrations/0002_log_auditoria.py:34`)

### FILA 2 — Custo da nova consulta global

**Contraexemplo:** uma trilha com 100 mil linhas de `veredito_celula` e uma pesquisa por data sem resultados. A página continua pedindo os valores distintos de toda a coluna `acao`, mesmo apresentando zero registros. (`app/core/views.py:711-729`)

Há trabalho adicional comprovado pela consulta introduzida. O plano escolhido pelo PostgreSQL, os índices efetivamente existentes em produção e a duração da consulta são **[nao verificado]**.

O brief relata mais de 100 mil linhas de verbos livres, porém o anexo não apresenta a saída tabular da sonda. (`x_3_brief.md:11`)

Destino da fila: medir `EXPLAIN ANALYZE` e decidir sobre índice em `acao` com o resultado.

## 4. Escape do GET no HTML

**Sim.** O GET fornece uma string que entra nos pares de opções. O template Django interpola `cod` em atributo entre aspas e `label` no conteúdo, com o autoescape padrão. (`app/core/views.py:695,731-734`, `app/config/settings/base.py:71-87`, `app/templates/core/log_auditoria.html:26`)

Por exemplo, um verbo contendo `<`, `>` e `"` será apresentado como texto escapado. Execução de teste específico de escape: **[nao verificado]**. [nao verificado]

## 5. Outras telas, exports e APIs

Localizei uma única rota para o seletor geral da auditoria, utilizada também pelos atalhos de relatórios, configuração e navegação. (`app/core/urls.py:32`, `app/templates/relatorios/index.html:237`, `app/templates/core/config/hub.html:16`, `app/templates/base.html:210`)

Existem outras projeções da trilha:

- API de histórico da mensageria combina eventos de estado da auditoria com followups e carimbos de perguntas. (`app/api/urls.py:57`, `app/api/views_mensageria.py:2208-2215`, `app/chamados/services/historico.py:80-117`)
- Fotografia E4B inclui os registros da auditoria dos objetos fotografados. (`app/chamados/services/foto_e4b.py:258-262,321-334`)
- Censo das portas conta verbos exclusivos associados ao uso humano. (`app/core/portas_da_tela.py:176-184`)

Não localizei outro catálogo geral concorrente de ações da auditoria. A existência de consumidores externos à cópia é **[nao verificado]**.

## 6. RED e mutantes

O placar fornecido é coerente com os mecanismos de falha dos testes. [nao verificado]

| Execução | Falhas em x_4 | Motivo previsto pelo código |
|---|---|---|
| Controle | 0 | Os cinco contratos passam. `x_4_placar.txt:1` |
| RED | T1, T3, T4 | A lista fixa omite verbos livres e o verbo ausente pedido no GET. `app/core/tests/test_auditoria_seletor_de_acao.py:34,47,56` |
| M1 | T1, T3, T4 | Restaura diretamente o comportamento da base. Mesmas asserções do RED. `app/core/tests/test_auditoria_seletor_de_acao.py:34,47,56` |
| M2 | T1, T3 | A ordenação implícita por `criado_em` interfere no `DISTINCT`. A fixture garante instantes diferentes, fazendo falhar a contagem unitária da opção. `app/core/models.py:312`, `app/core/tests/test_auditoria_seletor_de_acao.py:19-25,34-35,47-48` |
| M3 | T4 | Retira a inclusão do verbo solicitado quando ausente da trilha. `app/core/tests/test_auditoria_seletor_de_acao.py:55-57` |
| M4 | T2, T3 | Troca `Criacao` por `criar`. T3 também exige o par com o rótulo original. `app/core/tests/test_auditoria_seletor_de_acao.py:41-43,52` |
| M5 | T5 | Retira a guarda de permissão e viola o redirecionamento esperado. `app/core/views.py:684-685`, `app/core/tests/test_auditoria_seletor_de_acao.py:61-64` |

O placar identifica exatamente os testes esperados para cada mutação (`x_4_placar.txt:2-7`). Os tracebacks e a asserção efetivamente atingida em cada execução são **[nao verificado]**. [nao verificado]

### Classes de reprovação

| Classe | Resultado |
|---|---|
| Segundo juiz | A permissão continua delegada a `tem_acao`. `app/core/views.py:684`, `app/colaboradores/mixins.py:322-331` |
| Segundo escritor fora da porta | As alterações da view são de leitura. Os eventos da fixture passam por `evento`. `app/core/views.py:728-734`, `app/core/tests/test_auditoria_seletor_de_acao.py:19-26` |
| Relógio fora da borda | A nova implementação dispensa leitura do relógio. A fixture usa o instante já gravado para garantir diferença temporal. `app/core/views.py:728-734`, `app/core/tests/test_auditoria_seletor_de_acao.py:23-25` |
| Derivação paralela | Os verbos vêm da trilha e os rótulos de `ACOES`. `app/core/views.py:729,733-734` |
| Selo sem mordida | RED e cinco mutantes mortos segundo o placar fornecido. `x_4_placar.txt:2-7` |
| Campo com dois significados | A ambiguidade introduzida pelo valor vazio está na FILA 1. `app/core/views.py:695,734`, `app/templates/core/log_auditoria.html:24-26` |

## Veredito

A volta fornecida registra **20.999 testes, zero vermelhos e ruff 0**, no hash solicitado. (`x_5_volta.txt:1`) [nao verificado]

A implementação atende D1–D4. Permanecem dois itens de fila, sem bloqueio demonstrado pelos critérios da obra. Os filtros, a guarda e o limite de 500 permanecem presentes no código. (`app/core/views.py:684-734`)

A certificação do hash diretamente pelo Git é **[nao verificado]**, pois a cópia disponibilizada não contém o repositório Git. A comparação com a main foi feita pelo diff fornecido em `x_7_delta.patch`.

## 20/12 06:50 · sessao 7e9f3523cc1f · O50-CELULA-APOS-DESLIGAMENTO · construtor · origem=Code

RESUMO: verde 0 | proximo: Code executar RED-CERTO, mutantes e suite, seguido do opus verificador | onde: app/ponto/portas/celula.py:876

**Volta 15 construída na base `94227648c5f7b409a490a83fcc2f6f8ba7b03920`.** O `py_compile` dos quatro arquivos retornou rc 0. O `git diff --check` passou. Três arquivos foram modificados. A execução dos testes e a certificação dos REDs e mutantes estão [nao verificado].

## 1. Entrega por decisão

| Decisão | Resultado |
|---|---|
| D1 | `entrega=False` em `editar_dia`, `_trocar_plantao` e `permutar_plantoes`. A aquisição dos donos e sua releitura permanecem em `app/ponto/portas/celula.py:179-198,876,1049,1338`. |
| D2 | Restaurado o caminho do cartório em ordem inversa. Acrescentado teste da lavra adiada até o commit real. `app/ponto/services/cartorio.py:2430-2456`, `app/ponto/tests/test_o50_celula_apos_desligamento.py:1421`. |
| D3 | Três testes novos de desligamento concorrente, com executor real, PIDs distintos e observação da releitura sob C. `app/ponto/tests/test_o50_celula_apos_desligamento.py:984-1126`. |
| D4 | Conferida a leitura decisória posterior a `montar_dna`. Acrescentado RED para retirada da célula durante a montagem do DNA. `app/ponto/portas/celula.py:897-925`, `app/ponto/tests/test_o50_celula_apos_desligamento.py:1454`. |
| D5 | Selos de ordem transferidos para `OrdemDasTravas`, com `TransactionTestCase`, término real da transação da fixture e prova de ausência de E. `app/ponto/tests/test_o10d_permuta_reciproca.py:674-850`. |
| D6 | A c14 já atende integralmente à decisão. O filtro distingue os dois sentinelas pelo tipo, exige um callback de trabalho e conserva o teto de quatro consultas. `app/chamados/tests/test_jv1_volta2_lugar_e_ciclo.py:326-341`. |
| D7 | Conservadas as guardas dos escritores automáticos, inclusive as condições para aquisição de E e C. `app/ponto/portas/celula.py:150-198,402-441,1631,1685-1699`. |

## 2. Cartório e leitura decisória

Quando a edição ocorre dentro de um atomic exterior, C permanece registrada. A retirada de E permite que `ordem_inversa` seja verdadeira. Uma ata reescrita ainda sem carimbo tem sua lavra adiada pelo cartório para depois do commit. O novo teste exige a ata anterior durante a transação e a lavra concluída depois dela. `app/ponto/services/cartorio.py:2430-2456`, `app/ponto/tests/test_o50_celula_apos_desligamento.py:1421-1452`.

A equivalência com a main em execução está [nao verificado].

Entre a leitura decisória da célula e seu `create`, D4 conserva somente as guardas de nascimento, oferta vigente, igualdade e captura do estado anterior. Essas duas últimas operações são funções de leitura dos atributos já carregados. A inspeção estática não identificou reabertura da janela. `app/ponto/portas/celula.py:814-827,909-925`.

## 3. REDs novos

Todos os motivos de RED abaixo são expectativas fundamentadas no código. Sua execução está [nao verificado].

| Teste em `app/ponto/tests/test_o50_celula_apos_desligamento.py` | Antes | Depois e mordida esperada |
|---|---|---|
| `test_RED_edicao_rele_dono_apos_desligamento_concorrente` (1016) | Ausência desse cenário concorrente. | Instância antiga ativa, desligamento efetivado antes de C, edição barrada e ausência de célula e trilha. |
| `test_RED_troca_rele_dono_apos_desligamento_concorrente_e_desfaz_primeiro_lado` (1033) | Ausência desse cenário concorrente. | Primeira edição efetivamente gravada dentro do ato, segunda barrada e restauração integral da primeira pelo rollback. |
| `test_RED_permuta_rele_dono_apos_desligamento_concorrente_sem_escrever_os_pares` (1073) | Ausência desse cenário concorrente. | Controle inicial comprova a admissibilidade da permuta com célula ausente. Após o desligamento, exige a recusa pela regra 3, preservação das células e ausência das três trilhas. |
| `test_RED_edicao_aninhada_adia_lavra_que_exige_entrega` (1421) | Na c14, a edição adquiria E. | Exige C registrada, E ausente, ata anterior no atomic e lavra concluída após o commit. | [nao verificado]
| `test_RED_edicao_rele_existencia_pos_demissao_depois_de_montar_dna` (1454) | Ausência de teste específico para desaparecimento da célula durante o DNA. | Retira a célula no gancho da montagem real do DNA e exige recusa, ausência da célula e ausência de trilha. | [nao verificado]

Os três testes concorrentes reutilizam `_desligamento_primeiro`, que intercala o escritor com `executar_desligamento`. A observação adicional exige PIDs diferentes, registro de C, releitura efetiva dos donos e estado desligado gravado. `app/ponto/tests/test_o50_celula_apos_desligamento.py:894-936,984-1014`.

Na permuta, a barreira de desligado precede a primeira troca. O rollback efetivo quando a segunda troca recusa continua coberto pelo selo anterior. `app/ponto/portas/celula.py:1204-1215,1409-1416`, `app/ponto/tests/test_o10d_permuta_reciproca.py:591`.

## 4. Testes alterados da O10-D [nao verificado]

Os três métodos passam de `AtomicidadeETravas` para `OrdemDasTravas`. A fixture compartilhada foi extraída para `CadastroDaPermuta`, conservando `PermutaBase` para as demais classes. `app/ponto/tests/test_o10d_permuta_reciproca.py:41,138,674`.

| Teste | Antes | Depois e conservação da mordida | [nao verificado]
|---|---|---|
| `test_RED_ordem_na_permuta_com_quatro_celulas_e_com_uma_ausente` | Limpeza manual dos sentinelas. Exigia E, C, carta e célula. | Transação independente da fixture. Exige C, carta e célula, ausência de E, ordenação dos PKs, aquisição anterior às guardas e à escrita e conservação da estampa nas duas trocas. Ambos os subcasos permanecem. `app/ponto/tests/test_o10d_permuta_reciproca.py:726-786`. |
| `test_RED_ordem_na_repeticao_antes_de_igual` | Simulava término da transação removendo sentinelas. | Primeiro ato comitado, repetição em nova transação e nova reentrada no mesmo atomic. Exige `igual`, consultas de ausências, conferência da trilha e estampa conservada. `app/ponto/tests/test_o10d_permuta_reciproca.py:788-833`. |
| `test_RED_ordem_na_troca_isolada_com_papeis_invertidos_em_relacao_aos_pks` | Exigia E antes de C. | Exige C antes das cartas e células, ausência de E e ordenação dos PKs com papéis invertidos. `app/ponto/tests/test_o10d_permuta_reciproca.py:835-852`. |

A ausência de E é conferida tanto pelo registro transacional quanto pelo SQL capturado, inclusive após a primeira escrita. `app/ponto/tests/test_o10d_permuta_reciproca.py:702-714`.

A primeira permuta do teste de repetição usa mock somente no rabo posterior ao commit. O contrato desse rabo possui selo próprio em `app/ponto/tests/test_o10d_permuta_reciproca.py:856`.

## 5. Mutantes para o rito RED-CERTO

| Regra | Texto construído → texto mutante | Teste que deve matar | [nao verificado]
|---|---|---|
| D1 — edição | `entrega=False` → `entrega=True` em `celula.py:876` | `test_RED_edicao_aninhada_adia_lavra_que_exige_entrega`, O50:1421. |
| D1 — troca | `entrega=False` → `entrega=True` em `celula.py:1049` | `test_RED_ordem_na_troca_isolada_com_papeis_invertidos_em_relacao_aos_pks`, O10-D:835. |
| D1 — permuta | `entrega=False` → `entrega=True` em `celula.py:1338` | `test_RED_ordem_na_permuta_com_quatro_celulas_e_com_uma_ausente`, O10-D:726. |
| D3 — releitura | Substituir `donos = donos_relidos_sob_a_trava(ids, 'escrita da célula')` por carregamento dos donos anterior à aquisição de C, suprimindo a releitura posterior. `celula.py:179-198`. | Os três REDs concorrentes exigem a releitura verdadeira sob C. O50:984-1126. |
| D3 — veto | `pode_nascer = _pode_nascer_celula(..., edicao=True)` → `pode_nascer = True`. `celula.py:897`. | RED da edição concorrente e selo dos três escritores. O50:1016,1505. |
| D3 — rollback da troca | `raise _TrocaRecusada(None)` → `return 'recusada'` após a segunda edição barrada. `celula.py:1086`. | RED da troca exige restauração da primeira edição. O50:1033. |
| D3 — releitura da permuta | Suprimir `colab_a, colab_b = Colaborador.objects.get(...)` em `celula.py:1360`. | RED da permuta exige a recusa específica de desligado na barreira 3. O50:1073. |
| D4 — leitura decisória | Mover `cel = celulas.select_for_update().first()` para antes de `dna = montar_dna(...)`. `celula.py:909-910`. | RED do desaparecimento durante o DNA e `test_K10c_mudanca_dentro_da_porta_antes_da_trava`, O50:1454 e `app/ponto/tests/test_kaua_feriado_pela_tela.py:475`. |

Na troca e na permuta existem releituras adicionais pela composição dos atos. Por isso, os testes concorrentes observam também a chamada efetiva à releitura comum sob C, exigindo todos os donos do ato. `app/ponto/portas/celula.py:1058,1084,1360`, `app/ponto/tests/test_o50_celula_apos_desligamento.py:984-1014`.

**Morte efetiva dos mutantes e motivo observado de cada RED** [nao verificado].

## 6. Módulos a rodar pelo Code

- `ponto.tests.test_o50_celula_apos_desligamento`
- `ponto.tests.test_o10d_permuta_reciproca`
- `ponto.tests.test_o10b_editar_dia_troca`
- `ponto.tests.test_carta_permuta`
- `ponto.tests.test_kaua_feriado_pela_tela`
- `chamados.tests.test_jv1_volta2_lugar_e_ciclo`
- `ponto.tests.test_contract_competencia_lavrada`
- `ponto.tests.test_r6_dinheiro_acompanha_cadastro`
- `ponto.tests.test_atela_pergunta_sem_par`

Execução desses módulos, custo efetivo do E2, concorrência real em PostgreSQL e suite inteira [nao verificado]. [nao verificado]

## 7. Lei-AKITA e fecho

LEI-AKITA: origem=app/ponto/portas/celula.py:150-198, testemunha=esta_desligado, RED=app/ponto/tests/test_o50_celula_apos_desligamento.py:1016, quem-mais-le=censo informado no brief, juizes novos=0, padrao=Single Source of Truth.

A sintaxe dos quatro arquivos foi conferida com cache temporário removido ao final. O diff de produção contém exclusivamente as três substituições de `entrega=True` por `entrega=False`. `app/ponto/portas/celula.py:876,1049,1338`.

A certificação funcional, o impacto em produção e a homologação da volta permanecem [nao verificado], a cargo do Code e do opus verificador.

## 20/12 06:46 · sessao bb35d9b06a6f · INTERVALO-PRE-ASSINALADO-CONTRATO · leitura · origem=Code

RESUMO: redesenhar | proximo: medir os sete bloqueios na sombra e fechar o contrato de consumo da decisao do juiz | onde: app/docs/CORTES.md:717,767

## 1. Decisão do LAÇO

**DECIDIDO PELA LEI-AKITA 1, 2 e 4 e pelo corte INTERVALO-REFATORA-NO-JUIZ-1812-1615: redesenhar o consumo da decisão existente | contestável.** A decisão técnica está fundamentada. A condição quantitativa exigida pelo LAÇO permanece [nao verificado]. `CLAUDE.md:10–19,212–218`, `app/docs/CORTES.md:717,767`.

O LAÇO disparou corretamente. A f19 registrou cinco bloqueios e a f20d registrou sete, mantendo `app/ponto/calculador/regras.py` como primeiro arquivo do `onde:`. Fonte: `x_2_verif_f19.md:1`, `x_1_verif_f20d.md:1`, `CLAUDE.md:212–218`.

A f20d fechou casos específicos da f19, mas deixou caminhos que continuam tomando decisões financeiras próprias ou aplicando parcialmente as fronteiras do cartório. `app/ponto/calculador/regras.py:846,891,911`, `app/ponto/services/cartorio.py:1435,1714`, `app/ponto/motor_calculo_v2.py:3891`.

**Limite da comparação com a main:** a cópia não contém os metadados Git necessários para consultar integralmente `f147537622be`. O delta x_3 compara voltas da obra. As atribuições à main abaixo distinguem o comportamento histórico documentado daquilo que permanece [nao verificado].

## 2. Julgamento dos sete bloqueios

### B1 — Intra da folga trabalhada

**CONFIRMA.**

- **Produtor:** fechamento mensal, comercial 6x1, jornada cadastrada 07–15, sem intervalo declarado, célula de folga em feriado, batidas E17:00/S18:30/E22:00/S05:00 D+1. A montagem PR3 já contém essa geometria. O teste substitui a assinatura do esmeril para estabelecer a escala certa. `app/ponto/tests/test_feriado_sem_limite_do_suprimido.py:215–270,310–314`.
- **Conta:** períodos de 90 e 420 minutos, vão de 210 minutos, T510, intra do motor 60. O ramo financeiro da folga recalcula a intra usando a pausa agregada e afirma zero. Retorna antes do consumo da valoração por período. `app/ponto/calculador/regras.py:802–853,891`.
- **Main:** o cálculo agregado já existia na f19 e sobreviveu à f20d. Sua presença exata em `f147537622be` [nao verificado].
- **PRINCÍPIO:** bloqueia por divergência financeira lavrável. O motor publica intra60 e a versão oráculo de `DiaPago` pode receber zero. A exportação continua consumindo a versão motor. Dinheiro efetivamente pago incorretamente [nao verificado]. `app/ponto/services/dia_pago.py:240,354–362`, `app/ponto/services/fechamento.py:1510–1543`.

### B2 — HE multipar do 12x36

**CONFIRMA.**

- **Produtor:** 12x36 07–19, intervalo por duração60, flag falsa, janela de HE desligada, célula de trabalho. Variante do RED com E07:30/S17:30/E18:40/S21:10. `app/ponto/tests/test_intervalo_regressoes_f17.py:29–53`, `app/ponto/tests/test_intervalo_regressoes_f20.py:127–134`.
- **Conta:** T600 + 150 = 750, déficit60, referência financeira720. O motor julga a HE de cada período e afirma zero. O oráculo e a releitura aplicam 750 − 720 = 30 ao agregado diário. `app/ponto/motor_calculo_v2.py:2195–2210`, `app/ponto/calculador/regras.py:903–916`, `app/ponto/calculador/periodo.py:880–889`.
- **Main:** a HE por período é o comportamento histórico que o recorte da obra manda preservar. A divergência específica dos três leitores na main [nao verificado]. `app/docs/CORTES.md:713`, `app/docs/BACKLOG.md:2903`.
- **PRINCÍPIO:** bloqueia pela HE50 afirmada indevidamente na versão oráculo. A releitura apresenta a mesma divergência, mas seu escritor monetário de produção permanece [nao verificado]. `app/ponto/services/dia_pago.py:354–362`, `app/ponto/calculador/periodo.py:775,880–889`.

### B3 — Identidade escalar perdida pelos leitores do lastro

**CONFIRMA.**

- **Produtor:** cadastro 07–16, duração60, E07/S16, duas perguntas escalares. Posteriormente entram S12:40/E13:40, diante das respostas 12:00/13:00. As testemunhas existem e as perguntas continuam vivas pela divergência de 40 minutos. `app/ponto/tests/test_intervalo_regressoes_f17.py:218–243`, `app/ponto/tests/test_intervalo_regressoes_f20.py:274–298`.
- **Defeito:** `marcos_acesos` reconhece as identidades. `_marcos_cobrados` elimina as duas porque `hora=None`. O vigia registra `sem_marco` e a nota de um fechamento bem-sucedido pode sair sem os horários que fundamentaram a decisão. `app/ponto/services/lastro.py:76–81,184–225,347–359,445–467,525`.
- **Outro leitor:** o relatório diário da frota representa as faltas escalares como `S None` e `E None`. `app/relatorios/dia_da_frota.py:23–25,58–64`.
- **Main:** o filtro por horário nominal é histórico. A incompatibilidade com as identidades escalares nasce da obra, que introduziu `intervalo_duracao` com `hora=None`. `app/ponto/juiz_batida.py:267–278`, `app/ponto/services/lastro.py:76–81`.
- **PRINCÍPIO:** bloqueia por regressão de representação e perda silenciosa do fundamento da nota persistida. Dinheiro incorreto ou fechamento indevido de pergunta pelo contraexemplo apresentado [nao verificado]. `CLAUDE.md:162–167`, `app/ponto/services/lastro.py:463–467`.

### B4 — Versão 6 relavra competência entregue

**CONFIRMA.**

- **Produtor:** competência 11 entregue, cadastro fixo 07–16, E07/S12/E13/S16, ata nominal completa anteriormente julgada. A mesma abertura existe no ramo sem adesão. `app/ponto/services/cartorio.py:1498–1520,1664–1687`.
- **Defeito:** a versão 6 entra na impressão. A proteção da entrega está condicionada à presença de uma identidade especial anterior, de ponta sem par ou de identidade escalar nova. A ata nominal atravessa essas guardas e alcança `carimbar`. `app/ponto/services/cartorio.py:162–165,535,1435–1439,1681,1727,2275`.
- **Main:** a relavratura de competências entregues pelo mecanismo de versão é anterior à obra e foi prevista pela O219 e pela L-113. O alcance específico do bump 6 nasce desta obra. `app/docs/BACKLOG.md:1374`, `app/docs/LEIS.md:160`, `app/ponto/services/cartorio.py:165`.
- **PRINCÍPIO:** bloqueia por movimento de ata de competência entregue, contrariando o PRONTO específico da INTERVALO. A passagem chega ao escritor de impressão, `julgada_em` e insumos. Movimento do TXT ou de dinheiro já exportado [nao verificado]. `app/docs/CORTES.md:767`, `app/ponto/portas/celula.py:1827`.

### B5 — Publicação escalar anterior ao horizonte

**CONFIRMA.**

- **Produtor:** dia 14/10, competência 10, cadastro 07–16, duração60, E07 seguida de inclusão posterior da S16. O fato novo modifica a impressão. `app/ponto/services/cartorio.py:390–436,1664–1687`.
- **Conta:** presença540, desconto60, previsto480, duas identidades escalares novas. O dia responde pela versão 4 e pode receber publicação da regra escalar. `app/escala/utils.py:2495`, `app/ponto/juiz_batida.py:835–845`, `app/ponto/services/cartorio.py:1714–1736`.
- **Main:** a publicação escalar pertence à obra. A f19 já utilizava o horizonte de emissão. A declaração posterior da versão 6 tornou explícita a incompatibilidade temporal. `x_3_delta_f20.patch`, `app/ponto/services/cartorio.py:162–165,1714`.
- **PRINCÍPIO:** bloqueia por regressão temporal da ata e das perguntas. A L-124 permite rejulgar por fato novo usando a regra aplicável à competência. `app/docs/LEIS.md:147`, `app/ponto/services/cartorio.py:291–310`. Dano financeiro ou irreversibilidade efetiva [nao verificado].

### B6 — HE comercial com previsto zero

**CONFIRMA.**

- **Produtor:** comercial 07–12, intervalo por duração300, dia de trabalho, janela desligada, E07/S13. A porta cadastral admite a igualdade entre duração e jornada. `app/escala/models.py:109,594–610,625–649`, `app/escala/services/cadastro_tipo.py:240–249`.
- **Conta:** P = 300 − 300 = 0, presença360, desconto300, trabalhado60, déficit0. O motor mensal usa a referência comercial zero e afirma HE60. Oráculo e releitura afirmam HE0. `app/ponto/juiz_batida.py:262–264,342–367,920–945`, `app/ponto/motor_calculo_v2.py:3881–3905`, `app/ponto/calculador/regras.py:906`, `app/ponto/calculador/periodo.py:884`.
- **Main:** a dedução escalar capaz de produzir esse previsto zero nasce da obra. O comportamento financeiro exato da main para essas mesmas batidas [nao verificado]. `x_5_previsto_c12.md`, `app/escala/utils.py:2495`.
- **PRINCÍPIO:** bloqueia por atingir diretamente a HE do motor e o mensal que alimenta a folha. É o bloqueio financeiro mais direto entre os sete. `app/ponto/services/fechamento.py:1422–1430`. Pagamento efetivo [nao verificado].

### B7 — Valoração anterior ao bloqueio L-097 reaparece

**CONFIRMA.**

- **Produtor:** mesmo cadastro do B6, em feriado, célula de trabalho, janela ativa, sem recorte de saída e sem autorização. O ramo de feriado fora da folga admite o bloqueio total. `app/ponto/motor_calculo_v2.py:1650–1693`.
- **Conta:** a decisão inicial contém T60 e desconto300. O motor zera as rubricas e colapsa o segmento. A alimentação do oráculo conserva a decisão anterior e volta a valorá-la sobre zero minutos de presença. Resultado T−300. `app/ponto/motor_calculo_v2.py:1693–1712`, `app/ponto/calculador/alimentacao.py:106–108,168–175,581–589,635–646`, `app/ponto/calculador/periodo.py:354–358`.
- **Main:** o bloqueio e o colapso são históricos. A incompatibilidade com a decisão escalar transportada nasce da obra. `app/ponto/motor_calculo_v2.py:1693–1712`, `app/ponto/calculador/alimentacao.py:635–646`.
- **PRINCÍPIO:** bloqueia por corrupção potencial da rubrica trabalhada na versão oráculo. O modelo admite o número negativo e a porta pode inseri-lo se as demais rubricas passarem pela guarda de procedência. Persistência efetiva [nao verificado]. `app/ponto/models.py:331,386–391`, `app/ponto/services/dia_pago.py:343–391`.

## 3. Causas comuns

Identifico **quatro mecanismos causais, dos quais dois são compartilhados**.

| Causa | Bloqueios | Evidência |
|---|---|---|
| Contrato financeiro consumido parcialmente, com derivações próprias nos leitores | 1, 2 e 6 | `app/ponto/calculador/regras.py:846,911`, `app/ponto/motor_calculo_v2.py:3891` |
| Fronteiras temporais aplicadas parcialmente | 4 e 5 | `app/ponto/services/cartorio.py:1435,1714` |
| Leitor que elimina a identidade escalar | 3 | `app/ponto/services/lastro.py:76–81` |
| Valoração anterior ao bloqueio utilizada como contribuição pagável | 7 | `app/ponto/calculador/alimentacao.py:639` |

**A derivação paralela sobrevivente é a primeira.** O exemplo mais explícito está em `do_dia`, que possui uma conta de déficit no ramo de folga e outra no caminho normal. A HE agregada do 12x36 constitui a segunda manifestação. `app/ponto/calculador/regras.py:846,891,911`.

Isso contraria diretamente o corte que encerrou a cura de sítio em sítio e concentrou a decisão da pausa em `periodos_do_dia`. `app/docs/CORTES.md:767`, `CLAUDE.md:10–19`.

## 4. Quanto afeta

### Números disponíveis

| Medida informada | Resultado | Relação com os sete bloqueios |
|---|---:|---|
| Pausa entre pares no 12x36, competências 10/11/12 | 14/19/11 dias, 4/7/6 colaboradores | Universo de outra obra B2, insuficiente para medir a divergência de HE deste laudo. `x_4_backlog.txt:1`, `app/docs/BACKLOG.md:2141` |
| Medida original da INTERVALO | 207 dias/74 colaboradores e 93 dias/43 colaboradores | Classes da medida anterior, sem correspondência demonstrada com os atuais B1–B7. `app/docs/BACKLOG.md:2903` |
| Mudança de previsto | 0/0/160 fechamentos modificados nas competências 10/11/12 | Mede a dedução cadastral da pausa. `x_5_previsto_c12.md`, seção 3 |
| Magnitude da mudança de previsto em dezembro | −9.905 minutos | Agregado informado, ainda sem decomposição individual. `x_5_previsto_c12.md`, seção 7 |
| Lacunas de previsto | 9/9/7 | Lacunas de 25 fechamentos, distintas dos sete bloqueios. `x_5_previsto_c12.md`, seção 3 |
| R1 e R2 na decisão f8 | 365 dias R1, 27 pendentes, 2.853 dias R2 | Universos das respostas autorizadas. `x_7_laco_f8.md`, seção 4 |

Incidência individual dos sete bloqueios nas competências 10, 11 e 12 **[nao verificado]**. Os dados anexados não fornecem as respectivas contagens.

### Predicados de medição

| B | Predicado discriminante | Minutos do contraexemplo |
|---|---|---:|
| 1 | Folga multipar, déficit valorado por período, divergência da intra afirmada no ramo de folga | 60 |
| 2 | 12x36 efetivo, múltiplos períodos fechados, mesma base, referência e intra, divergência de HE pelo agregado | 30 |
| 3 | Identidade escalar perdida no vigia, na nota ou no relatório | Minutos monetários inaplicáveis |
| 4 | Ata nominal previamente lavrada e entregue que atravessa a guarda com impressão da versão 6 diferente | Minutos monetários inaplicáveis |
| 5 | Versão inferior a 6, relavratura candidata que publica identidade escalar nova ou modificada | Minutos monetários inaplicáveis |
| 6 | Comercial efetivo, dia de trabalho com P0, sem dobra, HE positiva no motor e zero no oráculo | 60 |
| 7 | Par bloqueado, único período valorado, geometria colapsada, desconto positivo, T0 no motor e T negativo no oráculo | 300 |

Referências dos predicados: `app/ponto/calculador/regras.py:802–916`, `app/ponto/motor_calculo_v2.py:1657–1712,2195,3891`, `app/ponto/services/lastro.py:76–81,347–359`, `app/ponto/services/cartorio.py:1681,1714,1727`.

### Sonda única para a sombra

A sonda abaixo utiliza a leitura devida do fechamento e a própria função de lavratura de `DiaPago`, interceptando em memória suas duas operações finais de persistência. Para o cartório, utiliza `julgar_colab(apply_=False)` com a seleção ordinária do cron. `app/ponto/services/fechamento.py:648–673,746,1389,1510–1543`, `app/ponto/services/dia_pago.py:354–395`, `app/ponto/management/commands/processar_cartorio.py:52–70`.

Nos B3, B4 e B5, `minutos` significa **previsto cadastral dos dias atingidos**, contado uma vez por dia. Nos demais, significa magnitude da divergência financeira em minutos. Uma competência entregue é identificada pelo juiz existente. `app/escala/utils.py:2417`, `app/chamados/services/vigia_fio.py:839–858`.

A comparação do cartório sem a versão 6 isola o efeito do bump. As perguntas candidatas e a lavratura simulada são medidas de alcance. A execução, a persistência efetiva e a comparação integral com o TXT entregue permanecem [nao verificado].

Executar no Django shell da sombra, em PostgreSQL, com a cópia indicada no pedido. A sonda utiliza os pontos de observação específicos desta árvore. Execução [nao verificado].

```python
import copy
import io
import json
import logging
import sys

from collections import Counter, defaultdict
from contextlib import redirect_stdout, redirect_stderr
from datetime import date
from types import SimpleNamespace
from unittest.mock import patch

from django.db import connection, transaction
from django.utils import timezone

from chamados.catalogo.furo_modulos import FURO_MODULES
from chamados.juizes import dia_do_fato
from chamados.models import ChamadoColaborador, FollowupChamado
from chamados.services.painel import qs_na_fila
from chamados.services.vigia_fio import competencia_do_dia_entregue
from colaboradores.models import Colaborador
from escala.models import CelulaDia
from escala.utils import minutos_previstos_do_dia
from ponto import motor_calculo_v2 as motor
from ponto.calculador import alimentacao, regras
from ponto.janelas import janela_atual
from ponto.management.commands.detectar_ausencias import Command
from ponto.models import DiaPago
from ponto.services import cartorio, dia_pago, fechamento, lastro
from relatorios.dia_da_frota import _faltando


ANO = 2026
MESES = (10, 11, 12)
agora = timezone.localtime(timezone.now())
hoje = timezone.localdate(agora)
EPS = 1e-6

achados = defaultdict(dict)
lacunas = Counter()
familias = {}
entregas = {}
universo = {}
observados = set()


def competencia(c, d):
    fim = janela_atual(d, c.empresa)[1]
    return fim.month if fim.year == ANO else None


def diferente(a, b):
    return abs(a - b) > EPS


def registrar(b, c, d, minutos, *marcadores):
    mes = competencia(c, d)
    if mes not in MESES:
        return

    chave = (mes, c.pk, d)
    item = achados[b].setdefault(chave, {
        "minutos": minutos,
        "entregue": bool(competencia_do_dia_entregue(
            d, c.empresa, memo=entregas)),
        "marcadores": set(),
    })
    item["marcadores"].update(marcadores)


def registrar_ata(b, c, d, cel, *marcadores):
    previsto = minutos_previstos_do_dia(
        c, d, celulas={(c.pk, d): cel} if cel else {})
    registrar(b, c, d, previsto, *marcadores)


# Observa a classe efetiva que apurou cada período.
apurar_real = fechamento.apurar_por_fatia


def observar_fatia(c, ini, fim, batidas, escalas, celulas,
                   montar_motor, **kwargs):
    def montar(*args):
        m = montar_motor(*args)
        calcular_real = m.calcular_mes

        def calcular(*a, **kw):
            r = calcular_real(*a, **kw)
            for p in r.periodos + r.periodos_ft:
                familias[id(p)] = type(m)
            return r

        m.calcular_mes = calcular
        return m

    return apurar_real(
        c, ini, fim, batidas, escalas, celulas, montar, **kwargs)


def familia(ps, classe, excluir=None):
    return bool(ps) and all(
        id(p) in familias
        and issubclass(familias[id(p)], classe)
        and (excluir is None
             or not issubclass(familias[id(p)], excluir))
        for p in ps
    )


# Projeta as linhas pela porta real, sem DELETE nem INSERT.
def projetar(c, mes, versao, argumentos, rubricas=None):
    novas = []
    with patch.object(
        DiaPago.objects, "filter",
        new=lambda *a, **kw: SimpleNamespace(delete=lambda: None)
    ), patch.object(
        DiaPago.objects, "bulk_create",
        new=lambda linhas, **kw: novas.extend(linhas)
    ):
        dia_pago.lavrar(
            c, mes, ANO, versao=versao,
            rubricas=rubricas, **argumentos)
    return {linha.data: linha for linha in novas if linha.data}


def deficit(p):
    decisao = p.decisao_intervalo or {}
    return (decisao.get("valoracao") or decisao).get("deficit")


def he_motor(linha):
    return 60 * (linha.horas_extras_50 + linha.horas_extras_100)


def he_oraculo(r):
    if not {"horas_extras_50", "horas_extras_100"} <= r.valores.keys():
        return None
    return 60 * (r.valores["horas_extras_50"]
                 + r.valores["horas_extras_100"])


def medir_financeiro(l, f):
    c, r, mes = l["colab"], l["resultado"], l["mes"]
    ini, fim = l["_data_ini"], l["_data_fim"]
    observados.add((mes, c.pk))

    ins = alimentacao.insumos_do_calculador(
        c, r, ini, fim, celulas=l["_cels_lote"])

    entradas = {}
    do_dia_real = regras.do_dia

    def observar_dia(**kw):
        entradas[kw["dia"]] = kw.copy()
        return do_dia_real(**kw)

    with patch.object(regras, "do_dia", new=observar_dia):
        rubricas = alimentacao.rubricas_por_dia(
            c, r, ini, fim, insumos=ins,
            celulas=l["_cels_lote"],
            certa_cache=l["_certa_cache"],
            tipo_escala=l["tipo_escala"],
            escala_colaborador=l["esc"],
            feriados=l["feriados"],
            particao_ft=(l["_particao_ft"]
                         if l["feriado_classificado"] else None),
            feriado_classificado=l["feriado_classificado"],
            batidas_locais=[
                timezone.localtime(b.timestamp) for b in l["batidas"]
            ],
            dias_com_ausencia_inteira=l["_dias_aus_inteira"])

    args = dict(
        periodos=r.periodos,
        ft_certa=l["_ft_certa"],
        ft_feriado=l["_ft_feriado"],
        ft_sem_escala=l["_ft_sem_escala"],
        orfaos_por_dia=l["_orfaos_por_dia"],
        faltas_por_dia=l["_faltas_por_dia"],
        atraso_por_dia=l["_atrasos_dia"],
        credito_por_dia=l["_creditos_dia"],
        reflexo_dsr=f.horas_reflexo_dsr,
        banco=f.saldo_banco_horas,
        abono_por_dia=l["_abono_dia"],
        previsto_por_dia=l["_prev_dia_m"],
        realizado_por_dia=l["_real_dia_m"],
        dia_da_jornada=r.dia_da_jornada,
        furos_do_motor=l["_furos_afirmaveis"],
    )

    M = projetar(c, mes, "motor", args)
    try:
        O = proje

[truncado em 20000 de 40853 caracteres]

## 20/12 06:40 · sessao d7e82843a35a · - · - · origem=Ronald (tmux)

**B1, B2, B6 e B7 confirmados por leitura.** A execução ORM e a incidência em produção permanecem [nao verificado].

| Bloqueio | Predicado discriminante | Delta do contraexemplo |
|---|---|---:|
| B1 | Folga trabalhada multipar, intra dos períodos valorados diferente da intra agregada pelo oráculo. `app/ponto/calculador/regras.py:802–853` | −60 min |
| B2 | Motor efetivo 12x36, períodos fechados múltiplos, referências, déficit e base financeira iguais entre leitores, HE diária diferente da soma das HE por período. `app/ponto/motor_calculo_v2.py:2195`, `app/ponto/calculador/regras.py:911`, `app/ponto/calculador/periodo.py:880` | +30 min |
| B6 | Comercial, dia de trabalho, previsto zero, sem dobra, motor afirma HE positiva e oráculo afirma zero. `app/ponto/motor_calculo_v2.py:3881–3905`, `app/ponto/calculador/regras.py:904–916` | +60 min no motor |
| B7 | Par bloqueado pela L-097, único período decidido, geometria efetiva colapsada, desconto determinado positivo, trabalhado do motor zero e trabalhado negativo no oráculo. `app/ponto/calculador/alimentacao.py:106–108,168–175,581–589,633–646`, `app/ponto/calculador/periodo.py:354–358` | −300 min |

B1, B2 e B7 atingem `DiaPago` versão oráculo. A exportação continua consumindo a versão motor e o mensal. B6 atinge diretamente o motor mensal. `app/ponto/services/fechamento.py:1422–1430,1510–1543`, `app/ponto/services/dia_pago.py:354–362`. Pagamentos efetivamente incorretos [nao verificado].

A comparação integral com a main está [nao verificado]. B6 e B7 possuem estados produzidos pela nova dedução escalar do previsto, demonstrada em `app/escala/utils.py:2495`, `app/ponto/juiz_batida.py:262–264,342–367`.

As portas e os predicados da sonda, incluindo a classificação do motor real por fatia e a observação dos argumentos de `do_dia`, foram enviados ao agente principal. Nenhum arquivo foi criado, alterado ou apagado.

## 20/12 06:39 · sessao 1e23bb482def · - · - · origem=Ronald (tmux)

B3, B4 e B5 confirmados por leitura.

- **B3:** `_marcos_cobrados` elimina identidades sem horário nominal. O vigia e a nota persistida continuam perdendo testemunhas escalares que `marcos_acesos` já reconhece. O relatório da frota perde o motivo das faltas. `app/ponto/services/lastro.py:76–81,184–225,347–359,445–467,525`; `app/relatorios/dia_da_frota.py:23–25,58–64`.
- **B4:** a versão 6 altera a impressão. A guarda de entrega permanece condicionada a identidades especiais, permitindo relavrar atas nominais entregues. A violação é do contrato específico da obra, considerando que L-113 permite relavraturas legítimas por fato novo. `app/ponto/services/cartorio.py:162–165,1425–1439,1512,1681,2275`; `app/docs/LEIS.md:147,160–161`; `app/docs/CORTES.md:767`.
- **B5:** o leitor escalar utiliza o horizonte de emissão de chamados, embora `versao_para` já determine a versão aplicável à competência. A publicação introduz identidades da versão 6 em atas da versão 4. `app/ponto/services/cartorio.py:291–310,331,373,1714–1736`. A correção retrospectiva por mudança de regra pertence ao BACKFILL-UNICO. `app/docs/BACKLOG.md:1101`.

A sonda pode observar `julgar_colab(apply_=False)` na seleção integral do cron, interceptando `_dia_novo_no_ato` para capturar as atas e impressões que ultrapassaram as guardas. `app/ponto/management/commands/processar_cartorio.py:52–70`; `app/ponto/services/cartorio.py:1519,1812,2306–2313`. Contagem em produção e comparação integral com a main [nao verificado].

Nenhum arquivo criado, editado ou apagado.

## 20/12 06:39 · sessao 1eb2b053bc27 · DIA-FILA-ABANDONO-COMPETENCIA · construtor · origem=Code

RESUMO: achado 1 | proximo: Code certificar suite e mutantes | onde: app/ponto/tests/test_abandono_nucleo.py:212

### Decisões executadas

- **D1.** Os dois `_colab` estão dentro de `ato_da_fixture()`. O ajudante aceita zero donos e remove somente os registros de colaborador adquiridos durante o preparo. `app/ponto/tests/test_abandono_nucleo.py:212`, `app/chamados/tests/_ato_da_fixture.py:16-27`.
- **D2.** Acrescentada `self.assertFalse(colaboradores_travados())` imediatamente antes do comando. `app/ponto/tests/test_abandono_nucleo.py:223`.
- **D3.** Preservadas as asserções de datas, ordem das empresas, precedência sobre colaboradores e número de ignorados. `app/ponto/tests/test_abandono_nucleo.py:226-232`.
- **D4.** O diff contém exclusivamente o arquivo de testes. O comando já toma as travas das empresas antes de `_garantir_ausencia`. `app/ponto/management/commands/marcar_abandono_provisorio.py:73-99`.
- **D5.** O outro teste de ordem cria um único colaborador e agenda o fechamento via `on_commit`. A leitura estática indica ausência do mesmo resíduo de cadastro. `app/ponto/tests/test_abandono_nucleo.py:130-158`, `app/ponto/services/fechamento.py:2291-2296`. Confirmação em execução [nao verificado].

### RED e mutantes propostos

**RED original.** O anexo `x_1` registra a falha na linha 227 da base. A retirada do `with ato_da_fixture()` deve provocar falha na nova asserção da linha 223. [nao verificado]

**Mutante do comando.** Em `app/ponto/management/commands/marcar_abandono_provisorio.py:73-74`, substituir:

```python
for empresa_id in sorted({colab.empresa_id for colab, _, _ in abandonos}):
    travar_entrega(empresa_id)
```

Por:

```python
empresas_pendentes = sorted({colab.empresa_id for colab, _, _ in abandonos})
```

Imediatamente após `_garantir_ausencia`, na linha 107, inserir:

```python
for empresa_id in empresas_pendentes:
    travar_entrega(empresa_id)
empresas_pendentes.clear()
```

A primeira ausência toma a trava da empresa aberta pela própria porta, invertendo a ordem esperada pelo teste. A asserção da linha 228 deve matar o mutante. A consulta da linha 230 também deve detectar a trava tardia da outra empresa. `app/ponto/services/ausencia.py:89-94`. [nao verificado]

### Prova

- `python3 -m py_compile` concluído com rc 0, usando cache temporário.
- `git diff --check` sem erros.
- Suite e execução dos mutantes [nao verificado], pendentes de certificação pelo Code e pelo opus verificador. [nao verificado]

## 20/12 06:39 · sessao 653ece7497f5 · - · - · origem=Ronald (tmux)

A sonda financeira pode observar a própria chamada de `recalcular_fechamento_mes` em modo `somente_leitura=True, calcular_devido=True`, capturando os insumos em `_forma_da_leitura` e invocando `rubricas_por_dia` com os argumentos da lavratura. As duas versões de `DiaPago` podem ser projetadas em memória pela função `lavrar`, interceptando exclusivamente suas operações finais de exclusão e criação. `app/ponto/services/fechamento.py:648–673,1383–1389,1462–1479,1510–1546`, `app/ponto/services/dia_pago.py:354–395`.

Para o cartório, `julgar_colab(apply_=False, forcar=False)` permite observar as atas candidatas depois das guardas. Deve receber todas as células passadas do colaborador, conforme a porta cron, e a competência deve ser determinada depois pelo corte da empresa. `app/ponto/management/commands/processar_cartorio.py:52–70`, `app/ponto/services/cartorio.py:1505–1520,1801–1812`, `app/ponto/janelas.py:69–74`.

Enviei ao agente principal as interfaces, os pontos de captura e os predicados financeiros discriminantes. A execução da sonda e as quantidades efetivamente afetadas permanecem [nao verificado].

## 20/12 06:36 · sessao 23d75780a04f · O50-CELULA-APOS-DESLIGAMENTO · construtor · origem=Code

RESUMO: verde | proximo: Code executar os REDs, mutantes e suíte inteira | onde: app/ponto/portas/celula.py:909

## Entrega

Volta 14 construída sobre a base solicitada. Corrigi dois pontos de produção e cinco arquivos de teste. [nao verificado]

**Sintaxe:** `python3 -m py_compile` retornou zero nos nove arquivos conferidos. `git diff --check` retornou zero. A execução da suíte e dos mutantes permanece [nao verificado]. [nao verificado]

## 1. Os dez vermelhos

| Nº | Teste | Classificação e correção | [nao verificado]
|---|---|---|
| 1 | `test_K10c_mudanca_dentro_da_porta_antes_da_trava` | **Produção.** A c13 lia a célula antes de `montar_dna`. Restabeleci a leitura decisiva sob trava depois do DNA. `app/ponto/portas/celula.py:909`. |
| 2 | `test_MORDE_a_assinatura_exige_o_motivo_e_a_trilha_o_guarda` | **Produção, contrato estrutural.** Restabeleci `if apesar_da_lavra:` com os mesmos ramos da c13. `app/ponto/portas/celula.py:386`. |
| 3 | `test_RED_ordem_na_permuta_com_quatro_celulas_e_com_uma_ausente`, célula presente | **Teste.** O registro das travas da fixture antecedia a captura SQL. A captura agora começa com o registro de um novo ato. `app/ponto/tests/test_o10d_permuta_reciproca.py:666`. |
| 4 | Mesmo teste, célula ausente | **Teste.** A mesma correção preserva a conferência da aquisição anterior ao nascimento. `app/ponto/tests/test_o10d_permuta_reciproca.py:693`. |
| 5 | `test_RED_ordem_na_repeticao_antes_de_igual` | **Teste.** Reproduz o fim do registro transacional da primeira permuta antes de capturar a segunda. `app/ponto/tests/test_o10d_permuta_reciproca.py:719`. |
| 6 | `test_RED_ordem_na_troca_isolada_com_papeis_invertidos_em_relacao_aos_pks` | **Teste.** Aplica o mesmo preparo antes da troca isolada, preservando a conferência por PK. `app/ponto/tests/test_o10d_permuta_reciproca.py:736`. |
| 7 | `test_custo_do_E2_sem_falta_aberta_e_medido` | **Teste.** Distingue as duas classes de sentinela dos callbacks de trabalho. Preserva o teto de quatro consultas. `app/chamados/tests/test_jv1_volta2_lugar_e_ciclo.py:336`. |
| 8 | `test_MORDE_a_data_representante_cai_DENTRO_da_competencia_dela` | **Teste.** Compara o PK do colaborador relido pela porta. `app/ponto/tests/test_r6_dinheiro_acompanha_cadastro.py:100`. |
| 9 | `test_RED_c11_B1_a_grade_entrega_uma_coluna_por_ocorrencia_ao_cartorio` | **Teste.** O dublê recebe `colaborador_id`, atributo consumido pela grade. `app/ponto/tests/test_atela_pergunta_sem_par.py:237`, `app/escala/utils.py:1443`. |
| 10 | `test_RED_modal_sem_select_de_colaborador_por_pergunta` | **Teste.** A fixture passa a gravar a projeção e o ato da resposta pela porta real, na mesma transação. `app/ponto/tests/test_o50_celula_apos_desligamento.py:1388`. |

## 2. Demonstração das causas

### D1 — edição do dia

Na main, `montar_dna` precedia o `select_for_update` da célula (`main:app/ponto/portas/celula.py:736`). Na c13, a leitura havia sido antecipada (`8c6a61b3c:app/ponto/portas/celula.py:891`).

O gancho do K10c modifica `trabalha` durante `montar_dna`. A leitura antecipada permitia que a oferta vencida fosse aceita (`app/ponto/tests/test_kaua_feriado_pela_tela.py:484`).

A correção consulta previamente a existência da célula quando o nascimento está proibido. Depois do DNA, lê a célula sob trava e aplica a guarda de nascimento, `so_se_folga`, igualdade e estado anterior (`app/ponto/portas/celula.py:897-921`).

### D2 — lavra

A expressão condicional da c13 preservava o comportamento, mas retirava a forma explícita exigida pelo selo (`8c6a61b3c:app/ponto/portas/celula.py:386`, `app/ponto/tests/test_contract_competencia_lavrada.py:130`).

A guarda voltou à forma explícita. A consulta específica das competências lavradas para nascimento pós-desligamento continua aplicada (`app/ponto/portas/celula.py:386-397`).

### D3 — ordem das travas

A diferença concreta entre main e c13 é a aquisição do colaborador:

- A main chamava `PerguntaDisputa.trava_na_ordem(_donos)` diretamente em cada ato (`main:app/ponto/portas/celula.py:872` e `:1160`).
- A c13 consulta `colaboradores_travados()` e adquire somente os donos faltantes, precedidos pela entrega quando inicia a aquisição (`app/ponto/portas/celula.py:186-193`).
- A montagem da fixture já chama o regenerador, que passou a travar também quando há célula a nascer (`app/ponto/tests/test_o10b_editar_dia_troca.py:93`, `app/ponto/portas/celula.py:417`).

O `TestCase` conserva o registro transacional das travas da fixture. Isso explica a ausência do SQL do colaborador nas capturas informadas pelo anexo. O mecanismo de registro está em `app/chamados/services/trava_do_colaborador.py:32-84`.

Os testes agora reproduzem o término desse registro, pelo mesmo princípio do auxiliar existente em `app/chamados/tests/test_f5_v3_guarda_sob_trava.py:28`. A nova expectativa exige **entrega → colaborador → carta → célula**, com as ordenações originais por PK e data (`app/ponto/tests/test_o10d_permuta_reciproca.py:623-649`).

A simulação atua sobre os registros transacionais do `TestCase`. A liberação física das travas pelo PostgreSQL permanece [nao verificado].

### D3 — custo do E2

Na main, o regenerador adquiria as travas quando havia cobrança viva (`main:app/ponto/portas/celula.py:269`). A c13 acrescentou a condição de nascimento (`app/ponto/portas/celula.py:402-419`).

A nova aquisição registra:

- `_TravaDaEntrega`, em `app/folha/export.py:618`.
- `_TravaDoColaborador`, em `app/chamados/services/trava_do_colaborador.py:84`.

Ambas possuem `__call__` sem trabalho ou consulta (`app/folha/export.py:592`, `app/chamados/services/trava_do_colaborador.py:50`). O callback efetivo de E2 continua registrado uma vez em `app/ponto/portas/celula.py:792`.

Essa é a explicação pelo código para os três callbacks do anexo. A identificação empírica dos três objetos capturados e o custo efetivamente medido permanecem [nao verificado].

### D6 — resposta ausente do modal

A fixture anterior chamava `registrar_na_fixture`, que encaminhava apenas as linhas do ato a `DecisaoPergunta.registrar` (`app/chamados/tests/_ato_da_fixture.py:36-44`).

A porta só grava os campos projetados quando recebe `projecao` (`app/chamados/models.py:5296` e `:5327`). A leitura composta da resposta vigente utiliza o texto da projeção (`app/chamados/models.py:5148-5164`).

Como o texto projetado permanecia vazio, `pergunta_respondida` retornava falso (`app/chamados/juizes.py:1745`), conduzindo o cartão à mensagem de espera (`app/templates/chamados/partials/modal_fio.html:357`).

Corrigi a fixture fornecendo a projeção pela mesma porta da escrita do ato (`app/ponto/tests/test_o50_celula_apos_desligamento.py:1383-1391`).

## 3. Testes alterados e preservação da mordida [nao verificado]

| Teste | Antes | Depois e mordida esperada | [nao verificado]
|---|---|---|
| O10D, quatro células, com e sem ausência | Captura com registros da fixture ativos. | Exige as quatro aquisições antes das guardas e trocas. Mantém a inspeção da primeira escrita e do nascimento da célula ausente. `app/ponto/tests/test_o10d_permuta_reciproca.py:666-704`. |
| O10D, repetição | Captura sem encerrar o registro do primeiro ato. | Exige novamente toda a ordem antes da decisão de igualdade. Mantém a conferência da trilha. `app/ponto/tests/test_o10d_permuta_reciproca.py:719-728`. |
| O10D, troca isolada | Captura com registros da fixture ativos. | Exige entrega, donos e cartas ordenados, além dos dois pares pessoa-dia. `app/ponto/tests/test_o10d_permuta_reciproca.py:736-745`. |
| E2 | `len(cbs) == 1`, contando inclusive os registros das travas. | Exige exatamente um callback fora das duas classes de sentinela. Executa todos sob a captura e mantém `len(q) <= 4`. Remover ou duplicar o callback de E2 viola a asserção. `app/chamados/tests/test_jv1_volta2_lugar_e_ciclo.py:336-341`. |
| R6 | Identidade Python da instância. | Identidade da pessoa pelo PK. Preserva chamada não vazia, intervalo das datas e unicidade por competência. `app/ponto/tests/test_r6_dinheiro_acompanha_cadastro.py:96-105`. |
| ATELA | Dublê sem a FK do colaborador. | Dublê com `colaborador_id=1`. As quatro lâmpadas de ambas as grades continuam exigidas, inclusive com a ocorrência faltante. `app/ponto/tests/test_atela_pergunta_sem_par.py:237` e `:280`. |
| O50 modal | Gravação isolada do ato. | Ato e projeção juntos. Mantém as asserções de resposta e contagem de consultas. Acrescentei a exigência das respostas nas amostras completas de uma e oito perguntas. `app/ponto/tests/test_o50_celula_apos_desligamento.py:1388-1401`. |

Os testes K10c e de assinatura da lavra permanecem como na base. A mordida efetiva de cada teste alterado permanece [nao verificado]. [nao verificado]

## 4. Mutantes para certificação

**M1 — antecipar a leitura decisiva da edição** (`app/ponto/portas/celula.py:909`).

Código entregue:

```python
dna = montar_dna(ec, dia, trabalha)
cel = celulas.select_for_update().first()
```

Mutante:

```python
cel = celulas.select_for_update().first()
dna = montar_dna(ec, dia, trabalha)
```

Deve morrer no `test_K10c_mudanca_dentro_da_porta_antes_da_trava`, que exige `mudou` e origem `gerada` (`app/ponto/tests/test_kaua_feriado_pela_tela.py:490`).

**M2 — apagar a condição de abertura da lavra** (`app/ponto/portas/celula.py:386`).

```python
# Entregue
if apesar_da_lavra:

# Mutante
if True:
```

Deve morrer em `test_MORDE_a_assinatura_exige_o_motivo_e_a_trilha_o_guarda` (`app/ponto/tests/test_contract_competencia_lavrada.py:130`). A reversão à expressão ternária da c13 também reproduz o RED estrutural informado.

**M3 — permitir nascimento pela edição pós-demissão** (`app/ponto/portas/celula.py:897`).

```python
# Entregue
pode_nascer = _pode_nascer_celula(
    colaborador, dia, hoje=hoje, edicao=True
)

# Mutante
pode_nascer = True
```

Deve morrer em `test_RED_tres_escritores_respeitam_o_nascimento`, no caso de edição pós-demissão sem batida (`app/ponto/tests/test_o50_celula_apos_desligamento.py:1327`).

Todos os mutantes acima estão descritos para execução pelo Code. Resultado da execução [nao verificado].

## 5. Preservação da c12 e c13

- Nascimento pós-desligamento continua subordinado à batida própria, ao limite temporal e à lavra. `app/ponto/portas/celula.py:150-177`.
- Entrega antecede a aquisição nova do dono, seguida de sua releitura. `app/ponto/portas/celula.py:186-193`.
- O regenerador continua adquirindo as travas somente por cobrança viva ou nascimento admissível. `app/ponto/portas/celula.py:402-424`.
- A edição possui a guarda de nascimento também após a leitura decisiva. `app/ponto/portas/celula.py:909-916`.

## 6. Módulos para o Code executar

```text
ponto.tests.test_kaua_feriado_pela_tela
ponto.tests.test_contract_competencia_lavrada
ponto.tests.test_o10d_permuta_reciproca
chamados.tests.test_jv1_volta2_lugar_e_ciclo
ponto.tests.test_r6_dinheiro_acompanha_cadastro
ponto.tests.test_atela_pergunta_sem_par
ponto.tests.test_o50_celula_apos_desligamento
ponto.tests.test_o10b_editar_dia_troca
```

O último módulo cobre a porta de edição e troca compartilhada pelos selos de O10D (`app/ponto/tests/test_o10d_permuta_reciproca.py:36`).

**Pendências de certificação:** REDs, mutantes, teto efetivo de consultas, suíte inteira e verificação final do opus [nao verificado]. [nao verificado]

LEI-AKITA: origem=app/ponto/portas/celula.py:386 e :909, testemunha=app/colaboradores/services/desligamento.py:27 (`esta_desligado`), RED=10 ocorrências do anexo x_1, quem-mais-le=censo fornecido no brief [nao verificado nesta volta], juizes novos=0, padrao=Single Source of Truth.

## 20/12 06:35 · sessao 72fe5e3a326c · INTERVALO-PRE-ASSINALADO-CONTRATO · verificador · origem=Code

RESUMO: bloqueia 7 | fila 1 | proximo: corrigir os leitores residuais, a guarda da versão 6 e a valoração após bloqueio de HE | onde: app/ponto/calculador/regras.py:846, app/ponto/services/cartorio.py:1435, app/ponto/calculador/alimentacao.py:639

O placar fornecido registra 21.042 testes verdes e Ruff sem ocorrências. Os contraexemplos abaixo são de leitura do código e revelam casos adicionais aos cobertos pelos REDs. `x_5_volta.txt:1`. [nao verificado]

## 1. Os oito bloqueios da f19

Todos os valores das contas estão em minutos.

| Item de x_8 | Resultado | Conferência |
|---|---|---|
| B1 — déficit por período | Parcialmente curado. **Bloqueios 1 e 2 abaixo.** | 12x36: T650, I60, limite720, HE0. Comercial: T560, I0, limite540, HE20. `app/ponto/tests/test_intervalo_regressoes_f20.py:127` e `:136`. |
| B2 — duas pausas | Curado nos casos exigidos. | P550, declarado170, I130, limite680. T680 gera HE0 e T710 gera HE30. `app/ponto/tests/test_intervalo_regressoes_f20.py:144` e `:159`. |
| B3 — leitores da ata | Parcialmente curado. **Bloqueio 3 abaixo.** | Duas batidas externas e duas faltas escalares produzem 4 previstos e 2 furados. Os leitores principais recebem as identidades. `app/ponto/services/lastro.py:139`, `app/relatorios/furos.py:60`. |
| B4 — estoque pulado | Parcialmente curado. **Bloqueio 5 abaixo.** | Versão 6 invalida a impressão 5. O RED verifica duas perguntas e fotografia estável na segunda passada. `app/ponto/tests/test_intervalo_regressoes_f20.py:344`. |
| B5 — ata escalar entregue | Curado no caso literal da retratação das duas únicas batidas. **Bloqueio 4 em outra classe entregue.** | A guarda compartilhada protege as duas identidades existentes, inclusive no ramo sem adesão. `app/ponto/services/cartorio.py:1435`, `:1512`, `:1681`. |
| Fila 3 — virada comercial | Curado no caso exigido. | T610, P660, I0, referência480, HE130, repartida em 120/10. `app/ponto/tests/test_intervalo_regressoes_f20.py:175`. |
| Fila 4 — dobra composta | Curado no caso exigido. | T390, I45, HE100345, sendo 255 diurnos e 90 noturnos. `app/ponto/tests/test_intervalo_regressoes_f20.py:188`. |
| Fila 6 — esmeril | Curado na origem. | Três dias de P240, T300, HE60, com vínculo encerrado no terceiro dia. A apuração por fatia continua alcançando os três dias. `app/ponto/services/esmeril_espelho.py:209`, `app/ponto/tests/test_esmeril_espelho.py:199`. |

## 2. Bloqueios

### BLOQUEIO 1 — A folga trabalhada ainda possui um segundo cálculo de déficit

O próprio caso PR3 da bateria de feriado oferece o produtor necessário. `app/ponto/tests/test_feriado_sem_limite_do_suprimido.py:310`.

- Primeiro período 17:00–18:30, T90.
- Segundo período 22:00–05:00, T420.
- Vão210, T510, déficit do motor 60.
- A dobra publicada pelo motor é 510 − 60 = 450. [nao verificado]

O oráculo soma o vão210 como pausa e entra no ramo de folga trabalhada. Ali continua recalculando a intra pelo agregado, ignorando a valoração dos períodos.

`I = max(0, 60 − 210) = 0`.

A cura de D1 somente é aplicada posteriormente, no caminho normal de `do_dia`. `app/ponto/calculador/nucleo.py:147`, `app/ponto/calculador/regras.py:844`, `:891`.

O `DiaPago motor` recebe 60 de intra e o `DiaPago oraculo` recebe zero. A lavratura substitui o campo pela rubrica do oráculo. `app/ponto/services/dia_pago.py:240`, `:361`.

**Cura necessária** — consumir a valoração publicada também no ramo de folga, preservando a partição financeira existente. Execução do contraexemplo no hash [nao verificado]. [nao verificado]

### BLOQUEIO 2 — O excesso do 12x36 multipar continua divergente

Variante do RED B1, conservando a montagem e alterando somente a última saída para 21:10. `app/ponto/tests/test_intervalo_regressoes_f20.py:127`.

| Grandeza | Conta |
|---|---:|
| Primeiro período | 600 |
| Segundo período | 150 |
| Trabalhado | 750 |
| Déficit | 60 |
| Referência conservada | 720 |
| HE do motor | 0 + 0 |
| HE do oráculo e da releitura | 750 − 720 = 30 |

O motor compara cada período separadamente com sua jornada de referência. Os dois leitores posteriores comparam a soma diária com uma única referência. `app/ponto/motor_calculo_v2.py:2195`, `app/ponto/calculador/regras.py:911`, `app/ponto/calculador/periodo.py:880`.

O RED original termina em T650, abaixo do limite720, e por isso ambas as formas produzem zero. A divergência aparece ao atravessar o limite diário e alcança a coluna lavrada de HE50. `app/ponto/tests/test_intervalo_regressoes_f20.py:134`, `app/ponto/services/dia_pago.py:361`.

A execução da variante [nao verificado].

### BLOQUEIO 3 — O lastro continua perdendo a identidade escalar

O RED de divergência fornece um chamado vivo com duas identidades escalares e testemunhas reais de S12:40/E13:40. `app/ponto/tests/test_intervalo_regressoes_f20.py:287`.

Nesse estado existem:

- Dois marcos cobrados.
- Dois marcos com testemunha.
- Respostas divergentes em 40 minutos.
- Perguntas que devem continuar vivas.

`marcos_acesos` reconhece a prova positiva. Entretanto, `_marcos_cobrados` descarta ambas as identidades porque `hora=None`. O vigia `julgar` recebe lista vazia e contabiliza o chamado como `sem_marco`, omitindo o lastro existente. `app/ponto/services/lastro.py:76`, `:210`, `:347`, `:359`.

A mesma perda alcança a nota persistida quando o fechamento por marco é bem-sucedido. `_texto_da_nota` percorre a lista vazia e produz uma confirmação de batida com o trecho horário em branco. `app/ponto/services/lastro.py:444`, `:455`, `:463`, `:525`.

O relatório diário da frota ainda apresenta `S None` e `E None`. A contagem é recuperada, mas os motivos da pausa desaparecem da representação. `app/relatorios/dia_da_frota.py:23`, `:64`.

A cura de B3 precisa completar esses leitores do lastro. Ocorrências na frota [nao verificado].

### BLOQUEIO 4 — A versão 6 movimenta ata de competência entregue

Contraexemplo concreto. Dia de competência 11 entregue, jornada fixa 07–16, batidas E07/S12/E13/S16, ata normal completa na versão 5.

A mudança para versão 6 modifica a impressão de todos os dias alcançados pelo horizonte. `app/ponto/services/cartorio.py:162`, `:291`, `:535`.

Essa ata tem:

- Zero `batida_sem_par`.
- Zero `marcos_intervalo_faltantes`.
- Zero `marcos_intervalo_acesos`.

Logo, `_proteger_ata_entregue` devolve falso e a guarda da impressão também deixa passar, pois a versão mudou. A consulta posterior da entrega está condicionada à produção de uma identidade escalar. `app/ponto/services/cartorio.py:1435`, `:1681`, `:1728`.

O caminho chega a `carimbar`, que grava nova impressão, novo `julgada_em` e novo `insumos_em`. `app/ponto/services/cartorio.py:2275`, `app/ponto/portas/celula.py:1827`.

O ramo sem adesão apresenta a mesma abertura quando sua ata anterior não contém identidades especiais. `app/ponto/services/cartorio.py:1505`, `:1512`, `:1572`.

Isso viola a condição expressa de competência exportada intocada. `app/docs/CORTES.md:767`.

### BLOQUEIO 5 — A publicação escalar ultrapassa o horizonte da versão 6

A declaração da versão 6 começa na competência 11. A decisão de publicar a nova identidade usa o horizonte de emissão, cujo piso é competência 09. `app/ponto/services/cartorio.py:165`, `:331`, `:373`, `:1714`.

Considere o dia 14/10, em competência 10, com escala 07–16 e duração60. Uma batida de saída acrescentada posteriormente completa E07/S16.

A batida nova altera a impressão. O dia continua respondendo pela versão 4, mas pode receber as duas faltas escalares e as respectivas perguntas da regra nova.

A conta é P480, presença540, desconto60, duas identidades que passam de ausentes a lavradas. `app/ponto/juiz_batida.py:262`, `:835`, `app/ponto/services/cartorio.py:1725`, `:2281`.

O controle de competência anterior ao horizonte mantém as batidas e a impressão antigas. Ele demonstra estabilidade do estoque intacto, deixando descoberta a relavratura com fato novo. `app/ponto/tests/test_intervalo_regressoes_f20.py:377`.

A execução e o número de dias alcançados [nao verificado].

### BLOQUEIO 6 — O motor comercial ainda pode afirmar HE de dia sem previsto

Os dois leitores corrigidos na f20d respeitam o previsto zero. O leitor mensal do motor continua usando incondicionalmente `base_he_comercial`. `app/ponto/calculador/periodo.py:884`, `app/ponto/calculador/regras.py:906`, `app/ponto/motor_calculo_v2.py:3891`.

Há uma forma de produzir a divergência dentro de uma vigência válida.

Cadastro comercial 07–12, duração de intervalo300, dia de trabalho, sem janela de HE, com E07/S13.

- Previsto = 300 − 300 = 0.
- Presença = 360.
- Desconto julgado = 300.
- Trabalhado = 60.
- Déficit = 0.
- Referência comercial = 300 − 300 = 0.
- Motor mensal afirma HE60.
- Oráculo e releitura afirmam HE0.

`app/escala/utils.py:2495`, `app/ponto/juiz_batida.py:262`, `:355`, `:943`, `app/ponto/motor_calculo_v2.py:3891`.

O cadastro admite duração igual à jornada. O campo aceita o valor, a porta recebe a duração numérica e a validação de piso testa o mínimo. `app/escala/models.py:109`, `:594`, `app/escala/services/cadastro_tipo.py:246`.

Esse caso alcança uma decisão nova da obra sobre previsto zero. A execução ORM [nao verificado].

### BLOQUEIO 7 — A decisão anterior ao bloqueio de HE reaparece no oráculo

Use a montagem anterior em feriado, com célula de trabalho, janela de HE ativa, sem recorte de saída e sem autorização.

Há inicialmente T60, desconto300 e I0. A guarda L-097 encontra previsto zero e bloqueia o par. Ela zera as rubricas e colapsa a saída efetiva sobre a entrada. Conserva, entretanto, a decisão de pausa anterior ao bloqueio. `app/ponto/motor_calculo_v2.py:1657`, `:1693`, `:1705`.

O oráculo:

1. Recolhe a decisão do período antes de verificar o segmento colapsado.
2. Reintroduz o dia no universo por estar na lista de bloqueados.
3. Revalora o período determinado com a geometria colapsada e o desconto anterior.

`app/ponto/calculador/alimentacao.py:106`, `:168`, `:581`, `:639`.

Resultado da nova valoração:

\[
T = 0 - 300 = -300
\]

`periodo_do_dia` devolve esse valor diretamente e `do_dia` o utiliza na rubrica de trabalhadas. `app/ponto/calculador/periodo.py:354`, `app/ponto/calculador/regras.py:730`, `:864`.

O motor conserva T0 e o oráculo produz T−300 para a lavratura. A execução ORM e a persistência efetiva dessa linha [nao verificado].

## 3. Conferência das classes financeiras

| Classe | Déficit, limite e HE | Resultado |
|---|---|---|
| Multipar comercial do RED | I0, limite540, HE20 | Coincidem. `app/ponto/tests/test_intervalo_regressoes_f20.py:136`. |
| Multipar 12x36 do RED | I60, limite720, HE0 | Coincidem nesse caso. Divergência ao ultrapassar o limite, conforme bloqueio 2. `app/ponto/tests/test_intervalo_regressoes_f20.py:127`. |
| Folga multipar | T510, I60 no motor e I0 no oráculo | Bloqueio 1. `app/ponto/calculador/regras.py:846`. |
| Duas pausas | I130, limite680, HE0 ou 30 | Coincidem nos quatro REDs. `app/ponto/tests/test_intervalo_regressoes_f20.py:159`. |
| Virada comercial | I0, limite480, HE130 | Coincidem no HPD testado. `app/ponto/tests/test_intervalo_regressoes_f20.py:175`. |
| Turno aberto composto com dobra | I45, HE100345 | Motor, oráculo e releitura conservam o resultado publicado. `app/ponto/tests/test_intervalo_regressoes_f20.py:188`, `app/ponto/calculador/periodo.py:631`. |

A lavratura é exercitada expressamente para a intra nos dois REDs D1. Nos demais casos, a passagem até a coluna gravada foi conferida pelo consumidor `rubricas_por_dia` e pela porta `lavrar`. Conferência individual das linhas gravadas para todas as classes [nao verificado]. `app/ponto/tests/test_intervalo_regressoes_f20.py:117`, `app/ponto/services/fechamento.py:1510`, `app/ponto/services/dia_pago.py:354`.

## 4. Desconto das pausas

A função compartilhada conserva a conta anterior do previsto para pausas fixas. O declarado e a referência comercial passam a consumir o desconto integral. `app/escala/utils.py:2361`, `:2408`, `:2495`, `app/ponto/juiz_batida.py:939`.

| Caso | Base | f20 |
|---|---|---|
| Span720, duas pausas85 | P550, declarado85 | P550, declarado170 |
| Span720, uma pausa60 cruzando meia-noite | P660, declarado60 | P660, declarado60 |
| Span300, pausa fixa300 | P300, declarado0 | P300, declarado0 |
| Span300, primeira pausa180 e segunda150 | P120, declarado180 | P120, declarado180 |
| Span300, duração60 | P300 | P240, declarado60 |
| Span240, duração60 | P240 | P240 |
| Span300, duração maior que300 | P300 | P300 |
| Span300, duração300 | P300 | P0, declarado300 |

As contas das pausas fixas decorrem da guarda estrita `0 < intr < restante`. Para a duração, a guarda aceita `nominal <= bruto`, acima de 240 minutos. A última linha origina os bloqueios 6 e 7. `app/escala/utils.py:2361`, `app/ponto/juiz_batida.py:262`.

Na virada comercial permanece a referência480. O que pode mudar é a parcela de intervalo reposta ao limite, agora integral. `app/ponto/juiz_batida.py:920`, `app/ponto/motor_calculo_v2.py:2130`.

## 5. Dobra composta e totais mensais

O pulo do laço mensal conserva os sete campos da HE porque o escritor já os reapurou nas parcelas fechadas e publicou os créditos no portador. `app/ponto/motor_calculo_v2.py:2062`, `:2075`, `:3827`.

No caso D4:

- T = 300 + 90 = 390.
- HE = 255 + 90 = 345.
- Banco semanal retira 345 de HE e os 45 de intra já pagos.
- DSR exclui a dobra e seus contadores são reiniciados antes da reapuração.

`app/ponto/motor_calculo_v2.py:3856`, `:3930`, `:3946`, `:3974`.

Não encontrei duplicação monetária nesse caminho. A parcela creditada fica representada pelo portador na lista mensal, enquanto a composição conserva suas bordas para os leitores. `app/ponto/motor_calculo_v2.py:3153`, `:3162`, `app/ponto/calculador/alimentacao.py:110`.

## 6. Cartório, entrega e testemunha

**Ordem das travas.** O fluxo unitário reconhece as três identidades especiais, adia a lavra em ordem inversa e retoma depois do commit. A seleção relida toma Empresa antes de Colaborador. O caso literal B5 conserva a fotografia entregue. `app/ponto/services/cartorio.py:1062`, `:1084`, `:2515`, `app/ponto/tests/test_intervalo_regressoes_f20.py:406`.

**Idempotência.** O RED do estoque verifica fotografia e PKs das perguntas na segunda rodada. A estabilidade de toda a frota após a versão 6 permanece [nao verificado]. `app/ponto/tests/test_intervalo_regressoes_f20.py:344`.

**Testemunha positiva.** A publicação exige quatro batidas atribuídas, um turno fechado, uma pausa reconhecida e correspondência exata dos quatro instantes. `app/ponto/juiz_batida.py:298`.

| Caso | Resultado |
|---|---|
| Resposta12:00, batida12:00 | Concordância. |
| Resposta12:00, batida12:40 | Discordância de 40 minutos, pergunta viva. |
| Ausência de batida | Fato falso, concordância indecidível. |
| Duas pausas reconhecidas | Testemunha escalar indecidível, respostas vivas. |

`app/chamados/juizes.py:1064`, `:1552`, `:1579`, `app/ponto/tests/test_intervalo_regressoes_f20.py:274`, `:287`, `:298`, `:305`.

Não encontrei fechamento incorreto pela testemunha positiva nesses casos. Os efeitos da ausência de testemunha sobre outros estados do fio permanecem [nao verificado].

## 7. REDs, mutantes e asserções

Os REDs financeiros principais reutilizam cadastro ORM, batidas e apuração por fatia. O RED do esmeril usa o serviço real de encerramento de vínculo. `app/ponto/tests/test_intervalo_regressoes_f17.py:29`, `:65`, `app/ponto/tests/test_esmeril_espelho.py:199`.

Há três montagens deliberadamente artificiais previstas no brief:

- D2 da f20d fornece a decisão diretamente ao leitor puro.
- D7 simula a regra anterior.
- D7 das duas guardas altera a fotografia para representar estoque incompleto.

`app/ponto/tests/test_intervalo_regressoes_f20.py:34`, `:324`, `:364`.

O placar informa a morte de todos os mutantes. A correspondência por nomes de testes é coerente com os sítios alterados, com as seguintes ressalvas. `x_4_placar.txt:4–20`. [nao verificado]

- M1 e M1b cobrem a derivação de déficit no caminho normal. A folga do bloqueio 1 permanece descoberta. `app/ponto/calculador/regras.py:846`.
- M2–M5 cobrem os quatro casos financeiros exigidos. `app/ponto/tests/test_intervalo_regressoes_f20.py:159`, `:175`, `:188`.
- M6–M7 e M11–M12 cobrem falta, publicação e concordância. O vigia e a nota do bloqueio 3 ficam descobertos. `app/ponto/tests/test_intervalo_regressoes_f20.py:231`, `:274`.
- M8, M8a, M8b e M9 cobrem impressão, guardas e retratação. Os bloqueios 4 e 5 sobrevivem fora dessas montagens. `app/ponto/tests/test_intervalo_regressoes_f20.py:344`, `:357`, `:406`.
- M10 cobre o portão do último dia. M13 e M14 cobrem os dois leitores corrigidos do previsto zero. `app/ponto/tests/test_esmeril_espelho.py:199`, `app/ponto/tests/test_intervalo_regressoes_f20.py:34`, `app/ponto/tests/test_o280_bateria_da_lei.py:3970`.

As pilhas individuais das falhas estão ausentes, inclusive o `ERROR` de M7. Certificação do motivo exato de cada morte [nao verificado].

As alterações esperadas de O219, C7, D14, das fixtures de feriado e do registro de composição estão presentes. `app/ponto/tests/test_o219_versao_da_regra.py:79`, `app/ponto/tests/test_c7_razao_sobra_sem_banco.py:64`, `app/ponto/tests/test_intervalo_regressoes_f17.py:177`, `app/ponto/tests/test_feriado_um_juiz.py:1086`, `app/core/tests/test_medida_turno_do_par.py:31`.

A comparação integral das asserções antigas com os dois briefs permanece [nao verificado], pois os anexos não incluem o diff dos testes e a cópia não contém metadados Git. [nao verificado]

## 8. A10 e os demais dias sem previsto

A cura alcança exatamente os dois leitores que substituíam o previsto pela referência comercial. `app/ponto/calculador/periodo.py:884`, `app/ponto/calculador/regras.py:906`.

| Situação | Resultado da leitura |
|---|---|
| A10, T720, P0, referência480 | HE0 e censo1 na releitura. `app/ponto/tests/test_o280_bateria_da_lei.py:3970`. |
| Folga trabalhada | A partição de folga precede a conta de excesso. Permanece o defeito de intra do bloqueio 1. `app/ponto/calculador/regras.py:802`, `:846`. |
| Feriado sem previsto | A dobra segue sua classificação própria. Existe a falha pós-bloqueio do item 7. `app/ponto/calculador/regras.py:918`. |
| Fora da vigência | O fechamento possui a apuração específica das horas órfãs. `app/ponto/services/fechamento.py:1056`, `:1079`. |
| Célula sem marcos | `marcos_do_dia` pode usar o template, pelo contrato existente. A existência de célula vazia por si só não afirma P0. `app/escala/models.py:1245`, `:1279`. |
| Dia com previsto480, T720, referência480 | HE240 continua afirmada. `app/ponto/tests/test_intervalo_regressoes_f20.py:34`. |
| Dia com previsto660, referência480, T610 | HE130 continua afirmada. `app/ponto/tests/test_intervalo_regressoes_f20.py:175`. |

O outro leitor da referência é o motor mensal comercial. O bloqueio 6 demonstra sua divergência em dia de trabalho com previsto zero. `app/ponto/motor_calculo_v2.py:3881`.

## 9. Classes de reprovação e fila

- **Segundo juiz e derivação paralela.** Permanecem nos cálculos de intra da folga e de HE multipar. Bloqueios 1 e 2. `app/ponto/calculador/regras.py:846`, `:911`.
- **Segundo escritor e fronteira temporal.** A versão 6 alcança lavraturas entregues e a publicação escalar usa horizonte diferente. Bloqueios 4 e 5. `app/ponto/services/cartorio.py:1435`, `:1714`.
- **Default fora do juiz.** A referência comercial pode afirmar excesso apesar do previsto zero no motor mensal. Bloqueio 6. `app/ponto/motor_calculo_v2.py:3891`.
- **Campo com dois significados.** A decisão financeira anterior ao bloqueio continua sendo tratada como contribuição pagável. Bloqueio 7. `app/ponto/calculador/alimentacao.py:639`.
- **Órfão e selo sem mordida.** O leitor de lastro perde as identidades escalares, fora das asserções de D5 e D12. Bloqueio 3. `app/ponto/services/lastro.py:347`, `:445`.

**FILA 1 — F7c.** Continua a divergência autorizada de geometria conservada, T360 no motor contra T300 na releitura. A procura por chamada de produção de `reler` encontrou sua definição, sem identificar

[truncado em 20000 de 20632 caracteres]

## 20/12 06:33 · sessao fa6e58df1356 · O50-CELULA-APOS-DESLIGAMENTO · leitura · origem=Code

RESUMO: reduzir | proximo: recortar a c14, retirar a trava de entrega incondicional dos atos humanos e curar os sete grupos de vermelhos | onde: app/ponto/portas/celula.py:874

## 1. Causas dos vermelhos repetidos

São **sete causas imediatas para dez ocorrências vermelhas**, distribuídas por nove métodos de teste. Uma regressão funcional de produção e seis problemas de teste, incluindo o selo textual da lavra. Quatro ocorrências compartilham a causa das travas da O10-D. [nao verificado]

### 1.1. `test_K10c_mudanca_dentro_da_porta_antes_da_trava` — produção

O gancho do teste altera a célula durante `montar_dna`. A c13 já carregou a célula em memória quando essa alteração acontece. A decisão de `so_se_folga` usa a fotografia anterior e permite a edição indevida. Isso explica precisamente o resultado `editada` em vez de `mudou` de x_2. [nao verificado]

`app/ponto/tests/test_kaua_feriado_pela_tela.py:475-491`, `app/ponto/portas/celula.py:891-917`.

D1 está correta. A leitura decisória deve acontecer depois de montar o DNA, incluindo a conferência imediatamente anterior à criação.

### 1.2. Os quatro vermelhos de ordem da O10-D — teste [nao verificado]

- `test_RED_ordem_na_permuta_com_quatro_celulas_e_com_uma_ausente`, nos dois subcasos.
- `test_RED_ordem_na_repeticao_antes_de_igual`.
- `test_RED_ordem_na_troca_isolada_com_papeis_invertidos_em_relacao_aos_pks`.

A causa comum é demonstrável em quatro passos.

1. A fixture da permuta herda a preparação da troca, que regenera as células dos colaboradores. `app/ponto/tests/test_o10d_permuta_reciproca.py:41-54`, `app/ponto/tests/test_o10b_editar_dia_troca.py:87-101`.
2. A regeneração passou a adquirir a trava dos donos quando existem células a nascer. `app/ponto/portas/celula.py:400-422`.
3. O registro dessa trava permanece na transação corrente, abrangendo a preparação do `TestCase`. `app/chamados/services/trava_do_colaborador.py:32-84`.
4. `_travar_donos_da_celula` reaproveita os colaboradores já travados. O teste captura somente o SQL posterior à aquisição da fixture. `app/ponto/portas/celula.py:185-193`, `app/ponto/tests/test_o10d_permuta_reciproca.py:610-636,653-679,698-725`.

Isso explica as quatro ocorrências de `['carta', 'celula']` em x_2.

A cura deve fazer o selo observar a primeira aquisição numa transação independente da preparação. A reentrada também precisa continuar provada, inclusive no retorno `igual`. Os critérios de ordenação dos PKs e aquisição antes da escrita permanecem obrigatórios.

### 1.3. `test_custo_do_E2_sem_falta_aberta_e_medido` — teste [nao verificado]

Os três callbacks têm origens identificáveis.

| Registro | Finalidade | Fonte |
|---|---|---|
| `_TravaDaEntrega` | Sentinela da trava de empresa | `app/folha/export.py:582-618` |
| `_TravaDoColaborador` | Sentinela da trava do dono | `app/chamados/services/trava_do_colaborador.py:32-84` |
| `_reavaliar_o_dia` | Rejunção e reavaliação de falta espúria | `app/ponto/portas/celula.py:773-790` |

Os dois sentinelas executam `return None`. O teste conta os três registros indistintamente, embora seu contrato seja medir o trabalho do E2. `app/chamados/tests/test_jv1_volta2_lugar_e_ciclo.py:320-335`.

A correção deve distinguir especificamente esses dois sentinelas e conservar a exigência de um callback funcional com teto de quatro consultas. O custo síncrono das novas aquisições e releituras existe. Seu valor medido está [nao verificado].

### 1.4. `test_MORDE_a_assinatura_exige_o_motivo_e_a_trilha_o_guarda` — selo textual

O teste procura literalmente `if apesar_da_lavra:`. A c13 substituiu essa construção pelo ternário equivalente dentro de `ler_insumos`. O argumento com default vazio e a gravação do motivo continuam presentes. [nao verificado]

`app/ponto/tests/test_contract_competencia_lavrada.py:123-133`, `app/ponto/portas/celula.py:238,385-395,608-616`.

D2 está correta. Trata-se de restaurar a forma exigida pelo selo, preservando integralmente a guarda específica do nascimento pós-demissão.

### 1.5. `test_MORDE_a_data_representante_cai_DENTRO_da_competencia_dela` — teste [nao verificado]

A releitura do vínculo cria outra instância Django do colaborador. O teste exige identidade de objeto com `assertIs`. A porta conserva a identidade do dono pelo PK. [nao verificado]

`app/ponto/portas/celula.py:355-365,414-420`, `app/ponto/tests/test_r6_dinheiro_acompanha_cadastro.py:89-106`.

D4 está correta. Comparar o PK e conservar todas as asserções sobre datas, quantidade e competência representada.

### 1.6. `test_RED_c11_B1_a_grade_entrega_uma_coluna_por_ocorrencia_ao_cartorio` — teste [nao verificado]

O `SimpleNamespace` da escala omite `colaborador_id`. A grade passou a usar esse atributo para associar o vínculo ao colaborador já carregado. O modelo real possui essa relação. [nao verificado]

`app/ponto/tests/test_atela_pergunta_sem_par.py:237-244,273-280`, `app/escala/utils.py:1435-1444`, `app/escala/models.py:1007-1008`.

D5 está correta. Completar o dublê com o PK correspondente e preservar as asserções por ocorrência.

### 1.7. `test_RED_modal_sem_select_de_colaborador_por_pergunta` — teste [nao verificado]

A fixture grava o ato de resposta sem projetar o texto e o instante na pergunta.

- A fixture registra somente a linha do ato. `app/ponto/tests/test_o50_celula_apos_desligamento.py:1381-1385`, `app/chamados/tests/_ato_da_fixture.py:36-44`.
- O escritor grava a projeção quando ela é fornecida. `app/chamados/models.py:5328-5335`.
- O juiz exige texto e instante, conforme a L-130. `app/chamados/juizes.py:1745-1754`, `app/docs/LEIS.md:153`.
- O template exibe a mensagem de espera diante desse estado. `app/templates/chamados/partials/modal_fio.html:220-225,356-357`.

A causa de D6 está, portanto, identificada. A fixture deve registrar a resposta e sua projeção pelo escritor real, seguindo o exemplo de `app/chamados/services/disputa_emissao.py:1700-1740`. Devem permanecer as asserções de `20:00` e quantidade de consultas.

## 2. Decisão do laço

**DECIDIDO PELA LEI — LEI-AKITA 1, 6 e 9, PARADA 3(c), BACKLOG O50 — REDUZIR ESCOPO | contestavel.** `CLAUDE.md:11-28,175-179,212-221`, `app/docs/BACKLOG.md:1513`.

### Fica na O50

- O veto ao nascimento posterior ao desligamento efetivado e a exceção da batida própria, preservando o último dia. `app/ponto/portas/celula.py:140-175`.
- A serialização do nascimento com o desligamento e, quando admitido o fato próprio, com a entrega. `app/ponto/portas/celula.py:416-441,1623-1630,1685-1699`.
- O veto ao nascimento pela edição humana e sua propagação aos atos compostos. `app/ponto/portas/celula.py:891-917,1069-1078`.
- As sete curas identificadas acima, pelo dever de curar regressões encontradas no caminho. `CLAUDE.md:19-24`.

### Sai do escopo

| Item | Destino |
|---|---|
| Serialização incondicional da edição humana com a entrega | O10-B-FILA, que já registra o TOCTOU da lavra. `app/docs/BACKLOG.md:2804` |
| Ampliação do protocolo de travas da troca e da permuta além do necessário ao veto O50 | O10-D-PERMUTA-RECIPROCA, preservando seu contrato vigente. `app/docs/BACKLOG.md:2805` |
| Aplicação do passivo de células existentes | Etapa posterior da própria O50, com DIFF e autorização própria. `app/docs/BACKLOG.md:1513` |

### O que pesa contra reduzir

A aquisição de empresa também protege a edição contra uma entrega concorrente e pode determinar quando o cartório julga dentro de atos aninhados. Retirá-la exige preservar os contratos desses caminhos. `app/folha/export.py:599-618`, `app/ponto/services/cartorio.py:2430-2456`.

Também há progresso entre c11 e c13, de 46 para 10 vermelhos conforme x_1. Isso favorece aproveitar a construção existente. A reprodução independente desses placares está [nao verificado].

O BACKLOG registra historicamente 2.546 células de trabalho posteriores à demissão em 108 colaboradores. Existe fundamento para conservar a cura estrutural. O impacto atual em colaboradores e minutos por competência, exigido pelo corte posterior do laço, está [nao verificado]. `app/docs/BACKLOG.md:1513`, `app/docs/CORTES.md:744,751`.

A decisão técnica é reduzir. A abertura da próxima construção deve observar essa medição e a conferência previstas pela lei viva.

## 3. As travas de empresa e dono são necessárias?

**A trava do dono e sua releitura são necessárias. A trava da empresa, nesses três caminhos humanos, é dispensável para o contrato específico de nascimento da O50.** `app/ponto/portas/celula.py:157-175,874,1036-1058,1349-1352`.

### `editar_dia`

O caso `edicao=True` retorna `False` em `_pode_nascer_celula` antes de qualquer exigência de trava da entrega. Assim, o veto independe de E. `app/ponto/portas/celula.py:157-175,891-900`.

C precisa permanecer. Sem ela, seria possível ler o colaborador ativo, consumar o desligamento em outra transação e criar a célula pela fotografia anterior. A porta de desligamento adquire C e relê o dono antes de efetivar. `app/colaboradores/services/desligamento.py:156-184,230-232`.

### Troca

A troca chama `editar_dia` para ambos os lados. Qualquer resultado diferente de `editada` ou `igual` provoca recusa dentro do atomic, desfazendo o outro lado. Portanto, herda integralmente o veto O50. `app/ponto/portas/celula.py:1030-1078,1101-1108`.

As travas C, cartas e células continuam necessárias ao contrato da troca.

### Permuta

A permuta já relê ambos os colaboradores sob C e possui recusa explícita de desligado antes da primeira troca. `app/ponto/portas/celula.py:1200-1208,1349-1352,1394-1410`.

O caminho antecipado de `igual` exige quatro células existentes e coincidentes com a trilha anterior, sem criar célula. `app/ponto/portas/celula.py:1368-1393`.

**Conclusão:** pode-se retirar a aquisição incondicional de E dos três atos, mantendo C, a releitura do dono e as guardas existentes. A necessidade de E para o nascimento automático admitido por batida própria continua demonstrada pelo contrato do gerador. `app/ponto/portas/celula.py:150-175,1685-1699`.

## 4. Competência exportada, regras externas e obras em voo

| Correção | Efeito dentro do escopo |
|---|---|
| Ordem da leitura em `editar_dia` | Restaura a conferência da oferta vigente, mantendo a guarda da lavra. `app/ponto/portas/celula.py:875-917` |
| Forma explícita da guarda da lavra | Preserva os mesmos predicados e a trilha do motivo. `app/ponto/portas/celula.py:385-395,608-616` |
| Selo da ordem de travas | Corrige a observação da aquisição e da reentrada. `app/ponto/tests/test_o10d_permuta_reciproca.py:610-636` |
| Medição do E2 | Corrige a contagem dos callbacks conservando o trabalho e seu teto. `app/chamados/tests/test_jv1_volta2_lugar_e_ciclo.py:320-335` |

Essas correções delimitadas dispensam alteração das regras de competência exportada. A L-113 e sua emenda distinguem a competência guardada da exportada que admite recálculo pelas portas existentes. `app/docs/LEIS.md:160-161`.

Na guarda do nascimento pós-demissão existe ainda uma distinção importante entre `_exp` e `exp_pos`. D2 precisa preservá-la, inclusive quando `apesar_da_lavra` tem motivo. `app/ponto/portas/celula.py:385-395,426-435`.

**Há interseção com outra obra.** A O10-D possui a porta já pousada e a fatia da tela aberta. Sua alteração funcional deve respeitar o contrato próprio. O problema anterior da concorrência da lavra em `editar_dia` também possui destino registrado. `app/docs/BACKLOG.md:2804-2805`.

O efeito monetário real das correções, o DIFF atual do previsto e a coincidência com arquivos de outras cópias em construção estão [nao verificado].

## 5. Revisão do brief x_3

| Decisão | Parecer |
|---|---|
| D1 | Correta. Acrescentar conferência do veto de nascimento imediatamente antes do `create`. `app/ponto/portas/celula.py:908-917` |
| D2 | Correta. Preservar `exp_pos` e a trilha. `app/ponto/portas/celula.py:385-395,608-616` |
| D3 — O10-D | Causa agora demonstrada. A captura começa após a aquisição da fixture. `app/ponto/tests/test_o10d_permuta_reciproca.py:41-54,610-636` |
| D3 — E2 | Causa agora demonstrada. Dois sentinelas e um callback funcional. `app/folha/export.py:582-618`, `app/chamados/services/trava_do_colaborador.py:32-84`, `app/ponto/portas/celula.py:773-790` |
| D4 | Correta. Comparar o dono pelo PK. `app/ponto/tests/test_r6_dinheiro_acompanha_cadastro.py:89-106` |
| D5 | Correta. Completar o dublê. `app/ponto/tests/test_atela_pergunta_sem_par.py:237-244` |
| D6 | Causa agora demonstrada. Falta projetar a resposta pela porta. `app/chamados/models.py:5328-5335` |
| D7 | Ampla demais quanto à aquisição de E nos atos humanos. O veto destes caminhos acontece independentemente dela. `app/ponto/portas/celula.py:157-175` |

O brief contempla os sete grupos. Precisa corrigir três pontos substantivos.

- **A hipótese de D3 sobre uma escrita interromper a captura das travas está errada para E.** A aquisição da entrega usa `SELECT FOR NO KEY UPDATE`. `app/folha/export.py:599-618`.
- **Falta provar explicitamente o veto humano concorrente sob C**, incluindo a troca e a permuta. O selo atual do nascimento cobre a edição e os dois escritores automáticos. `app/ponto/tests/test_o50_celula_apos_desligamento.py:1302-1343`.
- **Sobra a proteção incondicional de E na edição, troca e permuta.** O contrato da O50 exige a proteção do nascimento, enquanto o aprofundamento da concorrência da lavra possui obra dona registrada. `app/ponto/portas/celula.py:150-175`, `app/docs/BACKLOG.md:2804-2805`.

O próximo brief deve continuar exigindo RED, mutantes e conservação das asserções anteriores, conforme a LEI-AKITA. `CLAUDE.md:19-28`.

O verde após essas curas, o impacto contemporâneo em produção e a correspondência Git da cópia com o hash informado estão [nao verificado]. [nao verificado]

Nenhum arquivo foi criado, editado ou apagado.

## 20/12 06:31 · sessao f26fce53d0a0 · - · - · origem=Ronald (tmux)

- **K10c — produção.** A célula é lida em `celula.py:891`, antes do gancho de `montar_dna`, e a decisão utiliza essa instância desatualizada em `celula.py:908-913`. O teste demonstra a mudança em `app/ponto/tests/test_kaua_feriado_pela_tela.py:475-491`.
- **Quatro vermelhos O10-D — uma causa de teste.** As fixtures nasceram sob C, cujo registro permanece na transação do `TestCase`. A porta reutiliza essas travas, enquanto os selos capturam somente SQL posterior. `app/ponto/tests/test_o10b_editar_dia_troca.py:69-93`, `app/ponto/tests/test_o10d_permuta_reciproca.py:41-54,610-636`, `app/ponto/portas/celula.py:185-193,400-422`.
- **E2 — teste.** Os três callbacks incluem os dois sentinelas no-op de E e C e a reavaliação efetiva do E2. O teto de quatro consultas permanece obrigatório. `app/folha/export.py:582-618`, `app/chamados/services/trava_do_colaborador.py:32-49,74-84`, `app/ponto/portas/celula.py:773-790`, `app/chamados/tests/test_jv1_volta2_lugar_e_ciclo.py:320-335`.
- **Reduzir a aquisição incondicional de E nos atos humanos.** A edição veta o nascimento pós-demissão antes de exigir E. A troca compõe edições e desfaz o par recusado. A permuta possui guarda própria de desligamento sob C. Conservar C e releitura do dono, já necessária para serializar o desligamento. `app/ponto/portas/celula.py:157-175,891-917,1069-1078,1200-1208,1349-1352`, `app/colaboradores/services/desligamento.py:156-184,230-232`.
- A retirada de E demanda preservar a lavratura eventual do cartório em edição com transação externa. `app/ponto/services/cartorio.py:2430-2456`. O impacto efetivo está [nao verificado].
- O10-D tem a porta em produção e a fatia da tela aberta. `app/docs/BACKLOG.md:2805`.

## 20/12 06:31 · sessao 658901ce1e71 · - · - · origem=Ronald (tmux)

- **Grade B1 — defeito do teste.** O dublê de vínculo omite `colaborador_id`, exigido pelo novo carregamento do dono. D5 está correto e conserva a prova das lâmpadas por ocorrência. `app/ponto/tests/test_atela_pergunta_sem_par.py:237-244,266-280`, `app/escala/utils.py:1435-1444`, `app/escala/models.py:1008`.
- **Modal O50 — defeito da fixture.** A fixture registra somente o ato, deixando vazio o texto corrente. A leitura composta vigente consulta esse texto e exige instante e texto para reconhecer uma resposta. A tela corretamente mostra espera. `app/ponto/tests/test_o50_celula_apos_desligamento.py:1381-1390`, `app/chamados/models.py:3050-3051,5150-5163`, `app/chamados/juizes.py:1745-1754`, `app/templates/chamados/partials/modal_fio.html:220-225,356-357`.
- D6 deve exigir a escrita do par pela porta `DecisaoPergunta.registrar(..., projecao=...)`, com dono travado e mesmo instante, preservando integralmente as asserções. `app/chamados/models.py:5328-5335`, `app/chamados/services/disputa_emissao.py:1700-1740`, `app/ponto/tests/test_o50_celula_apos_desligamento.py:1388-1394`. O resultado após a cura está [nao verificado].

Nenhum arquivo alterado.

## 20/12 06:31 · sessao 0d25663b6d14 · - · - · origem=Ronald (tmux)

### E2, lavra e R6

- **E2 — defeito do teste.** A fixture cria vínculo ativo sem células, e o regenerador adquire Empresa e Colaborador pelo nascimento. Os dois registros de trava são sentinelas sem trabalho em `on_commit`. O terceiro callback executa o E2. O teste deve continuar exigindo um único callback funcional e o teto de quatro consultas, excluindo especificamente os dois tipos de sentinela. O resultado após essa correção permanece [nao verificado]. `app/chamados/tests/test_jv1_volta2_lugar_e_ciclo.py:71-81,319-335`, `app/ponto/portas/celula.py:400-420,773-790`, `app/folha/export.py:582-618`, `app/chamados/services/trava_do_colaborador.py:34-84`.

- **Lavra — defeito do teste por dependência da forma textual.** O ternário preserva a condição, o argumento mantém o default vazio e a trilha continua registrando o motivo. D2 pode restaurar o `if/else` em `ler_insumos`, conservando a consulta independente de `lavra_pos` para o nascimento posterior à demissão. `app/ponto/tests/test_contract_competencia_lavrada.py:123-133`, `app/ponto/portas/celula.py:238,385-395,426-435,608-616`.

- **R6 — defeito do teste.** A releitura do vínculo entrega outra instância do mesmo colaborador. A identidade relevante é o PK. D4 conserva as asserções que verificam chamadas, datas e competências distintas. `app/ponto/tests/test_r6_dinheiro_acompanha_cadastro.py:89-106`, `app/ponto/portas/celula.py:355-365,414-420,624-629,1570-1581`.

Essas três correções preservam as regras vigentes de competência e dinheiro. Eliminar as travas do nascimento ordinário para satisfazer a contagem do E2 reabriria a concorrência que motivou a releitura do desligamento. O custo adicional de aquisição das travas durante a escrita existe, porém seu impacto medido está [nao verificado]. `app/docs/LEIS.md:160-161`, `app/ponto/portas/celula.py:179-197,400-441`.

O BACKLOG já destina a uma fila própria a concorrência da guarda da lavra e a empresa da instância na edição, enquanto a O10-D mantém aberta a fatia de tela. A O50 tem como primeiro objeto o gerador e reserva o passivo a ato posterior com DIFF e autorização própria. `app/docs/BACKLOG.md:2804-2805,1513`.

## 20/12 06:26 · sessao 656b184f40f4 · VINCULO-DE-HOJE-FORA-DO-CENSO · construtor · origem=Code

RESUMO: verde 0 | proximo: Code executar RED-CERTO, mutantes e suite | onde: app/core/tests/test_smoke_clique_painel_situacional_busca.py:207

**Construção concluída na cópia**, sobre a base `9a17b298bea3e9ad96396414280e10bf7ce81ec9`.

- D1–D2. A busca envia `q` ao servidor. A definição instalada pelo partial prevalece sobre a do dashboard, carregada anteriormente no cabeçalho. O filtro local por nome saiu. `app/templates/colaboradores/partials/painel_situacional.html:161,224,257`, `app/templates/core/dashboard2.html:28`.
- D3. O texto, o foco e o cursor são capturados antes da substituição do painel. Respostas superadas são descartadas e as sentinelas dos lotes pertencem ao painel substituído. `app/templates/colaboradores/partials/painel_situacional.html:180,313`.
- D4. Termos incompletos usam `palavras_do_nome` e `_so_digitos` do próprio juiz. `app/colaboradores/services/situacional.py:18,24`.
- D5. A linha registrada em `app/core/juizes.py:793`, os cartões e o paginador foram preservados. `app/templates/colaboradores/partials/painel_situacional.html:45`.

**Prova de construção.** `python3 -m py_compile` passou nos três arquivos Python. `git diff --check` não apontou erros. Suite, REDs e mutantes aguardam execução pelo Code. A tentativa adicional de verificar a sintaxe JavaScript encontrou `node` ausente no ambiente. [nao verificado] [nao verificado]

## RED-CERTO

| Decisão | Mutante | Teste que deve matá-lo | [nao verificado]
|---|---|---|
| D1 | Retirar `name="q"` | Busca por matrícula, CPF e nome deixa de entregar o recorte esperado. `app/core/tests/test_smoke_clique_painel_situacional_busca.py:207` |
| D2 | Restaurar `_qi`, `q` e a comparação com `data-nome` | As linhas encontradas pelo servidor ficam invisíveis. `app/core/tests/test_smoke_clique_painel_situacional_busca.py:218` |
| D3 | Retirar a atribuição `novaBusca.value=texto` | A primeira resposta apaga a segunda etapa digitada. `app/core/tests/test_smoke_clique_painel_situacional_busca.py:226` |
| D4 | Restaurar `if f_q:` | `da`, `a` e `de` cortam indevidamente o universo. `app/colaboradores/tests/test_lote_situacional_mesmo_recorte.py:119` |
| D5 | Apagar a linha `_selEmp/_emp` | Selo existente do registro de juízes. `app/core/tests/test_contract_juiz_tela.py:34` |

Resultados esperados dos REDs e mutantes **[nao verificado]**.

LEI-AKITA: origem=app/templates/colaboradores/partials/painel_situacional.html, testemunha=core.busca.qs_colaborador, RED=app/core/tests/test_smoke_clique_painel_situacional_busca.py, quem-mais-le=app/colaboradores/views.py:2759,2936 e app/templates/core/_posicao_volta.html:67,77 e app/templates/core/dashboard2.html:20, juizes novos=0, padrao=Single Source of Truth

## Diff

Quatro arquivos na cópia, incluindo o novo smoke. **279 inserções e 11 exclusões.**

```diff
diff --git a/app/colaboradores/services/situacional.py b/app/colaboradores/services/situacional.py
--- a/app/colaboradores/services/situacional.py
+++ b/app/colaboradores/services/situacional.py
@@ -15,13 +15,13 @@

 def filtrar_recorte(colabs_qs, *, f_empresa, f_praca, f_q):
     """Aplica os filtros SQL de empresa, praça e busca da tela e dos lotes."""
-    from core.busca import qs_colaborador
+    from core.busca import _so_digitos, palavras_do_nome, qs_colaborador

     if f_empresa.isdigit():
         colabs_qs = colabs_qs.filter(empresa_id=int(f_empresa))
     if f_praca.isdigit():
         colabs_qs = colabs_qs.filter(posto__praca_id=int(f_praca))
-    if f_q:
+    if f_q and (palavras_do_nome(f_q) or _so_digitos(f_q)):
         colabs_qs = colabs_qs.filter(pk__in=qs_colaborador(f_q).order_by().values('pk'))
     return colabs_qs
diff --git a/app/colaboradores/tests/test_lote_situacional_mesmo_recorte.py b/app/colaboradores/tests/test_lote_situacional_mesmo_recorte.py
--- a/app/colaboradores/tests/test_lote_situacional_mesmo_recorte.py
+++ b/app/colaboradores/tests/test_lote_situacional_mesmo_recorte.py
@@ -60,7 +60,7 @@
         # O termo 7321 casa por nome ou matrícula; CPF exige o número inteiro.
         cls.por_nome = criar(133, posto, 'ALVO 7321', 900133)
         cls.por_cpf = criar(134, posto, 'ALVO CPF', 900134, cpf='[cpf]')
-        criar(135, posto, 'FORA DA BUSCA', 900135)
+        cls.fora_busca = criar(135, posto, 'FORA DA BUSCA', 900135)
         # Casa por nome e cairia no último lote, mas está sem escala vigente.
         criar(136, posto, 'ZZ ALVO JOSÉ SEM ESCALA', 900136, com_escala=False)

@@ -116,6 +116,22 @@
     def test_busca_preserva_o_gate_de_operacao_na_tela_e_no_lote(self):
         self._assert_recorte({'q': 'jose alvo'}, self.alvos)

+    def test_termo_em_edicao_so_filtra_com_palavra_de_busca_ou_digito(self):
+        universo = [*self.alvos, self.fora_praca, self.fora_empresa,
+                    self.por_nome, self.por_cpf, self.fora_busca]
+        for filtros in ({}, {'q': 'da'}, {'q': 'a'}, {'q': 'de'}):
+            with self.subTest(filtros=filtros):
+                self._assert_recorte(filtros, universo)
+
+        # Um só dígito ainda busca por matrícula.
+        alvos = [c for c in self.alvos if '9' in str(c.matricula_hasner)]
+        esperados = sorted([*alvos, self.por_nome, self.por_cpf, self.fora_busca],
+                           key=lambda c: (c.nome, c.pk))
+        self._assert_recorte({'q': '9'}, esperados)
+        # O recorte cabe na primeira página, mas a porta do lote também filtra.
+        lote = self.client.get(self.url_lote, {'q': '9', 'offset': 0})
+        self.assertEqual(self._ids(lote), [c.pk for c in esperados])
+
     def test_lote_recusa_sem_acao_antes_de_consultar_colaborador(self):
         self.client.force_login(self.staff)
         with CaptureQueriesContext(connection) as consultas:
diff --git a/app/templates/colaboradores/partials/painel_situacional.html b/app/templates/colaboradores/partials/painel_situacional.html
--- a/app/templates/colaboradores/partials/painel_situacional.html
+++ b/app/templates/colaboradores/partials/painel_situacional.html
@@ -43,7 +43,6 @@
     var st=getSt();
     st=window.__psFifo(st); setSt(st);
     var _selEmp=document.querySelector("select[name='empresa_id']");var _emp=(_selEmp&&_selEmp.value)?(_selEmp.options[_selEmp.selectedIndex].text||"").trim().toLowerCase():"";
-    var _qi=document.getElementById('ps-q');var q=_qi?_qi.value.trim().toLowerCase():'';
     var tab=document.getElementById('tab-saude');
     if(tab){ Array.prototype.forEach.call(tab.querySelectorAll('tr.ps-row'),function(r){
       var ok=true;
@@ -54,7 +53,6 @@
       if(st.l24==1&&r.getAttribute('data-l24')!=='1')ok=false;
       if(st.geo==1&&r.getAttribute('data-geo')!=='vermelho')ok=false;
       if(st.plats&&st.plats.length&&st.plats.indexOf(r.getAttribute('data-plat'))===-1)ok=false;
-      if(q&&(r.getAttribute('data-nome')||'').indexOf(q)===-1)ok=false;
       r.setAttribute('data-filtered',ok?'0':'1');
     }); }
     var any=!!(st.push||st.login||st.leds.length); [nao verificado]
@@ -159,28 +157,37 @@
     window.__psPage+=d;
     window.__psPaginar();
   };
+  var pedidoPainel=0;
   /*PS_FILTER_PORT*/ window.filtrarPainelAninhado=function(){
     if(window.__psTimer)clearTimeout(window.__psTimer);
     window.__psTimer=setTimeout(function(){
       var root=document.querySelector('[data-ps-root]');
-      var corpo=root?root.parentElement:document.getElementById('painel-aninhado-corpo');
-      if(!corpo)return;
-      var qc=corpo.querySelector('form');
+      if(!root)return;
+      var corpo=root.parentElement;
+      var qc=root.querySelector('form');
       var params=new URLSearchParams();
-      var foco=null,ss=null,se=null,ae=document.activeElement;
       if(qc){
         qc.querySelectorAll('select, input').forEach(function(el){ if(el.name&&el.value!=='')params.set(el.name,el.value); });
         /* sticky praca: '' TEM que ir no GET (ausente = servidor recarrega a pref gravada e o select 'pula' de volta) */
         var _prSel=qc.querySelector("select[name='praca_id']"); params.set('praca_id', _prSel?_prSel.value:'');
-        if(ae&&ae.name&&qc.contains(ae)){ foco=ae.name; try{ss=ae.selectionStart;se=ae.selectionEnd;}catch(e){} }
       }
+      var pedido=++pedidoPainel;
       if(window.__psCtl){try{window.__psCtl.abort();}catch(e){}}
       window.__psCtl=(window.AbortController?new AbortController():null);
       var opt=window.__psCtl?{signal:window.__psCtl.signal}:{};
       fetch('/colaboradores/painel-situacional/?'+params.toString(),opt)
         .then(function(r){return r.text();})
         .then(function(h){
+          if(pedido!==pedidoPainel||!root.isConnected)return;
+          // A pessoa pode ter continuado digitando enquanto este GET respondia.
+          var foco=null,ss=null,se=null,ae=document.activeElement;
+          if(ae&&ae.name&&qc&&qc.contains(ae)){ foco=ae.name; try{ss=ae.selectionStart;se=ae.selectionEnd;}catch(e){} }
+          var busca=root.querySelector('#ps-q');
+          var texto=busca?busca.value:null;
+          // Os lotes antigos têm como alvo sentinelas deste root, removido na troca.
           corpo.innerHTML=h;
+          var novaBusca=corpo.querySelector('#ps-q');
+          if(novaBusca&&texto!==null)novaBusca.value=texto;
           if(window.htmx)try{htmx.process(corpo);}catch(e){}
           if(foco){ var nf=null; var f2=corpo.querySelector('form');
             if(f2)Array.prototype.some.call(f2.querySelectorAll('select, input'),function(el){ if(el.name===foco){nf=el;return true;} return false; });
@@ -247,7 +254,7 @@
       <option value="{{ pr.pk }}" {% if f_praca == pr.pk|stringformat:"s" %}selected{% endif %}>{{ pr.nome }}</option>
       {% endfor %}
     </select>
-    <input type="search" id="ps-q" value="{{ f_q }}" autocomplete="off" oninput="if(window.__painelFiltroApply)window.__painelFiltroApply()" placeholder="Buscar por nome/CPF/matricula"
+    <input type="search" id="ps-q" name="q" value="{{ f_q }}" autocomplete="off" oninput="if(window.filtrarPainelAninhado)filtrarPainelAninhado()" placeholder="Buscar por nome/CPF/matricula"
       style="padding:5px 10px;border-radius:6px;border:1px solid #cbd5e1;font-size:12px;flex:1;min-width:200px;">
   </form>
   <!-- Abas -->
diff --git a/app/core/tests/test_smoke_clique_painel_situacional_busca.py b/app/core/tests/test_smoke_clique_painel_situacional_busca.py
new file mode 100644
--- /dev/null
+++ b/app/core/tests/test_smoke_clique_painel_situacional_busca.py
@@ -0,0 +1,245 @@
+"""Busca digitada no situacional, nas duas portas de abertura do painel."""
+import json
+from datetime import time, timedelta
+from pathlib import Path
+from tempfile import TemporaryDirectory
+from urllib.parse import urlencode
+
+from django.contrib.auth.models import User
+from django.templatetags.static import static
+from django.test import TestCase, override_settings
+from django.urls import reverse
+from django.utils import timezone
+from django.utils.html import json_script
+from django.utils.translation import override
+from freezegun import freeze_time
+
+from colaboradores.models import Colaborador, Empresa, Posto, Praca
+from core.tests.smoke_processo import PRAZO_SMOKE_CHROMIUM_S, executa_com_prazo
+from core.tests.test_smoke_chromium import chromium, renderiza
+from core.tests.test_smoke_clique_feriado_vira_trabalho import CHROMIUM_JS, CSP_FICHA
+from escala.models import EscalaColaborador, TipoEscala
+
+
+SONDA = r"""
+<script>
+const {termos, corrida, urlTela, urlLote} = JSON.parse(document.getElementById('busca-smoke').textContent);
+const registra = medidas => window.smokeRegistra(JSON.stringify({pronto: true, ...medidas}));
+const raiz = () => document.querySelector('[data-ps-root]');
+const campo = () => raiz()?.querySelector('#ps-q');
+const recorte = () => new URLSearchParams(raiz()?.dataset.voltaFiltros).get('q');
+const linhas = () => [...(raiz()?.querySelectorAll('#tab-saude tr.ps-row') ?? [])];
+const ids = () => linhas().map(linha => linha.id);
+const visiveis = () => linhas().filter(linha => linha.getClientRects().length &&
+  getComputedStyle(linha).visibility === 'visible').map(linha => linha.id);
+const espera = async (condicao, prazo = 5000) => {
+  const fim = performance.now() + prazo;
+  while (!condicao() && performance.now() < fim) {
+    await new Promise(resolve => setTimeout(resolve, 15));
+  }
+  return Boolean(condicao());
+};
+const digita = texto => {
+  const input = campo();
+  input.focus();
+  input.value = texto;
+  input.setSelectionRange(texto.length, texto.length);
+  input.dispatchEvent(new Event('input', {bubbles: true}));
+};
+
+// As respostas são GETs reais do Client interceptados pelo CDP. Na corrida,
+// seguramos a entrega de dois fetches e o onload do lote, sem forjar HTML.
+let soltaPrimeira, soltaSegunda, soltaLote, alvoLote, statusLote, loteComLinhas;
+const pedidos = [];
+const fetchReal = window.fetch.bind(window);
+window.fetch = async (url, opcoes) => {
+  const rota = new URL(url, location.href);
+  const q = rota.searchParams.get('q') || '';
+  if (rota.pathname === urlTela) pedidos.push(q); [nao verificado]
+  const resposta = await fetchReal(url, opcoes);
+  if (corrida && rota.pathname === urlTela) {
+    if (q === termos[0] && !soltaPrimeira) {
+      await resposta.clone().text();
+      await new Promise(resolve => {soltaPrimeira = resolve;});
+    }
+    if (q === termos[1]) await new Promise(resolve => {soltaSegunda = resolve;});
+  }
+  return resposta;
+};
+document.body.addEventListener('htmx:beforeSend', evento => {
+  const detalhe = evento.detail;
+  const rota = new URL(detalhe.pathInfo.finalRequestPath, location.href);
+  if (!corrida || rota.pathname !== urlLote || rota.searchParams.get('q') !== termos[0]) return;
+  const xhr = detalhe.xhr;
+  const onload = xhr.onload;
+  alvoLote = detalhe.target;
+  xhr.onload = evento => {
+    statusLote = xhr.status;
+    loteComLinhas = xhr.responseText.includes('class="ps-row"');
+    soltaLote = () => onload.call(xhr, evento);
+  };
+});
+
+window.addEventListener('load', async () => {
+  const botao = document.getElementById('btn-painel-sit');
+  if (botao) botao.click(); // No dashboard, o painel abre por DOMContentLoaded.
+  const pronta = () => campo() && linhas()[0]?.hasAttribute('data-filtered');
+  if (!await espera(pronta)) return registra({motivo: 'Painel não abriu com linhas filtráveis'});
+
+  if (!corrida) {
+    const medidas = [];
+    for (const termo of termos) {
+      const anterior = raiz();
+      digita(termo);
+      const trocou = await espera(() => raiz() !== anterior && recorte() === termo && pronta());
+      medidas.push({termo, trocou, recorte: recorte(), ids: ids(), visiveis: visiveis(), [nao verificado]
+        texto: campo().value, foco: document.activeElement === campo()});
+    }
+    return registra({medidas, pedidos});
+  }
+
+  digita(termos[0]);
+  if (!await espera(() => soltaPrimeira)) return registra({motivo: 'Primeiro GET da busca ausente', pedidos});
+  // A segunda etapa é escrita no mesmo campo, enquanto a primeira resposta espera.
+  digita(termos[1]);
+  soltaPrimeira();
+  if (!await espera(() => recorte() === termos[0] && pronta())) {
+    return registra({motivo: 'Primeiro recorte não foi entregue', pedidos});
+  }
+  const aposPrimeira = {texto: campo().value, foco: document.activeElement === campo(),
+    cursor: campo().selectionStart};
+  if (aposPrimeira.texto !== termos[1]) {
+    return registra({aposPrimeira, pedidos, motivo: 'A primeira resposta apagou a segunda etapa da digitação'});
+  }
+  if (!await espera(() => soltaSegunda && soltaLote)) {
+    return registra({aposPrimeira, pedidos, motivo: 'Segundo GET ou lote antigo ausente'});
+  }
+  // O lote da busca anterior já respondeu, porém ainda não executou o swap.
+  soltaSegunda();
+  if (!await espera(() => recorte() === termos[1] && pronta())) {
+    return registra({aposPrimeira, pedidos, motivo: 'Recorte final não foi entregue'});
+  }
+  soltaLote();
+  registra({aposPrimeira, pedidos, statusLote, loteComLinhas, loteDesligado: !alvoLote.isConnected,
+    texto: campo().value, foco: document.activeElement === campo(), recorte: recorte(),
+    ids: ids(), visiveis: visiveis()});
+});
+</script>
+"""
+
+
+@freeze_time('2026-12-19 15:00:00Z')
+@override_settings(STATIC_ROOT=Path(__file__).resolve().parents[2] / 'static')
+class SmokeCliquePainelSituacionalBuscaTest(TestCase):
+    ABERTURAS = ('core:dashboard', 'core:painel_operacional')
+
+    @classmethod
+    def setUpTestData(cls):
+        cls.admin = User.objects.create(username='admin-smoke-situacional', is_staff=True, is_superuser=True)
+        empresa = Empresa.objects.create(razao_social='Empresa smoke situacional', ativa=True, em_rollout=True)
+        praca = Praca.objects.create(nome='Praca smoke situacional', cidade='Londrina', estado='PR')
+        cls.posto = Posto.objects.create(nome='Posto smoke situacional', empresa=empresa, praca=praca)
+        cls.escala = TipoEscala.objects.create(
+            codigo='SMOKE_SIT_12X36', descricao='Smoke situacional', tipo_ciclo='12x36',
+            hora_inicio=time(7), hora_fim=time(19), minutos_jornada=720)
+        cls.alvo = cls._criar(1, 'JOSÉ DA [nome]', 81751)
+        cls.homonima = cls._criar(2, '[nome] [nome]', 81752)
+        cls.outra = cls._criar(3, 'ANA [nome]', 81753)
+
+    @classmethod
+    def _criar(cls, numero, nome, matricula):
+        cpf = str([cpf] + numero)
+        usuario = User.objects.create_user(username=cpf)
+        colab = Colaborador.objects.create(
+            cpf=cpf, nome=nome, matricula_hasner=matricula, empresa=cls.posto.empresa,
+            posto=cls.posto, usuario=usuario, onboarding_completo=True, situacao='ativo')
+        hoje = timezone.localdate()
+        EscalaColaborador.objects.create(
+            colaborador=colab, posto=cls.posto, tipo_escala=cls.escala,
+            data_inicio=hoje - timedelta(days=30), data_ancora_colaborador=hoje, ativa=True)
+        return colab
+
+    def _medir(self, abertura, termos, *, corrida=False):
+        navegador = chromium()
+        self.assertIsNotNone(navegador, 'Chromium é obrigatório para medir a busca digitada')
+        self.client.force_login(self.admin)
+        url_tela = reverse('colaboradores:painel_situacional')
+        url_lote = reverse('colaboradores:painel_situacional_linhas')
+        pagina = self.client.get(reverse(abertura))
+        self.assertEqual(pagina.status_code, 200)
+        urls = [url_tela, reverse('colaboradores:disponibilidade'), reverse('colaboradores:pendencias_disputa')]
+        for termo in dict.fromkeys([*termos, '']):
+            params = [('periodo', '7d')]
+            if termo:
+                params.append(('q', termo))
+            params.append(('praca_id', ''))
+            qs = urlencode(params)
+            urls.append(f'{url_tela}?{qs}')
+            if corrida:
+                urls.append(f'{url_lote}?{qs}&offset=30')
+        if corrida:
+            urls.extend([f'{url_lote}?&offset=30', f'{url_lote}?offset=30'])
+        respostas = {}
+        with override('pt-br'):
+            for url in urls:
+                resposta = self.client.get(url)
+                self.assertEqual(resposta.status_code, 200, url)
+                respostas[url] = resposta.content.decode()
+
+        html = pagina.content.decode().replace(f'src="{static("pwa.js")}"', '', 1)
+        html = html.replace('<head>', '<head>' + CSP_FICHA, 1)
+        sonda = json_script({'termos': termos, 'corrida': corrida, 'urlTela': url_tela,
+                             'urlLote': url_lote}, 'busca-smoke') + SONDA
+        with TemporaryDirectory(prefix='smoke-situacional-busca-') as destino:
+            caminho = renderiza(html, destino, sonda=sonda)
+            respostas_path = Path(destino) / 'respostas.json'
+            respostas_path.write_text(json.dumps(respostas), encoding='utf-8')
+            processo = executa_com_prazo(
+                ['node', str(CHROMIUM_JS), navegador, caminho, '1366'

[truncado em 20000 de 22993 caracteres]

## 20/12 06:21 · sessao f6020568c5ab · SELOS-LENTOS-CENSO-300 · verificador · origem=Code

RESUMO: bloqueia 2 | fila 2 | proximo: corrigir D1, rodar M1, M2 e bateria integral na vez da VM | onde: bin/tests/test_codex_n_vagas.sh:213

## 1. Equivalência dos três shims — D1

| Shim | Base | Árvore atual |
|---|---|---|
| Git | Um `readlink` por descritor | Um `readlink -z` para todos |
| Python3 | Um `readlink` por descritor | Um `readlink -z` para todos |
| Docker | Um `readlink` por descritor | Um `readlink -z` para todos |

Os três preservam os padrões `*construtor.vaga*` e `*/vagas/vaga.*`, o prefixo da linha gravada e o arquivo de destino. (`bin/tests/test_codex_n_vagas.sh:210–219`, `:296–304`, diff x_1)

| Condição do descritor | Resultado |
|---|---|
| Alvo estável correspondente ao filtro | Ambos acusam. |
| Descritor desaparecido | Ambos descartam o descritor e podem acusar os seguintes. |
| Link com alvo inexistente | Ambos leem o destino textual, quando disponível. |
| Espaço ou quebra de linha interna | Ambos preservam o conteúdo. |
| Quebras de linha finais | O novo laço reproduz a remoção feita pela substituição de comando antiga. |
| Pipe interno, com `lastpipe` desabilitado | A enumeração anterior ao pipe preserva os descritores do shim. |

Referências da comparação acima: `bin/tests/test_codex_n_vagas.sh:212–217`, `:298–303`, diff x_1.

### BLOQUEIO 1 — `lastpipe` esconde descritor herdado

Com a opção Bash `lastpipe` ativa, o último elemento do pipeline pode executar no próprio shim. O descritor 0 passa temporariamente a apontar para o pipe enquanto `readlink` consulta `/proc/$$/fd/0`. (`bin/tests/test_codex_n_vagas.sh:213`, `:299`)

Reproduzi a perda com o arquivo existente `bin/codex_vagas.conf`, aberto somente para leitura. A leitura antiga mostrou seu caminho, a nova mostrou `pipe:[...]`, e o caminho original reapareceu após o pipeline. Reprodução do efeito usando um arquivo de vaga já provisionado:

```bash
bash -O lastpipe -c '
  exec 0<"$1"
  readlink /proc/$$/fd/0
  fds=(/proc/$$/fd/*)
  readlink -z -- "${fds[@]}" 2>/dev/null |
    while IFS= read -r -d "" l; do
      printf "%q\n" "$l"
    done
' _ "$VV/vaga.1"
```

Se a vaga estiver exclusivamente no fd 0, o filtro antigo acusa o vazamento e o novo pode perdê-lo. A sonda precisa manter os descritores originais do shim durante a leitura. (`bin/tests/test_codex_n_vagas.sh:212–217`, `:298–303`)

A ativação de `lastpipe` na VM é [nao verificado].

### BLOQUEIO 2 — limite de argumentos permite falso verde [nao verificado]

A chamada única introduz um limite agregado de argumentos. Se `exec` falhar por `E2BIG`, nenhum descritor será examinado, o consumidor receberá EOF e o shim continuará. O caso antigo ainda conseguia consultar cada descritor individualmente. (`bin/tests/test_codex_n_vagas.sh:213–219`, `:299–306`, diff x_1)

Reprodução isolada, somente leitura:

- Abrir um arquivo existente e duplicar seu descritor nos fds 10 a 6009.
- Limitar a pilha do processo de reprodução a 512 KiB.
- Executar uma leitura individual e, em seguida, a leitura agregada da árvore atual.

Resultado observado na cópia, com `bin/codex_vagas.conf` como alvo:

```text
antigo fd10: .../bin/codex_vagas.conf
descritores: 6004
registros recebidos da leitura agregada: 0
PIPESTATUS: 126 0 0
```

Com um arquivo de vaga como alvo, essa falha elimina a testemunha que `lease_fds` procura. O caso considera verde a ausência dos arquivos `fd_vaga.*`. (`bin/tests/test_codex_n_vagas.sh:715`)

A quantidade máxima de descritores herdados na VM é [nao verificado].

Os dois bloqueios são regressões reproduzíveis da sonda introduzida nesta volta. A ocorrência durante a bateria normal permanece [nao verificado].

## 2. Escopo e identidade do cache — D2

**Conforme no fluxo atual.**

- Cada lote inicia outro Bash, cria seu próprio diretório temporário, inicializa seu próprio repositório e declara seu próprio cache. (`bin/tests/test_codex_n_vagas.sh:111–125`, `:149`, `:183`, `:1439`)
- A chave é `":$1"`, preservando o conteúdo integral recebido. Conteúdo vazio, conteúdo composto por espaços e conteúdos com valores distintos têm entradas próprias. (`bin/tests/test_codex_n_vagas.sh:185–193`)
- O conteúdo vazio gera a árvore sem `bin/codex_vagas.conf`. (`bin/tests/test_codex_n_vagas.sh:188–192`)
- Cada publicação continua executando `commit-tree` e `update-ref`. (`bin/tests/test_codex_n_vagas.sh:195`)

O cache depende da permanência de `$T/vivo` durante o lote. As chamadas atuais respeitam essa condição. O identificador armazenado pressupõe que o objeto continua disponível nesse repositório. (`bin/tests/test_codex_n_vagas.sh:125`, `:149`, `:183–195`)

Não encontrei chamada de `_conf` em subshell. Os casos e mutantes executam suas funções no shell do respectivo lote, enquanto os subshells do wrapper são lançados por `_roda`, `_prende` e `_bg`. (`bin/tests/test_codex_n_vagas.sh:344–355`, `:860–865`, `:1282`, `:1300`, `:1424`)

Uma futura chamada em subshell herdaria uma cópia do cache, publicaria no mesmo repositório e perderia as novas entradas ao terminar. (`bin/tests/test_codex_n_vagas.sh:183–195`)

## 3. Falhas Git em `_conf`

A premissa de que a falha antiga derrubava automaticamente o caso não procede. O selo usa `set -uo pipefail`, e as chamadas intermediárias de Git já careciam de tratamento explícito de erro. (`bin/tests/test_codex_n_vagas.sh:25`, `:184–195`, diff x_1)

Na versão atual:

- Um identificador vazio pode ser atribuído ao cache.
- A leitura seguinte interpreta esse valor como ausência e refaz a árvore.
- `commit-tree` e `update-ref` continuam sujeitos a falha. [nao verificado]
- Diversos chamadores prosseguem sem verificar o retorno de `_conf`.

(`bin/tests/test_codex_n_vagas.sh:186–195`, `:402`, `:471–474`)

**Fila 1 — tratamento de falhas de publicação.** A ausência de verificação explícita já existia na base. Convém impedir que uma publicação malograda deixe o caso prosseguir com a referência anterior. (`bin/tests/test_codex_n_vagas.sh:195`, `:402`, `:471–474`)

## 4. Inventário e custo — D3

O diff fornecido contém três regiões modificadas, correspondentes ao cache e aos três shims. Nenhuma delas altera casos, tabela de mutantes, mensagens de falha ou prazos existentes. (`bin/tests/test_codex_n_vagas.sh:183–195`, `:210–219`, `:296–304`, diff x_1)

| Item | Árvore conferida |
|---|---:|
| Casos distintos | 57 |
| Mutantes | 88 |
| Lotes | 6 |
| Teto do selo na bateria de host | 300 s |

(`bin/tests/test_codex_n_vagas.sh:111–112`, `:1276–1279`, `:1303–1390`, `bin/suite_impacto_host.sh:19`, `bin/tests/test_suite_impacto.py:965`)

A cópia disponibilizada não contém `.git`. A comparação independente, byte a byte, contra o commit-base informado permanece [nao verificado]. A comparação possível foi feita pelo diff fornecido e pelo código presente. [nao verificado]

### Contagem estática de processos externos

| Operação | Base | Atual |
|---|---:|---:|
| `readlink` por shim com D descritores | D | 1 |
| Git por conf não vazio, árvore já armazenada | 5 | 2 |
| Git por conf vazio, árvore já armazenada | 3 | 2 |
| Comandos externos fixos por `_limpa_vagas`, com cache preenchido | 10 | 7 |

O último cálculo considera quatro `rm`, um `mkdir` e a publicação de N=2. Os comandos variáveis de espera e soltura ficam fora dessa contagem. (`bin/tests/test_codex_n_vagas.sh:184–201`, `:212–217`, `:298–303`, `:360–369`, `:391–402`)

Medição dinâmica da redução de processos e do tempo integral sob carga [nao verificado].

## 5. Quem lê os resultados

| Dado | Leitor e contrato |
|---|---|
| `fd_vaga.*` | `lease_fds` reprova pela existência de qualquer arquivo. A ordenação e a deduplicação servem ao diagnóstico. (`bin/tests/test_codex_n_vagas.sh:715`) |
| Limpeza de `fd_vaga.*` | `_limpa_vagas` remove os registros do cenário. (`bin/tests/test_codex_n_vagas.sh:402`) |
| Conf publicado | Wrapper lê o blob de `refs/heads/main`, extrai N e prazo da meta e valida os valores. (`bin/codex_pergunta.sh:615–624`) |
| N na autorização | Wrapper relê N sob a meta. (`bin/codex_pergunta.sh:1094–1106`) |
| Conf no orquestrador | `acorda.py` também lê o blob de main e exige um único N válido. (`bin/acorda.py:162–166`) |
| Veredito do selo | Pai confere resultados, identidade das unidades, inventário e mortes dos mutantes. (`bin/tests/test_codex_n_vagas.sh:1437–1471`) |
| Resultado da bateria | Executor de host decide pelo retorno do selo e distingue timeout. (`bin/suite_impacto_host.sh:47–67`) |
| Resultado da volta | `_roda_host` interpreta o retorno e o diagnóstico da bateria. (`bin/volta_intermediaria.sh:16–28`) |

Nenhum leitor de `fd_vaga.*` exige quantidade ou ordem de linhas. A gravação anterior ao `exec` é importante para testemunhar os descritores do shim. O pipeline atual continua síncrono, ressalvadas as perdas demonstradas nos dois bloqueios. (`bin/tests/test_codex_n_vagas.sh:213–219`, `:299–306`, `:715`)

## 6. Mordida dos mutantes

**M1:** injeta vazamentos reais nos três shims, usando os fds 0 e 9. A falha relatada corresponde exatamente à asserção de `lease_fds`. (`bin/tests/test_codex_n_vagas.sh:715`, mutante M1 do anexo x_2)

**M2:** força uma chave constante. A árvore inicial N=2 passa a ser reutilizada em publicações inválidas e no cenário sem conf, contrariando as recusas exigidas. (`bin/tests/test_codex_n_vagas.sh:185–198`, `:468–479`, mutante M2 do anexo x_2)

Os REDs relatados são coerentes com as respectivas mutações. Reexecução independente na VM [nao verificado].

**Fila 2 — granularidade da prova de equivalência.**

- M1 ainda morre se apenas um dos três shims detectar o vazamento. Também pode morrer pelo fd 9 enquanto perde o fd 0, como no bloqueio 1. (`bin/tests/test_codex_n_vagas.sh:715`, mutante M1 do anexo x_2)
- M1 injeta caminhos de vagas numeradas. Uma regressão limitada ao padrão `construtor.vaga` poderia sobreviver. (`bin/tests/test_codex_n_vagas.sh:216`, `:302`, mutante M1 do anexo x_2)
- Uma normalização indevida de espaços na chave poderia sobreviver aos casos atuais, cujos conteúdos são produzidos em formatos fixos. (`bin/tests/test_codex_n_vagas.sh:197`, `:468–474`)

## 7. Classes históricas de reprovação — D4 e MAO UNICA

| Classe | Veredito nesta volta |
|---|---|
| Selo sem mordida | **Bloqueia.** Há duas condições reproduzíveis de perda da testemunha. (`bin/tests/test_codex_n_vagas.sh:213`, `:299`, `:715`) |
| Desligamento por ambiente | **Bloqueio 1.** `_env` mantém a sonda habilitada, porém `lastpipe` pode prejudicar sua observação. (`bin/tests/test_codex_n_vagas.sh:213`, `:299`, `:338`) |
| Corrida entre processos | **Bloqueio 1.** A leitura pode coincidir com a substituição temporária do fd 0. (`bin/tests/test_codex_n_vagas.sh:213`, `:299`) |
| Segundo escritor | Nenhum novo publicador de main ou arquivo de testemunha identificado no diff. (`bin/tests/test_codex_n_vagas.sh:195`, `:216`, `:302`) |
| Comparação por forma | O cache utiliza conteúdo integral, e a prova final conserva a conferência dos resultados e identidades das unidades. (`bin/tests/test_codex_n_vagas.sh:185–193`, `:1453–1466`) |

## Conferência final

- `bash -n` passou na cópia. (`bin/tests/test_codex_n_vagas.sh:1`)
- Nenhum arquivo foi criado, editado ou apagado durante esta verificação.
- Bateria integral, M1 e M2 aguardam a vez da VM [nao verificado].

O bloqueio decorre exclusivamente das duas perdas de observação introduzidas em D1. (`bin/tests/test_codex_n_vagas.sh:213`, `:299`)

## 20/12 06:15 · sessao 24b2a4549a56 · SELOS-LENTOS-CENSO-300 · construtor · origem=Code

RESUMO: verde 0 | proximo: Code conferir os REDs e medir o selo integral | onde: bin/tests/test_codex_n_vagas.sh:183

## SELOS-LENTOS-CENSO-300 — nv1

### Decisões implementadas

- **D1.** Os três shims enumeram os descritores do próprio processo antes do pipe e executam um único `readlink -z`. Preservam o filtro, o formato e os arquivos de registro. A leitura consome todos os resultados disponíveis, inclusive quando um descritor desaparece. (`bin/tests/test_codex_n_vagas.sh:210`, `:296`)
- **D2.** Cache associativo indexado pelo conteúdo integral do conf, com prefixo que admite conteúdo vazio. Cada publicação executa `commit-tree` e `update-ref`. (`bin/tests/test_codex_n_vagas.sh:183-195`)
- **D3.** Conferência contra a base confirmou 57 casos distintos, 88 mutantes distintos e seis lotes. Casos, tabela e veredito são idênticos byte a byte. Teto de 300 s preservado. (`bin/tests/test_codex_n_vagas.sh:111-112`, `:419`, `bin/suite_impacto_host.sh:19`)
- **D4.** A sonda mantém sua habilitação em todas as chamadas do wrapper pelo `_env`. Nenhuma opção de desligamento introduzida. (`bin/tests/test_codex_n_vagas.sh:338`)

### Contagem de processos

Contagem estática das chamadas externas.

| Operação | Base | Final |
|---|---:|---:|
| `readlink` por shim, com D descritores enumerados | D | 1 |
| Git por `_conf` não vazio, com árvore em cache | 5 | 2 |
| Git por `_conf` vazio, com árvore em cache | 3 | 2 |
| Comandos externos fixos por `_limpa_vagas` | 10 | 7 |

A sonda passa de D substituições de comando para um pipe com dois processos, o `readlink` e o shell que filtra os resultados. (`bin/tests/test_codex_n_vagas.sh:212-217`, `:298-303`)

Cada limpeza executa quatro `rm`, um `mkdir` e a publicação de N=2, cuja árvore já foi armazenada pela publicação inicial. Os comandos variáveis de soltura e espera permanecem idênticos. (`bin/tests/test_codex_n_vagas.sh:198`, `:201`, `:360-369`, `:391-402`)

Contagem dinâmica de processos pelo `strace` bloqueada pelo sandbox. Tempo integral sob carga [nao verificado].

### Provas executadas

- `bash -n` e `git diff --check` passaram. Único arquivo modificado: `bin/tests/test_codex_n_vagas.sh:183`. Temporários das execuções removidos.
- `SO_CASOS='lease_fds vagas_n teto vagas1'` retornou **rc 3, zero falhas**, conforme o contrato da rodada isolada. (`bin/tests/test_codex_n_vagas.sh:1280-1284`)
- Bateria integral [nao verificado].

### M1 — descritor de vaga chega aos shims

Injeta descritores de duas vagas nos três shims, imediatamente antes da asserção existente.

Resultado observado: **rc 1, uma falha**, com `lease_fds: git/docker/python3 viram fd de vaga`, registrando ambas as vagas para cada shim. (`bin/tests/test_codex_n_vagas.sh:715`)

```diff
diff --git a/bin/tests/test_codex_n_vagas.sh b/bin/tests/test_codex_n_vagas.sh
--- a/bin/tests/test_codex_n_vagas.sh
+++ b/bin/tests/test_codex_n_vagas.sh
@@ -714,0 +715,3 @@
+  for l in git python3 docker; do
+    SHIM_FD="$T/fd_vaga" TESTE_DOCKER_ARGV="$T/docker_argv" "$T/fakebin/$l" --version 0<"$VV/vaga.1" 9<"$VV/vaga.2" >/dev/null
+  done
```

### M2 — cache ignora o conteúdo

Substitui a chave integral por uma constante, fazendo as publicações reutilizarem indevidamente a primeira árvore.

Resultado observado: **rc 1, 33 falhas** em `vagas_n`, incluindo `FALHA: vagas_n/'0': rc=0 (esperado 2)` e falhas no conf ausente. (`bin/tests/test_codex_n_vagas.sh:468-479`)

```diff
diff --git a/bin/tests/test_codex_n_vagas.sh b/bin/tests/test_codex_n_vagas.sh
--- a/bin/tests/test_codex_n_vagas.sh
+++ b/bin/tests/test_codex_n_vagas.sh
@@ -185 +185 @@
-  local b tb tr c chave=":$1"
+  local b tb tr c chave=":constante"
```

Ambos passaram em `git apply --check --recount --unidiff-zero`, foram executados e tiveram suas alterações revertidas na cópia. A certificação integral cabe ao Code e ao opus verificador. (`bin/tests/test_codex_n_vagas.sh:1442`)

**LEI-AKITA:** origem=bin/tests/test_codex_n_vagas.sh:183, testemunha=veredito do próprio selo, RED=M1 e M2, quem-mais-le=bin/suite_impacto_host.sh:47, juizes novos=0, padrao=n/a (instrumento).

## 20/12 06:10 · sessao 61c3bfd85f70 · CLOCK-INJECTION-RESTO · leitura · origem=Code

RESUMO: achado | proximo: medir os universos atingidos e injetar o relogio desde as bordas | onde: app/escala/folgas.py:561, app/colaboradores/services/vinculo.py:99, app/ponto/services/cartorio.py:2414

## 1. Triagem dos sítios

Os casos abaixo são entradas concretas deduzidas do código. A incidência e o prejuízo efetivo em produção estão [nao verificado].

- **`aplicar_folgas_em_lote` — SEM EFEITO.** O default que lê o relógio permanece (`app/escala/folgas.py:444,449`). O único chamador de produção, a confirmação do Plano de Folgas, injeta `agora` e `hoje` derivados do mesmo instante (`app/escala/views_plano_folgas.py:236-247`). Nenhum chamador de produção omite o argumento. O efeito residual no cartório está descrito abaixo.

- **`reparentar_folga` — ACHADO.** Permanece o default (`app/escala/folgas.py:520,561`). Omitem o dia o command `reparentar_folgas --apply` a cada item e o signal de criação/alteração de vigência do vínculo, pelo wrapper (`app/escala/management/commands/reparentar_folgas.py:26-34`, `app/escala/signals.py:185-204`, `app/escala/folgas.py:578-590`). A relavra também consulta o relógio (`app/escala/folgas.py:295`). Exemplo: empresa com corte 21, command iniciado em 20/10 às 23h59, folga manual de 20/10 presa no vínculo encerrado em 19/10, destino 12x36 com âncora 20/10 e célula gerada de trabalho. Após 00h00, a competência mudou e a migração entra em `so_rejulgar`, sem regenerar aquela célula. A leitura anterior à virada regeneraria o dia (`app/escala/folgas.py:299-314,564-574`, `app/escala/models.py:1388-1397,1441-1467`, `app/ponto/janelas.py:23-75`). Grava FK e pode deixar grade, ata e dinheiro divergentes (`app/ponto/portas/celula.py:345-364,465-470,572-581`).

- **`recusa_ancora_futura` — ACHADO.** Permanece o default (`app/escala/models.py:1085,1112-1119`). Omitem `hoje` o `julgar_vinculo`, que já leu o dia para o piso, e `corrigir_escala_retroativa`, que lê o dia na projeção e novamente na regeneração (`app/colaboradores/services/vinculo.py:99,162-165`, `app/colaboradores/management/commands/corrigir_escala_retroativa.py:67,185-189,227`). Exemplo: Salvar vínculo às 23h59 de 20/12, colaborador ativo com posto, 12x36, início 20/12 e âncora 21/12. Após 00h00, `max(hoje,data_inicio)` admite a âncora que seria recusada no instante inicial. Grava cadastro e permite regeneração, com efeito potencial no dinheiro (`app/colaboradores/services/vinculo.py:313-330,355-371`).

- **`escala_auto_executor` — ACHADO.** Permanecem os defaults de `inicio_do_efeito`, `aplicar_no_vinculo` e `desfazer` (`app/escala/services/escala_auto_executor.py:24-31,87-111,118-150`). O command `ajustar_escalas_auto` omite `hoje` na aplicação e no desfazimento. O DRY da mesma execução também lê o dia internamente, por vínculo (`app/escala/management/commands/ajustar_escalas_auto.py:39,58,95`, `app/escala/services/escala_auto.py:76-82,163-182`). Exemplo: empresa corte 21, 6x1 ativo elegível à proposta automática A7, `--apply --so-automaticas` com aval válido, DRY em 20/12 às 23h59 e aplicação em 21/12 às 00h00. O início calculado passa de 21/12 para 21/01. Vínculos do mesmo lote podem receber competências distintas (`app/escala/services/escala_auto.py:89-100`, `app/escala/services/escala_auto_executor.py:29-31,98-108`). Grava template, vínculo, células e histórico, alterando o previsto futuro (`app/escala/services/cadastro_tipo.py:425-448`, `app/escala/services/escala_auto_executor.py:103-113`).

- **`furos_diarios.apurar_colab` — SEM EFEITO do default.** Permanece `hoje=None` (`app/escala/services/furos_diarios.py:18-26`). Ambos os chamadores de produção injetam o dia. `apurar` usa seu relógio e `pos_vinculo` transmite `hoje+1`, incluindo o dia corrente deliberadamente (`app/escala/services/furos_diarios.py:65-67,98`, `app/colaboradores/services/pos_vinculo.py:62-89`). Há, contudo, **efeito no fluxo de `apurar`**. A seleção de colaboradores lê outro relógio (`app/escala/services/furos_diarios.py:81`, `app/colaboradores/queries.py:62-64`). Às 23h59 de 20/12, com vínculo terminando nesse dia e ata de trabalho com furo em 19/12, a seleção executada após 00h00 pode excluir o colaborador ativo que ainda não possui `FuroDiario`. A apuração deixa de gravá-lo (`app/escala/services/furos_diarios.py:88-108`). Afeta dado gravado e leitores operacionais (`app/ponto/portas/celula.py:1893-1904`, `app/ponto/services/deslogados.py:94-101`).

- **`vinculo.julgar_vinculo` — ACHADO.** Na cópia, a leitura é incondicional, sem parâmetro de relógio (`app/colaboradores/services/vinculo.py:90,99`). Chamadores: POST do vínculo, cuja leitura começa no juiz; régua de realocação, que já recebe ou obtém `hoje`; prévia e confirmação do chat, que recebem as datas da proposta; censo `--curar`, que já capturou o relógio na abertura do command (`app/colaboradores/views.py:466-478`, `app/escala/regua_defesa.py:307-314`, `app/escala/views.py:706,731-741`, `app/colaboradores/services/troca_pelo_chat.py:58,72-75`, `app/core/views_ia.py:957-975,1017-1034`, `app/ponto/management/commands/censo_fase_12x36.py:65-69,269,427-428`). O mesmo julgamento lê novamente na recusa da âncora e no impacto da troca. A entrada 12x36 descrita acima demonstra mudança de aceite. O executor ainda captura outro dia (`app/colaboradores/services/vinculo.py:162-171,224`, `app/escala/services/impacto_troca.py:22-42`). Efeito sobre cadastro e possível dinheiro.

- **`_copiar_folga_padrao` — ACHADO.** Leitura interna incondicional, sem parâmetro (`app/colaboradores/services/vinculo.py:180-195`). Os dois chamadores estão no executor, que já possui `_hoje` (`app/colaboradores/services/vinculo.py:224,314,330`). Exemplo: Salvar vínculo 6x1 sem folga semanal fixa às 23h59 de 30/11, calendário padrão indicando folga em 30/11 e sem lançamento manual. A cópia às 00h00 de 01/12 fotografa dezembro e janeiro, quando o relógio inicial determinaria novembro e dezembro. Pode omitir a folga de 30/11. Grava `FolgaDia`, modifica o trabalho previsto e pode repercutir no dinheiro (`app/escala/folgas.py:194-213,231-234`, `app/escala/models.py:1393-1397,1430-1467`, `app/ponto/portas/celula.py:567-581`).

- **`pos_vinculo.reconciliar_apos_vinculo` — ACHADO.** Leitura interna incondicional (`app/colaboradores/services/pos_vinculo.py:56,62-63`). Chamam o executor do vínculo, que já possui `_hoje`, a correção retroativa, que já leu o dia duas vezes, e Resolver dia, cujos vereditos capturam `agora` após a trava (`app/colaboradores/services/vinculo.py:224,373-374`, `app/colaboradores/management/commands/corrigir_escala_retroativa.py:67,227,238`, `app/ponto/views.py:3566-3578`, `app/ponto/services/veredito_celula.py:365-377`). Exemplo: correção retroativa iniciada às 23h59 de 20/12, vínculo sem fim e célula de trabalho de 21/12, turno 00h–06h, sem batidas. Se a regeneração terminar às 06h30 de 21/12, o pós-vínculo inclui e julga um dia adicional, podendo gravar seu `FuroDiario`. Com o relógio inicial esse dia estaria fora do ato (`app/colaboradores/services/pos_vinculo.py:62-92`, `app/ponto/services/cartorio.py:2460-2465`, `app/escala/services/furos_diarios.py:24-56`). Grava ata, cobrança, furos e trilha.

- **`cartorio.julgar_celula` — ACHADO.** Permanece `agora=None` com leitura interna (`app/ponto/services/cartorio.py:2406,2414-2415`). Omitem o relógio os signals de batida, ausência e justificativa, que julgam por dia e, na ausência, já calculam um teto civil (`app/ponto/signals.py:97-114,149-204`); o signal de chamado, que obtém o dia do fato (`app/chamados/signals.py:202-241`); Cobrar dia, que já leu `localdate` (`app/chamados/services/cobrar_dia.py:27-41`); a reescrita da célula, que já recebe `hoje` da regeneração/edição (`app/ponto/portas/celula.py:480-547,745-784`); o pós-vínculo, que já possui `hoje` (`app/colaboradores/services/pos_vinculo.py:62,80`); `cobrar_furos_sem_cobranca`, cujo `medir` já leu o dia (`app/ponto/services/furos_sem_cobranca.py:53,128`, `app/ponto/management/commands/cobrar_furos_sem_cobranca.py:18-30`); `rejulgar_ausencia_em_folga`, que leu o dia da janela (`app/ponto/management/commands/rejulgar_ausencia_em_folga.py:49-78`); e `curar_residuo_bug115`, que já possui `hoje` no command (`app/ponto/management/commands/curar_residuo_bug115.py:74,135-146`). A omissão em `_ctx_c2` é um ramo sem chamador de produção identificado, pois o chamador existente fornece o callback que captura e injeta `agora` (`app/chamados/reconciliador.py:895-901,1194`). **Caso concreto:** feriado cadastrado, célula de folga, vínculo vigente de 08h–18h, competência não lavrada e admin autorizado solicita Tornar dia de trabalho às 17h59min59s. A view injeta seu instante na edição, mas o rabo o perde. Às 18h00min01s o cartório admite julgamento que o instante original adiaria (`app/ponto/views.py:3640-3652`, `app/ponto/portas/celula.py:745-784,547`, `app/ponto/services/cartorio.py:2460-2465,2491`). Grava veredito, ata e insumos antes do recálculo mensal (`app/ponto/services/cartorio.py:2192-2227`, `app/ponto/portas/celula.py:572-581`).

### Outro relógio dentro do próprio cartório

Mesmo recebendo `agora`, o portão de afastamento consulta `afastado_na_batida(c)` sem dia, que acaba em `datetime.date.today()` (`app/ponto/services/cartorio.py:1585-1588`, `app/ponto/services/afastado_avisa.py:20-43`, `app/ponto/turnos.py:2857-2864`). Colaborador com situação ativa, ausência de afastamento encerrada em D, furo anterior elegível à cobrança. A lavra iniciada antes da virada de D pode emitir o chamado após a virada, quando o relógio do afastamento muda. O portão decide emissão e gravação de cobrança (`app/ponto/services/cartorio.py:2073-2121,2142-2169`). O fuso efetivo do processo de produção está [nao verificado].

## 2. Grupos com efeito

### A. Migração de folga

- **JA FAZ?** A regeneração já exige `hoje`, assim como a regeneração de futuras do cadastro. O Plano de Folgas injeta o relógio na borda (`app/ponto/portas/celula.py:140-169`, `app/ponto/services/cadastro_futuro.py:37-63`, `app/escala/views_plano_folgas.py:236-247`).
- **QUANTO AFETA?** Consultar `LogAuditoria` com ação `folga_migrada_de_vinculo` ao redor da virada do corte da empresa. Cruzar a migração com `FolgaDia`, vínculo de destino, `CelulaDia` gerada, resultado de `eh_dia_trabalho_calculado`, `DiaPago` e `FechamentoMensal`. Contar células divergentes e diferenças de rubricas, respeitando a guarda de lavra (`app/core/models.py:294-306`, `app/escala/folgas.py:564-574`, `app/escala/models.py:1430-1467`, `app/ponto/models.py:315-350,403-449`). Quantidade [nao verificado].
- **CABE NA ORIGEM?** Sim. Propagar o dia da operação de migração até o wrapper, signal e relavra. Arquivos `app/escala/folgas.py:295,520,578`, `app/escala/signals.py:185`, `app/escala/management/commands/reparentar_folgas.py:26`, `app/escala/views.py:651`.

### B. Cadastro do vínculo, âncora, cópia e pós-vínculo

- **JA FAZ?** O piso recebe dia explícito. O executor já reutiliza `_hoje` na regeneração e no suplemento de futuras. O pós-vínculo já injeta seu dia na apuração de furos (`app/colaboradores/services/vinculo.py:64-80,224,355-366`, `app/colaboradores/services/pos_vinculo.py:89-92`).
- **QUANTO AFETA?** Consultar três universos:
  - Criações e edições de vínculo próximas da meia-noite, em `HistoricoVinculo` e `LogAuditoria`. Comparar início, âncora, piso e impacto para D e D+1. Selecionar especialmente âncora D+1 com início até D (`app/colaboradores/models.py:565-584`, `app/colaboradores/services/vinculo.py:29-44,397-410`, `app/escala/models.py:1112-1119`).
  - Vínculos com calendário padrão copiado na virada mensal. Comparar calendário, fotografia e folgas manuais nos meses envolvidos, cruzando divergências com células e pagamentos (`app/escala/folgas.py:94-121,194-213`).
  - Auditoria `pos_vinculo` próxima da meia-noite, cruzada com janela reconciliada, decisões humanas e `FuroDiario` do dia adicional (`app/colaboradores/services/pos_vinculo.py:62-100`, `app/ponto/services/veredito_celula.py:532-534`).

  Quantidades, recusas ocorridas e instante inicial dos atos históricos [nao verificado].

- **CABE NA ORIGEM?** Sim. Um relógio por POST, confirmação do chat, consulta da régua ou execução do command, propagado até julgamento, executor, impacto, cópia, regeneração e pós-vínculo. Arquivos `app/colaboradores/views.py:466`, `app/colaboradores/services/vinculo.py:90,180,199`, `app/colaboradores/services/troca_pelo_chat.py:58,72`, `app/core/views_ia.py:965,1028`, `app/escala/regua_defesa.py:307`, `app/escala/services/impacto_troca.py:22`, `app/escala/models.py:1085`, `app/escala/folgas.py:162,295`, `app/ponto/management/commands/censo_fase_12x36.py:67,427`, `app/colaboradores/management/commands/corrigir_escala_retroativa.py:67,185,227`, `app/colaboradores/services/pos_vinculo.py:56`, `app/ponto/views.py:3566`, `app/ponto/services/veredito_celula.py:369`.

### C. Escala automática

- **JA FAZ?** Dentro de uma aplicação, o executor já transmite o mesmo `hoje` à definição do início, troca de vínculo e regeneração de futuras (`app/escala/services/escala_auto_executor.py:98-111`).
- **QUANTO AFETA?** Consultar `HistoricoVinculo` dos ajustes automáticos, agrupando por aval, empresa e data local de criação. Cruzar vigência efetivamente gravada com o início da próxima competência para D e D+1. Comparar também as propostas automáticas elegíveis nas duas datas e as células dos intervalos de vigência divergentes (`app/escala/services/escala_auto_executor.py:24-31,109-113`, `app/escala/services/escala_auto.py:163-192`, `app/colaboradores/models.py:548-584`). Instante inicial do command e quantidade atingida [nao verificado].
- **CABE NA ORIGEM?** Sim. Relógio único no `handle`, transmitido ao DRY, seleção do universo, aplicação e desfazimento. Arquivos `app/escala/management/commands/ajustar_escalas_auto.py:31,39,58,95`, `app/escala/services/escala_auto.py:76,163`, `app/escala/services/escala_auto_executor.py:24,87,118`, `app/colaboradores/queries.py:50`.

### D. Universo da apuração de furos

- **JA FAZ?** `apurar_colab` recebe o dia em todos os caminhos existentes. A seleção de colaboradores ainda possui relógio próprio (`app/escala/services/furos_diarios.py:65-98`, `app/colaboradores/queries.py:62`).
- **QUANTO AFETA?** Comparar os universos de colaboradores em operação para D e D+1. Selecionar vínculos que deixam de cobrir a data na virada, cruzando suas atas de trabalho e furos com a ausência ou divergência de `FuroDiario` (`app/escala/alimentacao.py:227-237`, `app/escala/services/furos_diarios.py:35-56,81-108`). Quantidade [nao verificado].
- **CABE NA ORIGEM?** Sim. O command captura o dia e o propaga para todas as empresas, incluindo a seleção do universo. Arquivos `app/escala/management/commands/apurar_furos_diarios.py:6-12`, `app/escala/services/furos_diarios.py:59,81`, `app/colaboradores/queries.py:50`.

### E. Cartório

- **JA FAZ?** A vigia de hora injeta `agora`. O cartório preserva o instante no adiamento por `on_commit`, transmite-o ao julgamento e à fábrica de perguntas. O juiz de encerramento verifica o turno (`app/ponto/services/vigia_de_hora.py:141-183`, `app/ponto/services/cartorio.py:2441,2491,1171,1338-1342`). O command do cartório ainda captura `hoje` e `agora` separadamente (`app/ponto/management/commands/processar_cartorio.py:40-41`).
- **QUANTO AFETA?** Cruzar `CelulaDia.editada_em`, `regenerada_em` e `julgada_em`, auditoria das edições, batidas e horários de término previsto. Selecionar atos atravessando o término do turno ou a meia-noite. Cruzar atas/vereditos, chamados emitidos e `DiaPago` da mesma data. Para afastamentos, selecionar mudanças de cobertura em D/D+1 e cruzar com furos elegíveis à emissão, sem chamado vivo (`app/ponto/portas/celula.py:745-765,1817-1838`, `app/escala/servico_jornada.py:97-102`, `app/ponto/turnos.py:2839-2864`, `app/ponto/services/cartorio.py:2073-2121`, `app/escala/services/leitor_celula.py:525-547`). Quantidade e diferença financeira [nao verificado].
- **CABE NA ORIGEM?** Sim. Propagar `agora` da operação original pelos escritores e signals até a lavra, usando o mesmo instante para o portão de afastamento. Arquivos `app/ponto/services/cartorio.py:1585,2406`, `app/ponto/services/afastado_avisa.py:20`, `app/ponto/signals.py:97`, `app/chamados/signals.py:202`, `app/ponto/registro_batida.py:171`, `app/api/views.py:503,659`, `app/ponto/portas/celula.py:480,663`, `app/colaboradores/services/pos_vinculo.py:56`, `app/chamados/services/cobrar_dia.py:16`, `app/ponto/services/furos_sem_cobranca.py:117`, `app/ponto/management/commands/cobrar_furos_sem_cobranca.py:18`, `app/ponto/management/commands/rejulgar_ausencia_em_folga.py:49`, `app/ponto/management/commands/curar_residuo_bug115.py:74`, `app/ponto/management/commands/processar_cartorio.py:40`.

## 3. Fecho

A cura cabe na L-128. Piso de cadastro, fotografia mensal e competência têm semântica civil expressa. Encerramento de jornada já possui juiz próprio (`app/colaboradores/services/vinculo.py:64-80,180-195`, `app/ponto/janelas.py:23-75`, `app/ponto/turnos.py:2001-2092`, anexo x_2:101-103).

leitores: `app/escala/folgas.py:295,449,561,574`; `app/escala/models.py:1112`; `app/colaboradores/services/vinculo.py:99,162,171,192,224`; `app/escala/services/impacto_troca.py:28`; `app/colaboradores/services/pos_vinculo.py:62,80,89`; `app/escala/services/escala_auto.py:81,171`; `app/escala/services/escala_auto_executor.py:29,98,127`; `app/escala/services/furos_diarios.py:25,66,81`; `app/colaboradores/queries.py:62`; `app/ponto/services/cartorio.py:1588,2414`; `app/ponto/turnos.py:2862`; `app/escala/services/leitor_celula.py:525`; `app/folha/export.py:338`.

escritores: `app/escala/folgas.py:209-213,564-569`; `app/colaboradores/services/vinculo.py:191,313-330,380,402-409`; `app/colaboradores/management/commands/corrigir_escala_retroativa.py:192-215`; `app/escala/services/cadastro_tipo.py:425-448`; `app/escala/services/escala_auto_executor.py:103-113`; `app/colaboradores/services/pos_vinculo.py:80,92,99`; `app/ponto/portas/celula.py:345-356,745-756,1817-1838,1893-1904`; `app/ponto/services/cartorio.py:2192-2227`; `app/ponto/services/dia_pago.py:394-395`.

perguntas de lei: 0 (anexo x_2:97-103).

## 20/12 06:10 · sessao 37a4466ef563 · SELOS-LENTOS-CENSO-300 · verificador · origem=Code

RESUMO: verde | proximo: colher perfil_n_vagas e conferir escopo do brief | onde: app/docs/RELATO.md:1118-1153

**A.** Substituída integralmente pela ORDEM-VIVA-1912-1012, em 19/12 às 10:12. Entrou a DIA no PRODUTO. Às 11:54, a MOTOR saiu. A SELOS-LENTOS conservou o topo e a precedência sobre toda vaga andável. (app/docs/BACKLOG.md:8-12,2023-2024)

**B. Conferência dos fatos**

- Saídas corretas: RECALCULO pousada, O317 encerrada às 19:49 e PETREA pousada às 20:07. (app/docs/RELATO.md:11098,11710; app/docs/BACKLOG.md:1813)
- Marcador, raias, PAREI e precedência conferem. Aplicação às 10:09 registrada. (app/docs/RELATO.md:1483-1493, cópia; app/docs/BACKLOG.md:8-12)
- A espera c1b pela g1b existia e foi revertida às 10:09. (app/docs/RELATO.md:1436,1483-1485, cópia)
- B3 já fechada às 01:28. A condição de pouso de qualquer volta está registrada na ESMERIL. O antigo PROXIMO literal [nao verificado]. (app/docs/BACKLOG.md:1197,2992)
- Restrições da LIMPEZA e REGISTRO preservadas. Cumprimento integral [nao verificado]. (app/docs/BACKLOG.md:2024)
- A pergunta da PIRAMIDE recebeu resposta às 19:45. EC141 aberta na cópia, situação atual [nao verificado]. (app/docs/RELATO.md:2,395,1901, cópia)
- Dial 2 preservado. (bin/codex_vagas.conf:1)

As mudanças posteriores preservam a prioridade da SELOS. Entretanto, os 323,5 s medidos hoje deixam sua meta pendente. (app/docs/BACKLOG.md:2024; app/docs/RELATO.md:1118)

**C.** Há remissão desatualizada: a LEITURA-LONGA-V2 cita a precedência da 1012 apontando para a 1005. O conteúdo da precedência é equivalente. (app/docs/CORTES.md:872, anexo)

**D.** A prioridade está autorizada. A abertura imediata do construtor tem condições:

- Perfil e brief ainda pendentes. (.claude/skills/fila-e-dossie/SKILL.md:16-35; app/docs/RELATO.md:1119-1153)
- O corte das 08:50 autorizou uma volta exclusivamente no selo do censo. A cura de `test_codex_n_vagas.sh` exige fundamento próprio de escopo. (app/docs/CORTES.md:809, cópia; CLAUDE.md:31-32)
- Rito pétreo, mão única, opus final e APROVA-DIFF continuam exigíveis. (CLAUDE.md:293-307)
- Recibo da 1012 apresentado com rc=0. Correspondência do hash ao laudo vivo [nao verificado]. (bin/disjuntor.py:3502-3531)

perguntas de lei: 0

_5492 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
