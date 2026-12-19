# CODEX-ESTADO

> Ultima resposta processada: **18/12/2026 23:18** · publicado em **18/12/2026 23:18** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 18/12 23:18 · sessao 1ed59820cc03 · LIMPEZA-3-ORIGEM-1212-2010 · construtor · origem=Code

RESUMO: verde 1 | proximo: Code conferir diff, RED e suite | onde: bin/tests/test_copias_por_obra.sh:4

Relatório gravado em [r.md](/tmp/tmp.Se5G3qYxfE/r.md).

## Diff

```diff
--- a/bin/tests/test_copias_por_obra.sh
+++ b/bin/tests/test_copias_por_obra.sh
@@ -4 +4,4 @@
-# Garante a secao literal, visivel e sem titulo acima, com nome e identidade unicos na skill. Nao julga o sentido de outra prosa.
+# Garante o titulo literal unico e as duas linhas normativas da secao recortada pelo juiz.
+# A unicidade textual usa as substrings de nome e identidade, normalizando espacos, tabs e caixa.
+# Aplica as vedacoes lexicais de marcacao e H1 do juiz.
+# Fora da garantia: equivalencia visual ou semantica de titulos Markdown, sentido da prosa de outras secoes e execucao da limpeza.
```

## Conferência das quatro frases

Referências às linhas após a edição.

| Frase | Conferência no juiz |
|---|---|
| 4 | Título literal único, recorte e comparação das duas linhas normativas. `bin/tests/test_copias_por_obra.sh:25-29,41-61` |
| 5 | Normalização de espaços, tabs e caixa, seguida da busca das duas substrings. `bin/tests/test_copias_por_obra.sh:41-51` |
| 6 | Vedações lexicais de marcação e H1. `bin/tests/test_copias_por_obra.sh:31-39` |
| 7 | Os limites declarados correspondem ao alcance das operações textuais do juiz e dos mutantes. `bin/tests/test_copias_por_obra.sh:30-61,65-168` |

D1 cumprida integralmente. D2 conferida byte a byte contra a base, preservando juiz, 20 MORDE, skill e ambos os `.ref`. `bin/tests/test_copias_por_obra.sh:4-168`, `.claude/skills/raias-e-pouso/SKILL.md:74-76`, `bin/tests/claude_md_regras.ref:1`, `bin/tests/claude_md_linhas.ref:1`.

## RED

Execução isolada do selo retornou **rc 0, com 20 MORDE vermelhos**. `bin/tests/test_copias_por_obra.sh:70-84,167-168`.

| MORDE | Mutantes executados |
|---|---|
| 1–3 | Seção apagada, limite 3, pouso apagado. `bin/tests/test_copias_por_obra.sh:86-94` |
| 4–7 | Comentário HTML, frase contrária, ref apagada, proibição de cópia suja apagada. `bin/tests/test_copias_por_obra.sh:95-116` |
| 8 | Duplicata literal. `bin/tests/test_copias_por_obra.sh:117-129` |
| 9–15 | Pre, details, cercas de crases e tis, comentário HTML, H1 ATX e H1 sublinhado. `bin/tests/test_copias_por_obra.sh:131-155` |
| 16 | Proibição com LEASE_PERDIDA apagada. `bin/tests/test_copias_por_obra.sh:157-159` |
| 17–20 | Duplicatas com dois espaços, tab, sublinhado e limite divergente. `bin/tests/test_copias_por_obra.sh:161-165` |

Leitores conferidos em `bin/regua.sh:138-145` e `bin/suite_impacto_host.sh:18-48`.

Suite integral, certificação do Code, APROVA-DIFF do opus e efeito em produção [nao verificado]. [nao verificado]

## 18/12 23:18 · sessao b5982bbc54e2 · PISTA-PESO · leitura · origem=Code

RESUMO: bloqueia 7 | proximo: reduzir o escopo do pouso A e reconstruir sobre x_6/x_7 | onde: bin/pista_roda.sh:147

## 1. Julgamento dos sete bloqueios da c5

Conferi os caminhos na cópia. Os três arquivos têm 1.894 linhas. A identidade Git da cópia e a execução independente dos selos e dos mutantes estão [nao verificado].

| Bloqueio | Julgamento | Classificação |
|---|---|---|
| B1 — ordenação concorrente com arquivamento | **Real.** A lista de candidatos sai da exclusão e posteriormente é ordenada. Se uma pasta desapareceu, `ordem()` pode chegar ao `stat()` inexistente. | Regressão da c5. `bin/pista_roda.sh:139-153`, `bin/pista.sh:143-160,443-469`. |
| B2 — criação definitivamente recusada | **Real.** Uma falha anterior ao envio pode deixar `rpc=create`. A recuperação exige evidência do nascimento de um container que jamais nascerá. | Regressão. O executor atual recolhe o retorno do `docker run` e prossegue para o recibo. `bin/pista_roda.sh:90-110`, `bin/pista.sh:350-353`, `x_7_roda_atual.sh:58-73`. |
| B3 — infraestrutura convertida em cancelamento | **Real.** A segunda consulta a `nproc` pode matar o executor antes da admissão. A recuperação publica 130 pela ausência de `inicio`. | Regressão introduzida pela admissão nova. `bin/pista_roda.sh:136-137,197-205`, `bin/pista.sh:179-186,382-384`. |
| B4 — perda do log cancelado | **Real.** O caminho de interrupção confirmada pula `coleta()` e remove o container. | Regressão. O executor atual captura stdout e stderr diretamente no arquivo. `bin/pista.sh:361-390,578-599`, `x_7_roda_atual.sh:58-64`. |
| B5 — prune omitido na retomada | **Real.** Diretório ausente encerra `limpa_copia()` antes do prune. | A falha de prune já podia passar despercebida no predecessor. A promessa de limpeza recuperável da c5 introduziu uma garantia descumprida. `bin/pista.sh:254-274,393-399`, `x_7_roda_atual.sh:71-73`. |
| B6 — barreira de instalação | **Procedente.** O predecessor pode estar suspenso antes de publicar a pasta e lançar o executor depois da troca. | Obrigação operacional de qualquer instalação segura. `x_6_servidor_atual.sh:24-27`, `bin/pista.sh:692-705`. A barreira efetiva nas pistas está [nao verificado]. |
| B7 — cobertura perdida | **Procedente como lacuna de prova.** `docker_lento` cobre criação lenta com executor vivo. Os testes de criação tardia e suspensão anterior ao start cobrem intercalamentos diferentes do start inconclusivo. | Garantia do desenho c5 insuficientemente provada. `bin/tests/test_pista_admissao.sh:440-460,718-745,777-814`. O efeito tardio do daemon real está [nao verificado]. |

**Conclusão:** quatro bloqueios são regressões diretamente introduzidas pelo desenho novo. Os outros três envolvem limpeza, instalação e suficiência do selo. O PRINCIPIO obriga a resolver essas pendências antes de pousar a c5 com seu contrato atual. `CLAUDE.md:163-174`.

## 2. O menor escopo que cumpre o aval literal

O corte é identificado em `app/docs/LEIS.md:557`. Seu conteúdo literal foi fornecido em `x_5_avais.txt:1-2` e `x_10_backlog.txt:1`.

| Decisão de x_4 | O que o aval exige | Escolha técnica |
|---|---|---|
| 1 | Admissão pela soma dos pesos e certificação em 8. | Persistência do peso. |
| 2 | Admissão correta. | FIFO, preservando a disciplina de fila existente em `x_7_roda_atual.sh:10-24`. |
| 3 | Impedir excesso de peso. | Exclusão indivisível e tratamento de reservas inconclusivas. |
| 4 | Duas pistas funcionando com a versão do repositório. | Procedimento de troca, fechamento e volta. |
| 5 | Retenção do histórico que prejudica o estado. | Limite de 200, arquivamento e consulta histórica. |
| 6 | Solucionar o custo das consultas. | Eliminar subprocessos por entrada histórica. |
| 7–10 | Preservar o instrumento e suas portas. | Gramática, campos adicionais, identidade exclusiva e manutenção da credencial no host. |
| 11 | Medição de duas horas antes e depois, por pista. | Procedimento de verificação e desligamento. |
| 12 | Versionar o servidor que possui o verbo `cancela`. | Redesenho completo do cancelamento, recuperação, SQL e auditoria. |

Fontes das decisões `x_4_pedido.md:20-31`. Fontes das obrigações `x_5_avais.txt:1-2`, `x_10_backlog.txt:1`.

### O contrato do cancela

**É de pouso próprio.** O contrato original assim determina expressamente, inclusive atribuindo a construção ao Ronald no srv-glpi. `app/docs/RELATO-ARQUIVO.md:45752`, `x_11_contrato_cancela.txt:1`.

A decisão 12 de x_4 incorporou esse trabalho e ainda acrescentou garantias de coordenação entre lançamento, cancelamento e recuperação. `x_4_pedido.md:31`.

Neste pouso, a interação do `cancela` com a reserva precisa ser correta, porque o servidor atual grava rc 130 antes de confirmar a saída do container. Usar esse rc como sinal de liberação de peso introduziria excesso de admissão. `x_6_servidor_atual.sh:47-54`, `CLAUDE.md:24-29`. [nao verificado]

A entrega integral do PISTA-PESO continua incluindo NOC, vercodex e as medidas operacionais. A adaptação da estimativa do cliente é necessária para que ele aproveite a capacidade ponderada, pois atualmente calcula duas vagas e divide a espera por dois. `x_5_avais.txt:1`, `bin/suite.sh:501-547`.

## 3. Comparação dos desenhos

| Critério | Remendo sobre x_6/x_7 | Prosseguir na c5 |
|---|---|---|
| Código de produção | Base de 129 linhas fornecida. Meta estimada de 230–350 linhas [nao verificado]. | 929 linhas, distribuídas em `bin/pista.sh:1-720` e `bin/pista_roda.sh:1-209`. |
| Selo | Meta estimada de 200–350 linhas [nao verificado]. | 965 linhas em `bin/tests/test_pista_admissao.sh:1-965`. |
| Admissão | Uma exclusão, peso, ordem e reserva persistidos. | Exclusão e índice de ativos já implementados. `bin/pista.sh:103-140,424-435`. |
| Execução | `docker run` anexado, log direto e preparação atual. | `create`, `start`, chamadas auxiliares, reconciliação e coleta posterior. `bin/pista_roda.sh:90-125,154-173`. |
| Histórico | `runs` limitado a ativos e terminados recentes. Migração inicial durante manutenção. | `runs`, `runs_antigos`, índice e arquivamento em lotes. `bin/pista.sh:103-140,443-469`. |
| Falha inconclusiva | Reserva conservada, diagnóstico explícito e reconciliação administrativa. | Recuperação automática parcial, com estados que podem conservar a reserva indefinidamente. `bin/pista.sh:350-353,372-374,408-421`. |

### Estados novos necessários no remendo

Proponho quatro informações persistidas ou reaproveitadas:

1. `peso`, gravado pelo `pede`.
2. `ordem`, estabelecida na publicação sob exclusão.
3. `dono`, com identidade estável do executor.
4. `inicio` como reserva existente até o término confirmado, com um marcador simples de pedido de cancelamento quando necessário.

Os mecanismos correspondentes já podem ser extraídos de `bin/pista.sh:82-91,143-160,424-435,489-524`. A suficiência da implementação menor ainda está [nao verificado].

A c5 acrescenta também `.ativos`, `.ordem`, `.pedido`, `rpc`, `cancelando` com fases distintas e `.fechada`, além de exclusões por operação, autorização, índice e arquivo. `bin/pista.sh:25-33,103-140,350-377,489-524,644-705`, `bin/pista_roda.sh:90-121`.

### Quais bloqueios desaparecem com o recorte?

| Bloqueio | Efeito esperado |
|---|---|
| B1 | Desaparece o intercalamento específico se a decisão FIFO inteira permanecer sob a exclusão curta. `bin/pista_roda.sh:139-153`. |
| B2 | Desaparece a dependência da marca `rpc=create`. A incerteza de um `docker run` continua exigindo reserva conservada. `bin/pista_roda.sh:90-110`, `x_7_roda_atual.sh:58-64`. |
| B3 | Exige tratamento explícito de falha de capacidade após aceite. `bin/pista_roda.sh:136-137`. |
| B4 | Desaparece a perda introduzida pela coleta posterior, preservando a captura direta. `x_7_roda_atual.sh:58-64`. |
| B5 | Desaparece a retomada automática que pula o prune. O retorno da limpeza precisa ser conferido e eventual falha informada. `bin/pista.sh:254-274`, `x_7_roda_atual.sh:71-73`. |
| B6 | Continua obrigatório. `x_6_servidor_atual.sh:24-27`. |
| B7 | Permanece a prova de consultas rápidas diante de abandonados. O intercalamento específico de `create/start` sai com esse mecanismo. `bin/tests/test_pista_admissao.sh:440-460,777-814`. |

### Limite decisivo do remendo

Simplesmente trocar as duas travas antigas por uma soma de pesos seria insuficiente. O `cancela` atual publica rc antes do encerramento, e a morte de um processo pode liberar sua trava enquanto o Docker continua executando. `x_6_servidor_atual.sh:51-54`, `x_7_roda_atual.sh:25-35,58-73`.

A solução menor precisa conservar a reserva quando houver possibilidade de execução. A garantia de liberação automática para toda falha de daemon fica como trabalho adicional, desde que a pista permaneça segura, o impedimento seja visível e haja procedimento administrativo comprovado. `CLAUDE.md:24-29,163-180`.

## 4. Instalação e volta

**Parar os pedidos da sessão e esperar `estado` mostrar a pista vazia é insuficiente.** Um `pede` antigo suspenso antes do `mkdir` ainda pode publicar um job. `x_6_servidor_atual.sh:24-27`.

### Quem mais produz pedidos

| Produtor | Evidência |
|---|---|
| Sessão e raias, inclusive chamada SSH direta | `app/docs/BACKLOG.md:2662-2663`. |
| `suite.sh`, incluindo tentativa na segunda pista | `bin/suite.sh:636-669`. |
| Voltas intermediárias, inteiras de pre-opus e pouso | `bin/volta_intermediaria.sh:71-78`. |
| **ACORDA**, independentemente de despacho novo da sessão | `bin/acorda.py:57-78,85-105,195-245`. |
| Cliente lançado pelo ACORDA | `bin/suite.sh:417-429`, `bin/tests/test_acorda.sh:409-424`. |

A inteira noturna do mapa também executa `manage.py test` diretamente. Seu agendamento e sua concorrência efetiva com os jobs da pista estão [nao verificado]. `bin/suite_impacto_mapa.py:2,476-481`.

### Procedimento proposto

Uma pista por vez, com janela administrativa de indisponibilidade e troca do par completo:

1. Guardar as versões anteriores, seus hashes e a medida de base. `x_5_avais.txt:1-2`, `x_4_pedido.md:23`.
2. Pausar o ACORDA pela porta existente, que usa `lanca.lock` e geração, além de suspender os despachos manuais. `bin/pausar.sh:34-42,74-91`, `bin/suite.sh:417-429`.
3. Impedir novas entradas no servidor, abrangendo sessões SSH existentes capazes de abrir novos canais e eventuais produtores locais. Deixar concluir os produtores já admitidos. A configuração administrativa disponível está [nao verificado].
4. Comprovar que a população de produtores antigos e seus descendentes chegou a zero sob essa barreira. Conferir também containers e pedidos sem rc. Um processo destacado por `setsid` merece atenção expressa. `x_6_servidor_atual.sh:25-27`, `x_7_roda_atual.sh:38-73`.
5. Com a entrada ainda fechada, migrar o histórico, instalar os dois arquivos, conferir os hashes e testar a porta. Reabrir somente depois da conferência do par. `x_4_pedido.md:23`, `CLAUDE.md:163-174`.

A barreira pode aproveitar uma unidade administrativa que contenha integralmente os produtores e descendentes. Sua existência nas pistas está [nao verificado]. Sem essa contenção, uma manutenção com reinicialização controlada e entrada desabilitada até a conferência do par oferece uma fronteira entre gerações de processos. Disponibilidade e adequação desse procedimento aos hosts estão [nao verificado].

**Volta:** fechar pela mesma barreira, drenar, devolver o histórico arquivado com verificação prévia de colisões, restaurar ambos os arquivos, conferir hashes e recibos e reabrir. Se o cliente ponderado já estiver publicado, voltar e certificar primeiro o cliente. `x_4_pedido.md:23,30`. [nao verificado]

## 5. Decisão pela lei viva

**DECIDIDO PELA LEI — PRINCIPIO, LEI-AKITA 1, 7 e 9, MENOS-E-MAIS: opção 2, reduzir o escopo técnico do pouso A | contestável.** `CLAUDE.md:10-11,26-32,163-180`. [nao verificado]

Razões:

- A origem do problema comprovado é a admissão por duas vagas fixas, agravada pela varredura do histórico. O dado recebido informa 16 trabalhadores em dez núcleos e consultas de estado de 32 e 13 segundos. `x_7_roda_atual.sh:10-35`, `x_6_servidor_atual.sh:34-40`, `x_5_avais.txt:1-2`.
- A sucessão de 4, 5 e 7 bloqueios, conforme os laudos fornecidos, decorre em parte das novas responsabilidades sobre o ciclo de vida do Docker. A c5 introduziu chamadas e fases adicionais que abriram os caminhos B1–B4. `bin/pista_roda.sh:90-153`, `bin/pista.sh:339-399`.
- O contrato do `cancela` possui fronteira própria. A extensão da decisão 12 é uma decisão técnica revisável pela PARADA 5. `app/docs/RELATO-ARQUIVO.md:45752`, `.claude/skills/paradas-e-avais/SKILL.md:40-46`.

O gatilho literal do LAÇO por arquivo repetido entre c4 e c5 não ocorreu, conforme os laudos fornecidos. A outra condição, repetição de testes vermelhos na inteira, está [nao verificado]. `CLAUDE.md:212-219`. [nao verificado]

A medida adicional exigida pelo corte LACO-MEDE-IMPACTO deve ser considerada. Impacto em colaboradores e minutos por competência, frequência dos bloqueios e produtividade das pistas estão [nao verificado]. A medida pertinente ao instrumento foi determinada diretamente pelo Ronald. `app/docs/CORTES.md:717`, `x_5_avais.txt:1`.

### Saldo para o BACKLOG

| Saldo | Dono proposto |
|---|---|
| Contrato integral do `cancela`: bancos exclusivos, término confirmado, auditoria e prevenção de nascimento posterior. | Ronald, conforme `app/docs/RELATO-ARQUIVO.md:45752`. |
| Recuperação automática de operações Docker inconclusivas, incluindo término real após morte do executor. | Sessão, construção Codex, se a medida justificar mecanismo adicional. `bin/pista.sh:350-407`, `CLAUDE.md:175-180`. |
| Limpeza recuperável de worktrees e helpers abandonados, além da limpeza normal necessária em A. | Sessão/Codex. `bin/pista.sh:254-274`, `x_7_roda_atual.sh:71-73`. |
| Pouso B: estimativa ponderada e compatibilidade dos consumidores. | Sessão/Codex. `bin/suite.sh:501-547,688-748`. |
| NOC e vercodex, consultas paralelas e indicação de ausência de resposta. | Sessão e mantenedor dos painéis. `x_5_avais.txt:1`. Código dos painéis [nao verificado]. |

A barreira de instalação, a segurança da reserva e a preservação dos recibos permanecem condições de A. O registro dos saldos segue o ESMERIL DO MARCO. `CLAUDE.md:163-170`, `.claude/skills/cura-e-selos/SKILL.md:23-27`.

## 6. Brief do construtor

### Decisões numeradas

1. Partir do par x_6/x_7 e preservar preparação, argumentos Django, imagem, credenciais, montagens e captura direta do log. `x_7_roda_atual.sh:37-73`.
2. Publicar pedido, peso, ordem e identidade do dono indivisivelmente. Garantir ID exclusivo também frente ao arquivo histórico. Reutilizar as propriedades da publicação da c5. `bin/pista.sh:489-524`.
3. Substituir vagas fixas por reserva ponderada e FIFO sob uma exclusão curta. Peso padrão oito. Peso impossível recusado sem ID. `bin/pista.sh:424-435`, `x_5_avais.txt:1`.
4. Manter cada operação Docker, Git e limpeza fora da exclusão global. Consultas devem responder independentemente da demora dessas operações. `x_7_roda_atual.sh:37-73`, `bin/suite.sh:501-505`.
5. Liberar reserva somente quando o encerramento estiver comprovado e o executor não puder lançar o job posteriormente. Uma falha comprovadamente anterior ao lançamento permite concluir infraestrutura. Resposta inconclusiva mantém reserva e exige diagnóstico. `bin/pista.sh:350-353,382-399`.
6. Coordenar o cancelamento com a admissão. Um pedido na fila pode ser retirado sob a mesma exclusão. Em voo, preservar a reserva até a confirmação do encerramento. O contrato completo segue seu pouso próprio. `x_6_servidor_atual.sh:47-54`, `app/docs/RELATO-ARQUIVO.md:45752`.
7. Arquivar os terminados antigos durante a migração inicial e incrementalmente depois. Manter os 200 recentes como escolha técnica, os oito exibidos e as consultas por ID. Nenhuma consulta percorre `runs_antigos`. `x_4_pedido.md:24-25`, `x_6_servidor_atual.sh:34-46`.
8. Preservar a gramática consumida pelo cliente. Expor no ping núcleos, peso reservado e peso na fila, conservando a data final. `bin/suite.sh:501-512`, `bin/pista.sh:621-628`.
9. Tratar variação de capacidade e falha de `nproc` explicitamente. Impedir nova admissão se a capacidade consultada for insuficiente. Mudança de núcleos durante execução nas pistas está [nao verificado]. `bin/pista_roda.sh:136-143`.
10. Entregar procedimento administrativo de instalação e volta, com prova usando o predecessor real e conferência do par. `x_6_servidor_atual.sh:24-27`, `x_7_roda_atual.sh:38-73`.

### Censo

| Papel | Sítio |
|---|---|
| Entrada, validação, publicação e cancelamento | `x_6_servidor_atual.sh:5-27,47-54`. |
| Escritor de início, pid, rc, fim, resumo e log | `x_7_roda_atual.sh:8-73`. |
| Leitores de recibos e estado | `x_6_servidor_atual.sh:28-46`. |
| Cliente, seleção de pista, pedido e coleta | `bin/suite.sh:501-547,589-606,636-809`. |
| Certificação | `bin/pista_certifica.sh:48-119`. |
| Leitura dos recibos de impacto | `bin/suite_impacto_estado.py:26-60`. |
| ACORDA e pausa | `bin/acorda.py:195-245`, `bin/pausar.sh:34-42,74-91`. |
| Selos consumidores do protocolo | `bin/tests/test_suite_pista_c16.sh:89,365`, `bin/tests/test_suite_pouso_na_pista.sh:133`, `bin/tests/test_suite_rota_pista.sh:59,477`, `bin/tests/test_acorda.sh:386`. |
| NOC, vercodex, crons externos e configuração SSH | [nao verificado]. |

### RED e mutantes

Casos a entregar pela porta real dos scripts, com dublês de infraestrutura e intercalamentos controlados.

| RED | Mutante que deve morrer |
|---|---|
| 1. Dez núcleos: 8+8 espera, 8+2 entra. Dezesseis: dois de 8 entram. | Restaurar as duas vagas fixas. `x_7_roda_atual.sh:25-35`. |
| 2. Dois pedidos disputam a última folga simultaneamente. | Separar conferência e reserva. `bin/pista.sh:424-435`. |
| 3. Primeiro da fila pesa 8, segundo pesa 2. Virada de ano. | Admitir qualquer pedido que caiba ou ordenar pelo ID textual. `x_7_roda_atual.sh:10-24`. |
| 4. Peso ausente vale 8. Peso impossível sai sem ID. | Aceitar peso acima da capacidade. `bin/pista.sh:477-493`. |
| 5. Falha de `nproc` após aceite. | Classificar infraestrutura como cancelamento. `bin/pista_roda.sh:136-137`. |
| 6. Pedidos simultâneos do mesmo SHA e colisão com histórico. | Restaurar `mkdir -p` sem exclusividade. `x_6_servidor_atual.sh:24-27`. |
| 7. Executor suspenso antes da publicação e PID reciclado. | Considerar ausência de `pid` como abandono. `x_7_roda_atual.sh:18-20`. |
| 8. Dono morto com container vivo. | Liberar reserva pela morte do dono. `bin/pista.sh:339-353`. |
| 9. Cancelamento durante preparação ou execução. | Liberar reserva pela publicação antecipada de rc 130. `x_6_servidor_atual.sh:51-54`. |
| 10. Falha definitiva anterior ao lançamento e lançamento inconclusivo. | Tratar ambos como ausência comprovada ou conservar indefinidamente a falha comprovada. `bin/pista_roda.sh:90-110`. |
| 11. Verde, vermelho e log parcial de execução interrompida. | Suprimir o log até a coleta terminal. `x_7_roda_atual.sh:58-64`. | [nao verificado]
| 12. Remoção da cópia seguida de falha no prune. | Considerar desaparecimento da pasta como conclusão do Git. `bin/pista.sh:254-274`. |
| 13. Vários abandonados e Docker lento, com `ping`, `estado` e `pede` concorrentes. | Executar recuperação Docker sob exclusão global. `bin/pista.sh:339-399`, `bin/tests/test_pista_admissao.sh:440-460`. |
| 14. Histórico de 5.566 entradas, nove pedidos, retenção e oito recibos visíveis. | Reintroduzir a varredura histórica com subprocesso por entrada. `x_6_servidor_atual.sh:34-40`. |
| 15. Arquivamento concorrente com `espera`, `log` e consulta a ID legado. | Procurar somente em `runs`. `bin/pista.sh:93-100`. |
| 16. Instalação com predecessor suspenso antes do `mkdir`, durante `setsid` e na coleta Docker. Volta com colisão. | Trocar o executor antes da barreira ou sobrescrever recibos. `x_6_servidor_atual.sh:24-27`, `x_7_roda_atual.sh:58-73`. |

Os 16 mutantes informados da c5 devem ser censados pela sessão e confrontados com o novo desenho. Os diffs individuais e sua execução estão [nao verificado]. Cada propried

[truncado em 20000 de 21178 caracteres]

## 18/12 23:16 · sessao 83de59fc9883 · ESCADA-PELA-COTA-1312-1825 · construtor · origem=Code

RESUMO: verde | proximo: Code conferir selo e encaminhar ao opus final | onde: bin/disjuntor.py:2974

**B11 implementado.** Retirado `agora` de `b4_decide`, do chamador e dos seis usos do selo. O relógio sob a trava e a assinatura de `b4_stop` foram preservados. `bin/disjuntor.py:2938,2974,3000,4455`.

**Selo integral:** RC 0 nas duas partes, totalizando 365 jobs. Controles passaram e mutantes caíram. `disjuntor-parte1.log:21-22`, `disjuntor-parte2.log:1-2`.

RED novo n/a, conforme o brief. Os mutantes existentes que antecipam o relógio ou admitem handoff antigo estão descritos no [r.md](/tmp/tmp.6UesdU7clh/r.md). `bin/tests/test_disjuntor.sh:2736-2740`.

Um `.pyc` surgiu durante a execução e foi removido. A parte 2 repetida com `-B` passou. Cópia final sem bytecode, HEAD na base original e apenas os dois arquivos autorizados modificados. `conferencia-final.log:1-9`. [nao verificado]

F1 a F8 seguem na fila. Produção e demais selos [nao verificado].

## 18/12 23:15 · sessao 615785792135 · LIMPEZA-3-ORIGEM-1212-2010 · leitura · origem=Code

RESUMO: achado 1 | proximo: reduzir a promessa do selo e reconferir | onde: bin/tests/test_copias_por_obra.sh:4

