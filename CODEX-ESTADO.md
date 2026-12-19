# CODEX-ESTADO

> Ultima resposta processada: **19/12/2026 00:29** · publicado em **19/12/2026 00:30** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 19/12 00:29 · sessao 5795be962327 · PISTA-PESO · verificador · origem=Code

RESUMO: bloqueia 6 | fila 8 | proximo: corrigir os seis bloqueios e repetir os REDs | onde: bin/pista.sh:193

O pouso reduzido eliminou o ciclo `create/start`, retomou a execução anexada do predecessor e tornou indivisível a admissão ponderada. A principal regressão está na comunicação entre o servidor novo e o cliente que continuará rodando até B. `bin/pista_roda.sh:72-145`, `bin/suite.sh:505-511`.

## BLOQUEIO — 6

### B1. O diagnóstico de um abandono torna a pista inelegível

Intercalamento pela porta real:

1. Um executor morre conservando sua reserva.
2. `estado` informa o job em stdout e o diagnóstico em stderr.
3. `suite.sh` reúne os dois canais com `2>&1`. [nao verificado]
4. O parser encontra o diagnóstico fora da gramática e elimina a pista, mesmo que exista capacidade restante.

O mesmo acontece durante um cancelamento pendente. O caso13 verifica o rc de `estado`, mas deixa de exercitar o parser real do cliente. `bin/pista.sh:190-198`, `bin/suite.sh:505-511`, `bin/tests/test_pista_admissao.sh:480-486`.

**Correção mínima:** conservar a resposta ordinária de `estado` estritamente compatível e disponibilizar os motivos mediante `estado --diagnostico`. Exercitar a saída combinada pelo parser atual.

### B2. Falha comprovadamente anterior ao lançamento ainda pode prender peso

Um `pede` é aceito quando `$HOME/pista/repo` está indisponível. O `fetch` falha, `suite()` devolve corretamente 71, mas `limpa()` executa `git worktree prune` nesse mesmo repositório indisponível. A segunda falha impede publicar o rc. O peso fica reservado indefinidamente, embora nenhum container da suíte tenha sido lançado. O predecessor concluía 71 diretamente nesse caminho. `bin/pista_roda.sh:53-55,62-81,135-145`, `x_5_roda_atual.sh:49-50`.

Outra ocorrência é a abertura de `log` falhar antes do `Popen`. Essa abertura está fora do tratamento específico de falhas anteriores ao lançamento. `bin/pista_roda.sh:82-93,141-145`.

**Correção mínima:** distinguir preparação que chegou a tentar criar o worktree de preparação interrompida antes dessa etapa. Concluir infraestrutura quando houver prova de ausência de lançamento e de trabalho de limpeza pendente. Exercitar falhas simultâneas de `fetch` e `prune`, além da abertura do log.

### B3. A resposta de `estado` pode bloquear a admissão inteira

`estado` escreve diretamente nos canais de saída enquanto conserva `.admissao`. Com muitos pedidos abertos e um canal de saída congestionado, o `print` pode bloquear mantendo a exclusão. `ping`, `pede` e os executores passam a esperar atrás dessa consulta. `bin/pista.sh:33-36,185-200,283-290`, `bin/pista_roda.sh:121-134`.

O intercalamento é reproduzível em fixture com muitos abandonados e um leitor que deixa de drenar a saída. Os limites do cliente são 30 segundos para consultas e 60 segundos para pedidos. `bin/suite.sh:429,501-505`.

**Correção mínima:** recolher os dados necessários sob exclusão e emitir a resposta depois de soltá-la.

### B4. Regressão na porta de SHA e ID legados

O servidor anterior aceita SHA de sete a quarenta caracteres. O novo exige oito a quarenta. Uma chamada direta com sete caracteres passa de aceite para rc 64. O cliente ordinário fornece SHA completo, portanto sua expressão regular dispensa essa retirada da compatibilidade anterior. `x_4_servidor_atual.sh:12-27`, `bin/pista.sh:130-133`, `bin/suite.sh:665-672`.

Além disso, `estado` exclui todos os terminados com ID de sete caracteres, mesmo quando deveriam integrar os oito recibos mais recentes. `bin/pista.sh:189-200`.

**Correção mínima:** preservar a porta direta legada e estabelecer explicitamente a apresentação desses IDs em `estado`, considerando a gramática de oito caracteres do cliente. Uso efetivo de SHA7 nas pistas [nao verificado].

### B5. A prova da barreira de instalação e volta permanece incompleta

O caso16 demonstra que **um produtor antigo portando o descritor herdável** conserva a barreira antes de `mkdir`, durante `setsid` e durante `inspect`. Essa parte melhorou perante a c5. `bin/tests/test_pista_admissao.sh:697-725`.

Contudo, o descritor é introduzido diretamente pelo selo. A porta administrativa real verifica somente pedidos já publicados. Um produtor suspenso antes da publicação permanece invisível a essa verificação. `bin/tests/test_pista_admissao.sh:700-702`, `bin/pista.sh:259-278`.

Na volta, o selo não suspende um produtor novo antes da publicação. Inclusive, o pedido novo do caso16 é executado enquanto a trava simulada permanece exclusiva. `bin/tests/test_pista_admissao.sh:703-749`.

**Correção mínima:** identificar a contenção administrativa efetivamente disponível, provar que abrange todos os produtores e exercitar a volta com produtor novo ainda capaz de publicar. A alternativa de reinicialização descrita em `x_8_entrega_c6.md` exige comprovação operacional [nao verificado].

### B6. O selo pode sair verde sem executar caso algum [nao verificado]

Uma seleção inexistente, como `caso99`, faz todas as iterações executarem `continue`. O programa chega ao fim com sucesso sem executar nenhuma asserção. `bin/tests/test_pista_admissao.sh:752-762`.

Isso importa porque a entrega prevê execução individual dos casos para os mutantes.

**Correção mínima:** validar os nomes solicitados e recusar uma seleção vazia de casos.

## 1. Os sete bloqueios da c5

| Bloqueio de x_6 | Julgamento | Evidência |
|---|---|---|
| B1 — ordenação concorrente | **Fechado** | Identificação da cabeça, conferência de peso e reserva acontecem sob a mesma exclusão. `bin/pista.sh:174-182`, `bin/pista_roda.sh:121-134`. |
| B2 — recusa definitiva de criação | **Aberto na obrigação remanescente** | O mecanismo `rpc=create` saiu autorizado por x_2, seções 3 e 5. Persistem falhas comprovadamente anteriores ao lançamento que prendem reserva, conforme B2 deste laudo. `bin/pista_roda.sh:62-93,135-145`. |
| B3 — infraestrutura convertida em cancelamento | **Fechado** | Falha de `nproc` após aceite publica 71. `bin/pista_roda.sh:125-131`. |
| B4 — perda do log cancelado | **Fechado** | Captura direta antes e durante o run, preservada após remoção do container. `bin/pista_roda.sh:82-112`. |
| B5 — prune omitido na retomada | **Saiu com o escopo** | Recuperação automática retirada por x_2, seção 5. A limpeza ordinária executa e confere prune mesmo com a cópia ausente. `bin/pista_roda.sh:62-69`. |
| B6 — barreira de instalação | **Aberto** | Prova condicionada à contenção simulada, conforme B5 deste laudo. `bin/tests/test_pista_admissao.sh:697-749`. |
| B7 — cobertura perdida | **Fechado na parte remanescente** | Caso13 reúne três donos mortos, Docker lento e consultas concorrentes. A prova específica de `start` saiu autorizada por x_2, seção 3. `bin/tests/test_pista_admissao.sh:463-487`. |

## 2. Decisões da seção 6 de x_2

| Decisão | Julgamento | Evidência |
|---|---|---|
| D1 — preservar execução do predecessor | **Cumprida** | Imagem, argumentos, credenciais, montagens e log direto preservados. `bin/pista_roda.sh:34-112`. |
| D2 — publicação indivisível e ID exclusivo | **Cumprida** | Pasta temporária, dono, peso, ordem e publicação por rename, com colisões verificadas nas duas raízes. `bin/pista.sh:145-171`. |
| D3 — peso, FIFO e exclusão curta | **Parcial** | Admissão correta. A exclusão pode permanecer tomada durante a emissão de respostas. `bin/pista.sh:174-200`. |
| D4 — Docker, Git e limpeza fora da exclusão | **Parcial** | Operações externas corretamente situadas, mas prazo das consultas prejudicado por B3. `bin/pista_roda.sh:34-112,135-145`. |
| D5 — liberação somente comprovada | **Parcial** | Conservação diante de término incerto correta. Falhas definitivas anteriores ao lançamento ainda prendem reserva. `bin/pista_roda.sh:72-112,135-145`. |
| D6 — cancela coordenado com admissão | **Cumprida no escopo A** | Retirada da fila sob exclusão e conservação do peso em voo. `bin/pista.sh:240-256`. |
| D7 — histórico limitado e consultável | **Parcial** | Retenção e consulta histórica implementadas. Oito terminados exibidos excluem IDs legados. `bin/pista.sh:76-81,112-127,185-200`. |
| D8 — gramática do cliente | **Parcial** | Ping compatível. Diagnóstico de `estado` quebra o parser. `bin/pista.sh:193-198,283-288`, `bin/suite.sh:501-511`. |
| D9 — capacidade variável e falha de nproc | **Cumprida** | Consulta dentro da exclusão, recusa de peso impossível e conclusão 71 após aceite. `bin/pista.sh:84-91,145-147`, `bin/pista_roda.sh:125-132`. |
| D10 — instalação e volta | **Parcial** | Procedimento entregue e prova condicionada, conforme B5. `bin/tests/test_pista_admissao.sh:686-749`. |

**Decisões adicionais do brief x_7:**

- **D11 cumprida.** O ping conserva as posições antigas e a data final. `bin/pista.sh:283-288`.
- **D12 parcial.** Estados persistidos correspondem ao desenho, incluindo o contador `.ordem` explicado na entrega. O diagnóstico existe, mas compromete D8. `bin/pista.sh:157-170,193-198`.
- **D13 meta excedida e justificada.** Produção 464 linhas, selo 762 linhas. `bin/pista.sh:312`, `bin/pista_roda.sh:152`, `bin/tests/test_pista_admissao.sh:762`, `x_8_entrega_c6.md`.
- **D14 cumprida estruturalmente.** Consultas percorrem `runs`, e consultas por ID usam caminhos exatos em ambas as raízes. `bin/pista.sh:68-81,185-200`.

### O que pode emagrecer?

O desenho já eliminou o principal excesso, que era administrar separadamente `create`, `start` e recuperação automática. A publicação indivisível, a identificação do dono, a reserva persistida e a abertura dos recibos sob exclusão atendem diretamente ao contrato. `bin/pista.sh:50-65,145-182,203-237`.

Há três simplificações possíveis:

- Usar o relógio do próprio Python no lugar do subprocesso `date` sob exclusão. `bin/pista.sh:148-156`.
- Encerrar a varredura do prefixo de erros do log assim que encontrar os sessenta previstos. `bin/pista.sh:230-237`.
- Reavaliar se o contador global `.ordem` precisa sobreviver a todos os pedidos concluídos. A FIFO exige ordem relativa entre pedidos pendentes. A economia de substituir o contador por uma varredura adicional é [nao verificado]. `bin/pista.sh:103-104,157-158,174-182`.

A meta de linhas, por si, não constitui bloqueio segundo o brief x_7, D13.

## 3. Segurança da reserva e FIFO

**Capacidade constante:** não encontrei intercalamento de excesso de peso entre os produtores novos. A soma e a criação de `inicio` são indivisíveis. Dono morto continua contado e cancelamento em voo conserva a reserva. `bin/pista.sh:72-74,94-100,174-182,240-256`.

**Capacidade variável:** uma redução dos núcleos durante uma execução pode deixar o peso já reservado acima da capacidade nova. A admissão seguinte respeita a capacidade consultada. `bin/pista_roda.sh:125-132`.

**FIFO:** nenhum pedido publicado posteriormente pode entrar antes da cabeça. A ordem é a da publicação, inclusive na virada do ano. A chegada pela rede antes da publicação pode ter ordem diferente. `bin/pista.sh:145-182`.

**Pode parar indefinidamente? Sim.**

| Condição | Consequência |
|---|---|
| Dono morto na cabeça da fila | Bloqueia pedidos posteriores, mesmo leves. `bin/pista.sh:174-178`. |
| Dono morto em voo | Conserva peso. `bin/pista.sh:72-74,98-100`. |
| Run/inspect inconclusivo | Conserva peso e diagnóstico. `bin/pista_roda.sh:94-99,141-145`. |
| Limpeza recusada | Conserva a reserva. `bin/pista_roda.sh:62-69,135-145`. |
| Preparação ou comando externo bloqueado | O executor pode continuar vivo indefinidamente. `bin/pista_roda.sh:30-55,94-97`. |

O operador recebe o diagnóstico ao consultar `estado`. `espera` continua bloqueada e inexiste aviso ativo nesse caminho. Um executor vivo preso numa chamada externa aparece simplesmente como rodando. `bin/pista.sh:190-220`.

A conservação administrativa de reservas inconclusivas foi autorizada em x_2, seções 3 e 5. A intervenção real continua [nao verificado].

## 4. Exclusão e prazo

Nenhuma chamada de Docker, Git ou limpeza de worktree acontece sob `.admissao` no fluxo ordinário. A preparação e o prune usam `.prepara`. O kill é executado depois de soltar a admissão. `bin/pista_roda.sh:34-112,135-145`, `bin/pista.sh:240-256`.

Ainda existem fontes de demora sob a exclusão:

- Cada executor na fila consulta `nproc`, mesmo antes de descobrir se é a cabeça. Cada consulta pode consumir dois segundos. `bin/pista_roda.sh:121-134`, `bin/pista.sh:84-91`.
- `pede` chama `date` sem timeout e procura IDs disponíveis sucessivamente. `bin/pista.sh:145-156`.
- `estado` lê diagnósticos e emite respostas sob exclusão, conforme B3. `bin/pista.sh:185-200`.

O caso14 migra 5.566 recibos sintéticos e verifica nove pedidos, retenção e oito terminados. As latências reais com os 1,7 GB informados no aval, sob carga, estão [nao verificado]. `bin/tests/test_pista_admissao.sh:490-516`, `x_3_avais.txt:2`.

## 5. Resultado recebido pelos consumidores atuais

| Resultado do servidor | Tratamento atual |
|---|---|
| Verde, recibo completo e log coerente | Pode retornar 0. No pouso, depende do certificador. `bin/suite.sh:779-797`. |
| Vermelho, `FAILED`, testes executados e SHA comprovado | Retorna 1. `bin/suite.sh:799-802`. |
| Cancelado, rc 130 e texto `cancelado` | Acaba em infraestrutura 71 por falta do recibo esperado. `bin/pista.sh:249`, `bin/pista_roda.sh:108-109`, `bin/suite.sh:725-748,410`. |
| Infraestrutura conhecida, rc 71 | Interrompe a coleta e retorna infraestrutura. `bin/suite.sh:732-748,410`. |
| Reserva inconclusiva | A espera permanece aberta. `bin/pista.sh:203-220`. |

Existe também um término natural 137 sem OOM que pode virar 130 se `cancela` for chamado depois da saída do container e antes da leitura do marcador pelo executor. O marcador antecede a confirmação do kill. `bin/pista.sh:247-256`, `bin/pista_roda.sh:96-109`.

Essa ambiguidade causal pertence ao saldo do contrato integral do `cancela`, autorizado por x_2, seção 5.

Não encontrei caminho novo para certificar como verde um cancelamento concluído. O certificador exige identidade, SHA, rc zero, `oom=0`, camadas e prova da inteira. `bin/pista_certifica.sh:48-111`.

O leitor de impacto continua aceitando exclusivamente 0 e 1 no TSV. A publicação efetiva desses registros e a interpretação dos painéis estão [nao verificado]. `bin/suite_impacto_estado.py:45-57`.

## 6. Comparação com o par que roda hoje

| Aspecto | Comparação |
|---|---|
| CPU e memória | Mantidos `--cpus "$par"` e `--memory 6g`. `x_5_roda_atual.sh:58`, `bin/pista_roda.sh:84-85`. |
| Rede e credenciais | Mantidos `pista_net` e `env_pista` no host. `x_5_roda_atual.sh:58-59`, `bin/pista_roda.sh:85-86`. |
| Variáveis | Preservadas `REGUA_DB`, `PYTHONDONTWRITEBYTECODE` e as cinco variáveis `HASNER_*`. `x_5_roda_atual.sh:59-60`, `bin/pista_roda.sh:86-88`. |
| Montagens | App e staticfiles somente leitura preservados. `x_5_roda_atual.sh:61`, `bin/pista_roda.sh:89`. |
| Shm e ulimits | Ambos usam os padrões do Docker. `x_5_roda_atual.sh:58-63`, `bin/pista_roda.sh:84-91`. |
| Imagem | Novo executor usa o ID da imagem conferida. `bin/pista_roda.sh:39-51,90`. |
| Vagas | Saem `PISTA_VAGAS`, `.trava`, `.trava.N` e `vaga`. Mudança solicitada. `x_5_roda_atual.sh:25-35`, `bin/pista.sh:174-182`. |
| Processo destacado | `setsid nohup` passa a `start_new_session=True`. A imunidade explícita de `nohup` a SIGHUP desaparece. `x_4_servidor_atual.sh:26`, `bin/pista.sh:163-165`. |
| PID | O marcador `pid` é substituído por `dono` com PID, boot e instante inicial. `x_5_roda_atual.sh:9`, `bin/pista.sh:56-65,166-169`. |
| Log | Captura direta preservada. A pesquisa dos sessenta erros passa a percorrer o arquivo inteiro. `x_4_servidor_atual.sh:45-46`, `bin/pista.sh:230-237`. |
| Mensagens | Desaparece `imagem camadas local=... vm=...`. Falhas de preparação passam a diagnóstico de infraestrutura. `x_5_roda_atual.sh:38-54`, `bin/pista_roda.sh:34-81`. |
| Ping | Prefixo anterior preservado, pesos acrescentados e data repetida ao final. `bin/pista.sh:283-288`. |
| ID | Colisões evitadas, segundos incrementados quando necessário e SHA7 novo recusado. `bin/pista.sh:130-156`. |
| Cancela | Fila termina em 130 sob exclusão. Em voo, kill é tentativa e o executor conserva autoridade sobre a reserva. `bin/pista.sh:240-256`. |

O default remoto permanece oito, inclusive quando o cliente omite `--parallel`. `bin/pista.sh:134-139`, `bin/suite.sh:665`.

## 7. Instalação, arquivamento e volta

A pausa do ACORDA é efetiva para os produtores que consultam sua geração e trava. Ela não abrange automaticamente chamadas SSH diretas e produtores locais. `bin/pausar.sh:34-41,74-91`, `bin/acorda.py:218-245`, `bin/suite.sh:417-429`.

A inteira noturna do mapa executa `manage.py test` diretamente. Sua concorrência real com os pedidos ponderados está [nao verificado]. `bin/suite_impacto_mapa.py:476-482`.

**Arquivamento:** sob a exclusão e com produtores drenados, os movimentos não sobrescrevem destinos existentes. `espera` e `log` abrem o arquivo antes de soltar a exclusão, preservando a leitura após rename. `bin/pista.sh:112-127,203-237,263-274`.

**Volta:** a conferência prévia de colisões protege os movimentos. Uma interrupção durante a volta pode deixar o histórico dividido entre as duas raízes. Com a entrada fechada, é possível repetir a operação. `bin/pista.sh:263-274`.

O predecessor restaurado volta a usar IDs calculados pelo segundo e `mkdir -p`. Ele pode reutilizar um ID já existente, inclusive um segundo antecipado pelo servidor novo para evitar colisão. Nesse cenário pode truncar `roda.out` e substituir `pid` de um recibo restaurado. `x_4_servidor_atual.sh:24-27`, `x_5_roda_atual.sh:6-9`, `bin/pista.sh:148-156`.

## 8. Selo

A inspeção encontrou as seguintes lacunas adicionais:

- **Caso10:** exercita fetch recusado com prune bem-sucedido. Falha anterior ao lançamento combinada com limpeza indisponível permanece descoberta. `bin/tests/test_pista_admissao.sh:424-434`.
- **Caso11:** os dublês não fornecem as provas `AMBIENTE` nem exercitam o certificador real. O caso verifica a forma básica do recibo e a disponibilidade do log. `bin/tests/test_pista_admissao.sh:89-105,437-449`.
- **Caso13:** prova que as três consultas terminam perante inspect pausado, mas não que o cliente aceita seus resultados. B1 demonstra a diferença. `bin/tests/test_pista_admissao.sh:463-487`.
- **Caso16:** prova a exclusão herdável para o produtor antigo selecionado. Falta a prova de fechamento integral para a volta. `bin/tests/test_pista_admissao.sh:697-749`.

