# CODEX-ESTADO

> Ultima resposta processada: **30/12/2026 19:10** · publicado em **30/12/2026 19:10** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 30/12 19:10 · sessao 7f7a2d5df50e · CENTRAL-DE-ACAO-LISTA-F5 · construtor · origem=Code

RESUMO: verde | proximo: verificação pelo Code e Opus | onde: app/chamados/services/acoes_chamado.py:63

**RED — BASE (rc 1)**

```text
select_for_update: total=95 sob_atomic=93 arquivos=39 VIOLACAO=2
  VIOLA chamados/services/acoes_chamado.py:351::_quadro_gps
  VIOLA chamados/services/acoes_chamado.py:62::reler_chamado_vivo
```

**Depois (rc 0)**

```text
select_for_update: total=95 sob_atomic=95 arquivos=39 VIOLACAO=0
```

Verificador executado nos dois estados (`bin/atomicidade_da_porta.py:97`).

- Posto travado dentro do `atomic` (`app/chamados/services/acoes_chamado.py:63`).
- Alertas materializados dentro do `atomic` (`app/chamados/services/acoes_chamado.py:354`).
- Transação externa do ato preservada (`app/chamados/views_resolver.py:697`). Duração efetiva das travas em banco [nao verificado].

**Mutante:** remover os dois blocos `atomic`, mantendo suas leituras. A BASE demonstra o RED correspondente.

**Conta do diff:** 7 adições + 2 remoções = **9 linhas de produto, 0 de teste** (`app/chamados/services/acoes_chamado.py:62` e `:353`). Diff entregue na cópia, sem commit.

## 30/12 19:06 · sessao 26695a7f6261 · CONSTRUTOR-FORA-DA-VPS-1012-0352 · leitura · origem=Code

RESUMO: achado | bloqueia 3 | proximo: completar as medidas das viradas | onde: x_5_cliente.py:39-43, x_5_ensaio.sh:64-67,144-158

**CAMINHO, EM ORDEM**

1. Montagem por ID com builder clássico e bibliotecas da imagem de três meses atrás: funcionamento [nao verificado]. x_5_ensaio.sh:47,99-104.
2. O healthcheck do Postgres pode passar durante a inicialização temporária pelo socket local, antes de aceitar TCP. x_5_ensaio.sh:110-112.
3. A criação do cliente prevê criação automática do schema e suas migrations. Os limites são 832 MiB para a semente e 640 MiB para o banco. Duração e consumo real [nao verificado]. app/tenants/models.py:21, app/tenants/test_isolamento.py:20, x_5_ensaio.sh:110-112.
4. Os campos da semente conferem, inclusive a senha sem troca obrigatória e o login textual. app/colaboradores/models.py:265-267,353-355,1034-1074, app/core/identifiers.py:81-94.
5. O login do aplicativo aceita os campos enviados e retorna `tokens.access`. app/api/views_core.py:199-245.
6. A batida de 45 horas atrás cabe na janela de 48 horas. Os seis minutos entre pedidos superam a trava de repetição. app/api/hora_do_aparelho.py:138-146, app/api/views_core.py:534-548, app/ponto/registro_batida.py:56-62.
7. `/health/` devolve o schema esperado. A versão é carimbada pelo middleware do ensaio. app/core/views.py:1303-1306, x_5_semente.py:4-9.
8. Caddy em `:80` com `auto_https off`, DNS interno e cópia dos estáticos por tar: funcionamento efetivo [nao verificado]. x_5_ensaio.sh:107-108,118-128.
9. O comando longo pode terminar enquanto B ainda está subindo. Nesse caso a linha 141 encerra o ensaio antes da troca. x_5_ensaio.sh:138-143.
10. Apenas A roda migrations. Uma B com migrations pendentes pode passar pelo portão sem ter seu banco preparado. x_5_ensaio.sh:112-113,140, x_5_semente.py:15-20.

**OS TRÊS BLOQUEIOS DA MEDIDA**

- **1. Medidas das viradas.** Falhas e misturas são somadas pelo ensaio inteiro. Memória e disco também têm um pico geral. Os segundos incluem preparação, recarga e confirmação. Faltam os números separados de ida e volta. x_5_cliente.py:39-43, x_5_ensaio.sh:31,65-67,139-146.
- **2. Estáticos.** Só A é conferida depois de sair. O manifesto ainda contém referências sem versão que escapam da expressão de captura da página. app/static/manifest.json:12,18, x_5_cliente.py:47-49, x_5_ensaio.sh:144-146.
- **3. Resultado interrompido.** Falha em `probe`, `ack`, `wait` ou timeout encerra pelo `set -e`. O resultado recebe o código e a etapa, mas perde a consolidação dos pedidos já feitos. x_5_ensaio.sh:2,16-37,60,141-157.

O contador de mistura aceita A ou B durante a transição, evitando falso positivo pela chegada de uma resposta iniciada antes da troca. Contudo, também aceita tela servida por A e batida por B durante toda essa janela. Divergências entre os dois cabeçalhos e o marcador HTML são detectadas. x_5_cliente.py:56-63.

Os três defeitos plantados têm as recusas previstas por leitura, códigos 32, 33 e 31. Resultado efetivo [nao verificado]. x_5_semente.py:12-20, x_5_ensaio.sh:148-154.

**TROCAS PONTUAIS**

- x_5_ensaio.sh:111 — `again docker exec pele-db pg_isready -U pele -d pele` → `again docker exec pele-db pg_isready -h pele-db -U pele -d pele`. Confere prontidão TCP.
- x_5_ensaio.sh:138 — `time.sleep(90); assert` → `time.sleep(90); exec("while not Path(\"/tmp/trocou\").exists(): time.sleep(1)"); assert`. Mantém o comando longo vivo até a troca.
- x_5_ensaio.sh:141 — `route b reload; phase b "$vb"` → `route b reload; docker exec pele-core-a touch /tmp/trocou; phase b "$vb"`. Libera o comando após a recarga.
- x_5_ensaio.sh:140 — `probe pele-ui-b:8000 pele-core-b:8000 "$vb" >/dev/null` → `probe pele-ui-b:8000 pele-core-b:8000 "$vb" > "$d/estaticos-b"`. Guarda os estáticos da página B.
- x_5_ensaio.sh:146 — após `heavy docker stop -t 40 pele-core-b pele-ui-b`, inserir `docker exec -i pele-cliente python cliente.py old < "$d/estaticos-b" || bad=1`. Confere a retenção na volta.
- x_5_ensaio.sh:113 — antes de `exec gunicorn` na casca core, inserir `python manage.py migrate_schemas --tenant --check;`. Barra candidata com migration pendente, conforme a porta existente em bin/deploy.sh:166.

**TEMPO E TETO**

- Há pelo menos 98 segundos de esperas explícitas, além das duas montagens, migrations, inicializações e requisições. Duração total [nao verificado]. x_5_ensaio.sh:104,112,135,138.
- O corte é de 23 minutos e inclui as montagens. Pode interromper antes das medidas finais. x_5_ensaio.sh:64,71.
- Com os dois pares de cascas ativos, o teto conjunto é **4.288 MiB**, incluídos banco, Caddy e cliente. Consumo efetivo [nao verificado]. x_5_ensaio.sh:110,113,128-129.
- Os anexos somam 261 linhas. Restam nove até o teto autorizado. As trocas pontuais ajudam, mas ainda é preciso resolver os três bloqueios de medição. x_5_ensaio.sh:158, x_5_cliente.py:64, x_5_semente.py:39, x_7_aval_novo.txt.

## 30/12 19:06 · sessao 6e6749c4c967 · ESMERIL-DA-FABRICA · construtor · origem=Code

RESUMO: achado | proximo: revisão do contrato de execução e recibos | onde: bin/suite_impacto_host.sh:49

Nenhum arquivo foi alterado e nenhum teste foi executado. A implementação e a certificação de H-1 a H-9 permanecem pendentes [nao verificado]. [nao verificado]

## 30/12 19:06 · sessao 6ae7d8b3f5ea · ESMERIL-DA-FABRICA · construtor · origem=Code

RESUMO: achado | proximo: revisar a implementação autorizada | onde: bin/suite_impacto_host.sh:49-68

Nenhuma alteração foi realizada. Implementação, RED, testes e contagem do diff permanecem [nao verificado]. [nao verificado]

