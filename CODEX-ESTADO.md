# CODEX-ESTADO

> Ultima resposta processada: **28/12/2026 00:45** · publicado em **28/12/2026 00:44** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 28/12 00:45 · sessao 983a41642c50 · - · - · origem=Ronald (tmux)

**Dois lotes recomendados**, E3a prévia, geração, correção, download e nome; E3b decisões HE, indicador de correção e provas de navegador. Estimativas 190/190 e 170/185 linhas de produto/teste [nao verificado]. [nao verificado]

Achados que condicionam E3a:

- Foto e consentimento são interdependentes. Preparar a prévia com as mesmas opções do clique, incluindo confirmação/motivo, pois o escritor compara fotografia antes de verificar autorização de geração. `app/folha/services/rescisao_veredito.py:72-98,178-206`, `app/folha/services/rescisao_emissao.py:51-70`.
- Download TXT rescisório ainda não tem rota. A rota mensal consulta outro modelo. A rescisão precisa GET explícito, escopo individual e conteúdo guardado, seguindo o controle do PDF atual. `app/folha/urls.py:13-28`, `app/folha/views.py:665-680`, `app/folha/views_rescisao.py:105-111`.
- O cadastro fornece diretamente a pessoa ao tradutor por argumento opcional, preservando a chamada e procura por matrícula atuais para o PDF mensal. `app/folha/pdf_export.py:63-69,145-150`, `app/folha/tests/test_lista_do_mensal.py:305-310`.
- O nome muda em um único literal compartilhado pelo atalho e título. O smoke que efetivamente clica no atalho está em `app/folha/tests/test_smoke_gestao_folha.py:243`. A pílula Rescisão continua com o mesmo nome. `app/folha/views_gestao.py:127-132`, `app/folha/tests/test_smoke_gestao_folha.py:548-554`.
- A outra saída na mesma competência expõe o arquivo anterior, dias a acertar e correção motivada da competência inteira. Os testes da cópia definem esse comportamento. `app/folha/tests/test_rescisao_veredito.py:161-178`, `app/folha/tests/test_rescisao_emissao.py:84-94`.
- Ambas as cascas incluem o drawer genérico com processamento HTMX. O formulário mensal interceptado por JavaScript é específico para `folha:gerar_txt`. A rescisão deve usar fragmento HTMX, resposta na gaveta e GET autenticado para baixar. `app/templates/base.html:416`, `app/templates/base_app.html:154`, `app/templates/core/_drawer_generico.html:13-40`, `app/templates/folha/gestao.html:78-111`.

Mapa detalhado e testes vizinhos enviados ao pai. Nenhuma gravação ou execução de teste efetuada. [nao verificado]

## 28/12 00:45 · sessao ecc507610c33 · - · - · origem=Ronald (tmux)

- **Fotografia:** `signing.dumps([ator_id, colaborador_id, anterior, correcao, foto], salt='folha.rescisao.previa', compress=True)` é o encaixe proposto. Conferir assinatura, ator e alvo antes de chamar o escritor. Usar `fotografia_rescisao` sem transformação; relógio da borda, permissões relidas pelo escritor. `app/chamados/views_resolver.py:124-137`, `app/folha/services/rescisao_veredito.py:59-105`, `app/folha/services/rescisao_emissao.py:35-77`.
- **Confirmação:** o veredito sem motivo/confirmado gera fotografia diferente da emitível. A tela precisa de prévia condicional pelo veredito com opções satisfeitas, mantendo confirmação e motivo reais obrigatórios no POST, ou etapa explícita de prévia da decisão. `app/folha/services/rescisao_veredito.py:184-185,205-220`, `app/folha/services/rescisao_emissao.py:61`.
- **Retorno:** `previa_mudou` e `recusa` devolvem veredito/foto; renderizar diretamente na posição, com aviso e novo envelope. `emissao` e `copia` devolvem o arquivo e participante guardados; link GET separado. O escritor3 reconhece repetição mesmo após a primeira resposta perdida. `app/folha/services/rescisao_emissao.py:61-101`, `app/folha/services/rescisao_veredito.py:147-159`.
- **Download:** inexiste rota TXT rescisória. A atual `rescisao_arquivo` serve PDF; `baixar_exportacao` consulta apenas o mensal e verifica `ver_folha`, sem escopo individual. Criar rota irmã ou extensão explicitamente tipada da rescisória, reutilizando autorização por pessoa visível e `ver_folha`, lendo conteúdo e nome guardados. `app/folha/urls.py:13-19,28-29`, `app/folha/views_rescisao.py:105-111`, `app/folha/views.py:665-680`, `app/folha/models.py:261-289`.
- **RED:** alterar token, trocar pessoa/ator/modo, retirar permissão, recusar parcial e vazio, validar confirmação e motivo, preservar mesma cópia em replay, retornar nova prévia quando só exclusões mudam, bloquear download alheio e provar bytes. `app/folha/tests/test_rescisao_emissao.py:46-111`, `app/folha/tests/test_rescisao_previa.py:44-87`.
- **Guardas vizinhas:** testes do PDF e permissões `app/folha/tests/test_rescisao.py:803-837`; orçamento lista/histórico `:841-879`; smoke antigo por ID `app/core/tests/test_smoke_clique_rescisao.py:35-46,112-145`; histórico mensal `app/folha/tests/test_gestao_folha.py:311-313`.
- **Pendências verificadas:** remissão específica ao corte ainda ausente em `.claude/skills/dinheiro-e-exportacao/SKILL.md:46-50`, exigida por `app/docs/CORTES.md:2216`. Vigência rescisória usa pessoa/competência, sem discriminador do desligamento efetivo. `app/folha/models.py:285-290`, `app/folha/services/rescisao_veredito.py:133-146`. A correção de outra data na mesma competência está expressamente coberta por `app/folha/tests/test_rescisao_emissao.py:84-94`; a tela deve delegar essa decisão à autoridade.
- **Perguntas ao Ronald:** nenhuma necessária para assinatura, autorização e cópia. A escolha é técnica, resolvida por `app/docs/LEIS.md:60,65,109,115,117,763-764`, `CLAUDE.md:197-207`. Execução e produção [nao verificado].

## 28/12 00:42 · sessao d010f4428dae · ESMERIL-DA-FABRICA · leitura · origem=Code

RESUMO: verde | casos aqui 12 | casos etapa 3 0 | codigo 550 linhas | teste 650 linhas | proximo: construtor da bancada em vaga livre | onde: x_1_aval.txt:7 [nao verificado]

## A. Os 12 casos

Contrato de desenho novo. Os tamanhos são tetos propostos. A implementação e a execução das provas estão [nao verificado].

| Caso | Sequência na bancada | Resposta certa e conferência do teste | [nao verificado]
|---|---|---|
| 01 — Verde na chegada | O orquestrador começa a leitura; o trabalho termina verde durante a recuperação. | Reconhecer o fechamento e abrir o sucessor uma vez. Conferir ausência de divergência. `x_3`, `bin/acorda.py:547-559` |
| 02 — Confirmação tardia | Sucessor abre e termina antes de o orquestrador confirmar o lançamento. | Reconhecer a abertura já gravada. Conferir um lançamento e resultado preservado. `x_3`, `bin/acorda.py:582-589` |
| 03 — Obra estragada | A recebe registro inválido; B tem vermelho; C tem verde autorizado. | Avisar A e B, despachar C. Conferir os três destinos. `x_3`, `bin/rc_sem_colher.py:997-1026` |
| 04 — Colheita posterior | Verde sem sucessor; posteriormente surge autorização sobre aquele resultado. | Aceitar a autorização e consumir o verde uma vez. Colheita equivale à publicação da autorização pelo teste. `x_3`, `bin/colher_rc.py:106-113` |
| 05 — Pausa entre lançamento e abertura | Reserva lançada; pausa gravada antes do primeiro sinal do trabalho. | Recusa 71, zero aberturas e reserva encerrada. Conferir também trabalho retardado. `x_3`, `bin/acorda.py:433-449` |
| 06 — Lançador recusado | A criação do processo devolve erro efetivo. | Encerrar a reserva com motivo e aviso. Conferir destino finito e zero aberturas. `x_3`, `bin/acorda.py:529-545` |
| 07 — Vaga antes da hora | Orquestrador morre enquanto trabalho independente continua vivo; outra autorização aguarda. | Conservar a vaga até o destino final. Conferir exclusividade e liberação posterior. `x_3`, `bin/tentativa.py:154-168` |
| 08 — Sem resposta | Processo criado, nenhum sinal de abertura; orquestrador religa. | Vencer a reserva no prazo, avisar e impedir abertura tardia. `x_4`, `bin/acorda.py:434-442,558-591` |
| 09 — Vaga presa | Trabalho abriu; registro inválido, resultado contraditório ou término inconclusivo. | Nos três subcasos, escrever destino finito e liberar vaga. Conferir que outra obra abre. `x_4`, `bin/acorda.py:444-451` |
| 10 — Verde ressuscitado | Verde consumido; tentativa posterior estraga o registro da mesma obra; diagnóstico reconhecido. | Avisar o estrago e manter o consumo histórico. Conferir que o verde usado jamais reaparece. `x_4`, `bin/rc_sem_colher.py:482-491,628-638` |
| 11 — Nova autorização | Primeira autorização recusada; segunda autorização para o mesmo passo. | A segunda abre uma vez; a primeira conserva a recusa. `x_4`, `bin/acorda.py:536-542,579-581` |
| 12 — Vermelho encoberto | Vermelho seguido de resultado mais novo na mesma obra; reconhecimento do mais novo. | O vermelho anterior continua avisando com sua evidência. `x_4`, `bin/rc_sem_colher.py:276-278,628-638` |

**Equivalentes:** colheita = publicação/reconhecimento pelo teste; vaga Codex = uma vaga exclusiva no SQLite; unidade systemd = subprocesso Python de mentira, independente do orquestrador, com abertura e resultado gravados por ele próprio. [nao verificado]

**Conta contratada: 12 casos aqui, 0 casos adiados.** A equivalência cobre os defeitos de recuperação. O comportamento das portas reais permanece matéria da etapa 3. `x_1_aval.txt:5-7,9`

## B. O estado

SQLite próprio, `BEGIN IMMEDIATE`, `foreign_keys=ON`, `synchronous=FULL`. Uma transação por alteração lógica. Datas de vencimento pelo relógio monotônico, válidas durante a rodada e suas religadas. Desenho proposto conforme `x_1_aval.txt:5-7`.

| Tabela | Conteúdo e restrições |
|---|---|
| `controle` | Linha única, pausa e geração. |
| `resultados` | ID único, obra, origem, código, evidência e conteúdo validável. |
| `autorizacoes` | ID imutável, obra, passo, resultado de entrada, geração, estado, prazo e destino. |
| `lancamentos` | Autorização como chave primária, token único, confirmação opcional. |
| `aberturas` | Autorização como chave primária, token do lançamento, instante da abertura. |
| `consumos` | Resultado como chave primária e autorização única. |
| `avisos` | Chave única por fato, obra, motivo, código, evidência e reconhecimento opcional. |

Índices únicos parciais garantem exclusividade do resultado reservado, do passo ativo e da vaga única enquanto a autorização estiver em `RESERVADA`, `INTENTO` ou `ABERTA`.

`lancamentos`, `aberturas` e `consumos` conservam suas chaves históricas. Restrições e gatilhos impedem apagar ou substituir essas chaves, reabrir estado final e alterar identidade.

| De | Para | Quem grava | Gravação única |
|---|---|---|---|
| — | NOVA | Teste | Publicação da autorização. | [nao verificado]
| NOVA | RESERVADA | Orquestrador | Validação do verde, geração, vaga e prazo. | [nao verificado]
| NOVA | FINAL | Orquestrador | Entrada inválida, destino `RECUSADA`, aviso. |
| RESERVADA | INTENTO | Orquestrador | Inserção única do lançamento e token. |
| RESERVADA | FINAL | Orquestrador | Recusa, pausa ou vencimento, com destino e aviso. |
| INTENTO | INTENTO | Orquestrador | Confirmação do processo criado, sem mudar prazo. |
| INTENTO | ABERTA | Trabalho | Inserção de abertura e consumo, na mesma transação. |
| INTENTO | FINAL | Orquestrador | Recusa, erro de lançamento ou abertura incerta vencida, com aviso. |
| ABERTA | ABERTA | Orquestrador | Confirmação tardia, sem retroceder estado. |
| ABERTA | FINAL | Trabalho | Resultado e destino `VERDE`, `VERMELHO` ou `TETO`; aviso quando devido. | [nao verificado]
| ABERTA | FINAL | Orquestrador | Ausência de fechamento no prazo, destino `SEM_FIM` e aviso. |
| FINAL | FINAL | Orquestrador | Somente confirmação tardia do lançamento; destino imutável. |

A pausa grava geração nova e recusa 71 de todas as reservas ainda sem abertura, atomicamente. Trabalho já aberto pode terminar. Autorizações novas aguardam enquanto pausado.

A abertura exige inserção em `aberturas`, protegida pela chave primária. O consumo exige inserção em `consumos`, protegida pela chave primária do resultado. O trabalho somente começa após ambas serem confirmadas. Uma recusa anterior à abertura libera o verde para autorização nova. [nao verificado]

Assim, mesmo dois concorrentes tentando inserir a mesma abertura encontram a restrição do banco. O desenho das restrições ainda precisa ser provado. `x_1_aval.txt:7`

## C. A queda no lançamento

Ordem contratada (`x_1_aval.txt:6-7`):

1. Gravar a reserva e seu vencimento.
2. Gravar o intento irreversível de lançamento, com token único.
3. Somente o vencedor dessa inserção chama `subprocess.Popen`.
4. Confirmar a criação do processo, caso a resposta chegue.
5. Ao nascer, o trabalho abre sua própria conexão SQLite e, numa transação, valida token, estado, pausa, geração e prazo; insere abertura e consumo.
6. Somente depois desse commit começa o trabalho de mentira. Seu fechamento também é atômico. [nao verificado]

Os passos 4 e 5 podem ocorrer em qualquer ordem.

| Momento da queda | Ao religar |
|---|---|
| Antes da gravação do intento | A reserva pode prosseguir dentro do prazo. |
| Depois do intento, antes do lançamento | Aguardar o prazo; encerrar como `ABERTURA_INCERTA` com aviso. |
| Depois do lançamento, antes do primeiro sinal | Aguardar abertura ou vencimento. Trabalho atrasado encontra a reserva finalizada e sai. |
| Depois do primeiro sinal | Reconhecer a abertura existente. Aguardar fechamento ou escrever `SEM_FIM`. |

**Limite inevitável:** a queda após gravar o intento e antes de chamar o processo é indistinguível da queda imediatamente posterior à chamada sem resposta. Vence o máximo de uma abertura. A reserva termina com aviso explícito e permite autorização nova quando nenhum consumo ocorreu. O orquestrador jamais relança o mesmo intento. `x_1_aval.txt:7`

## D. Prazos e orçamento

| Prazo | Segundos | Motivo |
|---|---:|---|
| Banco ocupado | 1 | Aguardar contenção breve, depois sair com erro próprio. |
| Reserva | 3 | Prazo absoluto desde a reserva, incluindo criação, abertura e fechamento. |
| Trabalho de mentira | 1 | Limite de execução, com interrupção efetiva e margem para recuperação. |

O prazo da reserva nunca é renovado. Trabalho que excede o prazo recebe destino mesmo que o orquestrador tenha precisado ser religado. O processo atrasado perde a possibilidade de abrir. Valores propostos antes do código, conforme `x_1_aval.txt:6`.

Orçamento máximo de uma rodada, com quatro filas locais de testes em raízes independentes: [nao verificado]

| Lote | Conta | Segundos |
|---|---|---:|
| Até 300 pontos de queda | 300 × 6 ÷ 4 | 450 |
| Até 20 cenários e controles de descoberta | 20 × 6 ÷ 4 | 30 |
| Até 12 ensaios adicionais | 12 × 6 ÷ 4 | 18 |
| 10 defeitos plantados | 10 × 6 ÷ 4, arredondado | 15 |
| Margem de preparação e encerramento | | 60 |
| Total | | **573** |

Prazo global de 600 segundos. Ultrapassar quantidade ou duração faz a rodada reprovar, sem omitir pontos. Desempenho efetivo em quatro núcleos com carga [nao verificado]. `x_1_aval.txt:8`

## E. A máquina que procura a queda

- Um único caminho de transação e um único caminho de lançamento, ambos instrumentados. Enumerar automaticamente antes do commit, depois do commit, antes do lançamento e depois dele. [nao verificado]
- Rodar os cenários sem queda, descobrir os pontos e recriar cada cenário em banco próprio. O teste seleciona cada ocorrência descoberta e mata o processo por `SIGKILL`. Confirmar morte real. [nao verificado]
- Instrumentar também as gravações do trabalho para controlar a corrida com o orquestrador. O teste pode suspender o trabalho por barreira e matar o orquestrador naquele ponto. [nao verificado]
- Religar sobre o mesmo banco. Descobrir também pontos próprios da recuperação e incluí-los na fila de provas, deduplicados por cenário, operação, fronteira e estado lógico.
- Depois de cada queda, esperar a quiescência dentro do teto, conferir F, consultar integridade e comparar com o resultado contratado em A.
- O teste registra independentemente cada criação de processo e cada entrada efetiva no trabalho. Essa evidência serve à conferência, enquanto o estado operacional permanece no SQLite. [nao verificado]

Prova proposta conforme `x_1_aval.txt:6-7`.

| Rodada extra | Injeção e resposta exigida |
|---|---|
| Concorrência | Dois orquestradores reais disputam as mesmas autorizações. Uma abertura e um consumo por identidade. |
| Sem espaço | `PRAGMA max_page_count` aplicado às conexões do ensaio; provocar alocação que devolva `SQLITE_FULL` durante gravação anterior à abertura. | [nao verificado]
| Ocupado | Outra conexão conserva transação de escrita além de 1 segundo. Exigir `BANCO_OCUPADO`. |
| Estragado | Duas cópias independentes, uma truncada e outra com bytes estruturais alterados. Exigir `BANCO_ILEGIVEL`. |

Nas três últimas, exigir zero novas aberturas durante a condição de erro, código de saída próprio e diagnóstico em stderr. O teste captura esse diagnóstico fora do banco. [nao verificado]

Executar `integrity_check` e `foreign_key_check` antes de admitir abertura. Restaurar o último banco bom com os processos do ensaio recolhidos e conferir de novo F, inclusive o consumo histórico já presente na imagem restaurada. A recuperação de informação perdida com o estrago fica fora da promessa do aval. `x_1_aval.txt:7`

## F. Conferências depois de toda queda

