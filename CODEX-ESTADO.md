# CODEX-ESTADO

> Ultima resposta processada: **19/12/2026 02:33** · publicado em **19/12/2026 02:33** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 19/12 02:33 · sessao 30e53a0ddc63 · SELOS-LENTOS-CENSO-300 · leitura · origem=Code

RESUMO: achado 1 | proximo: curar e medir a mesma SELOS-LENTOS-CENSO-300 | onde: bin/tests/test_censo_antes_da_vaga.sh:806

O principal multiplicador de custo é `casos_rc`: dos 168 mutantes, 111 executam essa família inteira, que contém 252 chamadas Python no percurso nominal. O barateamento do Git já consta da cópia. `bin/tests/test_censo_antes_da_vaga.sh:806–1469`, `:2253–2560`, `bin/disjuntor.py:1498–1523`.

## 1. Censo do custo do selo

O executor interno distribui 184 unidades entre quatro lotes. Cada unidade é tomada por um lote, que publica seu resultado individual. `bin/tests/test_censo_antes_da_vaga.sh:33–34`, `:140–158`, `:209–218`.

### Processos por unidade

Contagem textual do percurso nominal, expandindo os laços. A coluna Bash conta invocações explícitas, além das quais existem subshells de substituições de comandos e pipelines.

| Família | Origem | Controle | Mutantes | Python via `_dj` | Python avulso | Bash explícito | Fonte |
|---|---:|---:|---:|---:|---:|---:|---|
| `casos_rc` | 1 | 1 | 111 | 252 | 0 | 0 | `bin/tests/test_censo_antes_da_vaga.sh:806–1469` |
| `casos_pretool` | 1 | 1 | 21 | 84 | 0 | 0 | `bin/tests/test_censo_antes_da_vaga.sh:1545–1729` |
| `casos_topo` | 1 | 1 | 7 | 21 | 20 | 2 | `bin/tests/test_censo_antes_da_vaga.sh:1734–1750`, `:1779–1856`, `bin/handoff_sessao.sh:48`, `:284`, `:295`, `:319` |
| `casos_papel` | 1 | 1 | 1 | 0 | 5 | 4 | `bin/tests/test_censo_antes_da_vaga.sh:1755–1776` |
| `casos_import` | 1 | 1 | 3 | 9 | 1 | 0 | `bin/tests/test_censo_antes_da_vaga.sh:1860–1890` |
| `casos_linha` | 1 | 1 | 6 | 3 | 2 | 0 | `bin/tests/test_censo_antes_da_vaga.sh:1894–1964` |
| `casos_pertenca` | 1 | 1 | 10 | 21 | 2 | 0 | `bin/tests/test_censo_antes_da_vaga.sh:1979–2097` |
| `casos_caminho` | 1 | 1 | 9 | 0 | 1 | 0 | `bin/tests/test_censo_antes_da_vaga.sh:2100–2194` |

A distribuição dos mutantes vem das 168 invocações de `_mutante` em `bin/tests/test_censo_antes_da_vaga.sh:2253–2560`.

Em particular:

- **Origem:** `_dj` lança `python3` real. `bin/tests/test_censo_antes_da_vaga.sh:517–528`, `:2211–2221`.
- **Controle:** `_dj` utiliza o forno residente, que cria um processo Python filho por julgamento. `bin/tests/test_censo_antes_da_vaga.sh:219–232`, `:475`, `:2221–2234`.
- **Mutante:** restaura a cópia, modifica e compila o alvo, executa a família inteira e exige marca de FALHA. `bin/tests/test_censo_antes_da_vaga.sh:330–341`, `:2238–2251`.

A multiplicação nominal das famílias dá **30.918 chamadas `_dj`**, das quais `casos_rc` responde por 28.476, aproximadamente 92%. A contagem efetivamente realizada pelos mutantes varia com os retornos condicionais das asserções, particularmente em `:1032–1035`. `bin/tests/test_censo_antes_da_vaga.sh:806–1469`, `:2213–2560`.

### Git

| Construção | Processos Git | `git init` | `git commit-tree` | [nao verificado]
|---|---:|---:|---:|
| Repositório-base de cada lote | 13 | 1 | 3 |
| Primeiro `casos_rc` de um lote, adicional à base | 115 | 8 | 26 |
| Cada `casos_rc` seguinte, com a guarda preenchida | 1 | 1 | 0 |

Fontes: `bin/tests/test_censo_antes_da_vaga.sh:580–642`, `:1144`, `:1255`, `:1274–1281`, `:1324–1329`, `:1349–1355`.

Existe uma construção por variante de repositório e por lote. As seguintes reaproveitam o `.git` mediante renomeação e conferência. O `git init` do caso que coloca o repositório acima da raiz é repetido. `bin/tests/test_censo_antes_da_vaga.sh:609–637`.

Para as 113 unidades `casos_rc`, sendo `L` o número de lotes que recebem essa família, a contagem nominal de preparação resulta em:

- Git de preparação = `52 + 114 × L + 113`.
- `git init` = `117 + 7 × L`.
- `git commit-tree` = `12 + 26 × L`. [nao verificado]
- `git commit` convencional = zero. [nao verificado]

`bin/tests/test_censo_antes_da_vaga.sh:580–642`, `:1324–1328`. A distribuição concreta de `L` nas voltas informadas é [nao verificado].

Há ainda os Git executados pelo código julgado. Cada busca de pouso faz `rev-parse`, `log` dos candidatos, um `log` por candidato examinado e `show` quando encontra o pouso. São quatro Git no caminho comum com um candidato válido. Sem candidato exigível ou com brief recusado, essa consulta pode nem ocorrer. `bin/disjuntor.py:3480–3490`, `:3795–3808`, `:3902–3913`.

Nos casos de topo, cada handoff acrescenta normalmente seis Git, quatro Python e um Bash. São dois handoffs por unidade. `bin/handoff_sessao.sh:36–48`, `:233–241`, `:284`, `:295`, `:319`, `bin/tests/test_censo_antes_da_vaga.sh:1783`, `:1800`.

O número efetivo de Git de consulta por mutante e o total de forks internos do Bash são [nao verificado].

### Cópias de `bin/`

- 4 cópias completas para os moldes compilados e 4 para as árvores julgadas. `bin/tests/test_censo_antes_da_vaga.sh:311–327`, `:2224–2227`.
- 5 cópias completas adicionais para `casos_import`. `bin/tests/test_censo_antes_da_vaga.sh:1860–1864`.
- 18 cópias parciais para handoff e 3 para `casos_papel`. `bin/tests/test_censo_antes_da_vaga.sh:1746–1761`.

Total nominal de **13 cópias completas e 21 parciais**. Os controles e mutantes reaproveitam as árvores julgadas, restauradas e conferidas a cada unidade. `bin/tests/test_censo_antes_da_vaga.sh:284–328`, `:2231`, `:2241`.

O tempo individual de cada família é [nao verificado].

## 2. O A/B de 13/12

**Sim, aplicado no código da cópia.** [nao verificado]

`bin/disjuntor.py:1498–1523` utiliza `subprocess.run` diretamente com o executável Git e `timeout=B3_GIT_PRAZO_S`. O comentário em `:1502–1504` registra a economia das duas execuções intermediárias. O selo `bin/tests/test_git_b3_direto.sh:51–103` protege o argv, as falhas e o prazo.

O A/B fornecido registra:

| Variante | Rodadas | Média |
|---|---|---:|
| Anterior | 354,9 e 318,6 s | 336,8 s |
| Git direto | 310,5 e 260,3 s | 285,4 s |

Ganho médio medido de 51,4 s, aproximadamente 15,3%. `logs/SELOS-LENTOS/ab_git/tempos.txt:1–4` (anexo x_2).

O pouso `8338ce24e` consta do anexo `x_1_aval.txt:3`. A identidade Git da cópia com a main de produção é [nao verificado].

### Executor isolado

- A coleta de mundo e a montagem da jaula ocorrem antes do laço de selos. `bin/suite_impacto_host.sh:375–439`.
- O isolamento usa namespaces, montagem somente leitura e temporários em tmpfs. `bin/suite_impacto_host.sh:218–219`.
- Cada selo passa por `mktemp`, `timeout` e a invocação Bash com captura de saída. O censo conserva o teto próprio de 420 s. `bin/suite_impacto_host.sh:19–27`, `:41–60`.

O executor acrescenta essas operações. Seu sobrecusto temporal efetivo para o censo é **[nao verificado]**. O x_2 mede o A/B anterior do Git.

## 3. Barateamentos por ganho sobre risco

Todos os ganhos temporais abaixo são [nao verificado]. Os custos em linhas são estimativas.

| Ordem | Mudança | Preservação da prova | Custo e ganho esperado |
|---|---|---|---|
| 1 | Limpar `chamadas.log` quando `_base_aval` elimina os recibos antigos e recria os três recibos-base. | Preserva os pares de chamada e as provas das fixtures vigentes, inclusive a acumulação entre casos. O escritor atualmente percorre o histórico acumulado. `bin/tests/test_censo_antes_da_vaga.sh:654–701`, `bin/disjuntor.py:3652–3671`. | 2–4 linhas. Reduz releituras crescentes em `casos_rc`. [nao verificado] |
| 2 | Isolar o histórico de sessões utilizado pelos casos de `--linha`. | Cada uma das três chamadas pode consultar `~/.claude/projects` duas vezes. As asserções usam as trilhas fabricadas do censo. Manter o CLI e transportar o ambiente corretamente pelo forno. `bin/disjuntor.py:4492–4526`, `:4600–4604`, `:4783–4802`, `bin/tests/test_censo_antes_da_vaga.sh:493–496`, `:534`, `:1894–1964`. | 10–20 linhas. Evita até 48 varreduras de histórico externo. [nao verificado] |
| 3 | Baratear `_foto` e `_ficha`, calculando o prefixo relativo por diretório. | Conserva todos os caminhos, atributos, `lstat`, restauração e conferência independente. `bin/tests/test_censo_antes_da_vaga.sh:241–247`, `:290–328`. | 6–10 linhas. Economiza trabalho nas 176 restaurações de controles e mutantes. [nao verificado] |
| 4 | Gerar os JSON de fixture no processo residente do forno. | Conserva `json.dumps`, payloads, origens reais e um processo independente por julgamento. `bin/tests/test_censo_antes_da_vaga.sh:1475–1488`, `:1545–1729`. | 15–30 linhas. Elimina dezenas de forks de fabricação de payload por família pretool. [nao verificado] |
| 5 | Compilar o molde uma vez no pai, com moldes e árvores julgadas privados por lote. | Conserva restauração, identidade da cópia e recompilação de cada alvo mutado. `bin/tests/test_censo_antes_da_vaga.sh:136–140`, `:284–341`, `:2224–2227`. | 10–20 linhas. Poupa seis `compileall`, com custo de distribuição do molde a medir. [nao verificado] |
| 6 | Consolidar a leitura dos pais e corpo dos commits na primeira consulta do `git log` do pouso. | Conserva a verificação da raiz, primeiro pai, pais do merge, linhas exatas e fotografia do `PROMPTS.md`. Ajusta as âncoras dos mesmos mutantes. `bin/disjuntor.py:3461–3490`, `bin/tests/test_censo_antes_da_vaga.sh:2388–2394`. | 10–25 linhas mais âncoras. Poupa um Git por pouso comum. Risco maior por tocar o juiz vivo. [nao verificado] |

Começaria pelos itens 1 a 3. O paralelismo deve conservar os quatro lotes e as seis negativas simultâneas do topo, que provam a idempotência sob concorrência. `bin/tests/test_censo_antes_da_vaga.sh:33`, `:1844–1854`.

## 4. Lei viva

**Cabe curar e voltar a mesma obra.**

- O aval **SELOS-LENTOS-JA-1712-2020** determina a fatia 2/2 como pré-requisito da SELOS n9, com teto de 420 s até a demonstração de folga em 300 s. `app/docs/CORTES.md:727`, `app/docs/BACKLOG.md:1527–1528`, `app/docs/LEIS.md:544`.
- A moratória FOCO-PRODUTO-V2 alcança obras novas de instrumento, preserva as existentes no comboio e exige uma bateria de host por vez na VM. Seu encerramento efetivo é [nao verificado]. `app/docs/BACKLOG.md:3326–3328`.
- O congelamento da ESMERIL alcança a troca do wrapper. A dependência estabelecida pelo aval manda a ESMERIL esperar SELOS. `app/docs/CORTES.md:727`, `:729`, `:735–739`, `app/docs/BACKLOG.md:2965`.
- MUTANTE-SO-NO-FIM regula o momento da bateria e preserva sua lista integral e seu portão. `app/docs/CORTES.md:720`.

A própria cura possui aval e escopo definidos. O rito permanece RED, mutantes, inteira da cópia, opus final e pouso próprio. `app/docs/LEIS.md:133`, `:149`, `app/docs/BACKLOG.md:2966`.

## 5. Contrato curto de construtor

**OBRA — SELOS-LENTOS-CENSO-300, cura da fatia 2/2.** `app/docs/CORTES.md:727`.

**Arquivos e censo**

- Arquivo inicial de intervenção `bin/tests/test_censo_antes_da_vaga.sh`. Leitores das unidades e recibos em `:140–158`, `:2199–2251`. Escritores em `:209–218`, `:237–341`, `:529–548`, `:654–701`.
- Porta normal de execução em `bin/volta_intermediaria.sh:18` e `bin/suite_impacto_host.sh:18–60`.
- Se a medida justificar a mudança do juiz Git, censar também `bin/disjuntor.py:1534`, `:1576`, `:1648`, `:3474` e `bin/tests/test_git_b3_direto.sh:51–103`.

**RED e mutantes do próprio selo**

Usar as portas existentes para provar unidade omitida ou duplicada, recibo ausente ou trocado, cópia contaminada, falha de âncora ou compilação, forno morto e mutante falsamente morto por PREPARO ou EXECUTOR. Conservar o julgamento das seis chamadas simultâneas. `bin/tests/test_censo_antes_da_vaga.sh:146–159`, `:277–341`, `:512–548`, `:1844–1854`, `:2199–2251`.

**A/B**

Medir a versão atual e a candidata pela bateria existente, na VM, sob carga comparável e uma bateria por vez. Exigir `rc=0`, 8 origens, 8 controles e 168 mutantes mortos nas duas variantes. Manter 420 s durante a cura e somente baixar a 300 s após demonstrar folga conforme o aval. `bin/tests/test_censo_antes_da_vaga.sh:34`, `:157–161`, `app/docs/CORTES.md:727`, `app/docs/BACKLOG.md:3328`.

Cumprida essa prova, voltar à SELOS n9. `app/docs/CORTES.md:727`.

---

**Ressalva da leitura:** a primeira janela de `bin/tests/test_censo_antes_da_vaga.sh:23–166` teve 144 linhas, excedendo a dieta solicitada. A investigação foi somente de leitura.

## 19/12 02:32 · sessao 7ac6914864e5 · - · - · origem=Ronald (tmux)

- A otimização A/B está no código da cópia. `_git_b3` lança Git diretamente, preservando prazo e códigos de retorno. `bin/disjuntor.py:1495-1523`. O vínculo independente com o SHA da main permanece [nao verificado].
- O executor cobra 420 s integralmente do censo. As leituras do MUNDO e a preparação da montagem antecedem a bateria. Sobrecusto temporal [nao verificado]. `bin/suite_impacto_host.sh:19-48,218-219,375-439`.
- Cada handoff do topo lança 1 Bash, 4 Python e 6 Git esperados na fixture sem repositório. São dois handoffs por unidade `casos_topo`. `bin/tests/test_censo_antes_da_vaga.sh:1746-1750,1783,1800`; `bin/handoff_sessao.sh:36-48,233-241,283-319`.
- A candidata de maior interesse adicional é isolar as fontes de métricas de `casos_linha`. Até 24 chamadas `--linha` podem provocar 48 varreduras do histórico Claude. Seus números de censo vêm de fixtures próprias. O ganho temporal é [nao verificado]. `bin/disjuntor.py:4492-4523,4600-4606,4783-4802`; `bin/tests/test_censo_antes_da_vaga.sh:1899,1935-1940,1959-1963,2272,2317-2318,2325,2343-2344`.

