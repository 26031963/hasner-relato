# CODEX-ESTADO

> Ultima resposta processada: **18/12/2026 20:16** · publicado em **18/12/2026 20:16** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 18/12 20:16 · sessao f9ff67052374 · PISTA-PESO · verificador · origem=Code

RESUMO: vermelho | proximo: corrigir a drenagem dos pedidos e esperas antigos | onde: x_3_brief.md:23

**A. Conferência**

- Os 2632 e 3461 bytes conferem com os textos de x_4 e x_5. A igualdade entre as duas instalações, o `diff` e a origem dos quatro arquivos ficam [nao verificado].
- O estado percorre todo `runs`, com duas chamadas externas por entrada terminada ou rodando e uma por entrada na fila. A retenção está autorizada. `x_4_servidor.sh:34-40`.
- Há uma imprecisão restante. A roda pode interromper a varredura no primeiro antecessor vivo e depois esperar exclusivamente pelas travas. `x_5_roda.sh:13-35`, `x_3_brief.md:24`.
- Os cinco sítios de simulação e a classificação dos quatro selos conferem. A segunda volta pelo Codex é permitida pelo wrapper atual. `bin/tests/test_suite_rota_pista.sh:59,477`, `bin/tests/test_acorda.sh:386`, `bin/tests/test_suite_pista_c16.sh:89,365`, `bin/tests/test_suite_pouso_na_pista.sh:133`, `bin/codex_pergunta.sh:345-359`.
- A PETREA consta pousada em `da8da484c`. A indicação de `4ea9994d6` como commit do pouso diverge do registro, sem alterar a decisão sobre a segunda volta. `app/docs/RELATO.md:5111`, `x_2_texto_da_sessao.md:17`.

**B. Escopo**

A admissão por peso, FIFO estrita, retenção, versionamento e entrega separada dos painéis cabem nos dois avais. O contrato do cancela também está contemplado. `x_7_os_dois_avais.txt:1-2`, `app/docs/RELATO-ARQUIVO.md:45752`.

**Bloqueante técnico:** um `pede` antigo pode estar antes do `mkdir` durante a drenagem e lançar o executor novo depois da troca, sem peso gravado. Uma `espera` antiga também pode ficar bloqueada indefinidamente se a retenção mover sua pasta durante o `sleep`. A decisão 4 precisa contemplar ambas as chamadas antigas. `x_4_servidor.sh:11-33`, `x_3_brief.md:23-24`.

**C. Lei**

A cura dessa corrida é exigida pela LEI-AKITA 6. A decisão técnica cabe à sessão. O rito pétreo permanece obrigatório. `CLAUDE.md:24-25,293-307`, `.claude/skills/paradas-e-avais/SKILL.md:40-45`.

**D. Pronto**

Verificável pelos REDs, mutantes, prova de admissão concorrente, troca drenada, reversão, versão instalada e pelas quatro medidas por pista, 2 h antes e 2 h depois, registradas no RELATO. `x_3_brief.md:30,34-57`, `x_8_contrato_e_corte.txt:4`.

Os 5566 registros, 1,7 GB, dez núcleos, carga, memória, ociosidade, tempos de estado e falha do NOC ficam [nao verificado]. Nenhum altera a autorização da retenção, pois a varredura integral está comprovada. `x_4_servidor.sh:34-40`.

Os 24 REDs anexos e as medições completas ficam [nao verificado].

perguntas de lei: 0

## 18/12 20:15 · sessao 8f630cefe867 · PISTA-PESO · verificador · origem=Code

RESUMO: vermelho | proximo: fechar a janela da troca drenada | onde: x_3_brief.md:23

**A. Conferência**

- Confere o diagnóstico estrutural. Há duas vagas fixas, teto individual de 8, varredura integral de `runs` e custo de dois processos por entrada terminada ou em voo, um por entrada na fila. As correções de x_2 procedem. `x_4_servidor.sh:34-40`, `x_5_roda.sh:11-35`, `bin/suite.sh:201-204,514-547`.
- As cinco simulações do ping antigo e o mutante conferem. `bin/tests/test_suite_pista_c16.sh:89,365`, `bin/tests/test_suite_pouso_na_pista.sh:133`, `bin/tests/test_suite_rota_pista.sh:59,477`, `bin/tests/test_acorda.sh:386`.
- Núcleos efetivos, carga, memória, fila de CPU, tempos, falso zero do NOC, 5.566 entradas, 1,7 GB, tamanhos e identidade dos scripts [nao verificado]. Isso não invalida o diagnóstico estrutural.

**B. Escopo**

Os três itens do aval e a retenção permanecem contemplados. FIFO estrita é decisão técnica compatível com o aval. `x_7_os_dois_avais.txt:1-2`, `.claude/skills/paradas-e-avais/SKILL.md:40-46`.

Restam duas falhas no desenho:

1. Um `pede` antigo iniciado antes do rename pode criar sua pasta depois da conferência de drenagem. Na reversão, o servidor anterior também ignora `fechada`. A troca precisa cobrir pedidos antigos ainda em andamento. `x_3_brief.md:23`, `x_4_servidor.sh:11-27`.
2. A reserva do ID precisa consultar também `runs_antigos`. O formato sem ano permite colisão com recibo arquivado. `x_3_brief.md:24,29`, `x_4_servidor.sh:24-25`.

**C. Lei**

- A afirmação de que o wrapper recusaria os dois selos fechados está superada. O código atual permite sua construção pelo Codex, mediante rito pétreo. x_2 item 16 resolve a espera. `bin/codex_pergunta.sh:338-358,416`, `CLAUDE.md:293-305`.
- O contrato do cancela confere. O contrato e o corte novos foram fornecidos em x_8, cuja presença na árvore viva permanece [nao verificado]. `app/docs/RELATO-ARQUIVO.md:45752`, `app/docs/PISTA.md:174-180`.

**D. Pronto**

Verificável pelo selo de admissão, REDs e mutantes, bateria completa com os selos fechados ajustados, teste de timeout independente dos painéis, comparação dos hashes instalados e quatro medidas por pista nas duas janelas de 2 h. Resultados e os 24 casos do anexo mencionado [nao verificado]. `x_1_aval.txt:1`, `x_3_brief.md:56-58`, `CLAUDE.md:22-23,172-174,301-305`. [nao verificado]

perguntas de lei: 0

## 18/12 20:12 · sessao 70ce1d9b7f19 · LIMPEZA-3-ORIGEM-1212-2010 · verificador · origem=Code

RESUMO: vermelho | proximo: reconferir os vetos e completar o recibo do ato | onde: app/docs/RELATO.md:10440

**A. Números**

- Das 494 cópias, 56 saíram e 438 ficaram. As 437 do aval correspondem a 360 por commit fora de branch e 77 sujas. Uma adicional ficou abaixo do piso. (RELATO.md:10341) [nao verificado]
- Conferem 371 + 9 = 380 apagadas, 57 restantes, 405 refs e liberações de 35,83 e 0,72 GiB. (RELATO.md:10408,10440; x_3_ato.txt:329,377,379)
- O BACKLOG ainda registra espera pelo `!` e construção pelo opus, informações superadas. (x_2_registros.md:19; PROMPTS.md:4024; CLAUDE.md:297)

**B. Execução**

- **Refs:** criadas e relidas antes da remoção, incluindo pontas do reflog. (ato5/ato.py:84–102,221–230)
- **Patches:** gravados, conferidos por hash e comparados novamente. Os quatro caches são excluídos, assim como uma classe adicional de `__pycache__`. A checagem final compara o status, deixando uma janela para alteração de conteúdo. (ato5/ato.py:103–118,125–156,231–242)
- **Vetos:** 53 cópias ficaram por obra com processo vivo e quatro por pasta de outro dono. O segundo motivo excede o literal. A função `voo` também aceita qualquer processo que mencione a obra. (RELATO.md:10439–10440; ato5/ato.py:71–82,157–159)
- **Recibo:** faltam os totais de apagadas por motivo e a consolidação dos dois atos numa linha. (RELATO.md:10408,10440)

Correspondência integral do lote, integridade de cada ref e patch, função dos processos vetados e causa das dez mudanças intermediárias: [nao verificado]. Isso impede certificar integralmente o ato.

**C. Lei viva**

Nenhuma oposição ao ato autorizado foi encontrada. O `!` satisfaz a exigência de autorização e a L-004 exige cumprimento literal das condições. (LEIS.md:62,67; CLAUDE.md:189–192,204–211; CORTES.md:768)

**D. Brief**

- A referência a dois itens de x_1 está errada. A regra permanente vem do aval da origem, registrado em PROMPTS.md:3863. As proteções futuras constam também em RELATO.md:4842.
- Codex construtor e opus final com APROVA-DIFF conferem com a pétrea vigente. (CLAUDE.md:297–305)
- O literal completo do aval original de 12/12 está [nao verificado]. Isso impede certificar integralmente as palavras propostas no brief.

**E. Pronto**

- Resolver os vetos remanescentes e medir novamente o inventário: até duas cópias por obra viva e zero por obra pousada. (BACKLOG.md:2970; RELATO.md:10440)
- Pousar a regra e os selos verdes após a PUBLICADOR-NUMA-PASSADA, com APROVA-DIFF e primeiro efeito real registrado. (PROMPTS.md:3883; CLAUDE.md:301; .claude/skills/raias-e-pouso/SKILL.md:68–72)

perguntas de lei: 0

## 18/12 20:08 · sessao 4914f46965d2 · PISTA-PESO · leitura · origem=Code

RESUMO: bloqueia 5 | proximo: reduzir | onde: x_3_brief.md:20-31

## 1. Decisão pela lei viva

**DECIDIDO PELA LEI — PRINCIPIO e MENOS-E-MAIS: reduzir o escopo técnico da transição.** (CLAUDE.md:158-180)

Os cinco pares de laudos mostram convergência. As divergências anteriores foram sendo incorporadas ao brief. Os dois últimos furos atingem a concorrência entre executores e o cancelamento. Ambos admitem correção localizada. (x_3_brief.md:20-31, x_5_roda.sh:11-37,54-63)

O item (c) da LEI-PELO-CODEX exige contagens comprovadas para caracterizar automaticamente o laço. Os laudos fornecidos não apresentam essas contagens. O disparo automático fica [nao verificado]. (CLAUDE.md:213-221)

O problema operacional relatado é de 16 trabalhadores disputando 10 núcleos, com `estado` levando 32 segundos na pista3. A medição está no aval. Sua confirmação independente permanece [nao verificado]. O impacto em colaboradores e minutos por competência também permanece [nao verificado]. (x_1_aval.txt:1, app/docs/CORTES.md:717)

### O que sai

- A convivência entre executores antigos e novos. Retirar a decisão 4 e o correspondente caso de compatibilidade com jobs antigos em voo. Exigir drenagem completa para a instalação e a reversão. (x_3_brief.md:23,47)

Essa redução elimina uma família inteira de corridas entre dois mecanismos de admissão e dispensa presumir peso 8 para executores antigos que poderiam ter recebido qualquer peso de 1 a 8. (x_4_servidor.sh:15-27, x_5_roda.sh:25-37)

### O que fica

| Aval | Entrega preservada |
|---|---|
| PISTA-PESO-1812-1905, item 1 | Admissão por peso nas duas pistas e certificação em parallel 8. (x_7_os_dois_avais.txt:1) |
| Item 2 | NOC e vercodex em paralelo, timeout individual e indicação de ausência de resposta. (x_7_os_dois_avais.txt:1) |
| Item 3 | Servidor e executor versionados, instalados a partir do repositório. (x_7_os_dois_avais.txt:1) |
| Medição | Quatro medidas por pista, durante 2 h antes e 2 h depois. (x_7_os_dois_avais.txt:1) |
| PISTA-PESO-SCRIPTS-1812-1920 | Retenção, pois a condição de varredura integral está demonstrada. (x_7_os_dois_avais.txt:2, x_4_servidor.sh:34-40) |