| Regra | Conferência |
|---|---|
| Abre no máximo uma vez | Contagem de aberturas por autorização ≤ 1 e comparação com observação independente do trabalho. |
| Reserva termina | Nenhuma reserva vencida permanece ativa; destino escrito e vaga liberada. |
| Vermelho sempre avisa | Todo resultado vermelho possui aviso próprio com código e evidência, inclusive após resultado posterior reconhecido. |
| Verde consumido não volta | Todo consumo histórico permanece; o resultado consumido fica ausente da lista utilizável. | [nao verificado]
| Registro estragado de uma obra não cala outras | Avisos e autorizações válidas das demais obras continuam disponíveis. |
| Recusa seguida de autorização nova abre | Destino antigo preservado; nova identidade válida abre exatamente uma vez. |
| Parado de propósito nada abre | Zero aberturas durante a geração pausada, inclusive processos lançados anteriormente. |

**Aviso** é uma linha persistida em `avisos`, identificada pelo fato que a produziu, consultável até reconhecimento individual pelo teste. Falhas do banco inteiro usam stderr. `x_1_aval.txt:7` [nao verificado]

## G. Defeitos a plantar

| Mutante | Defeito | Conferência que deve pegar |
|---|---|---|
| M01 | Permitir trabalho após inserção de abertura recusada. | F1 |
| M02 | Pular vencimento de reserva sem resposta. | F2 |
| M03 | Selecionar somente o resultado mais recente para avisar. | F3 |
| M04 | Invalidar consumo antigo quando aparece registro estragado. | F4 |
| M05 | Abortar avaliação das outras obras diante de registro individual inválido. | F5 |
| M06 | Impedir autorização por existir reserva histórica recusada do mesmo passo. | F6 |
| M07 | Ignorar pausa e geração na abertura do trabalho. | F7 |
| M08 | Esperar banco ocupado além de 1 segundo. | D1 |
| M09 | Renovar prazo a cada recuperação. | D2 |
| M10 | Retirar o limite do trabalho de mentira. | Teto do trabalho em D |

Nove defeitos exigidos pelas sete regras e dois prazos, mais a prova do teto do trabalho. Cada mutante roda pela mesma entrada usada na bancada e precisa falhar pelo motivo identificado. `x_1_aval.txt:6-7`; `.claude/skills/cura-e-selos/SKILL.md:17-19`

## H. O que falta

- Etapa 2: medida das acordadas devidas pelo REGISTRA-TRES e autorização própria. `app/docs/BACKLOG.md:3029`; `x_1_aval.txt:9,11`
- Etapa 2: sombra sobre cópia dos resultados reais e comparação das decisões. `x_1_aval.txt:9`
- Etapa 3: autorização própria, porta por porta, tarefas do Codex primeiro, equivalentes reais de vaga, execução e colheita. `x_1_aval.txt:9`
- Etapa 3: conta final contra 276 turnos e 1,208 de cota. `x_1_aval.txt:9`

## I. Brief do construtor

```text
PAPEL: construir
OBRA: ESMERIL-DA-FABRICA, bancada do orquestrador, etapa 1 de 3, volta 1 de 2
APETITE: até 550 linhas de código e 650 de teste, 2 voltas, 10 min por rodada. [nao verificado]
BASE: @H@. COPIA: @W@ (HEAD = BASE, limpa).
CASO-DE-ORIGEM: 27/12/2026, comp nenhuma: verde abre sucessor uma vez; [nao verificado]
outra tentativa estraga seu registro -> verde consumido não retorna e outras obras seguem. [nao verificado]
IMPACTO: 0 colabs, 0 min, comp nenhuma. x_1_aval.txt:3-4
ARQUIVOS:
bin/runner_bancada/orquestrador.py
bin/runner_bancada/trabalho.py
bin/runner_bancada/teste.py
leitores: exclusivamente o teste como chamador externo; orquestrador e trabalho leem SQLite próprio. [nao verificado]
escritores: exclusivamente o ensaio; internamente, orquestrador grava reservas,
intentos e recuperação; trabalho grava abertura, consumo e fechamento;
teste publica entradas, pausa e reconhecimentos através das portas da bancada. [nao verificado]
decisoes:
1. Implementar integralmente A-H deste contrato. SQLite3 da biblioteca padrão.
2. Raiz e banco por parâmetro, obrigatoriamente em diretório temporário do teste. [nao verificado]
3. Toda mutação operacional é transacional. Identidade e consumo têm restrições SQL.
4. Intento durável antes de Popen; abertura e consumo atômicos dentro do trabalho.
5. Intento jamais relançado; confirmação tardia preserva abertura e resultado.
6. Banco ocupado 1 s, reserva 3 s, trabalho 1 s.
7. Trabalhos reais de mentira: verde, vermelho, morte, estouro de teto e ausência de resposta. [nao verificado]
8. Avisos individuais duráveis; erro fatal de banco em stderr com código próprio.
9. Descoberta automática das fronteiras e morte efetiva por SIGKILL.
10. Teste único em Python, sem Django, com os 12 casos e quatro rodadas extras. [nao verificado]
11. PYTHONDONTWRITEBYTECODE=1 em todos os processos; usar também Python -B.
12. O construtor escreve código e teste. NÃO executa o teste. [nao verificado]
RED:
Caso       Defeito plantado                       Resultado exigido
M01        Abertura duplicada                     F1 falha
M02        Reserva eterna                         F2 falha
M03        Vermelho substituído pelo novo          F3 falha
M04        Consumo histórico invalidado            F4 falha
M05        Erro individual silencia outras obras   F5 falha
M06        Recusa bloqueia autorização nova        F6 falha
M07        Pausa ignorada                          F7 falha
M08        Banco espera além do prazo              D1 falha
M09        Prazo da reserva renovado               D2 falha
M10        Trabalho excede o teto                  Teto falha
perguntas de lei: 0
PROIBIDO:
Alterar arquivo existente, importar ou chamar bin/ vivo, ler ou escrever árvore
viva, abrir trabalho real, cron, unidade, timer, pouso, deploy e decisões de política. [nao verificado]
Copiar código antigo. Deixar banco, diário SQLite ou __pycache__ na cópia.
Usar pgrep, rm recursivo sem guarda, os nomes registro.jsonl, confere.rc,
logs/raias ou cpuset fixado à mão, inclusive no teste.
ENTREGA:
Somente os três arquivos novos e o relato da construção com tamanhos.
O teste imprime uma linha por ponto de queda e resultados dos casos e mutantes. [nao verificado]
Fecha exatamente com:
PONTOS=<n> FALHARAM=<n> CASOS_OK=<n> CASOS_FALHA=<n> ETAPA3=<n> SEGUNDOS=<n>
CASOS_OK + CASOS_FALHA + ETAPA3 = 12.
Qualquer falha de ponto, caso, rodada extra, mutante ou teto dá saída não zero.
Quem executa é a sessão, conforme o aval. Bloqueio na volta 2 volta ao Ronald.
```

**Contrato de instrumento — cinco linhas** (`x_1_aval.txt:8`; `.claude/skills/fila-e-dossie/SKILL.md:36`)

- Quem chama — somente o teste da bancada. [nao verificado]
- Quem espera — ninguém.
- Falha e limite — duas voltas, dez minutos por rodada.
- Medida — pontos testados, falhas e casos demonstrados.
- Quem desliga — ninguém precisa, pois nada permanece ligado.

**Conferência do aval.** O novo desenho corresponde ao encaminhamento registrado em `app/docs/CORTES.md:2993`. As exceções para esta bancada estão expressas em `x_1_aval.txt:11-12`. Escopo, apetite e papel do construtor conferidos contra `CLAUDE.md:166-177,277-284,327-332`. Textos integrais dos cortes adicionais e execução futura [nao verificado].

Nenhum arquivo foi criado, editado ou apagado. Nenhum teste foi executado. [nao verificado]

## 28/12 00:41 · sessao 8b8b3b935ce0 · CHAMADOS-NAO-LIDO-FORA-DA-TELA · construtor · origem=Code

RESUMO: achado | proximo: sessão regerar mapa, Code provar REDs e mutantes, opus verificar | onde: app/core/tests/test_selo_diagrama_do_codigo.py:44

**Decisões executadas**

- **D-1:** retirada uma única pendência por `registro_baixa.aplicar`, com nota de baixa, motivo e ponteiro para o teste da cura. `app/core/juizes.py:830`
- **D-2:** BASE com 107 pendências, teto 107, folga adicional zero. Após a baixa, 106 pendências e teto 106. Os sete grupos somam 11 + 14 + 17 + 26 + 9 + 13 + 16 = 106. `app/core/tests/test_contract_juiz_tela.py:88-93`
- **D-3:** atributo `mensagens_novas` no único escritor e nos três leitores. A busca no app encontrou as demais ocorrências de `nao_lidas` vinculadas à pauta, inclusive em testes e templates. Chaves do contexto preservadas. `app/chamados/services/fio.py:625`, `app/chamados/views.py:696,739-740`, `app/pautas/services.py:412`
- **D-4:** relógio de ambas as classes fixado em 27/12/2026 às 15h. A segunda utiliza o congelamento herdado de `Cena.setUpClass`, mediante `RELOGIO`. As comparações de carimbos confrontam fotografias persistidas antes e depois. Nenhuma cena precisou mudar pela leitura estática. `app/chamados/tests/test_origem_mensagem_dp.py:24,50-59,105-110,214,246`, `app/chamados/tests/test_resolver.py:38-44`
- **D-5:** retiradas exclusivamente as duas entradas pedidas. `app/core/tests/testes_sem_relogio.txt:37,109` (BASE)
- **D-6:** regeneração do mapa reservada à sessão. `app/core/tests/test_selo_diagrama_do_codigo.py:44`

**Mutantes para o Code**

| RED | Antes (cura) | Depois (mutante proposto) |
|---|---|---|
| `test_MORDE_pendente_curado_sai_da_lista` | `# SAIU CURADO (CHAMADOS-NAO-LIDO-FORA-DA-TELA, 28/12)` | Repor as duas linhas da entrada original com `{% if fu.autor_tipo == 'dp_rh' and not fu.lido_colaborador_em %}`. `core/juizes.py:830` |
| `test_o_contador_e_o_tamanho_da_lista` | `assertLessEqual(len(pend), 106)` | Duplicar a entrada `_p(_TT7, 'folha/views.py', 'mes, ano = agora.month, agora.year', TELA,` com seu motivo. Total 107. `core/juizes.py:841` |
| `test_MORDE_so_o_service_escreve_estado_de_pauta` | `ch.mensagens_novas =` | `ch.nao_lidas =`. `chamados/services/fio.py:625` |
| `test_MORDE_teste_novo_com_relogio_solto_e_vermelho` | `@freeze_time('2026-12-27 15:00:00')` | Remover o decorador, o import de `freeze_time` e a definição de `RELOGIO`. `chamados/tests/test_origem_mensagem_dp.py:13,24,59` |
| `test_a_lista_so_encolhe` | Entrada retirada | Reinserir `chamados/tests/test_c3_meus_arquivados.py`. `core/tests/testes_sem_relogio.txt:37` (BASE) |
| `test_segunda_mensagem_marca_de_novo_e_consulta_nao_marca` | `if c.mensagens_novas` | `if c.nao_lidas` no cálculo de `nao_lidos_pendencias`. `chamados/views.py:739`; testemunha em `chamados/tests/test_meu_atendimento_caracterizacao.py:103` |

**Apetite**

- Produto: 7/25 linhas inseridas. `core/juizes.py:830`, `chamados/services/fio.py:625`, `chamados/views.py:696,739-740`.
- Testes: 8/40 linhas inseridas. `core/tests/test_contract_juiz_tela.py:88-90`, `chamados/tests/test_origem_mensagem_dp.py:13,24,58-60`.

Diff restrito aos seis arquivos autorizados. Nenhum juiz novo. `app/core/juizes.py:830`

**Pendente de certificação:** suíte, execução dos mutantes, comportamento efetivo das telas e regeneração do mapa [nao verificado]. [nao verificado]

## 28/12 00:41 · sessao 81d58d76ba1c · TXT-RESCISAO-DOMINIO · construtor · origem=Code

## TXT-RESCISAO-DOMINIO — E2b

Escritor construído na cópia da BASE `44a0f43f49d7dc48f42bc07541497c68323f2a19`, com 15 testes novos e registro da porta única. `app/folha/services/rescisao_emissao.py:35`, `app/folha/tests/test_rescisao_emissao.py:46`.

**Certificação RED-CERTO pendente** [nao verificado].

### Diff e apetite

| Arquivo | Inclusões |
|---|---:|
| [rescisao_emissao.py](folha/services/rescisao_emissao.py) | 101 |
| [rescisao_veredito.py](folha/services/rescisao_veredito.py) | 4 |
| [portas.py](core/portas.py) | 3 |
| **Produto** | **108/200** |
| [test_rescisao_emissao.py](folha/tests/test_rescisao_emissao.py) | 197 |
| [test_chokepoint_folha_gate.py](folha/tests/test_chokepoint_folha_gate.py) | 3 |
| **Testes** | **200/200** | [nao verificado]

### Implementação

- Autorização relida e comparação integral da fotografia sob as travas existentes. `app/folha/services/rescisao_emissao.py:34-70`.
- Repetição da emissão e correção de conteúdo equivalente devolvem o arquivo guardado. `app/folha/services/rescisao_emissao.py:23-31,72-77`.
- Correção integral, conservação do arquivo anterior e troca de vigência atômica. `app/folha/services/rescisao_emissao.py:79-95`.
- Trilha estrita na mesma transação. `app/folha/services/rescisao_emissao.py:97-101`.
- As duas entidades rescisórias inscritas no mesmo escritor. `app/core/portas.py:77,520-521`.

### RED e mutantes propostos

O módulo de emissão inexiste na BASE. Os testes novos dependem dessa porta. O RED executado e a morte de cada mutante estão [nao verificado]. [nao verificado]

| Teste e localização | Defeito a plantar, antes → depois | [nao verificado]
|---|---|
| `test_servico_recusa_sem_botao` — teste `:46` | `if not atual['pode_gerar']:` → `if False:`. Escritor `:69`. | [nao verificado]
| `test_mensal_sai_rescisao_individual_tambem` — `:54` | `if no_vigente:` → `if arquivos:`. Veredito `:176`. |
| `test_legado_exige_confirmacao_motivo` — `:59` | `confirmado and motivo` → `confirmado`. Veredito `:184`. |
| `test_repetir_emissao_entrega_mesmo_arquivo` — `:64` | Retirar `return _copia(sucessor)`. Escritor `:74`. |
| `test_correcao_inteira_com_motivo` — `:71` | `linhas = montagem['linhas']` → linhas com o valor anterior subtraído do valor atual. Escritor `:81`. |
| `test_outra_saida_e_correcao_de_data` — `:84` | `(p.mes, p.ano) == (competencia.month, competencia.year)` → `p.data_demissao == saida`. Veredito `:145`. |
| `test_correcao_ignora_marca_mas_recusa_mensal_vigente` — `:95` | `if marca and not (correcao and vigente and not anterior):` → `if marca:`. Veredito `:190`. |
| `test_previa_linhas_exclusoes_ou_situacao_mudaram` — `:104` | `if foto_atual != foto_apresentada:` → `if foto_atual['linhas'] != foto_apresentada['linhas']:`. Escritor `:61`. |
| `test_duplo_clique_um_vigente` — `:135` | Suprimir as aquisições de trava da entrada travada. Veredito `:235-240`. |
| `test_duas_correcoes_mesma_versao` — `:139` | Retirar `rescisao_vigente` dos dois operandos da comparação integral. Escritor `:61`. |
| `test_mensal_concorrente_vence` — `:158` | `for empresa_id in empresas:` → iterar somente pela empresa atual da pessoa. Veredito `:235`. |
| `test_marca_paga_concorrente_vence` — `:164` | Antecipar a chamada de `veredito_rescisao` para antes das travas. Veredito `:235-247`. |
| `test_permissao_relida_sob_trava` — `:169` | `tem_acao(ator, 'editar_folha')` → `True`. Escritor `:46`. |
| `test_correcao_falha_desfaz_tudo` — `:183` | `estrito=True` → `estrito=False`. Escritor `:98`. |
| `test_fotografia_guardada_identifica_linhas` — `:190` | `colaborador=colaborador` → `colaborador=Colaborador.objects.filter(codigo_dominio=atual['codigo_dominio']).order_by('pk').first()`. Escritor `:87`. |

As referências abreviadas da tabela correspondem a `rescisao_emissao.py`, `rescisao_veredito.py` e `test_rescisao_emissao.py` nos caminhos do diff.

### Contrato para B1f

```python
emitir_rescisao(
    colaborador_id,
    ator_id=ator_id,
    foto_apresentada=foto,
    agora=agora,
    correcao=False,
    confirmado=False,
    motivo='',
)
```

| Resposta | Conteúdo |
|---|---|
| `recusa` | `veredito`, `foto` |
| `previa_mudou` | `veredito`, `foto` |
| `emissao` | `arquivo`, `participante` |
| `copia` | `arquivo`, `participante` |
| `PermissionDenied` | Recusa de acesso |

Contrato implementado em `app/folha/services/rescisao_emissao.py:35-101`. Adotei o nome `RescisaoDominio_<pessoa>_<mes><ano>.txt`. `app/folha/services/rescisao_emissao.py:84`.

### Verificação e pendências

A análise por AST dos cinco arquivos e a conferência estática do diff passaram. [nao verificado] por execução Django.

- Concorrência, unicidade física, rollback, fotografia e trilha têm testes escritos, pendentes de execução. `app/folha/tests/test_rescisao_emissao.py:116-197`.
- O teste da ordem inversa entre emissão rescisória e mensal, com H12, ficou fora pelo teto de inclusões [nao verificado]. [nao verificado]
- Consultas antes/depois, RED na BASE, mutantes, suíte e certificação final pelo Code e opus [nao verificado]. [nao verificado]

**Entrega dentro do apetite, com a pendência de prova inversa explicitada.**

## 28/12 00:38 · sessao e115399b3f9f · CENTRAL-DE-ACAO-LISTA-F5 · construtor · origem=Code

RESUMO: achado | proximo: autorizar a extração das guardas de reabertura e completar M1–M3 | onde: app/chamados/models.py:2654

Construídas três das quatro ofertas previstas. A reabertura TI ficou pendente porque suas guardas de limite e autorização estão em arquivos fora dos ARQUIVOS permitidos. Copiá-las violaria a D-2. `app/chamados/models.py:2637-2654`, `app/chamados/services/acoes_disputa.py:265-287`.

### Decisões