## 19/12 02:31 · sessao 75e087e11739 · - · - · origem=Ronald (tmux)

Barateamentos recomendados, em ordem estimada de ganho/risco.

| Mudança | Preservação da prova | Custo estimado |
|---|---|---|
| Limpar `chamadas.log` quando `_base_aval` já elimina todos os recibos e os recria. | Mantém históricos dentro dos casos, pid/hash próprios e novos recibos válidos. Elimina histórico de fixtures extintas que `_prova_conferencia` percorre integralmente. `bin/tests/test_censo_antes_da_vaga.sh:654–701`, `bin/disjuntor.py:3652–3671`. | 2–4 linhas [nao verificado] |
| Preparar um molde compilado pelo pai, antes dos quatro lotes. | Poupa três cópias integrais e seis chamadas `compileall`. Cada lote mantém cópia julgada privada, restauração, conferência e recompilação do alvo mutado. `bin/tests/test_censo_antes_da_vaga.sh:136–140,284–341,2222–2227`. | 8–15 linhas [nao verificado] |
| Calcular o prefixo relativo uma vez por diretório em `_foto` e `_ficha`. | Mantém inventário, atributos, comparação byte a byte e conferência independente. `bin/tests/test_censo_antes_da_vaga.sh:241–247,290–328`. | 6–10 linhas [nao verificado] |
| Gerar JSON de fixture pelo `mao` no forno. | Mantém `json.dumps`, mesmo payload e julgamentos em processos próprios. Atualmente são 38 chamadas textuais de fabricação de payload em `casos_pretool`. `bin/tests/test_censo_antes_da_vaga.sh:1472–1488,1545–1731`. | 15–30 linhas [nao verificado] |
| Consolidar o primeiro `git log` de `_pouso_conferido` com pais e corpo. | Poupa uma chamada git no pouso comum, preservando raiz, ordem, pais, marcas exatas e fotografia. Exige ajustar as âncoras dos mesmos mutantes e recertificar os leitores do juiz vivo. `bin/disjuntor.py:3473–3491`, `bin/tests/test_censo_antes_da_vaga.sh:2388–2394`. | 10–25 linhas [nao verificado] |

Ganho temporal individual de todas as propostas [nao verificado].

Contrato do construtor. Começar pelo próprio selo. RED para unidade omitida, duplicada, recibo absent​e ou trocado, falsa morte por `PREPARO`/`EXECUTOR`, âncora ausente, compilação falha, cópia contaminada, senha incorreta ou forno morto. Preservar todos os 168 mutantes, as oito origens reais, os oito controles e as seis negativas simultâneas do topo. Medir A/B integral pelo rito existente, com quatro lotes e mesmo teto. `bin/tests/test_censo_antes_da_vaga.sh:146–159,205–218,277–341,419–548,1848–1854,2199–2251`.

## 19/12 02:30 · sessao 073c7bbd5274 · - · - · origem=Ronald (tmux)

- **2693** — medir divergência atual entre as duas chamadas reais de `cobranca_da_justificativa`, usando `dias_do_fato` em lote. `app/ponto/services/justificativa.py:16`, `app/api/views.py:1948`, `app/ponto/views.py:1657`, `app/chamados/juizes.py:179`.
- **2725** — medir estoque remanescente reconhecível pelo turno real e pelo dia da saída prevista, importando `_fonte_viva` e `CargaDaJanela`. Acervo recomposto posteriormente [nao verificado]. `app/chamados/management/commands/migrar_data_evento_dia_do_turno.py:95`, `app/ponto/turnos.py:3295`.
- **2606** — medir itens confirmados barrados pela guarda atual, sem pergunta viva naquele dia. `app/chamados/services/regularizacao_ext.py:118`, `app/chamados/juizes.py:974`, `app/chamados/services/carga_pergunta_viva.py:67`.
- **2708** — medir conversas cuja validação foi registrada na auditoria e cuja data crua diverge do juiz. `app/chamados/services/validacao.py:819`, `app/chamados/services/validacao.py:872`, `app/chamados/juizes.py:351`.
- **2562, 2565** — reprodução de concorrência e relógio na sombra. `app/chamados/juizes.py:654`, `app/chamados/services/disputa_emissao.py:1030`.
- **2780** — incidência histórica depende da trilha do descarte, registrada apenas pelo logger. `app/chamados/services/disputa_emissao.py:453`.
- **2695** — reprodução da porta de aceite, pois mensagem livre não comprova intenção de aceitar. `app/chamados/services/acoes_chamado.py:84`, `app/chamados/models.py:1887`.

Minutos e divergência efetiva de TXT permanecem [nao verificado].

## 19/12 02:30 · sessao 4d01fd6573d2 · BO-ROTULO-TERCEIRO-VOCABULARIO · leitura · origem=Code

RESUMO: bloqueia 1 | proximo: medir B1 e corrigir a identidade da supressao | onde: app/escala/services/cadastro_realidade.py:1230

## 1. O B1 procede pelas portas de produção

| Passo | Veredicto |
|---|---|
| 1. Esmeril mede A em 18/12 | **Confirmado.** A janela termina ontem, em 17/12. O produtor real reconhece LIMBO e grava o EC medido em `ecs_a11`. `app/ponto/services/esmeril_espelho.py:75-78,112-119,250-260` |
| 2. Retrato publica aviso de 16/12 para A | **Confirmado.** Há produtor real do protesto de previsto indefinido, do veredito correspondente e da retenção que alimenta o aviso cadastral. `app/ponto/supra_juiz.py:261-262,408-411`, `app/escala/models.py:1773`, `app/folha/export.py:1482-1486`, `app/folha/portas_retencao.py:346-385` |
| 3. Admin cria B retroativo a 17/12 | **Confirmado.** A porta admite a data dentro do piso, encerra A em 16/12, cria B e regenera as células geradas do trecho aberto. `app/colaboradores/services/vinculo.py:64-87,245-252,316-330,350-361`, `app/ponto/portas/celula.py:336-356` |
| 4. Lista resolve A em 16/12 e B em 17/12 | **Confirmado.** A geradora dentro da vigência decide. A permanece com defeito mensal. A datada sobrevive e a condição `ec_medido == ec_da_lavra` falha. `app/escala/alimentacao.py:286-299,363-370`, `app/escala/models.py:1388-1397`, `app/escala/services/cadastro_realidade.py:675-693,1228-1233` |
| 5. Aparecem duas A11 da mesma pendência | **Confirmado.** A datada oferece o Plano de A, enquanto a agregada usa o posto vigente de hoje, potencialmente o de B. `app/escala/services/cadastro_realidade.py:872-885,925-930,1234-1240` |

O contraexemplo é alcançável pelas portas reais, considerando a competência aberta e células geradas. Sua execução integral e ocorrência efetiva na frota estão [nao verificado].

**Quanto dura?** Até a próxima lavra bem-sucedida que medir B. No exemplo, a rodada prevista é 19/12 às 08:52, medindo até 18/12. Se B estiver fora de LIMBO, a agregada desaparece. Se B estiver em LIMBO, as duas assinaturas passam a representar identidades distintas. A duração esperada é inferior a um ciclo diário, acrescido do tempo de execução. Duração efetiva [nao verificado]. `app/config/crons.py:694`, `app/ponto/services/esmeril_espelho.py:78,115-119,348-382`

## 2. Enquadramento pelo PRINCÍPIO

| Critério da EMENDA-V3 | B1 |
|---|---|
| Grava dinheiro errado | Não. A falha está na composição da lista. O caminho monetário consulta as assinaturas diretamente. `app/escala/services/cadastro_realidade.py:1225-1240`, `app/escala/services/escala_certa.py:26-47` |
| Mexe em competência exportada | Não. A lista exclui os avisos das competências entregues. `app/escala/services/cadastro_realidade.py:665-671` |
| Corrompe ou mistura dado gravado | Não. Produz uma apresentação redundante, com acréscimo indevido no contador de ocorrências. `app/escala/services/cadastro_realidade.py:1227-1240,1258-1263` |
| Regressão criada pela f4m | A condição já estava descrita no laudo f4k. A atribuição exclusiva à última volta está [nao verificado]. |
| Entrega obrigatória de x_3 descumprida | O item 4 exige cobertura datada com vínculo, posto e mês corretos. No B1, a datada cumpre essa entrega. A unicidade da pendência agregada e datada não está expressa no contrato. `x_3_contrato.md:20-24`, `app/escala/services/cadastro_realidade.py:675-693` |
| Bug provado no caminho da fatia | **Sim.** A supressão declara representar a mesma pendência e conserva uma ocorrência redundante apesar de possuir sua identidade medida. `app/escala/services/cadastro_realidade.py:1135-1144,1225-1239` |

O fundamento correto para bloquear é **bug no caminho da própria fatia**, previsto expressamente pelo PRINCÍPIO. A classificação do x_1 como descumprimento contratual é mais ampla que o texto literal de x_3. `CLAUDE.md:163-170`

A L-129 e a L-099 continuam respondidas pelos respectivos juízes. A cura anterior da autoridade cadastral deve ser preservada. `app/docs/LEIS.md:124,151`, `app/escala/services/cadastro_realidade.py:675-693`, `app/folha/portas_retencao.py:301-317`

## 3. QUANTO AFETA

| Competência | Dias com aviso | Dias de pessoas já com A11 | Dias sem essa cobertura |
|---|---:|---:|---:|
| 12 | 290 | 251 | 39 |
| 11 | 210 | 150 | 60 |
| Total | 500 | 401 | 99 |

Fonte e diferenças aritméticas de `x_4_medida.txt:1-3`.

Os 401 são **dias**, com coincidência por pessoa. Não demonstram 401 colaboradores, coincidência por EC/mês ou ocorrência de troca retroativa. O número efetivo de colaboradores atingidos por B1 e os minutos por competência estão [nao verificado].

**Sonda de leitura:** executar `lista()` e `ler_lavra()` sobre a mesma lavra, contar CIDs distintos por competência com A11 sem data e A11 datada cujo `ec_do_dia == ecs_a11[str(cid)]` e mês civil igual ao de `medido_ate`, verificando pelo `vinculos_do_dia_carregado` que o EC atualmente responsável pelo fim medido diverge do gravado; discriminar EC ausente. `app/escala/services/cadastro_realidade.py:1009,1127-1144,1225-1240`, `app/escala/alimentacao.py:332-343`, `app/ponto/services/esmeril_espelho.py:386-407`

Essa divergência identifica o efeito cadastral posterior à medição. A confirmação da origem administrativa de cada troca permanece [nao verificado].

O limite de dez colaboradores do LACO-MEDE-IMPACTO ainda precisa dessa medida. `app/docs/CORTES.md:706`

## 4. Menor cura correta

**Basta comparar a identidade efetivamente medida com a identidade vigente da datada**, exigindo EC conhecido e mês conhecido. A consulta ao vínculo atual do fim medido é dispensável para essa comparação. `app/escala/services/cadastro_realidade.py:1137-1144,1228-1233`

A condição proposta é:

```python
ec_medido = (d.get('ecs_a11') or {}).get(str(cid))
if ec_medido is not None and mes_da_lavra is not None and any(
        a['codigo'] == 'A11'
        and a['ec_do_dia'] == ec_medido
        and a['data'][:7] == mes_da_lavra
        for a in cad.get(cid, ())):
    continue
```

Sítio da cura em `app/escala/services/cadastro_realidade.py:1228-1233`.

### Todas as linhas da tabela 11(c)

Considerando o mesmo mês civil e a identidade medida conhecida.

| EC medido | EC atual no fim | EC datado | Hoje | Após a cura |
|---|---|---|---|---|
| A | A | A | Só datada | Só datada |
| A | B | B | Ambas | Ambas |
| A | B | A | Ambas | **Só datada** |
| A | Ausente | A | Ambas | **Só datada** |
| A | A | Ausente | Ambas | Ambas |

Resultados derivados de `app/escala/services/cadastro_realidade.py:1225-1240`.

### Efeito nos selos existentes

| Teste | Resultado esperado | [nao verificado]
|---|---|
| Mesmo vínculo, mês anterior | Conserva duas. `app/folha/tests/test_dono_cadastral_do_dia.py:501-508` |
| Agregada do vínculo de ontem, datada do novo | Conserva duas. `app/folha/tests/test_dono_cadastral_do_dia.py:511-517` |
| Mesmo EC e mês medidos | Conserva apenas a datada. `app/folha/tests/test_dono_cadastral_do_dia.py:520-526` |
| Mesmo caso, retirando `ecs_a11` | **Inverter para duas.** A identidade da medição tornou-se desconhecida. `app/folha/tests/test_dono_cadastral_do_dia.py:527-534` |
| Sem fim medido, mesmo com carimbo | Conserva duas. `app/folha/tests/test_dono_cadastral_do_dia.py:536-552` |
| Carimbo em mês diferente do fim medido | Conserva duas. `app/folha/tests/test_dono_cadastral_do_dia.py:556-563` |
| Vínculo histórico alterado após a lavra, datada pertencente a B | Conserva duas. `app/folha/tests/test_dono_cadastral_do_dia.py:566-576` |

O escritor grava conjuntamente `medido_ate` e `ecs_a11`. A fixture com apenas o primeiro campo deve adotar o comportamento conservador das lavras incompletas. `app/ponto/services/esmeril_espelho.py:278-283`

**Órfãos da cura.** Saem `ecs_da_lavra`, `ec_da_lavra` e o import local de `vinculos_do_dia_carregado`. Economiza-se a consulta em lote de duas a três queries quando existem candidatos à supressão. L-111 e MENOS-E-MAIS. `app/escala/services/cadastro_realidade.py:1027,1140-1144,1228-1229`, `app/escala/alimentacao.py:332-343`, `app/docs/LEIS.md:139`

### Retirar toda a supressão?

É uma redução possível, com custo superior de apresentação. No recorte medido existem até 401 dias candidatos à sobreposição. O número de linhas agregadas redundantes seria de até uma por colaborador coincidente, portanto o custo efetivo está [nao verificado]. `x_4_medida.txt:1-3`, `app/escala/services/cadastro_realidade.py:1222-1240`

Manter sempre ambas exigiria inverter também o selo da mesma identidade medida e conservar ocorrências redundantes no placar. A comparação direta elimina o B1 com menos consultas e mantém os casos legítimos de duas assinaturas. `app/folha/tests/test_dono_cadastral_do_dia.py:520-534`, `app/escala/services/cadastro_realidade.py:1234-1239,1258-1263`

## 5. Contrato da volta

**Arquivos da cura**

- `app/escala/services/cadastro_realidade.py:1027,1135-1144,1225-1239`
- `app/folha/tests/test_dono_cadastral_do_dia.py:501-576,614-658`

**Casos RED**

- Lavra real para A, aviso datado anterior à troca, criação retroativa de B com folga definida pela porta de vínculo. Exigir exclusivamente a datada de A, com seu endereço correto e uma ocorrência. `app/colaboradores/services/vinculo.py:245-252,316-361`, `app/folha/tests/test_dono_cadastral_do_dia.py:614-658`
- Fim medido atualmente sem vínculo, datada ainda pertencente a A. Exigir exclusivamente a datada. `app/escala/services/cadastro_realidade.py:1228-1233`
- EC da medição desconhecido, EC da datada desconhecido, mês distinto ou EC distinto. Conservar as respectivas assinaturas. `app/folha/tests/test_dono_cadastral_do_dia.py:501-576`

**Mutantes**