Os prazos de 15 segundos e a consulta de capacidade limitada a dois segundos podem causar oscilações numa máquina carregada. `ate()` também converte ausência de evento por prazo em `AssertionError`, portanto a classe da exceção sozinha é insuficiente para provar que um mutante caiu pela propriedade pretendida. `bin/tests/test_pista_admissao.sh:120-124,188-196`, `bin/pista.sh:84-91`.

A rotina `mata` usa pidfd e confere boot e instante inicial. A rotina `encerra` sinaliza qualquer processo cujo ambiente contenha o HOME temporário. Esse critério é seguro enquanto o HOME for exclusivo do fixture, condição cuja violação permitiria alcançar um processo externo. Ocorrência real [nao verificado]. `bin/tests/test_pista_admissao.sh:245-277`.

## 9. Compatibilidade SSH, Bash e Python

O cabeçalho permite execução pelo shell e carregamento por `runpy`. As chamadas remotas continuam interpretadas por `SSH_ORIGINAL_COMMAND`. O executor carrega o servidor instalado em `$HOME/pista/pista.sh`, o que exige troca consistente do par. `bin/pista.sh:1-6,20,259-301`, `bin/pista_roda.sh:1-6,17-23`.

As APIs de produção utilizadas exigem pelo menos Python 3.7, em particular `time.time_ns()` e `subprocess` com `text=True`. O selo usa adicionalmente `os.pidfd_open` e `signal.pidfd_send_signal`, disponíveis em Python 3.9 com suporte correspondente do kernel. `bin/pista.sh:86,157`, `bin/tests/test_pista_admissao.sh:247-251`.

A questão anterior de parsing de timestamp Docker deixou de existir nesse desenho, que consulta somente status, ExitCode e OOMKilled. `bin/pista_roda.sh:96-101`.

Comando forç

[truncado em 20000 de 22298 caracteres]

## 19/12 00:29 · sessao 23108f572166 · INTERVALO-PRE-ASSINALADO-CONTRATO · verificador · origem=Code

RESUMO: verde | proximo: liberar f4 e preparar contrato e REDs da f5 | onde: app/docs/PROMPTS.md:3700

### A. Conferência

- **365 dias:** 86+103+176, sendo 338 comparáveis e 27 pendentes. Confere. (`x_1_custo.txt:28-29,80-81,132-133`, conforme x_3).
- **2.853 dias:** 971+1.026+856. Diferença entre distribuições de 103.041,6 minutos de adicional noturno exportável. Confere. (`x_1_custo.txt:241,411,572`, conforme x_3).
- ESPELHO-ONLINE está na linha 699 da cópia e na 709 do vivo fornecido. O conteúdo coincide. A divergência de endereço é inócua. O corte autoriza o recálculo e seu encaminhamento ao DP. A escolha B está expressamente autorizada pelo novo aval. (`app/docs/CORTES.md:699`, `x_2_registros.md:2-3`, `x_1_aval.txt:2`).
- As linhas 3–4 do RELATO da cópia divergem das citadas. RELATO vivo, laudo original, hash efetivo, dados brutos e exportada intocada [nao verificado]. Isso impede certificar a entrega, sem impedir a construção autorizada.

### B. Execução

Cabe concluir o oráculo na f4, conservar as classes pendentes e implementar ambas as respostas na f5, com REDs próprios. A ordem respeita a autonomia da esteira. (`CLAUDE.md:193-203`, `x_2_registros.md:6,14`, `x_4_brief_do_construtor.md:6-17`).

Cabe retirar o contador adicional de execução da L-084, preservando a prova da decisão financeira única. (`app/ponto/tests/test_intervalo_nucleo_motor_f2.py:323-339`, `app/docs/CORTES.md:767`).

### C. Lei e autorização

**A correção de x_2 resolve o impedimento da v1.** O `!` integral de 10/12 autoriza o motor dentro do escopo da obra, sem lista de linhas. A resposta 1 inclui expressamente a recomposição do crédito. O escritor em `:2909-2929` pode transportar déficit e noturno da decisão do juiz na f5. (`x_5_comboio_literal.txt:1`, `x_1_aval.txt:2`, `x_2_registros.md:10-13`, `app/ponto/motor_calculo_v2.py:2909-2929`).

As duas respostas são compatíveis com as leis lidas:

- **R3:** crédito exclusivamente dos pares fechados, rotulado, sem saída presumida ou pagamento duplicado. (`app/docs/PROMPTS.md:1356-1358`).
- **L-031/L-032:** desconto cadastral incidente. A expressão «só pela flag» aplica-se ao intervalo não batido. O complemento posterior exige indenizar o déficit batido a menor independentemente da flag. (`app/docs/LEIS.md:79-82`).
- **L-097:** preservar trabalhado e noturno da cauda e classificar a HE conforme autorização. (`app/docs/LEIS.md:117`).
- **L-099:** pendências sem composição segura vão ao admin, com dono e motivo. (`app/docs/LEIS.md:124`).

A autorização técnica fecha. A execução continua condicionada a zero derivação própria da pausa no motor. (`app/docs/CORTES.md:767`).

### D. REDs mínimos da f5

Valores em minutos. Cadastro com B1 elegível quando indicado, sem prorrogação noturna. Nos casos abertos, a geometria deve estar confirmada pelo juiz.

| Resposta | Cadastro e batidas | Esperado |
|---|---|---|
| 1 | 07–19, pausa 12–13, E07 S14 E15, B1 | T360, I0, aberto |
| 1 | 07–19, devido 60, E07 S12 E12:20 S15 E16, gozo reconhecido de 20 | T460, I40 uma vez |
| 1 | 07–19, somente E07 | T0, aberto |
| 1 | 19–07, pausa 23–00, E19 S02 E03, B1 | T360, I0, noturno de relógio180, aberto |
| 2 | 19–07, duração 60, E19 S07 | T660, base660, noturno420, I0 |
| 2 | Mesmo cadastro, E19 S08, janela ligada, HE sem autorização | T720, base660, cauda60 pendente, noturno420, I0 |
| 2 | 22–05, duração 60, E22 S05 | T360, noturno360, I0 |

Fundamento dos valores (`app/docs/LEIS.md:79-86,117,154`, `app/docs/PROMPTS.md:1356-1358`, `x_1_aval.txt:2-3`).

Guarda adicional obrigatória para col749, cadastro 10:40–19, pausa 14–15, E11:08 E15:32 S16:59 E20:02. Enquanto pendente, T351, crédito zero e conflito contado uma vez. (`app/ponto/tests/test_bob_dia_pago_se_contradiz.py:221-232`).

**Pronto verificável** pela bateria L-114, sete casos c71, mapa com zero derivações próprias, identidade da decisão motor/oráculo, DIFF 10/11/12 por rubrica e dono, inteira e opus final. Execução dessas provas [nao verificado]. (`app/docs/LEIS.md:159`, `app/docs/CORTES.md:767`, `app/docs/PROMPTS.md:3700`).

**perguntas de lei: 0** (`x_1_aval.txt:2-3`, `x_5_comboio_literal.txt:1`).

## 19/12 00:25 · sessao 6453215faff9 · DIA-DA-BATIDA-JUIZ-UNICO · construtor · origem=Code

RESUMO: achado | proximo: Code certificar suite reduzida e mutante, seguido da verificacao Opus | onde: app/ponto/management/commands/reconciliar_fantasmas.py:69

## 1. Diff por função

| Sítio | Alteração |
|---|---|
| `_completude` | Restaurada exatamente a alimentação executável de x_2, com os quatro marcos de `ec.marcos_do_dia(d0)` e o pareamento do histórico apurável. Descrição atualizada e saldo B3 declarado. `app/ponto/management/commands/reconciliar_fantasmas.py:69-95` |
| `_completude._abre` | F3 preservada, passando `t.data_turno` a `_eh_abertura`. `app/ponto/management/commands/reconciliar_fantasmas.py:97-107` |
| `Command.handle` | Corpo preservado, incluindo os predicados de encerramento e as escritas. `app/ponto/management/commands/reconciliar_fantasmas.py:191-300` |
| `ParidadeMorfologiaTest.test_RED_diagnostico_usa_marcos_historicos_de_cada_turno` | Retirado para integrar o saldo B3 deste relatório. `app/ponto/tests/test_reconciliar_fantasmas_paridade.py:118-159` da base. |

**Imports órfãos deixados pela volta: zero.** Removidos `StringIO`, `freeze_time` e o import local substituído de `turnos_do_colab`. A conferência AST encontrou zero imports sem uso nos dois arquivos alterados. `app/ponto/tests/test_reconciliar_fantasmas_paridade.py:1-9`, `app/ponto/management/commands/reconciliar_fantasmas.py:76`.

B1 e B2 conservam a deduplicação por conjunto e o tratamento da entrada retratada. B4 e B4b conservam a consulta de competência entregue e a aquisição antecipada e ordenada das travas. `app/ponto/services/esmeril_espelho.py:185-207`, `app/ponto/management/commands/marcar_abandono_provisorio.py:73-101`.

`git diff --check` passou. Somente os dois arquivos solicitados apresentam alterações. [nao verificado]

## 2. Quem mais lê

| Leitor | Consumo |
|---|---|
| `Command.handle` | Transforma a resposta de `_completude` em detalhe legível. `app/ponto/management/commands/reconciliar_fantasmas.py:191-192` |
| `chamados/reconciliador.py` | Encaminha o conteúdo da ocorrência de retratação. `app/chamados/reconciliador.py:666-669` |
| `chamados/services/nota.py` | Persiste o conteúdo em `FollowupChamado`. `app/chamados/services/nota.py:75-108` |

O detalhe também integra o motivo, a ocorrência alternativa e a auditoria. A decisão de encerramento continua subordinada ao núcleo e à premissa do catálogo. `app/ponto/management/commands/reconciliar_fantasmas.py:229-244,260-300`.

Os leitores diretos em testes permanecem em `app/ponto/tests/test_completude_marcos_do_dia.py:50-99` e `app/ponto/tests/test_o247_retratada_fora_do_pareamento.py:123-136`.

## 3. Catracas — B isolada

Conferência executada pelos detectores AST existentes, sem importar Django, sobre 804 arquivos do universo de produção.

| Medida | Esperado em x_1 | Medido |
|---|---:|---:|
| J | 39 | 39 |
| P | 85 | 85 |
| E | 55 | 55 |
| Pareadores | 9 | 9 |
| Derivações de dia | 51 | 51 |
| B1 | 48 | 48 |
| B2 menos B1 | 121 | 121 |

Referências: `app/ponto/tests/test_contract_no_batida_date.py:410-456`, `app/core/medida_turno_do_par.py:335-453`, `app/core/tests/test_medida_turno_do_par.py:131-132,481-558,624-630`.

Zero sítios novos, zero registros obsoletos. Identidades, composição, critérios, ocorrências e `CLASSIFICAR` conferem com os registros existentes. `app/core/tests/test_medida_turno_do_par.py:133-412`.

## 4. LEI-AKITA e RED-CERTO

- Origem: `app/ponto/management/commands/reconciliar_fantasmas.py:69`.
- Testemunha: `ec.marcos_do_dia(d0)`, com autoridade em `app/escala/models.py:1245-1280`.
- RED: `test_sabado_reduzido_completo_pela_fonte_unica`. `app/ponto/tests/test_completude_marcos_do_dia.py:50-57`.
- Quem mais lê: censo da seção 2.
- Juízes novos: **0**. Reutilizado `parear_turnos`. `app/ponto/management/commands/reconciliar_fantasmas.py:76-95`.
- Padrão: juiz único, com saldo de alimentação histórica B3 registrado. `app/ponto/management/commands/reconciliar_fantasmas.py:74`.

O sábado do teste declara 08h–12h sem intervalo. A alimentação histórica recupera os marcos crus do template na ausência do mapa daquele dia, reintroduzindo a pausa de 12h–13h. `app/ponto/tests/test_completude_marcos_do_dia.py:25-42,50-57`, `app/ponto/turnos.py:1217-1224,1513-1523,1898-1899,1950-1961`.

O dado fornecido registra a falha desse RED no controle f17 e sua recuperação com `f17_b3`, cuja única falha passa a ser o caso histórico destinado ao saldo. `x_3_recorte_f17.txt:1,4`.

Execução da suíte final da f18 e certificação do mutante pelo Code [nao verificado]. [nao verificado]

### Mutante — reaplicar B3 da f17

O mutante elimina a alimentação pelos quatro marcos de `d0` e restaura a chamada histórica. Aplicabilidade conferida com `git apply --check` na raiz da cópia.

```diff
diff --git b/app/ponto/management/commands/reconciliar_fantasmas.py a/app/ponto/management/commands/reconciliar_fantasmas.py
index c2c83084d..829367799 100644
--- b/app/ponto/management/commands/reconciliar_fantasmas.py
+++ a/app/ponto/management/commands/reconciliar_fantasmas.py
@@ -67,32 +67,28 @@ def _parse_pendentes(s):
 
 
 def _completude(colab_id, ec, te, tem_int, d0):
-    """Recompute turno-aware via parear_turnos com marcos fixos de d0
-    (L1, ancorado na ENTRADA real) + guarda de morfologia (L2, escala).
+    """Recompute turno-aware via turnos_do_colab (L1, ancorado na ENTRADA real;
+    imune a chave-por-calendario) + guarda de morfologia (L2, escala).
     Janela = da abertura ate a proxima abertura; intervalo-volta e orfas-S do
     mesmo turno entram (preserva a contagem all-S do desenho inline anterior).
-    Saldo da obra (B3): historico por marcos de cada dia, dono MOTOR-LE-O-TURNO.
     Retorna (completo, marcos_str, esperado_s, n_saidas, motivo)."""
-    from ponto.turnos import batidas_apuraveis, parear_turnos
+    from ponto.turnos import turnos_do_colab
     # CLASSE D (censo-autoridades 27/07): esperado do DIA vem da FONTE UNICA
     # TipoEscala.marcos_do_dia (override sabado-reduzido etc.), nao do horario
     # cru — o cru exigia 2 saidas e fim padrao num dia de override sem
     # intervalo, e o fantasma nunca era reconhecido. `tem_int` do caller vira
     # fallback ignorado (mantido na assinatura pelos 2 call-sites).
     # F4-CELULA-3A: DNA congelado da celula; fallback template
-    _hi_d0, _hf_d0, _hii_d0, _hfi_d0 = ec.marcos_do_dia(d0)
+    _, _hf_d0, _, _ = ec.marcos_do_dia(d0)
     # F2-OPCAO-A (21/08): a autoridade agora consome o intervalo como batida
-    # INTERNA do turno (marcos de d0) — saida de TURNO esperada
+    # INTERNA do turno (marcos do historico) — saida de TURNO esperada
     # e' sempre 1; contar a S do intervalo como saida era morfologia do
     # pareamento cego. Falta da volta/saida final segue deixando o turno
     # ABERTO (0 saidas) = incompleto, nao toca.
     esp = 1
-    # O247 (L-025): o historico apuravel inteiro, inclusive a proxima abertura,
-    # pareado com os marcos fixos de d0.
-    bats = batidas_apuraveis(colab_id)
-    _mi_d0 = tuple(x for x in (_hii_d0, _hfi_d0) if x) or None
-    _mb_d0 = tuple(x for x in (_hi_d0, _hf_d0) if x) or None
-    turnos = parear_turnos(bats, marcos_intervalo=_mi_d0, marcos_borda=_mb_d0)
+    # O247 (L-025): o historico inteiro, inclusive a proxima abertura, pela
+    # porta que alimenta o juiz com DNA por dia, papel da ata e vinculos.
+    turnos = turnos_do_colab(colab_id, None, None)
 
     def _abre(t):
         if t.entrada is None:
```

## 5. Saldo B3 — caso de aceitação integral

**Dono:** MOTOR-LE-O-TURNO. Um sítio de alimentação e um RED pendente, retirados do escopo de aceitação desta fatia. `app/ponto/management/commands/reconciliar_fantasmas.py:69-95`, `app/ponto/tests/test_reconciliar_fantasmas_paridade.py:118-159` da base.

Para reintegrar o caso, os imports exclusivos do teste são: [nao verificado]

```python
from io import StringIO
from freezegun import freeze_time
```

Método integral de `ParidadeMorfologiaTest`, incluindo o decorador, conforme `app/ponto/tests/test_reconciliar_fantasmas_paridade.py:118-159` da base.

```python
    @freeze_time('2026-10-22 15:00:00')
    def test_RED_diagnostico_usa_marcos_historicos_de_cada_turno(self):
        from escala.models import CelulaDia
        from ponto.turnos import turnos_do_colab

        seg = datetime.date(2026, 10, 19)
        ter = seg + datetime.timedelta(days=1)
        qua = ter + datetime.timedelta(days=1)
        te = TipoEscala.objects.create(
            codigo='FANT_MARCOS_DIA', descricao='Marcos variaveis no historico',
            tipo_ciclo='6x1', hora_inicio=datetime.time(23), hora_fim=datetime.time(7),
            hora_inicio_intervalo=datetime.time(3), hora_fim_intervalo=datetime.time(4),
            minutos_jornada=420, folga_dia_semana='6',
        )
        c = self._colab('[cpf]', te, seg)
        ec = EscalaColaborador.objects.get(colaborador=c)
        for dia, hi, hf, hii, hfi in (
            (seg, '23:00', '07:00', '03:00', '04:00'),
            (ter, '13:00', '22:00', '17:00', '18:00'),
            (qua, '04:00', '10:30', '07:00', '08:00'),
        ):
            CelulaDia.objects.create(
                colaborador=c, data=dia, trabalha=True, origem='gerada', escala_geradora=ec,
                dna={'dna_versao': 1, 'marcos': {'hi': hi, 'hf': hf, 'hii': hii, 'hfi': hfi}},
            )
        e_seg, s_ter, e_qua, s_qua = Batida.objects.bulk_create([
            Batida(colaborador=c, tipo=tipo,
                   timestamp=timezone.make_aware(datetime.datetime.combine(dia, hora)))
            for dia, hora, tipo in (
                (seg, datetime.time(23), 'E'), (ter, datetime.time(7), 'S'),
                (qua, datetime.time(0, 50), 'E'), (qua, datetime.time(10, 30), 'S'),
            )
        ])
        # A entrada de quarta e de uma nova jornada: a terca nao cruza a
        # meia-noite. O pareamento com os marcos fixos de segunda a atribuia a terca.
        turnos = turnos_do_colab(c, seg, qua)
        self.assertEqual([(t.data_turno, t.entrada.pk, t.saida.pk) for t in turnos],
                         [(seg, e_seg.pk, s_ter.pk), (qua, e_qua.pk, s_qua.pk)])
        self._chamado(c, seg)
        out = StringIO()
        call_command('reconciliar_fantasmas', '--colab', c.pk, stdout=out)
        self.assertIn('2026-10-19 [E23:00 S07:00](ok)', out.getvalue())
```

O mutante de aceitação futura desse saldo é precisamente a restauração do pareamento por marcos fixos de `d0`, cuja falha está registrada em `x_3_recorte_f17.txt:4`.

Medição da terceira classe, minutos e impacto financeiro em produção [nao verificado].

Nenhum commit ou execução Django foi realizado. Perguntas de lei novas: zero. [nao verificado]

## 19/12 00:24 · sessao 90de17e8d866 · MOTOR-LE-O-TURNO · verificador · origem=Code

RESUMO: verde | proximo: liberar construtor n1k | onde: app/ponto/turnos.py:1458

**A. Aval**

- Conferem o dia 16/10, o vão de 180 min, a herança de 6 h, as L-085 e L-097 e os seis trechos do motor indicados no laudo. (`app/docs/LEIS.md:117-119`, `app/ponto/motor_calculo_v2.py:1562,1743,1820,1928,2663,3044`)
- x_2 corrige a divergência factual: a main medida tem HE zero nos dois dias. A candidata acrescenta 120 + 627 = 747 min indevidos. A correção sustenta a decisão de conservar o resultado e encaminhar ao DP. (`x_4_desenho.md:7-30`)
- Os 747 min são a decisão gravada. A nova pendência efetiva depende de reapuração [nao verificado]. A porta administrativa existente permite redecidir. (`app/ponto/portas/he.py:178-250`)
- x_8 informa o hash implantado e o corte INTERVALO-REFATORA-NO-JUIZ. A confirmação independente permanece [nao verificado], pois os registros da cópia são anteriores. Isso não altera a autorização de construção. (`x_8_prova_sem_produtor.md:11`, `app/docs/HANDOFF-SESSAO.md:3-7`)

**B. Cada ponto de x_9**