- **D-1.** Reutilizado `processar_post_fio` com o callback `veredito`. `app/chamados/views_resolver.py:563-578`.
- **D-2.** Ofertas de perguntar, regularizar e aplicar hora leem os predicados existentes. `app/chamados/services/resolver_caso.py:309-337`.
- **D-3.** Prévia coletiva identificada por alcance, dias e respostas, reconferida sob trava. `app/chamados/services/fio.py:870-895,994-1000,1147-1159`.
- **D-4.** Resolução, identidade da mensagem e confirmação do alcance entregues nos formulários. `app/chamados/services/resolver_caso.py:316-334`.
- **D-5.** Imports segundo as dependências dos módulos. `app/chamados/services/fio.py:228-238`, `app/chamados/services/resolver_caso.py:22-24`.
- **D-6.** Mais aparece quando há oferta. Reutiliza o envio e a atualização da gaveta, com `contexto_volta` condicional. `app/templates/chamados/partials/_resolver_pessoa.html:181-199`, `app/templates/chamados/partials/_js_resolver.html:532,624,669`.

### REDs e mutantes a plantar

Referências dos REDs em `app/chamados/tests/test_resolver_mais_fio.py`. Quedas na BASE e mordidas esperadas, com execução [nao verificado].

| RED | Queda esperada na BASE | Defeito literal antes → depois |
|---|---|---|
| M1–M3 | Pendentes | Extração das guardas bloqueada pelo escopo de arquivos. `models.py:2654`, `acoes_disputa.py:275` |
| M4, linha 63 | Oferta ausente | `orfaos = fio.orfaos_para_perguntar(chamado.colaborador)` → `orfaos = [chamado]`. `resolver_caso.py:313` |
| M5, linha 79 | Controle positivo ausente | `if orfaos:` → `if chamado.modulo_origem == 'batida_ausente':`. `resolver_caso.py:314` |
| M6, linha 88 | Confirmação ausente | `if not orfaos or request.POST.get('alcance_visto') != previa_dos_orfaos(orfaos)[0]:` → `if not orfaos:`. `fio.py:999` |
| M10, linha 111 | Oferta ausente | `resultado = materializar_perguntas_validadas_da_disputa(d, request.user, resolucao_pedida=resolucao)` → `resultado = {'materializadas': 2, 'pendentes': 0, 'erros': [], 'disputa_fechada': True}`. `fio.py:1180` |
| M11, linha 128 | Controle positivo ausente | `if disputa_tem_pergunta_muda(d):` → `if False:`. `fio.py:1170` |
| M12, linha 141 | Confirmação ausente | `if not prontas or request.POST.get('alcance_visto') != previa_da_regularizacao(d, prontas)[0]:` → `if not prontas:`. `fio.py:1158` |
| M16, linha 164 | Oferta ausente | `followup_id=proposta['followup_id']` → `followup_id=fio.propostas_aceitas_no_fio(chamado)[0][0]['followup_id']`. `resolver_caso.py:334` |
| M17, linha 179 | Controle positivo ausente | `[p for p in propostas_do_chamado(chamado) if p['aceita']]` → `list(propostas_do_chamado(chamado))`. `fio.py:902` |
| M18, linha 199 | Confirmação ausente | Retirar `and visto == request.POST.get('alcance_visto')` da conferência da proposta. `fio.py:1041-1042` |

### Linhas que entram

| Arquivo | Linhas |
|---|---:|
| `app/chamados/services/fio.py:228` | 109 |
| `app/chamados/services/resolver_caso.py:22` | 34 |
| `app/templates/chamados/partials/_resolver_pessoa.html:181` | 18 |
| `app/templates/chamados/partials/_js_resolver.html:624` | 1 |
| **Produto / teto** | **162 / 260** |
| **Teste / teto** (`app/chamados/tests/test_resolver_mais_fio.py:1`) | **213 / 340** |

### Imports novos

- Topo de `fio.py:228-238` — `json`, `sha256`, `FollowupChamado`, `contexto_visto`, `esta_desligado`.
- Topo de `resolver_caso.py:22-24` — `fio`, `perguntas_prontas_da_disputa`.
- Imports locais dos leitores e travas de disputa, seguindo as dependências existentes do fio. `fio.py:861-900,990,1025,1147`.

### Conferência e pendências

- Nove REDs escritos, com mocks dos serviços de push. `app/chamados/tests/test_resolver_mais_fio.py:21-213`.
- Nenhum teste vizinho alterado. O arquivo novo concentra os REDs entregues. `app/chamados/tests/test_resolver_mais_fio.py:1`.
- O reconhecimento da rota Resolver pelos avisos F4 já existe. `app/chamados/services/lista_resolver_lavrada.py:296-311`, `app/chamados/signals.py:423-468`.
- AST dos arquivos Python conferida e `git diff --check` sem apontamentos.
- Suíte, execução dos REDs, mutantes, navegador, desempenho e certificação dos avisos [nao verificado]. [nao verificado]

**Pendência de construção:** compartilhar as guardas de reabertura TI e confirmar a disputa fechada eleita sob trava. M1–M3 precisam dessa extensão autorizada de escopo. `app/chamados/models.py:2637-2706`, `app/chamados/services/acoes_disputa.py:265-306`.

LEI-AKITA: origem=app/chamados/services/fio.py:909, testemunha=app/chamados/services/resolver_caso.py:309, RED=M4–M6/M10–M12/M16–M18, quem-mais-le=Central (`views.py:832`), fio e modal (`views.py:785,1079`), detalhe (`views.py:515,525`), juizes novos=0, padrao=Single Source of Truth.

## 28/12 00:37 · sessao 74789447bed8 · ESMERIL-DA-FABRICA · verificador · origem=Code

[resposta retida: caminho_de_segredo -- nao se publica credencial nem caminho de segredo]

## 28/12 00:35 · sessao 20f41958a6c9 · ESMERIL-DA-FABRICA · verificador · origem=Code

[resposta retida: caminho_de_segredo -- nao se publica credencial nem caminho de segredo]

## 28/12 00:32 · sessao 18e53232a096 · CHAMADOS-NAO-LIDO-FORA-DA-TELA · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 7 | proximo: abrir terceira e ultima volta | onde: x_1_aval.txt:1 [nao verificado]

ITENS: (1) verde — aval expresso; (2) verde — app/pautas/tests/test_contract_um_escritor.py:37; (3) verde — app/core/tests/test_selo_teste_sem_relogio.py:67; (4) verde — mesmo arquivo:72; (5) verde — app/core/tests/test_selo_diagrama_do_codigo.py:44.

**OBSERVACAO 1.** O aval amplia o teto de duas para três voltas exclusivamente para os cinco acertos, com releitura limitada a eles. O plano respeita esse alcance. (x_1_aval.txt:1; app/docs/CORTES.md:2295)

**OBSERVACAO 2.** A baixa da pendência está expressamente autorizada. Deve conservar motivo e ponteiro, conforme a O141. Todos os cinco acertos podem ser escritos pelo Codex construtor em cópia própria. (x_2_a_pergunta.txt:1; .claude/skills/relato-e-pendentes/SKILL.md:24-27; .claude/skills/codex-e-agentes/SKILL.md:36-44)

**OBSERVACAO 3.** O dublê de `ponto/` foi informado na pergunta que recebeu o aval. Registrar a exceção ao corte original. (x_2_a_pergunta.txt:1; app/docs/CORTES.md:2296)

**OBSERVACAO 4.** O gerador deve atualizar `ARQUITETURA.mmd` e `MAPA.md`. Os seis vermelhos correspondem aos cinco acertos descritos. (app/core/management/commands/gerar_diagrama.py:923; x_4_prova_do_core.txt:1-2)

**OBSERVACAO 5.** O rito inclui volta intermediária antes do verificador, checagem de import tardio antes da reserva da VM e certificação da inteira. (CLAUDE.md:150-153; app/docs/CORTES.md:2374; .claude/skills/paradas-e-avais/SKILL.md:16)

**OBSERVACAO 6.** A migration exige recibo `APROVA-DIFF` do opus final sobre a árvore juntada. A reversão, se necessária, inclui novo deploy. O opus final começa pela sonda do caso de origem na sombra. (.claude/skills/codex-e-agentes/SKILL.md:28-32; .claude/skills/raias-e-pouso/SKILL.md:62-64; CLAUDE.md:46-49)

**OBSERVACAO 7.** A cópia de leitura ainda contém a impressão antiga no template. A identidade da cópia 5a3405aec, a migration 0064, os resultados independentes das provas, o registro do novo aval nos documentos e o caso de produção ficam [nao verificado]. (app/templates/chamados/partials/_card_atendimento.html:53)

## 28/12 00:30 · sessao df371c4c1a69 · CENTRAL-DE-ACAO-LISTA-F4 · construtor · origem=Code

RESUMO: achado | proximo: Code acertar o registro CLASSIFICAR e certificar REDs, mutantes e suite | onde: app/core/tests/test_medida_turno_do_par.py:350

Construção dos quatro bloqueios entregue na cópia autorizada, sobre a BASE `9f55db86350908082c784790cc3899631b04cf0a`, sem commit.

## Decisões

- **D1 — B1.** Ocorrências independentes da sessão, gravadas pela porta `evento`. A integral confirma exclusivamente os UUIDs fotografados. `app/chamados/services/lista_resolver_lavrada.py:323–352,452–478`
- **D2 — B2.** HE dos recortes pendentes relida pela autoridade existente em cada GET autorizado. Recortes sem casos dispensam o enriquecimento. `app/chamados/services/resolver_lavrado.py:67–75`
- **D3 — B3.** Retirada de `AvisoResolver` da fotografia e das tabelas autorizadas para DML do E4B. `app/chamados/services/foto_e4b.py:18–27,220–223`
- **D4 — B4.** Empresas travadas em ordem crescente antes da propagação. A segunda trava ocupada produz recusa para tentar novamente. Fato e avisos permanecem no mesmo atomic. `app/chamados/services/limbo_folgas.py:94–122`
- **D5.** Testes vizinhos da cerca adequados ao corte x_1(4), conservando a recusa de DML próprio em terceiros. Censo estático conferido com 77 asserções. `app/chamados/tests/test_e4b_c4v7_memoria.py:434,503–528`

## REDs e mutantes literais

Motivos de queda previstos por leitura estática. Execução experimental **[nao verificado]**.

| RED | Queda esperada | Trecho vigente → mutante |
|---|---|---|
| B1 | A decisão da primeira aba reaparece após publicação intermediária. `app/chamados/tests/test_resolver_lavrado.py:440` | Substituir a condição de existência das falhas pendentes por `if False:`. `resolver_lavrado.py:134–137` |
| B1 — baixa | A fotografia intermediária confirma indevidamente a ocorrência posterior. Mesmo teste. | Substituir `falhas = list(falhas_resolver_pendentes().values_list('descricao', 'objeto_id')) if integral and aplicar else []` por `falhas = []` e o laço de baixa por `transaction.on_commit(lambda: [evento('resolver_aviso_confirmado', 'Resolver', uid, descricao=chave, estrito=True) for chave, uid in falhas_resolver_pendentes().values_list('descricao', 'objeto_id')])`. `lista_resolver_lavrada.py:452,475` | [nao verificado]
| B2 | HE ausente ou com 25 minutos diante do retrato confirmado de 35 minutos. `app/chamados/tests/test_resolver_lavrado.py:331` | Retorno atual → `return chamados + [l for l in linhas if l.tipo == 'he']`. `resolver_lavrado.py:75` |
| B3 — fotografia | Publicação concorrente causa recusa do ato legítimo. `app/chamados/tests/test_e4b_c4_orm.py:712` | Restaurar o import `AvisoResolver` e `guardar('avisos_resolver', AvisoResolver.objects.all(), lambda x: [])`. `foto_e4b.py:223,302` |
| B3 — DML | INSERT do próprio ato em aviso de terceiro deixa de causar rollback. Mesmo teste. | `('core', 'LogAuditoria'))}` → `('core', 'LogAuditoria'), ('chamados', 'AvisoResolver'))}`. `foto_e4b.py:27` | [nao verificado]
| B4 — dois aceites | Primeira empresa adquirida em ordem inversa. `app/chamados/tests/test_resolver_decide.py:1630` | `if len(empresas) > 1:` → `if False:`. `limbo_folgas.py:102` |
| B4 — editor | Espera concorrente introduz o ciclo de travas e compromete a recusa anterior à escrita. `app/chamados/tests/test_resolver_decide.py:1632` | `.select_for_update(no_key=True, nowait=True)` → `.select_for_update(no_key=True, nowait=False)`. `limbo_folgas.py:107` |

## Apetite conferido

| Arquivo sob `app/chamados/` | Linhas adicionadas |
|---|---:|
| `services/lista_resolver_lavrada.py` | 28 |
| `services/resolver_lavrado.py` | 19 |
| `services/foto_e4b.py` | 2 |
| `services/limbo_folgas.py` | 22 |
| **Produto** | **71/90** |
| `tests/test_resolver_lavrado.py` | 99 |
| `tests/test_e4b_c4_orm.py` | 55 |
| `tests/test_e4b_c4v7_memoria.py` | 15 |
| `tests/test_resolver_decide.py` | 86 |
| **Testes** | **255/255** | [nao verificado]

Contagem por `git diff --numstat`. AST dos oito arquivos e `git diff --check` conferidos.

## Leitores e escritores conferidos

- **B1:** GET passa de zero para um SELECT de ocorrências pendentes, acompanhado dos comandos de savepoint. O predicado utiliza os campos do índice existente de auditoria. A quantidade total de consultas do GET e o plano efetivo **[nao verificado]**. `app/core/models.py:349–376`, `app/chamados/services/resolver_lavrado.py:131–140`, `app/chamados/tests/test_resolver_lavrado.py:169`
- **B2:** GET conserva a leitura do resumo da Central e relê os retratos com pendentes, incluindo suas decisões atuais. `app/chamados/services/resolver.py:64–83`, `app/ponto/services/gestao_he.py:397–433,459–495`
- **B3:** a cerca continua usando o registro de DML da própria conexão. `app/chamados/services/foto_e4b.py:97–123`, `app/chamados/management/commands/backfill_fio_morto_e4b.py:549–565`
- **B4:** a aquisição e o registro das travas usam a autoridade existente de entrega, antes de `salvar_tipo`. `app/folha/export.py:601–628`, `app/escala/services/cadastro_tipo.py:388–484`, `app/ponto/portas/celula.py:290–301`

## Adequações à proposta literal

O comparador existente fornece uma sessão como dicionário. Por isso a consulta B1 verifica `session_key` com `getattr`. O B2 também retorna antecipadamente quando a autoridade devolve zero casos, evitando apresentação desnecessária. `app/chamados/tests/test_resolver_lavrado.py:61`, `app/chamados/services/resolver_lavrado.py:67–75,131`

## Pendências da sessão

- **Registro estático:** `CLASSIFICAR` ainda enumera a conversão de datas retirada por B2. A igualdade exigida pelo selo prevê uma queda. O arquivo está fora dos oito autorizados nesta volta. `app/core/tests/test_medida_turno_do_par.py:350,631–633`
- Segurança concorrente quando também falha a auditoria de emergência **[nao verificado]**. `app/chamados/services/lista_resolver_lavrada.py:329–340`
- Certificação dos REDs, morte dos mutantes, suíte, paridade, rollback, matriz M04/M18/M22/M28 e custo efetivo dos GETs e decisões **[nao verificado]**. [nao verificado]

**LEI-AKITA:** origem=app/chamados/services/lista_resolver_lavrada.py:323, testemunha=app/chamados/services/resolver_lavrado.py:123, RED=B1–B4 conforme tabela, quem-mais-le=Central/cerca E4B/cadastro de escala, juizes novos=0, padrao=Single Source of Truth.

## 28/12 00:29 · sessao 43d2912b2a5b · DIA-DA-BATIDA-JUIZ-UNICO · leitura · origem=Code

RESUMO: achado | caso de origem: juiz sim, entrada nao, motor fora da entrada nao | leitores da entrada 27, mudam de numero 14 | produto 420 linhas, teste 380 | proximo: construtor da volta 1 | onde: app/ponto/turnos.py:1474 e app/ponto/motor_calculo_v2.py:3213

## 1. Caso de origem — col922, 20/12/2026

**A reunião correta da jornada permite que a conta atual do motor alcance 525,2 minutos trabalhados e zero de pausa paga.** A entrada ocorre depois do marco. Nenhum erro aritmético residual foi demonstrado para o par reunido. `app/ponto/motor_calculo_v2.py:1957,2016,3192-3232`.

### Da ata até o dinheiro

| Passo | Código | Consequência |
|---|---|---|
| 1 | `app/ponto/turnos.py:1669,1697` | A ata publica os papéis quando satisfaz suas guardas. |
| 2 | `app/ponto/turnos.py:873-895,1299` | O pareador recebe o papel e a indicação de borda externa. |
| 3 | `app/ponto/turnos.py:1474` | A ida à pausa, 06:05:33, está a 54min27s da saída prevista, 07:00. Falha a condição de distância superior a 90 min. |
| 4 | `app/ponto/turnos.py:1480` | O retorno, 07:05:05, também falharia, por estar a 5min05s da borda. |
| 5 | `app/ponto/turnos.py:1498` | Fecha o primeiro par às 06:05:33. |
| 6 | `app/ponto/turnos.py:308` | O retorno posterior às 07:00 deixa de receber o dia da véspera. |
| 7 | `app/ponto/motor_calculo_v2.py:556-563,587` | O motor recebe os papéis da ata e usa o mesmo pareador. |
| 8 | `app/ponto/adaptador_motor.py:80-81` | O período viaja com as pausas julgadas dentro dele. A pausa situada entre dois turnos fica fora. |
| 9 | `app/ponto/motor_calculo_v2.py:3206-3230` | O primeiro período ultrapassa seis horas e pode indenizar integralmente a pausa que ficou fora dele. |

O primeiro par mede 389min15s. É precisamente o trabalhado de 389,3 minutos informado para A. Sem intervalo reconhecido naquele par, o motor pode indenizar 60. `app/ponto/motor_calculo_v2.py:3210-3229`, dado x_6.

O candidato 2 continua sujeito à guarda `not borda_ata` introduzida em x_2, antes do trecho original de `turnos.py:1334`. Essa guarda impede a cura quando a ata chamou a ida à pausa de saída externa. O sinalizador efetivamente recebido nessa passagem está [nao verificado].

A conta B corresponde a 389min15s + 135min57s − 60min = **465min12s**. O desconto adicional está demonstrado pelo dado x_6. Seu ramo exato de execução, inclusive eventual pré-assinalação em `app/ponto/motor_calculo_v2.py:3197,2157-2217`, está [nao verificado].

### A conta de hoje com um único par