## 30/12 19:06 · sessao 435ff246e81d · CENTRAL-DE-ACAO-LISTA-F5 · construtor · origem=Code

RESUMO: verde | proximo: Code certificar RED, mutantes e suíte | onde: app/chamados/tests/test_resolver_texto_em_portugues.py:12

**Construção entregue na cópia, sem commit.** [nao verificado]

### X-1 a X-5

- **X-1.** Fonte única para os dois textos autorizados nas quatro apresentações, preservando o texto da disputa. `resolver.py:270,288`, `resolver_caso.py:177`, `resolver_lavrado.py:176`.
- **X-2.** Aviso restrito ao crivo do relógio, com menção a Outro horário condicionada ao ato disponível. `resolver_caso.py:131-136`.
- **X-3.** `resolver.py` não pede nomes novos. `resolver_caso.py` e `resolver_lavrado.py` consultam opcionalmente `resolver.texto_do_chamado`, preservando o fallback caso o módulo carregado seja da versão anterior. `resolver_caso.py:25,177`, `resolver_lavrado.py:176`.
- **X-4.** `subcategoria` incluída na consulta existente. `resolver_lavrado.py:70`.
- **X-5.** Testes com `Cena`, cobrindo as quatro apresentações, disputa, acervo, 07:00, 00:00, disputa fechada e outros avisos. `test_resolver_texto_em_portugues.py:12,53`. [nao verificado]

### Conta de linhas

| Arquivo | Entram | Saem |
|---|---:|---:|
| `resolver.py:270` | 11 | 1 |
| `resolver_caso.py:131` | 11 | 4 |
| `resolver_lavrado.py:70` | 4 | 2 |
| `test_resolver_texto_em_portugues.py:1` | 80 | 0 |

**Produto: 26/40. Testes: 80/90.** Arquivo novo contabilizado com `git diff --no-index --numstat`. [nao verificado]

### RED e cinco mutantes para o Code

| Defeito a plantar | Asserção que deve cair |
|---|---|
| Apagar a tradução de `nunca_bateu` | Teste das quatro apresentações, linhas 36, 40 e 45 | [nao verificado]
| Apagar a tradução de `turno_aberto_24h` | Mesmo teste, linhas 36, 40 e 45 | [nao verificado]
| Retirar `subcategoria` da consulta | Teste do campo diferido, linha 50 | [nao verificado]
| Apagar a tradução do crivo | Comparação do aviso, linha 70 |
| Mencionar Outro horário incondicionalmente | Comparação do aviso com disputa fechada, linha 70 |

Na BASE, os RED esperados são as comparações das frases antigas com as autorizadas e do detalhe técnico com o aviso em português. `test_resolver_texto_em_portugues.py:36,40,45,70`.

Sintaxe dos quatro arquivos conferida por AST. RED, mutantes e suíte **[nao verificado]**, conforme o rito. [nao verificado]

## 30/12 19:05 · sessao 15c87fc9c8e6 · CONSTRUTOR-FORA-DA-VPS-1012-0352 · leitura · origem=Code

RESUMO: achado | bloqueia 4 | proximo: corrigir e reconferir | onde: x_5_ensaio.sh:52-70

### Conferência dos comandos Docker

| x_5_ensaio.sh | Comando | Veredito |
|---|---|---|
| :13-14 | `ps`, `container inspect`, `image ls` | Seguro, somente leitura. A fotografia das imagens perde as etiquetas. |
| :23,25 | `inspect` | Seguro, confere o proprietário. |
| :26 | `container rm -f` | Protegido pela etiqueta, mas consulta e remoção são operações separadas. |
| :26 | `image rm --no-prune` | Preserva imagens-pai e camadas compartilhadas referenciadas pela casa. |
| :26 | `network rm`, `volume rm` | Protegidos pela etiqueta; mesma ressalva de concorrência. |
| :42,44 | `info`, `container inspect` | Somente leitura. |
| :45 | `ps`, `image ls`, `network ls`, `volume ls` | Somente leitura; detecta nomes anteriores. |
| :47-50 | `image inspect` | Preserva as três imagens de origem; falha de inspeção pode passar nas linhas 49-50. |
| :55 | `inspect` | Verifica ausência, mas não reserva o nome. |
| :57 | `run` | Nome próprio, etiqueta, sem download, sem porta publicada. Depende da propriedade da rede e dos volumes. | [nao verificado]
| :65-66 | `ps`, `stats` | Somente leitura, limitado pela etiqueta. |
| :101 | `build` | Etiquetas `pele/a` e `pele/b`; pode sobrescrever etiqueta concorrente. Rede do RUN desabilitada. |
| :102 | `image inspect` | Somente leitura. |
| :107-108 | `network create`, `inspect` | Criação própria pretendida. `Internal` sozinho não comprova isolamento do host. |
| :109 | `volume create` | **Risco.** Docker pode devolver volume preexistente com o mesmo nome. |
| :111,114-117 | `exec` | Alvos do ensaio, sujeitos à propriedade dos nomes. |
| :118 | `exec`, `cp`, `cp` | Cópia de estáticos entre contêineres do ensaio. |
| :122-125 | `cp`, `exec`, `exec`, `exec` | Configuração e recarga exclusivamente no `pele-caddy`, se próprio. |
| :130,132,135 | `exec` | Inicialização, cliente e morte de worker dentro do ensaio. |
| :138-139,141-142 | `exec` | Comando longo e verificações dentro do ensaio. |
| :143 | `stop` | Para os dois nomes A, sem conferir novamente a propriedade. |
| :144 | `exec` | Cliente do ensaio. |
| :145 | `start` | Religa os dois nomes A, sem conferir novamente a propriedade. |
| :146 | `stop` | Para os dois nomes B, mesma ressalva. |
| :148,150-151,153 | `exec` | Defeitos plantados dentro dos contêineres próprios, condicionados à propriedade. |
| :154 | `cp`, `cp` | Copia arquivos da área do ensaio. |
| :155-157 | `exec`, `exec`, `exec` | Encerramento e contagem dentro do ensaio. |

### Quatro bloqueantes

1. **Propriedade e interrupção.** Os nomes diferem dos da produção e variáveis vazias são barradas em parte por `set -u` e `reg`. Porém, a trava é por diretório, os nomes são fixos e existe intervalo entre inspeção e criação. SIGKILL ou queda pode deixar recursos e operações do daemon em andamento. A próxima rodada recusa os nomes restantes. A limpeza pode devolver 75 mesmo com erro. (x_5_ensaio.sh:2,6,19-40,45-57,101,107-109)
2. **Isolamento e credenciais.** Os containers recebem senhas inventadas, sem bind da casa. O banco publicado da produção está no loopback, mas o Caddy publica 80/443 no host. Alcance pelo gateway da rede interna [nao verificado]. O cliente Docker pode ler sua configuração habitual, inclusive proxies. A imagem-base usa `COPY . .` e seu ambiente e conteúdo reais [nao verificado]. O `.dockerignore` de `app/` não governa o contexto `$p`. (x_4_compose.txt:16-17,60-62; x_5_ensaio.sh:10-11,73-77,99-109; app/Dockerfile:40; app/.dockerignore:11-22) [nao verificado]
3. **Prioridade da máquina.** O monitor pede saída 75 quando encontra ocupação. `pgrep` não casa normalmente com o próprio roteiro, mas pode casar com o lançador local de uma suíte remota. Pode perder chamadas locais por outro caminho. A casa já identifica ocupação por trava, inclusive fila. A reserva `vm_reservada` e a coordenação com todos os lançadores [nao verificado]. Falta garantir a entrega da máquina após a limpeza. (x_5_ensaio.sh:52-69; bin/trava_teste.sh:11-22,235-275; bin/suite.sh:827,888; bin/sombra_trava.sh:2-14; bin/suite_impacto_host.sh:16-55; eval/noturno.py:56-83)
4. **Recursos.** Os limites simultâneos dos contêineres somam **4.288 MiB**, nos processadores 4-7, corretamente separados de 0-3. Trabalho do host e daemon pode consumir outros processadores. O disco raspado mostra 241G usados e 74G disponíveis: a fórmula considera 315G, permitindo aproximadamente 11G adicionais, contra 21G pelo total bruto de 328G. É conservadora pelo total bruto e a reserva inicial de 8 GiB cabe. Porém, é previsão sem teto de escrita. O intervalo de amostragem e uma operação longa permitem ultrapassar 80%. (x_2_maquina.txt:39-45,53-56; bin/recursos.sh:39-41; x_5_ensaio.sh:53-70,101,110-149)