FIFO, reserva atômica, identidade única dos jobs, adequação da rota e contrato do cancela permanecem necessários ao funcionamento coerente do instrumento. (x_3_brief.md:20-31, app/docs/RELATO-ARQUIVO.md:45752)

A redução respeita a origem, o escritor único e o escopo literal dos avais. A obra continua sujeita ao rito completo de concorrência e ao rito pétreo dos dois selos fechados. (CLAUDE.md:11-31,171-174,293-307, app/docs/LEIS.md:59-65,557)

## 2. Os dois furos do último par

### 2.1. Executor antigo na fila — procede

Em 10 núcleos, um executor novo reserva peso 8. Um executor antigo que permaneceu na fila pode adquirir `.trava.2` e iniciar outro peso 8, totalizando 16. A instalação dos arquivos novos não altera o executor antigo que já está rodando. (x_5_roda.sh:11-37)

**Texto para o brief:**

> Antes de instalar ou reverter, fechar a entrada de pedidos e drenar todos os executores, pedidos em publicação e containers da versão vigente.
> Trocar os arquivos e o cliente com a entrada fechada.
> Reabrir somente após conferir a instalação completa nas duas pistas. (x_3_brief.md:23,30)

**RED:** manter um executor antigo de peso 8 enfileirado e tentar instalar. A troca deve aguardar sua conclusão. Repetir na reversão com executor novo enfileirado. Nenhum pedido atravessa a barreira durante a troca. (x_5_roda.sh:11-37, x_3_brief.md:30)

### 2.2. Cancela entre a leitura do rc e o docker run — procede

O executor lê a ausência de `rc`. O cancela grava 130 e tenta matar um container ainda inexistente. O executor prossegue e cria o container depois do cancelamento. (x_4_servidor.sh:47-54, x_5_roda.sh:54-63)

**Texto para o brief:**

> Lançamento e cancela disputam a mesma exclusão por job até a confirmação do nascimento do container.
> Cancela impede definitivamente qualquer lançamento posterior e somente libera o peso após confirmar a saída do container.
> Se o nascimento ou a saída forem incertos, a reserva permanece. (x_3_brief.md:22,31)

**RED:** suspender o executor imediatamente após a última leitura de `rc`, cancelar e depois soltá-lo. O Docker falso deve registrar zero lançamentos posteriores. Inverter a ordem e provar que o cancela encerra o container antes de liberar o peso. (x_5_roda.sh:54-63)

## 3. Conferência integral do brief

### (a) O brief precisa decidir antes de construir — 5 bloqueios

| Nº | Lacuna e estado concreto que falha | Decisão necessária |
|---|---|---|
| 1 | Executor antigo enfileirado atravessa a troca e ignora a admissão nova. (x_3_brief.md:23,30, x_5_roda.sh:25-37) | Drenagem completa, conforme 2.1. |
| 2 | Cancelamento libera peso antes de um lançamento ainda possível. (x_3_brief.md:22,31, x_5_roda.sh:54-63) | Exclusão entre lançamento e cancela, conforme 2.2. |
| 3 | Container encerrado, banco não apagado. O cancelamento retorna erro, mas o brief não determina o estado seguinte, a resposta de `espera` nem como repetir a limpeza. (x_3_brief.md:31,43) | Fixar o estado de cancelamento pendente e a repetição da limpeza. O encerramento definitivo deve ser publicado uma vez. | [nao verificado]
| 4 | Em 10 núcleos, jobs de pesos 8 e 2 estão em voo, com tempos restantes diferentes. Os totais do ping são iguais se os pesos forem trocados entre eles, embora a espera por outro peso 8 seja diferente. (x_3_brief.md:26-27) | Escrever a fórmula da estimativa, sua precisão, o tratamento da insuficiência de dados e a comparação com o limite. Uma estimativa agregada simples é suficiente se sua regra for explícita. |
| 5 | Os 200 terminados mais novos podem estar cancelados. Arquivá-los pela regra atual pode deixar os oito últimos terminados visíveis fora de `runs`. (x_3_brief.md:24,31,46) | Definir se a retenção conta terminados visíveis ou todos os terminados, preservando os oito últimos visíveis no estado. |

Os cinco pontos são decisões técnicas pelas regras existentes. (CLAUDE.md:199-203)

### (b) O construtor e o verificador do diff resolvem com RED

São os seguintes os casos adicionais identificados na leitura do código e dos consumidores.

#### Admissão, identidade e concorrência

1. **Reserva parcialmente publicada.** O `pede` morre após criar a pasta e antes de escrever peso e ordem. RED com interrupção entre essas gravações. A pasta incompleta deve ter destino definido, sem furar a fila nem impedir seu andamento indefinidamente. (x_4_servidor.sh:24-27, x_3_brief.md:20-22) [nao verificado]

2. **Executor atrasado.** A pasta fica 60 s sem PID, recebe rc 130 e depois o executor finalmente nasce. RED provando que ele não recria nem reativa o job encerrado. (x_5_roda.sh:6-9,24, x_3_brief.md:21)

3. **PID reciclado.** Um executor morreu e outro processo recebeu seu PID. A verificação por `kill -0` pode considerar o dono vivo. RED com identidade de processo diferente, garantindo que ele nunca seja morto por engano. (x_5_roda.sh:9,18, x_4_servidor.sh:53)

4. **Docker retorna erro com container ainda vivo.** O executor atual prossegue até `fim` mesmo quando a remoção do container falha. RED com erro de transporte, container vivo e novo pedido disputando a capacidade. O peso permanece reservado. (x_5_roda.sh:58-73)

5. **Docker indisponível.** Distinguir ausência confirmada de container de falha ao consultá-lo. RED em que `inspect` falha por indisponibilidade e outro job tenta ocupar o peso supostamente livre. (x_5_roda.sh:65-67, x_3_brief.md:22)

6. **Publicação do término.** Atualmente `fim` escreve o rc antes de escrever o fim. O cancela também escreve rc antes da limpeza. RED com `espera`, retenção, término normal e cancelamento concorrentes. O rc terminal precisa representar um término consolidado. (x_5_roda.sh:8,68-73, x_4_servidor.sh:30-32,50-53)

7. **Colisão com o arquivo histórico.** Um ID já existe em `runs_antigos`, mas está livre em `runs`. `mkdir` apenas em `runs` aceitaria sua reutilização. RED com o mesmo SHA e segundo nos dois diretórios, incluindo a virada anual. (x_3_brief.md:24,29, x_4_servidor.sh:24-26)

8. **Falha de criação de pasta.** Permissão negada ou disco indisponível podem produzir um pedido sem pasta válida. RED exigindo recusa sem ID aceito e sem lançamento. (x_4_servidor.sh:24-27)

#### Cancelamento e histórico

9. **Validação exata do ID.** O servidor atual aceita `.` e `..` na gramática da porta e os interpola nos caminhos. RED com esses valores, prefixo, ID inexistente e ID válido. Preservar também a consulta a IDs antigos válidos, inclusive o sufixo de sete caracteres permitido pelo servidor atual. (x_4_servidor.sh:6,13-14,24,28-50)

10. **Limpeza concorrente.** Dois cancelamentos simultâneos, ou um cancelamento concorrente com a recuperação de dono morto, podem disputar o encerramento. RED exigindo uma transição terminal, limpeza repetível e nenhuma liberação duplicada de peso. (x_3_brief.md:22,31, x_5_roda.sh:8)

11. **Limpeza precisa dos bancos.** RED com banco principal, clones numerados e bancos de IDs semelhantes. Somente `test_<id>` e `test_<id>_N` do job alvo podem desaparecer. Simular também erro do comando SQL e verificar o retorno. (x_5_roda.sh:59, app/config/settings/ci.py:17, x_3_brief.md:31)

12. **Arquivo durante a leitura.** `espera` pode começar em `runs` e, antes de ler `rc`, o arquivador mover a pasta. O leitor ficaria esperando eternamente no caminho antigo. RED com rename intercalado na espera, no log e no cancela. (x_4_servidor.sh:28-32,41-50, x_3_brief.md:24)

13. **Retenção bloqueando a admissão.** Percorrer e mover milhares de pastas sob a trava de admissão pode atrasar o próprio pedido. RED instrumentando a duração da seção crítica e a chegada de um pedido durante o arquivamento. (x_3_brief.md:22,24)

14. **Reversão do histórico arquivado.** O servidor antigo procura exclusivamente em `runs`. A volta precisa restaurar a acessibilidade dos jobs movidos, sem sobrescrever registros. RED instalando a versão anterior sobre um HOME já submetido à retenção e consultando um job arquivado. (x_4_servidor.sh:28-50, x_3_brief.md:24,30)

#### Rota e recibos

15. **Cancelamento no consumidor.** `bin/suite.sh` exige cabeçalho de recibo e linha `imagem=`. A nova resposta `cancelado`, rc 130, cai na coleta incompleta e pode virar erro de infraestrutura. RED pela porta normal de `suite.sh`, verificando reconhecimento explícito do cancelamento sem repetir o job nem certificar a suite. (bin/suite.sh:685-755, x_3_brief.md:31)

16. **Peso maior que a capacidade do host.** Ainda que a estimativa de espera seja pequena, um job de peso 8 nunca cabe numa pista de 6 núcleos. RED exigindo inelegibilidade antes do `pede`, inclusive na tentativa da segunda pista. (bin/suite.sh:589-606,637-649, x_3_brief.md:22,27)

17. **Ping inválido.** Campos ausentes, repetidos, negativos ou ilegíveis não podem virar peso zero ou capacidade disponível. RED para cada classe e para falha de `nproc`. (x_3_brief.md:26-27, bin/suite.sh:501-516)

18. **Ping e estado de instantes diferentes.** Um job termina entre as duas consultas. Os pesos do ping podem referir-se a uma população diferente dos horários lidos em `estado`. RED verificando que a estimativa escolhida não produz número indevido nem falha aritmética. (bin/suite.sh:501-513,541-547)

19. **Limite fracionário.** O C16 prova que 1800 s entram e 1800,5 s são recusados. A mudança de fórmula precisa preservar o julgamento da fronteira e substituir o mutante correspondente. (bin/tests/test_suite_pista_c16.sh:225-233,365-366)

20. **Default remoto e local.** O cliente tem default local 4, mas omite `--parallel` no pedido remoto, cujo default é 8. RED para ambos os caminhos, preservando os pesos efetivamente passados ao executor. (bin/suite.sh:191,665-669, x_4_servidor.sh:15-23)

21. **Imagem trocada durante a preparação concorrente.** A trava `.prepara` é liberada antes do lançamento, que usa a tag `latest`. Outro executor pode carregar outra imagem nesse intervalo. RED simulando a troca da tag e verificando que as camadas certificadas correspondam à imagem realmente executada. (x_5_roda.sh:38-63, bin/pista_certifica.sh:48-56)

#### Instalação e selos

22. **Versão parcial instalada.** Trocar somente `pista.sh` ou somente `roda.sh` cria um par incoerente. RED da barreira de instalação e conferência determinística do digest dos dois arquivos. (x_3_brief.md:5,26,30)