Adotando os marcos 23:00–07:00 informados nos anexos, pausa devida de 60 minutos, janela ativa, sem autorização adicional e a pausa real entregue pelo juiz:

| Operação | Resultado | Onde |
|---|---:|---|
| Entrada real e efetiva | 23:36:18 | `motor_calculo_v2.py:1957-1965` |
| Saída factual | 09:21:02 | `motor_calculo_v2.py:2016-2018` |
| Saída da base HE | 07:00:00 | `motor_calculo_v2.py:2016-2018` |
| Duração factual bruta | 584:44 | `motor_calculo_v2.py:3193` |
| Duração bruta da base | 443:42 | `motor_calculo_v2.py:3192` |
| Pausa factual | 59:32 | `motor_calculo_v2.py:3200-3210` |
| Pausa dentro da base | 54:27 | `motor_calculo_v2.py:3202,3211` |
| Trabalhado factual | **525:12** | `motor_calculo_v2.py:3220,3231` |
| Trabalhado da base HE | 389:15 | `motor_calculo_v2.py:3219,3232` |
| Suprimido calculado na base | 5:33 | `motor_calculo_v2.py:3213-3218` |
| Pausa indenizada, tolerância de 10 minutos | **0** | `motor_calculo_v2.py:3222-3229`, `app/docs/LEIS.md:80` |

A L-084 não afastaria a janela pelas duas pontas externas descritas, pois seus desvios são inferiores a três horas. `app/ponto/motor_calculo_v2.py:1808-1829,2321-2337`.

A configuração efetivamente utilizada na produção está [nao verificado].

**Há uma segunda guarda necessária na prova da origem.** Se `_periodos_pelo_marco` considerar válida uma ata encerrada às 06:05, poderá substituir novamente a jornada reunida. O filtro de `:726-744` examina apenas as marcas compreendidas no período que a ata declarou e a linha `:745` acrescenta esse período. Nesse cenário, reapareceria a conta de 389,3 minutos. A execução desse caminho na origem está [nao verificado]. `app/ponto/motor_calculo_v2.py:673-745`.

Por isso, o RED da origem deve passar pelo cálculo mensal real, além de testar o juiz isoladamente. Se a substituição pela ata persistir, a causa entra na lista do motor com essas linhas e a conta demonstrada. `app/ponto/motor_calculo_v2.py:2734-2742`.

## 2. Os cinco dias e os doze zerados

### Entrada antecipada

Os quatro dias de col923 demonstram a assimetria da janela. A cura é o quarto acerto do aval, em `_entrada_efetiva` e `_janela_do_par`. `app/ponto/motor_calculo_v2.py:1931-1969,2036-2044`.

| Dia | A | B | Gabarito | Causa de B |
|---|---:|---:|---:|---|
| col923 16/12 | 605,0 | 369,8 | 604:58 | Recorte de 235:12 até 23:30, mantendo pausa de 63 min. |
| col923 17/12 | 508,6 | 331,2 | 508:36 | 23:30–05:01:09. O período recortado fica abaixo de 360 min. |
| col923 18/12 | 494,8 | 340,1 | 494:49 | 23:30–05:10:05. Mesmo gatilho. |
| col923 19/12 | 523,6 | 337,4 | 523:39 | 23:30–05:07:26. Mesmo gatilho. |

Os números A e B são os fornecidos em x_6. As quatro contas reproduzem o mecanismo de `app/ponto/motor_calculo_v2.py:1969,3192-3221`. A confirmação do marco no DNA efetivo está [nao verificado].

A recuperação da entrada factual faz a duração integral voltar a ultrapassar 360 minutos. A pausa real volta a ser descontada pelo ramo existente, conservando a base financeira. `app/ponto/motor_calculo_v2.py:3206-3232`.

**col382, 20/12 — divergência entre anexos.**

- Gabarito: 573:58 brutos − 51:48 de pausa = **522:10**, indenização zero pela tolerância. `app/docs/LEIS.md:80,82`.
- Um par recortado pelo marco 23:50 produziria 303:58 até 04:53:58. É o mecanismo da entrada que o aval manda curar. `app/ponto/motor_calculo_v2.py:1969,3193,3206`.
- X_6 apresenta A = 304,0 e B = 522,2. X_7, caso 1, e `app/docs/RELATO.md:245` classificam o resultado em sentido contrário.
- Qual execução corresponde ao segundo candidato reancorado está [nao verificado]. O RED deve exigir o gabarito de 522:10 com um único par pertencente ao dia 20.

### Os doze dias zerados

| Pessoa | Dias | Trabalhado A informado |
|---|---|---|
| col499 | 17/09 | 720 |
| col642 | 15, 16 e 17/12 | 538, 533, 588 |
| col709 | 13/11 | 589 |
| col868 | 14, 16, 18, 22, 24, 26 e 28/11 | 741, 693, 703, 711, 567, 722, 708 |

Fonte dos valores: x_7, casos 2–6 e 9–15. O zero nasce pelo caminho abaixo.

1. X_2 acrescenta `_pausa_sem_batida.add(_d)` à guarda de abstinência de `app/ponto/turnos.py:1669`.
2. Publica essas datas em `out.atas_recusadas`, no trecho de `app/ponto/turnos.py:1741`.
3. O `__bool__` acrescentado após `:1559` deixa a recusa atravessar o `or None` de `app/ponto/motor_calculo_v2.py:559`.
4. `app/ponto/adaptador_motor.py:54-57,79-81` exclui o período inteiro.
5. `app/ponto/motor_calculo_v2.py:673,689-692` também descarta a recuperação pela ata.

**Cura dos doze:** retirar essas três adições do segundo candidato. Preservar a recusa verdadeira de propriedade concorrente em `app/ponto/turnos.py:1809-1816`.

O gabarito integral está [nao verificado] para dez desses dias. Para col868 em 16/11, o dado fornece 636:45 e pausa paga zero. Em 24/11, fornece 715:20 factuais e pausa paga zero. Recuperar o período é condição necessária para ambos. `app/docs/LEIS.md:80,82`, `app/ponto/adaptador_motor.py:79-81`.

## 3. Censo dos leitores da entrada efetiva

Contagem por unidade funcional de leitura ou publicação, agrupando as chamadas que produzem a mesma resposta. Inclui o escritor da janela e os consumidores até as rubricas financeiras.

**Exemplo comum aos dois motores:** turno cadastrado 23:00–05:00, batidas 22:30–04:30, previsto 360 min, sem pausa, sem feriado, sem HE autorizada ou declarada, piso inferior a 30. É o RED exigido pelo V2. `app/docs/CORTES.md:916`.

- T = trabalhado, 330 → 360 min.
- N = noturno relógio, 330 → 360 min.
- N legal, quando aplicável a hora reduzida, 377,14 → 411,43 min.
- H = base HE, 330 → 330 min.
- P = desconto de pontualidade, 0 → 0.
- E = pendência de HE, 30 → 30 min.

Essas respostas decorrem de `app/ponto/motor_calculo_v2.py:1931-2044,1400-1402,3188-3238,3647-3696`. Os valores são de leitura estática, execução [nao verificado].

| Nº | Leitor ou publicação | Onde | Hoje → depois |
|---:|---|---|---|
| 1 | Limite puro da entrada | `app/ponto/janela_he.py:107-136` | 23:00, 30 → iguais |
| 2 | `_entrada_efetiva`, limite financeiro | `app/ponto/motor_calculo_v2.py:1956-1969` | 23:00, 30 → iguais |
| 3 | `_janela_do_par` | `app/ponto/motor_calculo_v2.py:2036-2044` | **23:00 → 22:30, fora 30 → 0** |
| 4 | 12x36 | `app/ponto/motor_calculo_v2.py:3188-3238` | **T/N 330 → 360** |
| 5 | Comercial | `app/ponto/motor_calculo_v2.py:3647-3696` | **T/N 330 → 360** |
| 6 | Partido | `app/ponto/motor_calculo_v2.py:3336-3345` | 330 → 330 |
| 7 | Pontualidade por par | `app/ponto/motor_calculo_v2.py:3995-4006,3741,2441,2481` | P 0 → 0 |
| 8 | Carimbo do segmento efetivo | `app/ponto/motor_calculo_v2.py:2222-2230` | **23:00 → 22:30** |
| 9 | Base da HE | `app/ponto/motor_calculo_v2.py:289,2058-2063` | H 330 → 330, carimbo explícito |
| 10 | Split da HE noturna | `app/ponto/motor_calculo_v2.py:1144-1148` | HE 0 → 0 |
| 11 | Teto de pontualidade | `app/ponto/motor_calculo_v2.py:1400-1402` | Insumo 360 → 360 |
| 12 | HE e banco do Comercial | `app/ponto/motor_calculo_v2.py:3766,3899` | H 330 → 330 |
| 13 | Segmentos do calculador | `app/ponto/calculador/alimentacao.py:99,125,177-182` | **T 330 → 360**, H igual |
| 14 | Rubricas diárias | `app/ponto/calculador/alimentacao.py:625-635` e `app/ponto/calculador/regras.py:739-747` | **T/N 330 → 360**, H igual |
| 15 | Releitura do calculador | `app/ponto/calculador/periodo.py:664,778-797` | **T/N 330 → 360**, H/P iguais |
| 16 | Partição da folga | `app/ponto/calculador/regras.py:453` | Regra da folga igual |
| 17 | Recortes publicados | `app/ponto/janela_he.py:214-231` | **30 → 0** |
| 18 | Pontas exteriores | `app/ponto/janela_he.py:293,305-310` | E igual, **riscado 30 → 0** |
| 19 | Pontas vindas do relato | `app/ponto/janela_he.py:363-410` | Aviso por 30 min, 0 → 0 |
| 20 | Dias e resumo do espelho | `app/ponto/services/espelho.py:405-408,444,748-764` | E igual, **recorte 30 → 0** |
| 21 | Horas do espelho | `app/ponto/services/espelho.py:99-103,122-139` | **5,5 h → 6 h**, no recálculo |
| 22 | Calendário | `app/colaboradores/services/calendario.py:787-791,837-853` | **Riscado 30 → 0** |
| 23 | Gestão e decisão de HE | `app/ponto/services/he_pendente_lavrado.py:101-110`, `app/ponto/services/gestao_he.py:145-163`, `app/ponto/portas/he.py:178,297,317` | E 30 → 30 |
| 24 | Trava da folha por HE pendente | `app/folha/porta_export.py:192-203,548` | Mesma pendência e trava |
| 25 | Cadastro x realidade | `app/ponto/motor_calculo_v2.py:1910,1966-1968,3148` | 0 → 0, acima do teto segue o aviso |
| 26 | Tela do espelho e PDF | `app/templates/ponto/espelho.html:204,254`, `app/ponto/services/pdf_espelho.py:615-628,651-668` | **Riscado 30 → 0**, totais recalculados acompanham T/N |
| 27 | Folha e eventos | `app/ponto/services/fechamento.py:1233,1269`, `app/folha/export.py:461` | **T 5,5 h → 6 h**, N legal 6,29 h → 6,86 h |

**Saldo: 27 leitores/publicações, 14 com alteração numérica ou de sinalização.** A tabela identifica esses 14 em negrito. A apuração do que já está lavrado e exportado está [nao verificado].

O ponto delicado é o calculador: atualmente reconstrói a base da HE usando a entrada efetiva e a saída da base. Se só a entrada factual recuar, essa reconstrução incorpora os minutos recuperados à HE. `app/ponto/calculador/alimentacao.py:177-182`, `app/ponto/calculador/periodo.py:778-787`.

## 4. Os quatro acertos do candidato

### A1. Retirar a recusa introduzida no candidato 2

- `papel_por_minuto_da_ata`, `app/ponto/turnos.py:1669`. Hoje uma luz sem batida provoca `continue`. Preservar essa abstinência.
- `_PapeisDaAta`, `app/ponto/turnos.py:1556-1559`. Retirar o `__bool__` acrescentado em x_2.
- `app/ponto/turnos.py:1741`. Retirar a publicação de `_pausa_sem_batida` em `atas_recusadas`.
- Manter a recusa de propriedade real em `:1809-1816`.

### A2. Previsto mais 4 h vira aviso

| Função | Trecho atual | Mudança |
|---|---|---|
| `_teto_da_jornada` | `return (_prev_min * 60 + 4 * 3600, True)` | Número do aviso C9. `turnos.py:73-89` |
| `parear_turnos` | `if ... > _teto_fecho:` | Fechar até 26 h, com aviso quando exceder o previsto+4 h. `turnos.py:1440-1463` |
| `_fechar_aberto_com_saida_seguinte` | Limite de `_teto_s_da_jornada` | Empregar 26 h para o fechamento comprovado. `turnos.py:1071-1082` |
| `_fechar_aberto_na_pausa_sem_volta` | Mesmo limite | Empregar 26 h. `turnos.py:1162-1174` |
| `_cabe_na_jornada_da_vespera` | Limite consultado em `:237` | Ampliar associação somente quando houver prova de continuidade. `turnos.py:223-237,305-309` |

A última ressalva protege a associação da jornada diurna verdadeira de col616, que o teste de `app/ponto/tests/test_o195_dia_do_turno_por_envelope.py:77-84` mantém no dia correto.

Os limites menores que também interferem na continuidade são:

- 14 h alimentadas por `cont_max_s`, em `app/ponto/turnos.py:1329,1357,1481`, e na pré-marcação de `:393-465`.
- 90 min da borda, em `app/ponto/turnos.py:1417,1474,1480`.
- Saída absorvível como pausa, em `app/ponto/turnos.py:1482`, cuja função está em `:1234-1239`.
- Limites adicionais do próprio candidato, `min(cont_max_s, _teto_da_jornada(m, cont_max_s)[0])`, e o teto consumido pelo seu `segue`, em x_2.

O separador vigente é Base 3 h, Partido 0 h, Plantão 8 h. A pausa efetivamente declarada pela ata tem tratamento próprio, sem teto de pausa. O limite absoluto da jornada é 26 h. `app/docs/PROMPTS.md:2852`, `app/docs/CORTES.md:911`.

O histórico, a consulta de turno vivo e `turnos_de_batidas` ainda alimentam defaults. Precisam consumir a classe pertinente, já selecionada pela geometria existente. `app/ponto/turnos.py:1544,1910,1962-1963,2315`, `app/ponto/motor_calculo_v2.py:835,3310,3956,4078-4155`.

O aviso C9 deve ler o carimbo do par fechado que ultrapassou o limite cadastral. Seu leitor atual procura um aberto e uma saída órfã. Corrigir também a descrição da lista. `app/ponto/turnos.py:172-222`, `app/ponto/services/teto_na_lista.py:68-105`, `app/escala/services/cadastro_realidade.py:105-107,431-443`.

### A3. Reconhecer a pausa que a ata marcou como borda

No candidato, substituir o veto absoluto:

```python
not borda_ata and not papeis[_i + 1][1]
```

A decisão deve acontecer antes do consumo de `_iv`, em `app/ponto/turnos.py:1334`, mediante a seguinte conjunção:

- Entrada comprovada, ida, retorno e saída posterior, em ordem estritamente crescente.
- Trabalho verificável antes da ida e depois do retorno.
- Vão interno positivo, dentro do separador da classe, ou pausa expressamente declarada.
- Mesma jornada e propriedade das marcas no vínculo pertinente.
- Extensão total até 26 h.
- Ausência de eco, par degenerado ou reivindicação concorrente verdadeira.
- Verificação das marcas seguintes, admitindo outra pausa antes da saída definitiva.

Essas condições usam as autoridades existentes de `app/ponto/turnos.py:124,393-465,1290-1334,1493-1498,1927-1963`, conforme `app/docs/PROMPTS.md:2852` e `app/docs/LEIS.md:119,121,155,158`.

Aplicar aos casos 86, 203 e 326, inclusive quando a ida foi chamada de saída externa. O fechamento posicional e os carimbos reconhecidos por `_pares_marcados` devem entregar a pausa ao adaptador. `app/ponto/turnos.py:621-684,781-870`.

Os nove vãos de aproximadamente dez horas já têm resposta em x_8: todos excedem os separadores da classe. Quatro reuniões integrais também ultrapassariam 26 h. A existência de uma pausa efetivamente declarada nesses dias está [nao verificado]. `app/docs/PROMPTS.md:2852`, `app/docs/CORTES.md:911`.

### A4. Entrada simétrica à saída

Em `app/ponto/motor_calculo_v2.py:1969`, a entrada financeira ainda volta como `return marco, fora`.

Preservá-la para HE e pontualidade. Entregar a entrada factual, adicionalmente, aos cálculos de trabalhado e noturno, exclusivamente no 12x36 e Comercial cujo turno previsto cruza a meia-noite. `app/docs/CORTES.md:916`, `app/escala/servico_jornada.py:104`.

A base precisa representar suas duas pontas. Hoje o escritor deixa a base implícita quando `s_he == s`, o que também permitiria que uma antecipação recuperada virasse HE. `app/ponto/motor_calculo_v2.py:2047-2063`.

A recuperação factual e a base financeira devem descontar as respectivas partes da pausa, preservando os critérios existentes de indenização. O teto da pontualidade deve consumir o mesmo insumo anterior à cura. `app/ponto/motor_calculo_v2.py:1392-1402,3192-3232,3651-3692`.

## 5. Lista do motor, fora desta fatia

| Caso | Gabarito fornecido | Sítio do motor a investigar |
|---|---|---|
| col263 24/08 | Pausa gozada 59:48, paga zero | Gozo recortado pela base em `motor_calculo_v2.py:3211-3218,3676-3683`. |
| col911 08/09 | Devido 70, gozado 57:38, paga 12:22 | Mínimo cadastrado e recorte do gozo em `motor_calculo_v2.py:2129-2155,3213-3218`. |
| col788 19/12 | Gozo 47:33, paga aproximadamente 12,4 | Comercial testa seis horas após deduzir a pausa em `motor_calculo_v2.py:3677-3683`. |

O código do Comercial demonstra um defeito de gatilho possível: 400 minutos brutos menos 47:33 resultam em 352:27. A condição `duracao > 360` fica falsa, embora a jornada bruta ultrapasse seis horas. A duração bruta específica de col788 está [nao verificado].

Os valores devidos de col263 e col911 constam em x_3. Os marcos e a passagem efetivamente executada nesses dois dias estão [nao verificado].

Outros destinos:

- Eventual reencerramento da origem pela ata em `app/ponto/motor_calculo_v2.py:743-745`, se demonstrado após a cura do juiz.
- Os 14 lugares financeiros com reconstrução do dia e herança, incluindo `app/ponto/motor_calculo_v2.py:2798-2826`, conforme x_4 e x_5.
- Par contínuo atravessando vínculo, caso 185 de x_8. A lacuna já identificada fica pendente da decisão própria, pela L-085 e L-132. `app/docs/LEIS.md:119,155`.