| Mutante | Caso que deve matar |
|---|---|
| Restaurar a exigência do vínculo atual no fim medido | A/B/A e A/ausente/A |
| Ignorar identidade do EC | Agregada de A, datada de B |
| Ignorar mês medido ou usar mês do carimbo | Mês anterior e virada do mês |
| Inferir EC medido ausente pelo cadastro atual | Novo RED da lavra sem `ecs_a11` |

Sítio dos mutantes em `app/escala/services/cadastro_realidade.py:1228-1233`. RED e execução dos mutantes [nao verificado].

O desenho cabe na regra existente, com uma condição simplificada e a retirada de uma consulta. O despacho da próxima volta depende da medida exigida pelo corte de 17/12, que manda reduzir a aviso ou lista ao DP caso se confirmem menos de dez colaboradores e nenhum exportado errado. `CLAUDE.md:175-180`, `app/docs/CORTES.md:706`

**DECIDIDO PELA LEI PRINCÍPIO (EMENDA-V3) + MENOS-E-MAIS + L-099: CONTINUAR**, com cura local da supressão e despacho condicionado à medida do B1. `CLAUDE.md:163-180`, `app/docs/CORTES.md:706`.

## 19/12 02:29 · sessao 470b9aaa2ae4 · - · - · origem=Ronald (tmux)

- **1369** — medida parcial em leitura. Usar `CargaDaJanela(colaboradores, ini, fim)` e `turnos(cid)` (app/ponto/turnos.py:3304,3358). Confrontar os pares emitidos por `_papeis_do_turno` com `intervalos_do_turno` e `pausas_abaixo_do_piso` (app/escala/utils.py:450-485, app/ponto/turnos.py:485-550). Contar pares externos omitidos pela não adjacência, separando conflitos conforme app/docs/PROMPTS.md:2003. Minutos de folha e erro exportado dependem de sombra.
- **2702** — medida parcial em leitura. `DecisaoHE.objects.vigentes()` (app/ponto/models.py:1315-1319) confrontada com recusas revogadas de origem sistema que o motor reincorpora (app/ponto/motor_calculo_v2.py:1585-1590). Medir colaboradores e dias expostos. Dinheiro depende do julgamento efetivo e da sombra (app/ponto/motor_calculo_v2.py:1620-1652).
- **1550** — sombra. Instrumento existente `plano_b_no_dinheiro` usa o motor com rollback (app/ponto/management/commands/plano_b_no_dinheiro.py:62-115).
- **1787** — sombra. A duplicação surge nos períodos do resultado do motor (app/ponto/calculador/alimentacao.py:241-318, app/ponto/calculador/periodo.py:736-746).
- **2328**, **2350** — sombra. A seleção real instancia o motor (app/core/regua_cct.py:428-482, app/ponto/motor_calculo_v2.py:3928-4007).
- **2330** — reprodução em sombra. O sinal histórico identifica uma batida e a trilha correspondente (app/ponto/services/par_relampago_na_lista.py:258-279). Identidade histórica das duas batidas do par embutido [nao verificado].

## 19/12 02:29 · sessao da508c7e0b6c · - · - · origem=Ronald (tmux)

- **1402** — medir divergência por data entre `datas_falta_janela` e o carimbo `detalhe['falta_min']` das linhas de `linhas_do_periodo`. Ausência de linha é indeterminação. Rateio por `minutos_de_falta_por_dia`. (app/folha/export.py:125,169; app/ponto/services/dia_pago.py:305-308,373-379,879)
- **2311** — medir abono positivo pelo `por_dia_da_grade`, utilizando `grade_da_celula` e cobertura vigente aprovada pelo catálogo SUPRIME. A carga em lote fornece células, vínculos e coberturas. Erro do TXT histórico [nao verificado]. (app/ponto/services/fechamento.py:1280-1335; app/escala/services/leitor_celula.py:487; app/ponto/turnos.py:3295-3412; app/ponto/catalogo/ausencias.py:293)
- **2832** — medir parcialmente tipos ativos sem faixa declarada que vencem pelo juiz `fatos_do_periodo`, com fallback confirmado por `faixa_de`. Exceções e recusas omitidas requerem reprodução. (app/docs/BACKLOG.md:2254,2832; app/ponto/precedencia.py:76,259,397)
- **1593** — fora. O relatório padrão consulta o juiz de desligamento e o filtro explícito de situações corresponde à seleção solicitada. O filtro cru no export está na trava de âncora. (app/relatorios/services.py:124-130,190,247; app/folha/export.py:930)
- **2845** — fora da medida de dinheiro. O escritor produz instante local naive, o leitor temporal normaliza o fuso e o juiz de lastro consulta o estado da lâmpada. Alteração causal de julgamento [nao verificado]. (app/ponto/management/commands/gerar_celulas.py:36-69; app/ponto/marcos.py:117-139; app/ponto/services/lastro.py:180)

## 19/12 02:28 · sessao cb908123a405 · - · - · origem=Ronald (tmux)

**A cura cabe na própria SELOS-LENTOS-CENSO-300.** O aval específico manda executar a fatia 2/2 como pré-requisito da SELOS n9, mantendo 420 s até comprovar folga em 300 s. Proíbe aumento de teto e retirada do selo. O PRONTO continua exigindo 168 mutantes mortos sem amostrar nem pular. `app/docs/CORTES.md:727`, `app/docs/BACKLOG.md:1528`.

- A moratória de ferramentas impede **obra nova** que toque `bin/`, `.claude/` ou `CLAUDE.md`, mas preserva as obras do comboio. Também admite exceção por bug provado que trave pouso de produto e estabelece uma bateria de host por vez na VM. Seu encerramento efetivo está [nao verificado]. `app/docs/BACKLOG.md:3326-3328`.
- A L-117 veda propor ou numerar lei nova sem corte literal. O aval SELOS-LENTOS-JA está expressamente registrado como regra de obra. `app/docs/LEIS.md:140`, `app/docs/LEIS.md:544`.
- O congelamento posterior da ESMERIL alcança a troca do wrapper. O orquestrador foi redirecionado ao runner e espera o pouso do registro do job. A dependência declarada é a ESMERIL esperar SELOS, conforme seu aval. `app/docs/CORTES.md:711`, `app/docs/CORTES.md:727`, `app/docs/CORTES.md:729`, `app/docs/CORTES.md:735-739`, `app/docs/BACKLOG.md:2965`.
- MUTANTE-SO-NO-FIM altera o momento da bateria de mutantes da obra, preservando integralmente sua lista e o portão. Não autoriza reduzir os 168 mutantes internos do selo. `app/docs/CORTES.md:720`.
- Contrato de volta: RED que morde, mutantes, inteira da cópia, opus final e pouso próprio do instrumento, observando o rito da petrea. `app/docs/LEIS.md:133`, `app/docs/LEIS.md:149`, `app/docs/BACKLOG.md:2966`.

## 19/12 02:28 · sessao 52bd7a2fb0c2 · - · - · origem=Ronald (tmux)

**1553 — O70** admite medida em leitura dos dias com célula sem geradora e vínculo reconhecido pelo juiz. O mesmo juiz exclui as células intencionalmente sem vínculo. `app/escala/alimentacao.py:240-298`, `app/ponto/services/vigia_cadastro_futuro.py:64-88`.

**2239 — FERIADO-NASCER-ACHADOS-V1** admite medida parcial da exposição atual de vínculos futuros excluídos da propagação, com alteração efetiva da classificação do dia pelos juízes de feriado e jornada. `app/colaboradores/services/feriado_do_posto.py:181-225`, `app/escala/models.py:1399-1553`.

As funções e assinaturas verificadas foram encaminhadas ao agente principal. Minutos e divergências efetivas do TXT permanecem [nao verificado].

As demais dívidas deste grupo exigem reprodução de portas, concorrência ou decisão cadastral do DP. `app/docs/BACKLOG.md:2196-2200,2240`.

## 19/12 02:28 · sessao 6da8ea4292a2 · - · - · origem=Ronald (tmux)

| Linha | Obra | Medida causal em leitura |
|---:|---|---|
| 2711 | BATIDA-DEDUP-RESIDUOS | Não. Reprodução concorrente das portas na sombra. As consultas precedem a criação, protegida por chave única. Trilha das tentativas descartadas [nao verificado]. `app/ponto/registro_batida.py:171-230`, `app/ponto/models.py:111`. |
| 2691 | BO-0611-05-RESTO-DA-CLASSE | Não. Reprodução das portas e do aparelho. A colisão retorna sucesso e a fila elimina a tentativa. A selfie pode impedir o envio. `app/api/views_core.py:664-678`, `app/static/pwa.js:158-162`, `app/templates/ponto/bater_ponto_v2.html:329-335`. |
| 2184 | CDV-D3-SAVE-INTEGRAL | Não. Reprodução concorrente na sombra. O escritor grava todos os campos e o histórico da transferência registra o posto, sem evidência do valor concorrente sobrescrito. `app/colaboradores/services/colaborador.py:152-160`, `app/colaboradores/views.py:1513-1528`. |
| 1828 | CADASTRO-DE-CCT-SEM-CARTORIO | Não. Reconstrução histórica e motor na sombra. O carimbo contém quatro parâmetros, enquanto o cartório registra alterações cadastrais. Múltiplas impressões também decorrem legitimamente da mudança de vínculo. `app/core/regua_cct.py:396-425`, `app/core/services/aplicacao_convencao.py:84-97`, `app/ponto/services/fechamento.py:167-180`. |

A função `regua_para(colaborador, competencia, tipo_ciclo=None)` consulta as aplicações ativas atuais e não aceita um estado histórico da aplicação. Por isso, o cruzamento com `regua_das_linhas(colab, mes, ano)` permite identificar exposição a divergências de régua. A atribuição causal à alteração de convenção permanece [nao verificado]. `app/core/regua_cct.py:231-275,297-380`, `app/folha/porta_export.py:286-293`.

## 19/12 02:28 · sessao cd297fa3e441 · - · - · origem=Ronald (tmux)

- **2235** pode medir exposição atual por efeito direto da regeneração: célula gerada, vínculo reconhecido por `vinculo_do_dia`, outro vínculo cobrindo o dia e ausência de guarda pela `competencia_fechada_para_celula`. As cargas são em lote. Dano consumado e minutos exigem reprodução na sombra (app/escala/alimentacao.py:54,107,213,240; app/ponto/portas/celula.py:248,285,336-357; app/folha/export.py:709).
- **2236** exige reprodução da invalidação. O log registra apenas a mudança da flag, sem a fotografia anterior do carimbo (app/colaboradores/services/vinculo.py:928-934; app/ponto/services/fechamento.py:2019-2025).
- **2840 e 2841** exigem reprodução da virada de dia e de falhas técnicas nas portas (app/colaboradores/services/vinculo.py:199-226,702-781; app/escala/signals.py:67,119).
- **2744** exige reprodução e trilha por ato indisponível (app/ponto/management/commands/aplicar_col900.py:207-241).
- **2788** exige reprodução de concorrência, carta multidiária e reversão (app/ponto/portas/celula.py:710-728,894-909,1393-1397).
- **2837** depende da lista do admin. O legado SOLO utiliza ausência genérica, com identificação textual, enquanto `CartaPermuta` exige contraparte (app/ponto/tests/test_o10b_editar_dia_troca.py:351-355; app/ponto/models.py:925-953; app/docs/PROMPTS.md:1907).

## 19/12 02:26 · sessao 00a0a9361e3a · APP-MENSAGENS-MSG-0 · construtor · origem=Code

RESUMO: bloqueia 1 | proximo: autorizar ajuste do selo sem Django | onde: app/chamados/tests/test_e4b_c4v11_memoria.py:85

**PAREI pelo limite de arquivos do brief.**

A cura exige ajuste em um quarto arquivo, `app/chamados/tests/test_e4b_c4v11_memoria.py:85-115`. Esse selo executa a função C2 extraída por AST e seus dublês não fornecem `PerguntaDisputa` nem `transaction`.

O ajuste necessário é fornecer a trava simulada e `transaction.atomic=nullcontext`, preservando as asserções existentes. `app/chamados/tests/test_e4b_c4v11_memoria.py:14,85-119`.

Cura, comentários, R1–R3 e mutantes aguardam esse aval. O RED permanece [nao verificado].

[Relato com o censo da ordem das travas](</tmp/tmp.v34I8exIYK/r.md>)

## 19/12 02:23 · sessao 5071b605304e · BO-ROTULO-TERCEIRO-VOCABULARIO · verificador · origem=Code

RESUMO: bloqueia 1 | fila 0 | proximo: corrigir a identidade usada na supressão da A11 agregada | onde: app/escala/services/cadastro_realidade.py:1230

## BLOQUEIA

**B1 — A A11 agregada pode duplicar a pendência do mesmo vínculo e mês depois de uma troca retroativa.**

Contraexemplo pelas portas de produção.

1. Em 18/12, o Esmeril mede até 17/12. O vínculo A está em LIMBO e a lavra registra sua identidade em `ecs_a11`. `app/ponto/services/esmeril_espelho.py:75-78,115-119,250-260`
2. O Retrato contém aviso de 16/12 para A, ainda sem folga definida em dezembro. `app/folha/portas_retencao.py:346-385`
3. O administrador cria um vínculo B retroativo a 17/12, com folga semanal definida. A termina em 16/12. A porta regenera as células a partir de 17/12. `app/colaboradores/services/vinculo.py:245-252,316-330,350-361`
4. A lista resolve corretamente A para 16/12 e B para 17/12. A A11 datada continua válida. Entretanto, `ec_medido=A` e `ec_da_lavra=B` impedem a supressão da agregada. `app/escala/services/cadastro_realidade.py:675-693,1137-1145,1225-1232`
5. Aparecem duas A11 cuja origem é a mesma pendência de A em dezembro. A agregada ainda oferece o Plano filtrado pelo posto vigente da pessoa, potencialmente o de B. `app/escala/services/cadastro_realidade.py:884-885,925-930,1234-1240`

**BLOQUEIA por contrato não cumprido.** A identidade efetivamente medida está disponível. A condição adicional sobre o vínculo atualmente responsável pelo fim da medição impede reconhecer a pendência já representada pela datada. O caso difere daquele em que a datada pertence a B e a agregada pertence a A, corretamente coberto pelo teste existente. `app/escala/services/cadastro_realidade.py:1225-1232`, `app/folha/tests/test_dono_cadastral_do_dia.py:564-576`

Há produtor real de LIMBO para o cenário de folga indefinida. `app/escala/regua_defesa.py:139-148,761-765`

Ocorrência na frota fornecida [nao verificado].

## Bloqueios anteriores

| Bloqueio | Veredicto |
|---|---|
| Resumo acusa falta de permissão quando a oferta desapareceu | **Curado.** O resumo recebe o estado calculado pelo detalhe. `app/colaboradores/views.py:1088-1092`, `app/folha/retrato_folha.py:1197-1202` |
| Terceira competência aberta conserva A11 falsa | **Curado.** O filtro consulta o defeito mensal do vínculo que responde atualmente pela data. `app/escala/services/cadastro_realidade.py:675-693` |
| Atual entregue esconde anterior aberta | **Curado.** A caminhada visita a anterior e exclui a fotografia da atual entregue. `app/escala/services/cadastro_realidade.py:665-671`, `app/ponto/services/esmeril_espelho.py:47-54` |
| Troca retroativa de vínculo faz o defeito e endereço seguirem a fotografia antiga | **Curado.** Lista e oferta vigente da gaveta passam pelo carregador oficial. `app/escala/services/cadastro_realidade.py:675-693`, `app/folha/portas_retencao.py:306-317` |

## 11. ESTA VOLTA

**(a) Endereço vigente.** A lista e a gaveta passaram a resolver o vínculo pela geradora da data. O carregador delega ao juiz existente. A leitura histórica continua utilizando os endereços lavrados. `app/escala/alimentacao.py:286-299,346-370`, `app/folha/portas_retencao.py:306-317`, `app/chamados/services/tarefa_do_dia.py:1103-1107`