23. **Fixtures coerentes com a capacidade.** Os quatro selos precisam fornecer pesos conforme cada cenário. A fixture de duas pistas chega a representar dois jobs simultâneos em oito núcleos, situação que deve ser reconstruída como cenário válido sob a nova admissão. (bin/tests/test_suite_rota_pista.sh:477-485, bin/tests/test_suite_pista_c16.sh:89-98, bin/tests/test_suite_pouso_na_pista.sh:133-140, bin/tests/test_acorda.sh:386-387)

24. **Âncoras dos mutantes.** Além do C16, o selo fechado da rota possui mutantes ancorados no fluxo de escolha da segunda pista e na coleta de recibos. Conferir as âncoras atingidas pelo diff, preservando as asserções na segunda volta pétrea. (bin/tests/test_suite_rota_pista.sh:721-746,830-839)

### (c) Já está coberto pelo brief

| Ponto | Prova documental |
|---|---|
| Admissão por peso, teto, rejeição acima dos núcleos e disputa da última folga | x_3_brief.md:20,22,35-38 |
| FIFO, pasta sem PID segurando a vez e virada do ano para jobs novos | x_3_brief.md:21,36,40,44 |
| Morte do executor e retenção do peso perante Docker sem resposta | x_3_brief.md:22,39 |
| Retenção sem apagar histórico e eliminação de processos por entrada | x_3_brief.md:24-25,46 |
| Colisão simultânea do mesmo SHA | x_3_brief.md:29,41 |
| Recusa do servidor antigo pela rota nova e data no final do ping | x_3_brief.md:26-27,48-49 |
| Contrato do cancela, identidade, trilha no servidor e no RELATO | x_3_brief.md:31,42-45, app/docs/RELATO-ARQUIVO.md:45752 |
| Manutenção das credenciais exclusivamente na pista | x_3_brief.md:28 |
| Certificador em somente leitura | bin/pista_certifica.sh:48-119 |
| Selo novo chamado pela régua existente | bin/regua.sh:134-145 |
| Segunda volta dos selos fechados após a PETREA, opus final e APROVA-DIFF | x_3_brief.md:52, CLAUDE.md:293-307 |

Duas correções textuais cabem junto da revisão. O desenho aponta para anexos com nomes trocados, enquanto os scripts fornecidos são x_4 e x_5. A afirmação de que cada job percorre toda a fila a cada cinco segundos precisa considerar a interrupção no primeiro antecessor vivo. (x_3_brief.md:5,24, x_5_roda.sh:14-22)

## 4. Fechamento da obra

- O corte está indexado em `app/docs/LEIS.md:557`. O registro do corte e do contrato consta do anexo x_8, com as referências `app/docs/CORTES.md:361,780` e `app/docs/RELATO.md:10450`. Sua presença na árvore viva permanece [nao verificado].
- A entrega do NOC e do vercodex pela sessão continua obrigatória, com teste de uma pista respondendo enquanto a outra estoura seu prazo. (x_7_os_dois_avais.txt:1) [nao verificado]
- As medições antes e depois, os hashes efetivamente instalados e os resultados RED, verde e mutantes permanecem [nao verificado]. (x_3_brief.md:30,52) [nao verificado]

**Perguntas de lei: 0.** Corrigir os cinco pontos de desenho de uma vez e entregar os casos da seção (b) ao construtor e ao verificador. (CLAUDE.md:199-221, app/docs/PISTA.md:174-180)

## 18/12 20:03 · sessao 19f7d443f1e3 · PISTA-PESO · verificador · origem=Code

RESUMO: vermelho | proximo: fechar a transicao entre os servidores antigo e novo e a corrida do cancela | onde: x_3_brief.md:22-23,31

**A. Conferência**

- LEI-AKITA 6 e teto de `parallel 8` conferem. `CLAUDE.md:24-25`, `app/docs/PROMPTS.md:2835`, `bin/suite.sh:201-204`.
- Confirmados o padrão remoto 8, as duas vagas fixas, a divisão por 2 e a varredura integral de `runs`, com duas chamadas externas por entrada terminada ou rodando e uma por entrada na fila. x_2 corrigiu essas referências. `x_4_servidor.sh:15-40`, `x_5_roda.sh:25-35`, `bin/suite.sh:514-547`.
- Os cinco simuladores de ping e a classificação dos dois selos fechados conferem com `bin/codex_pergunta.sh:293-303`, `bin/tests/test_suite_rota_pista.sh:59,477` e `bin/tests/test_acorda.sh:386`.
- Horário, núcleos, carga, fila de CPU, memória, tempos, queda do NOC, 5.566 entradas, 1,7 GB, tamanhos e igualdade dos scripts [nao verificado]. Esses números não mudam a decisão.

**B. Escopo**

A divisão em duas voltas, a retenção, a FIFO estrita e a entrega separada dos painéis cabem nos avais. O item dos painéis continua devido. `x_1_aval.txt:1`, `x_7_os_dois_avais.txt:2`, `x_2_texto_da_sessao.md:2-4,7`.

Restam dois furos técnicos:

- **Transição:** um runner antigo já na fila ainda pode adquirir `.trava.2` e iniciar sem respeitar a reserva nova. O brief cobre o antigo em voo, mas precisa garantir a admissão também durante instalação e reversão. `x_5_roda.sh:11-37`, `x_3_brief.md:22-23,30`.
- **Cancela:** existe intervalo entre a última leitura de `rc` e o `docker run`. O cancelamento precisa impedir que o runner lance posteriormente o container cujo peso foi liberado. Falta esse caso adversarial. `x_5_roda.sh:54-63`, `x_3_brief.md:31`.

**C. Lei**

O contrato e o corte fornecidos em x_8 são compatíveis com o rito pétreo e o contrato do cancela. Os dois furos acima exigem correção técnica pela admissão literal e pelo escritor único. `CLAUDE.md:24-32,293-307`, `app/docs/LEIS.md:140,557`, `app/docs/RELATO-ARQUIVO.md:45752`.

**D. Pronto**

Verificável por RED e mutantes, incluindo transição e cancelamento concorrente, soma dos pesos ≤ núcleos, versão instalada nas duas pistas, certificação em 8, painel com timeout individual e as quatro medidas por pista nas duas janelas de 2 h. `x_3_brief.md:20-31`, `x_1_aval.txt:1`. Execução e resultados [nao verificado].

perguntas de lei: 0

## 18/12 20:03 · sessao a24ad9eb4f5a · PISTA-PESO · verificador · origem=Code

RESUMO: vermelho | proximo: fechar a transicao dos executores antigos | onde: x_3_brief.md:23

**A. Conferência**

- A condição da retenção está comprovada. `estado` percorre todo `runs`, com dois processos por entrada terminada ou em voo e um por entrada na fila. `x_4_servidor.sh:35-40`.
- Uma imprecisão permanece. A fila pode interromper a varredura no primeiro antecessor vivo. `x_3_brief.md:24`, `x_5_roda.sh:14-22`.
- Conferem o padrão 8, o teto 8 e as duas vagas atuais. `x_4_servidor.sh:15,23`, `x_5_roda.sh:25-35`, `bin/suite.sh:201-204,514-546`.
- Conferem os cinco pings simulados e a classificação dos dois selos fechados. `bin/codex_pergunta.sh:293-303`, `bin/disjuntor.py:4105-4119`, `bin/tests/test_suite_rota_pista.sh:59,477`, `bin/tests/test_acorda.sh:386`, `bin/tests/test_suite_pista_c16.sh:89`, `bin/tests/test_suite_pouso_na_pista.sh:133`.
- Horários, arquivos copiados, tamanhos, igualdade por diff, 5566 entradas, 1,7 GB e demais medições das pistas [nao verificado]. Isso não muda a decisão, pois a varredura está comprovada.
- O PAREI respondido, o contrato e o corte constam de x_8, em `app/docs/RELATO.md:5,10450` e `app/docs/CORTES.md:361,780`. Presença na árvore viva [nao verificado].

**B. Escopo**

Cabe nos dois avais, inclusive FIFO estrita, retenção sem exclusão e contrato do cancela. O item dos painéis continua devido. `x_7_os_dois_avais.txt:1-2`, `x_2_texto_da_sessao.md:3`, `app/docs/RELATO-ARQUIVO.md:45752`.

**Bloqueio:** a troca admite jobs antigos em voo, mas executores antigos ainda na fila podem obter `.trava` e iniciar ignorando a nova reserva por peso. Falta exigir a drenagem desses executores na instalação e na reversão, ou provar sua migração segura. `x_3_brief.md:23,30`, `x_5_roda.sh:11-35`.

**C. Lei**

O contrato e o rito pétreo conferem. `app/docs/PISTA.md:174-180`, `app/docs/CORTES.md:709-710`, `CLAUDE.md:293-305`. O bloqueio acima é técnico e compromete a admissão literal do aval. `app/docs/LEIS.md:62,65`.

**D. Pronto**

Verificável pelo selo adversarial previsto, acrescentando a transição com executor antigo enfileirado. Conferir os hashes instalados nas duas pistas, os painéis e as quatro medidas por pista, duas horas antes e depois, registradas no RELATO. `x_3_brief.md:52`, `x_7_os_dois_avais.txt:1`. Execução e resultados [nao verificado].

perguntas de lei: 0

## 18/12 19:59 · sessao bc63db3e9343 · PISTA-PESO · verificador · origem=Code

RESUMO: vermelho | proximo: corrigir ordem dos ids e completar contrato | onde: x_3_brief.md:21

**A. Conferência**

- LEI-AKITA 6 aplicada corretamente. O servidor admite duas suítes de peso 8 simultaneamente. A rota também presume duas vagas. CLAUDE.md:24-25, x_5_roda.sh:24-33, bin/suite.sh:514-546.
- O teto de 8 e a certificação permanecem preservados. app/docs/PROMPTS.md:2835, bin/suite.sh:201-204.
- Confirmados os cinco pontos que simulam o ping antigo e a classificação dos dois selos fechados. x_2_texto_da_sessao.md:7, bin/codex_pergunta.sh:293-303.
- Confirmada a varredura integral de `runs`. O custo de dois processos por entrada terminada ou rodando e um por entrada na fila foi corrigido em x_2_texto_da_sessao.md:9. x_4_servidor.sh:35-40.
- Núcleos, carga, fila de CPU, memória, swap, tempos, comportamento observado do NOC, 5.566 entradas, 1,7 GB e igualdade dos arquivos de 2.632 e 3.461 bytes [nao verificado]. Não alteram a decisão sobre o defeito demonstrado pelo código.

**B. Escopo**

A retenção está autorizada pelo segundo aval. A entrega separada dos painéis preserva o escopo, permanecendo obrigatória. x_7_os_dois_avais.txt:1-2, x_2_texto_da_sessao.md:2-3.

Há uma contradição técnica restante. O ID `MMDDHHMMSS_sha8` deixa de ser crescente na virada do ano. A FIFO precisa de uma ordem persistente independente do ID público. x_3_brief.md:21,29, x_4_servidor.sh:24.

**C. Lei**

- A segunda volta dos selos fechados segue corretamente a cláusula pétrea. CLAUDE.md:293-307.
- Falta explicitar o registro de cada cancelamento também no RELATO, exigido pelo contrato anterior. app/docs/RELATO-ARQUIVO.md:45752, .claude/skills/paradas-e-avais/SKILL.md:52-53, x_3_brief.md:31.
- O contrato apresentado omite a falha por Docker sem resposta, embora o brief a discipline. Completar o registro antes da construção. app/docs/RELATO.md:10448 (anexo x_8), app/docs/PISTA.md:174-180, x_3_brief.md:30.

**D. Pronto verificável**

RED e mutantes de admissão concorrente, FIFO, morte, retenção, rota e cancelamento; acrescentar caso de virada do ano. Verificar os hashes dos dois scripts em ambas as pistas, timeout individual dos painéis e medições por pista durante duas horas antes e depois. x_3_brief.md:20-31, x_1_aval.txt:1.