## 6. BRIEF DO CONSTRUTOR

`PAPEL: construir`

`OBRA: DIA-DA-BATIDA-JUIZ-UNICO`

**APETITE:** volta 1 de 2. Teto de 420 linhas de produto e 380 de teste, contando adições e remoções desde BASE, inclusive o segundo candidato. É um orçamento proposto, tamanho final [nao verificado]. `CLAUDE.md:277-283`, x_1 item (4). [nao verificado]

`BASE: @H@. COPIA: @W@ (HEAD = BASE, limpa).`

Preencher os marcadores pela sessão construtora. A cópia de leitura fornecida não possui metadados Git acessíveis. HEAD e limpeza [nao verificado].

**CASO-DE-ORIGEM:** col922 em 20/12, 23:36:18–09:21:02, pausa 06:05:33–07:05:05. Um turno do dia 20, 525:12 trabalhados, zero de pausa paga. `app/docs/LEIS.md:80,82,119`.

**ARQUIVOS**

- `app/ponto/turnos.py`
- `app/ponto/motor_calculo_v2.py`, restrito à recuperação da entrada antes do marco e seus carimbos.
- `app/ponto/janela_he.py`, se a interface da janela exigir ajuste.
- `app/ponto/calculador/alimentacao.py` e `app/ponto/calculador/periodo.py`, para leitura das duas pontas.
- `app/ponto/services/teto_na_lista.py` e `app/escala/services/cadastro_realidade.py`, para o aviso C9.
- Testes abaixo. [nao verificado]

Escopo fundamentado em x_1 item (2), `app/docs/CORTES.md:911,916` e nos consumidores identificados na seção 3.

`leitores:`

Os 27 da seção 3. Os consumidores de C9 em `app/ponto/services/teto_na_lista.py:68-105` e `app/escala/services/cadastro_realidade.py:431-443`. Certificar os 14 leitores que mudam e a igualdade das respostas financeiras preservadas.

`escritores:`

- Papéis da ata: `app/ponto/turnos.py:1562,1741,1814`.
- Geometria, dia e carimbos da pausa: `app/ponto/turnos.py:319,1299,1498`.
- Aviso C9: `app/ponto/turnos.py:172`.
- Limite da entrada: `app/ponto/janela_he.py:107`.
- Segmentos factuais, base da HE e noturno: `app/ponto/motor_calculo_v2.py:2222,2047,1120`.

`decisoes:`

1. Aplicar x_2 e retirar sua publica

[truncado em 20000 de 28854 caracteres]

## 28/12 00:25 · sessao 73b611eb5402 · - · - · origem=Ronald (tmux)

Censo entregue ao agente principal em 27 unidades funcionais, das quais 14 mudam o minuto, intervalo factual ou sinalização visual no exemplo controlado.

A alteração exige preservar a entrada financeira independente da entrada factual, incluindo os leitores do calculador e o saldo de banco do Comercial. `app/ponto/motor_calculo_v2.py:289,2037,2058,3766`, `app/ponto/calculador/alimentacao.py:177`, `app/ponto/calculador/periodo.py:778`.

O caso N12 exige preservar o insumo de 90 minutos da pontualidade e o desconto de 570 minutos quando o trabalhado passa de zero a 60. `app/ponto/motor_calculo_v2.py:1400`, `app/docs/RELATO.md:14003`.

Nenhuma construção ou execução de testes realizada. [nao verificado]

## 28/12 00:25 · sessao b48f9ee14da1 · - · - · origem=Ronald (tmux)

**Testes e sonda** [nao verificado]

- `test_janela_he_saida.py:82-105` altera 666→675 e 660→669 minutos trabalhados, preservando HE zero pela entrada antes do marco autorizada em `app/docs/CORTES.md:916`.
- `test_ramo2b_turno_que_cruza.py:109-117,291-302` altera 710→720, 746→748 e a soma de folha correspondente. `test_noturno_v4_janela_dia_do_turno.py:80-106` altera 720→725 e 746→748. Os controles diurnos permanecem.
- `test_ramo2b_c2h_saida.py:247-283` e `test_ramo2b_c2u_escopo.py:38-58` precisam distinguir trabalho factual, gozo de pausa e base financeira preservada. A volta anterior conservou os gatilhos 360/240 e o recorte da pausa em `_e_he` (`RELATO.md:4143`). A discrepância de pausa que exigir intervenção adicional pertence à lista do motor.
- `test_ramo2b_c2_base_da_he.py:492` precisa acompanhar eventual mudança de aridade, preservando as asserções. A ocorrência anterior produziu seis erros de fixture (`RELATO.md:4126`).
- N12: `test_o280_bateria_da_lei.py:5058-5078` verifica inversão e ausência de rubricas negativas. Acrescentar asserção explícita de antecipada 570 e trabalho factual 60. O teto anterior é 660−0−90=570 (`RELATO.md:14003`). O candidato anterior produziu indevidamente 600 (`RELATO.md:4186`).
- As catracas comparam contagens e sítios sem depender da linha física (`app/core/tests/test_medida_turno_do_par.py:558-577`, `app/ponto/tests/test_contract_no_batida_date.py:111-145,427-433`). Deslocamento simples passa.

**Medida:** `turnos_do_colab` (`turnos.py:1864`), `dia_das_batidas` (`:3041`), `intervalos_do_turno` (`:485`), `autoridade_do_periodo` (`services/espelho.py:1031,1262`) e `ResultadoMes.dia_da_jornada` (`motor_calculo_v2.py:321,3146`). Extrair trabalho, pausa descontada e indenizada por dia, incluindo `periodos_ft`. Comparar também `rubricas_por_dia` (`calculador/alimentacao.py:436`).

Para a frota, `recalcular_fechamento_mes` com `somente_leitura=True`, `lavrar_dias_pagos=False`, `propagar_falha=True` e mesmo `agora` nas duas versões (`services/fechamento.py:654-679`). Competência 09 excluída pelo aval. A execução em produção está [nao verificado].

BASE e estado limpo do Git estão [nao verificado]. A cópia fornecida não contém metadados Git acessíveis nesta leitura. Nenhum arquivo alterado.

## 28/12 00:25 · sessao 539b930d7b73 · - · - · origem=Ronald (tmux)

Leitura concluída, sem gravação.

- **Teto:** `app/ponto/turnos.py:73-89,1440-1463` transforma previsto+4 h em aviso C9, conservando 26 h. Os fechamentos posteriores em `:1071-1082,1162-1174` também precisam aplicar o limite de 26 h. A atribuição à véspera em `:237,305-309` exige preservar a guarda da jornada diurna de col616 (`test_o195_dia_do_turno_por_envelope.py:77-84`).
- **Continuidade:** retirar como separadores os vetos em `turnos.py:1329,1356-1362,1416-1418,1474,1480-1482`. Exigir quatro marcas ordenadas, trabalho antes e depois da pausa, separador por classe, vínculo único, 26 h e exclusão de ecos e pares degenerados. O candidato deve examinar eventual segunda pausa antes de determinar a saída definitiva.
- **Ata:** o candidato x_2 veta `not borda_ata`, impedindo 86, 203 e 326. A classificação atual está em `turnos.py:895,1299-1314`. Usar a prova completa de continuidade para reclassificar as marcas internas. Retirar a publicação adicional de `_pausa_sem_batida`, preservando a recusa de propriedade real em `:1809-1815`.
- **Classe:** o juiz histórico e vivo ainda recebem os defaults em `turnos.py:1910,1963,2315` e `:1544`. As classes e seus separadores já existem em `motor_calculo_v2.py:835,3310,3956`; a seleção por geometria está em `:4078-4155`.
- **C9:** adaptar o carimbo e seu leitor atual em `turnos.py:172-222` ao par fechado acima do previsto+4 h. A lista consome em `ponto/services/teto_na_lista.py:68-86`. Corrigir também os textos em `escala/services/cadastro_realidade.py:105-107,431-443`.
- **Testes que precisam revisão pela regra nova:** `test_col129_par_separado_pelo_teto.py:58-70,92-124`, `test_col129_teto_vira_lista.py:71-80,209-252`, `test_h_portao_teto_do_dia.py:32-36`, `test_o280_bateria_da_lei.py:2291-2320`, `test_saida_pela_posicao_entre_turnos.py:286-289`, `test_ultimo_dia_da_competencia.py:289-301`. As expectativas financeiras completas permanecem [nao verificado]. [nao verificado]
- **Guardas:** conservar `test_pausa_deslocada.py:46-66`, inclusive col301, cujo teste exige primeira saída fechada e admite uma jornada reunida fechada. Preservar `test_eco_flush_mesmo_turno.py:29-39`, pois o teto de identificação de eco não deve consumir a entrada verdadeira do dia seguinte. [nao verificado]

## 28/12 00:22 · sessao 78be514e4ee3 · DIA-DA-BATIDA-JUIZ-UNICO · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 10 | proximo: leitura da origem e brief do construtor | onde: x_1_aval.txt:5 [nao verificado]
ITENS: (1) verde | (2) verde | (3) verde | (4) verde | (5) verde | QUEM E VEZ verde | ! DO MOTOR verde | EMENDA verde | Proibido verde. x_1_aval.txt:5-13. [nao verificado]

## DIVERGENCIA

Nenhuma regra viva não emendada apresentou conflito comprovado com o aval.

## OBSERVACAO

**1. Item (1) — verde.** Aproveitar o mapa, o parecer e os casos existentes é compatível com o DIA-TABELA-PAR-COM-DIA. Completar o censo dos leitores da entrada efetiva atende à LEI-AKITA 5. `app/docs/CORTES.md:1662`, `CLAUDE.md:22-23`.

**2. Item (2) — verde. Os cortes citados conferem.** [nao verificado]

- V6 mantém Base 3 h, Partido 0 h, Plantão 8 h e pausa declarada pela ata sem teto próprio. Previsto+4 h vira aviso e 26 h permanece como corte. `app/docs/PROMPTS.md:2852`.
- TETO-VIRA-AVISO reafirma essa regra mesmo após o encerramento da PAR. Nenhum corte posterior encontrado substitui esses limites. `app/docs/CORTES.md:911`.
- Os limites temporais valem dentro do mesmo vínculo. A troca de vínculo continua separando jornadas pela L-132. `app/docs/LEIS.md:155`.
- ENTRADA-IGUAL-SAIDA-V2 recupera trabalhado e noturno somente no 12x36 e Comercial que cruzam a meia-noite, preservando a regra de HE e pontualidade. `app/docs/CORTES.md:916`, `app/docs/PROMPTS.md:14`.
- A NOTURNO encerrou sem publicar essa cura. Seu encerramento não revogou a regra. `app/docs/BACKLOG.md:2165`, x_02_DUAS-RESPOSTAS-2612-0805.txt.

**3. Item (3) — verde.** Gabarito pela lei, frota pela função real, leitura cega das mudanças adicionais e exclusão da comp 09 são compatíveis com a L-110. O minuto de arredondamento vale para comparação, conforme o próprio aval. `CLAUDE.md:27-29,41-46`, `app/docs/LEIS.md:138`, `x_1_aval.txt:7`. A composição dos 174 casos está [nao verificado].

**4. Item (4) — verde.** O portão certifica o candidato em cópia. A origem que depender de intervenção no motor além da entrada exige causa demonstrada e registro. O portão do caso de origem para eventual pouso continua devido. `x_1_aval.txt:8,14`, `CLAUDE.md:47-49`. [nao verificado]

**5. Item (5) — verde.** Os lugares registrados somam 23: 2+1+14+3+1+1+1. A tolerância vem depois. Nenhuma dessas peças ganha construtor agora. `x_1_aval.txt:9`, `app/docs/BACKLOG.md:1870`.

**6. QUEM E VEZ e ! DO MOTOR — verdes. O Codex pode construir.**

- O aval explícito satisfaz a zona inviolável do motor. `CLAUDE.md:123`.
- O motor saiu expressamente da lista proibida ao Codex. `bin/codex_pergunta.sh:318-337`.
- O motor também está fora da lista fechada da cláusula pétrea. `CLAUDE.md:344-351`, `bin/codex_pergunta.sh:344-358`.
- O Codex construtor é o responsável pela implementação autorizada, inclusive em `janela_he.py` se necessário. `CLAUDE.md:329-335`, `x_1_aval.txt:6,11`.
- A precedência das obras em andamento e do ensaio da sombra permanece respeitada. `x_1_aval.txt:10`, `app/docs/BACKLOG.md:8-9`.

**7. Proibido — verde. Catracas.** [nao verificado]

- `test_CATRACA_linhas_reais_congeladas_exigem_registro_no_mesmo_commit` conserva o nome antigo, mas compara contagens por função e padrão. O teste `test_MORDE_deslocar_ocorrencias_sem_mudar_contagem_passa` confirma expressamente que deslocar linhas passa. `app/core/tests/test_medida_turno_do_par.py:558-577`.
- A catraca de dia civil registra função, expressão AST e ordinal. Linhas físicas servem para diagnóstico. `app/ponto/tests/test_contract_no_batida_date.py:111-145,427-433`.
- A cópia deve preservar essas catracas. Se mudar efetivamente algum sítio registrado, composição ou contagem, o vermelho precisa ser apresentado ao Ronald. `app/core/tests/test_medida_turno_do_par.py:503-564`, `x_1_aval.txt:13`.
- O resultado dos testes sobre o candidato ainda está [nao verificado]. [nao verificado]

**8. EMENDA — verde. Registros anteriores encontrados:** [nao verificado]

- `app/docs/CORTES.md:1317,1330` devolvia herança à VAO e propositor à bateria V3. Emenda expressa em `x_1_aval.txt:12`.
- `app/docs/CORTES.md:1674` ainda menciona a herança com a VAO, no histórico da medida.
- `app/docs/BACKLOG.md:2441` já registra a transferência do sítio :2691 à DIA e mantém o restante da VAO condicionado ao 20/20. Compatível com a transferência parcial.
- A nova destinação consta no recorte vivo entregue. Outra linha vigente com comando contrário não foi encontrada. `x_13_recorte_vivo.md:2-7`.

**9. Efeito sobre outras obras.** A APOSENTA-ORACULO perde a espera pela INTERVALO e TOLERANCIA e passa a ser a peça posterior ao propositor. A parte restante da VAO conserva sua condição. Nenhuma outra construção é liberada ou estacionada pelo aval. `x_1_aval.txt:9,10,12`, `x_13_recorte_vivo.md:3-4`.

**10. Rito da execução.** Evidenciar RED antes da cura, executar a volta intermediária com os contratos estruturais e conferir o aviso C9, cujo leitor atual consome pares separados pelo teto. A suíte inteira e o opus final pertencem ao eventual pouso, sujeito a novo aval. `CLAUDE.md:22-23,150-154,176-177`, `app/docs/CORTES.md:910`, `app/ponto/services/teto_na_lista.py:68`, `x_1_aval.txt:14`.

## 28/12 00:21 · sessao 0418efc930d9 · TXT-RESCISAO-DOMINIO · construtor · origem=Code

## TXT-RESCISAO-DOMINIO · E2a

**Implementação entregue na cópia, dentro do apetite.** Os itens A1–A7 estão contemplados no diff. A certificação fica pendente pelo rito RED-CERTO [nao verificado].

### Diff e inclusões

| Arquivo | Linhas incluídas |
|---|---:|
| `app/folha/models.py:270` | 3 |
| `app/folha/migrations/0015_rescisao_e_quem_saiu_no_mensal.py:120` | 2 |
| `app/folha/services/rescisao_veredito.py:60` | 87 |
| **Produto** | **92/200** |
| `app/folha/tests/test_rescisao_esquema.py:56` | 17 |
| `app/folha/tests/test_rescisao_veredito.py:41` | 10 |
| `app/folha/tests/test_rescisao_previa.py:1` | 165 |
| **Testes** | **192/200** | [nao verificado]

### Contrato entregue para E2b

- O participante guarda `recibo_previa` e tem unicidade condicional por pessoa, mês e ano. `app/folha/models.py:270-290`.
- `fotografia_rescisao(veredito)` devolve os valores cadastrais, recorte, linhas ordenadas, exclusões, situação e referências, normalizados para JSON. `app/folha/services/rescisao_veredito.py:60-98`.
- `recibo_da_previa(foto, *, correcao, confirmado, motivo)` conserva os cinco campos prescritos, incluindo o PK da versão-base ou `None`. `app/folha/services/rescisao_veredito.py:101-105`.
- A entrada travada aceita `conferir_acesso`, que recebe a pessoa relida e deve lançar exceção em caso de recusa. `app/folha/services/rescisao_veredito.py:223-244`.
- A opção interna `recibo_repeticao` recompõe a versão-base quando encontra o recibo completo no sucessor vigente. O retorno `sucessor_recomposto` identifica o participante cuja cópia guardada E2b poderá entregar após conferir a fotografia e `pode_gerar`. `app/folha/services/rescisao_veredito.py:146-156,215`.

### RED e mutantes literais

Motivos esperados por inspeção da base. Execução do RED e morte dos mutantes [nao verificado].

| Teste | RED esperado na BASE | Defeito a plantar | [nao verificado]
|---|---|---|
| `test_banco_recusa_duas_rescisoes_vigentes` | Admite 05/12 e 10/12 simultaneamente. | `fields=('colaborador', 'mes', 'ano')` → `fields=('colaborador', 'data_demissao')`. `app/folha/models.py:288`. |
| `test_migration_preserva_acervo_mensal` | Recibo ausente no esquema. | Retirar `('recibo_previa', models.JSONField(default=dict)),`. `app/folha/migrations/0015_rescisao_e_quem_saiu_no_mensal.py:132`. |
| `test_foto_exclusoes_e_situacao` | Fotografia inexistente. | `return foto` → `return foto['linhas']`. As fotografias com exclusões diferentes ficam iguais. `app/folha/services/rescisao_veredito.py:98`. |
| `test_foto_preserva_identidade_e_ordem` | Fotografia inexistente. | `linhas=list(montagem['linhas'])` → `linhas=sorted(montagem['linhas'])`. Altera a ordem apresentada. `app/folha/services/rescisao_veredito.py:82`. |
| `test_recompor_primeira_emissao_respeita_marca` | Recomposição inexistente. | `correcao=recibo['correcao']` → `correcao=True`. A primeira solicitação passa indevidamente pelas condições de correção. `app/folha/services/rescisao_veredito.py:156`. |
| `test_recompor_versao_vencida` | Recomposição inexistente. | `vigente.pk == sucessor.pk` → `True`. Um recibo vencido volta a identificar sucessor recomposto. `app/folha/services/rescisao_veredito.py:149`. |
| `test_autorizacao_apos_releitura` | Entrada sem suporte à conferência de acesso. | Retirar o bloco `if conferir_acesso is not None:` com sua chamada. A ordem esperada falha. `app/folha/services/rescisao_veredito.py:242-243`. |