1. **N9 — respondido.** x_7 demonstra ausência das três configurações de janela entre os 248 colaboradores que cruzam. x_8 cobre 92.365/92.365 dias pelo pareador e demonstra ausência do quarto produtor, inclusive pelas pontas do dia inteiro. O diff informado entre n1h e n1i altera somente testes. Cabe transferir integralmente os quatro N9 para a bateria V3 pelo PRINCÍPIO 7b. (`x_7_janela_por_empresa.txt:3-10`, `x_8_prova_sem_produtor.md:2-10`, `app/ponto/motor_calculo_v2.py:1743-1795`, `CLAUDE.md:164-170`)

2. **Largura de D1 — respondida.** O envelope alcança potencialmente vãos superiores a 6 h. D3b declara essa redução restritiva e exige teste de 7 h. Dos 19 pares medidos, somente col879 é alcançado. Devem ser respeitadas as precondições de jornada cruzada e turno anterior efetivamente fechado. (`x_5_brief_do_construtor.md:19-24`, `x_8_prova_sem_produtor.md:7`, `app/ponto/turnos.py:224-240`, `.claude/skills/paradas-e-avais/SKILL.md:40-46`)

3. **test_x2 — respondido.** D5(c) agora determina a decomposição correta. Nos três subcasos, o pareador atribui o segundo par a D+1, pois o primeiro permanece pendente durante o laço. O controle D+2 permanece. O gabarito normativo D/D, 1.050 min e pertença financeira segue integralmente para a V3. (`app/ponto/turnos.py:1289-1294,1458-1469,1518-1542`, `app/ponto/tests/test_teto_vira_aviso.py:521-569`, `x_5_brief_do_construtor.md:24`)

**C. Leis**

Nenhuma oposição identificada. A redução pela classe, o motor intocado, a lista ao DP e o destino dos casos respeitam o aval e a autoridade única. Os demais portões continuam exigíveis. (`app/docs/LEIS.md:124,146`, `app/docs/PROMPTS.md:3497`, `CLAUDE.md:162-174,189-192`)

**D. Pronto**

Verificável pelo RED de conservação de col879, onze casos de origem, três domingos adicionais, vizinhos de D1, `test_x2`, N3/N4/N8, mutantes, suíte inteira e DIFF das competências 10–12, incluindo HE recusada e dobra devida. (`x_5_brief_do_construtor.md:24-29`, `app/ponto/tests/test_teto_vira_aviso.py:495-499,688-714`, `app/docs/LEIS.md:159`)

Execução, entrega efetiva ao DP e certificação financeira integral dos 10.019 dias sem leitura do motor [nao verificado]. São pendências anteriores ao pouso, sem impedir o construtor. (`x_8_prova_sem_produtor.md:2`, `CLAUDE.md:162-174`) [nao verificado]

perguntas de lei: 0

## 19/12 00:24 · sessao c61598e1008b · INTERVALO-PRE-ASSINALADO-CONTRATO · verificador · origem=Code

RESUMO: vermelho | proximo: conferir o ! do escritor do credito na proxima fatia; liberar o nucleo atual | onde: app/ponto/motor_calculo_v2.py:2909

### A. Conferência do aval

- **365 dias:** 86+103+176. Projeção completa em 338; pendentes 27. Confere. (`x_1_custo.txt:28-29,80-81,132-133`, conforme x_3).
- **2.853 dias:** 971+1.026+856. Confere. A diferença entre distribuições soma 103.041,6 minutos de adicional noturno exportável. (`x_1_custo.txt:241,411,572`, conforme x_3).
- ESPELHO-ONLINE-0312-1810 está na linha 699 da cópia e na 709 do vivo fornecido. O literal coincide. A divergência de endereço não muda a decisão. (`app/docs/CORTES.md:699`; `x_2_registros.md:2-3`).
- O corte determina o efeito do recálculo e seu encaminhamento ao DP. A escolha B vem do próprio x_1. (`app/docs/CORTES.md:699`; `x_1_aval.txt:2`).
- RELATO:3-4 vivo, laudo original no caminho citado, hash efetivo, dados brutos e exportada intocada [nao verificado]. A ausência dessas provas não invalida as escolhas, mas impede certificar a entrega.

### B. Ordem de execução

Cabe concluir o oráculo agora e aplicar as duas respostas na volta seguinte. A esteira pode avançar pelos itens independentes. (`CLAUDE.md:193-203`; `x_2_registros.md:6`; `x_4_brief_do_construtor.md:6-19`).

Retirar o teste de execução única da L-084, preservando o teste de decisão financeira única, respeita o escopo demonstrado. (`CLAUDE.md:31-32`; `app/ponto/tests/test_intervalo_nucleo_motor_f2.py:323-339`).

### C. Lei e impedimento

- **R3:** somente pares fechados, crédito rotulado, nenhuma saída presumida nem duplicação de pagamento. (`app/docs/PROMPTS.md:1356-1358`).
- **L-031/L-032:** desconto cadastral incidente; déficit batido a menor indenizado exatamente, independentemente da flag; flag fundamentada para não batido. (`app/docs/LEIS.md:79-82`).
- **L-097:** cauda integra trabalhado e noturno, preservada a classificação da HE. (`app/docs/LEIS.md:117`).
- **L-099:** os 27 pendentes precisam de dono e destino administrativo. (`app/docs/LEIS.md:124`).

**Impedimento da resposta 1:** o contexto financeiro é limpo após calcular o par (`app/ponto/motor_calculo_v2.py:2800-2814`). O crédito posterior chama `calcular_periodo` novamente e aproveita trabalhado, fora da janela e base HE, descartando déficit e noturno daquele cálculo (`app/ponto/motor_calculo_v2.py:2909-2929`). Alterar somente o juiz não basta.

A autorização desse trecho adicional para recompor as rubricas do crédito precisa ser demonstrada na próxima fatia. O corte vigente delimita a decisão da pausa e o brief atual exclui crédito aberto. (`app/docs/CORTES.md:767`; `app/docs/PROMPTS.md:3700`; `x_4_brief_do_construtor.md:10-11`). Isso muda o resultado da conferência integral, sem impedir o núcleo atual.

### D. Pronto e REDs mínimos

REDs sintéticos pela regra, em minutos, com B1 elegível quando indicado. Execução [nao verificado].

| Resposta | Cadastro e batidas | Esperado |
|---|---|---|
| 1 | 07–19, pausa fixa 12–13; E07 S14 E15; juiz confirma parcela fechada 07–14, B1 | T360, I0, aberto preservado. L-032, R3. |
| 1 | 07–19, devido 60; E07 S12 E12:20 S15 E16; juiz confirma parte fechada e gozo de 20 | T460, I40 uma única vez. L-031, R3. |
| 1 | 07–19; somente E07 | T0, aberto. R3. |
| 2 | 19–07, duração 60; E19 S07 | T660, base660, noturno de relógio420, I0. |
| 2 | Mesmo cadastro; E19 S08, janela ligada, HE sem autorização | T720, base660, cauda60 pendente, noturno de relógio420, I0. |
| 2 | 22–05, duração 60; E22 S05 | T360, noturno de relógio360, I0. |

Fundamento dos valores: `app/docs/LEIS.md:79-86,117`; `app/docs/PROMPTS.md:1356-1358`; `x_1_aval.txt:2-3`. Noturno sem prorrogação.

Acrescentar a guarda do conflito col749, sem crédito duplo; composição segura desse caso [nao verificado]. (`app/ponto/tests/test_bob_dia_pago_se_contradiz.py:221-232`).

O pronto é verificável pela bateria L-114, sete casos c71, mapa com zero derivações próprias da pausa, identidade motor/oráculo, DIFF 10/11/12 por rubrica e dono, inteira e opus final. (`app/docs/LEIS.md:159`; `app/docs/CORTES.md:767`; `app/docs/PROMPTS.md:3700`). Resultado dessas provas [nao verificado].

**perguntas de lei: 0** — as escolhas financeiras foram respondidas. Resta delimitar a autorização técnica do escritor do crédito. (`x_1_aval.txt:2-3`; `CLAUDE.md:31-32,199-203`).

## 19/12 00:24 · sessao 0d86a7b55a8e · B3-SOLTA-INSTAVEL · verificador · origem=Code

RESUMO: vermelho | proximo: devolver divergencias ao chat | onde: x_4_porta_nova.sh.txt:22

**A. Conferência do aval**

- Porta antiga e horários 21:32 e 17:08 conferem. Eram seis leituras consecutivas, separadas por 10 s. A espera antiga tinha prazo de quatro horas, com vencimento sem PAREI. `x_2_registros.md:2,21,25`, `x_3_porta_velha.txt:4-8`
- Carga 27/17/14, CADEIAS=6, duração exata da sombra e retorno efetivo do `rc_sem_colher` às 23:30 [nao verificado]. Isso não muda a decisão.
- `rc_sem_colher=0` significa ausência de pendências detectadas pelo juiz. `bin/rc_sem_colher.py:918-927`

**B. Escopo e PROIBIDO**

- Largada às 23:35 cumpre 00:30, segundo o registro. Teto e asserções preservados segundo o relato. Nenhum sinal de morte foi relatado. Substituir a espera da própria p8b preserva o objetivo autorizado. `x_2_registros.md:3-7`
- Conteúdo efetivamente substituído e ausência de largada duplicada [nao verificado]. Não altera o vermelho.
- **Bloqueio:** ambos os laços Codex admitem 360 tentativas, seis horas só de sleeps, e terminam sem PAREI. O verificador ainda pode bloquear indefinidamente no gate ou rodízio de slots, antes do timeout de execução. `x_4_porta_nova.sh.txt:22-23`, `x_5_volta_a10.sh.txt:25-26`, `bin/codex_pergunta.sh:1007-1037`
- O PRONTO permanece [nao verificado]. O lançamento foi registrado, mas a colheita e o pouso ainda precisam acontecer. `x_2_registros.md:6,20` [nao verificado]

**C. ESMERIL**

- O gatilho é o `rc=0` do pouso. A execução depende também da integridade da cópia, junção e carga. `x_5_volta_a10.sh.txt:8-21` [nao verificado]
- O glob aceita qualquer `pouso_*`, inclusive recibo antigo. Recibo ausente, ilegível ou escrito como `0` isolado impede o disparo. O formato real do futuro recibo [nao verificado]. `x_5_volta_a10.sh.txt:8-9`, `bin/acorda.py:81-82`
- Junção recusada registra rc 5. Falha no `cd`, travamento do Git ou Docker, morte da máquina ou falha de escrita do recibo podem deixar a cadeia muda. `x_5_volta_a10.sh.txt:4-7,14-19`

**D. Lei viva**

- L-004 exige cumprimento literal. L-078 condena espera longa presa à sessão. L-074 preserva o veredito pelo rc do processo. `app/docs/LEIS.md:62,103,107`
- A espera única rege a sessão. O processo destacado com recibo atende ao rito posterior. `CLAUDE.md:251-266`, `.claude/skills/raias-e-pouso/SKILL.md:58-65`
- MUTANTE-SO-NO-FIM admite os três mutantes na cadeia final anunciada. ESMERIL-ANDA deve ser lida junto da dependência posterior expressa no aval atual. `app/docs/CORTES.md:720,711`, `x_1_aval.txt:4`

perguntas de lei: 0

## 19/12 00:05 · sessao 368020ce5fba · MOTOR-LE-O-TURNO · verificador · origem=Code

RESUMO: vermelho | proximo: corrigir D5(c) e completar a prova dos N9 | onde: app/ponto/turnos.py:1289

**A. Aval**

- Conferem o dia 16/10, o vão de 180 min, a herança de 6 h, as L-085 e L-097 e os seis trechos do motor citados no laudo. (`app/docs/LEIS.md:117-119`, `app/ponto/motor_calculo_v2.py:1562,1743,1820,1928,2663,3044`)
- x_2 corrige a divergência factual. A main medida tem HE zero nos dois dias. A candidata acrescenta 120 + 627 = 747 min indevidos. A correção sustenta a decisão do aval. (`x_4_desenho.md:7-30`)
- Os 747 min são a quantidade gravada na decisão. A nova pendência efetiva depende da reapuração administrativa e está [nao verificado]. A porta existente comporta a redecisão. (`app/ponto/portas/he.py:178-250`)
- O hash implantado e o corte INTERVALO-REFATORA-NO-JUIZ-1812-1615 estão [nao verificado]. Isso impede certificar a versão implantada, sem alterar o destino do caso medido.

**B. Respostas aos três pontos de x_9**

1. **N9 — parcialmente respondido.** x_7 demonstra ausência das três configurações de janela entre os 248 colaboradores que cruzam. x_8 demonstra zero dos 19 pares com ambas as pontas afastadas pela L-084. Entretanto, o motor também julga as pontas extremas do **dia inteiro**, e o censo pertence à n1h. A ausência desse produtor na n1i permanece [nao verificado]. Os testes usam banco de teste e portas reais. Sua retirada ainda exige essa prova. (`x_7_janela_por_empresa.txt:3-10`, `x_8_prova_sem_produtor.md:2-8`, `app/ponto/motor_calculo_v2.py:1743-1795`, `app/ponto/tests/test_teto_vira_aviso.py:762-826`)

2. **Largura de D1 — respondida.** D3b declara a redução restritiva, inclusive no vão de sete horas. Somente col879 é alcançado nos 19 pares medidos. Cabe na PARADA 5 como redução da fatia, preservada a obrigação de registrar o saldo. D1 deve respeitar as precondições do envelope da véspera. (`x_5_brief_do_construtor.md:19-24`, `x_8_prova_sem_produtor.md:7-8`, `app/ponto/turnos.py:224-240`, `.claude/skills/paradas-e-avais/SKILL.md:40-46`)

3. **test_x2 — não respondido.** O primeiro par de 870 min excede 732 e permanece aberto até a materialização final. `_vespera` encontra esse aberto e devolve `None`. O segundo par de 180 min recebe D+1. D1 conserva precisamente esse caminho, enquanto o teste exige D/D e 1.050 min em D. D5(c) mantém a divergência. É necessário aplicar a decomposição prevista em x_4, preservando o caso normativo na V3. (`app/ponto/turnos.py:1289-1294,1450-1469,1518-1542`, `app/ponto/tests/test_teto_vira_aviso.py:539-569`)

**C. Leis**

O motor intocado e a lista ao DP cabem no aval. O PRINCÍPIO 7b bloqueia regressões comprovadas, exige demonstrar ausência de produtor e cumprir o PRONTO. A retirada dos N9 permanece condicionada a essa demonstração. A lei escrita resolve a questão. (`CLAUDE.md:162-174,189-192`, `app/docs/LEIS.md:124,146`)

**D. Pronto**

Verificável pelo RED de conservação de col879, onze casos de origem, três domingos adicionais, `test_x2`, controles, mutantes K1–K4, suíte inteira e DIFF das competências 10–12, incluindo HE recusada e dobra devida. O DIFF mede impacto. A bateria certifica pela regra. (`x_5_brief_do_construtor.md:24-29`, `app/ponto/tests/test_teto_vira_aviso.py:495-499,688-714`, `app/docs/LEIS.md:159`)

Execução e certificação final [nao verificado].

perguntas de lei: 0

## 19/12 00:03 · sessao 706cba5e19e4 · DIA-DA-BATIDA-JUIZ-UNICO · leitura · origem=Code

RESUMO: bloqueia 1 | proximo: reduzir o escopo da f18, medir a terceira classe e conferir os portões do pouso | onde: app/ponto/turnos.py:1218

**DECIDIDO PELA LEI — PRINCÍPIO e PARADA 3: opção B como recorte de código da f18, com registro explícito do saldo B3.** A liberação do pouso depende da medida ainda faltante e da certificação do escopo reduzido. A eventual cura compartilhada do juiz pertence à MOTOR-LE-O-TURNO. `CLAUDE.md:162-178,214-238`, `app/docs/CORTES.md:706`, `app/docs/BACKLOG.md:2538`.

## 1. Alcance da opção A sobre a folha

| Caminho | Alimentação e consumo |
|---|---|
| Motor — `turnos_via_autoridade` | Consulta `marcos_dna_periodo`, chama `parear_turnos` e transforma a resposta em períodos calculáveis. `app/ponto/motor_calculo_v2.py:515-554,578-579` |
| Motor — `_turnos_do_juiz` | Consulta `marcos_dna_periodo` e chama `turnos_de_batidas`, que chama `parear_turnos`. `app/ponto/motor_calculo_v2.py:970-998`, `app/ponto/turnos.py:1526-1544` |
| Juiz histórico | `_carregar_dias_das_batidas` alimenta `_turnos_do_colab_puro`, que chama o mesmo pareador. `app/ponto/turnos.py:3222-3226,1950-1961` |
| Fechamento | Calcula pelas fatias dos vínculos e consulta o juiz histórico. Grava horas, rubricas e turnos abertos. `app/ponto/services/fechamento.py:350-418,603-610,1215-1278,1417-1437` |
| Export | Lê o fechamento gravado e considera turnos abertos nas retenções. `app/folha/export.py:830-849,945-951,1096-1101` |

**Sim, A pode modificar dinheiro sem editar uma linha do motor.** A terceira classe demonstra precisamente esse alcance. `app/escala/utils.py:36-39,104-109`, `app/ponto/turnos.py:1217-1224`.

Contraexemplo pela regra:

- DNA congelado declara 08h–12h, sem pausa.
- Template declara 09h–18h, com pausa 12h–13h.
- Batidas E08h e S12h01, sem papel da ata que determine suas bordas.

O mapa histórico já contém `(08h, 12h, None, None)`. `_ivm_de` recupera indevidamente a pausa do template. A S12h01 pode ser absorvida como interna pelo empate entre distâncias. A cura pode convertê-la em saída externa, produzindo um turno fechado onde antes havia um aberto. `app/escala/utils.py:104-109`, `app/ponto/turnos.py:1217-1224,1363-1383`.

O adaptador entrega períodos diferentes ao motor, que retorna antecipadamente quando falta a saída. `app/ponto/adaptador_motor.py:61-81`, `app/ponto/motor_calculo_v2.py:3044-3094`.

| Classe | Alcance potencial da cura |
|---|---|
| Sem célula | Alimentação pelos marcos do vínculo dono. |
| Célula com marcos nulos | Distinção entre previsão do template e ausência de pausa declarada. |
| Célula com marcos, sem pausa declarada | Mudança direta no consumo do mapa que o motor já recebe. |

As três autoridades estão em `app/escala/alimentacao.py:240-259`, `app/escala/models.py:1245-1355` e `app/ponto/turnos.py:1217-1224`.

Valor financeiro efetivamente afetado nas três competências [nao verificado].

## 2. O que a opção B realmente devolve

O mutante `f17_b3` do anexo x_4 restaura três elementos da alimentação anterior:

- Importação de `batidas_apuraveis` e `parear_turnos`.
- Leitura dos quatro marcos de `ec.marcos_do_dia(d0)`.
- Pareamento do histórico inteiro com bordas e pausa fixas de `d0`.

Sítio da reversão: `app/ponto/management/commands/reconciliar_fantasmas.py:69-91`.

O resultado raspado já demonstra a consequência:

| Recorte | Resultado |
|---|---|
| Controle f17 | 100/101 verdes. Falha o sábado reduzido. |
| Mutante f17_b3 | 100/101 verdes. Sábado recuperado. Falha o RED do diagnóstico histórico. |

`x_5_recorte_f17.txt:1,4` (anexo), `app/ponto/tests/test_completude_marcos_do_dia.py:50-57`, `app/ponto/tests/test_reconciliar_fantasmas_paridade.py:119-159`.

### Identidade com a main

A reversão isolada de B3 recupera a alimentação da f16. **Identidade integral com a main [nao verificado].**

Há uma alteração anterior, pertencente à F3, que sobrevive à reversão: `_abre` passa `t.data_turno` obrigatoriamente a `_eh_abertura`. Essa alteração é exercitada pelo R4 da madrugada. `app/ponto/management/commands/reconciliar_fantasmas.py:93-103`, `app/escala/utils.py:174-205`, `app/ponto/tests/test_completude_marcos_do_dia.py:70-99`.

Para retirar também esse sítio da F3, seria necessário recuperar o texto anterior destes arquivos:

- `app/escala/utils.py:174-205`.
- `app/ponto/management/commands/reconciliar_fantasmas.py:93-103`.
- `app/escala/tests/test_abertura_dna.py:48`.
- `app/escala/tests/test_ancora_retroativa.py:128`.
- `app/ponto/tests/test_completude_marcos_do_dia.py:70-99`.

O texto exato anterior à F3 [nao verificado].

### Catracas e baixas

A reversão isolada da f17 preserva a interface de `_eh_abertura` da F3. A chamada restaurada ao pareador está fora dos arquivos enumerados pela segunda catraca. `app/core/medida_turno_do_par.py:68-76,403-413`, `app/ponto/tests/test_contract_no_batida_date.py:292-293,410-456`.