Resultados desses testes e medições [nao verificado]. [nao verificado]

perguntas de lei: 0

## 18/12 19:59 · sessao b18a478f33ac · PISTA-PESO · verificador · origem=Code

RESUMO: vermelho | proximo: completar a trilha do cancela no RELATO | onde: app/docs/RELATO-ARQUIVO.md:45752

**A. Conferência**

- Confirmados o default 8, as duas vagas fixas, a varredura integral de `runs` e a divisão por 2. `x_4_servidor.sh:15,34-40`, `x_5_roda.sh:25-35`, `bin/suite.sh:514-547`.
- O custo é de dois processos por job terminado ou em voo e um por job na fila. x_2 corrige a contagem ainda presente em `x_3_brief.md:24`.
- Conferidos os cinco simuladores de ping antigo e a classificação dos dois selos fechados. `bin/codex_pergunta.sh:293-303`, `bin/tests/test_suite_rota_pista.sh:15,59,477`, `bin/tests/test_acorda.sh:60,386`, `bin/tests/test_suite_pista_c16.sh:89,365`, `bin/tests/test_suite_pouso_na_pista.sh:133`.
- A referência RELATO:3 foi atualizada para RELATO:5 no dado vivo. `x_8_contrato_e_corte.txt:3-7`.
- Os tamanhos 2632/3461 bytes, o diff entre pistas, 5566 entradas, 1,7 GB e todas as medições operacionais ficam **[nao verificado]**. Isso não altera a decisão de construir, pois a varredura está demonstrada em `x_4_servidor.sh:34-40`.

**B. Escopo**

A retenção está autorizada pela condição cumprida. A divisão da entrega entre construtor, sessão e segunda volta pétrea preserva os dois avais. A FIFO estrita concretiza a intenção da fila atual, corrigindo a corrida existente. `x_7_os_dois_avais.txt:1-2`, `x_2_texto_da_sessao.md:2-7`, `x_5_roda.sh:10-35`.

**C. Lei**

Resta uma omissão. O contrato do cancela exige também uma linha no RELATO. A decisão 12 prevê `cancela.log`, mas omite esse registro obrigatório da sessão. x_2:13 afirma cobertura integral sem contemplá-lo. `app/docs/RELATO-ARQUIVO.md:45752`, `.claude/skills/paradas-e-avais/SKILL.md:52-53`, `x_3_brief.md:31`.

O rito pétreo e o padrão de instrumento conferem. `CLAUDE.md:293-307`, `app/docs/LEIS.md:146`.

**D. Pronto verificável**

- RED, verde e mutantes de admissão, concorrência, FIFO, retenção, rota e cancelamento. `x_3_brief.md:19-57`. [nao verificado]
- Conferência do SHA256 instalado nas duas pistas, teste dos painéis com timeout individual, selos fechados e suíte inteira verde. `x_7_os_dois_avais.txt:1`, `CLAUDE.md:171-174,301-305`. [nao verificado]
- Medição por pista durante duas horas antes e duas depois, registrada no RELATO. Resultado **[nao verificado]**. `app/docs/RELATO.md:10448` (x_8).

perguntas de lei: 0

## 18/12 19:55 · sessao e9b3ac611488 · PISTA-PESO · verificador · origem=Code

RESUMO: vermelho | proximo: completar o contrato do cancela no brief | onde: app/docs/RELATO-ARQUIVO.md:45752

**A. Conferência factual**

- Confirmado: `estado` percorre todo `runs`, com dois processos por entrada terminada ou em voo e um por entrada na fila. A condição do aval para incluir retenção está satisfeita. `x_4_servidor.sh:34-40`.
- Confirmados o parallel padrão 8, as duas vagas fixas e a divisão por 2 na estimativa. `x_4_servidor.sh:15-26`, `x_5_roda.sh:23-34`, `bin/suite.sh:514-547`.
- Os cinco simuladores do ping antigo e a classificação dos selos conferem com a correção de x_2. `bin/tests/test_suite_pista_c16.sh:89,365`, `bin/tests/test_suite_pouso_na_pista.sh:133`, `bin/tests/test_suite_rota_pista.sh:59,477`, `bin/tests/test_acorda.sh:386`, `bin/codex_pergunta.sh:293-303`.
- Os registros vivos constam de x_8, conforme explica `x_2_texto_da_sessao.md:12`. A referência original ao RELATO:3 é [nao verificado].
- Cópia dos quatro scripts, igualdade por diff, 2632/3461 bytes, 5566 entradas, 1,7 GB, dez núcleos, carga 30, fila 29–32, 0% ocioso, memória 5,9 GB, swap, duas suítes simultâneas, 32/13 s e falha do NOC são [nao verificado]. Isso não impede a decisão de corrigir a admissão e a varredura demonstradas pelo código.

**B. Escopo**

A divisão em duas voltas, o painel entregue pela sessão, a retenção de 200 terminados e a FIFO estrita cabem no aval. O teto 8 permanece. A FIFO proposta é mais rigorosa que a implementação atual, que compara IDs e pula pedidos ainda sem PID. `x_7_os_dois_avais.txt:1-2`, `x_5_roda.sh:10-21`, `app/docs/PROMPTS.md:2835`.

**C. Divergência restante**

A decisão 12 corrige o rc e a limpeza dos bancos, mas especifica log com hora e ID, omitindo **quem**. O caso de cancelamento em voo exige apenas desaparecer como rodando. O contrato exige desaparecer inteiramente de `estado`, devolver rc 130 com indicação de cancelamento e registrar a medida antes/depois e quem/quando/id. `x_3_brief.md:31,41`, `app/docs/RELATO-ARQUIVO.md:45752`.

O restante do rito pétreo e o contrato de desligamento conferem. `CLAUDE.md:293-307`, `app/docs/PISTA.md:174-180`, `x_8_contrato_e_corte.txt:4`.

**D. Pronto**

Verificável pelos REDs e mutantes previstos, incluindo concorrência, morte do dono, retenção, rota e cancelamento com o contrato completo. Na instalação, conferir a versão nas duas pistas, testar os painéis com timeout individual e registrar as quatro medidas por pista durante duas horas antes e depois. Execução e resultados [nao verificado]. `x_3_brief.md:34-49`, `x_7_os_dois_avais.txt:1`, `CLAUDE.md:22-30`.

perguntas de lei: 0

## 18/12 19:55 · sessao 55176850cb2b · PISTA-PESO · verificador · origem=Code

RESUMO: vermelho | proximo: completar o contrato de cancela no brief | onde: app/docs/RELATO-ARQUIVO.md:45752

**A. Conferência**

- Confirmados o teto 8, as duas vagas, a divisão por 2 e o default remoto 8. `bin/suite.sh:191-204,514-547,665`; `x_4_servidor.sh:16-24`; `x_5_roda.sh:25-35`.
- Confirmadas as cinco simulações do ping antigo e a classificação dos quatro selos. A correção em x_2 procede. `bin/codex_pergunta.sh:293-303`; `bin/tests/test_suite_pista_c16.sh:89,365`; `bin/tests/test_suite_pouso_na_pista.sh:133`; `bin/tests/test_suite_rota_pista.sh:59,477`; `bin/tests/test_acorda.sh:386`.
- O estado percorre todo o histórico. A correção do custo por entrada em x_2:9 procede. `x_4_servidor.sh:35-40`.
- Horário, carga, núcleos, memória, trabalhadores simultâneos, latências, timeout do NOC, 5.566 entradas, 1,7 GB e igualdade das instalações [nao verificado]. Isso limita a comprovação quantitativa, sem invalidar o defeito identificado no código.

**B. Escopo**

- Admissão por peso, FIFO, retenção e versionamento cabem nos dois avais. A entrega separada dos painéis mantém o item 2 devido até sua instalação. `x_7_os_dois_avais.txt:1-2`; `x_2_texto_da_sessao.md:2-4`.
- A FIFO estrita exige prova adicional de ordem de chegada real. Hoje a ordem é pelo ID e pode ignorar pasta ainda sem PID. `x_5_roda.sh:11-23`.
- Paralelismo e prazos atuais dos painéis [nao verificado] diretamente, pois constam apenas do censo fornecido.

**C. Lei**

- LEI-AKITA 6 e cláusula pétrea conferem, inclusive a segunda volta após o pouso da dependência. `CLAUDE.md:24-25,293-307`; `app/docs/CORTES.md:709-710`.
- **Divergência restante:** o contrato de cancela exige que o ID desapareça do estado, resposta `cancelado` com rc 130 e trilha com quem/quando/id. O brief exige apenas hora/id no log e, para job em voo, que deixe de aparecer como rodando. Falta incorporar o contrato inteiro. `app/docs/RELATO-ARQUIVO.md:45752`; `x_3_brief.md:31,41`; `CLAUDE.md:26-28`.

**D. Pronto**

Verificável por REDs, mutantes, concorrência, cancelamento completo, certificação em parallel 8, conferência da versão dos dois scripts em ambas as pistas e teste de timeout isolado dos painéis. Medir as quatro grandezas por pista, durante 2 h antes e 2 h depois, registrando no RELATO. `x_3_brief.md:49`; `app/docs/PROMPTS.md:2835`; `x_1_aval.txt:1`. Resultados [nao verificado].

perguntas de lei: 0

## 18/12 19:51 · sessao b7d4d46f264a · PISTA-PESO · verificador · origem=Code

RESUMO: vermelho | proximo: harmonizar os casos de admissao e o contrato de cancelamento | onde: x_3_brief.md:42

**A. Conferência factual**

- Conferem a LEI-AKITA 6, o teto de parallel 8, o padrão remoto 8 e as duas vagas atuais. `CLAUDE.md:24-25`, `bin/suite.sh:201-204`, `x_4_servidor.sh:15-23`, `x_5_roda.sh:25-30`.
- Conferem a varredura integral de `runs` e a divisão por dois na estimativa. x_2 corrige precisamente o custo por entrada do estado. `x_4_servidor.sh:35-40`, `bin/suite.sh:543-547`, `x_2_texto_da_sessao.md:9`.
- Conferem os cinco pontos de simulação do ping e a classificação dos selos fechados. A correção de x_2 procede. `bin/tests/test_suite_pista_c16.sh:89,365`, `bin/tests/test_suite_pouso_na_pista.sh:133`, `bin/tests/test_suite_rota_pista.sh:59,477`, `bin/tests/test_acorda.sh:386`, `bin/codex_pergunta.sh:293-303`.
- Carga 30, 10 núcleos, fila 29–32, 0% ocioso, 5,9 GB disponíveis, swap, execução simultânea, tempos 32/13 s, falso zero, timeout, 5566 entradas, 1,7 GB e identidade dos arquivos de 2632/3461 bytes [nao verificado]. A decisão técnica permanece fundamentada pelos limites fixos demonstrados no código. `bin/suite.sh:514-547`.

**B. Escopo**

A divisão da entrega, a retenção de 200 terminados, a versão dos dois scripts e a FIFO cabem nos dois avais. O item dos painéis continua devido até a instalação. `x_7_os_dois_avais.txt:1-2`, `x_2_texto_da_sessao.md:2-4`.

**Duas divergências restantes**

1. O caso de pasta antiga com dono morto exige peso zero incondicionalmente, contrariando a reserva enquanto o container estiver vivo. A correção de x_2 chegou à decisão 3, mas falta harmonizar esse caso. `x_3_brief.md:22,42`.
2. O contrato escrito de cancelamento exige rc 2 para ID inexistente, retirada do estado e limpeza do banco de teste. O servidor fornecido diverge e o brief cobre apenas parte desse contrato. `app/docs/RELATO-ARQUIVO.md:45752`, `x_4_servidor.sh:35-40,47-54`, `x_3_brief.md:40`.

