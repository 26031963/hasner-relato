# CODEX-ESTADO

> Ultima resposta processada: **18/12/2026 22:28** · publicado em **18/12/2026 22:28** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 18/12 22:28 · sessao 7d2ee756ac8f · - · - · origem=Ronald (tmux)

**A classe existe na cópia.** O corpo persistente recebe diretamente respostas antigas, inclusive erros, sem testemunha da abertura. Ambas as cascas incluem a autoridade comum. `app/templates/core/_drawer_generico.html:12-39,74-86`; `app/templates/base.html:403`; `app/templates/base_app.html:154`.

- **Folha:** Raio-X captura o trio, mas os três seletores apenas atualizam a prévia. Fechar e invalidar a abertura ao mudar o trio. `app/templates/folha/index.html:25-33,84-117`.
- **Postos:** linha B fica ativa, enquanto o POST anterior pode reinjetar o painel A. O POST realmente grava vínculo/desvínculo e retorna o painel daquele posto. `app/templates/colaboradores/postos.html:62-65,94-101,129-136`; `app/colaboradores/views.py:650-667,693-744`.
- **Mapas:** três aberturas escrevem título e corpo diretamente. Também há callbacks que utilizam IDs ou instâncias globais. Migrar abertura e callbacks para a identidade comum. `app/templates/chamados/fio_colaborador.html:311-337`; `app/templates/chamados/painel_gestao.html:605-643`; `app/static/js/geo-colab-map.js:33-89`.
- **Arquivados:** buscas reinjetam respostas no corpo global. A ativação dos scripts inline no fluxo inicial permanece [nao verificado]. `app/templates/chamados/partials/_busca_arquivados.html:22,64-72`; `app/templates/chamados/partials/_meus_arquivados.html:19,45-52`.
- **Leitores:** restauração do calendário, eventos de conteúdo e posição, popover. Abas internas capturam contêiner próprio. `app/templates/core/_drawer_generico.html:98-120,129-184`; `app/templates/core/_posicao_volta.html:144-164`; `app/static/js/popover-acao.js:40,174`.

**Menor cura proposta:** aplicar x₃, centralizar abertura e escrita protegida, prender alvos HTMX à abertura de origem e fechar na troca do trio. O padrão de alvo interno já existe. `app/templates/chamados/partials/_lote_preview.html:21`; `app/templates/holerite/_lote_progresso.html:120-121`.

RED com respostas adversariais, POST efetivo no banco de teste em Postos, troca de recorte pendente e carregado, mapa entre duas aberturas, busca arquivada nas duas cascas. Execução dessas provas [nao verificado]. [nao verificado]

## 18/12 22:28 · sessao da473958f000 · PISTA-PESO · verificador · origem=Code

RESUMO: bloqueia 5 | fila 7 | proximo: corrigir termino, lancamento e recuperacao | onde: bin/pista.sh:318

## BLOQUEIO

### B1. Uma suíte concluída ainda pode virar cancelada [nao verificado]

**Parcialmente corrigido.** A persistência de `resultado` protege o rc contra falhas posteriores de inspect, remoção e limpeza. Resta um intercalamento anterior à coleta. `bin/pista.sh:277-316`

1. A suíte termina e o container fica em estado `exited`. [nao verificado]
2. O executor morre antes de gravar `coleta`.
3. A recuperação encontra o container terminado, mas não consulta seu resultado porque falta a marca `coleta`.
4. Remove o container, limpa os bancos e publica 130.
   
Esse caminho decorre de `bin/pista_roda.sh:151-160` e `bin/pista.sh:318-358,369-383`.

O cancelamento explícito também pode destruir o resultado de um container já terminado, pois grava `cancelando` antes de consultar seu estado. `bin/pista.sh:670-672`

**Correção mínima:** recuperar o resultado de todo container comprovadamente terminado antes de decidir seu cancelamento. Acrescentar RED com morte entre o término da suíte e a gravação de `coleta`. [nao verificado]

### B2. Uma falha definitiva de lançamento pode prender a pista indefinidamente

A cura de F1 introduziu uma condição sem saída.

O executor grava `lancamento`, mas qualquer retorno não zero de `docker run` vira lançamento inconclusivo. Mesmo quando o Docker rejeita definitivamente o comando e nenhuma criação acontece, a recuperação exige que apareça um container para prosseguir. `bin/pista_roda.sh:136-149`, `bin/pista.sh:331-335`

O peso permanece reservado, o cancela sempre falha e a FIFO pode ficar permanentemente parada. O selo atual só exercita a variante em que o container aparece posteriormente. `bin/tests/test_pista_admissao.sh:634-655`

Inclusive uma interrupção do executor entre a gravação de `lancamento` e a chamada ao Docker produz essa condição.

**Correção mínima:** distinguir rejeição definitiva, lançamento ainda em processamento e lançamento comprovadamente concluído. Garantir resolução recuperável de cada estado.

### B3. Uma operação por job pode nunca liberar suas travas

A preparação executa SSH, inspeção de imagem, carga, consulta ao PostgreSQL e Git sem timeout, transmitindo aos subprocessos os descritores de `.operacao` e `.prepara`. `bin/pista_roda.sh:38-44,53-95`

Se um desses subprocessos permanecer bloqueado:

- A morte do executor pode deixar ambas as travas ocupadas.
- A recuperação automática pula o job.
- O cancelamento explícito espera indefinidamente.
- Outros executores podem reservar peso e ficar esperando `.prepara`.

`bin/pista.sh:404-425,660-661`, `bin/pista_roda.sh:116-128`

**Correção mínima:** estabelecer prazo e encerramento verificável para as operações de preparação, inclusive seus descendentes. Cobrir morte do executor durante `git worktree add` e durante a transferência da imagem.

### B4. O cancelamento ainda permite lançamento posterior ao pedido

Intercalamento diretamente reproduzível pela porta:

1. O executor grava `lancamento` e é suspenso antes de chamar Docker.
2. `cancela` registra o pedido, mas deixa de gravar `cancelando` justamente porque existe `lancamento`.
3. O executor volta a executar e cria o container.
4. Somente depois o cancela adquire `.operacao`.

`bin/pista_roda.sh:132-149`, `bin/pista.sh:652-672`

Isso contraria a decisão 12. O selo de cancelamento anterior ao lançamento suspende a preparação em um ponto anterior a essa janela. `bin/tests/test_pista_admissao.sh:519-554,657-668`

**Correção mínima:** coordenar a autorização efetiva de lançamento com a publicação do cancelamento e resolver separadamente operações já recebidas pelo daemon.

### B5. A coleta do log perdeu tratamento de falhas

O predecessor capturava diretamente stdout e stderr do `docker run`. O novo executor chama `docker logs -f`, ignora seu retorno e prossegue para publicar o resultado. `x_7_roda_atual.sh:58-64`, `bin/pista_roda.sh:151-160`

Uma falha de coleta pode produzir rc 0 com log incompleto, impedindo a certificação de uma suíte realmente verde. `bin/pista.sh:308-316`, `bin/pista_certifica.sh:48-111`

**Correção mínima:** comprovar a coleta íntegra antes de remover a fonte do log, permitindo nova coleta quando houver falha.

## FILA

1. **Retenção e resposta do cancela.** Entre `conclui_limpeza` e a impressão da resposta, outro arquivador pode mover a pasta. O cancela lê o caminho antigo e imprime `ja terminou rc=` vazio. Uma morte depois de publicar rc e antes de arquivar também deixa recibo terminal fora da retenção até outro `estado`. Capturar o rc sob exclusão e assegurar retomada da retenção. `bin/pista.sh:369-383,457-483,672-675`

2. **Permissões da cópia e helper órfão.** O cancelamento depende de remoção pelo usuário do host. O predecessor usava o container auxiliar para remover arquivos produzidos pela suíte. Se a remoção pelo host for permanentemente recusada, repetir cancela conserva a reserva. O helper normal também pode exceder o timeout sem comprovação de sua saída no daemon. Permissões e comportamento efetivos nas pistas [nao verificado]. `x_7_roda_atual.sh:71-73`, `bin/pista.sh:245-275`

3. **Capacidade variável e recuperação repetida.** Uma capacidade reduzida depois do `nproc` pode invalidar a admissão. Um peso já aceito pode tornar-se impossível e segurar a fila. Recuperadores também são relançados a cada consulta elegível, sem intervalo próprio de repetição. Tratar mudanças de capacidade e limitar novas tentativas por job. `bin/pista.sh:177-184,404-448`, `bin/pista_roda.sh:115-123`

4. **Consumidores do pouso B.** O cliente atual aceita a gramática ampliada, mas continua decidindo por duas vagas e desconhece o cancelamento. A adaptação pertence ao pouso B. `bin/suite.sh:501-547,685-748`

5. **Drenagem.** A identificação por `/proc` continua sujeita a mudanças entre observações e considera somente processos do UID do instalador. Executar a instalação com outro UID e o HOME da pista pode deixar produtores legados invisíveis. A configuração administrativa real [nao verificado]. Exigir a identidade correta e comprovar a barreira com o predecessor real. `bin/pista.sh:696-781`

6. **Selo.** Ainda há lacunas de intercalamento, prazos curtos e identificação inicial por PID, detalhadas abaixo. `bin/tests/test_pista_admissao.sh:203-239,597-655`

7. **Auditoria.** Uma morte depois da trilha de conclusão e antes da publicação do rc permite repetir o registro de conclusão. Tornar a conclusão auditável idempotente. A identidade individual do solicitante SSH [nao verificado]. `bin/pista.sh:362-383,633`

## 0. Reavaliação do laudo anterior

| Achado de x_9 | Situação | Evidência |
|---|---|---|
| B1 — resultado convertido em cancelamento | Parcial | Resultado persistido, mas resta a janela anterior à coleta. `bin/pista.sh:277-344` |
| B2 — Docker sob admissão | Fechou | Operações demoradas passaram à exclusão por job. `bin/pista_roda.sh:126-160` |
| B3 — espera legada impede recuperação | Fechou | Produtores são drenados antes de aguardar os leitores. `bin/pista.sh:735-781` |
| B4 — cópias abandonadas | Parcial | Remoção e retomada implementadas. Garantia dependente das permissões do host. `bin/pista.sh:245-275` |
| F1 — lançamento inconclusivo | Parcial | Conserva a reserva, mas pode conservá-la para sempre. `bin/pista.sh:331-335` |
| F2 — progresso da fila | Parcial | `nproc` ganhou timeout. Preparação continua sem prazo. `bin/pista.sh:177-184`, `bin/pista_roda.sh:38-95` |
| F3 — retenção na recuperação | Parcial | Recuperação chama arquivamento. Persistem as janelas descritas na fila 1. `bin/pista.sh:427-434,672-675` |
| F4 — consumidores | Parcial | Compatibilidade sintática comprovada por leitura. Semântica pendente do B. `bin/suite.sh:501-547,685-748` |
| F5 — drenagem | Parcial | Containers terminais são tratados. Barreira de processos permanece incompleta. `bin/pista.sh:696-781` |
| F6 — selo | Parcial | Eventos, resultados vermelhos e pidfd acrescentados. Restam fragilidades. `bin/tests/test_pista_admissao.sh:203-259,556-655` |
| F7 — auditoria e entrega | Parcial | Trilha anterior ao rc implementada. Mutantes apresentados em x_8. Execução efetiva [nao verificado]. `bin/pista.sh:369-383` |

## 1. Docker lento e recuperação em segundo plano

Não encontrei chamada de Docker, Git ou limpeza de worktree executada com `.admissao` tomada. `bin/pista.sh:245-358,404-425`, `bin/pista_roda.sh:53-95,126-160`

A recuperação passa o descritor de `.operacao` ao filho, impedindo duas recuperações simultâneas do mesmo job enquanto a exclusão permanecer válida. Os recuperadores são destacados, sem supervisor ou limite global de quantidade. `bin/pista.sh:404-434`

O selo exercita ping e estado diante de três donos mortos e Docker lento, mas deixa de exercitar `pede` durante a demora. `bin/tests/test_pista_admissao.sh:597-631`

**Prazo de 30 segundos nas pistas:** [nao verificado]. O estado ainda aguarda `.arquivo` e pode percorrer o histórico inteiro durante o fechamento. `bin/pista.sh:457-483,541-559`

## 2. As 12 decisões

| Decisão | Julgamento | Evidência |
|---|---|---|
| 1. Admissão por peso | Cumprida | Peso persistido, default 8, admissão por soma. `bin/pista.sh:437-448,486-539` |
| 2. FIFO | Parcial | Ordem persistida, mas existem condições de bloqueio permanente. `bin/pista.sh:141-160,437-448` |
| 3. Reserva | Parcial | Exclusão correta para capacidade constante. Lançamento incerto pode prender a reserva. `bin/pista.sh:331-335,437-448` |
| 4. Instalação e volta | Parcial | Fechamento, hashes e restauração implementados. Drenagem ainda incompleta. `bin/pista.sh:696-838` |
| 5. Retenção | Parcial | 200 visíveis, consultas aos dois diretórios. Restam janelas de recuperação. `bin/pista.sh:91-98,427-483` |
| 6. Custo por entrada | Cumprida | Índice de ativos e leitura em Python. `bin/pista.sh:105-160,541-559` |
| 7. Protocolo | Parcial | Gramática preservada em geral. Perda de resultado e de log comprometem o recibo. `bin/pista.sh:290-358`, `bin/pista_roda.sh:153` |
| 8. Cliente fora do A | Cumprida por leitura | O selo utiliza `_rp_estima` atual. `bin/tests/test_pista_admissao.sh:729-757` |
| 9. Porta e credenciais | Cumprida | Caracteres e verbos delimitados. Credenciais permanecem no host. `bin/pista.sh:612-678`, `bin/pista_roda.sh:137-147` |
| 10. ID exclusivo | Cumprida | Colisões verificadas nos dois diretórios sob exclusão. `bin/pista.sh:503-539` |
| 11. Contrato operacional | Parcial | Instrumento e limite implementados. RELATO, medições e certificação efetiva [nao verificado]. `bin/pista.sh:437-448,612-627` |
| 12. Cancela | Parcial | SQL delimitado e retomada implementados. Permanecem B1, B3 e B4 deste laudo. `bin/pista.sh:318-395,632-675` |

Com `nproc` constante, pelo par novo e índice íntegro, não encontrei intercalamento que produza reserva acima da capacidade ou ultrapassagem da FIFO após a publicação do pedido. A ordem, a conferência da soma e a gravação de `inicio` estão serializadas. `bin/pista.sh:437-448,503-539`, `bin/pista_roda.sh:115-123`

A fila pode travar permanentemente nas condições dos bloqueios B2 e B3.

## 3. Resultado e leitores

| Saída do servidor | Comportamento do consumidor atual |
|---|---|
| Verde com provas completas | Certifica pelas verificações existentes. `bin/pista_certifica.sh:48-119` |
| Vermelho com provas completas | Retorna 1. `bin/suite.sh:799-802` |
| Cancelado, rc 130 | Tenta recolher recibo até três vezes e termina como infraestrutura 71. `bin/suite.sh:688-748` |
| Abandono por infraestrutura, rc 130 | Recebe o mesmo tratamento do cancelamento explícito. `bin/pista.sh:379-380,578-580`, `bin/suite.sh:741-748` |
| Suíte que retorna 130 | Grava `resultado=130`, publica rc 1. Sem prova de vermelho, o pouso trata como infraestrutura. O recorte pode devolver 1 mesmo sem essa prova. `bin/pista.sh:293-296`, `bin/suite.sh:799-809` |
| Falha de inspect | Conserva o rc e publica `oom=1`. Certificador recusa a prova. `bin/pista.sh:301-316`, `bin/pista_certifica.sh:70-79` |

A divergência entre `resultado=130` e `rc=1` é deliberada no código. Sua semântica precisa ser considerada pelo consumidor.

Não encontrei caminho que publique cancelamento concluído em 130 e posteriormente o converta em verde. A autorização do executor verifica `rc` e `cancelando`. `bin/pista_roda.sh:33-36,133-136,155-159`

O leitor de impacto aceita somente 0 ou 1 no TSV. A adaptação do escritor desse registro [nao verificado]. `bin/suite_impacto_estado.py:48-56`

## 4. Cancela e bancos

**Delimitação correta.** O SQL usa igualdade para `test_<id>` e expressão ancorada para `test_<id>_[0-9]+`. Nem um ID legado de sete caracteres alcança outro de oito pelo prefixo. `bin/pista.sh:31,91-98,350-357`

O `psql` recebe `"$POSTGRES_USER"` dentro de `pista_db`, sem senha no texto. Autenticação efetiva [nao verificado]. `bin/pista.sh:355-357`

O impedimento de nascimento posterior ao pedido de cancelamento permanece bloqueado conforme B4 deste laudo.

## 5. Instalação e volta

A drenagem reconhece Bash suspenso por argumento ou descritor do script antigo, `setsid` e `nohup` pelo caminho do executor, além de `docker logs` pelo argumento `pista_<id>`. `bin/pista.sh:696-747`

A dependência circular da espera legada foi corrigida. Containers terminais remanescentes também passaram a receber tratamento. `bin/pista.sh:751-781`

Ainda pode esperar indefinidamente por uma preparação bloqueada, um produtor suspenso ou um `docker logs` que nunca encerre. `bin/pista.sh:756-781`, `bin/pista_roda.sh:38-95,153`

A volta verifica colisões antes dos renames, devolve o histórico e restaura o executor antes da porta antiga. Dentro da exclusão prevista, preserva o histórico sem sobrescrever. `bin/pista.sh:816-838`

A cobertura integral dos produtores reais permanece [nao verificado].

## 6. Comparação com x_6/x_7

| Aspecto | Resultado |
|---|---|
| Variáveis, CPU, memória 6 GB, rede, montagens, argumentos Django | Preservados. `x_7_roda_atual.sh:58-63`, `bin/pista_roda.sh:137-147` |
| Shm e ulimits | Ambos usam os padrões do Docker. Mesmas referências acima. |
| Imagem | Melhora ao capturar e executar pelo ID sob `.prepara`. `bin/pista_roda.sh:84-87,146` |
| Limpeza normal | Passa a tentar Git antes do helper Docker. `x_7_roda_atual.sh:71-72`, `bin/pista.sh:245-275` |
| Log | Captura destacada por `docker logs -f`, com regressão B5. `bin/pista_roda.sh:151-153` |
| Diagnóstico de lançamento | Preserva stderr do erro, mas pode deixar o job indefinidamente sem recibo. `bin/pista_roda.sh:148-149,170-173` |
| SHA de sete caracteres | Novo pedido recusado. Consulta histórica preservada. `x_6_servidor_atual.sh:13-14`, `bin/pista.sh:31,486-489` |

## 7. Selo

Fragilidades restantes:

- `lancamento_incerto` sempre faz aparecer posteriormente o container. Falta exercitar rejeição definitiva e morte antes de entregar o comando ao Docker. `bin/tests/test_pista_admissao.sh:634-655`
- `docker_lento` verifica ping e estado, mas deixa de testar `pede` concorrente. `bin/tests/test_pista_admissao.sh:597-631`
- `remocao_falha` cobre falhas posteriores à coleta. Falta morte com container genuinamente terminado antes de `coleta`. `bin/tests/test_pista_admissao.sh:556-595`
- `morto` observa o nascimento do container sem exigir a gravação de `lancado` antes de matar o executor. A corrida corrigida em `retencao_recuperada` permanece possível nesse caso. `bin/tests/test_pista_admissao.sh:327-358,690-708`
- `mata` usa pidfd, mas abre o descritor pelo PID gravado sem conferir a identidade inicial. Se o PID já tiver sido reutilizado, pode atingir outro processo. `bin/tests/test_pista_admissao.sh:203-211`
- `encerra` melhorou a identificação pelo HOME, mas faz uma única varredura sem comprovar a saída de todos os descendentes. `bin/tests/test_pista_admissao.sh:213-230`
- Timeout de Docker de 2 s, `ate` de 8 s e comunicações de 5 s continuam sensíveis à carga. Frequência efetiva de oscilação [nao verificado]. `bin/tests/test_pista_admissao.sh:166-168,232-238,474`
- O predecessor simulado cobre suspensão e travas, mas ainda não reproduz o lançamento e a limpeza Docker do predecessor real. `bin/tests/test_pista_admissao.sh:760-809`, `x_7_roda_atual.sh:58-73`

## 8. Shell/Python, SSH e HOME

A estrutura dupla é compatível por inspeção com execução direta pelo shell e carregamento por `runpy`. O HOME é resolvido por `Path.home()`, e `SSH_ORIGINAL_COMMAND` continua selecionando o verbo remoto. As APIs utilizadas são compatíveis com Python 3.9. `bin/pista.sh:1-31,840-868`, `bin/pista_roda.sh:1-31`

A configuração efetiva do comando forçado, a versão de Python, o HOME e o suporte do kernel a pidfd nas pistas permanecem [nao verificado].

**Veredito: pouso A bloqueado pelos cinco achados.** Execução dos REDs, mutantes, certificação e APROVA-DIFF [nao verificado]. Revisão realizada exclusivamente por leitura. [nao verificado]

## 18/12 22:22 · sessao 882126a0545a · UI-SETAS-CLASSE · leitura · origem=Code

RESUMO: bloqueia 1 | proximo: REDUZIR ESCOPO e separar a concorrencia da gaveta generica | onde: app/templates/holerite/_lote_drawer.html:19

## 1. Origem dos dois bloqueios

Ambos são preexistentes, conforme a reconstrução da main pelo diff integral fornecido.

| Achado | Main | s16 | Comparação |
|---|---|---|---|
| 1 — Trocar competência com gaveta aberta | `app/templates/folha/index.html:25-33,80-110` | `app/templates/folha/index.html:30-38,91-129` | Melhor. O cabeçalho identifica a empresa, mas a troca ainda deixa a abertura vigente. |
| 2 — Postos reinjeta resposta antiga | `app/templates/colaboradores/postos.html:94-101,129-136` | Mesmas linhas, ausentes do diff x_3 | Igual no caminho do POST. |
| 2 — Holerites escreve no corpo global | `app/templates/holerite/_lote_drawer.html:17-19` | Mesmas linhas, ausentes do diff x_3 | Igual no caminho do POST. |

A cura de s15 melhorou a concorrência entre chamadas de `abrirDrawer` e o fechamento. A main escrevia incondicionalmente em `app/templates/core/_drawer_generico.html:26-39`. A s16 verifica a identidade da abertura em `app/templates/core/_drawer_generico.html:30-48,83-89`.

Identidade Git independente da main e do HEAD [nao verificado]. A comparação utiliza x_3 e x_5.

## 2. Aplicação do PRINCIPIO

| Critério de bloqueio | Bloqueio 1 | Bloqueio 2 |
|---|---|---|
| Dinheiro errado gravado | [nao verificado] | [nao verificado] |
| Competência exportada tocada | [nao verificado] | [nao verificado] |
| Corrupção ou mistura silenciosa | Fragmento identifica o recorte consultado. `app/folha/views.py:674-678` | Há risco de associação silenciosa entre a prévia apresentada e a publicação autorizada. `app/templates/holerite/_lote_progresso.html:35-37,119-127` |
| Ato sem volta | [nao verificado] | Publicação indevida consumada [nao verificado] |
| Regressão criada pela volta | Ausente no diff x_5 | Escritores preexistentes, ausentes do diff x_5 |
| Bug provado no caminho da fatia | Reprodução pelo teclado [nao verificado] | Reprodução concorrente [nao verificado] |
| Entrega obrigatória descumprida | O clique do aval está atendido. `app/folha/views.py:95-105` | Fora do item do aval. `x_4_item_do_aval.txt:1` |