| Medida | F17 | B isolada | Se retirar também o sítio 12 da F3 |
|---|---:|---:|---:|
| J | 39 | 39 | 40 |
| P | 85 | 85 | 85 |
| E | 55 | 55 | 55 |
| Pareadores | 9 | 9 | 9 |
| Derivações de dia | 51 | 51 | 51 |
| B1 | 48 | 48 | 48 |
| B2 menos B1 | 121 | 121 | 122 |

A última coluna é a recomposição das baixas descritas no anexo x_3. A conferência executada dessa variante está [nao verificado]. `app/ponto/tests/test_contract_no_batida_date.py:410-456`, `app/core/tests/test_medida_turno_do_par.py:131-132,314-412,624-630`.

B1, B2, B4 e B4b possuem suas autoridades e correções independentes da alimentação de `_completude`. `app/ponto/services/esmeril_espelho.py:185-207`, `app/ponto/management/commands/marcar_abandono_provisorio.py:69-121`.

## 3. Destino do bloqueio B3

**B3 permanece como divergência de autoridade.** A reversão elimina a regressão do sábado e recupera o contraexemplo histórico identificado na f16. `x_5_recorte_f17.txt:1,4`, `app/ponto/tests/test_reconciliar_fantasmas_paridade.py:119-159`.

Para pousar parcialmente, é preciso retirar expressamente B3 do PRONTO desta fatia e registrá-lo como saldo estrutural. A obra continua devedora do contrato de juiz único. `CLAUDE.md:162-170`, `app/docs/BACKLOG.md:1925`, `app/core/contratos_estruturais.py:225-231`.

### A completude participa de escrita?

Sim, **do conteúdo persistido do diagnóstico**.

- O comando obtém a completude e monta o detalhe. `app/ponto/management/commands/reconciliar_fantasmas.py:187-188`.
- A decisão de encerrar depende do núcleo e da premissa de nascimento. `app/ponto/management/commands/reconciliar_fantasmas.py:224-239`.
- O detalhe compõe o motivo da retratação, a ocorrência e a descrição da auditoria. `app/ponto/management/commands/reconciliar_fantasmas.py:256-296`.
- A ocorrência chega à gravação de `FollowupChamado`. `app/chamados/reconciliador.py:650-669`, `app/chamados/services/nota.py:75-108`.

Portanto, a divergência pode alterar o texto gravado na trilha. A decisão de encerramento possui predicados próprios. `app/ponto/management/commands/reconciliar_fantasmas.py:224-296`.

Quantidade de diagnósticos divergentes efetivamente persistidos em produção [nao verificado].

## 4. ENTRADA-DE-OBRA e decisão de escopo

**1. JÁ FAZ?** Parcialmente. Existem o vínculo dono, a autoridade dos marcos do dia e a resposta explícita das pausas declaradas. O juiz histórico perde parte dessas respostas na alimentação e no consumo. `app/escala/alimentacao.py:240-259`, `app/escala/models.py:1245-1355`, `app/ponto/turnos.py:1898,1217-1224`.

**2. QUANTO AFETA?** O resultado fornecido é:

| Competência | Sem célula | Marcos nulos | Mudam pela variante literal | Mudam pela variante soberana |
|---|---:|---:|---:|---:|
| 10/2026 | 0 | 2 | 1 | 1 |
| 11/2026 | 0 | 5 | 2 | 1 |
| 12/2026 | 0 | 1 | 0 | 0 |
| Total de dias-colab | 0 | 8 | 3 | 2 |

São seis colaboradores distintos na classe de marcos nulos. `x_1_alcance.txt:3-26` (anexo).

Há uma limitação adicional: a sonda apresentada em x_2 filtra por `override_diferente` antes de classificar os dias. A identidade entre essa sonda e a execução de x_1 está [nao verificado]. O alcance sobre o universo inteiro, a terceira classe, os minutos e o dinheiro errado já exportado permanecem [nao verificado].

A ENTRADA-DE-OBRA exige menos de dez colaboradores **e** ausência de dinheiro errado exportado para a saída simples. O corte LACO-MEDE-IMPACTO exige também a medida em colaboradores e minutos antes da decisão definitiva do laço. `CLAUDE.md:233-238`, `app/docs/CORTES.md:706`.

**3. CABE NA ORIGEM?** Sim. A alimentação e o consumo devem ser corrigidos no juiz existente. A previsão conserva seu contrato com o template e a pausa declarada respeita a soberania da célula. `CLAUDE.md:11-16,126-132`, `app/docs/LEIS.md:59-60,71`, `app/escala/models.py:1282-1355`.

### Despacho pela lei

- **B é o recorte mínimo de código demonstrado para retirar a regressão criada pela f17.** O PRINCÍPIO obriga a resolver essa regressão e permite pouso parcial com saldo elegível registrado. `CLAUDE.md:163-170`. [nao verificado]
- A cura A amplia o alcance para leitores financeiros compartilhados. Seu destino técnico é a MOTOR-LE-O-TURNO, que já possui a fatia do dia do par. `app/docs/BACKLOG.md:2132,2538`, `CLAUDE.md:24-32`.
- A aprovação definitiva do pouso reduzido ainda depende da medição exigida pelo corte e da suíte verde. `app/docs/CORTES.md:706`, `CLAUDE.md:167-174`.
- A referência dos casos futuros é L-020 e L-085, conforme a LEI-AKITA 13. `app/docs/LEIS.md:71,119,138`, `CLAUDE.md:39-42`.

## 5. Fatos para o brief do construtor_f18

### ARQUIVOS e escopo

| Arquivo | Ato |
|---|---|
| `app/ponto/management/commands/reconciliar_fantasmas.py:69-91` | Restaurar o bloco de alimentação anterior, conforme mutante B3, incluindo a descrição correspondente. |
| `app/ponto/tests/test_reconciliar_fantasmas_paridade.py:119-159` | Retirar da entrega corrente o RED exclusivo de B3 e conservá-lo integralmente como caso de aceitação do saldo. |
| `app/docs/BACKLOG.md:1925` | Registrar a entrega parcial e o contrato remanescente. |
| `app/ponto/turnos.py:1217-1224,1950-1961` | Sítios da eventual cura pela obra dona. |

O saldo deve ter identificação explícita, por exemplo **B3 — alimentação histórica de `_completude`, 1 sítio, 1 RED pendente**. Seu volume em produção [nao verificado]. Os números de x_1 medem classes do juiz. `app/ponto/tests/test_reconciliar_fantasmas_paridade.py:119-159`, `CLAUDE.md:168-170`.

**Leitores e escritores**

O leitor direto de `_completude` é `Command.handle`. A autoridade de fechamento é o núcleo. A escrita passa pela retratação do chamado, ocorrência e auditoria. `app/ponto/management/commands/reconciliar_fantasmas.py:187-188,224-296`, `app/chamados/reconciliador.py:650-669`.

### Testes e mutantes [nao verificado]

Os caminhos abaixo são os controles da entrega reduzida. A execução final da f18 está [nao verificado].

| Teste ou grupo | Mutante que deve cair | [nao verificado]
|---|---|
| `test_sabado_reduzido_completo_pela_fonte_unica` | Reaplicar a troca B3 da f17 com a alimentação histórica atual. `app/ponto/tests/test_completude_marcos_do_dia.py:50-57` |
| `test_dia_normal_intervalo_ainda_exigido` | Aceitar a S do almoço como saída final. `app/ponto/tests/test_completude_marcos_do_dia.py:59-68` |
| R4 da abertura na madrugada | Voltar a consultar os marcos da data civil em `_eh_abertura`. `app/ponto/tests/test_completude_marcos_do_dia.py:70-99` |
| A6 com dois dias e três períodos, A6 com três dias e quatro períodos | Restaurar `defaultdict(list)` e `append`. `app/ponto/tests/test_esmeril_espelho.py:184-204` |
| B2, retratação intercalada | Restaurar o acesso obrigatório `dia_por_pk[pk_por_instante[p.entrada]]`. `app/ponto/tests/test_esmeril_espelho.py:206-245` |
| F2, saídas noturnas, diurnas, offline e retratada | Remover a atribuição final do dia pelo juiz ou a retirada do motivo sem resposta. `app/api/tests/test_dia_da_batida_f2.py:99-158` |
| F3, desvio R1/R2 | Restaurar o agrupamento civil e os minutos restritos ao relógio do dia físico. `app/chamados/tests/test_desvio_escala.py:94-125` |
| B4, competências entregues | Retirar a consulta K6 do alcance adicional. `app/ponto/tests/test_abandono_nucleo.py:117-153` |
| B4b, consulta sob trava | Retirar a aquisição antecipada e ordenada das travas. `app/ponto/tests/test_abandono_nucleo.py:128-153` |
| F4, R1–R5 | Recuperar data civil na lacuna, sobrescrever o dia publicado pelo motor, reagrupar a autópsia por data civil ou ocultar período sem dia. `app/ponto/tests/test_instrumentos_dia_do_turno.py:114-179` |

Conferir também paridade, universo das retratadas e concorrência do abandono. `app/ponto/tests/test_reconciliar_fantasmas_paridade.py:71-117`, `app/ponto/tests/test_o247_retratada_fora_do_pareamento.py:119-137`, `app/ponto/tests/test_lost_update_ausencia_c5.py:136-183,379-411`, `app/ponto/tests/test_lost_update_ausencia_c7.py:72-93`.

**RED que acompanha o saldo:** `test_RED_diagnostico_usa_marcos_historicos_de_cada_turno`. Seu mutante é o pareamento fixo de `d0`. O anexo x_5 comprova sua falha nessa variante. `app/ponto/tests/test_reconciliar_fantasmas_paridade.py:119-159`, `x_5_recorte_f17.txt:4`.

## 6. Sonda somente leitura da terceira classe

O predicado usa a pausa crua do template que realmente alimenta o pareador, os marcos congelados da célula e a autoridade `pausas_do_dia`. Abrange também células cujos templates sofreram alterações após a geração. `app/ponto/turnos.py:1513-1523`, `app/escala/models.py:1336-1355`.

A intervenção em memória mede a sensibilidade à resposta explícita de pausa vazia, observando a guarda atual do mapa. A comparação inclui composição, bordas, situação aberta, intervalos e atribuição das batidas. `app/ponto/turnos.py:1217-1224,1952-1961,43,485-529,3105-3114`.

Executar em sessão Django com o envelope de leitura existente. Execução e resultados [nao verificado].

```python
import inspect
from collections import Counter, defaultdict
from datetime import timedelta
from functools import lru_cache
from unittest.mock import patch

from django.db import connection, transaction

from colaboradores.models import Colaborador
from escala.alimentacao import (
    celulas_do_periodo,
    escalas_do_periodo_por_colab,
    vinculo_do_dia,
)
from ponto import turnos as juiz
from ponto.janelas import janela_fechamento

ANO = 2026
MESES = (10, 11, 12)

# app/ponto/turnos.py:1217-1224
# Variante exclusivamente em memoria.
fonte = inspect.getsource(juiz.parear_turnos)
alvo = "    def _ivm_de(b):\n"
assert fonte.count(alvo) == 1

codigo = compile(
    fonte.replace(
        alvo,
        alvo
        + "        dia = timezone.localdate(b.timestamp)\n"
        + "        if marcos_por_dia and dia in marcos_por_dia"
          " and dia in _sonda_dias:\n"
        + "            return []\n",
    ),
    "<sonda-classe-c>",
    "exec",
)


def variante(dias):
    contexto = dict(vars(juiz))
    contexto["_sonda_dias"] = frozenset(dias)
    exec(codigo, contexto)
    return contexto["parear_turnos"]


def ler(cid):
    # app/ponto/turnos.py:3140-3233
    return juiz._carregar_dias_das_batidas(
        [cid], None, None
    ).get(cid, ([], {}))


def assinatura(resposta):
    turnos, mapa = resposta
    por_dia = defaultdict(Counter)

    for pk, dia in mapa.items():
        por_dia[dia][("batida", pk)] += 1

    for t in turnos:
        por_dia[t.data_turno][(
            "turno",
            getattr(t.entrada, "pk", None),
            getattr(t.saida, "pk", None),
            tuple(
                (b.pk, bool(getattr(b, "_intra_dur", False)))
                for b in t.batidas
            ),
            t.aberto,
            t.cross_meianoite,
            tuple(juiz.intervalos_do_turno(t)),
        )] += 1

    return por_dia


@lru_cache(maxsize=None)
def janelas(empresa_id):
    return {
        mes: janela_fechamento(mes, ANO, empresa_id)
        for mes in MESES
    }


contagem = defaultdict(set)

with transaction.atomic():
    with connection.cursor() as cursor:
        cursor.execute(
            "SET TRANSACTION ISOLATION LEVEL "
            "REPEATABLE READ, READ ONLY"
        )

    ids = (
        juiz.batidas_apuraveis(None)
        .order_by()
        .values_list("colaborador_id", flat=True)
        .distinct()
    )

    colaboradores = Colaborador.objects.filter(
        pk__in=ids
    ).values_list("pk", "empresa_id")

    for cid, empresa_id in colaboradores.iterator(chunk_size=100):
        base = ler(cid)

        dias_com_batida = set(base[1].values())
        alvos = {
            dia: mes
            for dia in dias_com_batida
            for mes, (ini, fim) in janelas(empresa_id).items()
            if ini <= dia <= fim
        }

        if not alvos:
            continue

        # Mesma extensao historica do carregador real.
        # app/ponto/turnos.py:3187-3217
        civis = [
            juiz.data_local(ts)
            for ts in juiz.batidas_apuraveis(cid)
            .values_list("timestamp", flat=True)
        ]

        inicio = min(civis) - timedelta(days=1)
        ultimo = max(civis)
        carga_ini, carga_fim = juiz.janela_com_pad(inicio, ultimo)

        celulas = celulas_do_periodo([cid], carga_ini, carga_fim)
        escalas = escalas_do_periodo_por_colab(
            [cid], carga_ini, ultimo,
            mais=[
                c.escala_geradora_id
                for c in celulas.values()
                if c.escala_geradora_id is not None
            ],
        ).get(cid, ())

        candidatos = set()

        for (_, dia), celula in celulas.items():
            if not (celula.dna or {}).get("marcos"):
                continue

            ec = vinculo_do_dia(
                cid, dia, escalas, celulas=celulas
            )
            if ec is None:
                continue

            mi, _ = juiz.marcos_do_template(ec.tipo_escala)

            if mi and not ec.pausas_do_dia(dia, celulas=celulas):
                candidatos.add(dia)

        medidos = candidatos.intersection(alvos)

        if not medidos:
            continue

        antes = assinatura(base)

        with patch.object(
            juiz, "parear_turnos", variante(candidatos)
        ):
            depois = assinatura(ler(cid))

        for dia in medidos:
            mes = alvos[dia]
            contagem[mes, "total"].add((cid, dia))

            if antes[dia] != depois[dia]:
                contagem[mes, "mudam_turno"].add((cid, dia))

for mes in MESES:
    print(f"COMP={mes:02d}/{ANO}")

    for medida in ("total", "mudam_turno"):
        casos = contagem[mes, medida]
        print(
            f"  {medida}"
            f" dias_colab={len(casos)}"
            f" colabs={len({cid for cid, _ in casos})}"
        )

print("FIM")
```

A sonda mantém a ancoragem civil e a guarda de segundo intervalo atuais. Mede a retirada do fallback de pausa nos dias classificados pela autoridade histórica antes da intervenção. O efeito da cura completa, os minutos e o DIFF financeiro estão [nao verificado]. `app/ponto/turnos.py:1217-1229,1952-1961`, `app/docs/CORTES.md:706`.

**Perguntas de lei novas: zero.** O encaminhamento é técnico, sob leis existentes. `CLAUDE.md:19-21,218-228`.

Nenhum arquivo foi criado, editado ou apagado.

## 19/12 00:03 · sessao 3789949511f5 · INTERVALO-PRE-ASSINALADO-CONTRATO · leitura · origem=Code

RESUMO: bloqueia 2 | proximo: concluir o núcleo determinável sem ampliar o ! e submeter as duas lacunas financeiras ao Ronald | onde: app/docs/CORTES.md:767

## 1. Lacuna A — crédito em jornada aberta

**Pergunta:** quando parte da jornada já foi paga, como acertar o intervalo da parcela fechada que recebe crédito posteriormente? (`x_2_contrato_f2.md:131-136`)

- **A:** conservar o crédito financeiro atual e encaminhar os conflitos ao DP.
- **B:** recompor a porção fechada conhecida, acertando uma única vez a pausa e o suprimido. (`x_3_brief_f2.md:57-60`)

### Custo medido em x_1

| Competência | Colabs/dias expostos | Colabs/dias comparáveis | Colabs/dias sem projeção completa | Fonte |
|---|---:|---:|---:|---|
| 10 | 55/86 | 49/76 | 8/10 | `x_1_custo.txt:12,24,28,29` |
| 11 | 72/103 | 66/92 | 8/11 | `x_1_custo.txt:64,76,80,81` |
| 12 | 112/176 | 109/170 | 5/6 | `x_1_custo.txt:116,128,132,133` |

A opção A tem delta financeiro zero. A opção B tem projeção completa em 338 dias dos 365 expostos. Os outros 27 dias permanecem pendentes de composição ou julgamento. (`x_1_custo.txt:12,24,28,29,64,76,80,81,116,128,132,133`)

| Competência | Crédito admitido, colabs/dias | Trabalhado creditado, min | Déficit candidato, min | Conflito com par pago, colabs/dias | Fonte |
|---|---:|---:|---:|---:|---|
| 10 | 54/74 | 21.576,5378 | 840 | 2/12 | `x_1_custo.txt:31,35` |
| 11 | 70/100 | 25.416,4186 | 790 | 3/3 | `x_1_custo.txt:83,87` |
| 12 | 112/175 | 45.890,571 | 1.320 | 1/1 | `x_1_custo.txt:135,139` |

### Opção B — minutos líquidos de diferença contra A

Os valores entre parênteses representam o volume absoluto quando este difere do delta líquido. (`x_1_custo.txt:23,25,26,75,77,78,127,129,130`)

| Competência | Colabs/dias com delta de rubrica | Rubricas diárias, minutos | Fonte |
|---|---:|---|---|
| 10 | 16/28 | HE50 −14,1508; intra +600; noturno +1.342,9592 (1.458,672); trabalhado +129,2299 (637,2757) | `x_1_custo.txt:23` |
| 11 | 18/20 | Intra +600 (720); noturno +2.201,6623; trabalhado +70,8252 (440,1786) | `x_1_custo.txt:75` |
| 12 | 34/39 | HE100 −116,5612; HE50 −360; intra +1.260 (1.380); noturno +2.515,5949; trabalhado −850,9768 | `x_1_custo.txt:127` |

| Competência | Rubricas mensais, minutos | Fonte |
|---|---|---|
| 10 | HE total −14,4, inteiramente HE50; intra +600; noturno +1.342,2 (1.457,4); DSR −2,358; trabalhado +128,4 (564); banco +201 (491,4) | `x_1_custo.txt:26` |
| 11 | Intra +600 (720); noturno +2.202; trabalhado +71,4 (441); banco −145,8 (223,8) | `x_1_custo.txt:78` |
| 12 | HE total −476,4, sendo HE100 −116,4 e HE50 −360; intra +1.260 (1.380); noturno +2.515,2; DSR −127,842; trabalhado −850,8; banco −373,8 | `x_1_custo.txt:130` |

### Exportador — valor A → valor B, em minutos

| Competência | Eventos alterados | Fonte |
|---|---|---|
| 10 | Adicional noturno 41.808,6 → 42.935,4; HE50 132 → 117,6; intrajornada 4.797 → 5.337 | `x_1_custo.txt:13,25` |
| 11 | Adicional noturno 51.886,8 → 54.088,8; intrajornada 6.214,8 → 6.814,8 | `x_1_custo.txt:65,77` |
| 12 | Adicional noturno 74.984,4 → 77.499,6; HE100 normal 116,4 → 0; HE50 505,8 → 145,8; intrajornada 10.374 → 11.634 | `x_1_custo.txt:117,129` |

Os demais eventos têm delta zero. A quantidade de linhas individuais alteradas no TXT e o custo em reais estão [nao verificado].

A recomposição ainda deixa pendências L-084 ou marco indeterminado de 7, 10 e 3 dias e pendências de vãos sem composição de 3, 1 e 3 dias, respectivamente. (`x_1_custo.txt:18-19,70-71,122-123`)

### Lei

**Lacuna aberta.** As candidatas respondem partes distintas da pergunta:

| Candidata | Limite da resposta |
|---|---|
| L-031 e complemento | Determinam o suprimido, sem estabelecer sua composição com parcela anteriormente paga. `app/docs/LEIS.md:79-81` |
| L-032 | Determina a dedução da pausa, sem indicar qual parcela do crédito a absorve. `app/docs/LEIS.md:82` |
| L-033 | Autoriza valorar dia com entrada e saída e furo de pausa, sem resolver a composição aberta. `app/docs/LEIS.md:83` |
| L-007 e L-095 | Estabelecem escrita e lavratura únicas, sem fórmula financeira de recomposição. `app/docs/LEIS.md:65,115` |
| L-115 | Resolve a saída posicional. `app/docs/LEIS.md:158` |
| L-131 | Resolve o destinatário após o último vão reconhecido, sem resolver a parcela anteriormente paga. `app/docs/LEIS.md:154` |
| R3 | Admite crédito de pares fechados, sem presumir saída. `app/docs/PROMPTS.md:1356-1358`; `app/docs/BACKLOG.md:1698` |
| Corte de validação | Decide o efeito da resposta validada ou recusada. A composição financeira permanece em aberto. `app/docs/CORTES.md:460` |

O volume supera o limiar do MENOS-E-MAIS nas três competências. A pergunta financeira deve subir ao Ronald. (`CLAUDE.md:175-180,233-239`; `x_1_custo.txt:28,80,132`)

## 2. Lacuna B — distribuição de pausa sem horário

**Pergunta:** quando existe somente a duração da pausa, de quais minutos da jornada deve sair o desconto? (`x_2_contrato_f2.md:138-143`)

- **A:** descontar primeiro da base HE, privilegiando o trecho diurno.
- **B:** distribuir proporcionalmente pelos trechos trabalhados, inclusive cauda e noturno. (`x_3_brief_f2.md:105-110`)

### Custo medido em x_1

| Competência | Colabs/dias das duas opções | Base HE sem distribuição, colabs/dias | Noturno sem distribuição, colabs/dias | Fonte |
|---|---:|---:|---:|---|
| 10 | 77/971 | 61/460 | 77/971 | `x_1_custo.txt:170,175-176,247` |
| 11 | 84/1.026 | 63/457 | 84/1.026 | `x_1_custo.txt:340,345-346,417` |
| 12 | 86/856 | 66/429 | 86/856 | `x_1_custo.txt:510,515-516,578` |

São 2.853 dias comparáveis, dos quais 1.346 apresentam também a questão da base HE. (`x_1_custo.txt:175-176,345-346,515-516`)

A sonda usa a hipótese B1 de indenização zero nas duas alternativas. A exposição com flag histórica True é de 921, 977 e 818 dias. A existência de fundamento cadastral que autorize sua ativação financeira está [nao verificado]. (`x_1_custo.txt:179,349,518`; `x_3_brief_f2.md:136`)

### Delta diário de cada opção contra a main

Valores em minutos.

| Rubrica | 10 A / B | 11 A / B | 12 A / B |
|---|---:|---:|---:|
| Trabalhado | −58.260 / −58.260 | −61.560 / −61.560 | −51.360 / −51.360 |
| Intrajornada indenizada | −58.260 / −58.260 | −61.380 / −61.380 | −51.300 / −51.300 |
| Noturno | −1.281,5529 / −36.603,2326 | −1.488,2224 / −38.490,6719 | −1.534,293 / −32.255,2338 |
| Atraso | +632,52 / +632,52 | +233,13 / +233,13 | +1.065,59 / +1.065,59 |
| Saída antecipada | +476,79 / +476,79 | +407,37 / +407,37 | +172,5 / +172,5 |
| HE100 | 0 / 0 | 0 / 0 | 0 / +5,1484 |
| HE100 feriado | 0 / 0 | 0 / 0 | 0 / +5,1484 |
| HE100 noturna | 0 / 0 | 0 / 0 | 0 / −48,1433 |

Fontes das opções A/B por coluna: `x_1_custo.txt:169,246` (10); `x_1_custo.txt:339,416` (11); `x_1_custo.txt:509,577` (12).

### Delta mensal de cada opção contra a main

| Rubrica | 10 A / B | 11 A / B | 12 A / B |
|---|---:|---:|---:|
| Trabalhado | −58.260 / −58.260 | −61.560 / −61.560 | −51.360 / −51.360 |
| Intrajornada indenizada | −58.260 / −58.260 | −61.380 / −61.380 | −51.300 / −51.300 |
| Noturno | −1.281,6 / −36.600,6 | −1.488 / −38.488,8 | −1.534,8 / −32.256,6 |
| Atraso | +633 / +633 | +234 / +234 | +1.066,2 / +1.066,2 |
| Saída antecipada | +476,4 / +476,4 | +406,8 / +406,8 | +172,8 / +172,8 |
| Banco de horas | −240 / −240 | 0 / 0 | 0 / 0 |
| HE total | 0 / 0 | 0 / 0 | 0 / +5,4 |
| HE100 | 0 / 0 | 0 / 0 | 0 / +5,4 |
| HE100 feriado | 0 / 0 | 0 / 0 | 0 / +5,4 |
| HE100 noturna | 0 / 0 | 0 / 0 | 0 / −48,6 |

Fontes das opções A/B por coluna: `x_1_custo.txt:172,249` (10); `x_1_custo.txt:342,419` (11); `x_1_custo.txt:512,580` (12).

### Eventos do exportador — delta contra a main

| Evento | 10 A / B | 11 A / B | 12 A / B |
|---|---:|---:|---:|
| Adicional noturno | −1.281,6 / −36.600,6 | −1.488 / −38.488,8 | −1.534,8 / −32.256,6 |
| Intrajornada | −58.260 / −58.260 | −61.380 / −61.380 | −51.300 / −51.300 |
| Atraso diurno | +1.109,4 / +1.109,4 | +640,8 / +640,8 | +1.239 / +1.239 |
| HE feriado | 0 / 0 | 0 / 0 | 0 / +5,4 |

Fontes das opções A/B por coluna: `x_1_custo.txt:171,248` (10); `x_1_custo.txt:341,418` (11); `x_1_custo.txt:511,579` (12).

### Quanto custa exclusivamente escolher B em vez de A?

| Competência | Base HE, min de relógio | Noturno diário legal, min | Adicional noturno exportável, min | Fonte |
|---|---:|---:|---:|---|
| 10 | +387,8824 | −35.321,6797 | −35.319 | `x_1_custo.txt:238-241` |
| 11 | +372,6913 | −37.002,4495 | −37.000,8 | `x_1_custo.txt:408-411` |
| 12 | +397,1418 | −30.720,9408 | −30.721,8 | `x_1_custo.txt:569-572` |

Em dezembro, B também altera HE100 em +5,1484 minutos diários e sua classificação noturna em −48,1433 minutos. O evento de feriado aumenta 5,4 minutos. (`x_1_custo.txt:570,572`)

A diferença entre as distribuições é de **103.041,6 minutos de adicional noturno exportável** nas três competências. (`x_1_custo.txt:241,411,572`)

HE total, HE100, sua parcela de feriado e sua parcela noturna são apresentadas individualmente, sem somá-las. O exportador trata as noturnas como subconjuntos e emite o adicional correspondente. (`app/folha/export.py:437-462`)

### Lei

**Lacuna aberta para duração escalar mista.**

| Candidata | Limite da resposta |
|---|---|
| L-032 | Determina o desconto total, sem localização da duração. `app/docs/LEIS.md:82` |
| L-097 | Classifica a cauda e a base HE, sem distribuir a pausa escalar. `app/docs/LEIS.md:117` |
| L-035 e L-036 | Determinam janela, prorrogação e conversão noturna, sem quantificar a parte escalar a retirar. `app/docs/LEIS.md:85-86` |
| L-093 | Determina proporção entre atraso e saída antecipada. `app/docs/LEIS.md:113` |
| RAMO2-B-C2 | Resolve a pausa de localização conhecida na cauda. `app/docs/PROMPTS.md:3071` |
| INTERVALO-TURNO-CURTO | Determina a incidência da duração acima de quatro horas. `app/docs/CORTES.md:719` |
| «Noturno como na base» | Remissão sem fórmula quantitativa localizada. `app/docs/PROMPTS.md:3718` |

**DECIDIDO PELA LEI L-032, L-035 e L-036:** em jornada inteiramente noturna, sem cauda, todo o desconto incide no noturno de relógio. Exemplo 22h–05h, pausa de 60: trabalhado 360, noturno de relógio 360. (`app/docs/LEIS.md:82,85-86`)

**DECIDIDO PELA LEI INTERVALO-TURNO-CURTO-1712-1710:** a pausa fixa desconta somente a interseção alcançada. A duração sem horário incide acima de quatro horas. (`app/docs/BACKLOG.md:1754`; `app/docs/PROMPTS.md:3990`; `app/docs/CORTES.md:719`)

Nos casos mistos, as duas opções superam o limiar do MENOS-E-MAIS. (`CLAUDE.md:233-239`; `x_1_custo.txt:176,346,516`)

## 3. Lacuna C — último gozo dentro de período fundido

**Pergunta:** onde registrar o suprimido quando o último intervalo está dentro de um único período fundido?

- **A:** registrar todo o déficit uma vez naquele período.
- **B:** exigir resolução administrativa da geometria antes da atribuição. (`x_2_contrato_f2.md:145-150`)

| Competência | Colabs/dias | Minutos por rubrica e eventos |
|---|---|---|
| 10 | [nao verificado em x_1] | [nao verificado] |
| 11 | [nao verificado em x_1] | [nao verificado] |
| 12 | [nao verificado em x_1] | [nao verificado] |

O x_3 informa zero ocorrências no censo integral, citando `x_4_censo.txt:1,38`. O censo original está [nao verificado]. (`x_3_brief_f2.md:120`)

Candidatas:

- L-131 resolve os vãos entre períodos distintos, inclusive o exemplo 0/0/30. (`app/docs/LEIS.md:154`)
- L-031 define o montante devido. (`app/docs/LEIS.md:80`)
- L-007 exige escrita única. (`app/docs/LEIS.md:65`)

O destinatário dentro da fusão continua indeterminado pelas três leis.

**DECIDIDO PELA LEI MENOS-E-MAIS:** manter a lacuna latente e adiar sua construção, diante do zero informado pelo x_3. (`CLAUDE.md:175-180,233-239`; `app/docs/CORTES.md:716`; `x_3_brief_f2.md:120-124`)

## 4. Alguma parcela do custo já foi entregue?

| Competência | Lacuna A entregue/guardada | Lacuna B entregue/guardada |
|---|---:|---:|
| 10 | 0/0 | 0/0 |
| 11 | 0/0 | 0/0 |
| 12 | 0/0 | 0/0 |

Os totais de exposição coincidem integralmente com o estrato `(False, False)`. Fontes A: `x_1_custo.txt:28,54,80,106,132,158`. Fontes B: `x_1_custo.txt:251,336,421,506,582,658`.

O juiz de entrega considera a existência de TXT vigente por empresa e competência. A guarda é consultada separadamente. (`app/folha/export.py:668-686`; `app/ponto/services/fechamento.py:1867-1889,1932-1944`)

Há registro de pagamento externo da competência 10 pelas empresas 2, 3 e 4 e de competência 11 exportada em outro contexto. A correspondência dessas empresas com a população do custo está [nao verificado]. (`app/docs/CORTES.md:617,718`; `app/docs/PROMPTS.md:2967`)

## 5. Bloqueio da F3 — alcance literal do `!`

**Os quatro sítios adicionais estão fora do aval demonstrado.**

O `!` de 10/12 diz:

> ! motor LIVRE no escopo de cada obra sob 4 invariantes (a) sem juiz novo (b) sem default fora do juiz nem data civil (sem dia = nao sei) (c) L-031/L-032/CLT 58 par.1, indenizacao SO pela flag (d) DIFF sombra + opus final.

`app/docs/PROMPTS.md:3700`. O complemento posterior da L-031 decide o batido a menor independentemente da flag (`app/docs/LEIS.md:80`).

O corte INTERVALO-REFATORA-NO-JUIZ-1812-1615 delimita o objeto:

> todo sitio do motor que decide quanto do intervalo nao batido ou pre-assinalado sai do dia, e quem decide hoje

E estabelece a condição de pronto:

> motor com zero derivacao propria da pausa (contagem do mapa antes e depois)

`app/docs/CORTES.md:767`.

A LEI-AKITA 9 determina:

> ESCOPO DO AVAL E' LITERAL. Aval condicional que nao fecha na condicao = PAROU com o numero.

`CLAUDE.md:31-32`.

### Correspondência entre a entrega x_4 e a main

| Sítio referido em x_4 | Sítio na main | Decisão exercida |
|---:|---:|---|
| 1758 | `motor_calculo_v2.py:1749` | L-084 pelas pontas do par cru |
| 1799 | `motor_calculo_v2.py:1790` | L-084 pelas bordas do dia |
| 2285 | `motor_calculo_v2.py:2241` | L-084 na pontualidade |
| 3855 | `motor_calculo_v2.py:3851-3856` | Releitura da janela para pontualidade no 12x36 com escala |

A autoridade `_cadastro_nao_descreve` já existe em `app/ponto/motor_calculo_v2.py:2186-2202`. Os quatro sítios exercem julgamento de janela e pontualidade. A decisão financeira da pausa ocorre posteriormente, nos sítios objeto da refatoração. (`app/ponto/motor_calculo_v2.py:3053-3068,3509-3530`)

O corte específico da L-084 manda perguntar ao juiz único, conservar o resultado da main e encaminhar o dia a Cadastro × Realidade. (`app/docs/PROMPTS.md:3996`)

## 6. É possível cumprir o contrato sem tocar esses sítios?

**Sim, quanto ao núcleo determinável da fatia 2.** A janela estabelece os limites que os cálculos financeiros da pausa recebem. A migração desses cálculos pode consumir a decisão do juiz preservando as chamadas vigentes da janela e da pontualidade. (`app/ponto/motor_calculo_v2.py:3053-3068,3509-3530`; `app/docs/CORTES.md:767`)

O que se perde é a garantia adicional de executar uma única vez o predicado L-084. Suas chamadas atuais recebem contextos distintos, inclusive o par cru e as bordas do dia. A equivalência financeira de uma eventual unificação dessas chamadas está [nao verificado]. (`app/ponto/motor_calculo_v2.py:1749,1790,2226-2241`)

### De onde nasceu o RED?

O c71 já apontava «julgamento do dia repetido». (`app/docs/RELATO.md:10333,10340`)

O contrato x_2 exige uma decisão por pausa. O despacho x_5 especifica quatro derivações financeiras a retirar e limita expressamente os sítios do motor. (`x_2_contrato_f2.md:269-275`; `x_5_brief_f3.md:7-13,17`)

A entrega x_4 distingue dois testes: [nao verificado]

- B2, decisão financeira única, linha 323.
- B2, julgamento L-084 único, inclusive negativo, linha 330. (`x_4_entrega_f3.md:61-62`)

**O contador específico de avaliação única da L-084 é uma exigência adicional da volta.** A preocupação com julgamento repetido preexistia. O conteúdo integral da fixture B2 original do c71 está [nao verificado].

Os testes funcionais do c71, a decisão financeira única da pausa e a conservação integral da L-084 continuam exigidos. (`app/docs/CORTES.md:767`; `app/docs/PROMPTS.md:3996`)

## 7. Ordem única do próximo passo

1. **Construir já:** fechar a leitura única da pausa nos quatro sítios financeiros autorizados, preservar os valores da main nas classes pendentes e concluir o consumo pelo oráculo. A integração entregue e a identidade financeira ainda estão [nao verificado]. (`x_5_brief_f3.md:7-13`; `x_4_entrega_f3.md:5-9`)

2. **Ronald, pergunta A:** nos 365 dias expostos de jornada aberta, conservar os créditos atuais e encaminhar conflitos ao DP ou recompor a parte fechada? A recomposição medida cobre 338 dias e deixa 27 sem projeção completa. (`x_1_custo.txt:28-29,80-81,132-133`)

3. **Ronald, pergunta B:** nos 2.853 dias com duração sem horário, descontar primeiro da base HE e do diurno ou ratear? O rateio reduz adicionalmente 103.041,6 minutos de adicional noturno exportável frente à primeira opção. (`x_1_custo.txt:239-241,409-411,570-572`)

4. **Deixar registrada a lacuna C**, conforme o MENOS-E-MAIS e o zero informado no x_3. (`CLAUDE.md:233-239`; `x_3_brief_f2.md:120-124`)

5. **Conferir antes do pouso:** REDs, sete casos do c71, identidade L-084, consumo pelo oráculo e DIFF por rubrica e dono nas competências 10, 11 e 12. Caso permaneça como objetivo a execução única da L-084, pedir `!` específico para os quatro sítios adicionais. (`app/docs/CORTES.md:767`; `CLAUDE.md:189-192`)

**Resultado:** duas perguntas financeiras abertas. O núcleo determinável pode prosseguir dentro do aval vigente. A certificação da entrega permanece [nao verificado].

## 19/12 00:03 · sessao 942314a556ae · BO-ROTULO-TERCEIRO-VOCABULARIO · construtor · origem=Code

RESUMO: verde | proximo: Code certificar RED-CERTO, mutantes e suite; opus verificar diff | onde: app/escala/services/cadastro_realidade.py:644

Construção dos três bloqueios concluída, com validação sintática dos quatro arquivos. Execução dos testes e morte dos mutantes [nao verificado]. [nao verificado]

## Diff por função

- **B1 — `o_que_fazer`** recebe os estados por data já calculados pelo detalhe. A falta de permissão é identificada por `sem_portao`. Foi necessária uma alteração adicional no chamador para encaminhar esses estados. `app/folha/retrato_folha.py:1200`, `app/colaboradores/views.py:1091`
- **B2 — `_folgas_retidas_publicadas`** consulta o juiz mensal vigente, com cache por vínculo, ano e mês civil. Preserva o aviso quando o vínculo não é resolvido. `app/escala/services/cadastro_realidade.py:678-691`
- **B3 — `_folgas_retidas_publicadas`** inicia pela competência atual, consulta K6 e pula sua publicação quando entregue. A caminhada prossegue pelas anteriores abertas. `app/escala/services/cadastro_realidade.py:665-668`, `app/ponto/services/esmeril_espelho.py:47-54`

## RED-CERTO

| Caso | Motivo esperado do RED na base | Mutante proposto |
|---|---|---|
| B1 | O resumo acusa falta de acesso após a retirada da oferta. `app/folha/tests/test_dono_cadastral_do_dia.py:302` | Restaurar o critério de ausência do botão em `app/folha/retrato_folha.py:1200`. |
| B2 | A A11 de outubro sobrevive à correção cadastral. O selo verifica também `dias_na_lista`, o formato legado e outro mês civil do mesmo vínculo. `app/folha/tests/test_dono_cadastral_do_dia.py:592` | Retirar o `continue` que elimina o defeito resolvido em `app/escala/services/cadastro_realidade.py:690-691`. |
| B3 | A competência 12 entregue impede a leitura da 11 aberta. `app/folha/tests/test_dono_cadastral_do_dia.py:628` | Retirar `incluir_atual_entregue=True` de `app/escala/services/cadastro_realidade.py:665`. |

O selo anterior de F6 foi ajustado para exercitar diretamente o desempate com as assinaturas divergentes, preservando a prova do juiz vigente diante da filtragem antecipada de B2. `app/folha/tests/test_dono_cadastral_do_dia.py:664-717`

## Quem mais lê

- Gaveta da Folha — `app/colaboradores/views.py:1088-1103`.
- Lista admin e PDF — `app/escala/views.py:756-765`.
- Vigia e `dias_na_lista` — `app/chamados/services/vigia_fio.py:192-208`.
- Backfill do fio morto — `app/chamados/management/commands/backfill_fio_morto_e4b.py:79-82`.

LEI-AKITA: origem=app/escala/services/cadastro_realidade.py e app/folha/retrato_folha.py, testemunha=competencia_entregue, destinos_vigentes e o defeito mensal do vinculo, RED=app/folha/tests/test_dono_cadastral_do_dia.py, quem-mais-le=lista admin, PDF da lista e gaveta da Folha, juizes novos=0, padrao=juiz unico

Certificação RED-CERTO e comportamento em produção [nao verificado].

## 19/12 00:01 · sessao 37f799d9bce4 · - · - · origem=Ronald (tmux)

**B literal pode retirar a regressão da f17, mas resta o contrato B3 da F3.** `CLAUDE.md:162-170`; `app/docs/BACKLOG.md:1925`.

