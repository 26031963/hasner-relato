# CODEX-ESTADO

> Ultima resposta processada: **23/12/2026 15:53** · publicado em **23/12/2026 15:53** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 23/12 15:53 · sessao 0fc6acc51fdf · IA-RESPONDE-INDISPONIVEL · leitura · origem=Code

RESUMO: achado | proximo: sonda SQL x cálculo nas duas rotas | onde: app/chamados/services/fila.py:134 e app/chamados/services/fila_por_causa.py:208

## 1. Onde o tempo é gasto

### `/api/mensageria/fila-idade/`

A rota executa `idade_e_vazao()` integralmente a cada chamada. Calcula:

- Estoque por cinco faixas de idade.
- Chamados criados e resolvidos em 7 e 30 dias.
- Abertos, arquivados, registrados, categorias e partição por verbo.
- Chamados sem dia do fato.

`app/api/views_mensageria.py:669-686`, `app/chamados/services/fila.py:88-142`.

**Achado principal:** a descrição da rota promete um COUNT barato, mas `_sem_dia()` percorre todos os chamados vivos e executa `dias_do_fato()`. A consulta inicial carrega somente quatro campos. O juiz acessa `chamado.celula.data` individualmente e pode carregar o histórico de batidas quando precisa recuperar o dia. `app/chamados/services/juizes_do_dia.py:92-96`, `app/chamados/juizes.py:104-105,177-232`.

Além disso, `por_verbo()` percorre novamente os vivos e as perguntas associadas. Essa parte já utiliza o veredito lavrado e consultas em lote. `app/chamados/services/fila.py:53-67`, `app/chamados/services/raiox.py:65-172`.

**Hipótese de maior custo:** `_sem_dia()`, pelas consultas individuais e pelo julgamento do histórico. A participação de cada trecho nos segundos medidos está [nao verificado].

O contexto do copiloto sequer aproveita o campo `sem_dia_do_fato` devolvido pela rota. `mensageria/nucleo/ferramentas.py:1166-1195`.

### `/api/mensageria/fila-por-causa/`

Calcula 14 gavetas de diagnóstico, respectivos donos, ações, colaboradores, chamados, toques humanos e chamados resolvíveis por toque. `app/chamados/services/fila_por_causa.py:68-112,278-333`, `app/api/views_mensageria.py:1612-1632`.

O custo cresce em três dimensões:

- **Por chamado:** resolve o dia do fato e classifica a causa.
- **Por colaborador da fila:** carrega batidas e células desde o chamado mais antigo, recuando 60 dias, e executa o pareador.
- **Por disputa:** consulta perguntas, decisões e tranca da competência.

`app/chamados/services/fila_por_causa.py:60,160-209,214-275`.

Dois pontos concretos de repetição:

1. `_gaveta_de()` chama `_disputa_do_chamado()` individualmente. Este chama um carregador em lote com apenas um chamado, fazendo até duas consultas por item. Havendo disputa, `respostas_sem_veredito()` acrescenta leituras e julgamento das perguntas. `app/chamados/services/fila_por_causa.py:221-226`, `app/chamados/services/fio.py:121-193`, `app/chamados/models.py:2082-2133`.
2. `particionar()` já devolve o mapa `dias`. `toques()` recebe essa mesma partição e executa `dias_do_fato()` novamente sobre todos os chamados. `app/chamados/services/fila_por_causa.py:208-209,318-319`.

**Hipótese de maior custo:** a soma das consultas por disputa, da recuperação repetida dos dias e do pareamento por colaborador. A divisão do tempo está [nao verificado].

### Universo percorrido

| Rota | Universo |
|---|---|
| Idade | Todos os vivos na partição por verbo e no contador sem dia. Referência histórica de 2.346 chamados em 08/09. `app/chamados/services/painel.py:135-155` |
| Causa | Todos os chamados em cobrança e seus colaboradores distintos. Referência histórica de 1.400 chamados, com 10 segundos de processamento. `app/chamados/services/fila_por_causa.py:160-209`, `mensageria/nucleo/ferramentas.py:1460-1463` |

Quantidade atual de chamados, pessoas, perguntas, batidas e células percorridas em 23/12: [nao verificado].

O código chama `fila-idade` no contexto padrão e `fila-por-causa` quando reconhece pergunta de estratégia. Os limites respectivos são 30 e 45 segundos. `mensageria/nucleo/ferramentas.py:372-390,1558-1566`, `mensageria/nucleo/core_client.py:249,397`.

## 2. Conta pronta e outros consumidores

**Já existe uma lavra parcial das duas contas**, a cada cinco minutos, em `PlacarNavbar.payload_placar`. `app/config/crons.py:411-412`, `app/core/management/commands/lavrar_badge_navbar.py:39-93`.

| Conta gravada | Consumidor |
|---|---|
| Verbo, cobrança e arquivados | Placar da Central sem filtros. `app/chamados/views.py:865-900` |
| Validar + Decidir e total da fila | Navbar. `app/core/context_processors.py:70-112,140-150` |
| Fila aberta por empresa | Inteligência. `app/inteligencia/views.py:101-105` |
| Total de toques e bloqueios de fechamento | `app/core/management/commands/lavrar_badge_navbar.py:63-78` |

A resposta completa de causa tem também cache de 300 segundos por cliente na mensageria. `mensageria/nucleo/ferramentas.py:1459-1469`.

A existência de lavra integral das faixas de idade, vazão e gavetas detalhadas por causa está [nao verificado].

**Quem repete o custo hoje pelo código:**

- A abertura da Central e seu placar filtrado repetem a partição por verbo. `app/chamados/views.py:757-775,891-900`, `app/chamados/services/painel.py:229-232`.
- A revisão semanal da supervisão repete a partição por causa, inclusive pela rota `/api/mensageria/revisao-semanal/`. `app/api/views_mensageria.py:2231-2237`, `app/escala/services/fase_12x36.py:267-278`.
- O cron da navbar também paga uma partição por causa a cada ciclo. `app/core/management/commands/lavrar_badge_navbar.py:58-65`.

Tempo atual desses consumidores: [nao verificado].

## 3. Obras vivas relacionadas

| Obra | Relação encontrada |
|---|---|
| O121 | Fatia 2/3 trata da lentidão do calendário e da gaveta, com teto de duas voltas. O mesmo gargalo das rotas está [nao verificado]. `app/docs/BACKLOG.md:1414-1415` |
| PIRAMIDE-DOS-JUIZES | Programa de unificação por camada, com migração de violações comprovadas após P3. A repetição de juízes nestas rotas é candidata à conferência do censo. `app/docs/BACKLOG.md:2421`, `app/docs/CORTES.md:970` |
| ORDEM-CADASTRO-CELULA | Trabalha na origem do vínculo e da célula. A K1 está reduzida à cobrança e ao marco. Sobreposição direta com a lentidão [nao verificado]. `app/docs/BACKLOG.md:2232` |
| DIA-DA-BATIDA-JUIZ-UNICO | Trabalha na entrada única do juiz de turno e marcos, autoridade consumida na recuperação dos dias do fato. É a dependência mais direta a conferir. `app/docs/CORTES.md:907`, `app/ponto/turnos.py:3071-3110` |

O item específico **FILA-POR-CAUSA-AS-OF** foi encerrado em 11/12 por falta de movimentação e dono. Tratava da data de referência da fase. `app/docs/BACKLOG.md:1081`.

As ocorrências de copiloto nos CORTES tratam também de RBAC e contadores estruturais. Corte específico que autorize a cura desta lentidão [nao verificado]. `app/docs/CORTES.md:511,570`.

## 4. Sonda mínima — até 55 segundos

Proposta de sonda, ainda [nao verificado] em produção.

Executar duas leituras em paralelo, na sessão que possui acesso ao banco, em transações somente leitura, com teto externo de 50 segundos.

| Leitura | Trechos instrumentados |
|---|---|
| Idade | `idade_e_vazao()`, `_sem_dia()`, `por_verbo()`. `app/chamados/services/fila.py:78-142` |
| Causa | `quadro(top=3)`, `particionar()`, `_gaveta_de()`, `dias_do_fato()` e `toques(p=q.pop('_particao'))`. `app/api/views_mensageria.py:1612-1616`, `app/chamados/services/fila_por_causa.py:139-333` |

Usar `connection.execute_wrapper` e relógio monotônico, em memória, emitindo por etapa:

- Número de consultas SQL e tempo acumulado.
- Tempo total e tempo restante fora da execução SQL.
- Consultas repetidas por formato, sem valores pessoais.
- Quantidade de chamados e colaboradores distintos.

O tempo restante inclui cálculo Python, transferência de resultados e materialização ORM. O perfil por função permite distinguir esses componentes. Se o teto chegar antes da conclusão, recolher etapa corrente e contadores parciais.

Nenhum resultado dessa sonda foi medido nesta leitura. [nao verificado].

## 5. ENTRADA-DE-OBRA

Conforme `CLAUDE.md:255-281`:

1. **Já faz ou é produção?** As contas existem. A indisponibilidade das rotas está medida, com 75 dos 100 timeouts ocorrendo durante leituras do sistema. `x_1_fatos.txt:2-6` (anexo fornecido).
2. **Quanto afeta?** Há medida da indisponibilidade. Pessoas distintas, dias e eventual efeito por competência ainda estão [nao verificado].
3. **Cabe em saída que já existe?** Existe lavra parcial utilizável para conferir o reaproveitamento na origem. `app/core/management/commands/lavrar_badge_navbar.py:39-93`.
4. **Depende de juiz em obra?** Conferir primeiro a dependência da DIA-DA-BATIDA-JUIZ-UNICO e da PIRAMIDE-DOS-JUIZES. O enquadramento como fatia depende da sonda. `CLAUDE.md:273-276`.
5. **Apetite.** Proposta de teto de duas voltas, uma de medição e outra de validação do enquadramento na origem existente. Esgotado o teto, reduzir ou encerrar conforme `CLAUDE.md:277-281`.

**Próximo passo:** executar a sonda do item 4 antes de decidir a abertura ou absorção da obra.

Leitura concluída sem alterações de arquivos. O hash por Git está [nao verificado], pois a cópia disponibilizada não contém histórico Git acessível.

## 23/12 15:53 · sessao 3bbe3e49d2ee · IA-RESPONDE-INDISPONIVEL · verificador · origem=Code

RESUMO: verde | proximo: devolver o aval conferido ao Code, com a origem da lentidao registrada em fila | onde: docker-compose.mensageria.yml:20 [nao verificado]

### 1. Conformidade com os cortes e leis vivas

**Itens (2) e (3) válidos.**

- A LEI-AKITA 1 determina literalmente: `Cura vai no sitio que e' a FONTE.` O comando do compose é a fonte da configuração que encerra prematuramente o trabalhador. A confirmação exigida pelo item (1) consta de `x_2_fatos.txt:2`. (`CLAUDE.md:11-13`, `app/docs/LEIS.md:59`, `docker-compose.mensageria.yml:20`)
- A lentidão das rotas do sistema fica como saldo de origem, respeitando o escopo literal do aval. A regra vigente estabelece `Achado fora do marco segue o ESMERIL.` (`x_1_aval.txt:7`, `x_2_fatos.txt:3-6`, `CLAUDE.md:31`, `CLAUDE.md:172`)
- O item (3) é compatível com o contrato existente. O caso de indisponibilidade real continua cobrado por `self.assertIn('indispon', r.json()['resposta'].lower())`. (`app/core/tests/test_ia_painel.py:48-52`)
- O corte HAIKU-OPERADOR permanece respeitado: `REGISTRAR, nao construir`. (`app/docs/CORTES.md:862`)

### 2. Publicação sem reiniciar o saas_core

**Cabe pelo HUP gracioso.** O comando literal é:

```sh
docker kill -s HUP saas_core saas_ui mensageria
```

`bin/deploy.sh:338`.

O próprio deploy declara `o master nao cai, cada worker termina a requisicao em voo e e' substituido por um novo`. O restart está restrito ao ramo `--restart`, que seria proibido pelo aval. (`bin/deploy.sh:303-321`)

O modo `--sem-migrate` recusa migrations pendentes do core. A situação desse portão no momento da publicação é [nao verificado]. (`bin/deploy.sh:197-200`)

Alteração do `command:` do mensageria exige recriação pelo compose, conforme `bin/deploy.sh:20-22`.

### 3. Leitores do compose e de `--max-requests 0`

| Leitor | Expressão literal | Efeito de acrescentar `--timeout N` |
|---|---|---|
| Selo de host | `*gunicorn*--max-requests\ 0*)` (`bin/selo_reciclagem.sh:55`) | Compatível |
| Selo do compose | `grep -q -- '--max-requests 0' docker-compose.mensageria.yml` (`bin/selo_reciclagem.sh:64`) | Compatível |
| Deploy | `bash "$RAIZ/bin/selo_reciclagem.sh"` (`bin/deploy.sh:284`, `bin/deploy.sh:404`) | Compatível |
| Teste de contrato | `CONFS = ('gunicorn.conf.py', 'gunicorn.core.conf.py')` e `valor_de(fonte, 'max_requests')` (`app/core/tests/test_contract_reciclagem.py:26`, `app/core/tests/test_contract_reciclagem.py:49-55`) | Compatível |

Outros consumidores externos à cópia: [nao verificado].

### 4. Construtor e classificação

- **`docker-compose.mensageria.yml` — Code, sessão principal**, como ato de infra. O wrapper proíbe expressamente `(r"(^|/)docker-compose", "docker-compose*")`. O subagente opus construtor também está restrito às hipóteses de `bin/disjuntor.py:4219-4223`. (`bin/codex_pergunta.sh:333`, `bin/deploy.sh:22`)
- **`app/core/views_ia.py` — Codex construtor.** A regra diz `PADRAO para todo app/ e bin/ que bin/codex_pergunta.sh permite`. (`CLAUDE.md:329-332`)

**Mão dupla**, considerando exclusivamente a alteração dos dois arquivos nomeados. Ambos passam pelos critérios de caminho e da pétrea, chegando ao retorno `return False, ('mao dupla: ...')`. (`bin/mao_unica.py:233-251`, `bin/mao_unica.py:280-293`, `bin/codex_pergunta.sh:345-358`)

### 5. Chamadores e prazos

- Admin: `TIMEOUT = 60.0`. (`app/core/views_ia.py:24`, `app/core/views_ia.py:39-40`)
- Exame noturno: `urllib.request.urlopen(req, timeout=90)`, com subprocesso de 120 s. (`eval/harness.py:24`, `eval/harness.py:53-56`)
- O cron chama `noturno.py`, às 05:02 segundo a documentação, que executa `harness.py`. (`app/config/crons.py:639-640`, `app/docs/CRONS.md:40`, `eval/noturno.py:36-37`)
- `gerar_haiku_dentes.py` lê fontes por `ast.parse(caminho.read_text(...))`. A ocorrência de `/api/perguntar/` é texto da tabela gerada. (`bin/gerar_haiku_dentes.py:27-28`, `bin/gerar_haiku_dentes.py:187-191`)

**75 s pode encerrar o trabalhador enquanto o exame ainda aguarda**, pois este espera 90 s. A existência de perguntas que efetivamente completariam entre 75 e 90 s é [nao verificado]. (`eval/harness.py:24`)

### Fila

- Corrigir no relato a origem do incidente. O trabalhador morreu lendo rotas do sistema. O modelo sequer foi chamado naquela pergunta. (`x_2_fatos.txt:3-4`)
- Registrar os 100 timeouts dos últimos 30 dias, sendo 75 nas leituras do sistema e 25 nas do modelo. Dos 100, 94 pertenciam ao exame noturno. (`x_2_fatos.txt:5`, `x_2_fatos.txt:8`)
- Considerar na conta do prazo os 57,8 s medidos de contexto e os 20 s configurados para o modelo. A soma ilustrativa chega a 77,8 s. (`x_2_fatos.txt:6`, `mensageria/nucleo/ia.py:20`)

O aceite da pergunta longa após a alteração permanece [nao verificado].

## 23/12 15:52 · sessao a6dc10f9b13f · IA-RESPONDE-INDISPONIVEL · verificador · origem=Code

RESUMO: bloqueia 1 | fila 3 | proximo: resolver a regressao de disponibilidade antes do pouso | onde: docker-compose.mensageria.yml:23 [nao verificado]

## 1. A conta dos 75 s

A conta fecha como margem para o proxy do core, mas não como orçamento completo da pergunta.

- O core configura 60 s para a chamada HTTP. `app/core/views_ia.py:24,32-40`.
- As ferramentas fazem consultas sucessivas, com prazos individuais de 30, 45 e até 60 s. `mensageria/nucleo/ferramentas.py:372-430`, `mensageria/nucleo/core_client.py:249,282,316,397`.
- O modelo tem prazo de 20 s por chamada e admite uma segunda tentativa de reescrita. `mensageria/nucleo/ia.py:20,79-90`, `mensageria/nucleo/copiloto.py:661-676`.

Com os contextos medidos no anexo:

| Pergunta | Contexto | Uma chamada ao modelo | Duas chamadas |
|---|---:|---:|---:|
| Simples | 33,3 s | 53,3 s | 73,3 s |
| Escala | 57,8 s | 77,8 s | 97,8 s |

Valores calculados usando os prazos nominais, sem despesas adicionais de processamento. `x_2_fatos.txt:6`, `mensageria/nucleo/copiloto.py:661-676`.

O exame noturno também chama `/api/perguntar/` e espera 90 s. A rota `/chat/` usa o mesmo motor. Portanto, existe consumidor interessado na resposta depois dos 75 s. `eval/harness.py:18-24`, `mensageria/nucleo/views.py:84-108`.

## 2. BLOQUEIO B1 — regressão de disponibilidade

Os dois trabalhadores síncronos são compartilhados pelas rotas do mensageria. O diff aumenta de 30 para 75 s o prazo nominal de ocupação de cada trabalhador. `docker-compose.mensageria.yml:23`, `mensageria/config/urls.py:10-18`, `x_1_diff.patch`.

Com duas perguntas simultâneas suficientemente longas:

| Consumidor | Antes | Depois |
|---|---|---|
| `/api/status/` | Espera pela liberação por volta de 30 s | Pode esperar até 75 s |
| `/health/` do mensageria | Mesma fila | Até 45 s adicionais de ocupação dos trabalhadores |
| Navbar com cache vencido | Pode obter status após a liberação dos trabalhadores | Pode esgotar seus próprios 60 s |

Comparação dos prazos nominais, sujeita ao tempo de reposição dos trabalhadores e à fila de pedidos. `docker-compose.mensageria.yml:23`, `mensageria/config/urls.py:7-15`, `app/core/views_ia.py:24-54`.

**A navbar amplia o efeito para outras páginas do sistema.** O processador de contexto consulta o serviço sincronamente quando falta cache. Se a consulta expira, grava `indisponivel` por outros 60 s e o botão aparece desabilitado. Consultas concorrentes durante a falta de cache podem acumular espera na UI. `app/config/settings/base.py:77-85`, `app/core/context_processors_ia.py:12-32`, `app/templates/base.html:301-303`.

O `/health/` público pertence ao saas_core, com trabalhadores próprios. Seu impacto indireto por carga concorrente está [nao verificado]. `Caddyfile:8-10`, `app/gunicorn.core.conf.py:1-6`.

A prova de saúde do `deploy.sh` usa o cliente de testes do Django dentro do contêiner e pode passar durante a saturação do Gunicorn. `bin/deploy.sh:373-396`.

A janela de saturação adicional decorre diretamente deste diff. Sua frequência em produção está [nao verificado].

## 3. Leitores da configuração

- `bin/selo_reciclagem.sh:53-68` aceita argumentos adicionais depois de `--max-requests 0` e verifica sua presença no compose.
- `bin/deploy.sh:284,404` invoca esse selo antes e depois da publicação.
- `bin/recursos.sh:191-197` verifica o cpuset vivo e o compose principal.

Nenhuma incompatibilidade encontrada nesses leitores. A configuração efetiva do PID 1 após a recriação está [nao verificado].

## 4. Recriação

O novo contêiner executará novamente `migrate --noinput` e importará o código presente na montagem `./mensageria:/srv`. Também carregará o ambiente declarado e a configuração de recursos e exposição de porta. `docker-compose.mensageria.yml:2-26`.

O anexo informa imagem idêntica, ambiente igual, migrações pendentes zero e log antigo copiado. `x_2_fatos.txt:7`.

Perdas possíveis:

- Requisições em andamento e processos iniciados por `docker exec`.
- Memória e caches locais dos trabalhadores, incluindo o cache da fila por causa.
- Log associado ao contêiner removido.

`eval/harness.py:45-56`, `mensageria/bin/sentinela_diario.sh:16`, `mensageria/nucleo/ferramentas.py:1465-1469`, `x_2_fatos.txt:7`.

Os registros persistentes do diário utilizam PostgreSQL no serviço `db`. `mensageria/nucleo/diario.py:140-143`, `mensageria/config/settings.py:30-37`.

Igualdade do código em disco com o código carregado pelos trabalhadores atuais, configuração efetiva da rede, duração da interrupção e existência de pedidos durante a recriação estão [nao verificado]. O compose principal não pôde ser conferido.

## 5. Fila

**F1 — Corrigir o comentário e a mensagem.** A afirmação de que ninguém espera além dos 75 s é falsa para o exame noturno. A aplicação dos 60 s como teto absoluto de duração também carece de demonstração. `eval/harness.py:18-24`, `app/core/views_ia.py:32-40`, `docker-compose.mensageria.yml:22`.

**F2 — Corrigir o diagnóstico da origem da demora.** Os fatos mostram mortes em `propostas_escala` e 25 mortes durante leitura do modelo. As médias de 15–18 s e a afirmação de que a causa se restringe a duas rotas não estão sustentadas pelo anexo. Registro no BACKLOG [nao verificado]. `x_2_fatos.txt:3-6`, `x_3_mensagem.txt:7-8`.

**F3 — Conferir o orçamento do exame noturno.** O harness executa perguntas sequencialmente e tem prazo global de 1.200 s no processo pai. Permitir mais 45 s por tiro pode aumentar o risco de interrupção da rodada. Impacto real [nao verificado]. `eval/harness.py:73-86`, `eval/noturno.py:36-37`.

O diff declara os 75 s conforme o item (2) descrito no pedido. O bloqueio é exclusivamente B1, pela regressão introduzida nas rotas compartilhadas e na renderização da UI. `docker-compose.mensageria.yml:23`, `app/core/context_processors_ia.py:22-28`.

Nota de leitura — uma chamada de leitura excedeu a janela solicitada em `mensageria/nucleo/views.py:1`, com saída truncada. Nenhum arquivo foi alterado.

## 23/12 15:18 · sessao ce796473e94d · ESMERIL-DA-FABRICA · construtor · origem=Code

RESUMO: achado | proximo: Code roda selo, mutantes pendentes e ruff na VM | onde: bin/tests/test_tentativa.sh:246

## Entrega

- `bin/tentativa.py` — **200 linhas**.
- `bin/tests/test_tentativa.sh` — **248 linhas**.

Ambos dentro do teto da obra. (`bin/tentativa.py:200`, `bin/tests/test_tentativa.sh:248`)

**CASO-DE-ORIGEM:** TERM com `resultado=success`, `forma=killed`, `codigo=TERM` deve produzir estado vermelho e rc 90, conforme a regra implementada e o C2. A execução desta contraprova na VM permanece [nao verificado]. (`x_3_prova_gancho.txt:7`, `bin/tentativa.py:69`, `bin/tentativa.py:90`, `bin/tests/test_tentativa.sh:169`)

