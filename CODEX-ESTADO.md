# CODEX-ESTADO

> Ultima resposta processada: **26/12/2026 05:32** · publicado em **26/12/2026 05:33** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 26/12 05:32 · sessao 65df614a751b · CENTRAL-DE-ACAO-GAVETA · construtor · origem=Code

RESUMO: achado | proximo: Code certificar os REDs e sessão decidir os achados | onde: app/ponto/views.py:2786

### Achados D-6

- **Ausência:** sem permissão, as duas portas devolvem 302 sem mensagem de recusa. `app/ponto/views.py:2786`, `:2891`.
- **GPS ausente:** o catálogo exclui esse motivo da fila, embora o aval preveja sua decisão na gaveta. `app/chamados/catalogo/natureza.py:21`, `:44`, `:63`.
- **Régua:** os POSTs de corroborar e realocar não conferem o estado de cobrança do chamado. `app/chamados/views.py:477`, `:488`. Efeito em execução [nao verificado].

### D-0 — Prazo

Cura aplicada em [smoke_processo.py](core/tests/smoke_processo.py:15), preservando `monotonic()`.

RED proposto em `app/core/tests/test_smoke_processo_prazo.py:12`. O mutante remove `freezegun.configure`. O teste exige estouro do prazo antes da escrita da marca de conclusão.

**Imports tardios sob congelamento encontrados:**

- `app/chamados/tests/test_resolver_decide.py:1232`, `:1339`.
- `app/chamados/tests/test_atalho_he_na_central.py:581`.

Se ocorrerem como primeiro import do módulo, a configuração chega depois do início do congelamento. Ordem efetiva na suíte [nao verificado]. [nao verificado]

### Os 16 mutantes

| Mutante | Equivalente? | Teste destinado a matar o mutante ou guarda anterior | [nao verificado]
|---|---|---|
| a02 | Não | `test_resolver_decide.py::HoraExtraTest.test_he_exige_o_acesso_a_resolver_e_a_acao_de_autorizar` — linha 640. |
| a04 | Não | `test_resolver_decide.py::ExcecaoTest.test_aprovar_excecao_exige_a_pessoa_do_endereco_e_o_papel` — linha 366. |
| a06 | Não | Mesmo teste de a04, pela retirada da guarda do papel. | [nao verificado]
| a07 | Não | Mesmo teste de a02, pela exibição indevida do botão ao leitor da folha. | [nao verificado]
| a09 | Sim | `app/chamados/services/painel.py:155` limita a consulta a VIVOS, conforme `app/chamados/catalogo/motor.py:24`. |
| a10 | Não | `test_resolver_decide.py::PortasDaGavetaTest.test_ausencia_exige_editar_ausencias_na_gaveta_e_nas_duas_portas` — linha 825. |
| b01 | Não | `test_resolver_decide.py::TelaDoCasoTest.test_abre_primeiro_a_respondida_e_so_oferece_correcao_para_hora` — linha 440. |
| b03 | Não | `test_resolver_decide.py::TelaDoCasoTest.test_horario_implausivel_pede_motivo_na_gaveta_e_na_porta` — linha 460. |
| b06 | Não | Mesmo teste de b01, pela abertura indevida da pergunta sem resposta. | [nao verificado]
| b90 | Sim | `app/chamados/services/resolver_caso.py:54` e `app/chamados/juizes.py:1601` excluem perguntas validadas. |
| c01 | Sim | `app/chamados/catalogo/natureza.py:21`, `:44`, `:63` excluem GPS ausente da fila. |
| c02 | Não | `test_resolver_decide.py::GpsTest.test_batida_alheia_nao_aparece_nem_pode_ser_retratada` — linha 94. |
| d01 | Não | `test_resolver_decide.py::PortasDaGavetaTest.test_referencia_a_dia_alheio_nao_oferece_decisao_da_ausencia` — linha 855. |
| d07 | Não | `test_resolver_decide.py::PortasDaGavetaTest.test_regua_registrada_nao_oferece_as_acoes_da_regua_em_cobranca` — linha 905. |
| f06 | Não | `test_resolver_decide.py::HoraExtraTest.test_dia_decidido_fora_do_periodo_nao_abre` — linha 671. |
| f07 | Não | `test_resolver_decide.py::HoraExtraTest.test_retrato_de_outra_pessoa_nao_pode_alimentar_a_decisao` — linha 682. |

No d01, a guarda da raiz protege o caso comum. O teste cobre também um dia alheio cujo documento referencia uma raiz da própria pessoa, relação permitida pelo FK. `app/ponto/models.py:806`, `app/chamados/services/resolver_caso.py:134`, `:141`. Existência desse caso em produção [nao verificado].

### Entrega ao Code

- [smoke_processo.py](core/tests/smoke_processo.py:15)
- [test_smoke_processo_prazo.py](core/tests/test_smoke_processo_prazo.py:12)
- [test_resolver_decide.py](chamados/tests/test_resolver_decide.py:94)

Sintaxe AST e `git diff --check` conferidos. Suíte, REDs e execução dos mutantes [nao verificado], conforme o rito solicitado. Nenhuma alteração em código de produção. [nao verificado]

## 26/12 04:56 · sessao d2cf20a9060b · EXAME-NOTURNO-SEM-VEREDITO · leitura · origem=Code

RESUMO: achado | proximo: incorporar o fechamento por prazo à fatia (f) do Haiku | onde: eval/noturno.py:36-49

## 1. A causa

O harness executa três operações em série por pergunta.

| Operação | Onde | Custo |
|---|---|---|
| Oráculo | `eval/harness.py:75`, `eval/oraculo.py:107-124` | Docker exec e shell Django quando há medidor, com teto de 120 s. |
| Tiro | `eval/harness.py:14-29,52-61` | Requisição ao copiloto, com teto HTTP de 90 s. |
| Contexto real | `eval/harness.py:33-51,82` | Outro Docker exec, outro shell Django e nova obtenção do contexto, com teto de 120 s. |

O tempo `seg` mede somente o tiro HTTP. O custo individual do oráculo e do contexto real em produção é [nao verificado]. `eval/harness.py:22-29`.

**Conta pelo x_1:**

| Noite | Gravadas | Tiro médio | Tempo restante por pergunta* | Teto |
|---|---:|---:|---:|---:|
| 13/12 | 27 | 21,9 s | 22,5 s | 1.200 s |
| 23/12 | 23 | 25,4 s | 26,7 s | 1.200 s |
| 24/12 | 30 | 20,4 s | 19,6 s | 1.200 s |
| 25/12 | 50 | 11,4 s | 12,6 s | 1.200 s |

\* Aproximação calculada por `(1200 − soma dos tiros) / gravadas`. Inclui o entorno e eventual pergunta interrompida. `x_1_noites.txt:2-15`.

Hoje, pela última noite medida, cabem **50 de 72 perguntas**. Faltaram 22. Mantido o ritmo global de 24 s por pergunta, as 72 consumiriam aproximadamente 1.728 s, somente no harness. `x_1_noites.txt:14-15`.

O descarte é lógico. O bruto já gravado permanece disponível, mas:

- O harness só imprime `gravado:` depois de percorrer toda a lista. `eval/harness.py:73-87`.
- O `TimeoutExpired` em `noturno.py:36-37` fica sem tratamento. A execução termina antes de chamar o juiz e antes de produzir o relatório. `eval/noturno.py:38-49,113-114`.
- A escrita por linha não tem `flush` explícito. O corte também pode perder linhas ainda no buffer. `eval/harness.py:73-84`.

O juiz existente consegue julgar um arquivo parcial de JSONL válido. `eval/juiz.py:199-204,320-321`.

## 2. Entrada de obra

**(1) Já faz ou é produção?** É defeito do exame automático. O julgamento existe, mas o orquestrador impede sua execução quando vence o prazo. Cadastro e decisão do DP não resolvem a causa. `eval/noturno.py:36-49`.

**(2) Quanto afeta?** Treze noites consecutivas sem veredito no anexo fornecido. Na última, 22 perguntas ficaram sem execução completa. O backlog registra ausência de veredito desde 18/11. Colabs, dias e minutos por competência efetivamente afetados são [nao verificado]. `x_1_noites.txt:2-15`, `x_2_linha_do_backlog.txt:1`.

**(3) Cabe em saída existente?** Sim. O juiz e o relatório atuais podem aproveitar o bruto parcial e declarar sua cobertura. Isso resolve a perda do veredito e torna explícita a incompletude. `eval/juiz.py:199-204`, `eval/noturno.py:60-62,113-117`.

Colocar os quatro casos do Haiku no início também permite priorizá-los, pois hoje o diff os insere perto do fim do golden. Ainda faltaria demonstrar a ausência de regressão nos casos antigos. `eval/golden.py:345-356` (x_4), `eval/harness.py:67-74`.

**(4) Depende de juiz em obra?** Sim. Há cruzamento direto em `eval/harness.py` e `eval/juiz.py`.

O Haiku já acrescenta o descritor, dispensa `contexto_real` nos quatro pedidos e introduz o julgamento determinístico `pedido_confere`. `eval/harness.py:52-113` e `eval/juiz.py:200-243` (x_4).

Deve entrar como extensão da fatia **(f) do Haiku**, na mesma cópia, conforme a ENTRADA-DE-OBRA (4). `CLAUDE.md:273-276`.

**(5) Apetite.** Proponho uma entrega incorporada à fatia (f), com o teto compartilhado de duas voltas depois da primeira leitura do verificador. `CLAUDE.md:277-283`, `x_3_aval_do_haiku.txt:19`.

## 3. A menor cura na origem

| Arquivo e linha atual | Mudança proposta |
|---|---|
| `eval/harness.py:64-87` | Prazo cooperativo, encerramento limpo do arquivo, `flush` por linha e declaração do universo previsto, gravado e faltante. |
| `eval/harness.py:41-56`, `eval/oraculo.py:107-124` | Respeitar o tempo restante nas operações da pergunta. |
| `eval/noturno.py:36-49` | Tratar o limite e encaminhar ao juiz o arquivo exato da rodada, inclusive quando parcial. |
| `eval/noturno.py:60-62,90-114` | Relatar cobertura, ausência de veredito e estouros do juiz e do investigador. Gravar o relatório antes da investigação opcional. |
| `eval/estatisticas.py:14-35` | Explicitar a cobertura quando apresentar resultados parciais. |

O denominador deve ser a lista efetivamente carregada pelo harness, incluindo as exploratórias aceitas. O gerador pede quatro, mas o número aceito pode variar. `eval/gerador.py:15,101-129`, `eval/harness.py:67-72`.

Exemplo de resultado esperado para uma rodada como a de 25/12:

> INCOMPLETO — 50/72 perguntas gravadas. 22 não concluídas.  
> Julgamento das 50 gravadas — resultado a apurar.

O placar continua usando `VEREDITOS_OK`, e a comparação preserva a referência anterior de cada caso, mesmo quando ele falta numa noite parcial. `eval/noturno.py:26-27,51-62`, `eval/juiz.py:29`.

Há ainda um ajuste na mesma fatia do Haiku: o investigador atualmente ignora apenas `ok`. Ele pode investigar um `pedido_certo` e refazer sondas dos quatro casos. Deve respeitar os acertos e o julgamento exclusivamente do pedido. `eval/investigador.py:227-244`, `eval/juiz.py:29` (x_4).

A cura corrige a origem da perda, no próprio fechamento da rodada, consumindo os dados existentes e o juiz existente. É a aplicação da LEI-AKITA 1 e 2. `CLAUDE.md:11-16`.

### Horário

A declaração atual deriva o horário pelo vizinho das 05:35 e pelo piso das 04:06. A duração registrada na cópia é 1.802 s. Arredondando para 31 minutos, com dois minutos de folga, resulta **05:02**, com término orçado às 05:33. `app/config/crons.py:191,291-305,639-640`, `app/config/crons_duracao.json:56`.

Durante a execução rodam também o consumidor de eventos a cada minuto, alertas, detecção de ausências e lavras periódicas. `app/config/crons.py:397-433`.

Depois vêm pre-fechamento às 05:35, health crawl às 05:38 e geração das células às 05:50. Seguem os trabalhos da manhã, incluindo termômetro, reconciliação e cartório. `app/config/crons.py:443-503,671`.

O pico das 06:00 às 07:30 informado pelo Ronald tem intensidade em produção [nao verificado].

Aumentar isoladamente o teto do harness pode invadir esses trabalhos. O limite precisa considerar gerador, harness, juiz e investigador. `eval/noturno.py:29-44,92-94`.

### Quem recebe o aviso

O cron já passa pelo envelope `cron_run.sh`. Ele encaminha falhas à Pauta de sistema da **TI**, no tenant juliani, e encerra a pauta quando o cron se recupera. `app/config/crons.py:1600-1607,2020-2023`, `bin/cron_run.sh:27-38`, `app/core/services/crons_quebrados.py:57-82`.

Quando faltar veredito, o relatório deve registrar a falha e a execução deve terminar com código de erro, preservando essa porta de aviso. O recebimento efetivo dos avisos nas noites anteriores é [nao verificado].

## 4. Quem constrói

- **Sessão:** alterações em `eval/`, RED antes e Codex verificador. `x_3_aval_do_haiku.txt:19`, `CLAUDE.md:325-335`.
- **Opus:** eventual alteração em `app/config/crons.py`. `CLAUDE.md:330-331`.

**A cura inicialmente dispensa edição do cron.** O horário já é derivado da duração medida. Uma eventual mudança de duração deve passar pela derivação existente. `app/config/crons.py:269-305,639-640`.

Nenhum cron declara dependência do noturno na cópia examinada. Ele é classificado como infraestrutura. `app/config/crons.py:639-640,2442`.

## 5. Casos RED, descritos, sem rede

| Caso | Prova esperada |
|---|---|
| Prazo após dois de cinco casos | Fecha o arquivo válido, chama o juiz sobre os dois e relata três faltantes. `eval/harness.py:73-87` |
| Prazo antes do primeiro caso | Relatório com zero gravados, cinco faltantes, sem veredito e saída de erro. `eval/noturno.py:36-49` |
| Prazo durante o contexto | Preserva os casos anteriores e registra a pergunta interrompida como incompleta. `eval/harness.py:75-84` |
| Rodada antiga ao lado da atual | Julga exclusivamente o caminho da rodada atual. `eval/noturno.py:38-43` |
| Juiz demora ou falha | Relatório da cobertura permanece, com falha explícita do julgamento. `eval/noturno.py:43-49` |
| Investigador demora ou falha | O relatório e o veredito já obtido sobrevivem. `eval/noturno.py:92-114` |
| Quatro pedidos do Haiku | Pedido correto recebe `pedido_certo`, errado recebe `pedido_errado`, sem julgamento pelo LLM. `eval/juiz.py:236-243` (x_4) |
| Caso antigo ausente numa parcial | A ausência fica explícita e seu resultado anterior permanece disponível para a comparação seguinte. `eval/noturno.py:54-58` |

Todos executáveis com relógio, subprocessos e arquivos simulados. RED ainda não executado [nao verificado].

## 6. Teto e prova de conclusão

**Duas voltas compartilhadas com a fatia (f)**, conforme o aval do Haiku. `x_3_aval_do_haiku.txt:19`.

Na primeira madrugada após o pouso, a prova é: [nao verificado]

- **72/72 Golden julgadas**, sendo 68 antigas e quatro novas. `eval/golden.py:5-347`, x_4.
- **4/4 `pedido_certo`**. `eval/juiz.py:236-243` (x_4).
- **Zero regressões nos casos antigos**, comparadas por ID com a referência válida anterior. `eval/noturno.py:51-58`.
- **76/76 perguntas julgadas**, caso o gerador aceite as quatro exploratórias, e zero faltantes. `eval/gerador.py:101-129`.
- Relatório emitido dentro do corredor previsto. `app/config/crons.py:639-640`.

A noite-alvo é **26/12 às 05:02**, se o pouso ocorrer antes dela. Caso contrário, a primeira madrugada posterior ao pouso. Resultado dessas noites [nao verificado]. [nao verificado]

A entrada independente deve ser encerrada em favor da fatia (f), com o achado e o teto registrados, conforme `CLAUDE.md:273-283`.

## 26/12 04:50 · sessao e6fd3e7e5dca · DIA-DA-BATIDA-JUIZ-UNICO · leitura · origem=Code

RESUMO: achado | casos 29 de 29 | proximo: conferir as lacunas de cadastro e de lei | onde: app/docs/LEIS.md:80

## Critérios da leitura

- A pausa batida a menor só indeniza quando a supressão supera 10 minutos. Nesse caso, indeniza-se o déficit inteiro, com adicional de 50%. A flag `intervalo_indenizavel` decide exclusivamente a pausa não batida. Nenhum dos 29 casos exige essa flag para decidir a indenização decorrente da pausa efetivamente batida. L-031, `app/docs/LEIS.md:79`, `app/docs/LEIS.md:80`, `app/docs/CORTES.md:1059`.
- A referência do intervalo é o cadastro. Nos dias com marcos declarados, considerei a diferença entre os dois marcos internos. Nas folgas, indiquei a referência dos dias vizinhos do mesmo vínculo e a condição cadastral. `app/docs/LEIS.md:80`.
- O trabalhado real é a extensão da jornada menos a pausa efetivamente gozada. Quando esta é inferior à cadastrada, mostro também o líquido decorrente da retirada integral do intervalo cadastrado pela redação da L-032. A articulação dessas duas grandezas para a pausa parcialmente suprimida merece confirmação de lei. `app/docs/LEIS.md:82`, `app/docs/PROMPTS.md:215`, `app/docs/PROMPTS.md:14`.
- Para HE, **P** é o previsto líquido pelos marcos do dia. O excedente apresentado é o candidato à HE diária, condicionado ao limite aplicável, à janela, à autorização e à tolerância. A supressão indenizada sai desse excedente. `app/docs/PROMPTS.md:3148`, `app/docs/PROMPTS.md:215`, `app/docs/LEIS.md:117`.
- Na CLT, a referência registrada é HE50. Na CCT, o percentual depende da régua cadastrada. Quando indico divisão em 50% e 100%, ela é condicionada à régua com degrau de 120 minutos exemplificada na lei. `app/docs/PROMPTS.md:1360`, `app/docs/LEIS.md:84`.
- O teto de atraso e saída antecipada usa o trabalhado real antes da janela de HE. Em folga, o teto é zero. `app/docs/LEIS.md:113`, `app/docs/PROMPTS.md:14`.

**Notação:** os valores de duração estão em minutos:segundos. Todas as batidas e marcos provêm do bloco identificado na primeira coluna de `x_1_ficha.md`, fornecido na mensagem. A ficha não tem linhas numeradas disponíveis nesta leitura. As referências `LEIS.md`, `PROMPTS.md` e `CORTES.md` da tabela correspondem aos arquivos em `app/docs/`.

## Os 29 dias