**(b) Sem vínculo.** A lista conserva o aviso, com EC, posto e URL vazios. Na gaveta, o `continue` conserva exclusivamente o endereço produzido naquela consulta pelo C19. O endereço antigo deixou de ser copiado. Em condições estáveis, o próprio C19 oferece correção do vínculo quando o vínculo do dia inexiste. O Plano genérico do teste é uma oferta injetada. `app/escala/services/cadastro_realidade.py:689-693,877-883`, `app/folha/portas_retencao.py:18-20,306-317`, `app/chamados/services/tarefa_do_dia.py:775-784,945-950`, `app/folha/tests/test_dono_cadastral_do_dia.py:699-709`

**(c) Supressão.** A tabela abaixo representa o comportamento da condição atual, considerando o mesmo mês civil. `app/escala/services/cadastro_realidade.py:1225-1240`

| EC medido | EC atual no fim medido | EC da datada | Resultado |
|---|---|---|---|
| A | A | A | Só datada |
| A | B | B | Ambas, identidades distintas |
| A | B | A | Ambas, pendência duplicada — B1 |
| A | Ausente | A | Ambas, pendência duplicada — B1 |
| A | A | Ausente | Ambas |

**(d) C10 e propositor.** Continuam lendo a identidade do censo de fase. Seus endereços e critérios de identidade permanecem os anteriores. O encontro de C10 e A11 pode provocar o desempate F6 pelo juiz atual. `app/escala/services/cadastro_realidade.py:477-487,1177-1183,1325-1359`, `app/escala/services/propositor.py:489-515`

**(e) Consultas adicionais relativas à f4k.**

- **Lista:** para fotografias exclusivamente no formato novo, troca uma consulta `in_bulk` por duas ou três consultas do carregador. Acréscimo de uma ou duas consultas. A quantidade de consultas mensais depende das chaves EC/ano/mês efetivamente resolvidas. `x_11_delta_da_volta.patch:1-36`, `app/escala/alimentacao.py:54-83,146-163,363-370`, `app/escala/services/cadastro_realidade.py:679-687`
- **Gaveta:** duas ou três consultas adicionais em lote quando existe oferta autorizada do Plano. Zero se não há pares a carregar. `app/folha/portas_retencao.py:306-317`, `app/escala/alimentacao.py:363-370`

Latência e quantidade efetiva na frota [nao verificado].

## 1. UM DONO

Para os dois dias da medida fornecida, a apresentação esperada é esta. `x_4_medida.txt:4`, `app/folha/retrato_folha.py:580-600,1121-1127,1192-1205`

| Dia | Resumo e detalhe | Lista admin |
|---|---|---|
| 13/12 | Admin · Validar no fio · aviso cadastral | A11 · CADASTRO · 13/12 |
| 16/12 | Colab · Responder no app · aviso cadastral | A11 · CADASTRO · 16/12 |

- Escritor conserva o fio e a ação do C19. O aviso ocupa campo próprio. `app/folha/portas_retencao.py:369-411`
- PDF e Raio-X leem a distribuição de donos pelo mesmo `desenho_do_led`. As ações diárias ficam na gaveta. `app/folha/views_retrato.py:440-459,535-542`
- Retenção individual conserva o fio, verbo e destinos autorizados, acrescentando o aviso. `app/folha/fora_da_folha.py:351-365`
- O vigia dá precedência à porta publicada pelo C19. `app/chamados/services/vigia_fio.py:644-667`
- A indicação de falta de acesso ao Plano distingue oferta negada de oferta desaparecida. A permissão exigida corresponde à capacidade de editar escalas, conforme o contrato. `app/chamados/services/tarefa_do_dia.py:1008-1020`, `app/colaboradores/views.py:1003-1006`, `app/folha/retrato_folha.py:1103-1110,1197-1202`

Resultado efetivo nos dois dias em produção [nao verificado].

## 2. SEMÂNTICA

| Campo | Escritor e leitor |
|---|---|
| `dono` da linha | Fio agregado da pessoa, gravado pelo Retrato e consumido por `fio_da_linha`. `app/folha/retrato_folha.py:478-491,1331-1354` |
| `fio`, `dono` da publicação | Fio C19 e respectivo balde. Consumidos pela agregação e apresentação diária. `app/folha/portas_retencao.py:387-407`, `app/folha/fora_da_folha.py:263-289` |
| `acao` | Verbo, rota, ausência, turno e alvo quando aplicáveis. Alimenta a consulta vigente. `app/folha/portas_retencao.py:149-154,245-267,301-305` |
| `enderecos` | Ofertas estruturadas, com identidade do Plano quando conhecida. `app/folha/portas_retencao.py:390-407` |
| `destinos` | Referências resumidas de tela/id, lidas também pelo caminho histórico. `app/folha/portas_retencao.py:394-407`, `app/chamados/services/tarefa_do_dia.py:1103-1131` |
| `aviso_cadastral` | Classificação da divergência, data, EC, posto e texto. Consumido pela gaveta, lista e retenção individual. `app/folha/portas_retencao.py:369-385,415-421`, `app/escala/services/cadastro_realidade.py:673-693` |
| `avisos_cadastrais` | Projeção plural dos avisos diários, compatível com fotografia anterior. `app/folha/retrato_folha.py:1271-1275,1365-1366` |
| `tarefas_retencao` | Acervo das publicações diárias e demais bloqueios do export. `app/folha/retrato_folha.py:1332-1354` |

A data do aviso vem da célula retida. O mês é civil. `dia_do_turno` é transportado separadamente para localizar a operação no Fio. `app/folha/export.py:1460-1467`, `app/folha/portas_retencao.py:149-154,369-385`, `app/chamados/services/tarefa_do_dia.py:997-1009`

A inconsistência semântica encontrada está na identidade da A11 agregada, conforme B1.

## 3. FOTO

| Situação | Resultado |
|---|---|
| Fotografia anterior com aviso plural | Recupera o aviso e resolve o vínculo atualmente responsável pelo dia. `app/folha/portas_retencao.py:415-421`, `app/escala/services/cadastro_realidade.py:673-693` |
| Fotografia anterior aos avisos | Conserva o fio agregado e a leitura legada. `app/folha/retrato_folha.py:478-491,1141-1143` |
| Linha mista | Apresenta contagens de datas por dono. `app/folha/retrato_folha.py:603-629` |
| União de linhas | Concatena publicações e agrega os fios gravados. `app/folha/retrato_folha.py:1037-1048` |
| Usuário sem edição da escala | Apresenta indisponibilidade da ação e omite seu botão. `app/colaboradores/views.py:1003-1006`, `app/folha/retrato_folha.py:1103-1110,1133-1137` |
| Usuário sem permissão do Retrato | Recebe queryset vazio. `app/colaboradores/views.py:981-991` |
| Colaborador sem vínculo | A lista conserva o aviso publicado sem endereço. A nova publicação depende do vínculo resolvido. `app/escala/services/cadastro_realidade.py:681-693`, `app/folha/portas_retencao.py:346-352` |

Fotografia ausente é ignorada. Fotografia sem endereço ainda permite extrair o aviso. A leitura da A11 está fora das guardas de exceção dos demais produtores. `app/escala/services/cadastro_realidade.py:661-681,1105-1114`

## 4. LISTA

- A C15 desta funcionalidade saiu do produtor, registro de assinaturas e apresentação. `app/escala/services/cadastro_realidade.py:36,689-693,1029,1290`
- `MatrizC15Test` pertence a outro selo. `app/folha/tests/test_os6_fio_unico_sem_banco.py:200`
- A cobertura datada percorre as competências abertas e utiliza o K6 da empresa. `app/escala/services/cadastro_realidade.py:654-674`, `app/folha/export.py:668-705`
- O desempate consulta o juiz atual ou reaproveita a resposta atual da C11. A remoção da C14 utiliza a data da própria iteração. `app/escala/services/cadastro_realidade.py:1325-1359`
- A data e o endereço chegam ao HTML e ao PDF. `app/templates/escala/cadastro_x_realidade.html:31`, `app/escala/services/cadastro_realidade.py:1450-1459`

A medida contém 500 dias publicados, com 401 pertencentes a pessoas já presentes pela A11 agregada. A coincidência de EC/mês e a cobertura efetiva após o pouso permanecem [nao verificado]. `x_4_medida.txt:1-4` [nao verificado]

### Consumidores de `dias_na_lista`

- **Reatamento:** conserva seu produtor próprio C11 e a exigência de pai LIMBO vivo na fila. `app/chamados/management/commands/reatar_beco_folga_ao_limbo.py:51-72`
- **Alarme:** passa a reconhecer os novos dias CADASTRO e pode retirar um dia sem porta do conjunto de fio morto. `app/chamados/services/vigia_fio.py:196-208,273-279`
- **Disputas:** o backfill pode receber outro conjunto de candidatos porque seleciona `sem_porta`. Sua execução continua sob ordem. `app/chamados/management/commands/backfill_fio_morto_e4b.py:79-82`, `app/config/crons.py:888-889`

## 5. DINHEIRO

Nenhuma alteração direta de minuto, fechamento ou TXT encontrada no caminho estático.

1. O TXT obtém a apuração em somente leitura e consulta `classificar_export`. `app/folha/views.py:182-188`
2. A classificação utiliza o retentor das células julgadas. `app/folha/export.py:1096-1103,1356-1392`
3. Os avisos são publicados depois da classificação e da obtenção dos dias retidos. `app/folha/fora_da_folha.py:150-169,218-258`
4. As rubricas saem dos fechamentos e do conjunto selecionado pelo export. `app/folha/export.py:826-850`
5. A relavra automática grava `RetratoFolha.linhas` e `lavrado_em`, inclusive nas competências anterior e atual. `app/config/crons.py:1774-1776`, `app/folha/retrato_folha.py:1486-1502`, `app/folha/management/commands/lavrar_retrato_folha.py:65-79`

O juiz monetário de escala certa chama `assinaturas_do_colab` diretamente, sem os novos metadados da lavra. `app/escala/services/escala_certa.py:26-47`, `app/ponto/services/esmeril_espelho.py:115-119`

Igualdade monetária e de hashes na frota [nao verificado].

## 6. LEIS

- A L-129 continua dando precedência ao colaborador com pergunta exigível e alcançável. `app/docs/LEIS.md:151`, `app/docs/CORTES.md:565-567`, `app/chamados/services/tarefa_do_dia.py:814-847`
- A L-099 classifica folga indefinida como CADASTRO, inclusive com batida ímpar. `app/docs/LEIS.md:124`, `app/ponto/management/commands/e6_oraculo.py:77-110`
- A C11 conserva seu predicado de célula indefinida, pergunta viva, ausência de porta, defeito mensal e terminal ou M1. `app/escala/services/cadastro_realidade.py:538-609`
- A F6 continua consultando a autoridade vigente. `app/docs/PROMPTS.md:1858`, `app/escala/services/cadastro_realidade.py:1325-1359`

A violação encontrada é a duplicação da mesma pendência medida, conforme B1.

## 7. SELO

O recibo fornecido informa 271 testes verdes no recorte f4l, três mutantes mortos e RED com nove falhas. `x_9_red_mutantes.txt`, bloco `recorte_f4l`. Os casos correspondentes estão em `app/folha/tests/test_dono_cadastral_do_dia.py:634-803`.

Na f4m, o recibo registra 65 testes verdes e sete falhas com o mutante reaplicado. `x_9_placares.txt:1-3` [nao verificado]

**As duas fixtures da f4m mordem pela regra:**

- Fio único exige a rota e os parâmetros empresa, mês, ano, EC e posto da oferta vigente. `app/folha/tests/test_os6_fio_unico_sem_banco.py:480,546-550`
- Destinos do Retrato exige a conservação dos oito endereços históricos e a consulta exata ao carregador para o endereço vigente do Plano. `app/folha/tests/test_retrato_destinos_no_core.py:234-260`

Os selos de troca retroativa utilizam as portas reais de alteração do vínculo e lançamento de folga. A fixture força a lâmpada indefinida, e o caso sem vínculo injeta a oferta do Plano. A reprodução integral pelo cartório está [nao verificado]. `app/folha/tests/test_dono_cadastral_do_dia.py:614-632,644-646,699-730`

Os testes de troca consultam a lista com `ler_lavra=None`. Escapa-lhes, portanto, o encontro com a A11 agregada do B1. `app/folha/tests/test_dono_cadastral_do_dia.py:647-648,673-674,692-693`

## 9. LAVRA DO ESMERIL

Os campos novos são justificáveis para identificar a medição.

- `medido_ate` identifica o fim da janela medida, que pode pertencer a mês diferente do carimbo da lavra.
- `ecs_a11` identifica o vínculo que produziu a assinatura agregada, inclusive sem célula.

Ambos saem da própria medição e passam pelo escritor existente. `app/ponto/services/esmeril_espelho.py:115-119,250-283,348-382`

| Leitor de `ler_lavra` | Comportamento com lavra antiga |
|---|---|
| Cadastro x Realidade | Conserva agregada e datada quando falta a identidade medida. `app/escala/services/cadastro_realidade.py:1137-1145,1225-1240` |
| Aplicação da proposta | Consome `proposta` e `por_colab`. `app/escala/views.py:728-741` |
| Escala automática | Consome `por_colab`. `app/escala/services/escala_auto.py:168-185` |
| Validação de chamados | Consome `por_colab` e vínculo vigente. `app/chamados/services/validacao.py:1364-1375` |
| Pautas do Esmeril | Consomem as assinaturas anteriores. `app/ponto/services/pautas_do_esmeril.py:27-33,57-61` |
| Pauta semanal | Consome `por_assinatura`. `app/ponto/services/esmeril_espelho.py:410-419` |
| Comando Esmeril | Imprime assinaturas, universo e carimbo. `app/ponto/management/commands/esmeril_espelho.py:17-24` |
| API da mensageria | Seleciona os quatro campos anteriores. `app/api/views_mensageria.py:1810-1814` |

A lavra vazia conserva as A11 datadas pertinentes, pois o cadastro é reunido antes da leitura do Esmeril. `app/escala/services/cadastro_realidade.py:1107-1108,1127-1134`

`janela` conserva estaticamente o resultado anterior, inclusive sem empresa e com a atual entregue. Continua partindo da atual, examinando as anteriores pelo K6 e pela existência de célula, e terminando ontem. `app/ponto/services/esmeril_espelho.py:38-78`, `app/ponto/janelas.py:48-84`

## 10. CAMPO NOVO

`sem_acesso` é calculado para consulta individual com usuário identificado e oferta cuja permissão foi negada. É retirado das duas entradas da fotografia. O app mantém seu leitor próprio de perguntas. `app/folha/portas_retencao.py:358-363`, `app/folha/fora_da_folha.py:269,309-313,359-365`, `app/chamados/services/pergunta_no_app.py:70-79`

Sem `medido_ate`, conservar ambas as A11 evita apagar uma pendência cuja identidade medida é desconhecida. A duplicação transitória dura até uma nova lavra bem-sucedida, prevista diariamente às 08:52. `app/escala/services/cadastro_realidade.py:1137-1145,1225-1232`, `app/config/crons.py:694`

Duração efetiva em produção [nao verificado].

## 8. CLASSES DE REPROVAÇÃO