## Execuções locais

| Prova | Resultado | Onde |
|---|---|---|
| RED sem supervisor | rc 1, `VERMELHO RED: bin/tentativa.py ausente` | `bin/tests/test_tentativa.sh:14` |
| C10 | Guarda local exercitada, rc 90 e diagnóstico | `bin/tests/test_tentativa.sh:107` |
| C12 | `VERDE C12` | `bin/tests/test_tentativa.sh:114` |
| C14 | `VERDE C14` | `bin/tests/test_tentativa.sh:121` |
| C15 | `VERDE C15` | `bin/tests/test_tentativa.sh:131` |
| C15 com leitor plantado | rc 1, `VERMELHO C15: leitor antes da etapa: app/leitor.py` | `bin/tests/test_tentativa.sh:140` |
| `bash -n` | rc 0 | `bin/tests/test_tentativa.sh:1` |
| AST Python | Sem erro | `bin/tentativa.py:1` |
| `ruff` | Executável ausente, rc 127 | [nao verificado] |

**O selo completo saiu vermelho**, rc 1, com a frase:

```text
VERMELHO BARRAMENTO: sem barramento de usuario: Failed to connect to bus: Operation not permitted
```

C1–C9, C11 e C13 aguardam execução. A contraprova de C10 com barramento disponível também permanece [nao verificado]. (`bin/tests/test_tentativa.sh:243`)

## Mutantes

Os nove patches abaixo passaram em `git apply --check --no-index` sobre uma cópia temporária do supervisor. A certificação cabe ao Code.

O selo aceita o número do caso como argumento para executar a contraprova individual. (`bin/tests/test_tentativa.sh:11`, `bin/tests/test_tentativa.sh:240`)

### M1 — regra sem resultado

C9, frase esperada `VERMELHO C9: rc esperado 90, veio 0` [nao verificado]. C14 também produziu rc 1 e `VERMELHO C14: resultado deu verde` na execução local. (`bin/tests/test_tentativa.sh:45`, `:121`, `:204`)

```diff
--- a/bin/tentativa.py
+++ b/bin/tentativa.py
@@ -68,5 +68,5 @@
 
 def verde(fechou, integro): [nao verificado]
-    return (integro and len(fechou) == 1 and fechou[0]['resultado'] == 'success'
+    return (integro and len(fechou) == 1
             and fechou[0]['forma'] == 'exited' and type(fechou[0]['codigo']) is int and fechou[0]['codigo'] == 0)
 
```

### M2 — regra sem forma

C14 produziu rc 1 e `VERMELHO C14: forma deu verde`. (`bin/tests/test_tentativa.sh:128`)

```diff
--- a/bin/tentativa.py
+++ b/bin/tentativa.py
@@ -69,5 +69,5 @@
 def verde(fechou, integro): [nao verificado]
     return (integro and len(fechou) == 1 and fechou[0]['resultado'] == 'success'
-            and fechou[0]['forma'] == 'exited' and type(fechou[0]['codigo']) is int and fechou[0]['codigo'] == 0)
+            and type(fechou[0]['codigo']) is int and fechou[0]['codigo'] == 0)
 
 
```

### M3 — regra sem código

C14 produziu rc 1 e `VERMELHO C14: codigo deu verde`. (`bin/tests/test_tentativa.sh:128`)

```diff
--- a/bin/tentativa.py
+++ b/bin/tentativa.py
@@ -69,5 +69,5 @@
 def verde(fechou, integro): [nao verificado]
     return (integro and len(fechou) == 1 and fechou[0]['resultado'] == 'success'
-            and fechou[0]['forma'] == 'exited' and type(fechou[0]['codigo']) is int and fechou[0]['codigo'] == 0)
+            and fechou[0]['forma'] == 'exited')
 
 
```

### M4 — not-found como verde [nao verificado]

C4, frase esperada `VERMELHO C4: estado esperado sem fim`. [nao verificado] (`bin/tests/test_tentativa.sh:175`)

```diff
--- a/bin/tentativa.py
+++ b/bin/tentativa.py
@@ -115,5 +115,5 @@
         palavra = 'rodando'
     else:
-        palavra = 'sem fim'
+        palavra = 'verde' if bruto.get('LoadState') == 'not-found' else 'sem fim' [nao verificado]
     print(palavra)
     print(json.dumps(dict(abriu=abriu, fechou=fechamentos, **bruto)))
```

### M5 — falha do abriu ignorada

C10, frase esperada `VERMELHO C10: porta rodou sem abriu gravado`. [nao verificado] (`bin/tests/test_tentativa.sh:111`)

```diff
--- a/bin/tentativa.py
+++ b/bin/tentativa.py
@@ -131,5 +131,5 @@
     except OSError as erro:
         print(f'registro: nao gravou abriu: {erro}', file=sys.stderr)
-        return 90
+        pass
     (RAIZ / evidencia).parent.mkdir(parents=True, exist_ok=True)
     pasta = Path(args.pasta).resolve()
```

### M6 — código do cliente decide

C2, frase esperada `VERMELHO C2: lanca apos TERM esperava rc 90, veio 0`. [nao verificado] (`bin/tests/test_tentativa.sh:169`)

```diff
--- a/bin/tentativa.py
+++ b/bin/tentativa.py
@@ -136,5 +136,5 @@
     gancho = f':/usr/bin/python3 -B {json.dumps(str(SCRIPT).replace("%", "%%"))} fechou {tentativa}'
     caminho = f'{Path.home()}/.local/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin'
-    subprocess.run([
+    cliente = subprocess.run([
         'systemd-run', '--user', '--wait', '--collect', '--quiet', '--expand-environment=no',
         '--unit', unidade(tentativa), '--description', f'{args.obra} {args.passo} {args.tipo}',
@@ -145,10 +145,5 @@
         f'--setenv=PATH={caminho}', '--', '/bin/bash', str(pasta / PORTAS[args.tipo]), *args.argumentos[1:],
     ], env=ambiente_systemd(), start_new_session=True)
-    _, fechamentos, integro = le(tentativa)
-    if verde(fechamentos, integro): [nao verificado]
-        return 0
-    codigo = codigo_saida(fechamentos, integro)
-    print(f'{tentativa}: fim sem verde (rc {codigo})', file=sys.stderr) [nao verificado]
-    return codigo
+    return cliente.returncode
 
 
```

### M7 — 75 como vermelho

C7, frase esperada `VERMELHO C7: estado esperado sem vez`. [nao verificado] (`bin/tests/test_tentativa.sh:192`)

```diff
--- a/bin/tentativa.py
+++ b/bin/tentativa.py
@@ -108,5 +108,5 @@
         palavra = 'sem fim'
     elif fechamentos:
-        palavra = 'sem vez' if codigo_saida(fechamentos, integro) == 75 else 'vermelho'
+        palavra = 'vermelho'
     elif not abriu:
         palavra = 'desconhecida'
```

### M8 — fechou escrito por quem espera, sem gancho

C8, frase esperada `VERMELHO C8: estado verde nao chegou no teto`. [nao verificado] (`bin/tests/test_tentativa.sh:197`, `:73`)

```diff
--- a/bin/tentativa.py
+++ b/bin/tentativa.py
@@ -134,7 +134,6 @@
     (RAIZ / evidencia).parent.mkdir(parents=True, exist_ok=True)
     pasta = Path(args.pasta).resolve()
-    gancho = f':/usr/bin/python3 -B {json.dumps(str(SCRIPT).replace("%", "%%"))} fechou {tentativa}'
     caminho = f'{Path.home()}/.local/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin'
-    subprocess.run([
+    cliente = subprocess.run([
         'systemd-run', '--user', '--wait', '--collect', '--quiet', '--expand-environment=no',
         '--unit', unidade(tentativa), '--description', f'{args.obra} {args.passo} {args.tipo}',
@@ -142,7 +141,9 @@
         '-p', f'RuntimeMaxSec={args.teto}', '-p', 'TimeoutStopSec=60',
         '-p', f'StandardOutput=append:{RAIZ / evidencia}', '-p', 'StandardError=inherit',
-        '-p', f'ExecStopPost={gancho}', *[f'--setenv={nome}' for nome in args.env],
+        *[f'--setenv={nome}' for nome in args.env],
         f'--setenv=PATH={caminho}', '--', '/bin/bash', str(pasta / PORTAS[args.tipo]), *args.argumentos[1:],
     ], env=ambiente_systemd(), start_new_session=True)
+    grava('fechou', tentativa, invocacao='mutante', resultado='success' if cliente.returncode == 0 else 'exit-code',
+          forma='exited', codigo=cliente.returncode)
     _, fechamentos, integro = le(tentativa)
     if verde(fechamentos, integro): [nao verificado]
```

### M9 — argumento na descrição

C11, frase esperada `VERMELHO C11: argumento no diario`. [nao verificado] (`bin/tests/test_tentativa.sh:222`)

```diff
--- a/bin/tentativa.py
+++ b/bin/tentativa.py
@@ -138,5 +138,5 @@
     subprocess.run([
         'systemd-run', '--user', '--wait', '--collect', '--quiet', '--expand-environment=no',
-        '--unit', unidade(tentativa), '--description', f'{args.obra} {args.passo} {args.tipo}',
+        '--unit', unidade(tentativa), '--description', f'{args.obra} {args.passo} {args.tipo} ' + ' '.join(args.argumentos[1:]),
         '--working-directory', str(pasta), '-p', 'Type=exec', '-p', 'ExitType=cgroup',
         '-p', f'RuntimeMaxSec={args.teto}', '-p', 'TimeoutStopSec=60',
```

### M10 — ordem da consulta

Se o leitor abrir primeiro o registro, pode encontrar apenas `abriu`. Entre essa leitura e a consulta ao systemd, o gancho grava `fechou` e a unidade desaparece. O leitor classificaria uma tentativa concluída como `sem fim`. Consultar o systemd primeiro e ler o registro depois permite observar o encerramento já gravado. (`bin/tentativa.py:98`, `:105`, `:116`)

## Conduta

O registro tem caminho derivado do script real, abertura anterior ao lançamento, escrita em `O_APPEND` com um único `os.write` e fechamento pelo `ExecStopPost`. A regra do verde é compartilhada por `estado` e `lanca`. (`bin/tentativa.py:13`, `:29`, `:69`, `:82`, `:123`)

O selo tem teto de 53 segundos, com limite adicional de 3 segundos para encerramento, e limpeza por nomes das unidades do próprio ensaio. O tempo efetivo com barramento disponível permanece [nao verificado]. (`bin/tests/test_tentativa.sh:5`, `:18`)

Houve uma janela de leitura de 144 linhas do selo novo, acima da dieta de aproximadamente 120 linhas. (`bin/tests/test_tentativa.sh:107`, antes dos ajustes finais)

LEI-AKITA: origem=bin/tentativa.py:69, testemunha=x_3_prova_gancho.txt:7, RED=bin/tests/test_tentativa.sh:14, quem-mais-le=bin/tests/test_tentativa.sh:131 e bin/suite_impacto_host.sh:392, juizes novos=regra do verde (aval ESMERIL-REGISTRO-NOVO-2312-1458), padrao=n/a (instrumento).

**Pronto pendente da execução do Code na VM e do verificador.**

## 23/12 15:10 · sessao bc66c69a7892 · ENTRADA-LOTE3-2312 · leitura · origem=Code

RESUMO: achado | proximo: JUSTIFICATIVA-PAGA-O-PERIODO — medir parcial com justificativa aprovada e incorporar o saldo COBPARC | onde: app/docs/BACKLOG.md:2570

## Decisão de entrada

Nenhuma das 12 linhas demonstrou, pelas evidências disponíveis, dinheiro errado já exportado que justifique abrir imediatamente uma obra independente. A prioridade é medir a coincidência de ausência parcial e justificativa aprovada, que conserva uma divergência no caminho da cobrança e do abono. `app/escala/utils.py:1356-1391`, `app/ponto/services/efeito_ausencia.py:40-64`, `CLAUDE.md:263-282`

**Critério comum das sondas propostas**

- Usar a competência da empresa, pelo juiz `janela_fechamento`, contar colaboradores distintos, dias e minutos por causa, conferir a competência inteira e repetir na anterior. `app/ponto/janelas.py:66`, `CLAUDE.md:263-269`
- Quando houver dinheiro envolvido, confrontar o gravado com `recalcular_fechamento_mes(somente_leitura=True, calcular_devido=True, lavrar_dias_pagos=False)`. `app/ponto/services/fechamento.py:654-679`
- Motor v2, gravado de exportada e alteração de dados de escala ou vínculo exigem `!`. Os tetos abaixo são propostas de entrada. `CLAUDE.md:193-196,277-282`

As medidas citadas são históricas, provenientes do BACKLOG, RELATO e RELATO-ARQUIVO. Medição atual em produção [nao medido]. A identificação independente do commit por Git ficou [nao verificado]. [nao verificado]

## 1. E4-7-D4-ABERTO-SEM-TURNO

**(0) Absorvida.** A linha permanece registrada, mas o complemento da E4-CALENDARIO-L1 distinguiu os rótulos de dia em andamento e turno aberto. Pouso em 03/11. `app/docs/BACKLOG.md:994,1025`, `app/docs/PROMPTS.md:1776`, `app/docs/RELATO-ARQUIVO.md:48021`

**(1) Já faz.** D4 pode responder aberto para um dia ainda em andamento, inclusive com pares fechados. O painel responde presença naquele instante. O teste cobre essa distinção. `app/ponto/status_dia.py:283-295`, `app/core/services/painel_op.py:285-310`, `app/ponto/tests/test_e4cal_l1_d4_natureza.py:154-172`

**(2) Medida.** Em 31/10, 171 casos no universo de 531 ativos, antes do complemento. Minutos e distribuição atual [nao medido]. `app/docs/RELATO-ARQUIVO.md:48143`

Sonda mínima: comparar `status_do_dia_lavrado`, `turno_aberto_de` e `dias_encerrados(motivos=True)` no mesmo instante. Separar andamento legítimo de turno sem saída com presença nula. Somar minutos pelo `realizado_do_dia`. `app/ponto/status_dia.py:201-219`, `app/ponto/turnos.py:757-776,2099-2149,2332-2356`

**(3) JA FAZ.** O rótulo existente responde a distinção autorizada. `app/ponto/status_dia.py:53-56,289-295`

**(4)** Eventual resíduo comprovado pertence à DIA-DA-BATIDA-JUIZ-UNICO ou à PIRAMIDE. `app/docs/BACKLOG.md:1943,2421`

**(5)** Zero voltas de construção. Uma confirmação de paridade em leitura. Nenhuma intervenção nos quatro itens protegidos. `CLAUDE.md:193-196,260-282`

## 2. COBPARC-PORTAO-PARCIAL-JUIZ-UNICO

**(0) Viva.** O item de rótulo fechou e o portão ganhou registro próprio. `app/docs/BACKLOG.md:1005-1007`, `app/docs/PROMPTS.md:1811`

**(1) Parcialmente atendida.** Existe o predicado `ausencia_parcial_cobra_o_resto`. Permanecem cinco portões compostos:

- `app/relatorios/furos.py:224`
- `app/inteligencia/calculadores.py:52,149`
- `app/escala/services/furos_diarios.py:45`
- `app/chamados/services/declaracao_texto.py:120`

O juiz `dia_sem_trabalho` considera também `cel.trabalha is False`. Essa condição precisa entrar na prova de equivalência dos leitores. `app/chamados/juizes.py:489-518`

**(2)** Em 20/12, a obra irmã COBPARC-FUROS-LEITOR-PARCIAL mediu 52 dias parciais nas competências 10–12, com zero omissões exigíveis. Divergência específica dos cinco portões e minutos [nao medido]. `app/docs/RELATO.md:3311`

Sonda: comparar `furos_por_dia`, `preenchimento_espelho`, `preenchimento_marcos`, `apurar_colab` e `_marcos_faltantes` com `dia_sem_trabalho` e as lâmpadas lavradas. Contar dias e colaboradores divergentes e respectivos minutos. `app/relatorios/furos.py:210-238`, `app/inteligencia/calculadores.py:11,115`, `app/escala/services/furos_diarios.py:18-57`, `app/chamados/services/declaracao_texto.py:87-144`

**(3)** Parcial sem período já possui saída ao DP. Em 20/12 foram 11 dias de oito colaboradores. `app/docs/RELATO.md:3311`

**(4) FATIA DE PIRAMIDE-DOS-JUIZES**, mediante prova de violação na P4. Coincide parcialmente com EMIS-LEITORES-RESTANTES e CENSO-V7. `app/docs/CORTES.md:970`, `app/docs/BACKLOG.md:1091`

**(5)** Teto proposto de duas voltas, medida e migração dos leitores comprovadamente divergentes. Arquivos dos cinco portões e `chamados/juizes.py`. Sem necessidade demonstrada de tocar motor ou dados protegidos. `CLAUDE.md:193-196,273-282`

## 3. COBPARC-FILA-MATERIALIZACAO

**(0) Viva.** Complemento candidato de PARCIAL-NA-PORTA. `app/docs/BACKLOG.md:1004,1009`, `app/docs/PROMPTS.md:1807`

**(1) Saldo presente.** `_coberto_por_ausencia` consulta o cadastro para determinar cobertura. A ausência pendente pode suspender cobrança, enquanto a aprovada tem efeito na folha. A migração para a lâmpada precisa preservar essa distinção. `app/chamados/services/materializacao.py:60-88`, `app/ponto/turnos.py:2604-2653`, `app/docs/LEIS.md:97`

**(2) [nao medido].** Comparar `_coberto_por_ausencia`, `parcial_so_lista`, ausência vencedora para cobrança e folha, e ata lavrada. Separar suspensão legítima por pendência de divergência após aprovação. Contar colaboradores, dias e minutos devidos por competência. `app/ponto/services/cartorio.py:428-459`, `app/ponto/services/fechamento.py:654-679`

**(3)** Já existe lista do admin, retenção `parcial_na_lista_do_admin` e veto no reconciliador. `app/chamados/services/disputa_emissao.py:1021-1047`, `app/chamados/services/pergunta_no_app.py:193-201`, `app/chamados/reconciliador.py:1069-1112`

**(4) FATIA DE PARCIAL-NA-PORTA.** Deve conferir o encaixe com K1 da ORDEM-CADASTRO-CELULA, que altera cobrança em competência paga. `app/docs/BACKLOG.md:1004,2232`, `app/docs/PROMPTS.md:4297`

**(5)** Duas voltas propostas, medida e unificação. Candidatos `materializacao.py`, `disputa_emissao.py`, `reconciliador.py`, `cartorio.py` e porta de nascimento em `chamados/models.py`. Motor e dados protegidos dispensáveis para esse escopo. `CLAUDE.md:193-196,273-282`

## 4. COBPARC-FILA-CENSO-V7

**(0) Viva, com absorção parcial.** COBPARC-FUROS-LEITOR-PARCIAL fechou em 20/12. `app/docs/BACKLOG.md:938,1010`, `app/docs/RELATO.md:3311`

**(1)** Restam quatro sítios com verificações próprias:

| Função | Situação |
|---|---|
| `_data_furo_da_grade` | Fallback de emissão para motivo sem data. `app/chamados/services/disputa_emissao.py:90,367-384` |
| `simular_trabalhou` | Julgamento da simulação do Resolver. `app/ponto/services/veredito_celula.py:412,547-557` |
| `dia_perfeito` | Avalia a perfeição do dia simulado. `app/ponto/services/simular_dia.py:12-24` |
| `bordas_do_realizado` | Contador diagnóstico de realizado. `app/ponto/services/bordas_realizado.py:54-91` |

A equivalência dessas perguntas com o portão de cobrança precisa ser demonstrada individualmente. `app/docs/ADR/0004-piramide-dos-juizes-camada-aberta.md:24,47-52`

**(2) [nao medido].** Sondar o fallback no universo de motivos sem data, `simular_trabalhou` em memória e `bordas_do_realizado` nas parciais com período. Comparar realizado do juiz, ata e DiaPago. `app/chamados/services/disputa_emissao.py:367-384`, `app/ponto/services/veredito_celula.py:388-412`, `app/ponto/services/bordas_realizado.py:54-91`

**(3)** Já existem relatório de bordas e porta humana Resolver. `app/ponto/management/commands/bordas_realizado.py:25`, `app/ponto/services/veredito_celula.py:547-557`

**(4)** O fallback pertence à família PORTAO/PIRAMIDE. A simulação deve entrar na avaliação da FOLGA-TRABALHADA-RESOLVE e do calendário. `app/docs/BACKLOG.md:1165,2421`, `app/colaboradores/services/calendario.py:207-210`

**(5)** Uma volta de medida. Uma volta adicional por pergunta comprovadamente divergente, dentro da dona correspondente. Os quatro módulos acima são os candidatos. O contador de bordas é somente leitura. `app/ponto/services/bordas_realizado.py:13,54-91`, `CLAUDE.md:273-282`

## 5. COBPARC-FILA-V8-PARCIAL-DEMISSAO

**(0) Viva.** A obrigação de medir após pouso permanece registrada. `app/docs/BACKLOG.md:1011`

**(1) Parcialmente atendida.** O leitor considera lâmpada dispensada como fato na borda do vínculo. Cartório usa essa decisão sobre a ata da lavra atual. Existe teste para ausência de dia inteiro que preserva o abono. A classe específica de parcial sem batida e sem marco dispensado permanece [nao verificado]. `app/escala/services/leitor_celula.py:35-36,49-74,527-572`, `app/ponto/services/cartorio.py:1631-1636`, `app/escala/tests/test_cobparc8_vinculo_conta_a_dispensada.py:83-96`

**(2)** Em 01/11, outra revisão encontrou três demissões em competência aberta com perda de abono de 660, 440 e 720 minutos. A medida exclusiva desta parcial [nao medido]. `app/docs/RELATO-ARQUIVO.md:55086`

Sonda: selecionar dia de demissão com parcial aprovada, período cadastrado e nenhuma batida apurável. Separar ata com dispensa e sem dispensa. Comparar `grade_da_celula`, `por_dia_da_grade`, DiaPago e fechamento devido. `app/escala/services/leitor_celula.py:494-585`, `app/ponto/services/dia_pago.py:386-423`, `app/ponto/services/fechamento.py:654-679`

**(3)** Diferença em exportada cabe na Pauta DP. Caso de cálculo cabe na bateria V3, conforme resultado da medida. `app/docs/LEIS.md:127,138,160-161`, `CLAUDE.md:270-272`

**(4)** Encaixe com ORDEM-CADASTRO-CELULA pela borda do vínculo e regeneração. O50-CELULA-APOS-DESLIGAMENTO já fechou em 23/12 com lista ao DP, referente às células posteriores ao desligamento. `app/docs/BACKLOG.md:2232,1525`

**(5)** Uma volta de medida. Eventual cura envolveria `escala/utils.py`, `cartorio.py`, `leitor_celula.py` e leitores financeiros identificados. Alterar regra de vínculo ou gravado exportado exige `!`. `CLAUDE.md:193-205`

## 6. COBPARC-FILA-V8-VOCABULARIO

**(0) Viva.** `app/docs/BACKLOG.md:1012`