| n | Jornada | Intervalo batido (min) | Intervalo devido (min) e origem | Intrajornada a indenizar (min) | Trabalhado do dia (min) | HE do dia (min) e percentual | Atraso / saída antecipada (min) | Lei, arquivo:linha | O que falta |
|---|---|---:|---|---:|---|---|---|---|---|
| 1 — 1008, col114 | 04/11 12:50:55 · 04/11 17:00:05 · 04/11 18:00:47 · 04/11 21:11:16 | 60:42 | 60 — 14h–15h | 0 | 500:21 − 60:42 = **439:39** | 0 para P=440 | 170:55 / 0 brutos. Teto: **0:21 / 0** | L-031/032/093/097, LEIS.md:80,82,113,117 | Janela, tolerância e autorização [nao verificado] |
| 2 — 1009, col243 | 23/08 09:58:47 · 23/08 14:58:21 · 23/08 15:53:35 · 23/08 18:04:38 | 55:14 | 60 — 11h–12h | 0 | 485:51 − 55:14 = **430:37**. Retirada integral de 60: 425:51 | 0 sem autorização, com janela ativa. Candidato 10:37 ou 5:51, P=420, percentual CCT | 178:47 / 0 brutos. Teto **0 / 0** | L-031/032/084/093/097, LEIS.md:80,82,118,113,117 | CCT, tolerância, janela e autorização [nao verificado] |
| 3 — 1010, col263 | 24/08 08:50:54 · 24/08 16:12:34 · 24/08 17:12:22 · 24/08 19:00:39 | 59:48 | 60 — 14h–15h | 0 | 609:45 − 59:48 = **549:57**. Retirada de 60: 549:45 | 0 sem autorização, com janela ativa. Candidato 129:57 ou 129:45, P=420. Se degrau aplicável: 120 a 50% + 9:57 ou 9:45 a 100% | **0 / 0** | L-031/032/093/097, LEIS.md:80,82,113,117; PROMPTS.md:1360 | CCT, tolerância, janela e autorização [nao verificado] |
| 4 — 1011, col278 | 06/11 07:44:08 · 06/11 14:41:17 · 06/11 15:41:16 · 06/11 15:50:30 | 59:59 | 60 — 12h–13h | 0 | 486:22 − 59:59 = **426:23**. Retirada de 60: 426:22 | 0 se bloqueada ou tolerada. Candidato 6:23 ou 6:22, P=420, percentual CCT | 0 / 9:30 brutos. Teto **0 / 0** | L-031/032/093/097, LEIS.md:80,82,113,117 | CCT, tolerância, janela e autorização [nao verificado] |
| 5 — 1032, col502 | 01/12 06:02:48 · 01/12 16:53:01 · 01/12 17:53:26 · 01/12 18:00:06 | 60:25 | 60 — 14h–15h | 0 | 717:18 − 60:25 = **656:53** | 0 para P=660 | 0 / 59:54 brutos pelas pontas externas. Teto **3:07** para a soma | L-031/032/084/093, LEIS.md:80,82,118,113 | Rateio se a volta da pausa compõe o atraso; limite contratual [nao verificado] |
| 6 — 1072, col592 | 17/12 12:00:09 · 17/12 15:02:02 · 17/12 16:02:27 · 18/12 00:02:12 | 60:25 | 60 — 18h–19h | 0 | 722:03 − 60:25 = **661:38** | 0 sem autorização, com janela ativa. Candidato 221:38, P=440. Se degrau aplicável: 120 a 50% + 101:38 a 100% | **0 / 0** | L-031/032/085/093/097, LEIS.md:80,82,119,113,117 | CCT, tolerância, janela e autorização [nao verificado] |
| 7 — 1073, col592 | 21/12 11:58:30 · 21/12 15:15:50 · 21/12 16:13:50 · 22/12 00:02:43 | 58:00 | 60 — 18h–19h | 0 | 724:13 − 58:00 = **666:13**. Retirada de 60: 664:13 | 0 sem autorização, com janela ativa. Candidato 226:13 ou 224:13, P=440. Se degrau aplicável: 120 a 50% + 106:13 ou 104:13 a 100% | **0 / 0** | L-031/032/085/093/097, LEIS.md:80,82,119,113,117 | CCT, tolerância, janela e autorização [nao verificado] |
| 8 — 1074, col707 | 03/10 10:00:40 · 03/10 12:02:50 · 03/10 13:03:07 · 03/10 22:07:43 | 60:17 | 60 nos dias vizinhos de V1; folga sem marcos próprios | 0 para devido de 30 ou 60 | 727:03 − 60:17 = **666:46** | Folga comum: 0 se bloqueada; 666:46 a 100% se autorizada como folga trabalhada | **0 / 0** | L-031/093/097, LEIS.md:80,113,117; PROMPTS.md:299 | Intervalo cadastrado aplicável à folga e decisão de HE [nao verificado] |
| 9 — 1076, col769 | 10/09 07:10:00 · 10/09 10:14:38 · 10/09 11:13:38 · 10/09 19:03:53 | 59:00 | 60 — 13h–14h | 0 | 713:53 − 59:00 = **654:53**. Retirada de 60: 653:53 | 0 para P=660 | 0 / 176:07 brutos. Teto **0 / 5:07** | L-031/032/084/093, LEIS.md:80,82,118,113 | Limite contratual e janela [nao verificado] |
| 10 — 1077, col769 | 18/09 07:02:55 · 18/09 10:12:21 · 18/09 11:06:27 · 18/09 19:05:22 | 54:06 | 60 — 13h–14h | 0 | 722:27 − 54:06 = **668:21**. Retirada de 60: 662:27 | 0 se bloqueada ou tolerada. Candidato 8:21 ou 2:27 a 50%, P=660 | 0 / 174:38 brutos. Teto **0 / 0** | L-031/032/084/093/097, LEIS.md:80,82,118,113,117 | Jornada contratada, tolerância e autorização [nao verificado] |
| 11 — 1079, col788 | 19/12 13:11:11 · 19/12 18:52:36 · 19/12 19:40:09 · 19/12 22:17:52 | 47:33 | 60 — 16h–17h | **12:27 a 50%** | 546:41 − 47:33 = **499:08**. Retirada de 60: 486:41 | 0 sem autorização, com janela ativa. Candidato 499:08 − 420 − 12:27 = **66:41**, percentual CCT | 86:11 / 0 brutos. Teto **0 / 0** | L-031/032/093/097, LEIS.md:80,82,113,117; PROMPTS.md:215 | CCT, limite do turno partido, tolerância e autorização [nao verificado] |
| 12 — 1081, col789 | 05/09 07:30:58 · 05/09 14:44:55 · 05/09 15:44:16 · 05/09 15:51:26 | 59:21 | 60 — 12h–13h | 0 | 500:28 − 59:21 = **441:07**. Retirada de 60: 440:28 | 0 se bloqueada ou tolerada. Candidato 1:07 ou 0:28, P=440, percentual CCT | 0 / 28:34 brutos. Teto **0 / 0** | L-031/032/093/097, LEIS.md:80,82,113,117 | CCT, tolerância, janela e autorização [nao verificado] |
| 13 — 1082, col789 | 06/09 07:59:17 · 06/09 15:16:28 · 06/09 16:17:11 · 06/09 19:22:02 | 60:43 | 60 — 12h–13h | 0 | 682:45 − 60:43 = **622:02** | 0 sem autorização, com janela ativa. Candidato 182:02, P=440. Se degrau aplicável: 120 a 50% + 62:02 a 100% | **0 / 0** | L-031/032/086/093/097, LEIS.md:80,82,120,113,117 | CCT, tolerância e autorização [nao verificado] |
| 14 — 1083, col789 | 09/09 07:30:20 · 09/09 14:54:40 · 09/09 15:54:25 · 09/09 16:00:31 | 59:45 | 60 — 12h–13h, V1 | 0 | 510:11 − 59:45 = **450:26**. Retirada de 60: 450:11 | 0 sem autorização, com janela ativa. Candidato 10:26 ou 10:11, P=440, percentual CCT | 0 / 19:29 brutos. Teto **0 / 0** | L-031/032/093/097, LEIS.md:80,82,113,117 | CCT, tolerância e autorização desse dia [nao verificado] |
| 15 — 1085, col820 | 01/09 16:19:38 · 01/09 18:38:57 · 01/09 19:39:12 · 02/09 00:19:51 | 60:15 | 60 — 22h–23h, dia declarado V1 | 0 | 480:13 − 60:15 = **419:58** | 0 para P=660 de V1 | 0 / 400:09 brutos. Teto **0 / 240:02** em V1 | L-031/032/084/085/093, LEIS.md:80,82,118,119,113 | Aplicação do vínculo V2 sobreposto, caso altere o dia declarado [nao verificado] |
| 16 — 1086, col820 | 06/09 16:19:33 · 06/09 18:44:44 · 06/09 19:46:04 · 07/09 00:09:03 | 61:20 | 60 nos dias vizinhos de V1; folga materializada | 0 para devido de 30 ou 60 | 469:30 − 61:20 = **408:10** | 0 se bloqueada; 408:10 a 100% se autorizada como folga trabalhada. O feriado de 07/09 pertence à jornada iniciada naquele dia | **0 / 0** considerando V1 | L-031/085/093/097, LEIS.md:80,119,113,117; PROMPTS.md:299 | Intervalo da folga, eventual efeito de V2 e autorização [nao verificado] |
| 17 — 1087, col840 | 19/09 07:02:09 · 19/09 13:34:50 · 19/09 14:34:20 · 19/09 17:00:06 | 59:30 | 15 pelos marcos 15:15–15:30; 60 pelo piso se aferido pela jornada efetiva superior a 6h | 0 em ambos os valores devidos | 597:57 − 59:30 = **538:27**. Retirada de 60: 537:57 | 0 sem autorização, com janela ativa. Candidato 193:27 ou 192:57 para P=345. Se degrau aplicável: 120 a 50% + 73:27 ou 72:57 a 100% | 0 / 119:54 brutos. Teto **0 / 0** | L-031/032/084/093/097, LEIS.md:80,82,118,113,117; PROMPTS.md:3744,3758 | Limite contratual, CCT e incidência do piso no alongamento de jornada curta [nao verificado] |
| 18 — 1091, col868 | 16/11 19:16:15 · 17/11 03:39:16 · 17/11 04:35:52 · 17/11 06:49:36 | 56:36 | 60 — 01h–02h | 0 | 693:21 − 56:36 = **636:45**. Retirada de 60: 633:21 | 0 para P=660 | 76:15 / 0 brutos. Teto **23:15 / 0** | L-031/032/085/093, LEIS.md:80,82,119,113 | Jornada contratada e janela [nao verificado] |
| 19 — 1092, col868 | 24/11 19:06:38 · 25/11 03:30:46 · 25/11 04:33:22 · 25/11 08:04:34 | 62:36 | 60 — 01h–02h | 0 | 777:56 − 62:36 = **715:20** | 0 sem autorização, com janela ativa. Candidato **55:20 a 50%**, P=660 | 66:38 / 0 brutos. Teto **0 / 0** | L-031/032/085/093/097, LEIS.md:80,82,119,113,117 | Jornada contratada, tolerância e autorização [nao verificado] |
| 20 — 1093, col872 | 14/09 09:58:51 · 14/09 13:08:15 · 14/09 14:09:28 · 14/09 18:31:06 | 61:13 | 60 — 16h–17h | 0 | 512:15 − 61:13 = **451:02** | 0 sem autorização, com janela ativa. Candidato 11:02, P=440, percentual CCT | 0 / 108:54 brutos. Teto **0 / 0** | L-031/032/093/097, LEIS.md:80,82,113,117 | CCT, tolerância e autorização [nao verificado] |
| 21 — 1094, col899 | 15/11 10:06:32 · 15/11 13:00:04 · 15/11 14:00:05 · 15/11 20:00:04 | 60:01 | 60 nos dias vizinhos de V2; feriado sem marcos próprios | 0 para devido de 30 ou 60 | 593:32 − 60:01 = **533:31** | **533:31 a 100%**, feriado trabalhado em dia declarado folga de V2, pagamento direto pelo ciclo | **0 / 0** | L-031/086/093/097, LEIS.md:80,120,113,117; PROMPTS.md:1370,3176 | Intervalo cadastrado no feriado [nao verificado] |
| 22 — 1095, col911 | 08/09 09:58:19 · 08/09 12:41:11 · 08/09 13:38:49 · 08/09 22:05:13 | 57:38 | 70 — 14:40–15:50 | **12:22 a 50%**, se os 70 declarados são o devido; 0 se devido de 60 | 726:54 − 57:38 = **669:16**. Retirada de 70: 656:54 | 0 sem autorização, com janela ativa. Candidato **216:54 a 50%**, P=440, considerando indenização de 12:22 | **0 / 0** | L-031/032/034/093/097, LEIS.md:80,82,84,113,117; PROMPTS.md:215 | Confirmação do devido de 70, janela e autorização [nao verificado] |
| 23 — 1096, col915 | 12/10 13:03:53 · 12/10 15:01:10 · 12/10 15:57:49 · 12/10 21:23:53 | 56:39 | 60 — 18h–19h | 0 | 500:00 − 56:39 = **443:21**. Retirada de 60: 440:00 | HE100 por feriado = **0**, pois o plantão é previsto e o vínculo trabalha em feriado. Candidato de HE diária 3:21 ou 0, condicionado à régua CCT | 0 / 96:07 brutos. Teto **0 / 0** | L-031/032/086/093/097, LEIS.md:80,82,120,113,117 | CCT, tolerância e critério da HE diária [nao verificado] |
| 24 — 1103, col923 | 19/12 19:25:23 · 20/12 01:15:44 · 20/12 02:14:08 · 20/12 05:07:26 | 58:24 | 60 — 04h–05h | 0 | 582:03 − 58:24 = **523:39**. Retirada de 60: 522:03 | 0 sem autorização, com janela ativa. Candidato 103:39 ou 102:03, P=420, percentual CCT | 0 / 142:34 brutos. Teto **0 / 0** | L-031/032/084/085/093/097, LEIS.md:80,82,118,119,113,117 | Limite do turno partido, CCT, janela e autorização [nao verificado] |
| 25 — 1104, col923 | 24/12 19:34:08 · 25/12 01:01:14 · 25/12 02:00:46 · 25/12 05:06:58 | 59:32 | 60 — 04h–05h | 0 | 572:50 − 59:32 = **513:18**. Retirada de 60: 512:50 | HE100 do feriado de 25/12 = **0** pela L-085. Candidato 93:18 ou 92:50, P=420, condicionado à autorização e à CCT | 0 / 143:02 brutos. Teto **0 / 0** | L-031/032/085/093/097, LEIS.md:80,82,119,113,117 | Limite do turno partido, CCT, janela e autorização [nao verificado] |
| 26 — 1108, col926 | 05/09 11:01:41 · 05/09 12:06:59 · 05/09 12:59:02 · 05/09 20:01:51 | 52:03 | 60 nos dias vizinhos de V1; folga sem marcos próprios | 0 para devido de 30 ou 60 | 540:10 − 52:03 = **488:07**. Retirada de 60: 480:10 | 0 se bloqueada. 488:07 ou 480:10 a 100% se autorizada e aplicável a regra de folga trabalhada | **0 / 0** | L-031/032/093/097, LEIS.md:80,82,113,117; PROMPTS.md:299 | Intervalo cadastrado da folga, autorização e vigência do percentual na comp. 09 [nao verificado] |
| 27 — 1117, col967 | 01/10 11:59:47 · 01/10 15:29:59 · 01/10 16:28:17 · 01/10 20:36:38 | 58:18 | 60 — 18h–19h | 0 | 516:51 − 58:18 = **458:33**. Retirada de 60: 456:51 | 0 sem autorização, com janela ativa. Candidato 18:33 ou 16:51, P=440, percentual CCT | 0 / 143:22 brutos. Teto **0 / 0** | L-031/032/093/097, LEIS.md:80,82,113,117 | CCT, tolerância e autorização [nao verificado] |
| 28 — 1118, col967 | 07/10 12:00:34 · 07/10 15:44:12 · 07/10 16:48:42 · 07/10 20:30:54 | 64:30 | 60 — 18h–19h | 0 | 510:20 − 64:30 = **445:50** | 0 se bloqueada ou tolerada. Candidato 5:50, P=440, percentual CCT | 0 / 149:06 brutos. Teto **0 / 0** | L-031/032/093/097, LEIS.md:80,82,113,117 | CCT, tolerância e autorização [nao verificado] |
| 29 — 1120, col988 | 17/12 13:31:46 · 17/12 16:00:40 · 17/12 16:59:37 · 17/12 22:47:53 | 58:57 | 60 — 19h–20h | 0 | 556:07 − 58:57 = **497:10**. Retirada de 60: 496:07 | 0 sem autorização, com janela ativa. Candidato 77:10 ou 76:07, P=420, percentual CCT | 0 / 72:07 brutos. Teto **0 / 0** | L-031/032/093/097, LEIS.md:80,82,113,117 | Limite do turno partido, CCT, tolerância e autorização [nao verificado] |

## Consolidação

### 1. Intrajornada igual a zero pela lei

**27 dias de 19 pessoas**, considerando o intervalo devido pelos marcos declarados e, nas quatro folgas sem marcos, o devido de 30 ou 60 minutos. Todos esses casos têm pausa suficiente ou supressão dentro da tolerância de 10 minutos. L-031, `app/docs/LEIS.md:80`, `app/docs/CORTES.md:1059`, aplicada às 29 fichas de x_1.

### 2. Intrajornada indenizável

| Caso | Pessoa | Devido | Batido | Indenização |
|---|---|---:|---:|---:|
| 11 — 1079 | col788 | 60:00 | 47:33 | 12:27 |
| 22 — 1095 | col911 | 70:00, conforme marcos | 57:38 | 12:22, condicionada ao devido de 70 |
| **Total** | **2 pessoas** | | | **24:49** |

Adicional de 50% sobre ambos os déficits. Se o devido cadastral do caso 22 for de 60 minutos, o total passa a **12:27**, em uma pessoa, e os dias com indenização zero passam a 28, de 20 pessoas. `app/docs/LEIS.md:80`.

### 3. Dependência de cadastro

| Informação | Dias |
|---|---:|
| Flag `intervalo_indenizavel` necessária para decidir a pausa batida | **0** |
| Intervalo a confirmar em folga sem marcos próprios, com indenização zero tanto para 30 como para 60 minutos | **4** |
| Confirmação do devido de 70 minutos que pode alterar a indenização | **1** |
| Excedente diário positivo candidato a HE, condicionado à régua, tolerância e decisão aplicáveis | **20** |
| Folga comum trabalhada condicionada à decisão de HE | **3** |

São **29 dias de 21 pessoas** no universo fornecido. A autorização de HE e os cadastros necessários para fechar os valores condicionais estão [nao verificado]. `app/docs/LEIS.md:79`, `app/docs/LEIS.md:80`, `app/docs/LEIS.md:117`, `app/docs/PROMPTS.md:1360`, `app/docs/PROMPTS.md:3636`.

### 4. Perguntas distintas de lei

1. **Pausa parcialmente suprimida.** Qual valor deve constar como trabalhado remunerável do dia, quando o real pela batida e o líquido pela retirada integral do intervalo cadastrado divergem? Casos **2, 3, 4, 7, 9, 10, 11, 12, 14, 17, 18, 22, 23, 24, 25, 26, 27 e 29**. A L-032 manda retirar o cadastrado e o corte BUG-HE-INTRA-DOBRADA prevê trabalhado efetivo com supressão indenizada. A articulação para todos esses casos não está explicitada. `app/docs/LEIS.md:82`, `app/docs/PROMPTS.md:215`.

2. **Intervalo superior a 60 minutos.** No caso **22**, a L-031 enumera 30 ou 60 minutos, mas os marcos declaram 70. A indenização de 12:22 decorre dos 70 minutos. A hipótese de prevalência de 60 precisa de confirmação. `app/docs/LEIS.md:80`.

3. **Jornada curta alongada além de seis horas.** No caso **17**, o dia declarado prevê 15 minutos de pausa e foram efetivamente trabalhadas mais de seis horas. O corte do mínimo legal não explicita se a aferição da duração é pelo contratado ou realizado nesse caso. A resposta não altera a indenização, que é zero em ambas as hipóteses. `app/docs/PROMPTS.md:3744`, `app/docs/PROMPTS.md:3758`.

4. **Rateio da pontualidade com intervalo deslocado.** No caso **5**, o teto da soma é de 3:07. Pelas pontas externas, todo esse valor corresponde à saída antecipada. A lei não responde expressamente como a volta da pausa deslocada participa do rateio. `app/docs/LEIS.md:82`, `app/docs/LEIS.md:113`, `app/docs/PROMPTS.md:3672`.

5. **Folga trabalhada na competência 09.** Casos **16 e 26**. A janela de HE alcança a competência 09, mas o corte específico da folga trabalhada declara vigência a partir da competência 10. A incidência histórica dessa regra de pagamento exige esclarecimento. `app/docs/LEIS.md:117`, `app/docs/PROMPTS.md:299`.

**29 casos respondidos, com as condições e lacunas acima.** Somente leitura dos documentos autorizados e cálculo sobre x_1. Nenhum arquivo criado, editado ou apagado.

## 26/12 04:38 · sessao da9605969e49 · V3-BATERIA-DE-CASOS-PELA-REGRA · verificador · origem=Code

RESUMO: verde | fila 0 | commit a1175d306c687d71f3aa333b23d6c60b5b353f20 | proximo: selos de host, suite inteira da árvore de pouso e opus final | onde: CLAUDE.md:175-178

**O motivo que retirou o col1023 do lote anterior foi corrigido.** O teste reproduz o turno fechado e certifica a resposta da regra nas fronteiras contratadas. `app/ponto/tests/test_v3_col1023_particao_calculador.py:38-114`.

## 1. Fidelidade da montagem

- A entrada de 12/11 está gravada no banco de teste e permanece fora do recorte entregue ao motor. O teste confere explicitamente as batidas desse recorte. `app/ponto/tests/test_v3_col1023_particao_calculador.py:45-53`.
- O provedor `ultima_batida` consulta a mesma autoridade usada pelo fechamento, sem corte temporal. `app/ponto/turnos.py:3032-3038`, `app/ponto/services/fechamento.py:345-348,869-872,1007-1010`.
- O pareador usa o fato posterior para fechar o turno na saída de 06/11. O teto de fechamento é **500 + 240 = 740 minutos**, suficiente para o par de 500,8402 minutos. Isso também corrige a referência a 680 minutos no laudo anterior. `app/ponto/turnos.py:73-89,1141-1173`.
- O teste exige turno fechado, as duas pontas reais e efetivas e exatamente um período pertencente ao dia 06/11. A geometria coincide com a sonda fornecida. `app/ponto/tests/test_v3_col1023_particao_calculador.py:63-75`, `x_2_dia_real_do_motor.txt:6-7`.

Os elementos fictícios e as simplificações da montagem estão declarados no cabeçalho. `app/ponto/tests/test_v3_col1023_particao_calculador.py:7-10`.

## 2. Gabaritos pela regra

| Conta | Resultado |
|---|---:|
| Distância da entrada ao marco | 279,8769167 min |
| Distância da saída ao marco | 279,0367167 min |
| Duração real | 8h20min50,412s |
| 30.050,412 segundos ÷ 60 | **500,8402 min** |
| Previsto (500 − 60) | 440 min |

Fonte das entradas da conta: `app/ponto/tests/test_v3_pausa_l084.py:73-80`, `app/ponto/tests/test_v3_col1023_particao_calculador.py:39-41`.

- **Pausa zero.** As duas pontas excedem 180 minutos de distância dos respectivos marcos. A L-084 recusa o cadastro como descrição desse turno, inclusive para desconto da pausa pré-assinalada. `app/docs/LEIS.md:118`, `app/docs/PROMPTS.md:3996`.
- **Pontualidade zero.** A L-084 determina a dispensa. A L-093 também limita o desconto a zero, pois o trabalhado supera o previsto em 60,8402 minutos. `app/docs/LEIS.md:113,118`.
- **Janela HE.** A L-084 precede a janela e preserva as pontas reais. `app/docs/PROMPTS.md:250`.
- **Partição.** Um par fechado, carimbado, crescente, identificado e único exige o censo `(1, 0, 0, 0, 0, 0)`. `app/docs/LEIS.md:119`, `app/ponto/calculador/periodo.py:661-667,751-766,822`.
- **Publicação.** Os mesmos 500,8402 minutos são exigidos no calculador e no `DiaPago` do oráculo, pelas portas usadas pelo fechamento. `app/ponto/tests/test_v3_col1023_particao_calculador.py:78-114`, `app/ponto/services/fechamento.py:1526-1555`.

Os gabaritos atendem à L-110 e ao item 13 da LEI-AKITA. `app/docs/LEIS.md:138`, `CLAUDE.md:40-48`.

## 3. Pino, gêmeo e mutantes

O pino cobra a acusação de Cadastro x Realidade com o dia, as duas pontas reais e os respectivos marcos cadastrados. A resposta decorre da L-084 e do corte que exige a identidade do dia. `app/docs/LEIS.md:118`, `app/docs/PROMPTS.md:1482`, `app/ponto/tests/test_v3_col1023_particao_calculador.py:116-124`.

A causa da ausência é demonstrável pelo código. A saída próxima das 18:00 faz o calculador retirar o marco de saída. A comparação das duas pontas deixa de produzir a acusação. `app/ponto/calculador/regras.py:284-289`, `app/ponto/motor_calculo_v2.py:2334-2337,2360-2376`.

O gêmeo primeiro confirma a existência do dia, o trabalhado e os descontos. Somente então exige a ausência da chave CxR. Quando a acusação aparecer, o gêmeo falhará. Quando aparecer integralmente correta, o pino também sinalizará sucesso inesperado. `app/ponto/tests/test_v3_col1023_particao_calculador.py:78-88,116-128`.

| Mutante de x_5 | Guarda que o combate |
|---|---|
| M1 — ignorar fato posterior | Identidade do par e turno fechado, teste:63-69 | [nao verificado]
| M2 — fechado classificado como aberto | Censo da releitura, teste:99-100 | [nao verificado]
| M3 — descartar par fechado | Presença do dia e trabalhado, teste:83-85 | [nao verificado]

As mortes dos três mutantes e o vermelho sem o pino foram informados no pedido. Seus resultados de execução e respectivas linhas de falha estão [nao verificado]. As guardas acima estão no arquivo `app/ponto/tests/test_v3_col1023_particao_calculador.py:63-100`.

## 4. Limites declarados

A intra indenizada e a HE estão expressamente fora do caso. Nenhuma asserção fixa valores para essas rubricas. Os mapas vazios da lavratura também estão declarados como simplificação. `app/ponto/tests/test_v3_col1023_particao_calculador.py:9-10,78-114`.

## 5. Mensagem do commit [nao verificado]

Cada afirmação do anexo x_4 confere com o código e o contrato.

| Afirmação | Prova |
|---|---|
| Turno fechado como no dado real | `turnos.py:1151-1173`, `x_2_dia_real_do_motor.txt:6` |
| Fato posterior pelo provedor do fechamento | `fechamento.py:869-872` |
| 500,8402 minutos e descontos zero | `LEIS.md:113,118`, `PROMPTS.md:3996` |
| Um relido, zero abertos | `test_v3_col1023_particao_calculador.py:99-100` |
| Dia publicado nas duas fronteiras | `test_v3_col1023_particao_calculador.py:83-85,107-114` | [nao verificado]
| CxR pinada com gêmeo | `test_v3_col1023_particao_calculador.py:116-128` |
| Só teste | `x_4_commit.diff`, arquivo de teste novo de 128 linhas | [nao verificado]

A cópia está sem metadados Git. A comparação independente do commit com `07a8a4017` está [nao verificado].

## 6. Triagem pelo PRINCÍPIO 7b

**Bloqueios novos: 0. Achados novos de fila: 0.**

A pendência de CxR já identificada tem dono ESTRUTURA e destino na cura correspondente da v3. As perguntas de intra e HE permanecem registradas para resolução posterior. `app/ponto/tests/test_v3_col1023_particao_calculador.py:10,116-128`.

**Parecer favorável à continuidade do rito de pouso**, condicionado aos portões ainda pendentes. `CLAUDE.md:166-178`, `.claude/skills/cura-e-selos/SKILL.md:50-57`.

Suite inteira, selos de host, opus final e ensaio do dia estão [nao verificado]. [nao verificado]

## 26/12 04:36 · sessao 9a5d7419dd07 · DIA-DA-BATIDA-JUIZ-UNICO · leitura · origem=Code

RESUMO: achado | casos 62 de 62 | proximo: conferir os dados classificados | onde: app/docs/LEIS.md:124