| Classe | Veredicto |
|---|---|
| Segundo juiz | C19 e juiz do vínculo preservados. `app/folha/portas_retencao.py:301-317,387-407` |
| Segundo escritor | Metadados passam pelo escritor existente. `app/ponto/services/esmeril_espelho.py:348-382` |
| Relógio fora da borda | Nenhuma nova leitura de relógio nos dois leitores desta volta. `app/escala/services/cadastro_realidade.py:644-696`, `app/folha/portas_retencao.py:281-318` |
| Derivação paralela | Ambos delegam ao carregador oficial. `app/escala/alimentacao.py:346-370` |
| Consulta por linha | Carga de vínculos em lote. Persiste a consulta mensal por EC/mês já registrada na fila anterior. `app/escala/services/cadastro_realidade.py:677-687` |
| Selo sem mordida | Mutante de endereço vigente morto pelo recibo f4m. `x_9_placares.txt:2-3` |
| Campo com dois significados | B1 demonstra a inconsistência entre identidade medida e identidade utilizada na supressão. `app/escala/services/cadastro_realidade.py:1225-1232` |
| Comentário falso | A descrição de supressão da mesma pendência é mais forte que a garantia efetiva, conforme B1. `app/escala/services/cadastro_realidade.py:1135-1136,1230-1232` |

**Veredicto:** devolver ao construtor na mesma obra pelo B1. Os bloqueios anteriores de autoridade do vínculo foram curados.

Verificação exclusivamente por leitura, sem alterações de arquivos, execução de Django ou subagentes. A cópia não disponibilizou metadados Git. Identidade do hash, completude contra a base e resultados de produção [nao verificado].

## 19/12 02:22 · sessao 7bc8776f276f · REGISTRO-LIMPO · leitura · origem=Code

RESUMO: achado 25 | proximo: medir 24 dividas e encaminhar 1 ao admin | onde: app/docs/CORTES.md:724

Critério aplicado: L-099 para a causa, estratificação para o impacto e quatro perguntas da ENTRADA-DE-OBRA (app/docs/LEIS.md:124; app/docs/CORTES.md:724; CLAUDE.md:233–239; app/docs/PROMPTS.md:3906). Confirmação do hash pelo Git [nao verificado].

| BACKLOG linha | obra | ja faz | colabs | minutos | exportada errada | cabe na origem | destino | obra dona | prova |
|---:|---|---|---|---|---|---|---|---|---|
| 2487 | C11-OPUS-2-SELO-INALCANCAVEL | ESTRUTURA. A precedência já decide pelo pedido pendente. Falta certificar o caso alcançável. | [nao verificado] | [nao verificado] | [nao verificado] | Sim, aviso no chip e teste pela precedência real. Padrão: apresentação pela fonte única. | MEDIR | ESPURIA-TELA-C11 | app/ponto/precedencia.py:381–398; app/ponto/tests/test_espelho_decidiu_icone.py:235–244 |
| 2490 | C11-OPUS-5-CITACAO-COMMIT | ESTRUTURA. A recusa permanece no veredito. A atribuição do comentário está errada. | [nao verificado] | [nao verificado] | [nao verificado] | Sim, comentário e aviso no cartão existente. Padrão: apresentação por estado. | MEDIR | ESPURIA-TELA-C11 | app/ponto/services/dia_decidido.py:400–404; app/ponto/tests/test_espelho_decidiu_icone.py:215; app/templates/ponto/partials/_decidiu_icone.html:9 |
| 2493 | DST-ESCRITOR-FORA-DA-PORTA | ESTRUTURA. Dois caminhos ainda rejeitam diretamente. | [nao verificado] | [nao verificado] | [nao verificado] | Não por cadastro. Padrão: escritor único, porta existente de justificativa. | MEDIR | DST-L2-JZ1 | app/ponto/services/entrada_sincronizada.py:43–47; app/ponto/services/triagem_batida.py:619–626; app/ponto/services/justificativa.py:363–425 |
| 2496 | REGULARIZACAO-ORDEM-DE-TRAVA | ESTRUTURA. Risco de inversão de travas declarado e ainda presente. | [nao verificado] | [nao verificado] | [nao verificado] | Não por cadastro. Padrão: ordenação consistente de travas transacionais. | MEDIR | DST-L2-JZ1 | app/ponto/services/regularizacao.py:87–104; app/ponto/signals.py:198–204; app/ponto/services/justificativa.py:117–132 |
| 2506 | LOGIN-PUBLICO-HERDA-SESSAO | ESTRUTURA. `AllowAny` mantém autenticação de sessão herdada. | [nao verificado] | [nao verificado] | [nao verificado] | Na configuração de autenticação da própria entrada. Padrão: Policy Enforcement Point. | MEDIR | LOGIN-PUBLICO-HERDA-SESSAO | app/api/views.py:209–216; app/api/views_core.py:192–199; app/config/settings/base.py:34–41 |
| 2514 | PORTA-MEDE-A-QUE-VAI-SAIR | ESTRUTURA. Rollout mede somente a competência corrente. | [nao verificado] | [nao verificado] | [nao verificado] | No seletor de competências existente. Padrão: agendamento por janela. | MEDIR | PORTA-DO-EXPORT-SEM-BECO | app/relatorios/management/commands/selo_leitores_no_mesmo_numero.py:77–91 |
| 2518 | S6-V3-CASO-INTERMITENTE-FERIADO | ESTRUTURA. V3 neutraliza feriado do intermitente. Caso literal de 12 h ainda sem prova V3. | [nao verificado] | [nao verificado] | [nao verificado] | Na bateria existente. Padrão: teste parametrizado pela regra. | MEDIR | V3-BATERIA-DE-CASOS-PELA-REGRA | app/ponto/calculador/alimentacao.py:613–617; app/ponto/calculador/regras.py:873–892; app/ponto/tests/test_feriado_um_juiz.py:831–855; app/ponto/tests/test_s6_intermitente_feriado.py:133–137 |
| 2519 | S6-FILA-FERIADO-EM-DOBRA-INTERMITENTE | ESTRUTURA. Motor já neutraliza o feriado, parâmetro continua sendo entregue. | [nao verificado] | [nao verificado] | [nao verificado] | Sim, rotulagem de parâmetro sem efeito. Padrão existente `EFEITO_SO_EM`. | MEDIR | S6-INTERMITENTE-FERIADO-CURA-A | app/ponto/motor_calculo_v2.py:3881–3885,3995–4006; app/core/regua_cct.py:103–124 |
| 2520 | S6-FILA-PROSA-FERIADO | ESTRUTURA. Comportamento já implementado. Contrato textual desatualizado. | [nao verificado] | [nao verificado] | [nao verificado] | Sim, correção da documentação de origem. Padrão: contrato documentado junto ao comportamento. | MEDIR | S6-INTERMITENTE-FERIADO-CURA-A | app/core/contrato_feriado.py:33–38; app/ponto/motor_calculo_v2.py:1076–1087,3881–3885 |
| 2523 | PORTA-ESTADO-NA-TELA-FILA | ESTRUTURA. Proteção parcial de encerramento, parse desprotegido, prazo duplicado e retorno ambíguo. | [nao verificado] | [nao verificado] | [nao verificado] | Aviso resolve os rótulos. Restante na porta existente. Padrão: máquina de estados e prazo único. | MEDIR | PORTA-ESTADO-NA-TELA | app/relatorios/management/commands/selo_leitores_no_mesmo_numero.py:196–211,379–387; app/folha/porta_export.py:1313–1330 |
| 2524 | PORTA-FILA-VIGIA-ISOLA-LINHA | ESTRUTURA. Vigia sem isolamento de exceção por tentativa. | [nao verificado] | [nao verificado] | [nao verificado] | Na própria varredura. Padrão: isolamento de falhas. | MEDIR | PORTA-DO-EXPORT-SEM-BECO | app/folha/porta_export.py:1341–1353 |
| 2525 | PORTA-FILA-DOIS-CRIADORES | ESTRUTURA. Unicidade física existente, dois caminhos criadores. | [nao verificado] | [nao verificado] | [nao verificado] | Na criação da tentativa. Padrão: escritor único e operação idempotente. | MEDIR | PORTA-DO-EXPORT-SEM-BECO | app/folha/porta_export.py:1109–1112,1164–1168; app/inteligencia/models.py:102–106 |
| 2526 | PORTA-FILA-RELOGIO-POR-ATO | ESTRUTURA. Ato usa instantes obtidos separadamente. | [nao verificado] | [nao verificado] | [nao verificado] | Na transição existente. Padrão: relógio único por ato, já empregado em `medir`. | MEDIR | PORTA-DO-EXPORT-SEM-BECO | app/folha/porta_export.py:374–401,1067–1068,1103–1106 |
| 2544 | MOTOR-TURNO-INSTR-FILA | ESTRUTURA. Relatório trunca listas sem indicação de corte. Cobertura do instrumento incompleta. | [nao verificado] | [nao verificado] | [nao verificado] | Parcialmente, aviso de truncagem no relatório existente. Padrão: truncagem declarada. | MEDIR | MOTOR-LE-O-TURNO-INSTRUMENTO | bin/turno_do_par_estado.py:46–75; app/core/medida_turno_do_par.py:425–455; app/docs/BACKLOG.md:2539 |
| 2553 | PLACAR-LIVENESS | ESTRUTURA. ESTADO ainda carece dos cinco indicadores contratados. | [nao verificado] | [nao verificado] | [nao verificado] | No placar existente. Padrão: monitoramento de indicadores operacionais. | MEDIR | PLACAR-LIVENESS | bin/gerar_estado.py:286–355; app/docs/RELATO-ARQUIVO.md:47549–47554 |
| 2567 | DEPLOY-PORTAO-RESTOS-V6 | ESTRUTURA. Guarda existe, mensagem recomenda operação que pode ser recusada. | [nao verificado] | [nao verificado] | [nao verificado] | Sim, mensagem no preflight existente. | MEDIR | BUG-DEPLOY-PORTAO-ANTES-DO-MIGRATE | bin/deploy.sh:166–210; app/docs/BACKLOG.md:2558 |
| 2568 | DEPLOY-EXCLUSAO-ENVELOPE | ESTRUTURA. Proteção por amostragem declarada, janela concorrente permanece. | [nao verificado] | [nao verificado] | [nao verificado] | Não por aviso. Padrão: exclusão mútua entre processos. | MEDIR | DEPLOY-RESTART-RESIDUAL | bin/deploy.sh:285–293,319–321; bin/cron_run.sh:8–13 |
| 2578 | E3-COL962-C6-X-LAMPADA | BATIDA. Caso histórico classificado X4 pelo juiz de dono. Situação atual [nao verificado]. | 1 caso histórico, atual [nao verificado] | [nao verificado] | [nao verificado] | Sim, lista ao admin para conferência da batida. Padrão: lâmpada existente. | LISTA AO DP | Admin | app/docs/RELATO-ARQUIVO.md:46947–46953; app/chamados/juizes.py:1684–1686; app/docs/LEIS.md:124 |
| 2651 | POLITICA-DAS-LATERAIS | ESTRUTURA. Política textual existe, coluna contratada ausente. | [nao verificado] | [nao verificado] | [nao verificado] | Na projeção da grade. Padrão: detecção de conflito por diff de arquivos. | MEDIR | POLITICA-DAS-LATERAIS | app/docs/GRADE-MESTRA.md:9; bin/placar_grade.py:33,443–457 |
| 2668 | PISTA-ESCOLHE-SOZINHA-PREPUSH | ESTRUTURA. Certificado aceita árvore idêntica, falta equivalência por alteração documental. | [nao verificado] | [nao verificado] | [nao verificado] | No pre-push existente. Padrão: certificado de artefato e cache por hash. | MEDIR | PISTA-ESCOLHE-SOZINHA | bin/pre-push.sh:55–73,164–187 |
| 2732 | PLACAR-FABRICA-MTIME | ESTRUTURA. Frescor julgado pelo mtime do arquivo. | [nao verificado] | [nao verificado] | [nao verificado] | No leitor existente. Padrão: timestamp do evento. | MEDIR | PLACAR-FABRICA-MTIME | bin/placar_code.sh:382–384 |
| 2733 | FIO-ESTADO-CARIMBO-VELHO | ESTRUTURA. Validação parcial do carimbo permite ausência de campos novos. | [nao verificado] | [nao verificado] | [nao verificado] | Na validação do carimbo. Padrão: esquema versionado. | MEDIR | FIO-ESTADO-CARIMBO-VELHO | bin/fio_estado.py:121–162; app/chamados/management/commands/vigiar_fio_morto.py:288–307 |
| 2769 | SONDA-SEM-GRANT | ESTRUTURA. Caminho de leitura ainda altera credenciais e privilégios. | [nao verificado] | [nao verificado] | [nao verificado] | Na entrada da sonda. Padrão: RBAC e privilégio mínimo. | MEDIR | SONDA-SEM-GRANT | bin/sonda_leitura.sh:140–143,157–164,191–193 |
| 2884 | SELO-CORTE-CITADO-EXISTE | ESTRUTURA. Selos conferem registro de cortes, falta conferir citações Python. | [nao verificado] | [nao verificado] | [nao verificado] | No selo existente. Padrão: integridade referencial. | MEDIR | SELO-CORTE-CITADO-EXISTE | bin/tests/test_leis_indice.sh:37–58; bin/tests/test_cortes_registrados.sh:15–35 |
| 2926 | DISJUNTOR-CENSO-SO-BRIEF-VIVO | ESTRUTURA. Decisões vêm do vivo, leitura de briefs antigos ainda pode causar recusa. | [nao verificado] | [nao verificado] | [nao verificado] | No censo existente. Padrão: versionamento de artefatos. | MEDIR | DISJUNTOR-CENSO-SO-BRIEF-VIVO | bin/disjuntor.py:3203–3227,3253–3276 |

Os padrões indicados respondem à quarta pergunta como soluções técnicas aplicáveis. Disponibilidade de peças comerciais específicas [nao verificado].

### Medidas históricas aproveitáveis

- **2487 e 2490:** smoke de 19/11 confirma perda do chip Folga. O registro de 1.434/56.362 dias com mudança de chip abrange outras causas. Os 22 rejeitados registrados no BACKLOG carecem de estratificação por competência (app/docs/RELATO-ARQUIVO.md:44596,44598; app/docs/BACKLOG.md:2490).
- **2553:** medida de 06/11 registra 642 casos ESTRUTURA entre 977 casos e 335 destinados ao admin. Impacto completo dos cinco indicadores por competência [nao verificado] (app/docs/RELATO-ARQUIVO.md:47537–47540).
- **2578:** sonda histórica em sombra registra 1 caso BATIDA, classe X4, em universo de 232 dias retidos. Fonte registrada `logs/FIO-E0-V4-E3/sonda_230c.out`, competência 11. A causa determina a lista ao admin pela L-099 (app/docs/RELATO-ARQUIVO.md:46947–46953; app/docs/LEIS.md:124).
- **2668:** registro de 25/11 às 21:51 relata execução adicional da suíte local após push de 20 commits com comboio já certificado. Impacto em colaboradores [nao verificado] (app/docs/BACKLOG.md:2668).

### Causas compartilhadas e donas

- **2487 e 2490:** apresentação da decisão de ausência. Dona ESPURIA-TELA-C11. A primeira envolve precedência, a segunda envolve comunicação da recusa (app/ponto/precedencia.py:381–398; app/ponto/services/dia_decidido.py:400–404).
- **2519 e 2520:** contrato textual desatualizado após neutralização do feriado intermitente. Dona S6-INTERMITENTE-FERIADO-CURA-A. A certificação V3 da 2518 pertence à bateria V3 (app/docs/BACKLOG.md:2518–2520).
- **2493 e 2496:** consistência das escritas de justificativa. Dona DST-L2-JZ1. Os mecanismos causais são caminhos escritores distintos e inversão de travas (app/ponto/services/justificativa.py:117–132,363–425).
- **2514, 2523, 2524, 2525 e 2526:** mesmo universo operacional da porta de exportação, com causas específicas de cobertura, estado, isolamento, criação e relógio (app/docs/BACKLOG.md:2514,2523–2526).
- **2567 e 2568:** mesma área de deploy, com causas distintas de mensagem de preflight e concorrência (bin/deploy.sh:166–210,285–293).
- **2732 e 2733:** validade de carimbos de instrumentos distintos, por timestamp e esquema, respectivamente (bin/placar_code.sh:382–384; bin/fio_estado.py:121–162).