**(1) Risco confirmado no código.** `TipoAusencia.codigo` aceita `justificativa`. A grade usa esse código como valor de `dispensada`. O cartório usa a mesma palavra como marcador da justificativa, e `_justificado_lavrado` interpreta o marcador. Uma colisão pode calar o furo restante. `app/ponto/models.py:582`, `app/escala/utils.py:1376-1382`, `app/ponto/services/cartorio.py:857`, `app/escala/services/leitor_celula.py:134-145`, `app/ponto/supra_juiz.py:453-454`

**(2)** Zero tipos com esse código em 01/11. Colaboradores, dias e minutos atuais [nao medido]. `app/docs/BACKLOG.md:1012`

Sonda: consultar catálogo, ausências aprovadas, atas com `dispensada='justificativa'` e justificativas efetivamente aprovadas. Confrontar `_justificado_lavrado` e `classificar_dia`. `app/escala/services/leitor_celula.py:134-145`, `app/ponto/supra_juiz.py:255,453-454`

**(3) CADASTRO.** Validar o código reservado na porta existente `gravar_tipo_ausencia`. `app/ponto/services/ausencia.py:2027-2056`, `app/docs/LEIS.md:64`, `CLAUDE.md:270-272`

**(4)** Se houver atas contaminadas, a migração delas entra na dona da cobertura/PIRAMIDE. `app/docs/LEIS.md:97`, `app/docs/BACKLOG.md:2421`

**(5)** Uma volta proposta para validação na porta e respectivo selo. Sem motor, gravado exportado ou dados de escala/vínculo nesse escopo. `app/ponto/services/ausencia.py:2027-2056`, `CLAUDE.md:193-196`

## 7. COBPARC-FILA-V8-PARCIAL-JUSTIF

**(0) Viva, parada.** A construção anterior ficou interrompida. `app/docs/BACKLOG.md:1013`

**(1) Divergência presente.** O ramo de ausência parcial impede alcançar o `elif` da justificativa aprovada. O supra-juiz pode devolver `FURO_SEM_COBRANCA`. O efeito financeiro inclui a justificativa nos dias justificados e acumula os minutos da ausência parcial. `app/escala/utils.py:1337,1356-1391`, `app/ponto/supra_juiz.py:448-454`, `app/ponto/services/efeito_ausencia.py:40-64`

**(2) [nao medido].** Selecionar todos os dias com cobertura parcial e justificativa aprovada coincidentes. Comparar a cobertura por marco na grade viva, ata, classificação real e fechamento em memória. Medir colaboradores, dias, minutos de abono e falta e efeito no DSR por competência. `app/escala/services/leitor_celula.py:494`, `app/ponto/services/fechamento.py:654-679`

**(3) FATIA DE JUSTIFICATIVA-PAGA-O-PERIODO.** O corte separou a justificativa da obra COBPARC até existir pagamento do período. A lei posterior manda completar até o previsto. `app/docs/CORTES.md:608,614,693`, `app/docs/BACKLOG.md:2570`

**(4)** Depende do juiz autorizado `marcos_cobertos_por_justificativa`, cuja implementação efetiva na cópia ficou [nao verificado]. Deve ainda conferir o efeito da K1 sobre cobrança e incorporar o caso na V3-BATERIA. `app/docs/CORTES.md:598`, `app/docs/BACKLOG.md:2232,1779`, `app/docs/RELATO.md:10074`

**(5)** Uma volta de medida, seguida de uma volta proposta na dona. Arquivos candidatos `escala/utils.py`, `cartorio.py`, `leitor_celula.py`, `supra_juiz.py`, `efeito_ausencia.py` e `turnos.py`. A alternativa autorizada em 28/10 usa a porta do efeito de ausência. Alteração do motor exigiria `!` específico. `app/docs/CORTES.md:614`, `CLAUDE.md:193-196`

## 8. COBPARC-FILA-H10-PARCIAIS-09

**(0) Absorvida.** BACKFILL-UNICO recebeu expressamente esta linha em 02/11 e teve sua condição viva confirmada em 11/12. `app/docs/BACKLOG.md:1110`

**(1) Já preserva o horizonte.** A competência 09 fica na regra 1 e a versão 4 começa em 10. O fato novo tem caminho próprio. `app/ponto/services/cartorio.py:162-165,252-270,288-307,387-459`, `app/docs/LEIS.md:147`

**(2) Medida.** Em 02/11, 38 dias de 26 colaboradores, todos sem período. O ensaio com horizonte 09 produzia +15 `batida_ausente`, +56 perguntas e +12 disputas, estas sem competência discriminada. Minutos [nao medido]. `app/docs/RELATO-ARQUIVO.md:55114`, `app/docs/BACKLOG.md:1014`

Sonda: confrontar versão da ata, ausência parcial, fato novo, `julgar_celula(apply_=False)` e fechamento devido em memória. Separar motivo de cadastro, correção de fato e mudança exclusiva de regra. `app/ponto/services/cartorio.py:387-459,2423`, `app/ponto/services/fechamento.py:654-679`

**(3) FATIA DE BACKFILL-UNICO.** A lei já prevê uma lista com dono. `app/docs/BACKLOG.md:1110`, `app/docs/PROMPTS.md:1817`

**(4)** Depende dos limites de entrega da O121 e da cobrança da ORDEM-CADASTRO-CELULA. `app/docs/BACKLOG.md:1414,2232`

**(5)** Zero voltas independentes. O futuro backfill pode envolver `cartorio.py`, `fechamento.py`, REGEN e aviso ao DP. Gravado da 09 exige `!`. `app/docs/LEIS.md:147,161`, `CLAUDE.md:193-196`

## 9. COBPARC-FILA-H10-COL926

**(0) Absorvida.** Destino expresso em BACKFILL-UNICO. `app/docs/BACKLOG.md:1110`

**(1)** A fotografia de setembro permanece protegida pelo horizonte. A Pauta DP foi destinada à fila própria. Sua efetiva publicação [nao verificado]. `app/ponto/services/cartorio.py:162-165`, `app/docs/PROMPTS.md:1785,1809`

**(2) Medida.** Em 01/11, 15:17, na sombra, um colaborador e um dia da comp. 09, 03/09. Realizado 480 → 420 min, delta −60 min, intra +1h somente na rodada com bump. O juiz real atribuiu dono BATIDA. `app/docs/RELATO-ARQUIVO.md:55043-55044`

 Sonda: repetir `InsumosDoDono.dono` na classe BATIDA, com o caso de origem como controle, e comparar gravado, devido e Pauta existente. `app/ponto/management/commands/e6_oraculo.py:195-213`, `app/ponto/services/fechamento.py:654-679`

**(3) LISTA AO DP.** Existe `_pauta_da_competencia` para comunicação da diferença. `app/chamados/services/passivo_validado.py:168-219`, `app/docs/PROMPTS.md:1785`

**(4)** Mesma dona e dependências da H10-PARCIAIS-09. `app/docs/BACKLOG.md:1110,1414,2232`

**(5)** Zero voltas independentes. Conferir a lista existente. Qualquer retificação do gravado de setembro exige `!`. `app/docs/LEIS.md:161`, `CLAUDE.md:193-196`

## 10. PAREADOR-JANELA-ORFA

**(0) Absorvida na fonte.** A linha ainda aparece em fila. DIA-DA-BATIDA-JUIZ-UNICO tratou a instabilidade do dia da batida em função da janela. `app/docs/BACKLOG.md:1027`, `app/docs/RELATO.md:16155,16162,4262`

**(1) Já faz.** `turnos_do_colab` usa `_carregar_dias_das_batidas`, que julga o histórico antes de recortar a janela. `CargaDaJanela` usa o mesmo carregador. Existe teste de estabilidade para saídas órfãs e par de 24h10. `app/ponto/turnos.py:1864-1884,3154-3247,3367-3403`, `app/ponto/tests/test_dia_das_batidas_estavel_na_janela.py:51-77`

**(2) Medida da causa estrutural.** Em 26/11, comp. 11, 161 PKs de 27.775 em 87 colaboradores mudavam de dia, todos com deslocamento −1 na borda. Divergência específica do D4 e minutos [nao medido]. `app/docs/RELATO.md:16162`

Sonda: comparar `status_do_dia_lavrado` e `status_dos_dias_lavrados` com `CargaDaJanela`, congelando o instante. Conferir status, rótulo, fonte, motivos e minutos de `realizado_do_dia` de ambas as respostas. `app/ponto/status_dia.py:201-245,283-300`, `app/ponto/turnos.py:757-776,3367-3403`

**(3) JA FAZ.** Cabe confirmar paridade e dar baixa. `app/docs/LEIS.md:60,124`, `CLAUDE.md:260-272`

**(4)** Eventual divergência residual pertence à DIA ou à PIRAMIDE, conforme a pergunta responsável. `app/docs/BACKLOG.md:1943,2421`

**(5)** Zero voltas construtoras. Uma confirmação de leitura. `CLAUDE.md:273-282`

## 11. LENVIVOS-A6-ALARME

**(0) Viva.** O retratador pousou em 31/10. O A6 ficou expressamente como saldo. `app/docs/BACKLOG.md:1053-1054`, `app/docs/RELATO-ARQUIVO.md:54865-54870`

**(1) Ainda diverge.** O comando alimenta `classificar_dia` com `len(vivos)` e o alarme consome `COBRANCA_SEM_FURO`. O cartório usa `len(_protestam)`, e o retratador lê `_lavra_da_cobranca` via `pode_executar_csf`. Existe teste que demonstra a divergência entre classificação do comando e lavra. `app/ponto/management/commands/supra_juiz.py:193-227,243-254`, `app/ponto/services/cartorio.py:1739-1740,1765-1767`, `app/ponto/tests/test_lenvivos_retratador_le_a_lavra.py:106-111`

**(2) Medida.** Em 31/10, emp2 tinha dois dias-colaborador acusados e emp3 um. A sombra registrou três dias com mudança de decisão e zero chamados movidos. Colaboradores distintos, competência e minutos [nao medido]. `app/docs/BACKLOG.md:1054`, `app/docs/RELATO-ARQUIVO.md:54868`

Sonda mínima:

- `supra_juiz --empresa <id> --ini <inicio> --fim <fim> --dump`, em modo seco.
- Confrontar os acusados com `_lavra_da_cobranca`, `codigo_da_cobranca_indevida` e impedimentos do juiz.
- Contar falsos alarmes e omissões em ambos os sentidos, colaboradores, dias e minutos lavrados.

O modo seco e seus parâmetros estão em `app/ponto/management/commands/supra_juiz.py:8-21,52-65,193-234`, e a autoridade da lavra em `app/ponto/supra_juiz.py:633-694`.

**(3)** Cabe no próprio alarme A6. Os crons da competência anterior e corrente já existem. `app/config/crons.py:651,655`

**(4) FATIA DE PIRAMIDE-DOS-JUIZES.** Conferir a cobrança após K1, preservando a lavra como autoridade. `app/docs/LEIS.md:97`, `app/docs/ADR/0004-piramide-dos-juizes-camada-aberta.md:61-66`, `app/docs/PROMPTS.md:4297`

**(5)** Uma volta de medida e uma de leitor, dentro da dona se confirmada a violação. Arquivos candidatos `ponto/management/commands/supra_juiz.py` e seus testes. O escopo é diagnóstico existente. `CLAUDE.md:263-282`

## 12. EMIS-LEITORES-RESTANTES

**(0) Viva.** A precondição de pouso da COBERTURA-PARCIAL-UM-JUIZ foi satisfeita. `app/docs/BACKLOG.md:931,1091`, `app/docs/PROMPTS.md:1766`

**(1) Há três situações distintas.**

- `etiquetas_pela_celula` ainda exige `trabalha is True` na véspera de turno noturno. Pode recusar limbo. `app/ponto/services/flip_auto.py:218-227`
- A auditoria C5 procura contradição positiva entre folga cadastrada e célula de trabalho. GRADE-FOLGA-C5 já foi fechada em 11/12. `app/chamados/management/commands/auditar_invariantes_chamados.py:1543-1584`, `app/docs/BACKLOG.md:1133`
- `_marcos_faltantes` já trata a parcial pelo predicado compartilhado, mas conserva o portão composto do item 2. `app/chamados/services/declaracao_texto.py:110-133`

**

[truncado em 20000 de 25967 caracteres]

## 23/12 15:07 · sessao 38e0a21fd8a6 · - · - · origem=Ronald (tmux)

### COBPARC-PORTAO-PARCIAL-JUIZ-UNICO

0. Viva como saldo técnico. O item anterior de rótulo fechou, mas o portão ganhou registro próprio. `app/docs/BACKLOG.md:1005-1007`, `app/docs/PROMPTS.md:1811`.
1. O código já utiliza `ausencia_parcial_cobra_o_resto` como predicado compartilhado. Restam cinco portões compostos. `app/relatorios/furos.py:224`, `app/inteligencia/calculadores.py:52,149`, `app/escala/services/furos_diarios.py:45`, `app/chamados/services/declaracao_texto.py:120`. O juiz `dia_sem_trabalho` também considera `cel.trabalha is False`, uma condição ausente desses portões. `app/chamados/juizes.py:489-518`.
2. A sonda deve comparar `furos_por_dia`, `preenchimento_espelho`, `preenchimento_marcos`, `apurar_colab` e `_marcos_faltantes` com o juiz real, usando a ata e o atributo `trabalha`, por competência inteira e anterior. Contar pessoas, dias divergentes e minutos lavrados e devidos. `app/relatorios/furos.py:210-238`, `app/inteligencia/calculadores.py:11,115`, `app/escala/services/furos_diarios.py:18-57`, `app/chamados/services/declaracao_texto.py:87-144`, `app/ponto/services/fechamento.py:654-680`. **[nao medido]** para esses cinco portões. Em 20/12, a obra irmã mediu 52 dias parciais, zero omissão exigível, e fechou. `app/docs/RELATO.md:3311`.
3. A parcial sem período já tem lista ao DP, com 11 dias de oito pessoas em 20/12. `app/docs/RELATO.md:3311`.
4. FATIA DE PIRAMIDE-DOS-JUIZES se comprovada violação de composição na P4. Também coincide em parte com EMIS-LEITORES-RESTANTES e CENSO-V7. `app/docs/CORTES.md:928,970`, `app/docs/BACKLOG.md:1091`.
5. Teto proposto de uma volta de medida e uma de leitores, condicionada à prova. Arquivos dos cinco portões e `chamados/juizes.py`. Motor e gravado dispensáveis para a unificação. `CLAUDE.md:193-195,273-278`.

### COBPARC-FILA-MATERIALIZACAO

0. Viva, candidata ao complemento de PARCIAL-NA-PORTA. `app/docs/BACKLOG.md:1004,1009`, `app/docs/PROMPTS.md:1807`.
1. `_coberto_por_ausencia` ainda consulta cadastro, usando os juízes de ausência vencedora, dia inteiro e período. `app/chamados/services/materializacao.py:60-88`, `app/ponto/turnos.py:2631-2653,2807-2814`. A distinção entre ausência pendente que suspende cobrança e ausência aprovada que altera a folha é uma lei expressa. `app/ponto/turnos.py:2604-2613`. A L-061 exige leitura da lâmpada, portanto a composição deve preservar ambas as perguntas. `app/docs/LEIS.md:97`.
2. Comparar `_coberto_por_ausencia` com `parcial_so_lista`, ata lavrada e ausência vencedora para cobrança e folha. Separar a suspensão legítima por pendência dos casos de divergência aprovada após lavra, usando a mesma hora. Contar pessoas, dias, minutos e diferença de gravado/devido em leitura. `app/ponto/services/cartorio.py:428-459`, `app/ponto/services/fechamento.py:654-680`. **[nao medido]** para divergência específica.
3. Existe lista do admin, retenção identificada como `parcial_na_lista_do_admin`, e veto no reconciliador. `app/chamados/services/disputa_emissao.py:1021-1047`, `app/chamados/services/pergunta_no_app.py:193-201`, `app/chamados/reconciliador.py:1069-1112`. O veto de nascimento em `models.py:1227-1247` continua dedicado à régua.
4. FATIA DE PARCIAL-NA-PORTA, com dependência de ORDEM-CADASTRO-CELULA K1 caso altere cobrança de competência paga. `app/docs/BACKLOG.md:1004,2232`.
5. Proposta de uma volta de medida e uma de unificação. `materializacao.py`, `disputa_emissao.py`, `reconciliador.py`, `cartorio.py`, possivelmente `chamados/models.py`. Sem mexer diretamente no motor. Alteração do gravado exportado ou dado de vínculo exigiria `!`. `CLAUDE.md:193-195,273-278`.

### COBPARC-FILA-CENSO-V7

0. Viva como saldo parcialmente absorvido. A COBPARC-FUROS-LEITOR-PARCIAL fechou em 20/12. `app/docs/BACKLOG.md:938,1010`, `app/docs/RELATO.md:3311`.
1. Ainda há verificações estritas de `tipo_dia == trabalho` em `_data_furo_da_grade`, `simular_trabalhou`, `dia_perfeito` e `bordas_do_realizado`. `app/chamados/services/disputa_emissao.py:90`, `app/ponto/services/veredito_celula.py:412`, `app/ponto/services/simular_dia.py:13`, `app/ponto/services/bordas_realizado.py:74`. O primeiro é fallback de pergunta sem data, cuja emissão desiste caso ele não responda. `app/chamados/services/disputa_emissao.py:367-384`. Os demais respondem julgamento de simulação e diagnóstico de realizado, perguntas distintas.
2. Sonda com a função real de fallback, simulação em memória e `bordas_do_realizado`, nos dias de parcial com período. Contar pessoas/dias afetados e comparar realizado do juiz com minutos lavrados e do DiaPago. `app/ponto/services/simular_dia.py:5-24`, `app/ponto/services/bordas_realizado.py:54-91`. **[nao medido]**. O próprio registro da obra fechada aponta `_data_furo_da_grade` sem caso medido. `app/docs/BACKLOG.md:938`.
3. O comando de bordas já é saída diagnóstica somente leitura. `app/ponto/management/commands/bordas_realizado.py:25`, `app/ponto/services/bordas_realizado.py:13`. O Resolver é porta humana existente. `app/ponto/services/veredito_celula.py:547-557`.
4. A simulação depende de FOLGA-TRABALHADA-RESOLVE, que toca o Resolver, e do calendário. `app/docs/BACKLOG.md:1165`, `app/colaboradores/services/calendario.py:207-210`. O fallback de emissão é da família PORTAO/PIRAMIDE. Lei falta caso se pretenda fazer o Resolver produzir trabalho na parcial sem eliminar a dispensa. As candidatas L-061, L-089, COBERTURA-PARCIAL-PERIODO e FOLGA não especificam esse ato. `app/docs/LEIS.md:97,123`, `app/docs/CORTES.md:597`, `app/docs/BACKLOG.md:1165`.
5. Proposta de uma volta de censo por função e uma volta por pergunta comprovadamente divergente, dentro da obra dona. Os quatro arquivos acima. `bordas_do_realizado` apenas conta, sem escrever dinheiro. Alterar motor, gravado exportado ou vínculo é `!`. `app/ponto/services/bordas_realizado.py:54-91`, `CLAUDE.md:193-195`.

### COBPARC-FILA-V8-PARCIAL-DEMISSAO

0. Viva como obrigação de medir efeito após pouso. `app/docs/BACKLOG.md:1011`.
1. O vínculo atualmente considera lâmpada dispensada como fato na borda. `app/escala/services/leitor_celula.py:35-36,49-74`. Cartório aplica o juiz sobre a ata da lavra atual. `app/ponto/services/cartorio.py:1631-1636`. A parcial com marco dispensado pode aparecer como ausência, e o caso sem marco dispensado ou realizado fica sujeito à regra de fora de vínculo. `app/escala/services/leitor_celula.py:527-572`. Há teste da ausência de dia inteiro, cuja expectativa preserva o abono, atualmente não prova a classe parcial. `app/escala/tests/test_cobparc8_vinculo_conta_a_dispensada.py:83-96`.
2. Sonda nos dias de demissão com ausência parcial aprovada, período cadastrado e nenhuma batida apurável. Separar atas com dispensa e sem dispensa; chamar `grade_da_celula`, `por_dia_da_grade`, `recalcular_fechamento_mes(somente_leitura=True, calcular_devido=True, lavrar_dias_pagos=False)` e comparar DiaPago/TXT gravado por competência. `app/escala/services/leitor_celula.py:494-585`, `app/ponto/services/dia_pago.py:386-423`, `app/ponto/services/fechamento.py:654-680`. **[nao medido]** para parcial específica. Em 01/11 foram medidos três casos de perda de abono de demissão em outra revisão, 660, 440 e 720 minutos, em aberta. `app/docs/RELATO-ARQUIVO.md:55086`. O teste documenta a classe de atestado integral e a restauração do comportamento anterior. `app/escala/tests/test_cobparc8_vinculo_conta_a_dispensada.py:1-18`.
3. Para divergência exportada, Pauta DP com gravado e devido. `app/docs/LEIS.md:127,160-161`.
4. Depende de preservar a decisão da célula e a borda do vínculo. ORDEM-CADASTRO-CELULA é dona das operações de cadastro e regeneração. `app/docs/LEIS.md:71,97`, `app/docs/BACKLOG.md:2232`. Caso a medida encontre disputa entre cobertura parcial sem fato lavrado e exclusão por demissão, falta lei específica sobre essa borda, candidatas L-020, L-061, L-089 e corte de cobertura parcial. `app/docs/LEIS.md:71,97,123`, `app/docs/CORTES.md:597`.
5. Proposta de uma volta de sonda, caso na V3-BATERIA se confirmado e abaixo do limiar. Qualquer nova regra de vínculo exige `!`; se houver ajuste de código, os sítios seriam `escala/utils.py`, `cartorio.py`, `leitor_celula.py` e leitores do dinheiro identificados pela medida. `CLAUDE.md:193-205,261-279`.

| Obra | Viva | Saída sugerida | Medida | Próximo passo |
|---|---|---|---|---|
| PORTAO | Sim | FATIA DE PIRAMIDE-DOS-JUIZES | [nao medido] | Provar diferença dos cinco leitores, CORTES:970 |
| MATERIALIZACAO | Sim | FATIA DE PARCIAL-NA-PORTA | [nao medido] | Comparar decisões de cobrança/folha/ata, BACKLOG:1004 |
| CENSO-V7 | Sim | FATIA DE FOLGA-TRABALHADA-RESOLVE e P4 | [nao medido] | Medir perguntas distintas; BACKLOG:938,1165 |
| PARCIAL-DEMISSAO | Sim | JA FAZ para ramo com dispensa; saldo de sonda | [nao medido] | Medir partial com e sem dispensa; leitor_celula.py:67-71 |

Nenhuma dessas quatro entradas contém prova atual de dinheiro errado exportado. [nao verificado]

## 23/12 15:07 · sessao 716c81315dcc · - · - · origem=Ronald (tmux)

### COBPARC-FILA-V8-VOCABULARIO