Fonte factual: anexo `x_1_ficha.md`, identificado pelo número de cada caso abaixo. Numeração de linhas do anexo [nao verificado]. Leitura restrita aos documentos de lei.

Critérios aplicados: [nao verificado]

- A jornada pertence ao dia de início. L-085, app/docs/LEIS.md:119.
- O vão de 11 horas ou mais separa jornadas, conforme a redação literal do corte HJ026-DOMINGO-1712-1705, app/docs/CORTES.md:857.
- A divergência superior a três horas nas duas pontas caracteriza cadastro incompatível. A regra também alcança as duas pontas da pausa pelo corte ATA-PAUSA-NO-MOTOR. app/docs/LEIS.md:118, app/docs/CORTES.md:629.

## Tabela

| n | Quantas jornadas começam | Batidas que decidem | Jornada: DIA → batidas dela | Dia certo | Lei | Balde | O que falta |
|---|---:|---|---|---|---|---|---|
| 1064 | 1 | 28/11 07:56, 28/11 16:22 | 28/11: 07:56 12:17 13:16 16:22 | 28/11 | L-084/085, app/docs/LEIS.md:118-119 | CADASTRO | Horário real diurno |
| 1065 | 1 | 30/11 07:59, 30/11 16:19 | 30/11: 07:59 12:46 13:43 16:19 | 30/11 | L-084/085, app/docs/LEIS.md:118-119 | CADASTRO | Horário real diurno |
| 1066 | 1 | 02/12 07:58, 02/12 16:21 | 02/12: 07:58 12:09 13:10 16:21 | 02/12 | L-084/085, app/docs/LEIS.md:118-119 | CADASTRO | Horário real diurno |
| 1067 | 1 | 04/12 08:00, 04/12 16:23 | 04/12: 08:00 12:22 13:23 16:23 | 04/12 | L-084/085, app/docs/LEIS.md:118-119 | CADASTRO | Horário real diurno |
| 1068 | 1 | 05/12 07:57, 05/12 16:22 | 05/12: 07:57 13:41 14:41 16:22 | 05/12 | L-084/085, app/docs/LEIS.md:118-119 | CADASTRO | Horário real diurno |
| 1069 | 1 | 07/12 08:01, 07/12 16:25 | 07/12: 08:01 12:41 13:42 16:25 | 07/12 | L-084/085, app/docs/LEIS.md:118-119 | CADASTRO | Horário real diurno |
| 1070 | 1 | 08/12 07:58, 08/12 16:24 | 08/12: 07:58 12:26 13:22 16:24 | 08/12 | L-084/085, app/docs/LEIS.md:118-119 | CADASTRO | Horário real diurno |
| 1071 | 1 | 11/12 08:03, 11/12 16:23 | 11/12: 08:03 12:12 13:12 16:23 | 11/12 | L-084/085, app/docs/LEIS.md:118-119 | CADASTRO | Horário real diurno |
| 1072 | 1 | 17/12 12:00, 18/12 00:02 | 17/12: 12:00 15:02 16:02 00:02 | 17/12 | L-032/085, app/docs/LEIS.md:82,119 | DECIDIDO | — |
| 1073 | 1 | 21/12 11:58, 22/12 00:02 | 21/12: 11:58 15:15 16:13 00:02 | 21/12 | L-032/085, app/docs/LEIS.md:82,119 | DECIDIDO | — |
| 1074 | 1 | 03/10 10:00, 03/10 22:07, 04/10 09:56 | 03/10: 10:00 12:02 13:03 22:07 | 03/10, folga trabalhada | L-085/097, app/docs/LEIS.md:119,117; app/docs/CORTES.md:854 | DECIDIDO | — |
| 1075 | 1 | 08/09 06:54, 08/09 18:58 | 08/09: 06:54 10:20 11:16 18:58 | 08/09 | L-084/085, app/docs/LEIS.md:118-119 | CADASTRO | Marcos 07h–19h |
| 1076 | 1 | 10/09 07:10, 10/09 19:03 | 10/09: 07:10 10:14 11:13 19:03 | 10/09 | L-084/085, app/docs/LEIS.md:118-119 | DECIDIDO | — |
| 1077 | 1 | 18/09 07:02, 18/09 19:05 | 18/09: 07:02 10:12 11:06 19:05 | 18/09 | L-084/085, app/docs/LEIS.md:118-119 | DECIDIDO | — |
| 1078 | 1 | 28/09 07:00, 28/09 15:00 | 28/09: 07:00 12:46 13:43 15:00 | 28/09 | L-084/085, app/docs/LEIS.md:118-119 | CADASTRO | Marcos 07h–15h |
| 1079 | 1 | 19/12 13:11, 19/12 22:17 | 19/12: 13:11 18:52 19:40 22:17 | 19/12 | L-032/085, app/docs/LEIS.md:82,119 | DECIDIDO | — |
| 1080 | 1 | 23/12 19:19, 23/12 20:07 | 23/12: 13:27 19:19 20:07 22:24 | 23/12 | L-085, app/docs/LEIS.md:119; app/docs/CORTES.md:629 | CADASTRO | Marcos da pausa |
| 1081 | 1 | 05/09 07:30, 05/09 15:44, 05/09 15:51 | 05/09: 07:30 14:44 15:44 15:51 | 05/09 | L-085/115, app/docs/LEIS.md:119,158 | DECIDIDO | — |
| 1082 | 1 | 06/09 07:59, 06/09 19:22 | 06/09: 07:59 15:16 16:17 19:22 | 06/09 | L-085/115, app/docs/LEIS.md:119,158 | DECIDIDO | — |
| 1083 | 1 | 09/09 07:30, 09/09 16:00 | 09/09: 07:30 14:54 15:54 16:00 | 09/09 | L-085/132, app/docs/LEIS.md:119,155 | DECIDIDO | — |
| 1084 | 1 identificável | 30/08 22:00 E, 31/08 16:01 E, 01/09 00:01 S | 30/08: 14:00 16:31 22:00 [aberta]; 31/08: 16:01 20:07 21:07 00:01 | 31/08 para a jornada identificável; fronteira 30/08–31/08 incerta | L-085/087/088, app/docs/LEIS.md:119,121-122; app/docs/CORTES.md:1553 | BATIDA | Saída do dia 30 e confirmação da entrada do dia 31 |
| 1085 | 1 | 01/09 00:01, 01/09 16:19, 02/09 00:19 | 31/08: 16:01 20:07 21:07 00:01; 01/09: 16:19 18:38 19:39 00:19 | 01/09 para a jornada iniciada nesse dia | L-085, app/docs/LEIS.md:119; app/docs/CORTES.md:857 | DECIDIDO | — |
| 1086 | 1 | 06/09 16:19, 07/09 00:09 | 06/09: 16:19 18:44 19:46 00:09 | 06/09, folga trabalhada | L-085/097, app/docs/LEIS.md:119,117 | DECIDIDO | — |
| 1087 | 1 | 18/09 19:00, 19/09 07:02, 19/09 17:00 | 19/09: 07:02 13:34 14:34 17:00 | 19/09 | L-084/085, app/docs/LEIS.md:118-119; app/docs/CORTES.md:857 | DECIDIDO | — |
| 1088 | 1 | 13/11 18:52, 14/11 05:02, 14/11 06:53, 14/11 07:05 | 13/11: 18:52 05:02 06:53 07:05 | 13/11 | L-085, app/docs/LEIS.md:119; app/docs/CORTES.md:629,857 | CADASTRO | Marcos reais da pausa |
| 1089 | 1 | 25/08 17:00, 26/08 03:13, 26/08 07:09 | 25/08: 17:00 03:13 04:13 05:00 05:10 07:09 | 25/08, folga declarada | L-020/022/085, app/docs/LEIS.md:71,73,119 | CADASTRO | Fase real do 12x36 |
| 1090 | 0 | 25/08 17:00, 26/08 07:09, 27/08 18:02 | 25/08: 17:00 03:13 04:13 05:00 05:10 07:09; 26/08: nenhuma jornada nova | 25/08 | L-022/085, app/docs/LEIS.md:73,119 | CADASTRO | Fase real do 12x36 |
| 1091 | 1 | 16/11 19:16, 17/11 06:49 | 16/11: 19:16 03:39 04:35 06:49 | 16/11 | L-032/085, app/docs/LEIS.md:82,119 | DECIDIDO | — |
| 1092 | 1 | 24/11 19:06, 25/11 08:04 | 24/11: 19:06 03:30 04:33 08:04 | 24/11 | L-032/085, app/docs/LEIS.md:82,119 | DECIDIDO | — |
| 1093 | 1 | 14/09 09:58, 14/09 18:31 | 14/09: 09:58 13:08 14:09 18:31 | 14/09 | L-084/085, app/docs/LEIS.md:118-119 | DECIDIDO | — |
| 1094 | 1 | 15/11 10:06, 15/11 20:00 | 15/11: 10:06 13:00 14:00 20:00 | 15/11, folga em feriado trabalhada | L-025/085/097, app/docs/LEIS.md:76,119,117 | DECIDIDO | — |
| 1095 | 1 | 08/09 09:58, 08/09 22:05 | 08/09: 09:58 12:41 13:38 22:05 | 08/09 | L-085/115, app/docs/LEIS.md:119,158 | DECIDIDO | — |
| 1096 | 1 | 12/10 13:03, 12/10 21:23 | 12/10: 13:03 15:01 15:57 21:23 | 12/10 | L-085/088, app/docs/LEIS.md:119,122 | DECIDIDO | — |
| 1097 | 1 | 15/10 08:04, 15/10 16:23 | 15/10: 08:04 12:15 13:10 16:23 | 15/10 | L-084/085, app/docs/LEIS.md:118-119 | CADASTRO | Horário real diurno |
| 1098 | 1 ou 2 | 17/12 23:52, 18/12 06:02, 18/12 09:24, 18/12 23:51 | 17/12 ou 18/12: trecho 06:02–09:24 incerto; 18/12: 23:51 05:16 06:16 09:23 | 17/12 ou 18/12 para o trecho da manhã; 18/12 para o noturno | L-085/087/088, app/docs/LEIS.md:119,121-122; app/docs/CORTES.md:1553,1555 | BATIDA | Papel de 23:52 e 06:02, confirmação das saídas |
| 1099 | 0 | 18/12 23:51, 19/12 09:23, 20/12 23:36 | 18/12: 23:51 05:16 06:16 09:23; 19/12: nenhuma jornada nova | 18/12 | L-085, app/docs/LEIS.md:119; app/docs/CORTES.md:857 | DECIDIDO | — |
| 1100 | 1 | 16/12 19:34, 17/12 00:00, 17/12 01:03, 17/12 06:42 | 16/12: 19:34 00:00 01:03 06:42 | 16/12 | L-085, app/docs/LEIS.md:119; app/docs/CORTES.md:629 | CADASTRO | Marcos reais da pausa |
| 1101 | 1 | 17/12 19:33, 18/12 00:00, 18/12 00:59, 18/12 05:01 | 17/12: 19:33 00:00 00:59 05:01 | 17/12 | L-085, app/docs/LEIS.md:119; app/docs/CORTES.md:629 | CADASTRO | Marcos reais da pausa |
| 1102 | 1 | 18/12 19:32, 19/12 00:07, 19/12 01:29, 19/12 05:10 | 18/12: 19:32 00:07 01:29 05:10 | 18/12 | L-085, app/docs/LEIS.md:119; app/docs/CORTES.md:629 | CADASTRO | Marcos reais da pausa |
| 1103 | 1 | 19/12 19:25, 20/12 05:07 | 19/12: 19:25 01:15 02:14 05:07 | 19/12 | L-032/085, app/docs/LEIS.md:82,119 | DECIDIDO | — |
| 1104 | 1 | 24/12 19:34, 25/12 05:06 | 24/12: 19:34 01:01 02:00 05:06 | 24/12 | L-085/088, app/docs/LEIS.md:119,122 | DECIDIDO | — |
| 1105 | 1 | 03/09 13:01, 03/09 21:24 | 03/09: 13:01 15:56 16:57 21:24 | 03/09 | L-020/085, app/docs/LEIS.md:71,119 | CADASTRO | Célula e marcos declarados |
| 1106 | 0 ou 1 | 13/09 23:01 E, 14/09 12:59 S, 14/09 13:25 E | Pelos pares gravados, 13/09: 17:07 18:04 23:01 12:59 13:25 16:08 17:06 21:23; separação em 14/09 dependente dos marcos ausentes | 13/09 ou 14/09 | L-020/085/087, app/docs/LEIS.md:71,119,121; app/docs/CORTES.md:857 | CADASTRO | Células dos dois dias e papéis das batidas na virada |
| 1107 | 1 | 14/09 21:23, 15/09 13:14, 15/09 21:19 | 15/09: 13:14 16:09 17:08 21:19 | 15/09 | L-020/085, app/docs/LEIS.md:71,119 | CADASTRO | Célula e marcos declarados |
| 1108 | 1 | 05/09 11:01, 05/09 20:01, 06/09 09:00 | 05/09: 11:01 12:06 12:59 20:01 | 05/09, folga trabalhada | L-085/097, app/docs/LEIS.md:119,117 | DECIDIDO | — |
| 1109 | 1 | 01/10 14:09, 01/10 15:11 | 01/10: 07:42 14:09 15:11 17:00 | 01/10 | L-085, app/docs/LEIS.md:119; app/docs/CORTES.md:629 | CADASTRO | Marcos reais da pausa |
| 1110 | 1 | 27/09 06:57, 27/09 15:10 | 27/09: 06:57 12:31 13:31 15:10 | 27/09 | L-084/085, app/docs/LEIS.md:118-119 | CADASTRO | Horário real diurno |
| 1111 | 1 | 25/10 06:50, 25/10 15:03 | 25/10: 06:50 12:02 13:01 15:03 | 25/10 | L-084/085, app/docs/LEIS.md:118-119 | CADASTRO | Horário real diurno |
| 1112 | 0 | 26/10 20:58, 27/10 07:11 (vão 10h13) | 26/10: 13:57 20:58 07:11 12:54 13:54 15:21 | 26/10 | L-033/085, app/docs/LEIS.md:83,119; app/docs/CORTES.md:857 | DECIDIDO | — |
| 1113 | 1 | 06/10 17:36, 06/10 18:47 | 06/10: 12:57 17:36 18:47 21:23 | 06/10 | L-085, app/docs/LEIS.md:119; app/docs/CORTES.md:629 | CADASTRO | Marcos reais da pausa |
| 1114 | 0 | 26/09 21:01, 27/09 07:18 (vão 10h17) | 26/09: 12:42 17:00 18:00 21:01 07:18 12:50 13:51 15:23 | 26/09 | L-085, app/docs/LEIS.md:119; app/docs/CORTES.md:857 | DECIDIDO | — |
| 1115 | 0 | 21/11 21:00, 22/11 07:53 (vão 10h53) | 21/11: 12:46 17:01 18:01 21:00 07:53 13:01 14:00 15:28 | 21/11 | L-085, app/docs/LEIS.md:119; app/docs/CORTES.md:857 | DECIDIDO | — |
| 1116 | 0 | 05/12 21:02, 06/12 07:55 (vão 10h52) | 05/12: 12:53 17:13 21:02 07:55 13:04 14:06 15:20 | 05/12 | L-033/085/087, app/docs/LEIS.md:83,119,121; app/docs/CORTES.md:857 | DECIDIDO | — |
| 1117 | 1 | 01/10 11:59, 01/10 20:36 | 01/10: 11:59 15:29 16:28 20:36 | 01/10 | L-084/085, app/docs/LEIS.md:118-119 | DECIDIDO | — |
| 1118 | 1 | 07/10 12:00, 07/10 20:30 | 07/10: 12:00 15:44 16:48 20:30 | 07/10 | L-084/085, app/docs/LEIS.md:118-119 | DECIDIDO | — |
| 1119 | 1 | 26/11 09:28, 26/11 16:53 | 26/11: 09:28 14:02 15:04 16:53 | 26/11 | L-084/085, app/docs/LEIS.md:118-119 | CADASTRO | Horário real diurno |
| 1120 | 1 | 17/12 13:31, 17/12 22:47 | 17/12: 13:31 16:00 16:59 22:47 | 17/12 | L-084/085, app/docs/LEIS.md:118-119 | DECIDIDO | — |
| 1121 | 0 | 24/10 21:00, 25/10 07:00 (vão 10h) | 24/10: 12:40 17:04 18:01 21:00 07:00 12:00 13:03 14:00 | 24/10 | L-085, app/docs/LEIS.md:119; app/docs/CORTES.md:857 | DECIDIDO | — |
| 1122 | 0 | 07/11 21:00, 08/11 07:00 (vão inferior a 10h) | 07/11: 12:40 17:11 18:11 21:00 07:00 11:38 12:38 14:00 | 07/11 | L-085, app/docs/LEIS.md:119; app/docs/CORTES.md:857 | DECIDIDO | — |
| 1123 | 0 | 21/11 21:01, 22/11 07:00 (vão 9h58) | 21/11: 12:40 17:30 18:30 21:01 07:00 11:17 12:16 14:00 | 21/11 | L-085, app/docs/LEIS.md:119; app/docs/CORTES.md:857 | DECIDIDO | — |
| 1124 | 0 | 10/12 21:00, 11/12 07:00 (vão 10h) | 10/12: 12:40 17:43 18:43 21:00 07:00 13:19 14:19 15:20 | 10/12 | L-085, app/docs/LEIS.md:119; app/docs/CORTES.md:857 | DECIDIDO | — |
| 1125 | 0 | 19/12 21:01, 20/12 07:00 (vão inferior a 10h) | 19/12: 12:40 17:01 18:00 21:01 07:00 11:00 12:00 14:02 | 19/12 | L-085, app/docs/LEIS.md:119; app/docs/CORTES.md:857 | DECIDIDO | — |

## Contagem por balde

| Balde | Casos |
|---|---:|
| DECIDIDO | 34 |
| BATIDA | 2 |
| CADASTRO | 26 |
| LEI NAO RESPONDE | 0 |
| **Total** | **62** |

## Perguntas de lei

Nenhuma lacuna de lei identificada nesta leitura.

A contagem de DECIDIDO inclui nove casos de três pessoas (1112, 1114, 1115, 1116, 1121, 1122, 1123, 1124, 1125), pela aplicação literal do critério de 11 horas inclusive entre blocos fechados em datas com células distintas. app/docs/CORTES.md:857.

A entrega está integralmente acima. Nenhum arquivo foi criado ou alterado.

## 26/12 04:36 · sessao b94167486895 · DIA-DA-BATIDA-JUIZ-UNICO · leitura · origem=Code

RESUMO: achado | casos 63 de 63 | proximo: parte 2 | onde: app/docs/LEIS.md:119

**DIA-DA-BATIDA-JUIZ-UNICO — Parecer pela lei, parte 1 de 2**

As batidas e os cadastros são os apresentados no anexo `x_1_ficha.md`, identificados pelo número de cada caso. A conferência independente dos dados de produção fica [nao verificado].

Referências da tabela:

- **LEIS.md** corresponde a `app/docs/LEIS.md`.
- **CORTES.md** corresponde a `app/docs/CORTES.md`.
- `/` entre blocos indica que a união em uma jornada permanece indeterminada. `+1` indica horário ocorrido na data seguinte.
- O corte PAR-PELO-TURNO-V2 determina jornada separada quando o descanso é de pelo menos 11 horas. A união exige uma ponta a até 180 minutos do marco e duração dentro do limite estipulado. CORTES.md:820.
- Onde ambas as pontas distam mais de três horas, o cadastro não descreve a jornada. L-084, LEIS.md:118.