**Julgo o primeiro como achado e mantenho o segundo como bloqueio por dúvida enquanto a gaveta compartilhada integrar o diff.** O PRINCIPIO determina expressamente esse tratamento. `CLAUDE.md:162-169`

### Holerites — correção importante do laudo s16

Existem dois caminhos diferentes.

- **Quadrinho da matriz.** A view vigente renderiza `matriz_dp.html`, cujo quadrinho abre `_drawer_modo_lote.html`. O POST tem alvo interno `#drawer-modo`, substituído quando outra abertura ocupa o corpo. `app/holerite/views.py:95-101,355-360`, `app/templates/holerite/matriz_dp.html:67`, `app/templates/holerite/_drawer_modo_lote.html:9-19`
- **+ Lote do histórico.** Este caminho realmente utiliza o corpo global como alvo. Fechar e iniciar outro lote na mesma página pode deixar uma resposta anterior atingir o novo formulário. `app/templates/holerite/historico_lotes.html:7`, `app/templates/holerite/_lote_drawer.html:17-19`

A combinação específica entre o formulário global e o quadrinho de outra empresa, descrita em x_2, permanece [nao verificado]. Existe ainda uma porta de erro que devolve o formulário global, relevante para a prova na matriz. `app/holerite/views.py:1584-1593,1716-1718`

**O que acontece se a prévia antiga de A ocupar a abertura de B?**

- A prévia mostra competência, contagens e exceções. O botão mostra quantos holerites serão publicados. A razão social do lote não integra o cabeçalho da prévia. `app/templates/holerite/_lote_progresso.html:35-49,107-127`
- O formulário envia `acao=publicar` e o `lote_id` de A. `app/templates/holerite/_lote_progresso.html:123-124`
- O POST recupera A pelo ID e dispara o job de publicação daquele lote. `app/holerite/views.py:1700-1715`
- O job utiliza o arquivo, formato e competência gravados em A. O motor grava os holerites dos colaboradores encontrados e identifica a empresa do documento pelo CNPJ impresso. `app/holerite/management/commands/processar_lote_holerite.py:86-94`, `app/holerite/motor.py:490-507`

Portanto, quem publica pode estar vendo o título da empresa B enquanto autoriza o lote A. A ocorrência efetiva desse cenário e seu impacto permanecem [nao verificado].

## 3. Bloqueio 1 — menor cura na origem

O aval exige que o clique Fechamento → Folha conserve empresa e competência. Esse caminho está atendido pelo código e possui testes correspondentes. `x_4_item_do_aval.txt:1`, `app/templates/base.html:345-356`, `app/folha/views.py:95-105`, `app/folha/tests/test_fechamento_para_folha.py:333-347`

A menor cura complementar cabe em **uma linha de alteração funcional**, no `hx-on:change` já existente, fechando a gaveta quando estiver aberta. O `fecharDrawer()` da s16 já invalida a resposta pendente. `app/templates/folha/index.html:92`, `app/templates/core/_drawer_generico.html:83-89`

Essa cura depende da proteção de identidade introduzida em s15. Sua execução pelo teclado e seus efeitos em outras aberturas da Folha [nao verificado].

## 4. Bloqueio 2 — classe própria

Nome canônico proposto **UI-GAVETA-ESCRITOR-UNICO**, pelo padrão Single Writer Principle. `app/docs/GLOSSARIO.md:12`, `CLAUDE.md:26-28`

O censo deve abranger:

- Autoridade da abertura e fechamento. `app/templates/core/_drawer_generico.html:12-48,83-89`
- Reinjeção de Postos. `app/templates/colaboradores/postos.html:94-101,129-136`
- Análise, progresso e publicação de Holerites. `app/templates/holerite/_lote_drawer.html:19`, `app/templates/holerite/_drawer_modo_lote.html:13-19`, `app/templates/holerite/_lote_progresso.html:7-9,119-127`
- Mapas e buscas de arquivados. `app/templates/chamados/fio_colaborador.html:313-318`, `app/templates/chamados/painel_gestao.html:607-612`, `app/static/js/geo-colab-map.js:33-44`, `app/templates/chamados/partials/_busca_arquivados.html:70`, `app/templates/chamados/partials/_meus_arquivados.html:50`
- As duas cascas. `app/templates/base.html:416`, `app/templates/base_app.html:154`

**Prova exigida:** duas aberturas distintas, respostas reais das views entregues em ordem adversarial, POST efetivo no banco de teste e conferência da identidade apresentada e gravada. A resposta superada deve perder o direito de modificar a abertura vigente. `CLAUDE.md:23-25,164-173` [nao verificado]

Quantidade de colaboradores e lotes afetados em produção [nao verificado]. O registro da classe é cabível. Sua abertura como obra independente deve cumprir ENTRADA-DE-OBRA. `CLAUDE.md:233-238`

## 5. Decisão pela lei viva

**DECIDIDO PELA LEI PRINCIPIO 7b e PARADA 3(c): REDUZIR ESCOPO | contestavel.** `CLAUDE.md:162-179,212-224`

- **Fica na UI-SETAS-CLASSE** a navegação do aval, a preservação do recorte na volta, os seletores e a proteção das prévias que alimentam o TXT. `app/templates/ponto/fechamento.html:88`, `app/templates/folha/index.html:18-57,85-129`, `app/templates/folha/exportar.html:23-56`
- **Passa à classe própria** a alteração da gaveta genérica de x_5, seus testes de concorrência e a cura complementar do bloqueio 1. Preservar a cura já construída como ponto de partida dessa classe. `app/templates/core/_drawer_generico.html:12-48,83-89`, `app/folha/tests/test_fechamento_para_folha.py:567-652`

O LACO foi corretamente disparado pela passagem de um para dois bloqueios no mesmo arquivo, mas os achados revelam uma classe de concorrência que ultrapassa o contrato de navegação. A redução segue MENOS-E-MAIS e o escopo literal da LEI-AKITA 9. `x_1_laudo_s14.md:1`, `x_2_laudo_s16.md:1`, `CLAUDE.md:175-179,212-218,30-31`

A L-111 obriga eliminar órfãos deixados pela própria volta. Os escritores examinados são anteriores a ela. `app/docs/LEIS.md:139`

### Validade das provas

| Prova s16 | Destino após alteração |
|---|---|
| Volta de s15 | Evidência histórica da cura original. Preservar seus casos na classe nova. |
| Recorte | Reexecutar RED/GREEN e testes do escopo resultante. | [nao verificado]
| Inteira em curso | Aproveitar como diagnóstico da s16. O novo hash exige própria certificação. |

Fundamento de certificação: `app/docs/LEIS.md:159`, `bin/pista_certifica.sh:54-58,74-75`, `CLAUDE.md:171-174`.

Os 50 verdes, quatro RED e dez mutantes mortos constam de x_2. Logs originais e resultado final da inteira [nao verificado]. Os mutantes seguem exigidos no portão final, conforme o corte vigente. `app/docs/CORTES.md:709`

## 6. Brief para construtor

**Navegação:** preservar os testes de chegada, ida e volta, prévia e parâmetros do POST. Separar o delta compartilhado de x_5. `app/folha/tests/test_fechamento_para_folha.py:173-207,244-347,361-416`

**Gaveta:** quando despachada, exigir estes RED pela regra:

- Trocar o trio com Raio-X aberto, pendente e carregado. Mutante que retira o fechamento na troca. `app/templates/folha/index.html:92`
- Posto A retorna após abertura de B. Mutante que permite reinjeção no corpo global. `app/templates/colaboradores/postos.html:96-101`
- Histórico + Lote reaberto durante análise anterior, incluindo retorno de erro à matriz. Mutante que restaura o alvo global sem vínculo com a abertura. `app/templates/holerite/_lote_drawer.html:19`, `app/holerite/views.py:1584-1593`
- Conferir empresa apresentada, ID submetido e holerites efetivamente gravados. `app/templates/holerite/_lote_progresso.html:119-127`, `app/holerite/motor.py:490-507`

`LEI-AKITA: origem=app/templates/core/_drawer_generico.html:12-48 + app/templates/folha/index.html:92, testemunha=identidade da abertura vigente, RED=troca de recorte e respostas concorrentes de Postos/Holerites, quem-mais-le=censo da secao 4, juizes novos=0, padrao=Single Writer Principle`

## 7. Pergunta de lei

A decisão está coberta pelo PRINCIPIO, pela PARADA 3(c), por MENOS-E-MAIS e pela LEI-AKITA. As incertezas restantes são de reprodução e impacto. `CLAUDE.md:162-179,193-218`

perguntas de lei: 0

## 18/12 22:21 · sessao c47f0880cb73 · ESCADA-PELA-COTA-1312-1825 · verificador · origem=Code

RESUMO: bloqueia 2 | fila 7 | proximo: curar persistencia e identidade temporal do disparo | onde: bin/disjuntor.py:2960

## 1. Bloqueios da c3

| Achado | Veredito c4 | Evidência |
|---|---|---|
| B5 | Fora desta volta e da contagem | Atualização após LIMPEZA-3-ORIGEM, antes do pouso da ESCADA. `.claude/skills/paradas-e-avais/SKILL.md:14` |
| B6 | Curado | Observação e remoção seletiva ocorrem sob a mesma trava. `bin/disjuntor.py:399`, `:2946`, `:2955` |
| B7 | Parcialmente curado. **Bloqueia** | AVISO recuperado e falha de persistência diagnosticada. Autorização antiga ainda pode valer. `bin/disjuntor.py:2960`, `:2967`, `:3007` |
| B8 | Curado | Cinco formas de ilegibilidade, ambas as portas, disparo previamente atendido e preservação de chaves alheias. `bin/tests/test_disjuntor.sh:914`, `:947`, `:2671` |
| B9 | Curado | Existência da cópia, RC, decisão na trilha temporária e preservação dos logs nas duas modalidades. `bin/tests/test_hook_stop_vivo.sh:51`, `:62`, `:76`, `bin/tests/test_disjuntor.sh:1036` |

A mordida dessas testemunhas é demonstrável por inspeção. Resultados efetivos dos controles e mutantes relatados em x_4 [nao verificado].

## 2. B7 — Limite da falha de persistência

**Bloqueia pelo D3 literal.** A seção 4 de x_4 reconhece precisamente o estado incorreto que D3 exigia eliminar.

- Disparo anterior atendido.
- Agent observa 80%, tenta remover `b4_para` e a gravação falha.
- Agent passa, com diagnóstico na trilha.
- Cota retorna a 98%. Stop aceita o handoff anterior. `bin/disjuntor.py:409`, `:2955`, `:2967`, `:3007`.

O mesmo saldo existe quando falha a aquisição da trava. A observação recuperada permite a passagem, mas nenhuma remoção ocorre. `bin/disjuntor.py:2963-2966`.

A testemunha atual introduz obrigatoriamente outra observação desarmada bem-sucedida antes do retorno a 98%. Portanto, cobra a recuperação posterior, deixando escapar a sequência defeituosa. `bin/tests/test_disjuntor.sh:907-910`.

O relato do construtor não comprova uma alteração do aval que dispense D3. Essa dispensa [nao verificado]. Pelo PRINCÍPIO 7b, a entrega obrigatória continua incompleta. `CLAUDE.md:163-167`.

## 3. B10 — Identidade temporal do novo disparo

**Bloqueia, inclusive quando todas as gravações funcionam.** O instante registrado em `desde` é obtido antes da aquisição da trava e da observação que arma a escada. `bin/hook_stop_fila1.py:1698`, `bin/disjuntor.py:2947`, `:3005`.

Intercalação possível:

1. Stop A começa em T0 e demora a adquirir a trava.
2. Em T1, outro Stop aceita o handoff do disparo anterior.
3. Agent observa 97% e remove `b4_para`.
4. A cota retorna a 98%.
5. Stop A retoma, observa 98% e grava `desde=T0`.
6. O próximo Stop aceita o handoff de T1, pois T1 é posterior a T0, embora pertença ao disparo anterior.

A comparação que permite isso está em `bin/disjuntor.py:3005-3008`. As portas compartilham o mesmo estado em `bin/disjuntor.py:141`, `:4451` e `bin/hook_stop_fila1.py:1700`.

A testemunha concorrente fornece ao Stop posterior um `agora` artificialmente posterior, deixando essa inversão temporal sem cobrança. `bin/tests/test_disjuntor.sh:812`, `:827`.

**Destino:** bloqueia por violar a identidade do disparo exigida em D1. `CLAUDE.md:163-167`. Reprodução executada e ocorrência real [nao verificado].

## 4. Travas e latência

- **Posse alongada:** sim. A seção crítica passa a incluir a leitura e análise de até aproximadamente 4 MiB do transcript, a leitura da cota e eventualmente a escrita do AVISO. `bin/disjuntor.py:2865-2903`, `:2937-2949`.
- **Espera adicional:** mesmo um Agent com escada armada tenta adquirir a trava. São 20 tentativas não bloqueantes, com espera acumulada nominal de um segundo em caso de contenção. `bin/disjuntor.py:383-389`, `:2959`.
- **Reentrada:** não encontrei. `_b4_so_aviso` chama `trilha`, que abre e escreve o arquivo diretamente. O caminho termina em I/O, sem chamada a `_com_estado`. `bin/disjuntor.py:216-233`, `:2980-2987`.
- **Inversão de travas:** não encontrei caminho novo de estado para RELATO. O rearme B3 conserva RELATO → estado. A consulta a `sombra.lock` pelo Stop já existia e usa `LOCK_NB`. `bin/disjuntor.py:2258-2269`, `:440-459`, `:3001`.

Impacto de latência e contenção sob carga real [nao verificado]. Destino na fila, F6.

## 5. Exceções e estado indisponível

| Situação | Resultado |
|---|---|
| Agent armado | Continua negado pela observação recuperada. `bin/disjuntor.py:2963`, `:2975` |
| Agent desarmado | Passa com AVISO quando cabível. `bin/disjuntor.py:2938-2942`, `:2977` |
| Stop armado | Devolve `None` ao hook, que segue seu caminho normal de recuperação. `bin/disjuntor.py:2965`, `:3012`, `bin/hook_stop_fila1.py:1875-1887` |
| Erro após observação | Continua propagado ao tratador da porta. `bin/disjuntor.py:2961-2962` |

As negativas anteriores do censo, do juiz do aval e do modelo continuam ocorrendo antes de B4. `bin/disjuntor.py:4443-4451`, `:4518-4527`.

O Stop continua respondendo, mas pode deixar de exigir o handoff quando o estado está indisponível. Essa recuperação já existia na porta do Stop. `bin/hook_stop_fila1.py:1718-1725`. O reaproveitamento posterior da autorização integra B7.

## 6. Selo do Stop

- **Múltiplas linhas:** a busca aceita qualquer linha nova correspondente ao padrão, independentemente de avisos intermediários. `bin/tests/test_hook_stop_vivo.sh:76`.
- **BLOCK:** as quatro saídas de bloqueio usam o mesmo escritor e formato, com motivos diferentes aceitos pelo padrão. `bin/hook_stop_fila1.py:48`, `:1858`, `:1881`, `:1890`, `:1896`.
- **Raiz sem logs:** `_trilha` cria o diretório. A ausência da trilha original gera apenas alarme. `bin/hook_stop_fila1.py:46`, `bin/tests/test_hook_stop_vivo.sh:93-99`.
- **Silêncio por falha aberta:** fica corretamente vermelho no cenário neutro, pois exige `ALLOW fila 1 vazia`. `bin/tests/test_hook_stop_vivo.sh:65`, `:76`, `bin/hook_stop_fila1.py:1973`.

Os testes concorrentes usam eventos para ordenar a execução, mas dependem do prazo real de aquisição da trava e dos timeouts de 15 segundos. Sob atraso suficiente, podem falhar por carga. `bin/tests/test_disjuntor.sh:785`, `:803-826`, `bin/disjuntor.py:383-389`. Ocorrência [nao verificado]. F6.

## 7. Censo de leitores e escritores

| Objeto | Resultado |
|---|---|
| `escada` | Juiz único, palavra prioritária e limiar inclusivo. `bin/disjuntor.py:2913-2927` |
| `b4_decide` e `b4_stop` | Usam a transição comum. `bin/disjuntor.py:2974`, `:3012` |
| `ler_cota` | Delega ao leitor existente. `bin/disjuntor.py:2836-2839` |
| `cota.json` | Escritor existente preserva publicação atômica. `bin/statusline_cota.py:45-54` |
| Codex | Decisão continua pelo anexo, sem freio de cota. `bin/disjuntor.py:3140-3156` |
| ESTADO | Continua consumindo a medida existente. `bin/disjuntor.py:4655`, `bin/gerar_estado.py:279` |
| R15 | Leitor direto recebe raiz vazia explícita. `bin/tests/test_orcamento_contexto.sh:798` |

Não encontrei segundo juiz, segundo escritor de cota ou derivação paralela no caminho examinado. `bin/disjuntor.py:2820`, `:2930`, `bin/statusline_cota.py:54`.

## 8. Fila

| Achado | Estado incorreto ou saldo | Destino |
|---|---|---|
| F1 | AST admite leitura indireta fora das funções enumeradas. `bin/tests/test_disjuntor.sh:1122` | Fila |
| F2 | ESTADO e status line ainda arredondam 97,9% para 98%. `bin/disjuntor.py:4892`, `bin/statusline_cota.py:62` | Fila |
| F3 | Leitor aceita booleano produzido externamente. O produtor normal o rejeita. `bin/disjuntor.py:2827`, `bin/statusline_cota.py:28` | Fila |
| F4 | Queda e retorno sem observação pelas portas conservam o disparo. `bin/disjuntor.py:2947`, `bin/statusline_cota.py:54` | Fila |
| F5 | Selo principal chamado diretamente pode gerar bytecode. `bin/tests/test_disjuntor.sh:124-127` | Fila |
| F6 | Sensibilidade dos prazos concorrentes à carga e aumento da posse da trava. `bin/tests/test_disjuntor.sh:785-826`, `bin/disjuntor.py:383-389` | Fila |
| F7 | Desaparecimento da base entre a escolha da raiz do selo e a execução do checador pode provocar escrita na raiz julgada. Produtor concorrente [nao verificado]. `bin/tests/test_hook_stop_vivo.sh:47`, `bin/relato_afirma_com_prova.py:101` | Fila |

Classificação pelo `CLAUDE.md:166-168`.

## 9. Portão do pouso [nao verificado]

Permanecem B5 na ordem decidida em D6, a dependência registrada da PETREA-CODEX, selo integral verde, opus final e APROVA-DIFF. `app/docs/BACKLOG.md:3367`, `CLAUDE.md:172-174`, `:301`.

Pouso dos pré-requisitos, resultados do selo integral e aprovações [nao verificado]. [nao verificado]

**Veredito: devolver pelos dois bloqueios B7 e B10.** Ambos permitem reaproveitar autorização de disparo anterior após desarme efetivamente observado. `bin/disjuntor.py:2965-2968`, `:3005-3008`, `CLAUDE.md:163-167`.

Inspeção exclusivamente estática, sem executar selos ou modificar arquivos.

## 18/12 22:20 · sessao 2ec1390bdcfb · PISTA-PESO · construtor · origem=Code

RESUMO: verde | proximo: Code conferir REDs, certificar pouso A e colher opus final/APROVA-DIFF | onde: bin/tests/test_pista_admissao.sh:944

OBRA PISTA-PESO, volta C4, base `19c71b7c79381c48c30fdc643b1a99eec66f11f0`.

## Entrega

- **B1.** O rc real da suíte é persistido em `resultado` antes de inspect, remoção e limpeza. O recibo pode ser publicado com a reserva ainda mantida. A recuperação conserva o resultado conhecido. Uma suíte que retorna 130 conserva esse valor em `resultado` e publica rc 1 no protocolo. `bin/pista.sh:119,199,277,290,318`.
- **B2.** A exclusão `.admissao` protege as transições de estado. A operação demorada usa `.operacao` por job. Ping, estado e espera podem disparar recuperação em segundo plano. `bin/pista.sh:41,404,427,437,541,562,612`, `bin/pista_roda.sh:126`.
- **B3.** A drenagem comprova primeiro a saída dos produtores legados, recupera os abandonados e aguarda os leitores antes de trocar o executor. `bin/pista.sh:696,751,785`.
- **B4.** Cancelamento antes ou depois do lançamento remove a cópia pelo host. A limpeza contempla também uma remoção parcial que deixou o diretório sem `.git`. A falha conserva a possibilidade de repetição. `bin/pista.sh:245,318,369`.
- **F1.** Lançamento comprometido sem resposta, com `ps` vazio, conserva a reserva. A presença posterior do container permite resolver a limpeza. `bin/pista_roda.sh:136,149`, `bin/pista.sh:329-337`.
- **F3.** Recuperações disparadas por ping ou espera acionam a retenção. A varredura e ordenação do histórico ocorrem fora da exclusão de admissão. `bin/pista.sh:404,427,457`.
- **F6.** O Docker falso passou a produzir resultados vermelhos, atrasos parametrizados por etapa e eventos de intercalamento. A identificação e espera pela morte dos processos do selo usam pidfd. `bin/tests/test_pista_admissao.sh:26,203,213,241,556,597`.
- **F7.** A trilha registra o pedido antes da operação e a conclusão antes da publicação terminal do cancelamento. `bin/pista.sh:362,369,652`.

O diff ficou restrito a `bin/pista.sh`, `bin/pista_roda.sh` e `bin/tests/test_pista_admissao.sh`, com o cliente do pouso B preservado. `bin/suite.sh:496-547`, `bin/tests/test_pista_admissao.sh:729`.

## Execução local

**19 casos verdes. 14 mutantes mortos, todos com rc 1.** Os diffs foram aplicados individualmente em cópias temporárias por `git apply`. O selo final retornou rc 0. `bin/tests/test_pista_admissao.sh:944`.

Comando executado:

```bash
PYTHONDONTWRITEBYTECODE=1 TMPDIR=/tmp/tmp.R4gtoYQhEi \
  bash bin/tests/test_pista_admissao.sh
```

A certificação oficial pelo Code, a suíte contra as pistas atuais e o opus final permanecem [nao verificado]. [nao verificado]

## REDs

| Regra | Falha observada sem a cura | Selo |
|---|---|---|
| B1 | Rc real ausente quando a limpeza falha | `bin/tests/test_pista_admissao.sh:556` |
| B2 | Consulta expira após 30 s | `bin/tests/test_pista_admissao.sh:597` |
| B3 | Espera legada expira aguardando o executor morto | `bin/tests/test_pista_admissao.sh:904` |
| B4 | Cópia criada antes do lançamento permanece | `bin/tests/test_pista_admissao.sh:657` |
| F1 | Lançamento inconclusivo termina indevidamente em 130 | `bin/tests/test_pista_admissao.sh:634` |
| F3 | Ping recupera o job, mas deixa o recibo fora da retenção | `bin/tests/test_pista_admissao.sh:690` |
| F7 | Rc terminal publicado antes da trilha | `bin/tests/test_pista_admissao.sh:711` |
| B4 parcial | Remoção inconclusiva da cópia cujo `.git` desapareceu | `bin/tests/test_pista_admissao.sh:657` |