**C. Leis**

A segunda volta pelo Codex, condicionada ao pouso da PETREA, está correta. A prioridade do bug fundamenta a intervenção. `CLAUDE.md:24-25,293-305`. [nao verificado]

O registro do aval em CORTES e do contrato no RELATO, afirmados por x_2, está ausente na cópia examinada [nao verificado]. O contrato é exigido antes da construção. `app/docs/PISTA.md:174-179`.

**D. Pronto**

Verificável mediante RED, mutantes e selos verdes nas duas voltas, incluindo concorrência, cancelamento, retenção, rota e desligamento do container. Conferir os digests nas duas instalações, simular timeout independente nos painéis e registrar as quatro medidas por pista durante duas horas antes e depois. `x_3_brief.md:33-47`, `x_1_aval.txt:1`, `CLAUDE.md:22-23,171-173`.

Resultados dos testes, instalação e medições completas [nao verificado]. [nao verificado]

perguntas de lei: 0

## 18/12 19:50 · sessao 21d40580f653 · PISTA-PESO · verificador · origem=Code

RESUMO: vermelho | proximo: acertar o contrato do instrumento e a reversao | onde: app/docs/PISTA.md:174

**A. Conferência**

- Confirmado o defeito: duas vagas fixas, espera dividida por 2, parallel remoto padrão 8 e varredura integral de `runs`. O custo de dois processos por job iniciado ou terminado e um por job na fila foi corretamente retificado em x_2. `bin/suite.sh:514-547,665`, `x_4_servidor.sh:15-40`, `x_5_roda.sh:10-34`.
- Os cinco simuladores de ping e o mutante conferem. A classificação dos dois selos fechados também. `bin/tests/test_suite_pista_c16.sh:89,365`, `bin/tests/test_suite_pouso_na_pista.sh:133`, `bin/tests/test_suite_rota_pista.sh:44,59,477`, `bin/tests/test_acorda.sh:60,386`, `bin/codex_pergunta.sh:293-303`.
- Cópias idênticas, 2632/3461 bytes, 5566 entradas, 1,7 GB, núcleos, carga e tempos medidos [nao verificado]. Isso não muda a decisão de incluir a retenção, cuja condição está provada pelo código. `x_4_servidor.sh:34-40`.

**B. Escopo**

A divisão em duas voltas, a entrega separada dos painéis, a FIFO e a retenção de 200 terminados cabem nos avais. FIFO é decisão técnica compatível com a ordem existente. `x_7_os_dois_avais.txt:1-2`, `x_5_roda.sh:11-22`, `CLAUDE.md:199-203,293-305`.

**C. Divergências restantes**

- O PAREI citado em RELATO:3 diverge da cópia, que contém aviso de disco. O corte está indexado em `app/docs/LEIS.md:557`, mas seu registro em CORTES e o contrato no RELATO estão [nao verificado]. O contrato é requisito anterior à construção. `app/docs/RELATO.md:3`, `app/docs/PISTA.md:174-180`.
- A decisão 11 informa como reverter, porém falta quem desliga. Reinstalar somente os servidores antigos deixa as pistas inelegíveis perante o novo cliente. `x_3_brief.md:27,30`.
- A segunda volta deve cumprir o rito pétreo completo, inclusive aprovação final do diff. `CLAUDE.md:293-305`.

**D. Pronto verificável**

RED, verde e mutantes do selo de admissão, selos consumidores verdes, digest conferido nas duas pistas, teste dos painéis com timeout e as quatro medidas por pista durante 2 h antes e 2 h depois, registradas no RELATO. Resultados ainda [nao verificado]. `x_3_brief.md:33-48`, `x_7_os_dois_avais.txt:1`, `CLAUDE.md:22-23,171-174`. [nao verificado]

perguntas de lei: 0

## 18/12 19:50 · sessao 0070aae5d413 · UI-SETAS-CLASSE · construtor · origem=Code

RESUMO: achado | proximo: Code certificar suite, RED e cinco mutantes | onde: app/templates/core/_drawer_generico.html:30

## Cura s15

Cada abertura recebe uma identidade própria. A resposta e o erro só produzem efeitos enquanto essa abertura for a vigente. Fechar a gaveta invalida a busca pendente. A promessa superada resolve com `undefined`. (`app/templates/core/_drawer_generico.html:12-48`, `:83-89`)

### RED esperado na BASE

| Teste novo | Motivo esperado do RED | [nao verificado]
|---|---|
| `test_raiox_gaveta_descarta_abertura_superada` | N1 e N2: E sobrescreve F. N3: HTTP 500 sobrescreve F. (`app/folha/tests/test_fechamento_para_folha.py:567-603`) |
| `test_raiox_gaveta_fechar_supera_busca_e_abertura_unica_funciona` | N4: a resposta escreve após fechar. N5: controle positivo de conteúdo, ordem, promessa e erro vigente. (`app/folha/tests/test_fechamento_para_folha.py:605-652`) |

Relógio fixo em dezembro, empresas E e F, fragmentos da rota real e navegador pelo molde `_sonda_htmx`. (`app/folha/tests/test_fechamento_para_folha.py:17-31`, `:127-163`, `:567-574`)

Sintaxe Python e JavaScript conferida estaticamente. Suite, RED, morte dos mutantes, N6 e produção [nao verificado]. [nao verificado]

## Censo dos chamadores

| Chamador | Efeito da cura |
|---|---|
| Folha, Raio-X e Rescisão | Vigora o último clique. `app/templates/folha/index.html:16,37-38` |
| Retrato, Raio-X e ficha do colaborador | Vigora a última abertura. `app/templates/folha/_retrato_barra.html:74`, `app/templates/folha/_retrato_lista.html:61`, `app/templates/folha/_retrato_raiox.html:70` |
| Retrato, editor | O script do editor é ativado quando sua abertura continua vigente. `app/templates/folha/_retrato_o_que_fazer.html:79-86` |
| Atendimento, Arquivados e busca | O fragmento vigente prevalece. `app/templates/chamados/meu_atendimento.html:45`, `app/templates/chamados/painel_gestao.html:435` |
| Atendimento, validação em lote | A última prévia solicitada prevalece. `app/templates/chamados/painel_gestao.html:17` |
| Atendimento, Raio-X e troca de empresa | Os eventos das linhas são instalados pelo `onload` vigente. `app/templates/chamados/painel_gestao.html:647-660`, `app/templates/chamados/partials/_raiox_lente.html:5` |
| Holerites, quadrinhos e publicação em lote | Prevalece o último fragmento solicitado. `app/templates/holerite/_quadrinho_celula.html:17`, `app/templates/holerite/historico_lotes.html:7`, `app/templates/holerite/lista_dp.html:12` |
| Ausências e férias | Prevalece a última ficha solicitada. `app/templates/ponto/ausencias.html:229`, `app/templates/ferias/lista.html:81` |
| Benefícios e diagnósticos | Prevalece o último painel solicitado. `app/templates/colaboradores/beneficios_lista.html:86`, `app/templates/colaboradores/partials/_ps_linha.html:4`, `app/templates/colaboradores/partials/pendencias_disputa.html:10` |
| Cadastro de colaboradores | O `then` já verifica a existência do corpo antes de restaurar o calendário. `app/templates/colaboradores/partials/_lista_tabela.html:17`, `app/templates/core/_drawer_generico.html:124-132` |
| Postos | O mapa é inicializado pelo callback da abertura vigente. `app/templates/colaboradores/postos.html:65-73` |

Os mapas possuem escrita direta no corpo, fora da autoridade de `abrirDrawer`. A concorrência com esses escritores permanece [nao verificado]. (`app/templates/chamados/fio_colaborador.html:317-318`, `app/templates/chamados/painel_gestao.html:611-612`, `app/static/js/geo-colab-map.js:38-44`)

As buscas internas de arquivados, a reinjeção de postos e o POST HTMX do lote também possuem caminhos próprios de escrita. (`app/templates/chamados/partials/_busca_arquivados.html:70`, `app/templates/chamados/partials/_meus_arquivados.html:50`, `app/templates/colaboradores/postos.html:96`, `app/templates/holerite/_lote_drawer.html:19`)

## Smoke de clique

1. Casca administrativa: selecionar E, 11/2026, no Fechamento e acessar Folha pelo menu. Conferir empresa e competência. (`app/templates/base.html:345-356`)
2. Abrir Raio-X, atrasar E, fechar, selecionar F em 10/2026, reabrir e entregar F antes de E. Conferir título e fragmento de F. (`app/templates/folha/index.html:30-38`)
3. Repetir sem fechar e com HTTP 500 atrasado. Conferir que F permanece. (`app/templates/core/_drawer_generico.html:30-48`)
4. Casca aplicativo: acessar Meu Atendimento com `?app=1` e clicar Arquivados. (`app/core/context_processors.py:194-210`, `app/templates/chamados/meu_atendimento.html:45`)
5. Atrasar a resposta, fechar e entregá-la. Reabrir e conferir o fragmento da abertura vigente. (`app/templates/base_app.html:154`, `app/templates/core/_drawer_generico.html:30-48,83-89`)

Smoke [nao verificado].

## Mutantes

Cada diff deve ser aplicado individualmente sobre a cura. Resultados de execução [nao verificado]. [nao verificado]

### nome: s15_atrasada_escreve

Permite a escrita atrasada. Mordida esperada em `app/folha/tests/test_fechamento_para_folha.py:598`.

```diff
--- a/app/templates/core/_drawer_generico.html
+++ b/app/templates/core/_drawer_generico.html
@@ -27,8 +27,8 @@
       return r.text();
     })
     .then(function(html){
+      corpo.innerHTML = html;
       if (abertura !== aberturaDrawerAtual) return;
-      corpo.innerHTML = html;
       // BO LOTE (04/09): o parcial entra por innerHTML, e innerHTML NAO dispara
       // htmx:afterSwap -- a cura irma logo abaixo (HX-REPROCESSA-SECAO, 27/08)
       // nao alcanca este caminho. Sem processar aqui, todo hx-post injetado no
```

### nome: s15_erro_atrasado_escreve

Permite que o HTTP 500 antigo sobrescreva F. Mordida esperada em `app/folha/tests/test_fechamento_para_folha.py:598`.

```diff
--- a/app/templates/core/_drawer_generico.html
+++ b/app/templates/core/_drawer_generico.html
@@ -43,7 +43,6 @@
       if (abertura === aberturaDrawerAtual) return corpo;
     })
     .catch(function(e){
-      if (abertura !== aberturaDrawerAtual) return;
       corpo.innerHTML = '<div style="padding:24px;color:#dc2626;font-size:12px;">'+e.message+'</div>';
     });
 };
```

### nome: s15_fechar_nao_supera

Retira a invalidação no fechamento. Mordida esperada em `app/folha/tests/test_fechamento_para_folha.py:637`.

```diff
--- a/app/templates/core/_drawer_generico.html
+++ b/app/templates/core/_drawer_generico.html
@@ -81,7 +81,6 @@
   if (f) { f.style.display = 'none'; document.getElementById('hx-lightbox-img').src = ''; }
 };
 window.fecharDrawer = function(){
-  aberturaDrawerAtual = null;
   var drawer = document.getElementById('drawer-geral');
   document.getElementById('drawer-geral-backdrop').style.display = 'none';
   drawer.style.transform = 'translateX(100%)';
```

### nome: s15_onload_da_superada