| n | Quantas jornadas começam no dia em questão | Batidas que decidem | Jornada: DIA → batidas dela | Dia certo | Lei | Balde | O que falta |
|---:|---|---|---|---|---|---|---|
| 1001 | 1 ou 2 | 02/11 10:05 15:20 16:20 22:01 | 02/11: 10:05 15:20 / 16:20 22:01 | 02/11 | L-084/085, LEIS.md:118–119; CORTES.md:820 | CADASTRO | Marcos reais |
| 1002 | 1 | 08/12 18:04 23:54; 09/12 01:05 05:58 | 08/12: 18:04 23:54; 08 ou 09/12: 01:05 05:58 | 08/12; retorno 08 ou 09/12 | L-084/085, LEIS.md:118–119; CORTES.md:820 | CADASTRO | Marcos reais |
| 1003 | 0 ou 1 | 08/12 18:04 23:54; 09/12 01:05 05:58 | 08/12: 18:04 23:54; 08 ou 09/12: 01:05 05:58 | 08 ou 09/12 | L-084/085, LEIS.md:118–119; CORTES.md:820 | CADASTRO | Marcos reais |
| 1004 | 1 ou 2 | 18/12 10:35 10:41 18:56; 19/12 00:00 01:00 06:55 | 18/12: 10:35 10:41 (a confirmar); 18/12: 18:56 00:00+1; 18 ou 19/12: 01:00 06:55 | 18/12; retorno 18 ou 19/12 | L-030/084/085, LEIS.md:78,118–119; CORTES.md:820 | BATIDA | Confirmar se o par de seis minutos foi trabalho; marcos da noite |
| 1005 | 0 ou 1 | 18/12 18:56; 19/12 00:00 01:00 06:55 | 18/12: 18:56 00:00+1; 18 ou 19/12: 01:00 06:55 | 18 ou 19/12 | L-084/085, LEIS.md:118–119; CORTES.md:820 | CADASTRO | Marcos reais |
| 1006 | 1 | 20/12 18:57; 21/12 01:01 02:01 06:51 | 20/12: 18:57 01:01+1; 20 ou 21/12: 02:01 06:51 | 20/12; retorno 20 ou 21/12 | L-084/085, LEIS.md:118–119; CORTES.md:820 | CADASTRO | Marcos reais |
| 1007 | 1 | 22/12 18:55; 23/12 00:00 01:01 06:50 | 22/12: 18:55 00:00+1; 22 ou 23/12: 01:01 06:50 | 22/12; retorno 22 ou 23/12 | L-084/085, LEIS.md:118–119; CORTES.md:820 | CADASTRO | Marcos reais |
| 1008 | 1 | 04/11 12:50 17:00 18:00 21:11 | 04/11: 12:50 17:00 18:00 21:11 | 04/11 | L-032/085, LEIS.md:82,119; CORTES.md:820 | DECIDIDO | |
| 1009 | 1 | 23/08 09:58 14:58 15:53 18:04 | 23/08: 09:58 14:58 15:53 18:04 | 23/08 | L-032/084/085, LEIS.md:82,118–119; CORTES.md:820 | DECIDIDO | |
| 1010 | 1 | 24/08 08:50 16:12 17:12 19:00 | 24/08: 08:50 16:12 17:12 19:00 | 24/08 | L-032/085, LEIS.md:82,119; CORTES.md:820 | DECIDIDO | |
| 1011 | 1 | 06/11 07:44 14:41 15:41 15:50 | 06/11: 07:44 14:41 15:41 15:50 | 06/11 | L-032/085/087/115, LEIS.md:82,119,121,158; CORTES.md:820 | DECIDIDO | |
| 1012 | 1 ou 2 | 05/12 17:00 21:31 22:31; 06/12 00:56 16:48 21:08 22:06; 07/12 00:52 | 05/12: 17:00 21:31 22:31 00:56+1; 06/12: 16:48 21:08 / 22:06 00:52+1 | 06/12 para os blocos da noite; 05/12 para 00:56 | L-084/085, LEIS.md:118–119; CORTES.md:820 | CADASTRO | Marcos reais de 06/12 |
| 1013 | 1 | 17/12 19:24; 18/12 00:07 00:58 04:58 | 17/12: 19:24 00:07+1; 17 ou 18/12: 00:58 04:58 | 17/12; retorno 17 ou 18/12 | L-085/086/097, LEIS.md:117,119–120; CORTES.md:820,854 | LEI NAO RESPONDE | Critério de união em folga sem marcos |
| 1014 | 1 ou 2 | 17/12 19:24; 18/12 00:07 00:58 04:58 19:25; 19/12 00:47 01:27 05:03 | 17/12: 19:24 00:07+1; 17 ou 18/12: 00:58 04:58; 18/12: 19:25 00:47+1 01:27+1 05:03+1 | 18/12 à noite; 17 ou 18/12 para o retorno da madrugada | L-085/086/097, LEIS.md:117,119–120; CORTES.md:820,854 | LEI NAO RESPONDE | Critério de união em folga sem marcos |
| 1015 | 1 | 18/12 19:25; 19/12 00:47 01:27 05:03 19:25; 20/12 01:37 03:01 05:01 | 18/12: 19:25 00:47+1 01:27+1 05:03+1; 19/12: 19:25 01:37+1 03:01+1 05:01+1 | 19/12 à noite; madrugada pertence a 18/12 | L-084/085, LEIS.md:118–119; CORTES.md:820 | DECIDIDO | |
| 1016 | 1 | 19/12 19:25; 20/12 01:37 03:01 05:01 19:20; 21/12 00:57 01:49 04:53 | 19/12: 19:25 01:37+1 03:01+1 05:01+1; 20/12: 19:20 00:57+1 01:49+1 04:53+1 | 20/12 à noite; madrugada pertence a 19/12 | L-084/085, LEIS.md:118–119; CORTES.md:820 | DECIDIDO | |
| 1017 | 0 | 20/12 19:20; 21/12 00:57 01:49 04:53 | 20/12: 19:20 00:57+1 01:49+1 04:53+1; 21/12: nenhuma iniciada | 20/12 | L-030/085, LEIS.md:78,119; CORTES.md:820 | DECIDIDO | |
| 1018 | 1 ou 2 | 09/09 07:01 12:01 13:00 19:00 | 09/09: 07:01 12:01 / 13:00 19:00 | 09/09 | L-085/086/097, LEIS.md:117,119–120; CORTES.md:820,854 | LEI NAO RESPONDE | Critério de união em folga sem marcos |
| 1019 | 1 ou 2 | 06/12 09:15 15:02 15:50 19:59 | 06/12: 09:15 15:02 / 15:50 19:59 | 06/12 | L-085/086/097, LEIS.md:117,119–120; CORTES.md:820,854 | LEI NAO RESPONDE | Critério de união em folga sem marcos |
| 1020 | 1 ou 2 | 08/11 12:55 17:00 18:00; 09/11 01:01 | 08/11: 12:55 17:00 / 18:00 01:01+1 | 08/11 | L-084/085, LEIS.md:118–119; CORTES.md:820 | CADASTRO | Marcos reais |
| 1021 | 1 ou 2 | 22/11 12:55 17:00 18:00; 23/11 01:02 | 22/11: 12:55 17:00 / 18:00 01:02+1 | 22/11 | L-084/085, LEIS.md:118–119; CORTES.md:820 | CADASTRO | Marcos reais |
| 1022 | 1 ou 2 | 06/12 12:55 17:00 18:06; 07/12 01:02 | 06/12: 12:55 17:00 / 18:06 01:02+1 | 06/12 | L-084/085, LEIS.md:118–119; CORTES.md:820 | CADASTRO | Marcos reais |
| 1023 | 1 ou 2 | 20/12 12:55 17:00 18:00; 21/12 01:01 | 20/12: 12:55 17:00 / 18:00 01:01+1 | 20/12 | L-084/085, LEIS.md:118–119; CORTES.md:820 | CADASTRO | Marcos reais |
| 1024 | 1 ou 2 | 18/11 13:20 14:18 18:07 19:07 22:38 | 18/11: [entrada?] 13:20 14:18 18:07 / 19:07 22:38 | 18/11 | L-030/087, LEIS.md:78,121; ENTRADA-ESQUECIDA, LEIS.md:652; CORTES.md:820 | BATIDA | Entrada anterior a 13:20 ou esclarecer saída retroativa; marcos reais |
| 1025 | 1 ou 2 | 19/11 14:11 17:37 18:37 22:32 | 19/11: 14:11 17:37 / 18:37 22:32 | 19/11 | L-084/085, LEIS.md:118–119; CORTES.md:820 | CADASTRO | Marcos reais |
| 1026 | 1 | 17/12 19:35; 18/12 00:00 01:00 05:00 19:34; 19/12 00:00 01:00 05:00 | 17/12: 19:35 00:00+1 01:00+1 05:00+1; 18/12: 19:34 00:00+1 01:00+1 05:00+1 | 18/12 à noite; madrugada pertence a 17/12 | L-032/085, LEIS.md:82,119; CORTES.md:820 | DECIDIDO | |
| 1027 | 1 | 18/12 19:34; 19/12 00:00 01:00 05:00 19:31; 20/12 00:00 01:00 05:00 | 18/12: 19:34 00:00+1 01:00+1 05:00+1; 19/12: 19:31 00:00+1; 19 ou 20/12: 01:00 05:00 | 19/12; retorno 19 ou 20/12 | L-085/086/097, LEIS.md:117,119–120; CORTES.md:820,854 | LEI NAO RESPONDE | Critério de união em folga sem marcos |
| 1028 | 1 ou 2 | 19/12 19:31; 20/12 00:00 01:00 05:00 19:34; 21/12 00:00 01:00 05:00 | 19/12: 19:31 00:00+1; 19 ou 20/12: 01:00 05:00; 20/12: 19:34 00:00+1 01:00+1 05:00+1 | 20/12 à noite; 19 ou 20/12 para o retorno da madrugada | L-085/086/097, LEIS.md:117,119–120; CORTES.md:820,854 | LEI NAO RESPONDE | Critério de união em folga sem marcos |
| 1029 | 1 | 20/12 19:34; 21/12 00:00 01:00 05:00 19:34; 22/12 00:00 01:00 05:00 | 20/12: 19:34 00:00+1 01:00+1 05:00+1; 21/12: 19:34 00:00+1 01:00+1 05:00+1 | 21/12 à noite; madrugada pertence a 20/12 | L-032/085, LEIS.md:82,119; CORTES.md:820 | DECIDIDO | |
| 1030 | 0 | 21/12 19:34; 22/12 00:00 01:00 05:00 | 21/12: 19:34 00:00+1 01:00+1 05:00+1; 22/12: nenhuma iniciada | 21/12 | L-085, LEIS.md:119; CORTES.md:820 | DECIDIDO | |
| 1031 | 2, se unidos os pares da manhã | 28/08 00:00 05:00 06:00 08:00 22:00; 29/08 02:00 03:00 06:00 | 28/08: 00:00 05:00 / 06:00 08:00; 28/08: 22:00 02:00+1 03:00+1 06:00+1 | 28/08 para ambos os conjuntos, pela troca de vínculo e descanso de 14h | L-132/084/085, LEIS.md:155,118–119; CORTES.md:820 | CADASTRO | Marcos da jornada da manhã no V2 para confirmar sua unidade |
| 1032 | 1 | 01/12 06:02 16:53 17:53 18:00 | 01/12: 06:02 16:53 17:53 18:00 | 01/12 | L-032/085/115, LEIS.md:82,119,158; CORTES.md:820 | DECIDIDO | |
| 1033 | 1 ou 2 | 23/08 08:57 13:05 13:58 17:18 | 23/08: 08:57 13:05 / 13:58 17:18 | 23/08 | L-084/085, LEIS.md:118–119; CORTES.md:511,820 | CADASTRO | Marcos reais |
| 1034 | 1 ou 2 | 06/09 08:59 13:01 13:57 17:20 | 06/09: 08:59 13:01 / 13:57 17:20 | 06/09 | L-084/085, LEIS.md:118–119; CORTES.md:511,820 | CADASTRO | Marcos reais |
| 1035 | 1 ou 2 | 20/09 09:08 13:00 13:59 17:21 | 20/09: 09:08 13:00 / 13:59 17:21 | 20/09 | L-084/085, LEIS.md:118–119; CORTES.md:511,820 | CADASTRO | Marcos reais |
| 1036 | 1 ou 2 | 04/10 06:58 12:00 12:57 14:59 19:00 | 04/10: 06:58 12:00 12:57 14:59 ou 19:00; papel da outra batida indeterminado | 04/10 | L-030/085/087/115, LEIS.md:78,119,121,158 | BATIDA | Qual saída fecha a jornada; confirmar batida extra ou entrada faltante |
| 1037 | 1 ou 2 | 18/10 09:01 12:59 13:59 17:17 | 18/10: 09:01 12:59 / 13:59 17:17 | 18/10 | L-084/085, LEIS.md:118–119; CORTES.md:511,820 | CADASTRO | Marcos reais |
| 1038 | 1 ou 2 | 01/11 08:56 13:01 14:01 17:23 | 01/11: 08:56 13:01 / 14:01 17:23 | 01/11 | L-084/085, LEIS.md:118–119; CORTES.md:511,820 | CADASTRO | Marcos reais |
| 1039 | 1 ou 2 | 15/11 08:57 13:02 13:58 17:20 | 15/11: 08:57 13:02 / 13:58 17:20 | 15/11 | L-084/085, LEIS.md:118–119; CORTES.md:511,820 | CADASTRO | Marcos reais |
| 1040 | 1 ou 2 | 29/11 08:59 13:01 13:59 17:22 | 29/11: 08:59 13:01 / 13:59 17:22 | 29/11 | L-084/085, LEIS.md:118–119; CORTES.md:511,820 | CADASTRO | Marcos reais |
| 1041 | 1 ou 2 | 13/12 08:58 13:00 13:58 17:20 | 13/12: 08:58 13:00 / 13:58 17:20 | 13/12 | L-084/085, LEIS.md:118–119; CORTES.md:511,820 | CADASTRO | Marcos reais |
| 1042 | 1 ou 2 | 19/12 21:58; 20/12 08:59 12:59 14:29 17:25 | 20/12: 08:59 12:59 / 14:29 17:25 | 20/12 | L-084/085, LEIS.md:118–119; CORTES.md:511,820 | CADASTRO | Marcos reais |
| 1043 | 1 ou 2 | 16/09 08:00 12:22 13:22 16:21 | 16/09: 08:00 12:22 / 13:22 16:21 | 16/09 | L-084/085, LEIS.md:118–119; CORTES.md:511,820 | CADASTRO | Marcos reais |
| 1044 | 1 ou 2 | 17/09 07:57 12:20 13:20 16:20 | 17/09: 07:57 12:20 / 13:20 16:20 | 17/09 | L-084/085, LEIS.md:118–119; CORTES.md:511,820 | CADASTRO | Marcos reais |
| 1045 | 1 ou 2 | 22/09 07:59 12:16 13:16 16:20 | 22/09: 07:59 12:16 / 13:16 16:20 | 22/09 | L-084/085, LEIS.md:118–119; CORTES.md:511,820 | CADASTRO | Marcos reais |
| 1046 | 1 ou 2 | 23/09 08:00 12:31 13:27 16:25 | 23/09: 08:00 12:31 / 13:27 16:25 | 23/09 | L-084/085, LEIS.md:118–119; CORTES.md:511,820 | CADASTRO | Marcos reais |
| 1047 | 1 ou 2 | 25/09 07:57 12:28 13:28 16:22 | 25/09: 07:57 12:28 / 13:28 16:22 | 25/09 | L-084/085, LEIS.md:118–119; CORTES.md:511,820 | CADASTRO | Marcos reais |
| 1048 | 1 ou 2 | 28/09 07:57 12:13 13:14 16:23 | 28/09: 07:57 12:13 / 13:14 16:23 | 28/09 | L-084/085, LEIS.md:118–119; CORTES.md:511,820 | CADASTRO | Marcos reais |
| 1049 | 1 ou 2 | 29/09 07:59 12:37 13:37 16:25 | 29/09: 07:59 12:37 / 13:37 16:25 | 29/09 | L-084/085, LEIS.md:118–119; CORTES.md:511,820 | CADASTRO | Marcos reais |
| 1050 | 1 ou 2 | 04/10 08:59 13:06 14:08 16:26 | 04/10: 08:59 13:06 / 14:08 16:26 | 04/10 | L-084/085, LEIS.md:118–119; CORTES.md:511,820 | CADASTRO | Marcos reais |
| 1051 | 1 ou 2 | 05/10 07:59 12:17 13:17 16:21 | 05/10: 07:59 12:17 / 13:17 16:21 | 05/10 | L-084/085, LEIS.md:118–119; CORTES.md:511,820 | CADASTRO | Marcos reais |
| 1052 | 1 ou 2 | 06/10 08:02 12:13 13:13 16:21 | 06/10: 08:02 12:13 / 13:13 16:21 | 06/10 | L-084/085, LEIS.md:118–119; CORTES.md:511,820 | CADASTRO | Marcos reais |
| 1053 | 1 ou 2 | 08/10 07:58 12:10 13:11 16:21 | 08/10: 07:58 12:10 / 13:11 16:21 | 08/10 | L-084/085, LEIS.md:118–119; CORTES.md:511,820 | CADASTRO | Marcos reais |
| 1054 | 1 ou 2 | 14/10 08:01 12:23 13:25 16:23 | 14/10: 08:01 12:23 / 13:25 16:23 | 14/10 | L-084/085, LEIS.md:118–119; CORTES.md:511,820 | CADASTRO | Marcos reais |
| 1055 | 1 ou 2 | 17/10 07:59 12:40 13:40 16:24 | 17/10: 07:59 12:40 / 13:40 16:24 | 17/10 | L-084/085, LEIS.md:118–119; CORTES.md:511,820 | CADASTRO | Marcos reais |
| 1056 | 1 ou 2 | 22/10 08:05 13:21 14:20 16:22 | 22/10: 08:05 13:21 / 14:20 16:22 | 22/10 | L-084/085, LEIS.md:118–119; CORTES.md:511,820 | CADASTRO | Marcos reais |
| 1057 | 1 ou 2 | 24/10 07:56 12:24 13:22 16:20 | 24/10: 07:56 12:24 / 13:22 16:20 | 24/10 | L-084/085, LEIS.md:118–119; CORTES.md:511,820 | CADASTRO | Marcos reais |
| 1058 | 1 ou 2 | 28/10 07:59 12:26 13:26 16:20 | 28/10: 07:59 12:26 / 13:26 16:20 | 28/10 | L-084/085, LEIS.md:118–119; CORTES.md:511,820 | CADASTRO | Marcos reais |
| 1059 | 1 ou 2 | 30/10 07:57 12:26 13:25 16:25 | 30/10: 07:57 12:26 / 13:25 16:25 | 30/10 | L-084/085, LEIS.md:118–119; CORTES.md:511,820 | CADASTRO | Marcos reais |
| 1060 | 1 ou 2 | 31/10 05:55 12:38 13:35 14:27 | 31/10: 05:55 12:38 / 13:35 14:27 | 31/10 | L-084/085, LEIS.md:118–119; CORTES.md:511,820 | CADASTRO | Marcos reais |
| 1061 | 1 ou 2 | 09/11 07:58 12:16 13:17 16:23 | 09/11: 07:58 12:16 / 13:17 16:23 | 09/11 | L-084/085, LEIS.md:118–119; CORTES.md:511,820 | CADASTRO | Marcos reais |
| 1062 | 1 ou 2 | 18/11 07:58 12:55 13:54 16:23 | 18/11: 07:58 12:55 / 13:54 16:23 | 18/11 | L-084/085, LEIS.md:118–119; CORTES.md:511,820 | CADASTRO | Marcos reais |
| 1063 | 1 ou 2 | 27/11 08:05 12:10 13:13 16:27 | 27/11: 08:05 12:10 / 13:13 16:27 | 27/11 | L-084/085, LEIS.md:118–119; CORTES.md:511,820 | CADASTRO | Marcos reais |

### Contagem por balde

Contagem derivada da tabela e dos identificadores anonimizados de `x_1_ficha.md`.

| Balde | Casos | Pessoas distintas |
|---|---:|---:|
| DECIDIDO | 11 | 7 |
| BATIDA | 3 | 3 |
| CADASTRO | 43 | 9 |
| LEI NAO RESPONDE | 6 | 4 |
| **Total** | **63** | **18** |

Uma pessoa pode aparecer em mais de um balde.

### Perguntas de lei

1. **Folga trabalhada sem marcos:** qual critério determina se dois pares com vão inferior a 11 horas compõem uma única jornada? Casos 1013, 1014, 1018, 1019, 1027 e 1028 — **4 pessoas**. LEIS.md:119–120; CORTES.md:820.
2. **Cadastro divergente:** enquanto ambas as pontas estiverem afastadas dos marcos, qual critério permite decidir a união dos blocos? Casos 1001–1003, 1005–1007, 1012, 1020–1023, 1025, 1031, 1033–1035 e 1037–1063 — **9 pessoas**. LEIS.md:118; CORTES.md:820.
3. **Par curto antes do plantão:** se confirmado como trabalho, como contar o par separado por descanso inferior a 11 horas quando a jornada conjunta excede o limite? Caso 1004 — **1 pessoa**. CORTES.md:820.

**Cobertura:** 63 de 63 casos respondidos. Nenhum arquivo criado, editado ou apagado. O parecer está entregue no chat em formato de `r.md`.

## 26/12 04:36 · sessao 1b4a32267157 · HAIKU-OPERADOR-PERGUNTA · construtor · origem=Code

RESUMO: verde | proximo: Code conferir RED, mutante e suite | onde: app/templates/core/_copiloto.html:181

**Antes**
```javascript
link.prepend(document.getElementById('hx-ia-icone-pdf').content.cloneNode(true));
```

**Depois**
```javascript
link.prepend(document.getElementById('hx-ia-icone-pdf').content.firstElementChild.cloneNode(true));
```

A clonagem agora insere somente o SVG, excluindo a quebra de linha presente após `</svg>`. O `textContent` fica exatamente `PDF` (app/templates/core/_icone_pdf.html:4 e app/templates/core/_copiloto.html:176-181).

**E2-3:** nenhuma outra clonagem de conteúdo de template com include na casca (app/templates/core/_copiloto.html:35,57,181).

**Mutante:** retirar `.firstElementChild` da linha 181 restaura `'\nPDF'`, contrariando a igualdade exigida em app/core/tests/test_smoke_clique_ia_perguntar.py:250-251.

Diff restrito a uma linha. GREEN e execução do mutante [nao verificado].

## 26/12 04:35 · sessao 915c73999b6e · HAIKU-OPERADOR-PERGUNTA · leitura · origem=Code

RESUMO: achado | proximo: executar os mutantes individualmente | onde: app/core/ia_catalogo.py:556