## 1. Aval e alcance do selo

O aval exige literalmente **“linha na skill com selo”**, protegendo a regra de limpeza, o limite de duas cópias, a limpeza no pouso e as proibições de remoção. Não exige um reconhecedor de equivalência entre títulos Markdown. (`x_5_aval.txt:1`) [nao verificado]

O construtor acrescentou a garantia de que a seção seria visível, com nome e identidade únicos em toda a skill. Essa garantia excede a entrega literal do aval. (`bin/tests/test_copias_por_obra.sh:4`)

A regra aprovada e as ressalvas de lease estão integralmente presentes. (`.claude/skills/raias-e-pouso/SKILL.md:74-76`)

## 2. O contraexemplo do s5 bloqueia pelo PRINCIPIO?

**Não, pelos fatos demonstrados no laudo.**

| Critério literal | Aplicação ao contraexemplo |
|---|---|
| Dinheiro errado, exportada, corrupção, mistura silenciosa ou irreversibilidade | Nenhum desses efeitos foi demonstrado. `CLAUDE.md:162-163` |
| Regressão criada pela volta | O s5 demonstra insuficiência de uma garantia que já estava incompleta no s4. `bin/tests/test_copias_por_obra.sh:38-45` |
| Bug provado no caminho da fatia | A reprodução demonstra duplicação textual com corpos idênticos. Erro na execução da limpeza [nao verificado]. `CLAUDE.md:163-166` |
| Entrega obrigatória ou PRONTO descumprido | A unicidade visual universal não consta do aval. `x_5_aval.txt:1` |
| Dúvida bloqueia | Os dois corpos prescrevem a mesma conduta. Dúvida sobre qual conduta aplicar nesse contraexemplo [nao verificado]. `CLAUDE.md:167` |

O s5 demonstrou um defeito real na **promessa escrita do selo**. Sua classificação como bloqueio depende de tratar essa promessa adicional como entrega obrigatória do aval. Essa equiparação não encontra fundamento na letra do aval. (`bin/tests/test_copias_por_obra.sh:4`, `x_5_aval.txt:1`, `CLAUDE.md:164`)

## 3. A classe de variantes

Executei o juiz efetivo em memória, mantendo a seção original e acrescentando cada título com corpo idêntico. Também simulei uma cura limitada à retirada dos marcadores de ênfase na normalização. (`bin/tests/test_copias_por_obra.sh:22-58`)

| Variante acrescentada | Atual | Cura só de ênfase |
|---|---:|---:|
| `## Copias **por obra** (LIMPEZA-3-ORIGEM-1212-**2010**)` | 0 | 3 |
| `## Copias [por obra](#regra) (LIMPEZA-3-ORIGEM-1212-[2010](#regra))` | 0 | 0 |
| `## Copias por&#32;obra (LIMPEZA-3-ORIGEM-1212-&#50;010)` | 0 | 0 |
| `## Copias por&#32;obra (LIMPEZA\-3-ORIGEM-1212-2010)` | 0 | 0 |
| `## Cоpias por obra (LIMPEZА-3-ORIGEM-1212-2010)` | 0 | 0 |

Na última variante, o `о` e o `А` são cirílicos. O escape isolado na identidade retorna 3 porque o nome da seção continua reconhecível. (`bin/tests/test_copias_por_obra.sh:38-48`)

Renderização efetiva dessas variantes [nao verificado].

A classe não fecha pela enumeração de formas. O juiz procura duas substrings após normalização de espaços e caixa. Cada transformação adicional abre combinações que esse reconhecimento precisa contemplar. (`bin/tests/test_copias_por_obra.sh:38-45`)

## 4. Decisão do LAÇO

**DECIDIDO PELA LEI CLAUDE.md:175-179 e 212-219: REDUZIR ESCOPO | contestavel**

O MENOS-E-MAIS proíbe tecnicismo e hemorragia mental. Os laudos sucessivos demonstram que a perseguição de variantes do Markdown está consumindo voltas para sustentar uma garantia adicional ao aval. (`CLAUDE.md:175-179`, `bin/tests/test_copias_por_obra.sh:83-162`)

Quanto afeta: o aval registra 62,6 GB em cópias, crescimento de 2,2 GB/h e disco em 75%. Impacto em colabs e minutos por competência, exigido pelo corte posterior, [nao verificado]. A fatia examinada é de instrumento, conforme `app/docs/BACKLOG.md:2967` e `app/docs/CORTES.md:717`.

A redução preserva integralmente a entrega da limpeza na origem e delimita a garantia do selo à conferência textual que ele efetivamente realiza. (`x_5_aval.txt:1`, `bin/tests/test_copias_por_obra.sh:22-58`)

## 5. Instrução ao construtor

**1. Substituir exclusivamente o comentário da linha 4 do selo** pelo seguinte texto. (`bin/tests/test_copias_por_obra.sh:4`)

```bash
# Garante o titulo literal unico e as duas linhas normativas da secao recortada pelo juiz.
# A unicidade textual usa as substrings de nome e identidade, normalizando espacos, tabs e caixa.
# Aplica as vedacoes lexicais de marcacao e H1 do juiz.
# Fora da garantia: equivalencia visual ou semantica de titulos Markdown, sentido da prosa de outras secoes e execucao da limpeza.
```

**2. Preservar** o comparador literal, as guardas existentes, as linhas 74-76 da skill e os dois `.ref`. A alteração do comentário do selo dispensa regeneração das referências, cujo universo é o texto composto do CLAUDE.md e das skills. (`bin/tests/test_copias_por_obra.sh:22-58`, `bin/tests/test_claude_md_regras_preservadas.sh:93-96,122-129`)

**3. RED e mutantes.** Os 20 MORDE existentes continuam exigíveis.

| MORDE | Garantia preservada |
|---|---|
| 1–7 | Presença, conteúdo normativo, ref e proibições |
| 8 | Duplicata literal |
| 9–15 | Marcações proibidas e seção sob H1 |
| 16 | Proibição com LEASE_PERDIDA |
| 17–20 | Duplicatas reconhecidas pela normalização existente |

Fonte: `bin/tests/test_copias_por_obra.sh:83-162`.

Reconferi em memória o verde da skill atual e o vermelho por seção apagada, limite 3, pouso apagado, ref apagada, cópia suja, lease apagada e duplicatas reconhecidas. (`bin/tests/test_copias_por_obra.sh:22-58`)

O contraexemplo s5 permanece rc 0, resultado esperado dentro do contrato reduzido. O RED continua sendo exigido para violações da regra avalizada. (`CLAUDE.md:22-23`, `bin/tests/test_copias_por_obra.sh:75-78`)

**4. Rito.** Construtor Codex para a correção do selo, reconferência, suite verde e opus final com `APROVA-DIFF`, depois de o Code conferir e registrar esta decisão. (`CLAUDE.md:215-224,297-305`) [nao verificado]

## 6. Saldo ao BACKLOG

Linhas propostas, com donos:

- **Code:** equivalência visual e semântica de títulos Markdown fora da garantia do selo. Reabrir a avaliação diante de conflito normativo efetivo, conforme `CLAUDE.md:162-170`.
- **Code:** reconciliar a atribuição a opus no registro da obra com a cláusula pétrea vigente. A porta atual atribui ao Codex a construção desses caminhos. Autoria efetiva [nao verificado]. (`app/docs/BACKLOG.md:2967`, `CLAUDE.md:297-300`, `bin/disjuntor.py:4219-4223`)
- **Code/Ronald:** inventário das cópias elegíveis, ato único aguardando `!` e comprovação de GB liberados, df e teto de cópias. (`app/docs/CORTES.md:768`, `x_5_aval.txt:1`)

## 7. Pergunta de lei

Nenhuma. O escopo literal do aval, o MENOS-E-MAIS e a autorização expressa para reduzir escopo no LAÇO respondem à questão. (`CLAUDE.md:31-32,175-179,212-222`)

Suite integral, `APROVA-DIFF`, PROXIMO vivo e primeiro efeito real [nao verificado]. [nao verificado]

## 18/12 23:11 · sessao 5241138037b6 · INTERVALO-PRE-ASSINALADO-CONTRATO · construtor · origem=Code

RESUMO: bloqueia 1 | proximo: autorizar a reutilização do julgamento L-084 na janela e na pontualidade | onde: app/ponto/motor_calculo_v2.py:1758,1799,2285,3855

## 1. Entrega

Os quatro sítios financeiros do núcleo foram migrados para uma leitura comum da resposta de `periodos_do_dia`. O motor transporta essa resposta no próprio período, incluindo a valoração de referência das classes de conservação. (`app/ponto/motor_calculo_v2.py:2093,3129,3552,1129`)

**Bloqueio B2 de x_5:** a resposta negativa da L-084 continua sendo julgada repetidamente pela janela e pela pontualidade. O RED específico exige uma avaliação única, inclusive quando negativa. Sua resolução exige alterar sítios além das quatro derivações financeiras autorizadas nesta volta. (`app/ponto/motor_calculo_v2.py:1758,1799,2285,3855`; `app/ponto/tests/test_intervalo_nucleo_motor_f2.py:330`)

O oráculo permanece pendente, conforme a prioridade dos itens 1 e 2 do brief. (`app/ponto/calculador/alimentacao.py:42,416`; `app/ponto/calculador/periodo.py:307,537`)

### Arquivos alterados

| Arquivo | Alteração |
|---|---|
| `app/ponto/juiz_batida.py:233` | Mínimo legado recebido pela origem financeira. |
| `app/ponto/juiz_batida.py:262` | Valoração compartilhada da duração e das pausas localizadas. |
| `app/ponto/juiz_batida.py:733` | Valoração de conservação, reproduzindo os cortes da main. |
| `app/ponto/juiz_batida.py:761` | Evidência pela geometria do pareador, incluindo duração batida. |
| `app/ponto/juiz_batida.py:916` | Resposta financeira para o contexto transportado pelo motor. |
| `app/ponto/motor_calculo_v2.py:2093` | Consumidor financeiro comum às famílias contínuas. |
| `app/ponto/motor_calculo_v2.py:2766` | Transporte dos pares atribuídos ao mesmo dia antes da valoração. |
| `app/ponto/tests/test_intervalo_nucleo_motor_f2.py:19` | Nova bateria com relógio congelado, motor mensal e projeção pelo escritor de DiaPago. |
| `app/ponto/tests/test_intra_tolerancia.py:19` | Inversão do resultado de um minuto, conforme L-031 complemento. |
| `app/ponto/tests/test_e3_metade_intervalo_cadastrado.py:201` | Selo do piso acompanha sua migração para o juiz. |
| `app/ponto/tests/test_noturno_sitio_unico.py:155` | Selo exige o transporte dos segmentos e do abatimento financeiro. |

As duas últimas alterações de selos acompanham a mudança de autoridade exigida pelo corte de 18/12. (`app/docs/CORTES.md:767`)

## 2. Mapa antes e depois

| Decisão | Antes, na base | Depois |
|---|---|---|
| Mínimo aplicável | motor:2058 | juiz_batida.py:233 |
| Desconto e déficit 12x36 | motor:3068 | motor:3129 → consumidor comum:2093 |
| Desconto e déficit Comercial | motor:3530 | motor:3552 → consumidor comum:2093 |
| Abatimento noturno | motor:1089 | motor:1129, lendo o abatimento decidido |

**Contagem estática do núcleo migrado: 4 → 0 derivações financeiras próprias.** A aritmética legada das classes de conservação está no juiz. Os chamadores avulsos e as demais famílias ainda utilizam a geometria legada do noturno. (`app/ponto/juiz_batida.py:733`; `app/ponto/motor_calculo_v2.py:1093,2093`)

As três derivações reservadas continuam localizadas em:

- Crédito aberto: `app/ponto/motor_calculo_v2.py:2909`.
- Pausa interna do Partido: `app/ponto/motor_calculo_v2.py:3243`.
- Déficit dos vãos do Partido: `app/ponto/motor_calculo_v2.py:3324`.

## 3. Conservação e REDs

A comparação construída cobre todos os campos financeiros do período e todas as rubricas diárias produzidas pelo escritor real de DiaPago. Os valores de referência foram obtidos por leitura das fórmulas da base e dos casos fornecidos. A execução e a identidade integral medida com a main estão **[nao verificado]**. (`app/ponto/tests/test_intervalo_nucleo_motor_f2.py:125,230`)

| Casos | Teste, linha no novo arquivo | [nao verificado]
|---|---:|
| RED 1–4 | 160, 167, 171, 179 |
| RED 5–6, geometria | 184 |
| RED 7–14 | 192–226 |
| L-084 e col1023, duas datas | 253, 259 |
| Duração mista e cauda HE | 268, 280 |
| Segundos reais | 273 |
| B1a, releitura v3 | 289 |
| B1b, Partido | 302 |
| B1c, nominal legado | 315 |
| B2, decisão financeira única | 323 |
| B2, julgamento L-084 único, bloqueado | 330 |
| 90 minutos de HE | 341 |
| B3, herança | 352 |
| B4, precedência da ata | 370 |
| col349 e col749 | 386 |
| Dois dias consecutivos | 404 |
| Duas pausas e flag histórica | 420 |
| Pausa fixa com cauda HE | 427 |

Referência da bateria: `app/ponto/tests/test_intervalo_nucleo_motor_f2.py`.

A bateria inicial dos 14 REDs foi escrita antes da cura. Os controles adicionais foram completados durante a integração. O cumprimento integral do RED-CERTO está [nao verificado].

O antigo `test_intra_59min_nao_indeniza` passou a exigir um minuto indenizado. A asserção de 15 minutos do segundo caso foi preservada. (`app/ponto/tests/test_intra_tolerancia.py:19,24`; `app/docs/LEIS.md:80`)

## 4. Quem mais lê

| Função ou resposta | Leitores |
|---|---|
| `periodos_do_dia` | `app/ponto/motor_calculo_v2.py:667,2111`; `app/ponto/turnos.py:1645`; `app/chamados/juizes.py:1107`; `app/escala/services/cadastro_realidade.py:301`; `app/folha/export.py:1330` |
| `minimo_intervalo_legado` | `app/ponto/motor_calculo_v2.py:2086` |
| `_intra_minima` | `app/ponto/motor_calculo_v2.py:2110,3324` |
| `_consumir_intervalo` | `app/ponto/motor_calculo_v2.py:3120,3129,3543,3552` |
| `calcular_noturnas` | `app/ponto/motor_calculo_v2.py:1131` |
| Campos financeiros do período | `app/ponto/services/dia_pago.py:198-210`; `app/ponto/calculador/alimentacao.py:42,416`; `app/ponto/calculador/periodo.py:537` |

LEI-AKITA: origem = `app/ponto/juiz_batida.py:916`, testemunha = vínculo, DNA e geometria, novos juízes = 0, consumidor financeiro = `app/ponto/motor_calculo_v2.py:2093`.

## 5. Mutantes para o Code

Os 27 diffs abaixo passaram por `git apply --check`, individualmente sobre a árvore candidata. Nenhum mutante foi aplicado. A morte de cada mutante e o motivo efetivo da falha estão [nao verificado]. [nao verificado]

Os testes indicados pertencem ao novo arquivo, salvo referência expressa ao selo anterior. [nao verificado]

### M01 — B1 volta a indenizar integralmente

Deve cair `test_red_01_b1_fixa_nas_duas_familias`, linha 160.

```diff
--- a/app/ponto/juiz_batida.py
+++ b/app/ponto/juiz_batida.py
@@ -453,8 +453,8 @@
                 pausa['estado'] = 'DISPENSADA' if pausa['dispensas'] else 'SEM_INSTANTE'
                 return _conservar_intervalo('LAMPADA_ACESA_SEM_INSTANTE', julgadas)
             if not li and not lf:
-                pausa['estado'] = 'B1'
-                pecas = (janela,)
+                pausa['estado'] = 'UMA_PONTA'
+                pecas = ()
             elif li != lf:
                 pausa['estado'] = 'UMA_PONTA'
                 validadas = contexto['pausas_validadas']
```

### M02 — Restabelece tolerância no déficit

Deve cair `test_red_03_deficit_exato_nas_duas_familias`, linha 171, e `test_intra_59min_indeniza_o_minuto`, linha 19 do selo respectivo.

```diff
--- a/app/ponto/juiz_batida.py
+++ b/app/ponto/juiz_batida.py
@@ -303,6 +303,8 @@
             return 'MINIMO_SUBLEGAL_AJUSTE_NAO_COMPROVADO'
         pausa['devido'] = devido_total if quantidade == 1 else pausa['nominal']
         deficit = max(0.0, pausa['devido'] - desconto_base)
+        if deficit <= 10:
+            deficit = 0.0
         if deficit > 0 and base <= 240:
             return 'DEFICIT_DIA_CURTO_SEM_REGRA_ESPECIFICA'
     noturno = minutos_noturnos_dos_intervalos(
```

### M03 — Descarta gozo reconhecido pela geometria

Deve cair `test_red_05_06_duracao_batida_pela_geometria`, linha 184.

```diff
--- a/app/ponto/juiz_batida.py
+++ b/app/ponto/juiz_batida.py
@@ -787,7 +787,7 @@
             or localizar(turno.saida.timestamp) != saida):
         return _conservar_intervalo('GEOMETRIA_DIVERGE_DO_PAR')
     marcadas = tuple((localizar(a), localizar(z)) for a, z in _pares_marcados(turno))
-    reconhecidas = tuple((localizar(a), localizar(z)) for a, z in intervalos_do_turno(turno))
+    reconhecidas = ()
     testemunhas = [entrada, saida]
     for a, z in marcadas:
         testemunhas.extend((a, z))
```

### M04 — Reconhece dois minutos como gozo

Deve cair `test_red_10_duas_marcas_abaixo_do_piso`, linha 209.

```diff
--- a/app/ponto/juiz_batida.py
+++ b/app/ponto/juiz_batida.py
@@ -478,7 +478,7 @@
                 ini, fim = instantes[a], instantes[z]
                 if ini > fim:
                     return _conservar_intervalo('PONTAS_DA_PAUSA_INVERTIDAS', julgadas)
-                if (fim - ini).total_seconds() < PISO_INTERVALO_SEGUNDOS:
+                if (fim - ini).total_seconds() < 0:
                     pausa['estado'] = 'ABAIXO_PISO'
                     pecas = ()
                 else:
```

### M05 — Trata uma ponta como B1

Deve cair `test_red_09_uma_ponta`, linha 202.

```diff
--- a/app/ponto/juiz_batida.py
+++ b/app/ponto/juiz_batida.py
@@ -456,7 +456,7 @@
                 pausa['estado'] = 'B1'
                 pecas = (janela,)
             elif li != lf:
-                pausa['estado'] = 'UMA_PONTA'
+                pausa['estado'] = 'B1'
                 validadas = contexto['pausas_validadas']
                 if validadas is None:
                     from chamados.models import DecisaoPergunta, PerguntaDisputa
@@ -473,7 +473,7 @@
                         return _conservar_intervalo('VALIDADA_SEM_PAR_APURAVEL', julgadas)
                 elif chaves in validadas:
                     return _conservar_intervalo('VALIDADA_SEM_PAR_APURAVEL', julgadas)
-                pecas = ()
+                pecas = (janela,)
             else:
                 ini, fim = instantes[a], instantes[z]
                 if ini > fim:
```

### M06 — Desconta toda a pausa fixa

Devem cair os REDs 7, 13, 14 e o caso de 90 minutos de HE, linhas 192, 226, 341.

```diff
--- a/app/ponto/juiz_batida.py
+++ b/app/ponto/juiz_batida.py
@@ -291,7 +291,7 @@
     from ponto.motor_calculo_v2 import MotorBase, minutos_noturnos_dos_intervalos
 
     e, s, s_he, bruto, base, _ = _medidas_intervalo(contexto)
-    recorte = MotorBase._intervalos_na_janela(e, s, pecas)
+    recorte = pecas if pausa['estado'] == 'B1' else MotorBase._intervalos_na_janela(e, s, pecas)
     recorte_base = MotorBase._intervalos_na_janela(e, s_he, recorte)
     desconto = MotorBase._intra_real(recorte)
     desconto_base = MotorBase._intra_real(recorte_base)
```

### M07 — Desconta duração até quatro horas

Deve cair `test_red_12_duracao_ate_quatro_horas`, linha 222.

```diff
--- a/app/ponto/juiz_batida.py
+++ b/app/ponto/juiz_batida.py
@@ -261,7 +261,7 @@
 
 def _valorar_duracao_b1(pausa, contexto):
     _, s, s_he, bruto, _, n_bruto = _medidas_intervalo(contexto)
-    if bruto <= 240:
+    if bruto <= 0:
         return None
     mista = 0 < n_bruto < bruto
     if s_he != s:
```

### M08 — Perde abatimento escalar noturno

Deve cair `test_red_11_duracao_toda_noturna`, linha 216.

```diff
--- a/app/ponto/juiz_batida.py
+++ b/app/ponto/juiz_batida.py
@@ -273,7 +273,7 @@
     if nominal > bruto:
         return _conservar_intervalo('DURACAO_MAIOR_QUE_PRESENCA', (pausa,))
     pausa.update(desconto=float(nominal), desconto_base=float(nominal),
-                 desconto_noturno=float(nominal) if n_bruto == bruto else 0.0)
+                 desconto_noturno=0.0)
     return None
 
 
```

### M09 — Permite alteração financeira L-084

Devem cair `test_l084_dia_inteiro` e `test_col1023_duas_datas`, linhas 253 e 259.

```diff
--- a/app/ponto/juiz_batida.py
+++ b/app/ponto/juiz_batida.py
@@ -856,8 +856,6 @@
     ato = _atas_do_ato.get()
     if ata_recusada or (ato is not None and id(celula) in ato.recusadas):
         return _conservar_intervalo('ATA_SEM_RESPOSTA_FINANCEIRA_SEGURA')
-    if contexto['l084_publicada']:
-        return _conservar_intervalo('L084_COM_PAUSA')
     if not contexto['destinatario_unico']:
         return _conservar_intervalo('SEM_DESTINATARIO_UNICO_DA_PAUSA')
     marcos = vinculo.marcos_do_dia(dia, celulas=contexto['celulas'])
@@ -868,9 +866,6 @@
     marco = marco_de_saida(saida, hi, hf, entrada, dia)
     if marco is None:
         return _conservar_intervalo('L084_SEM_MARCOS')
-    if MotorBase._cadastro_nao_descreve(MotorBase, -minutos_ate_o_marco(entrada, hi, dia),
-                                         (marco - saida).total_seconds() / 60):
-        return _conservar_intervalo('L084_COM_PAUSA')
     turnos = sorted(contexto['turnos'], key=lambda t: t.entrada.timestamp)
     if turnos:
         from ponto.turnos import _borda_posicional
```

### M10 — Escolhe distribuição nas lacunas

Devem cair os controles de duração mista e cauda, linhas 268 e 280.

```diff
--- a/app/ponto/juiz_batida.py
+++ b/app/ponto/juiz_batida.py
@@ -264,11 +264,6 @@
     if bruto <= 240:
         return None
     mista = 0 < n_bruto < bruto
-    if s_he != s:
-        outras = ('DURACAO_SEM_DISTRIBUICAO_NOTURNO',) if mista else ()
-        return _conservar_intervalo('DURACAO_SEM_DISTRIBUICAO_BASE_HE', (pausa,), outras_classes=outras)
-    if mista:
-        return _conservar_intervalo('DURACAO_SEM_DISTRIBUICAO_NOTURNO', (pausa,))
     nominal = pausa['nominal']
     if nominal > bruto:
         return _conservar_intervalo('DURACAO_MAIOR_QUE_PRESENCA', (pausa,))
```

### M11 — Trunca segundos reais

Deve cair `test_segundos_reais_chegam_a_rubrica`, linha 273.

```diff
--- a/app/ponto/juiz_batida.py
+++ b/app/ponto/juiz_batida.py
@@ -483,7 +483,7 @@
                     pecas = ()
                 else:
                     pausa['estado'] = 'BATIDA'
-                    pecas = ((ini, fim),)
+                    pecas = ((ini.replace(second=0, microsecond=0), fim.replace(second=0, microsecond=0)),)
                     pausa['gozo'] = pecas
 
             motivo = _valorar_pausa(pausa, pecas, devido_total, len(pausas), contexto)
```

### M12 — Julga novamente a mesma pausa

Deve cair `test_c71_b2_resposta_financeira_unica_inclusive_l084_negativa`, linha 323.

```diff
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -2108,6 +2108,8 @@
                         l084_publicada=dia in getattr(self, '_janela_fora_por_l084', ()),
                         valoracao_main=dict(intervalos=intervalos, comercial=comercial,
                                             minimo=self._intra_minima, tolerancia=TOLERANCIA_INTRA_MIN))
+        decisao = periodos_do_dia(celula, self.escala, contexto_intervalo=contexto,
+                                  ata_recusada=contexto.get('ata_recusada', False))['decisao_intervalo']
         decisao = periodos_do_dia(celula, self.escala, contexto_intervalo=contexto,
                                   ata_recusada=contexto.get('ata_recusada', False))['decisao_intervalo']
         periodo.decisao_intervalo = decisao
```

### M13 — Aceita contexto de outra jornada

Deve cair `test_c71_b3_heranca_nao_le_cadastro_de_outro_dia`, linha 352.

```diff
--- a/app/ponto/juiz_batida.py
+++ b/app/ponto/juiz_batida.py
@@ -841,8 +841,6 @@
         return _conservar_intervalo('CREDITO_FATIA_4')
     if dia is None:
         return _conservar_intervalo('SEM_DIA_JULGADO')
-    if dia != contexto['dia_pago']:
-        return _conservar_intervalo('CONTEXTO_DE_OUTRA_JORNADA')
     if contexto['familia'] not in ('comercial', '12x36'):
         return _conservar_intervalo('FAMILIA_FORA_DA_FATIA_2')
     if vinculo is None or vinculo.tipo_escala is None:
```

### M14 — Oculta a classe do crédito aberto

Deve cair `test_col349_e_col749_jornada_aberta`, linha 386.

```diff
--- a/app/ponto/juiz_batida.py
+++ b/app/ponto/juiz_batida.py
@@ -838,7 +838,7 @@
     dia = contexto.get('dia')
     vinculo = contexto.get('vinculo')
     if contexto['saida'] is None or contexto.get('jornada_aberta'):
-        return _conservar_intervalo('CREDITO_FATIA_4')
+        return _conservar_intervalo('SEM_DIA_JULGADO')
     if dia is None:
         return _conservar_intervalo('SEM_DIA_JULGADO')
     if dia != contexto['dia_pago']:
```

### M15 — Ignora override no nominal legado

Deve cair `test_c71_b1c_nominal_main_com_override`, linha 315.

```diff
--- a/app/ponto/juiz_batida.py
+++ b/app/ponto/juiz_batida.py
@@ -167,6 +167,7 @@
         _pausas_cad = tipo_escala.pausas_do_dia(dia if dia is not None else _dt_cad.date.today()) or ()
     except Exception:                                   # noqa: BLE001 -- sem cadastro nao se inventa pausa
         _pausas_cad = ()
+    _pausas_cad = tipo_escala.pausas_cadastradas()
     if len(_pausas_cad) > 1:
         _tot = 0
         for _pi, _pf in _pausas_cad:
```

### M16 — Impõe mínimo sem prova do ajuste

Deve cair `app/ponto/tests/test_intervalo_nucleo_f2.py:296`.

```diff
--- a/app/ponto/juiz_batida.py
+++ b/app/ponto/juiz_batida.py
@@ -284,7 +284,7 @@
     violacao = te._validar_intervalo_piso_legal(bruto_cad, nominal)
     if nominal < 30 and violacao == 60 and quantidade == 1:
         return 60
-    return None
+    return 60
 
 
 def _valorar_pausa(pausa, pecas, devido_total, quantidade, contexto):
```