- **(0) Viva.** Registrada em `app/docs/BACKLOG.md:1012`.
- **(1) Risco presente.** O cadastro aceita o código `justificativa`, que coincide com o marcador utilizado pelo cartório. Uma ausência parcial poderia fazer o leitor identificar uma justificativa inexistente e calar o furo restante. `app/ponto/models.py:582`, `app/ponto/views_tipos_ausencia.py:87`, `app/escala/utils.py:1376`, `app/ponto/services/cartorio.py:857`, `app/escala/services/leitor_celula.py:134`, `app/ponto/supra_juiz.py:453`.
- **(2)** Em 01/11 havia zero tipos com esse código. Colabs, dias e minutos atuais [nao medido]. Sonda por catálogo, ausências aprovadas, atas com esse marcador e justificativas efetivamente aprovadas. Comparar `_justificado_lavrado` e `classificar_dia`, agrupando por competência. `app/docs/BACKLOG.md:1012`, `app/ponto/janelas.py:72`.
- **(3) CADASTRO.** Validação do código reservado em `gravar_tipo_ausencia`, conforme ENTRADA item 3 e L-006. `app/ponto/services/ausencia.py:2027`, `CLAUDE.md:270`, `app/docs/LEIS.md:64`.
- **(4)** Se aparecer acervo contaminado por esse código, a correção da ata precisa acompanhar a dona da cobertura, pela L-061 e pela PIRAMIDE. `app/docs/LEIS.md:97`, `app/docs/BACKLOG.md:2421`.
- **(5)** Uma volta proposta na porta existente e seu teste. Sem intervenção no motor, gravado exportado, dado de escala ou vínculo. `app/ponto/services/ausencia.py:2027`, `CLAUDE.md:193`.

### COBPARC-FILA-V8-PARCIAL-JUSTIF

- **(0) Viva, parada.** `app/docs/BACKLOG.md:1013`.
- **(1) Ainda diverge.** O ramo de ausência parcial impede que o `elif` da justificativa aprovada marque o dia. O supra-juiz continua podendo devolver `FURO_SEM_COBRANCA`. O efeito financeiro simultaneamente inclui a justificativa em dias justificados e soma minutos da ausência parcial. `app/escala/utils.py:1337`, `app/escala/utils.py:1386`, `app/ponto/supra_juiz.py:448`, `app/ponto/services/efeito_ausencia.py:40`.
- **(2)** [nao medido]. Sonda por cobertura parcial e justificativa aprovada coincidentes. Comparar grade viva, ata, resultado de `classificar_dia` e fechamento devido em memória. Contar dias, colabs, diferença em minutos, abono, falta e DSR por competência. `app/escala/services/leitor_celula.py:494`, `app/ponto/services/fechamento.py:654`.
- **(3) FATIA DE JUSTIFICATIVA-PAGA-O-PERIODO.** O corte exige que justificativa cubra o marco e que o pagamento do período acompanhe a cobertura. Retorno de cobrança por mudança de regra segue lista administrativa. `app/docs/CORTES.md:597`, `app/docs/CORTES.md:608`, `app/docs/CORTES.md:693`, `app/docs/BACKLOG.md:2570`.
- **(4)** Depende também da cobrança em ORDEM-CADASTRO-CELULA. O juiz `marcos_cobertos_por_justificativa` foi autorizado, sua implementação no hash [nao verificado]. `app/docs/BACKLOG.md:2232`, `app/docs/CORTES.md:598`, `app/docs/PROMPTS.md:4297`.
- **(5)** Uma volta proposta dentro da dona, após medir. Arquivos candidatos são `escala/utils.py`, `ponto/services/cartorio.py`, `escala/services/leitor_celula.py`, `ponto/supra_juiz.py`, `ponto/services/efeito_ausencia.py`, `ponto/turnos.py` e respectivos testes. A intervenção no motor ou gravado exportado exige `!`. `app/docs/CORTES.md:614`, `CLAUDE.md:193`.

### COBPARC-FILA-H10-PARCIAIS-09

- **(0) Absorvida** em BACKFILL-UNICO. `app/docs/BACKLOG.md:1110`.
- **(1) Já preserva o horizonte.** Competência 09 segue regra 1. A versão 4 começa na 10. Regra nova sem fato novo preserva a fotografia e encaminha a cobrança parcial à lista. `app/ponto/services/cartorio.py:162`, `app/ponto/services/cartorio.py:288`, `app/ponto/services/cartorio.py:429`, `app/docs/LEIS.md:147`.
- **(2)** Medida de 02/11 01:34, 38 parciais registradas, +15 `batida_ausente`, +56 perguntas na 09 e +12 disputas sem competência discriminada no cenário de horizonte 09. FM09 intacto. Colabs distintos, dias e minutos [nao medido]. Sonda `julgar_celula(apply_=False)` e fechamento em memória com `calcular_devido=True`, confrontando fotografia e fato novo. `app/ponto/services/cartorio.py:252`, `app/ponto/services/cartorio.py:2423`, `app/ponto/services/fechamento.py:654`.
- **(3)** FATIA DE BACKFILL-UNICO, pela lista existente. `app/docs/BACKLOG.md:1110`.
- **(4)** Depende das portas de entrega e cobrança modificadas por O121 e ORDEM-CADASTRO-CELULA. `app/docs/BACKLOG.md:1414`, `app/docs/BACKLOG.md:2232`.
- **(5)** Zero voltas próprias agora. Futuro backfill por `cartorio.py`, `fechamento.py`, porta REGEN e aviso ao DP, conforme desenho da dona. Alterar gravado da 09 exige `!`. `app/docs/LEIS.md:161`, `CLAUDE.md:193`.

Lei falta exclusivamente para o aviso da divergência histórica sem fato novo no BACKFILL, pergunta expressa na dona. L-124 determina alcance, L-113/L-092 determinam os avisos de mudança efetiva da exportada e L-099 determina o dono. `app/docs/BACKLOG.md:1110`, `app/docs/LEIS.md:147`, `app/docs/LEIS.md:160`, `app/docs/LEIS.md:127`, `app/docs/LEIS.md:124`.

### COBPARC-FILA-H10-COL926

- **(0) Absorvida** em BACKFILL-UNICO. `app/docs/BACKLOG.md:1110`.
- **(1)** A fotografia de setembro permanece protegida pela regra 1 e pela guarda do gravado. `app/ponto/services/cartorio.py:162`, `app/docs/LEIS.md:161`.
- **(2)** Medição de 01/11 15:17, 1 colab, 1 dia, 03/09, realizado 480→420 (-60 min), intra +1h somente na rodada com bump, dono BATIDA. `app/docs/RELATO-ARQUIVO.md:55043`. Sonda relê `InsumosDoDono.dono`, aplicado à classe abrangente, e compara gravado e devido em memória. `app/ponto/management/commands/e6_oraculo.py:195`, `app/ponto/services/fechamento.py:654`.
- **(3) LISTA AO DP**, dentro de BACKFILL-UNICO. A Pauta existente recebe os dois valores. Entrega efetiva [nao verificado]. `app/chamados/services/passivo_validado.py:168`, `app/docs/PROMPTS.md:1785`, `app/docs/PROMPTS.md:1809`.
- **(4)** Depende da mesma dona e das portas O121 e ORDEM-CADASTRO-CELULA. `app/docs/BACKLOG.md:1110`, `app/docs/BACKLOG.md:1414`, `app/docs/BACKLOG.md:2232`.
- **(5)** Zero voltas próprias. Uma retificação do gravado 09 exigiria `!`. `CLAUDE.md:193`, `app/docs/LEIS.md:161`.

| Obra | Viva | Saída | Medida | Próximo passo |
|---|---|---|---|---|
| V8-VOCABULARIO | Sim | CADASTRO | 0 tipos em 01/11, resto [nao medido] | Validar código na porta (`BACKLOG:1012`) |
| V8-PARCIAL-JUSTIF | Sim | FATIA DE JUSTIFICATIVA-PAGA-O-PERIODO | [nao medido] | Sonda da coincidência de cobertura (`BACKLOG:2570`) |
| H10-PARCIAIS-09 | Não | FATIA DE BACKFILL-UNICO | 38 parciais em 02/11 | Preservar horizonte e medir na dona (`BACKLOG:1110`) |
| H10-COL926 | Não | LISTA AO DP | -60 min, 1 dia, 1 colab, BATIDA 01/11 | Conferir pago/devido e Pauta na dona (`RELATO-ARQUIVO:55043`, `BACKLOG:1110`) |

As duas H10 compartilham a mesma pergunta de alcance da regra e fato novo. O caso col926 já tem dono BATIDA e saída nominal. `app/docs/BACKLOG.md:1110`, `app/docs/RELATO-ARQUIVO.md:55043`.

## 23/12 15:07 · sessao 2603a744d370 · - · - · origem=Ronald (tmux)

### E4-7-D4-ABERTO-SEM-TURNO

0. **Registrada nominalmente, absorvida pelo desenho da E4-CALENDARIO-L1.** O complemento de 01/11 distinguiu os rótulos de andamento e turno aberto. Pouso em 03/11, 01:50. `app/docs/BACKLOG.md:994,1025`; `app/docs/PROMPTS.md:1776`; `app/docs/RELATO-ARQUIVO.md:48021`.
1. **Já faz certo para a classe prevista pela lei.** D4 responde o status do dia, enquanto o painel responde presença naquele instante. Um dia em andamento com pares fechados é `aberto`, com rótulo próprio. O painel consulta D4 somente após o encerramento do dia. `app/core/juizes.py:207,219`; `app/ponto/status_dia.py:53-56,283-295`; `app/core/services/painel_op.py:285-310`. Os testes cobrem turno aberto e par fechado antes do fim previsto. `app/ponto/tests/test_e4cal_l1_d4_natureza.py:154-172`.
2. Em 31/10, às 10h, eram 171 dos 325 classificados como encerrados, no universo de 531 ativos. A contagem antecede o complemento. Minutos e distribuição atual [nao medido]. `app/docs/RELATO-ARQUIVO.md:48143`. Sonda mínima por competência da empresa, no mesmo instante, chamando `status_do_dia_lavrado`, `turno_aberto_de` e `dias_encerrados(motivos=True)`. Estratificar pelo motivo e pelo rótulo real. Medir colabs distintos, dias e minutos com `realizado_do_dia`, separando andamento legítimo de eventual turno sem saída com presença nula. `app/ponto/status_dia.py:201-219,283-295`; `app/ponto/turnos.py:757-776,2099-2149,2332-2356`; `app/folha/export.py:47`.
3. **JA FAZ**, com ressonda antes da baixa. Eventual divergência residual entre os pareamentos de presença e histórico pode exigir cura estrutural. `app/ponto/turnos.py:2245-2328,3154-3247`; `app/docs/LEIS.md:124`.
4. Caso residual pertence à autoridade do turno da DIA ou ao lote de violações comprovadas da PIRAMIDE. `app/docs/BACKLOG.md:1943,2421`; `app/docs/CORTES.md:970`. A classe corrigida dispensa construção nova. `CLAUDE.md:273-280`.
5. Zero volta construtora. Sonda apenas de leitura. Se aparecer resíduo, situar na dona e propor apetite próprio, sem escrita de motor, competência exportada, escala ou vínculo. `CLAUDE.md:193-196,263-282`.

### PAREADOR-JANELA-ORFA

0. **Fila nominal, causa absorvida pela DIA-DA-BATIDA-JUIZ-UNICO.** A obra posterior tratou expressamente a instabilidade do dia da batida em função da janela, incluindo saída órfã. `app/docs/BACKLOG.md:1027`; `app/docs/RELATO.md:16155,16162,16169,4262`.
1. O caminho atual de `turnos_do_colab` julga o histórico apurável antes de recortar a resposta pela janela. `CargaDaJanela` chama o mesmo carregador, com corte temporal comum. `app/ponto/turnos.py:1864-1884,3154-3247,3367-3403`. Há teste da série de saídas órfãs e do par de 24h10 sem marcos. `app/ponto/tests/test_dia_das_batidas_estavel_na_janela.py:51-77`. A paridade de D4 em toda a frota atual permanece [nao verificado].
2. Em 26/11, a medida da DIA na comp 11 encontrou 161 PKs de 27.775, 87 colabs, cuja atribuição de dia mudava entre janela mensal e estreita. Todos tinham deslocamento −1 na borda da competência. `app/docs/RELATO.md:16162`. Essa é medida do juiz do dia da batida. A contagem específica de divergências D4/minutos é [nao medido]. Sonda mínima: `status_do_dia_lavrado(c,d,agora=t)` versus `status_dos_dias_lavrados(pares,agora=t,carga=CargaDaJanela(...))` por competência da empresa, comparando status, rótulo, fonte, motivos e assinaturas de turnos. Medir minutos com `realizado_do_dia` alimentado pelos turnos de cada forma, preservando `None` como ausência de turno. `app/ponto/status_dia.py:201-245,283-300`; `app/ponto/turnos.py:757-776,3367-3403`; `app/folha/export.py:47`.
3. **JA FAZ**, com baixa após ressonda. Lei aplicável L-002 e L-099. Caso residual comprovado vai à dona e à bateria. `app/docs/LEIS.md:60,124`; `CLAUDE.md:270-280`.
4. A DIA já incorporou a correção da fonte. Eventual violação ainda existente entra como fatia dela ou da PIRAMIDE, conforme a pergunta comprovadamente divergente. `app/docs/RELATO.md:16162,4262`; `app/docs/BACKLOG.md:1943,2421`; `app/docs/CORTES.md:970`.
5. Zero volta construtora proposta, apenas confirmação de paridade. Qualquer alteração futura dependerá do resultado dessa medição. Alterar gravado exportado, motor ou dado de escala/vínculo exige `!`. `CLAUDE.md:193-196,263-282`.

| Obra | Viva | Saída | Medida | Próximo passo |
|---|---|---|---|---|
| E4-7-D4-ABERTO-SEM-TURNO | Não, classe absorvida | JA FAZ | 171, 31/10; minutos [nao medido] (`app/docs/RELATO-ARQUIVO.md:48143`) | Resson​dar por motivo e rótulo, fechar entrada (`app/ponto/status_dia.py:283-295`) |
| PAREADOR-JANELA-ORFA | Não, causa absorvida | JA FAZ | DIA: 87 colabs, 161 PKs, 26/11; D4/minutos [nao medido] (`app/docs/RELATO.md:16162`) | Confirmar paridade D4 pela carga histórica, fechar entrada (`app/ponto/turnos.py:3154-3247`) |

Nenhum arquivo alterado.

## 23/12 15:03 · sessao ce86e361443a · ESMERIL-DA-FABRICA · verificador · origem=Code

RESUMO: verde | proximo: registrar o aval e fechar o contrato de instrumento antes de construir | onde: .claude/skills/fila-e-dossie/SKILL.md:36

## 1. Conferência contra os cortes e leis

**O aval é compatível com a construção do registro redesenhado, dentro do escopo escolhido por Ronald.** `x_1_aval.txt:1`, `x_2_pergunta.txt:1`.

- **Moratória:** a autorização antiga era expressamente limitada: “excecao a moratoria de ferramenta so para esta fatia” (`app/docs/CORTES.md:821`). Sua extensão alcançava a fatia b por ser “a segunda parte do mesmo registro” (`app/docs/CORTES.md:1350`).
- **Encerramento confirmado:** “23/12 11:54 fatia a (registro unico de tentativas) ENCERRADA sem pouso [...] fatia b nao abre” (`app/docs/BACKLOG.md:3018`). Os três laudos somaram 22 bloqueios (`app/docs/RELATO.md:1596-1598`).
- **Autorização atual:** Ronald respondeu diretamente ao PAREI escolhendo a alternativa de redesenhar e incorporando seu teto, casos e pronto. Interpreto essa resposta como autorização específica posterior ao encerramento, suficiente para este redesenho. `x_1_aval.txt:1`, `x_2_pergunta.txt:1`, `.claude/skills/paradas-e-avais/SKILL.md:35-39`.
- A autorização atual altera o antigo pronto de registrar todos os jobs, medir suas causas e migrar um leitor. Altera também a necessidade da fatia b. `app/docs/CORTES.md:821`, `app/docs/CORTES.md:1351-1353`, `x_3_redesenho.md:226-244`.
- A extinção geral da moratória de ferramenta permanece [nao verificado]. Sua condição original consta em `app/docs/PROMPTS.md:3870`, item (2).

**O CONTRATO-DE-INSTRUMENTO continua obrigatório.** O trecho decisivo é:

> instrumento, hook, wrapper, cron ou regra de pista novos so depois de CONTRATO de 5 linhas no RELATO (quem chama, quem espera, falha/limite, medida, quem desliga), mandado UMA vez ao Codex.

`.claude/skills/fila-e-dossie/SKILL.md:36`.

O desenho fornece matéria para esse contrato em `x_3_redesenho.md:180-196,232-235,264`. A identidade do chamador durante a semana, a responsabilidade pela espera e quem desliga ainda precisam ser fechadas. O registro desse contrato no RELATO é [nao verificado].

O pronto de uma semana é compatível com a exigência de “PRIMEIRO EFEITO REAL medido em producao”. `.claude/skills/raias-e-pouso/SKILL.md:68-73`.

## 2. ENTRADA-DE-OBRA

| Pergunta | Resposta |
|---|---|
| **1. Já faz ou é produção?** | Em parte. O systemd supervisiona, mas perde a unidade verde e não fornece registro durável da tentativa. `CLAUDE.md:259-261`, `x_3_redesenho.md:62-74`. | [nao verificado]
| **2. Quanto afeta?** | Instrumento da esteira. Dos 60 bloqueios, 27 desaparecem pelo desenho, 17 ficam e 16 saem por escopo. Benefício futuro depende do orquestrador. Colabs, dias e minutos por competência [nao verificado]. `CLAUDE.md:262-268`, `x_3_redesenho.md:9-11`. |
| **3. Cabe em saída existente?** | A supervisão cabe no systemd existente. A persistência da identidade e do término permanece descoberta. `CLAUDE.md:269-271`, `x_3_redesenho.md:62-74`. |
| **4. Depende de juiz em obra?** | Não pelo escopo escrito. As portas permanecem intactas e a política dos juízes permanece onde está. `CLAUDE.md:272-275`, `x_3_redesenho.md:180,245`. |
| **5. Apetite?** | Sim. Duas voltas, 200 linhas de código e 250 de teste. `CLAUDE.md:276-281`, `x_3_redesenho.md:232`. | [nao verificado]

## 3. Pétrea, mão única e responsáveis

O arquivo novo em `bin/` fica fora da lista pétrea fechada, desde que seja realmente um arquivo independente. O trecho decisivo é:

```python
if p in FECHADA: return True
return p.startswith("bin/tests/") and any(_NOME_RE.search(t) for t in ler(p))
```

`bin/codex_pergunta.sh:348-350`.

Um selo novo que nomeie exclusivamente esse supervisor também fica fora da pétrea. O reconhecimento considera nomes dos arquivos e módulos da lista no texto do selo. `bin/codex_pergunta.sh:345-350`.

**A classificação esperada é mão dupla por caminho**, ressalvados os nomes definitivos dos arquivos e a leitura do diff. `bin/mao_unica.py:233-292`. O conteúdo definitivo é [nao verificado].

- **Construtor:** Codex, em cópia própria, incluindo código e teste. `CLAUDE.md:329-332`. [nao verificado]
- **Leitura final:** opus, pois há concorrência entre supervisor, unidade e gancho de fim. `CLAUDE.md:176-178`, `x_3_redesenho.md:186-189`.
- **Merge:** exige `APROVA-DIFF` mesmo para `bin/` comum. `.claude/skills/codex-e-agentes/SKILL.md:28-32`, `bin/disjuntor.py:2576,2600-2604`.

## 4. Casos, teto, encerramento e pronto

Os oito casos estão escritos literalmente na mesma linha.

| Nº | Caso vermelho | Fonte |
|---|---|---|
| 1 | `TERM` | `x_3_redesenho.md:233` |
| 2 | `systemctl stop` | `x_3_redesenho.md:233` |
| 3 | unidade que não existe | `x_3_redesenho.md:233` |
| 4 | ainda rodando | `x_3_redesenho.md:233` |
| 5 | pasta inexistente | `x_3_redesenho.md:233` |
| 6 | porta que devolve 75 | `x_3_redesenho.md:233` |
| 7 | quem espera morto por KILL | `x_3_redesenho.md:233` |
| 8 | tempo estourado com o principal já em 0 | `x_3_redesenho.md:233` |

**Teto** (`x_3_redesenho.md:232`)

> **2 voltas:** construir e uma correção. Até 200 linhas de código e 250 de teste (a cópia tem 868 e 1.196). [nao verificado]

**Encerramento** (`x_3_redesenho.md:234`)

> **Encerra sem nova pergunta** se um verificador achar qualquer verde falso, ou se passar do tamanho. [nao verificado]

**Pronto** (`x_3_redesenho.md:235`)

> **Pronto:** os casos verdes, e uma semana de uma porta só (sugiro a volta) em que cada "abriu" tem "fechou" ou sai como "sem fim".

As quatro cláusulas são compatíveis. A volta de correção cabe para defeitos que não constituam verde falso. O teto impede uma terceira volta. `x_3_redesenho.md:232-235`. [nao verificado]

### Fila de definições técnicas

- Os oito casos têm nomes, mas faltam os resultados esperados completos. Em particular, 75 é “sem vez”, fora da contagem dos vermelhos, e a morte do esperador permite que o trabalho termine posteriormente em verde legítimo. `x_3_redesenho.md:30,189-191,206,233`. [nao verificado]
- A lista dos casos positivos ainda precisa ser explicitada. `x_3_redesenho.md:235`.
- Faltam formato das linhas, tipos permitidos, nomes dos arquivos, campos obrigatórios e comportamento da escrita concorrente. `x_3_redesenho.md:180-189,204,209`.
- Falta definir o código devolvido ao chamador quando há sinal, parada, timeout ou ausência de fechamento comprovado. `x_3_redesenho.md:183,191-194`.
- Conteúdo recebido pelo `ExecStopPost`, morte de descendentes e timeout depois de o principal sair 0 permanecem [nao verificado]. `x_3_redesenho.md:194,251,290`.
- A garantia de ausência de argumento sensível no diário permanece [nao verificado]. `x_3_redesenho.md:140,181,208`.

## 5. Leitores existentes

**Nenhuma porta existente passa a ler o registro nesta etapa.** O desenho determina literalmente:

> O `r.rc` continua sendo o que a esteira lê. Até a etapa dos leitores, nenhuma porta pode ler o registro novo.

`x_3_redesenho.md:252`.

O orquestrador espera a semana do pronto. A migração dos leitores existentes acontece depois dele ou junto dele. `x_3_redesenho.md:242-244`.

**Limites da conferência:** as referências aos anexos contam a partir da primeira linha de seu conteúdo. A identidade Git da cópia e os resultados das provas em execução permanecem [nao verificado].

## 23/12 14:53 · sessao f5916f1f1289 · JUSTIFICATIVA-PAGA-O-PERIODO · leitura · origem=Code

RESUMO: achado | proximo: lista ao DP dos descontos e casos na V3-BATERIA | onde: app/ponto/services/dia_pago.py:408-421
SAIDA: lista ao DP | pessoas com desconto: 20 | minutos: 1886

## 1. Impacto financeiro da divergência

A contagem confere, considerando o arredondamento dos minutos de desconto por dia. As referências aos anexos abaixo numeram as linhas do conteúdo fornecido.

| Medida | Comp. 10 | Comp. 11 |
|---|---:|---:|
| Dias divergentes no x_2 | 141 | 30 |
| Dias divergentes visíveis no x_3 | 141 | 29 |
| Pessoas divergentes no x_2 | 83 | 25 |
| Dias divergentes com desconto | 24 | 3 |
| Pessoas com desconto | 17 | 3 |
| Desconto na sombra, minutos exatos | 1.758,29 | 128,71 |
| Desconto arredondado por dia | 1.757 | 129 |
| Desconto na lavratura, minutos exatos | 1.645,11 | 128,71 |
| Dias divergentes sem desconto, confirmados | 117 | 26 |