### TROCAS

- **x_5_ensaio.sh:5** — antigo `cd "$(dirname "$0")"` → novo `cd -P -- "$(dirname "$0")"; [[ $PWD == /home/ronald/saas-hasner/logs/CONSTRUTOR-FORA-DA-VPS/pele ]] || exit 2`. Evita rodar em outra pasta e perder a exclusão mútua.
- **x_5_ensaio.sh:11** — antigo `unset DOCKER_CONTEXT` → novo `unset DOCKER_CONTEXT DOCKER_TLS_VERIFY DOCKER_CERT_PATH; mkdir -m 700 "$d/docker"; export DOCKER_CONFIG="$d/docker"`. Evita usar configuração Docker habitual.
- **x_5_ensaio.sh:14** — antigo `snapi() { docker image ls -aq --no-trunc | sort -u; }` → novo `snapi() { docker image ls -a --no-trunc --format '{{.Repository}}:{{.Tag}} {{.ID}}' | sort -u; }`. Detecta perda ou troca de etiqueta.
- **x_5_ensaio.sh:13** — antigo `{{.Id}} {{.Name}} {{.State.StartedAt}}` → novo `{{.Id}} {{.Name}} {{.Image}} {{.State.Status}} {{.State.StartedAt}}`. Detecta parada e troca de imagem.
- **x_5_ensaio.sh:49** — antigo `[[ -z $(docker image inspect "$base" --format '{{range $k,$v := .Config.Volumes}}{{$k}}{{end}}') ]]` → novo `vols=$(docker image inspect "$base" --format '{{range $k,$v := .Config.Volumes}}{{$k}}{{end}}'); [[ -z $vols ]]`. Impede aceitar inspeção que falhou.
- **x_5_ensaio.sh:109** — antigo `docker volume create --label "$owner" "$n"` → novo `docker volume create --label "$owner" "$n"; [[ $(docker volume inspect "$n" --format '{{index .Labels "pele.run"}}') == "${d##*/}" ]]`. Recusa reutilização de volume alheio.
- **x_5_ensaio.sh:34** — antigo `if ((erro && rc!=75));` → novo `if ((erro));`. Impede apresentar limpeza defeituosa como saída normal 75.
- **x_5_ensaio.sh:35** — antigo `rm -rf -- "$d"` → novo `((erro)) || rm -rf -- "$d"`. Preserva o inventário para recuperação.
- **x_5_ensaio.sh:70** — antigo `guard 8388608` → novo `taskset -pc 4-7 "$$" >/dev/null; guard 8388608`. Restringe o trabalho do lançador e seus filhos; o daemon permanece separado.

As trocas reduzem o risco, mas ainda é necessário fechar a propriedade por identidade, a recuperação após queda, o isolamento do host, a prioridade da fábrica e o limite de disco. **Ensaio ainda sem verde.** (x_5_ensaio.sh:16-70,99-109) [nao verificado]

## 30/12 19:05 · sessao b81562477e9b · ESMERIL-DA-FABRICA · construtor · origem=Code

RESUMO: achado | proximo: encaminhar a implementação dos controles de pouso para revisão autorizada | onde: bin/suite_impacto_host.sh:68

Posso ajudar a especificar e revisar os contratos de execução, contagem e recibo. Nesta rodada, nenhuma alteração foi aplicada aos scripts ou testes [nao verificado]. [nao verificado]

H-1 a H-9 permanecem pendentes. Não executei testes nem alterei a cópia. [nao verificado]

## 30/12 19:04 · sessao 601423e51a81 · ESMERIL-DA-FABRICA · construtor · origem=Code

RESUMO: achado | proximo: construir e verificar os tres arquivos | onde: bin/selos_pouso.py [nao verificado]

A construção e os testes permanecem pendentes. Nenhuma alteração foi realizada. [nao verificado]

## 30/12 19:04 · sessao 3a338d97c71c · CENTRAL-DE-ACAO-LISTA-F5 · construtor · origem=Code

RESUMO: achado | proximo: Code executar RED-CERTO e opus verificar | onde: app/chamados/services/acoes_chamado.py:35

Cura escrita na cópia, sem commit. Execução da suíte e dos mutantes [nao verificado]. [nao verificado]

## G-1 a G-6

- **G-1.** Assinatura única do quadro inteiro, construída com os objetos apresentados na gaveta. `app/chamados/services/acoes_chamado.py:341`, `app/chamados/services/resolver_caso.py:425`.
- **G-2.** Posto, colaborador e alertas protegidos até a decisão. Uma transferência durante a espera exige nova abertura. `app/chamados/services/acoes_chamado.py:55`, `app/chamados/services/fio.py:978`.
- **G-3.** Frase histórica compartilhada pela tela, nota e duas auditorias. `app/chamados/services/acoes_chamado.py:335`, `app/chamados/services/acoes_chamado.py:405`.
- **G-4.** Sem batidas de pé, sobra Responder e encerrar. Aceite direto é recusado e o encerramento reconfere a ausência. `app/chamados/services/resolver_caso.py:439`, `app/chamados/services/fio.py:989`, `app/chamados/services/fio.py:1294`.
- **G-5.** `resolver_caso` e `fio` acessam `_quadro_gps` pelo módulo já importado. Os demais imports usam símbolos existentes de `colaboradores.models` e `ponto.services.geofence`. `app/chamados/services/acoes_chamado.py:60`, `app/chamados/services/acoes_chamado.py:343`.
- **G-6.** Testes escritos com controle do quadro intacto, relógio fixo e segunda conexão. `app/chamados/tests/test_resolver_atos.py:225`, `app/chamados/tests/test_resolver_atos.py:529`.

## Ordem das travas

Posto → Colaborador → Disputa → Chamado → Alertas por PK → Batida na recusa.

A porta global reserva também a etapa Pergunta quando solicitada. `app/chamados/models.py:3264`, `app/chamados/services/acoes_chamado.py:62`, `app/chamados/services/acoes_chamado.py:351`, `app/ponto/registro_batida.py:354`.

Nos escritores examinados, a edição do posto precede a atuação sobre o colaborador, e a edição da batida trava primeiro o colaborador. O reconciliador de alertas escreve somente o carimbo do alerta. A ordem interna das linhas do seu UPDATE em lote permanece [nao verificado]. `app/colaboradores/services/feriado_do_posto.py:348`, `app/ponto/services/flip_batida.py:30`, `app/ponto/management/commands/reconciliar_alertas_geofence.py:52`.

## Seis defeitos a plantar

| Mutante | Teste e RED esperado | [nao verificado]
|---|---|
| 1. Voltar à assinatura dos IDs de pé | `test_resolver_atos.py:225` — o ato sobre quadro alterado retorna sucesso. |
| 2. Omitir a frase histórica na tela ou na trilha | `test_resolver_atos.py:305` — falha a conferência da frase. |
| 3. Oferecer aceite com zero batidas | `test_resolver_decide.py:619` — falha a lista de atos esperados. |
| 4. Remover a guarda do aceite direto | `test_resolver_atos.py:246` — o POST vazio retorna sucesso. |
| 5. Remover a reconferência ao encerrar | `test_resolver_atos.py:246` — encerra após a devolução da batida. |
| 6. Retirar a trava do posto ou do alerta | `test_resolver_atos.py:529` — a segunda conexão consegue alterar a linha. |

## Apetite

Contagem conferida por `git diff --numstat` contra `03d1f1b5b8bbbac66e43c0db2fc2432d75bb15b2`.

| | Entradas | Teto | Saldo |
|---|---:|---:|---:|
| Produto | 156 | 165 | 9 |
| Testes | 220 | 220 | 0 | [nao verificado]

`git diff --check` e análise sintática dos cinco arquivos Python passaram. Certificação funcional pelo Code e pelo opus [nao verificado].

**PERGUNTAS DE LEI: 0**

## 30/12 19:02 · sessao bd5cab36f1c1 · RESOLVER-CONFIRMAR-DIZ-QUANTAS · leitura · origem=Code