### M17 — Reconhece SDF por texto

Deve cair `app/ponto/tests/test_intervalo_nucleo_f2.py:288`.

```diff
--- a/app/ponto/juiz_batida.py
+++ b/app/ponto/juiz_batida.py
@@ -489,6 +489,8 @@
             motivo = _valorar_pausa(pausa, pecas, devido_total, len(pausas), contexto)
             if motivo:
                 return _conservar_intervalo(motivo, julgadas)
+            if 'SDF' in te.descricao:
+                pausa['deficit'] = 0.0
 
     return _concluir_intervalo(julgadas, contexto)
 
```

### M18 — Retira a pausa da releitura conservada B1a

Deve cair `test_c71_b1a_releitura_mantem_geometria_main`, linha 289.

```diff
--- a/app/ponto/calculador/periodo.py
+++ b/app/ponto/calculador/periodo.py
@@ -752,6 +752,8 @@
                 intervalos = getattr(p, 'intervalos_do_motor', ()) or ()
                 if any(a == e for a, _ in intervalos) and not math.isclose(desconto, MotorBase._intra_real(intervalos)):
                     intervalos = [(a, z) for a, z in intervalos if e < a]
+            if getattr(p, 'decisao_intervalo', None) and p.decisao_intervalo['conservar_main']:
+                intervalos = ()
             d = periodo_do_dia(e, s_, intervalos, regua, dia)
             # L-031, L-032 e L-097(b): o par integral mede trabalho e pausa descontada.
             # O recorte ate o marco mede juntos a intra indenizada e a base da HE.
```

### M19 — Permite que a ata L-084 reivindique as marcas

Deve cair `test_c71_b4_ata_l084_nao_reserva_a_batida_da_ata_descrita`, linha 370.

```diff
--- a/app/ponto/turnos.py
+++ b/app/ponto/turnos.py
@@ -1712,7 +1712,7 @@
             _dd = [abs((_p['instante_luz'] - _p['instante_marco']).total_seconds()) / 60
                    for _p in (_hi, _hf)]
             if all(_x > _MB.CADASTRO_NAO_DESCREVE_MIN for _x in _dd):
-                continue
+                pass
         # as luzes de INTERVALO viajam com o dia (R2). Elas nao podem ser lidas de `_acesos` no passo 2:
         # ali essa variavel ja guarda o ULTIMO dia iterado, nao o dia corrente -- foi o bug de escopo que
         # fez a cura da R2 nascer muda, e e o mesmo que o vao teve antes dela.
```

### M20 — Apaga pontualidade no Partido

Deve cair `test_c71_b1b_pontualidade_do_partido`, linha 302.

```diff
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -2282,7 +2282,7 @@
         # +531: as DUAS pontas) segue protegido.
         # A LEITURA: uma ponta longe e' a pessoa chegando tarde ou saindo cedo; as DUAS longe e o TURNO
         # INTEIRO em outro horario, e turno em outro horario nao se julga pelo marco deste.
-        if self._cadastro_nao_descreve(_de, _ds):
+        if isinstance(self, MotorTurnoPartido) or self._cadastro_nao_descreve(_de, _ds):
             _lst = getattr(self, '_cadastro_x_realidade', None)
             if _lst is None:
                 _lst = self._cadastro_x_realidade = []
```

### M21 — Escritor perde o abatimento decidido

Deve cair `test_red_11_duracao_toda_noturna`, linha 216.

```

[truncado em 20000 de 25800 caracteres]

## 18/12 23:10 · sessao 9712ebe63058 · LIMPEZA-3-ORIGEM-1212-2010 · verificador · origem=Code

RESUMO: bloqueia 1 | fila 1 | proximo: curar unicidade do titulo com formatacao Markdown e reconferir | onde: bin/tests/test_copias_por_obra.sh:38

## 1. Fidelidade ao aval

Skill = `.claude/skills/raias-e-pouso/SKILL.md`.

| Exigência do aval (`x_2_aval.txt:1`) | Resultado |
|---|---|
| Criador limpa no mesmo ato | Preservada, Skill:75 |
| Conserva as duas cópias mais novas | Preservada, Skill:75 |
| Pouso remove todas as cópias da obra | Preservada, Skill:75 | [nao verificado]
| Ref anterior em `refs/rescaldo` | Preservada, Skill:75 |
| Remoção sem `--force` | Preservada, Skill:75 |
| Sem script operacional novo | Preservada, `x_1_diff.patch:1-52` |
| Proibição de remover cópia com processo vivo, suja, sem ref, branch, volume ou dado de prod | As seis preservadas, Skill:75 |

A linha 76 explicita as ressalvas obrigatórias do CODEX item 1, sem ampliar o mérito da limpeza (`.claude/skills/codex-e-agentes/SKILL.md:44-47`).

O diff também respeita a proibição de alterar `bin/retencao_disco.py` (`x_1_diff.patch:1-52`).

## 2. Compatibilidade com regras vivas

- O aval posterior estabelece o limite de duas cópias, diante do corte anterior de uma cópia por obra (`app/docs/CORTES.md:669`, `x_2_aval.txt:1`).
- A limpeza no pouso respeita a sequência indivisível de merge, commit e deploy (Skill:46-48, `app/docs/LEIS.md:135`).
- O ato sobre o estoque existente continua esperando o `!` (`app/docs/CORTES.md:768`, `app/docs/BACKLOG.md:2967`).
- A mudança é mão única e exige opus final com `APROVA-DIFF` (`CLAUDE.md:301-305`).

Nenhuma contradição identificada no texto da seção nova. A divergência de autoria permanece em F1, abaixo.

## 3. Mordida do selo

Executei em memória o juiz Python efetivo e os filtros `awk` e `sed` dos 20 MORDE (`bin/tests/test_copias_por_obra.sh:15-58,83-162`).

| Estado | Resultado |
|---|---|
| Skill atual | rc 0 |
| 20 MORDE | 20 rc 3 |
| Cada cláusula da linha 75 apagada ou trocada | rc 3 |
| Cada cláusula da linha 76 apagada ou trocada | rc 3 |
| Título apagado ou trocado | rc 3 |

A comparação literal protege todas as frases (`bin/tests/test_copias_por_obra.sh:22-25,50-58`).

### B2 — BLOQUEIA — selo com unicidade incompleta

Acrescentar ao final da skill este título, seguido do corpo integral e idêntico das linhas 75 e 76:

```markdown
## Copias **por obra** (LIMPEZA-3-ORIGEM-1212-**2010**)
```

O título tem o mesmo nome e identidade quando apresentado em Markdown. Os marcadores de ênfase interrompem as duas substrings procuradas pelo juiz (`bin/tests/test_copias_por_obra.sh:38-45`).

Resultado reproduzido em memória:

| Verificação | Resultado |
|---|---|
| Juiz sobre a skill com título duplicado | rc 0 |
| 20 MORDE sobre essa mesma skill | 20 rc 3 |
| Preservação dos hashes existentes | Zero faltantes |

Fontes dos juízes executados: `bin/tests/test_copias_por_obra.sh:15-58,83-162`, `bin/tests/test_claude_md_regras_preservadas.sh:122-129`.

**Bloqueia** por insuficiência do selo obrigatório dentro da garantia expressa de unicidade (`bin/tests/test_copias_por_obra.sh:4`, `CLAUDE.md:163-164`).

O contraexemplo usa corpos idênticos, portanto independe de qualquer contradição semântica entre seções.

## 4. Referências

Hashes recalculados conforme `bin/tests/test_claude_md_regras_preservadas.sh:122-129`.

| Skill | SHA-256 abreviado | `bin/tests/claude_md_linhas.ref` |
|---|---|---|
| 74 | `bf0e4b9640b08064…` | 643 |
| 75 | `dbd184a88fe83d2e…` | 775 |
| 76 | `578ad5e4d761d09d…` | 321 |

- Três hashes acrescentados, zero removidos no diff fornecido (`x_1_diff.patch:16-47`).
- Multiconjunto atual conferido em memória, 882 linhas, zero faltantes, zero excedentes (`bin/tests/test_claude_md_regras_preservadas.sh:93-96,122-129`).
- Nome da obra presente e ordenado no `bin/tests/claude_md_regras.ref:122`.

Comparação direta com a main [nao verificado].

## 5. Leitores

| Leitor | Arquivo:linha |
|---|---|
| Agentes pelo gatilho da skill | `CLAUDE.md:76-81` |
| Selo novo | `bin/tests/test_copias_por_obra.sh:9-58` |
| Instrumento com efeito | `bin/tests/test_instrumento_so_com_efeito.sh:11-31` |
| Preservador | `bin/tests/test_claude_md_regras_preservadas.sh:93-96` |
| Modelo de agente | `bin/tests/test_agente_no_modelo.sh:357-365,433-440` |
| Segredo | `bin/tests/test_segredo_fora_do_argv.sh:34-40` |
| Suite | `bin/tests/test_suite_sh.sh:20-24` |
| Teto de construtores | `bin/tests/test_teto_construtores_fonte_unica.sh:15,47-50` |

O preservador lê os dois `.ref` e mantém o escritor existente em `bin/tests/test_claude_md_regras_preservadas.sh:44,66-68,131-150`.

Nenhuma quebra identificada nos leitores inspecionados. O selo novo entra pelos runners existentes (`bin/regua.sh:138-145`, `bin/suite_impacto_host.sh:18-48`).

O diff cria um selo textual, preservando a autoridade da skill e o escritor do `.ref` (`bin/tests/test_copias_por_obra.sh:22-58`, `bin/tests/test_claude_md_regras_preservadas.sh:138`). Nenhum segundo juiz operacional, segundo escritor ou derivação paralela identificado.

## 6. Reconferência de x_3, x_4 e x_5

| Item | Resultado |
|---|---|
| B1 — LEASE_PERDIDA | Fechado. Skill:76 |
| B2 — dois espaços, tab, sublinhado e limite 3 | Os quatro estados fechados. `bin/tests/test_copias_por_obra.sh:38-48` |
| B2 — garantia integral de unicidade | Permanece aberto pelo contraexemplo desta volta. `bin/tests/test_copias_por_obra.sh:38-45` |
| B3 — nome no `.ref` | Fechado. `bin/tests/claude_md_regras.ref:122` |
| F1 — autoria | Permanece em fila. `app/docs/BACKLOG.md:2967` |

Reproduzi também o RED dos quatro casos novos, restaurando em memória o reconhecedor anterior informado em x_3.

| MORDE | Juiz anterior | Juiz atual |
|---|---:|---:|
| 17 | 0 | 3 |
| 18 | 0 | 3 |
| 19 | 0 | 3 |
| 20 | 0 | 3 |

O mutante reprovaria o selo pelo tratamento de rc 0 em `bin/tests/test_copias_por_obra.sh:77,164`.

### B1 — proteção da lease

| Caminho | Cobertura |
|---|---|
| Antes do GO (`bin/codex_pergunta.sh:1152`) | Skill:76 |
| Inventário final (`bin/codex_pergunta.sh:1205-1207`) | Skill:76 |
| Fechamento (`bin/codex_pergunta.sh:582-583`) | Skill:76 |
| Recusa de inventário (`bin/codex_pergunta.sh:1208-1214`) | Descarte pelo comando da `.recusa`, Skill:76 |
| Recusa anterior, rc 2 (`bin/codex_pergunta.sh:799-801,1114`) | Limpeza ordinária, Skill:75-76 |

A perda de lease prevalece inclusive quando já existe uma `.recusa` de inventário. Com a lease preservada, permanece autorizado o descarte específico com `flock` e `--force` (`.claude/skills/codex-e-agentes/SKILL.md:44-47`).

### F1 — FILA — autoria

O BACKLOG atribui ao opus a construção desta linha e selo (`app/docs/BACKLOG.md:2967`). A pétrea vigente entrega `.claude/` ao Codex nas obras posteriores ao corte 0950 (`CLAUDE.md:297-300`).

**Estado que falha** — novo despacho de opus construtor com os quatro arquivos do diff, recusável por `bin/disjuntor.py:4196-4223`.

**Fila**, por divergência externa à fatia textual (`CLAUDE.md:168-170`). Autoria efetiva [nao verificado].

## 7. Vedação de H1 e limite declarado

A skill atual contém títulos H2 e separadores `---` (Skill:1-81). Conferência em memória pelo juiz de `bin/tests/test_copias_por_obra.sh:27-36`:

| Texto acrescentado | Resultado |
|---|---|
| `# comentario` indentado com quatro espaços | rc 0 |
| Separador `---` | rc 0 |
| Separador isolado `====` | rc 3 |
| Código cercado por crases triplas | rc 3 |
| H1 | rc 3 |

A guarda aceita o comentário indentado e os separadores presentes hoje. A limitação do julgamento semântico está corretamente declarada. A promessa de unicidade continua incompleta pelo B2 demonstrado (`bin/tests/test_copias_por_obra.sh:4,38-45`).

## Próximo passo

Curar B2, reconferir, cumprir suite verde e opus final com `APROVA-DIFF` (`CLAUDE.md:171-174,301-305`). [nao verificado]

Execução integral dos scripts, oito MORDE do preservador, origem do `Broken pipe`, PROXIMO vivo, efeito em produção, GB liberados e teto efetivo de cópias [nao verificado].

## 18/12 23:10 · sessao b0859127cebe · PISTA-PESO · verificador · origem=Code

RESUMO: bloqueia 7 | fila 9 | proximo: corrigir os sete bloqueios e repetir RED e mutantes | onde: bin/pista_roda.sh:147

O redesenho melhorou a autoridade sobre o término, a exclusão da admissão e a preservação dos recibos. Ainda existem regressões e garantias obrigatórias incompletas. `bin/pista.sh:288-435`; `bin/pista_roda.sh:90-153`.

## BLOQUEIO

### B1. Cancelar um pedido pode matar outro executor na fila

Intercalamento pela porta real, em dez núcleos:

1. A ocupa oito núcleos, B espera com peso oito e C espera com peso dois.
2. C recolhe a lista de candidatos sob `.admissao` e solta a trava.
3. `cancela B` publica o rc e arquiva B.
4. C executa `sorted(fila, key=ordem)`. A pasta de B desapareceu e `ordem()` chega a `d.stat()`, que levanta `FileNotFoundError`.
5. C morre. Sua recuperação pode publicar 130, embora ninguém tenha cancelado C.

`bin/pista_roda.sh:139-153`; `bin/pista.sh:143-153,382,443-469,688-689`.

**Correção mínima:** concluir a leitura da ordem e a identificação do primeiro candidato dentro da exclusão da admissão. Acrescentar RED intercalando cancelamento, arquivamento e ordenação da fila.

### B2. Uma recusa definitiva de criação ainda pode prender a reserva

`requisicao()` distingue recusa definitiva exclusivamente pelo prefixo `Error response from daemon:`. Qualquer outro erro deixa `rpc=create`. Uma falha local anterior ao envio, inclusive falha ao executar o programa, percorre esse caminho. A ausência posteriormente confirmada do container continua insuficiente para `resolve()`. `bin/pista_roda.sh:90-110`; `bin/pista.sh:208-220,346-353`.

O próprio dublê permite reproduzir a condição por `falha_create`, retornando erro antes de criar o container. O selo de recusa definitiva exercita somente a variante com o prefixo esperado. `bin/tests/test_pista_admissao.sh:85-89,138-140,718-726`.

**Correção mínima:** distinguir falha comprovadamente anterior ao envio, rejeição definitiva e resposta inconclusiva. Exercitar as três pela porta `pede`.

### B3. Falha de infraestrutura depois do aceite pode sair como cancelamento

O `pede` consulta `nproc`, aceita e publica o job. Se a consulta seguinte, feita pelo executor ainda na fila, falhar, a exceção encerra o executor. A recuperação encontra um dono morto sem `inicio` e publica 130, com `cancelado`. `bin/pista.sh:179-186,382-384,487-524`; `bin/pista_roda.sh:136-137,197-205`.

A falha conhecida de infraestrutura deveria produzir 71, conforme x_12.

**Correção mínima:** tratar a falha de capacidade no executor e preservar sua classificação de infraestrutura. O selo atual testa falha de `nproc` em `ping`. `bin/tests/test_pista_admissao.sh:362-366`.

### B4. Cancelamento destrói o log produzido até a interrupção

Quando `docker kill` tem sucesso e o container termina com 137 sem OOM, `resolve()` pula `coleta()`, publica o resumo `cancelado` e remove o container. O log do job nunca é gravado. A consulta posterior retorna `pista: sem log`, rc 64. `bin/pista.sh:361-390,578-599`.

O predecessor gravava stdout e stderr diretamente em `log`, inclusive durante uma execução interrompida. `x_7_roda_atual.sh:58-64`.

**Correção mínima:** recolher e conferir o log do container interrompido antes de removê-lo, preservando o recibo de cancelamento. Acrescentar RED de falha de coleta durante cancelamento.

### B5. A repetição da limpeza pode publicar rc sem concluir o Git

`limpa_copia()` retorna imediatamente quando o diretório do worktree inexiste. Se o helper remover a cópia e o `git worktree prune` falhar em seguida, a próxima tentativa encontra o diretório ausente, pula o prune e permite publicar o rc terminal. `bin/pista.sh:254-274,393-399`.

Isso deixa sem confirmação uma etapa de limpeza anteriormente recusada.

**Correção mínima:** executar e conferir o prune também na retomada em que a cópia já desapareceu. Exercitar especificamente falha do prune depois da remoção.

### B6. A instalação ainda carece de uma barreira comprovável

A c5 retirou corretamente a descoberta automática por `/proc`. O fechamento e a reconstrução do índice existem. `bin/pista.sh:138-140,490-491,644-676,692-705`.

O procedimento entregue em x_8 substitui a heurística automática por inventários administrativos de processos, sessões, descritores e containers. Esses inventários não estabelecem por si uma barreira que impeça a passagem de trabalho de um produtor antigo para um descendente entre observações. A prova integral exigida por x_10 está [nao verificado].

**Correção mínima:** estabelecer uma barreira administrativa com identificação e drenagem comprováveis de todos os produtores anteriores à troca. Exercitar o predecessor real suspenso antes do `mkdir`, durante `setsid` e durante coleta Docker. `x_6_servidor_atual.sh:24-27`; `x_7_roda_atual.sh:38-73`.

### B7. Uma garantia obrigatória desapareceu do selo

O caso atual `docker_lento` exercita um `create` lento de um executor vivo. Ele testa corretamente `ping`, `estado` e `pede` concorrentes, mas deixou de exercitar vários donos mortos com Docker lento, garantia identificada no laudo c4. `bin/tests/test_pista_admissao.sh:440-460`.

O caso também não cobre um `start` já enviado cuja resposta se perde e cujo efeito chega posteriormente. `bin/tests/test_pista_admissao.sh:718-745,777-814`.

**Correção mínima:** recuperar o caso dos vários abandonados e acrescentar o intercalamento determinístico de `start` inconclusivo, cancelamento e resposta tardia.

## 0. Reavaliação dos cinco bloqueios da c4

| Bloqueio de x_9 | Situação | Evidência |
|---|---|---|
| B1 — término convertido em cancelamento | **Parcial** | O término comprovado antes do cancelamento preserva seu rc. Ainda existe ambiguidade na interrupção com 137 e perda de confirmação do sinal. `bin/pista.sh:361-384` |
| B2 — lançamento inconclusivo | **Parcial** | A recusa reconhecida do daemon termina em 71. Restam as recusas definitivas descritas no B2 deste laudo. `bin/pista_roda.sh:90-110` |
| B3 — preparação bloqueada | **Parcial** | Operações externas têm prazo e o descritor do job deixa de chegar aos subprocessos. A aquisição de `.prepara` continua sem prazo, assim como a espera de `.operacao` pelo cancelamento. `bin/pista.sh:43-56,208-220,256,678`; `bin/pista_roda.sh:48-82,154` |
| B4 — lançamento após cancelamento | **Parcial** | `create`, `start` e publicação do cancelamento compartilham `.autoriza`. Uma operação já enviada e inconclusiva conserva a possibilidade de efeito tardio. `bin/pista_roda.sh:90-125`; `bin/pista.sh:350-353,663-678` |
| B5 — perda de log | **Parcial** | Término normal recolhe log conferido antes do `rm`. Cancelamento ainda perde sua fonte de log, conforme B4 deste laudo. `bin/pista.sh:288-310,373-390` |

### Cumprimento do redesenho

- O Docker passou a determinar existência, identidade, execução, ExitCode e OOM. A criação está separada do início e o início usa o ID imutável retornado pelo Docker. `bin/pista.sh:236-251,288-310`; `bin/pista_roda.sh:113-125,159-173`.
- As sete marcas antigas desapareceram. `rpc` registra a intenção de uma operação ainda sem confirmação, informação que uma consulta instantânea ao Docker não fornece. Essa marca também pode existir antes do envio efetivo. `bin/pista_roda.sh:90-100`.
- **`rpc` não constitui uma segunda autoridade sobre o estado do container.** Constitui uma condição adicional para liberar a reserva. Sua resolução continua dependente de prova sobre a operação pendente. `bin/pista.sh:346-353`.
- `cancelando` guarda também as fases `interrompendo` e `interrompido`. A distinção entre término por sinal e término espontâneo depende dessa informação adicional e do resultado Docker. `bin/pista.sh:361-377`.
- Os recuperadores destacados saíram. A recuperação ocorre pela cabeça viva da fila ou pela espera do próprio job. `bin/pista_roda.sh:147-152`; `bin/pista.sh:408-421,551-562,621-628`.
- Os três arquivos têm 720, 209 e 965 linhas, totalizando 1.894. São 112 linhas a menos que as 2.006 informadas para a c4. A comparação Git contra main e a identidade do hash estão [nao verificado].
- O anexo x_11 demonstra criação sem início, leitura depois do término e recusa de início depois do `rm`. A concorrência efetiva entre `start`, `kill` e `rm` permanece [nao verificado].

**Julgamento de x_10 e x_12: parcial.** O desenho principal entrou. Os bloqueios acima impedem declarar cumpridas todas as garantias.

## 1. Docker lento e exclusão global

Não encontrei chamada de Docker, Git ou remoção de worktree executada com `.admissao` tomada pelo código novo. As operações demoradas estão sob exclusões por job ou `.prepara`. `bin/pista.sh:254-286,339-399`; `bin/pista_roda.sh:48-82,139-173`.

`ping`, `estado` e `pede` também deixaram de disparar recuperação Docker. Vários donos mortos não acrescentam diretamente vários timeouts Docker a essas consultas. `bin/pista.sh:472-542,615-628`.

Ainda existem esperas relevantes:

- `estado` aguarda `.arquivo` e percorre o histórico. `bin/pista.sh:443-469,526-542`.
- A auditoria de conclusão pode percorrer todo `cancela.log` sob `.admissao`. `bin/pista.sh:322-337,395-399`.
- Enquanto fechada, a medição percorre os jobs legados. `bin/pista.sh:138-140,164-199`.

**Resposta em até 30 segundos com vários abandonados:** [nao verificado]. O caso atual mede a concorrência com uma criação lenta. `bin/tests/test_pista_admissao.sh:440-460`.

## 2. As 12 decisões de x_2

| Decisão | Julgamento | Evidência |
|---|---|---|
| 1. Admissão por peso | Cumprida | Peso persistido antes do ID, padrão oito, soma conferida. `bin/pista.sh:424-435,472-524` |
| 2. FIFO | Parcial | Ordem monotônica persistida, mas a corrida do B1 pode destruir um pedido legítimo. `bin/pista.sh:143-160,503-510`; `bin/pista_roda.sh:139-153` |
| 3. Reserva | Parcial | Exclusão correta com capacidade constante. Reservas definitivamente irresolvidas pelo B2. `bin/pista.sh:350-353,424-435` |
| 4. Instalação e volta | Parcial | Fechamento implementado. Barreira administrativa pendente conforme B6. `bin/pista.sh:692-705` |
| 5. Retenção | Parcial | 200 visíveis, oito no estado e consulta nos dois diretórios. Retomada após morte do arquivador ainda depende de outra operação. `bin/pista.sh:93-100,443-469,526-542` |
| 6. Custo | Cumprida | Índice de ativos e varredura Python, sem subprocesso por entrada histórica. `bin/pista.sh:103-140,424-435,526-542` |
| 7. Protocolo | Parcial | Ping ampliado e gramática principal preservada. Regressão do log cancelado e diferenças em IDs legados. `bin/pista.sh:437-440,574-628` |
| 8. Cliente | Cumprida por leitura | Parser aceita os campos adicionais do ping. A gramática ordinária do estado permanece compatível. `bin/suite.sh:501-516` |
| 9. Porta e credenciais | Cumprida | Caracteres e verbos delimitados, arquivo de ambiente mantido no host. `bin/pista.sh:615-641`; `bin/pista_roda.sh:164-165` |
| 10. Identidade | Cumprida | Colisões verificadas em ambos os diretórios sob exclusão. `bin/pista.sh:489-524` |
| 11. Contrato do instrumento | Parcial | Limite de peso implementado. Medições anteriores e posteriores, instalação e certificação efetiva [nao verificado]. `bin/pista.sh:424-435,487-493` |
| 12. Cancela | Parcial | ID exato, SQL delimitado e rc posterior à limpeza implementados. Restam B4 e B5 e operações inconclusivas. `bin/pista.sh:277-286,339-399,644-689` |

### Pode exceder os núcleos?

Com capacidade constante, índice íntegro e somente o par novo admitindo, não encontrei intercalamento de excesso de reserva. A conferência da soma e a gravação do `inicio` acontecem na mesma exclusão. `bin/pista_roda.sh:137-143`; `bin/pista.sh:424-435`.

Com capacidade variável, pode. O `nproc` é consultado antes da aquisição da trava. Uma redução nesse intervalo permite admitir com capacidade desatualizada. `bin/pista_roda.sh:137-142`.

A FIFO é respeitada entre pedidos publicados. A ordem é definida na publicação, de modo que pedidos ainda anteriores à aquisição da trava podem inverter sua chegada externa. `bin/pista.sh:487-510`.

### Pode travar para sempre? Quem avisa?

Sim, nestes estados:

| Estado | Consequência |
|---|---|
| `rpc=create`, ausência continuadamente confirmada | Reserva permanece. `bin/pista.sh:350-353` |
| `rpc=start`, container permanece `created` | Reserva permanece. `bin/pista.sh:350-353` |
| Container exited 137 sem OOM e marca `interrompendo` | Reserva permanece, inclusive com daemon novamente acessível. `bin/pista.sh:372-374` |
| Limpeza permanentemente recusada | Rc terminal não publicado. `bin/pista.sh:390-407` |

O `cancela` explícito informa a falha e registra trilha. O executor vivo pode imprimir o problema em `roda.out`. A recuperação automática suprime `Recusa` e continua tentando. `espera` pode permanecer bloqueada sem informar a causa. **Não existe aviso ativo ao operador nessa recuperação.** `bin/pista.sh:401-421,544-571`; `bin/pista_roda.sh:192-194`.

A intervenção administrativa mencionada em x_8 é necessária nesses estados. Sua execução real está [nao verificado].

## 3. Resultado real e consumidores

| Saída | Leitor atual |
|---|---|
| Verde real, rc 0 e provas completas | Certifica. `bin/suite.sh:792-797`; `bin/pista_certifica.sh:48-119` |
| Vermelho real, rc 1 e provas completas | Retorna 1. `bin/suite.sh:799-802` |
| `cancelado`, rc 130 | Três tentativas de leitura e infraestrutura 71 por ausência de recibo. `bin/suite.sh:688-748` |
| Abandono na fila, rc 130 | Mesmo tratamento do cancelamento explícito. `bin/pista.sh:382-384,550-565` |
| Infraestrutura, rc 71 | Interrompe a coleta e informa infraestrutura. `bin/suite.sh:732-748` |
| Rc natural 130 com recibo | Passa pela leitura de recibo. Com prova de vermelho, retorna 1. Sem essa prova, no pouso retorna 71 e no recorte pode devolver 130. `bin/suite.sh:741-754,799-809` |