Fontes: `x_2_soma.txt:1-42`, `x_3_dias.txt:1-381`.

São **20 pessoas distintas, 27 dias e 1.887 minutos exatos** de desconto na sombra. A segunda linha deste relatório usa a medida da sessão, arredondada individualmente por dia. (`x_3_dias.txt:1-381`)

A diferença de novembro corresponde a um dia, uma pessoa e 660 minutos de abono faltante. O x_3 contém uma linha DSR de col1004, mas a identidade do dia omitido permanece [nao verificado]. (`x_2_soma.txt:25-36`, `x_3_dias.txt:110`)

### O que muda para a pessoa

| Efeito | Conclusão | Fonte |
|---|---|---|
| Rubrica 8069 | Soma atraso e saída antecipada. Há 26 dias divergentes com esses descontos. | `app/folha/export.py:453-475` |
| Rubrica 8792 | Uma falta decidida de 528 minutos, col507 em 02/10. A exportação expressa a falta em dias. | `app/folha/export.py:125-143,215-220` |
| DSR | Zero furo do motor nas datas justificadas. A proteção já funciona por esse caminho. | `app/ponto/motor_calculo_v2.py:3023-3050,3918-3924` |
| HE | O abono faltante não integra diretamente a rubrica de HE. O efeito individual sobre HE permanece [nao verificado]. | `app/folha/export.py:453-475,845-857` |
| Espelho, fechamento e prontidão | O abono faltante altera os totais apresentados e a cobertura do previsto. | `app/ponto/services/fechamento.py:1338-1342`, `app/folha/export.py:1250-1258` |

### Lista dos dias com desconto

Minutos apurados na sombra, por dia, com datas de 2026.

| Comp. | Pessoa | Dia e minutos | Rubrica | Fonte |
|---|---|---|---|---|
| 10 | col055 | 27/09 — 176,16 | 8069 | `x_3_dias.txt:304` |
| 10 | col224 | 11/10 — 14,60 | 8069 | `x_3_dias.txt:15` |
| 10 | col358 | 30/09 — 1,24 | 8069 | `x_3_dias.txt:241` |
| 10 | col373 | 16/10 — 113,49 | 8069 | `x_3_dias.txt:137` |
| 10 | col428 | 25/09 — 71,93 | 8069 | `x_3_dias.txt:34` |
| 10 | col451 | 01/10 — 15,03 | 8069 | `x_3_dias.txt:326` |
| 10 | col507 | 02/10 — 528 | 8792 | `x_3_dias.txt:331` |
| 10 | col564 | 23/09 — 162,89; 01/10 — 20,06; 10/10 — 18,15 | 8069 | `x_3_dias.txt:44,46,49` |
| 10 | col634 | 12/10 — 18,63 | 8069 | `x_3_dias.txt:264` |
| 10 | col736 | 26/09 — 56,49; 03/10 — 29,34; 10/10 — 18,45 | 8069 | `x_3_dias.txt:60-62` |
| 10 | col741 | 30/09 — 17,47 | 8069 | `x_3_dias.txt:155` |
| 10 | col826 | 10/10 — 22,84 | 8069 | `x_3_dias.txt:271` |
| 10 | col836 | 03/10 — 45,07; 10/10 — 34,80 | 8069 | `x_3_dias.txt:77-78` |
| 10 | col869 | 22/09 — 30,89 | 8069 | `x_3_dias.txt:177` |
| 10 | col922 | 01/10 — 10,53 | 8069 | `x_3_dias.txt:284` |
| 10 | col961 | 26/09 — 199,39; 29/09 — 89,08; 10/10 — 57,87 | 8069 | `x_3_dias.txt:201-204` |
| 10 | col967 | 09/10 — 5,89 | 8069 | `x_3_dias.txt:378` |
| 11 | col334 | 24/10 — 15,18 | 8069 | `x_3_dias.txt:238` |
| 11 | col788 | 27/10 — 26,54 | 8069 | `x_3_dias.txt:69` |
| 11 | col996 | 25/10 — 86,99 | 8069 | `x_3_dias.txt:108` |

Duas diferenças entre sombra e lavratura explicam os 113,18 minutos adicionais de outubro.

- col564, 23/09. Sombra 162,89, lavrado 109,71. (`x_3_dias.txt:44`)
- col373, 16/10. Sombra 113,49, lavrado 53,49. (`x_3_dias.txt:137`)

### Abono faltante sem desconto

- **Comp. 10:** 117 dias, com 36.421 minutos de abono faltante.
- **Comp. 11:** 26 dias visíveis, com 10.711 minutos de abono faltante. Pelo agregado, são 27 dias e 11.371 minutos.

Esses dias apresentam falta, atraso e saída antecipada zerados. O efeito comprovado está nos totais de abono, espelho e prontidão. (`x_2_soma.txt:1-42`, `x_3_dias.txt:1-381`, `app/folha/export.py:1250-1258`)

**Importante:** a coexistência de desconto e abono faltante ainda não demonstra quanto do desconto seria eliminado pela cura. As rubricas possuem cálculos próprios. (`app/folha/export.py:125-143,453-475`)

## 2. A regra vigente

O corte JUSTIFICATIVA-COMPLETA-ATE-O-PREVISTO de 14/11 determina literalmente:

> a justificativa aprovada paga o que FALTA para o trabalhado do dia chegar ao previsto, nunca mais que isso e nunca negativo; todo trabalho do dia entra na soma, inclusive turno curto anterior; o que passar do previsto NAO e pago pela justificativa, vai para a lista do admin como hora alem do turno (porta da HE). Nenhum dia vira falta nem perde DSR por causa desta regra. Esqueci_saida aprovada sem saida informada segue a mesma conta. O motor e o periodos_justificados leem o MESMO juiz: um numero so.

`app/docs/CORTES.md:693`

O aval posterior confirma:

> JUSTIFICATIVA paga max(0, previsto - trabalhado) e nada alem, excedente sem porta nova

`app/docs/PROMPTS.md:2312`

O aval COBERTURA-ABONO-DO-PERIODO já havia determinado:

> NAO pousa enquanto nao houver quem pague o periodo

E exige DIFF de frota publicado antes da pergunta do motor. (`app/docs/CORTES.md:608`, `app/docs/LEIS.md:371,442`)

### Compatibilidade com as demais regras

| Regra | Conclusão |
|---|---|
| L-032 | Compatível. O intervalo cadastrado sai da jornada. A conta do abono usa o previsto e o realizado apurados respeitando essa regra. (`app/docs/LEIS.md:82`, `app/docs/CORTES.md:811`) |
| Célula soberana | Compatível. O previsto e o realizado devem vir da autoridade do dia, preservando o DNA congelado e o número único. (`app/docs/LEIS.md:60,71`) |
| Informar a hora | Compatível. O formulário pede literalmente “Informe o horário mais próximo do real”. Quando informada e vinculada à entrada, a saída pode ser materializada. Para a justificativa já aprovada sem hora informada, vale expressamente o corte de 14/11. (`app/templates/ponto/justificativa_form.html:60-63`, `app/ponto/services/justificativa.py:385-455`, `app/docs/CORTES.md:693`) |

A classe específica de `esqueci_saida` sem batida casada ao marco pertence à lista de cadastro do admin. A identificação dessa classe em cada dia da sonda permanece [nao verificado]. (`app/docs/CORTES.md:614`)

## 3. ENTRADA-DE-OBRA

| Pergunta | Veredito |
|---|---|
| **(1) Já faz ou é cadastro?** | **ESTRUTURA.** A justificativa conserva o tipo `trabalho`, enquanto o mapa financeiro exige `ausencia` para abonar. Cadastro e decisões particulares precisam de tratamento próprio. (`app/escala/utils.py:1386-1391`, `app/ponto/services/dia_pago.py:408-421`) |
| **(2) Quanto afeta?** | 17 pessoas em outubro, três em novembro, pelos descontos medidos na função real. A devolução efetivamente devida permanece [nao verificado]. (`x_3_dias.txt:1-381`, `CLAUDE.md:263-269`) |
| **(3) Cabe em saída existente?** | **Sim.** Lista ao DP para conferência financeira, porta do admin para fatos e decisões de cadastro, V3-BATERIA para a regra estrutural. (`CLAUDE.md:270-272`, `app/docs/LEIS.md:124,138`, `app/docs/BACKLOG.md:1779`) |
| **(4) Depende de juiz em obra?** | Uma construção que consuma a entrada ainda em unificação da DIA-DA-BATIDA-JUIZ-UNICO deve entrar como fatia da dona. O cruzamento preciso permanece [nao verificado]. (`CLAUDE.md:273-276`, `app/docs/BACKLOG.md:1943`) |
| **(5) Teto** | Uma entrega de lista ao DP e três casos pela regra na V3-BATERIA, como saída proposta. A abertura de construtor exigiria teto escrito próprio. (`CLAUDE.md:277-283`) |

### Outubro já pago fora do sistema

O corte confirma o pagamento externo da competência 10 das empresas 2, 3 e 4. O estado `ABERTA` da sonda verifica a existência de TXT vigente no sistema. (`app/docs/CORTES.md:709`, `app/folha/export.py:670-708`)

Isso mantém os 17 colaboradores medidos no item (2), acima do limiar de dez, e encaminha a conferência do pagamento efetivo ao DP. O holerite, o valor efetivamente descontado e eventual restituição permanecem [nao verificado]. (`CLAUDE.md:252-269`, `app/docs/LEIS.md:160`)

## 4. Decisão pela lei viva

**Lista ao DP, acompanhada dos casos da V3-BATERIA.**

O item (3) da ENTRADA-DE-OBRA admite saída existente mesmo acima de dez pessoas. Novembro já está abaixo desse limiar. (`CLAUDE.md:263-283`)

A cura integral na V2 exige `!` do Ronald.

- A tentativa anterior pela porta de ausência parcial, com motor intocado, está registrada em `app/docs/CORTES.md:614`.
- O corte JUSTIFICATIVA-B-NAO-FECHA passou a exigir que o motor leia a mesma fonte do período pago. (`app/docs/CORTES.md:631`)
- O motor recebe datas justificadas e calcula abono binário. O mapa financeiro pode ser corrigido em `por_dia_da_grade`, mas a autoridade do motor continuaria divergente. (`app/ponto/motor_calculo_v2.py:3028-3050`, `app/ponto/services/dia_pago.py:386-421`)
- O aval anterior do motor está gasto. Uma nova intervenção exige DIFF publicado e novo `!`. (`app/docs/BACKLOG.md:2570,3508`)

Portanto, a saída atual cabe na lista e na bateria. O DIFF necessário para autorizar uma cura integral na V2 permanece [nao verificado].

## 5. CASOS-DE-ORIGEM

Escolho três casos que cobrem o caso histórico, o desconto de pontualidade e a falta decidida, conforme a exigência de resposta pela regra em `CLAUDE.md:39-49`.

| Caso | Conta pela regra de 14/11 | Efeito observado |
|---|---|---|
| **col789, 11/10, comp. 10** | 440 − 0 = **440 min de abono** | Abono atual zero, desconto zero. É o RT-04 da própria obra. (`x_3_dias.txt:158`, `app/docs/BACKLOG.md:2570`) |
| **col428, 25/09, comp. 10** | 660 − 589 = **71 min de abono** | Abono atual zero, atraso de 71,93 minutos, zero marcos dispensados. (`x_3_dias.txt:34`) |
| **col507, 02/10, comp. 10** | 528 − 0 = **528 min de abono** | Abono atual zero, falta decidida de 528 minutos. Exige conferência do veredito pelo DP. (`x_3_dias.txt:331`, `app/folha/export.py:125-143`) |

A resposta dos três casos decorre de `app/docs/CORTES.md:693`. No terceiro, o cancelamento da falta decidida depende da resolução das decisões coexistentes. (`app/escala/utils.py:1335-1345`)

## Pendências de verificação

- Identidade do trigésimo dia divergente de novembro [nao verificado].
- Universo de dezembro, marcado `universo_nao_sei=4` em `x_2_soma.txt:63`.
- Pagamento efetivo, HE individual e delta financeiro após a cura [nao verificado].
- Confirmação independente do hash Git, pois a cópia não contém metadados Git [nao verificado].

Leitura concluída. Nenhum arquivo criado, editado ou apagado.

## 23/12 14:51 · sessao d5669ff94348 · - · - · origem=Ronald (tmux)

- **Comp. 10:** x3 confirma 141 dias/83 pessoas. Desconto em 24 dias/17 pessoas, total exato 1.758,29 minutos na sombra. O total informado de 1.757 resulta do arredondamento individual por dia. No lavrado, 1.645,11 minutos. O restante, 117 dias e 36.421 minutos de abono faltante, apresenta zero desconto. Dados x2/x3.
- **Comp. 11:** x3 contém 29 dias/24 pessoas, contra 30 dias/25 pessoas no x2. Falta uma linha de 660 minutos de abono. Os 3 dias com desconto somam 128,71 minutos, aproximadamente 129. A identidade do dia omitido está [nao verificado].
- **Rubricas:** 8069 soma atraso e saída antecipada. 8792 conta faltas decididas em dias, pela Ausencia aprovada. Abono não integra diretamente esses eventos ou HE. `app/folha/export.py:125-143,165-181,215-220,400-416,453-475,845-857`.
- **DSR:** nenhum furo justificado medido. A justificativa aprovada já exclui a falta injustificada do motor e preserva DSR por esse caminho. `app/ponto/motor_calculo_v2.py:3023-3050,3057-3083,3910-3947`.
- **Efeito da cura:** mudar somente o mapa de abono altera DiaPago, fechamento e prontidão, mas não reverte os descontos nas rubricas. `app/ponto/services/dia_pago.py:278-310,386-421`, `app/ponto/services/fechamento.py:1279-1288,1338-1342`, `app/folha/export.py:1250-1258`.
- **Atenção:** `grade['justificado']` depende de uma lâmpada dispensada. Há casos aprovados no x3 com zero lâmpadas dispensadas. A fonte precisa representar explicitamente a justificativa aprovada para aplicar a lei a todos os casos. `app/escala/services/leitor_celula.py:134-145,575-578`, `app/ponto/services/fechamento.py:913-918`.
- **Casos de origem:** col788 26/09, 420−59=361, sem desconto, caso expressamente exigido no corte (`app/docs/CORTES.md:693`). Col507 02/10, 528−0=528, falta decidida de 528 minutos com rubrica 8792 de um dia (`app/escala/utils.py:1335-1345`, `app/folha/export.py:215-220`). Col428 25/09, 660−589=71, atraso de 71,93 minutos em 8069 e zero marco dispensado (x3).
- **Comp. 10 paga externamente:** o corte confirma esse pagamento nas empresas 2, 3 e 4 (`app/docs/CORTES.md:709`). O estado ABERTA da sonda responde somente à ausência de TXT vigente (`app/folha/export.py:670-708`). Dinheiro efetivamente descontado no holerite permanece [nao verificado].

## 23/12 14:51 · sessao ce38a1eee7a8 · - · - · origem=Ronald (tmux)

**DECIDIDO PELA LEI CLAUDE.md:250-283: lista ao DP e casos na V3-BATERIA | contestável.**

1. **Já faz ou cadastro?** Há defeito estrutural comprovado. O mapa financeiro abona somente `ausencia` com efeito correspondente, enquanto a justificativa conserva `trabalho`. (`app/ponto/services/dia_pago.py:386-421`, `app/escala/utils.py:1386-1391`)

2. **Impacto.** Comp. 10 tem 24 dias de 17 pessoas com 1.758,29 minutos brutos, ou 1.757 arredondando cada dia. A lavratura soma 1.645,11 minutos devido às diferenças de saída antecipada de col564 e col373. Comp. 11 tem 3 pessoas e 128,71 minutos, arredondados para 129. São 20 pessoas distintas. Pagamento externo incorreto e abatimento que uma cura efetivamente produziria: [nao verificado]. Comp. 10 foi paga fora do sistema para as empresas 2–4, embora a sonda marque ABERTA. Isso conserva os 17 afetados pela função real e direciona a conferência financeira ao DP. (`app/docs/CORTES.md:709`, `CLAUDE.md:263-272`)

3. **Saída existente.** Lista simples ao DP para os descontos. A Pauta pago × devido de exportada não alcança ABERTA (`app/pautas/management/commands/pauta_pago_x_devido_exportada.py:113-118`). Col507, 02/10, tem 528 minutos de falta decidida, cuja autoridade é independente da justificativa (`app/folha/export.py:125-143`, `app/escala/utils.py:1335-1344`). Casos estruturais entram na bateria prevista por L-110 (`app/docs/LEIS.md:138`, `app/docs/BACKLOG.md:1779`).

4. **Dependências.** A DIA-DA-BATIDA ainda unifica a entrada do dia da jornada (`app/docs/BACKLOG.md:1943`, `app/ponto/motor_calculo_v2.py:3005-3009`). Se houver construção consumindo essa entrada, será fatia da dona conforme `CLAUDE.md:273-276`. O cruzamento específico é [nao verificado]. A K1 de ORDEM-CADASTRO-CELULA hoje alcança cobrança e marco (`app/docs/LEIS.md:647`). A lista pode seguir.

5. **Teto e motor.** A tentativa pela porta parcial sem tocar o motor foi expressamente autorizada em `app/docs/CORTES.md:614`. O aval posterior JUSTIFICATIVA-B-NAO-FECHA exigiu leitura da mesma fonte pelo motor (`app/docs/CORTES.md:631`). O corte de 14/11 exige motor e `periodos_justificados` consumindo um número só (`app/docs/CORTES.md:693`). Como o motor trabalha com conjunto de datas e abono binário (`app/ponto/motor_calculo_v2.py:3028-3050`), corrigir exclusivamente o mapa financeiro deixa a regra incompleta. O aval anterior foi gasto (`app/docs/BACKLOG.md:3508`). Uma cura integral na V2 precisa de novo `!` e DIFF prévio de frota (`CLAUDE.md:123,193-196`, `app/docs/BACKLOG.md:2570`). A saída atual cabe em uma entrega de lista e casos, sem abrir construção independente.

## 23/12 14:50 · sessao 0d92b166aabf · V3-BATERIA-DE-CASOS-PELA-REGRA · verificador · origem=Code

RESUMO: achado | bloqueia 0 | fila 4 | proximo: conferir mensagem do commit e executar os selos de host | onde: bin/tests/test_inventario_gerador.sh:6

## 1. Bloqueios anteriores

**Ambos resolvidos na árvore candidata.**

- **INVENTARIO:** `ler_casos` seleciona quatro módulos explícitos e arquivos `test_inventario_*.py`. O arquivo novo fica fora dos dois conjuntos. A leitura usa AST, sem seguir imports. Portanto, os testes S4 sem etiqueta ficaram fora do gerador. (`app/folha/tests/_inventario_bateria.py:8-12`, `bin/gerar_inventario.py:208-256`)
- **col211:** a busca nos arquivos Python de `app/` encontrou zero ocorrências de `col211` e da matrícula 992911. O arquivo anteriormente reprovado termina no teste da pausa interior, anterior ao acréscimo rejeitado. (`app/ponto/tests/test_bateria_lavratura.py:1549-1597`)

O registro do col211 permanece no BACKLOG com os 660 minutos pela regra, 599 recalculados e 660 gravados, conforme a decisão de retirada. (`app/docs/BACKLOG.md:1378`, `app/docs/BACKLOG.md:1779`)

## 2. S4

A classe coincide linha a linha com o x_1 fornecido, considerando o CPF raspado. Foram preservados cadastro, vínculos, batidas, fechamento, asserções, decorador e gêmeo. A igualdade literal do CPF e com a versão intermediária do x_2 está [nao verificado]. (`app/ponto/tests/test_v3_fator_noturno_vinculo.py:14-62`)

Todos os imports são utilizados:

- `unittest`, `freeze_time`, `AGORA` nos decoradores.
- `time`, `Colaborador`, `Posto`, `TipoEscala` no cadastro.
- `DiaPago`, `ANO` na consulta.
- `dia`, `NOTURNO`, `UM_DIA`, `_Inventario` na montagem e herança.

(`app/ponto/tests/test_v3_fator_noturno_vinculo.py:3-62`)

**Sem duplicação de testes pela importação.** `_Inventario` contém apenas auxiliares. A classe concreta `InventarioEscalaTest`, que possui os testes anteriores, fica no módulo original. O runner delega a descoberta ao `DiscoverRunner`. (`app/ponto/tests/test_inventario_escala.py:47-189`, `app/ponto/tests/test_v3_fator_noturno_vinculo.py:11`, `app/core/runner_quarentena.py:72-76`)

## 3. Selos

| Selo | Resultado pela leitura |
|---|---|
| Relógio | Cumpre. `freeze_time(AGORA)` satisfaz o predicado do varredor. `AGORA` é fixo. (`app/core/tests/test_selo_teste_sem_relogio.py:29-59`, `app/ponto/tests/test_v3_fator_noturno_vinculo.py:14`, `app/ponto/tests/test_inventario_escala.py:25`) |
| Nome | Fixture denominada `V3 FIXTURE FATOR NOTURNO`. O selo consulta arquivos rastreados do repositório público contra nomes do banco. Resultado efetivo [nao verificado]. (`app/ponto/tests/test_v3_fator_noturno_vinculo.py:23`, `bin/tests/test_publicacao_sem_nome.sh:37-81`) |
| Cadastro | As escritas da fixture ficam excluídas pelo censo de produção. A criação de `TipoEscala` passa pela validação do modelo. (`app/colaboradores/tests/test_chokepoint_cadastro_gate.py:46-48`, `app/core/censo_escritas.py:74-90`, `app/escala/models.py:934`) |
| Inventário pessoal | O selo examina campos de modelos Django. A classe nova apenas utiliza modelos existentes. (`bin/inventario_pessoal_dos_modelos.py:65-80`, `app/ponto/tests/test_v3_fator_noturno_vinculo.py:8-10`) |
| Proporção | O caminho novo satisfaz o critério B de arquivo de teste e fica fora da exceção nominal. (`bin/selo_proporcao.py:110-128`, `app/docs/CORTES.md:647`) |

Execução efetiva dos selos e classificação do diff pelo Git [nao verificado].

## 4. S1 e sábado

**S1 preservado.** Coincide com o x_1 raspado, inclusive gabarito de 420 minutos de relógio e 480 legais, pela L-035. (`app/ponto/tests/test_v3_dobra_split_noturno_porta.py:182-241`, `app/docs/LEIS.md:85`)

**Sábado preservado.** Coincide com o x_1 raspado, inclusive as tuplas do pino e do gêmeo. (`app/ponto/tests/test_o62_pausa_sem_marco_no_dia.py:260-310`)

A frase do docstring permanece mais abrangente que a prova. O RED está na leitura histórica auxiliar. Os 240 minutos previstos entram como argumento e o realizado é conferido pela asserção. (`app/ponto/tests/test_o62_pausa_sem_marco_no_dia.py:296-310`)

## 5. Mensagem do commit [nao verificado]

[nao verificado]. A cópia não contém metadados Git e os anexos não fornecem a mensagem candidata.