Durante a execução, a fixture de retenção revelou uma corrida entre o nascimento do container e a confirmação do lançamento. Corrigi o teste para aguardar `lancado` antes de matar o dono e simular a saída do container. O caso final passou e o mutante F3 continuou vermelho. `bin/tests/test_pista_admissao.sh:690`.

## Mutantes aplicáveis

Cada bloco deve ser aplicado isoladamente sobre a entrega C4, seguido do caso indicado. [nao verificado]

### D1 — admissão por peso

`capacidade` falhou em `8+8 em 10`. `bin/tests/test_pista_admissao.sh:263`.

```diff
diff --git a/bin/pista.sh b/bin/pista.sh
--- a/bin/pista.sh
+++ b/bin/pista.sh
@@ -441,7 +441,7 @@
     fila = [o for o in ds if not (o / "rc").exists() and not (o / "inicio").exists()]
     if not fila or min(fila, key=ordem) != d:
         return False
-    if medida(ds)["voo"] + peso(d) > capacidade:
+    if False:
         return False
     grava(d / "limpeza", agora())
     grava(d / "inicio", agora())
```

### D2 — FIFO

`fifo` falhou em `ultrapassou dezembro`. `bin/tests/test_pista_admissao.sh:288`.

```diff
diff --git a/bin/pista.sh b/bin/pista.sh
--- a/bin/pista.sh
+++ b/bin/pista.sh
@@ -439,7 +439,7 @@
     if not d.is_dir() or (d / "rc").exists() or (d / "cancelando").exists():
         return False
     fila = [o for o in ds if not (o / "rc").exists() and not (o / "inicio").exists()]
-    if not fila or min(fila, key=ordem) != d:
+    if not fila:
         return False
     if medida(ds)["voo"] + peso(d) > capacidade:
         return False
```

### D3 — conservação da reserva

`morto` falhou na conservação do peso do container vivo. `bin/tests/test_pista_admissao.sh:327,344`.

```diff
diff --git a/bin/pista.sh b/bin/pista.sh
--- a/bin/pista.sh
+++ b/bin/pista.sh
@@ -333,7 +333,7 @@
                 # ps vazio nao prova que o daemon terminou um run sem resposta.
                 raise Recusa(f"pista: {d.name}: lancamento inconclusivo")
             grava(d / "lancado", agora())
-        if (automatico and not normal and not legado_terminal and
+        if (False and automatico and not normal and not legado_terminal and
                 not (d / "cancelando").exists() and estado and
                 estado not in ("exited", "dead", "created")):
             return False
```

### D4 — fechamento

`instala_volta` falhou na recusa de pedido pela porta fechada. `bin/tests/test_pista_admissao.sh:846`.

```diff
diff --git a/bin/pista.sh b/bin/pista.sh
--- a/bin/pista.sh
+++ b/bin/pista.sh
@@ -501,7 +501,7 @@
     capacidade = nucleos()
     segundo = subprocess.check_output(["date", "+%m%d%H%M%S"], text=True).strip()
     with trava():
-        if FECHADA.exists():
+        if False:
             raise Recusa("pista: fechada")
         if par > capacidade:
             raise Recusa(f"pista: peso {par} excede os nucleos")
```

### D5 — retenção

`historico` falhou na contagem de 200 terminados. `bin/tests/test_pista_admissao.sh:435`.

```diff
diff --git a/bin/pista.sh b/bin/pista.sh
--- a/bin/pista.sh
+++ b/bin/pista.sh
@@ -468,7 +468,7 @@
             if rc:
                 (visiveis if fim_visivel(d, rc) else ocultos).append(d)
         visiveis.sort(key=ordem)
-        antigos = visiveis[:-200] + ocultos
+        antigos = ocultos
         ARQUIVO.mkdir(exist_ok=True)
         for inicio in range(0, len(antigos), 32):
             with trava():
```

### D12 — cancelamento impede lançamento

`copia_cancelada` falhou em `lancou apos cancelar`. `bin/tests/test_pista_admissao.sh:657`.

```diff
diff --git a/bin/pista_roda.sh b/bin/pista_roda.sh
--- a/bin/pista_roda.sh
+++ b/bin/pista_roda.sh
@@ -130,8 +130,6 @@
                 return
             il, img_id, pg, labels = preparado
             with trava():
-                if not autorizado():
-                    return
                 grava(R / "dados_suite", json.dumps({"sha": sha, "il": il, "img_id": img_id, "pg": pg}))
                 grava(R / "lancamento", pista["agora"]())
             r = docker("run", "-d", "--name", "pista_" + id, "--cpus", par,
```

### B1 — persistência do resultado real

`remocao_falha` falhou em `rc real nao foi gravado antes da limpeza`. `bin/tests/test_pista_admissao.sh:556`.

```diff
diff --git a/bin/pista.sh b/bin/pista.sh
--- a/bin/pista.sh
+++ b/bin/pista.sh
@@ -280,7 +280,7 @@
         raise Recusa(f"pista: {d.name}: docker wait ilegivel")
     # Testemunha do rc real, anterior a inspect, rm, ps e remocao da copia.
     with trava():
-        grava(d / "resultado", saida)
+        pass
 
 
 def resultado_conhecido(d):
```

### B2 — exclusão durante consulta Docker

`docker_lento` expirou após 30 segundos. `bin/tests/test_pista_admissao.sh:597`.

```diff
diff --git a/bin/pista.sh b/bin/pista.sh
--- a/bin/pista.sh
+++ b/bin/pista.sh
@@ -229,7 +229,8 @@
 
 
 def container(id, fd):
-    return containers(fd).get("pista_" + id, "")
+    with trava():
+        return containers(fd).get("pista_" + id, "")
 
 
 def passo(d, nome, operacao):
```

### B3 — drenagem dos leitores

`instala_abandonado` expirou esperando o recibo legado. `bin/tests/test_pista_admissao.sh:904`.

```diff
diff --git a/bin/pista.sh b/bin/pista.sh
--- a/bin/pista.sh
+++ b/bin/pista.sh
@@ -740,7 +740,7 @@
             pedido = next((v.split(b"=", 1)[1] for v in env if v.startswith(b"SSH_ORIGINAL_COMMAND=")), b"")
             verbo = pedido.split()[:1]
             if verbo in ([b"espera"], [b"log"], [b"ping"], [b"estado"]):
-                if leitores:
+                if True:
                     encontrados.append(proc.name)
                 continue
         if filho_roda or filho_porta or roda in nomes or porta_antiga:
```

### B4 — remoção da cópia

`copia_cancelada` falhou em `copia anterior ao run sobrou`. `bin/tests/test_pista_admissao.sh:657`.

```diff
diff --git a/bin/pista.sh b/bin/pista.sh
--- a/bin/pista.sh
+++ b/bin/pista.sh
@@ -355,7 +355,6 @@
             passo(d, "limpar bancos", lambda: docker("exec", "-i", "pista_db", "sh", "-c",
                   'exec psql -X -v ON_ERROR_STOP=1 -U "$POSTGRES_USER" -d postgres',
                   fd=fd, entrada=sql))
-    limpa_copia(d, fd, normal)
     return True
 
 
```

### F1 — lançamento sem resposta

`lancamento_incerto` recebeu indevidamente resposta de cancelamento concluído. `bin/tests/test_pista_admissao.sh:634`.

```diff
diff --git a/bin/pista.sh b/bin/pista.sh
--- a/bin/pista.sh
+++ b/bin/pista.sh
@@ -329,9 +329,6 @@
     if em_voo:
         estado = container(d.name, fd)
         if (d / "lancamento").exists() and not (d / "lancado").exists():
-            if not estado:
-                # ps vazio nao prova que o daemon terminou um run sem resposta.
-                raise Recusa(f"pista: {d.name}: lancamento inconclusivo")
             grava(d / "lancado", agora())
         if (automatico and not normal and not legado_terminal and
                 not (d / "cancelando").exists() and estado and
```

### F3 — retenção após recuperação

`retencao_recuperada` falhou em `ping nao arquivou a recuperacao`. `bin/tests/test_pista_admissao.sh:690`.

```diff
diff --git a/bin/pista.sh b/bin/pista.sh
--- a/bin/pista.sh
+++ b/bin/pista.sh
@@ -431,7 +431,6 @@
             cancela_job(d, fd, "dono morto", automatico=True)
         except Recusa:
             return  # Falha conserva o estado e a reserva, para nova tentativa.
-    arquiva()
 
 
 def admite(d, capacidade):
```

### F7 — auditoria anterior ao rc

`auditoria_previa` falhou em `rc saiu antes da trilha`. `bin/tests/test_pista_admissao.sh:711`.

```diff
diff --git a/bin/pista.sh b/bin/pista.sh
--- a/bin/pista.sh
+++ b/bin/pista.sh
@@ -371,15 +371,15 @@
         # A trilha precede a publicacao terminal. A medida posterior projeta
         # a retirada deste job, ainda sob a mesma exclusao.
         depois = medida([o for o in pendentes() if o != d])
-        if not resultado_conhecido(d):
-            trilha(d.name, quem, antes, depois, "limpeza concluida" if legado_terminal else "cancelado")
-        elif quem != "termino" and quem != "dono morto":
+        if resultado_conhecido(d) and quem != "termino" and quem != "dono morto":
             trilha(d.name, quem, antes, depois, f"ja terminou rc={le(d / 'rc')}")
         (d / "limpeza").unlink(missing_ok=True)
         if not (d / "rc").exists():
             terminal(d, 130)
         else:
             (ATIVOS / d.name).unlink(missing_ok=True)
+        if not resultado_conhecido(d):
+            trilha(d.name, quem, antes, depois, "limpeza concluida" if legado_terminal else "cancelado")
 
 
 def cancela_job(d, fd, quem, automatico=False, legado_terminal=False):
```

### B4 adicional — retomada de remoção parcial

`copia_cancelada` falhou em `remover copia inconclusiva`. `bin/tests/test_pista_admissao.sh:657`.

```diff
diff --git a/bin/pista.sh b/bin/pista.sh
--- a/bin/pista.sh
+++ b/bin/pista.sh
@@ -253,14 +253,6 @@
                                    capture_output=True, pass_fds=(fd, preparo_fd), timeout=DOCKER_TIMEOUT)
             except (OSError, subprocess.TimeoutExpired) as e:
                 raise Recusa(f"pista: {d.name}: remover copia: {e}") from None
-            if r.returncode and w.exists() and not (w / ".git").exists():
-                # O git pode ter removido o registro antes de falhar. A
-                # pasta restante continua exclusiva do ID e pode ser podada.
-                try:
-                    shutil.rmtree(w)
-                except OSError as e:
-                    if not normal:
-                        raise Recusa(f"pista: {d.name}: remover copia: {e}") from None
             if r.returncode and w.exists() and normal and (d / "dados_suite").exists():
                 # A suite roda como root na imagem. O helper original e apenas [nao verificado]
                 # para a limpeza normal, nunca para um cancelamento.
```

## Censo dos 24 casos de x_5

| Caso | Destino |
|---|---|
| 1, 2, 3, 8 | Publicação atômica, dono identificado, executor suspenso e staging incompleto em `bin/tests/test_pista_admissao.sh:478`. O abandono depende da identidade do dono. `bin/pista.sh:398`. |
| 4, 5 | Falhas de remoção e Docker inconclusivo em `bin/tests/test_pista_admissao.sh:327,556,634`. |
| 6 | Publicação, retenção, cancelamento e auditoria em `bin/tests/test_pista_admissao.sh:360,453,556,711`. |
| 7 | Colisão em `runs` e arquivo, concorrência e virada anual em `bin/tests/test_pista_admissao.sh:288,307`. |
| 9 | ID exato, prefixos inválidos e recibos legados de sete hexadecimais em `bin/tests/test_pista_admissao.sh:360,395`. |
| 10, 11 | Cancelamentos concorrentes, SQL delimitado, falhas e retomada em `bin/tests/test_pista_admissao.sh:360,657`. |
| 12 | Arquivo concorrente com espera, log e cancela em `bin/tests/test_pista_admissao.sh:395,453`. |
| 13 | Pede durante exclusão do arquivo e histórico de 5.566 entradas em `bin/tests/test_pista_admissao.sh:395`. A varredura ocorre fora da admissão em `bin/pista.sh:457`. |
| 14 | Restauração do histórico e colisão na volta em `bin/tests/test_pista_admissao.sh:825`. |
| 15 | Reconhecimento de cancelamento pelo cliente pertence ao pouso B. `bin/suite.sh:685-754`. |
| 16 | Recusa de peso impossível no servidor em `bin/tests/test_pista_admissao.sh:263`. Elegibilidade antecipada pertence ao B. `bin/suite.sh:589-606`. |
| 17 | Falha de nproc e compatibilidade do ping em `bin/tests/test_pista_admissao.sh:263,729`. Validação dos campos novos pelo cliente pertence ao B. `bin/suite.sh:501-516`. |
| 18 | Conciliação entre ping e estado pertence à fórmula do pouso B. `bin/suite.sh:501-547`. |
| 19 | Fronteira fracionária e mutante C16 pertencem ao B. `bin/tests/test_suite_pista_c16.sh:225-233,365`. |
| 20 | Default remoto 8 em `bin/tests/test_pista_admissao.sh:263`. Default local preservado em `bin/suite.sh:191,665-668`. |
| 21 | Troca concorrente da tag em `bin/tests/test_pista_admissao.sh:519`. |
| 22 | Barreira de instalação, hashes, abandono legado e falhas em `bin/tests/test_pista_admissao.sh:825,904,919`. |
| 23, 24 | Fixtures do ping antigo e âncoras dos mutantes pertencem ao B. `bin/tests/test_suite_pista_c16.sh:89,365`, `bin/tests/test_suite_rota_pista.sh:59,477,721-746,830-839`, `bin/tests/test_suite_pouso_na_pista.sh:133`, `bin/tests/test_acorda.sh:386`. |

## Decisões técnicas a conferir

- Um lançamento já comprometido pela marca `lancamento` pode ter sido recebido pelo daemon. O cancela registra o pedido imediatamente e coordena sua resolução pela exclusão do job. O peso permanece retido perante incerteza, com o ID identificável no estado. `bin/pista_roda.sh:132-149`, `bin/pista.sh:329-337,652-673`.
- Falha de inspect conserva o rc real e registra `oom=1` conservadoramente quando falta a prova de `OOMKilled=false`. A certificação continua exigindo `oom=0`. `bin/pista.sh:290`, `bin/pista_certifica.sh:70-79`.
- A limpeza cancelada utiliza a remoção pelo host. Se permissões do diretório a impedirem, o passo falha e a reserva permanece pendente para repetição. O helper Docker original está reservado à limpeza normal. As permissões efetivas das cópias nas pistas estão [nao verificado]. `bin/pista.sh:245-275`.
- A identificação dos processos legados depende de `/proc`, argumentos, descritores e ambiente. Sua correspondência com os processos reais das duas pistas permanece [nao verificado]. `bin/pista.sh:696`.

## Instalação e volta pela sessão

1. Code conclui a revisão dos REDs, certifica o pouso A com `bin/suite.sh` atual contra as pistas atuais e colhe opus final/APROVA-DIFF. `bin/tests/test_pista_admissao.sh:729,944`. Certificação efetiva [nao verificado].

2. Instalar primeiro `pista` e depois `pista3`, uma por vez. Medir a janela anterior e preparar o par executável em staging, conferindo os SHA256. `bin/pista.sh:681,785`. Operação real [nao verificado].

3. Em cada pista, por acesso administrativo autorizado, executar:

   ```bash
   env -u SSH_ORIGINAL_COMMAND \
     "$staging/pista.sh" --instala "$staging/pista_roda.sh" "$backup"
   ```

   O backup exclusivo conserva o par e os hashes. A porta nova fecha a entrada, drena produtores, abandonados e leitores, troca o executor, confere o par e reabre. `bin/pista.sh:751,785`.

4. Conferir os hashes instalados, ping com `fechada=0`, recibos antigos e um pedido completo com parallel 8. Concluir a primeira pista antes de iniciar a segunda. `bin/pista.sh:486,562,591,785`. Operação real [nao verificado].

5. Medir duas horas antes e duas horas depois por pista, considerando suítes/hora, duração média, tempo do estado e carga. A sessão registra os números no RELATO. O instrumento usa o pedido SSH do `bin/suite.sh`, quem pediu espera o job, o limite é a capacidade da pista e Docker inconclusivo conserva peso. Desligamento por decisão expressa de Ronald. `bin/suite.sh:496-547,665-712`, `bin/pista.sh:437,486,562`. Medições completas [nao verificado].

6. Para desligar, a sessão primeiro reverte, certifica e publica o cliente com ambas as pistas novas abertas. Depois, em cada pista separadamente:

   ```bash
   env -u SSH_ORIGINAL_COMMAND \
     "$staging/pista.sh" --volta "$backup"
   ```

   A volta fecha a entrada, drena, verifica colisões, restaura o histórico, restaura o executor e por último a porta anterior. Conferir hashes, recibos antigos e pedido completo. `bin/pista.sh:816`, `bin/tests/test_pista_admissao.sh:825`. Operação real [nao verificado].

LEI-AKITA — origem `bin/pista.sh` e `bin/pista_roda.sh`, testemunhas `peso`, `inicio` e `resultado`, RED `bin/tests/test_pista_admissao.sh`, consumidor `bin/suite.sh`, juízes novos 0. `bin/pista.sh:277,437,486`, `bin/tests/test_pista_admissao.sh:944`.

## 18/12 22:19 · sessao 507dda4edca2 · MOTOR-LE-O-TURNO · leitura · origem=Code

RESUMO: bloqueia 2 | proximo: corrigir a pertença no juiz, preparar os REDs e pedir ! para a cura financeira | onde: app/ponto/motor_calculo_v2.py:2663

## 1. O dia certo é 16/10

A L-085 atribui a jornada ao dia em que começou. A regra da cauda determina que o período iniciado até seis horas depois do encerramento do anterior herda seu dia. Neste caso, o vão é de exatamente 180 minutos. (`app/docs/LEIS.md:119`, `app/ponto/motor_calculo_v2.py:2663-2693,2697-2707`).

O confronto entre os cortes resolve-se assim.

- O corte de 11 h do PAR-PELO-TURNO-V3 também daria continuidade à jornada. Foi sucedido pelo V6, reafirmado expressamente mesmo após o encerramento da PAR. (`app/docs/PROMPTS.md:2829,2852`, `app/docs/CORTES.md:710`).
- O V6 preserva os separadores de pausa por classe. O QUATRO-B posterior estabelece a autoridade única do vão de seis horas para determinar o fim da jornada. É essa autoridade que deve responder à pertença. (`app/docs/PROMPTS.md:3494,3497-3498`).
- O limite de 26 h incide sobre o fechamento do par. O par de col879 tem 1.287 min, dentro dos 1.560 min permitidos. (`app/ponto/turnos.py:1443-1457`, `x_2_diff_n1g_879.json`, fornecido).

**O juiz erra ao atribuir o par ao dia 17.** A entrada às 08:00 supera o marco das 05:00 da véspera e cai no dia civil pela regra atual do pareador. O motor acerta a pertença ao herdar o dia 16, mas consulta a autorização pelo dia que recebeu do juiz. (`app/ponto/turnos.py:293-317`, `app/ponto/motor_calculo_v2.py:1714-1737,2663-2693`).

Consequência pela L-097: a autorização de 747 min do dia 17 não alcança essa jornada. Os 747 min de HE pagos no dia 16 são indevidos perante a decisão correspondente. (`app/docs/LEIS.md:117`, `x_1_avisos_19.jsonl:19`).

## 2. O dinheiro pela regra

Considerando os períodos fornecidos em x_2 e o recorte da base de HE pela L-097 emendada, o gabarito do dia 16 é:

| Rubrica, em minutos | Medido no candidato | Devido |
|---|---:|---:|
| Trabalhadas | 1.767 | 1.767 |
| Noturnas | 891,428571 | 891,428571 |
| HE50 | 120 | 0 |
| HE100 | 627 | 0 |
| HE50 noturna | 67,469880 | 0 |
| HE100 noturna | 352,530120 | 0 |
| HE100 feriado/dobra | 0 | 0 |
| Intrajornada indenizada | 60 | 0 |
| Previsto | 480 | 480 |

Fontes do medido: x_2, `/dias_que_mudam`, dia 16. Gabarito derivado de `app/docs/LEIS.md:117-119` e `app/ponto/motor_calculo_v2.py:1928-1948,3054-3099,3147-3162`.

O segundo par contribui com 1.287 min trabalhados e 480 min noturnos reduzidos. Integralmente posterior ao marco de saída da jornada do dia 16, sua base de HE é zero. A cauda também não gera intrajornada indenizada quando a base está zerada. (`app/ponto/motor_calculo_v2.py:3054-3099`, `app/ponto/tests/test_ramo2b_c2_base_da_he.py:264-276`).

**Há um segundo defeito a enfrentar na cura.** Se apenas corrigirmos o dia do juiz, a L-084 do par poderá afastar a janela. As duas pontas desse segundo par estarão distantes dos marcos do dia 16. Pela L-084 do dia inteiro, a primeira entrada está a aproximadamente cinco minutos do marco. Portanto, apenas uma ponta está distante. (`app/docs/LEIS.md:118`, `app/ponto/motor_calculo_v2.py:1743-1785,2186-2203`).

A recusa original cobre cinco minutos. A pendência deve ser reapurada pela autoridade existente, considerando seu limite cadastrado. O valor exato da nova pendência está [nao verificado]. (`app/docs/PROMPTS.md:1226,1228`, `app/ponto/portas/he.py:461-469`).

O corte posterior da entrada antecipada pode acrescentar 4,622 min trabalhados, conforme a classe aplicável. Sua incidência neste caso está [nao verificado]. (`app/docs/CORTES.md:704,715`).

## 3. PRONTO — não cumprido

| Condição | Veredito |
|---|---|
| HE paga literalmente sem decisão | Delta medido de zero. |
| HE paga sem autorização | Aumento de 747 min, integralmente em HE recusada. |
| Dobra devida pelo ciclo | Sem alteração no caso col879. |
| Regressão criada pela volta | Provada. Na main, HE zero. No candidato, HE de 747 min. |

Fonte: x_2, `/he_por_colab_comp`; critério em `x_3_aval_1320.txt:1-5` e `CLAUDE.md:162-170`.

A coluna estrita `sem_decisao` passa no caso medido. O objetivo expresso do aval, impedir HE crua, falha perante a HE recusada. Independentemente dessa interpretação do contador, a regressão financeira criada pela volta bloqueia o pouso pelo PRINCÍPIO 7b. (`app/docs/LEIS.md:117`, `CLAUDE.md:162-170`).

Além disso, os 10.019 dias sem leitura do motor impedem certificar o PRONTO integral de frota. O censo do sucessor também não demonstra a pertença perante o predecessor, justamente o mecanismo que produziu o caso col879. Certificação integral [nao verificado]. (`app/ponto/motor_calculo_v2.py:2665-2693`).

## 4. As três saídas