**O número 130 isolado permanece ambíguo.** O servidor distingue o término natural pelo cabeçalho `id=` e o cancelamento pelo texto `cancelado`. O cliente atual conhece somente a gramática do recibo. `bin/pista.sh:437-440,550-568`; `bin/suite.sh:725-748`.

Há uma divergência literal em x_12 entre reservar 130 exclusivamente ao cancelamento e preservar integralmente o rc natural. A implementação escolheu preservar o rc natural. A interpretação explícita pelo cliente pertence ao pouso B. [nao verificado]

Uma suíte verde ou vermelha comprovadamente `exited` antes da consulta de cancelamento é recolhida com seu resultado real. A causalidade em um término espontâneo 137 concorrente com `docker kill` permanece [nao verificado]. `bin/pista.sh:361-377`.

Não encontrei caminho que converta um cancelamento concluído em verde certificável. O certificador exige rc 0, identidade, camadas, ausência de OOM e provas de inteira. `bin/pista_roda.sh:36-38`; `bin/pista_certifica.sh:48-111`.

O leitor de impacto continua exigindo rc 0 ou 1 em seu TSV. A adaptação do escritor e o comportamento dos painéis estão [nao verificado]. `bin/suite_impacto_estado.py:45-56`.

## 4. Cancela e bancos

A seleção SQL está corretamente delimitada. Usa igualdade para `test_<id>` e expressão ancorada para `test_<id>_[0-9]+`. Um ID de oito caracteres hexadecimais não é alcançado pelo prefixo de um ID legado de sete. `bin/pista.sh:33,93-100,277-286`.

O Django recebe o nome do banco pelo `REGUA_DB`. `bin/pista_roda.sh:165`; `app/config/settings/ci.py:17`.

O comando usa `"$POSTGRES_USER"` dentro de `pista_db`, sem senha no texto. A autenticação efetiva e as permissões para executar `DROP DATABASE ... WITH (FORCE)` nas pistas estão [nao verificado]. `bin/pista.sh:285-286`.

Quanto ao nascimento posterior:

- Depois da marca `cancelando`, uma nova autorização de `create` ou `start` é recusada. `bin/pista_roda.sh:36-38,113-121`.
- Uma chamada previamente enviada cujo retorno foi perdido pode continuar inconclusiva quando a marca é publicada. O `cancela` então falha e conserva o peso. `bin/pista.sh:350-353,673-684`.
- O efeito tardio dessa chamada no daemon real está [nao verificado].

A garantia de ausência de novo início depois de cancelamento **concluído** permanece sustentada pela remoção confirmada do container e pela verificação da autorização. `bin/pista.sh:385-399`; `bin/pista_roda.sh:113-121`.

## 5. Instalação e volta

| Situação | Julgamento |
|---|---|
| Novos pedidos e cancelamentos durante fechamento | Recusados sob exclusão. `bin/pista.sh:490-491,648-676` |
| Bash antigo suspenso antes do pedido | A porta antiga pode prosseguir depois da troca. `x_6_servidor_atual.sh:24-27` |
| `setsid`, executor e descendentes antigos | A drenagem integral depende do inventário administrativo. [nao verificado] |
| Drenagem terminar cedo | Não demonstrada a barreira que exclua essa possibilidade. B6. |
| Drenagem nunca terminar | Possível diante dos estados inconclusivos ou de processos suspensos. `bin/pista.sh:350-353,373-374,678` |
| Pede novo suspenso durante volta | Conservando `.fechada`, a retomada recusa esse pedido. `bin/pista.sh:490-491`; `bin/tests/test_pista_admissao.sh:937-949` |

O procedimento de volta fornecido em x_8 possui preflight de colisões e `mv -nT`, com verificação da origem depois de cada movimento. Pela leitura do procedimento, preserva os recibos e para diante de colisão. Sua execução com o predecessor real está [nao verificado].

O selo `fechamento` substitui o servidor antigo por um script que imprime `legado`. Ele não prova drenagem, retorno de recibos pelo predecessor nem conferência do par instalado. `bin/tests/test_pista_admissao.sh:912-949`.

## 6. Comparação com o par atual x_6/x_7

| Aspecto | Comparação |
|---|---|
| CPU e memória | Mantidos `--cpus` pelo parallel e `--memory 6g`. `x_7_roda_atual.sh:58`; `bin/pista_roda.sh:159-164` |
| Rede e credenciais | `pista_net` e `env_pista` preservados. `x_7_roda_atual.sh:58-59`; `bin/pista_roda.sh:164-165` |
| Variáveis | Preservadas `REGUA_DB`, `PYTHONDONTWRITEBYTECODE` e as seis informações HASNER. `x_7_roda_atual.sh:59-60`; `bin/pista_roda.sh:165-168` |
| Montagens e argumentos | Preservados app, staticfiles somente leitura, settings CI, noinput e parallel. `x_7_roda_atual.sh:61-63`; `bin/pista_roda.sh:169-172` |
| Shm e ulimits | Ambos usam os padrões do Docker. Mesmas referências acima. |
| Imagem | Melhora. O executor utiliza o ID da imagem cujas camadas conferiu. `bin/pista_roda.sh:57-73,171` |
| Log | Antes era captura contínua. Agora, consulta Docker durante o voo e coleta terminal. O log da execução interrompida é perdido, conforme B4. `x_7_roda_atual.sh:58-64`; `bin/pista.sh:288-310,574-599` |
| Limpeza | Antes usava helper Docker e prune. Agora tenta Git, remoção local e helper. `x_7_roda_atual.sh:71-73`; `bin/pista.sh:254-274` |
| Diagnóstico | Desaparece a mensagem `imagem camadas local=... vm=...`. Falhas de preparação passam ao diagnóstico de infraestrutura. `x_7_roda_atual.sh:38-52`; `bin/pista_roda.sh:48-78,174-179` |
| SHA de sete caracteres | Antes aceito em novos pedidos, agora recusado. Consultas históricas de sete permanecem. `x_6_servidor_atual.sh:13-14`; `bin/pista.sh:33,93-100,472-475` |

## 7. Selo

Além do caso obrigatório faltante, encontrei as seguintes fragilidades:

- `morto` usa eventos globais `evento_ps` e `ps_mudo`. Uma consulta do executor vivo pode satisfazer o evento esperado do recuperador. O teste pode avançar antes de exercitar a recuperação pretendida. `bin/tests/test_pista_admissao.sh:101-106,416-434`.
- `criacao` chama `cancela` imediatamente depois da rejeição definitiva. Isso enfraquece a prova de que a rejeição, sozinha, libera a reserva e permite prosseguir a FIFO. `bin/tests/test_pista_admissao.sh:718-726`.
- `cancelamento_sem_lancar` confere ausência de início, mas não exige ausência de chamada `create`. Um container criado e depois removido pode escapar dessa asserção. `bin/tests/test_pista_admissao.sh:622-645`.
- O caso da rejeição tardia introduz manualmente um container no dublê. Trata-se de uma prova da reconciliação após seu aparecimento. O comportamento concorrente efetivo do daemon permanece [nao verificado]. `bin/tests/test_pista_admissao.sh:729-745`.
- D

[truncado em 20000 de 24303 caracteres]

## 18/12 23:05 · sessao 26ba7efbab36 · LIMPEZA-3-ORIGEM-1212-2010 · construtor · origem=Code

RESUMO: verde | proximo: Code conferir RED-CERTO e suite, opus verificador conferir o diff | onde: bin/tests/test_copias_por_obra.sh:38

## Cura B2

- Unicidade do nome e da identidade verificada em toda a skill, com espaços e tabs colapsados e caixa normalizada. Ocorrências adicionais retornam rc 3 com número da linha. (`bin/tests/test_copias_por_obra.sh:38-48`)
- Comparação literal e vedações preservadas. Contagem atualizada para 20 MORDE. (`bin/tests/test_copias_por_obra.sh:27-58,165`)
- Somente o selo foi alterado. Skill e `.ref` conferidos sem diff. (`.claude/skills/raias-e-pouso/SKILL.md:74-76`, `bin/tests/claude_md_regras.ref:122`)

## RED e mutante

| MORDE | Juiz da base | Juiz novo |
|---|---:|---:|
| 17 — Dois espaços | rc 0 | rc 3 |
| 18 — Tab | rc 0 | rc 3 |
| 19 — Sublinhado `---` | rc 0 | rc 3 |
| 20 — Dois espaços e limite 3 | rc 0 | rc 3 |

Cada caso novo produziu diagnóstico na linha 83 da skill mutada. (`bin/tests/test_copias_por_obra.sh:38-45,158-162`)

**Mutante executado:** restauração exclusiva do reconhecedor de títulos da base, mantendo as 20 mordidas. As quatro novas voltaram a dar verde e o selo saiu com rc 1. (`bin/tests/test_copias_por_obra.sh:38-45,76-78`)

## Testes executados [nao verificado]

- `test_copias_por_obra.sh` — rc 0, 20 MORDE vermelhos. (`bin/tests/test_copias_por_obra.sh:165`)
- `test_claude_md_regras_preservadas.sh` — rc 0, 882 linhas preservadas e 8 MORDE vermelhos. (`bin/tests/test_claude_md_regras_preservadas.sh:223-224`)

O preservador emitiu também um aviso `Broken pipe`. Sua origem específica está [nao verificado].

O [r.md](/tmp/tmp.49cL2or6Ze/r.md) contém a saída individual das 20 mordidas, o RED e a execução do mutante.

LEI-AKITA: origem=bin/tests/test_copias_por_obra.sh:38, testemunha=secao literal da skill, RED=quatro titulos repetidos, quem-mais-le=runners de bin/tests, juizes novos=0, padrao=n/a (instrumento)

## Pendente

Suite integral, certificação pelo Code, opus verificador, APROVA-DIFF e efeito em produção [nao verificado]. [nao verificado]

## 18/12 23:00 · sessao 18b177ad4268 · PISTA-PESO · construtor · origem=Code

RESUMO: achado | proximo: certificacao Code dos REDs e mutantes, opus final APROVA-DIFF | onde: bin/pista.sh:339

## Entrega c5

Implementação concluída nos três arquivos autorizados.

- [bin/pista.sh](../bin/pista.sh:339) — reconciliação pelo estado do Docker, cancelamento, admissão e retenção.
- [bin/pista_roda.sh](../bin/pista_roda.sh:90) — criação e início separados, preparação com prazo e execução pela identidade imutável do container.
- [bin/tests/test_pista_admissao.sh](../bin/tests/test_pista_admissao.sh:343) — **22 casos passaram na execução final**, rc 0.

O diff contra `main` passou de **2.006 para 1.894 linhas**, redução de 112 linhas. Contagem por arquivo obtida com `git diff --numstat main`. [nao verificado]

**[r.md completo — relatório, REDs, 16 mutantes em blocos diff aplicáveis e procedimento de instalação e volta](/tmp/tmp.O9H8FumRol/r.md)**

## Ciclo de vida

O arquivo adicional `rpc` registra uma requisição enviada ou em preparação cuja resposta ainda precisa ser confirmada. O subprocesso responsável pela requisição sobrevive à morte do dono entre a gravação dessa marca e o envio. A consulta inconclusiva conserva o peso. `bin/pista_roda.sh:90-121`, `bin/pista.sh:339-405`.

O log completo e o recibo precedem a remoção do container. O rc terminal sucede a confirmação de saída e a limpeza. Uma suíte efetivamente terminada conserva seu resultado. `bin/pista.sh:288-405`.

Há uma tensão entre preservar um rc natural 130 e reservar o número 130 ao cancelamento. Nesta implementação, o término natural 130 conserva seu recibo, enquanto o cancelamento concluído devolve `cancelado`, rc 130. `bin/pista.sh:312,437,544`, `bin/tests/test_pista_admissao.sh:659`.

## RED e mutantes

O RED direto sobre a c4 demonstrou a conversão indevida de um término verde em cancelamento. Os 16 mutantes foram aplicados e executados individualmente em cópias temporárias. Todos caíram por asserção. [nao verificado]

| Mutante | Caso que caiu |
|---|---|
| M1 — admissão fora da exclusão | `capacidade`, bin/tests/test_pista_admissao.sh:343 |
| M2 — ultrapassagem da FIFO | `fifo`, :369 |
| M3 — perda do término real | `termino_real`, :659 |
| M4 — recusa definitiva tratada como inconclusiva | `criacao`, :718 |
| M5 — liberação de criação inconclusiva | `criacao`, :718 |
| M6 — preparação sem prazo | `prazo_preparacao`, :748 |
| M7 — start posterior ao aceite | `cancela_antes_start`, :777 |
| M8 — limpeza SQL por prefixo | `cancelamento`, :463 |
| M9 — falha de coleta ignorada | `coleta_falha`, :674 |
| M10 — consulta ignora o arquivo | `espera_arquivada`, :556 |
| M11 — pedido durante fechamento | `fechamento`, :912 |
| M12 — Docker mudo interpretado como ausência | `morto`, :407 |
| M13 — morte do dono suprime a requisição marcada | `morte_durante_create`, :796 |
| M14 — retenção de 201 terminados | `historico`, :498 |
| M15 — Docker sob a exclusão de admissão | `docker_lento`, :440 |
| M16 — publicação do rc antes da limpeza | `recibo_antes_rm`, :697 |

Os blocos `diff` de cada mutante, com três linhas de contexto, estão no [r.md](/tmp/tmp.O9H8FumRol/r.md).

## Pendências de verificação

- Certificação pelo Code, opus final e APROVA-DIFF [nao verificado].
- Instalação, drenagem dos produtores legados, restauração do histórico e conferência dos hashes nas pistas reais [nao verificado].
- Resposta perdida de `kill`, seguida de rc 137 sem OOM, pode exigir prova administrativa do sinal. A reserva permanece enquanto essa prova estiver inconclusiva. `bin/pista.sh:339-405`.
- Medições operacionais das duas horas anteriores e posteriores [nao verificado].

LEI-AKITA: origem=bin/pista.sh e bin/pista_roda.sh, testemunha=peso gravado pelo pede, RED=bin/tests/test_pista_admissao.sh, quem-mais-le=bin/suite.sh, juizes novos=0, padrao=n/a (instrumento).

## 18/12 22:51 · sessao 754b705e6bb1 · LIMPEZA-3-ORIGEM-1212-2010 · verificador · origem=Code

RESUMO: bloqueia 1 | fila 1 | proximo: curar a unicidade do titulo no selo e reconferir | onde: bin/tests/test_copias_por_obra.sh:38

## 1. Fidelidade ao aval

| Exigência de `x_2_aval.txt:1` | Conferência |
|---|---|
| Criador limpa no mesmo ato | Preservada. Skill:75 |
| Mantém as duas cópias mais novas | Preservada. Skill:75 |
| Pouso remove todas as cópias da obra | Preservada. Skill:75 | [nao verificado]
| Ref anterior em `refs/rescaldo` | Preservada. Skill:75 |
| Remoção sem `--force` | Preservada. Skill:75 |
| Sem script operacional novo | Preservada. `x_1_diff.patch:1-61` |
| Seis proibições de remoção | Todas preservadas. Skill:75 |

Skill = `.claude/skills/raias-e-pouso/SKILL.md`.

A linha 76 incorpora as ressalvas exigidas pelo CODEX item 1, preservando sua autoridade sobre cópias recusadas (`.claude/skills/codex-e-agentes/SKILL.md:44-47`).

## 2. Compatibilidade com as regras vivas

- O limite de duas cópias tem aval posterior ao corte de uma cópia por obra (`app/docs/CORTES.md:669`, `x_2_aval.txt:1`).
- A limpeza no pouso deve respeitar o ato indivisível de merge, commit e deploy (`app/docs/LEIS.md:135`, Skill:46-48).
- O ato sobre o estoque existente continua esperando o `!` (`app/docs/CORTES.md:768`, `app/docs/BACKLOG.md:2967`).
- O diff é mão única e exige opus final com `APROVA-DIFF` antes do merge (`CLAUDE.md:301-305`).

### B1 anterior — FECHADO

| Caminho do wrapper | Proteção |
|---|---|
| `LEASE_PERDIDA` antes do GO (`bin/codex_pergunta.sh:1152`) | Skill:76 |
| `LEASE_PERDIDA` no inventário final (`bin/codex_pergunta.sh:1205-1207`) | Skill:76 |
| `LEASE_PERDIDA` no fechamento (`bin/codex_pergunta.sh:582-583`) | Skill:76 |
| Recusa por inventário proibido (`bin/codex_pergunta.sh:1208-1214`) | Descarte específico pelo comando da `.recusa`, Skill:76 |
| Recusa anterior à execução, rc 2 (`bin/codex_pergunta.sh:799-801`, `:1114`) | Regra de limpeza ordinária, Skill:75-76 |

A proteção alcança inclusive o caso em que a `.recusa` já contém ordem de descarte e o fechamento posteriormente determina `LEASE_PERDIDA`. O descarte ordinário por inventário continua autorizado pelo CODEX item 1, com seu `flock` e `--force` (`bin/codex_pergunta.sh:1214`, `.claude/skills/codex-e-agentes/SKILL.md:44-47`, Skill:76).

## 3. Mordida do selo

Executei o juiz Python efetivo e os filtros dos 16 MORDE em memória, sem criar arquivos (`bin/tests/test_copias_por_obra.sh:14-53`, `:77-149`).

| Estado | Resultado |
|---|---|
| Skill atual | rc 0 |
| Cada um dos 16 MORDE | rc 3 |
| Título apagado ou trocado | rc 3 |
| Criador, mesmo ato, limite, pouso, ref, remoção sem força, sem script | Cada cláusula apagada ou trocada: rc 3 | [nao verificado]
| Cada uma das seis proibições | Apagada ou trocada: rc 3 |
| `LEASE_PERDIDA`, alcance temporal, recusa rc 3, comando `.recusa`, recusa rc 2 | Cada cláusula apagada ou trocada: rc 3 |

A conferência literal funciona pelo comparador de `bin/tests/test_copias_por_obra.sh:22-25,47-52`.

**B2 — BLOQUEIA — unicidade incompleta do título.**

O juiz reconhece somente um espaço entre `##` e `Copias`. Acrescentar ao fim da skill uma segunda seção com o mesmo título Markdown, usando dois espaços, mantém o selo verde (`bin/tests/test_copias_por_obra.sh:38-42`).

Estado reproduzido, mantendo a seção original intacta:

```markdown
##  Copias por obra (LIMPEZA-3-ORIGEM-1212-2010)
```

Seguido das próprias linhas 75 e 76.

Resultados em memória (`bin/tests/test_copias_por_obra.sh:14-53,77-149`):

| Estado | Juiz | MORDE vermelhos |
|---|---|---|
| Segundo título com dois espaços, corpo idêntico | rc 0 | 16/16 |
| Segundo título H2 sublinhado com `---`, corpo idêntico | rc 0 | 16/16 |
| Segundo título com dois espaços, limite aumentado para três | rc 0 | 16/16 |

Mesmo com os corpos idênticos, há duas seções com o mesmo título. Portanto, o defeito está dentro da garantia expressa de unicidade (`bin/tests/test_copias_por_obra.sh:4,38-42,108-116`).

**Bloqueia** por selo insuficiente de entrega obrigatória (`x_2_aval.txt:1`, `CLAUDE.md:164`).

## 4. Referências

Hashes recalculados pela convenção de `bin/tests/test_claude_md_regras_preservadas.sh:122-129`.

| Linha da skill | SHA-256 abreviado | Linha do `.ref` |
|---|---|---|
| 74 | `bf0e4b9640b08064…` | 643 |
| 75 | `dbd184a88fe83d2e…` | 775 |
| 76 | `578ad5e4d761d09d…` | 321 |

- Contra a main informada no anexo, três hashes acrescentados e zero removidos (`x_1_diff.patch:17-47`).
- O delta substitui corretamente o hash da ressalva anterior (`x_3_delta_s4.patch:14-35`).
- Multiconjunto conferido em memória com 882 linhas, zero faltantes e zero excedentes (`bin/tests/test_claude_md_regras_preservadas.sh:93-96,122-129`).
- Nome da regra presente em `bin/tests/claude_md_regras.ref:122`.

Comparação direta com a main [nao verificado].

## 5. Leitores

| Leitor da skill | Local |
|---|---|
| Agentes pelo gatilho | `CLAUDE.md:76-81` |
| Selo novo | `bin/tests/test_copias_por_obra.sh:9-53` |
| Instrumento com efeito | `bin/tests/test_instrumento_so_com_efeito.sh:11-31` |
| Preservador | `bin/tests/test_claude_md_regras_preservadas.sh:93-96` |
| Modelo de agente | `bin/tests/test_agente_no_modelo.sh:357-365,433-440` |
| Segredo | `bin/tests/test_segredo_fora_do_argv.sh:34-40` |
| Suite | `bin/tests/test_suite_sh.sh:20-24` |
| Teto de construtores | `bin/tests/test_teto_construtores_fonte_unica.sh:15,47-50` |

O leitor dos `.ref` continua em `bin/tests/test_claude_md_regras_preservadas.sh:44,66,131-150`, com escritor das linhas em `:138`.

Nenhuma quebra identificada nesses leitores. O selo entra pelos runners existentes (`bin/regua.sh:138-145`, `bin/suite_impacto_host.sh:18-48`). Execução integral [nao verificado].

## 6. Reconferência do laudo anterior

| Item | Resultado |
|---|---|
| B1 | Fechado. Proteção incondicional da lease, Skill:76. |
| B2 | Os dois estados anteriores com H1 foram fechados. Permanece o defeito de unicidade demonstrado nesta volta (`bin/tests/test_copias_por_obra.sh:34-42`). |
| B3 | Continua fechado (`bin/tests/claude_md_regras.ref:122`). |
| F1 | Continua em fila (`app/docs/BACKLOG.md:2967`, `CLAUDE.md:297-300`). |

**F1 — FILA.** O BACKLOG ainda atribui a construção ao opus. A cláusula pétrea vigente atribui `.claude/` ao Codex nas obras novas.

**Estado que falha** — despacho de opus construtor com os quatro arquivos do diff, recusável pela porta de `bin/disjuntor.py:4219-4223`. Divergência externa à fatia textual, em fila pelo `CLAUDE.md:168-170`. Autoria efetiva [nao verificado].

## 7. Vedação de títulos e limite do selo

A guarda nova não barra texto legítimo presente na skill atual. Seus títulos são H2, e os separadores do frontmatter são `---` (Skill:1-4,11-81).

Conferência em memória:

| Texto acrescentado | Juiz |
|---|---|
| `# comentario` indentado com quatro espaços | rc 0 |
| Separador `---` | rc 0 |
| Separador isolado `====` | rc 3 |
| Seção sob H1 revogado | rc 3 |

Fonte: `bin/tests/test_copias_por_obra.sh:27-36`.

O cabeçalho acerta ao limitar o julgamento semântico de prosa de outras seções. A promessa de unicidade, entretanto, permanece descumprida pelo estado estrutural demonstrado em B2 (`bin/tests/test_copias_por_obra.sh:4,38-42`).

## Próximo passo

Curar B2, reconferir e cumprir suite verde e opus final com `APROVA-DIFF` (`CLAUDE.md:171-174,301-305`). [nao verificado]

PROXIMO vivo, suite inteira, efeito real, GB liberados e teto efetivo de cópias [nao verificado]. [nao verificado]

## 18/12 22:47 · sessao e4237ef47e96 · PREVISTO-ZERADO-SEM-GUARDA · leitura · origem=Code

RESUMO: reduzir | proximo: obter ! para reduzir o PRONTO aos dois invalidadores e registrar os riscos residuais | onde: app/ponto/services/fechamento.py:2071

**DECISÃO DO LAÇO — REDUZIR ESCOPO.** A cura do dano medido cabe nos dois invalidadores. A garantia concorrente de todos os escritores ainda exige um protocolo cuja segurança a c15 não demonstrou. Proponho reduzir mediante corte literal do Ronald, pois o PRONTO vigente continua exigindo proteção integral do mensal guardado. `app/docs/BACKLOG.md:1533`, `CLAUDE.md:162-170`, `CLAUDE.md:233-238`

## 1. Causa das falhas

O mecanismo principal é a **retenção das travas entre atos do mesmo TestCase**.

Na c15, criar um vínculo já chama `invalidar_previsto`, que adquire Colaborador antes mesmo de verificar se existe mensal candidato. A aquisição fica registrada na fila de `on_commit` da transação exterior. Quando um ato posterior pede Empresa, o helper exige que ela tenha sido registrada antes do primeiro Colaborador daquela transação. `app/escala/signals.py:138-150`, `app/ponto/services/fechamento.py:2076-2085`, `app/ponto/services/fechamento.py:2409-2420`, `app/chamados/services/trava_do_colaborador.py:32-80`, `app/folha/export.py:624-665`

Isso explica tanto a mensagem de Empresa ausente quanto a de Empresa travada depois do dono. A exigência considera todos os donos registrados na transação, inclusive aqueles de atos anteriores. `app/folha/export.py:653-665`

| Porta | Chamador de produção já segura Colaborador? |
|---|---|
| `executar_vinculo` | Nenhum identificado entre tela, régua, Haiku, chamado e comando de cura de fase. O executor abre seu atomic e pede a trava na entrada. `app/colaboradores/services/vinculo.py:196-208`, `app/colaboradores/views.py:427`, `app/escala/regua_defesa.py:314`, `app/colaboradores/services/troca_pelo_chat.py:75`, `app/ponto/management/commands/censo_fase_12x36.py:426` |
| `aplicar_marca` | Na execução normal do comando, nenhum dono anterior identificado. Cada segmento possui sua própria transação. `app/colaboradores/management/commands/marcar_feriado_do_posto.py:103-124`, `app/colaboradores/services/feriado_do_posto.py:324-378` |
| `previa_da_marca` | **Sim, entre segmentos da própria prévia.** O atomic exterior conserva as travas até desfazer a simulação. Uma segunda Empresa pode provocar a exceção mesmo fora de TestCase. A prévia está restrita à sombra. `app/colaboradores/services/feriado_do_posto.py:394-430` |
| Plano de folgas | Nenhum identificado. A aquisição começa em `_travar_correcao`. `app/escala/views_plano_folgas.py:115-125`, `app/escala/views_plano_folgas.py:157`, `app/escala/views_plano_folgas.py:217` |
| `marcar_trabalha_em_feriado` | Sim, quando chamada por `aplicar_marca`, mas nesse caminho Empresa já antecede Colaborador. O comando administrativo chama diretamente. `app/colaboradores/services/feriado_do_posto.py:369-375`, `app/colaboradores/management/commands/sincronizar_feriado_admin.py:69-73` |
| Posto | Nenhum identificado na entrada pela tela ou pelo backfill. A aquisição começa dentro do serviço. `app/colaboradores/views.py:929`, `app/colaboradores/management/commands/backfill_municipio_posto.py:93`, `app/colaboradores/services/estrutura.py:65` |
| Transferência | A view começa a aquisição. O serviço `salvar_inteiro` recebe Colaborador já travado, com origem e destino adquiridos anteriormente pela view. O decorator apenas consulta. `app/colaboradores/mixins.py:292-313`, `app/colaboradores/views.py:1511-1535`, `app/colaboradores/services/colaborador.py:162` |
| `aplicar_folga_calendario` | Nenhum identificado. O decorator confere permissão e a view inicia a aquisição no próprio atomic. `app/colaboradores/mixins.py:329-346`, `app/escala/views.py:642-644` |