RESUMO: verde | proximo: construir aviso das outras respostas prontas | onde: app/chamados/services/resolver_caso.py:124

**1. MEDIDA — produção, 30/12**

- 85 de 2.033 perguntas com Confirmar em caso aberto (4,18%), distribuídas por 52 chamados, 11 disputas e 11 colaboradores. Denominador de chamados distintos [nao verificado].
- Respostas adicionais por clique: 24 levam 1, 25 levam 2, 14 levam 3, 8 levam 4 e 14 levam 13. Fonte: `CONTA` da sonda anexada.
- Motivos do Confirmar: `orfao_14h` 27, `batida_fora_escala_grave` 18, `intervalo_saida` 16, `saida_sem_entrada` 13, `intervalo_volta` 11. Fonte: linhas `LEVA` anexadas.
- As outras respostas estão validadas há 21–110 dias: órfão 50–110, saída sem entrada 83–93, intervalo 84–93, foto ausente 46–48, batida fora da escala 21–37. Fonte: sonda anexada. Tentativas anteriores de gravação [nao verificado].
- Há ainda 28 de 822 Confirmar fora de caso aberto. A sonda terminou com ERROS 0.
- O resultado é compatível com `perguntas_prontas_da_disputa` (app/chamados/services/materializacao.py:2450). O fonte `s.py` não está na cópia. Sua chamada efetiva [nao verificado].
- A sonda mede candidatas, sem demonstrar gravações realizadas, efeitos do par ou do fecho. Nas linhas com total 13, somente 12 outras aparecem discriminadas.

**2. CONJUNTO**

- O Confirmar da gaveta chama a validação integral da disputa (app/chamados/services/fio.py:1112; app/chamados/services/acoes_disputa.py:37; app/chamados/services/validacao.py:914).
- A fila canônica contém perguntas da mesma disputa, respondidas com ou sem texto, validadas e ainda sem materialização (app/chamados/services/materializacao.py:2445–2458).
- Para horários, a principal passa primeiro pela porta. `_validar_o_par` pode validar e gravar a outra metade ainda não validada, atomicamente (app/chamados/services/validacao.py:682–709,884–890).
- As irmãs confirmadas são a eleição reconferida sob trava, usada pelo plantio (app/chamados/services/materializacao.py:2421–2442,221–223).
- Uma pronta pode sofrer recusa, bloqueio de competência ou já ter sido gravada pela irmã durante o laço (app/chamados/services/materializacao.py:2197–2250,2558–2565).
- Ao final, a disputa pode fechar e alcançar outras pendências aprovadas pelo juiz (app/chamados/services/materializacao.py:2360–2381,2578–2594).
- Frase proposta: **“Confirmar também pode tentar gravar 2 respostas já validadas desta disputa: 21/12 e 23/12.”** O “pode” é necessário. A fila pode mudar entre tela e escrita (app/chamados/services/validacao.py:858–914).
- Excluir a pergunta principal pelo PK. Contar perguntas; apresentar dias distintos. Usar `_dia_de_turno_da_pergunta`, que devolve `None` inclusive para conversa (app/chamados/juizes.py:373–377).

**3. ONDE**

- Inserir dentro do `if pode_validar_pergunta_no_fio`, imediatamente após os dois ramos, antes da linha 124. Acrescentar ao `aviso` existente (app/chamados/services/resolver_caso.py:112–124).
- Excluir eventual aceite de folga pela guarda existente: esse ramo retorna antes do plantio coletivo (app/chamados/services/validacao.py:515–517,817–819).
- A gaveta já renderiza `aberto.aviso` antes dos botões (app/templates/chamados/partials/_resolver_pessoa.html:138).
- Regularizar disputa já informa quantidade e dias, usando o mesmo inventário de prontas (app/chamados/services/resolver_caso.py:383–390; app/templates/chamados/partials/_resolver_pessoa.html:201).
- Aplicar hora da conversa também chega à validação coletiva, mas mostra apenas a proposta (app/chamados/services/declaracao_texto.py:770; app/templates/chamados/partials/_resolver_pessoa.html:202).
- Confirmar todas as respostas apresentadas já traz aviso genérico sobre gravações adicionais (app/templates/chamados/partials/_resolver_pessoa.html:163–164).

**4. LEITORES E TESTES** [nao verificado]

- `_da_pergunta` tem um chamador, `do_caso`, na abertura da gaveta (app/chamados/services/resolver_caso.py:426; app/chamados/views_resolver.py:544).
- A lista lavrada persiste `frase_calculada` e referências, sem o `aviso` da gaveta (app/chamados/services/lista_resolver_lavrada.py:158–181).
- `test_selo_performance` não mede essa gaveta. Uma consulta adicional constante afeta a leitura da pergunta escolhida. Conferir igualdade 1×9 casos e teto de 75 consultas (app/chamados/tests/test_resolver.py:629–652; app/chamados/tests/test_resolver_decide.py:458–478). Contagem executada [nao verificado].
- Textos atuais protegidos: aviso sem resposta, rótulo Confirmar e confirmação implausível (app/chamados/tests/test_resolver_decide.py:554,581,602–604). Frases compartilhadas de horário (app/chamados/tests/test_ui_resposta_diz_o_que_e.py:130–186).
- A quantidade da regularização já tem teste próprio (app/chamados/tests/test_resolver_mais_fio.py:119–134).

**5. ENTRADA-DE-OBRA**

- A escrita já existe. Falta o aviso, que cabe na saída existente e reutiliza o seletor canônico. Nenhum juiz novo necessário (CLAUDE.md:260–275; app/chamados/services/materializacao.py:2450–2458).
- Cabe no teto de 20 linhas de produto, 40 de teste e uma volta, por estimativa. Implementação [nao verificado]. [nao verificado]

**6. CASOS DE TESTE PROPOSTOS** (app/chamados/services/materializacao.py:2450–2458; app/chamados/services/resolver_caso.py:112–124)

- Nenhuma outra: aviso atual.
- Uma: “Confirmar também pode tentar gravar 1 resposta já validada desta disputa: 21/12.”
- Duas em dias diferentes: “Confirmar também pode tentar gravar 2 respostas já validadas desta disputa: 21/12 e 23/12.”
- Duas no mesmo dia: mesma frase, terminando em “21/12.”
- Uma sem dia: frase singular, terminando em “sem dia identificado.”
- Outra disputa da mesma pessoa: aviso atual.
- Outra já materializada: aviso atual.
- Repetir com Confirmar assim mesmo e verificar ausência do acréscimo quando não há formulário de validação.

**7. PERGUNTAS DE LEI: 0.** O aviso descreve as candidatas presentes na leitura, conforme o seletor existente (app/chamados/services/materializacao.py:2450–2458). Nenhuma alteração de escrita requerida.

## 30/12 18:57 · sessao 553cbdf26f53 · FOLHA-GESTAO-ETAPA-4 · construtor · origem=Code

RESUMO: verde | proximo: Code executar o teste e o RED | onde: app/folha/tests/test_smoke_gestao_folha.py:783

- Alterado apenas o relógio da navegação para `2026-12-10 12:00:00`. (linha 783)
- Criação dos chamados mantida em 09/12. (linha 724)
- Revisão estática até a última asserção concluída. Nenhuma outra dependência da data identificada. (linhas 736–786)
- Diff conferido, uma linha substituída. (linha 783)

**Mutante RED:** restaurar 09/12 na linha 783. A falha esperada é `Prazo: Popover do dia`, na linha 762, pela regra de `app/colaboradores/services/calendario.py:294`.

Execução do teste e do mutante [nao verificado]. [nao verificado]

## 30/12 18:55 · sessao 563d1be46afa · CENTRAL-DE-ACAO-LISTA-F5 · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 5 | proximo: recortar o texto e medir o Confirmar | onde: CLAUDE.md:232 [nao verificado]

**1. Texto da Resolver — VERDE.** O corte após esgotar o teto é permitido. CLAUDE.md:232-233. [nao verificado]
- Obs. 1 — Preservar os textos anteriores nos demais casos e conferir lista viva, lavrada, gaveta e botão. app/docs/CORTES.md:4082.
- Obs. 2 — O crivo também alcança 00:00. A opção Outro horário depende de disputa aberta. app/chamados/services/materializacao.py:725-735; app/chamados/services/resolver_caso.py:124-128.