| Saída | A lei permite? | Efeito sobre os demais 18 |
|---|---|---|
| Cura estrutural no juiz e no consumidor financeiro | **Sim, mediante o ! necessário.** | Devem conservar seus resultados corretos. Impacto efetivo [nao verificado]. |
| Lista ao DP pela L-099 | **Sim, como destino da pendência e comunicação do impacto.** | Conserva os resultados atuais, inclusive o erro financeiro de col879. |
| Restringir o fechamento com aviso quando o motor herdaria o dia | **Não.** Contraria a regra da classe e reproduz no pareador um julgamento financeiro. | Um filtro que reproduzisse exatamente a divergência conservaria os 18 observados. Um filtro pelo vão pode alcançar outros pares [nao verificado]. |

Referências: `app/docs/LEIS.md:124,146`, `app/docs/CORTES.md:710,713-714`, `CLAUDE.md:11-15,162-179,233-238`.

A ENTRADA-DE-OBRA determina lista ao DP para ocorrências abaixo de dez colaboradores sem dinheiro errado já exportado. Aqui existe uma particularidade decisiva: o erro foi introduzido pela própria fatia em execução. O PRINCÍPIO 7b obriga resolver essa regressão antes do pouso. A abertura de uma obra nova seria indevida. (`CLAUDE.md:158-170,233-238`). [nao verificado]

MENOS-E-MAIS favorece aproveitar a autoridade de vão já determinada pelo QUATRO-B. Copiar o predicado de seis horas para `turnos.py` criaria dois juízes. Impedir o fechamento para evitar a manifestação do erro financeiro contrariaria o TETO-VIRA-AVISO. (`CLAUDE.md:11-15,175-179`, `app/docs/PROMPTS.md:3497`, `app/docs/CORTES.md:710`).

## 5. Os cinco testes vermelhos [nao verificado]

| Teste | Decisão | [nao verificado]
|---|---|
| `test_x2_pertenca_dos_pares_seguintes_pela_porta` | **Corrigir a expectativa pela lei.** Nos três casos com vão de 30 min, ambos os pares pertencem a D. Preservar os pares e suas durações de 870 e 180 min, exigir total realizado de 1.050 min em D e conferir o mesmo dia financeiro. O controle D+2 permanece. |
| `test_n9_janela_desligada_contraexemplo_do_diff` | Mantém zero HE nova. Contraexemplo 120/168. |
| `test_n9_janela_sem_vigencia_contraexemplo_do_diff` | Mantém zero HE nova nos dois subcasos. Contraexemplo 120/168. |
| `test_n9_saida_desligada_contraexemplo_do_diff` | Mantém zero HE nova. Contraexemplo 48/0. |
| `test_n9_janela_integral_afastada_pela_l084` | Mantém zero HE nova. Contraexemplo 120/708. |

Referências: `app/ponto/tests/test_teto_vira_aviso.py:471-514,643-707`, `app/docs/PROMPTS.md:3497`, aval x_3.

O primeiro exige corrigir o juiz. O motor já publica D nas três geometrias. Os quatro N9, preservado o fechamento autorizado, exigem cura financeira no motor. Seus testes devem continuar cobrando os minutos trabalhados e a intrajornada devida, além de HE zero. (`app/ponto/tests/test_teto_vira_aviso.py:505-514,643-707`, `app/ponto/motor_calculo_v2.py:3044-3162`).

Rever também os casos de pausa deslocada e N8 quanto à pertença, preservando o julgamento das identidades e a separação física dos pares. (`app/ponto/tests/test_teto_vira_aviso.py:230-251,516-537`).

## 6. Decisão

**DECIDIDO PELA LEI L-085, L-097, QUATRO-B-0412-1335 e PRINCÍPIO 7b: redesenhar a cura pela autoridade única do dia da jornada, preservando o fechamento pela classe e corrigindo o pagamento | contestavel.**

O `!` anterior de 2663–2690 não está eficaz, pois sua condição de pouso do comboio não se cumpriu. O aval de 2691 pertence à VAO-DA-JORNADA-JUIZ e exige valor igual. (`app/docs/PROMPTS.md:3497,3609,3787`, `app/docs/BACKLOG.md:2397`, anexo x_4).

**Pedido pronto ao Ronald**

> PAREI: ! MOTOR-LE-O-TURNO. Autoriza corrigir `app/ponto/motor_calculo_v2.py:2663-2693`, incluindo o encaixe com a VAO-DA-JORNADA-JUIZ, e os pontos financeiros `:1562-1567`, `:1743-1795`, `:1820-1838`, `:1928-1948` e `:3044-3162`, conforme os REDs?
>
> Dos 19 pares com aviso, um colaborador apresenta regressão medida. Col879 ganhou 747 min de HE recusada, sendo 120 HE50 e 627 HE100. A jornada pertence a 16/10. A autorização de 17/10 não a alcança.
>
> A cura faz o motor ler a pertença e a decisão da mesma autoridade, aplica a L-084 pelas pontas do dia e preserva trabalhadas, noturnas e dobra devida. O `!` anterior dependia de um comboio que não pousou. [nao verificado]

Referências do pedido: `app/docs/PROMPTS.md:3787`, `CLAUDE.md:189-192`, x_1:19 e x_2.

## 7. Brief do próximo construtor — sem !

- Escrever o RED de col879 pela porta real, com dois pares identificados, ambos em 16/10, decisões distintas nos dias 16 e 17 e cobrança do gabarito financeiro acima. (`CLAUDE.md:18-19`, `app/ponto/tests/test_teto_vira_aviso.py:471-514`).
- Corrigir as expectativas de pertença pela lei, conservar os quatro N9 e o controle de dobra de 432 min. (`app/ponto/tests/test_teto_vira_aviso.py:471-514,588-595,643-707`).
- Preparar o censo pelo predecessor, pelo sucessor e pelo dia financeiro da autoridade, cobrindo todos os dias das três competências abertas. (`app/docs/CORTES.md:713-714`, `app/ponto/motor_calculo_v2.py:2663-2693`).

### Mutantes sobreviventes

| Mutante | Caso faltante |
|---|---|
| `r_sem_l084` | Escala 21:30–05:42, E às 13:00 de D e S às 10:00 de D+1. Distâncias de 510 e 258 min, vão de 1.260 min contra teto ordinário de 732. Exigir fechamento ordinário, C9 vazio e nenhuma declaração de excesso. Controle positivo com E às 18:30, exatamente 180 min do marco, deve produzir aviso. |
| `sem_excesso` | Véspera 23:00–11:00, civil 04:00–06:00, E 00:00 e S 06:30. Vão de 390 min, teto civil 360 e teto efetivo da véspera 960. Exigir carimbo de separado antes da entrada em O68b, recuperação final na véspera e C9 vazio. A recuperação pode ocultar o mutante na saída final. |

Referências: `app/ponto/turnos.py:334-347,1243-1252,1455-1466,1515-1518`, `app/ponto/tests/test_teto_vira_aviso.py:141-157`.

Diff literal dos mutantes e certificação de sua morte [nao verificado].

---

**Limites da leitura.** A cópia fornecida está no diretório do hash informado, mas está sem metadados `.git`. Identidade independente do HEAD [nao verificado]. Os cortes posteriores ausentes da cópia foram considerados pelos anexos fornecidos. Execução dos testes, cura e novo DIFF [nao verificado]. [nao verificado]

Nenhum arquivo criado, editado ou apagado.

## 18/12 22:17 · sessao ac762237fb7c · - · - · origem=Ronald (tmux)

## Testes e próximos REDs [nao verificado]

- `test_x2_pertenca_dos_pares_seguintes_pela_porta`: corrigir os três casos de vão de 30 min para a jornada iniciada em D, inclusive no juiz e no financeiro. Preservar identidade dos pares, durações individuais de 870 e 180 min e controle D+2. Fundamento: L-085 e herança de 6 h. (`app/ponto/tests/test_teto_vira_aviso.py:471-514`, `app/docs/PROMPTS.md:3401`, `app/docs/LEIS.md:119`).
- Os quatro métodos N9 mantêm a exigência de zero HE nova sem decisão, conforme o PRONTO do aval x_3. Mantido o fechamento dos pares, exigem cura financeira no motor.

| Teste | HE50/HE100 previstas pelo motor | HE50/HE100 exigidas | [nao verificado]
|---|---:|---:|
| Janela desligada (:643) | 120/168 | 0/0 |
| Janela sem vigência (:656) | 120/168 | 0/0 |
| Saída desligada (:668) | 48/0 | 0/0 |
| Janela afastada pela L-084 (:677) | 120/708 | 0/0 |

Referências: `app/ponto/tests/test_teto_vira_aviso.py:643-707`, anexo x_6. Execução individual [nao verificado].

A dobra devida continua com controle de 432 min. (`app/ponto/tests/test_teto_vira_aviso.py:588-595`).

**Casos para os mutantes**

- `r_sem_l084`: escala 21:30–05:42, E às 13:00 de D, S às 10:00 de D+1. Distâncias de 510 e 258 min, vão de 1.260 contra teto ordinário de 732. Ambas as pontas afastadas pela L-084. Exigir fecho ordinário em D, C9 vazio e nenhuma declaração de excesso. (`app/ponto/turnos.py:334-347,1243-1252,1442-1457`).
- `sem_excesso`, se remove a condição da linha 1456: véspera 23:00–11:00, civil 04:00–06:00, E 00:00/S 06:30. Vão de 390 excede teto civil de 360, cabe no teto efetivo de 960. A recuperação O68b pode tornar o mutante indistinguível no resultado final. Acrescentar ao controle existente uma testemunha que exija o carimbo civil SEPARADO na entrada de O68b, com recuperação final na véspera e C9 vazio. (`app/ponto/tests/test_teto_vira_aviso.py:141-157`, `app/ponto/turnos.py:1455-1466,1069-1088,1515-1518`).

Diff literal dos dois mutantes e certificação da morte [nao verificado].

## 18/12 22:17 · sessao 67d8668d165f · - · - · origem=Ronald (tmux)

- **Dia 16/10, pela pertença da jornada:** a autorização de 17/10 não se transfere. A janela deve consultar o mesmo dia que recebe o pagamento. (`app/ponto/motor_calculo_v2.py:1039-1055,1714-1737,1827-1838`; `app/docs/LEIS.md:117,119`).
- **Rubricas esperadas no dia 16:** 1.767 min trabalhados, 891,428571 min noturnos legais, HE50, HE100, respectivas noturnas, dobra e intrajornada indenizada zeradas. O segundo par contribui com 1.287 min trabalhados e 480 min noturnos, integralmente após o marco de saída de 17/10 às 05:00. A cauda não gera intra indenizada sem autorização. (`app/ponto/motor_calculo_v2.py:1928-1948,3054-3099`; `app/ponto/calculador/regras.py:850-868`; valores do anexo x_2).
- **Atenção à cura:** deslocar o dia do juiz sozinho afastaria a janela pela L-084 do par no HEAD, pois ambas as pontas do segundo par ficariam distantes. Pela L-084 do dia inteiro, a primeira entrada está somente 4,622 min distante e apenas a última saída está longe. A lei não autoriza afastar a janela nesse caso. (`app/docs/LEIS.md:118`; `app/ponto/motor_calculo_v2.py:1743-1785,2186-2203`).
- A recusa sistêmica de 5 min deve ser revista se a pendência viva ultrapassar o limite cadastrado, mantendo a trilha. Os 747 min pagos indevidamente não representam automaticamente o valor da pendência. O limite de decisão, a pendência rejulgada e o resultado financeiro executado estão [nao verificado]. (`app/docs/PROMPTS.md:1226,1228`; `app/ponto/portas/he.py:461-520`).
- O corte da entrada antecipada em obra própria pode acrescentar 4,622 min trabalhados conforme a classe aplicável, totalizando 1.771,622 min; aplicação ao caso [nao verificado]. (`app/docs/CORTES.md:704,715`).

## 18/12 22:17 · sessao c379b75ff3db · - · - · origem=Ronald (tmux)

**16/10 é o dia da jornada.** O vão real de 180 minutos satisfaz a regra de continuidade de 6 h, vinculada à L-085. O corte de 11 h do V3 foi substituído pelo V6, reafirmado após encerramento da PAR. A regra posterior de evidência de fim da jornada usa o vão instantâneo e exige autoridade única. (`LEIS.md:119`, `PROMPTS.md:2829,2852,3494,3497`, `CORTES.md:710`).

O juiz atual usa o dia civil quando a entrada ocorre depois do marco final da véspera. Aqui, 08:00 supera 05:00. O motor, corretamente quanto à pertença deste par, herda 16/10. A autorização de 17/10 não autoriza esse trabalho. (`turnos.py:293-317`, `motor_calculo_v2.py:2663-2693`).

A solução estrutural deve corrigir a autoridade do dia, reaproveitando a autoridade de vão prevista no QUATRO-B, e impedir pagamento de HE recusada. O `!` antigo do vão exige valor igual e pertence à VAO-DA-JORNADA-JUIZ. O `!` condicionado das linhas 2663–2690 continua ineficaz. (`PROMPTS.md:3497,3609,3787`, `BACKLOG.md:2397,2538`).

Limitar o fecho com aviso para esconder a herança contrariaria o alcance pela classe e o teto convertido em aviso. Reproduzir o predicado do motor em `turnos.py` criaria uma segunda autoridade. A lista ao DP é cabível para diferenças e dados, mas insuficiente para divergência estrutural. (`CORTES.md:710,714`, `LEIS.md:124,146,156`, `PROMPTS.md:3497`).

Os outros 18 já apresentam concordância de dia e HE zero segundo o anexo x_1. O impacto de uma cura geral ou filtro por vão sobre seus predecessores e os 10.019 dias sem leitura do motor está [nao verificado].

## 18/12 22:15 · sessao cd1d67e1783c · UI-SETAS-CLASSE · verificador · origem=Code

RESUMO: bloqueia 2 | fila 8 | proximo: completar a invalidação das respostas da gaveta diante de qualquer troca de recorte ou escritor | onde: app/templates/core/_drawer_generico.html:12-48

## 1. Conferência do laudo anterior

| Item de s14 | Resultado em s16 | Evidência |
|---|---|---|
| Bloqueio 1 — Resposta antiga na gaveta da Folha | **Fechou no cenário original** | `app/templates/core/_drawer_generico.html:30-48,83-89` |
| Fila 1 — Navegação e recortes parciais | Aberta | `app/templates/ponto/fechamento.html:37-60` |
| Fila 2 — Visibilidade e sanitização | Aberta | `app/folha/views.py:134-145,348-361,622-626` |
| Fila 3 — Custo da prévia automática | Aberta | `app/folha/fora_da_folha.py:150-178` |
| Fila 4 — Fixture sem produtor vivo | Aberta | `app/folha/tests/test_volta_do_fechamento.py:186-193` |
| Fila 5 — Limites do selo | Aberta, com melhora | `app/folha/tests/test_fechamento_para_folha.py:567-652` |
| Fila 6 — Competência civil e relógio | Aberta | `app/folha/views.py:93-105` |
| Fila 7 — Comentário falso | Aberta | `app/templates/folha/retrato_folha.html:26` |

A cura de s15 efetivamente impede que uma abertura superada escreva o fragmento, execute o callback ou entregue o corpo pela promessa. Fechar também invalida a abertura pendente. `app/templates/core/_drawer_generico.html:12-48,83-89`

## 2. PRONTO

| Caminho | Resultado |
|---|---|
| Fechamento → atalho Exportar | Preserva o trio selecionado no clique. `app/templates/ponto/fechamento.html:88` |
| Fechamento → menu Folha | Preserva o mesmo trio. `app/templates/base.html:259,345-356` |
| Fechamento → Voltar à Folha | Recupera o recorte empacotado na ida. `app/templates/folha/index.html:18-24,44-57` |
| Fechamento → Voltar a Exportar | Recupera o recorte quando existe envelope de origem. `app/folha/views.py:405-414,738-745` |
| Retrato → menu Folha | Recupera o recorte inicial ou o selecionado posteriormente. `app/templates/folha/retrato_folha.html:28-50` |

**O clique específico do aval está atendido pelo código.** Uma empresa visível em 11/2026 chega selecionada em ambas as telas, inclusive quando o mês civil é dezembro. `app/folha/views.py:95-105` `app/folha/tests/test_fechamento_para_folha.py:173-207,333-347`

Execução com J.A em produção [nao verificado].

**FILA 1 — Perdas de recorte restantes.**

- Todas as empresas em 11/2026 abre Folha sem empresa, no mês civil. `app/folha/views.py:99-105`
- Filtrar no Fechamento perde o envelope de volta. Avançar competência conserva o envelope anterior. `app/templates/ponto/fechamento.html:37-60`
- Abrir pelo menu de contexto do navegador pode utilizar o endereço anterior à troca, pois a atualização ocorre no evento `click`. `app/templates/base.html:345-356`
- Partir de Todas as empresas e selecionar E mantém o atalho Raio-X ausente até submeter o filtro. `app/templates/ponto/fechamento.html:53-60,89`

## 3. SEMÂNTICA

| Etapa | Escritor ou leitor |
|---|---|
| Chegada | `_seletores_folha` resolve o GET e a seleção visível. `app/folha/views.py:88-113` |
| Formulário | Os seletores recebem o trio resolvido. `app/templates/folha/index.html:95-129` `app/templates/folha/exportar.html:28-49` |
| Prévia | HTMX envia o trio e `dias_que_seguram` classifica a competência. `app/folha/views.py:348-361` |
| POST | Os campos do formulário principal ou os ocultos da prévia fornecem o trio. `app/templates/folha/index.html:87-137` `app/folha/views.py:465-475` |
| TXT | O POST sanitizado alimenta a classificação, a montagem, o nome e o registro do arquivo. `app/folha/views.py:134-158,204-210,260-303` |

Com corte 21, competência 11/2026 significa 21/10–20/11. O valor padrão da chegada continua sendo o mês civil. `app/ponto/janelas.py:22-45` `app/folha/views.py:93-105`

A prévia antiga é removida quando os seletores mudam. Os formulários ficam independentes e o TXT utiliza os parâmetros efetivamente submetidos. O contraexemplo do POST contendo a empresa anterior permanece corrigido. `app/templates/folha/index.html:85-99` `app/templates/folha/exportar.html:23-27` `app/folha/tests/test_fechamento_para_folha.py:361-416`

TXT incorreto efetivamente gerado em produção [nao verificado].

## 4. VISIBILIDADE

| Entrada | Resultado na chegada |
|---|---|
| Usuário sem a ação necessária | Redirecionamento ao dashboard. `app/folha/views.py:117-122,480-482` |
| Empresa inexistente, inativa ou de diagnóstico | Empresa vazia, competência civil. `app/folha/views.py:95-105` `app/colaboradores/queries.py:78-87` |
| Empresa textual ou ID excessivo | Mesmo fallback. `app/core/sanitiza.py:11-27` |
| Empresa válida, mês 0 ou 13 | Mês civil. `app/core/sanitiza.py:30-31` |
| Empresa válida, ano fora de 2000–2100 | Ano civil. `app/core/sanitiza.py:34-35` |
| Somente empresa válida | Mês e ano civis. `app/folha/views.py:99-105` |
| Somente mês e ano | Empresa vazia, competência civil. `app/folha/views.py:99-105` |

**FILA 2 — Portas diretas com validações diferentes.**

- A prévia consulta `Empresa.objects.get` e converte mês e ano com `int`. Empresa inativa pode ser consultada e mês 13 pode provocar erro na janela. `app/folha/views.py:348-361` `app/ponto/janelas.py:22-33`
- O Raio-X entrega o ID bruto ao ORM. `empresa=lixo` pode falhar antes da validação de competência. `app/folha/views.py:622-626`
- O POST sanitiza competência, mas consulta o gerente geral de empresas. O Retrato também consulta esse gerente. `app/folha/views.py:134-145` `app/folha/views_retrato.py:149-166`

A visibilidade do dropdown é determinada pela atividade e pelo CNPJ. O RBAC verifica ações do usuário. `app/colaboradores/queries.py:78-87` `app/colaboradores/mixins.py:322-331`

O código SaaS configura isolamento por schema. Vazamento entre clientes e aplicação dessa configuração na produção [nao verificado]. `app/config/settings/saas.py:34-95`

## 5. CHEGADA SEM RECORTE

O menu das demais telas conserva o comportamento da main descrito no diff fornecido. Empresa vazia, mês e ano civis, sem prévia automática. `app/templates/base.html:259` `app/folha/views.py:93-105` `app/templates/folha/index.html:97` `app/templates/folha/exportar.html:30`

**FILA 3 — Custo automático.** Uma empresa válida na chegada dispara a classificação de exportação e o detalhamento individual dos dias retidos. `app/folha/views.py:361` `app/folha/fora_da_folha.py:150-178`

A prévia consulta o estado da porta. O disparo da medição e o registro da exportação pertencem ao caminho POST. `app/folha/porta_export.py:1367-1459` `app/folha/views.py:156-158,298-303`

Custo real para J.A [nao verificado].

## 6. CASCAS

- São duas cascas distintas. A autoridade `app_shell` fornece `base_tpl`. As telas Folha, Exportar, Fechamento e Retrato estendem diretamente `base.html`. `app/core/context_processors.py:194-210` `app/templates/folha/index.html:1` `app/templates/folha/exportar.html:1` `app/templates/ponto/fechamento.html:1` `app/templates/folha/retrato_folha.html:1`
- Os blocos novos do menu ficam vazios nas demais telas administrativas. O ouvinte retorna quando inexiste formulário associado. `app/templates/base.html:259,345-348`
- O Retrato mantém seu formulário durante as substituições parciais HTMX. O selo exercita trocas sucessivas da empresa e competência. `app/templates/folha/retrato_folha.html:36-55` `app/folha/tests/test_fechamento_para_folha.py:282-331`
- Voltar pelo navegador pode reconstruir o recorte original da URL. O `pageshow` força recarga em restauração do cache e a URL prevalece sobre a preferência. Permanece na fila 1. `app/static/pwa.js:431` `app/folha/views_retrato.py:155-159`

Smoke de restauração pelo navegador, página inteira inserida por HTMX e WebView [nao verificado].

## 7. RAIO-X

| Caso | Resultado |
|---|---|
| Troca em Exportar | Limpa prévia e Raio-X, cancela a resposta pendente. `app/templates/folha/exportar.html:23-27` |
| Prévia e Raio-X simultâneos | Sincronizações independentes. `app/templates/folha/exportar.html:24,56` |
| Dois cliques em Exportar | `hx-sync` substitui a requisição anterior. `app/templates/folha/exportar.html:56` |
| Dois cliques na gaveta | Apenas a abertura vigente escreve. `app/templates/core/_drawer_generico.html:12-48` |
| Fechar e reabrir com outro recorte | Resposta e erro antigos são descartados. `app/templates/core/_drawer_generico.html:30-48,83-89` |
| Todas as empresas | Exportar devolve mensagem de seleção e Folha exige empresa. `app/folha/views.py:622-626` `app/templates/folha/index.html:34-38` |
| Cabeçalho | A razão social passa por `escape` no produtor comum do fragmento. `app/folha/views.py:674-678` |

### BLOQUEIA 1 — Troca de recorte com a gaveta ainda aberta

Contraexemplo deduzido do código.