A linha LEI-AKITA deve refletir os três casos conservados e reconhecer o gerador do INVENTARIO, chamado pelo RELATO, cuja seleção foi respeitada pela mudança do S4. (`CLAUDE.md:62-64`, `bin/relato.sh:175`, `bin/gerar_inventario.py:232-235`)

## Fila

1. S4 ainda carece do espelho 6x1 → 12x36. (`app/ponto/tests/test_v3_fator_noturno_vinculo.py:30-35`)
2. Alcance do RED e precisão do docstring do sábado. (`app/ponto/tests/test_o62_pausa_sem_marco_no_dia.py:296-310`)
3. Contrato histórico concorrente do override fixo vazio, que exige 60 minutos. (`app/ponto/tests/test_o62_pausa_sem_marco_no_dia.py:204-205`)
4. Explicitar nos registros do BACKLOG que o col211 está pendente de reconstrução. (`app/docs/BACKLOG.md:932`, `app/docs/BACKLOG.md:1378`, `app/docs/BACKLOG.md:1779`)

Titularidade dos CPF de fixture, recorte, suite inteira e resultados dos selos de host [nao verificado]. [nao verificado]

Pelo PRINCIPIO, nenhum dos quatro achados de fila sustenta bloqueio nesta árvore. Os portões de execução continuam pendentes de comprovação. (`CLAUDE.md:165-178`)

## 23/12 14:50 · sessao 81e7a7105df6 · - · - · origem=Ronald (tmux)

- CORTES.md:693 determina literalmente “a justificativa aprovada paga o que FALTA para o trabalhado do dia chegar ao previsto, nunca mais que isso e nunca negativo”. Inclui `esqueci_saida` aprovada sem saída informada, todo trabalho realizado e encaminhamento do excedente à porta de HE. PROMPTS.md:2312 confirma `max(0, previsto - trabalhado)`.
- CORTES.md:608 exige DIFF de frota publicado antes da pergunta do motor, preservando ausência de novas faltas e perdas de DSR. [nao verificado]
- A L-032 determina a composição da jornada descontada da pausa prevista, observada a exceção do turno interrompido em até quatro horas. LEIS.md:82, CORTES.md:811.
- A célula fornece o previsto e o realizado soberanos. Seus leitores devem compartilhar a mesma autoridade. LEIS.md:60,71.
- O formulário pede “Informe o horário mais próximo do real”. A API declara `requer_saida=True`, e a aprovação com entrada vinculada materializa a saída pela porta de batida. A aprovação sem saída também é possível e está expressamente contemplada pela regra de 14/11. app/templates/ponto/justificativa_form.html:60-63, app/api/views.py:1979, app/ponto/services/justificativa.py:385-455, app/docs/CORTES.md:693.
- LEIS.md:371,442 indexa os dois cortes sob a seção de atos dispensados do selo (LEIS.md:212). O conteúdo vinculante da fórmula consta de CORTES.md:693 e PROMPTS.md:2312.
- A classificação individual como cadastro por falta de casamento de batida ao marco permanece [nao verificado]. CORTES.md:614.

## 23/12 14:44 · sessao 341d1adc3277 · V3-BATERIA-DE-CASOS-PELA-REGRA · leitura · origem=Code

RESUMO: achado | proximo: reduzir a S1, sabado e S4, mover S4 e devolver col211 ao BACKLOG | onde: app/ponto/tests/test_bateria_lavratura.py:1619
MESMA CLASSE: sim | SAIDA: b

## 1. Mesma classe de reprovação

**Sim.** O col211 repete a classe do BLOQUEIA 4 do col879, uma prova que permite o verde enquanto o defeito permanece. [nao verificado]

- **x_1, BLOQUEIA 2:** “A exigencia de adjacencia nunca e exercitada.” (`app/escala/utils.py:480`)
- **x_2, BLOQUEIA 4:** “O controle descarta justamente as quatro rubricas de HE”. (`app/ponto/tests/test_o280_bateria_da_lei.py:6393`, linha da versão anterior citada no anexo.)

O x_2 já apontava, na FILA 1, a insuficiência da geometria do col211. O x_3 manteve a ressalva, mas liberou o caso. O bloqueio do gerador do INVENTARIO é uma regressão adicional. (`app/ponto/tests/test_bateria_lavratura.py:1614`, `bin/gerar_inventario.py:232-256`)

## 2. Teto

O registro das 11:56 estabelece **uma volta de construtor só de teste**. Foram consumidas três: [nao verificado]

| Volta | Registro |
|---|---|
| construtor_v1 | 12:51 |
| construtor_v2 | 13:18 |
| construtor_v3 | 13:40 |

(`x_5_registro.md:7-13`)

A inscrição formal do teto no contrato está [nao verificado]. A linha da obra no BACKLOG também não especifica quantidade de voltas. (`app/docs/BACKLOG.md:1779`)

**Não cabe uma quarta volta de construtor.** O registro operacional já foi excedido, e o item (5) da ENTRADA-DE-OBRA determina redução ou encerramento quando o teto se esgota. (`CLAUDE.md:277-283`)

## 3. Decisão pela lei viva

### ENTRADA-DE-OBRA (2) — quanto afeta

A sonda fornecida apresenta:

| Competência | Pessoas/dias examinados | Dias divergentes | Diferença |
|---|---:|---:|---:|
| 08/2026 | 13/14 | 0 | 0 min |
| 09/2026 | 3/4 | 1 | −61 min |
| 10/2026 | 3/4 | 0 | 0 min |
| 11/2026 | 3/3 | 0 | 0 min |
| 12/2026 | 0/0 | 0 | 0 min |
| 01/2027 | 0/0 | 0 | 0 min |

(`x_6_col211_sonda.txt:28-33`)

Na competência 09, o col211 tem 660 minutos pela regra, 599 no recálculo e 660 gravados. Na competência 08, há 13 dias exportados sem comparação com valor diário gravado. (`x_6_col211_sonda.txt:6`, `:28-29`)

A medida sustenta o encerramento pela saída existente, lista ao DP e caso pendente na bateria, conforme o limite de dez pessoas. (`CLAUDE.md:250-253`, `:263-272`, `app/docs/BACKLOG.md:1378`)

### CASO-DE-ORIGEM

**CASO-DE-ORIGEM: col211, 03/09/2026, comp 09 → 660 minutos pela regra.** (`app/docs/BACKLOG.md:1378`)

A sonda registra a marca das 20:00:20 e o par interior 21:01:59–21:02:07. A fixture omite a primeira marca e coloca duas saídas consecutivas, separadas por dois minutos. A deduplicação elimina a segunda saída antes do alinhamento. (`x_6_col211_sonda.txt:6`, `app/ponto/tests/test_bateria_lavratura.py:1614-1615`, `app/escala/utils.py:1478-1486`, `:1554`)

O defeito de adjacência permanece. Consequentemente, o teste verde não satisfaz o portão do caso de origem. O mutante MA demonstrou sensibilidade à deduplicação, conforme x_1 e x_2. (`app/escala/utils.py:480`, `CLAUDE.md:39-49`)

### Saída escolhida

**DECIDIDO PELA LEI ENTRADA-DE-OBRA (2), (3) e (5): opção (b) | contestavel.**

- Preservar S1 e seu gêmeo, com 420 minutos de relógio e 480 legais como gabarito. (`app/docs/LEIS.md:85`, `app/ponto/tests/test_v3_dobra_split_noturno_porta.py:230-241`)
- Preservar sábado e seu gêmeo, com a ressalva de alcance indicada abaixo. (`app/ponto/tests/test_o62_pausa_sem_marco_no_dia.py:296-310`)
- Preservar S4 e seu gêmeo mediante mudança de arquivo. (`app/docs/LEIS.md:86`, `app/ponto/tests/test_inventario_escala.py:530-542`)
- Retirar o col211 deste diff e devolvê-lo ao BACKLOG com seu gabarito e a medida original. (`CLAUDE.md:39-49`, `app/docs/BACKLOG.md:1378`)

O PRINCIPIO exige resolver a regressão criada pela volta. MENOS-E-MAIS e a ENTRADA-DE-OBRA autorizam aproveitar os casos válidos e reduzir o restante à saída existente. (`CLAUDE.md:162-184`, `:271-281`)

**É retirada e mudança de lugar**, sem nova volta de produto. A opção (c) exigiria reconstruir a fixture do col211, demonstrar seu RED e repetir a construção. (`CLAUDE.md:231-234`, `:277-281`)

## 4. Destino do S4 e selos de host

Mover integralmente `FatorNoturnoNaTrocaDeVinculoTest` para:

`app/ponto/tests/test_v3_fator_noturno_vinculo.py`

A regra do gerador seleciona os módulos explícitos e os arquivos `test_inventario_*.py`. O novo nome fica fora dessa seleção. (`bin/gerar_inventario.py:232-256`, `app/folha/tests/_inventario_bateria.py:8-12`)

Imports necessários, conforme as dependências da classe atual. (`app/ponto/tests/test_inventario_escala.py:3-35`, `:494-542`)

```python
import unittest
from datetime import time

from freezegun import freeze_time

from colaboradores.models import Colaborador, Posto
from escala.models import TipoEscala
from ponto.models import DiaPago
from ponto.tests.test_inventario_escala import (
    AGORA, ANO, NOTURNO, UM_DIA, _Inventario, dia,
)
```

**Selos exigidos:**

- `bin/tests/test_inventario_gerador.sh`, especificamente a geração sobre a árvore candidata. (`bin/tests/test_inventario_gerador.sh:6-9`, `bin/tests/test_grade_fonte_em_dados.py:1096-1111`)
- A bateria inteira `bin/tests/test_*.sh` no pre-opus e no pouso. A dispensa por impacto vale para a volta intermediária. (`.claude/skills/suite-e-pistas/SKILL.md:21-24`, `bin/volta_intermediaria.sh:75-80`, `bin/suite_impacto_host.sh:16-23`)

O leitor real do INVENTARIO é chamado também pelo RELATO. Portanto, o censo da mensagem de pouso precisa reconhecer esse leitor. (`bin/relato.sh:175`, `:209`)

## 5. Destino dos registros anteriores

Manter os registros históricos e corrigir seus ponteiros:

- **PAR-NAO-ADJACENTE:** manter o encerramento sem pouso, a lista ao DP e apontar para o col211 **pendente de reconstrução** na V3-BATERIA-DE-CASOS-PELA-REGRA. (`app/docs/BACKLOG.md:1378`, `app/docs/RELATO.md:1529`)
- **ATA-DEFASADA-COMP09:** preservar a história da medição e apontar para a mesma pendência, com o registro dos 660 gravados e 599 recalculados. (`app/docs/BACKLOG.md:932`, `x_6_col211_sonda.txt:6`)
- **V3-BATERIA-DE-CASOS-PELA-REGRA:** acrescentar col211 à lista de casos a refazer, junto de S2, col1023 e col879. (`x_5_registro.md:15`)

O encerramento atualizado da ATA-DEFASADA-COMP09 na cópia está [nao verificado].

## 6. Outros verdes indevidos

Nenhum outro falso verde integral foi demonstrado entre os testes acrescentados. Há três ressalvas: [nao verificado]

| Caso | Alcance demonstrado |
|---|---|
| S1 | Pino e gêmeo exercitam a mesma porta e as rubricas noturnas. (`test_v3_dobra_split_noturno_porta.py:212-241`) |
| S4 | Exercita a troca 12x36 → 6x1. O caso de origem do col174 na direção inversa continua pendente. (`test_inventario_escala.py:496-542`, `app/docs/BACKLOG.md:1779`) |
| Sábado | O RED está na leitura histórica auxiliar. O DNA e o realizado já respondem corretamente. Uma cura no consumidor pode deixar esse RED intacto. (`test_o62_pausa_sem_marco_no_dia.py:296-310`, `app/ponto/juiz_batida.py:175-184`) |

O sábado possui ainda um contrato histórico concorrente que exige 60 minutos para override fixo vazio. Deve entrar no registro da futura cura. (`app/ponto/tests/test_o62_pausa_sem_marco_no_dia.py:189-205`)

## Pendências

- Bateria de host, recorte e inteira da futura árvore reduzida: [nao verificado].
- Conjunto completo de batidas reais do col211, com tipos gravados: [nao verificado].
- Contrato original com teto formal: [nao verificado].

Leitura encerrada. Nenhum arquivo criado, editado ou apagado.

## 23/12 14:42 · sessao b22130fbb1fb · O121 · construtor · origem=Code

RESUMO: verde | proximo: Code rodar suite, RED, mutantes e Ruff, depois opus verificador | onde: app/ponto/turnos.py:3336

LEI-AKITA (padrao=Identity Map) — reutilização das células e ampliação pelo envelope solicitado pelo juiz. `app/ponto/turnos.py:3377`.

### Quatro pontos

1. **Curado sim.** Reserva e D+1 independem das marcas. O envelope repetido reaproveita a leitura. `app/ponto/turnos.py:3336`, `:3377`.
2. **Curado sim.** A vigência passa pela autoridade existente, preservando a precedência e as geradoras nomeadas. `app/ponto/turnos.py:3415`.
3. **Curado sim.** A asserção espera `historico_ensaio=None`. `app/ponto/tests/test_razao_sobra_c11_sem_banco.py:117`.
4. **Curado sim.** A foto respeita os vínculos elegíveis, inclusive diante de falha na leitura. `app/colaboradores/services/calendario.py:731`, `app/ponto/tests/test_resolver_f1a.py:152`.

### Equivalência D-3

Para vigências ordenadas, `min(fim, max(ini, data_inicio))` fornece o dia testemunha da interseção. A juíza decide sua cobertura, inclusive para fim vazio e vínculo desativado. As vigências invertidas antigas, preservadas pela constraint `NOT VALID`, são respondidas pelo próprio carregador SQL. `app/escala/alimentacao.py:213`, `app/escala/migrations/0041_ec_vigencia_not_valid.py:1`, `app/ponto/turnos.py:3423`.

### Evidência local

- **45 derivações, zero cópias da pergunta 2.** Os nove testes vermelhos de x_3 passaram localmente, com substituição em memória de `SimpleTestCase` por `unittest.TestCase` nos selos AST. `app/core/tests/test_medida_turno_do_par.py:523`, `app/escala/tests/test_contract_juiz_escala.py:370`.
- **51 testes selecionados verdes.** `app/ponto/tests/test_resolver_f1a.py:116`, `app/ponto/tests/test_razao_sobra_c11_sem_banco.py:108`.
- **RED:** (a) nasceu vermelho por asserção. A reexecução final contra os fontes da BASE produziu seis falhas e zero erros. (b), (c) e o recorte inclusivo nasceram verdes. `app/ponto/tests/test_resolver_f1a.py:152`, `:210`, `:239`, `:266`.

Ruff, suite integral, tetos SQL e tempo de abertura de col926 [nao verificado]. A certificação cabe ao Code e ao opus verificador. [nao verificado]

### Mutantes

Os três patches passaram `git apply --check` na raiz da cópia. A execução local em memória produziu as falhas por asserção descritas abaixo. `app/chamados/tests/e4_catracas.py:8`.

**MA — suprime a ampliação.** Morto por `test_historico_fora_da_janela_preserva_turnos_e_dias_por_marca`, pela ausência das células exteriores entregues ao juiz. `app/ponto/tests/test_resolver_f1a.py:231`.

```diff
diff --git a/app/ponto/turnos.py b/app/ponto/turnos.py
--- a/app/ponto/turnos.py
+++ b/app/ponto/turnos.py
@@ -3397,7 +3397,6 @@
         if getattr(self, '_ensaio', False):
             if ini > fim or cid not in self._colabs:
                 raise ValueError('Envelope de células fora da carga de ensaio.')
-            self._alargar_ensaio(ini, fim)
         return {(cid, d): c for d, c in self._cels.get(cid, {}).items() if ini <= d <= fim}
 
     def celula(self, cid, data):
```

**MB — restaura a leitura de todos os vínculos.** Morto por `test_RED_abertura_sem_vinculo_elegivel_dispensa_foto_antiga`, pela consulta indevida e pela falha propagada. `app/ponto/tests/test_resolver_f1a.py:202-206`.

```diff
diff --git a/app/colaboradores/services/calendario.py b/app/colaboradores/services/calendario.py
--- a/app/colaboradores/services/calendario.py
+++ b/app/colaboradores/services/calendario.py
@@ -729,8 +729,9 @@
     # HE passou a precisar dela e DUAS cargas da mesma janela seriam a copia que a S4 arrancou. Aqui fica [nao verificado]
     # so o consumo.
     from escala.alimentacao import folgas_do_periodo
-    if com_resolver_f1a and ec is not None:
-        _folgas_mes = _carga.folgas_foto(colaborador, vinculos=[ec], desde=data_ini)
+    if com_resolver_f1a:
+        foto = _carga.folgas_foto(colaborador)
+        _folgas_mes = {ec.pk: foto[ec.pk]} if ec is not None and ec.pk in foto else {}
     else:
         _folgas_mes = (folgas_do_periodo([ec.pk], data_ini, data_fim)
                        if ec is not None else {})
```

**MC — perde a borda final inclusiva.** Morto por `test_recorte_inclusivo_conserva_candidatos_e_geradoras_do_carregador`, pela ausência do vínculo 5, iniciado no último dia da janela. `app/ponto/tests/test_resolver_f1a.py:250-251`.

```diff
diff --git a/app/ponto/turnos.py b/app/ponto/turnos.py
--- a/app/ponto/turnos.py
+++ b/app/ponto/turnos.py
@@ -3438,7 +3438,7 @@
             # O primeiro dia possível, limitado à janela, é testemunha da
             # interseção de duas vigências válidas. A juíza responde por ele.
             vigentes = [e for e in vinculos if cid in cids
-                        and vinculo_cobre_a_data(e, min(fim, max(ini, e.data_inicio or ini)))]
+                        and vinculo_cobre_a_data(e, min(fim - datetime.timedelta(days=1), max(ini, e.data_inicio or ini)))]
             presentes = {e.pk for e in vigentes}
             faltam = geradoras - presentes
             nomeadas = sorted((e for e in vinculos if e.pk in faltam),
```

Relatório gravado em [r.md](/tmp/tmp.Fi11c5yzsS/r.md:1).

## 23/12 14:41 · sessao 64445fe93f29 · REJULGAR-61-COBPARC · leitura · origem=Code

RESUMO: achado | proximo: medir as quatro partes e levar os dois numeros ao Ronald (!) | onde: app/docs/BACKLOG.md:947

### 1. O que a leitura resolveu

- A partida continua sendo **61 atas, 55 entregues e 6 trancadas**, medidas em 08/11. Quantidade atual, pessoas distintas e minutos [nao verificado]. `app/docs/BACKLOG.md:947`
- O juiz da ausência integral e a materialização respondem perguntas complementares. Uma parcial sem período declarado ainda pode calar a cobrança e encaminhar o problema ao cadastro. `app/ponto/turnos.py:2807-2814`, `app/chamados/services/materializacao.py:60-87`
- O fechamento aceita as três flags solicitadas. Com elas, `grava=False`, e o mensal é calculado em memória, inclusive nas competências guardadas. `app/ponto/services/fechamento.py:654-679,755-766,801-818,1389-1395,1460-1465`
- Há emissão possível de logs durante a leitura. A sonda desabilita o logging no próprio processo. `app/ponto/services/fechamento.py:1272-1273,1586-1594`, `app/config/settings/saas.py:160-183`
- A porta `lavrar_veredito(save=False)` pode escrever auditoria. A sonda usa o juízo anterior à lavra e a função existente de projeção da célula em memória. `app/ponto/portas/celula.py:1633-1669,1730-1742,1779-1790`

### 2. Sonda

O recorte inclui as competências de origem das 61 e procura também outras atas atualmente lavradas com ausência parcial vigente e sem o carimbo `sem_periodo`. A comparação com a partida original fica explícita nos contadores. O instante exato do pouso de `36fbac82` [nao verificado].

Cada ata recebe três números mensais por rubrica:

- `G` = gravado.
- `A` = devido atual, conservando a ata antiga.
- `R` = devido com aquela ata rejulgada em memória.

Assim, `A-G` mede a deriva já existente e `R-A` mede o efeito da troca da ata sob o mesmo código e cadastro. O efeito conjunto das atas da pessoa sai uma vez em `GRUPO`. Atribuição exclusiva das mudanças ao código histórico da COBPARC [nao verificado]. `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:20-21`, `app/ponto/services/fechamento.py:849-855,1304-1342`