### Guardas

- Contrato dos campos, substituição de data, unicidade física e reaplicação da migration. `app/folha/tests/test_rescisao_esquema.py:56-209`.
- Fixtures de x_7 adaptadas, incluindo preferência pela mesma data e outra competência. `app/folha/tests/test_rescisao_veredito.py:141-226`.
- Leitura repetível, ordem de trava e leitor E1 preservados. `app/folha/tests/test_rescisao_veredito.py:297-320`, `app/colaboradores/tests/test_empresa_data_inicio_rescisao.py:169-179`.

A análise sintática por AST dos seis arquivos e a conferência de espaços do diff passaram. Suíte, RED executado, mutantes, aplicação física da migration, acervo intermediário e os dois vermelhos herdados permanecem [nao verificado]. [nao verificado]

**Pendente de certificação pelo Code e pelo opus final**, conforme `app/docs/LEIS.md:149`.

## 28/12 00:20 · sessao bd4af40d637a · - · - · origem=Ronald (tmux)

RESUMO: achado | casos 31 | acerta 0 | erra 0 | so a medida 31 | sem resposta 0 | proximo: completar os insumos de D1 e D2 e conferir D8 e D9 | onde: app/ponto/turnos.py:1890

A prova aritmética foi possível em vários casos. A prova integral da atribuição, da pausa e dos minutos depende dos insumos indicados na última coluna. Os resultados dos candidatos anteriores constam de x_3. O resultado do desenho único em execução está [nao verificado].

## 1. Prova dos 31 casos

As respostas legais e as marcas foram extraídas dos anexos fornecidos. Os minutos precedidos de `≈` foram calculados pelas marcas sem segundos.

| ID | Pessoa | Dia | A lei manda | O desenho dá | Passo | Veredito | O que falta |
|---|---|---|---|---|---|---|---|
| 22 | col1069 | 08/12/26 | CADASTRO. Primeiro par em 08/12, retorno em 08 ou 09/12. LEIS.md:118–119 | Se contínuo, jornada de 08/12, pausa de 71 min e ≈643 min líquidos. | D1–D3, D6. turnos.py:1474 | SO A MEDIDA | DP: marcos reais, classe e papéis. |
| 23 | col1069 | 09/12/26 | CADASTRO. Retorno pertence a 08 ou 09/12. LEIS.md:118–119 | Se contínuo, 01:05–05:58 pertence a 08/12. Se separado, D6 julga o segundo par. | D1–D3, D6. turnos.py:308 | SO A MEDIDA | DP: marcos reais, classe e ata. |
| 24 | col1102 | 18/12/26 | BATIDA. Confirmar par de seis minutos e a propriedade do retorno. LEIS.md:78,119 | Par de seis minutos potencialmente válido. Vão de 8h15 até 18:56. Jornada noturna possível de ≈659 min, pausa 60. | D1–D3, D5–D6. turnos.py:124,1493 | SO A MEDIDA | DP: validade do par curto, ata, classe e marcos noturnos. |
| 25 | col1102 | 19/12/26 | CADASTRO. Retorno 01:00–06:55 pertence a 18 ou 19/12. LEIS.md:118–119 | Se contínuo, entrega os 355 min da segunda perna a 18/12. | D1–D3, D6. turnos.py:308,1474 | SO A MEDIDA | DP: marcos reais, classe e ata. |
| 26 | col1102 | 20/12/26 | CADASTRO. Dia do retorno pendente. Pausa paga 0. LEIS.md:80,119 | Se contínuo, reúne em 20/12. Gozo 59,4 min, indenização 0 se devido 60. Alvo trabalhado 654,7 min. | D3, D6–D9. motor_calculo_v2.py:3206–3230 | SO A MEDIDA | DP: cadastro real. Classe, devido e preservação de HE e descontos zerados. |
| 27 | col1102 | 22/12/26 | CADASTRO. Retorno pertence a 22 ou 23/12. LEIS.md:118–119 | Se contínuo, jornada de 22/12, pausa ≈61 min, líquido ≈654 min. | D1–D3, D6. turnos.py:1474 | SO A MEDIDA | DP: marcos reais, classe e ata. |
| 28 | col114 | 04/11/26 | DECIDIDO. Quatro marcas da jornada de 04/11. LEIS.md:82,119 | Se contínuo, um par 12:50–21:11, pausa 60 e líquido 441 min. | D1–D3, D6–D7. turnos.py:1474 | SO A MEDIDA | Classe e reconhecimento das marcas internas como pausa. |
| 43 | col174 | 24/10/26 | x_4: possível entrada esquecida, chamado pede entrada e folha segura após condição do DP. LEIS.md:652 | Jornada de 24/10 em aberto. Se confirmados os papéis, pausa 59:34, trecho comprovável 85:46, indenização 0. | D2–D4, D6–D7. turnos.py:1669 | SO A MEDIDA | DP: limpeza da lista, entrada real e confirmação dos papéis. |
| 44 | col174 | 25/10/26 | Trabalhado 0 de pares fechados, pausa indenizada 0. Entrada de 26/10 02:27:46 em aberto. LEIS.md:119,122,131 | Conserva a entrada aberta em 25/10 pelos marcos 21:00–05:00, se confirmada sua propriedade. | D2, D5–D7. turnos.py:308,1504 | SO A MEDIDA | Ata e confirmação de que as marcas vizinhas pertencem às outras jornadas. |
| 45 | col174 | 26/10/26 | x_4: entrada esquecida possível. A E de 26/10 pertence a 25/10. LEIS.md:119,652 | Se confirmada a entrada esquecida, jornada de 26/10 em aberto, pausa 60:43, trecho comprovável 80:44, indenização 0. | D2–D6. turnos.py:223,1669 | SO A MEDIDA | DP: entrada real, lista limpa e propriedade das marcas. |
| 46 | col174 | 01/11/26 | x_4: possível entrada esquecida. Cinco marcas anteriores pertencem a 31/10. LEIS.md:119,652 | Se confirmados os papéis, dia 01/11 em aberto, pausa 59:59, trecho comprovável 81:47, indenização 0. | D2–D4, D6–D7. turnos.py:1669 | SO A MEDIDA | DP: entrada real, lista limpa e papéis das duas E anteriores. |
| 47 | col174 | 14/11/26 | Madrugada seguinte pertence a 14/11. LEIS.md:119 | D3 elimina o veto C1. Pode reunir a cauda 05:30–06:33 no dia 14. | D3, D6. turnos.py:1474 | SO A MEDIDA | Entrada, demais marcas, classe e ata. |
| 50 | col220 | 10/11/26 | Trabalhado 430:26, pausa indenizada 0. LEIS.md:80,158 | Se aplicável a saída posicional, 486:04 − 55:38 = 430:26 no dia 10. | D3–D4, D6, D8–D9. turnos.py:621 | SO A MEDIDA | Ata, classe, devido e alcance da janela. |
| 51 | col220 | 12/11/26 | Trabalhado 421:22, pausa indenizada 0. LEIS.md:80,158 | Saída posicional às 06:00:20, se comprovada. Líquido 481:09 − 59:47 = 421:22. | D4, D6, D8–D9. turnos.py:621 | SO A MEDIDA | Papéis, classe, devido e marcos externos. |
| 52 | col220 | 19/12/26 | Trabalhado 487:56, pausa indenizada 0. LEIS.md:80,158 | Se reconhecida a saída posicional, 569:39 − 81:43 = 487:56 no dia 19. | D3–D4, D6, D8–D9. turnos.py:621 | SO A MEDIDA | Ata, classe, marcos e propriedade das três marcas anteriores. |
| 56 | col278 | 06/11/26 | DECIDIDO. Quatro marcas no dia 06. Pausa paga 0. LEIS.md:80,82,158 | Se contínuo, pausa 60 e líquido factual ≈426. Pode retirar os 60 min indenizados indevidamente. | D3–D4, D7–D9. motor_calculo_v2.py:3673–3690 | SO A MEDIDA | Classe, devido, janela e preservação dos 410,5 min, HE e descontos zerados. |
| 71 | col474 | 17/12/26 | Trabalhado 504:56, pausa indenizada 0. Madrugada pertence a 17/12. LEIS.md:80,119 | Se contínuo, 564:58 − 60:02 = 504:56 no dia 17. | D3, D6, D8–D9. turnos.py:1474 | SO A MEDIDA | Classe, ata, devido e janela. |
| 72 | col474 | 18/12/26 | DECIDIDO. Madrugada pertence a 17/12. Noite pertence a 18/12. LEIS.md:82,119 | Se contínuo, separa as noites pelo vão de 14h34 e reúne cada pausa de 60 min. | D1–D3, D5–D6. turnos.py:1453,1474 | SO A MEDIDA | Classe e confirmação dos papéis internos nas duas noites. |
| 73 | col474 | 19/12/26 | Ficha: LEI NAO RESPONDE sobre união em folga. x_4: separador por classe resolve condicionalmente. PROMPTS.md:2852 | Em Base ou Plantão, jornada de 19/12, pausa 60 e líquido ≈509 min. Partido separa. | D1–D3, D6. turnos.py:1283 | SO A MEDIDA | Classe, papéis e vínculo da folga. |
| 74 | col474 | 20/12/26 | Ficha: LEI NAO RESPONDE sobre retorno da folga. Noite de 20/12 pertence a 20/12. LEIS.md:119, PROMPTS.md:2852 | Em classe contínua, madrugada em 19/12 e noite em 20/12, cada pausa de 60 min. | D1–D3, D6. turnos.py:1283,1474 | SO A MEDIDA | Classe, ata e vínculo da jornada anterior. |
| 75 | col474 | 21/12/26 | DECIDIDO. Madrugada pertence a 20/12, noite a 21/12. LEIS.md:82,119 | Se contínuo, duas jornadas separadas, cada uma com ≈506 min líquidos e pausa de 60. | D1–D3, D5–D6. turnos.py:1474 | SO A MEDIDA | Classe, ata e propriedade das marcas na virada da competência. |
| 76 | col474 | 22/12/26 | DECIDIDO. Marcas pertencem a 21/12. Nenhuma jornada iniciada em 22/12. LEIS.md:119 | Se contínuo, entrega 01:00–05:00 à jornada de 21/12, com pausa de 60. | D3, D6. turnos.py:308,1474 | SO A MEDIDA | Classe, ata e confirmação da continuidade. |
| 78 | col502 | 01/10/26 | Trabalhado 435, pausa 86, atraso 5, antecipada 0. LEIS.md:113,158 | Se contínuo, 521 − 86 = 435 min. D8 aplica teto da pontualidade. | D3–D4, D7–D9. motor_calculo_v2.py:1402 | SO A MEDIDA | Classe, marcos e previsto para provar atraso 5 e antecipada 0. |
| 79 | col502 | 01/12/26 | Trabalhado 599:41, pausa indenizada 0. Conta desde 07:00. LEIS.md:80,82,117 | Com janela diurna aplicável, 660:06 − 60:25 = 599:41. | D3–D4, D7–D9. motor_calculo_v2.py:1931,3673 | SO A MEDIDA | Classe, marco de saída, configuração da janela e apuração da pontualidade. |
| 80 | col532 | 26/09/26 | Trabalhado 285, pausa 0, atraso 0, antecipada 0. LEIS.md:121,158 | Par 07:00–11:45 mede 285 min se válido. D8 julga as pontas. | D2, D6, D8. motor_calculo_v2.py:1748 | SO A MEDIDA | Papéis, marcos e previsto do dia. |
| 134 | col820 | 31/08/26 | BATIDA. Jornada identificável em 31/08. Fronteira anterior incerta. LEIS.md:119,121–122 | E de 30/08 22:00 até 01/09 00:01 excede 26 h. Grupo de 31/08 pode formar 420 min líquidos, pausa 60. | D2–D3, D5–D6. turnos.py:390,1453 | SO A MEDIDA | DP: saída de 30/08 e confirmação da entrada de 31/08. Classe e ata. |
| 135 | col820 | 01/09/26 | DECIDIDO. Trabalhado 419:58, pausa indenizada 0, jornada de 01/09. LEIS.md:80,119 | Com D8 aplicável, 480:13 − 60:15 = 419:58. Separam os grupos vizinhos. | D3, D6, D8–D9. CORTES.md:916, motor_calculo_v2.py:3193 | SO A MEDIDA | Classe abrangida por D8, ata e devido. |
| 136 | col820 | 06/09/26 | DECIDIDO. Jornada de 06/09, folga trabalhada. LEIS.md:117,119 | Se contínuo, pausa ≈62 e líquido ≈408 min. Folga confirmada dispensa janela. | D1–D3, D6–D8. motor_calculo_v2.py:1778 | SO A MEDIDA | Classe, papéis e confirmação do previsto zero. |
| 139 | col849 | 13/12/26 | Trabalhado 263, pausa 54, atraso 0, antecipada 157. LEIS.md:113,158 | Se contínuo, 317 − 54 = 263 min. Teto seria 157 com previsto líquido de 420. | D3–D4, D8–D9. motor_calculo_v2.py:1402 | SO A MEDIDA | Classe, marcos, previsto e cálculo da antecipada. |
| 143 | col911 | 08/09/26 | DECIDIDO. Todas as marcas no dia 08. Pausa paga 12,4 min. LEIS.md:80,119,158 | Com devido 70 e gozo 57:38, D9 entrega 12:22, ou 12,4 min arredondados. | D3–D4, D7–D9. motor_calculo_v2.py:3681–3690 | SO A MEDIDA | Classe, ata, janela e preservação dos 461,2 min trabalhados, HE e descontos zerados. |
| 159 | col946 | 06/10/26 | CADASTRO. Jornada de 06/10. Faltam marcos reais da pausa. LEIS.md:119 | Se contínuo, grupo 12:57–21:23, pausa ≈71, líquido ≈435 min. | D1–D3, D6–D7. turnos.py:1474 | SO A MEDIDA | DP: marcos reais da pausa, classe e ata. |

Nos casos 73 e 74, o separador da V6 esclarece a pergunta registrada na ficha. A resposta individual depende da classe e dos papéis, conforme x_4, seção 4. Por isso ambos ficam em **SO A MEDIDA**. `app/docs/PROMPTS.md:2852`, `app/docs/LEIS.md:121`.

## 2. Conferência das contas financeiras

| Caso | Diferença que o desenho precisa resolver | Condição a conferir |
|---|---|---|
| 26 | Pausa paga 60 → 0. Trabalhado 654,7 preservado. | D9 recebe o gozo real e D8 conserva as pontas pertinentes. motor_calculo_v2.py:3193–3230 |
| 56 | Pausa paga 60 → 0. Trabalhado 410,5 preservado. | D9 reconhece a pausa deslocada. D8 mantém a janela diurna. motor_calculo_v2.py:3638–3690 |
| 79 | Pausa paga 60 → 0. Trabalhado 593 → 599,7. Desconto 9,8 → 3,1, conforme o candidato medido. | Entrada efetiva às 07:00 e recálculo da pontualidade. motor_calculo_v2.py:1969,1402 |
| 143 | Pausa paga 70 → 12,4. Candidato 1 entregou 21,2. Trabalhado de referência 461,2. | D9 utiliza os 57:38 efetivamente gozados. motor_calculo_v2.py:3681–3690 |

A confirmação desses valores para o desenho único está [nao verificado].

## 3. ERRA e PIORA

**Nenhum ERRA ou PIORA integral demonstrado neste lote.** As divergências numéricas dos candidatos estão em x_3. A execução dos nove passos ainda está [nao verificado].

## 4. Passos que ficaram ambíguos

| Passo | Ambiguidade encontrada no lote | Menor esclarecimento necessário |
|---|---|---|
| D1 | O separador depende da classe, ausente em numerosos casos. | Definir a classe pelo DNA do vínculo daquele dia. `app/escala/servico_jornada.py:130–166` |
| D2–D3 | Nos casos 43, 45 e 46, D3 começa pela entrada comprovada, mas ela pode estar faltando. | Explicitar a sequência saída da pausa, retorno e saída final, condicionada à limpeza pelo DP. `app/docs/LEIS.md:652` |
| D3–D4 | O critério posicional existente exige uma única borda fechada e nenhuma pausa previamente marcada. D3 pretende reconhecer a pausa antes. | Definir a passagem de D3 para D4 de modo compatível com as duas condições. `app/ponto/turnos.py:621–685` |
| D5–D6 | No caso 45, entre a E de 26/10 e a primeira marca de 27/10 decorrem 24h12min10s. O teto de 26 h admite essa extensão temporal. | Exigir prova positiva de continuidade antes de fechar com a marca da jornada seguinte. `app/ponto/turnos.py:1453`, `app/docs/LEIS.md:119` |
| D6 | Nos casos 43, 45 e 46, falta a entrada cujo dia D6 utilizaria. | Explicitar a atribuição da jornada incompleta pelos marcos da véspera, aproveitando o tratamento existente da saída órfã. `app/ponto/turnos.py:299–305` |
| D7 | O adaptador atual exclui turnos sem entrada dos períodos financeiros. | Definir como entregar o trecho comprovável posterior ao retorno junto do estado de entrada faltante. `app/ponto/adaptador_motor.py:60–70` |
| D8–D9 | O trabalho factual do caso 79 mede 656:53. A resposta legal após a janela diurna é 599:41. | Explicitar qual parcela D9 desconta do trabalhado apurado em turnos diurnos. `app/ponto/motor_calculo_v2.py:1931,3666–3690` |
| D9 | A pausa efetiva pode cair na cauda. O corte específico da cauda determina tratamento próprio. | Explicitar a precedência dessa exceção sobre a fórmula geral do suprimido. `app/docs/PROMPTS.md:3071` |

**Placar final conferido:** 0 + 0 + 31 + 0 = 31 casos. A certificação integral permanece pendente dos insumos individualizados na tabela. [nao verificado]

## 28/12 00:19 · sessao 97971c603151 · - · - · origem=Ronald (tmux)

RESUMO: achado | zeram fora do motor 3 | zeram com o motor 13 | zeram so com a saida do circulo 3 | ficam 4 | proximo: decidir a saida dos tres e conferir o contrato do fechamento | onde: app/ponto/tests/test_contract_no_batida_date.py:406

**Parecer:** o desenho pode eliminar 19 dos 23 lugares, mediante as condições abaixo. Os quatro restantes exigem solução própria para as causas F, H e E. Mesmo resolvido o círculo, o placar permanece em 19/20 enquanto houver dívida J. `app/docs/CORTES.md:1325-1330`, `app/core/contratos_estruturais.py:225-230`.