**2. Frases embaixo dos botões — VERDE.** Encerramento expressamente autorizado pelo aval. x_1_aval.txt:1 (anexo). [nao verificado]

**3. Confirmar diz quantas — VERDE.** A função indicada realmente fornece o conjunto percorrido pela gravação. app/chamados/services/materializacao.py:2450-2457,2539-2542.
- Obs. 3 — Completar a ENTRADA-DE-OBRA antes da construção, inclusive impacto e limite de 10 colaboradores. CLAUDE.md:258-284. Medida em produção [nao verificado].
- Obs. 4 — Contar separadamente as outras respostas candidatas ao processamento, que podem sofrer recusa. app/chamados/services/validacao.py:914-935.
- Obs. 5 — Usar o dia do turno pela função existente. app/chamados/juizes.py:373-377.

**4. Rito — VERDE.** Compatível com RED, cópia, verificação proporcional, suite certificada e pouso atômico. CLAUDE.md:150-178; .claude/skills/raias-e-pouso/SKILL.md:41-49.

Registro do aval novo na cópia [nao verificado].

## 30/12 18:53 · sessao b1d4c21aedfa · HAIKU-OPERADOR-FAZ · construtor · origem=Code

RESUMO: achado | proximo: Code rodar suíte e mutantes | onde: app/chamados/tests/test_fila_validar_lote.py:464