- Restaurar somente a alimentação anterior de `_completude`, conforme mutante B3 do anexo x_4. Preservar `_abre(t)` e `_eh_abertura(..., t.data_turno)`. O recorte x_5 demonstra que o sábado e os demais 99 testes passam, restando vermelho o RED B3. Identidade integral com main [nao verificado]. `app/ponto/management/commands/reconciliar_fantasmas.py:69-128`; `app/escala/utils.py:174-205`.
- As duas catracas permanecem com os números publicados. A chamada ao pareador no reconciliador está fora dos arquivos das portas nomeadas e a alteração não contém nenhuma projeção civil. `app/core/medida_turno_do_par.py:68-76,200-230,403-413`; `app/ponto/tests/test_contract_no_batida_date.py:292-293`.
- Para retirar também o sítio 12 da F3, seria necessário recuperar o texto anterior de `_eh_abertura`, atualizar seus três chamadores e registrar R4 como saldo. A primeira catraca voltaria a J40, e o segundo `CLASSIFICAR` B2-B1 a 122, conforme as baixas descritas em x_3. Texto anterior exato e resultado dessa variante [nao verificado]. `app/escala/utils.py:174`; `app/escala/tests/test_abertura_dna.py:48`; `app/escala/tests/test_ancora_retroativa.py:128`; `app/ponto/tests/test_completude_marcos_do_dia.py:70-99`.
- O diagnóstico influencia conteúdo persistido. `_completude` alimenta `_motivo`, gravado na ocorrência do chamado e na auditoria. O núcleo e a premissa determinam se há fechamento. `app/ponto/management/commands/reconciliar_fantasmas.py:187-188,224-239,256-296`; `app/chamados/reconciliador.py:650-669`; `app/chamados/services/nota.py:75-108`; `app/core/observ.py:152-162`.
- B3 continua sendo saldo de autoridade demonstrado pelo RED. Seu volume em diagnósticos de produção está [nao verificado]. A eventual entrega parcial deve preservar esse saldo explicitamente, conforme o precedente do BACKLOG. `app/ponto/tests/test_reconciliar_fantasmas_paridade.py:119-159`; `app/docs/BACKLOG.md:1925`; `CLAUDE.md:168-170`.

Nenhum arquivo foi alterado.

## 19/12 00:01 · sessao 8fa9810f648b · - · - · origem=Ronald (tmux)

Numeração verificada pela estrutura da transcrição de `x_1_custo.txt`, com 659 linhas, contando a linha vazia inicial. Mapas de linhas, custos diários, mensais e do exportador, deltas absolutos e diferença B−A enviados ao agente principal.

As exposições das duas lacunas estão integralmente no estrato `(False, False)`. Portanto, nenhuma empresa-competência afetada estava entregue ou guardada na medição (`x_1_custo.txt:28,54,80,106,132,158,251,336,421,506,582,658`; `app/ponto/services/fechamento.py:1896,1911,1932-1944`).

A lacuna c não foi medida em `x_1_custo.txt`. O zero consta da declaração de x₃, que referencia `x_4_censo.txt:1,38`. O censo original está [nao verificado].

## 19/12 00:01 · sessao 7417491c0c62 · - · - · origem=Ronald (tmux)

- **Lacuna A:** falta regra de composição financeira da pausa em jornada aberta. L-031 e L-032 determinam montante e dedução, L-007 e L-095 a escrita única, L-115 a saída posicional e L-131 o destinatário depois do último vão. R3 admite crédito de pares fechados sem presumir saída. Nenhuma dessas regras determina a composição entre parcela anteriormente paga e crédito admitido. (`app/docs/LEIS.md:65,79-82,115,154,158`, `app/docs/PROMPTS.md:1356-1358`, `app/docs/BACKLOG.md:1698`)

- **Lacuna B:** L-032 determina a dedução, L-097 classifica a cauda, L-035/L-036 governam a régua noturna e o corte do turno curto define incidência acima de quatro horas. Falta a distribuição quantitativa da duração escalar mista. A remissão «noturno como na base» também carece de fórmula. (`app/docs/LEIS.md:82,85-86,117`, `app/docs/CORTES.md:719`, `app/docs/PROMPTS.md:3718`). **DECIDIDO PELA LEI L-032, L-035 e L-036:** toda a dedução é noturna quando a presença descontável é integralmente noturna, sem cauda. Para pausa localizada, desconta-se a interseção alcançada. (`app/docs/BACKLOG.md:1754`, `app/docs/PROMPTS.md:3990`)

- **Lacuna C:** a L-131 resolve a atribuição entre períodos distintos, mas não explicita o destinatário dentro da fusão. L-031 define o montante e L-007 a escrita única. (`app/docs/LEIS.md:65,80,154`). **DECIDIDO PELA LEI MENOS-E-MAIS:** diante do zero informado em x_3, manter lacuna registrada, sem construção ou pergunta agora. (`CLAUDE.md:175-180,233-239`, `app/docs/CORTES.md:716`). O x_1 de custo não publica o censo C.

- **Entregues:** os estratos `(False, False)` de x_1 demonstram zero protegidos no custo medido. A entrega utiliza K6, TXT vigente, e a condição paga tem autoridade distinta. (`app/ponto/services/fechamento.py:1867-1915,1932-1944`, `app/folha/export.py:668-707`). Há registros de pagamento da 10 pelas empresas 2/3/4, da 11 já paga e de comp. 11 exportada, mas a vinculação aos casos do custo está [nao verificado]. (`app/docs/CORTES.md:617,694,718`, `app/docs/PROMPTS.md:2967`)

- **Escopo:** o aval de 10/12 torna o motor livre *no escopo de cada obra*, sob quatro invariantes. O corte de 18/12 restringe a refatoração a decisões da pausa não batida ou pré-assinalada, exigindo zero derivações próprias da pausa. O corte anterior de L-084 manda perguntar ao juiz único `_cadastro_nao_descreve` e conservar o resultado da main. (`app/docs/PROMPTS.md:3700,3996`, `app/docs/CORTES.md:767`). A extensão para os quatro sítios de julgamento da janela/pontualidade não resulta expressamente desses textos. Aplica-se a literalidade da LEI-AKITA 9. (`CLAUDE.md:31-32,189-192`)

## 19/12 00:00 · sessao c0db1f78b982 · - · - · origem=Ronald (tmux)

**A opção A pode mexer na folha sem alteração de `motor_calculo_v2.py`.** O motor utiliza `parear_turnos` por duas portas:

- `turnos_via_autoridade` fornece os marcos de `marcos_dna_periodo` e transforma os turnos em períodos calculáveis. `app/ponto/motor_calculo_v2.py:515–554,578–579`, `app/ponto/adaptador_motor.py:61–81`.
- `_turnos_do_juiz` consulta o mesmo fornecedor e chama `turnos_de_batidas`, que chama o pareador. Sua resposta alimenta a atribuição diária e o cálculo de intrajornada. `app/ponto/motor_calculo_v2.py:970–998,2599–2609,3233–3279`, `app/ponto/turnos.py:1526–1544`.

O fechamento utiliza ambos os caminhos, grava horas e rubricas e encaminha os valores ao export. Também consulta o juiz histórico para calcular sobras e turnos abertos que determinam retenções. `app/ponto/services/fechamento.py:350–418,603–610,1215–1278,1417–1437`, `app/folha/export.py:830–849,945–951,1096–1101`.

A terceira classe apresenta risco direto. O fornecedor já retorna a 4-tupla do DNA sem pausa. `_ivm_de` descarta sua resposta vazia e recupera a pausa crua do template. Isso pode absorver uma saída verdadeira e produzir um período aberto, cujo cálculo retorna antecipadamente. `app/escala/utils.py:104–109`, `app/ponto/turnos.py:1217–1224,1363–1383`, `app/ponto/motor_calculo_v2.py:3044–3049`. O valor efetivamente afetado nas competências solicitadas permanece [nao verificado].

Para a sonda, o predicado da terceira classe é célula com marcos preenchidos, `ec.pausas_do_dia(dia, celulas=celulas)` vazio e `marcos_do_template(ec.tipo_escala)[0]` presente. A última condição identifica precisamente o fallback do pareador. `app/escala/models.py:1336–1355`, `app/ponto/turnos.py:1513–1523`.

A comparação deve consultar o histórico apurável inteiro sob transação somente leitura, atribuir competências pelas janelas das empresas e executar uma variante em memória de `_ivm_de` que retorna `[]` para os dias candidatos. A assinatura compara atribuição de PKs, entrada, saída, composição, abertura e intervalos julgados. `app/ponto/turnos.py:2992–3054,3140–3233,485–529`, `app/ponto/janelas.py:48–69`. Execução e contagens [nao verificado].

Há uma restrição importante no anexo x_2. A sonda apresentada filtra previamente os dias por override diferente. O anexo x_1 não identifica a versão executada. A equivalência das contagens fornecidas com todo o universo apurável está [nao verificado].

## 19/12 00:00 · sessao f12c86691dbf · - · - · origem=Ronald (tmux)

**Os quatro sítios não estão abrangidos pelo aval vigente.** O `!` de 10/12 é literalmente limitado ao “escopo de cada obra” (`app/docs/PROMPTS.md:3700`). O corte de 18/12 delimita a pergunta a “quanto do intervalo nao batido ou pre-assinalado sai do dia” e exige “zero derivacao propria da pausa” (`app/docs/CORTES.md:767`). A LEI-AKITA 9 exige escopo literal (`CLAUDE.md:31-32,189-192`).

Correspondência dos sítios da candidata com a main:

| x_4 | Main | Função |
|---:|---:|---|
| 1758 | 1749 | L-084 pelas pontas do par cru |
| 1799 | 1790 | L-084 pelas bordas do dia |
| 2285 | 2241 | L-084 na pontualidade |
| 3855 | 3851-3856 | Releitura da janela pelo 12x36 com escala |

Todos em `app/ponto/motor_calculo_v2.py`. O predicado compartilhado já existe nas linhas 2186-2202.

**O núcleo determinável pode avançar.** A janela fornece os limites antes de o 12x36 e o Comercial calcularem a pausa (`app/ponto/motor_calculo_v2.py:3053-3068,3509-3530`). É possível migrar a decisão financeira preservando as chamadas anteriores. Perde-se a garantia de execução única do predicado L-084. Impacto financeiro e desempenho [nao verificado].

**Origem do RED:** o c71 já registrava “julgamento do dia repetido” (`app/docs/RELATO.md:10333,10340`). O contrato exige decisão única **da pausa**, enquanto x_4 distingue expressamente o RED financeiro da linha 323 do RED da L-084 única, inclusive negativa, da linha 330. Este segundo contador é exigência específica da volta. O conteúdo integral da fixture B2 original [nao verificado].

Preservar os testes funcionais do c71 e a identidade financeira de L-084, obrigatória pelo corte (`app/docs/PROMPTS.md:3996`), completar motor e oráculo nos sítios autorizados e submeter os quatro sítios adicionais ao Ronald em separado.

## 19/12 00:00 · sessao e3acd65f8554 · - · - · origem=Ronald (tmux)

**Decisão para a f18:** reduzir o escopo para retirar a regressão do sábado. A cura compartilhada do juiz tem como dona a MOTOR-LE-O-TURNO. O pouso parcial depende dos demais portões e da declaração do saldo. `CLAUDE.md:158-174`, `app/docs/BACKLOG.md:2132`, `app/docs/BACKLOG.md:2538`.

- **Já faz?** A autoridade diária existe, mas o pareador perde a informação de pausa vazia. `app/escala/models.py:335`, `app/ponto/turnos.py:1218`.
- **Quanto afeta?** O anexo x_1 mostra oito dias em seis colaboradores, três dias alterados pela variante literal e dois pela variante soberana. Terceira classe, minutos e dinheiro errado exportado [nao verificado]. O corte exige medir colaboradores e minutos antes da decisão definitiva de laço. `app/docs/CORTES.md:706`.
- **Cabe na origem?** Sim, no juiz compartilhado. Corrigir apenas o consumidor criaria derivação concorrente. `CLAUDE.md:11-16`, `app/docs/LEIS.md:59-60`.

O mutante B3 documentado em x_4 recupera o pareamento da f16. Ele preserva a alteração da f16 em `_eh_abertura`, que recebe `t.data_turno`. Portanto identidade integral com a main [nao verificado]. `app/ponto/management/commands/reconciliar_fantasmas.py:93-102`, `app/escala/utils.py:174-205`.

O contrato global permanece vermelho e o saldo deve continuar registrado. `app/core/contratos_estruturais.py:225-231`, `app/ponto/tests/test_contract_no_batida_date.py:429`, `app/ponto/tests/test_contract_no_batida_date.py:622-625`.

A cura do juiz, quando demonstrado o alcance exigido, deve integrar a obra MOTOR-LE-O-TURNO, que já possui o dia do par e alterações previstas no mesmo arquivo. `app/docs/BACKLOG.md:2132`, `app/docs/BACKLOG.md:2538`, `app/docs/CORTES.md:704`, `app/docs/CORTES.md:710`. O corte da competência 11 aplica-se ao escopo da cura do teto. `app/docs/CORTES.md:714`, `CLAUDE.md:30-31`.

Nenhuma lei nova é necessária. `CLAUDE.md:193-203`.

## 18/12 23:59 · sessao d46296cc4897 · PREVISTO-ZERADO-SEM-GUARDA · verificador · origem=Code

RESUMO: achado | bloqueia 0 | fila 4 | proximo: Code rodar suite inteira | onde: app/ponto/services/fechamento.py:2019

## BLOQUEIO

Nenhum identificado dentro do aval e do diff fornecido. A cópia está sem `.git`, portanto a identidade do hash e a integralidade do diff contra a base permanecem [nao verificado].

## Verificação

**1. Escopo.** O diff fornecido altera exclusivamente os dois invalidadores autorizados e acrescenta 13 testes. Nenhuma linha de produção fora do escopo no anexo. `app/ponto/services/fechamento.py:2019`, `:2034`, `app/ponto/tests/test_previsto_zerado_sem_guarda.py:31`.

**2. Empresa, competência e juiz.**

- `invalidar_previsto` pergunta pela competência de cada mensal com `previsto_em` preenchido. `app/ponto/services/fechamento.py:2027`.
- `invalidar_fechamento` pergunta por cada competência atravessada pelo intervalo do fato. `app/ponto/services/fechamento.py:2070`.
- Ambos resolvem a empresa pela FK atualmente gravada do colaborador e consultam a mesma cadeia existente, `empresas_com_competencia_guardada` → `empresas_exportadas_no_escopo` → `marcos_da_competencia` → K6. `app/ponto/services/fechamento.py:1932`, `:1886`, `:1910`, `app/folha/export.py:668`.

| Caso | Resultado pela leitura |
|---|---|
| Transferência concluída | A empresa de destino decide. O mensal pertence ao colaborador. `app/ponto/models.py:410`, `app/ponto/tests/test_previsto_zerado_sem_guarda.py:212` |
| TXT revogado | Libera ambos. O TXT anterior não ressuscita. `app/folha/export.py:699` |
| Várias competências | Cada competência recebe sua própria decisão. `app/ponto/services/fechamento.py:2028`, `:2073` |
| Sem mensal | Nenhum registro criado ou alterado. `app/ponto/services/fechamento.py:2027`, `:2075` |
| Exportada fora da guarda | Continua invalidável, conforme L-113. `app/ponto/services/fechamento.py:1940`, `app/ponto/tests/test_previsto_zerado_sem_guarda.py:145` |

Existe uma limitação anterior à obra: a janela do fato pode usar a empresa em cache na instância, enquanto a guarda consulta a FK gravada. O teste de transferência usa o dia 15, pertencente à mesma competência nos dois cortes. `app/ponto/services/fechamento.py:1982`, `app/ponto/tests/test_previsto_zerado_sem_guarda.py:23`, `:212`.

Ocorrência adicional em produção [nao verificado].

**3. Competência aberta.** Em execução serial e sem erro SQL, conserva-se a seleção da base para competências livres, inclusive aquelas com TXT revogado. A exclusão introduzida depende exclusivamente da guarda existente. `app/ponto/services/fechamento.py:2027–2031`, `:2073–2081`.

**4. Erros SQL.** O previsto ganhou savepoint próprio e continua propagando a exceção ao signal, que registra WARNING. O derivado mantém os savepoints por competência, o WARNING e o retorno zero em caso de falha. `app/ponto/services/fechamento.py:2026`, `:2072`, `:2088`, `app/escala/signals.py:144–150`.

**5. Consultas adicionais por gravação de escala.** Contagem estática em relação à base, considerando empresa existente e execução bem-sucedida.

| Situação | Delta esperado de consultas de dados |
|---|---:|
| Nenhum mensal com previsto | 0 |
| Mensais somente fora da chave da guarda | +1 |
| Mensal na chave, empresa sem TXT | +6 |
| Mensal guardado e outro livre | +7 |
| Somente mensal guardado | +6 |

Há ainda dois comandos de controle transacional por chamada dentro de um atomic. O custo se acumula por gravação no lote. `app/ponto/services/fechamento.py:2026–2031`, `:1886–1915`, `app/folha/export.py:699`, `app/folha/models.py:203`, `app/escala/views.py:642`, `app/colaboradores/services/vinculo.py:490`.

Nenhuma quebra demonstrada de catraca. Contagem SQL efetiva e catracas fora do recorte [nao verificado].

**6. Gravado da 09.** Os dois updates alcançam apenas carimbos das linhas livres. A linha guardada fica fora do update e nenhum motor é invocado pelos invalidadores. `app/ponto/services/fechamento.py:2031`, `:2073–2081`. O teste compara a linha inteira e seu hash. `app/ponto/tests/test_previsto_zerado_sem_guarda.py:118–119`. Preservação efetiva em produção [nao verificado].

**7. RED e mutantes.** O placar fornecido registra 380 testes verdes, 11 REDs na base e nove mutantes mortos. `x_3_provas.txt:1–11`. [nao verificado]

| Linha do teste novo | Motivo esperado do RED | [nao verificado]
|---|---|
| 99, 122 | Alteração da linha protegida |
| 128, 145 | Invalidação indevida da empresa ou competência guardada |
| 158, 175 | Invalidação antes da revogação ou na chave deslocada |
| 185 | Contagem indevida na sonda |
| 212 | Desrespeito à guarda da empresa gravada |
| 229, 246, 268 | Ausência das novas consultas onde se injeta o erro |
| 287, 307 | Controles esperados verdes também na base |

Referência: `app/ponto/tests/test_previsto_zerado_sem_guarda.py`, nas linhas indicadas. Os motivos correspondem às asserções por leitura. Tracebacks individuais [nao verificado].

**8. Classes de reprovação.**

- Juiz duplicado e derivação paralela: nenhuma introdução identificada. `app/ponto/services/fechamento.py:2029`, `:2073`.
- Escritor fora da porta: ambos permanecem no dono declarado. `app/folha/tests/test_chokepoint_folha_gate.py:72`.
- Relógio fora da borda: chamadas de `timezone.now()` mantidas nos updates. `app/ponto/services/fechamento.py:2031`, `:2081`.
- Selo sem mordida: há REDs funcionais e controles de falha SQL. `app/ponto/tests/test_previsto_zerado_sem_guarda.py:99`, `:229`.
- Ordem de trava: nenhuma aquisição explícita de trava acrescentada. `app/ponto/services/fechamento.py:2026–2031`, `:2072–2081`.

## FILA — 4

1. **BACKLOG autorizado:** concorrência com primeira exportação ou transferência. `app/ponto/services/fechamento.py:2022`, `:2053`.
2. **BACKLOG autorizado:** aprovar, reabrir e reabrir período em competência exportada. `app/ponto/services/fechamento.py:1633`, `:1681`, `:1803`.
3. **Mutante faltante:** deslocar somente o UPDATE do previsto para fora do savepoint. M9 retira a proteção das consultas também, portanto sua morte não prova isoladamente a proteção do UPDATE. `app/ponto/services/fechamento.py:2031`, `app/ponto/tests/test_previsto_zerado_sem_guarda.py:229–287`.
4. **Medir custo SQL em lote**, inclusive com mensal guardado persistentemente carimbado. `app/ponto/services/fechamento.py:2028`, `app/escala/views.py:642`.

**Próximo passo:** suite inteira da cópia c16, conforme `bin/suite.sh:30`. Resultado [nao verificado].

Nota de procedimento: uma janela de leitura de `app/escala/signals.py:1` excedeu o limite pedido. Nenhum arquivo foi criado, editado ou apagado.

## 18/12 23:55 · sessao 794488ff23e5 · BO-ROTULO-TERCEIRO-VOCABULARIO · verificador · origem=Code

RESUMO: bloqueia 3 | fila 9 | proximo: devolver ao construtor na mesma obra | onde: app/folha/retrato_folha.py:1201

A volta cura os quatro contraexemplos específicos de x_10, mas ainda apresenta três falhas de contrato nos leitores. Os produtores dos estados descritos abaixo existem no código. A ocorrência nominal desses novos contraexemplos em produção está [nao verificado].

## BLOQUEIA

### B1 — O resumo ainda confunde indisponibilidade da ação com falta de permissão

A cura de `sem_acesso` chegou à retenção individual. O resumo da gaveta continua usando outro critério.

**Contraexemplo:** um editor autorizado consulta o Retrato que publicou Plano de Folgas. Depois da correção cadastral, o C19 deixa de oferecer aquela ação. A consulta dos destinos vigentes devolve uma lista vazia. O resumo acrescenta «Sem acesso à tela da ação», apesar de o editor possuir a permissão devida.