Executa o callback antigo sobre o corpo vigente. Mordida esperada em `app/folha/tests/test_fechamento_para_folha.py:600`.

```diff
--- a/app/templates/core/_drawer_generico.html
+++ b/app/templates/core/_drawer_generico.html
@@ -27,7 +27,10 @@
       return r.text();
     })
     .then(function(html){
-      if (abertura !== aberturaDrawerAtual) return;
+      if (abertura !== aberturaDrawerAtual) {
+        if(typeof onload==='function'){ try{ onload(corpo); }catch(e){ console.error(e); } }
+        return;
+      }
       corpo.innerHTML = html;
       // BO LOTE (04/09): o parcial entra por innerHTML, e innerHTML NAO dispara
       // htmx:afterSwap -- a cura irma logo abaixo (HX-REPROCESSA-SECAO, 27/08)
```

### nome: s15_promessa_entrega_corpo

Entrega o corpo vigente à promessa antiga. Mordida esperada em `app/folha/tests/test_fechamento_para_folha.py:603`.

```diff
--- a/app/templates/core/_drawer_generico.html
+++ b/app/templates/core/_drawer_generico.html
@@ -27,7 +27,7 @@
       return r.text();
     })
     .then(function(html){
-      if (abertura !== aberturaDrawerAtual) return;
+      if (abertura !== aberturaDrawerAtual) return corpo;
       corpo.innerHTML = html;
       // BO LOTE (04/09): o parcial entra por innerHTML, e innerHTML NAO dispara
       // htmx:afterSwap -- a cura irma logo abaixo (HX-REPROCESSA-SECAO, 27/08)
```



## 18/12 19:50 · sessao 884a061a4de9 · BO-ROTULO-TERCEIRO-VOCABULARIO · construtor · origem=Code

**Achado.** A fixture criava a disputa sem chamado-container, fazendo o filtro de disponibilidade excluir a pergunta (`app/chamados/services/fio.py:149,433`).

Corrigi a montagem dos dois testes, preservando as asserções originais e o C19 (`app/folha/tests/test_dono_cadastral_do_dia.py:87-110,193,260`).

Entreguei o [r.md](./r.md) com a prova da origem, o mutante e os testes relacionados. A sintaxe e a aplicabilidade do mutante foram verificadas.

**Próximo passo:** certificação pelo Code. Execução dos RED, suite e mutante [nao verificado]. [nao verificado]

## 18/12 19:44 · sessao 7c5dee27a0e8 · ORFAS-VOLTOU · construtor · origem=Code

**Achado 1.** Acrescentei o [teste do reate histórico real](./chamados/tests/test_emissao_reata_orfa.py:310), preservando os testes existentes.

O mutante x_2 remove a releitura em `app/chamados/services/disputa_emissao.py:499-500`. A falha esperada é `materializada_apos_reate=False` na comparação com a pergunta materializada no banco.

O caminho completo e a justificativa do RED estão em [r.md](./r.md:1).

Sintaxe conferida por AST. Controle e RED pendentes de certificação pelo Code [nao verificado].

## 18/12 19:44 · sessao e5de2180c68a · PREVISTO-ZERADO-SEM-GUARDA · construtor · origem=Code

RESUMO: achado | proximo: Code certificar os 13 casos | onde: app/r.md:1

Entrega em [r.md](/home/ronald/wt-codex-previsto-zerado-sem-guarda-192330/app/r.md).

As 13 falhas têm causas na montagem dos casos ou em referências a funções antigas. As correções ficaram exclusivamente nos dois arquivos de testes. O relatório contém o censo e a justificativa individual. [nao verificado]

- **18 testes sem banco passaram.** `app/r.md:80`
- Dois mutantes preparados, omitindo a `saida` do aviso e da trilha separadamente. Ambos passaram por `git apply --check`. `app/r.md:42`, `:61`
- PostgreSQL, execução dos mutantes e certificação pelo Code [nao verificado].

## 18/12 19:43 · sessao a52eed4773e4 · PISTA-PESO · verificador · origem=Code

RESUMO: vermelho | proximo: corrigir o brief e o rito dos selos fechados | onde: CLAUDE.md:297-305

**A. Conferência**

- A condição do aval complementar procede. `estado` percorre todo o `runs` e exibe os últimos oito terminados. `x_4_servidor.sh:34-40`.
- O brief exagera o custo da fila. Entradas enfileiradas não executam `cat`, e a busca da vez pode terminar antecipadamente. `x_4_servidor.sh:37-38`, `x_5_roda.sh:13-22`.
- Conferem o limite individual de oito, as duas vagas atuais e a estimativa dividida por dois. `x_4_servidor.sh:15-23`, `x_5_roda.sh:25-35`, `bin/suite.sh:201-204,514-547`.
- Quatro cópias, tamanhos de 2632/3461 bytes, identidade por diff, ausência de credenciais, 5566 entradas, 1,7 GB e todas as medições das pistas são [nao verificado]. Isso não altera a decisão técnica.
- `RELATO:3` contém aviso de disco na cópia disponível. O registro das 19:07 está [nao verificado].

**B. Escopo**

- A divisão das entregas em x_2 respeita os dois avais. O item dos painéis continua obrigatório para fechar a obra. `x_2_texto_da_sessao.md:2-5`, `x_7_os_dois_avais.txt:1-2`.
- FIFO estrita, retenção de 200 terminados e reserva atômica cabem como decisões técnicas. A fila atual já expressa intenção de ordem de chegada, embora tenha brechas. `x_5_roda.sh:10-23`, `.claude/skills/paradas-e-avais/SKILL.md:40-47`.
- A estimativa deve considerar peso oito quando o cliente omite `--parallel`. O default local é quatro. `bin/suite.sh:191,665`, `x_4_servidor.sh:15`.

**C. Lei viva**

- **Bloqueio:** x_3 manda o opus aplicar a alteração do selo fechado. A cláusula vigente atribui essa construção ao Codex após o pouso do wrapper e disjuntor. `CLAUDE.md:297-305`, `bin/codex_pergunta.sh:293-303`.
- O censo perdeu outros selos que simulam o ping antigo, inclusive outro fechado. `bin/tests/test_suite_pista_c16.sh:89`, `bin/tests/test_suite_pouso_na_pista.sh:133`, `bin/tests/test_acorda.sh:60,386`.
- O corte consta em `app/docs/LEIS.md:557`. Seu registro correspondente no CORTES está [nao verificado].

**D. Pronto**

- Selo adversarial deve provar capacidade, FIFO, cancelamento, morte do executor, arquivo histórico e compatibilidade da rota. Deve cobrir também dois pedidos do mesmo SHA no mesmo segundo, pois atualmente compartilham o ID. `x_3_brief.md:29-39`, `x_4_servidor.sh:24-26`.
- Conferir a versão instalada nas duas pistas, testar timeout independente dos painéis e registrar as quatro medidas por pista, duas horas antes e duas depois. `x_7_os_dois_avais.txt:1`, `x_3_brief.md:23-26`. Resultados [nao verificado].

perguntas de lei: 0

## 18/12 19:43 · sessao 82bf65446916 · O317 · leitura · origem=Code

RESUMO: achado | proximo: medir o impacto causal na sombra pelas portas reais | onde: app/ponto/services/fechamento.py:2261

## 1. ALCANCE

**O risco apontado em x_1 é procedente pela leitura do código.** Uma alteração financeira da CCT pode confirmar entre a leitura dos insumos pela REGEN e a conferência do callback, mantendo iguais os dois insumos conferidos. `app/core/views_config.py:300-324`, `app/ponto/services/fechamento.py:636-645,963-993,2261-2264`.

A ocorrência em produção, sua frequência e o impacto financeiro resultante estão [nao verificado].

### 1.1. Caminho da supressão

1. `materializar_passivo_validado` chama `reparar`, que abre um atomic por par colaborador/competência. `app/chamados/management/commands/materializar_passivo_validado.py:104-114`, `app/chamados/services/passivo_validado.py:431-449`.
2. Para competência exportada, `_trabalhar_o_par` instala o mapa compartilhado de lavras nas instâncias dos colaboradores, planta as batidas e chama `regenerar_em_exportada`. `app/chamados/services/passivo_validado.py:534-550`.
3. A batida criada agenda o mensal em `on_commit`, levando a referência desse mapa. `app/ponto/registro_batida.py:222-229,255-277`, `app/ponto/services/fechamento.py:2282-2287`.
4. A REGEN recalcula o mensal e retrata a diária. Publica a chave somente quando houve lavra completa e os três campos da grade estão preenchidos. `app/ponto/portas/regen_exportada.py:284-306`.
5. Após o commit, o callback adquire Empresa e Colaborador, relê o cadastro, deriva a competência e confere a lavra. Se conferir, pula o recálculo. `app/ponto/services/fechamento.py:2242-2267,2314-2334`.

A chave contém exatamente estes fatos:

| Componente | Conteúdo | Fonte |
|---|---|---|
| Identidade | Empresa, colaborador, mês, ano | `app/ponto/services/fechamento.py:1566` |
| Janela | Datas inicial e final | `app/ponto/services/fechamento.py:640-642,1567` |
| Feriados | Lista ordenada de data, abrangência, UF e município, incluindo um dia de margem em cada ponta | `app/ponto/services/fechamento.py:627-645`, `app/ponto/janelas.py:9` |

A mesma REGEN baixa os pedidos duráveis que nasceram no seu próprio atomic e correspondem à chave lavrada. Pedidos independentes permanecem sujeitos ao consumidor financeiro. `app/ponto/portas/celula.py:1525-1545`, `app/chamados/reconciliador.py:1644-1659`.

### 1.2. Fronteira das travas

Há duas oportunidades distintas de interposição.

- **A — Durante o atomic da REGEN.** O plantio trava Colaborador, Disputa, Chamado e Pergunta. A trava do colaborador é `FOR NO KEY UPDATE`. A REGEN das células adquire também Empresa quando há cobrança viva no recorte. `app/chamados/services/materializacao.py:2367-2376`, `app/chamados/models.py:3239-3306`, `app/ponto/portas/celula.py:267-282`.
- **B — Depois do commit e antes da conferência.** As travas do ato já foram liberadas e o callback precisa adquiri-las novamente. Uma transação concorrente pode vencer essa aquisição. `app/chamados/models.py:3249`, `app/ponto/services/fechamento.py:2282-2287,2314-2334`.

A aquisição de Empresa durante a REGEN depende do caminho percorrido. O mensal possui aquisição explícita dessa trava no ramo da competência guardada. O callback serializado sempre adquire Empresa e Colaborador. `app/ponto/portas/celula.py:267-282`, `app/ponto/services/fechamento.py:1106-1138,2314-2334`.

### 1.3. Censo dos fatos e escritores