```python
import sys
sys.dont_write_bytecode = True

import io
import logging
import signal
from collections import Counter, defaultdict
from contextlib import redirect_stdout, redirect_stderr
from copy import deepcopy
from unittest.mock import patch

from django.db import connection, transaction
from django.db.models import Exists, OuterRef, F, Q
from django.db.models.query import ModelIterable
from django.utils import timezone

from chamados.services.materializacao import _coberto_por_ausencia
from escala.models import CelulaDia
from folha import export
from ponto.catalogo.ausencias import parciais_vigentes
from ponto.janelas import janela_fechamento
from ponto.models import Ausencia, DiaPago, FechamentoMensal
from ponto.portas import celula as porta
from ponto.services import cartorio, dia_pago
from ponto.services.fechamento import (
    competencia_do_fato,
    competencia_trancada,
    recalcular_fechamento_mes,
)
from ponto.management.commands.aplicar_09_corte_b import CAMPOS
from ponto.turnos import (
    MINUTOS_DIA_INTEIRO,
    ausencia_cobre,
    ausencia_explica_o_dia_inteiro,
    cobre_parte_do_dia,
    periodo_da_parcial_no_dia,
)


PARTE = 0
PRAZO = 70

assert PARTE in range(4)


class PrazoExcedido(BaseException):
    pass


class EscritaTentada(BaseException):
    pass


class NaoSei(Exception):
    pass


def prazo(signum, frame):
    raise PrazoExcedido()


# PostgreSQL READ ONLY. Se uma dependência tentar escrever ou
# tomar uma trava incompatível, interrompe inclusive os catches
# internos de Exception.
def vigiar_sql(execute, sql, params, many, context):
    try:
        return execute(sql, params, many, context)
    except Exception as exc:
        causa = exc.__cause__
        estado = (
            getattr(causa, "sqlstate", None)
            or getattr(causa, "pgcode", None)
        )
        if estado == "25006":
            raise EscritaTentada()
        raise


cont = defaultdict(Counter)
pendentes = {}
grupos = defaultdict(list)
estados = {}
universo_pronto = False
incompleta = False

for mes in (8, 9):
    for estado in ("ENTREGUE", "TRANCADA", "ABERTA", "NAO_SEI"):
        cont[(f"{mes:02d}/2026", estado)]


def contar(dados, nome):
    cont[dados["comp"], dados["estado"]][nome] += 1


def motivo_da_falha(exc):
    return exc.args[0] if isinstance(exc, NaoSei) else type(exc).__name__


def nao_sei(pk, motivo):
    dados = pendentes.pop(pk)
    contar(dados, "nao_sei")
    print("NAO_SEI", dados, "motivo", motivo, flush=True)


def estado_da_competencia(empresa, mes, ano):
    chave = (empresa, mes, ano)
    if chave not in estados:
        k6 = export.competencia_entregue(empresa, mes, ano)
        k4 = competencia_trancada(empresa, mes, ano)
        estado = "ENTREGUE" if k6 else "TRANCADA" if k4 else "ABERTA"
        estados[chave] = (estado, k6, k4)
    return estados[chave]


def numero(v, fator=1):
    return None if v is None else round(float(v) * fator, 4)


def delta(a, b):
    return None if a is None or b is None else round(b - a, 4)


# Campos canônicos do mensal, em minutos; semanas DSR em semanas.
# aplicar_09_corte_b.py:71-78; folha/export.py:388-475.
def numeros_mensais(fech, rubricas):
    if fech is None:
        return {}
    out = {}
    for campo in CAMPOS:
        if campo.startswith("horas_") or campo == "saldo_banco_horas":
            out[campo] = numero(getattr(fech, campo), 60)
        elif campo.startswith(("minutos_", "semanas_dsr_")):
            out[campo] = numero(getattr(fech, campo))

    for evento, valor in export.eventos_do_fechamento_da_competencia(fech):
        rubrica = rubricas.get(evento)
        codigo = rubrica.codigo_fopag if rubrica else "NAO_SEI_CODIGO"
        out[f"TXT:{codigo}:{evento}"] = numero(valor, 60)

    return out


def comparar(g, a, r):
    # G, A, R, deriva anterior, efeito da ata, diferença total.
    out = {}
    for k in sorted(set(g) | set(a) | set(r)):
        vg, va, vr = g.get(k), a.get(k), r.get(k)
        out[k] = (
            vg, va, vr,
            delta(vg, va),
            delta(va, vr),
            delta(vg, vr),
        )
    return out


# Captura a resposta REAL do cartório antes da lavra.
# cartorio.py:69-89,1811-1816.
def rejulgar(col, cels, alvos, agora):
    capturadas = {}
    original = porta.veredito_que_a_lavra_escreve

    def capturar(cel, **kw):
        par = original(cel, **kw)
        if cel.pk in alvos:
            ata = cartorio.ata_deste_julgamento(
                cel.colaborador_id, cel.data
            )
            if ata is not None:
                capturadas[cel.pk] = (deepcopy(ata), par)
        return par

    with patch.object(
        porta, "veredito_que_a_lavra_escreve", capturar
    ), redirect_stdout(io.StringIO()), redirect_stderr(io.StringIO()):
        cartorio.julgar_colab(
            col, cels,
            hoje=timezone.localdate(agora),
            agora=agora,
            apply_=False,
            forcar=True,
            emissor=None,
            out=cartorio.contadores(),
        )

    return capturadas


# Projeta somente as atas escolhidas nas duas cargas de células:
# fechamento.py:849-855,1304; folha/export.py:329-339.
# A cópia da célula vem da porta pura: portas/celula.py:1654-1669.
def calcular(col, mes, ano, trocas, agora):
    original_iter = ModelIterable.__iter__
    original_pdg = dia_pago.por_dia_da_grade
    original_falta = export.minutos_de_falta_por_dia
    captura = {}

    def iterar(iterable):
        for obj in original_iter(iterable):
            if isinstance(obj, CelulaDia) and obj.pk in trocas:
                ata, par = trocas[obj.pk]
                obj = porta.celula_como_o_julgamento_deixa(
                    obj, ata=deepcopy(ata), par=par
                )
            yield obj

    def pdg(grade):
        mapas = original_pdg(grade)
        captura["grade"] = {
            d["data"]: d for d in grade.get("dias", [])
        }
        captura["mapas"] = mapas
        return mapas

    def falta(*args, **kwargs):
        resultado = original_falta(*args, **kwargs)
        captura["faltas"] = resultado
        return resultado

    with patch.object(ModelIterable, "__iter__", iterar), \
         patch.object(dia_pago, "por_dia_da_grade", pdg), \
         patch.object(export, "minutos_de_falta_por_dia", falta), \
         redirect_stdout(io.StringIO()), \
         redirect_stderr(io.StringIO()):
        resultado = recalcular_fechamento_mes(
            mes, ano,
            empresa_id=col.empresa_id,
            colaborador_ids=[col.pk],
            somente_leitura=True,
            lavrar_dias_pagos=False,
            calcular_devido=True,
            retornar_objeto=True,
            propagar_falha=True,
            agora=agora,
        )

    fech = resultado.get(col.pk)
    if fech is None:
        raise NaoSei("sem_fechamento_devido")
    if fech.minutos_previstos is None or "mapas" not in captura:
        raise NaoSei("grade_sem_resposta")

    return fech, captura


# Os mapas são os consumidos pelo fechamento, sem chamar lavrar.
# fechamento.py:1181-1183,1338-1342; dia_pago.py:386-421.
def minutos_do_dia(captura, dia):
    g = captura["grade"].get(dia)
    if g is None or g.get("tipo_dia") in ("sem_celula", "indefinido"):
        return {}

    abono, previsto, realizado = captura["mapas"]
    faltas = captura.get("faltas")

    return dict(
        minutos_abonados=numero(abono.get(dia, 0)),
        minutos_previstos=numero(previsto.get(dia, 0)),
        minutos_realizados=numero(realizado.get(dia, 0)),
        horas_falta=numero(faltas.get(dia, 0)) if faltas is not None else None,
    )


def minutos_lavrados(linha):
    if linha is None:
        return {}
    return dict(
        minutos_abonados=numero(linha.minutos_abonados),
        minutos_previstos=numero(linha.minutos_previstos),
        minutos_realizados=numero(linha.minutos_realizados),
        horas_falta=numero(linha.horas_falta, 60),
    )


def apurar_grupo(alvos, mes, ano, agora):
    col = alvos[0].colaborador
    ini, fim = janela_fechamento(mes, ano, col.empresa)

    # Janela inteira. Um recorte por dia pode modificar o pareamento.
    # cartorio.py:1015-1039,1390-1397.
    cels = list(CelulaDia.objects.filter(
        colaborador_id=col.pk,
        data__range=(ini, fim),
        data__lt=timezone.localdate(agora),
    ).order_by("data"))

    capturas = rejulgar(
        col, cels, {cel.pk for cel in alvos}, agora
    )
    trocas = {}

    for cel in alvos:
        dados = pendentes[cel.pk]
        if cel.pk not in capturas:
            nao_sei(cel.pk, "cartorio_nao_projetou_ata")
            continue

        nova, par = capturas[cel.pk]
        antiga = cel.ata or {}

        dados.update(
            veredito_regra=par[0],
            periodo_regra=nova.get("periodo_parcial"),
            ata_min_gravados={
                k: antiga.get(k) for k in (
                    "minutos_previstos", "minutos_realizados"
                )
            },
            ata_min_regra={
                k: nova.get(k) for k in (
                    "minutos_previstos", "minutos_realizados"
                )
            },
            campos_ata_mudaram=sorted(
                k for k in set(antiga) | set(nova)
                if antiga.get(k) != nova.get(k)
            ),
        )

        if nova == antiga and par[0] == cel.veredito:
            contar(dados, "iguais")
            pendentes.pop(cel.pk)
            continue

        contar(dados, "atas_diferentes")

        if par[0] != cel.veredito:
            contar(dados, "veredito_muda")
            if dados["recorte_historico"]:
                contar(dados, "veredito_muda_recorte_historico")
        else:
            contar(dados, "muda_ata_mesmo_veredito")

        if nova.get("periodo_parcial") == "sem_periodo":
            contar(dados, "passa_a_sem_periodo")

        trocas[cel.pk] = (nova, par)

    if not trocas:
        return

    rubricas = export._rubricas_map(col.empresa)
    gravado = FechamentoMensal.objects.filter(
        colaborador_id=col.pk, mes=mes, ano=ano
    ).first()
    g = numeros_mensais(gravado, rubricas)

    lavrados = {
        x.data: x for x in DiaPago.objects.filter(
            colaborador_id=col.pk,
            mes=mes, ano=ano,
            versao="motor",
            tipo=DiaPago.TIPO_DIA,
        )
    }

    atual, cap_atual = calcular(col, mes, ano, {}, agora)
    a = numeros_mensais(atual, rubricas)

    conjunto, cap_conjunto = calcular(col, mes, ano, trocas, agora)
    r_conjunto = numeros_mensais(conjunto, rubricas)

    print(
        "GRUPO", f"{mes:02d}/{ano}", f"col{col.pk:03d}",
        col.empresa_id, "atas", len(trocas),
        "G_A_R_AmenosG_RmenosA_RmenosG",
        comparar(g, a, r_conjunto),
        flush=True,
    )

    for cel in alvos:
        if cel.pk not in trocas:
            continue

        dados = pendentes[cel.pk]

        try:
            with transaction.atomic():
                if len(trocas) == 1:
                    devido, cap = conjunto, cap_conjunto
                else:
                    devido, cap = calcular(
                        col, mes, ano, {cel.pk: trocas[cel.pk]}, agora
                    )

                r = numeros_mensais(devido, rubricas)
                gd = minutos_lavrados(lavrados.get(cel.data))
                ad = minutos_do_dia(cap_atual, cel.data)
                rd = minutos_do_dia(cap, cel.data)

                dados["rubricas_mensais_min"] = comparar(g, a, r)
                dados["dia_min"] = comparar(gd, ad, rd)
                contar(dados, "apuradas")

                print("DIA", dados, flush=True)

                motivos = []
                if gravado is None:
                    motivos.append("sem_mensal_gravado")
                if not gd:
                    motivos.append("sem_dia_pago")
                if not ad or not rd:
                    motivos.append("sem_resposta_diaria")
                if any(
                    k.startswith("TXT:NAO_SEI_CODIGO:")
                    and v for foto in (g, a, r)
                    for k, v in foto.items()
                ):
                    motivos.append("rubrica_sem_codigo_configurado")

                if motivos:
                    nao_sei(cel.pk, tuple(motivos))
                else:
                    pendentes.pop(cel.pk)

        except Exception as exc:
            nao_sei(cel.pk, motivo_da_falha(exc))


nivel_log = logging.root.manager.disable
logging.disable(logging.CRITICAL)

anterior = signal.signal(signal.SIGALRM, prazo)
signal.alarm(PRAZO)

try:
    assert not connection.in_atomic_block

    with transaction.atomic():
        try:
            with connection.cursor() as cur:
                cur.execute(
                    "SET TRANSACTION ISOLATION LEVEL "
                    "REPEATABLE READ, READ ONLY"
                )
                cur.execute("SET LOCAL statement_timeout = '12000ms'")

            with connection.execute_wrapper(vigiar_sql):
                agora = timezone.now()
                hoje = timezone.localdate(agora)
                parciais = parciais_vigentes()

                # Pré-seleção dos possíveis casos do juiz real.
                # turnos.py:2604-2653,2680-2706.
                candidatas = Ausencia.objects.filter(
                    colaborador_id=OuterRef("colaborador_id"),
                    status="aprovada",
                    tipo__in=parciais,
                    minutos__gt=0,
                    minutos__lt=MINUTOS_DIA_INTEIRO,
                ).filter(
                    Q(data_fim__isnull=True) | Q(data_fim=F("data"))
                ).filter(
                    Q(data=OuterRef("data"))
                    | Q(
                        data__lte=OuterRef("data"),
                        data_fim__isnull=True,
                        tipo__in=tuple(Ausencia.TIPOS_EM_ABERTO),
                    )
                )

                qs = CelulaDia.objects.filter(
                    julgada_em__isnull=False,
                    data__lt=hoje,
                ).filter(
                    Exists(candidatas)
                ).select_related("colaborador__empresa")

                print("PARTE", PARTE, "INSTANTE", agora.isoformat())

                for cel in qs.iterator(chunk_size=500):
                    cid = cel.colaborador_id
                    if cid % 4 != PARTE:
                        continue

                    ata = cel.ata or {}
                    if ata.get("periodo_parcial") == "sem_periodo":
                        continue

                    col = cel.colaborador
                    mes, ano = competencia_do_fato(col, cel.data)
                    estado, k6, k4 = estado_da_competencia(
                        col.empresa_id, mes, ano
                    )

                    dados = dict(
                        comp=f"{mes:02d}/{ano}",
                        col=f"col{cid:03d}",
                        empresa=col.empresa_id,
                        dia=cel.data.isoformat(),
                        estado=estado,
                        entregue=k6,
                        trancada=k4,
                        recorte_historico=(
                            ano == 2026 and mes in (8, 9)
                            and col.empresa_id in (2, 3, 4)
                        ),
                        veredito_gravado=cel.veredito,
                        periodo_gravado=ata.get("periodo_parcial"),
                    )

                    pendentes[cel.pk] = dados

                    try:
                        with transaction.atomic():
                            a = ausencia_cobre(
                                col, cel.data, para="folha"
                            )
                            if a is None or not cobre_parte_do_dia(
                                a, parciais=parciais
                            ):
                                contar(dados, "parcial_nao_vence")
                                pendentes.pop(cel.pk)
                                continue

                            dados.update(
                                juiz_dia_inteiro=ausencia_explica_o_dia_inteiro(
                                    a, parciais=parciais
                                ),
                                periodo_declarado=periodo_da_parcial_no_dia(
                                    a, ()
                                ),
                                materializacao_cala=_coberto_por_ausencia(
                                    col, cel.data
                                ),
                            )

                            contar(dados, "universo")

                            if not cel.ata or not cel.veredito:
                                nao_sei(cel.pk, "ata_ou_veredito_ausente")
                                continue

                            grupos[cid, mes, ano].append(cel)

                    except Exception as exc:
                        nao_sei(cel.pk, motivo_da_falha(exc))

                universo_pronto = True

                for (_, mes, ano), alvos in sorted(grupos.items()):
                    try:
                        with transaction.atomic():
                            apurar_grupo(alvos, mes, ano, agora)
                    except Exception as exc:
                        for cel in alvos:
                            if cel.pk in pendentes:
                                nao_sei(cel.pk, motivo_da_falha(exc))

        finally:
            transaction.set_rollback(True)

except PrazoExcedido:
    incompleta = True
    print("INCOMPLETA", "prazo", flush=True)

except EscritaTentada:
    incompleta = True
    print("INCOMPLETA", "tentativa_de_escrita_ou_trava", flush=True)

except Exception as exc:
    incompleta = True
    print("INCOMPLETA", motivo_da_falha(exc), flush=True)

finally:
    signal.alarm(0)
    signal.signal(signal.SIGALRM, anterior)
   

[truncado em 20000 de 23169 caracteres]

## 23/12 14:37 · sessao 227fbefb8842 · ORDEM-CADASTRO-CELULA · leitura · origem=Code

RESUMO: achado | proximo: repartir a entrega em A/B, certificar A, provar sua publicacao e certificar B contra A no ar | onde: bin/import_tardio_contra_o_ar.py:197
MESMA CLASSE: sim | DOIS POUSOS: cabe

## 1. Classe dos dois laudos

**Regressão introduzida pela própria entrega, com produtor em produção e reprovação de um selo obrigatório de publicação.**

- Primeiro laudo: “Classe: regressao criada por esta volta, com produtor em producao. Nao muda desenho nem lei.” (`x_2_laudo_primeiro.md:20`).
- Segundo laudo: “O conteudo do diff faz o que o aval pediu. O que nao passa e a FORMA DE POUSAR”. (`x_1_laudo_segundo.md:7`).

Nos dois casos, a entrega descumpre um contrato que a infraestrutura existente verifica. O PRINCIPIO determina expressamente “Bloqueiam a regressao criada pela volta” (`CLAUDE.md:168`).

### Os selos de host

A bateria enumera os 144 scripts pelo glob `test_*.sh` e interrompe diante da primeira reprovação. (`bin/suite_impacto_host.sh:20`, `:67`).

Na tabela, **verde esperado** significa ausência de vermelho adicional identificado pela leitura. A execução desses selos permanece [nao verificado]. [nao verificado]

| Selo | O que alcança no diff | Veredito |
|---|---|---|
| `bin/tests/test_import_tardio_contra_o_ar.sh:24` | Imports tardios dos dois consumidores de K10 | **Vermelho**, dois acusados conforme x_1 |
| `bin/tests/test_inventario_pessoal_no_commit.sh:42` | Modelo novo e inventário `TEXTO` | Verde esperado, cura em `bin/sombra_regras_pessoais.py:107` |
| `bin/tests/test_mapa_juizes.sh:44` | K10 e mapa gerado | Verde esperado, `app/docs/MAPA-JUIZES.md:130` |
| `bin/tests/test_juiz_novo_tem_corte.sh:37` | Declaração do K10 | Verde esperado, corte existente em `app/docs/CORTES.md:697` |
| `bin/tests/test_atomicidade_da_porta.sh:107` | Escritor novo | Verde esperado, `app/folha/services/competencia_paga.py:94`, `:117` |
| `bin/tests/test_dinheiro_nao_le_jornada_lixo.sh:46` | Fechamento alterado | Verde esperado |
| `bin/tests/test_esmeril_batida_censo.sh:28` | Varredura de produção | Verde esperado |
| `bin/tests/test_esmeril_celula_censo.sh:29` | Chamadores e autoridades da célula | Verde esperado |
| `bin/tests/test_esmeril_chamado_censo.sh:35` | Chamadores e funções novas de cobrança | Verde esperado |
| `bin/tests/test_esmeril_turno_censo.sh:33` | Fechamento e chamadores | Verde esperado |
| `bin/tests/test_esmeril_vinculo_censo.sh:14` | Escritas e ordenação de vínculo | Verde esperado |
| `bin/tests/test_catalogo_le_o_vivo.sh:21` | Varredura dos Python de produção | Verde esperado |
| `bin/tests/test_leitores_de_chave.sh:52` | Chaves consumidas de célula e DNA | Verde esperado |
| `bin/tests/test_selo_nao_nasce_vazio.sh:27` | Arquivos novos de testes | Verde esperado |
| `bin/tests/test_sem_arquivo_de_mount.sh:26` | Arquivos Python novos | Verde esperado |
| `bin/tests/test_recursos_sourced.sh:31` | Varredura de comandos em app e bin | Verde esperado |
| `bin/tests/test_relato_guarda_pedido_de_patch.sh:262` | Testes novos e leitura de registros | Verde esperado |
| `bin/tests/test_mao_unica.sh:34` | Registro de juízes e classificação | Verde esperado |
| `bin/tests/test_turno_do_par_estado.sh:38` | Varredura de produção e família turno | Verde esperado |
| `bin/tests/test_leitor_dia_estado.sh:40` | AST da produção, vocabulário do estado do dia | Verde esperado |
| `bin/tests/test_lei_protege_sitio.sh:101` | Diff contra a base | Verde esperado |
| `bin/tests/test_cpuset_de_teste.sh:26` | Python de bin, incluindo o inventário alterado | Verde esperado |
| `bin/tests/test_parei_estaciona_so_a_obra.sh:438` | AST de bin | Verde esperado |
| `bin/tests/test_labels_fonte_unica.sh:24` | Existência dos testes por aplicação | Verde esperado |
| `bin/tests/test_censo_antes_da_vaga.sh:137` | Entrada do censo, incluindo `juizes.py` | Certificado anterior não serve para a árvore nova. [nao verificado] |
| `bin/tests/test_lei_akita.sh:464` | Mensagem e histórico dos commits | Depende das mensagens finais. [nao verificado] |
| `bin/tests/test_achado_por.sh:15` | Histórico e trailer de commit quando exigível | [nao verificado] |
| `bin/tests/test_deck_tamanho.sh:41` | Contagem de linhas e deck | [nao verificado] |
| `bin/tests/test_publicacao_sem_nome.sh:35` | Repositório publicado e nomes provenientes do banco | [nao verificado] |
| `bin/tests/test_prepush_testa_o_commit.sh:82` | Montagem e publicação da árvore | [nao verificado] |
| `bin/tests/test_wrapper2_lista_fechada.sh:245` | Copia `juizes.py` para a prova do wrapper | Sem novo vermelho identificado |
| `bin/tests/test_papel_prazo_nao_deriva.sh:62` | Comandos cadastrados nos crons | Sem alvo novo identificado |
| `bin/tests/test_esmeril_familias.sh:26` | Contratos e famílias do censo | Sem mudança pertinente identificada |
| `bin/tests/test_suite_impacto_host_mundo.sh:517` | Inventário de fixture e isolamento | Sem mudança pertinente identificada |
| `bin/tests/test_inventario_gerador.sh:6` | Gerador do inventário da grade | Sem mudança pertinente identificada |
| `bin/tests/test_placar_grade.sh:8` | Fixture da grade | Sem mudança pertinente identificada |
| `bin/tests/test_suite_impacto.sh:4` | Testes do seletor de impacto | Sem mudança pertinente identificada |

Nos outros 107 scripts, a busca por pontos de entrada e dependências não identificou uma regra substantiva alterada pelo x_4. O resultado individual de execução permanece [nao verificado]. Todos os nomes abaixo correspondem a `bin/tests/test_<nome>.sh`, enumerados por `bin/suite_impacto_host.sh:20`.

- `acorda`, `agente_no_modelo`, `apagar_residuo_tudo_ou_nada`, `artefato_de_estado`, `avais_na_mesa`, `b3_solta_sozinho`, `baixa_diferida_host`, `bloco_repoe_a_lavra`, `claude_md_regras_preservadas`.
- `codex_estado`, `codex_estado_evento`, `codex_limite`, `codex_n_vagas`, `codex_papel_estado`, `codex_pergunta`, `codex_pergunta_mutantes`, `codex_sonda`, `colher_rc`, `commit_so_o_declarado`, `cortes_registrados`, `crons_na_documentacao`, `crons_sh_nao_passa_o_crontab_do_host`. [nao verificado]
- `deploy_portoes_antes_do_migrate`, `deploy_recusa_conflito`, `deploy_reload_gracioso`, `disco_estado`, `disjuntor`, `disjuntor_agentes_em_fluxo`, `disjuntor_b3cx`, `ensaio_de_dinheiro_sincroniza_lavra`, `ensaio_fora_do_postgres_de_prod`. [nao verificado]
- `fabricante_backlog`, `fabricante_le_a_ordem`, `fabricante_seco`, `fio_estado`, `fonte_unica_antes_do_uso`, `furo_encadeado_ao_cartorio`, `git_b3_direto`, `grep_q_sem_sigpipe`, `handoff_sessao`.
- `hook_esperando_com_prova`, `hook_estado_e_a_coluna`, `hook_le_o_marcador`, `hook_mensagem_em_toda_copia`, `hook_nao_cobra_congelado`, `hook_nao_e_copia`, `hook_nao_escreve_parei`, `hook_nao_para_por_processo`, `hook_parei_casa_id_inteiro`, `hook_parei_com_andavel`, `hook_parei_so_lei`, `hook_parei_trava_o_item_em_curso`, `hook_stop_borda`, `hook_stop_saida_valida`, `hook_stop_vivo`.
- `hora_da_secao_nao_e_futura`, `ia_mapa_ferramentas`, `instrumento_so_com_efeito`, `interrompidas_estado`, `leis_indice`, `medicao_de_cron_nao_expira`, `montagem_vem_do_arvore_do_push`, `nome_numa_varredura`, `orcamento_contexto`, `painel_e_do_code`.
- `pista_admissao`, `pista_certifica`, `placar_conta_o_retido_do_lastro`, `placar_nao_afirma_fora_do_ar`, `pos_push_fecha_o_topo`, `prepush_veredito_e_o_rc`, `prompt_virou_item`, `raia_declarada_no_estado`, `raias_viva`, `rc_sem_colher`, `rc_sem_colher_trava_vencida`, `recusa_estado`, `regua_tickets_padrao_de_fatia`.
- `relato_afirma_com_prova`, `relato_prova_no_stop`, `relato_publica_claude_md`, `reversao_o263`, `rito`, `rm_com_guarda`, `segredo_fora_do_argv`, `selo_espera_processo_morde`, `selo_proporcao`, `smoke_lancadores`.
- `sombra_bloco_falhou_rc`, `sombra_captura_teste`, `sombra_guarda_num_sitio`, `sondas_rollback`, `suite_motivo`, `suite_pista_c16`, `suite_pouso_na_pista`, `suite_rota_pista`, `suite_sh`, `suite_uma_vez_por_arvore`, `teto_construtores_fonte_unica`, `trava_a_vazia_le_a_pausa`, `trava_teste`, `verificador_grava_so_laudo`, `vigia_arvore_delega_no_relato`, `vigia_logins`, `vigia_logins_sem_sobreposicao`, `vigia_sem_veredito`, `volta_intermediaria_rc`.

### O que mais está escondido

**Há três incompatibilidades de publicação que escapam ao selo de import tardio.** O checador compara a existência dos nomes importados em `bin/import_tardio_contra_o_ar.py:197-203`.

| Mistura | Trecho literal que decide | Consequência possível |
|---|---|---|
| View B com serviço A de assinatura antiga | `excluidos=excluidos` (`app/chamados/views_cobrar.py:104`) | `TypeError` |
| Template B com resposta JSON A antiga | `p.excluidos.map(function(e)` (`app/templates/chamados/painel_gestao.html:70`) | Falha da prévia de cobrança |
| Materializador B com marco A antigo | `marcos["holerite_publicado"]` (`app/ponto/management/commands/materializar_turnos.py:41`) | `KeyError` |

Também existe a mistura inversa do último caso. O materializador antigo consultaria `paga` quando esse campo já significa K10, podendo barrar a materialização por marca. (` app/ponto/services/fechamento.py:1929`, hunk de `materializar_turnos.py` em x_4).

A incidência dessas misturas em produção permanece [nao verificado]. A preparação aditiva em A elimina as dependências de assinatura e formato durante B.

## 2. Aval, teto e precedente

**Cabe como decisão técnica de publicação da mesma entrega.** O teto de construção e leitura de produto está gasto. A autorização alcança o recorte da entrega existente e sua certificação pelos portões obrigatórios.

| Lei viva | Trecho que decide |
|---|---|
| PARADA 3 | “Se uma lei do desenho ESCRITA ja responde [...] nao espera” (`CLAUDE.md:199-202`) |
| PARADA 4 | “reprovacao classificada ACHADO, um opus final NOVO e independente que APROVA a volta curada com `ERRO-BOBO <obra>` no handback” (`.claude/skills/paradas-e-avais/SKILL.md:24-28`) |
| PARADA 5 | “DECISAO TECNICA E DO CODE [...] sem aval [...] ordem e encaixe na fila por DEPENDENCIA DE CODIGO” (`.claude/skills/paradas-e-avais/SKILL.md:40-46`) |
| ENTRADA (5) | “Estourado o teto, decide so entre reduzir ao que cabe no teto ou encerrar” (`CLAUDE.md:277-281`) |
| AKITA 9 | “ESCOPO DO AVAL E' LITERAL” (`CLAUDE.md:31-32`) |
| LACO | “sim = mesmo rito antes de qualquer construtor novo, mesmo com arquivo diferente” (`CLAUDE.md:222-228`) |

O precedente específico para o teto está em `app/docs/RELATO.md:1070`:

> a cura e o arquivo gerado pelo proprio selo que faltava na mesma entrega, sem volta nova de construtor nem escopo a mais

O precedente específico para a publicação está em `app/docs/RELATO.md:1063`:

> menor saida pela MENOS-E-MAIS = mi7 em dois pousos pelo deploy existente (fornecedores compativeis, depois consumidores) [nao verificado]

A P14 teve partição hunk a hunk, confirmação posterior do Ronald e publicação de B depois da troca comprovada dos workers de A. (`app/docs/RELATO.md:1064`, `:2384`, `:2424`, `:2431`). O corte de apetite continua aplicável, inclusive conforme `app/docs/CORTES.md:979`.

O aval atual é a opção (a), registrada em `app/docs/CORTES.md:1486`, com teto de uma volta e uma leitura em `app/docs/RELATO.md:1536`. Se a repartição exigir outra construção de produto, esse limite exige o Ronald. A certificação independente das árvores continua obrigatória pelo PRINCIPIO. (`CLAUDE.md:175-178`).

**Impacto para a ENTRADA (2):** 499 chamados de 116 pessoas, conforme x_6, acima do limite de dez pessoas de `CLAUDE.md:268-269`. Dias e minutos por competência [nao verificado].

### Existe saída menor?

Pela leitura, dois pousos pelo deploy existente são a menor saída identificada que fecha o vermelho e preserva o resultado do aval. [nao verificado]

> A CURA, quando ele acusa, e uma so: `bin/deploy.sh`. Nao se "ajusta o selo".

`bin/import_tardio_contra_o_ar.py:20`.

A publicação de A coloca os símbolos e a tabela em produção antes da introdução dos consumidores. O deploy executa o migrate antes do HUP. (`bin/deploy.sh:294-305`).

## 3. Partição dos 25 arquivos

A partição recomendada inclui a preparação das interfaces descobertas acima. Ela requer pequenos trechos transitórios nos arquivos divididos, com a semântica antiga durante A e o texto integral de x_4 depois de B.

| Arquivo | A | B |
|---|---|---|
| `app/chamados/services/cobranca_folha.py` | Assinatura aditiva, exclusões, tratamento sem data. Preservar consulta booleana antiga. `:39-72` | Import e consulta K10, motivo por fonte e prosa definitiva. `:20`, `:47`, `:77-81` |
| `app/chamados/tests/test_cobrar_so_o_que_muda_a_folha.py` | | Ambos os hunks, incluindo a troca do juiz exigido. `:11`, `:157` |
| `app/chamados/tests/test_e4_backfill.py` | | Dublê aceita e repassa `exportacoes=`. `:214-219` |
| `app/chamados/views_cobrar.py` | Acréscimo dos campos JSON da massa, mantendo cobrança antiga. `:89-90`, `:104-113`, `:126-129`, `:154-155` | Recusa individual e prosa K10. `:34-41`, `:96` |
| `app/core/censo_escritas.py` | Todos os hunks. `:43`, `:301`, `:468`, `:510-540`, `:592-595`, `:609-628`, `:637-692` | |
| `app/core/juizes.py` | Pergunta K10, corte e registro. `:189`, `:364`, `:367` | As duas linhas `LEEM`. `:365-366` |
| `app/core/portas.py` | Família e porta da entidade. `:78`, `:512` | |
| `app/core/tests/testes_sem_relogio.txt` | | Retirada de `test_marco_da_competencia.py`, junto com o relógio introduzido no teste. `:385` |
| `app/docs/ARQUITETURA.mmd` | Todos os hunks. `:356-358` | |
| `app/docs/MAPA-JUIZES.md` | Todos os hunks. `:130`, `:198`, `:202` | |
| `app/docs/MAPA.md` | Todos os hunks. `:91`, `:216` | |
| `app/folha/admin.py` | Integral. `:1-56` | |
| `app/folha/migrations/0014_competenciapagaforadosistema.py` | Integral. `:1-96` | |
| `app/folha/models.py` | Imports, modelo e `anotar_vigencia`. `:1-2`, `:77-102`, `:233-259` | |
| `app/folha/services/competencia_paga.py` | Integral. `:1-137` | |
| `app/folha/tests/test_chokepoint_folha_gate.py` | Todos os hunks, incluindo provas do admin e censo. `:13`, `:33`, `:77`, `:91-155` | |
| `app/folha/tests/test_competencia_ja_paga.py` | Integral. `:1-532` | |
| `app/folha/tests/test_competencia_paga_lote2.py` | Integral. `:1-141` | |
| `app/folha/tests/test_consumidores_competencia_paga.py` | Controles do dia, HE, célula e marca sem bloqueio. Detalhamento abaixo. | Testes dos consumidores de cobrança. Detalhamento abaixo. |
| `app/ponto/management/commands/materializar_turnos.py` | Hunk integral, após disponibilizar a chave em A. `:37-42` | |
| `app/ponto/services/fechamento.py` | Fornecer `holerite_publicado` com a evidência antiga de `paga`. `:1915`, `:1931-1937` | Ativar K10 e completar o hunk definitivo. `:1908-1937` |
| `app/ponto/tests/test_feriado_guarda_c11n.py` | | Dublê aceita e repassa `exportacoes=`. `:221-224` |
| `app/ponto/tests/test_marco_da_competencia.py` | | Todos os hunks. `:3`, `:14`, `:22`, `:58-118` |
| `app/templates/chamados/painel_gestao.html` | | CSS e lista de exclusões. `:39`, `:66-75` |
| `bin/sombra_regras_pessoais.py` | Entrada integral das duas colunas. `:107` | |

### Trechos transitórios que decidem a compatibilidade

**Cobrança em A.** Disponibilizar `excluidos`, mantendo o import e a consulta da exportação da main. O ramo verdadeiro pode devolver:

```python
return _excluir('exportada', 'DP', f'{comp.month:02d}/{comp.year}')
```

O argumento é opcional e `_excluir` registra detalhes somente quando a lista foi passada. B ativa a escolha de motivo pelo K10. (`app/chamados/services/cobranca_folha.py:39`, `:54-64`, `:78-81`).

A view de massa passa a fornecer os campos adicionais em A. O template antigo continua apresentando sua prévia anterior. B introduz a lista e a recusa individual. (`app/chamados/views_cobrar.py:107-129`, `app/templates/chamados/painel_gestao.html:66-75`). A ampliação do JSON é observável por consumidores diretos da API. A equivalência da experiência em tela permanece [nao verificado].

**Marco em A.** Acrescentar `holerite_publicado` como a própria evidência antiga de holerite, preservando `paga`, `marco` e `violacoes` da main. Isso permite que o materializador passe a consultar a chave definitiva antes da mudança de significado de `paga` em B. (`app/ponto/services/fechamento.py:1915`, `:1931-1937`, `app/ponto/management/commands/materializar_turnos.py:41`).

O materializador consta como “backfill E3 sob ordem” em `app/config/crons.py:1514`. Sua execução durante a janela de A também precisaria ser excluída. A existência de processo em curso [nao verificado].

### Teste de consumidores dividido [nao verificado]

Em `app/folha/tests/test_consumidores_competencia_paga.py`:

- **A:** controles de HE, ponta pequena, outbox, abandono, folga, aceite, vínculo, cartório e materialização (`:135-677`), preparação de marca (`:689-691`) e controles de pergunta viva, costura, tarefa e vigia (`:758-847`), com os imports e fixtures que utilizam.
- **B:** T1 (`:111-133`), preparação e provas da cobrança R6/R7 (`:680-688`, `:692-757`), imports correspondentes e prosa de conclusão (`:3-4`).

O teste antigo da cobrança continua exigindo o juiz da exportação em A. Sua mudança para o K10 acompanha B. (`app/chamados/tests/test_cobrar_so_o_que_muda_a_folha.py:157`).

### Registros, selos e identidade final

- **Censo e portas em A:** a nova casa do escritor e a detecção de escrita indevida no admin nascem juntas. O censo declara literalmente “em `ModelAdmin.save_model`, `obj.save()`” como escrita atribuível (`app/core/censo_escritas.py:43-46`).
- **Juízes e mapas em A:** o K10 pode constar como autoridade disponível. As linhas que declaram seus dois consumidores entram em B (`app/core/juizes.py:364-367`). O gerador diz expressamente que os leitores efetivos “saem na saida do command e NAO no MAPA.md commitado” (`app/core/management/commands/gerar_diagrama.py:712-716`).
- **B pode ficar inteiro fora de bin e docs**, pois os mapas registram o juiz já fornecido em A e o inventário acompanha o nascimento do modelo. (`app/core/management/commands/gerar_diagrama.py:339-358`, `bin/sombra_regras_pessoais.py:107`).
- **Zero acusados esperado:** A disponibiliza o módulo e o símbolo que B importa em `app/chamados/services/cobranca_folha.py:47` e `app/ponto/services/fechamento.py:1917`. A execução contra o hash intermediário real permanece [nao verificado]. A simulação informada em x_1 usou a candidata inteira como ar.
- Identidade byte a byte da árvore final com x_4, suites intermediárias, mutantes e selos executados [nao verificado].

A condição entre os pousos é a troca comprovada dos workers das três cascas. O deploy contém o ramo: [nao verificado]

```sh
[ -z "$velhos" ] && { echo "  aviso $c: nao consegui listar workers antes do HUP"; continue; }
```

`bin/deploy.sh:341`.

Portanto, a confirmação positiva da troca é indispensável antes do merge de B, como na P14 (`app/docs/RELATO.md:2424`). A aprovação das duas árvores depende dos portões já existentes.

## 4. Marca gravada entre A e B

**Cabe aviso simples ao DP/admin, mesmo com os dois pousos no mesmo dia.** A tela de A permite marcar e desfazer (`app/folha/admin.py:49-56`), enquanto a ativação da cobrança depende da mudança em `app/chamados/services/cobranca_folha.py:78-81`.

Texto suficiente:

> O cadastro já registra a competência paga fora do sistema. A suspensão da cobrança começa após a conclusão do segundo pouso. Até lá, o cadastro pode ser consultado e desfeito. [nao verificado]

O aviso simples é uma saída expressamente prevista em `CLAUDE.md:270-272`. O intervalo entre A e B em produção permanece [nao verificado].

## 5. Ordem de volta e sombra

**Reverter B, provar a troca dos workers, depois avaliar a volta de A.** A ordem preserva as dependências de publicação descritas em `bin/deploy.sh:330-351`.

Reverter somente B deixa:

- Cadastro, marcas ativas e inativas, autoria, motivos e trilha. (`app/folha/models.py:77-102`, `app/folha/services/competencia_paga.py:94-137`).
- Cobrança pela regra anterior e marco pela evidência anterior. (`app/chamados/services/cobranca_folha.py:78`, `app/ponto/services/fechamento.py:1929`, recorte A).
- Modelo, migrat

[truncado em 20000 de 22266 caracteres]

## 23/12 14:35 · sessao ec759a68fda3 · - · - · origem=Ronald (tmux)

- A chamada solicitada deriva fechamento em memória, inclusive sob guarda, com `grava=False`. A escrita mensal e de `DiaPago` ficam em ramos excluídos pelas flags. `app/ponto/services/fechamento.py:755-766,801-818,1184-1201,1389-1506,1570-1576`.
- Há mensagens de log possíveis durante leitura, inclusive nome numa falha. O SaaS possui `RotatingFileHandler` em `/app/logs/ponto.log`. Suprimir logging no processo da sonda e usar `propagar_falha=True`. `app/ponto/services/fechamento.py:1100-1101,1272-1273,1586-1594`, `app/config/settings/saas.py:160-183`.
- O fechamento consulta células diretamente e consulta outra vez através da grade. Para o contrafactual integral, substituir somente os objetos `CelulaDia` correspondentes à ata rejulgada em memória, instrumentando temporariamente `ModelIterable.__iter__`. `app/ponto/services/fechamento.py:849-850,1304-1305`, `app/folha/export.py:329-339`, `app/escala/services/leitor_celula.py:494-518`. Execução dessa instrumentação [nao verificado].
- Comparar o gravado mensal, a leitura atual sem substituição e a leitura com substituição. O efeito isolado da ata é a diferença entre as duas leituras atuais. A soma de efeitos individuais pode divergir do efeito do grupo [nao verificado].
- Os três mapas diários de minutos devidos podem ser coletados de `por_dia_da_grade`, na chamada real do fechamento. A porta de lavratura diária escreve, portanto não deve ser chamada. `app/ponto/services/fechamento.py:1338-1342`, `app/ponto/services/dia_pago.py:380-421`. Os campos diários restantes são calculados na lavratura, sem retorno de linhas diárias pela porta mensal. `app/ponto/services/dia_pago.py:147-382`, `app/ponto/services/fechamento.py:1389-1395`.
- A comparação de rubricas emitíveis deve utilizar `eventos_do_fechamento_da_competencia`. A rubrica 8069 é desconto de atraso mais saída antecipada. Horas extras, folga, noturno e intrajornada são acréscimos. DSR reflexo é derivado no Domínio. `app/folha/export.py:388-475`.
- Pagamento efetivamente realizado, tempo de execução e quantidade atual de divergências [nao verificado].

## 23/12 14:35 · sessao 92f838ee8b28 · V3-BATERIA-DE-CASOS-PELA-REGRA · verificador · origem=Code

RESUMO: achado | bloqueia 0 | fila 3 | proximo: colher suite inteira | onde: app/ponto/tests/test_o62_pausa_sem_marco_no_dia.py:306

## 1. Retirada dos quatro bloqueios

| Bloqueio anterior | Veredito |
|---|---|
| S2 — vigência e classificação | Retirado. `app/ponto/tests/test_v3_dobra_split_noturno_porta.py:220–241` |
| col1023 — resposta contrária à L-084 | Retirado. O arquivo termina na linha 733. `app/ponto/tests/test_intervalo_pre_assinalado_contrato.py:733` |
| col879 — geometria e decisão | Retirado. `app/ponto/tests/test_o280_bateria_da_lei.py:6304` |
| col879 — montagem e controle | Retirado junto com o caso. `app/ponto/tests/test_o280_bateria_da_lei.py:6304` |

Os quatro bloqueios de conteúdo desapareceram. Os imports adicionados pelo diff têm uso nos casos restantes. Persiste uma provável sobra nominal de S2, registrada na fila 3. `app/ponto/tests/test_v3_dobra_split_noturno_porta.py:30`, `:33`, `:183`, `:229`, `app/ponto/tests/test_o62_pausa_sem_marco_no_dia.py:305`.

A comparação independente contra a main `b83ca6726` permanece [nao verificado], pois a cópia veio sem metadados Git.

## 2. Contas refeitas pela regra

| Caso | Conta manual | Veredito |
|---|---|---|
| S1 | CLT, 6x1. 00–04 = 240; 05–08 = 180 de prorrogação. Total 420 × 60 ÷ 52,5 = **480 legais**. | Correto. `app/docs/LEIS.md:85`, `app/docs/PROMPTS.md:1937`, `app/ponto/tests/test_v3_dobra_split_noturno_porta.py:192–224` |
| S4 — vínculo antigo | 12x36, CCT cadastrada, pausa 21–22. Janela noturna 22–05 = 420 × 1 = **420 legais**. | Correto. `app/docs/LEIS.md:86`, `app/ponto/tests/test_inventario_escala.py:58–72`, `:85–89` |
| S4 — vínculo novo | 6x1. 22–02 = 240; 03–05 = 120. Total 360 × 60 ÷ 52,5 = **411,428571 legais**. | Correto. `app/docs/LEIS.md:86`, `app/ponto/tests/test_inventario_escala.py:505–515` |
| Sábado | 08–12 = 240. Override sem pausa, piso legal zero. Resultado **240 minutos integrais**. | Correto. `app/docs/LEIS.md:71`, `:82`, `app/escala/models.py:6–15`, `:307–317`, `app/ponto/tests/test_o62_pausa_sem_marco_no_dia.py:277–295` |
| col211 | 19–07 = 720. Pausa 21–22 = 60. A saída repetida de 21:02 dista dois minutos do marco, enquanto 21:00 coincide com ele. Resultado **660 minutos**. | Correto. `app/docs/CORTES.md:737`, `app/ponto/tests/test_bateria_lavratura.py:1605–1626` |

## 3. Expected failures e provas

| Caso | Asserção normativa | Gêmeo de hoje |
|---|---|---|
| S1 | 420 minutos de relógio | 240 de relógio e 274,285714 legais. `app/ponto/tests/test_v3_dobra_split_noturno_porta.py:234–241` |
| S4 | 420 legais no plantão antigo | 480 legais no plantão antigo; ambos exigem 411,428571 no novo. `app/ponto/tests/test_inventario_escala.py:535–542` |
| Sábado | `(0, 0, 0, 240)` | `(0, 60, 0, 240)`. `app/ponto/tests/test_o62_pausa_sem_marco_no_dia.py:300–310` |

Os três gêmeos executam os mesmos auxiliares, incluindo cadastro, consultas e asserções intermediárias. A divergência está nas asserções normativas. `app/ponto/tests/test_v3_dobra_split_noturno_porta.py:234–241`, `app/ponto/tests/test_inventario_escala.py:518–542`, `app/ponto/tests/test_o62_pausa_sem_marco_no_dia.py:302–310`.

O recorte fornecido terminou com 320 testes, 15 skips, 16 expected failures e `rc=0`. Os tracebacks individuais e a vinculação independente da execução ao hash desta cópia permanecem [nao verificado]. `x_3_recorte.txt:1–2`. [nao verificado]

**col211:** o mutante MA derrubou precisamente o teste novo, com uma única falha em 53 testes. Isso demonstra sensibilidade à mutação. O valor efetivo produzido pelo mutante nesta volta permanece [nao verificado]. `x_3_recorte.txt:3`. [nao verificado]

## 4. Relógio, cadastro e regressões

- **Relógio:** congelado nos quatro casos, com datas explícitas. `app/ponto/tests/test_bateria_lavratura.py:1604`, `app/ponto/tests/test_inventario_escala.py:25`, `:494`, `app/ponto/tests/test_o62_pausa_sem_marco_no_dia.py:260`, `app/ponto/tests/test_v3_dobra_split_noturno_porta.py:182`.
- **Cadastro:** nomes de fixture e registros criados pelos próprios testes. A origem fictícia dos identificadores numéricos e sua eventual correspondência com pessoas reais permanecem [nao verificado]. `app/ponto/tests/test_inventario_escala.py:503`, `app/ponto/tests/test_v3_dobra_split_noturno_porta.py:203`, `app/ponto/tests/test_o62_pausa_sem_marco_no_dia.py:274`, `app/ponto/tests/test_bateria_lavratura.py:454`.
- **Regressões:** nenhuma demonstrada pelo recorte fornecido. Suíte inteira [nao verificado]. `x_3_recorte.txt:2`. [nao verificado]

## 5. Fila

1. **col211 — alcance da referência.** A LEI-PAR-ANINHADO trata de pausa interna completa. A fixture cobre uma saída repetida dentro da pausa externa. O número 660 encontra respaldo no corte de preferência pelo marco. `app/docs/PROMPTS.md:2003`, `app/docs/CORTES.md:737`, `app/ponto/tests/test_bateria_lavratura.py:1614`.

2. **Sábado — vizinho concorrente.** O teste antigo exige 60 minutos para override fixo vazio. A futura correção do leitor datado precisará alinhar esse contrato ao gabarito normativo novo. `app/ponto/tests/test_o62_pausa_sem_marco_no_dia.py:204–205`, `:310`.

3. **Sobra nominal de S2.** A classe `NoturnoProrrogadoEIntraMistaTest` conserva a expressão `IntraMista` embora seus métodos cubram somente S1. A origem exata desse nome na volta anterior permanece [nao verificado]. `app/ponto/tests/test_v3_dobra_split_noturno_porta.py:183–241`.

**Veredito:** liberado pelo conteúdo dos quatro casos. Resultado da suíte inteira [nao verificado]. [nao verificado]

_6850 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