1. Abrir Raio-X de E, 11/2026. `app/templates/folha/index.html:30-38`
2. Alcançar pelo teclado o seletor de mês e trocar para outubro. A gaveta utiliza uma sobreposição visual e os campos da página continuam habilitados. `app/templates/core/_drawer_generico.html:3-9,16-22` `app/templates/folha/index.html:91-129`
3. A troca limpa somente a prévia. A abertura do Raio-X permanece vigente e sua resposta de novembro ainda pode ser escrita. `app/templates/folha/index.html:91-92` `app/templates/core/_drawer_generico.html:30-31`

O contrato de acompanhar toda troca de recorte permanece incompleto nesse caminho. A reprodução pelo teclado em navegador [nao verificado].

## 7b. GAVETA GENÉRICA

### Censo dos chamadores

| Chamador | Efeito da cura |
|---|---|
| Folha, Raio-X e Rescisão | Prevalece a última abertura. `app/templates/folha/index.html:16,37-38` |
| Retrato, Raio-X e ficha | Mesmo comportamento. `app/templates/folha/_retrato_barra.html:74` `app/templates/folha/_retrato_lista.html:61` `app/templates/folha/_retrato_raiox.html:70` |
| Retrato, editor | O callback ativa o script somente na abertura vigente. `app/templates/folha/_retrato_o_que_fazer.html:79-86` |
| Atendimento, arquivados e validação em lote | A abertura superada perde o direito de escrever. `app/templates/chamados/meu_atendimento.html:45` `app/templates/chamados/painel_gestao.html:17,435` |
| Atendimento, Raio-X | O callback instala os eventos das linhas vigentes. `app/templates/chamados/painel_gestao.html:647-660` `app/templates/chamados/partials/_raiox_lente.html:5` |
| Holerites | As aberturas iniciais passam pela proteção. `app/templates/holerite/_quadrinho_celula.html:17` `app/templates/holerite/historico_lotes.html:7` `app/templates/holerite/lista_dp.html:12` |
| Ausências e férias | Prevalece a última ficha solicitada. `app/templates/ponto/ausencias.html:229` `app/templates/ferias/lista.html:81` |
| Benefícios e diagnósticos | Prevalece o último painel solicitado. `app/templates/colaboradores/beneficios_lista.html:86` `app/templates/colaboradores/partials/_ps_linha.html:4` `app/templates/colaboradores/partials/pendencias_disputa.html:10` |
| Cadastro | O consumidor da promessa verifica `corpo` antes de restaurar o calendário. `app/templates/core/_drawer_generico.html:124-132` |
| Postos | O callback inicializa o mapa da abertura vigente. `app/templates/colaboradores/postos.html:65-73` |

A restauração de posição pode provocar outra abertura durante o evento `contexto-volta:conteudo`. A verificação posterior ao evento protege o retorno da primeira promessa. `app/templates/core/_posicao_volta.html:144-165` `app/templates/core/_drawer_generico.html:42-43`

Dependência legítima de executar uma resposta superada depois de fechar [nao verificado].

### BLOQUEIA 2 — Escritores concorrentes fora da proteção

Há produtores efetivos capazes de substituir o conteúdo da abertura vigente.

**Contraexemplo em Postos**

1. Abrir posto A e solicitar um vínculo ou desvínculo. `app/templates/colaboradores/postos.html:65,129-136`
2. Fechar a gaveta e abrir posto B. `app/templates/core/_drawer_generico.html:83-89` `app/templates/colaboradores/postos.html:65`
3. O POST de A retorna seu painel, e `reinjeta` busca o corpo global e escreve nele. O B pode estar selecionado na lista enquanto o painel exibe A. `app/colaboradores/views.py:693-746` `app/templates/colaboradores/postos.html:63-65,94-101`

**Contraexemplo em Holerites**

O DP inicia a análise de um lote, fecha a gaveta e abre o quadrinho de outra empresa. O POST anterior conserva como alvo `#drawer-geral-corpo`. Seu retorno contém o progresso ou a prévia do lote anterior, podendo substituir o conteúdo sob o título da empresa posterior. Há formulário de publicação com o ID daquele lote. `app/templates/holerite/_lote_drawer.html:17-19` `app/templates/holerite/_quadrinho_celula.html:17` `app/holerite/views.py:1724-1735` `app/templates/holerite/_lote_progresso.html:120-124`

O HTMX local conserva o alvo no contexto da requisição. A identidade criada por s15 é verificada somente dentro da cadeia de `abrirDrawer`. `app/core/tests/vendor/htmx-1.9.10.min.js:1` `app/templates/core/_drawer_generico.html:23-48`

São caminhos preexistentes, com mistura de conteúdo ainda possível após a cura compartilhada. Ocorrência real ou publicação de lote errado [nao verificado].

Outros escritores diretos encontrados:

- Mapas escrevem título e corpo sem trocar a identidade da abertura. `app/templates/chamados/fio_colaborador.html:312-318` `app/templates/chamados/painel_gestao.html:606-612` `app/static/js/geo-colab-map.js:33-44`
- Buscas internas de arquivados escrevem no corpo global quando recebem resposta. Ativação desses scripts pelo fluxo normal da gaveta [nao verificado]. `app/templates/chamados/partials/_busca_arquivados.html:64-72` `app/templates/chamados/partials/_meus_arquivados.html:45-52`

### FILA 8 — Reinjeção do script e cobertura das duas cascas

Ambas incluem o mesmo partial, portanto recebem a cura. `app/templates/base.html:416` `app/templates/base_app.html:154`

Se o script executar novamente no mesmo documento, reinicializa `aberturaDrawerAtual` e registra ouvintes adicionais. Uma abertura pendente pode ser invalidada pela reinicialização. Dois ouvintes de Escape também podem fechar o lightbox e a gaveta no mesmo gesto. `app/templates/core/_drawer_generico.html:12,90-97,138-140`

Reinserção efetiva preservando a gaveta anterior em produção [nao verificado].

## 8. SELO

O anexo informa **50 testes verdes, RED de s15 com quatro falhas e dez mutantes mortos**, dos quais cinco pertencem à cura da gaveta. `x_3_red_mutantes.txt:1-12` [nao verificado]

Os novos testes mordem pela regra: [nao verificado]

- Identidade do fragmento preservada após resposta atrasada.
- Ausência de callback e evento da abertura superada.
- Promessa antiga resolvida com `undefined`.
- Uma única escrita e sequência correta de processamento na abertura vigente.

`app/folha/tests/test_fechamento_para_folha.py:592-603,635-652`

**FILA 4 — Fixture impossível pelo produtor vivo.** A retenção `nao_aprovado` continua sendo fabricada pelo mock para fazer nascer uma seta. O juiz declara aprovação como consequência da geração e deixou de emitir esse motivo. `app/folha/tests/test_volta_do_fechamento.py:186-193` `app/folha/export.py:879-892,968-972`

**FILA 5 — Limites do selo.** As empresas da fixture são representáveis pelo modelo. Os testes novos entregam fragmentos reais, mas a elegibilidade é fabricada nos testes de prévia, o POST é interceptado e a preferência testada usa chave artificial. `app/colaboradores/models.py:40-44` `app/folha/tests/test_fechamento_para_folha.py:164-207,398-416,567-574`

## 9. CLASSES HISTÓRICAS

**FILA 6 — Competência civil e relógio.** Em 25/12/2026, com corte 21 e somente empresa no GET, a Folha seleciona 12/2026 enquanto `janela_atual` responde 01/2027. O desvio segue registrado no juiz K8. `app/folha/views.py:93-105` `app/ponto/janelas.py:36-45,72-75` `app/core/juizes.py:837`

Permanece também a leitura independente do relógio entre classificação e detalhamento dos dias. `app/folha/fora_da_folha.py:141-152` `app/folha/export.py:1432-1439`

**FILA 7 — Comentário falso.** O Retrato afirma estar fora do menu, embora seja o destino de Fechamento. `app/templates/folha/retrato_folha.html:26` `app/templates/base.html:153`

| Classe histórica | Resultado |
|---|---|
| Segundo juiz do seletor | Chegadas consolidadas em `_seletores_folha`. Fila 6. |
| Derivação paralela | Bloqueios 1 e 2, fila 1. |
| Relógio fora da borda | Fila 6. |
| Selo sem mordida | Filas 4 e 5. |
| Campo com dois significados | Fila 6. |
| Órfão deixado pela volta | Fila 4. |
| Comentário falso | Fila 7. |

**Veredito:** o clique do aval e o bloqueio anterior estão corrigidos no código. A gaveta ainda admite divergência por troca de recorte sem fechamento e por escritores concorrentes que escapam à identidade da abertura. `app/templates/folha/index.html:34-38,91-99` `app/templates/core/_drawer_generico.html:12-48` `app/templates/colaboradores/postos.html:94-101`

Identidade Git do hash, execução independente da suíte e efeitos em produção [nao verificado]. [nao verificado]

## 18/12 22:14 · sessao c1f151c4036d · ESCADA-PELA-COTA-1312-1825 · construtor · origem=Code

RESUMO: verde | proximo: Code conferir RED-CERTO e sessao rodar selo integral | onde: bin/disjuntor.py:2930

## 1. Diff por função

| Local | Alteração |
|---|---|
| `bin/disjuntor.py:2930` | `_b4_transicao` concentra a observação e a transição de estado sob a mesma trava nas duas portas. Remove somente `b4_para` quando desarmada. |
| `bin/disjuntor.py:2958` | Recupera a observação e o AVISO quando o estado está indisponível. Confere `gravou` e registra a falha de desarme. |
| `bin/disjuntor.py:2972` | `b4_decide` utiliza a transição comum e preserva a negativa do Agent com escada armada. |
| `bin/disjuntor.py:2997` | `b4_stop` utiliza a mesma transição, com a guarda DIFF/apply e a autorização por handoff. |
| `bin/tests/test_hook_stop_vivo.sh:51` | Confere a existência do hook após a escolha da cópia. |
| `bin/tests/test_hook_stop_vivo.sh:59` | Exige RC 0 e decisão recém-gravada na trilha temporária. O silêncio exige `ALLOW fila 1 vazia`. |
| `bin/tests/test_disjuntor.sh:747` | Rearme serial com reset absoluto fixo. |
| `bin/tests/test_disjuntor.sh:767` | Testemunhas novas de concorrência, indisponibilidade, persistência e ilegibilidade. |
| `bin/tests/test_disjuntor.sh:1017` | Fotografia adicional dos logs após o controle e testes de execução defeituosa do hook copiado. |
| `bin/tests/test_disjuntor.sh:2623` | Mutantes adaptados ao redesenho e novas cobranças registradas no inventário. |

O auxiliar `_b4_desarma` foi retirado. A transição usa o escritor existente `_com_estado`. `bin/disjuntor.py:367`, `:2930`.

## 2. RED e cura

Os casos foram executados com `python -B` e `PYTHONDONTWRITEBYTECODE=1`, extraindo as funções do selo candidato e utilizando cópias temporárias dos instrumentos.

**Base:** 11 passaram e quatro falharam.

**Cura:** 15 passaram.

| Caso | RC base | RC cura | Referência |
|---|---:|---:|---|
| `escada_rearme_concorrente` | 1 | 0 | `bin/tests/test_disjuntor.sh:767` |
| `escada_estado_indisponivel` | 1 | 0 | `bin/tests/test_disjuntor.sh:836` |
| `escada_desarme_sem_gravar` | 1 | 0 | `bin/tests/test_disjuntor.sh:866` |
| `escada_rearme_ilegivel` | 0 | 0 | `bin/tests/test_disjuntor.sh:914` |
| `hook_stop_vivo_execucao` | 1 | 0 | `bin/tests/test_disjuntor.sh:1041` |
| `hook_stop_vivo_isolado` | 0 | 0 | `bin/tests/test_disjuntor.sh:1017` |
| `escada_rearme` | 0 | 0 | `bin/tests/test_disjuntor.sh:747` |
| `escada_cota` | 0 | 0 | `bin/tests/test_disjuntor.sh:687` |
| `escada_estado_sem_disparo` | 0 | 0 | `bin/tests/test_disjuntor.sh:954` |
| `escada_leitura` | 0 | 0 | `bin/tests/test_disjuntor.sh:975` |
| `escada_aviso_stop` | 0 | 0 | `bin/tests/test_disjuntor.sh:1003` |
| `escada_aviso_precisao` | 0 | 0 | `bin/tests/test_disjuntor.sh:1011` |
| `b4` | 0 | 0 | `bin/tests/test_disjuntor.sh:623` |
| `b4_sem_freio` | 0 | 0 | `bin/tests/test_disjuntor.sh:1092` |
| `escada_palavra` | 0 | 0 | `bin/tests/test_disjuntor.sh:673` |

Saídas completas em [base.log](/tmp/tmp.tIZwwEjLUA/c4-prova/base.log) e [cura.log](/tmp/tmp.tIZwwEjLUA/c4-prova/cura.log).

### Diagnósticos do RED

**D2 — concorrência.** A base apresentou:

```text
Agent: disparo posterior apagado: {'sentinela': 42}
Stop: disparo posterior apagado: {'sentinela': 42}
```

A sincronização utiliza eventos de leitura, contenção da trava e conclusão do Stop concorrente. `bin/tests/test_disjuntor.sh:767`.

**D3 — estado indisponível e persistência.** A base apresentou:

```text
trava/80: Agent nao passou com AVISO novo [nao verificado]
trava/ilegivel: Agent nao passou com AVISO novo [nao verificado]
ilegivel/80: Agent nao passou com AVISO novo [nao verificado]
ilegivel/ilegivel: Agent nao passou com AVISO novo [nao verificado]
Agent: confirmacao da falha de desarme ausente
Stop: confirmacao da falha de desarme ausente
```

A falha de persistência foi reproduzida por `PermissionError` injetado no `os.replace` do estado. A testemunha verifica os bytes conservados no disco, a linha de diagnóstico, a tentativa seguinte e a exigência de novo handoff. `bin/tests/test_disjuntor.sh:836`, `:866`.

**D4 — RED já verde na base.** As cinco formas de ilegibilidade, partindo de disparo atendido, passaram também na base. A testemunha foi mantida e derruba os mutantes que condicionam o desarme à medida legível ou apagam as demais chaves. `bin/tests/test_disjuntor.sh:914`.

**D5 — execução do selo.** A base aceitou os quatro hooks defeituosos com RC 0. Saída na cura:

```text
ausente: selo vermelho (rc=1)
rc: selo vermelho (rc=1)
sem_decisao: selo vermelho (rc=1)
raiz_errada: selo vermelho (rc=1)
CASO hook_stop_vivo_execucao rc=0
```

O controle com hook que efetivamente decide também passou. A testemunha de isolamento passou na base e na cura. `bin/tests/test_disjuntor.sh:1017`, `:1041`.

## 3. Mutantes executados

**37 mutantes, 37 casos vermelhos**, com âncoras encontradas e código mutado sintaticamente válido. [mutantes.log](/tmp/tmp.tIZwwEjLUA/c4-prova/mutantes.log).

| Mutante e regra retirada | Caso que falhou | RC | Declaração |
|---|---|---:|---|
| `escada-observa-fora-trava` — observa antes da trava | `escada_rearme_concorrente` | 1 | `bin/tests/test_disjuntor.sh:2643` |
| `escada-stop-desarma-medida-velha` — remove pela observação anterior | `escada_rearme_concorrente` | 1 | `bin/tests/test_disjuntor.sh:2650` |
| `escada-aviso-apos-estado` — posterga AVISO para após operação falível | `escada_estado_indisponivel` | 1 | `bin/tests/test_disjuntor.sh:2658` |
| `escada-descarte-gravou` — descarta confirmação da gravação | `escada_desarme_sem_gravar` | 1 | `bin/tests/test_disjuntor.sh:2670` |
| `escada-so-desarma-legivel` — conserva disparo com cota ilegível | `escada_rearme_ilegivel` | 1 | `bin/tests/test_disjuntor.sh:2671` |
| `escada-apaga-estado` — substitui `pop` por `clear` | `escada_rearme_ilegivel` | 1 | `bin/tests/test_disjuntor.sh:2672` |
| `escada-cota-limiar-estrito` — troca `>=` por `>` | `escada_cota` | 4 | `bin/tests/test_disjuntor.sh:2627` |
| `escada-cota-igual` — troca `>=` por `==` | `escada_cota` | 20 | `bin/tests/test_disjuntor.sh:2632` |
| `hook-stop-vivo-sem-rc` — descarta RC do hook | `hook_stop_vivo_execucao` | 1 | `bin/tests/test_disjuntor.sh:2677` |
| `hook-stop-vivo-sem-trilha` — dispensa decisão na trilha | `hook_stop_vivo_execucao` | 1 | `bin/tests/test_disjuntor.sh:2678` |
| `hook-stop-vivo-raiz-sem-base` — usa raiz julgada na fase sem base | `hook_stop_vivo_isolado` | 5 | `bin/tests/test_disjuntor.sh:2679` |
| `hook-stop-vivo-copia-inexistente` — aponta para hook ausente | `hook_stop_vivo_isolado` | 5 | `bin/tests/test_disjuntor.sh:2676` |
| `escada-stop-sem-guarda` — retira proteção DIFF/apply | `escada_cota` | 22 | `bin/tests/test_disjuntor.sh:2623` |
| `escada-cota-limiar-99` — sobe limiar para 99 | `escada_cota` | 4 | `bin/tests/test_disjuntor.sh:2626` |
| `escada-cota-ilegivel-arma` — arma com medida ilegível | `escada_cota` | 14 | `bin/tests/test_disjuntor.sh:2628` |
| `escada-cota-sem-ramo` — retira acionamento por cota | `escada_cota` | 4 | `bin/tests/test_disjuntor.sh:2631` |
| `escada-rearme-agent` — retira desarme do Agent | `escada_rearme` | 4 | `bin/tests/test_disjuntor.sh:2633` |
| `escada-rearme-stop` — retira desarme do Stop | `escada_rearme` | 8 | `bin/tests/test_disjuntor.sh:2634` |
| `escada-estado-regrava` — força gravação desnecessária | `escada_estado_sem_disparo` | 1 | `bin/tests/test_disjuntor.sh:2635` |
| `escada-cota-rele-agent` — relê medida no Agent | `escada_leitura` | 1 | `bin/tests/test_disjuntor.sh:2636` |
| `escada-cota-rele-stop` — relê medida no Stop | `escada_leitura` | 1 | `bin/tests/test_disjuntor.sh:2637` |
| `escada-stop-aviso-calado` — retira AVISO do Stop | `escada_aviso_stop` | 2 | `bin/tests/test_disjuntor.sh:2642` |
| `escada-aviso-arredonda` — arredonda a medida | `escada_aviso_precisao` | 2 | `bin/tests/test_disjuntor.sh:2673` |
| `hook-stop-vivo-sem-raiz` — retira raiz temporária | `hook_stop_vivo_isolado` | 1 | `bin/tests/test_disjuntor.sh:2674` |
| `hook-stop-vivo-base-escapa` — dispensa cópia na ausência da base | `hook_stop_vivo_isolado` | 6 | `bin/tests/test_disjuntor.sh:2675` |
| `escada-sem-palavra` — retira gatilho pela palavra | `escada_palavra` | 2 | `bin/tests/test_disjuntor.sh:2680` |
| `escada-qualquer-lugar` — aceita palavra em qualquer posição | `escada_palavra` | 5 | `bin/tests/test_disjuntor.sh:2681` |
| `escada-le-harness` — aceita mensagem do harness | `escada_palavra` | 3 | `bin/tests/test_disjuntor.sh:2682` |
| `escada-le-tool-result` — aceita resultado de ferramenta | `escada_palavra` | 3 | `bin/tests/test_disjuntor.sh:2683` |
| `freio-religado-agent` — volta freio gradual do Agent | `b4_sem_freio` | 1 | `bin/tests/test_disjuntor.sh:2594` |
| `freio-religado-codex` — volta freio do Codex | `b4_sem_freio` | 5 | `bin/tests/test_disjuntor.sh:2597` |
| `freio-religado-estado` — volta indicação de freio | `b4_sem_freio` | 11 | `bin/tests/test_disjuntor.sh:2600` |
| `b4-aviso-calado` — suprime AVISO numérico | `b4_sem_freio` | 2 | `bin/tests/test_disjuntor.sh:2601` |
| `P5-diff-cala-tudo` — suspende também negativa B4 | `b4` | 23 | `bin/tests/test_disjuntor.sh:2869` |
| `P6-nan-na-cota` — aceita NaN no leitor | `b4` | 5 | `bin/tests/test_disjuntor.sh:2872` |
| `P6-nan-na-statusline` — aceita NaN no produtor | `b4` | 16 | `bin/tests/test_disjuntor.sh:2873` |
| `P7-tipo-solto` — dispensa validação do payload | `b4` | 18 | `bin/tests/test_disjuntor.sh:2874` |

## 4. Limite aceito em D3

**Se a gravação falhar e nenhuma nova observação desarmada ocorrer antes do retorno a 98%, a autorização antiga ainda vale.** A falha fica registrada na trilha e a próxima observação desarmada tenta remover novamente o disparo. `bin/disjuntor.py:2959`, `:2967`, `:3006`.

## 5. Conferência final

- LEI-AKITA: origem `escada`, testemunha `ler_cota_e_reset`, portas `b4_decide` e `b4_stop`. Juízes novos: 0. `bin/disjuntor.py:2820`, `:2913`, `:2972`, `:2997`.
- Inventário de casos, controles e mutantes conferido, sem nomes ausentes ou duplicados. `bin/tests/test_disjuntor.sh:2982`.
- `bash -n` e `git diff --check` passaram. O diff contém os três arquivos autorizados.
- `find` em `bin/` e `app/` retornou vazio para `__pycache__`.
- Cópia sem commit. [nao verificado]

**Pendências:** selo integral, execução da fila integral de controles e mutantes, certificação pelo Code, opus final e APROVA-DIFF [nao verificado]. B5 permanece para após o pouso da LIMPEZA-3-ORIGEM, conforme D6 do brief. [nao verificado]

A ocorrência dos cenários em produção permanece [nao verificado].

## 18/12 22:13 · sessao efbae5ae4609 · DIA-DA-BATIDA-JUIZ-UNICO · leitura · origem=Code

RESUMO: vermelho | bloqueia 1 | proximo: medir o impacto e corrigir a alimentação do juiz histórico | onde: app/ponto/turnos.py:1950

A cópia contém a B3 descrita no anexo. A confirmação criptográfica do HEAD está [nao verificado], pois a cópia não contém `.git`.

## 1. Causa

**Hipótese confirmada, com um segundo defeito no consumo do mapa.**

O caminho completo é:

| Sítio | Comportamento |
|---|---|
| `app/ponto/turnos.py:1864` | `turnos_do_colab` consulta o histórico. |
| `app/ponto/turnos.py:3222` | O carregador fornece `marcos_dna_periodo`. |
| `app/escala/utils.py:85` | O mapa contém exclusivamente dias com DNA e marcos preenchidos. |
| `app/ponto/turnos.py:1926` | O dono de cada dia é consultado corretamente. |
| `app/ponto/turnos.py:1898` | Os marcos de reserva saem dos atributos crus do template, via `marcos_do_template`. |
| `app/ponto/turnos.py:1950` | O segmento entrega esses marcos e o mapa ao pareador. |
| `app/ponto/turnos.py:1218` | `_ivm_de` procura a pausa pela data civil da batida. |