```json
[
{"n":"a01_leitor_nulo","arquivo":"app/core/ia_catalogo.py","de":"        'leitor': _ler_ausencias,","para":"        'leitor': None,","testes":["core.tests.test_ia_catalogo"],"por_que_muda":"O assunto ausência fica sem leitor executável (app/core/ia_catalogo.py:585)."},
{"n":"a02_sem_filtros","arquivo":"app/core/ia_catalogo.py","de":"        'filtros': {**dict.fromkeys(RECORTES_PESSOA), 'tipo': _tipos_de_ausencia,\n                    'situacao': SITUACOES_AUSENCIA},","para":"        'filtros': {},","testes":["core.tests.test_ia_catalogo"],"por_que_muda":"O assunto ausência perde todos os filtros declarados (app/core/ia_catalogo.py:589)."},
{"n":"a03_sem_colunas","arquivo":"app/core/ia_catalogo.py","de":"        'colunas': {'pessoa': 'Pessoa', 'tipo': 'Tipo', 'data': 'Data', 'data_fim': 'Data final',\n                    'dias': 'Dias', 'dias_no_periodo': 'Dias no período', 'situacao': 'Situação', 'documento': 'Documento'},","para":"        'colunas': (),","testes":["core.tests.test_ia_catalogo"],"por_que_muda":"O assunto ausência perde as colunas declaradas (app/core/ia_catalogo.py:591)."},
{"n":"a04_acao_fantasma","arquivo":"app/core/ia_acoes.py","de":"    'ausencia': 'ver_ausencias',","para":"    'fantasma': 'ver_ausencias',","testes":["core.tests.test_ia_catalogo"],"por_que_muda":"O assunto ausência perde a ação correspondente (app/core/ia_acoes.py:54)."},
{"n":"a05_acao_qualquer","arquivo":"app/core/ia_catalogo.py","de":"    faltam = [ACOES_CATALOGO[a] for a in assuntos if not tem_acao(user, ACOES_CATALOGO[a])]","para":"    faltam = [] if tem_acao(user, *(ACOES_CATALOGO[a] for a in assuntos)) else list(ACOES_CATALOGO.values())","testes":["core.tests.test_ia_catalogo","core.tests.test_ia_catalogo_chat"],"por_que_muda":"Uma única ação autorizada permite consultar assuntos combinados (app/core/ia_catalogo.py:822)."},
{"n":"a06_sem_acao","arquivo":"app/core/ia_catalogo.py","de":"    faltam = [ACOES_CATALOGO[a] for a in assuntos if not tem_acao(user, ACOES_CATALOGO[a])]","para":"    faltam = []","testes":["core.tests.test_ia_catalogo","core.tests.test_ia_catalogo_chat","core.tests.test_ia_catalogo_arquivo"],"por_que_muda":"A consulta ignora as ações exigidas por assunto (app/core/ia_catalogo.py:822)."},
{"n":"a07_todos_visiveis","arquivo":"app/core/ia_catalogo.py","de":"    visiveis = get_colaboradores_visiveis(user)","para":"    visiveis = get_colaboradores_visiveis(user).model.objects.all()","testes":["core.tests.test_ia_catalogo","core.tests.test_ia_catalogo_chat","core.tests.test_ia_catalogo_arquivo"],"por_que_muda":"A consulta inclui colaboradores fora do universo autorizado (app/core/ia_catalogo.py:840)."},
{"n":"a08_parecidos_globais","arquivo":"app/core/ia_catalogo.py","de":"            semelhantes = parecidos(termos[ausentes[0]], visiveis=visiveis)","para":"            semelhantes = parecidos(termos[ausentes[0]])","testes":["core.tests.test_ia_catalogo","core.tests.test_ia_catalogo_chat"],"por_que_muda":"A busca de nomes semelhantes perde a restrição de visibilidade (app/core/ia_catalogo.py:879)."},
{"n":"a09_sem_recorte","arquivo":"app/core/ia_catalogo.py","de":"        if chave in recorte:","para":"        if False:","testes":["core.tests.test_ia_catalogo"],"por_que_muda":"Empresa, praça e posto deixam de limitar a consulta (app/core/ia_catalogo.py:843)."},
{"n":"a10_escolhas_perdidas","arquivo":"app/core/ia_catalogo.py","de":"                'pendencia': {'pedido': guardado, 'escolhas': {k: p.pk for k, p in resolvidas.items()}}}","para":"                'pendencia': {'pedido': guardado, 'escolhas': {}}}","testes":["core.tests.test_ia_catalogo","core.tests.test_ia_catalogo_chat"],"por_que_muda":"O desempate perde as pessoas já resolvidas no pedido pendente (app/core/ia_catalogo.py:890)."},
{"n":"a11_fim_recente","arquivo":"app/core/ia_catalogo.py","de":"            if mes or (sentido == 'recente' and inicio <= hoje) or (sentido == 'proximo' and inicio >= hoje):","para":"            if mes or (sentido == 'recente' and fim <= hoje) or (sentido == 'proximo' and inicio >= hoje):","testes":["core.tests.test_ia_catalogo"],"por_que_muda":"Um período relativo em curso passa a ser deslocado para trás (app/core/ia_catalogo.py:98)."},
{"n":"a12_medicos_fixos","arquivo":"app/core/ia_catalogo.py","de":"    tipos_medicos = set(CAT.TIPOS_MEDICOS)","para":"    tipos_medicos = {'atestado', 'atestado_inss', 'declaracao'}","testes":["core.tests.test_ia_catalogo","core.tests.test_ia_catalogo_arquivo"],"por_que_muda":"Novos tipos médicos cadastrados ficam fora da consulta agregada (app/core/ia_catalogo.py:184)."},
{"n":"a13_raiz_pk","arquivo":"app/core/ia_catalogo.py","de":"    raiz_id = Coalesce('documento_referencia_id', 'pk', output_field=BigIntegerField())","para":"    raiz_id = Coalesce('pk', 'documento_referencia_id', output_field=BigIntegerField())","testes":["core.tests.test_ia_catalogo","core.tests.test_ia_catalogo_arquivo"],"por_que_muda":"Cada registro ganha a própria raiz, desfazendo o agrupamento de registros filhos (app/core/ia_catalogo.py:194)."},
{"n":"a14_historico_bruto","arquivo":"app/core/ia_catalogo.py","de":"    historico = (ausencias_do_dp(date.min, date.max).filter(colaborador_id__in=ids)","para":"    historico = (Ausencia.objects.all().filter(colaborador_id__in=ids)","testes":["core.tests.test_ia_catalogo","core.tests.test_ia_catalogo_arquivo"],"por_que_muda":"O histórico das raízes inclui registros que o DP exclui (app/core/ia_catalogo.py:196)."},
{"n":"a15_projecao_total","arquivo":"app/core/ia_catalogo.py","de":"    return {c: valores[c]() for c in colunas}","para":"    return {c: valores[c]() for c in valores}","testes":["core.tests.test_ia_catalogo","core.tests.test_ia_catalogo_arquivo","core.tests.test_ia_catalogo_chat"],"por_que_muda":"A projeção avalia e devolve todas as chaves disponíveis nos leitores (app/core/ia_catalogo.py:141)."},
{"n":"a16_auditoria_frouxa","arquivo":"app/core/ia_catalogo.py","de":"                  ator=user, estrito=True)","para":"                  ator=None, estrito=False)","testes":["core.tests.test_ia_catalogo","core.tests.test_ia_catalogo_chat","core.tests.test_ia_catalogo_arquivo"],"por_que_muda":"A auditoria perde o ator e a exigência estrita (app/core/ia_catalogo.py:796)."},
{"n":"a17_colunas_opcionais","trocas":[{"arquivo":"app/core/ia_catalogo.py","de":"        if not _lista_de_textos(colunas) or not colunas or len(colunas) != len(set(colunas)):","para":"        if not _lista_de_textos(colunas) or len(colunas) != len(set(colunas)):"},{"arquivo":"app/core/ia_catalogo.py","de":"        if set(colunas) - set.union(*disponiveis) or any(not set(colunas).intersection(c) for c in disponiveis):","para":"        if set(colunas) - set.union(*disponiveis):"},{"arquivo":"app/core/ia_catalogo.py","de":"        selecionadas = [c for c in (colunas if colunas is not None else item['colunas']) if c in item['colunas']","para":"        selecionadas = [c for c in (colunas or item['colunas']) if c in item['colunas']"}],"testes":["core.tests.test_ia_catalogo","core.tests.test_ia_catalogo_arquivo"],"por_que_muda":"A consulta aceita lista vazia ou assunto sem coluna solicitada (app/core/ia_catalogo.py:778,782,899)."},
{"n":"a18_busca_ampla","arquivo":"app/core/ia_catalogo.py","de":"        marcadores[marca] = Exists(qs_colaborador(termo.strip(), visiveis=visiveis).filter(pk=OuterRef('pk')))","para":"        marcadores[marca] = Exists(qs_colaborador(termo.strip()).filter(pk=OuterRef('pk')))","testes":["core.tests.test_ia_catalogo"],"por_que_muda":"A busca passa a aceitar matrícula e referência além de nome ou CPF (app/core/ia_catalogo.py:806; app/core/busca.py:133)."},
{"n":"a19_zero_mudo","arquivo":"app/core/ia_catalogo.py","de":"    return {'frase': frase, 'totais': totais, 'linhas': linhas, 'colunas': colunas,","para":"    return {'frase': frase if n else '', 'totais': totais, 'linhas': linhas, 'colunas': colunas,","testes":["core.tests.test_ia_catalogo"],"por_que_muda":"O resultado de zero lançamentos omite a frase explicativa (app/core/ia_catalogo.py:274)."},
{"n":"a20_historico_por_pessoa","arquivo":"app/core/ia_catalogo.py","de":"    for a in historico:","para":"    for a in (a for p in pessoas for a in historico.filter(colaborador_id=p.pk)):","testes":["core.tests.test_ia_catalogo"],"por_que_muda":"O histórico passa a ser consultado individualmente por pessoa (app/core/ia_catalogo.py:202)."},
{"n":"b01_ferias_tipo","arquivo":"app/core/ia_catalogo.py","de":"            **{codigo: rotulo for codigo, rotulo in CAT.choices_vigentes() if codigo != 'ferias'}}","para":"            **{codigo: rotulo for codigo, rotulo in CAT.choices_vigentes()}}","testes":["core.tests.test_ia_catalogo"],"por_que_muda":"Férias passa a ser aceito como tipo de ausência (app/core/ia_catalogo.py:580)."},
{"n":"b02_nomes_no_recorte","arquivo":"app/core/ia_catalogo.py","de":"def _quem(pessoas, recorte, citadas, *, quantidade=None):\n    if citadas:\n        return ', '.join(p.nome for p in pessoas)","para":"def _quem(pessoas, recorte, citadas, *, quantidade=None):\n    if True:\n        return ', '.join(p.nome for p in pessoas)","testes":["core.tests.test_ia_catalogo"],"por_que_muda":"Recortes coletivos passam a enumerar nomes na frase (app/core/ia_catalogo.py:148)."},
{"n":"b03_ferias_sem_janela","arquivo":"app/core/ia_catalogo.py","de":"    agendamentos = ferias_na_janela(de, ate, por_pessoa)","para":"    agendamentos = AgendamentoFerias.objects.filter(periodo_aquisitivo__colaborador_id__in=por_pessoa)","testes":["core.tests.test_ia_catalogo"],"por_que_muda":"Agendamentos fora da janela ou cancelados passam a ser lidos (app/core/ia_catalogo.py:281)."},
{"n":"b04_sem_situacao_ferias","arquivo":"app/core/ia_catalogo.py","de":"    if 'situacao_ferias' in recorte:\n        agendamentos = agendamentos.filter(status=recorte['situacao_ferias'])\n","para":"","testes":["core.tests.test_ia_catalogo"],"por_que_muda":"O filtro de situação de férias deixa de selecionar os agendamentos (app/core/ia_catalogo.py:285)."},
{"n":"b05_saldo_zero","arquivo":"app/core/ia_catalogo.py","de":"                           'saldo_negativo': s['saldo_negativo'],","para":"                           'saldo_negativo': 0,","testes":["core.tests.test_ia_catalogo"],"por_que_muda":"A consulta apresenta saldo negativo sempre zerado (app/core/ia_catalogo.py:311)."},
{"n":"b06_periodo_mais_novo","arquivo":"app/core/ia_catalogo.py","de":"            antigo, _, _, _ = defaults_ferias(p, periodos=s['periodos'])","para":"            antigo = next((pa for pa in reversed(s['periodos']) if pa.dias_saldo > 0), None)","testes":["core.tests.test_ia_catalogo"],"por_que_muda":"O saldo de férias passa a priorizar o período positivo mais novo (app/core/ia_catalogo.py:309; app/ferias/situacao.py:151)."},
{"n":"b07_saldo_coletivo","arquivo":"app/core/ia_catalogo.py","de":"    if citadas or 'posto' in recorte:","para":"    if True:","testes":["core.tests.test_ia_catalogo"],"por_que_muda":"O saldo individual é calculado para qualquer recorte coletivo (app/core/ia_catalogo.py:306)."},
{"n":"b08_escala_hoje","arquivo":"app/core/ia_catalogo.py","de":"        vinculos = vinculos_dos_dias((cid, date.fromordinal(d)) for cid, dias in dias_bloco.items() for d in dias)","para":"        vigentes = vinculos_do_dia_carregado(dias_bloco, hoje)\n        vinculos = {(cid, date.fromordinal(d)): vigentes[cid] for cid, dias in dias_bloco.items() for d in dias}","testes":["core.tests.test_ia_catalogo","core.tests.test_ia_catalogo_arquivo"],"por_que_muda":"Todos os dias do histórico recebem o vínculo vigente hoje (app/core/ia_catalogo.py:352)."},
{"n":"b09_sem_uniao_trechos","arquivo":"app/core/ia_catalogo.py","de":"                if anteriores and anteriores[-1][0] == ec:","para":"                if False:","testes":["core.tests.test_ia_catalogo"],"por_que_muda":"Trechos contínuos são separados na fronteira entre lotes (app/core/ia_catalogo.py:361)."},
{"n":"b10_uniao_por_modelo","arquivo":"app/core/ia_catalogo.py","de":"                if anteriores and anteriores[-1][0] == ec:","para":"                if anteriores and getattr(anteriores[-1][0], 'tipo_escala_id', None) == getattr(ec, 'tipo_escala_id', None):","testes":["core.tests.test_ia_catalogo"],"por_que_muda":"Vínculos diferentes com o mesmo modelo passam a formar um único trecho (app/core/ia_catalogo.py:361)."},
{"n":"b11_escala_gerador","arquivo":"app/core/ia_catalogo.py","de":"    if 'escala' in colunas:\n        vinculos = vinculos_do_dia_carregado([p.pk for p in selecionadas], hoje)\n        acessores['escala'] = lambda p: _nome_escala(vinculos[p.pk])\n","para":"","testes":["core.tests.test_ia_catalogo"],"por_que_muda":"A escala cadastral volta ao acessor padrão do Gerador (app/core/ia_catalogo.py:401)."},
{"n":"b12_sem_situacao_cadastro","arquivo":"app/core/ia_catalogo.py","de":"    selecionadas = [p for p in pessoas if 'situacao_cadastro' not in recorte or p.situacao == recorte['situacao_cadastro']]","para":"    selecionadas = pessoas","testes":["core.tests.test_ia_catalogo"],"por_que_muda":"A situação de cadastro deixa de filtrar as pessoas (app/core/ia_catalogo.py:398)."},
{"n":"b13_colunas_privadas","arquivo":"app/core/ia_catalogo.py","de":"        'colunas': {'matricula': 'Matrícula', 'nome': 'Nome', 'empresa': 'Empresa', 'posto': 'Posto',\n                    'escala': 'Escala', 'sistema': 'Plataforma', 'situacao': 'Situação', 'admissao': 'Admissão'},","para":"        'colunas': {'matricula': 'Matrícula', 'nome': 'Nome', 'empresa': 'Empresa', 'posto': 'Posto',\n                    'escala': 'Escala', 'sistema': 'Plataforma', 'situacao': 'Situação', 'admissao': 'Admissão', 'cpf': 'CPF', 'telefone': 'Telefone'},","testes":["core.tests.test_ia_catalogo","core.tests.test_ia_catalogo_arquivo"],"por_que_muda":"CPF e telefone passam a ser colunas autorizadas (app/core/ia_catalogo.py:619)."},
{"n":"b14_nome_direto","arquivo":"app/core/ia_catalogo.py","de":"    acessores = {k: a for k, _, a in _COLS_COLAB if k in colunas}","para":"    acessores = {k: a for k, _, a in _COLS_COLAB if k in colunas}\n    if 'nome' in colunas:\n        acessores['nome'] = lambda p: p.nome","testes":["core.tests.test_ia_catalogo"],"por_que_muda":"A leitura de nome ignora o acessor fornecido pelo Gerador, inclusive quando substituído (app/core/ia_catalogo.py:399; app/core/tests/test_ia_catalogo.py:538)."},
{"n":"b15_sem_acao","arquivo":"app/core/ia_catalogo.py","de":"    faltam = [ACOES_CATALOGO[a] for a in assuntos if not tem_acao(user, ACOES_CATALOGO[a])]","para":"    faltam = []","testes":["core.tests.test_ia_catalogo","core.tests.test_ia_catalogo_chat","core.tests.test_ia_catalogo_arquivo"],"por_que_muda":"A consulta composta ignora a checagem das ações (app/core/ia_catalogo.py:822)."},
{"n":"b16_filtro_outro_assunto","arquivo":"app/core/ia_catalogo.py","de":"            regra = CATALOGO[assunto]['filtros'].get(k)","para":"            regra = CATALOGO[assunto]['filtros'].get(k, ())","testes":["core.tests.test_ia_catalogo"],"por_que_muda":"Filtros válidos para apenas um assunto passam a impedir pedidos combinados (app/core/ia_catalogo.py:761)."},
{"n":"b17_todos_colaboradores","arquivo":"app/core/ia_catalogo.py","de":"    visiveis = get_colaboradores_visiveis(user)","para":"    visiveis = Colaborador.objects.all()","testes":["core.tests.test_ia_catalogo","core.tests.test_ia_catalogo_chat","core.tests.test_ia_catalogo_arquivo"],"por_que_muda":"A consulta inclui colaboradores fora do universo visível (app/core/ia_catalogo.py:840)."},
{"n":"b18_sem_select_related","trocas":[{"arquivo":"app/core/ia_catalogo.py","de":"    for p in visiveis.select_related('empresa', 'posto__praca').annotate(**marcadores).filter(algum).order_by('nome', 'pk'):","para":"    for p in visiveis.annotate(**marcadores).filter(algum).order_by('nome', 'pk'):"},{"arquivo":"app/core/ia_catalogo.py","de":"        pessoas = list(visiveis.select_related('empresa', 'posto__praca').order_by('nome', 'pk'))","para":"        pessoas = list(visiveis.order_by('nome', 'pk'))"}],"testes":["core.tests.test_ia_catalogo"],"por_que_muda":"A busca deixa de carregar empresa, posto e praça em conjunto (app/core/ia_catalogo.py:809,894)."},
{"n":"b19_todas_chaves","arquivo":"app/core/ia_catalogo.py","de":"    return {c: valores[c]() for c in colunas}","para":"    return {c: valores[c]() for c in valores}","testes":["core.tests.test_ia_catalogo","core.tests.test_ia_catalogo_chat","core.tests.test_ia_catalogo_arquivo"],"por_que_muda":"O leitor avalia e devolve colunas que não foram pedidas (app/core/ia_catalogo.py:141)."},
{"n":"b20_nova_coluna","arquivo":"app/relatorios/views.py","de":"_COLS_COLAB = [","para":"_COLS_COLAB = [\n    ('nova_coluna', 'Nova coluna', lambda c: c.nome),","testes":["core.tests.test_ia_catalogo"],"por_que_muda":"O Gerador passa a ter uma coluna sem decisão correspondente no catálogo (app/relatorios/views.py:1394)."},
{"n":"c01_sem_gate_conselho","arquivo":"app/core/ia_catalogo.py","de":"    if faltam or (uma_pessoa and len(termos) != 1):\n","para":"    if False:\n","testes":["core.tests.test_ia_catalogo","core.tests.test_ia_catalogo_chat","core.tests.test_ia_catalogo_arquivo"],"por_que_muda":"Permite executar assuntos sem autorização ou com quantidade inválida de pessoas (app/core/ia_catalogo.py:824)."},
{"n":"c02_propostas_da_frota","arquivo":"app/core/ia_catalogo.py","de":"    leitura = propostas(hoje=hoje, colaborador_id=pessoa.pk)\n","para":"    leitura = propostas(hoje=hoje)\n","testes":["core.tests.test_ia_catalogo"],"por_que_muda":"Calcula as propostas de toda a frota antes de filtrar a pessoa (app/core/ia_catalogo.py:425)."},
{"n":"c03_percentual_trocado","arquivo":"app/core/ia_catalogo.py","de":"            frase += (f'Escala atual do vínculo analisado: {atual}, {p[\"casa_hoje\"]}% dos dias batidos coincidem. '\n","para":"            frase += (f'Escala atual do vínculo analisado: {atual}, {p[\"casaria\"]}% dos dias batidos coincidem. '\n","testes":["core.tests.test_ia_catalogo"],"por_que_muda":"Exibe o percentual simulado como se fosse o atual (app/core/ia_catalogo.py:457)."},
{"n":"c04_acao_sem_gate","arquivo":"app/core/ia_catalogo.py","de":"            if tem_acao(user, INTENCOES['aplicar_proposta_escala']['gate']):\n","para":"            if True:\n","testes":["core.tests.test_ia_catalogo"],"por_que_muda":"Oferece a correção da escala sem exigir a permissão de escrita (app/core/ia_catalogo.py:469)."},
{"n":"c05_acao_grade","arquivo":"app/core/ia_catalogo.py","de":"        if p['tipo'] == 'grade_por_dia':\n","para":"        if p['tipo'] == 'grade_por_dia':\n            resultado['acao'] = 'aplicar_proposta_escala'\n","testes":["core.tests.test_ia_catalogo"],"por_que_muda":"Oferece aplicação automática para proposta cuja grade exige conferência (app/core/ia_catalogo.py:446)."},
{"n":"c06_ultima_proposta","arquivo":"app/core/ia_catalogo.py","de":"        p = abertas[0]\n","para":"        p = abertas[-1]\n","testes":["core.tests.test_ia_catalogo"],"por_que_muda":"Escolhe a última proposta aberta (app/core/ia_catalogo.py:429)."},
{"n":"c07_escala_melhor","arquivo":"app/core/ia_catalogo.py","de":"        frase += ' Nenhuma sugestão está aberta para esta pessoa.'\n","para":"        frase += ' A escala atual é a melhor para esta pessoa.'\n","testes":["core.tests.test_ia_catalogo","core.tests.test_ia_catalogo_chat"],"por_que_muda":"Converte a ausência de proposta aberta em afirmação de que a escala atual é a melhor (app/core/ia_catalogo.py:490)."},
{"n":"c08_sem_achados","arquivo":"app/core/ia_catalogo.py","de":"        if d['troca_de_ritmo']:\n            frase += f' Houve troca de ritmo desde {_texto_valor(d[\"troca_de_ritmo\"][\"data\"])}.'\n        if template and template['sem_folga_cadastrada']:\n            frase += ' Escala sem folga cadastrada.'\n        if d['pausa_nao_cadastrada']:\n            frase += ' Escala sem pausa cadastrada.'\n","para":"","t

[truncado em 20000 de 52734 caracteres]

## 26/12 04:33 · sessao 7d0d7b4d19ba · - · - · origem=Ronald (tmux)

Casos 1001–1025 analisados e enviados ao agente principal, com referência às leis e aos cortes aplicáveis.

| Balde | Casos |
|---|---:|
| DECIDIDO | 7 |
| BATIDA | 2 |
| CADASTRO | 12 |
| LEI NAO RESPONDE | 4 |
| Total | 25 |

A lacuna de lei identificada é a união de dois blocos em folga trabalhada sem marcos declarados, nos casos 1013, 1014, 1018 e 1019, envolvendo três pessoas (app/docs/CORTES.md:820; app/docs/LEIS.md:119–120; anexo x_1).

## 26/12 04:33 · sessao 8a1339d2c95e · - · - · origem=Ronald (tmux)

Casos 1026–1042 analisados e enviados ao agente principal.

- DECIDIDO: 4
- BATIDA: 1
- CADASTRO: 10
- LEI NAO RESPONDE: 2

A pergunta de lei envolve a união de dois pares em folga sem marcos, nos casos 1027 e 1028, referentes à mesma pessoa (app/docs/CORTES.md:820, app/docs/LEIS.md:119–120).

## 26/12 04:33 · sessao fffb807c6032 · - · - · origem=Ronald (tmux)

**1043–1063:** todos CADASTRO. São 21 casos da mesma pessoa, col592. As duas pontas do trabalho observado estão a mais de 180 minutos dos marcos declarados, 14:40 e 23:00. A L-084 identifica o cadastro divergente. O dia civil é identificável pelo início previsto mais próximo, mas a quantidade de jornadas depende dos marcos efetivos. O corte exige uma ponta ancorada para reconhecer a unidade dos dois blocos. [app/docs/LEIS.md:118; app/docs/CORTES.md:511; app/docs/CORTES.md:820]

Na tabela, `/` entre blocos indica que a junção em uma jornada ou separação em duas ficou indeterminada.

| n | quantas jornadas começam | batidas que decidem | jornada | dia certo | lei | balde | o que falta |
|---|---|---|---|---|---|---|---|
| 1043 | 1 ou 2 | 16/09 08:00, 12:22, 13:22, 16:21 | 16/09: 08:00 12:22 / 13:22 16:21 | 16/09 | L-084/085, app/docs/LEIS.md:118–119; app/docs/CORTES.md:511,820 | CADASTRO | Marcos efetivos |
| 1044 | 1 ou 2 | 17/09 07:57, 12:20, 13:20, 16:20 | 17/09: 07:57 12:20 / 13:20 16:20 | 17/09 | L-084/085, app/docs/LEIS.md:118–119; app/docs/CORTES.md:511,820 | CADASTRO | Marcos efetivos |
| 1045 | 1 ou 2 | 22/09 07:59, 12:16, 13:16, 16:20 | 22/09: 07:59 12:16 / 13:16 16:20 | 22/09 | L-084/085, app/docs/LEIS.md:118–119; app/docs/CORTES.md:511,820 | CADASTRO | Marcos efetivos |
| 1046 | 1 ou 2 | 23/09 08:00, 12:31, 13:27, 16:25 | 23/09: 08:00 12:31 / 13:27 16:25 | 23/09 | L-084/085, app/docs/LEIS.md:118–119; app/docs/CORTES.md:511,820 | CADASTRO | Marcos efetivos |
| 1047 | 1 ou 2 | 25/09 07:57, 12:28, 13:28, 16:22 | 25/09: 07:57 12:28 / 13:28 16:22 | 25/09 | L-084/085, app/docs/LEIS.md:118–119; app/docs/CORTES.md:511,820 | CADASTRO | Marcos efetivos |
| 1048 | 1 ou 2 | 28/09 07:57, 12:13, 13:14, 16:23 | 28/09: 07:57 12:13 / 13:14 16:23 | 28/09 | L-084/085, app/docs/LEIS.md:118–119; app/docs/CORTES.md:511,820 | CADASTRO | Marcos efetivos |
| 1049 | 1 ou 2 | 29/09 07:59, 12:37, 13:37, 16:25 | 29/09: 07:59 12:37 / 13:37 16:25 | 29/09 | L-084/085, app/docs/LEIS.md:118–119; app/docs/CORTES.md:511,820 | CADASTRO | Marcos efetivos |
| 1050 | 1 ou 2 | 04/10 08:59, 13:06, 14:08, 16:26 | 04/10: 08:59 13:06 / 14:08 16:26 | 04/10 | L-084/085, app/docs/LEIS.md:118–119; app/docs/CORTES.md:511,820 | CADASTRO | Marcos efetivos |
| 1051 | 1 ou 2 | 05/10 07:59, 12:17, 13:17, 16:21 | 05/10: 07:59 12:17 / 13:17 16:21 | 05/10 | L-084/085, app/docs/LEIS.md:118–119; app/docs/CORTES.md:511,820 | CADASTRO | Marcos efetivos |
| 1052 | 1 ou 2 | 06/10 08:02, 12:13, 13:13, 16:21 | 06/10: 08:02 12:13 / 13:13 16:21 | 06/10 | L-084/085, app/docs/LEIS.md:118–119; app/docs/CORTES.md:511,820 | CADASTRO | Marcos efetivos |
| 1053 | 1 ou 2 | 08/10 07:58, 12:10, 13:11, 16:21 | 08/10: 07:58 12:10 / 13:11 16:21 | 08/10 | L-084/085, app/docs/LEIS.md:118–119; app/docs/CORTES.md:511,820 | CADASTRO | Marcos efetivos |
| 1054 | 1 ou 2 | 14/10 08:01, 12:23, 13:25, 16:23 | 14/10: 08:01 12:23 / 13:25 16:23 | 14/10 | L-084/085, app/docs/LEIS.md:118–119; app/docs/CORTES.md:511,820 | CADASTRO | Marcos efetivos |
| 1055 | 1 ou 2 | 17/10 07:59, 12:40, 13:40, 16:24 | 17/10: 07:59 12:40 / 13:40 16:24 | 17/10 | L-084/085, app/docs/LEIS.md:118–119; app/docs/CORTES.md:511,820 | CADASTRO | Marcos efetivos |
| 1056 | 1 ou 2 | 22/10 08:05, 13:21, 14:20, 16:22 | 22/10: 08:05 13:21 / 14:20 16:22 | 22/10 | L-084/085, app/docs/LEIS.md:118–119; app/docs/CORTES.md:511,820 | CADASTRO | Marcos efetivos |
| 1057 | 1 ou 2 | 24/10 07:56, 12:24, 13:22, 16:20 | 24/10: 07:56 12:24 / 13:22 16:20 | 24/10 | L-084/085, app/docs/LEIS.md:118–119; app/docs/CORTES.md:511,820 | CADASTRO | Marcos efetivos |
| 1058 | 1 ou 2 | 28/10 07:59, 12:26, 13:26, 16:20 | 28/10: 07:59 12:26 / 13:26 16:20 | 28/10 | L-084/085, app/docs/LEIS.md:118–119; app/docs/CORTES.md:511,820 | CADASTRO | Marcos efetivos |
| 1059 | 1 ou 2 | 30/10 07:57, 12:26, 13:25, 16:25 | 30/10: 07:57 12:26 / 13:25 16:25 | 30/10 | L-084/085, app/docs/LEIS.md:118–119; app/docs/CORTES.md:511,820 | CADASTRO | Marcos efetivos |
| 1060 | 1 ou 2 | 31/10 05:55, 12:38, 13:35, 14:27 | 31/10: 05:55 12:38 / 13:35 14:27 | 31/10 | L-084/085, app/docs/LEIS.md:118–119; app/docs/CORTES.md:511,820 | CADASTRO | Marcos efetivos |
| 1061 | 1 ou 2 | 09/11 07:58, 12:16, 13:17, 16:23 | 09/11: 07:58 12:16 / 13:17 16:23 | 09/11 | L-084/085, app/docs/LEIS.md:118–119; app/docs/CORTES.md:511,820 | CADASTRO | Marcos efetivos |
| 1062 | 1 ou 2 | 18/11 07:58, 12:55, 13:54, 16:23 | 18/11: 07:58 12:55 / 13:54 16:23 | 18/11 | L-084/085, app/docs/LEIS.md:118–119; app/docs/CORTES.md:511,820 | CADASTRO | Marcos efetivos |
| 1063 | 1 ou 2 | 27/11 08:05, 12:10, 13:13, 16:27 | 27/11: 08:05 12:10 / 13:13 16:27 | 27/11 | L-084/085, app/docs/LEIS.md:118–119; app/docs/CORTES.md:511,820 | CADASTRO | Marcos efetivos |

**Pergunta comum:** quando ambas as pontas estão afastadas dos marcos e o vão entre os blocos é inferior a 11h, qual é a regra de reconhecimento da jornada com pausa enquanto o cadastro permanece divergente? Casos 1043–1063, uma pessoa. app/docs/LEIS.md:118; app/docs/CORTES.md:820.

## 26/12 04:32 · sessao db6a1ec69907 · PILHA-DA-BATIDA-RECALCULO-INLINE · sonda · origem=Code

RESUMO: achado | proximo: drenar a base lateral e repetir canario AB com janela de 166 s | onde: app/chamados/reconciliador.py:1737

Sonda `d539674b780a47f5`, de 26/12/2026 às 04:25:19, e anexos x_1 a x_4.

## 1. Por que sobra a thread

**Os dois fatores contribuem.**

- O consumidor recebe lotes de até 500 eventos. O prazo de 45 s somente é consultado **depois de processar todos os colaboradores do lote**. Uma passada pode ultrapassar 130 s. (`app/chamados/reconciliador.py:1654,1691-1741`)
- O `parar.set()` impede novas passadas. A chamada em curso continua, e o `join(timeout=.2)` concede apenas 200 ms para seu encerramento. (`x_1_roteiro.py.txt:395-423,504-516`)
- O canário apresentou `cron: {}`, 986 pendentes iniciais e uma thread residual. Nenhuma passada concluída foi contabilizada. A etapa exata em que o consumidor estava ocupado é [nao verificado]. (`x_2_canario.txt:2`)

Na janela de 130 s, a programação do consumidor comporta:

| Disparo | Prazo nominal | Tempo disponível |
|---|---:|---:|
| 0 s | 45 s | 45 s |
| 60 s | 45 s | 45 s |
| 120 s | 45 s | 10 s |

Cabem dois prazos completos e 22,2% do terceiro. Faltam 35 s para completar o prazo nominal da terceira passada. Disparos atrasados podem ser pulados. (`x_1_roteiro.py.txt:395-417`, `app/chamados/reconciliador.py:1544`)

## 2. De onde vêm os 986

- A sombra está programada para nascer do dump da virada, às **00:13**, desde 04/12. A hora efetiva da fotografia utilizada no canário é [nao verificado]. (`app/config/crons.py:227-242,383-387`, `bin/sombra.sh:330-337`)
- O consumidor roda a cada minuto na produção. Seu estágio `continuo` o exclui do bloco da sombra, que executa outros comandos capazes de emitir eventos. Existe, portanto, um mecanismo de acumulação próprio da sombra. (`app/config/crons.py:429,467,2053-2068`, `app/ponto/portas/celula.py:1780-1789`)
- As máscaras operam sobre campos pessoais mediante atualizações diretas. O inventário não inclui os campos de controle da fila. Uma alteração indireta da carga causada pela máscara é [nao verificado]. (`bin/sombra_mascara.py:52-90`, `bin/sombra_mascara_pessoal.py:16-65`, `bin/sombra_regras_pessoais.py:49-155`)
- Falhas aumentam `tentativas`, e eventos com cinco tentativas saem da fila viva. A distribuição das tentativas entre os 986 é [nao verificado]. (`app/chamados/reconciliador.py:1542,1579-1588,1724-1732`)

**Produção às 07:00**, pela sonda `d539674b780a47f5`:

| Data | Pendentes | Atraso p95 |
|---|---:|---:|
| 25/12 | 50 | 111,8 s |
| 24/12 | 81 | 111,4 s |
| 23/12 | 106 | 116,1 s |
| 22/12 | 131 | 106,5 s |
| 21/12 | 140 | 61,1 s |
| 20/12 | 170 | 97,6 s |
| 19/12 | 147 | 97,4 s |

Faixa de **50 a 170 pendentes**, mediana de **131**. Os 986 do canário representam 7,5 vezes essa mediana. (`sonda d539674b780a47f5`, `x_2_canario.txt:2`)

Às 04:25 de 26/12 havia 552 pendentes, sendo 516 sem tentativa e 36 com uma tentativa. O mais velho vinha de 07/12. A sonda não demonstra falha repetida como causa dominante. (`sonda d539674b780a47f5`)

A decomposição exata dos 986 entre eventos herdados do dump e eventos emitidos pelo bloco é [nao verificado].

## 3. Estado inicial

O estado fiel à rajada observada contém entre 50 e 170 pendentes. A composição desses eventos por colaborador, espécie de pedido e antiguidade às 07:00 é [nao verificado]. (`sonda d539674b780a47f5`)

**Escolho esvaziar com o consumidor real**, uma única vez na base lateral, antes de cloná-la para A e B.

A baixa manual em `processado_em` descartaria etapas de reconciliação, pedidos financeiros e seus efeitos de negócio. O consumidor real executa essas etapas antes de baixar os eventos. (`app/chamados/reconciliador.py:1699-1732`)

A medida resultante será uma comparação A/B com fila inicial vazia e idêntica. Ela mede a rajada reproduzida e deixa de medir a concorrência com os 50–170 pendentes preexistentes típicos da produção. A equivalência exata ao estado produtivo das 07:00 permanece [nao verificado].

## 4. Correção proposta do roteiro

Preparação única de até 180 s na base lateral. Espera adicional do consumidor limitada a 60 s após o encerramento da janela. As threads de batida continuam avaliadas no prazo original. (`x_1_roteiro.py.txt:504-516,843-935`)

Diff proposto contra o anexo x_1, sem aplicação ou execução [nao verificado].

```diff
--- a/x_1_roteiro.py.txt
+++ b/x_1_roteiro.py.txt
@@ -16,6 +16,8 @@
 from zoneinfo import ZoneInfo
 
 TETO = 2400