| Fato financeiro | Escritor e porta de produção | Possibilidade de interposição |
|---|---|---|
| CCT, cláusulas e vigência | Administração, `form_sindicato`, grava `Sindicato` e trilha. `app/core/views_config.py:260-347` | A e B. A escrita ocorre em linha própria, sem aquisição das travas do plantio. |
| Aplicação de CCT por empresa/praça | Administração, `form_aplicacao` → serviço de cadastro, ativação e desativação. `app/core/views_config.py:390-433`, `app/core/services/aplicacao_convencao.py:100-159` | A e B. O atomic trava a aplicação, permitindo concorrência com a lavra do colaborador. |
| Regime CLT/CCT e corte | Administração, `form_empresa` → `atualizar_empresa`. `app/colaboradores/views.py:540-579`, `app/colaboradores/services/estrutura.py:18-22` | A quando Empresa estiver livre. B mesmo quando a REGEN a tiver travado. O corte está coberto pela chave. O regime pode passar. |
| Janela de HE da empresa | Django admin e comando `aplicar_janela_he_total`. `app/colaboradores/admin.py:7-20`, `app/ponto/management/commands/aplicar_janela_he_total.py:115-146` | A condicional à trava da Empresa e B. |
| Template de escala | Wizard → `cadastro_tipo`, com propagação de células. Admin de escala usa a porta de futuras. `app/escala/views_wizard.py:108`, `app/escala/services/cadastro_tipo.py:309-383`, `app/escala/admin.py:27-28` | A depende das células e cobranças alcançadas. B possível. |
| Vínculo, vigência, tipo, posto e trabalho em feriado | Tela de vínculo → `executar_vinculo` e portas de alteração do vínculo. `app/colaboradores/views.py:428-478`, `app/colaboradores/services/vinculo.py:198-204,355-374,896-952` | A pode ocorrer nas escritas de vínculo sem trava comum, condicionado à propagação. B possível. |
| Cadastro do colaborador, admissão, desligamento e isenção | Tela de cadastro e isenção → serviços de `colaborador`. `app/colaboradores/views.py:183-184,1431-1463`, `app/colaboradores/services/colaborador.py:72-91,126-161` | B pelas portas que travam Colaborador. Mudança de empresa também altera a identidade da chave. |
| Praça e município do posto | `form_posto` → `atualizar_posto`, em atomic. `app/colaboradores/views.py:899-929`, `app/colaboradores/services/estrutura.py:53-79` | A possível quando a propagação não exige trava comum. B possível. |
| Ausência individual, inclusive abono e crédito parcial | Portas de lançamento, edição, aprovação e cancelamento. `app/ponto/views.py:2566-2616,2836-2841,2909-3016` | B. O serviço comum trava Empresa, Colaborador e a linha da ausência. `app/ponto/services/ausencia.py:75-102,437-448`. |
| Férias espelhadas em ausência | Agendamento, cancelamento e remarcação. `app/ferias/services.py:273-318,636-675`, `app/ponto/services/ausencia.py:1524-1591` | B possível. O espelho de férias tem exceção na aquisição das travas dos donos. A depende das travas tomadas pelas etapas seguintes. |
| Justificativa aprovada | DP individual e lote, `aprovar_justificativa_dp`. `app/ponto/views.py:1870-1915,1999-2004`, `app/ponto/services/justificativa.py:117-174,232-245` | B, pois adquire a trava do colaborador. |
| Catálogo de ausência, efeito, parcialidade e duração | `salvar_tipo_ausencia` → `gravar_tipo_ausencia`. `app/ponto/views_tipos_ausencia.py:57-98`, `app/ponto/services/ausencia.py:1946-1960` | A e B. Grava cadastro global em linha própria. |
| Decisão de HE | Gestão de HE → `decidir_he` e revogação. `app/ponto/views.py:506-527`, `app/ponto/portas/he.py:151-250,460-550` | B, pois a porta trava o colaborador. |
| Folga e edição de célula | Plano de Folgas e portas da célula. `app/escala/views_plano_folgas.py:115-175,181-252`, `app/ponto/portas/celula.py:726-737` | B no Plano, que trava Empresa e Colaborador. Outros caminhos dependem das travas da edição. |
| Batida independente | API de batida → `registrar_batida`. `app/api/views.py:393-395,661-675`, `app/ponto/registro_batida.py:171-230` | A possível no INSERT em autocommit. B possível. A batida independente agenda seu próprio mensal. |

O uso observado dessas portas durante uma REGEN em produção está [nao verificado].

### 1.4. O que o mensal efetivamente lê

A apuração carrega batidas, células, vínculos, justificativas aprovadas, ausências que intersectam a janela, efeitos do catálogo, créditos parciais e a régua do motor de cada fatia. `app/ponto/services/fechamento.py:839-939,963-993,1260-1268`.

Há quatro distinções importantes:

- **CCT.** A régua depende de `Empresa.regime_trabalhista`, aplicação ativa, praça do vínculo do dia e vigência da convenção. A fábrica injeta os parâmetros efetivos de excedente, prorrogação noturna, hora reduzida e dobra de feriado. `app/core/regua_cct.py:230-274,298-381,428-489`.
- **Hora noturna.** A janela 22h–5h e o fator 60/52,5 são constantes. A prorrogação e o afastamento da hora reduzida são fatos efetivamente consumidos. O percentual cadastrado de adicional noturno integra a lista de campos sem leitor financeiro no motor. `app/ponto/motor_calculo_v2.py:44-46,1110-1112`, `app/core/regua_cct.py:73-88,460-479`.
- **Parâmetro global.** `ParametroSistema.regua_cct_ativa` é lido pela fábrica. A tela antiga de parâmetros recusa POST. Uma porta vigente de escrita desse switch está [nao verificado]. `app/core/regua_cct.py:428-455`, `app/core/views_config.py:442-501`.
- **Feriado local.** A lista global pode continuar idêntica e o feriado aplicável mudar pela alteração do município do posto do vínculo. O cálculo resolve esse alcance por dia. `app/core/feriados.py:124-167`, `app/ponto/services/fechamento.py:627-645,884-885`.

O relógio também alimenta a apuração de furo encerrado e turnos abertos. A assinatura atual não o considera. O efeito de cruzar esse limite durante o ato está [nao verificado]. `app/ponto/services/fechamento.py:488-501,850,1143,1273-1277`.

## 2. CONSEQUÊNCIA

### 2.1. Recálculo próprio por fato

| Fato que pode passar | Entrega financeira posterior |
|---|---|
| CCT e aplicação de convenção | As portas gravam cadastro e trilha, sem agendamento financeiro próprio. O gravado pode permanecer velho até um evento independente ou recálculo manual. `app/core/views_config.py:323-346`, `app/core/services/aplicacao_convencao.py:100-159` |
| Regime de empresa, corte e janela de HE | A edição normal salva a empresa. O comando específico de janela HE chama o recálculo da competência indicada. Para a edição normal, prazo de correção [nao verificado]. `app/colaboradores/services/estrutura.py:18-22`, `app/ponto/management/commands/aplicar_janela_he_total.py:115-146` |
| Template da escala | A propagação em frota invalida a projeção das competências tocadas. A invalidação escreve `derivado_em=NULL`, deixando os valores financeiros gravados. `app/escala/services/cadastro_tipo.py:334-373`, `app/ponto/portas/celula.py:118-132`, `app/ponto/services/fechamento.py:2028-2073` |
| Vínculo | A regeneração normal agenda o mensal dos dias tocados, diretamente após commit ou por pedido durável. A competência exportada possui veto próprio na REGEN ordinária. `app/ponto/portas/celula.py:151-158,410-421,567-581,611-626` |
| Município do posto | Regera o dia de hoje e futuras existentes. Os dias tocados podem provocar seu recálculo próprio. A troca somente de praça não aciona esse evento. `app/colaboradores/services/estrutura.py:53-79`, `app/colaboradores/services/vinculo.py:962-999`, `app/ponto/portas/celula.py:609-626` |
| Cadastro pessoal e isenção | O escritor grava cadastro. O evento de isenção silencia chamados. Recálculo financeiro obrigatório dessas alterações [nao verificado]. `app/colaboradores/services/colaborador.py:126-161`, `app/chamados/signals.py:302-313` |
| Ausência, férias e justificativa | Invalidam a projeção. A relavra da célula pode agendar o mensal quando os campos financeiros mudam. Uma nova batida materializada também entrega evento próprio. `app/ponto/services/ausencia.py:192-233,1285,1524-1591`, `app/ponto/services/justificativa.py:218-245`, `app/ponto/portas/celula.py:1563-1577` |
| Catálogo de ausência | A escrita invalida o cache do processo. O cache tem TTL de 60 segundos. A expiração muda a leitura futura, enquanto o mensal gravado pode permanecer velho. `app/ponto/models.py:1281-1284`, `app/ponto/catalogo/ausencias.py:241-281` |
| Decisão HE | Agenda mensal próprio em `on_commit`. A revogação possui recálculo no atomic do ato. `app/ponto/portas/he.py:249-251,547-550` |
| Folga corrigida pelo Plano | A própria porta conclui o recálculo, com tratamento da competência guardada e Pauta DP. `app/escala/views_plano_folgas.py:175,252`, `app/escala/folgas.py:794-856` |
| Batida independente | Agenda callback próprio, sem compartilhar a prova da REGEN de outro ato. `app/ponto/registro_batida.py:267-277` |

O prazo dos callbacks é o próprio pós-commit. O consumidor durável está declarado para execução a cada minuto. O tempo real de espera, execução e recuperação de falhas está [nao verificado]. `app/ponto/services/fechamento.py:2282-2288`, `app/config/crons.py:429`, `app/chamados/reconciliador.py:1644-1659`.

O recálculo integral da folha possui porta manual e comando. O pré-fechamento diário produz pauta de bloqueios, e o contador de projeções vencidas detecta invalidações. Nenhum deles garante uma relavra periódica de todo mensal desatualizado. `app/config/crons.py:1239-1269`, `app/folha/management/commands/pre_fechamento.py:3-14`.

### 2.2. Consequência concreta da CCT

O R13 do HEAD especifica o seguinte cenário:

- Antes da alteração, 10,29 horas noturnas.
- Depois da edição real da CCT, o motor já lê a regra nova e o mensal continua com 10,29 horas.
- O consumidor do pedido já baixado entrega somente a etapa da célula.
- Um novo pedido independente leva o mensal a 8 horas.

Fonte: `app/chamados/tests/test_o317_b1_lavra_unica.py:669-712`.

São aproximadamente **137 minutos de diferença na fixture**. O teste edita a CCT após o commit que executou a lavra única. A interposição precisa entre lavra e callback ainda carece de RED próprio. `app/chamados/tests/test_o317_b1_lavra_unica.py:651-690`.

Por construção, essa mesma edição interposta antes do callback satisfaz a conferência de janela e feriados. A consequência dedutível é o mensal permanecer com a régua anterior. `app/core/views_config.py:323-324`, `app/ponto/services/fechamento.py:636-645,2261-2264`.

**O erro pode ficar em silêncio financeiro.** A supressão executa `continue` antes da lavra e da sua geração de pauta. A edição da CCT registra trilha cadastral. `app/ponto/services/fechamento.py:2259-2279`, `app/core/views_config.py:323-324`.

### 2.3. Aberta e exportada

| Estado | Consequência |
|---|---|
| Aberta | O mapa da fatia 1/2 não é instalado nesse fluxo. Pode existir defasagem comum por alteração de cadastro sem recálculo próprio. `app/chamados/services/passivo_validado.py:534-545`, `app/ponto/services/fechamento.py:2028-2048` |
| Exportada fora da guarda | A corrida estudada alcança esta classe. Uma relavra posterior pode corrigir o gravado e publicar Pauta DP se houver diferença. `app/ponto/services/fechamento.py:613-625,1186-1199,1559-1561` |
| Exportada guardada | A guarda vigente no código é 09/2026, nas empresas que exportaram. Sem lavra efetiva, a REGEN não publica a prova que permite a supressão. `app/ponto/services/fechamento.py:39-54,855-856,1932-1944`, `app/ponto/portas/regen_exportada.py:300-306` |

Há uma rede adicional no ato do TXT. A porta deriva as rubricas pela apuração em memória e usa o gravado para a informação de turnos abertos do carimbo. Assim, mensal desatualizado, TXT incorreto e pagamento incorreto exigem medidas distintas. A ocorrência destas duas últimas consequências está [nao verificado]. `app/folha/views.py:176-188,234-238`.

## 3. FREQUÊNCIA