### Sondas consolidadas

Todas as sondas de domínio devem cobrir o universo inteiro das competências 12 e 11/2026, respeitando o corte de cada empresa, validar filtros causais com FP=FN=0 e contar colaboradores distintos, dias e minutos por rubrica. Consultar o TXT vigente pela autoridade existente. Havendo TXT anterior pertinente ao fato histórico, incluir sua competência. (app/ponto/janelas.py:66–72; app/docs/CORTES.md:724; app/folha/export.py:668,743).

| Linhas | Sonda |
|---|---|
| 2487, 2490 | **Sombra:** `espelho_do_colab` (app/ponto/services/espelho.py:1258), `fatos_do_periodo` (app/ponto/precedencia.py:259) e `veredito_do_dia` (app/ponto/services/dia_decidido.py:358). Filtrar folga com pedido que vence a precedência e recusa cuja apresentação omite o estado. Contar colabs, dias, diferenças de apresentação e eventuais diferenças monetárias. |
| 2493, 2496 | **Sombra:** `resolver_cobranca_da_entrada`, `_autoresolve_f2_f4`, seleção da porta de justificativa e fluxo de regularização (app/ponto/services/entrada_sincronizada.py:19; app/ponto/services/triagem_batida.py:526; app/ponto/services/justificativa.py:363–425; app/ponto/services/regularizacao.py:87–104). Filtrar rejeições divergentes da seleção D3 e conflitos de ordem transacional. Contar colabs, dias, rejeições, abortos e diferenças de lavra. |
| 2506 | **Leitura dos registros de acesso e reprodução na sombra:** todos os POST de login nas duas competências, filtrando sessão válida com recusa CSRF anterior a `autenticar_colaborador` (app/api/login_helpers.py:123–167). Contar recusas causais, colabs identificáveis, casos sem identificação e minutos de batidas efetivamente prejudicados. |
| 2514, 2523–2526 | **Leitura de estados e reprodução na sombra:** `_alvos`, `estado_da_porta`, `tentativa_morta`, `vigiar_abertos`, `pedir`, `_cunhar` (app/relatorios/management/commands/selo_leitores_no_mesmo_numero.py:77–91; app/folha/porta_export.py:1095–1194,1313–1407). Filtrar competência anterior sem TXT omitida, falha de transição, tentativa contaminando a varredura, colisão de criação e divergência de relógio. Contar tentativas, empresas, colabs efetivamente atingidos e diferenças de rubricas pela porta `medir` (app/folha/porta_export.py:374). |
| 2518–2520 | **Sombra:** `rubricas_por_dia` e `do_dia` pelo percurso de `diff_calculador` (app/ponto/calculador/alimentacao.py:416; app/ponto/calculador/regras.py:873–892; app/ponto/management/commands/diff_calculador.py:416–425). Filtrar vínculo intermitente, feriado real e par fechado. Conferir o caso de 720 minutos normais, zero HE100 e dobra de feriado, bem como a neutralidade do parâmetro. |
| 2544 | **Leitura das fontes e sombra para impacto:** `censo_fontes`, `censo` (app/core/medida_turno_do_par.py:335,447) e renderização (bin/turno_do_par_estado.py:54). Contar sítios omitidos, truncados e ilegíveis. Nos caminhos afetados, conferir pares e jornadas pelo motor (app/ponto/motor_calculo_v2.py:3928) no universo completo das duas competências. |
| 2553, 2732, 2733 | **Leitura de registros e carimbos, sombra quando houver motor:** `o_que_segura`, `porta_alcancavel_do_dia`, `censo_alcance`, `motivos_que_o_evento_deixou`, `_ler_carimbo` (app/folha/fora_da_folha.py:307; app/chamados/juizes.py:1951; app/chamados/services/vigia_fio.py:524; app/chamados/services/fabrica_da_celula.py:236; bin/fio_estado.py:121). Contar dias retidos sem porta, POST lentos, HTTP500, recusas indevidas de batida, exceções engolidas, frescor incorreto e carimbos incompletos. Vincular cada ocorrência ao colab e à rubrica efetivamente atingida. |
| 2567, 2568 | **Leitura de registros do host:** todas as tentativas de deploy e execuções de cron nas duas competências. Confrontar estado de migrations, mensagem emitida e interseção temporal com crons (bin/deploy.sh:166–210,285–321; bin/cron_run.sh:8–13). Contar mensagens inconsistentes e execuções interrompidas. Impacto financeiro pelo elo atingido, quando demonstrável. |
| 2578 | **Sombra:** `pergunta_viva`, `fato_do_marco_no_espelho` e `InsumosDoDono.dono` (app/chamados/juizes.py:974–1004,1042–1110; app/ponto/management/commands/e6_oraculo.py:182–195). Filtrar o padrão causal da pergunta de intervalo pendente com marcos acesos e classificar BATIDA, CADASTRO ou ESTRUTURA. Contar colabs, dias e minutos retidos. |
| 2651, 2668, 2884, 2926 | **Leitura do host:** universo de raias, pushes, certificados, citações de cortes e briefs nas duas competências. Conferir `projecao`, comparação de árvores, selos de cortes e `censo_dos_briefs` (bin/placar_grade.py:460; bin/pre-push.sh:55–73; bin/tests/test_cortes_registrados.sh:15–35; bin/disjuntor.py:3203–3227). Contar conflitos omitidos, suítes redundantes, citações ausentes e recusas causadas exclusivamente por brief superado. Vincular eventual impacto à lavra afetada. |
| 2769 | **Leitura segura do catálogo e reprodução na sombra:** conferir role, privilégios e `has_table_privilege` (bin/sonda_leitura.sh:174), reproduzir na sombra os caminhos de alteração de ACL e credencial (bin/sonda_leitura.sh:140–164,191–193). Contar atos de escrita e privilégios alterados. Impacto financeiro depende de nexo causal demonstrável. |

Para os instrumentos de fábrica, tempo de suíte, quantidade de falhas e contagem de arquivos são medidas operacionais. O correspondente impacto em colaboradores e minutos permanece [nao verificado]. [nao verificado]

A execução das sondas em produção permanece condicionada à rota de leitura liberada pela SONDA-SEM-GRANT (app/docs/BACKLOG.md:2769).

### Total por destino

| Destino | Quantidade |
|---|---:|
| CURADA | 0 |
| AVISO | 0 |
| LISTA AO DP | 1 |
| FATIA DA OBRA DONA | 0 |
| MEDIR | 24 |
| **TOTAL** | **25** |

Os itens 2490, 2519 e 2520 têm saída simples identificada na origem. Mantive MEDIR pela exigência expressa de quantificação causal antes da destinação definitiva (app/docs/CORTES.md:724).

## 19/12 02:21 · sessao e52349f7a702 · REGISTRO-LIMPO · leitura · origem=Code

RESUMO: achado 26 | proximo: medir pelas funcoes existentes e consolidar nas donas | onde: app/docs/BACKLOG.md:2306

| BACKLOG linha | obra | ja faz | colabs | minutos | exportada errada | cabe na origem | destino | obra dona | prova |
|---:|---|---|---|---|---|---|---|---|---|
| 2306 | LEI-AKITA-POR-COMMIT | ESTRUTURA. Valida o termo quando presente, mas aceita sua ausência. | [nao verificado] | [nao verificado] | [nao verificado] | No juiz existente. Peça padrão: Architecture Conformance Test. | MEDIR | LEI-AKITA-POR-COMMIT | `bin/tests/test_lei_akita.sh:337-364,441-448`; `bin/commit_msg.sh:54`; `app/docs/GLOSSARIO.md:15` |
| 2325 | VAGA-NUNCA-OCIOSA | ESTRUTURA. Conduta declarada. Contador de minutos ociosos incompleto. | [nao verificado] | [nao verificado] | [nao verificado] | No contador existente de vagas. Peça de mercado [nao verificado]. | MEDIR | VAGA-NUNCA-OCIOSA | `.claude/skills/fila-e-dossie/SKILL.md:15-24`; `bin/codex_vagas_estado.py:22-65`; `bin/gerar_estado.py:261-269` |
| 2370 | TESTE-DO-ESTRANHO-T1 | ESTRUTURA documental. O hook já reconhece ORDEM-VIVA-TOPO como autoridade. Falta definição no glossário. | [nao verificado] | [nao verificado] | [nao verificado] | Sim, definição no glossário. Peça padrão: Single Source of Truth. | MEDIR | INVENTARIO-PELA-REGRA | `bin/hook_stop_fila1.py:247-286`; `app/docs/BACKLOG.md:8,2370`; `app/docs/GLOSSARIO.md:7-34` |
| 2371 | TESTE-DO-ESTRANHO-T2 | ESTRUTURA documental. Retirada de contexto implementada. Diagrama ainda omite a relação entre os três registros do caso 40588. | [nao verificado] | [nao verificado] | [nao verificado] | Sim, referência comum no diagrama. Peça padrão: Single Source of Truth. | MEDIR | INVENTARIO-PELA-REGRA | `app/chamados/services/contexto.py:108-127`; `app/docs/ARQUITETURA.mmd:286-304`; `app/docs/RELATO-ARQUIVO.md:57316` |
| 2372 | TESTE-DO-ESTRANHO-T3 | ESTRUTURA documental. A guarda L-097 existe e zera o par nas condições previstas. Falta explicação no diagrama. | [nao verificado] | [nao verificado] | [nao verificado] | Sim, documentar guarda e precedente. Peça padrão: ADR. | MEDIR | INVENTARIO-PELA-REGRA | `app/ponto/motor_calculo_v2.py:1594-1675`; `app/docs/ARQUITETURA.mmd:353-358`; `app/docs/GLOSSARIO.md:29` |
| 2375 | TESTE-DO-ESTRANHO-DOCS | ESTRUTURA documental. Leitor vivo já escolhe HANDOFF-SESSAO.md. Há documentos concorrentes de sessão e um contrato de API. | [nao verificado] | [nao verificado] | [nao verificado] | Sim, referência ao handoff autoritativo, preservando o contrato de API. Peça padrão: Single Source of Truth. | MEDIR | INVENTARIO-PELA-REGRA | `bin/handoff_sessao.sh:18`; `.claude/settings.json:40,53`; `app/docs/HANDOFF.md:1-4`; `app/docs/HANDOFF_SESSAO.md:1-8` |
| 2406 | INVENTARIO-SECAO-TESTES | ESTRUTURA. Inventário existente, classificação e tendência de testes incompletas. | [nao verificado] | [nao verificado] | [nao verificado] | Na renderização existente. Peças padrão: Fitness Functions e Architecture Conformance Tests. | MEDIR | INVENTARIO-PELA-REGRA | `bin/gerar_inventario.py:628-647`; `app/docs/GLOSSARIO.md:14-15` |
| 2407 | E4C-F5-L130-DUPLO | ESTRUTURA. O registro já acorda a célula. A devolução também a acorda explicitamente. | [nao verificado] | [nao verificado] | [nao verificado] | Na porta de devolução. Peça padrão: Transactional Outbox. | MEDIR | E4C-F5-INSTANTE | `app/chamados/services/validacao.py:479-490`; `app/chamados/models.py:5353`; `app/docs/GLOSSARIO.md:17` |
| 2408 | E4C-ABSORCAO-PAR | ESTRUTURA. Carimbo e registro de absorção permanecem separados no mesmo atomic. | [nao verificado] | [nao verificado] | [nao verificado] | Na materialização, pelo contrato de projeção/decisão existente. Peça padrão: Transactional Outbox. | MEDIR | E4C-F5-INSTANTE | `app/chamados/services/materializacao.py:1216,1241-1244`; `app/chamados/models.py:3930,5265-5273,5353` |
| 2409 | E4C-RETRATACAO-PAR | ESTRUTURA. Registro e carimbo separados emitem eventos. O ramo RETIDA exige atenção própria. | [nao verificado] | [nao verificado] | [nao verificado] | Na retratação pelo contrato existente. Peça padrão: Transactional Outbox. | MEDIR | E4C-F5-INSTANTE | `app/chamados/models.py:2556-2563,3969-3982`; `app/chamados/signals.py:280-292` |
| 2412 | CONTADOR-ELEGIVEIS-DA-11 | ESTRUTURA. Elegibilidade e dono já têm autoridades. Falta publicação conjunta conforme contrato v2. | [nao verificado] | [nao verificado] | [nao verificado] | Na camada de métricas existente. Peça de mercado [nao verificado]. | MEDIR | CONTADOR-ELEGIVEIS-DA-11 / PORTAO-DA-11 | `app/folha/porta_export.py:374-414,716-745`; `app/folha/export.py:879`; `app/docs/RELATO-ARQUIVO.md:45767` |
| 2417 | E4D-PUREZA-CONSTANTE-DE-MODULO | ESTRUTURA. Constante de módulo existe. Juiz continua lendo a classe. | [nao verificado] | [nao verificado] | [nao verificado] | No leitor da constante. Peça padrão: Single Source of Truth. | MEDIR | E4D-CONTRATO-ROTA-B | `app/chamados/models.py:2992`; `app/chamados/juizes.py:1628`; `app/docs/BACKLOG.md:841` |
| 2423 | RESTORE-CONFERE-RELOGIO | ESTRUTURA. Restore executado sem conferir relógios. | [nao verificado] | [nao verificado] | [nao verificado] | Validação prévia no restore existente. Clock Injection declarado para compensações, adequação ao restore [nao verificado]. | MEDIR | RESTORE-CONFERE-RELOGIO | `scripts/restore_tenant.sh:2-9`; `app/chamados/models.py:5229-5262`; `app/docs/BACKLOG.md:2423` |
| 2444 | ROTA-D-POR-TAMANHO | ESTRUTURA. Estimativa usa máximo dos cinco recibos sem distinguir tamanho. | [nao verificado] | [nao verificado] | [nao verificado] | Em `_rp_estima`. Peça de mercado [nao verificado]. | MEDIR | CCM / ESMERIL-DA-FABRICA | `bin/suite.sh:497-548`; `app/docs/BACKLOG.md:2444` |
| 2447 | CUSTO-DE-COORDENACAO | ESTRUTURA. Pouso parcial. F4 ainda inclui diários de máquina. Escada sujeita a corte posterior. | [nao verificado] | [nao verificado] | [nao verificado] | No disjuntor e teste de vocabulário existentes. Peça de mercado [nao verificado]. | MEDIR | CUSTO-DE-COORDENACAO | `app/docs/RELATO.md:8105`; `app/pautas/tests/test_contract_vocabulario.py:18-35`; `bin/disjuntor.py:2909-2921`; `app/docs/BACKLOG.md:3367` |
| 2455 | VIGIA-LISTA-ESPACO | ESTRUTURA. Mede temporários do Code, com retenção incompleta nesse universo. | [nao verificado] | [nao verificado] | [nao verificado] | Na retenção existente, com idade e dono vivo. Peça de mercado [nao verificado]. | MEDIR | VIGIA-DISCO | `bin/retencao_disco.py:96-99,204,324-334,530-533`; `app/docs/BACKLOG.md:2318` |
| 2462 | F5-H4-CAMINHO-PELA-TELA | ESTRUTURA de teste. Guarda implementada. Testemunha termina antes do POST subsequente. | [nao verificado] | [nao verificado] | [nao verificado] | No teste da tela existente. Peça padrão: teste de integração, adequação [nao verificado]. | MEDIR | E4C-F5-INSTANTE | `app/chamados/services/disputa_emissao.py:1658-1661,1771-1778`; `app/chamados/tests/test_e4c_f5_h4_resposta_apos_absorcao.py:564-588` |
| 2466 | E4C-F5-FILA-OPUS-B0935-SELO | ESTRUTURA de teste. Selo aceita `exclude` como variante do lote e reconhece somente um salto. | [nao verificado] | [nao verificado] | [nao verificado] | No selo existente. Peças padrão: análise AST e teste de mutação. | MEDIR | E4C-F5-INSTANTE | `app/chamados/tests/test_e4c_f5_selo_par_ato_coluna.py:302-332,381-407`; `app/docs/BACKLOG.md:2466` |
| 2469 | E4C-F5-FILA-OPUS-B0935-COMENTARIO | ESTRUTURA documental. Comentários transitórios permanecem. | [nao verificado] | [nao verificado] | [nao verificado] | Sim, comentário no próprio arquivo. Peça de mercado [nao verificado]. | MEDIR | E4C-F5-INSTANTE, próximo marco que tocar o arquivo | `app/chamados/juizes.py:1617,1791`; `app/docs/BACKLOG.md:2469` |
| 2470 | BUG-PAR-103-MUTANTES-MAIN | ESTRUTURA de teste. Testemunhas ainda deixam abertas as distinções dos dois mutantes. | [nao verificado] | [nao verificado] | [nao verificado] | Nos testes existentes. Peça padrão: teste de mutação. | MEDIR | BUG-PAR-VOLTA-AGORA | `app/chamados/tests/test_bug_par_103.py:64-76,101-120`; `app/docs/RELATO.md:11877`; `app/docs/BACKLOG.md:2647` |
| 2471 | T43-ORDEM-DE-QUERIES | ESTRUTURA de teste. Comparação de consultas sem controle do aquecimento. | [nao verificado] | [nao verificado] | [nao verificado] | No teste existente. Peça padrão: teste determinístico de desempenho, adequação [nao verificado]. | MEDIR | E2 tarefa do dia / FIO-E0-V4-PERGUNTA, atribuição formal [nao verificado] | `app/chamados/tests/test_e2_tarefa_do_dia.py:921-946`; `app/docs/BACKLOG.md:2471,2555` |
| 2473 | LOTE-MOTIVO-DO-SUCESSO | ESTRUTURA. Releitura já detecta recusa, mas reutiliza mensagem de sucesso. | [nao verificado] | [nao verificado] | [nao verificado] | Sim, mensagem de recusa na própria porta. Peça existente: releitura sob trava. Adequação de mercado [nao verificado]. | MEDIR | LOTE-MOTIVO-DO-SUCESSO | `app/chamados/services/validacao.py:1196-1208,1215-1224`; `app/templates/chamados/partials/_lote_preview.html:7-8` |
| 2474 | E4B-C12-BASE-ASSINATURA | ESTRUTURA de teste. Base congelada incompatível com `hoje=`, impedindo a prova S20. | [nao verificado] | [nao verificado] | [nao verificado] | No harness existente do modo `--base`. Peça padrão: teste de contrato, adequação [nao verificado]. | MEDIR | E4B-C12 | `app/chamados/tests/e4b_c12_base.json:14`; `app/chamados/tests/e4b_c12_verificar.py:178-199`; `app/chamados/tests/test_e4b_c12_orm.py:114` |
| 2476 | CODEX-MODELO-NO-WRAPPER | ESTRUTURA. Invocação sem modelo explícito e trilha sem modelo efetivo. | [nao verificado] | [nao verificado] | [nao verificado] | No wrapper e registro existentes. Peça de mercado [nao verificado]. | MEDIR | CODEX-MODELO-NO-WRAPPER | `bin/codex_pergunta.sh:856-859,925-926,1145-1159` |
| 2477 | B3-NAO-CONTOU-A-REPROVACAO-DA-F5 | ESTRUTURA. Identidade literal permanece. Causa histórica da reprovação omitida [nao verificado]. | [nao verificado] | [nao verificado] | [nao verificado] | Na identidade da obra consumida pelo disjuntor. Peça padrão: Single Source of Truth, adequação [nao verificado]. | MEDIR | CUSTO-DE-COORDENACAO-B3-POR-EFEITO | `bin/disjuntor.py:753-764,1436-1473`; `app/docs/BACKLOG.md:1536,2451` |
| 2485 | ESPURIA-TELA-C11-FILA | ESTRUTURA. Classe do dia já julgada. Existência do card ainda depende da folga da grade. | [nao verificado] | [nao verificado] | [nao verificado] | Nos leitores de apresentação existentes. Peça padrão: Single Source of Truth. | MEDIR | CLASSE / ESPURIA-TELA-C11 | `app/ponto/services/espelho.py:155,187,314-342,700,811`; `app/ponto/services/dia_decidido.py:206-215`; `app/templates/ponto/espelho.html:181` |