+PRAZO_PREPARO = 180
+PRAZO_PARADA_CRON = 60
 JANELA = int(os.environ.get("PILHA_JANELA", "240"))
 RODADAS = os.environ.get("PILHA_RODADAS", "ABABAB")
 REDE = "pilha_ensaio"
@@ -52,10 +54,11 @@
     # app/config/settings/sombra.py:29,47-65
     import logging
 
-    exigir(re.fullmatch(r"juliani_ref_pilha_[0-9a-f]+_r\d+", banco),
+    exigir(jeito in ("P", "A", "B"), "jeito invalido")
+    sufixo = "base" if jeito == "P" else r"r\d+"
+    exigir(re.fullmatch(r"juliani_ref_pilha_[0-9a-f]+_" + sufixo, banco),
            "nome lateral invalido")
     exigir(re.fullmatch(r"\d+(\.\d+){3}", endereco), "endereco do banco de ensaio invalido")
-    exigir(jeito in ("A", "B"), "jeito invalido")
 
     os.environ["DJANGO_SETTINGS_MODULE"] = "config.settings.sombra"
     from config.settings import sombra as s
@@ -193,6 +196,30 @@
     db = abrir("observador")
     verificar_sessoes(db)
 
+    if jeito == "P":
+        antes = reconciliador.eventos_pendentes().count()
+        mortos = reconciliador.eventos_mortos()
+        t0 = time.monotonic()
+        with reconciliador.consumidor_exclusivo() as pegou:
+            exigir(pegou, "trava do preparo ocupada")
+            while reconciliador.eventos_pendentes().exists():
+                r = reconciliador.consumir_eventos_celula()
+                exigir(not r["falhas"] and not erros, "falha no preparo")
+                verificar_sessoes(db)
+        restantes = reconciliador.eventos_pendentes().count()
+        exigir(restantes == 0 and reconciliador.eventos_mortos() == mortos,
+               "preparo incompleto")
+        exigir(not erros, "erro operacional no preparo")
+        verificar_sessoes(db)
+        db.close()
+        print("RESULTADO " + json.dumps({
+            "pendentes_antes": antes,
+            "pendentes_iniciais": restantes,
+            "preparo_s": time.monotonic() - t0,
+            "erros": 0,
+        }), flush=True)
+        return
+
     # app/ponto/models.py:26-113
     fuso = ZoneInfo("America/Sao_Paulo")
     ini = datetime.fromisoformat(dia + "T07:00:00").replace(tzinfo=fuso)
@@ -251,6 +278,7 @@
         maior=Max("pk")
     )["maior"] or 0
     pendentes_iniciais = reconciliador.eventos_pendentes().count()
+    exigir(pendentes_iniciais == 0, "base sem preparo")
 
     # Captura os dias entregues pela porta em ambos os jeitos.
     # app/ponto/registro_batida.py:274
@@ -502,6 +530,7 @@
         errar("instrumento")
     finally:
         parar.set()
+        ate_cron = time.monotonic() + PRAZO_PARADA_CRON
         partida.set()
         for t in threads:
             t.join(timeout=.2)
@@ -511,7 +540,9 @@
             except Empty:
                 break
 
-    vivas = sum(t.is_alive() for t in threads)
+    vivas_batidas = sum(t.is_alive() for t in threads[:-1])
+    threads[-1].join(timeout=max(0, ate_cron - time.monotonic()))
+    vivas = vivas_batidas + int(threads[-1].is_alive())
     if vivas:
         erros["threads_residuais"] += vivas
 
@@ -796,6 +827,7 @@
 
     try:
         exigir(raiz != copia, "copia igual a raiz viva")
+        exigir(re.fullmatch(r"[AB]+", RODADAS), "rodadas invalidas")
         datetime.fromisoformat(dia)
 
         # bin/sombra_trava.sh:15-39
@@ -841,7 +873,6 @@
         endereco = executar(["docker", "inspect", "-f", '{{(index .NetworkSettings.Networks "' + REDE + '").IPAddress}}', PG])
 
         tempo_base = criar(base, "sombra")
-        pg(f'ALTER DATABASE "{base}" ALLOW_CONNECTIONS false')
 
         print(json.dumps({
             "base": base,
@@ -852,13 +883,15 @@
             "oid_fonte": fonte_oid,
         }), flush=True)
 
-        for numero, jeito in enumerate(RODADAS, 1):
-            banco = f"{PREFIXO}{token}_r{numero:02d}"
+        for numero, jeito in enumerate("P" + RODADAS):
+            preparo = numero == 0
+            banco = base if preparo else f"{PREFIXO}{token}_r{numero:02d}"
             nome = f"pilha_{token}_r{numero:02d}"
             rodada = {"jeito": jeito, "rodada": numero}
 
             try:
-                rodada["criacao_s"] = criar(banco, base)
+                if not preparo:
+                    rodada["criacao_s"] = criar(banco, base)
                 banco_oid = oid(banco)
                 exigir(sessoes(banco) == 0, "clone ocupado")
 
@@ -897,7 +930,7 @@
                     stdout=subprocess.PIPE,
                     stderr=subprocess.PIPE,
                     text=True,