No sábado do teste, o template declara 09–18, pausa 12–13. A S12:01 está a um minuto da pausa e a 181 minutos da borda mais próxima do template. O pareador a consome como interna. O turno permanece aberto e `_completude` contabiliza zero saídas externas, produzindo `incompleto 0<1`. `app/ponto/tests/test_completude_marcos_do_dia.py:25`, `app/ponto/turnos.py:1366`, `app/ponto/management/commands/reconciliar_fantasmas.py:111`.

**Preencher o mapa sozinho é insuficiente.** Mesmo se receber `(08:00, 12:00, None, None)`, `_ivm_de` encontra `_cand` vazio e retorna a pausa crua do template. O empate de distância entre pausa e borda continua favorecendo a pausa. `app/ponto/turnos.py:1218–1224`, `app/ponto/turnos.py:1371`.

## 2. Decisão pela lei viva

**DECIDIDO PELA LEI L-001, L-020 e CLAUDE.md seção 4 — defeito do juiz.**

| Situação | Autoridade |
|---|---|
| Dia sem célula | Vínculo dono do dia, consultando os marcos do dia da semana. `app/escala/alimentacao.py:255`, `app/escala/models.py:335`, `app/escala/models.py:1280`. |
| Célula com marcos | DNA congelado. `app/escala/models.py:1271`. |
| Célula existente com marcos nulos | A previsão conserva seu contrato de consulta ao template. A pausa declarada para o realizado é vazia. `app/escala/models.py:1282`, `app/escala/models.py:1349`. |

A distinção do terceiro caso é expressa no corte RESPOSTAS-COERENCIA-1.5, que preserva a previsão com pausa do template quando os marcos são nulos. A regra R4 de `intervalo_do_dia` impede descontar do realizado uma pausa que a célula jamais declarou. `app/docs/CORTES.md:555`, `app/escala/models.py:1282–1311`.

### Portas de produção

**Batida apurável sem célula é um estado alcançável.**

- A API consulta o vínculo e registra a batida pela porta comum. `app/api/views_core.py:575`, `app/api/views_core.py:648`.
- PWA e regularização externa também alimentam essa porta. `app/ponto/services/triagem_batida.py:713`, `app/chamados/services/regularizacao_ext.py:53`.
- `registrar_batida` cria a batida sem exigir célula. `batidas_apuraveis` seleciona pelo estado de retratação, colaborador e instantes. `app/ponto/registro_batida.py:171–230`, `app/ponto/turnos.py:3017`.
- O cartório retorna quando falta célula. O núcleo pode materializar o turno independentemente dela. `app/ponto/services/cartorio.py:2415`, `app/ponto/nucleo.py:40`, `app/ponto/nucleo.py:90`.
- A geração de células tem janela limitada e condições de exclusão. A regeneração também pode encontrar competência lavrada e preservar um buraco. `app/ponto/management/commands/gerar_celulas.py:290`, `app/ponto/portas/celula.py:336`, `app/ponto/portas/celula.py:1460`.

**Célula existente com marcos nulos também é alcançável.** `montar_dna` declara marcos quando `trabalha is True`. Folga e dia indefinido podem produzir DNA com marcos nulos, inclusive pelas portas de geração e edição humana. `app/ponto/management/commands/gerar_celulas.py:73–109`, `app/ponto/portas/celula.py:729`, `app/ponto/portas/celula.py:1465`.

A existência de ocorrências concretas dessas duas classes nas competências 10, 11 e 12 está [nao verificado].

## 3. Quem mais lê e qual o risco

`turnos_do_colab`, `dia_das_batidas`, o julgamento de uma batida reapresentada e a leitura em lote convergem para o mesmo carregador histórico. `app/ponto/turnos.py:1876`, `app/ponto/turnos.py:3051`, `app/ponto/turnos.py:3091`, `app/ponto/turnos.py:3358`.

| Família potencialmente afetada | Leitores |
|---|---|
| Núcleo e alertas | `app/ponto/nucleo.py:40`, `app/ponto/signals.py:19`, `app/ponto/management/commands/processar_alertas_turno.py:67` |
| Faltas e abandono | `app/escala/servico_jornada.py:249`, `app/ponto/management/commands/marcar_abandono_provisorio.py:54` |
| Chamados e disputas | `app/chamados/juizes.py:464`, `app/chamados/juizes.py:2458`, `app/chamados/services/disputa_emissao.py:783` |
| Espelho, API, calendário e PDF | `app/ponto/services/espelho.py:483`, `app/api/views.py:1418`, `app/colaboradores/services/calendario.py:355`, `app/relatorios/pdf_espelho.py:252` |
| Esmeril e diagnóstico de escala | `app/ponto/services/esmeril_espelho.py:107`, `app/ponto/services/esmeril_espelho.py:186`, `app/escala/detector_proposta.py:65`, `app/escala/regua_defesa.py:353` |
| Fechamento | `app/ponto/services/fechamento.py:603`, `app/ponto/services/fechamento.py:1273`, `app/ponto/services/fechamento.py:1487` |

### Motor e dinheiro

O motor utiliza o mesmo fornecedor `marcos_dna_periodo` e o mesmo pareador por dois caminhos:

- `turnos_via_autoridade`. `app/ponto/motor_calculo_v2.py:501–522`.
- `MotorBase._turnos_do_juiz`, via `turnos_de_batidas`. `app/ponto/motor_calculo_v2.py:970–998`, `app/ponto/turnos.py:1526`.

Uma alteração restrita à alimentação de `_turnos_do_colab_puro` deixa esses dois caminhos com sua alimentação atual. Uma alteração no fornecedor compartilhado ou no pareador pode modificar períodos e dinheiro. O próprio contrato da 4-tupla documenta esse risco. `app/escala/utils.py:36–39`.

Há também efeito potencial sobre dinheiro pelo fechamento, pelas sobras de turnos e pela materialização de `turnos_abertos`. Este último participa das retenções do export. `app/ponto/services/fechamento.py:603`, `app/ponto/services/fechamento.py:1273`, `app/folha/export.py:945`, `app/folha/export.py:1096`.

O TXT lê os fechamentos gravados. Qualquer diferença efetiva em competência entregue precisa observar L-092 com a emenda L-113, preservando a fotografia anterior e medindo o impacto. `app/folha/export.py:830–849`, `app/docs/LEIS.md:127`, `app/docs/LEIS.md:160`.

Dias, valores, rubricas e competências efetivamente afetados pela cura estão [nao verificado].

## 4. Cura menor na origem

A classe da cura é **alimentar o juiz com a autoridade do dia da jornada**, preservando os estados distintos de existência da célula. `CLAUDE.md:11–21`, `CLAUDE.md:126–132`.

Sítios da cura:

1. `_turnos_do_colab_puro`, em `app/ponto/turnos.py:1922` e `app/ponto/turnos.py:1950`. Completar a alimentação histórica consultando `EC.marcos_do_dia` do vínculo dono quando faltar célula, com DNA soberano quando existir.
2. `parear_turnos`, em `app/ponto/turnos.py:1218`. Distinguir resposta explícita de ausência de pausa de ausência de informação. Para célula existente com marcos nulos, respeitar `EC.pausas_do_dia`. `app/escala/models.py:1313–1355`.
3. Os consumidores dos marcos precisam respeitar o dia da jornada durante a travessia da meia-noite. Revisar `_ivm_de`, `_bm_de`, `_vespera` e o teto do fechamento. `app/ponto/turnos.py:1218`, `app/ponto/turnos.py:1226`, `app/ponto/turnos.py:1287`, `app/ponto/turnos.py:1437`, `app/docs/LEIS.md:119`.

A cura necessita preservar os caminhos de intervalo por duração e segundo intervalo, que hoje têm guardas próprias. `app/ponto/turnos.py:1208`, `app/ponto/turnos.py:1954`, `app/escala/models.py:290`.

### Casos adicionais pela regra

| Caso | Resultado exigido | Mutante derrubado |
|---|---|---|
| Sábado com DNA congelado 08–12 sem pausa, template 09–18 com pausa 12–13. E08 S12:01. | Um turno fechado, respeitando o DNA. | Sobrescrever DNA pelo template vivo ou recuperar pausa do template quando a pausa do dia é vazia. `app/ponto/turnos.py:1221`. |
| Célula com `dna.marcos=null`, template e override declarando pausa 12–13. E08 S12:01, sem ata declarando pausa. | Saída externa fecha o turno, sem inventar pausa. | Equiparar célula existente sem marcos a célula ausente. `app/escala/models.py:1349`. |
| Sexta 23–09, pausa 07–08, sábado com override 08–12 sem pausa. E23 sexta, S07 E08 S09 sábado. | Um turno de sexta, com pausa interna 07–08. | Consultar os marcos de sábado para julgar a continuação da jornada de sexta. `app/ponto/turnos.py:1219`, `app/ponto/turnos.py:1227`, `app/docs/LEIS.md:119`. |

A execução desses três casos e seus mutantes está [nao verificado]. O teste de entrada na madrugada pertencente à véspera já existe em `app/ponto/tests/test_completude_marcos_do_dia.py:70`.

### Destino da B3

**Conservar a B3 na cópia pendente e manter o bloqueio.** O reconciliador consulta o histórico inteiro e emprega a completude como diagnóstico. O núcleo decide o encerramento. `app/ponto/management/commands/reconciliar_fantasmas.py:91`, `app/ponto/management/commands/reconciliar_fantasmas.py:179`, `app/ponto/management/commands/reconciliar_fantasmas.py:224`.

A origem da regressão está fora da lista de arquivos do brief f17. O encaixe técnico proposto é a obra existente MOTOR-LE-O-TURNO, que já possui o assunto do dia do par, como dependência do pouso da B3, sujeito à medida da ENTRADA-DE-OBRA. `app/docs/BACKLOG.md:2132`, `app/docs/BACKLOG.md:2538`.

A obrigação de corrigir a regressão permanece pelo portão de pouso. `CLAUDE.md:162–170`. Reintroduzir o pareamento com marcos fixos de d0 faria retornar o defeito histórico cobrado pelo RED da B3, `app/ponto/tests/test_reconciliar_fantasmas_paridade.py:119`.

## 5. ENTRADA-DE-OBRA

- **Já faz?** A fonte dos marcos por dia já existe. A alimentação histórica perde sua resposta quando falta célula, e o pareador perde a ausência explícita de pausa. `app/escala/models.py:335`, `app/ponto/turnos.py:1898`, `app/ponto/turnos.py:1218`.
- **Quanto afeta?** [nao verificado]. O placar raspado demonstra uma regressão de teste. Não fornece população afetada em produção. [nao verificado]
- **Cabe na origem?** Sim, pela alimentação e pelo consumo dos marcos no juiz existente. `app/ponto/turnos.py:1950`, `app/ponto/turnos.py:1218`. Abrir uma fatia adicional depende da medida prevista em `CLAUDE.md:233–238`.

### Sonda somente leitura

A sonda usa as competências das empresas, o universo apurável e o dia atribuído pelo juiz atual. Consulta o histórico inteiro para preservar a vizinhança das jornadas noturnas. `app/ponto/janelas.py:66`, `app/ponto/turnos.py:2992`, `app/ponto/turnos.py:3140`.

Compara duas alimentações experimentais no mesmo pareador:

- `marcos_do_dia` literal, inclusive sua resposta para célula nula.
- Marcos respeitando também a soberania da célula nula quanto à pausa e à ausência de marcos declarados. `app/escala/models.py:1245`, `app/escala/models.py:1313`.

A alteração experimental ocorre exclusivamente na memória do processo. Ela permite medir a sensibilidade aos marcos e à ausência explícita de pausa. O resultado final da cura, inclusive uma eventual alteração da ancoragem noturna e dos modos de intervalo, continua [nao verificado].

Envelope existente: `bin/sonda_leitura.sh:233–241`. Sonda preparada por leitura, execução [nao verificado].

```python
import inspect
from collections import defaultdict
from copy import copy
from functools import lru_cache
from unittest.mock import patch

from django.db import connection, transaction

from colaboradores.models import Colaborador
from escala.alimentacao import (
    celulas_do_periodo,
    escalas_do_periodo_por_colab,
    vinculo_do_dia,
)
from ponto.janelas import janela_fechamento
from ponto import turnos as juiz

MESES = (10, 11, 12)
ANO = 2026

# Executa uma variante exclusivamente em memoria do pareador real.
# app/ponto/turnos.py:1218-1232
fonte = inspect.getsource(juiz.parear_turnos)

for funcao, fornecedor in (
    ("_ivm_de", "_sonda_pausas"),
    ("_bm_de", "_sonda_bordas"),
):
    trecho = f"    def {funcao}(b):\n"
    assert fonte.count(trecho) == 1
    fonte = fonte.replace(
        trecho,
        trecho
        + "        dia = timezone.localdate(b.timestamp)\n"
        + f"        if dia in {fornecedor}:\n"
        + f"            return {fornecedor}[dia]\n",
    )

codigo_pareador = compile(fonte, "<sonda-pareador>", "exec")
codigo_corpo = compile(
    inspect.getsource(juiz._turnos_do_colab_puro),
    "<sonda-corpo>",
    "exec",
)


def contrafactual(cid, marcos, pausas):
    # Isola a alimentacao experimental no corpo historico.
    contexto = dict(vars(juiz))
    contexto["_sonda_pausas"] = {
        dia: [hora for par in pares for hora in par]
        for dia, pares in pausas.items()
    }
    contexto["_sonda_bordas"] = {
        dia: [hora for hora in m[:2] if hora is not None]
        for dia, m in marcos.items()
    }

    exec(codigo_pareador, contexto)
    pareador = contexto["parear_turnos"]

    def parear_com_marcos(*args, **kwargs):
        mapa = dict(kwargs.get("marcos_por_dia") or {})
        mapa.update(marcos)
        kwargs["marcos_por_dia"] = mapa
        return pareador(*args, **kwargs)

    contexto["parear_turnos"] = parear_com_marcos
    exec(codigo_corpo, contexto)

    with patch.object(
        juiz,
        "_turnos_do_colab_puro",
        contexto["_turnos_do_colab_puro"],
    ):
        return juiz._carregar_dias_das_batidas(
            [cid], None, None
        ).get(cid, ([], {}))


def assinatura_por_dia(resposta):
    turnos, dias = resposta
    resultado = defaultdict(set)

    # Inclui toda PK apuravel, inclusive marca sem reclamante.
    # app/ponto/turnos.py:3105
    for pk, dia in dias.items():
        resultado[dia].add(("batida", pk))

    for turno in turnos:
        resultado[turno.data_turno].add((
            "turno",
            getattr(turno.entrada, "pk", None),
            getattr(turno.saida, "pk", None),
            tuple(b.pk for b in turno.batidas),
            turno.aberto,
            turno.cross_meianoite,
        ))

    return resultado


@lru_cache(maxsize=None)
def janelas(empresa_id):
    return {
        mes: janela_fechamento(mes, ANO, empresa_id)
        for mes in MESES
    }


def mes_do_dia(dia, empresa_id):
    for mes, (ini, fim) in janelas(empresa_id).items():
        if ini <= dia <= fim:
            return mes
    return None


def override_diferente(te, dia):
    # Consulta a mesma autoridade com e sem HPD,
    # em copia do objeto, sem save.
    if not te._override_do_dia(dia):
        return False

    template = copy(te)
    template.horarios_por_dia = {}

    return (
        te.marcos_do_dia(dia),
        te.pausas_do_dia(dia),
    ) != (
        template.marcos_do_dia(dia),
        template.pausas_do_dia(dia),
    )


contagem = defaultdict(set)

with transaction.atomic():
    with connection.cursor() as cursor:
        cursor.execute(
            "SET TRANSACTION ISOLATION LEVEL REPEATABLE READ, READ ONLY"
        )

    ids = (
        juiz.batidas_apuraveis(None)
        .order_by()
        .values_list("colaborador_id", flat=True)
        .distinct()
    )

    colaboradores = (
        Colaborador.objects.filter(pk__in=ids)
        .order_by("pk")
        .values_list("pk", "empresa_id")
    )

    for cid, empresa_id in colaboradores.iterator(chunk_size=100):
        base = juiz._carregar_dias_das_batidas(
            [cid], None, None
        ).get(cid, ([], {}))

        dias_alvo = {
            dia: mes_do_dia(dia, empresa_id)
            for dia in set(base[1].values())
        }
        dias_alvo = {
            dia: mes
            for dia, mes in dias_alvo.items()
            if mes is not None
        }

        if not dias_alvo:
            continue

        ini, fim = min(dias_alvo), max(dias_alvo)
        celulas = celulas_do_periodo([cid], ini, fim)
        escalas = escalas_do_periodo_por_colab(
            [cid],
            ini,
            fim,
            mais=[
                c.escala_geradora_id
                for c in celulas.values()
                if c.escala_geradora_id is not None
            ],
        ).get(cid, ())

        candidatos = {}
        marcos_literais = {}
        pausas_literais = {}
        marcos_soberanos = {}
        pausas_soberanas = {}

        for dia, mes in dias_alvo.items():
            ec = vinculo_do_dia(
                cid, dia, escalas, celulas=celulas
            )

            if ec is None:
                continue

            if not override_diferente(ec.tipo_escala, dia):
                continue

            cel = celulas.get((cid, dia))

            if cel is None:
                classe = "a_sem_celula"
            elif (cel.dna or {}).get("marcos") is None:
                classe = "b_marcos_nulos"
            else:
                continue

            candidatos[dia] = (mes, classe)
            contagem[mes, classe, "total"].add((cid, dia))

            m = ec.marcos_do_dia(dia, celulas=celulas)
            marcos_literais[dia] = m

            pausas_literais[dia] = (
                ((m[2], m[3]),)
                if m[2] is not None and m[3] is not None
                else ()
            )

            if cel is None:
                marcos_soberanos[dia] = m
            else:
                marcos_soberanos[dia] = (None, None, None, None)

            pausas_soberanas[dia] = ec.pausas_do_dia(
                dia, celulas=celulas
            )

        if not candidatos:
            continue

        antes = assinatura_por_dia(base)

        literal = assinatura_por_dia(
            contrafactual(cid, marcos_literais, pausas_literais)
        )
        soberano = assinatura_por_dia(
            contrafactual(cid, marcos_soberanos, pausas_soberanas)
        )

        for dia, (mes, classe) in candidatos.items():
            if antes[dia] != literal[dia]:
                contagem[mes, classe, "mudam_marcos_do_dia"].add(
                    (cid, dia)
                )

            if antes[dia] != soberano[dia]:
                contagem[mes, classe, "mudam_celula_soberana"].add(
                    (cid, dia)
                )

for mes in MESES:
    for classe in ("a_sem_celula", "b_marcos_nulos"):
        print(f"COMP={mes:02d}/{ANO} CLASSE={classe}")

        for medida in (
            "total",
            "mudam_marcos_do_dia",
            "mudam_celula_soberana",
        ):
            dias_colab = contagem[mes, classe, medida]
            pks = sorted({cid for cid, _ in dias_colab})

            print(
                f"  {medida}"
                f" dias_colab={len(dias_colab)}"
                f" colabs={len(pks)}"
                f" pks={pks}"
            )

print("FIM")
```

A medida de mudança considera dia atribuído, composição das batidas, entrada, saída e estado aberto do turno. As intervenções são simultâneas nos dias candidatos de cada colaborador. O deslocamento de minutos e o efeito monetário ainda precisam de medida própria. `app/ponto/turnos.py:43`, `app/docs/CORTES.md:706`.

## 6. Perguntas de lei

**Zero.**

- LEI-AKITA 1 e 2 determinam origem única e consumidores da autoridade. `CLAUDE.md:11–16`.
- LEI-AKITA 4 determina aplicar a lei existente. `CLAUDE.md:19–21`.
- L-020 responde pela soberania do DNA. `app/docs/LEIS.md:71`.
- L-085 responde pelo dia da jornada noturna. `app/docs/LEIS.md:119`.
- W12X36-HPD responde pela prevalência dos horários por dia. `app/docs/CORTES.md:377`.
- RESPOSTAS-COERENCIA-1.5 e a regra R4 respondem pela distinção entre previsão e pausa declarada da célula nula. `app/docs/CORTES.md:555`, `app/escala/models.py:1282`.

Resta uma decisão técnica condicionada à medida de impacto. A regra de negócio está escrita. `CLAUDE.md:193–203`, `CLAUDE.md:233–238`.

## 18/12 22:09 · sessao 627593ddca7e · - · - · origem=Ronald (tmux)

**Item 2 — defeito do juiz.** A lei prevê a célula soberana e admite expressamente a consulta ao vínculo quando ela falta. `CLAUDE.md:120-132`, `app/docs/LEIS.md:71`, `app/escala/alimentacao.py:240-259`.

- **Sem célula:** o vínculo vigente continua respondendo pelo dia, pela autoridade `vinculo_do_dia`. `app/escala/alimentacao.py:281-298`. Seus marcos devem incorporar o override daquele dia. `app/escala/models.py:335-354,1245-1280`, `app/docs/CORTES.md:377`.
- **Célula com marcos nulos:** o previsto pode consultar o template, inclusive sua pausa, conforme `app/docs/CORTES.md:555`. Para julgar pausa efetivamente declarada, a célula existente com marcos nulos informa ausência de pausa. `app/escala/models.py:1282-1311,1336-1355`. Preservar os contratos distintos.

**Portas de produção:**

- API, inclusive retroativa, consulta o vínculo e grava pela porta comum. `app/api/views_core.py:575-590,648-662`. PWA também grava pela porta. `app/ponto/services/triagem_batida.py:713-727`. Regularização externa confirmada materializa batidas oficiais. `app/chamados/services/regularizacao_ext.py:37-72`.
- A porta comum cria a batida sem exigir célula. O universo apurável independe da sua existência. `app/ponto/registro_batida.py:171-230`, `app/ponto/turnos.py:2992-3024`.
- O signal de batida aciona o cartório, que retorna quando inexiste célula. O núcleo materializa o turno independentemente dela, sem fabricá-la para emitir eventos. `app/ponto/signals.py:97-114,167-171`, `app/ponto/services/cartorio.py:2415-2420`, `app/ponto/nucleo.py:40-71,90-97`.
- Embora todo dia com vínculo vigente deva ter célula, o gerador opera numa janela limitada e pula vínculos inativos no presente/passado. A regeneração pode barrar a criação em competência lavrada. `app/ponto/portas/celula.py:1422-1434,1460-1471,336-346`, `app/ponto/management/commands/gerar_celulas.py:290-300`.
- A geração e a edição humana produzem legitimamente DNA sem marcos em folga ou dia indefinido. `app/ponto/management/commands/gerar_celulas.py:73-109`, `app/ponto/portas/celula.py:729-759,1465-1471`, `app/escala/models.py:1399-1402`. A lei contempla folga trabalhada. `app/docs/LEIS.md:120`.

A ocorrência e frequência desses casos nas competências solicitadas permanecem **[nao verificado]**. Nenhuma pergunta de lei adicional necessária, conforme `CLAUDE.md:11-21`.

## 18/12 22:09 · sessao 458a5e4ac1de · - · - · origem=Ronald (tmux)

### Consumidores e impacto da cura