As fixtures que reproduzem a retenção incluem as de escala, feriado, plano, calendário e transferência. `app/colaboradores/tests/test_escala_aceite.py:26-50`, `app/colaboradores/tests/test_feriado_por_posto.py:52-100`, `app/escala/tests/test_bug136_plano_em_lote_relavra.py:29-47`, `app/escala/tests/test_folga_aplicar.py:12-32`, `app/ponto/tests/test_materializar_turnos.py:50-122`

**Conclusão:** há fundamento para atribuir grande parte do vermelho à transação exterior dos testes. A prévia tem um contraexemplo próprio, e a cobertura de todas as composições possíveis em produção permanece [nao verificado]. Ocorrência efetiva de `EntregaNaoTravada` em produção [nao verificado]. [nao verificado]

## 2. Fidelidade à opção C

A c15 cumpriu C parcialmente. Os invalidadores passaram a sincronizar pelo Colaborador e os dois registradores de TXT passaram a adquirir os donos dos mensais existentes. `app/ponto/services/fechamento.py:2077`, `app/ponto/services/fechamento.py:2117`, `app/ponto/services/fechamento.py:2445-2457`, `app/folha/views.py:137`, `app/folha/management/commands/regerar_txt_dominio.py:69`

Entretanto, permaneceu a seguinte ampliação:

| Exigência | Portas que ainda a fazem |
|---|---|
| `com_empresa=True` | `app/colaboradores/services/vinculo.py:208,947`, `app/colaboradores/services/feriado_do_posto.py:349,369`, `app/colaboradores/services/estrutura.py:65`, `app/escala/views.py:644`, `app/escala/views_plano_folgas.py:120` |
| `empresa_ids` | `app/colaboradores/services/colaborador.py:162`, `app/colaboradores/views.py:1518`, `app/ponto/services/fechamento.py:1856` |
| `para_lavra=True` | `app/escala/services/cadastro_tipo.py:158`, `app/ponto/portas/celula.py:620`, encaminhado ao helper em `app/ponto/portas/celula.py:128` |

O Plano já possuía ordem Empresa → Colaborador na main. A célula também já possuía aquisição específica para cobrança viva pertinente ao intervalo. A c15 amplia essa última exigência para qualquer cobrança viva do dono. `x_6_diff_producao.patch`, `app/ponto/portas/celula.py:270-285`, `app/ponto/services/fechamento.py:2401-2412`

**O PRONTO exige o veto à escrita do mensal guardado e a exceção pela REGEN.** Nenhuma das novas exigências de Empresa nas portas de vínculo, posto, feriado ou calendário aparece no PRONTO. A sincronização de transferência, corte e nascimento foi uma escolha técnica da decisão c14. `app/docs/BACKLOG.md:1533`, `app/docs/CORTES.md:725`

## 3. Corte mínimo

### A. Guarda nos escritores do mensal

Há duas variantes.

**A1 — K6 no predicado do UPDATE.** Estreita a corrida entre consulta e escrita. Se o comando SQL começar antes do commit do TXT e esperar a linha mensal, sua visão da exportação pode continuar anterior à entrega. A demonstração em duas conexões permanece [nao verificado]. O POST aprova antes de registrar o TXT, enquanto o comando registra a entrega sem essa aprovação. `app/folha/views.py:224,282`, `app/folha/management/commands/regerar_txt_dominio.py:125`

Além disso, o predicado teria de preservar a autoridade do K6, incluindo desempate por `(gerado_em, pk)` e revogação do último TXT. `app/folha/export.py:669-705`, `app/folha/models.py:203-222`

**A2 — Trava da linha mensal e K6 relido depois da espera.** Fecha a corrida de primeira entrega somente se os registradores do TXT também participarem da sincronização. O comando constitui o contraexemplo à solução restrita ao escritor. `app/ponto/services/fechamento.py:2071-2085`, `app/folha/management/commands/regerar_txt_dominio.py:65-129`

Ainda há dois pontos:

- A Empresa do mensal vem do cadastro atual do Colaborador. Uma transferência concorrente pode trocar uma Empresa livre por outra guardada entre o K6 e o UPDATE. Travar exclusivamente o mensal deixa aberta essa mudança de autoridade. `app/ponto/models.py:410`, `app/ponto/models.py:490`, `app/colaboradores/views.py:1531-1535`
- Há caminho que invalida o mensal e depois alcança a trava do Colaborador pela revalidação de disputas. Acrescentar Mensal à ordem Empresa → Colaborador cria possibilidade de inversão com esse caminho. `app/escala/signals.py:138-182`, `app/chamados/models.py:2508-2519`, `app/ponto/services/fechamento.py:1106-1140`

O corte de competência interfere na escolha dos mensais alcançados pelo fato. A guarda da linha usa seu próprio mês e ano. Isso permite retirar `estrutura.py` da cura estrita da escrita proibida, deixando a eventual corrida de mapeamento de fatos para investigação própria. `app/ponto/services/fechamento.py:1992`, `app/ponto/services/fechamento.py:2014-2040`

### B. Somente os dois invalidadores

Consultar a guarda existente, excluir os mensais protegidos e conservar a invalidação síncrona dos livres. Reaproveitar os savepoints. Retirar a aquisição nova de Empresa e Colaborador. `app/ponto/services/fechamento.py:1984-1997`, `app/ponto/services/fechamento.py:2071-2149`

| Critério | A — Todos os escritores | B — Dois invalidadores |
|---|---|---|
| Arquivos e tamanho estimado | `fechamento.py`, aproximadamente 60–100 linhas. Respostas administrativas em `ponto/views.py`, 15–30. Protocolo dos dois TXT e estabilização específica da FK levariam o total a aproximadamente 125–225 linhas. Estimativa [nao verificado]. | `fechamento.py`, aproximadamente 15–35 linhas líquidas de produção. Estimativa [nao verificado]. |
| Resíduo | Primeira entrega, mudança da FK e ordem das travas enquanto não houver protocolo comum certificado. `app/folha/views.py:282`, `app/colaboradores/views.py:1535` | Primeira entrega e mudança da FK entre K6 e UPDATE. Também permanecem os escritores administrativos fora do veto novo. `app/ponto/services/fechamento.py:1668,1690,1711,1728,1875` |
| Dinheiro na corrida dos invalidadores | O UPDATE altera somente carimbos. Valores monetários errados como consequência posterior [nao verificado]. `app/ponto/services/fechamento.py:2085,2134` | Mesmo efeito direto. Os escritores de valores continuam sendo recálculo e restauração. `app/ponto/services/fechamento.py:1399,1419,1803` |
| PRINCÍPIO 7b | **Bloqueia enquanto o resíduo não estiver fechado.** `CLAUDE.md:162-170` | **Bloqueia pelo PRONTO atual**, mesmo com dinheiro intacto. `CLAUDE.md:162-170`, `app/docs/BACKLOG.md:1533` |

Há ainda o risco independente do `save()` inteiro da aprovação, capaz de regravar atributos antigos. O B8 recebeu essa responsabilidade e consta como pousado no BACKLOG. É necessário trazer sua versão vigente na nova base. `app/ponto/services/fechamento.py:1690`, `app/docs/CORTES.md:713`, `app/docs/BACKLOG.md:3346`

**Resposta direta:** não encontrei desenho demonstravelmente suficiente para o PRONTO literal, limitado aos escritores e sem sincronização nova em nenhuma outra porta. A simples guarda dentro do UPDATE melhora a situação, mas deixa a corrida descrita. `app/folha/management/commands/regerar_txt_dominio.py:125`, `app/ponto/services/fechamento.py:2085`

## 4. O que aproveitar e desfazer

### Aproveitar

- O predicado `GUARDA_COMPETENCIA` + K6. `app/ponto/services/fechamento.py:39,1984`
- O veto nominal da REGEN, já restrito ao universo autorizado. `app/ponto/services/fechamento.py:1732-1749`, `app/ponto/portas/regen_exportada.py:148-184`
- A ideia de excluir protegidas nos dois invalidadores e os savepoints que preservam o ato do DP. `app/ponto/services/fechamento.py:2075-2085,2121-2139`
- Os casos de hash, chave alternativa, revogação, liberdade fora da guarda e isolamento de falha SQL. `app/ponto/tests/test_previsto_zerado_sem_guarda.py:329,339,358,367,391,403,1314,1344,1363`

### Voltar ao texto da main NA CÓPIA

O x_6 identifica 24 arquivos de produção. Para o corte B, partir da main em todos eles e recolocar somente a cura dos invalidadores.

| Arquivos | Alterações a abandonar |
|---|---|
| `app/chamados/services/competencia_trancada.py:305`, `app/chamados/services/fio.py:874`, `app/chamados/views_cobrar.py:218` | Alterações de fronteira transacional e importações. |
| `app/colaboradores/admin.py:21`, `app/colaboradores/services/colaborador.py:152`, `app/colaboradores/services/estrutura.py:19`, `app/colaboradores/services/feriado_do_posto.py:349`, `app/colaboradores/services/vinculo.py:208`, `app/colaboradores/views.py:1518` | Protocolos novos de cadastro, transferência, posto, feriado e vínculo. |
| `app/escala/services/cadastro_tipo.py:158`, `app/escala/services/escala_auto_executor.py:101`, `app/escala/signals.py:138`, `app/escala/views.py:644`, `app/escala/views_plano_folgas.py:120` | Aquisições antecipadas, estabilização de frota e alteração do protocolo do Plano. |
| `app/ferias/services.py:299`, `app/ferias/views.py:537` | Travas novas de férias. |
| `app/folha/management/commands/regerar_txt_dominio.py:67`, `app/folha/views.py:135` | Sincronização nova da entrega e mudanças na aprovação automática. |
| `app/ponto/portas/celula.py:118`, `app/ponto/services/ausencia.py:75`, `app/ponto/services/regularizacao.py:89`, `app/ponto/services/veredito_celula.py:260` | Infraestrutura de trava da c15. Recuperar especialmente a ordem preexistente da ausência. |
| `app/ponto/views.py:1282` | Mudanças administrativas e antecipação da trava. |
| `app/ponto/services/fechamento.py:2071` | Recuperar a versão da main e aplicar exclusivamente os dois vetos locais. |

### Testes adaptados nas voltas [nao verificado]

Recuperar da main os testes cujas adaptações acompanharam a infraestrutura abandonada: [nao verificado]

- `app/ponto/tests/test_materializar_turnos.py:122`
- `app/ponto/tests/test_saida_noturna_c48_sem_banco.py:268`
- `app/ponto/tests/test_e4b_c5_sem_banco.py:1037`
- `app/chamados/tests/test_e4_backfill_porta_c3.py:465`
- `app/chamados/tests/test_e4b_c4v14_memoria.py:88`
- `app/escala/tests/test_atomicidade_plano_folgas.py:18`
- `app/colaboradores/tests/test_lote3_c5_recusa_e_trava.py:71`
- `app/chamados/tests/test_saida_noturna_c45_sem_banco.py:136`
- `app/chamados/tests/test_fio_k6_sem_banco.py:29`
- `app/ponto/tests/test_cadastro_futuro_sem_banco.py:387`
- `app/ponto/tests/test_razao_sobra_c15n_sem_banco.py:82`

Conferir também os dublês do Resolver citados na triagem anterior. A necessidade de revertê-los depende do diff efetivo com a main. `app/ponto/tests/test_resolver_passa_na_frente.py:201`, `app/ponto/tests/test_resolver_f1a.py:64`, `app/ponto/tests/test_resolver_f1a_grade.py:177`

Reconstruir os testes próprios da obra conforme o novo contrato. `app/ponto/tests/test_previsto_zerado_sem_guarda.py:265`

A cópia não contém histórico Git. A lista completa das alterações de testes desde a base e a identidade do commit fornecido permanecem [nao verificado]. [nao verificado]

## 5. Outros vermelhos de x_1

Pelo cabeçalho de x_1, são 59 testes distintos fora da classe nominal `EntregaNaoTravada`. A triagem abaixo fecha esse total. [nao verificado]

| N | Classe e causa | Efeito esperado do corte B |
|---:|---|---|
| 6 | Cura de fase. A exceção de trava é convertida em mensagem `RECUSADO`. `app/ponto/management/commands/censo_fase_12x36.py:428-433` | Remove a causa. |
| 19 | Dublês sem os argumentos `com_empresa` e `para_lavra`. `app/ponto/tests/test_cadastro_futuro_sem_banco.py:387`, `app/ponto/tests/test_razao_sobra_c15n_sem_banco.py:82` | Remove a causa. |
| 1 | Retomada do feriado. A recusa prematura cai no `assertRaises(RuntimeError)` antes da segunda propagação esperada. `app/colaboradores/tests/test_feriado_por_posto.py:512-524`, `app/folha/export.py:645` | Remove a causa. |
| 1 | E2. A alteração do corte passou a travar Colaborador dentro da interposição que deveria anteceder sua trava. `app/chamados/tests/test_e2_pergunta_so_ao_c6.py:205-220`, `app/colaboradores/services/estrutura.py:19-24` | Remove a causa. |
| 6 | Lost-update de ausência. Foi retirada a aquisição preexistente de Empresa, alterando a ordem e os pontos de interposição. `app/ponto/services/ausencia.py:75-91`, `app/ponto/tests/test_lost_update_ausencia_c3.py:62,108`, `app/ponto/tests/test_lost_update_ausencia_c5.py:131,177,370`, `app/ponto/tests/test_lost_update_ausencia_c7.py:207` | Recupera o protocolo anterior. |
| 5 | Mensagens da aprovação em lote alteradas. `app/ponto/views.py:1407`, `app/ponto/tests/test_botao_aprovar_le_o_juiz.py:118,131,148,212,244` | Recupera o contrato textual. |
| 14 | O140, O85, C42, O280, reversão, LIMBO e quatro PDFs. O sinal adquire Colaborador mesmo sem mensal, e o recálculo pode vetar nascimento ou lavratura por ordem das travas. `app/ponto/services/fechamento.py:746,1117-1140,2076-2078` | Remove a aquisição prematura. |
| 2 | Ata de ponta sem par e razão de sobra. Compatíveis com adiamento da lavra por conflito de precedência. `app/ponto/services/cartorio.py:2422-2447`, `app/folha/tests/test_causas.py:746`, `app/ponto/tests/test_razao_sobra_lavra.py:232` | Causa específica [nao verificado]. |
| 2 | Testes próprios de app e validação. Exigem derivado nulo após o commit, quando já existe relavratura agendada. O teste do app passou na asserção anterior ao commit, conforme x_7. `app/ponto/tests/test_previsto_zerado_sem_guarda.py:268-276,291-305`, `app/chamados/services/validacao.py:819-821`, `app/ponto/services/fechamento.py:2348-2353` | Testar invalidação antes do commit e correção do derivado posterior. Callback exato [nao verificado]. |
| 1 | B8. A view refresca a competência e perde a identidade da intenção original. `app/ponto/views.py:1527-1529`, `app/ponto/tests/test_recalculo_apaga_aprovacao.py:343-353` | Recuperar a base com a obra B8 pousada. `app/docs/BACKLOG.md:3346` |
| 2 | Diagrama divergente. `app/core/tests/test_selo_diagrama_do_codigo.py:46,98` | Conferir na base e depois da cura. |

O desaparecimento efetivo dos 59 vermelhos exige execução. [nao verificado]

## 6. Decisão e brief da próxima volta

**REDUZIR ESCOPO pela MENOS-E-MAIS, ENTRADA-DE-OBRA, L-081 e PARADA 3(c).** O dano medido foi de dois mensais da 09/2026, com alteração de carimbos e dinheiro intacto, conforme o dado fornecido e o registro da obra. Frequência atual das corridas [nao verificado]. `app/docs/BACKLOG.md:1533`, `CLAUDE.md:175-179`, `CLAUDE.md:212-238`, `app/docs/LEIS.md:110`

O custo das quinze voltas reforça a necessidade de aplicar o critério de impacto do LAÇO. `app/docs/CORTES.md:717`

**PAREI: ! redução literal do PRONTO e autorização expressa do saldo concorrente | espera Ronald.** O corte precisa autorizar a proteção dos dois invalidadores em estado estável e admitir, como saldo identificado, a corrida de primeira entrega, a corrida de transferência e os escritores administrativos restantes. Registrar esses itens no BACKLOG, por si só, não libera o pouso pelo PRINCÍPIO. `CLAUDE.md:162-170,190-192` [nao verificado]

### BASE

Nova cópia da main vigente, incluindo a cura B8 registrada como pousada. Usar o hash informado `5f5967071` para reproduzir a base histórica quando disponível. Compatibilidade e estado corrente da main [nao verificado]. `app/docs/BACKLOG.md:3346`

### ARQUIVOS

- `app/ponto/services/fechamento.py:2071,2088` — produção.
- `app/ponto/tests/test_previsto_zerado_sem_guarda.py:329` — bateria da obra.
- Registro do novo corte e dos saldos no BACKLOG pelo Code, após o aval. `CLAUDE.md:212-221`

### CENSO FECHADO

`leitores:`

- app/ponto/services/fechamento.py:1984 (guarda da competência)
- app/folha/export.py:669 (K6)
- app/folha/models.py:203 (vigência do TXT)
- app/ponto/services/fechamento.py:1182 (mensal gravado usado na leitura)
- app/folha/export.py:802 (montagem do TXT)
- app/folha/export.py:1221 (prontidão do previsto)
- app/ponto/services/fechamento_lista.py:97 (lista de fechamento)
- app/folha/management/commands/simular_folha.py:87 (simulação)
- app/ponto/services/fechamento.py:2152 (projeções vencidas)
- app/ponto/management/commands/projecoes_vencidas.py:64 (vigia)
- app/ponto/services/ausencia.py:177 (teto da ausência em aberto)
- app/folha/retrato_folha.py:1480 (frescor pelo toque)
- app/chamados/services/foto_e4b.py:301 (fotografia)
- app/ponto/portas/regen_exportada.py:158 (verificação e fotografia da REGEN)
- app/ponto/management/commands/lavrar_dias_pagos.py:68 (hash de frota)

`escritores:`