A porta normal de correção cadastral permite produzir essa sequência. `app/escala/views_plano_folgas.py:162-176`, `app/folha/portas_retencao.py:297-304`, `app/folha/retrato_folha.py:1196-1202`

O detalhe distingue a ausência de destino pelo estado devolvido pelo C19. O resumo decide pela ausência do botão. `app/folha/retrato_folha.py:1103-1110`

**BLOQUEIA pelo contrato de apresentação e autorização.** O selo novo verifica `sem_acesso` na publicação individual e sua ausência na fotografia, deixando esse caminho do resumo escapar. `app/folha/tests/test_dono_cadastral_do_dia.py:261-300`

### B2 — A terceira competência aberta pode conservar uma A11 falsa indefinidamente

**Contraexemplo:** em dezembro, a competência 10 permanece aberta e contém aviso cadastral publicado em outubro. O administrador cadastra a folga daquele vínculo e mês. O defeito deixa de existir pela autoridade vigente. A lista continua lendo o aviso gravado. [nao verificado]

- A correção normal grava a folga e promove o rejulgamento cadastral. `app/escala/views_plano_folgas.py:162-176`, `app/escala/folgas.py:344-349,369-375,387-396`
- A relavra automática do Retrato visita somente a competência anterior e a atual. `app/folha/retrato_folha.py:1487-1502`, `app/folha/management/commands/lavrar_retrato_folha.py:60-79`
- O leitor novo alcança fotografias mais antigas e aceita o aviso gravado sem conferir seu defeito atual. `app/escala/services/cadastro_realidade.py:659-683`
- Se a A11 estiver isolada, o desempate encerra a iteração antes de consultar o juiz atual. `app/escala/services/cadastro_realidade.py:1309-1318`

Assim, mesmo após sucessivas relavras automáticas, a lista pode continuar mandando cadastrar uma folga cadastrada. A assinatura também alimenta `dias_na_lista` como CADASTRO. `app/escala/services/cadastro_realidade.py:678-681,1376-1383`

**BLOQUEIA pela L-099 e pelo caso obrigatório de encerramento do aviso após a correção do defeito.** O aumento do universo de leitura introduziu um consumo permanente de fotografias fora do universo de atualização automática. `app/docs/LEIS.md:124`, `app/escala/models.py:1388-1397`

### B3 — Competência atual entregue esconde a anterior aberta

**Contraexemplo:** competência 12 entregue por K6, competência 11 ainda aberta, com aviso publicado no Retrato. [nao verificado]

O Esmeril começa na atual inclusive quando entregue e retrocede à anterior aberta. Já o leitor das A11 datadas interrompe a caminhada antes de entregar qualquer janela. Portanto, a A11 da competência 11 desaparece. `app/ponto/services/esmeril_espelho.py:47-54,70-78`, `app/escala/services/cadastro_realidade.py:663-669`

A porta de exportação recebe empresa, mês e ano escolhidos e registra o TXT daquela competência. A entrega é julgada por tripla, sem depender da entrega das competências anteriores. `app/folha/views.py:112-136,277-281`, `app/folha/export.py:693-706`

**BLOQUEIA pela cobertura obrigatória das competências abertas.** O selo de três competências cobre a entrega intermediária, deixando escapar a entrega da atual. `app/folha/tests/test_dono_cadastral_do_dia.py:552-571`

A existência dessa configuração de entregas na frota fornecida está [nao verificado].

## FILA

| Achado | Contraexemplo e fundamento |
|---|---|
| F1 — Fotografia ausente | Sem fotografia ou sem aviso conhecido, a lista fica calada quanto à A11 datada. Uma exceção no novo leitor pode derrubar a lista inteira. `app/escala/services/cadastro_realidade.py:659-669,1093-1097` |
| F2 — C11 e A11 simultâneas | Um dia do beco pode apresentar as duas assinaturas. O consumidor deduplica o par, mas a tela conserva ambas. A combinação sem mocks está [nao verificado]. `app/escala/services/cadastro_realidade.py:598-608,1376-1383` |
| F3 — União de linhas | A união concatena datas e tarefas, conservando `dias` e `saldo` de uma das partes. `app/folha/retrato_folha.py:1040-1048` |
| F4 — Permissão da lista admin | O leitor autorizado a consultar Cadastro x Realidade pode receber oferta do Plano sem permissão para editá-lo. A guarda do POST permanece válida. Saldo já destinado ao Esmeril em x_2. `app/escala/views.py:758-766`, `app/escala/views_plano_folgas.py:25-32,132-135` |
| F5 — Entrega parcial | Havendo TXT vigente com colaborador retido fora dele, K6 exclui a competência inteira. Saldo reconhecido em x_2. `app/folha/views.py:228-238`, `app/folha/export.py:700-706`, `app/ponto/services/esmeril_espelho.py:50-51` |
| F6 — Destino da A11 agregada | A lavra mede o EC de ontem. Se hoje começa outro vínculo, a agregada preservada continua oferecendo o posto e mês de hoje. O selo verifica a existência das duas assinaturas, sem verificar o destino da agregada. Deficiência da oferta preexistente. `app/escala/services/cadastro_realidade.py:873-874,1215-1228`, `app/folha/tests/test_dono_cadastral_do_dia.py:476-482` |
| F7 — Legenda HTML desatualizada | O PDF foi corrigido, mas o HTML continua descrevendo as assinaturas A como retrato da vigia. A A11 datada agora nasce também do Retrato da Folha. `app/templates/escala/cadastro_x_realidade.html:18`, `app/escala/services/cadastro_realidade.py:677-681,1420-1421` |
| F8 — Leitor da validação | O bloco «assinaturas no cadastro x realidade» continua lendo apenas o `por_colab` da lavra. Pode omitir uma A11 existente somente na nova lista datada. `app/chamados/services/validacao.py:1364-1375` |
| F9 — Custo da retenção agregada | A consulta do defeito mensal passou a ocorrer também quando `com_motivos_por_dia=False`. Há cache por vínculo/mês, mas cada chave consulta `FolgaDia`. Custo efetivo de frota [nao verificado]. `app/folha/fora_da_folha.py:221-227,257-258`, `app/folha/portas_retencao.py:348-352`, `app/escala/models.py:1393-1397` |

## X_10 — bloqueios anteriores, um a um

| Bloqueio | Veredicto nesta volta |
|---|---|
| B1 — Retenção individual comunica ação errada | **Curado.** Distingue ausência de destino e falta de permissão, conserva o fio e devolve o aviso. `app/folha/portas_retencao.py:353-358`, `app/folha/fora_da_folha.py:355-365` |
| B2 — Supressão indevida da agregada | **Curado quanto à supressão.** Exige identidade do vínculo e mês medidos. Permanece F6 quanto ao destino da agregada. `app/escala/services/cadastro_realidade.py:1126-1133,1215-1228` |
| B3 — Universo de apenas duas competências | **Curado para a terceira competência aberta consecutiva.** A ampliação apresenta os novos bloqueios B2 e B3 deste laudo. `app/escala/services/cadastro_realidade.py:659-669` |
| B4 — Ordem cadastral falsa após desempate | **Curado no contraexemplo original.** Resposta BATIDA ou ESTRUTURA elimina a A11 datada. Resposta `None` conserva o aviso. `app/escala/services/cadastro_realidade.py:1336-1345` |

Os sete bloqueios históricos reproduzidos dentro de x_10 ficam assim.

| Bloqueio histórico | Resultado |
|---|---|
| Segundo juiz do fio | Curado no escritor. `app/folha/portas_retencao.py:383-407` |
| Data escondida | Curado no HTML e PDF da lista. `app/templates/escala/cadastro_x_realidade.html:31`, `app/escala/services/cadastro_realidade.py:1436-1444` |
| C14 consulta dia errado | Curado. A presença da C14 obriga o ramo que deriva `dia` da chave da iteração. `app/escala/services/cadastro_realidade.py:1311-1339` |
| Fotografia vence juiz atual | Curado na discordância da F6. A fotografia isolada apresenta B2 deste laudo. `app/escala/services/cadastro_realidade.py:1312-1343` |
| Relavra de entregue | Descartado como bloqueio pela decisão x_2, conforme a natureza da projeção. `app/folha/models.py:284-305` |
| Substituição da ação de outra causa | Curado. A prioridade da ausência parcial permanece. `app/folha/portas_retencao.py:14-17,383-403` |
| Ausência de publicação | Curado para avisos plurais existentes no universo percorrido. Permanece B3 deste laudo. `app/folha/portas_retencao.py:411-417`, `app/escala/services/cadastro_realidade.py:663-681` |

## 1. UM DONO

O resultado esperado para os dois dias da medida fornecida é:

| Dia | Resumo e detalhe da Folha | Lista admin |
|---|---|---|
| 13/12 | Admin · Validar no fio · aviso cadastral | A11 · CADASTRO · 13/12 |
| 16/12 | Colab · Responder no app · aviso cadastral | A11 · CADASTRO · 16/12 |

Fundamento em `x_4_medida.txt:4`, `app/folha/retrato_folha.py:580-600,1121-1127,1192-1206`. Resultado efetivo após o pouso [nao verificado].

- **Escritor:** preserva fio e verbo recebidos do C19. O aviso cadastral é publicado separadamente. `app/folha/portas_retencao.py:369-407`
- **Resumo e detalhe:** compartilham os rótulos da publicação, com o defeito de autorização B1. `app/folha/retrato_folha.py:1121-1127,1192-1206`
- **PDF e Raio-X da Folha:** exibem o LED com os donos agregados e suas contagens. A ação operacional individual de cada data não integra essas apresentações. `app/folha/views_retrato.py:440-459,535-542`
- **Retenção individual:** o fio colab sem endereço administrativo conserva a indicação de responder à pergunta. `app/folha/fora_da_folha.py:47-57,355-365`

O Vigia continua dando precedência à porta do C19. A classificação cadastral da lista atua nos dias sem porta. `app/chamados/services/vigia_fio.py:644-667`

## 2. SEMÂNTICA

| Campo | Escritor, significado e leitores |
|---|---|
| `dono` da linha | Fio agregado da pessoa, escrito em `montar_linhas`. Consumido por `fio_da_linha`, baldes e LED. `app/folha/retrato_folha.py:478-491,1331-1353` |
| `fio`, `dono` da tarefa | Saída operacional C19 e balde correspondente. Consumidos pela agregação, apresentação diária e retenção individual. `app/folha/portas_retencao.py:383-403`, `app/folha/fora_da_folha.py:263-289` |
| `acao` | Verbo, rota, ausência e, quando aplicável, turno e alvo. Consumido pela gaveta para consultar o destino vigente. `app/folha/portas_retencao.py:149-153,247-267,397-403` |
| `enderecos` | Ofertas estruturadas, enriquecidas com EC/posto quando há Plano de Folgas. `app/chamados/services/tarefa_do_dia.py:925-950`, `app/folha/portas_retencao.py:390-403` |
| `destinos` | Referências resumidas tela/id, mantidas para o acervo. `app/folha/portas_retencao.py:394-403` |
| `aviso_cadastral` | Classificação L-099, data, vínculo, posto e texto. Consumido pela Folha e pela A11 datada. `app/folha/portas_retencao.py:369-381,411-417`, `app/escala/services/cadastro_realidade.py:668-681` |
| `avisos_cadastrais` | Projeção plural do aviso diário, também aceita no formato legado. `app/folha/retrato_folha.py:1272-1276,1365-1366` |
| `tarefas_retencao` | Acervo das publicações diárias e bloqueios do export. `app/folha/retrato_folha.py:1332-1355` |

A data do aviso é a da célula retida. O Plano usa o mês civil dessa data. `dia_do_turno` é transportado separadamente para localizar a operação quando necessário. `app/folha/export.py:1373-1374`, `app/folha/portas_retencao.py:149-153,369-378`, `app/escala/services/cadastro_realidade.py:865-869`

Os dois vocabulários de dono mantêm significado próprio. `app/folha/portas_retencao.py:374-384`

## 3. FOTO

| Caso | Comportamento |
|---|---|
| Fotografia antiga com aviso plural | Recupera o aviso. Na ausência do EC gravado, consulta o vínculo histórico em lote. `app/folha/portas_retencao.py:411-417`, `app/escala/services/cadastro_realidade.py:671-681` |
| Fotografia anterior aos avisos e tarefas | Conserva o fio agregado e os mecanismos legados. `app/folha/retrato_folha.py:478-491,1096-1099,1141-1143` |
| Linha mista | Exibe a distribuição de datas por dono. Cor e filtro continuam pertencendo ao balde agregado da pessoa. `app/folha/retrato_folha.py:603-629,660-664` |
| União | Concatena publicações e agrega o fio das partes. Permanece F3. `app/folha/retrato_folha.py:1037-1048` |
| DP sem edição de escala | Retira o link do Plano. `app/colaboradores/views.py:1003-1006`, `app/folha/retrato_folha.py:1133-1137` |
| Usuário sem permissão de Retrato | A consulta retorna um queryset vazio. `app/colaboradores/views.py:981-991` |
| Colaborador sem vínculo | Não publica o aviso de folga indefinida. O C19 pode publicar a ação de vínculo. `app/folha/portas_retencao.py:18-20,346-352`, `app/chamados/services/tarefa_do_dia.py:778-784` |

A lista A11 independe dos `enderecos` operacionais. Se faltar o vínculo recuperável, apresenta «Sem vínculo publicado para o dia». `app/escala/services/cadastro_realidade.py:673-681,865-872`

## 4. LISTA

**C15 saiu inteira desta funcionalidade.** A assinatura nova utiliza A11 no produtor, no registro do juiz e na apresentação. A ocorrência `MatrizC15Test` pertence a outro selo. `app/escala/services/cadastro_realidade.py:677-681,1279`, `app/folha/tests/test_os6_fio_unico_sem_banco.py:200`

A medida fornecida contém 500 dias com aviso, dos quais 401 pertencem a pessoas já presentes pela A11 agregada. Isso não demonstra identidade de vínculo e mês entre as assinaturas. Cobertura efetiva dos 500 dias após o pouso [nao verificado]. `x_4_medida.txt:1-3`, `app/escala/services/cadastro_realidade.py:1217-1222`

O desempate F6 volta ao juiz atual ou reaproveita a resposta atual da C11. A C14 usa a data da própria iteração. `app/escala/services/cadastro_realidade.py:1319-1343`

**Consumidores de `dias_na_lista`:**

- **Reatamento:** conserva seu universo próprio, consultando diretamente o produtor C11 e exigindo pai LIMBO na fila. `app/chamados/management/commands/reatar_beco_folga_ao_limbo.py:51-72`
- **Alarme:** uma A11 datada pode retirar um dia sem porta do fio morto e encaminhá-lo para `fio_do_admin`. A A11 obsoleta do bloqueio B2 também pode provocar essa retirada indevida. `app/chamados/services/vigia_fio.py:196-208,268-279`
- **Disputa/backfill:** o comando seleciona dias classificados como `sem_porta`. A inclusão na lista pode retirar candidatos. A execução do comando é sob ordem. `app/chamados/management/commands/backfill_fio_morto_e4b.py:79-82,539`, `app/config/crons.py:888-889`

A exclusão usa corretamente K6 por empresa e competência. O defeito está na caminhada quando a atual já foi entregue, conforme B3. `app/folha/export.py:693-706`, `app/ponto/services/esmeril_espelho.py:47-54`

## 5. DINHEIRO

**Nenhuma mudança direta de minuto, fechamento ou conteúdo do TXT foi identificada.**

1. A geração do TXT obtém a apuração em somente leitura e chama `classificar_export`. `app/folha/views.py:182-188`
2. A classificação consulta o retentor vigente, que lê as células julgadas. `app/folha/export.py:1096-1101,1356-1392`
3. A publicação cadastral é posterior à classificação e à obtenção dos dias retidos. `app/folha/fora_da_folha.py:150-169,218-258`
4. As rubricas do TXT continuam saindo dos fechamentos e da seleção de entrada. `app/folha/export.py:826-850`
5. O cron do Retrato chama o lavrador, cujo escritor atualiza `RetratoFolha.linhas` e `lavrado_em`. `app/config/crons.py:1774-1776`, `app/folha/management/commands/lavrar_retrato_folha.py:65-79`

A medição monetária de escala certa consulta `assinaturas_do_colab` diretamente. A nova identidade da A11 somente é registrada quando o chamador fornece o dicionário `medida`. `app/escala/services/escala_certa.py:42`, `app/ponto/services/esmeril_espelho.py:115-119`

Igualdade de minutos e hashes da frota em produção [nao verificado].

## 6. LEIS

A **L-129 permanece vigente**. A precedência do colaborador com pergunta exigível continua dentro do C19. `app/docs/LEIS.md:151`, `app/chamados/services/tarefa_do_dia.py:814-847`

A **L-099** continua atribuindo ao CADASTRO o defeito de folga, inclusive antes da paridade das batidas. A inconsistência remanescente está no consumo da fotografia descrito em B2. `app/docs/LEIS.md:124`, `app/ponto/management/commands/e6_oraculo.py:98-110`

O predicado da **C11** mantém célula indefinida, pergunta viva sem porta, defeito mensal e condições de âncora terminal ou M1. `app/escala/services/cadastro_realidade.py:538-609`

A F6 conserva sua autoridade. O caso de A11 isolada fica fora da consulta de desempate. `app/docs/PROMPTS.md:1858`, `app/escala/services/cadastro_realidade.py:1312-1336`

## 7. SELO

O recibo fornecido em `x_9_red_mutantes.txt:1-8` registra controle de 263 testes verdes e morte dos seis mutantes B1–B4, D1 e D2. [nao verificado]

Os testes mordem comportamento e dados, incluindo preservação do fio, autorização, vínculo histórico, cardinalidade e consulta ao juiz. Também conferem texto e links no HTML e PDF. `app/folha/tests/test_dono_cadastral_do_dia.py:216-300,422-464,573-614`

**Limites da certificação:**

- A fixture da disputa respondida inclui o chamado-container, produzido normalmente pela emissão de disputa. Porém, força veredito, DNA, ata e protestos mediante atualização direta. Reprodução integral pelos escritores naturais [nao verificado]. `app/chamados/services/disputa_emissao.py:602-628`, `app/folha/tests/test_dono_cadastral_do_dia.py:87-116`
- O selo B2 verifica cardinalidade das assinaturas, deixando escapar o destino da agregada em F6. `app/folha/tests/test_dono_cadastral_do_dia.py:476-482`
- O selo B3 cria fotografias diretamente e não cobre a correção cadastral seguida das relavras automáticas. `app/folha/tests/test_dono_cadastral_do_dia.py:552-571`
- A combinação C11 usa oferta DP artificialmente suprimida. Reprodução equivalente sem mock [nao verificado]. `app/folha/tests/test_dono_cadastral_do_dia.py:679-702`

**Os 13 vermelhos da volta h:** os três motivos de reprovação estão removidos na fonte atual. Desapareceram a derivação pelo carimbo, o `except-pass` e os imports diretos das ofertas pela retenção individual. `app/escala/services/cadastro_realidade.py:1126-1133`, `app/folha/fora_da_folha.py:352-365`

A execução integral dos selos sobre f4j está [nao verificado]. A captura das variáveis do laço está presente na cópia. `app/folha/tests/test_dono_cadastral_do_dia.py:283-284`

## 9. LAVRA DO ESMERIL

Os dois campos são justificáveis como testemunhas necessárias para a supressão segura da A11 agregada.

- `medido_ate` identifica o fim efetivamente medido, independente do instante de gravação.
- `ecs_a11` identifica o vínculo que efetivamente produziu a assinatura, inclusive sem células.

Ambos provêm da medição existente. `app/ponto/services/esmeril_espelho.py:115-119,250-283`

O escritor continua sendo `lavrar` → `gravar_lavra`, com o snapshot como autoridade. `app/ponto/services/esmeril_espelho.py:348-382`

### Censo dos leitores de `ler_lavra`

| Leitor | Lavra antiga sem os campos novos |
|---|---|
| Cadastro x Realidade | Conserva as duas A11 quando houver agregada e datada. `app/escala/services/cadastro_realidade.py:1126-1133,1215-1228` |
| Aplicação da proposta | Lê `proposta` e `por_colab`. `app/escala/views.py:728-741` |
| Escala automática | Lê `por_colab`. `app/escala/services/escala_auto.py:168-185` |
| Validação de chamados | Lê `por_colab` e o vínculo atual. Permanece F8. `app/chamados/services/validacao.py:1364-1375` |
| Pautas do Esmeril | Consomem as assinaturas anteriores normalmente. `app/ponto/services/pautas_do_esmeril.py:57-61` |
| Pauta semanal | Lê `por_assinatura`. `app/ponto/services/esmeril_espelho.py:410-419` |
| Comando Esmeril | Imprime assinaturas, universo e carimbo. `app/ponto/management/commands/esmeril_espelho.py:17-24` |
| API da mensageria | Seleciona explicitam