A correção em `_turnos_do_colab_puro` alcança tanto `turnos_do_colab` quanto `dia_das_batidas`, a consulta de uma batida reapresentada e o julgamento em lote. Todos convergem para `_carregar_dias_das_batidas`. `app/ponto/turnos.py:1876,3051,3091,3223,3358`.

Consumidores potencialmente afetados:

- Materialização dos turnos e alertas. `app/ponto/nucleo.py:40`, `app/ponto/signals.py:19`, `app/ponto/management/commands/processar_alertas_avancados.py:57`.
- Classificação de faltas, disputas e abandono. `app/escala/servico_jornada.py:249,403`, `app/chamados/juizes.py:464,2458`, `app/chamados/services/disputa_emissao.py:783`, `app/ponto/management/commands/marcar_abandono_provisorio.py:54,104`.
- Espelho, API, PDF e calendário. `app/ponto/services/espelho.py:483,632`, `app/api/views.py:1418`, `app/relatorios/pdf_espelho.py:252`, `app/colaboradores/services/calendario.py:355`.
- Esmeril, proposta, defesa da escala e realizado. `app/ponto/services/esmeril_espelho.py:107,186`, `app/escala/detector_proposta.py:65`, `app/escala/regua_defesa.py:353,514`, `app/escala/utils.py:1141,1587`.

**Motor:** usa o mesmo fornecedor `marcos_dna_periodo`, tanto para a geometria de `turnos_via_autoridade` quanto para a atribuição do dia em `_turnos_do_juiz`. Uma correção circunscrita ao corpo histórico não alcança diretamente essas duas chamadas. Alterar o fornecedor comum pode modificar períodos e valores. `app/ponto/motor_calculo_v2.py:515,521,551,578,975,983,985,2599`. A própria implementação registra que modificar essa alimentação pode afetar o dinheiro. `app/escala/utils.py:36-39`.

**Fechamento e exportação:** o fechamento usa o juiz histórico para descontar sobras de turnos abertos e limitar a afirmação de furos. Esses dados integram as retenções e lavraturas. `app/ponto/services/fechamento.py:603,500,1273,1487`, `app/folha/export.py:945,1096`. O TXT utiliza fechamentos gravados e existe guarda da competência entregue. `app/folha/export.py:830-849`, `app/ponto/services/fechamento.py:1106-1132`. O efeito efetivo sobre dinheiro, colaboradores e competências entregues nas três competências é [nao verificado].

O arquivo do motor exige aval explícito. A cura de seu fornecedor exige medir o alcance antes de abrir obra. `CLAUDE.md:119,233-238`.

## 18/12 22:09 · sessao fa82c66a5d59 · - · - · origem=Ronald (tmux)

A hipótese está confirmada, com uma segunda falha no consumo do mapa. `marcos_dna_periodo` omite dias sem célula e células sem marcos. `_turnos_do_colab_puro` alimenta o pareador com esse mapa e os atributos crus do template. Ainda que o mapa passe a conter `(08:00, 12:00, None, None)`, `_ivm_de` recai no intervalo cru quando não encontra horários de pausa. A S12:01 fica interna e o turno segue aberto porque não existe batida posterior. `app/escala/utils.py:85-107`, `app/ponto/turnos.py:1898-1899,1950-1961,1206-1232,1334-1384,1154-1160`.

A correção deve utilizar o vínculo dono do dia, já obtido em `turnos.py:1926`, e alimentar os marcos vivos do dia sem célula. Célula com DNA conserva os seus próprios marcos. Célula existente sem marcos declara ausência de pausa, conforme `EscalaColaborador.intervalo_do_dia` e `pausas_do_dia`; o fallback de `marcos_do_dia` continua válido para a grade. `app/escala/models.py:1245-1280,1282-1311,1313-1355`.

Casos adicionais pela regra, execução [nao verificado]:

- Célula com DNA 08–12 sem pausa, template 09–18 com pausa 12–13 e batidas E08 S12:01. Fecha um turno. Derruba substituição do DNA pelo template e fallback da pausa vazia. `app/ponto/turnos.py:1218-1224`.
- Célula com `dna.marcos=null`, template e override declarando pausa 12–13, E08 S12:01. Fecha um turno sem inventar pausa. Derruba equiparação entre célula ausente e célula sem marcos. `app/escala/models.py:1349-1355`.
- Sexta 23–09, pausa 07–08, sábado override 08–12 sem pausa. E23 sexta, S07 E08 S09 sábado devem formar um turno de sexta. Derruba consumo do mapa pela data civil da batida, inclusive o ramo de pausa deslocada. `app/ponto/turnos.py:1219,1227,1473-1474`.

O fornecedor DNA também alimenta o motor, nos dois caminhos `app/ponto/motor_calculo_v2.py:520-521,982-985`. O parecer requer avaliar os ramos de modo de duração e turno partido presentes em `app/ponto/turnos.py:1208-1210,1318,1474` e `app/ponto/motor_calculo_v2.py:523-527`. A mudança de mapa isoladamente é insuficiente.

Conservar B3 e os dois selos, com bloqueio até a correção na origem. O diagnóstico recebe o juiz histórico e o núcleo decide o encerramento. Reintroduzir o pareamento fixo volta à falha do RED apresentado. `app/ponto/management/commands/reconciliar_fantasmas.py:91,179-186,224-231`.

O diretório fornecido contém a alteração B3 do anexo, mas `git rev-parse HEAD` retornou ausência de repositório Git. Confirmação criptográfica do HEAD [nao verificado].

## 18/12 22:03 · sessao b4f80ff8c137 · PREVISTO-ZERADO-SEM-GUARDA · construtor · origem=Code

RESUMO: vermelho | proximo: Code executar REDs concorrentes, mutantes e inteira | onde: app/ponto/tests/test_previsto_zerado_sem_guarda.py:265

## Entrega c15

Implementei a opção C na cópia fornecida.

- Os invalidadores sincronizam pelo Colaborador e consultam K6 sob a trava. `app/ponto/services/fechamento.py:2071`
- POST e command de TXT adquirem os donos dos mensais existentes antes da geração. `app/folha/views.py:135`, `app/folha/management/commands/regerar_txt_dominio.py:67`
- A alteração do corte sincroniza com os colaboradores alcançados. A transferência recusa o colaborador relido como desligado. `app/colaboradores/services/estrutura.py:19`, `app/colaboradores/views.py:1528`
- Acrescentei quatro testes para resposta do app, preservação do guardado, ordem concorrente e persistência da batida. `app/ponto/tests/test_previsto_zerado_sem_guarda.py:265`

## Verificação executada

**101 testes sem banco passaram.** [nao verificado]

| Recorte | Resultado |
|---|---:|
| Resolver e saída noturna | 42/42 |
| Backfill | 41/41 |
| Ordem da folga legada | 18/18 |

Resultados registrados em `c15-final-resolver.log:3`, `c15-final-backfill.log:3` e `c15-lavra-final.log:21`, em `/tmp/tmp.jFxITUsTcF/`.

O teste `test_r2_saida_declarada` passou com as funções da base `5f5967071`, reproduziu o ImportError da c14 e passou na c15, em ensaio sem banco. `app/ponto/tests/test_resolver_f1a.py:283`

## Testes envelhecidos tratados [nao verificado]

| Arquivo | Causa da alteração |
|---|---|
| `app/ponto/tests/test_previsto_zerado_sem_guarda.py:130` | Barreiras das corridas ajustadas à sincronização pelo Colaborador. |
| `app/ponto/tests/test_materializar_turnos.py:114` | A transferência simulada declara intenção de mudar Empresa. |
| `app/ponto/tests/test_saida_noturna_c48_sem_banco.py:268` | Troca adversarial do cartão na trava posterior à sua leitura. |
| `app/chamados/tests/test_e4_backfill_porta_c3.py:465` | Contexto de cascata fornecido ao dublê. |
| `app/chamados/tests/test_e4b_c4v14_memoria.py:80` | Dependências do escritor extraído por AST fornecidas à fixture. |
| `app/ponto/tests/test_e4b_c5_sem_banco.py:1037` | Dublê contempla a sincronização mensal e verifica a ausência de aquisição adicional na regeneração sem cobrança. |
| `app/escala/tests/test_atomicidade_plano_folgas.py:18` | Verificação da ordem SQL e da identidade da transação. |
| `app/colaboradores/tests/test_lote3_c5_recusa_e_trava.py:71` | Asserção adicional da FK preservada. |

## Mutantes

Mutante C48 executado em memória. Retirar a reconferência do cartão sob trava provocou duas falhas, incluindo a tentativa indevida de `save()`. `app/chamados/services/acoes_disputa.py:410`, `app/ponto/tests/test_saida_noturna_c48_sem_banco.py:268`

Os mutantes dos quatro novos testes ficam pendentes de execução: [nao verificado]

- Reintroduzir a exigência de Empresa após Colaborador ou suprimir a invalidação livre. `app/ponto/tests/test_previsto_zerado_sem_guarda.py:265`
- Retirar o veto do derivado guardado. `app/ponto/tests/test_previsto_zerado_sem_guarda.py:278`
- Retirar a sincronização da entrega ou inverter a ordem das travas. `app/ponto/tests/test_previsto_zerado_sem_guarda.py:291`
- Antecipar a aquisição de Empresa à persistência da batida ou suprimir a lavra posterior. `app/ponto/tests/test_previsto_zerado_sem_guarda.py:307`

## Saldo

- REDs PostgreSQL, hash da 09, cinco operações administrativas, REGEN nominal, mutantes restantes e suíte inteira **[nao verificado]**. [nao verificado]
- C7 e grade do Resolver encontram dependências Django ausentes neste ambiente. `app/chamados/tests/test_e4b_c4v14_memoria.py:51`, `app/ponto/tests/test_resolver_f1a_grade.py:25`
- Demais ocorrências da triagem dos 68 vermelhos, inclusive relógio, cobrança, relatórios e pendências cadastrais **[nao verificado]**.
- B8 permanece com seu dono próprio. `app/ponto/tests/test_recalculo_apaga_aprovacao.py:343`
- Divergências do diagrama permanecem pendentes pela restrição de edição de `app/docs/`. `app/core/tests/test_selo_diagrama_do_codigo.py:44`

**A obra permanece vermelha até a certificação do Code e do opus verificador.**

## 18/12 22:01 · sessao 334d17b2023f · INTERVALO-PRE-ASSINALADO-CONTRATO · leitura · origem=Code

RESUMO: bloqueia 2 | proximo: construir o núcleo determinável da fatia 2 e medir as duas lacunas restantes | onde: app/docs/CORTES.md:767

## A. ESCOPO DO `!`

**O aval foi restringido quanto à arquitetura, sem revogação integral da autorização para tocar o motor.** A cópia contém o corte de 18/12 às 16:15, inclusive seu texto integral. (`app/docs/PROMPTS.md:3700,4013`; `app/docs/CORTES.md:767`)

O aval vigente autoriza retirar as decisões locais, transportar a resposta do juiz e consumi-la num único sítio. A linha c73 termina como medida. (`app/docs/CORTES.md:767`)

| Sítio da seção 5 de x₁ | Situação do `!` |
|---|---|
| `motor_calculo_v2.py:625-677,725-769` | Autorizado para transportar a resposta e sua testemunha. |
| `motor_calculo_v2.py:2741-2744` | Autorizado para entregar a resposta ao consumidor. |
| `motor_calculo_v2.py:3068-3093` | Perde o `!` para desenvolver julgamento próprio do 12x36. Autorizado para retirar a derivação. |
| `motor_calculo_v2.py:3530-3550` | Mesma restrição para o Comercial. |
| `motor_calculo_v2.py:1089-1125,3100,3555` | Autorizado para consumir o abatimento noturno decidido pelo juiz e preservar o escritor da régua. A escolha local da distribuição perde o `!`. |

Fundamento de todas as linhas da tabela — `app/docs/CORTES.md:767`; `CLAUDE.md:189-192`.

Há três outras delimitações vigentes.

- Dia L-084 conserva integralmente a resposta da main e segue para Cadastro × Realidade. (`app/docs/PROMPTS.md:3996`)
- O contrato deve partir da main sem a PAR, inclusive sem herdar seu C9 oficial e sua HE por jornada. (`app/docs/CORTES.md:713`)
- As sondas antigas c71 e c73 tiveram seu destino encerrado posteriormente. A entrega abaixo é um instrumento de custo para as lacunas identificadas neste contrato. (`app/docs/PROMPTS.md:4015`; `app/docs/RELATO.md:10389,10397`)

Nenhuma proibição posterior localizada individualiza os endereços de x₁ por número de linha. A restrição é sobre a decisão que cada sítio pode exercer. (`app/docs/CORTES.md:767`)

## B. LACUNAS

### B.1. Crédito em jornada aberta

**LACUNA REAL — composição financeira da pausa entre a parcela anteriormente paga e o crédito admitido.**

| Comp. | Dias abertos avaliados / colabs | Crédito admitido / colabs | Conflito com par pago / colabs | Déficit candidato, min |
|---|---:|---:|---:|---:|
| 10 | 259 / 136 | 74 / 54 | 12 / 2 | 840 |
| 11 | 278 / 154 | 100 / 70 | 3 / 3 | 790 |
| 12 | 415 / 249 | 175 / 112 | 1 / 1 | 1.320 |
| Total | 952 / 539 | **349 / 236** | 16 / 6 | **2.950** |

Fonte — `x_4_censo.txt:40-66`. Os totais de colaboradores são pares colaborador–competência.

Os créditos admitidos representam 92.883,5274 minutos trabalhados na main. Os 2.950 minutos de déficit são valores calculados nos candidatos, cujo efeito financeiro independente continua bloqueado. (`x_4_censo.txt:48,57,66`; `app/ponto/motor_calculo_v2.py:2838-2857`)

**Candidatas examinadas**

| Lei ou corte | Por que não completa a resposta |
|---|---|
| R3, BO-B-DIAPAGO-SE-CONTRADIZ | Determina o crédito dos pares fechados, rotulado, sem presumir saída. A composição da indenização com os períodos anteriormente valorados fica sem fórmula. (`app/docs/PROMPTS.md:1356-1358`) |
| L-031 | Determina o suprimido e seu fundamento. Falta determinar como aplicá-lo uma única vez ao conjunto parcialmente pago. (`app/docs/LEIS.md:79-81`) |
| L-032 | Determina a dedução da pausa. Falta estabelecer qual parte do crédito absorve uma dedução já incidente no outro período. (`app/docs/LEIS.md:82`) |
| L-095 e L-007 | Determinam lavratura e escritor únicos. A quantidade financeira da recomposição permanece em aberto. (`app/docs/LEIS.md:65,115`) |
| L-115 | Decide a saída posicional. A composição financeira permanece distinta dessa decisão geométrica. (`app/docs/LEIS.md:158`) |
| L-131 | Determina o destinatário após o último vão reconhecido. Falta a regra de composição com períodos anteriormente pagos em jornada aberta. (`app/docs/LEIS.md:154`) |

Existe uma guarda expressa para o conflito de geometria. No caso col749, o juiz responde 447 minutos, o motor conserva 351 e registra o conflito. Esse comportamento é selado pelo teste vigente. (`app/ponto/tests/test_bob_dia_pago_se_contradiz.py:221-232`)

**Opções a medir**

- **A:** conservar o crédito financeiro atual e encaminhar os conflitos ao DP.
- **B:** recompor, uma única vez, a porção fechada conhecida da jornada e valorar nela a pausa e o suprimido.

O volume de crédito admitido supera o limiar MENOS-E-MAIS nas três competências. A questão financeira merece medição. A proteção por exportação ou guarda desses dias está [nao verificado]. (`x_4_censo.txt:40-66`; `CLAUDE.md:233-239`)

### B.2. Duração sem distribuição entre base HE, cauda e noturno

**LACUNA REAL — distribuição quantitativa de uma pausa escalar entre trechos de natureza financeira diferente.**

| Comp. | Duração sem distribuição base HE, dias / colabs | Dias com delta da classe parcialmente noturna / colabs |
|---|---:|---:|
| 10 | 460 / 61 | 511 / 61 |
| 11 | 457 / 63 | 569 / 70 |
| 12 | 429 / 66 | 427 / 74 |
| Total | **1.346 / 190** | **1.507 / 205** |

Fontes — `x_4_censo.txt:4,17,30`; `x_1_medida_frota.txt:54,74,96`, reproduzido em x₁.

A interseção entre as duas colunas e o número exato de dias que exigem distribuição noturna estão [nao verificado]. Os 1.346 dias da primeira coluna têm zero ocorrências protegidas no censo publicado. (`x_4_censo.txt:4,17,30`) [nao verificado]

**Candidatas examinadas**

- **L-032:** estabelece quanto descontar do trabalhado integral. A localização de uma duração sem horário fica indeterminada. (`app/docs/LEIS.md:82`)
- **L-097:** classifica a base e a cauda. Falta a fração da pausa escalar correspondente a cada trecho. (`app/docs/LEIS.md:117`)
- **RAMO2-B-C2-RESPOSTA-PAUSA-2611-1600:** resolve a pausa cuja localização na cauda é conhecida, inclusive HE, indenização e pendência. A duração sem localização permanece sem distribuição. (`app/docs/PROMPTS.md:3071`)
- **L-035 e L-036:** determinam a janela noturna, a prorrogação e a conversão legal. A quantidade escalar a retirar da parte noturna permanece em aberto. (`app/docs/LEIS.md:85-86`)
- **INTERVALO-TURNO-CURTO-1712-1710:** determina quando incide a dedução da duração. A divisão entre os trechos permanece em aberto. (`app/docs/CORTES.md:719`)

#### O sentido de «noturno como na base»

O histórico da obra usa *base* para a árvore de referência da construção e para a base de incidência da HE. O aval de 11/12 não identifica um commit nem uma fórmula quantitativa de distribuição. (`app/docs/RELATO.md:325,2913`; `app/docs/PROMPTS.md:3718`; `app/docs/BACKLOG.md:2903`)

A pergunta quantitativa já aparece no histórico como respondida. O registro da resposta localizada contém a remissão à base, sem revelar a quantidade a retirar do noturno. (`app/docs/RELATO.md:11149`; `app/docs/PROMPTS.md:3026,3718`)

Na cópia atual, o noturno desconta os segmentos reconhecidos de pausa. Uma duração escalar sem segmentos carece desse abatimento. (`app/ponto/motor_calculo_v2.py:1089-1107,2167-2182`)

| Situação | Julgamento |
|---|---|
| 19–07, pausa por duração de 60, sem prorrogação | T660. N de relógio entre 360 e 420. **Lacuna real** quanto ao valor exato. (`app/docs/LEIS.md:82,85-86`) |
| 22–05, pausa por duração de 60, sem cauda | **DECIDIDO PELA LEI L-032, L-035 e L-036:** T360, N360 de relógio. Toda a presença descontável é noturna. (`app/docs/LEIS.md:82,85-86`) |
| Pausa batida ou fixa com localização conhecida | **DECIDIDO PELA LEI L-032:** retirar a interseção alcançada, inclusive da parcela noturna correspondente. (`app/docs/PROMPTS.md:3990`; `app/ponto/motor_calculo_v2.py:121-139`) |

O próprio histórico rejeitou N420 com T375 no caso parcialmente noturno da c25 e a remuneração noturna da pausa no caso 22–05. (`app/docs/RELATO.md:2913,2934`)

Portanto, a remissão à base é ambígua para distribuição escalar mista. A jornada integralmente noturna, sem cauda, tem resposta aritmética única. O commit específico referido no aval de 11/12 está [nao verificado]. [nao verificado]

**Opções a medir**, conforme x₁.

- A — descontar primeiro da base HE, privilegiando a parcela diurna dentro de cada trecho.
- B — ratear o desconto proporcionalmente entre os trechos trabalhados.

Para bruto 780, base 720 e duração 60, A deixa base líquida 660 e cauda 60. B deixa base líquida 664,6154 e cauda 55,3846. O total trabalhado é 720 em ambas. A incidência na HE noturna pode ainda depender da posição da pausa dentro da base. (`app/ponto/motor_calculo_v2.py:399-472,1950-1975`)

### B.3. Déficit com último gozo dentro de período fundido

**Lacuna teórica, sem abertura de construção pelo MENOS-E-MAIS.**

A L-131 resolve os vãos reconhecidos entre períodos distintos. Seu exemplo de 480 minutos trabalhados, devido 60 e dois vãos de 15 resulta em 0/0/30 de indenização. A expressão «período após o último vão» deixa em aberto o destinatário quando existe apenas um período fundido. (`app/docs/LEIS.md:154`)

A L-031 determina o montante do déficit. A L-007 exige escrita única. Ambas deixam em aberto esse destinatário específico. (`app/docs/LEIS.md:65,80`)

O censo integral identificou **zero ocorrências** de `DESTINO_DEFICIT_PAUSA_INTERNA`. (`x_4_censo.txt:1,38`)

**DECIDIDO PELA LEI MENOS-E-MAIS:** registrar a lacuna latente, encerrar sua construção nesta fatia e reavaliar diante de ocorrência medida. Nenhuma pergunta adicional de lei precisa subir agora. (`CLAUDE.md:175-180,233-239`)

A fatia 3 experimental teve delta zero nos 59.213 dias. O precedente de atribuição da L-131 fica como propriedade da lei para os casos com períodos distintos. (`x_1_contrato_f2.md:seção 1`; `app/docs/LEIS.md:154`)

## C. SONDAS DE CUSTO

Código completo do **condutor das duas sondas**, reutilizando literalmente o envelope e os instrumentos fornecidos em `x_2_sonda.py`. O anexo é entrada do programa. O laço original limitado a `CASOS` fica fora da execução.

O condutor utiliza a porta real de fechamento, a projeção em memória do escritor real de DiaPago, uma transação `REPEATABLE READ, READ ONLY`, rollback e controle zero integral por colaborador. (`app/ponto/services/fechamento.py:648-676,1389`; `app/ponto/services/dia_pago.py:369-396`)

**Hipóteses explícitas da medida**

- Para a lacuna a, B recompõe a geometria fechada conhecida usando a valoração vigente, preservando as sentinelas abertas. Isso mede o efeito independente da composição. Jornadas cuja recomposição exigiria decidir outro vão ou inventar uma saída são publicadas como pendentes. (`app/ponto/turnos.py:592-687`; `app/ponto/motor_calculo_v2.py:2796-2857`)
- Para a lacuna b, os segmentos hipotéticos existem exclusivamente em memória, para permitir que os escritores reais calculem as rubricas. Em A, a prioridade lexicográfica é base, diurno, posição. Em B, o rateio é por trecho. O início de cada trecho é o desempate experimental. Isso condiciona especialmente o custo de HE noturna. (`app/ponto/motor_calculo_v2.py:399-472,1089-1145`)
- A flag histórica é publicada como estrato da exposição. Nas duas alternativas de b é utilizada a mesma hipótese B1 da x₂, com indenização zero, em conformidade com o adiamento da ativação da flag. (`app/docs/PROMPTS.md:3717-3718`; `app/docs/LEIS.md:79`)

Uso previsto no shell Django da sombra, fornecendo o conteúdo de x₂ pela entrada padrão ou o caminho de um anexo existente pela variável `SONDA_X2`. `SONDA_LACUNA=a`, `b` ou `ambas` seleciona a medida.

**Execução, valores resultantes e cobertura da nova sonda [nao verificado].**