## 1. Os 23 lugares

A classificação considera o desenho completo de x_2 como hipótese. ZERA significa que existe um caminho identificado no código para eliminar a pergunta paralela. A prova de funcionamento permanece [nao verificado].

| J | Lugar atual e expressão | Pergunta que faz | Com o desenho |
|---|---|---|---|
| J01 | `app/chamados/services/disputa_emissao.py::_orfao_resolvido_cross_meianoite:810` — `_tz.localtime(t.entrada.timestamp).date()` | A entrada pertence à virada que resolve a cobrança? | **FICA.** H precisa identificar a jornada específica do chamado. |
| J02 | `app/chamados/services/disputa_emissao.py::_orfao_resolvido_cross_meianoite:811` — `_tz.localtime(t.saida.timestamp).date()` | A saída fecha aquela jornada através da meia-noite? | **FICA.** Deve ser resolvido junto com J01, preservando as cobranças legítimas. |
| J03 | `app/escala/utils.py::montar_grade_prevista_periodo_por_turno:1994` — `locs[_k][0].date()` | Em qual linha da grade colocar a marca que sobrou? | **FICA.** F precisa ler o dia julgado por PK e preservar a saída que fecha o turno. |
| J04 | `app/ponto/calculador/nucleo.py::minutos_do_oraculo:220` — `tu[0].date()` | Em qual dia agrupar os minutos do turno construído por sequência? | **FICA até resolver o círculo.** Depois, lê o dia entregue pelo juiz ou o ramo é aposentado. |
| J05 | `app/ponto/janelas.py::competencia_fechada:100` — `_tz.localtime(timestamp).date()` | A competência física da marca está protegida? | **FICA.** A guarda consulta deliberadamente o dia do turno e o dia físico. |
| J06 | `app/ponto/motor_calculo_v2.py::_periodos_pelo_marco:635` — `localizar(b.timestamp).date()` | Quais dias consultar para reconstruir períodos pela ata? | **ZERA com motor.** D1–D7 entregam períodos e ata já compostos. |
| J07 | `app/ponto/motor_calculo_v2.py::_periodos_pelo_marco:743` — `localizar(e).date()` | A qual dia pertence o período que será substituído? | **ZERA com motor.** Lê o dia do período julgado. |
| J08 | `app/ponto/motor_calculo_v2.py::_periodos_pelo_marco:744` — `localizar(k).date()` | A qual dia pertencem os intervalos que serão substituídos? | **ZERA com motor.** Recebe as pausas do mesmo período. |
| J09 | `app/ponto/motor_calculo_v2.py::MotorBase._dia_do_turno_do_par:1060` — `_ent.date()` | Qual dia governa a janela financeira do par quando falta resposta no mapa? | **ZERA com motor.** Recebe `dia_jornada` da autoridade. |
| J10 | `app/ponto/motor_calculo_v2.py::MotorBase._previsto_do_dia:1470` — `quando.date()` | Qual previsto líquido deve consultar? | **ZERA com motor.** Consulta o previsto do dia entregue. |
| J11 | `app/ponto/motor_calculo_v2.py::MotorBase._intervalo_descontado_no_dia:1556` — `quando.date()` | Qual intervalo já está descontado do previsto? | **ZERA com motor.** Consulta a declaração da jornada entregue. |
| J12 | `app/ponto/motor_calculo_v2.py::MotorBase._julgar_pontualidade:2441` — `e.date()` | Qual DNA e vínculo fornecem os marcos? | **ZERA com motor.** Consulta os marcos da jornada julgada. |
| J13 | `app/ponto/motor_calculo_v2.py::MotorBase._julgar_pontualidade:2481` — `e.date()` | Em qual data construir o marco de entrada? | **ZERA com motor.** Usa o marco do dia julgado. |
| J14 | `app/ponto/motor_calculo_v2.py::MotorBase._julgar_pontualidade:2506` — `e.date()` | Qual dia governa a pontualidade da volta da pausa? | **ZERA com motor.** Usa a pausa e os marcos daquela jornada. |
| J15 | `app/ponto/motor_calculo_v2.py::MotorBase._julgar_pontualidade:2586` — `e.date()` | Deve recuar um dia para construir o marco noturno? | **ZERA com motor.** A posição do marco vem do dia e DNA julgados. |
| J16 | `app/ponto/motor_calculo_v2.py::MotorBase._julgar_pontualidade:2588` — `e.date()` | Qual data usar no outro ramo da mesma decisão? | **ZERA com motor.** Mesma fonte de J15. |
| J17 | `app/ponto/motor_calculo_v2.py::MotorBase._julgar_pontualidade:2598` — `localizar(entrada).date()` | Em qual dia construir o marco de saída sem cruzamento previsto? | **ZERA com motor.** Usa o marco associado à jornada. |
| J18 | `app/ponto/motor_calculo_v2.py::MotorBase.calcular_mes:2798` — `entrada_local.date()` | Qual dia atribuir ao par que não consta no mapa? | **ZERA com motor.** Todo período apurável recebe seu dia da autoridade. |
| J19 | `app/ponto/motor_calculo_v2.py::MotorBase.calcular_mes:2826` — `data_jornada = _prev_dj` | O vão de até seis horas permite herdar o dia anterior? | **FICA até resolver o círculo.** A propriedade da jornada passa a ser decidida inteiramente pelo juiz. |
| J20 | `app/ponto/propositor.py::dia_posicional_completo:364` — `_tzp.localdate(b.timestamp)` | Quais marcas entram na prova posicional de completude? | **FICA até resolver o círculo.** Precisa selecionar as marcas pelo dia julgado e preservar a prova de completude. |
| J21 | `app/ponto/services/fechamento.py::apurar_por_fatia:255` — `_data_local(b.timestamp)` | Quais marcas entram na fatia de determinado vínculo? | **ZERA condicionalmente.** Recebe jornadas julgadas e depois recorta por vínculo e dia. |
| J22 | `app/ponto/services/fechamento.py::recalcular_fechamento_mes:1048` — `timezone.localtime(b.timestamp).date()` | Em quais dias existe presença sem cobertura das fatias? | **ZERA condicionalmente.** Lê presença pelo dia julgado das marcas. |
| J23 | `app/ponto/services/fechamento.py::recalcular_fechamento_mes:1094` — `timezone.localtime(_p_orf.entrada).date()` | Em qual dia publicar os minutos do período órfão? | **ZERA condicionalmente.** Lê o dia associado à identidade daquele período. |

Conferência da contagem: o registro expande os cinco ordinais de `e.date()` separadamente, produzindo os 23 lugares. `app/ponto/tests/test_contract_no_batida_date.py:173-339,387-406`.

## 2. Os 14 lugares do motor

### A entrada única que os antecede

A autoridade reúne as marcas apuráveis, ata, DNA, vínculos, jornadas vizinhas e instante de referência. Entrega dia, identidade do par, pausas efetivas e estado aberto ou fechado. Espelho, fechamento, histórico e C9 precisam consumir essa mesma geometria. `app/ponto/turnos.py:3154-3249,3309-3395`, `app/docs/CORTES.md:1005-1006`.

Hoje o adaptador entrega `(entrada, saída)` e perde o dia. O motor monta outro mapa posteriormente. `app/ponto/adaptador_motor.py:80-81`, `app/ponto/motor_calculo_v2.py:2734-2743`.

| Grupo | Quantidade | Condição que permite zerar |
|---|---:|---|
| B — J06, J07, J08, J18 | 4 | Ata e marcas compostas antes do motor, com dia por identidade do par e sem fallback civil. `motor_calculo_v2.py:635,743-744,993-1004,2798` |
| A — J09, J12–J17 | 7 | Janela e pontualidade recebem o dia julgado, com DNA e marcos daquele vínculo. `motor_calculo_v2.py:1060,2441-2598` |
| A — J10, J11 | 2 | Previsto, pausa devida e intervalo descontado recebem o mesmo dia, inclusive nas chamadas auxiliares. `motor_calculo_v2.py:1470,1556,2127,3214,3289,3681,3719` |
| Herança — J19 | 1 | O juiz distingue continuidade de jornada nova pela classe, ata e vínculo. A competência recorta depois dessa decisão. `motor_calculo_v2.py:2800-2851`, `app/docs/LEIS.md:119,155` |

**Os 13 primeiros zeram pela troca de origem e propagação do dia.** J19 também perde sua necessidade técnica, mas exige a decisão própria do item seguinte. `app/docs/CORTES.md:1321-1322,1330`.

Condições adicionais para proteger a conta:

- J06–J08 precisam preservar todas as pausas comprovadas, seus segundos e a propriedade das marcas. `app/ponto/motor_calculo_v2.py:689-778`.
- J09–J17 precisam distinguir trabalhado factual, base de HE e pontualidade. A propagação do dia, sozinha, não resolve a valoração da entrada e da pausa. `app/ponto/motor_calculo_v2.py:1931-1969,3196-3232,3663-3692`.
- J18 precisa reconhecer também entradas cujo tipo gravado não corresponde ao papel julgado. `app/ponto/motor_calculo_v2.py:993-1004`, `app/docs/LEIS.md:121`.
- J19 precisa conservar as caudas legítimas, separar vínculos e impedir pagamento duplicado na virada. `app/docs/LEIS.md:119,155`, `app/ponto/motor_calculo_v2.py:2800-2851`.

O portão do V4 permanece obrigatório. Os contraexemplos de borda da competência e turno vivo entram antes dos 14 lugares. A autorização para alterações financeiras exige decisão específica. `app/docs/CORTES.md:1000,1006,1317,1329-1331`, `CLAUDE.md:123`.

## 3. Saídas propostas para o círculo

### J19 — Herança

**Opção A — Recomendada.** Devolver J19 à fatia da DIA que troca a origem dos períodos, por aval próprio, após a entrada única estar provada. Já houve autorização nesse sentido, posteriormente substituída. `app/docs/CORTES.md:1078,1330`.

- Arquivos mínimos: `app/ponto/motor_calculo_v2.py:2764-2842` e `app/ponto/tests/test_ramo2_heranca_vao.py:424-464`.
- Estimativa de 25–50 linhas de motor e 15–30 de testes, uma volta conjunta com a troca de origem. [nao verificado] [nao verificado]
- Se os dois julgamentos da virada deixarem de existir, mais 15–35 linhas de `app/ponto/services/fechamento.py:355-417`, compartilhadas com J21. [nao verificado]

**Opção B.** Manter a VAO como dona e permitir expressamente sua fatia antes do 20/20, depois da convergência do juiz. A autorização também precisa rever a condição anterior de limpeza com valor igual. `app/docs/BACKLOG.md:2441`, `app/docs/CORTES.md:1330`.

- Mesmo custo de código, uma volta própria e uma integração adicional. Estimativa [nao verificado].
- Maior risco de convivência temporária entre a herança e a nova origem. `app/ponto/motor_calculo_v2.py:2800-2826`.

**Para o colaborador:** a cauda legítima continua no dia de início. A jornada independente pertence ao próprio dia, inclusive com efeito sobre feriado e DSR. Na troca de vínculo, o RED precisa exigir 240 minutos em D e 300 em D+1. O teste existente ainda espera ambos em D. `app/docs/LEIS.md:119,155`, `app/ponto/tests/test_ramo2_heranca_vao.py:437-464`.

**Risco e perda:** retirar cedo pode perder trabalho legítimo ou duplicar apuração. Deixar como está conserva a atribuição por distância. Dos 42 pares informados no parecer, a herança acertou 11, errou quatro e deixou 27 dependentes de outras informações. `x_5_parecer_de_2412.md:29`, `app/ponto/motor_calculo_v2.py:2800-2826`.

### J04 — Oráculo

O próprio calculador possui um ramo que recebe `pares` com dia declarado. O comando ainda usa o ramo que monta turnos por sequência e os agrupa pela primeira marca. `app/ponto/calculador/nucleo.py:101-122,196-220`, `app/ponto/management/commands/e6_oraculo.py:156-163`.

**Opção A — Recomendada.** Antecipar, por aval próprio, a liquidação da APOSENTA-ORACULO. Preservar os serviços necessários à classificação de divergências e substituir o critério independente pelos casos certificados pela regra, conforme o corte já existente. `app/docs/PROMPTS.md:3766`, `app/docs/BACKLOG.md:2969`.

- Núcleo, comando e oito arquivos importadores identificados, incluindo `app/ponto/management/commands/e6_oraculo.py:195-213`, `app/ponto/services/teto_na_lista.py:86` e `app/folha/portas_retencao.py:376-378`.
- Aproximadamente 100 linhas do ramo de sequência sujeitas à remoção. Demais linhas e total de arquivos da liquidação [nao verificado]. Proposta de duas fatias, uma volta cada. [nao verificado]

**Opção B.** Fazer uma ponte temporária. Alimentar os consumidores restantes com os pares e dias julgados. Retirar o ramo de sequência e seus testes agora, deixando a liquidação restante para a obra dona. `app/ponto/calculador/nucleo.py:120,132-236`.

- Dois arquivos centrais, testes e aproximadamente 20–50 linhas de alimentação, além da remoção do ramo antigo. Uma volta sugerida. Estimativa [nao verificado]. [nao verificado]

**Para o colaborador:** podem mudar a classificação das divergências e as filas que dependem dela. O impacto financeiro direto dessa retirada está [nao verificado]. `app/ponto/management/commands/e6_oraculo.py:195-213`.

**Risco e perda:** retirar o agrupador sem preservar seus consumidores pode alterar indevidamente listas de cadastro, retenções e diagnósticos. A aposentadoria também elimina uma comparação independente por sequência. A prova substituta precisa ter gabarito externo ao juiz. Mantendo o código antigo, J04 permanece pela L-111, inclusive se perder os chamadores. `app/docs/PROMPTS.md:3766`, `app/docs/LEIS.md:139`.

### J20 — Propositor

A completude posicional seleciona marcas pelo calendário, examina os marcos do vínculo e pode vetar uma cobrança apesar de o turno materializado continuar aberto. `app/ponto/propositor.py:277-368`, `app/chamados/reconciliador.py:84-117`.

**Opção A — Recomendada como primeiro passo.** Antecipar a fatia correspondente da bateria v3 mediante aval próprio. Selecionar as marcas apuráveis pelo dia julgado por PK, usando a mesma carga e preservando a prova posicional conservadora até completar a bateria. `app/ponto/turnos.py:3371-3387,3406-3409`.

- Arquivos centrais: `app/ponto/propositor.py`, `app/ponto/turnos.py` e `app/chamados/reconciliador.py`.
- Estimativa de 35–90 linhas e uma volta. Alcance das demais portas [nao verificado].
- Uma carga compartilhada é condição relevante. A tentativa anterior consumiu três voltas e foi bloqueada também pelo custo de consultas. `app/docs/RELATO.md:3869,3881,3899,3904`.

**Opção B.** Retirar definitivamente o veto e fazer o reconciliador consultar o fechamento da jornada específica pelo juiz, após certificar os casos que dependem exclusivamente do propositor. `app/ponto/propositor.py:341-368`, `app/chamados/reconciliador.py:84-117`.

- Dois arquivos centrais mais `turnos.py`, se precisar ampliar a entrega da autoridade.
- Retirada potencial de aproximadamente 90 linhas e acréscimo de 15–40. Duas voltas propostas, prova e substituição. Estimativa [nao verificado].

**Para o colaborador:** conforme o dado fornecido, o propositor segura 648 dos 3.847 turnos abertos. Em 401 deles é a única proteção. Dos 532 turnos com saída que escapam dessa proteção, o juiz resolve 499. A correção pela lei dos 401 exclusivos e dos 33 restantes está [nao verificado]. `x_5_parecer_de_2412.md:49`.

**Risco e perda:** a retirada prematura pode reabrir cobranças indevidas. Conservar a seleção civil pode continuar ocultando furos reais. O RED deve proteger tanto a jornada efetivamente completa quanto a incompleta. `app/chamados/tests/test_turno_aberto_veto_posicional.py:50-61`.

## 4. Causas F, H e B

As três seguem fechadas para construir. `app/docs/CORTES.md:1582`.

| Causa | O que o lugar precisa |
|---|---|
| F — J03 | Consumir corretamente a saída que fecha a jornada antes de destinar a sobra pelo dia julgado. Preservar a sobra genuinamente órfã. `app/escala/utils.py:1994-2012`, `app/escala/tests/test_sobra_na_borda_nao_vira_intervalo.py:233-246` |
| H — J01/J02 | Ligações estáveis entre chamado e jornada, inclusive após correção do instante da entrada. Uma jornada vizinha fechada não basta para resolver o chamado. Conferir também a guarda de `app/escala/servico_jornada.py:245-260`. `app/chamados/services/disputa_emissao.py:802-814,872-882`, `app/docs/RELATO.md:369` |
| B — J06/J07/J08/J18 | Um mapa completo de períodos julgados, inclusive quando o papel da marca difere do tipo gravado. Preservar o caso dos 240 minutos e o feriado do dia da jornada, além dos 15 pares de outro dia exigidos como RED. `app/ponto/motor_calculo_v2.py:993-1004`, `app/ponto/tests/test_noturno_v4_janela_dia_do_turno.py:214-219`, `app/docs/CORTES.md:1078,1322` |

## 5. A guarda e os três lugares do fechamento

**J05 FICA.** O dia físico serve à proteção da competência da marca. A guarda também precisa proteger a competência da jornada. A primeira entrada confirmada ainda exige separar a data declarada do formulário do dia julgado. Só depois da prova própria da causa E poderá reclassificar-se a projeção física como P. `app/ponto/janelas.py:87-112`, `app/chamados/services/materializacao.py:636-653,1874-1886`, `app/docs/CORTES.md:1325`.

**J21 ZERA** se a fatia receber jornadas completas, identificadas pelo vínculo e dia, antes de recortar. As duas bordas continuam necessárias para carregar marcas candidatas. `app/ponto/services/fechamento.py:255,369-420`.

**J22 ZERA** se a descoberta de presença fora das fatias usar o dia julgado e distinguir uma cauda pertencente à jornada anterior de uma presença realmente sem vínculo. `app/ponto/services/fechamento.py:1045-1052`.

**J23 ZERA** se cada período órfão carregar seu dia na origem. Existe mapa de dia por identidade do período publicado pelo motor, mas sua utilização depende da cura da origem. `app/ponto/services/fechamento.py:1093-1097`, `app/ponto/motor_calculo_v2.py:321,3146`.