**A trilha disponível é insuficiente para contar historicamente essa corrida.**

| Modelo | Campo disponível | Limite da prova |
|---|---|---|
| `LogAuditoria` da REGEN | `acao='regen_em_exportada'`, `objeto_id` do colaborador, `criado_em`, competência na descrição, hashes, campos, régua e vínculos nos JSONs | Registra o ato após a lavra, dentro do atomic. Falta o instante da leitura de cada insumo, do commit e da conferência. `app/ponto/portas/regen_exportada.py:271-328`, `app/core/models.py:285-316` |
| `LogAuditoria` de CCT e aplicação | Valores anteriores/posteriores e `criado_em` | Permite localizar alterações auditadas. O timestamp é o da criação da trilha. A auditoria é best-effort. `app/core/views_config.py:235-257,323-343`, `app/core/services/aplicacao_convencao.py:84-97,100-156`, `app/core/observ.py:128-153` |
| Empresa | Cadastro atual | A porta normal salva a instância sem trilha própria dos campos anteriores. `app/colaboradores/services/estrutura.py:18-22` |
| `EventoCelula` | `criado_em`, `recalculado_em`, `processado_em`, `pedido_recalculo`, colaborador e data | Há representante por competência. A baixa da REGEN usa o relógio da borda do ato. Eventos processados são eliminados após sete dias. `app/escala/models.py:2018-2035`, `app/ponto/portas/celula.py:1525-1545`, `app/chamados/reconciliador.py:1434,1631` |
| `DiaPago` | `versao_motor`, `versao_dna`, `lavrado_em` | Foto substituída pela lavra seguinte. A trilha da REGEN guarda distribuição de réguas e máximo de `lavrado_em`. `app/ponto/models.py:378-385`, `app/ponto/services/dia_pago.py:394-395`, `app/folha/porta_export.py:286-293` |
| `CelulaDia` e trilha de regeneração de vínculo | `regenerada_em`, `editada_em`, intervalo solicitado | O intervalo descreve dias do cadastro que o ato alcançou. Falta a janela temporal do callback financeiro. `app/escala/models.py:1876-1890`, `app/escala/services/regeneracao.py:37-127` |

A decisão de suprimir o callback não gera registro individual. Portanto, uma junção de logs por proximidade de horário contaria candidatos, com falsos positivos e falsos negativos desconhecidos. `app/ponto/services/fechamento.py:2261-2264`.

### Medida na sombra

A medida responderia ao efeito causal e ao universo potencialmente atingido mediante:

1. Reprodução da REGEN pela porta real, com relógio controlado e interposição de um commit pela porta real de cada alteração identificada. O helper de R10/R11 já oferece referência para interpor alterações antes do callback. `app/chamados/tests/test_o317_b1_lavra_unica.py:473-508`.
2. Comparação do gravado após a supressão com a apuração devida pela função real `recalcular_fechamento_mes(somente_leitura=True, calcular_devido=True)`. Para as diárias, comparação das fotografias da lavra real em base descartável. `app/ponto/services/fechamento.py:649-679`.
3. Resultado por competência, causa, colaboradores distintos, dias e minutos por rubrica. Validação do filtro causal no universo inteiro e na competência anterior. `app/docs/CORTES.md:717,724`.

Para responder à **frequência histórica real**, ainda faltam os instantes correlacionados da leitura do fato, do commit da alteração e da conferência da mesma REGEN. Esses dados permanecem [nao verificado]. [nao verificado]

Por essa razão, não cabe fornecer uma sonda Python que apresente contagens causais históricas.

## 4. ENTRADA-DE-OBRA — PARADA 3

### Já faz?

**Parcialmente.** A conferência existente cobre alteração da janela e do calendário global. Existe uma lacuna demonstrável na conferência da régua financeira da CCT. `app/ponto/services/fechamento.py:627-645`, `app/chamados/tests/test_o317_b1_lavra_unica.py:509-558,669-712`.

### Quanto afeta?

| Competência | Pares da sonda fornecida | Colabs diferentes entre duas lavras consecutivas | Colabs afetados pela corrida |
|---|---:|---:|---|
| 10/2026 | 697 | 0 | [nao verificado] |
| 11/2026 | 653 | 0 | [nao verificado] |
| 12/2026 | 602 | 0 | [nao verificado] |

Fonte dos pares: anexo `x_1_decide_f2.md`, seção 1, citando `x_1_medida.txt:4-7`.

A sonda mede estabilidade consecutiva. Seus 1.952 pares não estabelecem o impacto da alteração concorrente.

### Cabe na origem?

**Sim, caso a medida autorize a cura.** O menor sítio é o contrato existente entre a publicação de `lavras_completas` e `_insumos_da_lavra_conferem`. `app/ponto/services/fechamento.py:636-645,1563-1568`.

Para CCT, o escritor já produz a impressão dos quatro parâmetros efetivos por fatia e por dia. A conferência pode aproveitar essa representação e a mesma resolução de vínculo, fatia e motor, incluindo a fatia órfã. `app/core/regua_cct.py:396-425`, `app/ponto/services/fechamento.py:327-348,1000-1003,1055-1067`.

O RED mínimo é combinar a fixture noturna de R13 com a interposição de R10/R11:

- Executar `materializar_passivo_validado` pela porta real.
- Após a leitura da régua pela REGEN, confirmar o POST de `editar_sindicato` antes da conferê

[truncado em 20000 de 21348 caracteres]

## 18/12 19:42 · sessao 5786c2880856 · PISTA-PESO · verificador · origem=Code

RESUMO: vermelho | proximo: corrigir o brief e reconferir | onde: bin/tests/test_suite_pista_c16.sh:89

**A. Conferência**

- Confirmados o limite individual 8, as duas vagas atuais, a divisão da espera por dois e a varredura integral de `runs`. `bin/suite.sh:201-204,514-546`, `x_5_roda.sh:11-35`.
- O `estado` abre dois processos por entrada terminada ou iniciada e um por entrada na fila. O x_2 confirma corretamente a varredura integral. `x_4_servidor.sh:34-40`.
- Carga 30, 10 núcleos, fila 29–32, memória, tempos de 32/13 s, falso zero, 5566 entradas, 1,7 GB, tamanhos 2632/3461 e igualdade dos arquivos instalados [nao verificado]. Isso não altera a necessidade da cura demonstrada pelo código.
- O corte consta em `app/docs/LEIS.md:557`. Seu registro literal no CORTES e a coleta anterior [nao verificado].

**B. Escopo**

- FIFO, retenção, versionamento dos dois scripts e entrega separada dos painéis cabem nos dois avais. A FIFO preserva a intenção da fila existente. `x_7_os_dois_avais.txt:1-2`, `x_5_roda.sh:10-23`.
- **Divergência:** o brief prevê corrigir somente um selo antigo. Há outros três simulando ping sem os campos obrigatórios. O C16 também contém um mutante ancorado na divisão por dois. `bin/tests/test_acorda.sh:386`, `bin/tests/test_suite_pouso_na_pista.sh:133`, `bin/tests/test_suite_pista_c16.sh:89,365`.
- A liberação por morte do dono precisa garantir o encerramento efetivo da execução Docker. A morte do lançador, isoladamente, não comprova isso. `x_3_brief.md:19`, `x_5_roda.sh:58-73`.

**C. Lei viva**

- A obra cabe na LEI-AKITA 6. A cura na origem e o escopo estão amparados. `CLAUDE.md:11-25,30-31`.
- O veto do wrapper confere. Para os selos fechados entregues ao Codex em obra nova, permanece o pré-requisito do pouso da PETREA. Corrigir o encaminhamento previsto no brief. `bin/codex_pergunta.sh:293-303`, `CLAUDE.md:297-305`.
- O contrato do instrumento consta no brief. Seu registro obrigatório no RELATO está [nao verificado]. `app/docs/PISTA.md:174-179`.

**D. Pronto**

Verificável pelo selo de concorrência, FIFO, cancelamento, morte do executor, retenção e rota, pelos selos consumidores atualizados, pela conferência dos hashes instalados e pelo teste de timeout independente dos painéis. Fechamento com as quatro medidas por pista, duas horas antes e depois, registradas no RELATO. `x_3_brief.md:29-42`, `x_7_os_dois_avais.txt:1`. Resultados posteriores [nao verificado]. [nao verificado]

**perguntas de lei: 0** — as pendências são técnicas, resolvíveis pela lei existente. `CLAUDE.md:199-203`, `.claude/skills/paradas-e-avais/SKILL.md:40-46`.

## 18/12 19:41 · sessao 139c1476bd11 · - · - · origem=Ronald (tmux)

- **CCT, AplicaçãoConvenção, regime e corte da empresa:** portas de cadastro escrevem sem solicitar relavra própria. CCT e aplicação têm linhas próprias, enquanto a escrita da empresa disputa a trava de Empresa quando adquirida. `app/core/views_config.py:260-346,390-420`, `app/core/services/aplicacao_convencao.py:100-157`, `app/colaboradores/services/estrutura.py:18-22`.
- **Ausência e justificativa:** travam o colaborador, invalidam a projeção e podem acordar recálculo pelo cartório/célula ou pela criação de batida. Sem mudança de célula ou batida, não há correção financeira garantida. `app/ponto/services/ausencia.py:75-102,192-233`, `app/ponto/services/justificativa.py:117-174,232-245`, `app/ponto/portas/celula.py:1567-1577`.
- **Tipo de ausência:** cadastro global pode confirmar durante a REGEN. O cache local tem TTL de 60 segundos e sua invalidação não relavra o mensal. `app/ponto/views_tipos_ausencia.py:57-94`, `app/ponto/services/ausencia.py:1953-1959`, `app/ponto/catalogo/ausencias.py:241-281`, `app/ponto/models.py:1281-1284`.
- **Template:** regeneração dos vínculos ativos e futuras, com invalidação do carimbo das competências abertas tocadas. O recálculo depende de evento posterior ou ação do DP. `app/escala/services/cadastro_tipo.py:309-373`, `app/ponto/portas/celula.py:118-132`.
- **Vínculo:** regeneração e mensais dos dias efetivamente tocados, com guarda de exportadas na regeneração ordinária. A trava de Empresa/Colaborador dentro da REGEN de células depende de cobrança viva. `app/colaboradores/services/vinculo.py:198-204,355-374`, `app/ponto/portas/celula.py:151-158,267-282,567-581`.
- **Folgas:** Plano de Folgas confirmado trava Empresa, Colaborador e vínculo, recalcula no próprio atomic. A competência guardada recebe cálculo devido em leitura e pauta. `app/escala/views_plano_folgas.py:115-175,181-252`, `app/escala/folgas.py:794-848`.
- **HE:** decisão humana trava Colaborador e agenda recálculo independente. A revogação relavra no ato. A recusa automática de ponta pequena preserva os valores previstos. `app/ponto/portas/he.py:151-167,214-251,336-339,549-550`.
- **Batida independente:** agenda callback próprio após gravar a marca, sem compartilhar o dicionário da REGEN de outro ato. `app/ponto/registro_batida.py:221-229,267-277`.
- **Cadastro do posto:** mudança de município regenera hoje e futuras, com mensal dos dias tocados. Alteração de praça sem troca de município não dispara esse caminho. `app/colaboradores/services/estrutura.py:53-79`, `app/colaboradores/services/vinculo.py:962-999`.

O cron de consumo durável está declarado a cada minuto. A efetiva latência de correção em produção está [nao verificado]. O comando de recálculo mensal não tem cron. O contador de projeções vencidas apenas alarma e recorta, por padrão, a competência corrente. `app/config/crons.py:429,1239-1269`.

Nenhum arquivo foi alterado.

_4494 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