```python
import sys

sys.dont_write_bytecode = True

import os
from pathlib import Path

# Reutiliza integralmente o envelope de x_2_sonda.py,
# inclusive conferir(), rodar(), projetar_dia_pago(),
# diferencas(), cadastro_do_dia() e as guardas de evidência.
# O laço antigo de CASOS não é executado.

caminho = os.environ.get("SONDA_X2")
fonte = (
    Path(caminho).read_text(encoding="utf-8")
    if caminho else sys.stdin.read()
)

ancora = "\nuniverso = Counter()"
if fonte.count(ancora) != 1:
    raise RuntimeError("anexo x2 divergente")

prefixo = fonte.split(ancora, 1)[0]
exec(compile(prefixo, "<x_2_sonda.py>", "exec"), globals())

from ponto.turnos import _fim_fechado

BASE_MES = REAL_MES
ALVO_A = set()

SELECAO = os.environ.get("SONDA_LACUNA", "ambas")
if SELECAO not in ("a", "b", "ambas"):
    raise RuntimeError("SONDA_LACUNA inválida")


# ==========================================================
# LACUNA A
# motor_calculo_v2.py:2796-2857
# turnos.py:592-687
# ==========================================================

def recompor_aberto(
    motor, dia, abertos, turnos, pos, candidatos,
    pagos, resultado, donos,
):
    if dia not in ALVO_A:
        return False

    marcar(4, dia, "CREDITO_OU_CONFLITO_A_RECOMPOR")

    if ATUAL["modo"] != "B4":
        return False

    try:
        if not isinstance(motor, (m.Motor12x36, m.MotorComercial)):
            raise Pendente("FAMILIA_FORA_DA_HIPOTESE")

        if any(donos[id(p)] == dia for p in resultado.periodos_ft):
            raise Pendente("FOLGA_MISTA")

        if pos is not None:
            turno, ultima, (a, z) = pos
            ini = m.localizar(turno.entrada.timestamp)
            fim = m.localizar(ultima.timestamp)
            itvs = ((m.localizar(a.timestamp),
                     m.localizar(z.timestamp)),)
        else:
            partes = []

            for t in turnos:
                f = _fim_fechado(t)
                if f is None:
                    continue

                a = m.localizar(t.entrada.timestamp)
                z = m.localizar(f.timestamp)

                if a < z:
                    pausas = tuple(
                        (m.localizar(i), m.localizar(j))
                        for i, j in intervalos_do_turno(t)
                        if j <= f.timestamp
                    )
                    partes.append((a, z, pausas))

            if len(partes) != 1:
                raise Pendente(
                    "VAOS_ENTRE_PARES_SEM_COMPOSICAO_RESOLVIDA"
                )

            ini, fim, itvs = partes[0]

        if not ini < fim:
            raise Pendente("ENVELOPE_INVERTIDO")

        if any(not ini <= a < z <= fim for a, z in itvs):
            raise Pendente("GOZO_FORA_DO_ENVELOPE")

        ps = resultado.periodos
        antigos = [
            p for p in ps
            if donos[id(p)] == dia and not p.turno_aberto
        ]

        if any(
            p.saida is None
            or not ini <= m.localizar(p.entrada)
            < m.localizar(p.saida) <= fim
            for p in antigos
        ):
            raise Pendente("PAR_PAGO_FORA_DA_GEOMETRIA")

        if motor._dia_do_turno_do_par(ini)[0] != dia:
            raise Pendente("DONO_NAO_RESOLVIDO")

        if classificar_l084(motor, ini, fim) != "L084_NEGATIVA":
            raise Pendente("L084_OU_MARCO_INDETERMINADO")

        # Cenário de recomposição com a mesma valoração
        # vigente, isolando a composição da lacuna B.
        q = motor.calcular_periodo(
            ini, fim, itvs, dia_jornada=dia
        )

        if q.turno_aberto or q.minutos_trabalhados <= 0:
            raise Pendente("SEM_CREDITO_RECOMPOSTO")

        # Preserva a pontualidade anteriormente julgada.
        # O teto real do motor continua sendo executado.
        q.minutos_atraso = sum(
            p.minutos_atraso or 0 for p in antigos
        )
        q.minutos_saida_antecipada = sum(
            p.minutos_saida_antecipada or 0 for p in antigos
        )

        # Troca a parcela financeira em memória.
        # Todas as sentinelas abertas permanecem.
        velhos = {id(p) for p in antigos}
        ultimo = max(
            i for i, p in enumerate(ps)
            if donos[id(p)] == dia
        )

        novos = []
        for i, p in enumerate(ps):
            if id(p) not in velhos:
                novos.append(p)
            if i == ultimo:
                novos.append(q)

        ps[:] = novos

        for k in velhos:
            donos.pop(k)

        donos[id(q)] = dia
        motor._dia_aberto_creditado += 1
        ATUAL["aplicados"][4].add(dia) [nao verificado]
        return True

    except Pendente as exc:
        pendencia(4, dia, str(exc))
        return False

    except Exception:
        ATUAL["erro"] = True
        raise


def inserir_a(linha):
    return emitir_linhas(linha, [
        "if _recompor_aberto(self, _d_a, _abs, _do_dia_a, "
        "_pos_a, _pares_a, _pagos_a, resultado, "
        "_dia_jornada_por_periodo): continue"
    ])


def inicializar_a(linha):
    return emitir_linhas(linha, [
        "_cred_a = _fora_a = _base_a = 0.0; "
        "_saida_base_a = None"
    ])


# Duas linhas substituídas por duas.
# Preserva as âncoras do trace de rodar() da x2.
SONDA_A = compilar_metodo(
    BASE_MES,
    [
        (2833, "_cred_a =", inserir_a),
        (2834, "_saida_base_a = None", inicializar_a),
    ],
    {"_recompor_aberto": recompor_aberto},
)


# ==========================================================
# LACUNA B
# motor_calculo_v2.py:121-193,399-472,1089-1145
# motor_calculo_v2.py:3068-3093,3530-3550
# ==========================================================

def make_b(modo):
    def decidir(
        motor, entrada, saida, e, s, s_he,
        base, bruto, intervalos, dia_jornada, corte,
    ):
        ctx = contexto(motor, entrada, dia_jornada)
        geo, origem, dia, dono, laco, credito = ctx

        if bruto <= 240:
            return None

        try:
            if not elegibilidade(
                2, motor, entrada, saida, ctx, bruto
            ):
                return None

            cad = cadastro_do_dia(motor, geo)
            if not cad["livre"]:
                return None

            validar_par_unico(motor, entrada, saida, geo, laco)
            raw = raw_do_par(entrada, saida, laco)

            ev = evidencia_pela_geometria(
                motor, cad, geo, entrada, saida, raw
            )

            if {k for k, _, _ in ev} != {"B1"}:
                return None

            bruto_n = m.minutos_noturnos(
                e, s,
                prorrogacao=motor.prorrogacao_noturna_pos5h,
            )

            if s_he != s:
                marcar(2, dia, "DURACAO_SEM_DISTRIBUICAO_BASE_HE")

            if 0 < bruto_n < bruto:
                marcar(2, dia, "DURACAO_SEM_DISTRIBUICAO_NOTURNO")

            if s_he == s and not 0 < bruto_n < bruto:
                return None

            marcar(2, dia, "LACUNA_B")

            flag = cad["te"].intervalo_indenizavel
            marcar(2, dia, "FLAG_TRUE" if flag else "FLAG_FALSE")

            desconto = float(cad["nominal"])

            if (
                intervalos
                or not 0 < desconto <= bruto
                or not 0 <= bruto_n <= bruto
                or not e <= s_he <= s
            ):
                raise Pendente("B_GEOMETRIA_OU_MEDIDA_INCONSISTENTE")

            if modo == "B0":
                return None

            pecas = []
            a = e

            while a < s:
                hora_cheia = (
                    m.localizar(a).replace(
                        tzinfo=None,
                        minute=0,
                        second=0,
                        microsecond=0,
                    )
                    + dt.timedelta(hours=1)
                )

                proxima = m.localizar(
                    m.TZ_LOCAL.localize(hora_cheia)
                )

                if proxima <= a:
                    proxima = a + dt.timedelta(minutes=1)

                z = min(s, proxima)
                if a < s_he < z:
                    z = s_he

                n = motor._noturno_dos_intervalos(
                    e, s, ((a, z),)
                )
                t = minutos(a, z)

                if min(abs(n), abs(n - t)) > 1e-6:
                    raise Pendente("B_JANELA_NAO_HOMOGENEA")

                pecas.append((a, z, t, n > 1e-6, a >= s_he))
                a = z

            if abs

[truncado em 20000 de 48535 caracteres]

## 18/12 21:56 · sessao 89bb4bb83c96 · - · - · origem=Ronald (tmux)

- Lacuna (a) permanece real. R3 determina o crédito dos pares fechados, L-031/L-032 determinam a pausa, L-115 determina a saída posicional e L-131 determina o destinatário após um vão reconhecido. A composição com períodos anteriormente pagos permanece sem julgamento localizado. (`app/docs/PROMPTS.md:1356-1358`; `app/docs/LEIS.md:79-82,154,158`)
- A opção A está concretamente selada para conflitos entre a pausa posicional e o par pago. No exemplo col749, o juiz responde 447 minutos, o motor conserva 351 minutos e registra o conflito. (`app/ponto/tests/test_bob_dia_pago_se_contradiz.py:221-232`)
- Cobertura integral da lacuna: 349 dias de crédito admitido, 236 pares colaborador–competência e 2.950 minutos de déficit candidato. O efeito financeiro independente permanece bloqueado. (`x_4_censo.txt:42,48,51,57,60,66`)
- Enviei ao agente principal a implementação proposta de `make_a(mode)`, preservando as âncoras do controle zero de x₂ e contando separadamente as composições cuja autoridade permanece insuficiente. A execução está [nao verificado].
- Nenhum arquivo foi criado, editado ou apagado.

## 18/12 21:54 · sessao f9ffffefcadb · BO-ROTULO-TERCEIRO-VOCABULARIO · construtor · origem=Code

RESUMO: achado | proximo: Code certificar RED-CERTO, mutantes e suite, seguido do opus verificador | onde: app/folha/fora_da_folha.py:353

## 1. Construção

| Arquivo | Bloqueio | Alteração |
|---|---|---|
| `app/folha/fora_da_folha.py:353` | B1 | Preserva o texto do fio do colaborador, consulta as permissões das ofertas administrativas e devolve `aviso_cadastral` em campo próprio. |
| `app/escala/services/cadastro_realidade.py:1126` | B2 | Compara vínculo histórico e mês civil da medição antes de suprimir a A11 agregada. |
| `app/ponto/services/esmeril_espelho.py:278` | B2 | A lavra passa a conservar `medido_ate` e `ecs_a11`, testemunhas da medição existente. |
| `app/ponto/services/esmeril_espelho.py:38` | B3 | Extrai a caminhada por competência, compartilhada pela janela do Esmeril e pelo leitor dos Retratos. |
| `app/escala/services/cadastro_realidade.py:660` | B3 | Percorre as competências abertas até a primeira entregue ou o Retrato mais antigo. |
| `app/escala/services/cadastro_realidade.py:1349` | B4 | Retira a A11 datada quando o desempate obtém resposta diferente de CADASTRO. Conserva-a perante `None`. |
| `app/folha/fora_da_folha.py:22` e `app/escala/services/cadastro_realidade.py:1429` | F7 | Corrige a descrição do aviso cadastral e a legenda do PDF. |
| `app/folha/tests/test_dono_cadastral_do_dia.py:216` | B1–B4 | Acrescenta e reforça os casos de regressão, com relógio congelado. |

Em B2, acrescentei as duas testemunhas à lavra porque a data da publicação pode diferir do fim da janela medida e o vínculo histórico pode ser corrigido posteriormente. Ambas vêm da medição existente. Lavras anteriores usam o carimbo e o carregador histórico como evidência disponível. Sem data ou vínculo recuperável, conserva-se a agregada. `app/ponto/services/esmeril_espelho.py:115-119,250-279`, `app/escala/services/cadastro_realidade.py:1126-1142,1226-1230`

## 2. Provas pedidas

### B1 — Oferta e permissão

`enderecos` já chega filtrado à retenção individual.

- `publicacoes_dos_dias` chama `destinos_das_datas` e entrega ao serializador somente os destinos resultantes. `app/folha/portas_retencao.py:340-355`
- O C19 aplica `pode_abrir` às telas administrativas e verifica as permissões da Central e do chamado. `app/chamados/services/tarefa_do_dia.py:1015-1058`
- O fio do colaborador publica `porta_app`. A projeção dos endereços administrativos mora em `_ofertas_da_retencao`. `app/chamados/services/tarefa_do_dia.py:847,923-980`
- A retenção individual usa essa oferta e o portão existente `enderecos_autorizados_na_foto` para distinguir a ausência de endereço administrativo da falta de permissão. `app/chamados/services/tarefa_do_dia.py:1150-1161`, `app/folha/fora_da_folha.py:353-376`

O caso do dia 16/12 informado no laudo fica coberto pelo selo do fio colab. O resultado efetivo em produção permanece [nao verificado]. `app/folha/tests/test_dono_cadastral_do_dia.py:216-236`

### B2 — Identidade da pendência

A medição da A11 consulta `vinculo_do_dia_carregado` para o fim da janela. A lista consulta sua versão plural, que usa a mesma autoridade, e exige coincidência do vínculo e do mês civil. `app/ponto/services/esmeril_espelho.py:113-119`, `app/escala/alimentacao.py:329-346`, `app/escala/services/cadastro_realidade.py:1139-1142,1226-1230`

### B3 — Universo

`janelas_da_lista` consulta K6 durante a caminhada. `janela` conserva a competência inicial e a parada por célula, terminando ontem. O leitor do Retrato acrescenta o limite do acervo existente. `app/ponto/services/esmeril_espelho.py:38-78`, `app/escala/services/cadastro_realidade.py:660-669`

`competencias_a_lavrar` permanece com seu contrato anterior, incluindo o uso pelo C11. `app/ponto/services/he_pendente_lavrado.py:330-346`, `app/escala/services/cadastro_realidade.py:612-640`

### B4 — Precedência confirmada

O juiz retorna CADASTRO diante de folga indefinida na linha 98, antes dos ramos BATIDA nas linhas 104 e 106. A condição exigida pelo brief está garantida. `app/ponto/management/commands/e6_oraculo.py:98-110`

## 3. Quem mais lê

- **`o_que_segura`** — consumidores encontrados nos selos de retenção, fio, portas, HE, alimentação e desligamento. `app/folha/tests/test_haiku_fora_da_folha.py:91`, `app/folha/tests/test_os6_botao_do_dia_c3.py:151`, `app/folha/tests/test_os6_botao_do_dia_c6.py:63`, `app/folha/tests/test_os6_fio_unico_sem_banco.py:131`, `app/folha/tests/test_he_retem_so_o_colab.py:589`, `app/folha/tests/test_lei_desligado_nao_trava.py:102`, `app/chamados/tests/test_e3_portas_tarefa.py:269`, `app/chamados/tests/test_e3_leitores_c17_chamadores.py:122`, `app/chamados/tests/test_n1_alimentacao_unica.py:161`, `app/chamados/tests/e3_v8_apoio.py:110`, `app/chamados/tests/test_e3_r3_c15_sem_banco.py:282`. Outros consumidores externos à cópia [nao verificado].
- **`janela` e `assinaturas_do_colab`** — anomalias individuais, frota, API da mensageria e escala certa. `app/ponto/services/esmeril_espelho.py:222-260`, `app/api/views_mensageria.py:1824`, `app/escala/services/escala_certa.py:42`.
- **Lavra do Esmeril** — Cadastro x Realidade, aplicação de proposta, escala automática, validação dos chamados, pautas e comando do Esmeril. `app/escala/services/cadastro_realidade.py:1017`, `app/escala/views.py:723`, `app/escala/services/escala_auto.py:168`, `app/chamados/services/validacao.py:1358`, `app/ponto/services/pautas_do_esmeril.py:57`, `app/ponto/management/commands/esmeril_espelho.py:16`.
- **`_folgas_retidas_publicadas` e `um_dono_por_dia`** — chamadas por `lista`. Seus resultados alimentam HTML, PDF, vigia do fio e os comandos consumidores de C7 e C8. `app/escala/services/cadastro_realidade.py:1096,1116`, `app/escala/views.py:760-766`, `app/chamados/services/vigia_fio.py:192-197`, `app/escala/management/commands/fechar_avisos_regua_na_lista.py:28-34`, `app/ponto/management/commands/fechar_chamados_vinculo_na_lista.py:36-42`.

## 4. RED esperado

Todos os selos abaixo pertencem a `app/folha/tests/test_dono_cadastral_do_dia.py`. O motivo do RED indicado é por leitura estática. A execução contra a BASE permanece [nao verificado].

| Caso | Teste | Motivo esperado do RED | [nao verificado]
|---|---|---|
| B1a | `test_pendente_no_app_tem_dono_unico_e_dia_na_lista` — linha 216 | Texto de destravamento do app substituído pela falta de acesso. |
| B1b | `test_retencao_individual_endereco_administrativo_sem_permissao` — linha 238 | Ausência do campo próprio do aviso. Confere também o usuário autorizado. |
| B2a | `test_a11_agregada_e_datada_do_mes_anterior_do_mesmo_vinculo` — linha 425 | Supressão indevida entre meses distintos. |
| B2b | `test_a11_agregada_do_vinculo_de_ontem_e_datada_do_novo` — linha 435 | Supressão pelo vínculo de hoje. |
| B2c | `test_a11_datada_representa_agregada_do_mes_e_vinculo_medidos` — linha 444 | A agregada sobra apesar da identidade histórica. Inclui controles da lavra antiga e da falta de data. |
| B2 adicional | `test_a11_usa_fim_medido_quando_carimbo_da_lavra_e_de_outro_mes_da_janela` — linha 460 | Supressão usando o mês incorreto da medição. |
| B2 adicional | `test_a11_preserva_agregada_quando_vinculo_historico_muda_apos_lavra` — linha 470 | Perda da pendência do vínculo originalmente medido. |
| B3a | `test_a11_visita_retrato_da_terceira_competencia_aberta` — linha 491 | Aviso da terceira competência ausente. |
| B3b | `test_a11_para_na_competencia_entregue_sem_pular_para_a_anterior` — linha 498 | Falha no controle anterior à entrega. Depois da entrega, exige a exclusão das duas competências anteriores. |
| B4 | `test_a11_lavrada_e_c9_divergentes_leem_o_juiz_atual` — linha 512 | A11 antiga permanece após resposta BATIDA. |

**Inversão solicitada em B4:** o teste passa a exigir somente C9 no dia, com dono BATIDA e ação de regularização. Confere a ausência da ordem cadastral falsa no HTML e PDF e a conservação da A11 quando o juiz responde `None`. `app/folha/tests/test_dono_cadastral_do_dia.py:512`

## 5. Mutantes

Os quatro blocos foram conferidos individualmente com `git apply --check --no-index`, com rc 0. A morte dos mutantes pela execução dos selos permanece [nao verificado].

### M-B1

Restaura a associação entre aviso cadastral sem link e falta de acesso, retirando o campo próprio do aviso. RED esperado em B1a e B1b.

```diff
--- a/app/folha/fora_da_folha.py
+++ b/app/folha/fora_da_folha.py
@@ -348,32 +348,15 @@
     portas = {d['data']: _porta(colab, d['data'], _cg, turnos_por_data=turnos) for d in _dias}
     publicacoes = publicacoes_dos_dias(colab, _dias, portas, agora, para_lavra=False, usuario=usuario,
                                       pode_abrir=pode_abrir, turnos_por_data=turnos)
-    # A publicação individual recebe endereços já filtrados. Quando faltam,
-    # leia a oferta do C19 e o portão de permissão, inclusive o da Central.
-    sem_links = [(d, p) for d, p in zip(_dias, publicacoes)
-                 if p.get('aviso_cadastral') and not p['enderecos'] and p['acao']['acao']]
-    sem_acesso = set()
-    if sem_links:
-        from chamados.services.tarefa_do_dia import _ofertas_da_retencao, enderecos_autorizados_na_foto
-
-        ofertas = [(d['data'], destino) for d, p in sem_links
-                   for destino in _ofertas_da_retencao(
-                       portas[d['data']] or {}, colab, d['data'], {p['acao']['acao']}, d)]
-        autorizados = {dia for dia, destino in enderecos_autorizados_na_foto(ofertas, usuario)
-                       if destino['tela'] in ('central_chamados', 'chamado')
-                       or pode_abrir is None or pode_abrir(destino['tela'])}
-        sem_acesso = {dia for dia, _ in ofertas} - autorizados
     for d, _publicacao in zip(_dias, publicacoes):
         _f = _publicacao['fio']
         _links = [link_da_publicacao(_publicacao, destino) for destino in _publicacao['enderecos']]
         _dest = texto_das_portas(_links) if _publicacao['causal'] else DESTRAVA[_f]
-        if d['data'] in sem_acesso:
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

Restaura a supressão pelo vínculo de hoje, retirando a comparação com a medição e o mês. RED esperado nos cinco testes B2. [nao verificado]

```diff
--- a/app/escala/services/cadastro_realidade.py
+++ b/app/escala/services/cadastro_realidade.py
@@ -1223,11 +1223,7 @@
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

Restaura o universo de duas competências do leitor de Retratos. RED esperado em B3a e no controle inicial de B3b.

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

Retira a remoção da A11 obsoleta após a resposta do juiz. RED esperado em `test_a11_lavrada_e_c9_divergentes_leem_o_juiz_atual`.

```diff
--- a/app/escala/services/cadastro_realidade.py
+++ b/app/escala/services/cadastro_realidade.py
@@ -1346,8 +1346,6 @@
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

Verificação estática de sintaxe concluída nos quatro arquivos alterados. Execução Django, RED, morte dos mutantes, suíte integral e resultado em produção [nao verificado]. [nao verificado]

**LEI-AKITA:** origem=leitores da publicação do C19 e da A11 datada, testemunha=`RetratoFolha.linhas`, K6, fim e vínculo da lavra, RED=casos da seção 4, quem-mais-le=seção 3, juízes novos=0, padrão=juiz único. `app/folha/fora_da_folha.py:353-376`, `app/escala/services/cadastro_realidade.py:644-683,1126-1142,1349`, `app/ponto/services/esmeril_espelho.py:38-78,115-119`.

## 18/12 21:54 · sessao 7c309a3df4c3 · - · - · origem=Ronald (tmux)

A sonda da lacuna b foi encaminhada ao agente principal com as duas alternativas, controle inativo, critérios de elegibilidade da x₂ e hipóteses explícitas sobre a distribuição da duração.

O rateio da HE noturna depende da localização hipotética da pausa dentro da base. O escritor vigente calcula essa parcela recuando pelo tempo trabalhado a partir do fim do período. `app/ponto/motor_calculo_v2.py:430-472,1127-1145`

O histórico registra a pergunta quantitativa como respondida, mas a resposta localizada permanece “noturno como na base”, sem estabelecer a distribuição escalar. `app/docs/RELATO.md:11149`, `app/docs/PROMPTS.md:3026,3718`

Execução da sonda e resultados financeiros [nao verificado]. Nenhum arquivo alterado.

_4580 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