- app/ponto/services/fechamento.py:1194 (nascimento do mensal)
- app/ponto/services/fechamento.py:1399 (save do recálculo)
- app/ponto/services/fechamento.py:1419 (UPDATE de valores calculados)
- app/ponto/services/fechamento.py:1668 (aprov

[truncado em 20000 de 24355 caracteres]

## 18/12 22:46 · sessao cf3677c01c79 · ESCADA-PELA-COTA-1312-1825 · verificador · origem=Code

RESUMO: bloqueia 1 | fila 8 | proximo: retirar o agora orfao do Agent e concluir o selo | onde: bin/disjuntor.py:2974

**B5 — Fora do N.** A skill ainda estabelece escada exclusivamente pela palavra. Corrigir depois da LIMPEZA-3-ORIGEM e antes do pouso da ESCADA. `.claude/skills/paradas-e-avais/SKILL.md:14`, `app/docs/BACKLOG.md:2967`.

## 1. B10 — Curado na origem

Todo caminho que grava `desde` passa pela seguinte sequência:

1. Adquire a trava. `bin/disjuntor.py:384`.
2. Executa `se(est)` e colhe o relógio. `bin/disjuntor.py:399`, `:2938`, `:2949`.
3. Entrega o instante ao Stop. `bin/disjuntor.py:2954-2956`.
4. Grava `desde` com esse instante. `bin/disjuntor.py:3009`.

O ramo de exceção observa fora da trava, mas retorna `resultado = None`, sem executar a transição. Portanto, nenhum `desde` nasce desse relógio. `bin/disjuntor.py:2962-2967`.

O handoff com mtime estritamente anterior ao novo `desde` perde a autorização, ressalvado o limite B7. A intercalação T0–T4 do novo RED cobra exatamente essa propriedade. `bin/disjuntor.py:3011`, `bin/tests/test_disjuntor.sh:869-897`.

**Igualdade e resolução.** A comparação inclusiva admite `mtime == desde`. O hook usa `st_mtime` e o disparo usa `time.time()`, ambos sujeitos à resolução dos respectivos relógios. Colisão temporal entre disparos distintos, retrocesso do relógio e resolução efetiva em produção [nao verificado]. O dado apresentado não comprova furo real nessa borda. `bin/hook_stop_fila1.py:1269`, `bin/disjuntor.py:2938`, `:3011`.

## 2. B7 — Limite aceito

A docstring diz a verdade. Uma falha de persistência conserva o estado antigo, e o Agent continua passando quando desarmado. A autorização anterior pode sobreviver. `bin/disjuntor.py:407-419`, `:2933`, `:2969-2980`.

Há uma distinção entre os anexos. O x_7 ainda classificava B7 como bloqueio. A decisão posterior que admite expressamente o limite está no D3 do x_8. `x_7_decisao_do_laco.md:11`, `x_8_brief_c5.md:20`.

A decisão restringe a garantia literal de desarme persistido diante de falha de escrita. O aval original não especifica tratamento de indisponibilidade do estado e exige passagem abaixo de 98%. `x_2_aval.txt:2-4`.

A medida fornecida é de zero falhas de gravação e zero travas ocupadas em 19.115 linhas. `x_8_brief_c5.md:20`. Conferência da trilha original [nao verificado].

**Destino:** limite declarado conforme D3, sem reabrir B7.

## 3. D2 — Mordida preservada

A escolha D2(b) está implementada. Pelas asserções do caso:

| Regressão | Motivo da queda |
|---|---|
| B3 dividido em duas posses | `n != 1`. `bin/tests/test_disjuntor.sh:1578`, `:1591` |
| Topo lido fora da posse | `all(L)` falso. `bin/tests/test_disjuntor.sh:1560-1562` |
| Topo lido em outra posse | Contagem adicional. `bin/tests/test_disjuntor.sh:2960-2964` |
| B4 consulta B3 pelo estado recebido | Chave alheia registrada. `bin/tests/test_disjuntor.sh:1531-1533`, `:1591` |
| B4 modifica B3 pelo estado recebido | Chave alheia registrada. `bin/tests/test_disjuntor.sh:1534-1539`, `:1591` |

O caso exige também a liberação efetivamente registrada do B3 e a remoção de `b4_para`. `bin/tests/test_disjuntor.sh:1587-1592`.

**F8 — Limitação da instrumentação. Fila.** O contador mede chamadas a `_com_estado`, classificadas pela presença de `se`. Uma leitura adicional mediante `ler_estado(raiz).get('b3')` escaparia do `MutableMapping`. Também escaparia uma divisão interna da posse física dentro de `_com_estado`. O código atual do B4 não realiza essas operações. `bin/tests/test_disjuntor.sh:1546-1559`, `bin/disjuntor.py:424-435`, `:2947-2958`.

Sobrevivência desses mutantes adicionais por execução [nao verificado]. Os mutantes especificamente exigidos por D2 têm mordida demonstrável por inspeção. Seus RCs relatados em x_4 [nao verificado].

## 4. B11 — Parâmetro órfão no Agent. Bloqueia

O valor de `agora` perdeu sua função nas duas assinaturas. Os testes temporais passaram a controlar `D.time.time` diretamente. `bin/disjuntor.py:2974-2980`, `:3000-3017`, `bin/tests/test_disjuntor.sh:869`, `:950-952`, `:996-998`.

- **`b4_decide`:** o chamador está no próprio arquivo e continua passando um argumento inútil. Sua retirada cabe integralmente nos arquivos autorizados. `bin/disjuntor.py:4455`.
- **`b4_stop`:** a assinatura ainda serve à compatibilidade com o hook, cuja alteração foi expressamente proibida nesta volta. A docstring informa que o relógio da borda é ignorado. `bin/hook_stop_fila1.py:1700`, `bin/disjuntor.py:3002`, `x_8_brief_c5.md:21`.

O bloqueio é pela limpeza obrigatória do órfão introduzido no Agent, expressamente exigida em D4 e no PRINCÍPIO 7b. `x_8_brief_c5.md:21`, `CLAUDE.md:168`.

## 5. Relógio, cota, AVISO e leitores

| Componente | Veredito estático |
|---|---|
| Escada | Palavra prioritária e 98% inclusivo preservados. `bin/disjuntor.py:2917-2927` |
| Frescor | Usa o instante posterior à aquisição da trava para conferir `resets_at`. `bin/disjuntor.py:2827`, `:2938-2939` |
| AVISO | A mesma medida e instante fundamentam decisão e horas restantes. `bin/disjuntor.py:2942-2945`, `:2988-2989` |
| `cota.json` | Escritor único e publicação atômica preservados. `bin/statusline_cota.py:45-54` |
| ESTADO | Continua lendo pelo leitor existente, com relógio próprio. `bin/disjuntor.py:4659`, `bin/gerar_estado.py:279-280` |
| Stop | Continua interpretando `libera`, `lembrete` e `siga` pelas mesmas portas. `bin/hook_stop_fila1.py:1875-1883` |
| Trilha | Conserva o relógio de registro do evento. `bin/disjuntor.py:222-230` |

Nenhuma regressão funcional adicional identificada nesses caminhos. Execução em produção [nao verificado].

## 6. Dependência de tempo e carga

Os instantes decisórios dos casos ajustados são controlados por relógio injetado. A ordenação concorrente usa eventos e `flock` real. `bin/tests/test_disjuntor.sh:803-827`, `:859-897`, `:950-952`, `:996-998`.

Ainda há dependência da carga da máquina pelos prazos de 15 segundos e pelas vinte tentativas de aquisição da trava, com intervalos de 50 ms. Os casos integrados também usam mtime real e espera de 10 ms no `_handoff`. `bin/disjuntor.py:382-389`, `bin/tests/test_disjuntor.sh:121`, `:826-827`, `:865`, `:891`.

**Destino:** permanece F6. Instabilidade efetivamente observada nesta volta [nao verificado].

## 7. Fila consolidada

Os sete saldos da c4 permanecem, acrescidos de F8.

| Achado | Estado que falha | Evidência | Destino |
|---|---|---|---|
| F1 | AST admite leitor indireto | `bin/tests/test_disjuntor.sh:1192-1202` | Fila |
| F2 | 97,9% aparece arredondado como 98% no ESTADO e status line | `bin/disjuntor.py:4896`, `bin/statusline_cota.py:62` | Fila |
| F3 | Leitor aceita booleano que o escritor normal recusa | `bin/disjuntor.py:2827`, `bin/statusline_cota.py:28` | Fila |
| F4 | Queda e retorno sem observação conservam disparo | `bin/disjuntor.py:2947-2957` | Fila |
| F5 | Selo direto pode produzir bytecode | `bin/tests/test_disjuntor.sh:124-127` | Fila |
| F6 | Prazos concorrentes sensíveis à carga | `bin/tests/test_disjuntor.sh:865-891` | Fila |
| F7 | Corrida entre verificar existência da base e executar o checador. Ocorrência [nao verificado] | `bin/tests/test_hook_stop_vivo.sh:47-62` | Fila |
| F8 | Instrumentação admite acessos indiretos ao estado | `bin/tests/test_disjuntor.sh:1546-1559` | Fila |

Classificação conforme `CLAUDE.md:162-174`.

## Veredito

B10 curado. B7 aceito como limite declarado. D2 preserva a mordida exigida. Resta B11 pela limpeza obrigatória do parâmetro órfão do Agent.

Pouso condicionado também a B5, aos pré-requisitos registrados, ao selo integral verde, opus final e APROVA-DIFF. `app/docs/BACKLOG.md:3367`, `CLAUDE.md:172-174`, `:301`.

Resultados do selo c5 [nao verificado]. Inspeção exclusivamente estática.

## 18/12 22:46 · sessao b79c38ea6503 · LIMPEZA-3-ORIGEM-1212-2010 · construtor · origem=Code

RESUMO: verde | proximo: Code conferir suite, RED e mutantes, seguido de opus final com APROVA-DIFF | onde: bin/tests/test_copias_por_obra.sh:149

## Alterações

- `.claude/skills/raias-e-pouso/SKILL.md:76` — **B1:** ressalva literal do brief, abrangendo todo momento de `LEASE_PERDIDA`. Linha 75 preservada integralmente.
- `bin/tests/test_copias_por_obra.sh:4,25,34-36,141-149` — **B2:** títulos de nível 1 proibidos em toda a skill, com rc 3 e indicação da linha. Limite do selo documentado. Acrescentados os três MORDE pedidos.
- `bin/tests/claude_md_linhas.ref:321` — substituído exclusivamente o hash da ressalva antiga. Multiconjunto conferido com zero faltantes e zero excedentes.

## RED

Resultados observados com o juiz de `bin/tests/test_copias_por_obra.sh:14-49`.

| Estado | Resultado |
|---|---|
| x_1 contra a base | rc 0 — defeito |
| x_1 contra o novo juiz | rc 3 — linha 74 |
| Título sublinhado por `=` | rc 3 — linha 75 |
| Frase `LEASE_PERDIDA` apagada | rc 3 |
| Skill corrigida | rc 0 |

A retirada da guarda de títulos fez os MORDE 14 e 15 darem verde indevidamente, derrubando o selo. A retirada da frase `LEASE_PERDIDA` da skill e da expectativa também derrubou o selo pelo MORDE 16 (`bin/tests/test_copias_por_obra.sh:61-75,141-146`).

## Selos executados

**Verde — `bin/tests/test_copias_por_obra.sh:77-149`**

```text
MORDE 1 (secao apagada): vermelho
MORDE 2 (limite trocado): vermelho
MORDE 3 (frase do pouso apagada): vermelho [nao verificado]
MORDE 4 (secao em comentario HTML): vermelho
MORDE 5 (frase contraria acrescentada): vermelho
MORDE 6 (frase da ref apagada): vermelho
MORDE 7 (proibicao de copia suja apagada): vermelho
MORDE 8 (titulo duplicado): vermelho
MORDE 9 (secao em pre): vermelho
MORDE 10 (secao em details): vermelho
MORDE 11 (secao em cerca de crases): vermelho
MORDE 12 (secao em cerca de tis): vermelho
MORDE 13 (comentario HTML aberto no meio de uma linha anterior): vermelho
MORDE 14 (secao sob titulo de regras revogadas): vermelho
MORDE 15 (secao sob titulo sublinhado de regras revogadas): vermelho
MORDE 16 (frase da LEASE_PERDIDA apagada): vermelho
OK test_copias_por_obra (secao vigente inteira, 16 MORDE)
```

**Verde — `bin/tests/test_claude_md_regras_preservadas.sh:223-224`**

194 nomes preservados, 16 skills, 17 blocos literais, 882 linhas congeladas e 8 MORDE vermelhos. Rc 0. Houve um aviso `grep: write error: Broken pipe`, cuja causa ficou [nao verificado].

## Entrega

[r.md completo](/tmp/tmp.NerPOLk1u9/r.md), com censo, hashes, RED e mutantes.

Diff restrito aos três arquivos autorizados. Sem commit. Nenhum bytecode ou `__pycache__` encontrado na conferência final. [nao verificado]

Suite inteira, comparação direta com a main, certificação pelo Code, opus final, APROVA-DIFF e efeito em produção [nao verificado]. [nao verificado]

## 18/12 22:44 · sessao 7b41b9484e6d · - · - · origem=Ronald (tmux)

**Recomendo REDESENHAR**, limitando a cura aos escritores do mensal, aos dois produtores do TXT e à alteração canônica da FK de Empresa. O PRINCÍPIO bloqueia escrita em exportada e PRONTO incompleto, mesmo sem dinheiro alterado. `CLAUDE.md:162-174`, `app/docs/BACKLOG.md:1533`.

- O predicado no UPDATE deixa uma corrida de snapshot durante a espera pela linha do mensal. A trava de linha, seguida de nova consulta K6, resolve esse trecho se POST e command também travarem os mensais antes de montar o TXT. `app/folha/views.py:224,282`, `app/folha/management/commands/regerar_txt_dominio.py:91,125`. Certificação concorrente [nao verificado].
- A FK também precisa participar. O mensal identifica empresa pelo cadastro do colaborador. Transferência concorrente pode mudar a resposta da guarda sem modificar a linha mensal. `app/ponto/models.py:410,490`, `app/colaboradores/views.py:1533`.
- O corte do calendário afeta a seleção da competência do fato. A guarda consulta mês e ano da linha existente. Esse problema de corte pode permanecer em saldo próprio, desde que o escritor nunca modifique a chave protegida. `app/ponto/services/fechamento.py:1992,2014-2040`.
- A ordem precisa considerar sinal que invalida mensal e depois revalida disputa, tomando Colaborador. Portanto existe caminho M→C, enquanto o recálculo guardado toma E→C→M. `app/escala/signals.py:138-182`, `app/chamados/models.py:2508-2519`, `app/ponto/services/fechamento.py:1106-1140`. Uma retentativa integral da transferência após rollback das travas próprias é alternativa técnica a certificar [nao verificado].
- Estimativa para a próxima volta entre 125 e 225 linhas de produção, concentradas nos escritores, tratamento das recusas administrativas, entrega e FK [nao verificado].
- O corte dos dois invalidadores custaria aproximadamente 15–35 linhas. Preservaria o dinheiro e curaria o dano estável. Deixaria a corrida residual e os demais escritores administrativos fora do PRONTO. `app/ponto/services/fechamento.py:1668,1690,1692,1711,1728,1875,2085,2134`.

Escolher esse último corte exigiria autorização expressa de Ronald para redefinir o PRONTO e aceitar a corrida residual capaz de tocar exportada. Uma linha no BACKLOG é insuficiente. `CLAUDE.md:162-174,190-192`.

## 18/12 22:43 · sessao ce650717d139 · - · - · origem=Ronald (tmux)

## Arquivos a retornar à main

O diff x_6 identifica 24 arquivos de produção. Recomendo reconstruir o corte partindo da main, removendo as alterações dessas famílias:

- `app/chamados/services/competencia_trancada.py:305`, `app/chamados/services/fio.py:874`, `app/chamados/views_cobrar.py:218`.
- `app/colaboradores/admin.py:21`, `app/colaboradores/services/colaborador.py:152`, `app/colaboradores/services/estrutura.py:19`, `app/colaboradores/services/feriado_do_posto.py:349`, `app/colaboradores/services/vinculo.py:208`, `app/colaboradores/views.py:1518`.
- `app/escala/services/cadastro_tipo.py:158`, `app/escala/services/escala_auto_executor.py:101`, `app/escala/signals.py:138`, `app/escala/views.py:644`, `app/escala/views_plano_folgas.py:120`.
- `app/ferias/services.py:299`, `app/ferias/views.py:537`.
- `app/folha/management/commands/regerar_txt_dominio.py:67`, `app/folha/views.py:135`.
- `app/ponto/portas/celula.py:118`, `app/ponto/services/ausencia.py:75`, `app/ponto/services/regularizacao.py:89`, `app/ponto/services/veredito_celula.py:260`, `app/ponto/views.py:1282`.
- `app/ponto/services/fechamento.py:2071`, aproveitando somente a lógica de guarda, os savepoints e os vetos pertinentes ao PRONTO. Se o desenho escolhido exigir sincronização dos registradores de TXT ou tratamento das recusas administrativas, reconstruir apenas esses trechos nos arquivos pertinentes.

Os testes adaptados nomeados pelo relato x_3 que deixam de necessitar das mudanças são: [nao verificado]

- `app/ponto/tests/test_materializar_turnos.py:122`.
- `app/ponto/tests/test_saida_noturna_c48_sem_banco.py:268`.
- `app/ponto/tests/test_e4b_c5_sem_banco.py:1037`.
- `app/chamados/tests/test_e4_backfill_porta_c3.py:465`.
- `app/chamados/tests/test_e4b_c4v14_memoria.py:88`.
- `app/escala/tests/test_atomicidade_plano_folgas.py:18`.
- `app/colaboradores/tests/test_lote3_c5_recusa_e_trava.py:71`.

Outros dublês da infraestrutura introduzida nas voltas são `app/chamados/tests/test_saida_noturna_c45_sem_banco.py:136`, `app/chamados/tests/test_fio_k6_sem_banco.py:29`, `app/ponto/tests/test_cadastro_futuro_sem_banco.py:387` e `app/ponto/tests/test_razao_sobra_c15n_sem_banco.py:82`. X_2 também identifica dublês do Resolver em `test_resolver_passa_na_frente.py:201`, `test_resolver_f1a.py:64` e `test_resolver_f1a_grade.py:177`. O diff total dos testes frente à main permanece [nao verificado], pois a cópia não contém histórico Git.

Preservar e adaptar os REDs de `app/ponto/tests/test_previsto_zerado_sem_guarda.py:265` ao protocolo mínimo escolhido.

## Os 59 vermelhos restantes

| Quantidade | Classe e causa |
|---:|---|
| 6 | `AssertionError` no comando de cura de fase. São recusas pela própria `EntregaNaoTravada`, encapsuladas na mensagem de `app/ponto/management/commands/censo_fase_12x36.py:428-433`. |
| 19 | `TypeError` dos dublês que não aceitam `com_empresa` ou `para_lavra`. A assinatura dos dublês é `ids`, em `app/ponto/tests/test_cadastro_futuro_sem_banco.py:387` e `app/ponto/tests/test_razao_sobra_c15n_sem_banco.py:82`. |
| 1 | Retomada de marca de feriado. O teste esperava uma propagação concluída e falha na segunda. A primeira também pode sofrer a nova recusa. `app/colaboradores/tests/test_feriado_por_posto.py:512-524`, `app/colaboradores/services/feriado_do_posto.py:369`. |
| 1 | E2, interposição da atualização de corte antes da trava. A atualização passou a adquirir o Colaborador e viola a própria premissa adversarial. `app/chamados/tests/test_e2_pergunta_so_ao_c6.py:205-220,269`, `app/colaboradores/services/estrutura.py:19-24`. |
| 6 | Lost-update de ausência. A mudança retirou a aquisição preexistente de Empresa, alterando a ordem exigida e impedindo os ganchos concorrentes dos testes. `app/ponto/services/ausencia.py:75-91`, `app/ponto/tests/test_lost_update_ausencia_c3.py:62,108`, `app/ponto/tests/test_lost_update_ausencia_c5.py:131,177,370`, `app/ponto/tests/test_lost_update_ausencia_c7.py:207`. |
| 5 | Contrato textual da aprovação em lote alterado. `app/ponto/views.py:1407`, `app/ponto/tests/test_botao_aprovar_le_o_juiz.py:121,134,151,215,247`. |
| 14 | Ausência de recálculo ou lavratura em setembro, incluindo O140, O85, C42, O280, reversão, LIMBO e quatro testes de PDF. O novo invalidador adquire Colaborador mesmo sem mensal candidato. Isso conserva o dono no `TestCase`, e o recálculo veta o nascimento sem Empresa precedente. A lavratura avulsa de `DiaPago` também passa pelo crivo. `app/escala/signals.py:137-150`, `app/ponto/services/fechamento.py:746,1117-1140,2076-2078`. O280 explicita o veto `ordem_travas` em x_1. |
| 2 | Ata de ponta sem par e razão de sobra. Mecanismo compatível com o adiamento do cartório quando existe Colaborador sem Empresa. `app/folha/tests/test_causas.py:738-747`, `app/ponto/tests/test_razao_sobra_lavra.py:224-232`, `app/ponto/services/cartorio.py:2422-2447`. Causa específica [nao verificado]. |
| 2 | Testes novos do app e validação exigem `derivado_em` nulo após commit. O primeiro passou na asserção dentro do atomic, conforme x_7. Já existe recálculo agendado no commit, inclusive na validação. `app/ponto/tests/test_previsto_zerado_sem_guarda.py:268-276,291-305`, `app/chamados/services/validacao.py:819-821`, `app/ponto/services/fechamento.py:2348-2353`. Na resposta do app, Ausencia dispara julgamento, que pode agendar recálculo pela célula. `app/ponto/signals.py:179-183`, `app/ponto/portas/celula.py:1561-1581`. Callback efetivamente executado [nao verificado]. |
| 1 | B8. A view relê a competência depois da espera e perde a identidade da intenção originalmente carregada. Essa obra tem outra dona. `app/ponto/views.py:1527-1529`, `app/ponto/tests/test_recalculo_apaga_aprovacao.py:343-353`, `app/docs/BACKLOG.md:3346`. |
| 2 | Diagrama divergente. `app/core/tests/test_selo_diagrama_do_codigo.py:46,98`. |

Voltar a infraestrutura anterior elimina estaticamente as causas introduzidas pelas novas assinaturas, precedências e aquisições de Colaborador. A confirmação de quais testes efetivamente voltam ao verde exige execução do recorte na base e depois no desenho mínimo [nao verificado]. [nao verificado]

## 18/12 22:43 · sessao 426675e254bf · - · - · origem=Ronald (tmux)

## Causa

O registro da trava de Colaborador vive na fila de `on_commit` da conexão. O helper exige Empresa antes do primeiro Colaborador registrado na transação inteira, ainda que seja de outro ato. `app/chamados/services/trava_do_colaborador.py:32-80`, `app/ponto/services/fechamento.py:2409-2420`, `app/folha/export.py:624-665`

A criação da fixture de `EscalaColaborador` dispara o sinal que chama `invalidar_previsto`. Na c15, essa função trava o Colaborador mesmo quando não existe mensal para invalidar. O `TestCase` conserva esse registro em sua transação exterior. Isso explica as duas mensagens de `EntregaNaoTravada` apresentadas. `app/escala/signals.py:136-151`, `app/ponto/services/fechamento.py:2072-2086`

| Porta | Colaborador previamente travado em produção |
|---|---|
| `executar_vinculo` | Nenhum chamador identificado. O executor abre seu atomic. Tela, Haiku, lista, chamado e cura de fase chegam por consultas. `app/colaboradores/services/vinculo.py:196-208`, `app/colaboradores/views.py:427-478`, `app/colaboradores/services/troca_pelo_chat.py:64-75`, `app/escala/regua_defesa.py:283-314`, `app/chamados/views.py:482-487`, `app/ponto/management/commands/censo_fase_12x36.py:403-433` |
| `aplicar_marca` | CLI sem atomic exterior. Cada segmento tem sua própria transação. `app/colaboradores/management/commands/marcar_feriado_do_posto.py:41-77,103-124`, `app/colaboradores/services/feriado_do_posto.py:324-378` |
| `previa_da_marca` | Executa somente na SOMBRA, em atomic exterior que engloba todos os segmentos. Pode exigir nova Empresa depois do primeiro dono, independentemente de `TestCase`, caso o universo atravesse empresas. A seleção usa o posto do vínculo, e a transferência altera a empresa do cadastro. `app/colaboradores/services/feriado_do_posto.py:209-225,394-430`, `app/colaboradores/views.py:1531-1545` |
| Plano de folgas | Nenhum anterior identificado. O POST confirmado começa a aquisição em `_travar_correcao`. `app/escala/views_plano_folgas.py:115-125,135-157,183-217` |
| `marcar_trabalha_em_feriado` | Sim, quando chamado pela marca, mas Empresa já antecede Colaborador. O comando administrativo chama diretamente, sem dono anterior. `app/colaboradores/services/feriado_do_posto.py:369-375`, `app/colaboradores/management/commands/sincronizar_feriado_admin.py:69-73`, `app/colaboradores/services/vinculo.py:916-947` |
| Posto | Nenhum anterior identificado. Tela e backfill chegam aos serviços com atomic próprio. `app/colaboradores/views.py:929`, `app/colaboradores/management/commands/backfill_municipio_posto.py:93`, `app/colaboradores/services/estrutura.py:65,87-100,120-129` |
| Transferência | O decorator apenas consulta disputa. A view inicia a aquisição de origem e destino. `salvar_inteiro` recebe dono já travado pela view, com Empresas em precedência. `app/colaboradores/mixins.py:292-313`, `app/chamados/services/disputa_emissao.py:39-47`, `app/colaboradores/views.py:1511-1535`, `app/colaboradores/services/colaborador.py:162` |
| `aplicar_folga_calendario` | Nenhum anterior identificado. O decorator confere permissão, e o atomic começa nas linhas 642–644. `app/colaboradores/mixins.py:329-346`, `app/escala/views.py:609-644` |

As fixtures confirmam o mecanismo em `app/colaboradores/tests/test_escala_aceite.py:26,28,50`, `app/chamados/tests/test_jv1_feriado_vira_vigia.py:39,56`, `app/chamados/tests/test_jv1_volta2_lugar_e_ciclo.py:45,77`, `app/colaboradores/tests/test_feriado_por_posto.py:52,100`, `app/escala/tests/test_bug136_plano_em_lote_relavra.py:29,47`, `app/escala/tests/test_folga_alcanca_o_dia.py:37,53`, `app/escala/tests/test_folga_aplicar.py:12,32`, `app/colaboradores/tests/test_troca_de_posto_avisa_o_vinculo.py:27,49` e `app/ponto/tests/test_materializar_turnos.py:50,91,122`.

Ocorrência efetiva em produção [nao verificado].

## Fidelidade

A opção C foi cumprida parcialmente. Os invalidadores usam Colaborador, e a entrega toma Empresa e os donos dos mensais existentes da chave cadastrada. `app/ponto/services/fechamento.py:2077,2117,2446-2457`, `app/folha/views.py:135-138`, `app/folha/management/commands/regerar_txt_dominio.py:67-69`

Restam:

- `com_empresa=True` em vínculo, flag de feriado, dois segmentos da marca, posto, calendário e Plano. `app/colaboradores/services/vinculo.py:208,947`, `app/colaboradores/services/feriado_do_posto.py:349,369`, `app/colaboradores/services/estrutura.py:65`, `app/escala/views.py:644`, `app/escala/views_plano_folgas.py:120-122`.
- `empresa_ids` na transferência, no save inteiro com intenção de transferir e na reabertura de período com chave cadastrada. `app/colaboradores/views.py:1518-1519`, `app/colaboradores/services/colaborador.py:162`, `app/ponto/services/fechamento.py:1854-1857`.
- `para_lavra=True` na edição de template e no callback de célula. O helper considera qualquer cobrança viva do dono, enquanto o protocolo já existente da célula restringe a aquisição às cobranças relevantes ao intervalo regenerado. `app/escala/services/cadastro_tipo.py:158`, `app/ponto/portas/celula.py:128,270-285,620-631`, `app/ponto/services/fechamento.py:2401-2412,2434-2442`.

O Plano já adquiria Empresa antes de Colaborador na main, conforme o diff x_6. Esse protocolo deve ser recuperado. As novas exigências de Empresa nas demais portas constituem escolhas técnicas da c15. O PRONTO exige proteger o mensal guardado, permitir REGEN nominal e preservar o hash após edição do vínculo. `app/docs/BACKLOG.md:1533`, `app/docs/LEIS.md:161`, `app/docs/CORTES.md:725`

Duas classes aparentemente diferentes em x_1 são efeitos da mesma exceção:

- O teste da falha na segunda propagação captura `RuntimeError`. `EntregaNaoTravada` herda dessa classe, permitindo que a exceção prematura passe despercebida até a asserção `[False, False]`. `app/colaboradores/tests/test_feriado_por_posto.py:504-524`, `app/folha/export.py:645`.
- As seis falhas de cura de fase recebem `RECUSADO` porque o comando captura toda exceção do executor e a imprime. `app/ponto/management/commands/censo_fase_12x36.py:426-433`.

A leitura respeitou o caráter somente leitura. Nenhum teste foi executado. [nao verificado]

## 18/12 22:41 · sessao d78aeabf0ee7 · ESCADA-PELA-COTA-1312-1825 · construtor · origem=Code

RESUMO: verde | proximo: Code conferir RED-CERTO e sessao rodar selo integral | onde: bin/disjuntor.py:2938

# r.md — ESCADA-PELA-COTA-1312-1825 c5

## 1. Diff por função

- `_b4_transicao` — obtém o instante da observação sob a trava e usa a mesma leitura de relógio para a validade da cota, o AVISO e o disparo. `bin/disjuntor.py:2937`
- `b4_stop` — grava em `desde` o instante recebido da observação. Preserva a comparação inclusiva com o mtime do handoff. `bin/disjuntor.py:3009`
- `b4_decide` — utiliza a transição com o relógio da observação. `bin/disjuntor.py:2974`
- `b3_atomico` — **escolha D2(b)**. A leitura do transcript e da cota alongaria a posse do B3 se fosse incorporada à sua transição. O selo exige uma posse para o B3 e comprova, mediante instrumentação dos acessos ao estado, que a posse do B4 consulta e modifica exclusivamente `b4_para`. `bin/disjuntor.py:2050`, `bin/disjuntor.py:2937`, `bin/tests/test_disjuntor.sh:1528`
- B7 — limite declarado na docstring conforme D3. `bin/disjuntor.py:2933`
- D4 — limiar inclusivo de 98%, palavra prioritária e tratamento de ilegibilidade preservados. `bin/disjuntor.py:2913`

## 2. RED na base

**D1 — `escada_instante_disparo`**, `bin/tests/test_disjuntor.sh:837`.

```text
escada_instante_disparo: desde-T0=0 handoff anterior=libera handoff novo=libera
AssertionError
escada_instante_disparo: rc=1
```

A ordenação é feita por `flock` real e eventos. O teste controla o relógio com `patch.object(D.time, 'time', ...)`, avançando de T0 até T4. O instante T0 continua sendo passado pela borda. `bin/tests/test_disjuntor.sh:850`, `bin/tests/test_disjuntor.sh:864`, `bin/tests/test_disjuntor.sh:869`

**D2 — `b3_atomico` original**, executado antes da alteração do selo. `bin/tests/test_disjuntor.sh:1499`

```text
b3_atomico stop: recado=[] travas=1 leituras_dentro=[True, True]
b3_atomico pretool: neg=None travas=2 leituras_dentro=[True, True]
b3_atomico restat: aberturas=6 paradas=['OBRA-C', 'OBRA-F', 'OBRA-G']
b3_atomico falhas: [2]
b3_atomico: rc=2
```

## 3. Cura

```text
escada_instante_disparo: desde-T0=3 handoff anterior=lembrete handoff novo=libera
escada_instante_disparo: rc=0

b3_atomico stop: recado=[] travas=1 leituras_dentro=[True, True]
b3_atomico pretool: neg=None travas_b3=1 leituras_dentro=[True, True] travas_b4=1 chaves_b4=['b4_para'] liberou=True
b3_atomico restat: aberturas=6 paradas=['OBRA-C', 'OBRA-F', 'OBRA-G']
b3_atomico falhas: []
b3_atomico: rc=0
```

Resultados dos casos selecionados, executados com Python `-B` e `PYTHONDONTWRITEBYTECODE=1`.

| Caso | Base | Cura | Testemunha |
|---|---:|---:|---|
| `escada_instante_disparo` | 1 | 0 | `bin/tests/test_disjuntor.sh:837` |
| `b3_atomico` original | 2 | — | `bin/tests/test_disjuntor.sh:1499` |
| `b3_atomico` ajustado | 0 | 0 | `bin/tests/test_disjuntor.sh:1581` |
| `escada_rearme_concorrente` | 0 | 0 | `bin/tests/test_disjuntor.sh:767` |
| `escada_estado_indisponivel` | 0 | 0 | `bin/tests/test_disjuntor.sh:900` |
| `escada_desarme_sem_gravar` | 0 | 0 | `bin/tests/test_disjuntor.sh:930` |
| `escada_rearme_ilegivel` | 0 | 0 | `bin/tests/test_disjuntor.sh:981` |

O verde do `b3_atomico` ajustado na base decorre da escolha D2(b). A mordida contra a divisão do B3 foi conferida pelos mutantes abaixo. `bin/tests/test_disjuntor.sh:2956`

## 4. Mutantes da volta

**`escada-desde-entrada`** — `escada_instante_disparo`, rc=1. Gravou T0 e liberou o handoff anterior. `bin/tests/test_disjuntor.sh:2736`

```diff
- b4p = est['b4_para'] = {'desde': instante}
+ b4p = est['b4_para'] = {'desde': agora}
```

**`escada-desde-antes-da-trava`** — `escada_instante_disparo`, rc=1. Gravou T0 e liberou o handoff anterior. `bin/tests/test_disjuntor.sh:2737`

```diff
+ agora = time.time()
  def observar():
-     agora = time.time()
```

**`escada-handoff-antigo`** — `escada_instante_disparo`, rc=1. Gravou T3 corretamente, porém liberou o handoff de T1. `bin/tests/test_disjuntor.sh:2740`

```diff
- and handoff_mtime >= b4p['desde']:
+ and True:
```

**`B3-topo-em-outra-trava`** — `b3_atomico`, rc=1, casos 1 e 2 vermelhos. Duas posses do B3, ambas com leituras internas. `bin/tests/test_disjuntor.sh:2960`

```diff
@@ _fn(est)
- topo, mt = _topo_consistente()
  _le_transcripts()

@@ decide_b3
  gravou = []
+ topo, mt = _com_estado(lambda est: _topo_consistente(), raiz)
  out = _com_estado(_fn, raiz, gravou, _anuncia)
```

**`B3-topo-fora-da-trava`** — `b3_atomico`, rc=1, casos 1 e 2 vermelhos. `leituras_dentro=[False, True]`. `bin/tests/test_disjuntor.sh:2930`

```diff
+ topo, mt = _topo_consistente()
  def _fn(est):
      ...
-     topo, mt = _topo_consistente()
```

**`escada-le-b3`** — `b3_atomico`, rc=2. A instrumentação registrou `['b3', 'b4_para']`. `bin/tests/test_disjuntor.sh:2741`

```diff
  e, _, _ = observacao
+ est.get('b3')
  return stop is not None if e else 'b4_para' in est
```

**`escada-muda-b3`** — `b3_atomico`, rc=2. A instrumentação registrou `['b3_limiar', 'b4_para']`. `bin/tests/test_disjuntor.sh:2745`

```diff
+ est['b3_limiar'] = 99
  est.pop('b4_para', None)
```

## 5. Mutantes anteriores reconferidos

**`B3-duas-travas`** — `b3_atomico`, rc=1, casos 1 e 2. `bin/tests/test_disjuntor.sh:2956`

```diff
  gravou = []
+ _com_estado(lambda e: None, raiz)
  out = _com_estado(_fn, raiz, gravou, _anuncia)
```

**`B3-sem-mtime`** — `b3_atomico`, rc=5. `bin/tests/test_disjuntor.sh:2898`

```diff
- if mt < float(r.get('disparado_em') or 0):
+ if False:
```

**`B3-mtime-estrito`** — `b3_atomico`, rc=4. `bin/tests/test_disjuntor.sh:2899`

```diff
- if mt < float(r.get('disparado_em') or 0):
+ if mt <= float(r.get('disparado_em') or 0):
```

**`B3-observacao-sem-restat`** — `b3_atomico`, rc=6. `bin/tests/test_disjuntor.sh:2928`

```diff
- if chave(s1) != chave(s2) or d1 != d2:
+ if d1 != d2:
```

**`escada-observa-fora-trava`** — `escada_rearme_concorrente`, rc=1. `bin/tests/test_disjuntor.sh:2757`

```diff
  nonlocal observacao
- observacao = observar()
+ if observacao is None:
+     observacao = observar()

@@
+ observacao = observar()
  try:
      resultado = _com_estado(transita, raiz, gravou=gravou, se=se)
```

**`escada-stop-desarma-medida-velha`** — `escada_rearme_concorrente`, rc=1. `bin/tests/test_disjuntor.sh:2764`

```diff
+ if stop is not None:
+     observacao = observar()
+     if not observacao[0]:
+         _com_estado(lambda est: est.pop('b4_para', None), raiz,
+                     se=lambda est: 'b4_para' in est)
+         return None, None
  try:
      resultado = _com_estado(transita, raiz, gravou=gravou, se=se)
```

**`escada-aviso-apos-estado`** — `escada_estado_indisponivel`, rc=1. Âncora atualizada para a observação com três valores. `bin/tests/test_disjuntor.sh:2772`

```diff
@@ observar()
- if not e:
-     if stop is None:
-         _b4_so_aviso(agora, medida, raiz)
-     elif medida is None:
-         _b4_so_aviso(agora, medida, raiz, porta='Stop')
  return e, medida, agora

@@ transicao normal
  resultado = _com_estado(transita, raiz, gravou=gravou, se=se)
+ e, medida, agora = observacao
+ if not e:
+     if stop is None:
+         _b4_so_aviso(agora, medida, raiz)
+     elif medida is None:
+         _b4_so_aviso(agora, medida, raiz, porta='Stop')
```

**`escada-descarte-gravou`** — `escada_desarme_sem_gravar`, rc=1. `bin/tests/test_disjuntor.sh:2784`

```diff
- if not e and gravou == [False]:
+ if False:
```

**`escada-so-desarma-legivel`** — `escada_rearme_ilegivel`, rc=1. `bin/tests/test_disjuntor.sh:2785`

```diff
- return stop is not None if e else 'b4_para' in est
+ return stop is not None if e else observacao[1] is not None and 'b4_para' in est
```

**`escada-apaga-estado`** — `escada_rearme_ilegivel`, rc=1. `bin/tests/test_disjuntor.sh:2786`

```diff
- est.pop('b4_para', None)
+ est.clear()
```

## 6. Fecho

- **17 mutantes executados.** Todos produziram RC vermelho pelo caso correspondente. Declarações em `bin/tests/test_disjuntor.sh:2736` e `bin/tests/test_disjuntor.sh:2898`.
- Inventário conferido estaticamente. 370 nomes, sendo 63 casos, 60 controles, 242 mutantes e 5 preparos. `bin/tests/test_disjuntor.sh:3098`
- `bash -n` e `git diff --check` passaram. O `find ../bin ../app -type d -name __pycache__` retornou vazio.
- Alterações limitadas a `bin/disjuntor.py:2930` e `bin/tests/test_disjuntor.sh:767`. Sem commit.

**LEI-AKITA** — origem `_b4_transicao`, testemunha `ler_cota_e_reset`, leitores `b4_decide` e `b4_stop`, juízes novos=0. `bin/disjuntor.py:2820`, `bin/disjuntor.py:2930`, `bin/disjuntor.py:2974`, `bin/disjuntor.py:3000`

**Pendente:** execução do restante do selo, certificação pelo Code, opus verificador e APROVA-DIFF. [nao verificado]

perguntas de lei: 0

## 18/12 22:37 · sessao 3cd5a4d6601c · BO-ROTULO-TERCEIRO-VOCABULARIO · construtor · origem=Code

RESUMO: achado | proximo: Code certificar RED-CERTO, mutantes e suite, seguido do opus verificador | onde: app/folha/portas_retencao.py:357

## 1. Construção

| Arquivo | Alteração |
|---|---|
| `app/escala/services/cadastro_realidade.py:1125-1135` | D1. Retira a derivação pelo carimbo e o `except-pass`. Campo `medido_ate` ausente ou `None` conserva ambas as A11. Texto malformado propaga o erro. |
| `app/folha/portas_retencao.py:352-360` | D2. Publica `sem_acesso` a partir dos estados já devolvidos pelo C19 durante a filtragem. |
| `app/folha/fora_da_folha.py:353-365` | D2. A retenção individual lê o campo publicado e conserva o aviso cadastral. Retira os dois imports que violavam a L-129. |
| `app/folha/fora_da_folha.py:269,313` | Descarta o campo de permissão individual nas duas entradas da fotografia. |
| `app/folha/tests/test_dono_cadastral_do_dia.py:261,485,501` | Dois casos novos e atualização da fixture histórica de B2. |

### D1 — Testemunha da medição

O Esmeril inicializa `medido_ate` com `None`, recebe o fim efetivamente medido e publica a identidade do vínculo em `ecs_a11`. O leitor passa a exigir o fim medido para comparar as pendências. `app/ponto/services/esmeril_espelho.py:250-279`, `app/escala/services/cadastro_realidade.py:1125-1135,1217-1222`

A fixture `test_a11_datada_representa_agregada_do_mes_e_vinculo_medidos` conserva agora `medido_ate` no segundo controle, que retira apenas `ecs_a11`. Preserva as três asserções existentes, inclusive a conservação das duas assinaturas diante da ausência de data. `app/folha/tests/test_dono_cadastral_do_dia.py:485-498`

### D2 — Permissão na publicação

`destinos_das_datas` já devolve endereços permitidos, estado da oferta e indicação de destino indisponível. `publicacoes_dos_dias` usa essa resposta para publicar `sem_acesso`, com valor falso para o app, para a lavra e para consultas sem usuário. A consulta de ofertas continua única. `app/chamados/services/tarefa_do_dia.py:1005-1058`, `app/folha/portas_retencao.py:337-360`

A apresentação individual conserva o alcance de B1, incluindo a indicação de indisponibilidade junto ao aviso cadastral. `app/folha/fora_da_folha.py:353-365`

B2 conserva a comparação de vínculo e mês medidos. B3 conserva a caminhada pelas competências abertas. B4 conserva a retirada da A11 obsoleta após a resposta do juiz atual. `app/escala/services/cadastro_realidade.py:663,1217-1222,1340-1341`

## 2. Quem mais lê e acervo

| Consumidor | Resultado por leitura |
|---|---|
| Retenção individual | Consome `sem_acesso` para apresentar o texto correspondente. `app/folha/fora_da_folha.py:353-365` |
| Retenção agregada | Continua agregando os fios e as ações publicados. `app/folha/fora_da_folha.py:257-291` |
| Retrato — dias retidos | O campo transitório é retirado antes de alimentar `tarefas_retencao`. `app/folha/fora_da_folha.py:269-270`, `app/folha/retrato_folha.py:1333,1355` |
| Retrato — turnos de férias | O campo também é retirado dessa entrada da fotografia. `app/folha/fora_da_folha.py:309-313`, `app/folha/retrato_folha.py:1336` |
| Lista do admin | Continua consumindo os avisos cadastrais datados do Retrato. `app/escala/services/cadastro_realidade.py:663-680` |

**A fotografia mantém seu formato.** O teste novo exige explicitamente a ausência de `sem_acesso` nas tarefas gravadas. `app/folha/tests/test_dono_cadastral_do_dia.py:297-300`

Chamadores adicionais encontrados são os testes `app/folha/tests/test_os6_botao_do_dia_c3.py:243`, `app/folha/tests/test_os6_fio_unico_sem_banco.py:583` e `app/escala/tests/test_o143_batida_sem_vinculo.py:505`.

## 3. Conferência dos 13 vermelhos de x_4

Executei os corpos originais dos selos por AST, usando `unittest.TestCase` como base, fora do Django, pelo mecanismo de `app/chamados/tests/e3_pos_suite_sem_banco.py:69-81`.

| Selo | Resultado AST | Local |
|---|---|---|
| `test_a_classificar_publicado_sem_entrar_como_criterio_amplo` | OK | `app/core/tests/test_medida_turno_do_par.py:635` |
| `test_CATRACA_linhas_reais_congeladas_exigem_registro_no_mesmo_commit` | OK | `app/core/tests/test_medida_turno_do_par.py:567` |
| `test_CATRACA_numeros_exatos_e_registro_no_mesmo_commit` | OK | `app/core/tests/test_medida_turno_do_par.py:537` |
| `test_lista_e_detalhe_de_he_respeitam_a_fronteira_da_tarefa` | OK | `app/folha/tests/test_he_retem_so_o_colab.py:58` |
| `test_MORDE` | OK | `app/folha/tests/test_l129_fora_da_folha_so_le_a_tarefa.py:90` |
| `test_MORDE_candidato_amplo_novo_e_publicado_sem_travar_a_catraca` | OK | `app/core/tests/test_medida_turno_do_par.py:787` |
| `test_MORDE_chamada_morta_no_juiz_exige_registro_da_composicao` | OK | `app/core/tests/test_medida_turno_do_par.py:644` |
| `test_MORDE_numero_curado_pede_registro_no_mesmo_commit` | OK | `app/core/tests/test_medida_turno_do_par.py:926` |
| `test_o_leitor_so_le_a_tarefa` | OK | `app/folha/tests/test_l129_fora_da_folha_so_le_a_tarefa.py:79` |
| `test_registro_por_sitio` | OK | `app/ponto/tests/test_contract_no_batida_date.py:466` |
| `test_selo_L129_mantem_a_tarefa_como_origem` | OK | `app/chamados/tests/test_e3_degrau_dono_e_porta.py:375` |
| `test_selo_turno_sem_derivacao_nova` | OK | `app/chamados/tests/test_e3_c8c_sem_banco.py:153` |
| `test_sem_except_pass_novo` | OK | `app/ponto/tests/test_contract_no_except_pass.py:73` |

Também passou `test_o_leitor_le_de_fato_a_porta_da_tarefa`, em `app/folha/tests/test_l129_fora_da_folha_so_le_a_tarefa.py:83`.

Recibo da execução local por AST:

```text
Ran 14 tests in 45.857s
OK
```

Os testes funcionais de B1–B4 e a suíte Django permanecem [nao verificado]. [nao verificado]

## 4. RED dos casos novos

Os motivos abaixo foram conferidos por leitura. A execução contra a BASE cabe ao Code [nao verificado].

| Decisão | Teste | RED esperado na BASE | [nao verificado]
|---|---|---|
| D1 | `test_a11_sem_fim_medido_conserva_agregada_mesmo_com_carimbo` | A derivação pelo carimbo suprime a agregada. Os controles adicionais exigem conservar ambas perante `None` e propagar `ValueError` perante texto inválido. `app/folha/tests/test_dono_cadastral_do_dia.py:501-518` |
| D2 | `test_publicacao_distingue_falta_de_acesso_do_dia_no_app_e_da_lavra` | A publicação da BASE carece do campo `sem_acesso`. O teste cobre DP, editor, app, lavra, ausência de usuário e cardinalidade das consultas de oferta. `app/folha/tests/test_dono_cadastral_do_dia.py:261-300` |

As asserções originais de B1a e B1b foram preservadas. `app/folha/tests/test_dono_cadastral_do_dia.py:216-259`

## 5. Mutantes

Os seis blocos abaixo foram conferidos individualmente com `git apply --check --no-index`, todos com rc 0. A morte pela execução dos respectivos testes permanece [nao verificado]. [nao verificado]

### M-D1

Restaura a derivação pelo carimbo e o tratamento silencioso de erro. Deve derrubar `test_a11_sem_fim_medido_conserva_agregada_mesmo_com_carimbo`. `app/folha/tests/test_dono_cadastral_do_dia.py:501`

```diff
--- a/app/escala/services/cadastro_realidade.py
+++ b/app/escala/services/cadastro_realidade.py
@@ -1122,9 +1122,18 @@
     ids = {int(k) for k in por_colab} | set(cad)
     vinc = _vinculos(sorted(ids), hoje)
     # Só a mesma pendência (EC e mês civil do fim da janela medida) pode
-    # ser representada pela A11 datada. Sem fim medido, conservam-se ambas.
-    medido_ate = d.get('medido_ate')
-    dia_da_lavra = datetime.date.fromisoformat(medido_ate) if medido_ate is not None else None
+    # ser representada pela A11 datada. Lavras antigas só trazem o carimbo.
+    dia_da_lavra = None
+    try:
+        if 'medido_ate' in d:
+            dia_da_lavra = datetime.date.fromisoformat(d['medido_ate'])
+        else:
+            instante = datetime.datetime.fromisoformat(d.get('lavrado_em') or '')
+            if timezone.is_aware(instante):
+                instante = timezone.localtime(instante)
+            dia_da_lavra = instante.date() - datetime.timedelta(days=1)
+    except (TypeError, ValueError, OverflowError):
+        pass
     mes_da_lavra = dia_da_lavra.isoformat()[:7] if dia_da_lavra is not None else None
     ecs_da_lavra = {}
     if dia_da_lavra is not None:
```

### M-D2

Apaga a distinção de permissão da publicação. Deve derrubar o caso novo D2 e B1b. `app/folha/tests/test_dono_cadastral_do_dia.py:261,238`

```diff
--- a/app/folha/portas_retencao.py
+++ b/app/folha/portas_retencao.py
@@ -354,8 +354,7 @@
         registro = publicacao_da_retencao(
             colab, d, portas[data], enderecos=enderecos, vinculo=vinculo, defeito_folga=defeito)
         # O C19 já distinguiu a oferta sem permissão da ação sem destino disponível.
-        registro['sem_acesso'] = (usuario is not None and not para_lavra
-                                  and estado in ('sem_portao', 'sem_acao') and not sem_destino)
+        registro['sem_acesso'] = False
         publicacoes.append(registro)
     return publicacoes
 
```

### M-B1

Restaura a associação entre aviso sem link e falta de acesso, retirando também o aviso individual. RED esperado em B1a e B1b. `app/folha/tests/test_dono_cadastral_do_dia.py:216,238`

```diff
--- a/app/folha/fora_da_folha.py
+++ b/app/folha/fora_da_folha.py
@@ -356,13 +356,11 @@
         _f = _publicacao['fio']
         _links = [link_da_publicacao(_publicacao, destino) for destino in _publicacao['enderecos']]
         _dest = texto_das_portas(_links) if _publicacao['causal'] else DESTRAVA[_f]
-        if _publicacao.get('aviso_cadastral') and _publicacao['sem_acesso']:
+        if _publicacao.get('aviso_cadastral') and not _links:
             _dest = 'Sem acesso à tela da ação'
         _out.append({'data': str(d['data']), 'veredito': d['veredito'], 'motivo': d['motivo'],
                      'fio': _f, 'destrava': _dest, 'chamado': _publicacao['fila'],
                      **_publicacao['acao'], 'portas': _links, 'nao_sei': _publicacao['nao_sei']})
-        if 'aviso_cadastral' in _publicacao:
-            _out[-1]['aviso_cadastral'] = _publicacao['aviso_cadastral']
     # DESLIGADO NAO RETEM (LEI-DESLIGADO-NAO-TRAVA, corte Ronald 13/11 11:22): os dias sem decisao dele saem aqui como
     # INFORMATIVO para o DP (rescisao), nunca em `dias` (trava) -- pela porta `folha/export.py::informativo_rescisao`,
     # que pergunta ao MESMO laco do retentor. Nao desligado = lista vazia.
```

### M-B2

Restaura a supressão pelo vínculo de hoje. RED esperado nos controles de identidade de mês, vínculo e fim medidos. `app/folha/tests/test_dono_cadastral_do_dia.py:466,476,485,521,531`

```diff
--- a/app/escala/services/cadastro_realidade.py
+++ b/app/escala/services/cadastro_realidade.py
@@ -1214,11 +1214,7 @@
                 continue
             if cod == 'A11':
                 da_lavra.add(cid)
-                ec_da_lavra = getattr(ecs_da_lavra.get(cid), 'pk', None)
-                ec_medido = (d['ecs_a11'] or {}).get(str(cid)) if 'ecs_a11' in d else ec_da_lavra
-                if ec_da_lavra is not None and ec_medido == ec_da_lavra and any(
-                        a['codigo'] == 'A11' and a['ec_do_dia'] == ec_da_lavra
-                        and a['data'][:7] == mes_da_lavra for a in cad.get(cid, ())):
+                if any(a['codigo'] == 'A11' and a['ec_do_dia'] == v.get('ec_id') for a in cad.get(cid, ())):
                     continue
                 _e = por_cod.setdefault(cod, {'colabs': set(), 'ocorrencias': 0})
                 _e['colabs'].add(cid)
```

### M-B3

Restaura o universo de duas competências. RED esperado em `test_a11_visita_retrato_da_terceira_competencia_aberta` e no controle inicial de `test_a11_para_na_competencia_entregue_sem_pular_para_a_anterior`. `app/folha/tests/test_dono_cadastral_do_dia.py:552,559`

```diff
--- a/app/escala/services/cadastro_realidade.py
+++ b/app/escala/services/cadastro_realidade.py
@@ -648,20 +648,19 @@
     from colaboradores.models import Empresa
     from escala.alimentacao import vinculos_dos_dias
     from folha.models import RetratoFolha
+    from folha.export import competencia_entregue
     from folha.portas_retencao import avisos_cadastrais_da_linha
-    from ponto.services.esmeril_espelho import janelas_da_lista
+    from ponto.services.he_pendente_lavrado import competencias_a_lavrar
 
     emps = Empresa.objects.filter(ativa=True)
     if empresas is not None:
         emps = emps.filter(pk__in=empresas)
     por_dia = {}
     for emp in emps.order_by('pk'):
-        fotos = RetratoFolha.objects.filter(empresa=emp)
-        mais_antiga = fotos.order_by('ano', 'mes').values_list('ano', 'mes').first()
-        if mais_antiga is None:
-            continue
-        for _, fim in janelas_da_lista(emp, hoje, competencia_minima=mais_antiga):
-            foto = fotos.filter(ano=fim.year, mes=fim.month).first()
+        for mes, ano in competencias_a_lavrar(emp, hoje):
+            if competencia_entregue(emp.pk, mes, ano):
+                continue
+            foto = RetratoFolha.objects.filter(empresa=emp, mes=mes, ano=ano).first()
             if foto is None:
                 continue
             for linha in foto.linhas or ():
```

### M-B4

Retira a remoção da A11 obsoleta. RED esperado em `test_a11_lavrada_e_c9_divergentes_leem_o_juiz_atual`. `app/folha/tests/test_dono_cadastral_do_dia.py:573`

```diff
--- a/app/escala/services/cadastro_realidade.py
+++ b/app/escala/services/cadastro_realidade.py
@@ -1337,8 +1337,6 @@
         for a in assinaturas:
             if a['codigo'] == 'C14' and not cadastro_do_dia(cid, dia)['sem_vinculo_no_dia']:
                 cad[cid].remove(a)
-            elif a['codigo'] == 'A11' and dono is not None and dono != 'CADASTRO':
-                cad[cid].remove(a)
             else:
                 a['dono_do_dia'] = dono
         if not cad[cid]:
```

## 6. Entrega para certificação

A construção está nos quatro arquivos autorizados. A sintaxe dos quatro foi conferida por AST. Os 13 vermelhos de x_4 passaram na conferência local fora do Django, conforme seção 3.

RED funcional, morte dos mutantes funcionais, suíte integral e resultado em produção [nao verificado]. [nao verificado]

**LEI-AKITA:** origem=publicacoes_dos_dias e medido_ate da lavra, testemunha=publicacao do dia e lavra do esmeril, RED=13 vermelhos de x_4 mais os dois casos novos, quem-mais-le=retenção individual, lista do admin e Retrato, juizes novos=0, padrao=juiz unico. `app/folha/portas_retencao.py:322-360`, `app/escala/services/cadastro_realidade.py:1125-1135`, `app/ponto/services/esmeril_espelho.py:250-279`.

## 18/12 22:37 · sessao 87b1e27b240e · UI-GAVETA-ESCRITOR-UNICO · leitura · origem=Code

RESUMO: achado | proximo: rodar a sonda por --sonda e conferir os candidatos | onde: app/holerite/views.py:1664-1668

## Alcance da medida

| Medida | Trilha disponível |
|---|---|
| Lotes publicados | `LoteHolerite.publicado_em` e auditoria de conclusão. `app/holerite/models.py:25-30`, `app/holerite/management/commands/processar_lote_holerite.py:131-155` |
| Pares entre empresas | Disparos de prévia e publicação. A autoria registrada corresponde ao autor do upload. `app/holerite/views.py:1664-1668,1723-1725` |
| Republicações | Sobreposição de colaboradores na mesma competência. O motor pula recibos anteriormente publicados. `app/holerite/motor.py:339-376` |
| Substituições | Carimbo de substituição e auditoria avulsa. Esta última perde a referência ao lote quando apaga o documento anterior. `app/holerite/models.py:154-159`, `app/holerite/views.py:1184-1191` |
| Postos | Histórico com colaborador, posto, motivo, autor e instante da operação. `app/colaboradores/models.py:565-589` |

A abertura da gaveta e a empresa efetivamente exibida no momento do clique não ficam registradas pelas portas examinadas. A causalidade da falha em produção permanece [nao verificado]. `app/holerite/views.py:354-360,1700-1713`, `app/templates/core/_drawer_generico.html:12-39`

## Gravidade dos holerites

**Sim, com ressalva quanto ao formato.** Publicar o lote A enquanto a gaveta apresenta B continua usando o arquivo e a competência de A. O motor identifica o destinatário pelo conteúdo do documento. No formato Domínio, usa nome completo e CNPJ quando presente. No configurável, pode usar CPF e CNPJ. `app/holerite/views.py:1700-1713`, `app/holerite/management/commands/processar_lote_holerite.py:86-94`, `app/holerite/motor.py:163-170,215-259`

O documento é gravado para o colaborador encontrado pelo motor, e a consulta do titular utiliza esse vínculo. Isso reduz a gravidade específica da troca de empresa na gaveta. Correção do conteúdo, competência e intenção da publicação em produção [nao verificado]. `app/holerite/motor.py:490-511`, `app/holerite/views.py:1218-1250`

## Sonda

Janela móvel de 90 dias, pares distintos com intervalo estritamente inferior ao solicitado e dias de operação no calendário local. O wrapper já seleciona o tenant `juliani`. `bin/sonda_leitura.sh:235-240`, `app/config/settings/base.py:94-96`

O script abaixo segue o envelope de leitura de `x_2`. Sua execução em produção permanece [nao verificado].

```python
import io
import logging
import re
import signal
from collections import Counter, defaultdict, deque
from contextlib import redirect_stdout, redirect_stderr
from datetime import timedelta

from django.db import connection, transaction
from django.utils import timezone


AGORA = timezone.now()
INICIO = AGORA - timedelta(days=90)


class LimiteTempo(BaseException):
    pass


class LimiteConsultas(BaseException):
    pass


class SQLProibido(BaseException):
    pass


class PortaIncorreta(Exception):
    pass


class TrilhaInsuficiente(Exception):
    pass


class TrilhaInvalida(Exception):
    pass


class SaidaReservada(io.TextIOBase):
    def write(self, texto):
        return len(texto)


def erro(nome, exc):
    print(f"{nome} ERRO {type(exc).__name__}")


def executar(nome, funcao):
    consultas = 0
    falha_sql = None
    anterior = signal.getsignal(signal.SIGALRM)
    nivel_log = logging.root.manager.disable

    def expirar(signum, frame):
        raise LimiteTempo()

    def limitar(execute, sql, params, many, context):
        nonlocal consultas, falha_sql
        consultas += 1
        try:
            if consultas > 500:
                raise LimiteConsultas()
            if re.search(
                r"\bFOR\s+(?:UPDATE|NO\s+KEY\s+UPDATE|SHARE|KEY\s+SHARE)\b"
                r"|\bPG_(?:TRY_)?ADVISORY_\w+\b",
                str(sql), re.IGNORECASE,
            ):
                raise SQLProibido()

            # app/chamados/management/commands/diff_e3_sombra.py:30-38
            return somente_leitura(execute, sql, params, many, context)
        except BaseException as exc:
            falha_sql = exc
            raise

    try:
        signal.signal(signal.SIGALRM, expirar)
        signal.setitimer(signal.ITIMER_REAL, 20)
        logging.disable(logging.CRITICAL)

        with redirect_stdout(SaidaReservada()), \
             redirect_stderr(SaidaReservada()):
            from chamados.management.commands.diff_e3_sombra import (
                somente_leitura,
            )
            from core.observ import engolidos

            antes = engolidos()["total"]

            # bin/sonda_leitura.sh:235-240
            schema = connection.schema_name
            if not schema or schema == "public" or connection.in_atomic_block:
                raise PortaIncorreta()

            with transaction.atomic():
                with connection.cursor() as cursor:
                    cursor.execute(
                        "SET TRANSACTION ISOLATION LEVEL "
                        "REPEATABLE READ, READ ONLY"
                    )
                    cursor.execute("SET LOCAL statement_timeout = '5s'")
                    cursor.execute("SET LOCAL lock_timeout = '1s'")
                    cursor.execute(
                        "SELECT current_user, "
                        "current_setting('transaction_read_only'), "
                        "current_schema()"
                    )
                    if cursor.fetchone() != ("leitor", "on", schema):
                        raise PortaIncorreta()

                with connection.execute_wrapper(limitar):
                    linhas, pessoas, dias = funcao()

                if falha_sql is not None:
                    raise falha_sql
                if engolidos()["total"] != antes:
                    raise TrilhaInsuficiente()

                transaction.set_rollback(True)

        for rotulo, valores in linhas.items():
            texto = " ".join(f"{k}={v}" for k, v in valores.items())
            print(f"{rotulo} {texto}")
        return pessoas, dias

    except (Exception, LimiteTempo, LimiteConsultas, SQLProibido) as exc:
        erro(nome, exc)
        return None

    finally:
        signal.setitimer(signal.ITIMER_REAL, 0)
        signal.signal(signal.SIGALRM, anterior)
        logging.disable(nivel_log)


def dia(instante):
    return timezone.localdate(instante)


def resumo(pessoas, dias, **contagens):
    return dict(
        contagens,
        colaboradores=len(pessoas),
        dias=len(dias),
    )


def itens_do_lote(lote, estados=None):
    # app/holerite/models.py:23-24
    # app/holerite/motor.py:374-376,391-394
    detalhe = lote["detalhe"]
    itens = detalhe.get("itens") if isinstance(detalhe, dict) else None
    if not isinstance(itens, list):
        return Counter(), False

    pessoas = Counter()
    for item in itens:
        if not isinstance(item, dict):
            raise TrilhaInvalida()
        if estados is not None and item.get("status") not in estados:
            continue
        pessoa = item.get("colaborador_id")
        if pessoa is not None:
            if not isinstance(pessoa, int):
                raise TrilhaInvalida()
            pessoas[pessoa] += 1
    return pessoas, True


def publicados(): [nao verificado]
    from holerite.models import LoteHolerite, Holerite
    from core.models import LogAuditoria

    # app/holerite/models.py:13-30
    datas = dict(
        LoteHolerite.objects.filter(
            publicado_em__range=(INICIO, AGORA) [nao verificado]
        ).values_list("pk", "publicado_em") [nao verificado]
    )

    # app/core/models.py:295-307
    # app/holerite/management/commands/processar_lote_holerite.py:149-155
    auditoria = LogAuditoria.objects.filter(
        modelo="LoteHolerite",
        acao="lote_holerite_publicado",
        criado_em__range=(INICIO, AGORA),
        objeto_id__isnull=False,
    ).order_by("criado_em").values_list("objeto_id", "criado_em")

    for lote, instante in auditoria:
        datas.setdefault(lote, instante)

    # app/holerite/models.py:13-30,53
    lotes = {
        l["pk"]: l
        for l in LoteHolerite.objects.filter(pk__in=datas).values(
            "pk", "empresa_id", "competencia_mes", "competencia_ano",
            "publicado_por_id", "publicado_em", "estado", [nao verificado]
            "total_publicados", "detalhe",
        )
    }

    # app/holerite/models.py:104-114,154-159,173-176
    documentos = list(
        Holerite.objects.filter(lote_id__in=lotes).values_list(
            "pk", "lote_id", "colaborador_id",
            "publicado_em", "substituido_em", [nao verificado]
        )
    )

    existentes = defaultdict(Counter)
    for _, lote, pessoa, _, _ in documentos:
        existentes[lote][pessoa] += 1

    originais = {}
    completos = set()
    for pk, lote in lotes.items():
        esperados, completo = itens_do_lote(lote, {"ok"})
        originais[pk] = esperados | existentes[pk]
        if completo:
            completos.add(pk)

    return datas, lotes, documentos, existentes, originais, completos


def medir_publicados():
    datas, lotes, docs, _, originais, completos = publicados() [nao verificado]
    pessoas = set().union(*(set(c) for c in originais.values()))
    dias = {dia(t) for t in datas.values()}

    return {
        "A_PUBLICADOS": resumo(
            pessoas, dias,
            lotes=len(datas),
            documentos_remanescentes=len(docs),
            lotes_sem_registro=len(datas.keys() - lotes.keys()),
            lotes_sem_placar=len(lotes.keys() - completos),
        )
    }, set(), set()


def pares_temporais(eventos, minutos):
    # Cada evento: (registro, autor, alvo, instante).
    filas = defaultdict(deque)
    pares = set()
    envolvidos = set()
    dias = set()
    limite = timedelta(minutes=minutos)

    for registro, autor, alvo, instante in sorted(
        eventos, key=lambda e: (e[3], e[0])
    ):
        if autor is None or alvo is None:
            continue

        fila = filas[autor]
        while fila and instante - fila[0][2] >= limite:
            fila.popleft()

        for anterior, outro_alvo, outro_instante in fila:
            if anterior != registro and outro_alvo != alvo:
                pares.add(tuple(sorted((anterior, registro))))
                envolvidos.update((anterior, registro))
                dias.update((dia(outro_instante), dia(instante)))

        fila.append((registro, alvo, instante))

    return pares, envolvidos, dias


def medir_pares_lotes():
    from holerite.models import LoteHolerite, Holerite
    from core.models import LogAuditoria
    from django.db.models import Q

    # app/core/models.py:295-307
    # app/holerite/views.py:1664-1668
    jobs = list(
        LogAuditoria.objects.filter(
            modelo="LoteHolerite",
            acao="lote_holerite_job",
            criado_em__range=(INICIO, AGORA),
        ).filter(
            Q(descricao__startswith="Job disparado (previa)")
            | Q(descricao__startswith="Job disparado (publicar)")
        ).values_list("objeto_id", "usuario_id", "criado_em", "descricao")
    )

    # app/holerite/models.py:13-30
    lotes = {
        l["pk"]: l
        for l in LoteHolerite.objects.filter(
            pk__in={j[0] for j in jobs if j[0] is not None}
        ).values("pk", "empresa_id", "detalhe", "publicado_em") [nao verificado]
    }

    eventos = [
        (pk, autor, lotes[pk]["empresa_id"], instante)
        for pk, autor, instante, _ in jobs if pk in lotes
    ]

    pares, envolvidos, dias = pares_temporais(eventos, 10)

    pessoas = set()
    sem_placar = 0
    for pk in envolvidos:
        contagem, completo = itens_do_lote(lotes[pk])
        pessoas.update(contagem)
        sem_placar += int(not completo)

    # app/holerite/models.py:104-107,173-176
    pessoas.update(
        Holerite.objects.filter(lote_id__in=envolvidos)
        .values_list("colaborador_id", flat=True)
        .distinct()
    )

    return {
        "A_PARES_JOBS_EMPRESAS_10MIN": resumo(
            pessoas, dias,
            jobs=len(jobs),
            jobs_previa=sum(
                j[3].startswith("Job disparado (previa)") for j in jobs
            ),
            jobs_publicacao=sum(
                j[3].startswith("Job disparado (publicar)") for j in jobs
            ),
            pares=len(pares),
            lotes_envolvidos=len(envolvidos),
            jobs_sem_lote=sum(pk not in lotes for pk, _, _, _ in jobs),
            jobs_sem_autor=sum(autor is None for _, autor, _, _ in jobs),
            jobs_sem_empresa=sum(alvo is None for _, _, alvo, _ in eventos),
            lotes_envolvidos_sem_placar=sem_placar,
        )
    }, pessoas, dias


def medir_reprocessamentos():
    datas, lotes, _, _, originais, completos = publicados() [nao verificado]

    anteriores = defaultdict(set)
    pares = set()
    pessoas = set()
    dias = set()
    lotes_anteriores = set()

    for pk in sorted(lotes, key=lambda k: (datas[k], k)):
        lote = lotes[pk]
        competencia = (lote["competencia_ano"], lote["competencia_mes"])

        # app/holerite/motor.py:339-376
        repetidos, _ = itens_do_lote(lote, {"ok", "ja_publicado"})

        for pessoa in repetidos:
            for anterior in anteriores[(*competencia, pessoa)]:
                if datas[anterior] < datas[pk]:
                    pares.add((anterior, pk))
                    lotes_anteriores.add(anterior)
                    pessoas.add(pessoa)
                    dias.update((dia(datas[anterior]), dia(datas[pk])))

        for pessoa in originais[pk]:
            anteriores[(*competencia, pessoa)].add(pk)

    return {
        "B_REPROCESSAMENTO_CANDIDATO": resumo(
            pessoas, dias,
            lotes_anteriores=len(lotes_anteriores),
            pares=len(pares),
            lotes_sem_placar=len(lotes.keys() - completos),
            lotes_sem_registro=len(datas.keys() - lotes.keys()),
        )
    }, pessoas, dias


def medir_substituicoes():
    datas, lotes, docs, existentes, originais, completos = publicados() [nao verificado]

    substituidos = set()
    pessoas_substituidas = set()
    dias_substituidos = set()
    documentos_substituidos = 0

    # app/holerite/models.py:154-159
    for _, lote, pessoa, _, substituido_em in docs:
        if substituido_em and datas[lote] < substituido_em <= AGORA:
            substituidos.add(lote)
            pessoas_substituidas.add(pessoa)
            dias_substituidos.update(
                (dia(datas[lote]), dia(substituido_em))
            )
            documentos_substituidos += 1

    # app/holerite/models.py:21-24,173-176
    # app/holerite/motor.py:490-511
    faltantes = set()
    pessoas_faltantes = set()
    dias_faltantes = set()
    documentos_faltantes = 0

    for pk, lote in lotes.items():
        falta = originais[pk] - existentes[pk]
        diferenca = max(
            sum(falta.values()),
            lote["total_publicados"] - sum(existentes[pk].values()),
            0,
        )
        if diferenca:
            faltantes.add(pk)
            pessoas_faltantes.update(falta)
            dias_faltantes.add(dia(datas[pk]))
            documentos_faltantes += diferenca

    from holerite.models import LoteHolerite

    # app/holerite/models.py:45-53
    divergentes = {
        pk for pk, lote in lotes.items()
        if lote["publicado_em"] is not None [nao verificado]
        and lote["estado"] != LoteHolerite.PUBLICADO [nao verificado]
    }
    pessoas_divergentes = set().union(
        *(set(originais[pk]) for pk in divergentes)
    )
    dias_divergentes = {dia(datas[pk]) for pk in divergentes}

    linhas = {
        "B_SUBSTITUIDOS_CARIMBO": resumo(
            pessoas_substituidas, dias_substituidos,
            lotes=len(substituidos),
            documentos=documentos_substituidos,
        ),
        "B_DOCUMENTOS_FALTANTES_CANDIDATO": resumo(
            pessoas_faltantes, dias_faltantes,
            lotes=len(faltantes),
            documentos=documentos_faltantes,
            lotes_sem_placar=len(lotes.keys() - completos),
        ),
        "B_ESTADO_DIVERGENTE_CANDIDATO": resumo(
            pessoas_divergentes, dias_divergentes,
            lotes=len(divergentes),
        ),
        "B_UNIAO_SINAIS": resumo(
            pessoas_substituidas | pessoas_faltantes | pessoas_divergentes,
            dias_substituidos | dias_faltantes | dias_divergentes,
            lotes=len(substituidos | faltantes | divergentes),
        ),
    }

    return (
        linhas,
        pessoas_substituidas | pessoas_faltantes | pessoas_divergentes,
        dias_substituidos | dias_faltantes | dias_divergentes,
    )


def medir_auditoria_avulsa():
    from core.models import LogAuditoria
    from holerite.models import Holerite

    # app/core/models.py:295-307
    # app/holerite/views.py:1184-1191
    # app/holerite/servicos.py:62-71
    trilha = list(
        LogAuditoria.objects.filter(
            modelo="Holerite",
            acao__in=("holerite_substituido_avulso", "holerite_nova_versao"),
            criado_em__range=(INICIO, AGORA),
        ).values_list("objeto_id", "acao", "criado_em")
    )

    # app/holerite/models.py:104-107,173-176
    recuperados = {
        pk: (lote, pessoa)
        for pk, lote, pessoa in Holerite.objects.filter(
            pk__in={r[0] for r in trilha if r[0] is not None}
        ).values_list("pk", "lote_id", "colaborador_id")
    }

    pessoas = {p for _, p in recuperados.values()}
    dias = {dia(t) for _, _, t in trilha}

    return {
        "B_TRILHA_AVULSA_90D": resumo(
            pessoas, dias,
            substituicoes_avulsas=sum(
                acao == "holerite_substituido_avulso"
                for _, acao, _ in trilha
            ),
            eventos_nova_versao=sum(
                acao == "holerite_nova_versao"
                for _, acao, _ in trilha
            ),
            eventos_sem_documento=sum(
                pk not in recuperados for pk, _, _ in trilha
            ),
            documentos_com_lote=len({
                pk for pk, (lote, _) in recuperados.items()
                if lote is not None
            }),
        )
    }, set(), set()


def medir_postos():
    from colaboradores.models import HistoricoVinculo

    # app/colaboradores/models.py:565-589
    campos = (
        "pk", "colaborador_id", "posto_id", "registrado_por_id",
        "motivo", "de", "para", "criado_em",
    )
    historico = list(
        HistoricoVinculo.objects.filter(
            tipo="posto",
            criado_em__range=(INICIO, AGORA),
        ).order_by("criado_em", "pk").values(*campos)
    )

    # app/colaboradores/views.py:693-746,378-379,1523-1528
    motivos = {"vinculo", "desvinculo", "transferencia"}
    gaveta = {"vinculo", "desvinculo"}

    atos = {
        h["pk"]: h for h in historico
        if h["motivo"] in motivos
    }

    def evento(h):
        return (
            h["pk"], h["registrado_por_id"],
            h["posto_id"], h["criado_em"],
        )

    pares, envolvidos, dias_pares = pares_temporais(
        [evento(h) for h in atos.values()], 2
    )

    pares_gaveta, envolvidos_gaveta, dias_gaveta = pares_temporais(
        [evento(h) for h in atos.values() if h["motivo"] in gaveta], 2
    )

    def pessoas_de(registros):
        return {atos[pk]["colaborador_id"] for pk in registros}

    # Uma linha anterior por colaborador para detectar retorno.
    # PostgreSQL: DISTINCT ON no tenant corrente.
    anteriores = list(
        HistoricoVinculo.objects.filter(
            tipo="posto",
            colaborador_id__in=pessoas_de(atos),
            criado_em__lt=INICIO,
        ).order_by(
            "colaborador_id", "-criado_em", "-pk"
        ).distinct("colaborador_id").values(*campos)
    )

    sequencias = defaultdict(list)
    for h in anteriores + historico:
        sequencias[h["colaborador_id"]].append(h)

    desconhecido = object()

    def estado(h):
        if h is None:
            return de

[truncado em 20000 de 25775 caracteres]

## 18/12 22:33 · sessao 63b1576d6818 · PISTA-PESO · leitura · origem=Code

RESUMO: bloqueia 5 | proximo: redesenhar o pouso A | onde: bin/pista_roda.sh:132

**DECIDIDO PELA LEI — PRINCIPIO 7b, MENOS-E-MAIS e LEI-AKITA 1, 7 e 9 — contestável.** Redesenhar o controle do ciclo de vida dos jobs, preservando integralmente os avais. A c4 passou a manter em arquivos informações que o próprio Docker possui, criando novas possibilidades de divergência. `CLAUDE.md:10-34,163-180`; `bin/pista.sh:277-358`; `bin/pista_roda.sh:132-160`.

As referências aos três arquivos novos correspondem ao diff fornecido em x_3. A identidade Git da cópia, a execução dos selos e o comportamento real das pistas estão [nao verificado].

## 1. Julgamento dos cinco bloqueios

| Bloqueio | Classificação | Consequência real |
|---|---|---|
| B1 — término convertido em cancelamento | Regressão introduzida pela recuperação automática. No cancelamento explícito, o predecessor já tinha esse defeito. | Perda do resultado verdadeiro e necessidade de repetir a suíte. `bin/pista.sh:318-344`; `x_7_servidor_hoje.sh:47-54` |
| B2 — lançamento inconclusivo | Regressão. O predecessor recolhia o retorno do `docker run` e seguia para o recibo. | Uma rejeição definitiva pode paralisar a FIFO permanentemente. `x_8_roda_hoje.sh:58-73`; `bin/pista.sh:331-335,437-448` |
| B3 — preparação bloqueada | Defeito preexistente, agravado pela nova exclusão por job. | A preparação já podia prender uma vaga. Agora pode também impedir diretamente o cancelamento e a recuperação. `x_8_roda_hoje.sh:25-52`; `bin/pista_roda.sh:38-95`; `bin/pista.sh:404-425,660-661` |
| B4 — lançamento posterior ao pedido de cancelamento | Defeito preexistente e entrega não cumprida do contrato de cancelamento. | Suíte superada pode nascer depois do pedido, consumir recursos e criar bancos de teste. `x_8_roda_hoje.sh:54-64`; `bin/pista_roda.sh:132-149`; `bin/pista.sh:652-672`; `app/docs/RELATO-ARQUIVO.md:45752` |
| B5 — perda do log | Regressão da coleta. | Pode perder as provas necessárias para certificar uma execução válida. `x_8_roda_hoje.sh:58-64`; `bin/pista_roda.sh:151-160` |

### Pode produzir verde falso? [nao verificado]

- **Rc 130 falso:** a c4 devolve `cancelado`, sem recibo certificável. O cliente tenta recolher o recibo até três vezes e termina como infraestrutura, rc 71. `bin/pista.sh:578-580`; `bin/suite.sh:688-748`.
- **Log incompleto:** se faltar uma prova exigida, o certificador recusa e o cliente pode tentar a outra pista. Se todas as provas estiverem presentes, o certificador pode aceitar mesmo com linhas diagnósticas ausentes. `bin/pista_certifica.sh:48-119`; `bin/suite.sh:792-805,638-656`.
- **Verde falso efetivo decorrente dos cinco achados:** [nao verificado]. O certificador verifica identidade, camadas, seleção da inteira, contagem de testes, rc e OOM. A integridade integral do transporte do log está fora dessas verificações. `bin/pista_certifica.sh:48-111`.

O dano demonstrável predominante é de disponibilidade e perda de evidência. B2 e B3 ainda podem produzir paralisação persistente da pista. O PRINCIPIO manda bloquear regressões mesmo quando o certificador protege o resultado final. `CLAUDE.md:163-167`.

## 2. A menor entrega que cumpre o aval

| Obrigação | Entrega mínima |
|---|---|
| Admissão por peso | Peso persistido, padrão 8, reserva indivisível, capacidade respeitada e fila ordenada. `x_4_backlog.txt:1`; `bin/pista.sh:437-448` |
| Versionamento | Par servidor/executor no repositório, instalado nas duas pistas com identidade conferida. `x_5_avais.txt:1-2` |
| Retenção | Arquivar os terminados antigos, conservar consultas por ID. Manter o limite técnico de 200 da decisão anterior. `x_5_avais.txt:2`; `x_6_decisao_anterior.md:35` |
| Cancelamento | Cumprir o contrato anterior, incluindo limpeza exclusiva dos bancos, rc 130, ID exato e auditoria. `app/docs/RELATO-ARQUIVO.md:45752` |
| Instalação e volta | Drenagem comprovada, troca segura e restauração dos recibos. A automação integral dessa operação administrativa é uma escolha técnica. `x_6_decisao_anterior.md:34`; `bin/pista.sh:784-838` |

A recuperação de reservas abandonadas é necessária para o progresso da admissão. O lançamento de recuperadores destacados por consultas de `ping`, `estado` e `espera` é mecanismo novo que pode sair. `bin/pista.sh:404-434`; `CLAUDE.md:175-180`.

O PRONTO integral da obra ainda inclui a atualização do cliente, NOC e vercodex, além das quatro medidas por pista nas duas horas anteriores e posteriores. `x_4_backlog.txt:1`.

## 3. Desenho com menos estados

**Usar o Docker como autoridade sobre existência, execução e término do container da suíte.** Os arquivos continuam necessários para a fila anterior ao nascimento do container, a reserva de capacidade e os recibos históricos. `CLAUDE.md:10-29`; `bin/pista.sh:141-160,277-316,437-448`.

Proponho separar `docker create` de `docker start`. O construtor deve comprovar as garantias dessa separação no daemon real [nao verificado].

1. Aceitar o pedido e persistir identidade, ordem e peso.
2. Reservar o peso atomicamente antes da preparação.
3. Criar um container identificado pelo ID exclusivo do Docker, nome `pista_<id>` e rótulo do job.
4. Autorizar o início sob a mesma exclusão que publica o cancelamento.
5. Recolher o término pelo estado do container, incluindo ExitCode e OOM.
6. Recolher o log completo com retorno conferido. Persistir o recibo antes de remover o container.
7. Concluir a limpeza e publicar `rc` como último ato terminal.

Esse desenho substitui as transições atuais distribuídas entre lançamento, coleta, publicação e limpeza. `bin/pista_roda.sh:113-173`; `bin/pista.sh:277-395`.

### Marcas que podem desaparecer

| Marca da c4 | Substituição proposta |
|---|---|
| `lancamento`, `lancado` | Container criado, identificado e consultável. |
| `coleta` | Estado terminal comprovado pelo Docker. |
| `resultado` | Recibo persistido antes da remoção da fonte. |
| `limpeza` | Publicação do `rc` somente após concluir a limpeza. |
| `preparo` | Caminho exclusivo do worktree e limpeza pelo Git. |
| `dados_suite` | Metadados imutáveis do container necessários ao recibo. |

Fontes das marcas substituídas: `bin/pista.sh:245-344,369-383,437-448`; `bin/pista_roda.sh:91-95,135-159`.

Conservar `peso`, `ordem`, `dono`, `inicio`, `resumo`, `log`, `fim`, `rc` e uma marca de cancelamento pendente. A marca `cancelando` ainda tem função própria: impedir novo início após a aceitação de um cancelamento cuja limpeza falhou. `bin/pista_roda.sh:33-36`; `bin/pista.sh:652-675`.

### O efeito sobre os bloqueios

- **B1:** desaparece a dependência da marca `coleta`. Um container terminado permite recolher o resultado. `bin/pista.sh:318-327`.
- **B2:** desaparece a dependência de um futuro `lancado`. Uma criação definitivamente recusada pode terminar como infraestrutura. Uma resposta inconclusiva continua exigindo confirmação segura. `bin/pista.sh:331-335`.
- **B3:** exige solução adicional de prazo e encerramento dos subprocessos de preparação. `bin/pista_roda.sh:38-95`.
- **B4:** fecha mediante exclusão entre a publicação do cancelamento aceito e a autorização efetiva de início. `bin/pista_roda.sh:132-149`; `bin/pista.sh:652-672`.
- **B5:** fecha pela coleta conferida, retomável enquanto o container existir. `bin/pista_roda.sh:151-160`.

O comportamento de uma criação atrasada, de um `start` inconclusivo e da remoção concorrente pelo daemon instalado permanece [nao verificado]. Um container apenas criado deve permanecer incapaz de executar sem nova autorização. Essa propriedade é o RED central do redesenho.

## 4. Brief do construtor

### Decisões numeradas

1. **Admissão:** conservar a reserva atômica da c4, FIFO, padrão 8, ID exclusivo e recusa de peso impossível. Manter as operações demoradas fora de `.admissao`. `bin/pista.sh:437-448,486-539`.

2. **Ciclo de vida:** implementar o desenho `create`/`start`, usando a identidade imutável do container. A ausência inconclusiva de container ou uma operação de início ainda possível conserva a reserva. `bin/pista.sh:331-344`; `CLAUDE.md:10-17`.

3. **Recibo:** recolher o rc real e o log antes de destruir sua fonte. Uma suíte efetivamente terminada conserva seu resultado. Falhas de infraestrutura usam rc 71. O rc 130 representa cancelamento concluído. `bin/suite.sh:741-748,799-805`; `app/docs/RELATO-ARQUIVO.md:45752`.

4. **Cancelamento:** publicar a aceitação somente sob a exclusão que autoriza o início. Se a operação estiver inconclusiva, informar falha e conservar a reserva. Consultar término antes de cancelar, limpar exclusivamente os bancos do ID e retomar limpezas pendentes. `bin/pista.sh:350-357,632-675`.

5. **Preparação:** conservar a serialização da preparação da imagem e do Git. Estabelecer prazo para cada operação, inclusive seus descendentes. Capturar camadas e identidade da imagem de maneira consistente e executar pelo ID capturado. `bin/pista_roda.sh:53-95,137-147`.

6. **Recuperação:** aproveitar o executor da cabeça da fila e a espera pelo próprio job para reconciliar abandonados comprovados. Retirar o disparo indiscriminado de processos destacados a cada consulta. `bin/pista.sh:398-434`; `CLAUDE.md:175-180`.

7. **Histórico:** manter `runs`, `runs_antigos`, os 200 terminados visíveis e as consultas concorrentes por ID exato. A retenção deve tornar suficiente a varredura dos jobs ativos e do histórico recente, sem processo por entrada. `bin/pista.sh:457-483,541-610`.

8. **Instalação e volta:** substituir a descoberta heurística de produtores via `/proc` por procedimento administrativo com barreira efetivamente comprovada. Uma pista por vez, hashes conferidos, drenagem, backup e restauração sem sobrescrita. Preservar as consultas durante a manutenção prevista. A disponibilidade desse mecanismo administrativo nas pistas está [nao verificado]. `bin/pista.sh:696-838`; `bin/suite.sh:637-656`.

9. **Certificação:** preservar o cliente e o certificador atuais neste pouso. A certificação em parallel 8 continua obrigatória pelo aval, independentemente dos campos que o certificador utiliza como provas. `x_4_backlog.txt:1`; `bin/pista_certifica.sh:7-13`; `bin/suite.sh:815-819`.

### RED e mutantes

| Caso RED | Mutante que deve morrer |
|---|---|
| Em 10 núcleos, 8+2 entra e 8+8 espera. Pedidos simultâneos preservam reserva e unicidade. | Conferir capacidade fora da exclusão. `bin/pista.sh:437-448,503-539` |
| Cabeça de peso 8 impede ultrapassagem pelo pedido de peso 2, inclusive na virada do ano. | Admitir qualquer pedido que couber. `bin/pista.sh:141-160,437-448` |
| Morte após término real verde ou vermelho, antes de recolher o recibo. | Recuperar pela ausência de marca de coleta. `bin/pista.sh:318-327` |
| Criação recusada definitivamente, morte antes da criação e criação atrasada. | Bloquear para sempre aguardando nascimento ou liberar peso com início ainda possível. `bin/pista.sh:331-335` |
| Morte durante `worktree add` e transferência de imagem. | Conservar descritores em subprocesso sem prazo. `bin/pista_roda.sh:38-95` |
| Cancelamento aceito imediatamente antes do início, limpeza falha e repetição. | Autorizar início fora da exclusão do cancelamento. `bin/pista_roda.sh:132-149` |
| Cancelar job já terminado. Cancelar em voo preservando bancos de IDs vizinhos. | Gravar cancelamento antes de consultar término ou usar prefixo no SQL. `bin/pista.sh:350-357,670-672` |
| Falha de coleta do log de uma suíte verde, seguida de nova coleta íntegra e certificação. | Ignorar falha da coleta e remover a fonte. `bin/pista_roda.sh:151-160` |
| Arquivamento concorrente com `espera` e `log`, incluindo ID legado. | Consultar somente `runs`. `bin/pista.sh:91-98,561-610` |
| Fechamento, produtor legado suspenso, falha na troca e volta com colisão. | Trocar executor antes da drenagem ou sobrescrever histórico. `bin/pista.sh:784-838` |

Os casos de Docker devem distinguir duas provas: intercalamento determinístico nos dublês e comportamento efetivo do daemon nos pontos de criação, início e término. `CLAUDE.md:165-167`; `bin/tests/test_pista_admissao.sh:597-668`.

### Arquivos e supressões propostas

- `bin/pista.sh` — simplificar admissão, recibo, cancelamento e retenção.
- `bin/pista_roda.sh` — substituir o ciclo atual de lançamento e coleta.
- `bin/tests/test_pista_admissao.sh` — adaptar os casos às propriedades do novo desenho.
- `app/docs/PISTA.md` — registrar o procedimento administrativo e os limites do instrumento. `app/docs/PISTA.md:174-179`.

Retirar as marcas substituídas da seção 3, o mecanismo `--recupera` destacado e a automação de drenagem baseada em `/proc`. `bin/pista.sh:404-434,696-838,843-855`.

### Fila como limite declarado

| Limite | Tratamento |
|---|---|
| Daemon sem resposta e estado inconclusivo | Intervenção operacional com reserva conservada. Liberação somente após prova. `bin/pista.sh:331-335` |
| Limpeza recusada por permissões do host | Informar o passo e conservar a possibilidade de retomada. Permissões reais [nao verificado]. `bin/pista.sh:245-275` |
| Redução de capacidade durante execução | Suspender novas admissões quando a soma não couber. Variação real de capacidade [nao verificado]. `bin/pista.sh:177-184,437-448` |
| Estimativa ponderada, painéis e tratamento explícito de cancelamento pelo cliente | Pouso B e entrega dos painéis. `bin/suite.sh:496-547`; `x_4_backlog.txt:1` |

Qualquer limite que permita excesso de peso, lançamento após cancelamento aceito ou recibo verde sem provas permanece bloqueador pelo PRINCIPIO. `CLAUDE.md:163-167`. [nao verificado]

O rito é RED evidenciado, censo, mutantes, inteira de pouso, verificação e opus final com APROVA-DIFF. Os mutantes entram na cadeia que abre o opus final, conforme o corte vigente. `CLAUDE.md:171-174,306-307`; `app/docs/CORTES.md:720`.

## 5. Perguntas de lei

**0.**

- O PRINCIPIO define quais achados bloqueiam. `CLAUDE.md:163-169`.
- MENOS-E-MAIS determina a simplificação técnica. `CLAUDE.md:175-180`.
- A LEI-AKITA define origem, autoridade, escritor único e escopo literal. `CLAUDE.md:10-34`.
- A PARADA 5 atribui a decisão de implementação ao Code. `.claude/skills/paradas-e-avais/SKILL.md:40-46`.
- O contrato existente determina o comportamento do cancelamento. `app/docs/RELATO-ARQUIVO.md:45752`.

O gatilho literal do LAÇO por repetição do arquivo não ocorreu entre os dois laudos fornecidos. A repetição de falhas na inteira está [nao verificado]. `CLAUDE.md:212-219`.

Impacto em colaboradores e minutos por competência, frequência dos cinco defeitos nas pistas e medidas de disponibilidade e produtividade: [nao verificado]. A medida operacional continua devida pelo aval. `app/docs/CORTES.md:717`; `x_4_backlog.txt:1`.

**Próximo passo:** entregar ao construtor o brief do redesenho, começando pela prova de criação separada do início e pela recuperação do resultado de um container já terminado. São as duas propriedades que eliminam a origem dos estados artificiais da c4. `bin/pista.sh:318-344`; `bin/pista_roda.sh:132-160`.

Nenhum arquivo foi criado, editado ou apagado.

_4605 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