-                    timeout=prazo(310),
+                    timeout=prazo(PRAZO_PREPARO if preparo else max(310, JANELA + 100)),
                 )
                 linhas = [
                     linha[len("RESULTADO "):]
@@ -914,9 +947,10 @@
                     rodada["erros"] += 1
 
                 erros += rodada["erros"]
-                universo = universo or dado["universo"]
-                exigir(dado["universo"] == universo, "universo mudou")
-                rodadas.append(dado)
+                if not preparo:
+                    universo = universo or dado["universo"]
+                    exigir(dado["universo"] == universo, "universo mudou")
+                    rodadas.append(dado)
 
             except Exception as exc:
                 erros += 1
@@ -924,7 +958,8 @@
             finally:
                 try:
                     remover_runner(nome)
-                    rodada["remocao_s"] = apagar(banco)
+                    if not preparo:
+                        rodada["remocao_s"] = apagar(banco)
                 except Exception:
                     erros += 1
                     rodada["limpeza_falhou"] = True
@@ -933,6 +968,13 @@
 
             exigir(not runners, "runner residual")
             exigir(bancos == {base}, "lateral residual")
+            if preparo:
+                exigir(rodada.get("erros") == 0
+                       and rodada.get("pendentes_iniciais") == 0
+                       and "falha" not in rodada and "limpeza_falhou" not in rodada,
+                       "preparo falhou")
+                exigir(sessoes(base) == 0, "base ocupada")
+                pg(f'ALTER DATABASE "{base}" ALLOW_CONNECTIONS false')
 
         exigir(len(rodadas) == len(RODADAS), "rodadas incompletas")
```

### Orçamento

| | Canário proposto | Rajada inteira |
|---|---:|---:|
| Janela medida | 166 s | 240 s |
| Espera adicional máxima | 60 s | 60 s |
| Janela + espera | 226 s | 300 s |
| Teto do processo worker | 310 s | 340 s |

Para seis rodadas completas, `6 × 340 + 180 = 2220 s`, deixando 180 s para as demais operações, dos quais 60 s são reservados à limpeza. O teto global continua em 2400 s, imposto por `prazo()`. O tempo real para drenar os 986 e completar todas as rodadas é [nao verificado]. (`x_1_roteiro.py.txt:18-20,701-705`, diff acima)

## 5. A janela de 130 s prova B?

**Ainda não.** O anexo x_2 contém somente resultado de A, com zero passadas concluídas contabilizadas. (`x_2_canario.txt:2`)

Para o canário:

- Se o pedido estiver disponível no disparo de 60 s, a baixa pode ser observada nominalmente até 106 s.
- Para comportar também o disparo de 120 s, são necessários **166 s** — 120 + 45 + 1 s nominal de observação.
- Para a rajada inteira de dois minutos, incluindo pedidos que percam o disparo de 120 s, são necessários nominalmente 226 s. A janela padrão de 240 s comporta esse cenário. (`x_1_roteiro.py.txt:198-199,395-417,470-500`)

**166 s é a menor janela nominal proposta para o próximo canário.** Uma janela mínima garantida é [nao verificado], pois o prazo de 45 s é verificado entre lotes, e a sonda registra atrasos superiores a 130 s em seis dos sete dias. (`app/chamados/reconciliador.py:1737-1741`, `sonda d539674b780a47f5`)

O verde de B exige verificar o pedido da batida, sua cobertura por competência, a baixa financeira visível após commit com `resultado_medida="lavra"`, e zero censuradas e erros. A espera adicional serve exclusivamente para encerrar a thread. Uma baixa fora da janela continua censurada. (`x_3_medida.patch.txt`, `x_1_roteiro.py.txt:425-443,578-608`) [nao verificado]

Nenhum arquivo foi criado, editado ou apagado.

## 26/12 04:30 · sessao 6b5c7bf9fc6e · - · - · origem=Ronald (tmux)

Partes c e d concluídas e encaminhadas ao agente principal. Os 44 mutantes têm trechos únicos e compilam individualmente em memória. O c19 não tem mais o sítio proposto (`app/core/ia_catalogo.py:556`). Nenhum arquivo foi alterado.

## 26/12 04:30 · sessao fb2b8e81d7b3 · - · - · origem=Ronald (tmux)

Partes A e B concluídas e enviadas à coordenação. Os 40 mutantes tiveram unicidade confirmada e compilação verificada em memória. Nenhum arquivo foi alterado. Execução dos testes [nao verificado]. [nao verificado]

## 26/12 04:29 · sessao 3eab2650c518 · V3-BATERIA-DE-CASOS-PELA-REGRA · construtor · origem=Code

RESUMO: achado | proximo: medir montagem, pino, gêmeo e três mutantes | onde: app/ponto/tests/test_v3_col1023_particao_calculador.py:116

Construído um único [arquivo de teste](ponto/tests/test_v3_col1023_particao_calculador.py), com a montagem comum, o caso nominal e o par pino/gêmeo de Cadastro x Realidade.

| Asserção | Resposta da regra | Lei | Espera hoje | Mutante |
|---|---|---|---|---|
| Turno fechado, pontas reais e efetivas | Um período em 06/11 | L-084, L-085 | Verde | M1, teste:65-70 | [nao verificado]
| Pausa descontada | 0 min | PROMPTS.md:3996 | Verde | Teste:71-72 | [nao verificado]
| Partição completa | `(1, 0, 0, 0, 0, 0)` | periodo.py:661-667,822 | Verde | M2, teste:99 | [nao verificado]
| Trabalhado relido | 500,8402 min | LEIS.md:118 | Verde | Teste:104 | [nao verificado]
| Calculador | Dia presente, 500,8402 min | LEIS.md:118 | Verde | M3, teste:83-85 | [nao verificado]
| Pontualidade | Atraso e antecipada zero | LEIS.md:113,118 | Verde | Teste:87 | [nao verificado]
| DiaPago oráculo | 06/11/2026, comp. 11, 500,8402 min | dia_pago.py:341-366 | Verde | M3, teste:113-114 | [nao verificado]
| Cadastro x Realidade | Acusação com dia e horários | PROMPTS.md:1482 | Vermelho esperado | Pino, teste:116-124 | [nao verificado]
| Gêmeo, dono ESTRUTURA | Ausência da acusação prevista por leitura | regras.py:284-305 | Verde | Teste:128 | [nao verificado]

### Mutantes para a sessão

| Mutante | Sítio | Antes | Depois |
|---|---|---|---|
| M1 | app/ponto/turnos.py:1148 | `_ult_cache.append(_bs if _v is None or _v < _bs else _v)` | `_ult_cache.append(_bs)` |
| M2 | app/ponto/calculador/periodo.py:661 | `if getattr(p, 'turno_aberto', False):` | `if not getattr(p, 'turno_aberto', False):` |
| M3 | app/ponto/calculador/alimentacao.py:100 | `if e is None:` | `if e is None or s is not None:` |

### Achado previsto por leitura

A saída real fica a aproximadamente 21 minutos do início da pausa e a 279 minutos do fim cadastrado. O calculador retira o marco de saída, impedindo a condição das duas pontas distantes da L-084. Por isso, espero ausência da acusação. O pino mantém a resposta integral da lei. `app/ponto/calculador/regras.py:284-289`; `app/ponto/motor_calculo_v2.py:2334-2337`.

**Conferência:** AST válida. Único arquivo novo no inventário, zero alterações de produção.

Fidelidade executada, resultado do gêmeo, RED e morte dos três mutantes [nao verificado]. A sessão deve medir antes do aceite.

## 26/12 04:29 · sessao 7bf5ebe82317 · - · - · origem=Ronald (tmux)

Partes e e f enviadas ao agente principal, com 32 mutantes e unicidade literal conferida. As 30 mutações Python compilaram em memória. As duas mutações JavaScript tiveram a sintaxe conferida pelo agente principal.

A obediência do modelo às regras de assunto e de instruções presentes na pergunta permanece [nao verificado] (mensageria/nucleo/catalogo.py:51,64-68). A suíte usa um modelo simulado (mensageria/nucleo/tests/test_catalogo.py:106-119).

## 26/12 04:28 · sessao 5c7646f7deb8 · DIA-DA-BATIDA-JUIZ-UNICO · leitura · origem=Code

RESUMO: achado | proximo: revisar o contrato pela opcao A e fechar a classificacao do impacto | onde: app/docs/CORTES.md:2061

## 1. Divergências pela lei viva

A medida concluiu os 27 casos com **11 linhas de erro, distribuídas por sete casos e quatro pessoas**. Entretanto, duas divergências decorrem da forma como a sonda exige uma única jornada fechada por dia. (x_1_medida.txt, x_5_sonda.py.txt, função `conferir_A`.)

### Os 14 casos de dia e jornada

**Passaram na sonda:** 162, 163, 164, 165, 205, 206 e 207. O resultado atende à atribuição do dia pela L-085. (`app/docs/LEIS.md:119`, x_1_medida.txt.)

| Caso | Jornada pedida pela lei e pelas marcas | Resultado do candidato | Causa e classificação |
|---|---|---|---|
| 86 | 14/11, 18:31–06:33, com pausa 04:30–05:30 | Conservou dois turnos. Atribuiu o segundo a 15/11. | A ata marcou 04:30 como saída. A guarda `not borda_ata` da linha 1339 do patch impede a reunião quando essa saída é borda externa. Defeito frente ao alcance pretendido pelo contrato. O sinalizador exato de borda está [nao verificado]. `app/ponto/turnos.py:895,1474` |
| 96 | 10/11, 21:54–06:00, com possível pausa 03:35–04:31 | Fechou às 04:31 e deixou 06:00 como entrada aberta do dia 11. | A ata respondeu E e S nas marcas intermediárias. O ramo de inversão exige abstinência da ata, nas linhas 1358–1363 do patch. **Limite declarado do contrato e gabarito a conferir.** `app/docs/LEIS.md:121,158` |
| 98 | 19/12, 21:30–07:00, com possível pausa 03:08–04:30 | Fechou às 04:30 e deixou 07:00 como entrada aberta do dia 20. | Mesma restrição do caso 96. **Limite declarado e gabarito a conferir.** `app/ponto/turnos.py:895,1389` |
| 203 | 17/12, 19:35–05:00, pausa 00:00–01:00 | Conservou a cauda 01:00–05:00 no dia 18. | Mesmo impedimento provável do caso 86. A sequência das noites seguintes reforça a continuidade. **Defeito do candidato frente ao contrato.** `app/ponto/turnos.py:1474,1497` |
| 204 | Jornada de 18/12, 19:34–05:00 | Reuniu corretamente as quatro marcas, mas permaneceu a cauda da jornada de 17/12 no mesmo dia. | A sonda exige `len(candidatos) == 1`. **Erro herdado do 203 e gabarito da sonda a corrigir para avaliar a jornada específica.** `app/docs/LEIS.md:119` |
| 325 | 18/12, 23:51–09:23, pausa 05:16–06:16 | Reuniu corretamente a jornada. Permaneceu outro turno, 06:02–09:24, atribuído a 18/12. | **Gabarito a conferir.** A L-085 exige o dia correto de cada jornada. A origem do outro turno está [nao verificado]. `app/docs/LEIS.md:119,155` |
| 326 | 20/12, 23:36–09:21, pausa 06:05–07:05 | Conservou o segundo trecho no dia 21. | Mesmo impedimento provável da borda da ata dos casos 86 e 203. **Defeito frente ao contrato.** `app/ponto/turnos.py:895,1474` |

Fonte das marcas e dos resultados da tabela: x_6_dias_dos_quatro.txt, respectivas fichas `CASO_*_atual` e `CASO_*_candidato`. A continuidade real dos três casos em conflito com a borda da ata ainda requer a conferência do DNA e da origem da marca. (`app/docs/LEIS.md:119,121,124`.)

**Ressalva dos casos 96 e 98:** a L-115 torna a última batida uma saída posicional quando há pausa fechada anteriormente. As marcas sugerem essa figura, mas a ata respondeu papéis incompatíveis e nenhuma pausa crua apareceu. A confirmação da pausa pela regra está [nao verificado]. (`app/docs/LEIS.md:121,158`.)

### Os outros 13 casos

A sonda apresentou a mesma conta diária no atual e no candidato. Ela não emite erro quando esses valores divergem do gabarito. Portanto, os 13 ficaram **sem correção demonstrada**. (x_5_sonda.py.txt, `conferir_B`.)

| Caso | Gabarito → candidato, em minutos | Lei |
|---|---|---|
| 359 | Trabalhado 412 → 410,72; atraso 23 → 23,94 | `LEIS.md:121` |
| 384 | Trabalhado 529 → 527,96 | `LEIS.md:80,121` |
| 385 | Trabalhado 475 → 471,02 | `LEIS.md:80,119` |
| 394 | Trabalhado 605 → 604,94 | `LEIS.md:80,121` |
| 397 | Trabalhado 421 → 420,90 | `LEIS.md:119,158` |
| 418 | Atraso 5 → 47,26; antecipada 0 → 29,72 | `LEIS.md:113,158` |
| 421 | Trabalhado 285 → 239,74 | `LEIS.md:121,158` |
| 444 | Trabalhado 282 → 274,16; atraso 138 → 84,40 | `LEIS.md:113,119,158` |
| 446 | Trabalhado 347 → 338,85; antecipada 61 → 60,23 | `LEIS.md:119,121` |
| 455 | Trabalhado 263 → 203,17; antecipada 157 → 0 | `LEIS.md:113,158` |
| 461 | Trabalhado 637 → 693,35; atraso 23 → 0 | `LEIS.md:113,119` |
| 476 | Trabalhado 559 → 420,10 | `LEIS.md:113` |
| 502 | Trabalhado 531 → 441,49 | `LEIS.md:113` |

Fonte: x_1_medida.txt, `LEI` e `CONTA_DOS_PERIODOS`. As referências abreviadas são de `app/docs/LEIS.md`.

Os casos 394 e 397 coincidem aproximadamente com o gabarito em minutos inteiros. Para os demais, faltam os turnos, os marcos previstos e as pausas efetivamente reconhecidas para atribuir cada divergência à sua causa. [nao verificado]

Há ainda uma incompatibilidade no candidato. Ele usa o teto de jornada prevista mais quatro horas como condição de reunião, embora o corte vigente transforme esse teto em aviso, conservando o limite de 26 horas e os separadores por classe. (`app/ponto/turnos.py:73-88`, linha 1346 do patch, `app/docs/CORTES.md:860`, `app/docs/PROMPTS.md:2852`.)

## 2. Alcance contra o atual

**31 pessoas distintas** nas cinco competências, correspondendo a 43 ocorrências pessoa-competência. Dessas, 29 pessoas apresentam alteração em eventos de folha. (x_1_medida.txt, `PESSOAS_MUDADAS candidato_menos_atual`, `app/folha/export.py:451-461`.)

Valores em minutos, com delta líquido e absoluto por rubrica.

| Competência | Pessoas distintas | Pessoas com evento alterado | Adicional noturno | HE 50% | HE 100% | Atraso + antecipada | Intra indenizada |
|---|---:|---:|---:|---:|---:|---:|---:|
| 2026-09 | 11 | 10 | 0 | −250,8 | −60,0 | −38,4 | −591,6 |
| 2026-10 | 6 | 5 | 0 | 0 | 0 | −83,4 | −60,0 |
| 2026-11 | 8 | 8 | +448,8 | +16,2 | 0 | −253,2 | −120,0 |
| 2026-12 | 14 | 14 | −924,6 | +61,8 | 0 | −132,0 | −348,6 |
| 2027-01 | 4 | 4 | −308,4 | +64,8 | 0 | +156,6 | 0 |

| Competência | Soma absoluta dos eventos | Horas trabalhadas, delta / absoluto |
|---|---:|---:|
| 2026-09 | 942,0 | −641,4 / 719,4 |
| 2026-10 | 143,4 | 0 / 0 |
| 2026-11 | 1.078,2 | +403,2 / 403,2 |
| 2026-12 | 2.377,8 | −1.566,0 / 1.699,2 |
| 2027-01 | 787,8 | −405,0 / 405,0 |

Fonte das duas tabelas: x_1_medida.txt, `IMPACTO candidato_menos_atual`. A soma absoluta dos eventos é **5.329,2 minutos**, considerando as rubricas da folha sem repetir seus campos de origem. (`app/folha/export.py:398-417,451-461`.)

### Direção pela lei

| Competência | Jornada aproximada da lei | Jornada comprovadamente piorada | Direção financeira sem comprovação |
|---|---|---|---:|
| 2026-09 | [nao verificado] | [nao verificado] | 11 pessoas |
| 2026-10 | [nao verificado] | [nao verificado] | 6 pessoas |
| 2026-11 | [nao verificado] | [nao verificado] | 8 pessoas |
| 2026-12 | col382, col474, col922, em parte | [nao verificado] | 14 pessoas |
| 2027-01 | col474 | [nao verificado] | 4 pessoas |

O anexo prova melhorias de atribuição de jornada nesses casos, mas não discrimina os minutos mensais devidos pela lei para cada pessoa e dia. As demais junções precisam da conferência de continuidade real. (x_1 e x_6, `app/docs/LEIS.md:119,124,155`.)

A coluna `atual_menos_gravado` existe e mede a diferença entre o recálculo atual e o fechamento armazenado. (x_5_sonda.py.txt, `medir_empresa`.)

## 3. Competência exportada — 2026-09

Todas as 11 pessoas afetadas pertencem às empresas exportadas 2 e 3. (x_1_medida.txt, `COMP_EMP` e `PESSOAS_MUDADAS`.)

| Empresa | Pessoas |
|---|---|
| 2 | col243, col263, col438, col789, col820, col840, col859, col924, col926 |
| 3 | col769, col911 |
| 4 | Nenhuma alteração identificada |

As diferenças nos eventos potencialmente exportáveis foram:

| Evento | Pessoas | Delta / absoluto, min |
|---|---|---:|
| HE 50% | col243, col789, col840 | −250,8 / 250,8 |
| HE 100% | col789, col840 | −60,0 / 60,0 |
| Intrajornada indenizada | col263, col438, col769, col789, col840, col911, col926 | −591,6 / 591,6 |
| Desconto de pontualidade | col820, col924 | −38,4 / 39,6 |

Fonte: x_1_medida.txt, `IMPACTO 2026-09 candidato_menos_atual`, `app/folha/export.py:451-461`.

A comparação do TXT apresentou `valor_moveu = 0` nas três empresas, tanto para o atual quanto para o candidato. Apresentou também 155, 52 e 7 matrículas com diferença de presença no arquivo, respectivamente. (x_1_medida.txt, `TXT_PORTA`.)

**Dinheiro comprovadamente errado já exportado: [nao verificado].**

O contador `valor_moveu` compara somente matrículas presentes nos dois lados. Para concluir, faltam os valores efetivamente entregues, os valores devidos pela lei por pessoa e rubrica e a presença de cada uma dessas pessoas no TXT. (`app/folha/services/vigia_txt.py:130-147,159-174`.)

## 4. Decisão pelo aval

**O contrato deve continuar em discussão, condicionado à classificação do impacto.**

A medida ultrapassa o limite de dez pessoas em setembro e dezembro, inclusive considerando apenas eventos de folha, com 10 e 14 pessoas respectivamente. A condição para reduzir automaticamente a obra à lista do DP ainda não está demonstrada. (`CLAUDE.md:250-269`, `app/docs/CORTES.md:856,2061`, x_1_medida.txt.)

Há três ajustes necessários ao contrato:

- **Rever as restrições do candidato** que deixam jornadas contínuas separadas e conferir a autoridade da ata nos casos 86, 96, 98, 203 e 326. (`app/docs/LEIS.md:119,121,158`.)
- **Rever os gabaritos 204 e 325**, avaliando as marcas pertencentes à jornada examinada. (`app/docs/LEIS.md:119`, x_5_sonda.py.txt.)
- **Classificar as junções adicionais e seus minutos pela causa**, preservando jornadas realmente distintas e o destino ao DP dos erros de batida e cadastro. (`CLAUDE.md:263-269`, `app/docs/LEIS.md:124,155`.)

A opção A continua recomendada, com o teto de duas voltas estabelecido no contrato. A estratificação definitiva e o custo financeiro da cura estão [nao verificado]. A construção permanece proibida pelo aval vigente. (`app/docs/CORTES.md:2061,2065`.)

## 5. Pergunta ao Ronald

Hoje há jornadas com pausas atribuídas ao dia errado, em cinco pessoas identificadas no diagnóstico (x_2).
A tentativa de correção muda valores de folha de 29 pessoas, envolvendo 5.329,2 minutos de rubricas (x_1).
**A)** Autorizar até duas voltas para corrigir somente as jornadas comprovadas.
**B)** Aceitar a reunião automática, com o impacto medido e o risco de unir jornadas distintas.
**C)** Encaminhar os 17 casos de pessoas conhecidas ao DP, mantendo o cálculo atual.
Recomendo A porque o alcance medido supera o limite de dez pessoas (`CLAUDE.md:269`).
O custo em reais e o dinheiro errado já exportado estão [nao verificado]. Qual opção você aprova?

## 26/12 04:18 · sessao 7320550db413 · HAIKU-OPERADOR-PERGUNTA · construtor · origem=Code

RESUMO: verde | proximo: Code executar RED-CERTO, mutantes e volta intermediária | onde: app/core/tests/test_ia_catalogo_arquivo.py:82

## Entrega por arquivo

| Arquivo | Alteração |
|---|---|
| `app/core/intake.py:145` | Restauradas as duas listas de intenção de `fd7852d36` e retirado `por` de `pede_relatorio`. |
| `app/core/ia_catalogo.py:695` | Formatos disponíveis, teto do PDF, projeção das tabelas e auditoria do formato baixado. |
| `app/core/views_ia.py:888` | Registro dos dez últimos pedidos respondidos, com chave aleatória, escolhas e período resolvido. |
| `app/core/urls.py:20` | Rota `core:ia_arquivo`. |
| `app/relatorios/views.py:1430` | Geradores compartilhados de PDF e CSV, reutilizados pelo Gerador de colaboradores. |
| `app/relatorios/views.py:1531` | Download autenticado, com nova consulta, autorização e auditoria estrita. |
| `app/templates/core/_copiloto.html:143` | Botões PDF e CSV, validação da URL e restauração da conversa com os botões. |
| `app/core/tests/test_ia_catalogo_chat.py:139` | Tabela de 20 frases para preservar as intenções anteriores. |
| `app/core/tests/test_ia_catalogo_arquivo.py:82` | Testes de integração do arquivo e da autorização no clique. |
| `app/core/tests/test_smoke_clique_ia_perguntar.py:231` | Testes de links seguros, download no Chromium e recarregamento da página. |
| `app/relatorios/tests/test_builder_por_posto.py:108` | Comparação dos bytes do CSV e do texto do PDF, com e sem agrupamento. |

As duas listas de intenção foram comparadas textualmente com `fd7852d36` e são idênticas. Os nove arquivos Python passaram por `ast.parse`, os três trechos JavaScript alterados ou acrescentados tiveram a sintaxe conferida e `git diff --check` passou.

RED executado, mutantes mortos, Ruff, smoke executado e suíte verde [nao verificado]. [nao verificado]

## Decisões de implementação

- A porta GET ficou em `relatorios/views.py`, junto dos geradores. O selo existente de `core.views_ia` exige exatamente uma rota. A nova porta possui seus próprios testes de autorização (`app/core/tests/test_ia_perguntar_rbac.py:87`, `app/relatorios/views.py:1531`).
- Uma consulta exclusivamente de conselho fica sem arquivo. Quando um pedido combina conselho com uma lista que contém linhas, o arquivo contém uma tabela de cada assunto (`app/core/ia_catalogo.py:695,705`).
- Para uma consulta de escala sem período explícito, o dia da resposta também fica guardado, preservando a referência temporal no download do dia seguinte (`app/core/views_ia.py:904`, `app/core/ia_catalogo.py:903`).

## RED esperado

Os testes foram escritos antes da implementação. Os motivos abaixo dependem de certificação pelo Code [nao verificado]. [nao verificado]

| Teste | O que acusa sem a cura | [nao verificado]
|---|---|
| `test_ia_catalogo_chat.py:139` | Ações indevidamente ampliadas pelos acentos e verbos da parte (d). Preposição `por` interceptando pedido de relatório. |
| `test_ia_catalogo_arquivo.py:82` | Ausência dos arquivos, divergência das raízes oficiais, perda do tipo médico cadastrado, exposição de dados proibidos ou geração antecipada. |
| `test_ia_catalogo_arquivo.py:143` | Formato indevido, botões em recusa, conselho isolado ou resposta sem linhas. |
| `test_ia_catalogo_arquivo.py:162` | Arquivo entregue após revogação da ação. |
| `test_ia_catalogo_arquivo.py:178` | Pessoa cuja visibilidade foi revogada aparecendo no download. |
| `test_ia_catalogo_arquivo.py:188` | Reaproveitamento do universo antigo, inclusive nas consultas sem nomes. |
| `test_ia_catalogo_arquivo.py:199` | Acesso por outra sessão, usuário sem ação, anônimo ou POST. |
| `test_ia_catalogo_arquivo.py:211` | Chave vencida válida, botão antigo baixando outro pedido ou perda da escolha do homônimo. |
| `test_ia_catalogo_arquivo.py:237` | Formato desconhecido aceito. |
| `test_ia_catalogo_arquivo.py:244` | Seleção de colunas ignorada, assuntos misturados ou exposição de CPF e telefone. |
| `test_ia_catalogo_arquivo.py:266` | PDF acima de 3.000 linhas ou contagem individual por assunto. |
| `test_ia_catalogo_arquivo.py:289` | Arquivo entregue apesar de falha da auditoria. |
| `test_ia_catalogo_arquivo.py:298` | Período relativo resolvido novamente no dia seguinte ou resultado guardado na sessão. |
| `test_ia_catalogo_arquivo.py:322` | Consulta de escala deslocada para o dia do download. |
| `test_builder_por_posto.py:108` | Gerador compartilhado inexistente ou alteração do CSV e do texto do PDF anteriores. |
| `test_smoke_clique_ia_perguntar.py:231` | URL externa aceita, rótulo incorreto ou botões enviados no histórico textual. |
| `test_smoke_clique_ia_perguntar.py:297` | Download ausente, navegação para outra página ou perda do botão ao recarregar. |

## CSV do caso (c)

Exemplo ilustrativo com nomes inventados, derivado da montagem de `app/core/tests/test_ia_catalogo_arquivo.py:82` e da projeção de `app/core/ia_catalogo.py:171`. Arquivo `ausencias_2026-12-26.csv`. Conteúdo efetivamente renderizado [nao verificado].

```csv
Relatório de ausências
"Maria Silva, João Reis têm 2 lançamentos médicos, 3 dias, no período de 13/12/2026 a 22/12/2026. Por tipo: Atestado médico: 1 lançamento, 2 dias; Declaração especial: 1 lançamento, 1 dia. Aguardando documento: 0. Aguardando decisão: 1. Férias e rejeitadas ficam fora."
Consultado no sistema em 26/12/2026 às 12:30.
Pessoa,Tipo,Data,Data final,Dias,Dias no período,Situação,Documento
João Reis — Jardim,Declaração especial,22/12/2026,—,1,1,Aguardando decisão do DP,Não
Maria Silva — Jardim,Atestado médico,11/12/2026,14/12/2026,4,2,Aprovada,Sim
```

## Mutantes para certificação

Vinte mutantes propostos. A execução e a morte de cada um permanecem [nao verificado].

| Nº | Sítio | Antes → depois |
|---|---|---|
| 1 | `intake.py:145,167` | `('ferias',)` → `('ferias', 'férias')` e reinserir `lançar`, `lança `, `coloca ` e `coloque ` em `_PEDE_ACAO`. |
| 2 | `intake.py:217` | Reintroduzir `por` entre os verbos de `pede_relatorio`. |
| 3 | `ia_catalogo.py:697` | `if not any(...)` → `if False:`. |
| 4 | `ia_catalogo.py:702` | Seleção dos formatos pedidos → `return ['pdf', 'csv'], ''`. |
| 5 | `ia_catalogo.py:37` | `TETO_PDF = 3000` → `TETO_PDF = 3001`. |
| 6 | `views_ia.py:906` | `dict(list(guardados.items())[-10:])` → `guardados`. |
| 7 | `relatorios/views.py:1537` | Busca por `.get(chave)` → seleção do último pedido guardado. |
| 8 | `relatorios/views.py:1553` | `escolhas=guardado['escolhas']` → `escolhas=None`. |
| 9 | `views_ia.py:902` | `dict(pedido, periodo=resultado['periodo'])` → `pedido`. |
| 10 | `ia_catalogo.py:903` | Referência temporal da escala → `dia_leitura = hoje`. |
| 11 | `ia_catalogo.py:822` | Julgamento de cada ação → `faltam = []`. |
| 12 | `ia_catalogo.py:840` | `get_colaboradores_visiveis(user)` → `Colaborador.objects.all()`. |
| 13 | `relatorios/views.py:1529` | Retirar `@require_GET`. |
| 14 | `relatorios/views.py:1544` | Validação de formato e chave → `if not guardado:`. |
| 15 | `ia_catalogo.py:796` | `estrito=True` → `estrito=False`. |
| 16 | `ia_catalogo.py:789` | `[formato_arquivo] if formato_arquivo else saida` → `saida`. |
| 17 | `ia_catalogo.py:899` | Escolha das colunas solicitadas → uso de todas as colunas declaradas. |
| 18 | `relatorios/views.py:1511` | `response.write(buf.getvalue())` → `response.write(buf.getvalue().rstrip())`. |
| 19 | `_copiloto.html:174` | Retirar a exigência de URL iniciada por barra única. |
| 20 | `_copiloto.html:159` | `bolha(m.q,m.t,m.c,true,m.arquivos)` → `bolha(m.q,m.t,m.c,true)`. |

## Escopo restante

- Interpretação na mensageria, diário e golden pertencem à sessão, conforme o aval, item (11).
- O achado anterior de custo de D-11 permanece registrado fora desta fatia em `app/ponto/precedencia.py:434`, conforme `x_3_partes.md`.
- O smoke de download utiliza Chromium e um servidor local exclusivo de teste (`app/core/tests/test_smoke_clique_ia_perguntar.py:297`). Seu funcionamento na pista permanece [nao verificado].

**LEI-AKITA:** origem=`app/core/ia_catalogo.py:816`; testemunha=`app/ponto/turnos.py:3473`; RED=`app/core/tests/test_ia_catalogo_arquivo.py:82`; quem-mais-le=`app/relatorios/views.py:1567,1813`; juízes novos=0; padrão=Single Source of Truth / Policy Enforcement Point (`app/docs/GLOSSARIO.md:11,33`).

## 26/12 04:08 · sessao 8cf4d0705406 · V3-BATERIA-DE-CASOS-PELA-REGRA · leitura · origem=Code

RESUMO: achado | proximo: certificar col1023 fechado na bateria e medir o credito R3 ausente no calculador antes da fatia O280 | onde: app/docs/BACKLOG.md:1780-1781

## A. ENTRADA-DE-OBRA

### Item 1 — col1023, 06/11, turno fechado

**Decisão: entra como caso da bateria existente, com teto de uma volta.**

| Pergunta | Resposta |
|---|---|
| 1. Já faz certo? | No caso nominal, motor e calculador entregaram 500,8402 minutos, conforme x_1, x_3 e x_4 fornecidos. O deslocamento da escala tem dono CADASTRO, pela L-099. A certificação da partição e publicação permanece pendente. `app/docs/LEIS.md:118,124` |
| 2. Quanto afeta? | O alcance atual nas competências 10, 11 e 12 está [nao verificado]. A extensão da sonda abaixo mede a classe. A medida histórica de 23/12 sobre desconto indevido de pausa foi zero, num universo de 753 pessoas e 24.797 turnos. `app/docs/RELATO.md:1764-1765` |
| 3. Cabe em saída existente? | Sim, na bateria pela regra da O280. O saldo já menciona expressamente partição e calculador no col1023. `app/docs/BACKLOG.md:1781` |
| 4. Depende de juiz em obra? | A DIA-DA-BATIDA-JUIZ-UNICO atua na origem dos turnos consumidos pelo motor. O caso de teste pode ser certificado com as portas atuais e a batida posterior. A alteração do motor deve respeitar a precedência da DIA. `app/docs/CORTES.md:1614-1620,2060-2067` |
| 5. Que teto cabe? | Uma volta, um arquivo novo de teste. Se a montagem fiel não puder ser demonstrada dentro do teto, reduzir ou encerrar. `CLAUDE.md:277-283` | [nao verificado]

O registro de cadastro pode seguir ao DP pela saída existente. A cobertura de regressão fica na bateria da O280, conforme `CLAUDE.md:270-275` e `app/docs/BACKLOG.md:1781`.

### Item 2 — turno efetivamente aberto com crédito de par fechado

**Decisão: destinar à O280 como fatia da regra R3, condicionada à medida de alcance.**

| Pergunta | Resposta |
|---|---|
| 1. Já faz certo? | Existe defeito estrutural. O motor credita os pares fechados e conserva o turno aberto. A alimentação entrega o par sem saída, que o núcleo descarta. `app/ponto/motor_calculo_v2.py:2932-2993`; `app/ponto/calculador/alimentacao.py:96-106`; `app/ponto/calculador/nucleo.py:118-127` |
| 2. Quanto afeta? | Colaboradores, dias e minutos atuais [nao verificado]. A sonda B mede diretamente essa divergência. |
| 3. Cabe em saída existente? | Sim. O caso col349 já pertence ao portão da O280. O teste existente certifica 357 minutos com turno aberto, pelo R3. `app/docs/BACKLOG.md:1780`; `app/ponto/tests/test_bob_dia_pago_se_contradiz.py:131-141` |
| 4. Depende de juiz em obra? | Sim. A DIA unifica a origem dos turnos, e a O280 concentra a regra de cálculo. A certificação do R3 cabe na bateria e a cura respeita a precedência da DIA. `app/docs/BACKLOG.md:1945`; `app/docs/CORTES.md:1614-1620,2060-2067` |
| 5. Que teto cabe? | Uma passagem de medida e, se houver alcance que justifique a cura, uma volta da fatia O280. Abaixo de dez colaboradores e sem dinheiro errado exportado, vale a saída ao DP prevista na ENTRADA-DE-OBRA. `CLAUDE.md:263-283` |

**Resposta da regra para o produtor conhecido:** col349, 07/10, escala 07:00–15:20, batidas E 07:02, S 12:59, E 13:53. O dia leva **357 minutos**, permanece aberto e a saída final continua ausente. `app/docs/PROMPTS.md:1356-1358`; `app/ponto/tests/test_bob_dia_pago_se_contradiz.py:19-21,131-141`.

A presença atual desse caso específico na sombra está [nao verificado].

## B. Sonda de leitura

### B1. O que a sonda mede

Existe uma consequência adicional da ausência do dia nas rubricas. A falta de procedência pode recusar a lavratura inteira do oráculo daquele colaborador e preservar as linhas anteriores. `app/ponto/services/dia_pago.py:331-340,381-384`; `app/ponto/services/fechamento.py:1555-1567`.

Por isso a saída `calculador=0[ausente]` significa zero minutos entregues pela resposta atual de rubricas daquele dia. A existência ou o conteúdo de uma lavratura anterior permanece [nao verificado].

A sonda usa as seguintes portas reais.

| Função | Finalidade e fonte |
|---|---|
| `universo_da_competencia` | Universo do fechamento. `app/ponto/services/fechamento.py:511-574` |
| `recalcular_fechamento_mes` | Apuração mensal em memória, incluindo empresas guardadas, com `calcular_devido=True`. `app/ponto/services/fechamento.py:654-681,755-815` |
| `apurar_por_fatia` | Motor chamado pelo próprio fechamento, com vínculo, células e último fato. `app/ponto/services/fechamento.py:345-348,419-424,869-872,1007-1010` |
| `_dia_de` | Identidade do dia publicada pelo motor. `app/ponto/services/dia_pago.py:108-119` |
| `insumos_do_calculador`, `rubricas_por_dia` | As mesmas portas usadas na lavratura do oráculo. `app/ponto/services/fechamento.py:1526-1535` |
| `competencia_entregue` | Juiz da existência de TXT vigente. `app/folha/export.py:670-707` |

### B2. Script

Pronto para fornecer como payload ao ambiente Django da sombra já configurado com o leitor. O invólucro existente aceita `bin/sonda_leitura.sh --sombra <arquivo.py>`. `bin/sonda_leitura.sh:4-13,39-45,55-60`.

A sonda usa o próprio fechamento para obter os insumos. A captura ocorre na fronteira de retorno do modo leitura em `fechamento.py:1389-1395`, seguindo o precedente de instrumentação de `app/ponto/management/commands/diff_calculador.py:131-143`.

Execução do script [nao verificado].

```python
import io
import logging
import sys
import traceback

from collections import defaultdict
from contextlib import redirect_stdout, redirect_stderr
from os.path import basename
from unittest.mock import patch

from django.db import connection, transaction
from django.utils import timezone

from folha.export import competencia_entregue
from ponto.services import fechamento as f
from ponto.services.dia_pago import _dia_de
from ponto.calculador.alimentacao import (
    insumos_do_calculador,
    rubricas_por_dia,
)

ANO = 2026
AGORA = timezone.now()
forma_original = f._forma_da_leitura

CAMPOS = (
    'colab', 'resultado', '_data_ini', '_data_fim',
    '_cels_lote', '_certa_cache', 'tipo_escala', 'esc',
    'feriados', '_particao_ft', 'feriado_classificado',
    'batidas', '_dias_aus_inteira', 'escalas_periodo',
    '_ap',
)


def trava_leitura():
    with connection.cursor() as cursor:
        cursor.execute('SET TRANSACTION READ ONLY')
        cursor.execute("""
            SELECT current_database(),
                   current_user,
                   current_setting('transaction_read_only')
        """)
        if cursor.fetchone() != ('sombra', 'leitor', 'on'):
            raise RuntimeError('ambiente_de_leitura_incorreto')


def capturar_fechamento(pk, mes):
    capturas = []

    def observar(obj, retornar_objeto):
        quadro = sys._getframe(1)
        if quadro.f_code is not f.recalcular_fechamento_mes.__code__:
            raise RuntimeError('fronteira_inesperada')

        locais = quadro.f_locals
        if locais['grava']:
            raise RuntimeError('modo_escrita')

        capturas.append({k: locais[k] for k in CAMPOS})
        return forma_original(obj, retornar_objeto)

    with patch.object(f, '_forma_da_leitura', observar):
        resposta = f.recalcular_fechamento_mes(
            mes, ANO,
            colaborador_ids=[pk],
            somente_leitura=True,
            lavrar_dias_pagos=False,
            calcular_devido=True,
            retornar_objeto=True,
            propagar_falha=True,
            agora=AGORA,
        )

    if pk not in resposta or len(capturas) != 1:
        raise RuntimeError('captura_ausente_ou_ambigua')

    return capturas[0]


def calcular_rubricas(x):
    c = x['colab']
    r = x['resultado']
    ini, fim = x['_data_ini'], x['_data_fim']

    ins = insumos_do_calculador(
        c, r, ini, fim, celulas=x['_cels_lote'],
    )

    rub = rubricas_por_dia(
        c, r, ini, fim,
        insumos=ins,
        celulas=x['_cels_lote'],
        certa_cache=x['_certa_cache'],
        tipo_escala=x['tipo_escala'],
        escala_colaborador=x['esc'],
        feriados=x['feriados'],
        particao_ft=(
            x['_particao_ft'] if x['feriado_classificado'] else None
        ),
        feriado_classificado=x['feriado_classificado'],
        batidas_locais=[
            timezone.localtime(b.timestamp) for b in x['batidas']
        ],
        dias_com_ausencia_inteira=x['_dias_aus_inteira'],
    )
    return ins, rub


def apurar_r3(x):
    r = x['resultado']
    ini, fim = x['_data_ini'], x['_data_fim']
    motor = defaultdict(float)
    credito = defaultdict(float)

    for p in r.periodos:
        dia = _dia_de(p, r.dia_da_jornada)
        if dia is None or not ini <= dia <= fim:
            continue

        motor[dia] += p.minutos_trabalhados
        if p.turno_aberto and p.saida is None and p.minutos_trabalhados > 0:
            credito[dia] += p.minutos_trabalhados

    if not credito:
        return []

    _, rubricas = calcular_rubricas(x)

    return [
        (dia, motor[dia], credito[dia])
        for dia in sorted(credito)
        if dia not in rubricas
    ]


def erro_seguro(exc):
    partes = []
    while exc is not None:
        quadros = traceback.extract_tb(exc.__traceback__)
        q = quadros[-1] if quadros else None
        local = f'@{basename(q.filename)}:{q.lineno}' if q else ''
        partes.append(type(exc).__name__ + local)
        exc = exc.__cause__
    return '<-'.join(partes)


def rodar():
    logging.disable(logging.CRITICAL)

    for mes in (10, 11, 12):
        pessoas = set()
        dias = falhas = 0
        min_motor = min_credito = 0.0

        try:
            with (
                redirect_stdout(io.StringIO()),
                redirect_stderr(io.StringIO()),
                transaction.atomic(),
            ):
                trava_leitura()
                universo = list(
                    f.universo_da_competencia(mes, ANO)
                    .order_by('pk')
                    .values_list('pk', 'empresa_id')
                )
        except Exception as exc:
            print(f'ERRO UNIVERSO {mes}/{ANO} {erro_seguro(exc)}')
            universo = []
            falhas += 1

        for pk, emp in universo:
            try:
                with (
                    redirect_stdout(io.StringIO()),
                    redirect_stderr(io.StringIO()),
                    transaction.atomic(),
                ):
                    trava_leitura()
                    x = capturar_fechamento(pk, mes)
                    achados = apurar_r3(x)
                    situacao = (
                        'exportada' if competencia_entregue(emp, mes, ANO)
                        else 'nao exportada'
                    )
            except Exception as exc:
                falhas += 1
                print(f'ERRO col{pk} {mes}/{ANO} {erro_seguro(exc)}')
                continue

            for dia, minutos, cr in achados:
                pessoas.add(pk)
                dias += 1
                min_motor += minutos
                min_credito += cr
                print(
                    f'col{pk} {dia} {mes}/{ANO} '
                    f'motor={minutos:.4f} calculador=0[ausente] '
                    f'credito_R3={cr:.4f} {situacao}'
                )

        print(
            f'TOTAL {mes}/{ANO} universo={len(universo)} '
            f'colabs={len(pessoas)} dias={dias} '
            f'motor={min_motor:.4f} calculador=0[ausente] '
            f'credito_R3={min_credito:.4f} falhas={falhas}'
        )


rodar()
```

### B3. Por que não grava

- `somente_leitura=True` e `lavrar_dias_pagos=False` determinam `grava=False`. O fechamento retorna o objeto em memória antes do ramo escritor. `app/ponto/services/fechamento.py:755,1389-1415,1459-1468`.
- O motor fornece os períodos e seus resultados em memória. O crédito R3 está no próprio período aberto. `app/ponto/motor_calculo_v2.py:2978-2993`.
- As portas do calculador constroem os insumos e devolvem um mapa de rubricas. A lavratura acontece em outra chamada. `app/ponto/calculador/alimentacao.py:341-353,436-465`; `app/ponto/services/fechamento.py:1536-1555`.
- A consulta de competência entregue usa as exportações vigentes. `app/folha/export.py:697-707`.
- O script proposto exige transação PostgreSQL somente leitura e usuário `leitor` no banco `sombra`, conforme a configuração de `bin/sonda_leitura.sh:39-45,142`.

A captura usa variáveis locais privadas desta versão do fechamento. Uma mudança nessa fronteira será reportada como erro de apuração. A compatibilidade executada está [nao verificado].

Cada erro individual é impresso com identificador `colNNN`, competência, tipo da exceção e arquivo/linha de origem. O texto bruto da exceção é omitido porque o próprio fechamento pode incluir nome do colaborador nas mensagens. `app/ponto/services/fechamento.py:1586-1593`.

### B4. Custo esperado

Uma apuração mensal por pessoa e competência, seguida de uma chamada ao calculador para os fechamentos que apresentam crédito aberto. O custo é proporcional ao universo de pessoas-competências e ao volume de batidas apuradas. A fonte desse universo é `app/ponto/services/fechamento.py:511-574`.

O histórico registra 605 pessoas na medição de 20/10. Isso dá ordem de grandeza de milhares de apurações mensais nas três competências. `app/ponto/services/fechamento.py:521-523`.

Tempo de execução, número atual de consultas e incidência [nao verificado].

A saída informa falhas por competência. Enquanto houver falhas, o total constitui a incidência encontrada nas apurações bem-sucedidas.

### B5. Sonda complementar do item 1

Para medir a classe do col1023, reutilizar `capturar_fechamento` e `calcular_rubricas` da sonda anterior.

A seleção usa o cadastro do dia, um único período normal fechado e a função real que julga as duas pontas da L-084. `app/escala/alimentacao.py:240-285`; `app/ponto/motor_calculo_v2.py:2321-2337`; `app/ponto/janela_he.py:20-70`.

Isso permite encontrar a classe inclusive quando faltar uma acusação de Cadastro x Realidade publicada pelo calculador. [nao verificado]

```python
from copy import deepcopy
from dataclasses import replace
from math import isclose

from escala.alimentacao import vinculo_do_dia
from ponto.janela_he import marco_de_saida, minutos_ate_o_marco
from ponto.calculador.periodo import regua_do_dia, reler


def apurar_l084_fechada(x):
    c, r = x['colab'], x['resultado']
    ini, fim = x['_data_ini'], x['_data_fim']
    ins, rubricas = calcular_rubricas(x)

    normais = defaultdict(list)
    dias_ft = set()

    for p in r.periodos:
        normais[_dia_de(p, r.dia_da_jornada)].append(p)

    for p in r.periodos_ft:
        dias_ft.add(_dia_de(p, r.dia_da_jornada))

    linhas = []

    for dia, ps in sorted(normais.items()):
        if dia is None or not ini <= dia <= fim:
            continue
        if len(ps) != 1 or dia in dias_ft:
            continue

        p = ps[0]
        if p.turno_aberto or p.saida is None:
            continue

        ec = vinculo_do_dia(
            c.pk, dia, x['escalas_periodo'], x['_cels_lote'],
        )
        if ec is None:
            continue

        te = ec.tipo_escala
        if (
            te.tipo_ciclo != '6x1'
            or te.tipo_base != 'comercial'
            or te.intervalo_modo != 'fixo'
            or te.intervalo_indenizavel
        ):
            continue

        marcos = ins['marcos'].get(dia)
        if not marcos or not marcos[0] or not marcos[1]:
            continue

        hi, hf = marcos[:2]
        ms = marco_de_saida(p.saida, hi, hf, p.entrada, dia)
        de = -minutos_ate_o_marco(p.entrada, hi, dia)
        ds = (ms - p.saida).total_seconds() / 60

        if not x['_ap'].motor._cadastro_nao_descreve(de, ds):
            continue

        q = deepcopy(p)
        recorte = replace(
            r,
            periodos=[q],
            periodos_ft=[],
            dia_da_jornada={id(q): dia},
        )

        _, censo = reler(
            recorte,
            lambda d: regua_do_dia(c, d, te),
            parciais_por_dia={},
        )

        rub = rubricas.get(dia)
        calc = None
        if rub is not None and 'horas_trabalhadas' in rub.valores:
            calc = rub.valores['horas_trabalhadas'] * 60

        motor = p.minutos_trabalhados
        v3 = q.minutos_trabalhados

        divergente = (
            (censo.relidos, censo.abertos) != (1, 0)
            or calc is None
            or not isclose(calc, motor, rel_tol=0, abs_tol=1e-6)
            or not isclose(v3, motor, rel_tol=0, abs_tol=1e-6)
        )

        linhas.append({
            'dia': dia,
            'motor': motor,
            'calculador': calc,
            'v3': v3,
            'desconto_pausa': p.intra_descontada,
            'relidos': censo.relidos,
            'abertos': censo.abertos,
            'divergente': divergente,
        })

    return linhas
```

A extensão mede a partição de ensaio por `reler`, cuja contagem de abertos e relidos está em `app/ponto/calculador/periodo.py:541-546,661-667,822`. A releitura opera sobre uma cópia com o mapa de identidade reconstruído, conforme `app/ponto/tests/test_intervalo_pre_assinalado_contrato.py:181-188`.

No laço de competências de B2, recolher separadamente:

- Total de candidatos da classe, pessoas e dias.
- Total de candidatos divergentes, pessoas e dias.
- Soma dos minutos do motor, calculador e releitura.
- Delta de minutos e situação exportada, incluindo a indicação de rubrica ausente.

Conferir o mesmo filtro na competência anterior, sem ajuste, conforme `CLAUDE.md:263-269`. Execução, falsos positivos, falsos negativos e totais [nao verificado].

## C. Contrato do caso do col1023

### C1. Resposta da regra antes do código

Cadastro e fatos do caso, conforme x_3 e x_4 fornecidos. Conferência independente dos dados de produção [nao verificado].

| Entrada | Valor |
|---|---|
| Competência | 11/2026, corte dia 21 |
| Vínculo | Início 03/11, 6x1 comercial |
| Jornada cadastrada | 500 minutos |
| Marcos | 14:40–23:00 |
| Pausa | 18:00–19:00, fixa, 60 minutos, indenizável=False |
| Previsto | 440 minutos |
| Janela HE | Ativa |
| Entrada real, 06/11 | 10:00:07.385 |
| Saída real, 06/11 | 18:20:57.797 |
| Fato posterior conhecido | 12/11, 10:00:05.982 |

O caso existente do lote 2 utiliza esse cadastro e as batidas do alvo. `app/ponto/tests/test_v3_pausa_l084.py:73-109`.

A conta pela L-084 e pelo corte da pausa pré-assinalada é:

- Entrada a aproximadamente 279,877 minutos do marco.
- Saída a aproximadamente 279,037 minutos do marco.
- Duração real de 8h20min50,412s, equivalente a **500,8402 minutos**.
- Desconto de pausa de zero minuto.
- Atraso e saída antecipada de zero minuto.

`app/docs/LEIS.md:113,118`; `app/docs/PROMPTS.md:3996`.

A saída exigida do caso é:

| Fronteira | Esperado |
|---|---:|
| Períodos normais do alvo | 1 |
| Turno aberto | False |
| Relidos | 1 |
| Abertos | 0 |
| Sem carimbo | 0 |
| Sem dia | 0 |
| Efetivo invertido | 0 |
| Par duplicado | 0 |
| Horas trabalhadas no calculador, em minutos | 500,8402 |
| Horas trabalhadas no DiaPago oráculo, em minutos | 500,8402 |

Fundamento da partição em `app/ponto/calculador/periodo.py:227-245,661-667,751-766,822`. Porta de publicação em `app/ponto/services/fechamento.py:1526-1555`.

### C2. Montagem fiel com as fixtures existentes

Reutilizar `criar_vinculo`, `criar_celula`, `criar_batidas`, `instante_local`, `ANTERIORES`, `DISTANTES`, `DIA` e `AGORA`. A montagem de empresa, vínculo e células já existe em `app/ponto/tests/test_v3_pausa_l084.py:25-109`.

Gravar no banco de teste os seguintes fatos. [nao verificado]

| Dia | Batida |
|---|---|
| 05/11 | E 12:00:10.856 |
| 05/11 | S 20:22:03.639 |
| 06/11 | E 10:00:07.385 |
| 06/11 | S 18:20:57.797 |
| 12/11 | E 10:00:05.982 |

As quatro primeiras constam de `app/ponto/tests/test_v3_pausa_l084.py:73-80`. A quinta é o fato posterior demonstrado no anexo x_4, cuja conferência independente está [nao verificado].

O anexo x_4 também apresenta período de 12/11 com saída às 18:22:04.148. Se usada na montagem, 

[truncado em 20000 de 27440 caracteres]

## 26/12 04:04 · sessao c3962e4b5c77 · - · - · origem=Ronald (tmux)

**Item 1 abre como caso da bateria nominal, com uma volta e um arquivo de teste novo.** O saldo está explicitamente registrado em `app/docs/BACKLOG.md:1781`. A produção fornecida confirma o resultado financeiro de 500,8402 minutos, enquanto a certificação da nova montagem permanece [nao verificado].

### Contrato

**CASO-DE-ORIGEM:** col1023, 06/11/2026, competência 11 → turno fechado, 500,8402 minutos trabalhados, pausa descontada zero, pontualidade zero, partição com um período relido e nenhum aberto, dia publicado pelo calculador. `app/docs/LEIS.md:113,118-119,138`, `app/docs/PROMPTS.md:3996`, `CLAUDE.md:39-53`. Estado produtivo conforme dado fornecido x_3 e x_4, comprovação independente [nao verificado].

Reutilizar as fixtures de `app/ponto/tests/test_v3_pausa_l084.py:25-80,87-119`, incluindo as quatro batidas anteriores e do alvo. Acrescentar a entrada posterior de 12/11 às 10:00:05.982 e fornecer o último fato ao motor por `ultimas_batidas_apuraveis`, como faz o fechamento. `app/ponto/turnos.py:3032-3038`, `app/ponto/services/fechamento.py:345-348,869-872,1007-1010`.

A S reconhecida como ida ao intervalo fecha retroativamente com o fato posterior. O teto implementado é 500+240=740 minutos. `app/ponto/turnos.py:73-89,1141-1173`. Limitar `calcular_mes` ao dia 06/11, preservando os fatos externos à janela. O motor já exclui as jornadas externas após o pareamento. `app/ponto/motor_calculo_v2.py:2734-2740,2794-2798,2842-2851`.

Asserir um único período do alvo, nenhuma FT, ambas as pontas reais e efetivas, turno fechado, pausa pré-assinalada ausente, desconto zero. O contador da releitura deve apresentar `(1,0,0,0,0,0)` na ordem relidos, abertos, sem_carimbo, sem_dia, efetivo_invertido, par_duplicado. `app/ponto/calculador/periodo.py:227-245,661-667,751-766,822`.

Chamar `insumos_do_calculador`, `rubricas_por_dia` e `reler` com cópia e remapeamento das identidades, conforme testes existentes. `app/ponto/tests/test_teto_pausa_batida.py:156-163,188-192`, `app/ponto/tests/test_intervalo_pre_assinalado_contrato.py:178-203`. A publicação usa as mesmas portas do fechamento. `app/ponto/services/fechamento.py:1524-1555`.

Mutantes propostos: ignorar fato posterior no pareador, classificar fechado como aberto na releitura e descartar o carimbo fechado na alimentação. `app/ponto/turnos.py:1141-1159`, `app/ponto/calculador/periodo.py:661-663`, `app/ponto/calculador/alimentacao.py:99-108,558-571`. Mortes [nao verificado]. Para o primeiro mutante, manter a batida de 12/11 fora do recorte de entrada e disponibilizá-la pelo provedor global.

CxR deve identificar o dia e as pontas reais pela L-084 e `PROMPTS.md:1482`. A implementação do calculador pode retirar o marco de saída pela proximidade da pausa. `app/ponto/calculador/regras.py:274-289,985-998`. A eventual divergência exige medição própria antes de criar pino. Resultado atual [nao verificado].

### Perguntas de lei

- L-084 e corte de 18/12 respondem desconto da pausa e trabalhado. `app/docs/LEIS.md:118`, `app/docs/PROMPTS.md:3996`.
- L-085 fixa dia da jornada. `app/docs/LEIS.md:119`.
- L-093 responde o teto de pontualidade. `app/docs/LEIS.md:113`.
- L-097 e a L-084 retiram o par da janela. `app/docs/LEIS.md:117-118`, `app/ponto/motor_calculo_v2.py:1809-1829`.
- L-031 disciplina intra, com texto parcialmente superado. A divergência da intra observada e a HE ficam fora do contrato de trabalhado e desconto. `app/docs/LEIS.md:79`, `app/docs/PROMPTS.md:3996`. Resposta integral dessas rubricas [nao verificado].
- R3 aplica-se ao dia genuinamente aberto. `app/docs/PROMPTS.md:1356-1358`.
- L-099 atribui o deslocamento da escala a CADASTRO. `app/docs/LEIS.md:124`.
- O corte de refatoração da pausa encaminha o col1023 à bateria, usando os juízes existentes. `app/docs/CORTES.md:906,387,1024`.
- L-110 exige a resposta da regra antes do código. `app/docs/LEIS.md:138`.

**ARQUIVOS:** um novo `app/ponto/tests/test_v3_col1023_particao_calculador.py`, conforme a restrição expressa em `app/docs/BACKLOG.md:1781`.

**LEITORES:** teste, releitura da bateria e portas existentes do calculador. **ESCRITORES:** fixtures e cartório exclusivamente no banco de teste, releitura na cópia em memória e eventual lavratura pela porta existente no teste. `app/ponto/tests/test_v3_pausa_l084.py:25-68,98-121`, `app/ponto/tests/test_intervalo_pre_assinalado_contrato.py:181-188`, `app/ponto/services/fechamento.py:1536-1555`.

**Teto:** uma volta, um novo arquivo de teste, zero juiz novo. Se não demonstrar o estado do caso nominal e a morte dos mutantes, reduzir ou encerrar. `CLAUDE.md:231-235`. [nao verificado]

Não executei a montagem e não escrevi arquivos. Na leitura inicial, uma janela de 149 linhas extrapolou a dieta solicitada. [nao verificado]

_7048 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