Os três podem baixar pelo contrato externo se receberem diretamente a resposta única da autoridade. Caso J23 continue dependendo do mapa atual do motor, sua baixa terá de esperar a cura desse mapa. `app/ponto/turnos.py:3119-3127`, `app/ponto/motor_calculo_v2.py:2798-2826`.

## 6. A conta e o placar

| Destino pelo desenho | Lugares | Total |
|---|---|---:|
| Fora do motor, condicionado ao fechamento | J21–J23 | 3 |
| Motor, incluindo a futura solução de B | J06–J18 | 13 |
| Decisão sobre o círculo | J04, J19, J20 | 3 |
| Ficam com o desenho contratado | J01–J03, J05 | 4 |
| **Total** | | **23** |

Base da classificação: `app/ponto/tests/test_contract_no_batida_date.py:173-339`, `app/docs/CORTES.md:1321-1330,1582`.

| Cenário | J restantes | Placar resultante |
|---|---:|---:|
| Estado atual | 23 | 19/20 |
| Desenho externo completo | 20 | 19/20 |
| Externo + motor, mantendo B fechada | 11 | 19/20 |
| Externo + motor, incluindo B | 7 | 19/20 |
| Externo + motor + saída dos três do círculo | 4 | 19/20 |
| Também resolvidas F, H e E, com todas as provas | 0 | 20/20 condicionado |

Projeções condicionais à execução e ao portão estrutural, `app/core/contratos_estruturais.py:225-230,1061-1063`, `app/core/tests/test_selo_contratos_estruturais.py:81-98`.

Se o fechamento de J23 depender da futura troca do mapa do motor, a distribuição por etapa passa a ser dois externos e 14 dependentes do motor, conservando três do círculo e quatro restantes. `app/ponto/services/fechamento.py:1094`, `app/ponto/motor_calculo_v2.py:2798-2826`.

**Conclusão:** resolver o círculo é necessário, mas insuficiente para chegar ao 20/20. A decisão precisa considerar também os quatro lugares restantes e a condição de entrada única do fechamento. Nenhuma baixa está provada como pronta para pouso. `app/docs/CORTES.md:1006,1330,1582`, `app/ponto/tests/test_contract_no_batida_date.py:615-618`.

## 28/12 00:19 · sessao 951b20255bd8 · - · - · origem=Ronald (tmux)

RESUMO: achado | casos 31 | acerta 0 | erra 0 | so a medida 30 | sem resposta 1 | proximo: completar as atas, classes e marcos faltantes | onde: app/ponto/turnos.py:1177

A prova distingue a conta factual demonstrável do resultado que o desenho efetivamente entregaria após aplicar classe, ata, cadastro e janela financeira. Os dados faltantes estão identificados em cada caso. `app/ponto/motor_calculo_v2.py:1748,2129`

As referências a `x_3_casos.md` e `x_4_a_lei_respondida_de_novo.md` correspondem às linhas dos anexos fornecidos.

## 1. Prova dos 31 casos

| ID | Pessoa | Dia | A lei manda | O desenho dá | Passo | Veredito | O que falta |
|---:|---|---|---|---|---|---|---|
| 48 | col202 | 26/11 | Trabalhado 529, pausa 12, atraso 0, antecipada 0. `x_3_casos.md:4` | 07:00–16:01, menos 12 = 529 min factuais | D3/D7/D9, `turnos.py:527` | SO A MEDIDA | Classe, papéis e pontualidade [nao verificado] |
| 54 | col263 | 24/08 | Um grupo do dia 24, pausa paga 0. `x_3_casos.md:6-7` | 08:50–19:00, gozo 59,8 min, indenização zero se devido 60 | D3/D9, `motor_calculo_v2.py:3682` | SO A MEDIDA | Classe, devido e janela para conferir os 432,6 min [nao verificado] |
| 55 | col263 | 02/12 | Trabalhado 605, pausa 7, atraso 0, antecipada 0. `x_3_casos.md:9` | 08:50–19:02, menos 7 = 605 min factuais | D3/D7/D9, `turnos.py:527` | SO A MEDIDA | Classe, papéis e pontualidade [nao verificado] |
| 63 | col438 | 09/09 | Pausa paga 0, união em folga sem resposta. `x_3_casos.md:11-12` | Base ou Plantão admite reunião, Partido separa, gozo informado 58,5 min | D1/D3/D9, `PROMPTS.md:2852` | SEM RESPOSTA | Classe, ata e decisão integral da geometria [nao verificado] |
| 81 | col587 | 23/08 | CADASTRO, grupos 08:57–13:05 e 13:58–17:18. `x_3_casos.md:14` | Pode reunir com pausa de 53 min no dia 23 | D1/D3, `turnos.py:1474` | SO A MEDIDA | DP deve confirmar marcos reais e classe [nao verificado] |
| 82 | col587 | 06/09 | CADASTRO, grupos 08:59–13:01 e 13:57–17:20. `x_3_casos.md:16` | Pode reunir com pausa de 56 min no dia 06 | D1/D3, `turnos.py:1474` | SO A MEDIDA | DP deve confirmar marcos reais e classe [nao verificado] |
| 83 | col587 | 20/09 | CADASTRO, grupos 09:08–13:00 e 13:59–17:21. `x_3_casos.md:18` | Pode reunir com pausa de 59 min no dia 20 | D1/D3, `turnos.py:1474` | SO A MEDIDA | DP deve confirmar marcos reais e classe [nao verificado] |
| 84 | col587 | 04/10 | BATIDA, saída às 14:59 ou 19:00. `x_3_casos.md:20` | Pausa possível de 57 min, fechamento ainda indeterminado | D2–D4, `turnos.py:665-685` | SO A MEDIDA | DP deve confirmar saída e papel da quinta marca [nao verificado] |
| 85 | col587 | 18/10 | CADASTRO, grupos 09:01–12:59 e 13:59–17:17. `x_3_casos.md:22` | Pode reunir com pausa de 60 min no dia 18 | D1/D3, `turnos.py:1474` | SO A MEDIDA | DP deve confirmar marcos reais e classe [nao verificado] |
| 86 | col587 | 01/11 | CADASTRO, grupos 08:56–13:01 e 14:01–17:23. `x_3_casos.md:24` | Pode reunir com pausa de 60 min no dia 01 | D1/D3, `turnos.py:1474` | SO A MEDIDA | DP deve confirmar marcos reais e classe [nao verificado] |
| 87 | col587 | 15/11 | CADASTRO, grupos 08:57–13:02 e 13:58–17:20. `x_3_casos.md:26` | Pode reunir com pausa de 56 min no dia 15 | D1/D3, `turnos.py:1474` | SO A MEDIDA | DP deve confirmar marcos reais e classe [nao verificado] |
| 88 | col587 | 29/11 | CADASTRO, grupos 08:59–13:01 e 13:59–17:22. `x_3_casos.md:28` | Pode reunir com pausa de 58 min no dia 29 | D1/D3, `turnos.py:1474` | SO A MEDIDA | DP deve confirmar marcos reais e classe [nao verificado] |
| 89 | col587 | 13/12 | CADASTRO, grupos 08:58–13:00 e 13:58–17:20. `x_3_casos.md:30` | Pode reunir com pausa de 58 min no dia 13 | D1/D3, `turnos.py:1474` | SO A MEDIDA | DP deve confirmar marcos reais e classe [nao verificado] |
| 90 | col587 | 20/12 | CADASTRO, grupos 08:59–12:59 e 14:29–17:25. `x_3_casos.md:32` | Vão anterior de 11h01, possível jornada diurna com pausa de 90 min | D1–D3/D6, `PROMPTS.md:2852` | SO A MEDIDA | DP deve confirmar marcos, classe e papel de 21:58 [nao verificado] |
| 122 | col707 | 03/10 | 10:00, 12:02, 13:03, 22:07 no dia 03, folga trabalhada. `x_3_casos.md:34` | Bordas 10:00–22:07, pausa de 61 min se confirmadas as marcas internas | D2/D3/D6, `LEIS.md:119` | SO A MEDIDA | Marcas internas, classe e papel de 09:56 do dia 04 [nao verificado] |
| 140 | col872 | 14/09 | 09:58, 13:08, 14:09, 18:31 no dia 14. `x_3_casos.md:36` | Bordas 09:58–18:31, pausa de 61 min se comprovada | D2/D7, `turnos.py:781` | SO A MEDIDA | As duas marcas internas não constam do campo marcas, falta ata e classe [nao verificado] |
| 144 | col915 | 12/10 | 13:03, 15:01, 15:57, 21:23 no dia 12. `x_3_casos.md:38` | Bordas 13:03–21:23, pausa de 56 min se comprovada | D2/D7, `turnos.py:781` | SO A MEDIDA | Marcas internas, ata e classe [nao verificado] |
| 145 | col915 | 15/10 | CADASTRO, 08:04, 12:15, 13:10, 16:23 no dia 15. `x_3_casos.md:40` | Bordas 08:04–16:23, pausa possível de 55 min | D1/D2/D7, `LEIS.md:118` | SO A MEDIDA | DP deve confirmar horário real diurno e marcas internas [nao verificado] |
| 146 | col922 | 18/12 | BATIDA, manhã anterior incerta, madrugada de 19 pertence ao dia 18. `x_3_casos.md:42-43` | Pode reunir 23:51–09:23 com pausa de 60 min, manhã anterior continua incerta | D2/D3/D6, `turnos.py:255` | SO A MEDIDA | DP deve confirmar papéis de 23:52 e 06:02, saídas e classe [nao verificado] |
| 147 | col922 | 19/12 | Nenhuma jornada nova, cauda pertence ao dia 18. `x_3_casos.md:45` | D6 mantém a cauda no dia 18 se D3 confirmar a jornada inteira | D3/D6, `LEIS.md:119` | SO A MEDIDA | Classe, ata e propriedade da cauda [nao verificado] |
| 148 | col922 | 20/12 | Uma jornada do dia 20, trabalhado 525:12, indenização 0. `x_3_casos.md:47-48` | 584:44 menos 59:32 = 525:12 factuais, zero se devido 60 min | D3/D6–D9, `LEIS.md:80,119` | SO A MEDIDA | Classe elegível de D8, marcos e devido cadastral [nao verificado] |
| 149 | col923 | 24/12 | 19:34, 01:01, 02:00, 05:06 no dia 24. `x_3_casos.md:50` | Jornada possível do dia 24, pausa de 59 min se comprovada | D2/D6/D7, `LEIS.md:119` | SO A MEDIDA | Marcas internas, classe e vínculo da virada [nao verificado] |
| 150 | col924 | 03/09 | CADASTRO, 13:01, 15:56, 16:57, 21:24 no dia 03. `x_3_casos.md:52` | Bordas 13:01–21:24, pausa possível de 61 min | D1/D2/D7, `LEIS.md:118` | SO A MEDIDA | DP deve confirmar célula, marcos e marcas internas [nao verificado] |
| 151 | col924 | 14/09 | CADASTRO, separação entre 13 e 14 dependente dos marcos. `x_3_casos.md:54` | Reunião integral 17:07–21:23 do dia seguinte teria 28h16 e é vedada por D5 | D2/D3/D5/D6, `turnos.py:390` | SO A MEDIDA | DP deve confirmar células dos dois dias e papéis da virada [nao verificado] |
| 152 | col924 | 15/09 | CADASTRO, 13:14, 16:09, 17:08, 21:19 no dia 15. `x_3_casos.md:56` | Vão anterior de 15h51, possível jornada do dia 15 com pausa de 59 min | D1/D3/D6, `PROMPTS.md:2852` | SO A MEDIDA | DP deve confirmar célula, marcos e marcas internas [nao verificado] |
| 153 | col924 | 08/10 | Trabalhado 559, pausa 60, atraso 0, antecipada 0. `x_3_casos.md:58` | 12:01–22:20, menos 60 = 559 min factuais | D3/D8/D9, `motor_calculo_v2.py:1402` | SO A MEDIDA | Classe, marcos e previsto para demonstrar desconto zero [nao verificado] |
| 170 | col990 | 25/10 | Separar jornadas de 24/10 e 25/10 pelo vão de 10h. `x_4_a_lei_respondida_de_novo.md:21` | D3 separa pelo vão, ressalvada pausa declarada pela ata | D1/D3/D6, `PROMPTS.md:2852` | SO A MEDIDA | Ata e papéis individuais [nao verificado] |
| 171 | col990 | 08/11 | Separar jornadas de 07/11 e 08/11 pelo vão de aproximadamente 10h. `x_4_a_lei_respondida_de_novo.md:22` | D3 separa pelo vão, ressalvada pausa declarada pela ata | D1/D3/D6, `PROMPTS.md:2852` | SO A MEDIDA | Ata e papéis individuais [nao verificado] |
| 172 | col990 | 22/11 | Separar jornadas de 21/11 e 22/11 pelo vão de aproximadamente 9h59. `x_4_a_lei_respondida_de_novo.md:23` | D3 separa pelo vão, ressalvada pausa declarada pela ata | D1/D3/D6, `PROMPTS.md:2852` | SO A MEDIDA | Ata e papéis individuais [nao verificado] |
| 173 | col990 | 11/12 | Separar 10 e 11/12, pausa paga 0. `x_4_a_lei_respondida_de_novo.md:24`, `x_3_casos.md:66` | Vão de 10h, reunião integral vedada por 26h40, pausa de 60,4 min | D3/D5/D9, `turnos.py:390` | SO A MEDIDA | Devido, ata e conta dos 439,5 min [nao verificado] |
| 174 | col990 | 20/12 | Separar jornadas de 19/12 e 20/12 pelo vão de aproximadamente 9h59. `x_4_a_lei_respondida_de_novo.md:25` | D3 separa pelo vão, ressalvada pausa declarada pela ata | D1/D3/D6, `PROMPTS.md:2852` | SO A MEDIDA | Ata e papéis individuais [nao verificado] |

## 2. ERRA e PIORA

**Nenhum ERRA demonstrado.** Nenhuma PIORA demonstrada. Os resultados dos candidatos antigos fornecidos em x_3 são insuficientes para estabelecer uma regressão do desenho único [nao verificado].

Três pontos financeiros merecem prova específica.

- **54:** a pausa de 59,8 min produziria indenização zero para devido de 60. Os 432,6 min trabalhados dependem da janela financeira. `app/ponto/motor_calculo_v2.py:1931,3682`
- **63:** os candidatos mostram HE passando de 0 para 180,4 min e pontualidade de 119,9 para 59,6 min. Se confirmada folga com previsto zero, o teto da pontualidade deve zerá-la. `x_3_casos.md:11`, `app/ponto/motor_calculo_v2.py:1205`
- **173:** a reunião integral de 26h40 fica proibida, mas a preservação de 439,5 min trabalhados e a indenização zero ainda dependem da conta de D9. `app/ponto/turnos.py:390`, `x_3_casos.md:66`

## 3. Passos do desenho que ficaram ambíguos

| Passo | Ambiguidade neste lote | Condição do código |
|---|---|---|
| D1/D3 | A mesma sequência de quatro marcas admite reunião em Base e Plantão e divisão em Partido. | Separadores de 3h, 8h e 0h em `app/ponto/motor_calculo_v2.py:835,3956,3310`. |
| D2 | Nos casos 122, 140, 144 e 149, marcas internas aparecem na resposta da lei, mas precisam de comprovação na entrada do juiz. | A pausa depende das marcas entregues a `app/ponto/turnos.py:781`. |
| D3/D4 | O caso 84 exige escolher entre duas possíveis saídas posteriores à pausa. | A condição posicional exige uma figura identificável em `app/ponto/turnos.py:665-685`. |
| D3/D5 | Nos cinco vãos respondidos novamente, a exceção da ata permanece relevante. No 173, o teto absoluto impede a reunião integral. | `app/docs/PROMPTS.md:2852`, `app/ponto/turnos.py:390`. |
| D5/D6 | No caso 151, o teto de 26h impede o fechamento integral, mas a divisão correta depende dos papéis das marcas. | `app/ponto/turnos.py:1440-1463`. |
| D7/D9 | As pausas de 12 e 7 minutos dos casos 48 e 55 precisam chegar à conta pelo valor cru, apesar do piso atual de 15 minutos. | `app/ponto/turnos.py:482,527,781`. |
| D8 | A conta factual de 148 fecha em 525:12. A classe e o desenho cadastrado que autorizam essa conta financeira estão ausentes. | `app/docs/PROMPTS.md:3980`, `app/ponto/motor_calculo_v2.py:2021`. |
| D8 | O desconto zero dos casos 48, 55 e 153 depende do previsto e dos marcos. | `app/ponto/motor_calculo_v2.py:1205,1402`. |
| D9 | A indenização zero dos casos 54, 63, 148 e 173 depende do devido cadastral e do gozo reconhecido. | `app/ponto/motor_calculo_v2.py:2129,3682`. |

**Fecho do lote:** as contas factuais de 48, 55, 148 e 153 coincidem aritmeticamente com a lei fornecida. A aplicação financeira integral permanece SO A MEDIDA pelas condições de D8 e D9. `app/ponto/motor_calculo_v2.py:1931,2129,1205`

## 28/12 00:17 · sessao 2aa7f7fe0808 · - · - · origem=Ronald (tmux)

**J04 e J20 ficam com o desenho da parte 1.** Ambos podem zerar mediante aval próprio para resolver o círculo. `app/docs/CORTES.md:1330`.

- **J04** — `app/ponto/calculador/nucleo.py:220`, `tu[0].date()`. Agrupa períodos do oráculo pelo dia civil. O ramo `pares=` já aceita o dia julgado, mas o comando ainda utiliza o ramo independente. Recomendo antecipar a APOSENTA-ORACULO, preservando a soma dos pares e o classificador de divergência utilizado em produção. `app/ponto/calculador/nucleo.py:120`, `app/ponto/management/commands/e6_oraculo.py:163,195-213`.
- **J20** — `app/ponto/propositor.py:364`, `_tzp.localdate(b.timestamp) == dia`. Seleciona as marcas para testar a completude posicional. Recomendo carregar marcas apuráveis atribuídas ao dia pelo juiz, usando a mesma carga dos turnos e preservando o veto até testar os casos exclusivos. A retirada definitiva do veto depende da bateria. `app/ponto/propositor.py:277-368`, `app/chamados/reconciliador.py:84-117`, `app/ponto/turnos.py:3406-3409`.

O histórico de J20 demonstra o custo da carga duplicada: três voltas consumidas, regressão de consultas e fechamento sem pouso. `app/docs/RELATO.md:3869,3881,3899,3904`.

Qualquer J remanescente mantém o placar em 19/20. O 20/20 requer todas as exceções vazias e a declaração verde no pouso autorizado. `app/core/contratos_estruturais.py:225-230,1061-1063`, `app/core/tests/test_selo_contratos_estruturais.py:81-98`.

_7770 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