### Causas comuns

- **2407, 2408 e 2409.** Dupla emissão do evento de célula pelo mesmo ato. Dona E4C-F5-INSTANTE. `app/chamados/models.py:5265-5273,5353`.
- **2370, 2371, 2372 e 2375.** Documentação incompleta da autoridade e do funcionamento já existente. Dona INVENTARIO-PELA-REGRA, que também contém a deficiência de inventário da 2406. `app/docs/BACKLOG.md:2370-2375,2406`.
- **2447 e 2477.** Mesma família de coordenação. Identidade literal como causa histórica da 2477 permanece [nao verificado]. `bin/disjuntor.py:753-764`; `app/docs/BACKLOG.md:2451`.

### Medidas anteriores localizadas

- **2372:** perda de 240 minutos no caso de reprovação da virada 6x1. `app/docs/RELATO-ARQUIVO.md:56935`.
- **2406:** 28/11, `git grep` no HEAD, 257 mil linhas de produto e 412 mil de testes, incluindo 74 mil de instrumentos. `app/docs/BACKLOG.md:2406`.
- **2423:** 21/11, um sítio de restore identificado. `app/docs/RELATO.md:11810`.
- **2444:** 27/11, estimativa de 89 segundos contra espera registrada de 35–45 minutos. `app/docs/BACKLOG.md:2444`.
- **2466:** 21/11, A=0 e B=0 em 51.953 perguntas. `app/docs/BACKLOG.md:2466`.
- **2470:** 21/11, dois mutantes sobreviventes registrados. `app/docs/RELATO.md:11877`.
- **2471:** 21/11, diferenças de consultas 29≠28 no main e 28≠27 na F5. `app/docs/BACKLOG.md:2471`.

Impacto causal em colaboradores, minutos por competência e exportações erradas dessas medidas [nao verificado].

### Sondas necessárias

Para as sondas de produto, universo inteiro de cada competência envolvida, repetição na anterior sem ajustar o filtro, contagem de colaboradores distintos, minutos e FP=FN=0. Comparar TXT entregue em `app/folha/models.py:75-86` com a montagem real de `app/folha/export.py:802-857`. Classificar divergências pela autoridade `app/ponto/management/commands/e6_oraculo.py:53-110`. Regra `app/docs/CORTES.md:724`.

- **S1 — 2306:** leitura dos commits disponíveis pelo `julgar_commit` (`bin/tests/test_lei_akita.sh:441-448`), contando ausência de declaração, mudanças de padrão por obra e aceites indevidos. Universo do instrumento. Histórico disponível [nao verificado].
- **S2 — 2325, 2444, 2447, 2476, 2477:** leitura conjunta dos registros completos de vagas, jobs, chamadas e vereditos, pela função `ler` (`bin/codex_vagas_estado.py:22`), `_rp_estima` (`bin/suite.sh:497-548`), wrapper (`bin/codex_pergunta.sh:1145-1159`) e `_reprovacoes_finais` (`bin/disjuntor.py:1436-1473`). Contar ociosidade com obra pronta, erro de duração por tamanho, bloqueios indevidos, modelo divergente/ausente e reprovações sem identidade correspondente. Reprodução de `julga_b3` somente na sombra (`bin/disjuntor.py:2142-2155`).
- **S3 — 2370, 2371, 2372, 2375, 2406, 2447-F4, 2469:** leitura do inventário completo, leitores vivos e documentação, pelas autoridades `bin/hook_stop_fila1.py:247-286`, `bin/handoff_sessao.sh:18`, `bin/gerar_inventario.py:638-647` e `app/pautas/tests/test_contract_vocabulario.py:18-35`. Contar autoridades sem definição, referências conflitantes, testes sem classificação, diários incluídos e comentários obsoletos.
- **S4 — 2407, 2408, 2409, 2417, 2462, 2466, 2470, 2471, 2473:** universo conjunto de perguntas, decisões, células e colab-dias de cada competência e anterior. Em sombra, reproduzir as portas reais de devolução, absorção e retratação (`app/chamados/services/validacao.py:415-490`, `app/chamados/services/materializacao.py:1215-1244`, `app/chamados/models.py:2555-2563`), projeção temporal (`app/chamados/juizes.py:1610-1630`), H4 (`app/chamados/services/disputa_emissao.py:1658-1778`), divergência ato-coluna (`app/chamados/services/vigia_ato_x_coluna.py:12-34`), seleção de paridade (`app/chamados/management/commands/bug_par_103.py:37-88`), tarefa do dia (`app/chamados/services/tarefa_do_dia.py:1259`) e releitura do lote (`app/chamados/services/validacao.py:1215-1224`). Contar emissões por ato, divergências, mutantes sobreviventes, consultas frias/quentes, mensagens incorretas e delta material pelo fechamento real (`app/ponto/services/fechamento.py:648-679`).
- **S5 — 2412, 2485:** sombra, universo inteiro de empresas, fechamentos e colab-dias, inicialmente 11/2026 e 10/2026. Cruzar `classificar_export` (`app/folha/export.py:879`), `medir` (`app/folha/porta_export.py:374`), dono pelo E6 e `espelho_do_colab` (`app/ponto/services/espelho.py:1258-1300`). Contar elegíveis N/T, travados com e sem dia classificado, divergência causal dos 13 leitores, minutos e TXT. Respeitar a classificação não exclusiva por dono do contrato v2 (`app/docs/RELATO-ARQUIVO.md:45767`).
- **S6 — 2423:** sombra, comparar relógio da origem, relógio do destino e atos futuros no universo restaurado, por competência e anterior, pela autoridade temporal de `app/chamados/models.py:5229-5262`.
- **S7 — 2455:** leitura da árvore inteira de temporários e `codex_ws`, por `medir_tmp_code` e `plano_codex_ws` (`bin/retencao_disco.py:324-334,204`). Contar idade, dono vivo, bytes e inodes exclusivos, confrontando as metas do `app/docs/BACKLOG.md:2455`.
- **S8 — 2474:** sombra, repetir a testemunha S20 nas assinaturas congelada e atual pelo harness existente (`app/chamados/tests/e4b_c12_verificar.py:178-199`, `app/chamados/tests/test_e4b_c12_orm.py:168-205`). Contar incompatibilidades e resultados efetivos da prova.

### Total por destino

- CURADA — 0
- AVISO — 0
- LISTA AO DP — 0
- FATIA DA OBRA DONA — 0
- MEDIR — 26

**Total: 26/26.** Aplicado literalmente o requisito de medida antes do destino definitivo, inclusive às dívidas documentais e instrumentais. Causa ESTRUTURA nas 26, pelos sítios da tabela. Impacto de produção [nao verificado]. [nao verificado]

Identidade Git do conteúdo da cópia [nao verificado], por ausência dos metadados `.git`.

## 19/12 02:20 · sessao 3352326a9cff · - · - · origem=Ronald (tmux)

| BACKLOG | Causa | Resultado e destino | Origem, peça padrão e dona |
|---|---|---|---|
| 2487 | ESTRUTURA | MEDIR. A2 prioriza ausência pendente. Teste injeta combinação artificial, e a tela utiliza o veredito real. `app/ponto/precedencia.py:46–78,273–280,381–398`, `app/ponto/tests/test_espelho_decidiu_icone.py:185–189,235–244`. | Aviso na classe do dia, pela fonte única já usada. ESPURIA-TELA-C11, `app/docs/BACKLOG.md:2484–2485`. |
| 2490 | ESTRUTURA | MEDIR. Recusa preservada, comentário incorreto. Título genérico deliberado em `app/templates/ponto/partials/_decidiu_icone.html:9`. Autoridade em `app/ponto/services/dia_decidido.py:400–404,484–488`. Os 22 rejeitados não constituem censo causal. | Aviso ou correção de comentário na origem. ESPURIA-TELA-C11, `app/docs/BACKLOG.md:2490`. |
| 2493 | ESTRUTURA | MEDIR. Escritores diretos seguem vivos em `app/ponto/services/entrada_sincronizada.py:43–47` e `app/ponto/services/triagem_batida.py:619–626`. Universo D3 e retenção na porta `app/ponto/services/justificativa.py:289–322,363–425`. | Single Writer, porta existente. DST-L2-JZ1, `app/docs/BACKLOG.md:2420`. |
| 2496 | ESTRUTURA | MEDIR. Risco declarado de aborto integral pelo PostgreSQL. `app/ponto/services/regularizacao.py:87–104,124–135`, `app/ponto/signals.py:198–204`, `app/ponto/services/justificativa.py:117–132,167–171`. | Ordenação de locks e transação atômica na porta. DST-L2-JZ1, `app/docs/BACKLOG.md:2496`. |
| 2506 | ESTRUTURA | MEDIR. Login público herda SessionAuthentication. `app/api/views.py:209–216`, `app/api/views_core.py:192–199`, `app/config/settings/base.py:34–41`. | Policy Enforcement Point, na configuração de autenticação da rota. LOGIN-PUBLICO-HERDA-SESSAO, `app/docs/BACKLOG.md:2506`. |
| 2518 | ESTRUTURA | MEDIR. Alimentação classificada da V3 neutraliza calendário intermitente, o teste literal V3 de 12 h permanece ausente. `app/ponto/calculador/alimentacao.py:613–617`, `app/ponto/tests/test_feriado_um_juiz.py:831–855`, `app/ponto/tests/test_s6_intermitente_feriado.py:115–137`. | Teste parametrizado pela regra. V3-BATERIA-DE-CASOS-PELA-REGRA, `app/docs/BACKLOG.md:1763`. |
| 2519 | ESTRUTURA | MEDIR. Flag sem efeito no intermitente por calendário vazio. `app/ponto/motor_calculo_v2.py:3881–3885,3995–4006`. | Aviso pelo padrão de efeito parcial já existente, `app/core/regua_cct.py:103–124`. S6-INTERMITENTE-FERIADO-CURA-A, `app/docs/BACKLOG.md:2516`. |
| 2520 | ESTRUTURA | MEDIR. Divergência de prosa, comportamento já declarado por `app/ponto/motor_calculo_v2.py:1076–1087,3881–3885`. | Aviso documental em `app/core/contrato_feriado.py:33–38`. S6-INTERMITENTE-FERIADO-CURA-A, `app/docs/BACKLOG.md:2516`. |

Colaboradores, minutos e exportada errada de todas as oito linhas [nao verificado].

Sondas na competência 12/2026 e repetição na 11/2026, universo integral, conforme filtro causal.

- 2487/2490. Em sombra, `app/ponto/services/espelho.py:1258` e `:301–342`, A2 e `do_dia`. Censo de perda de classe com pedido aberto e de rejeição sem rótulo explícito, conferindo renderização, colabs/dias e rubricas.
- 2493/2496. Em sombra, reprodução dos atos reais de sincronização, triagem e DP com `pendentes_do_vinculo`, `retencao_da_retratacao` e transações concorrentes de regularização. Contar seleções divergentes, rejeições indevidas, deadlocks e minutos resultantes. `app/chamados/reconciliador.py:442–468`, `app/chamados/services/fecho_runtime.py:146–175`.
- 2506. Censo de todos POST de login e replay de cookies/CSRF em sombra. Identificar colabs efetivamente bloqueados, cruzar perda de batida com minutos. Limite de observabilidade em `app/core/views.py:1182–1209`, trilha CSRF durável apenas para POST de batida.
- 2518/2519/2520. Em sombra, `app/ponto/management/commands/diff_calculador.py:416–425`, filtrar vínculo intermitente e feriado real, separar par de 720 minutos, contar diferenças de horas normais, HE100 e dobra. Vigência da classificação desde 11/2026, `app/folha/export.py:385`.