[truncado em 20000 de 23700 caracteres]

## 18/12 23:38 · sessao c0f5100098d2 · PISTA-PESO · construtor · origem=Code

RESUMO: verde | proximo: Code conferir RED-CERTO e volta intermediaria | onde: bin/tests/test_pista_admissao.sh:752

## Entrega

| Arquivo | Linhas |
|---|---:|
| `bin/pista.sh` | 312 |
| `bin/pista_roda.sh` | 152 |
| **Produção** | **464** |
| `bin/tests/test_pista_admissao.sh` | 762 |

A meta D13 foi excedida. A produção inclui publicação indivisível, retenção, leitura concorrente de recibos e diagnóstico administrativo, além da preparação e execução preservadas do predecessor. O selo incorpora integralmente as 129 linhas dos predecessores, os dublês e os 16 casos. `bin/pista.sh:112-201`, `bin/pista_roda.sh:34-145`, `bin/tests/test_pista_admissao.sh:553-683`.

**Execução local:** 16 casos passaram. Os 16 mutantes abaixo foram exercitados individualmente e todos devolveram rc 1 por `AssertionError`. Certificação independente pelo Code, inteira de pouso e APROVA-DIFF [nao verificado]. `bin/tests/test_pista_admissao.sh:280-762`.

### Decisões da implementação

- Peso padrão oito, FIFO por ordem de publicação e reserva ponderada sob a mesma exclusão. `bin/pista.sh:130-182`.
- `docker run` anexado, imagem conferida por ID, credenciais e montagens preservadas, captura direta do log. `bin/pista_roda.sh:34-112`.
- Reserva conservada diante de morte do dono, término inconclusivo ou falha de limpeza. `bin/pista.sh:98,185-201`, `bin/pista_roda.sh:136-145`.
- Ping conserva as posições antigas, acrescenta os pesos e repete a data no final para atender à expressão regular do cliente. `bin/pista.sh:279-291`, `bin/suite.sh:501-512`.
- SHA novo exige oito caracteres ou mais para atender ao formato do cliente. IDs históricos de sete continuam consultáveis. `bin/pista.sh:22,76-82,130-133`.
- A migração inicial mantém 200 terminados em `runs`. As consultas resolvem IDs exatos nas duas pastas. `bin/pista.sh:68-82,112-127,185-238`.

O estado persistido acrescenta `peso`, `ordem`, `dono` e `cancelando`. `.ordem` guarda o contador de publicação. O diagnóstico reutiliza `resumo`, e a reserva reutiliza `inicio`. `.pedido-*` constitui armazenamento temporário da publicação. `bin/pista.sh:50,56,157-170,185-201`, `bin/pista_roda.sh:136-145`.

**LEI-AKITA** — origem `bin/pista.sh` e `bin/pista_roda.sh`, testemunha `peso` e `inicio`, RED `bin/tests/test_pista_admissao.sh`, demais leitores conforme censo, juízes novos 0.

## Instalação e volta

1. **Medir e guardar.** Medir duas horas por pista antes da troca, com suites/hora, duração média, latência de estado e carga. Guardar cópias, modos e hashes do par instalado e inventário dos recibos. A migração com 5.566 entradas está exercitada em `bin/tests/test_pista_admissao.sh:490-516`. Medidas reais [nao verificado].

2. **Fechar os produtores.** Uma pista por vez. Pausar ACORDA pela porta `bin/pausar.sh`, suspender despachos manuais e fechar novas entradas, inclusive canais de sessões SSH existentes e produtores locais. Conferir a pausa e a geração. `bin/pausar.sh:34-42,74-91`, `bin/acorda.py:217-243`. Configuração administrativa efetiva [nao verificado].

3. **Drenar a geração antiga.** Com a entrada fechada, comprovar que a unidade administrativa contendo todos os produtores e descendentes está vazia. Conferir pedidos sem rc e containers de jobs e auxiliares. Quando essa contenção for desconhecida, usar reinicialização controlada com entradas persistentemente desabilitadas, conferência do novo boot e do daemon reiniciado. O selo usa os predecessores fornecidos, com trava herdável representando a contenção. Exercita suspensão antes de `mkdir`, durante `setsid` e na coleta Docker. `bin/tests/test_pista_admissao.sh:553-683,686-722`. Barreira real [nao verificado].

4. **Trocar o par e migrar.** Instalar `bin/pista.sh` como `$HOME/pista/pista.sh` e `bin/pista_roda.sh` como `$HOME/pista/roda.sh`, ambos executáveis. Sob a barreira, executar:

   ```bash
   env -u SSH_ORIGINAL_COMMAND "$HOME/pista/pista.sh" --arquiva
   ```

   Conferir rc, hashes, inventário dos recibos e limite de 200 terminados. O selo compara o par byte a byte, migra e consulta recibos antigos e novos. `bin/pista.sh:259-278`, `bin/tests/test_pista_admissao.sh:723-734`.

5. **Conferir e reabrir.** Testar ping, estado e um pedido de certificação em oito, conferindo espera, log e certificador antes da reabertura. Repetir na segunda pista. Soltar a pausa do ACORDA e realizar a medição posterior de duas horas. `bin/tests/test_pista_admissao.sh:280-304,437-451`, `bin/pista_certifica.sh:48-119`. Certificação real, reabertura, medidas e RELATO [nao verificado].

6. **Volta.** Caso B já tenha sido publicado, voltar e certificar seu cliente primeiro. Fechar pela mesma barreira, drenar e executar: [nao verificado]

   ```bash
   env -u SSH_ORIGINAL_COMMAND "$HOME/pista/pista.sh" --volta
   ```

   A conferência das colisões precede os movimentos. Em erro, preservar ambos os lados. Conferir inventário, restaurar o par anterior com seus modos e hashes, testar recibos pelo predecessor e reabrir. A prova local inclui colisão e leitura dos recibos após restauração. `bin/pista.sh:259-278`, `bin/tests/test_pista_admissao.sh:735-750`. Volta real [nao verificado].

### Reserva inconclusiva

Fechar a entrada e estabelecer a barreira do passo 3. Identificar o ID exato e comprovar que executor, descendentes e eventual operação pendente do daemon perderam a possibilidade de lançar o job. Preservar os logs e o resultado comprovado. Conferir remoção da cópia e sucesso do `git worktree prune`.

Sob `.admissao`, publicar `resumo`, `fim` e, por último, `rc` por arquivos temporários seguidos de rename. Preservar um rc existente. Sem prova do resultado real, registrar infraestrutura 71. Usar 130 para cancelamento confirmado. Executar `--arquiva` após resolver os pendentes e conferir novamente estado, espera, log e peso. `bin/pista.sh:33,50,112-127,203-238,259-278`, `bin/pista_roda.sh:62-112`.

Reconciliação real [nao verificado]. A causalidade do rc 137 concorrente com cancelamento e a eficácia de um kill anterior ao nascimento tardio do container permanecem no saldo do contrato integral do `cancela`. A reserva continua conservada. `bin/pista.sh:240-257`, `bin/pista_roda.sh:75-112`.

## Mutantes

Cada bloco é aplicável isoladamente sobre a entrega. Os casos indicados falharam por asserção na execução local.

### 01. Restaurar duas vagas fixas — caso01

```diff
--- a/bin/pista.sh
+++ b/bin/pista.sh
@@ -176,7 +176,7 @@
     fila = [o for o in ds if not (o / "inicio").exists()]
     if not fila or min(fila, key=ordem) != d:
         return False
-    if medida(ds)[0] + peso(d) > capacidade:
+    if sum((o / "inicio").exists() for o in ds) >= 2:
         return False
     grava(d / "inicio", agora())
     return True
```

### 02. Separar conferência e reserva — caso02

```diff
--- a/bin/pista.sh
+++ b/bin/pista.sh
@@ -178,7 +178,6 @@
         return False
     if medida(ds)[0] + peso(d) > capacidade:
         return False
-    grava(d / "inicio", agora())
     return True
 
 
--- a/bin/pista_roda.sh
+++ b/bin/pista_roda.sh
@@ -132,6 +132,7 @@
             if admite(R, capacidade):
                 break
         time.sleep(INTERVALO)
+    grava(R / "inicio", agora())
     try:
         rc, resumo = suite() [nao verificado]
         grava(R / "resumo", resumo)
```

### 03. Ordenar pelo ID textual — caso03

```diff
--- a/bin/pista.sh
+++ b/bin/pista.sh
@@ -174,7 +174,7 @@
 def admite(d, capacidade):
     ds = ativos()
     fila = [o for o in ds if not (o / "inicio").exists()]
-    if not fila or min(fila, key=ordem) != d:
+    if not fila or min(fila, key=lambda o: o.name) != d:
         return False
     if medida(ds)[0] + peso(d) > capacidade:
         return False
```

### 04. Aceitar peso impossível — caso04

```diff
--- a/bin/pista.sh
+++ b/bin/pista.sh
@@ -143,8 +143,6 @@
         else:
             raise Recusa(f"pista: opcao desconhecida: {op}", 64)
     with trava():
-        if par > nucleos():
-            raise Recusa("pista: peso excede os nucleos")
         segundo = subprocess.check_output(["date", "+%m%d%H%M%S"], text=True).strip()
         t = datetime.strptime("2000" + segundo, "%Y%m%d%H%M%S")
         while True:
```

### 05. Converter falha de nproc em cancelamento — caso05

```diff
--- a/bin/pista_roda.sh
+++ b/bin/pista_roda.sh
@@ -127,7 +127,7 @@
                 if peso(R) > capacidade:
                     raise Recusa("peso excede capacidade atual")
             except Recusa as e:
-                terminal(R, 71, str(e))
+                terminal(R, 130, str(e))
                 return
             if admite(R, capacidade):
                 break
```

### 06. Retirar exclusividade do ID — caso06

```diff
--- a/bin/pista.sh
+++ b/bin/pista.sh
@@ -149,7 +149,7 @@
         t = datetime.strptime("2000" + segundo, "%Y%m%d%H%M%S")
         while True:
             id = t.strftime("%m%d%H%M%S") + "_" + sha[:8]
-            if not any(os.path.lexists(raiz / id) for raiz in (RUNS, ARQUIVO)):
+            if True:
                 break
             t += timedelta(seconds=1)
             if t.year > 2000:
```

### 07. Aceitar PID reciclado — caso07

```diff
--- a/bin/pista.sh
+++ b/bin/pista.sh
@@ -62,7 +62,7 @@
 
 def dono_vivo(d):
     dono = le(d / "dono")
-    return bool(dono and dono == identidade(dono.split()[0]))
+    return bool(dono and identidade(dono.split()[0]))
 
 
 def jobs():
```

### 08. Liberar peso pela morte do dono — caso08

```diff
--- a/bin/pista.sh
+++ b/bin/pista.sh
@@ -96,7 +96,7 @@
 
 
 def medida(ds):
-    voo = sum(peso(d) for d in ds if (d / "inicio").exists())
+    voo = sum(peso(d) for d in ds if (d / "inicio").exists() and dono_vivo(d))
     return voo, sum(peso(d) for d in ds) - voo
 
 
```

### 09. Publicar rc 130 antecipadamente — caso09

```diff
--- a/bin/pista.sh
+++ b/bin/pista.sh
@@ -245,7 +245,7 @@
             print(f"pista: {id} ja terminou rc={rc}")
             return
         grava(d / "cancelando", agora())
-        if not (d / "inicio").exists():
+        if True:
             terminal(d, 130, "cancelado")
             print(f"pista: {id} cancelado")
             return
```

### 10. Interpretar inspect recusado como ausência comprovada — caso10

```diff
--- a/bin/pista_roda.sh
+++ b/bin/pista_roda.sh
@@ -93,8 +93,11 @@
             return 71, "pista: infraestrutura: " + str(e)
         rc_run = filho.wait()
     # Um retorno de run sozinho (inclusive 125) nao prova que o daemon terminou.
-    status = comando("docker", "inspect", "-f", "{{.State.Status}} {{.State.ExitCode}} {{.State.OOMKilled}}",
-                     "pista_" + id).split()
+    try:
+        status = comando("docker", "inspect", "-f", "{{.State.Status}} {{.State.ExitCode}} {{.State.OOMKilled}}",
+                         "pista_" + id).split()
+    except subprocess.CalledProcessError:
+        return 71, "pista: infraestrutura"
     if len(status) != 3 or status[:2] != ["exited", str(rc_run)] or status[2] not in ("true", "false"):
         raise Recusa("docker run/inspect inconclusivo")
     rc, oom = rc_run, int(status[2] == "true")
```

### 11. Suprimir log até o término — caso11

```diff
--- a/bin/pista_roda.sh
+++ b/bin/pista_roda.sh
@@ -79,7 +79,7 @@
             return 130, "cancelado"
     except (OSError, Recusa, subprocess.CalledProcessError, TypeError) as e:
         return 71, "pista: infraestrutura: " + str(e)
-    with (R / "log").open("wb") as log:
+    with (R / ".log.novo").open("wb") as log:
         try:
             filho = subprocess.Popen(["docker", "run", "--name", "pista_" + id, "--cpus", par,
                 "--memory", "6g", "--network", "pista_net", "--env-file", P / "env_pista",
@@ -92,6 +92,7 @@
         except OSError as e:
             return 71, "pista: infraestrutura: " + str(e)
         rc_run = filho.wait()
+    (R / ".log.novo").rename(R / "log")
     # Um retorno de run sozinho (inclusive 125) nao prova que o daemon terminou.
     status = comando("docker", "inspect", "-f", "{{.State.Status}} {{.State.ExitCode}} {{.State.OOMKilled}}",
                      "pista_" + id).split()
```

### 12. Omitir prune depois da remoção — caso12

```diff
--- a/bin/pista_roda.sh
+++ b/bin/pista_roda.sh
@@ -65,6 +65,8 @@
                 "saas-hasner-core:latest", "rm", "-rf", "/w/" + id)
     if W.exists():
         raise Recusa("remocao da copia inconclusiva")
+    if not W.exists():
+        return
     with trava(".prepara") as fd:
         comando("git", "-C", P / "repo", "worktree", "prune", fd=fd)
 
```

### 13. Consultar Docker sob exclusão global — caso13

```diff
--- a/bin/pista_roda.sh
+++ b/bin/pista_roda.sh
@@ -93,8 +93,9 @@
             return 71, "pista: infraestrutura: " + str(e)
         rc_run = filho.wait()
     # Um retorno de run sozinho (inclusive 125) nao prova que o daemon terminou.
-    status = comando("docker", "inspect", "-f", "{{.State.Status}} {{.State.ExitCode}} {{.State.OOMKilled}}",
-                     "pista_" + id).split()
+    with trava():
+        status = comando("docker", "inspect", "-f", "{{.State.Status}} {{.State.ExitCode}} {{.State.OOMKilled}}",
+                         "pista_" + id).split()
     if len(status) != 3 or status[:2] != ["exited", str(rc_run)] or status[2] not in ("true", "false"):
         raise Recusa("docker run/inspect inconclusivo")
     rc, oom = rc_run, int(status[2] == "true")
```

### 14. Varredura histórica com subprocesso por entrada — caso14

```diff
--- a/bin/pista.sh
+++ b/bin/pista.sh
@@ -184,6 +184,8 @@
 
 def estado():
     with trava():
+        for antigo in ARQUIVO.iterdir():
+            subprocess.check_output(["cat", antigo / "rc"])
         ds = jobs()
         abertos = sorted((d for d in ds if not (d / "rc").exists()), key=ordem)
         fins = sorted((d for d in ds if (d / "rc").exists() and len(d.name) == 19), key=fim_ordem)
```

### 15. Consultar somente runs — caso15

```diff
--- a/bin/pista.sh
+++ b/bin/pista.sh
@@ -75,7 +75,7 @@
 
 def acha(id):
     if ID.fullmatch(id):
-        for raiz in (RUNS, ARQUIVO):
+        for raiz in (RUNS,):
             if (raiz / id).is_dir():
                 return raiz / id
     raise Recusa("pista: id desconhecido", 64)
```

### 16. Mover recibos antes da conferência de colisões — caso16

```diff
--- a/bin/pista.sh
+++ b/bin/pista.sh
@@ -265,8 +265,6 @@
                 raise Recusa("pista: ha pedidos pendentes")
             ARQUIVO.mkdir(exist_ok=True)
             antigos = sorted(ARQUIVO.iterdir())
-            if any(os.path.lexists(RUNS / d.name) for d in antigos):
-                raise Recusa("pista: colisao historica")
             if sys.argv[1:] == ["--arquiva"]:
                 arquiva()
             elif sys.argv[1:] == ["--volta"]:
```

**Pendente de certificação:** conferência independente dos REDs e mutantes, volta intermediária, inteira, APROVA-DIFF, instalação nas pistas e medidas operacionais [nao verificado].

## 18/12 23:32 · sessao 3b13e7c0e8a8 · MOTOR-LE-O-TURNO · verificador · origem=Code

RESUMO: vermelho | proximo: corrigir D1 e D5 do brief antes do construtor | onde: app/ponto/tests/test_teto_vira_aviso.py:796

**A. Aval**

- Conferem a pertença ao dia 16, o vão de 180 min, a regra de 6 h e o fechamento de 1.287 min dentro das 26 h. A autorização do dia 17 não alcança a jornada do dia 16, pelas L-085 e L-097. (`app/docs/LEIS.md:117-119`, `app/ponto/motor_calculo_v2.py:2663-2693`)
- Os 747 min correspondem a 120 HE50 + 627 HE100 na candidata. A main medida tem HE zero nos dois dias. x_2 corrige o erro factual de x_1 sem alterar sua decisão. (`x_4_desenho.md:7-30`, `x_2_registros.md:4`)
- Os seis sítios do motor existem e correspondem ao pedido de cura do laudo. A pendência efetiva precisa ser reapurada pela porta existente. (`app/ponto/motor_calculo_v2.py:1562,1743,1820,1928,2663,3044`, `app/ponto/portas/he.py:178-250`)
- A unicidade na frota inteira, o hash implantado e o corte INTERVALO-REFATORA-NO-JUIZ-1812-1615 estão [nao verificado]. O laudo registra 10.019 dias sem leitura. Isso limita a certificação do alcance, mas não invalida o destino do caso medido.

**B. Execução**

- D1 reutiliza o envelope existente. Nos 19 pares fornecidos, somente col879 satisfaz o recorte. Os outros 18 ficam contemplados, incluindo os onze de origem. (`app/ponto/turnos.py:224-240`, `x_6_medida_19_pares.txt:5-106`)
- D1 encolhe genericamente a classe autorizada. O envelope cadastrado e o vão de 6 h respondem perguntas diferentes. Uma entrada às 08h pode caber no envelope até 09h mesmo após uma saída às 01h, com vão de sete horas. A equivalência causal está [nao verificado]. (`app/ponto/turnos.py:73-87,224-240`, `app/ponto/motor_calculo_v2.py:2663-2693`)
- D5(c) exige revisão. No `test_x2`, o primeiro par de 870 min permanece pendente até a materialização final. O segundo tem apenas 180 min. D1 não garante recuperar a pertença da main. (`app/ponto/tests/test_teto_vira_aviso.py:521-569`, `app/ponto/turnos.py:1450-1468,1515-1542`)
- **Bloqueio principal:** x_7 sustenta a ausência atual das três configurações dos primeiros N9 entre os 248 colaboradores com escala cruzada. O quarto N9 usa janela ativa, véspera de folga e afastamento pela L-084. D1 não elimina sua causa. Retirar os quatro testes contraria a condição expressa de x_4. (`x_7_janela_por_empresa.txt:3-10`, `app/ponto/tests/test_teto_vira_aviso.py:395-399,762-826`)

**C. Leis**

O aval permite conservar o caso medido e manter o motor intocado. A retirada dos N9, sem prova de eliminação das regressões pelas portas reais, contraria o PRINCÍPIO 7b. O recorte também precisa respeitar a classe autorizada e a autoridade única. (`CLAUDE.md:162-174,189-192`, `app/docs/LEIS.md:146`, `app/docs/CORTES.md:710`, `app/docs/PROMPTS.md:3497`)

**D. Pronto**

Verificável pelo RED de conservação de col879, onze casos de origem, três domingos adicionais, N9, controles e mutantes K1–K4. DIFF integral das competências 10–12 por rubrica e dia, incluindo HE recusada e a exceção da dobra devida. (`x_5_brief_do_construtor.md:23-27`, `app/ponto/tests/test_teto_vira_aviso.py:495-499,688-714,762-826`)

Execução, morte dos mutantes e DIFF final [nao verificado].

**perguntas de lei: 0**

_4636 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