Diff entregue sem commit. **+8/-1 linhas de teste, zero linhas de produto e sete asserções preservadas**, conferidas por AST. [test_fila_validar_lote.py:464](app/chamados/tests/test_fila_validar_lote.py#L464)

- D-1 e D-2. `colaborador_id` presente e 201 perguntas gravadas por `bulk_create`, vinculadas à disputa real. (`:469-481`)
- D-3. API, tela e prévia continuam lendo a lista dublada. As PKs explícitas são 1–201 e nenhuma pergunta é criada posteriormente pelo teste. (`:482-519`) [nao verificado]
- D-4. A API mantém a ordem decrescente. Tela e Central mantêm as primeiras 200 referências em ordem crescente. Nos três casos do chat, o filtro do banco preserva essas referências e o rótulo continua vindo da mesma fila. (`:490-519`, `app/core/views_ia.py:153-208`)

O ponto ainda sujeito a falha em execução é a confirmação na linha 516, incluindo o consumo da proposta da sessão. [não verificado]

**Mutantes para o Code**

- Retirar `colaborador_id` da linha 472 reproduz o erro de x_1.
- Retirar o `bulk_create` da linha 477 deve produzir “Pessoa indisponível.” e derrubar a asserção da linha 516.

Sintaxe e diff conferidos. Suíte e mutantes não executados, conforme a restrição do brief. [não verificado] [nao verificado]

## 30/12 18:53 · sessao 794096c4e42c · O280 · construtor · origem=Code

RESUMO: verde | proximo: certificação pelo Code e verificação pelo opus | onde: app/ponto/turnos.py:1575

**Decisões executadas**

- **S-1:** último trecho fechado alimenta o teto e a verificação de disputa. O fechamento continua dependendo de `t.saida`. `app/ponto/turnos.py:1575,1592,1599,1602`.
- **S-2:** `fim_ant` exige saída real, preservando as duas possibilidades do bloco aberto. `app/ponto/turnos.py:1586,1604`.
- **S-3:** entrada confirmada preservada. O caminho atual continua descartando a ata pela guarda `separadores_v3 is None`. `app/ponto/turnos.py:1911`.
- **S-4:** a dúvida legítima permanece pela lei do envelope. Os três dias reais seguem [nao verificado]. `app/ponto/turnos.py:398,1586`.
- **S-5:** as 73 linhas anteriores da tabela, numerada até 66, produziram resultados iguais na comparação em memória. A carga ORM do caso 33 ficou [nao verificado]. `app/ponto/tests/test_o280_bateria_da_lei.py:6481,6594`.
- **S-6:** três casos acrescentados, com minutos determinados pela lei. `app/ponto/tests/test_o280_bateria_da_lei.py:6578`.

**RED em memória**

| Caso | BASE | Cópia |
|---|---|---|
| 67 — 26h52 | D+1 em dúvida | D: 171 min, D+1: 172 min certos |
| 68 — 26h exatas | Dúvida | Dúvida |
| 69 — entrada confirmada | 0 min | D+1: 417 min |

Ensaio executado com funções do código e substitutos em memória para Django e entidades. No caso 67, usei marcos nominais para reproduzir o bloco aberto descrito no brief. `app/ponto/tests/test_o280_bateria_da_lei.py:6578,6604,6624`.

**Quatro defeitos a plantar**

1. Descartar `fim` quando `t.saida` estiver ausente. Caso 67 volta à dúvida. `app/ponto/turnos.py:1581`.
2. Retirar `t.saida and` de `fim_ant`. Caso 67 gera `AttributeError`. `app/ponto/turnos.py:1604`.
3. Restaurar o descarte integral da ata. Caso 69 perde os 417 minutos. `app/ponto/turnos.py:1911`.
4. Permitir a emissão parcial também no caminho legado. A asserção que exige papel vazio falha. `app/ponto/tests/test_o280_bateria_da_lei.py:6640`.

Os quatro defeitos foram ensaiados em memória. O caso 68 também acusou a troca de `>` por `>=` no teto. `app/ponto/turnos.py:399`.

**Contagem acumulada desde 03d1f1b5**

| Arquivo | Linhas introduzidas |
|---|---:|
| `app/ponto/turnos.py` | 33/45 |
| `app/ponto/tests/test_o280_bateria_da_lei.py` | 42 |
| `app/core/tests/test_medida_turno_do_par.py` | 6 |
| **Total de testes** | **48/48** | [nao verificado]

Diff entregue na cópia. Certificação da suíte e recontagem dos meses reais [nao verificado]. [nao verificado]

PERGUNTAS DE LEI: 0

## 30/12 18:49 · sessao 2ab03439137e · HAIKU-OPERADOR-FAZ · construtor · origem=Code

RESUMO: achado | proximo: Code verificar confirmação do lote | onde: app/core/views_ia.py:195

Troca aplicada em `app/chamados/tests/test_fila_validar_lote.py:470`.

```diff
-            pk=pk, disputa=disputa, disputa_id=1, chamado_destino_id=None, motivo='orfao_14h',
+            pk=pk, disputa=disputa, colaborador_id=self.colab.pk, disputa_id=1, chamado_destino_id=None, motivo='orfao_14h',
```

- D-2. O outro dublê usa perguntas reais (`app/core/tests/test_ia_botoes_da_proposta.py:106`).
- Achado adicional. A confirmação consulta perguntas persistidas pelos PKs fictícios da fila (`app/core/views_ia.py:195`). Possível falha posterior [nao verificado].
- Mutante. Retirar `colaborador_id=self.colab.pk` restaura o `AttributeError` em `app/core/views_ia.py:153`.

Uma linha de teste trocada, zero de produto. `git diff --check` passou. Suíte [nao verificado]. [nao verificado]

## 30/12 18:47 · sessao 427a9e1ec4fe · ESMERIL-DA-FABRICA · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 4 | proximo: seguir a fila | onde: CLAUDE.md:277-281 [nao verificado]

1. **O280 — VERDE.** Teto e última volta autorizados. Dúvidas legítimas podem permanecer. A fatia 2B continua obrigatória antes da troca do motor. CORTES.md:3873,4014. [nao verificado]
2. **Alívio — VERDE.** Os novos tetos, a retirada dos 15 minutos e a prova dos oito selos são emendas expressas. x_1_aval.txt:3. [nao verificado]
3. **Ensaio da pele — VERDE.** Duas conferências, isolamento da produção e execução condicionada às travas. Nenhum pouso. x_1_aval.txt:4; .claude/skills/infra-operacional/SKILL.md:14-17.
4. **GPS — VERDE.** Última volta somente da gaveta. Reavaliação automática permanece registrada separadamente. CORTES.md:4099. [nao verificado]
5. **Fechamento que cala — VERDE.** Registrar sem construir respeita o aval e a regra de entrada. x_1_aval.txt:6; CLAUDE.md:262-274. [nao verificado]

**Observações**
- O1. O280 mantém a prova de igualdade dos consumidores atuais, a bateria pela lei e o pouso próprio. CORTES.md:3876-3878. [nao verificado]
- O2. Alívio tem pouso próprio, preserva a bateria inteira do pre-opus e exige contrato de cinco linhas entregue ao Codex. .claude/skills/raias-e-pouso/SKILL.md:48-49; .claude/skills/suite-e-pistas/SKILL.md:23; .claude/skills/fila-e-dossie/SKILL.md:36.
- O3. Se incorporar o import tardio, acertar também a frase do CLAUDE.md no mesmo pouso. CORTES.md:2452. A dispensa de ajustar o cabeçalho da volta consta do QUATRO-RESPOSTAS? [nao verificado]. [nao verificado]
- O4. Anexos utilizados pelo texto fornecido. Avais recentes ausentes da cópia e medidas de produção independentes [nao verificado].

## 30/12 18:43 · sessao 22d75345366e · CENTRAL-DE-ACAO-LISTA-F5 · verificador · origem=Code

RESUMO: bloqueia 4 | fila 0 | proximo: encerrar a peça neste teto | onde: app/chamados/services/resolver_caso.py:43-51

## 1. Bloqueio do laço

**Fechou.** A disputa manual de agrupamento conserva os textos anteriores nas quatro apresentações.

| Tela | Texto conservado | Prova |
|---|---|---|
| Lista viva | Assunto | `resolver_caso.py:252-266,621` |
| Lista lavrada | Assunto | `resolver_lavrado.py:174-175` |
| Gaveta | Assunto | `resolver_caso.py:522` |
| Botão | Título | `resolver.py:280`, `_resolver_pessoa.html:55` |

Arquivos de serviço em `app/chamados/services/`. Template em `app/templates/chamados/partials/`.

## 2. Quatro bloqueios novos

- **B1 — `orfao_14h`.** A API emprega esse motivo também para saída sem entrada. A fábrica das perguntas emprega-o para qualquer saída final faltante cujo prazo venceu. Nenhum desses caminhos exige 14 horas. `app/api/views.py:646-669`, `app/chamados/services/fabrica_da_celula.py:62-74,174`, `app/chamados/services/declaracao_texto.py:49`.
- **B2 — `saida_sem_entrada`.** A fábrica usa esse motivo para qualquer entrada faltante, inclusive quando ainda não houve saída. O botão pode anunciar uma saída inexistente. `app/chamados/services/declaracao_texto.py:48,133-145`, `app/chamados/services/fabrica_da_celula.py:62-74`, `app/chamados/services/resolver.py:280`.
- **B3 — `batida_fora_escala_grave`.** Bater em dia de folga também produz esse motivo, independentemente de desvio de horário. A frase inventa os 30 minutos nesses casos. `app/chamados/detector_anomalias.py:157-165,229-230`, `app/api/views.py:719-722`.
- **B4 — `device_comprometido`.** Uma falha na verificação de presença ou na assinatura também produz esse motivo. A frase «Aparelho diferente do registrado» pode atribuir uma ocorrência falsa à pessoa. `app/api/views.py:148-181,500-513`, `app/chamados/models.py:1980`.

### Conferência integral do mapa

O escritor comum grava a subcategoria recebida. A varredura escolhe o primeiro motivo em ordem alfabética. `app/chamados/services/disputa_emissao.py:623-633,746-754`.

As frases abaixo vêm de `app/chamados/services/resolver_caso.py:43-51` e `app/chamados/models.py:1968-1985`.

| Subcategoria | Quem emite | Frase | Verdadeira? |
|---|---|---|---|
| `orfao_14h` | Detector, API e fábrica | Turno aberto há mais de 14 horas | **Não — B1** |
| `saida_sem_entrada` | Triagem e fábrica (`app/ponto/services/triagem_batida.py:753-760`) | Saída sem entrada registrada | **Não — B2** |
| `colisao_escala` | `app/chamados/detector_anomalias.py:58-68` | Escalas conflitantes ativas | Sim |
| `ordem_substituicao_invalida` | `app/chamados/detector_anomalias.py:80-98` | Ordem de substituição inválida | Sim |
| `posto_desativado` | `app/chamados/detector_anomalias.py:101-106` | Posto inativo | Sim |
| `sem_posto` | `app/chamados/detector_anomalias.py:109-111` | Sem posto atribuído | Sim |
| `em_ferias` | `app/chamados/detector_anomalias.py:114-119` | Período de férias vigente | Sim |
| `batida_fora_escala_grave` | API | Batida mais de 30 minutos fora da escala | **Não — B3** |
| `gps_ausente` | Emissor atual [nao verificado] | GPS ausente na batida | [nao verificado] |
| `foto_ausente` | `app/api/views.py:475-478`, `app/ponto/management/commands/marcar_foto_ausente_retro.py:96-102` | Foto ausente na batida | Sim |
| `gps_mock` | `app/api/views.py:482-489` | GPS de localização alternativa detectado | Sim |
| `device_comprometido` | API | Aparelho diferente do registrado | **Não — B4** |
| `liveness_indisponivel` | `app/api/views.py:514-521` | Verificação de presença indisponível | Sim |
| `ancora_ausente` | Emissor encontrado é manual (`app/chamados/services/disputa_emissao.py:1521-1527`) | Âncora do ciclo ausente, falta a primeira entrada | Fora da tradução desse emissor. Acervo automático [nao verificado] |
| `intervalo_saida` | `app/chamados/services/declaracao_texto.py:50`, `app/chamados/services/fabrica_da_celula.py:71,174` | Saída para intervalo não registrada | Sim |
| `intervalo_volta` | `app/chamados/services/declaracao_texto.py:51`, `app/chamados/services/fabrica_da_celula.py:71,174` | Volta do intervalo não registrada | Sim |
| `declaracao_colab` | `app/chamados/services/declaracao_texto.py:397-399` | Declaração de horário | Sim |
| `declaracao_texto` | `app/chamados/services/declaracao_texto.py:716-718` | Declaração de horário | Sim |
| `batida_ausente` | O mapa de categorias deriva `orfao_14h` (`app/chamados/models.py:4661`). Emissor direto dessa subcategoria [nao verificado] | Disputa de supervisão | Genérica |
| Reserva | `grade` em `app/ponto/management/commands/reconciliar_grade.py:423-426`, `smoke` em `app/chamados/management/commands/smoke_chamados.py:100-102` | Disputa de supervisão | Verdadeira, genérica |

As duas outras origens traduzidas conferem com seus emissores. `app/chamados/services/adesao.py:62-78`, `app/ponto/management/commands/emitir_turno_aberto_retroativo.py:48,101,152-165`.

## 3. Testes [nao verificado]

- O RED por comparação de texto é legítimo. A versão anterior devolveria o assunto cru onde o teste exige a frase traduzida. O teste do relógio também exige a frase correta. `app/chamados/tests/test_resolver_texto_em_portugues.py:16-19,36,64-66`, `x_1_o_diff.diff`.
- Os testes que chamam diretamente `_aviso_da_pergunta` ficariam vermelhos na versão anterior também pela inexistência da função. `app/chamados/tests/test_resolver_texto_em_portugues.py:75,109,128`.
- Uma cura errada que descartasse o impedimento e conservasse somente o alerta de horário incompatível passaria pelo teste das linhas 89-93. Uma tradução com os quatro bloqueios acima também escapa dos exemplos escolhidos nas linhas 15-22. [nao verificado]
- A execução dos testes e o navegador [nao verificado]. [nao verificado]

## 4. Subida

Existe referência circular entre módulos, mas as chamadas aos atributos acontecem dentro das funções. `resolver.horas` já existia e `hora_local` também. Pelos imports examinados, nenhum erro de subida demonstrado. `app/chamados/services/resolver.py:20,38,280`, `app/chamados/services/resolver_caso.py:30,33,250`, `app/core/fmt.py:10`.

Subida efetiva e convivência de processos com versões distintas [nao verificado].

## 5. Teto

| | Acrescentadas | Teto |
|---|---:|---:|
| Produto | 92 | 150 |
| Teste | 147 | 260 | [nao verificado]

Dentro do teto informado. `x_1_o_diff.diff:1-5`, `x_4_avais.txt:26`.

## 6. Proibido

Nenhuma alteração proibida identificada no diff fornecido. As mudanças estão na apresentação da Resolver e nos testes. `x_1_o_diff.diff`, `x_4_avais.txt:19`. [nao verificado]

**Conclusão:** o corte manual fechou o bloqueio anterior, mas quatro frases novas ainda podem induzir decisões erradas. `app/chamados/services/resolver_caso.py:43-51`.

PERGUNTAS DE LEI: 0

## 30/12 18:39 · sessao 14563f79f460 · CENTRAL-DE-ACAO-LISTA-F5 · construtor · origem=Code

RESUMO: achado | proximo: Code certificar RED, mutante e suíte | onde: app/chamados/services/resolver_caso.py:43

- Corte aplicado. A origem manual volta ao texto original. `app/chamados/services/resolver_caso.py:43,56`
- Teste atualizado para as três leituras e o título no botão. `app/chamados/tests/test_resolver_texto_em_portugues.py:19-43`
- Mantido o mesmo dia. A cena usa `objects.create` e o modelo não impõe unicidade nessa chave. `app/chamados/tests/test_resolver.py:66-71`, `app/chamados/models.py:118-128`
- Nenhum leitor adicional encontrado. `app/chamados/services/resolver.py:280`, `app/chamados/services/resolver_lavrado.py:175`, `app/chamados/services/lista_resolver_lavrada.py:154`, `app/templates/chamados/partials/_resolver_pessoa.html:55,73`

**RED esperado na BASE:** a asserção da linha 36 recebe “Turno aberto há mais de 14 horas” em vez de “Disputa supervisao - Ana (3 pendencias)”.

**Mutante:** restaurar a condição original na linha 43 do produto.

RED e mutante [nao verificado], conforme ordem de não executar a suíte. [nao verificado]

**git diff --numstat**

```text
1	1	app/chamados/services/resolver_caso.py
3	2	app/chamados/tests/test_resolver_texto_em_portugues.py
```

Diff entregue dentro do teto, sem commit. [nao verificado]

## 30/12 18:36 · sessao f1f714a571bb · CENTRAL-DE-ACAO-LISTA-F5 · leitura · origem=Code

RESUMO: bloqueia 1 | fila 3 | proximo: reduzir o recorte ou encerrar pelo aviso | onde: app/chamados/services/resolver_caso.py:43

DECIDIDO PELA LEI ENTRADA-DE-OBRA (5), CLAUDE.md:277-281: reduzir ao item (4), condicionado à eliminação do bloqueio, e encerrar o item (3) pelo aviso | contestavel

## 1. Mesma classe nas duas leituras?

**Sim.** A apresentação promete um efeito que a porta não garante.

- Primeira leitura: «`aplicada` promete registro sem prova de batida». `x_3_leitura_anterior_bloqueia4.md:5`. [nao verificado]
- Segunda leitura: «Confirmar uma resposta pode gravar outras respostas da disputa». `x_2_leitura_nova_bloqueia5.md:18`.

O LAÇO por classe se aplica. `CLAUDE.md:222-228`.

## 2. Quanto afeta?

| Universo | Colabs | Minutos |
|---|---:|---:|
| Alteração direta da folha pelos itens (3) e (4) | 0 | 0 |
| Respostas da classe do crivo do relógio desde 01/09 | 28 | 0 pela mudança de apresentação |
| Pessoas atualmente expostas às frases inexatas | [nao verificado] | [nao verificado] |

Fontes: `x_4_avais.txt:3,9,19`, `app/chamados/services/resolver_caso.py:7`.

Os 92 colabs e 86.172 minutos da sonda pertencem ao problema da escala e da HE. Não medem o alcance destes dois itens. `x_4_avais.txt:3`.

O limite de dez colabs não pode ser aplicado ao universo atual sem medição. `CLAUDE.md:250-269`. [nao verificado]

## 3. Destino pelo teto

- **Reduzir:** o item (4) tem 92 linhas de produto e 146 de teste, dentro do teto informado. O aval permite sua subida antecipada quando estiver pronto. O bloqueio abaixo impede considerar pronta esta cópia. `x_4_avais.txt:26`, `CLAUDE.md:168-169`. [nao verificado]
- **Encerrar:** cabe um aviso operacional pelas saídas existentes. Confirmar pode aplicar outras respostas validadas da disputa, inclusive ausências. `CLAUDE.md:270-272`, `app/chamados/services/materializacao.py:2504-2520`.

O item (3) fica encerrado neste teto. Se Ronald quiser retomar a entrega das frases individuais, cabe novo aval com alcance medido e custo explícito. A lei vigente já resolve o LAÇO. `CLAUDE.md:231-237,277-283`.

## 4. Desenho mais simples do item (3)

Confirmar chama `validar_pergunta` sem limitar a execução à pergunta escolhida. A materialização percorre também as demais respostas prontas da disputa. `app/chamados/services/acoes_disputa.py:37-43`, `app/chamados/services/validacao.py:714,914`.

Uma frase condicional já pode ser verdadeira:

> Confirma esta resposta e pode aplicar outras respostas já validadas da disputa, inclusive ausências.

Para informar a quantidade, basta reutilizar `perguntas_prontas_da_disputa`, que já é usada no botão Regularizar disputa. A quantidade representa candidatas à aplicação, sujeitas às recusas da porta. `app/chamados/services/materializacao.py:2450-2457,2534-2565`, `app/chamados/services/resolver_caso.py:464-472`.

**Custo estimado para B2:** 5–10 linhas de produto e 15–25 de teste. Contagem após implementação [nao verificado]. [nao verificado]

## 5. Conferência da peça reduzida

### Os quatro bloqueios anteriores

| Bloqueio | Resultado | Prova |
|---|---|---|
| Carimbo confundido com batida | Fechou | `materializacao.py:1009`, `resolver_caso.py:65` |
| Alerta de horário incompatível | Fechou | `fio.py:486-492`, `resolver_caso.py:196-203` |
| Mistura de datas e horários | Fechou nos formatos examinados | `materializacao.py:685-686,830-831,1077-1093`, `resolver_caso.py:81-89` |
| Perda dos impedimentos e do rótulo histórico | Fechou | `materializacao.py:198-264,308,1080-1105`, `resolver_caso.py:90-117` |

Arquivos da tabela em `app/chamados/services/`.

A importação direta de `validacao` apontada pelo segundo laudo desapareceu da peça reduzida. A falha específica daquela cadeia foi eliminada por leitura. Subida efetiva do Django [nao verificado]. `app/chamados/services/resolver_caso.py:26-33`.

### B1 — Motivo novo e falso em disputa agrupada

O emissor cria disputas manuais de agrupamento com `subcategoria='orfao_14h'`, inclusive para ocorrências de intervalo ausente. O próprio catálogo distingue essa classe de um turno aberto. `app/chamados/services/disputa_emissao.py:1262-1269,1295-1313`, `app/chamados/catalogo/premissa.py:50-52`.

A tradução transforma esse agrupamento em **«Turno aberto há mais de 14 horas»**. Antes, o assunto dizia que havia pendências agrupadas. É uma causa nova que pode induzir uma decisão errada. `app/chamados/services/resolver_caso.py:43-46`, `app/chamados/services/disputa_emissao.py:1266-1268`.

A correção cabe na própria função de apresentação, usando a origem do agrupamento já registrada. Custo estimado de 2–4 linhas de produto [nao verificado]. `app/chamados/services/disputa_emissao.py:1281-1284`.

### B2 do laudo anterior — fila

As promessas residuais de Confirmar têm o mesmo sentido do texto cru.

| Emissor anterior | Tradução |
|---|---|
| validar apenas encerra a pendencia | confirmar apenas encerra a pendência |
| validar vai registrar batida | Confirmar registra a batida |

O defeito de alcance já existia no emissor. Fica na fila do item (3). `app/chamados/services/materializacao.py:1047-1049,1091-1093`, `app/chamados/services/resolver_caso.py:95-96`.

A comparação utilizou o lado removido do diff fornecido. O histórico Git estava indisponível [nao verificado].

## 6. O que ainda fica na fila

Além do B2 acima, sobram dois achados.

- **Texto cru:** «nao contam (HE de ponta bloqueada)» e «Dentro da tolerancia» continuam chegando pelo classificador. `app/chamados/rotulos.py:149-170`, `app/chamados/services/resolver_caso.py:198`.
- **Texto livre:** as substituições percorrem o detalhe inteiro. O emissor de divergência pode interpolar a resposta original da pessoa. Uma substituição pode alterar esse conteúdo. Ocorrência real em nomes ou respostas de produção [nao verificado]. `app/chamados/services/materializacao.py:830-831`, `app/chamados/services/resolver_caso.py:81-111`.

**Conclusão:** o aval permite separar o item (4). Esta cópia ainda apresenta uma regressão de significado no agrupamento manual. `app/chamados/services/resolver_caso.py:43-46`.

Execução de testes, navegador e subida [nao verificado]. [nao verificado]

PERGUNTAS DE LEI: 0

## 30/12 18:36 · sessao 0e57d78d6189 · SMOKE-NAVEGADOR-ZUMBI-PISTA2 · leitura · origem=Code

RESUMO: achado | bloqueia 0 | fila M | proximo: abre com 1 fatia e 2 voltas | onde: app/core/tests/smoke_processo.py:113

## 1. ENTRADA-DE-OBRA

- **Já faz ou é produção?** Defeito na ferramenta de testes. A espera já ignora zumbis de uma única thread. O BACKLOG precisa corrigir a descrição da causa. `app/core/tests/smoke_processo.py:106`
- **Impacto:** 0 colaboradores e 0 minutos de folha no escopo informado. [nao verificado]
- Contagem das ocorrências no anexo raspado:

| Dia | Falhas em x_1 | Pista |
|---|---:|---|
| 28/12 | 9 | [nao verificado] |
| 29/12 | 13 | [nao verificado] |
| 30/12 | 0 no anexo | [nao verificado] |
| Total | 22 | [nao verificado] |

- Em 30/12, o BACKLOG registra duas provas refeitas na pista 2, UNIFORMES e GPS, sendo 2 de 744 testes no GPS. Ambas passam na pista 3. `app/docs/BACKLOG.md:3026`
- **Saída existente:** refazer na pista 3 resolve a ocorrência imediata. O defeito permanece na porta compartilhada. `app/docs/BACKLOG.md:3026`
- **Juiz em obra:** a obra anterior do encerramento do navegador está fechada e seu saldo está somente registrado. `app/docs/BACKLOG.md:3106-3107`
- **Apetite proposto:** 1 fatia, 2 voltas, até 60 linhas de código auxiliar e 120 linhas de testes, zero linhas de produto. `CLAUDE.md:277-283` [nao verificado]

**ABRE.** Há precedente de cura independente de defeito de teste que reprova uma suíte correta. `app/docs/BACKLOG.md:3025`

## 2. CAUSA

O encerramento final envia `SIGKILL` ao grupo e depois espera seu desaparecimento. `app/core/tests/smoke_processo.py:79-83`, `app/core/processo_grupo.py:9`

O problema está na distinção entre três situações:

| Estado | Consequência |
|---|---|
| Z com uma thread | Já descartado pelo código. `app/core/tests/smoke_processo.py:106` |
| Z com várias threads | O líder morreu, mas outras threads podem manter recursos abertos. [nao verificado] |
| D | Uma thread presa no kernel pode continuar ocupando recursos até concluir sua operação. [nao verificado] |

Um `SIGKILL` pendente impede a retomada normal da execução em espaço de usuário, mas operações já iniciadas no kernel podem terminar e produzir efeitos. Arquivos, portas e recursos ainda podem permanecer ocupados durante o encerramento. [nao verificado]

O código atual consulta somente o `stat` do processo, sem examinar cada thread nem os sinais pendentes. `app/core/tests/smoke_processo.py:94-109`

A distinção conservadora exige observar:

- `/proc/<pid>/task/<tid>/status` e o estado de cada thread.
- `SigPnd` e `ShdPnd`, procurando o bit de `SIGKILL` (`0x100`).
- Threads em D com sinal fatal pendente têm evidência de encerramento solicitado.
- Threads em S ou R, estado desconhecido ou leitura inconclusiva continuam impedindo a aprovação. [nao verificado]

O sinal pendente pode desaparecer durante a própria saída. Sua ausência, isoladamente, também é inconclusiva. [nao verificado]

**Limite do diagnóstico:** o anexo traz estados dos processos, sem estados individuais das threads, sinais pendentes ou duração restante do encerramento. [nao verificado]

## 3. CURA

| Candidata | Decisão |
|---|---|
| Descartar todo Z e D | Rejeitada. Pode liberar recursos ainda ocupados e contraria a proteção existente. `app/core/tests/smoke_processo.py:105-109` |
| Espera adicional exclusiva para encerramento comprovadamente pendente | Escolhida, condicionada à prova por thread. [nao verificado] |

Proponho conservar os 5 segundos atuais e conceder até mais 5 segundos somente quando todas as threads restantes forem terminais ou estiverem em D com `SIGKILL` individual pendente. [nao verificado]

O limite total proposto é de 10 segundos desde o início da espera, sem renovação. O sucesso continua exigindo grupo sem membros vivos. Isso preserva o critério original de encerramento. `app/core/tests/smoke_processo.py:116-123`

A tolerância adicional atende exclusivamente ao encerramento já iniciado. Sua suficiência para as 22 ocorrências ainda não foi demonstrada. [nao verificado]

## 4. BRIEF PARA O CONSTRUTOR

**Arquivos e trocas literais**

- Em `app/core/tests/smoke_processo.py:16`, acrescentar `PRAZO_TERMINANDO_S = 5`.
- Após `_vivos_do_grupo`, acrescentar uma consulta conservadora às threads dos PIDs restantes, conferindo também o grupo.
- Em `app/core/tests/smoke_processo.py:121`, antes da reprovação por saldo esgotado, admitir a tolerância adicional apenas mediante essa consulta.
- Calcular ambos os limites a partir do mesmo `clock_gettime(CLOCK_MONOTONIC)`. Reavaliar a condição a cada consulta durante a tolerância.
- Preservar a precedência da exceção original e seu encadeamento. `app/core/tests/smoke_processo.py:80-87,124-127`
- Tratar desaparecimento concorrente com `FileNotFoundError` e `ProcessLookupError`. Leitura inconclusiva impede a tolerância. Nenhum `except` largo novo. `app/core/tests/smoke_processo.py:97-100`

**RED primeiro**, em `app/core/tests/test_smoke_processo_prazo.py:265`, ampliando a fixture de `/proc`:

- Líder Z com outra thread D e `SIGKILL` pendente, desaparecendo após o quinto segundo.
- Processo D com `SIGKILL` pendente, desaparecendo antes do limite total.

Ambos devem reprovar hoje no prazo de cinco segundos, por inspeção da espera atual. `app/core/tests/smoke_processo.py:116-122`

Controlar `clock_gettime` e `Event.wait` por dublês, sem depender de carga ou tempo real da máquina.

**Quatro defeitos a plantar**

1. Aprovar navegador realmente vivo em S ou R.
2. Ignorar toda thread de líder Z.
3. Conceder tolerância a D sem evidência de sinal fatal pendente.
4. Renovar indefinidamente o prazo adicional.

Referências das proteções existentes: `app/core/tests/test_smoke_processo_prazo.py:161-179,245-284`.

**Quem mais lê**

- Chromium e Node compartilham a porta. `app/core/tests/test_smoke_chromium.py:176`, `app/core/tests/test_setas_voltar_origem.py:308`
- O selo exige encerramento seguido de espera, inclusive quando a partida falha. `app/core/tests/test_selo_smoke_processo.py:2313-2334`
- Conferir também a bateria de encerramento e os mutantes existentes. `app/core/tests/smoke_feriado_chromium_mutantes.py:386-400`

Pronto quando os REDs passarem, os quatro defeitos forem pegos e as proteções anteriores permanecerem verdes. Execução dos testes [nao verificado]. [nao verificado]

## 5. SEGUNDO CASO

Outra obra. A leitura após 300 ms mede a tela antes de confirmar sua disponibilidade e exige uma condição de prontidão própria. `app/colaboradores/tests/test_situacional_um_montador.py:327-341`

PERGUNTAS DE LEI: 0

_8928 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