Comparação de exportada pelo juiz já existente em `app/ponto/services/fechamento.py:1867` e leitores em `app/folha/porta_export.py:374`.

## 19/12 02:20 · sessao 2df172e139f1 · MOTOR-LE-O-TURNO · construtor · origem=Code

RESUMO: achado 1 | proximo: Code certificar RED-CERTO, mutantes e suite | onde: app/ponto/turnos.py:2001

## Cura B2

A construção está restrita aos três arquivos autorizados.

- O pareamento original mantém a borda em D+2 00:00. Havendo entrada aberta com PK e batidas adicionais dentro do envelope, ocorre um segundo pareamento com cópias independentes e os mesmos insumos. `app/ponto/turnos.py:1984-2016`
- Somente o turno fechado com a mesma PK de entrada pode substituir o aberto. A substituição é recusada se compartilhar alguma PK com outro turno do segmento. `app/ponto/turnos.py:2017-2024`
- A borda adicional é inclusiva e deriva de `ENVELOPE_FECHO_SEGUNDOS`. `app/ponto/turnos.py:2010-2013`

## RED esperado na BASE

`app/ponto/tests/test_o142_turno_invariante_na_janela.py:288::test_MORDE_virada_de_vinculo_com_saida_em_d_mais_2`

Na BASE, o segmento A exclui S pela borda superior (`app/ponto/turnos.py:1986-1992`, numeração original). O segmento B forma o par, mas o descarta pelo filtro de `data_turno` (`app/ponto/turnos.py:2001-2004`, numeração original). A primeira falha esperada é a ausência da PK de S na asserção da linha 296.

| Caso | Resultado exigido pelo teste | [nao verificado]
|---|---|
| 1.530 min | Fechado em D, C9 de 1.530/732 |
| 1.560 min | Fechado em D, C9 de 1.560/732 |
| 1.561 min | Separado, ambas as PKs presentes |
| D2 | Fecho em S1, 1.380 min |
| PK compartilhada | Entrada permanece aberta e S1 órfã |

`app/ponto/tests/test_o142_turno_invariante_na_janela.py:288-364`. Execução [nao verificado].

## D2 — Controle e colisão

Pela leitura do caminho de fechamento normal da main representada no anexo x_5, S2 já desaparece. No segmento B, S1 torna-se interna, S2 fecha o turno pertencente a D e o filtro descarta esse turno. A perda de S2 fica como saldo. `app/ponto/turnos.py:459-472,1514-1517,2003-2004`. Identidade com a main implantada [nao verificado].

O controle adicional inclui uma entrada aberta na véspera para garantir que L4 alcance o segundo pareamento. `app/ponto/tests/test_o142_turno_invariante_na_janela.py:337-350`

A colisão foi construída com marcos 23:00–22:00, E às 12:00 de D+1, S1 às 12:00:30 e S2 às 00:30 de D+2. S1 é órfã no primeiro julgamento e seria interna no segundo. A guarda recusa a substituição que repetiria essa PK. `app/ponto/turnos.py:459-472,1510-1513,2018-2023`, `app/ponto/tests/test_o142_turno_invariante_na_janela.py:352-364`. Execução [nao verificado].

## Mutantes

Cada diff é independente, preparado sobre a candidata, com três linhas de contexto. As mordidas descritas são esperadas pela leitura do código. Execução [nao verificado].

### L1 — Retirar a busca da saída

Morre no subcaso de 1.530 minutos, pela PK ausente. `app/ponto/tests/test_o142_turno_invariante_na_janela.py:296`

```diff
diff --git a/app/ponto/turnos.py b/app/ponto/turnos.py
--- a/app/ponto/turnos.py
+++ b/app/ponto/turnos.py
@@ -2004,7 +2004,7 @@
                       if t.data_turno and seg_ini <= t.data_turno <= seg_fim]
         abertos = [i for i, t in enumerate(seg_turnos)
                    if t.aberto and t.entrada is not None and t.entrada.pk is not None]
-        if abertos:
+        if False:
             # Busca a saída faltante até o envelope contado da meia-noite seguinte ao segmento.
             # O novo julgamento usa cópias próprias: os turnos já fechados mantêm seus carimbos.
             b_hi_fecho = timezone.make_aware(datetime.datetime.combine(
```

### L2 — Retirar a identidade da entrada

Morre no subcaso `mesma PK de entrada`. Escolhe o turno anterior já fechado, a guarda de colisão recusa a substituição e o turno de D permanece aberto. `app/ponto/tests/test_o142_turno_invariante_na_janela.py:327-335`

```diff
diff --git a/app/ponto/turnos.py b/app/ponto/turnos.py
--- a/app/ponto/turnos.py
+++ b/app/ponto/turnos.py
@@ -2016,7 +2016,7 @@
                          if t.data_turno and seg_ini <= t.data_turno <= seg_fim]
                 for i in abertos:
                     fechado = next((t for t in novos if not t.aberto and t.entrada is not None
-                                    and t.saida is not None and t.entrada.pk == seg_turnos[i].entrada.pk), None)
+                                    and t.saida is not None), None)
                     if fechado is not None and not any(
                             _pks_do_turno(fechado) & _pks_do_turno(t)
                             for j, t in enumerate(seg_turnos) if j != i):
```

### L3 — Borda superior exclusiva

Morre no subcaso `borda superior da carga inclusiva`, cuja S está exatamente à meia-noite de D+1 mais 26 horas. O teto declarado de 27 horas permite esse fecho normal. `app/ponto/tests/test_o142_turno_invariante_na_janela.py:320-325`

```diff
diff --git a/app/ponto/turnos.py b/app/ponto/turnos.py
--- a/app/ponto/turnos.py
+++ b/app/ponto/turnos.py
@@ -2010,7 +2010,7 @@
             b_hi_fecho = timezone.make_aware(datetime.datetime.combine(
                 seg_fim + datetime.timedelta(days=1), datetime.time.min)) + datetime.timedelta(
                     seconds=ENVELOPE_FECHO_SEGUNDOS)
-            extras = [b for b in bs if b_hi_dt <= b.timestamp <= b_hi_fecho]
+            extras = [b for b in bs if b_hi_dt <= b.timestamp < b_hi_fecho]
             if extras:
                 novos = [t for t in parear_turnos([_copy.copy(b) for b in seg_bs + extras], **insumos)
                          if t.data_turno and seg_ini <= t.data_turno <= seg_fim]
```

**L3b — Mutação complementar do limite de duração do pareador.** Morre no subcaso de 1.560 minutos. `app/ponto/tests/test_o142_turno_invariante_na_janela.py:292-318`

```diff
diff --git a/app/ponto/turnos.py b/app/ponto/turnos.py
--- a/app/ponto/turnos.py
+++ b/app/ponto/turnos.py
@@ -1449,7 +1449,7 @@
                 _separa = _vao_fecho > _teto_fecho
                 if _separa:
                     _aviso_pendente = False
-                    if _vao_fecho <= ENVELOPE_FECHO_SEGUNDOS:
+                    if _vao_fecho < ENVELOPE_FECHO_SEGUNDOS:
                         _dia_fecho = _data_do_turno(cur["entrada"], _vespera_fecho, b, cont_max_s)
                         _m_jornada = (marcos_por_dia or {}).get(_dia_fecho)
                         _teto_jornada, _do_dia_jornada = _teto_do_fecho(_m_jornada, cur["entrada"], b)
```

### L4 — Devolver o segundo pareamento inteiro

Morre no controle D2 com `aberto_anterior=True`. A saída passa de S1 para S2, produzindo 1.530 minutos contra os 1.380 exigidos. `app/ponto/tests/test_o142_turno_invariante_na_janela.py:337-350`

```diff
diff --git a/app/ponto/turnos.py b/app/ponto/turnos.py
--- a/app/ponto/turnos.py
+++ b/app/ponto/turnos.py
@@ -2014,13 +2014,7 @@
             if extras:
                 novos = [t for t in parear_turnos([_copy.copy(b) for b in seg_bs + extras], **insumos)
                          if t.data_turno and seg_ini <= t.data_turno <= seg_fim]
-                for i in abertos:
-                    fechado = next((t for t in novos if not t.aberto and t.entrada is not None
-                                    and t.saida is not None and t.entrada.pk == seg_turnos[i].entrada.pk), None)
-                    if fechado is not None and not any(
-                            _pks_do_turno(fechado) & _pks_do_turno(t)
-                            for j, t in enumerate(seg_turnos) if j != i):
-                        seg_turnos[i] = fechado
+                seg_turnos = novos
         out.extend(seg_turnos)
     out.sort(key=lambda t: t.data_turno)
     return out
```

## D4 — Comentários

Corrigidos em `app/escala/services/cadastro_realidade.py:78,107,120` e `app/ponto/turnos.py:1522`.

Redação sugerida para o Opus em `app/config/crons.py:556-558`:

> Lavra os pares acima do teto do dia, separados ou fechados com aviso, para a lista Cadastro x Realidade (C9). A situação é declarada pelo pareador. Aqui só se grava.

## Entrega

A leitura AST dos três arquivos foi concluída com sucesso. Django não foi executado. RED, GREEN, mutantes, suíte e medida financeira B1/B3 permanecem [nao verificado]. [nao verificado]

`LEI-AKITA: origem=app/ponto/turnos.py:1984, testemunha=ENVELOPE_FECHO_SEGUNDOS e data_turno, RED=test_o142_turno_invariante_na_janela virada de vinculo com saida em D+2, quem-mais-le=turnos_do_colab e pares_separados_pelo_teto, juizes novos=0, padrao=juiz unico`

## 19/12 02:20 · sessao 4ef9031d0684 · - · - · origem=Ronald (tmux)

Sete dívidas examinadas. Seis têm causa ESTRUTURA, destino MEDIR. Uma tem causa BATIDA, destino LISTA AO DP.

| BACKLOG | Causa | Já faz? | Destino | Obra dona |
|---|---|---|---|---|
| 2514 | ESTRUTURA | Rollout mede somente a corrente. `app/relatorios/management/commands/selo_leitores_no_mesmo_numero.py:77-91` | MEDIR | PORTA-DO-EXPORT-SEM-BECO |
| 2523 | ESTRUTURA | Tratamento parcial de falhas. Parse e encerramento desprotegidos. `app/relatorios/management/commands/selo_leitores_no_mesmo_numero.py:196-211` | MEDIR | PORTA-ESTADO-NA-TELA |
| 2524 | ESTRUTURA | Vigia sem isolamento por tentativa. `app/folha/porta_export.py:1341-1353` | MEDIR | PORTA-DO-EXPORT-SEM-BECO |
| 2525 | ESTRUTURA | Dois criadores, com unicidade física garantida. `app/folha/porta_export.py:1109-1112,1164-1168`; `app/inteligencia/models.py:102-106` | MEDIR | PORTA-DO-EXPORT-SEM-BECO |
| 2526 | ESTRUTURA | Relógio consultado em instantes distintos. `app/folha/porta_export.py:1067-1068,1103-1106` | MEDIR | PORTA-DO-EXPORT-SEM-BECO |
| 2578 | BATIDA | Caso histórico confirmado por sonda de 11/11. Classe X4, 1 caso em 232 dias retidos. `app/docs/RELATO-ARQUIVO.md:46947-46953` | LISTA AO DP | Admin |
| 2769 | ESTRUTURA | Escrita de privilégios e credencial na entrada da sonda. `bin/sonda_leitura.sh:140-143,157-164,191-193` | MEDIR | SONDA-SEM-GRANT |

Colaboradores, minutos e exportações erradas atuais [nao verificado]. Sondas consolidadas, padrões de mercado, referências adicionais e restrições de execução enviados ao agente principal.

## 19/12 02:19 · sessao 542aefedd1b5 · - · - · origem=Ronald (tmux)

Conferidas as 10 dívidas atribuídas, todas de causa ESTRUTURA. Os números por competência permanecem [nao verificado]. Recomendo MEDIR as 10, conforme o critério de app/docs/CORTES.md:724.

Enviei ao agente principal as referências, as quatro respostas por dívida, as obras donas e as sondas agrupadas. Nenhum arquivo foi alterado.

## 19/12 02:19 · sessao 0a6739d50347 · - · - · origem=Ronald (tmux)

As sete dívidas permanecem verificáveis na cópia e têm causa ESTRUTURA. Nenhuma tem medida completa de colaboradores, minutos e competências exportadas conforme FOLHA-ESTRATIFICA [nao verificado].

- **2423** — RESTORE-CONFERE-RELOGIO. Guarda ausente em `scripts/restore_tenant.sh:2-9`. Laudo de 21/11 aponta um sítio, sem medida de colaboradores (`app/docs/RELATO.md:11810`). Dona Code. Sonda em sombra pela regra de compensação em `app/chamados/models.py:5229-5262`, confrontando relógios e atos futuros.
- **2447** — CUSTO-DE-COORDENACAO. Pouso parcial (`app/docs/RELATO.md:8105`), F4 incompleta (`app/pautas/tests/test_contract_vocabulario.py:18-35`). Escada sujeita ao corte posterior (`app/docs/BACKLOG.md:3367`). Sonda pelo teste real, classificando ocorrências em produto e diários de máquina. Dona CUSTO-DE-COORDENACAO.
- **2455** — VIGIA-LISTA-ESPACO. Retenção somente mede arquivos temporários do Code (`bin/retencao_disco.py:324-334,530-533`). Sonda em leitura das árvores completas, idade, dono vivo e ocupação por inode, pelas funções `medir_tmp_code` e `plano_codex_ws` (`:204`). Dona VIGIA-DISCO (`app/docs/BACKLOG.md:2318`).
- **2474** — E4B-C12-BASE-ASSINATURA. Base incompatível com `hoje=` (`app/chamados/tests/e4b_c12_base.json:14`, `test_e4b_c12_orm.py:114`, `e4b_c12_verificar.py:178-199`). A função atual exige esse argumento (`app/colaboradores/services/desligamento.py:137`). Sonda na sombra pela execução da testemunha S20 em base e versão atual. Dona E4B-C12.
- **2476** — CODEX-MODELO-NO-WRAPPER. Modelo ausente da invocação e da trilha (`bin/codex_pergunta.sh:1145-1159,856-859`). Sonda sobre chamadas completas e metadados disponíveis, contando divergência de modelo e informações ausentes. Dona registrada em `app/docs/BACKLOG.md:2476`.
- **2477** — B3-NAO-CONTOU-A-REPROVACAO-DA-F5. Identidades distintas continuam literais (`bin/disjuntor.py:753-764`), contadas por ocorrência (`:1436-1473`). Causa histórica [nao verificado]. Sonda pelos transcritos com `_reprovacoes_finais` em leitura e `julga_b3` em sombra (`:2142`). Dona CUSTO-DE-COORDENACAO-B3-POR-EFEITO (`app/docs/BACKLOG.md:2451`).
- **2485** — ESPURIA-TELA-C11-FILA. Card depende da folga da grade (`app/ponto/services/espelho.py:155,187,700,811` e `app/templates/ponto/espelho.html:181`). A classe já existe pela autoridade (`app/ponto/services/espelho.py:314-342`, `app/ponto/services/dia_decidido.py:206-215,358-406`). Sonda em sombra pelo `espelho_do_colab` (`:1258`) e `montar_semanas` (`:164`), cruzando todo colab-dia das duas competências, os predicados de card, os 13 leitores e o efeito nas rubricas exportadas. Dona CLASSE (`app/docs/BACKLOG.md:2485`).

Peça de mercado para compensação temporal declarada como Clock Injection e relógio lógico híbrido (`app/chamados/models.py:5237-5241`). Para as demais [nao verificado].

_4727 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
