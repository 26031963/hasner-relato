# CODEX-ESTADO

> Ultima resposta processada: **18/12/2026 17:04** · publicado em **18/12/2026 17:05** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 18/12 17:04 · sessao 27d85a8b73b0 · B3-SOLTA-INSTAVEL · leitura · origem=Code

RESUMO: achado | proximo: baratear o B3 no proprio selo, com bateria serial e teto de 300 s | onde: app/docs/PROMPTS.md:3983

## 1. Leis, cortes e avais vigentes

O aval decisivo é de **18/12 às 01:20**, CURAS-PELO-OPUS-1812-0120. Ele autoriza as curas do B3 e do censo antes da PETREA e responde expressamente sobre o teto. `app/docs/PROMPTS.md:3983`.

| Fonte | Texto e consequência |
|---|---|
| LEI-AKITA | “Custo de tempo nunca e' argumento.” Exige cura na origem, RED primeiro, medição pela função real e escopo literal do aval. `CLAUDE.md:11-33` |
| L-009 | Pré-aprovação cobre “ROTINA, nunca CONTORNO”. Pular prova exige autorização. `app/docs/LEIS.md:67` |
| L-070 | Selo com mock ou afirmação sobre saída precisa de caso que morda. `app/docs/LEIS.md:99` |
| L-074 | Um run por banco de teste e veredito pelo rc do processo. Trata do banco e do veredito, sem estabelecer duração da bateria de host. `app/docs/LEIS.md:103` |
| L-105 | Raia com suite verde pousa. Instrumento tem pouso próprio. `app/docs/LEIS.md:133` |
| TETO-HOST-1212-0715 | Permitia temporariamente três selos cortados exclusivamente por tempo, exigindo prova integral separada no SHA do pouso. Expirou, no máximo, em 15/12 às 07:15. `app/docs/CORTES.md:691` |
| TETO-HOST-ESCOPO-1212-0820 | Esclareceu que a proibição anterior incidia sobre o teto. Outras curas no executor podiam seguir seu rito. `app/docs/CORTES.md:694` |
| SELO-SO-QUANDO-MUDA-1212-0840 | Bateria completa na volta quando o diff toca `bin/`, `.claude/`, `CLAUDE.md` ou `app/docs/`. Proíbe mudar teto, apagar ou pular selo e mudar a bateria do pouso. `app/docs/CORTES.md:695` |
| SELOS-LENTOS-TETO-1312-1115 | Exceção de 420 s exclusiva do censo. Os demais ficam em 300 s. Proíbe amostrar ou pular casos e mutantes. `app/docs/BACKLOG.md:1527`, `app/docs/PROMPTS.md:3873` |
| CURAS-PELO-OPUS-1812-0120 | “Proibido: aumentar teto, tirar selo da bateria, afrouxar assercao dos mutantes.” O censo retorna a 300 s quando houver folga medida. `app/docs/PROMPTS.md:3983` |

### Paralelismo e duração da bateria

O FOCO-PRODUTO-V2 determina literalmente:

> “na VM, uma bateria de selos de host por vez”

Também exige medir selo lento sem outra bateria concorrente e usar pista disponível para a suite que puder ir para ela. `app/docs/PROMPTS.md:3870`, `app/docs/BACKLOG.md:3328`.

A moratória de ferramentas terminou com o comboio. O limite de concorrência é um item distinto, sem prazo declarado, e continuava sendo aplicado em 18/12. `app/docs/RELATO.md:4549`, `app/docs/RELATO.md:9745`.

O paralelo de 1 a 8 da suite refere-se ao Django. O teto de seis itens independentes depende de CPU, load e health medidos. Nenhum dos dois estabelece autorização para executar baterias de host simultâneas. `.claude/skills/suite-e-pistas/SKILL.md:19-27`, `CLAUDE.md:288-289`.

Não encontrei duração máxima total escrita para a bateria. O executor estabelece um teto individual dentro do laço serial; o orçamento total da bateria como obrigação de lei permanece [nao verificado]. `bin/suite_impacto_host.sh:16-65`.

O MUTANTE-SO-NO-FIM altera quando rodam os mutantes do recorte da obra. A lista de mutantes de cada selo e o portão continuam devidos. `app/docs/CORTES.md:709`, `app/docs/PROMPTS.md:3983`.

## 2. Quem depende do teto

| Consumidor | Efeito do corte |
|---|---|
| Bateria de host | Executa `test_*.sh` em série. Timeout comprovado pelo rc 124/137 e stderr próprio produz `VOLTA_INFRA`, rc 71. Interrompe a bateria imediatamente. `bin/suite_impacto_host.sh:16-60` |
| Volta intermediária | A bateria entra conforme os caminhos tocados. Rc 71 interrompe a seleção antes das labels Django e é propagado pela volta. `bin/suite_impacto.py:199-217,289-312`, `bin/suite.sh:256-277`, `bin/volta_intermediaria.sh:16-33,68-72` |
| Inteira pre-opus e pouso | Pela porta da volta, a bateria completa precede a suite. Corte impede a suite de começar e produz infra quando Ruff está verde. A chamada direta da suite Django tem caminho próprio. `bin/volta_intermediaria.sh:73-103`, `bin/suite.sh:256-277` |
| Pre-push | Executa selos específicos e sua própria suite. O teto de `selos_host` não é aplicado diretamente. `bin/pre-push.sh:14-38,159-200` |
| Régua | Executa a pasta de selos serialmente por chamadas diretas a Bash, sem aquele teto. Rc diferente de zero interrompe antes da suite e do novo carimbo. `bin/regua.sh:138-145,196-206` |
| Deploy | Executa seus próprios portões, incluindo o selo de reciclagem. A dependência do teto é indireta, pelo rito de certificação anterior ao pouso. `bin/deploy.sh:284-296,404`, `CLAUDE.md:171-174` |

**A a9 está coerente com o código.** O anexo apresenta `VOLTA_INFRA`, rc 71 e `labels=0`. As 67 mortes impressas são prova parcial da execução. O selo inteiro só conclui verde depois dos demais mutantes e autoprovas. `bin/suite_impacto_host.sh:49-60`, `bin/tests/test_b3_solta_sozinho.sh:2286-2288`.

Há ainda um problema de partida caso se tente mudar o teto no executor. A volta usa o executor da raiz chamadora e a pasta de selos da candidata. Alterar somente o executor na candidata pode deixar a própria volta submetida ao teto anterior. `bin/volta_intermediaria.sh:15-18`, `bin/suite.sh:272-277`, `bin/suite_impacto_host.sh:432-439`.

## 3. Anatomia do `test_b3_solta_sozinho.sh`

### Inventário

| Unidade | Quantidade |
|---|---:|
| Casos originais | 81 |
| Controles instrumentados, sem mutação | 81 |
| Mutantes principais | 101 |
| Autoprovas do executor | 26 |
| **Total nominal de execuções de caso** | **289** |

Contagem estática das listas, dos dois laços de casos, das chamadas `_mutante` e das autoprovas. As últimas incluem provas deliberadas de preparo quebrado, porta quebrada, sobrevivência e morte no passo errado. `bin/tests/test_b3_solta_sozinho.sh:1331-1339,1616-1626,1843-2123,2124-2285`.

### Onde está o custo

- Cada unidade reconstrói sua fixture de árvore e estado, prepara agentes e executa Git real. `bin/tests/test_b3_solta_sozinho.sh:55-95,115-138`.
- Cada controle ou mutante prepara uma cópia de `bin/`, instrumenta a execução e compara rastros. São 208 passagens por `_mutante`, incluindo as autoprovas. `bin/tests/test_b3_solta_sozinho.sh:1843-1894,2124-2285`.
- O próprio selo documenta aproximadamente sete chamadas por cópia. Já existe cache do código compilado, indexado por caminho e conteúdo. Ainda sobe um processo Python por chamada de porta. `bin/tests/test_b3_solta_sozinho.sh:1722-1732,1746-1772`.

O número de chamadas varia conforme o caso e o passo em que o mutante morre.

| Caso completo | Chamadas explícitas às portas |
|---|---:|
| `c_achado_solta` | 8 |
| `c_so_o_opus_final_solta` | 18 |
| `c_arvore_inteira` | 26 |

As portas compostas `_armada`, `_parada` e `_solta` incluem varredura e merge consecutivos. `bin/tests/test_b3_solta_sozinho.sh:104-151,285-295,326-346`.

A proporção real do tempo consumido por Git, Python, cópias e instrumentação permanece [nao verificado].

### Série e independência

Dentro de cada caso, os passos dependem do estado produzido pelo anterior. O mutante depende ainda do controle daquele mesmo caso, inclusive do rastro `ctl_portas_$5` e da identificação do passo que deve morrer. `bin/tests/test_b3_solta_sozinho.sh:136-151,1862-1894`.

Casos de famílias distintas são candidatos a execução independente, desde que tenham suas próprias árvores, estados, shims, arquivos temporários e rastros. Hoje esses recursos são compartilhados dentro da execução do selo. `bin/tests/test_b3_solta_sozinho.sh:29-35,63-67,1746-1772`.

### Comparação com os outros selos

| Selo | Desenho |
|---|---|
| `test_codex_n_vagas.sh` | 6 lotes, 57 casos e 88 mutantes. Pai confere inventário, identidade dos resultados, mortes e conclusão dos lotes. `bin/tests/test_codex_n_vagas.sh:108-112,1415-1447` |
| `test_censo_antes_da_vaga.sh` | 4 lotes, 8 famílias de origem, 8 controles e 168 mutantes. Pai exige as 184 unidades declaradas. `bin/tests/test_censo_antes_da_vaga.sh:28-41,136-165` |
| Forno do censo | Reutiliza código compilado e cria processo próprio por chamada, com argumentos, diretório, ambiente e descritores. As famílias de origem continuam usando Python diretamente. `bin/tests/test_censo_antes_da_vaga.sh:219-236,2208-2217` |

**Lotes cabem no B3.** Precisam agrupar controle e mutantes correspondentes, conservar as autoprovas e exigir resultado de cada unidade. Uma transposição direta da fila do censo perderia a dependência entre mutante e controle do B3. `bin/tests/test_b3_solta_sozinho.sh:1862-1894`.

O forno exige adaptação maior. O B3 prova injeções pelo PATH, falhas de Git, ordem das chamadas, exceções e escritas anteriores à falha. O protocolo atual do forno transporta um ambiente específico. Copiá-lo diretamente poderia perder essas testemunhas. `bin/tests/test_b3_solta_sozinho.sh:401-439,846-908,1708-1772`, `bin/tests/test_censo_antes_da_vaga.sh:445-505`.

Também seria insuficiente dividir a execução usando o argumento `$1` do B3, pois esse modo termina após os casos originais, antes dos controles e mutantes. `bin/tests/test_b3_solta_sozinho.sh:1618-1626`.

## 4. Desenhos possíveis

| Desenho | Custo e risco | Situação pela lei |
|---|---|---|
| Aumentar teto geral | Diff pequeno, espera maior diante de qualquer selo travado | Proibido |
| Aumentar somente o teto do B3 | Executor e teste contratual precisam mudar. Prolonga o custo do selo | Proibido | [nao verificado]
| Paralelizar a bateria completa | Muda a ordem, a interrupção no primeiro erro e a disputa por CPU | Contraria o desenho e os limites vigentes |
| Baratear o B3 mantendo execução serial | Preserva protocolo e reduz trabalho por unidade. Ganho ainda precisa ser medido | Compatível |
| Dois lotes internos do B3 | Pode reduzir tempo de parede com CPU disponível. Exige isolamento, inventário e guarda dos filhos | Compatível se conservar toda a prova |

Fundamento da comparação: `app/docs/PROMPTS.md:3870,3983`, `app/docs/CORTES.md:695`, `bin/tests/test_suite_impacto.py:957-987`, `bin/tests/test_codex_n_vagas.sh:30-107`.

**Recomendo baratear o próprio selo em série**, começando pela cura das fixtures e da normalização, aproveitando também a redução do custo de Git da CENSO-300. Medir o custo das cópias e dos processos auxiliares antes de acrescentar um executor de lotes. É o menor escopo que preserva o protocolo existente. `app/docs/RELATO.md:9703-9706,9726-9727`, `bin/tests/test_b3_solta_sozinho.sh:1722-1772,1843-1894`.

Se ainda faltar folga, o segundo desenho é dois lotes isolados, com guarda de descendentes e conferência integral das 289 unidades. O teto externo usa `--foreground`. Os outros selos documentam por que precisam recolher os filhos antes de apagar temporários. `bin/suite_impacto_host.sh:47-48`, `bin/tests/test_censo_antes_da_vaga.sh:35-41`.

### VM carregada

Os anexos informam B3 verde em 256 s e dois cortes de 300 s. Vagas e censo, executados juntos, chegaram respectivamente a 690 s e 878 s. A medição independente desses números permanece [nao verificado]. [nao verificado]

A cópia registra expressamente que duas baterias pesadas simultâneas foram erro de agenda. Registra também o B3 verde em 252 s, com 225 s de CPU. `app/docs/RELATO.md:8272,9776`.

Existem quatro vCPU destinadas aos testes, compartilhadas com os processos de desenvolvimento. Paralelismo interno adicional pode aumentar a disputa sob carga. O ganho efetivo permanece [nao verificado]. `.claude/skills/infra-operacional/SKILL.md:14`.

Há dois problemas distintos. O falso vermelho do B3 por normalização e o estouro de tempo. A cura registrada do primeiro passou em 378 s e 556 s sob load 11–15. Portanto, a estabilidade dentro dos 300 s ainda precisa ser demonstrada. `app/docs/RELATO.md:9726`.

O `test_disjuntor.sh` também tem dívida independente do B3, com 645 s na base e 661 s na j9. Seu encurtamento já tem dona na CUSTO-DE-COORDENACAO. `app/docs/RELATO.md:5651,8196-8199`.

## 5. Arquivos comuns e ordem de pouso [nao verificado]

| Obra | Arquivos e interseções comprovadas |
|---|---|
| B3-SOLTA-INSTAVEL | `bin/tests/test_b3_solta_sozinho.sh`. `app/docs/RELATO.md:9726,9745` |
| SELOS-LENTOS-CENSO-300 | `bin/disjuntor.py`, selo do censo, trecho do B3 em torno da linha 431 e selo novo `test_git_b3_direto.sh`. A redução do teto atingirá o executor quando houver folga. `app/docs/RELATO.md:24,9706,9727`, `app/docs/BACKLOG.md:1528` |
| PETREA-CODEX-1212-0945 | Wrapper, disjuntor, selo da lista fechada e ajuste do molde do censo. Interseção real com a CENSO-300. `app/docs/PROMPTS.md:3940`, `app/docs/RELATO.md:8445` |
| ESMERIL-DA-FABRICA | Selos `test_acorda.sh` e `test_rc_sem_colher.sh`, além da futura redação do rito. A queda no B3 é dependência da bateria. `app/docs/RELATO.md:9779,9798`, `app/docs/BACKLOG.md:2965` |

Não encontrei prova de que as três obras principais alterem diretamente `bin/suite_impacto_host.sh`. O inventário completo de suas candidatas externas à cópia permanece [nao verificado].

**Ordem proposta, já amparada pelos avais:**

1. B3-SOLTA-INSTAVEL, em pouso próprio. [nao verificado]
2. CENSO-300 sobre a árvore atualizada, preservando ambas as curas no selo B3.
3. SELOS-DE-HOST-VERMELHOS-NO-MAIN, n9.
4. ESMERIL, fatia 1.
5. PETREA, fatia do wrapper.
6. Demais fatias da ESMERIL.

O aval determina que as duas curas precedam a n9. A escolha de pousar B3 antes do censo é de encaixe técnico, pois os dois tocam regiões diferentes do mesmo arquivo e a cura B3 já tem entrega registrada. `app/docs/PROMPTS.md:3983`, `app/docs/RELATO.md:9706,9726`, `app/docs/BACKLOG.md:2965-2966`.

Essa sequência desfaz o ciclo registrado n9 → CENSO → PETREA → ESMERIL → n9. `app/docs/RELATO.md:9557`.

## 6. Quem constrói hoje

A cláusula foi alterada em 12/12, porém a habilitação do wrapper ainda espera seu próprio pouso. `CLAUDE.md:293-307`, `app/docs/BACKLOG.md:2966`.

| Arquivo | Construtor autorizado |
|---|---|
| `bin/suite_impacto_host.sh` e `bin/tests/test_suite_impacto.py` | Codex, pelo rito geral de `bin/`. A mudança nominal da CENSO-300 segue a autorização da cura pelo Opus. `CLAUDE.md:279-284`, `app/docs/RELATO.md:4426`, `app/docs/PROMPTS.md:3983` |
| B3, selo do censo e disjuntor nas duas curas | **Opus já**, pela exceção expressa de 18/12. `app/docs/PROMPTS.md:3983` |
| Wrapper, disjuntor e selo na PETREA | Opus na fatia pendente que habilita a regra nova. `app/docs/PROMPTS.md:3940` |
| Selos fechados da ESMERIL | Opus no rito atual registrado; partes comuns, Codex. `app/docs/RELATO.md:8159,9798` |

A lista fechada inclui os selos que nomeiam os itens protegidos. `bin/codex_pergunta.sh:293-302`.

Depois do pouso do wrapper, os caminhos entregues pela cláusula passam ao Codex, com mão única, inteira verde, Opus final independente e `APROVA-DIFF`. `bin/deploy.sh`, `bin/raspar_publico.py`, seus selos exclusivos e `.git*` continuam reservados ao Opus. `CLAUDE.md:297-307`.

## 7. Pergunta que só Ronald responde

**Nenhuma para o desenho recomendado.**

O teto, a preservação das provas, o construtor, a concorrência da bateria e a ordem dos pousos já têm resposta escrita. A escolha da otimização interna é decisão técnica. `app/docs/PROMPTS.md:3870,3983`, `.claude/skills/paradas-e-avais/SKILL.md:40-45`.

Elevar o teto ou dispensar prova exigiria novo corte. As candidatas existentes resolvem a questão pela preservação do teto e pela cura na origem. `CLAUDE.md:189-203`, `app/docs/LEIS.md:140`.

---

Leitura somente da cópia e dos anexos. Nenhum selo executado. A confirmação do hash por Git ficou [nao verificado], pois a cópia não contém o repositório Git. Uma janela inicial de leitura do B3 teve 140 linhas, acima do limite solicitado, sem justificativa prévia.

## 18/12 17:04 · sessao dc8ce9fbab42 · MOTOR-LE-O-TURNO · verificador · origem=Code

RESUMO: bloqueia 2 | fila 4 | proximo: corrigir a regressao do dia da jornada e satisfazer o PRONTO financeiro | onde: app/ponto/turnos.py:1454

## 1. Conferência dos achados de x_5

| Achado anterior | Situação na árvore atual |
|---|---|
| BLOQUEIA 1 — Regressão fora da classe | **Parcialmente resolvido.** O V1 original foi corrigido, mas a mesma família de regressão continua alcançável com marcos noturnos distintos. `app/ponto/turnos.py:1454-1459,1293-1299` |
| BLOQUEIA 2 — HE paga sem decisão | **Permanece.** O N9 continua documentando 288 min de HE automática. `app/ponto/tests/test_teto_vira_aviso.py:425-437` |
| FILA 1 — Carimbo perdido ao reparear instâncias | **Permanece.** `app/ponto/turnos.py:1304-1305` |
| FILA 2 — Lavra parcial substitui retrato | **Permanece.** `app/ponto/management/commands/lavrar_teto_do_dia.py:33-36` |
| FILA 3 — Comentários falsos | **Parcialmente resolvido.** O comentário do fecho foi atualizado. Cron e comentários da lista continuam desatualizados. `app/ponto/turnos.py:1442-1444`, `app/config/crons.py:556-558`, `app/escala/services/cadastro_realidade.py:78,107` |

## 2. CLASSE

### BLOQUEIA 1 — A exceção ainda muda o dia de outro par fora do alcance autorizado

A volta restaurou o teto civil, mas basta a jornada da véspera ter teto diário efetivo e cruzar a meia-noite para desarmar a separação. O código descarta justamente o valor do teto daquela jornada, sem exigir que tenha sido excedido. `app/ponto/turnos.py:1445-1459`.

**Contraexemplo novo para os testes desta volta**, sem pausa nem intervenção da ata. [nao verificado]

- Véspera D−1 com marcos 23:00–11:00. Teto de 960 min.
- Dia civil D com marcos 04:00–06:00. Teto de 360 min.
- Batidas em D, 00:00 E, 06:30 S, 10:00 E, 10:30 S.

A primeira jornada tem 390 min. Excede o teto civil, cabe no teto da véspera e não satisfaz L-084 em nenhuma das duas leituras. O intervalo entre os pares é de 210 min, acima do teto de absorção. `app/ponto/turnos.py:85-89,307-315,388,1240-1249,1339-1342`.

| Resultado | Main | Árvore atual |
|---|---|---|
| Primeiro par | Separado em fluxo, recuperado pelo O68b | Fechado diretamente |
| Dia do primeiro par | D−1 | D−1 |
| Dia do segundo par | D | **D−1** |
| Realizado em D−1 | 390 min | 420 min |
| Realizado em D | 30 min | Sem turno |

Na main, o primeiro turno aberto ocupa D−1 enquanto o segundo é julgado. Na árvore atual, a saída do primeiro está em D, o que deixa a véspera disponível pela guarda de `_vespera`. O segundo par também satisfaz o envelope da véspera. `app/ponto/turnos.py:235-237,307-315,1293-1299,1464-1465,1503-1504,1070-1087,701-704`.

A mesma regressão alcança um segundo par que efetivamente atravessa a meia-noite. Basta usar véspera 23:00–22:00 e segundo par 20:00 de D → 00:30 de D+1, conservando o primeiro par e os marcos civis acima. Os 270 minutos do segundo par mudam de D para D−1. `app/ponto/turnos.py:85-89,235-237,307-315,1454-1459`.

O produtor está no caminho normal do pareador por segmentos e do motor mensal, que filtram ou atribuem os períodos pelo dia julgado. `app/ponto/turnos.py:1973-1976`, `app/ponto/motor_calculo_v2.py:2630-2666,2710-2713`.

Ocorrência desses contraexemplos na frota [nao verificado].

### V1, V2 e L-084 da volta anterior

Os quatro subcasos novos preservam a trajetória da main pela leitura estática.

| Caso | Motivo |
|---|---|
| V1, marcos iguais | `_do_dia_jornada=False`, conserva a separação civil e permite O68b. `app/ponto/turnos.py:89,1457-1459` |
| V2, folga | Ausência de véspera apta, classe civil diurna. `app/ponto/turnos.py:293-298,1297-1299` |
| V2, véspera diurna | O juiz da classe devolve falso. `app/escala/servico_jornada.py:111`, `app/ponto/turnos.py:297-298` |
| Véspera deslocada | L-084 devolve `do_dia=False`, preservando o caminho anterior. `app/ponto/turnos.py:1240-1249` |

O teste cobre essas quatro geometrias, deixando de fora a véspera cruzada com marcos distintos e L-084 inaplicável do contraexemplo acima. `app/ponto/tests/test_teto_vira_aviso.py:145-181`.

### V3 — A impossibilidade geométrica está confirmada

Para uma entrada em D atribuída à véspera, a saída precisa satisfazer:

- `S ≤ hi(D−1) + teto_da_jornada`.
- `E > hi(D−1)`.

Logo, `S − E < teto_da_jornada`. O excesso positivo sobre esse teto é impossível nessa geometria. Marcos iguais usam o envelope, sem teto diário efetivo. `app/ponto/turnos.py:85-89,235-237,305-315`.

O próprio N7 cobra que o par de 480 min já esteja fechado antes de O68b, embora o teto da jornada seja 732 min. Essa exigência conserva a trajetória responsável pelo BLOQUEIA 1. `app/ponto/tests/test_teto_vira_aviso.py:131-143`.

### Alcance restante

- Os onze pares de origem, os três representativos da comp. 10 e o col879 sintético satisfazem a exceção quando chegam ao fecho com os marcos fornecidos. `app/ponto/tests/test_teto_vira_aviso.py:22-40,57-75`, `app/ponto/tests/test_h_portao_teto_do_dia.py:33-42`.
- Com dia civil igual ao dia da jornada, diurnos preservam o corte diário. Sem marcos, folga sem marcos, marcos iguais e plantão sem jornada declarada conservam o envelope. `app/ponto/turnos.py:85-89,1445-1459`.
- Para teto efetivo excedido e jornada cruzada, até 1.560 min, não identifiquei uma classe elegível omitida pelo fecho. As guardas anteriores de absorção continuam podendo retirar a candidata. `app/ponto/turnos.py:1368-1395,1454-1459`.

Cobertura integral dos pares de produção, inclusive os dois de 29/11 [nao verificado].

## 3. ORDEM E LIMITES

**Ordem conforme para uma mesma trajetória.** `_vespera` lê a entrada, os turnos anteriores e os marcos. Sua resposta independe de `cur["batidas"]`. Os ramos intermediários que consomem a candidata terminam em `continue`. O `append(b)` do fecho normal não altera os insumos dessa consulta. `app/ponto/turnos.py:1251-1261,1293-1300,1479-1503`.

A divergência de dia demonstrada resulta da mudança de trajetória, registrada no BLOQUEIA 1.

| Guarda | Conferência |
|---|---|
| L-084 | Predicado e leitura civil restaurados. Existe uma segunda consulta dos mesmos critérios sobre os marcos da jornada. `app/ponto/turnos.py:1240-1249,1445-1457` |
| 732/733 min | Fecha sem aviso em 732 e com aviso em 733, para previsto de 492 min. `app/ponto/turnos.py:1453-1459,1510-1513` |
| 1.560/1.561 min | Para teto de 732, fecha com aviso em 1.560 e separa em 1.561. `app/ponto/turnos.py:1454-1468` |
| O68b e O95 | Corpos preservados. A lista recebida pode mudar, conforme BLOQUEIA 1. `app/ponto/turnos.py:1070-1087,1162-1173,1522-1523` |
| Absorção | Guardas preservadas. A exceção pode alcançar a pausa deslocada que a main teria separado antes. `app/ponto/turnos.py:1368-1395,1479-1492` |
| Degenerado | Conserva a entrada aberta e declara a saída órfã. `app/ponto/turnos.py:1498-1501` |

**Previsto de 23 h e vão de 1.561 min:** fecha diretamente no E→S tanto na main quanto aqui. O teto diário é 1.620 min, a entrada está no marco e L-084 não se aplica. O68b é dispensável. O teste atual representa corretamente esse caminho. `app/ponto/turnos.py:85-89,1240-1249,1453-1454,1502-1513`, `app/ponto/tests/test_teto_vira_aviso.py:121-129`.

## 4. CARIMBO

- Escritor único `_declara_excesso_do_teto`, chamado na separação e no fecho efetivamente aceito. `app/ponto/turnos.py:176-180,1462-1463,1512-1513`.
- A saída consumida como pausa deslocada passa pelo `continue` anterior ao escritor do aviso. `app/ponto/turnos.py:1488-1492`.
- O leitor exige entrada aberta e saída órfã para separado. Para fechado, exige as duas pontas correspondentes. Deduplica pela identidade das duas batidas. `app/ponto/turnos.py:191-219`.
- Os segmentos pareiam cópias e preservam PKs. A lavra lê os turnos finais. `app/ponto/turnos.py:1962-1976`, `app/ponto/services/teto_na_lista.py:61`.
- A busca na árvore não encontrou leitor remanescente de `_separada_pelo_teto`. O escritor e o leitor atuais usam `_excesso_do_teto`. `app/ponto/turnos.py:176-199`.

**FILA 1 — Resultado anterior perde seu aviso ao reparear as mesmas instâncias.** Conservar o turno fechado de 17:30 → 06:30 e reparear suas batidas com marcos corrigidos elimina também o carimbo que o resultado anterior lê. N8 verifica somente o resultado novo. `app/ponto/turnos.py:199,1304-1305`, `app/ponto/tests/test_teto_vira_aviso.py:183-202`.

Consumidor C9 de produção que retenha simultaneamente os dois resultados [nao verificado].

## 5. DINHEIRO

### BLOQUEIA 2 — Continua possível aumentar HE paga sem decisão

Para o dia comum da fixture, previsto líquido de 432 min, intrajornada suprimida de 60 min e batidas 17:30 → 06:30 contra marcos 21:30–05:42, a main separa pelo teto de 732 min. Na ausência de ata que substitua o pareamento, a saída órfã e a entrada aberta não produzem período pago completo. `app/ponto/turnos.py:1445-1453,1464-1468`, `app/ponto/adaptador_motor.py:60-86`, `app/ponto/motor_calculo_v2.py:667-682,3046-3050`.

| Cadastro da janela | Base efetiva da HE após a cura | HE sem decisão individual |
|---|---:|---:|
| Ativa, duas pontas, piso e extra declarada zero | 492 min | 0 |
| Ativa, saída desligada | 540 min | 48 HE50 |
| Desligada | 780 min | 120 HE50 + 168 HE100 |
| Sem cadastro de janela aplicável ou sem vigência | 780 min | 120 HE50 + 168 HE100 |

Contas derivadas de `app/ponto/motor_calculo_v2.py:1562-1567,1876-1878,1928-1948,3053-3105,3147-3162`.

O N9 usa corretamente `minutos_base_da_he=None`. Nesse estado, o leitor utiliza `minutos_trabalhados`, de 780 min. A diferença é `780 − 432 − 60 = 288 min`. `app/ponto/motor_calculo_v2.py:281-285,1987-1992`, `app/ponto/tests/test_teto_vira_aviso.py:425-437`.

Mesmo quando a janela está ativa nas duas pontas, um piso de 60 min permite os 48 min posteriores ao marco. Uma extra declarada de 60 min antes da entrada também permite 60 min de HE pelo cadastro, sem `DecisaoHE` individual. São configurações previstas nos modelos. `app/colaboradores/models.py:69-80`, `app/escala/models.py:77-85`, `app/ponto/janela_he.py:127-136,197-200`.

### Contraexemplo com janela integralmente ativa

Permanece o contraexemplo de x_5, com os mesmos marcos, dia comum, sem véspera apta e batidas 00:00 E → 22:00 S em D.

- Vão de 1.320 min.
- Pareador mede a entrada a 150 min da ocorrência mais próxima do marco. L-084 fica inaplicável e a exceção fecha o par. `app/ponto/turnos.py:332-346,1240-1249,1454-1459`.
- Motor mede 1.290 min de distância da entrada ao marco de D e 462 min da saída ao marco de D+1. L-084 desativa sua janela. `app/ponto/janela_he.py:20-70`, `app/ponto/motor_calculo_v2.py:1743-1758,2184-2202`.
- Com previsto de 432 e suprimido de 60, resultam **828 min de HE**, divididos em 120 HE50 e 708 HE100. `app/ponto/motor_calculo_v2.py:3147-3162`.

Execução dessa geometria e existência em produção [nao verificado].

### Caminho até o gravado

| Etapa | Sítio |
|---|---|
| Pareamento e períodos | `app/ponto/motor_calculo_v2.py:551-553,578-579` |
| Dia julgado e cálculo do período | `app/ponto/motor_calculo_v2.py:2657-2666,2740-2745` |
| Base da HE e rubricas | `app/ponto/motor_calculo_v2.py:3053-3105,3147-3162` |
| Publicação da pendência | `app/ponto/services/espelho.py:741-768,817,956-965` |
| Retrato de HE sem decisão | `app/ponto/services/he_pendente_lavrado.py:98-116` |
| Soma e escrita mensal | `app/ponto/motor_calculo_v2.py:345-353`, `app/ponto/services/fechamento.py:1216-1221,1417-1426` |
| Escrita diária pelo mesmo resultado | `app/ponto/services/fechamento.py:1461-1478`, `app/ponto/services/dia_pago.py:202-210,394-395` |

Com janela desligada, o espelho deixa de produzir a pendência. A retenção do exportador depende das pendências lavradas e, portanto, não intercepta esses minutos pelo motivo HE sem decisão. `app/ponto/services/espelho.py:740-768`, `app/folha/export.py:1128-1145`.

### Dobra autorizada

Na fixture N4, a base de 492 menos os 60 min suprimidos produz 432 min de dobra. O componente feriado integra HE100 e é contado uma vez. `app/ponto/tests/test_teto_vira_aviso.py:370-377`, `app/ponto/motor_calculo_v2.py:1994-2016,349-357`.

Os 1.728 min das quatro dobras informadas no anexo correspondem aritmeticamente a quatro vezes 432. A classificação efetiva de cada feriado e o DIFF integral das competências 10, 11 e 12 permanecem [nao verificado].

### Competências exportadas

A guarda específica protege a competência 09/2026 nas empresas que a entregaram. `app/ponto/services/fechamento.py:39-53,773-775,855-857`, `app/ponto/services/dia_pago.py:484-493`.

Fora da guarda, o gravado pode ser atualizado pelo recálculo genérico, inclusive por evento, conforme L-113. `app/ponto/services/fechamento.py:759-765,1417-1426,2266`, `app/docs/LEIS.md:160-161`.

O aval permite o recálculo da 10 e da 11 e determina o encaminhamento da diferença da 10 ao DP. `app/docs/CORTES.md:714`, `x_7_aval.txt:2`.

Alteração efetiva de competência exportada e satisfação do PRONTO financeiro da frota [nao verificado].

## 6. LISTA C9

- **Contador:** `total=len(itens)` e as ocorrências da lista são contadas individualmente. A igualdade é válida para o mesmo universo apresentado. O campo `universo` conta colaboradores examinados. A lista pode excluir colaboradores indisponíveis ou empresas fora do filtro. `app/ponto/services/teto_na_lista.py:52-54,86-93`, `app/escala/services/cadastro_realidade.py:1077-1079,1136-1138`.
- **Dono:** insumos montados por competência do dia, vínculo do dia e juiz existente. A resolução de divergências entre assinaturas continua passando pelo mesmo juiz. `app/ponto/services/teto_na_lista.py:62-80`, `app/ponto/management/commands/e6_oraculo.py:182-193`, `app/escala/services/cadastro_realidade.py:1199-1250`.
- **Snapshot antigo:** ausência de `situacao` recebe `separado`. `app/ponto/services/teto_na_lista.py:111-123`.
- **Idempotência sequencial:** preservada pela chave histórica e `update_or_create`. Concorrência com `escopo_id=None` [nao verificado]. `app/ponto/services/teto_na_lista.py:101-108`, `app/inteligencia/models.py:89,103-105`.
- **Texto:** as duas situações constam individualmente em português, acompanhadas pelos horários e duração. `app/escala/services/cadastro_realidade.py:432-440`.

**FILA 2 — Lavra parcial substitui o retrato anterior.** Se falhar a medição de um colaborador, seus itens são descartados. O comando grava o retrato parcial antes de sair com erro. Comportamento herdado da main. `app/ponto/services/teto_na_lista.py:81-93`, `app/ponto/management/commands/lavrar_teto_do_dia.py:33-36`.

**FILA 4 — Dia do turno e marcos civis podem divergir no C9 separado.** Com véspera 23:00–01:30, dia civil 04:00–06:00 e batidas 00:00 → 08:00, o teto civil de 360 separa. A entrada aberta pertence à véspera, cujo teto de 390 também impede O68b. A lista publica a data e o vínculo da véspera, mas mostra os marcos civis 04:00–06:00 como cadastrados. Inconsistência herdada da main. `app/ponto/turnos.py:307-315,1445-1465,1070-1079,206-218`, `app/ponto/services/teto_na_lista.py:62-80`.

## 7. Classes de reprovação e selos

| Verificação | Resultado |
|---|---|
| Segundo juiz | Classe consultada pela autoridade existente. A exceção ainda desconsidera o valor do teto da jornada consultada, conforme BLOQUEIA 1. `app/escala/servico_jornada.py:104-111`, `app/ponto/turnos.py:1457-1459` |
| Segundo escritor | Carimbo e lavra conservam seus escritores próprios. `app/ponto/turnos.py:176-180`, `app/ponto/services/teto_na_lista.py:101-108` |
| Relógio fora da borda | A projeção civil restaurada recebe explicitamente o timestamp da entrada. `app/ponto/turnos.py:1445` |
| Derivação paralela | A classe e o dia usam funções existentes. Permanece a diferença entre distância circular do pareador e distância ancorada do motor, demonstrada no BLOQUEIA 2. `app/ponto/turnos.py:332-346`, `app/ponto/janela_he.py:20-70` |
| Campo com dois significados | BLOQUEIA 1 e FILA 4. `app/ponto/turnos.py:1445-1459,206-218` |
| Selo sem mordida | N7 cobra precisamente a antecipação do fecho que permite a regressão remanescente. `app/ponto/tests/test_teto_vira_aviso.py:131-143` |

### Registros alterados

- `test_contract_no_batida_date` registra a projeção civil realmente existente em `parear_turnos`. A expressão e a ocorrência correspondem ao sítio restaurado. `app/ponto/tests/test_contract_no_batida_date.py:401`, `app/ponto/turnos.py:1445`.
- `test_medida_turno_do_par` registra o escritor renomeado e a função interna `_teto_do_fecho`, que existem e são chamadas pela composição do juiz. `app/core/tests/test_medida_turno_do_par.py:159,188`, `app/ponto/turnos.py:176,1240,1447,1462`.
- Os registros correspondem à composição estática. Não identifiquei outra projeção civil introduzida e escondida pela volta. A composição, por desenho, exclui seus integrantes dos contadores externos e não certifica a correção da decisão interna. `app/core/medida_turno_do_par.py:380-398`.

**FILA 3 — Documentação restante:** o cron ainda descreve exclusivamente separados, comentários da lista ainda pressupõem cardinalidade por dia e `_cabe_na_jornada_da_vespera` afirma que o juiz da classe garante marcos distintos, embora aceite igualdade. `app/config/crons.py:556-558`, `app/escala/services/cadastro_realidade.py:78,107-112`, `app/ponto/turnos.py:229-230`, `app/escala/servico_jornada.py:104-111`.

## Fecho

O V1 anterior foi corrigido. A regressão de pertença persiste para uma véspera cruzada válida cujo teto sequer foi excedido. O bloqueio financeiro também permanece, inclusive com configurações válidas de janela ativa. `app/ponto/turnos.py:1454-1459`, `app/ponto/motor_calculo_v2.py:1720-1758,1928-1930,3147-3162`.

RED, mutantes, DIFF de frota e identidade Git da cópia [nao verificado].

Verificação somente por leitura. Nenhum arquivo alterado.

## 18/12 17:02 · sessao fd436bb8b12c · - · - · origem=Ronald (tmux)

**Menor diff técnico** — exceção nominal para o B3 no teto externo, mantendo o executor serial e todas as provas. Usar 420 s, como hipótese a medir, exige compatibilidade com as leis vigentes. A medida anterior de 256 s e os dois cortes a 300 s constam do anexo. Que 420 s bastem sob carga é [nao verificado].

- **Inventário:** 81 casos de origem, 81 controles instrumentados, 101 mutantes ordinários e 26 auto-provas do executor, totalizando 289 execuções previstas. As auto-provas incluem 19 chamadas `_auto`, uma chamada direta sob c18 e seis `_c18_aceita`. `bin/tests/test_b3_solta_sozinho.sh:1331-1339,1616-1626,1894-2123,2131-2285`.
- **CLI:** aproximadamente sete chamadas por cópia, segundo o comentário do cache de compilação. A contagem varia com o caso e a antecipação de seu retorno. O controle de `c_achado_solta` faz oito, `c_so_o_opus_final_solta` faz 18, `c_arvore_inteira` faz 26, e `c_inc_le_so_o_novo` usa três processos espiões sem CLI. A contagem executada em produção é [nao verificado]. `bin/tests/test_b3_solta_sozinho.sh:104-138,141-151,285-295,326-346,1570-1585,1722-1732`.
- **Custo:** montagem de árvores Git e transcritos, cópia de binário, processos Python novos, shims e coleta/comparação de rastros. Já há esqueleto Git reutilizado e cache de compilação por caminho e conteúdo. Otimizar novamente a compilação exige considerar esse cache existente. A participação real de cada componente no tempo é [nao verificado]. `bin/tests/test_b3_solta_sozinho.sh:55-95,115-132,1722-1772,1782-1894`.

**Alternativa estrutural.** Dois ou três trabalhadores com raízes temporárias independentes, agrupando origem, controle e mutantes do mesmo caso. Os rastros de controle precisam preceder os mutantes correspondentes, inclusive as auto-provas. O pai deve conferir inventário, recibos, saída dos trabalhadores e limpeza de descendentes. Um simples `&` sobre os laços existentes concorreria por `_tmp/arvore`, `portas.log`, `preparo.falhou` e shims. `bin/tests/test_b3_solta_sozinho.sh:29-35,63-67,846-908,1843-1894,2124-2285`.

Os modelos existentes ajudam a estruturar essa alternativa. `test_codex_n_vagas.sh` usa seis lotes para 57 casos e 88 mutantes. O censo usa quatro lotes para oito origens, oito controles e 168 mutantes. Ambos exigem recibos e inventário completo antes de o pai dar verde. `bin/tests/test_codex_n_vagas.sh:108-112,1263-1276,1415-1447`; `bin/tests/test_censo_antes_da_vaga.sh:28-34,136-165,206-219`.

**Forno.** O censo conserva processos distintos por chamada, cacheia código compilado e separa falha do executor de resposta do CLI. Transplantá-lo para B3 exige preservar PATH específico de cada chamada, as intercalações, os contratos das portas, `sys.monitoring`, `atexit`, `END`, pontos de exceção e publicações `#W`. O forno atual transmite somente duas variáveis de ambiente específicas além de argumentos, cwd e descritores. Um transplante direto invalidaria parte dessas provas. `bin/tests/test_censo_antes_da_vaga.sh:220-236,445-544`; `bin/tests/test_b3_solta_sozinho.sh:846-908,1632-1694,1708-1772,1782-1838`.

O lote aumenta a concorrência por CPU e memória enquanto outras obras executam, podendo agravar a disputa da VM. O teto nominal maior preserva a concorrência atual, porém demora mais para identificar um selo realmente travado. Ganhos de tempo e impacto efetivo da carga são [nao verificado].

## 18/12 17:01 · sessao d18812b4f513 · - · - · origem=Ronald (tmux)

- **Teto vigente:** 300 s por selo, 420 s somente para o censo. O corte de 13/12 proíbe amostrar, pular casos/mutantes, elevar outros tetos ou alterar outro aspecto do executor. `app/docs/BACKLOG.md:1527`. A exceção temporária do TETO-HOST expirou em 15/12. `app/docs/CORTES.md:691`.
- **Carga:** FOCO-PRODUTO-V2 determina uma bateria de host por vez na VM, medidas de selos lentos sem outra bateria e uso da pista disponível. O prazo da moratória pertence a outro item. A COMBOIO-POUSA-JA reordena a fila e PAR-ENCERRA fecha a PAR, preservando o limite de concorrência. `app/docs/PROMPTS.md:3870`, `app/docs/BACKLOG.md:3326-3328`, `app/docs/CORTES.md:701-702`. A regra continuava aplicada em 18/12. `app/docs/RELATO.md:9745`.
- **Ordem vigente:** CURAS-PELO-OPUS autoriza imediatamente B3 e CENSO-300 pelo Opus, ambos antes da n9. A n9 destrava a ESMERIL fatia 1, seguida da PETREA e das demais fatias da ESMERIL. Proíbe explicitamente aumentar teto, dispensar selo ou enfraquecer asserções. `app/docs/PROMPTS.md:3983`, `app/docs/BACKLOG.md:2965-2966`.
- **Conflito real:** B3 e CENSO-300 tocam `test_b3_solta_sozinho.sh`, em regiões 1698 e 431, respectivamente. O CENSO também toca o disjuntor, compartilhado com a PETREA. A ESMERIL depende dos selos verdes. `app/docs/RELATO.md:9703`, `app/docs/RELATO.md:9706`, `app/docs/RELATO.md:9779`, `app/docs/RELATO.md:24`. A relação completa de arquivos das candidatas externas à cópia permanece [nao verificado].
- **Autoria:** executor comum e teste dele pertencem ao Codex pelo rito geral. As duas curas nominadas pertencem ao Opus pelo corte atual. Após o pouso do wrapper, Codex assume a petrea entregue, com mão única, inteira, Opus final e APROVA-DIFF. `CLAUDE.md:279-305`, `app/docs/PROMPTS.md:3983`, `bin/codex_pergunta.sh:293-302`.
- **Pergunta de lei:** zero para uma cura interna que preserve provas e teto. Elevar o teto ou dispensar selo exige novo corte, em conflito com a autorização atual. `app/docs/PROMPTS.md:3983`, `CLAUDE.md:189-203`.

## 18/12 17:00 · sessao 7fb268be68e9 · - · - · origem=Ronald (tmux)

RESUMO: achado 1 | proximo: baratear o selo na candidata e preservar o executor | onde: bin/volta_intermediaria.sh:15-18

- **Volta intermediária:** executor da raiz, selos da candidata. O teto comprovado devolve 71 e interrompe imediatamente a bateria, antes das labels Django. `bin/suite_impacto_host.sh:18-60,432-439`, `bin/suite_impacto.py:289-312`, `bin/suite.sh:256-277`.
- **Inteira:** pre-opus e pouso só iniciam Django após bateria verde. O corte produz `VOLTA_INFRA`, rc 71, quando Ruff está verde. O vermelho real rc 1 tem precedência. `bin/volta_intermediaria.sh:73-103`.
- **Pre-push:** selos próprios de push, sem bateria completa. O arsenal Django pode aproveitar carimbo da régua. `bin/pre-push.sh:14-38,65-74,159-200`.
- **Régua:** bateria serial própria, chamada direta de cada selo, sem teto do executor de impacto. Qualquer falha aborta rc 1 antes da suite e do novo carimbo. `bin/regua.sh:138-145,196-206`.
- **Deploy:** portões próprios, incluindo selo de reciclagem antes da migração e depois do reload. A dependência do teto de impacto ocorre pelo rito anterior ao pouso. `bin/deploy.sh:284-296,404`, `CLAUDE.md:172`, `.claude/skills/raias-e-pouso/SKILL.md:18-19,62-65`.

Mudar o teto na candidata apresenta problema de partida, pois a volta chama o executor da raiz. Ocorrência anterior documentada em `app/docs/RELATO.md:2694-2695`. Alterar o teto B3 também exige atualizar a expectativa literal de `bin/tests/test_suite_impacto.py:957-973`. A otimização interna do selo candidato evita esta dependência.

O dado fornecido evidencia carga alta e cortes. O benefício de paralelizar unidades sob essa carga permanece [nao verificado]. Aumentar o teto prolonga também a espera por travamentos. A bateria serial para no primeiro erro, enquanto os selos com lotes documentam e tratam a necessidade de recolher descendentes do processo interrompido. `bin/suite_impacto_host.sh:46-60`, `bin/tests/test_codex_n_vagas.sh:30-31`, `bin/tests/test_censo_antes_da_vaga.sh:35-36`.

O topo de `app/docs/RELATO.md:12` dispõe que as curas B3 e CENSO-300 devem ser construídas pelo opus já e pousar antes da n9, resolvendo a circularidade anteriormente registrada em `app/docs/RELATO.md:24-26`.

## 18/12 16:58 · sessao b938bcd0e9eb · APP-MENSAGENS-MSG-0 · construtor · origem=Code

RESUMO: achado 3 | proximo: Code certificar REDs, suite e mutantes, depois opus | onde: app/ponto/services/justificativa.py:42

## 1. Cura construída

- App e web delegam a gravação para `enviar_justificativa_colaborador`. (`app/api/views.py:1941`, `app/ponto/views.py:1639`)
- O serviço adquire as travas na ordem comum, verifica o vínculo, seleciona a cobrança pelo `dia_do_fato`, relê a pendente sob trava e grava os campos autorizados. (`app/ponto/services/justificativa.py:66`, `:84`, `:128`, `:158`)
- O envelope `justificativa_colab` inclui o dia no lookup. A falha de apontamento provoca rollback integral. (`app/ponto/services/justificativa.py:108`, `:170`)
- O formulário oferece os dias das cobranças vivas, eliminando a opção duplicada quando existe entrada disponível. (`app/ponto/views.py:1585`, `:1610`)
- Os dois ícones Justificar levam a `ponto:abrir_justificativa`. (`app/templates/core/dashboard_colaborador.html:97`, `app/templates/core/dashboard_colaborador_v2.html:82`)

**LEI-AKITA:** origem em `ponto/services/justificativa.py:42`, testemunhas em `:16` e `:29`, padrão Single Writer Principle, zero juízes novos.

## 2. RED-CERTO

Os casos iniciais foram escritos antes da cura. A cobertura do formulário vazio e da opção duplicada foi complementada posteriormente. A execução da BASE com banco e a morte dos mutantes permanecem [nao verificado].

| Caso | RED esperado na BASE, por inspeção | Selo |
|---|---|---|
| R1 | Falha. O `save()` integral sobrescreve a decisão intercalada. A leitura também carece da trava na J. | `test_envio_justificativa_unico.py:278`, `:304` |
| R2 | Falha. O envelope de A absorve a tentativa de B, pois a data está somente nos defaults. | `test_envio_justificativa_unico.py:107` |
| R3 | Falha na complementação pela web, que recusa a ausência de cobrança. | `test_envio_justificativa_unico.py:117` |
| R4 | Falha. O app confirma o envio mesmo quando o apontamento falha. | `test_envio_justificativa_unico.py:128`, `:136` |
| R5 | Falha. A web exclui a cobrança única sem célula, embora seu dia seja identificável. | `test_envio_justificativa_unico.py:143` |
| R6 | Falha. A web recusa por dia ou grava sem chamado quando há entrada selecionada. | `test_envio_justificativa_unico.py:158`, `:168` |
| R7 | Falha na mensagem da web, que carece da guarda explícita do vínculo encerrado. | `test_envio_justificativa_unico.py:177` |
| R8 | Controle esperado verde na BASE. Preserva a recusa da ambiguidade. | `test_envio_justificativa_unico.py:185` | [nao verificado]
| R9 | Controle esperado verde na BASE. Preserva o dia inicial do noturno. | `test_envio_justificativa_unico.py:196` | [nao verificado]
| R10 | Falha. A cobrança antiga sem pendente leva à abertura genérica de chamado. | `test_envio_justificativa_unico.py:210`, `:219` |
| R11 | Falha. Ambos os destinos antigos são `chamados:abrir`. | `test_envio_justificativa_unico.py:236` |
| R12 | Falha. As duas views contêm escritores diretos. | `test_envio_justificativa_unico.py:246` |
| R13 | Controles existentes das guardas de entrada, saída e origem. | `test_justificativa_entrada_c13.py:223`, `test_justificativa_celula_c14.py:72`, `test_justificativa_sem_pk_c15.py:85` |

R1 utiliza outra conexão ao banco para gravar a rejeição entre as leituras. A prova da trava exige que `SELECT FOR UPDATE NOWAIT` da segunda conexão receba SQLSTATE `55P03` antes do `save`. (`app/ponto/tests/test_envio_justificativa_unico.py:266`, `:289`, `:310`)

## 3. Respostas alteradas

| Situação | Antes | Depois |
|---|---|---|
| Web sem cobrança | “Não há uma cobrança de turno com célula vinculada para esse dia.” | Envelope do dia e aviso de envio bem-sucedido. |
| Web com entrada, sem cobrança | Sucesso com J sem chamado | Sucesso com envelope e dois ponteiros. |
| Falha no apontamento pelo app | HTTP 200, `status=ok` | HTTP 400, “Não foi possível vincular a cobrança a esta justificativa.” |
| Decisão intercalada | Possível confirmação indevida de envio | App HTTP 409 e web com aviso de erro, “Esta justificativa já foi decidida.” |
| Vínculo encerrado pela web | Comportamento dependente da presença de cobrança | “Não foi possível abrir o atendimento. O vínculo foi encerrado.” |
| Origem divergente pelo app ou pela web com entrada selecionada | Possível sucesso com ponteiros divergentes | “A justificativa pendente já pertence a outra cobrança.” App HTTP 400. |
| Recusa do nascimento do envelope pela web | Recusa anterior por ausência de cobrança ou envio sem chamado | “Não foi possível abrir o atendimento para esta justificativa.” |
| `IntegrityError` pelo app | Exceção sem tradução local | HTTP 400, “Não foi possível vincular a entrada à justificativa. Verifique as solicitações do turno.” |
| Web com duas cobranças, sendo uma sem célula | Possível seleção da cobrança com célula | Recusa de ambiguidade com o texto existente. |
| Formulário sem dias | “Nenhum turno em aberto encontrado.” | “Nenhum turno em aberto ou dia com cobrança encontrado.” e link Abrir chamado. |

Fontes da BASE: `app/api/views.py:1944-1994`, `app/ponto/views.py:1657-1736`. Fontes da cura: `app/ponto/services/justificativa.py:67-177`, `app/api/views.py:1945`, `app/ponto/views.py:1643`, `app/templates/ponto/justificativa_form.html:17-21`.

O GET de quem possui cobrança viva e nenhuma pendente passa a renderizar o formulário, anteriormente redirecionado para `chamados:abrir`. (`app/ponto/views.py:1585-1588`)

**D10:** acrescentado ao formulário por dia o valor `esqueci`, já utilizado como padrão pela view. A seleção das autorizações especiais conserva as condições existentes para exigir saída. (`app/templates/ponto/justificativa_form.html:44-54`, `:89-92`, `app/ponto/views.py:1622`)

## 4. Consultas adicionais

Contagem estrutural por leitura do código, com totais efetivos em banco [nao verificado].

| Caminho | Acréscimo estrutural |
|---|---|
| Envio pelo app | Dois SELECTs de trava, para disputas e chamados vivos. |
| Envio pela web | Os mesmos dois SELECTs e a releitura do cadastro sob a trava. |
| Resposta a J pendente | Um SELECT FOR UPDATE adicional. |
| Apontamento recusado | Uma releitura do ponteiro antes de decidir o rollback. |
| Envelope pelo app | O filtro de data entra no SELECT existente. |
| Envelope pela web | Passa pelo gate existente. Na recuperação, consulta do envelope e trava reentrante do colaborador. No nascimento, também busca agrupamento, célula e `get_or_create`. |
| GET com cobrança viva | Uma consulta das cobranças, dispensando o `exists()` de pendente. |
| GET sem cobrança viva | Uma consulta adicional das cobranças. |

Referências: `app/chamados/models.py:3299-3335`, `:1005-1070`, `:1325-1343`, `app/chamados/services/trava_do_colaborador.py:115-140`, `app/ponto/services/justificativa.py:23`, `:66`, `:128`, `:172`, `app/ponto/views.py:1585-1588`.

Os degraus adicionais de `dia_do_fato`, os signals e o custo integral do nascimento dependem dos dados encontrados. (`app/chamados/juizes.py:90-174`, `app/ponto/signals.py:197-205`)

## 5. Selos AST ajustados

- C10 passa a executar o serviço extraído ao verificar a entrada vinculada. (`app/ponto/tests/test_dia_batida_leitores_c10.py:317`)
- C13 fornece os dublês do gate de nascimento e executa o escritor real extraído por AST. (`app/ponto/tests/test_justificativa_entrada_c13.py:67`, `:142`)
- C14 reescreve o antigo `test_RED_celula_ligada_aceita_dia_sem_pk_e_recusa_chave_crua_ou_pk_forjada`. O dia sem cobrança passa a receber seu envelope, preservando a cobrança do dia soberano da célula. (`app/ponto/tests/test_justificativa_celula_c14.py:45`)
- O teste do app extrai `enviar_justificativa_colaborador` e verifica a seleção pelo juiz existente. (`app/api/tests/test_espelho_app_aberto_publicado_sem_banco.py:141`)

**Verificação realizada:** 28 testes AST/sem banco passaram nos quatro módulos citados. A análise sintática dos oito arquivos Python entregues também passou. [nao verificado]

Certificação da BASE, do banco, dos mutantes e da suite Django: [nao verificado]. [nao verificado]

## 6. Mutantes solicitados

Patches independentes, com três linhas de contexto e caminhos relativos à raiz da cópia. Aplicabilidade efetivamente testada e morte dos mutantes [nao verificado].

### m_save_integral

Retira a releitura travada e restaura a gravação integral. Espera-se RED em R1. (`app/ponto/tests/test_envio_justificativa_unico.py:278`, `:304`)

```diff
--- a/app/ponto/services/justificativa.py
+++ b/app/ponto/services/justificativa.py
@@ -125,12 +125,6 @@
                 colaborador=colaborador, data_turno=data_turno, status='pendente',
             ).order_by('id').first()
             if j is not None:
-                j = Justificativa.objects.select_for_update().filter(
-                    pk=j.pk, colaborador=colaborador, data_turno=data_turno, status='pendente',
-                ).first()
-                if j is None:
-                    transaction.set_rollback(True)
-                    return None, 'decidida', 'Esta justificativa já foi decidida.'
                 if j.chamado_origem_id not in (None, chamado_turno.pk):
                     transaction.set_rollback(True)
                     return None, 'origem_divergente', 'A justificativa pendente já pertence a outra cobrança.'
@@ -155,7 +149,7 @@
                 if j.chamado_origem_id is None:
                     j.chamado_origem = chamado_turno
                     campos.append('chamado_origem')
-                j.save(update_fields=campos)
+                j.save()
             else:
                 j = Justificativa.objects.create(
                     colaborador=colaborador,
```

### m_envelope_sem_dia

Retira a identidade do dia no lookup. Espera-se RED em R2. (`app/ponto/tests/test_envio_justificativa_unico.py:107`)

```diff
--- a/app/ponto/services/justificativa.py
+++ b/app/ponto/services/justificativa.py
@@ -105,7 +105,6 @@
                     categoria='justificativa',
                     modulo_origem='justificativa_colab',
                     status_local__in=VIVOS,
-                    contexto_json__data_turno=data_turno.isoformat(),
                     defaults={
                         'assunto': f'Justificativa — {colaborador.nome}',
                         'titulo': f'Justificativa — {colaborador.nome}',
```

### m_apontamento_calado

Ignora a recusa da porta de apontamento. Espera-se RED em R4. (`app/ponto/tests/test_envio_justificativa_unico.py:128`, `:136`)

```diff
--- a/app/ponto/services/justificativa.py
+++ b/app/ponto/services/justificativa.py
@@ -168,11 +168,7 @@
                     chamado_origem=chamado_turno,
                 )
             if chamado_turno.justificativa_relacionada_id != j.pk:
-                if not _vinc.apontar_justificativa(chamado_turno, j):
-                    chamado_turno.refresh_from_db(fields=['justificativa_relacionada'])
-                    if chamado_turno.justificativa_relacionada_id != j.pk:
-                        transaction.set_rollback(True)
-                        return None, 'vinculo_incompleto', 'Não foi possível vincular a cobrança a esta justificativa.'
+                _vinc.apontar_justificativa(chamado_turno, j)
     except IntegrityError:
         return None, 'integridade', 'Não foi possível vincular a entrada à justificativa. Verifique as solicitações do turno.'
     return j, None, None
```

### m_web_sem_envelope

Restaura a recusa da web sem cobrança. Espera-se RED em R3, R6 e no C14 reescrito. (`app/ponto/tests/test_envio_justificativa_unico.py:117`, `:158`, `:168`, `app/ponto/tests/test_justificativa_celula_c14.py:45`)

```diff
--- a/app/ponto/services/justificativa.py
+++ b/app/ponto/services/justificativa.py
@@ -100,6 +100,8 @@
                 batida_entrada, = entradas
 
             if chamado_turno is None:
+                if porta == 'justificativa_web':
+                    return None, 'envelope_recusado', 'Não há uma cobrança de turno com célula vinculada para esse dia.'
                 chamado_turno, _ = ChamadoColaborador.abrir(
                     colaborador=colaborador,
                     categoria='justificativa',
```

### m_form_so_48h

Retira os dias das cobranças do percurso GET. Espera-se RED em R10. (`app/ponto/tests/test_envio_justificativa_unico.py:210`)

```diff
--- a/app/ponto/views.py
+++ b/app/ponto/views.py
@@ -1582,7 +1582,7 @@
         from .models import Justificativa as _J_pu
         from ponto.services.justificativa import dias_de_cobranca_da_justificativa
 
-        dias_cobranca = dias_de_cobranca_da_justificativa(colaborador)
+        dias_cobranca = []
         if not dias_cobranca and not _J_pu.objects.filter(colaborador=colaborador, status='pendente').exists():
             return redirect('chamados:abrir')
         return _abrir_justificativa_fluxo(request, dias_cobranca=dias_cobranca)
@@ -1606,7 +1606,7 @@
             if turno.aberto and turno.entrada is not None and turno.entrada.timestamp >= limite
         ]
         if dias_cobranca is None:
-            dias_cobranca = dias_de_cobranca_da_justificativa(colaborador)
+            dias_cobranca = []
         dias_com_entrada = {dia for dia, _, _ in turnos_abertos}
         return render(request, 'ponto/justificativa_form.html', {
             'turnos_abertos': turnos_abertos,
```

### m_icone_antigo

Restaura o destino antigo em um dashboard. Espera-se RED em R11. (`app/ponto/tests/test_envio_justificativa_unico.py:236`)

```diff
--- a/app/templates/core/dashboard_colaborador.html
+++ b/app/templates/core/dashboard_colaborador.html
@@ -94,7 +94,7 @@
       {% endif %}
     </a>
 
-    <a href="{% url 'ponto:abrir_justificativa' %}"
+    <a href="{% url 'chamados:abrir' %}"
        style="display:flex;align-items:center;gap:10px;padding:7px 10px;border-radius:10px;background:#f8fbff;border:1px solid #dce8f5;text-decoration:none;margin-bottom:5px;">
       <div style="width:36px;height:36px;border-radius:10px;background:#faeeda;display:flex;align-items:center;justify-content:center;flex-shrink:0;">
         <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="#854F0B" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M14 2H6a2 2 0 00-2 2v16a2 2 0 002 2h12a2 2 0 002-2V8z"/><polyline points="14 2 14 8 20 8"/><line x1="9" y1="13" x2="15" y2="13"/></svg>
```

## 7. Mutantes complementares dos controles

### m_sem_celula — R5

Exclui cobranças sem célula do universo comum. (`app/ponto/tests/test_envio_justificativa_unico.py:143`)

```diff
--- a/app/ponto/services/justificativa.py
+++ b/app/ponto/services/justificativa.py
@@ -23,7 +23,8 @@
         colaborador=colaborador, modulo_origem__in=COBRANCAS_DO_TURNO, status_local__in=VIVOS,
     ).select_related('celula').order_by('pk')
     for chamado in chamados:
-        yield dia_do_fato(chamado), chamado
+        if chamado.celula_id:
+            yield dia_do_fato(chamado), chamado
 
 
 def cobranca_da_justificativa(colaborador, dia, *, entrada_selecionada=False):
```

### m_sem_recusa_desligado — R7

Retira a guarda inicial de desligamento. (`app/ponto/tests/test_envio_justificativa_unico.py:177`)

```diff
--- a/app/ponto/services/justificativa.py
+++ b/app/ponto/services/justificativa.py
@@ -64,8 +64,6 @@
     try:
         with transaction.atomic(), leitura_de_donos_do_ato(), contexto_cartorio:
             PerguntaDisputa.trava_na_ordem(colaborador.pk, abertas_do_colaborador=True)
-            if recusa_nascimento(colaborador.pk, porta, 'justificativa_colab'):
-                return None, 'vinculo_encerrado', MENSAGEM_VINCULO_ENCERRADO
 
             batida_entrada = None
             if entrada_pk is not None:
```

### m_aceita_ambiguidade — R8

Retira a recusa da multiplicidade. (`app/ponto/tests/test_envio_justificativa_unico.py:185`)

```diff
--- a/app/ponto/services/justificativa.py
+++ b/app/ponto/services/justificativa.py
@@ -30,8 +30,6 @@
     """Encontra a cobrança viva pelo dia do fato e aponta eventual ambiguidade."""
     cobrancas = (chamado for dia_cobranca, chamado in _cobrancas_com_dia(colaborador) if dia_cobranca == dia)
     chamado = next(cobrancas, None)
-    if not entrada_selecionada and chamado is not None and next(cobrancas, None) is not None:
-        return None, 'Há mais de uma cobrança para esse dia.'
     return chamado, None
 
 
```

### m_dia_da_saida — R9

Troca o dia canônico pelo dia civil da saída informada. (`app/ponto/tests/test_envio_justificativa_unico.py:196`)

```diff
--- a/app/ponto/services/justificativa.py
+++ b/app/ponto/services/justificativa.py
@@ -79,6 +79,8 @@
                     return None, 'entrada_invalida', 'A entrada selecionada não pertence a um turno aberto disponível. Escolha novamente.'
                 turno = abertos[entrada_pk]
                 data_turno, batida_entrada = turno.data_turno, turno.entrada
+                if saida_informada is not None:
+                    data_turno = saida_informada.date()
 
             chamado_turno, erro_cobranca = cobranca_da_justificativa(
                 colaborador, data_turno, entrada_selecionada=entrada_pk is not None,
```

### m_dia_duplicado — R10

Reintroduz a opção por dia quando a entrada já está disponível. (`app/ponto/tests/test_envio_justificativa_unico.py:219`)

```diff
--- a/app/ponto/views.py
+++ b/app/ponto/views.py
@@ -1610,7 +1610,7 @@
         dias_com_entrada = {dia for dia, _, _ in turnos_abertos}
         return render(request, 'ponto/justificativa_form.html', {
             'turnos_abertos': turnos_abertos,
-            'dias_cobranca': [dia for dia in dias_cobranca if dia not in dias_com_entrada],
+            'dias_cobranca': dias_cobranca,
             'titulo_pagina': 'Justificar Ausência',
         })
 
```

### m_escritor_na_view — R12

Reintroduz um `save()` direto na view da API. (`app/ponto/tests/test_envio_justificativa_unico.py:246`)

```diff
--- a/app/api/views.py
+++ b/app/api/views.py
@@ -1944,6 +1944,7 @@
         if erro:
             status = 409 if codigo in ('vinculo_encerrado', 'envelope_recusado', 'decidida') else 400
             return Response({'erro': erro}, status=status)
+        j.save()
         return Response({'status': 'ok', 'id': j.pk})
 
     # A janela móvel lê os mesmos espelhos mensais dos cards diários.
```

## 8. Pendência de certificação

Construção entregue na cópia, nos arquivos autorizados. Confirmação independente do hash da BASE, execução dos REDs com banco e resultado dos mutantes [nao verificado].

Registro de desvio da leitura enxuta: as janelas iniciais de `test_justificativa_sem_pk_c15.py:1-140` e `test_justificativa_entrada_c13.py:1-155` excederam a meta aproximada de 120 linhas.

A certificação permanece com Code e opus verificador.

## 18/12 16:47 · sessao 0af04f9fd5d9 · APP-MENSAGENS-MSG-0 · leitura · origem=Code

RESUMO: bloqueia 1 | proximo: decidir o vinculo da justificativa pendente quando sua origem perde no C8 | onde: app/ponto/views.py:1690-1692

**A lei existente já determina qual cobrança do dia deve sobreviver, inclusive quando os módulos são diferentes.** A lacuna está no destino da justificativa previamente vinculada à cobrança que perderia essa eleição. (`app/docs/CORTES.md:517`, `app/chamados/tests/test_fechar3_retorno_do_gate.py:85-130`, `app/ponto/views.py:1690-1692`)

## 1. Emissores e coexistência

### Medida fornecida

| Classe | Colab-dias |
|---|---:|
| Pares examinados | 431 |
| Ambíguos | 126 |
| Um `batida_ausente` e um `turno_aberto` | 126 |
| Ambos na mesma célula | 126 |
| Dia identificado somente por degrau fraco | 0 |

Fonte integral da tabela: `x_2_medida.txt:3-6`.

A sonda identificou 65 colaboradores atingidos. A identidade dos marcos efetivamente cobrados, a ordem de nascimento dos chamados e os vínculos das justificativas nesses pares são [nao verificado].

### Quem emite

| Módulo | Emissor | Fato cobrado |
|---|---|---|
| `batida_ausente` | `detectar_ausencias` e cartório, pela porta do detector. | Entrada ausente ou marcos faltantes do dia, incluindo saída e intervalo. (`app/ponto/management/commands/detectar_ausencias.py:315-347,428-478,681-725`, `app/ponto/services/cartorio.py:2122-2156`) |
| `turno_aberto` | `processar_alertas_turno`, no marco crítico `pos_20`. | Turno materializado com entrada registrada que permanece sem fechamento. Grava `data_turno` e `entrada_timestamp`. (`app/ponto/management/commands/processar_alertas_turno.py:76-145,304-354`) |

O catálogo distingue as premissas `falta_descoberta` e `turno_aberto`. Elas podem cobrar concretamente a mesma saída faltante. (`app/chamados/catalogo/premissa.py:44-59`, `app/ponto/management/commands/detectar_ausencias.py:681-725`)

### Como os dois ficam vivos

1. O cartório emite `batida_ausente` diante de marco faltante, na ausência de chamado vivo que cubra o dia. (`app/ponto/services/cartorio.py:2150-2168`)
2. Posteriormente, o alertador encontra um turno aberto no marco crítico e procura chamado do seu próprio módulo e dia. (`app/ponto/management/commands/processar_alertas_turno.py:304-354`)
3. A deduplicação de nascimento consulta a chave fornecida pelo emissor, incluindo o módulo. A porta admite o nascimento de `turno_aberto` mesmo existindo `batida_ausente` vivo, desde que as demais guardas permitam. (`app/chamados/models.py:998-1070`)
4. A célula é localizada pelo colaborador e dia do fato. Ambos podem receber a mesma célula. (`app/chamados/models.py:1325-1341`)

Há ainda um detalhe decisivo para MSG-0. O alertador recupera ou cria a justificativa por colaborador e dia, mas somente quando a cria aponta os dois sentidos do vínculo. Uma justificativa preexistente pode permanecer ligada exclusivamente à primeira cobrança. (`app/ponto/management/commands/processar_alertas_turno.py:392-426`)

A sequência efetivamente ocorrida nos 126 pares [nao verificado].

## 2. O que decide a lei escrita

### A lei que responde à eleição da cobrança

**SELO-FECHAR3-QUEM-SOBREVIVE**, aval de 28/10:

> fica vivo o MAIS NOVO, porque o juiz ja responde isso -- chamados/juizes.py::cobranca_viva_do_dia (C8) diz que a cobranca viva do dia e a mais nova

> os outros fecham como dedup com trilha

(`app/docs/CORTES.md:517`)

O alcance dessa lei atravessa os módulos:

- C8 aceita uma coleção de módulos e escolhe pela ordem `-criado_em, -pk`, considerando o dia forte. (`app/chamados/juizes.py:2505-2521`)
- O gate de fechamento consulta C8 com `CALADOS_POR_ISENCAO`, que contém `batida_ausente` e `turno_aberto`. (`app/chamados/models.py:810-863`, `app/chamados/catalogo/modulos.py:235-241`)
- O selo abre exatamente esses dois módulos nas duas ordens de nascimento e exige que sobreviva o mais novo. Também exige trilha de deduplicação e testa o desempate por PK. (`app/chamados/tests/test_fechar3_retorno_do_gate.py:85-139`)

**Portanto, a lei de sobrevivência alcança o par encontrado pela sonda.** A diferença de módulo não impede a deduplicação da cobrança do dia. (`app/docs/CORTES.md:517`, `app/chamados/tests/test_fechar3_retorno_do_gate.py:85-130`)

### Demais candidatas

| Lei ou corte | Texto relevante | Responde ao destino da justificativa? |
|---|---|---|
| REABRIR-PREMISSA-DO-MARCO | “a cobranca e uma por dia e renasce pelo marco novo”. (`app/docs/BACKLOG.md:1887`) | **Parcialmente.** Confirma a unidade da cobrança, no contexto de reabertura. |
| FECHAR-PERGUNTA-A-PREMISSA | “Fechar e reabrir com juizes diferentes = vai-e-volta por construcao”. (`app/docs/BACKLOG.md:1896`) | **Parcialmente.** Determina a autoridade do fechamento. |
| JUSTIFICATIVA-ENCERRA-ORIGEM | “a aprovacao e o FATO que encerra o chamado de origem, pela porta do chamado (premissa regularizada)”. (`app/docs/BACKLOG.md:1232`) | **Sim, para a aprovação.** A origem já deve estar determinada. |
| AGRUPADO-EM / FIO-LE-O-JUIZ-OS-19 | “agrupamento nao e dono”. (`app/docs/CORTES.md:502`) | **Não.** Agrupamento sob pai vivo possui finalidade própria. (`app/chamados/models.py:904-924`) |
| L-020 e L-085 | “CELULA SOBERANA”; “A JORNADA PERTENCE AO DIA DE INICIO”. (`app/docs/LEIS.md:71,119`) | **Não.** Determinam a célula e a data. |
| L-129 | “dia em que o colab deve resposta a uma pergunta e do colab, mesmo que o admin ja possa validar”. (`app/docs/LEIS.md:151`) | **Não.** Determina o dono da tarefa do dia. |
| L-002, L-007 e L-099 | “TESTEMUNHA LE, NAO RECALCULA”; “UM ESCRITOR POR ESTADO”; “coerente, deterministico e idempotente”. (`app/docs/LEIS.md:60,65,124`) | **Não.** Determinam propriedades da implementação. |
| JUSTIFICATIVA-COMPLETA-ATE-O-PREVISTO | “a justificativa aprovada paga o que FALTA para o trabalhado do dia chegar ao previsto”. (`app/docs/CORTES.md:591`) | **Não.** Determina o efeito financeiro. |
| Dossiê de portas | “uma porta por dono de regra”; “2x a mesma entrada = mesmo estado, 1 trilha, 0 duplicata”. (`app/docs/DOSSIES.md:42,49`) | **Não.** Determina organização e idempotência da escrita. |
| MSG-0 | “funcao unica grava justificativa + liga cobranca pelo dia_do_fato (envelope justificativa_colab sem cobranca)”. (`app/docs/BACKLOG.md:2693`) | **Parcialmente.** Especifica o vínculo pelo dia e a ausência de cobrança. |

A conduta escrita exige procurar a lei existente antes de solicitar novo corte. Neste caso, C8 responde à eleição da cobrança do dia. A transferência de vínculo de uma justificativa pendente cuja origem perde essa eleição permanece sem cláusula localizada. (`CLAUDE.md:19-21`, `app/docs/LEIS.md:140`, `app/ponto/views.py:1690-1692`)

Importa distinguir a unidade da cobrança da identidade do fato. O próprio juiz de irmãos do turno afirma que “dois turnos do mesmo dia sao dois fatos”, utilizando a entrada como identidade. (`app/chamados/juizes.py:2530-2544`)

## 3. Destino atual da segunda cobrança

Considere J vinculada à primeira cobrança e a segunda sem vínculo com J.

| Ato | Consequência para a segunda cobrança |
|---|---|
| Aprovação avulsa | Tenta encerrar explicitamente a origem e trata chamado de bloqueio de entrada. A segunda cobrança do turno depende dos demais caminhos de reconciliação. (`app/ponto/services/justificativa.py:232-245`) |
| Aprovação em lote | Encerra explicitamente a origem. A segunda depende do rejulgamento e das próprias premissas. (`app/ponto/views.py:1870-1915`) |
| Rejeição avulsa | Grava a rejeição e abre chamado de comunicação da decisão. A origem continua viva conforme o teste de caracterização. (`app/ponto/services/justificativa.py:327-360,451-484`, `app/ponto/tests/test_justificativa_encerra_origem.py:131-139`) |
| Rejeição em lote | Grava a rejeição e agenda notificações. Sem ordem direta de fechamento da segunda cobrança. (`app/ponto/views.py:1953-1994`) |
| Materialização | Percorre uma cascata que inclui ambos os módulos, condicionada ao filtro de data e às guardas de retenção. (`app/ponto/services/justificativa.py:71-83,576-592`, `app/chamados/reconciliador.py:536-551`) |

O `post_save` da justificativa também provoca rejulgamento da célula. Esse caminho pode alcançar o fechamento das duas cobranças conforme os marcos e guardas existentes. (`app/ponto/signals.py:197-205`, `app/ponto/services/cartorio.py:848-881,1792-1866`)

### Há caminho que deixa a segunda viva após resolver o fato?

**Sim. Há três situações distintas.**

- **Aprovação sem materializar saída.** O dia pode receber dispensa pela justificativa enquanto o turno permanece fisicamente aberto. A segunda cobrança conserva uma premissa física pendente. (`app/ponto/services/efeito_ausencia.py:43-49`, `app/ponto/services/cartorio.py:848-881`, `app/chamados/reconciliador.py:246-301`)
- **Saída materializada com retenção de atendimento.** Uma pergunta irmã respondida e ainda não consumida, ou outra justificativa pendente, pode segurar o chamado vivo mesmo depois da saída registrada. Existem testes que caracterizam essas retenções. (`app/chamados/reconciliador.py:442-469,536-551`, `app/ponto/tests/test_justificativa_encerra_origem.py:419-453,533-564`)
- **Divergência de data da cascata.** O seletor reconhece o dia pela célula. A cascata da materialização consulta `contexto_json.data_turno` ou o dia de criação. Assim, um chamado elegível ao envio pode ficar fora da cascata, mesmo com a célula correta. (`app/chamados/juizes.py:90-104`, `app/ponto/services/justificativa.py:16-34,71-83`)

O último caso prova uma diferença de cobertura entre os dois leitores. A permanência definitiva do chamado depende ainda do cartório e do reconciliador. A incidência dessas situações nos 126 pares [nao verificado].

## 4. O que os dois testes pinam [nao verificado]

| Teste | Composição efetiva | [nao verificado]
|---|---|
| `test_justificativa_sem_pk_c15.py:80-95` | **Mesmo módulo.** O helper cria exclusivamente `batida_ausente`, inclusive quando a justificativa já possui origem na segunda cobrança. (`:35-42`) |
| `test_espelho_app_aberto_publicado_sem_banco.py:167-172` | **Módulos não especificados.** Os dois objetos simulados possuem PK, célula e contexto de data, mas nenhum `modulo_origem`. O mock entrega diretamente as candidatas. (`:120-123,158-161`) |

O contraste com o selo de fechamento é importante. Este testa expressamente `batida_ausente` contra `turno_aberto` nas duas ordens. (`app/chamados/tests/test_fechar3_retorno_do_gate.py:85-130`)

Assim, os testes de envio citados não demonstram uma decisão específica de lei para a recusa do par medido. (`app/ponto/tests/test_justificativa_sem_pk_c15.py:35-42,80-95`, `app/api/tests/test_espelho_app_aberto_publicado_sem_banco.py:120-123,158-172`)

## 5. Menor mudança e lacuna residual

### A parte respondida pela lei

Para a eleição da cobrança representativa do dia, o menor encaixe é consultar `cobranca_viva_do_dia()` diante do par intermodular com mesma célula e dia forte, usando o universo de `COBRANCAS_DO_TURNO`. A ordenação e o desempate já pertencem ao C8. (`app/ponto/services/justificativa.py:16-34`, `app/chamados/juizes.py:2505-2521`, `app/docs/CORTES.md:517`)

Os leitores de produção diretamente afetados seriam:

- **API:** passaria da recusa HTTP 400 para uma cobrança selecionada, chegando ao escritor da justificativa. (`app/api/views.py:1948-1994`)
- **Web sem entrada selecionada:** passaria da recusa por multiplicidade à conferência da origem e dos demais vínculos. (`app/ponto/views.py:1657-1692`)

A web com entrada selecionada atualmente desempata pelo menor PK. Alterar sua precedência também exige considerar a identidade da entrada escolhida. (`app/ponto/services/justificativa.py:25-34`, `app/ponto/views.py:1645-1659`)

### O que impede considerar essa mudança suficiente

A medida inteira parte de justificativas pendentes. (`x_3_sonda.txt:11-19`)

Se J já pertence à cobrança mais antiga:

- A web recusa por conflito de origem. (`app/ponto/views.py:1690-1692`)
- A API preserva a origem anterior e tenta apontar a cobrança recém-selecionada, ignorando o retorno do apontamento. (`app/api/views.py:1973-1994`)
- A porta de vínculo estabelece que o primeiro ponteiro vale. (`app/chamados/services/vinculos.py:81-90`)

Logo, trocar somente a recusa por uma chamada ao C8 não prova a cura dos 126 casos. Quantos possuem origem diferente do sobrevivente ou ponteiro ocupado [nao verificado].

### Pergunta de lei residual

**Quando J pendente já pertence à cobrança que perderia no C8, qual vínculo deve prevalecer no envio de complemento?** (`app/docs/CORTES.md:517`, `app/docs/BACKLOG.md:1232`, `app/ponto/views.py:1690-1692`)

| Opção | Custo |
|---|---|
| **A. Transferir J para a cobrança sobrevivente do C8.** | Exige autorizar a transferência da origem e dos apontamentos pela porta, atomicamente e com trilha. A guarda de fechamento e as auto-rejeições dependem desses vínculos. (`app/chamados/services/vinculos.py:81-90`, `app/ponto/services/justificativa.py:289-319`, `app/chamados/models.py:1367-1373`) |
| **B. Preservar a origem válida da J pendente até sua decisão e utilizar C8 quando ainda não existe vínculo.** | Reaproveita a identidade existente. Exige definir como a deduplicação tratará a cobrança antiga durante a pendência e após a decisão. (`app/ponto/views.py:1690-1729`, `app/ponto/services/justificativa.py:37-69`, `app/chamados/models.py:810-863`) |

O alcance dessa lacuna dentro dos 126 colab-dias [nao verificado].

## Registro da leitura

Nenhum arquivo criado, editado ou apagado. Resultado entregue como conteúdo de `r.md`. Confirmação independente do hash Git, execução dos testes e consulta ao banco ou aos logs de produção [nao verificado]. [nao verificado]

Registro de desvios da dieta: foram lidas janelas de 131 e 142 linhas em `app/ponto/tests/test_justificativa_sem_pk_c15.py:1-131` e `app/chamados/models.py:1204-1345`, respectivamente, sem aviso prévio. Houve também releitura parcial de `app/ponto/tests/test_justificativa_encerra_origem.py:419-431`.

## 18/12 16:45 · sessao 833453690d3d · - · - · origem=Ronald (tmux)

- **Aprovação.** Fecha explicitamente a origem, sujeita às guardas de retratação, e tenta fechar o chamado de bloqueio de entrada mais recente. Aprovação em lote fecha explicitamente a origem. A segunda cobrança depende do rejulgamento disparado pelo signal e dos respectivos juízes. (`app/ponto/services/justificativa.py:37-109,232-245`, `app/ponto/views.py:1870-1915`, `app/ponto/signals.py:197-205`).
- **Rejeição.** Grava a justificativa como rejeitada. A avulsa abre chamado de rejeição, enquanto o lote agenda a notificação. O teste exige a permanência da origem em análise. A segunda cobrança também pode permanecer viva. (`app/ponto/services/justificativa.py:327-360,451-484`, `app/ponto/views.py:1953-1994`, `app/ponto/tests/test_justificativa_encerra_origem.py:131-139`).
- **Materialização.** A cascata abrange os dois módulos, selecionando pela data declarada ou, quando ausente, pela data de criação. A coincidência de célula não garante inclusão nesse filtro. O encerramento respeita a retenção de irmã respondida e de justificativa alheia pendente, além da guarda de pergunta viva. (`app/ponto/services/justificativa.py:71-83,540-592`, `app/chamados/reconciliador.py:442-469,536-550`, `app/chamados/models.py:462-492,1830-1843`).
- **Segunda cobrança viva após saída materializada.** É possível ter a saída registrada, justificativa aprovada e outro chamado de turno do dia ainda vivo em razão de resposta sem validação ou justificativa alheia pendente. Os testes caracterizam essas retenções. O mesmo efeito é dedutível para o par da sonda pela abrangência da cascata. Incidência nos 126 casos [nao verificado]. (`app/ponto/tests/test_justificativa_encerra_origem.py:419-453,533-564`).
- **Deduplicação entre módulos diferentes.** Está expressamente implementada e selada. O gate de fechamento usa C8 com `CALADOS_POR_ISENCAO`, incluindo os dois módulos. Enquanto o dia segue furado, o mais novo sobrevive e os demais podem fechar com trilha. Os testes invertem a ordem dos dois módulos para exigir exatamente esse resultado. Essa regra trata a sobrevivência durante o fechamento e ainda exige que o ato de fechamento aconteça. (`app/chamados/models.py:810-863`, `app/chamados/catalogo/modulos.py:235-241`, `app/chamados/juizes.py:2505-2521`, `app/chamados/tests/test_fechar3_retorno_do_gate.py:88-139`).
- **Lei escrita sobre aprovação.** “a aprovacao e o FATO que encerra o chamado de origem, pela porta do chamado (premissa regularizada), chamada DE DENTRO da porta de aprovacao, no mesmo atomic (nao no consumidor: laco).” Define o fechamento da origem depois da aprovação. (`app/docs/BACKLOG.md:1232`).

Nenhuma escrita. Houve releitura acidental de `app/ponto/tests/test_justificativa_encerra_origem.py:419-431`.

## 18/12 16:44 · sessao 6d77f9a9fec9 · - · - · origem=Ronald (tmux)

**FECHAR3 determina o sobrevivente do colab-dia**, inclusive entre `batida_ausente` e `turno_aberto`. Permanece uma lacuna sobre o vínculo de uma justificativa pendente cuja origem seja a cobrança que perderia a eleição. (`app/docs/CORTES.md:517`, `app/chamados/models.py:811-854`, `app/chamados/catalogo/modulos.py:235-241`)

| Lei candidata | Resposta |
|---|---|
| SELO-FECHAR3-QUEM-SOBREVIVE | **Sim, para o sobrevivente.** “fica vivo o MAIS NOVO [...] os outros fecham como dedup com trilha”. C8 aceita múltiplos módulos e o gate consulta ambos. (`app/docs/CORTES.md:517`, `app/chamados/juizes.py:2505-2521`) |
| REABRIR-PREMISSA-DO-MARCO | **Sim, para a unidade da cobrança.** “a cobranca e uma por dia e renasce pelo marco novo”. O contexto é reabertura. (`app/docs/BACKLOG.md:1887`) |
| AGRUPADO-EM | **Não.** Filho resolvido fica sob pai vivo de cadastro/adesão. “agrupamento nao e dono”. Existência desse vínculo na amostra [nao verificado]. (`app/chamados/models.py:904-924`, `app/docs/CORTES.md:502`) |
| JUSTIFICATIVA-ENCERRA-ORIGEM | **Sim, para a aprovação.** “a aprovacao e o FATO que encerra o chamado de origem”. A eleição da origem no envio continua sem cláusula. (`app/docs/BACKLOG.md:1232`) |
| FECHAR-PERGUNTA-A-PREMISSA | **Sim, para o fechamento.** Fecha e reabre pelo mesmo coletor. Admite dedup de cobrança viva do mesmo colab-dia. (`app/docs/BACKLOG.md:1896`, `app/chamados/models.py:811-854`) |
| JUSTIFICATIVA-COMPLETA-ATE-O-PREVISTO | **Não.** Unidade dia-colab para efeito financeiro da aprovação. (`app/docs/CORTES.md:591`) |
| MSG-0 | **Parcial.** “funcao unica grava justificativa + liga cobranca pelo dia_do_fato (envelope justificativa_colab sem cobranca)”. Especifica zero e uma cobrança. (`app/docs/BACKLOG.md:2693`) |
| L-020, L-085 | **Não.** Fixam a célula soberana e o dia da jornada. (`app/docs/LEIS.md:73,119`) |
| L-002, L-007, L-099 | **Não.** Exigem autoridade, escritor único, determinismo e idempotência. (`app/docs/LEIS.md:60,65,124`) |
| Dossiê CHAMADO-EM-RAIA | **Não.** “uma porta por dono de regra” e “2x a mesma entrada = mesmo estado, 1 trilha, 0 duplicata”. (`app/docs/DOSSIES.md:42,49`) |

A interpretação de C8 como destino de uma justificativa nova é compatível com a eleição já escrita. Os 126 pares possuem dia forte e mesma célula, portanto satisfazem esse aspecto do C8. A quantidade de justificativas já vinculadas à cobrança vencida ou com ponteiros ocupados permanece [nao verificado]. (`x_2_medida.txt:3-5`, `app/chamados/juizes.py:2505-2521`)

O próprio código distingue fatos de turno pela entrada, afirmando que “dois turnos do mesmo dia sao dois fatos”. Assim, a redundância para cobertura do dia não comprova identidade factual das entradas. (`app/chamados/juizes.py:2530-2544`)

Nenhuma escrita realizada.

## 18/12 16:44 · sessao 9e9cacad32cd · - · - · origem=Ronald (tmux)

- `batida_ausente` nasce no detector de ausências por entrada não registrada, e no cartório por marcos faltantes, incluindo intervalos e saída. O contexto registra a lista dos marcos efetivamente cobrados. (`app/ponto/management/commands/detectar_ausencias.py:315-347,428-478,681-725`, `app/ponto/services/cartorio.py:2122-2156`)
- `turno_aberto` nasce em `processar_alertas_turno`, quando o turno materializado tem entrada e permanece aberto no marco `pos_20`. Registra a data do turno e o instante da entrada. (`app/ponto/management/commands/processar_alertas_turno.py:76-145,304-354`)
- Os emissores deduplicam por colaborador, módulo e dia. A célula é localizada pelo colaborador e dia forte. Assim, a porta admite a coexistência dos módulos quando o primeiro permanece vivo e o segundo satisfaz suas guardas. (`app/chamados/models.py:998-1032,1051-1070,1325-1341`)
- O catálogo distingue `falta_descoberta` de `turno_aberto`. Os dois módulos podem, contudo, cobrar concretamente a mesma saída. A identidade dos marcos cobrados nos 126 pares da sonda é [nao verificado]. (`app/chamados/catalogo/premissa.py:44-59`, `app/ponto/management/commands/detectar_ausencias.py:681-723`)
- A justificativa automática do cron somente recebe o vínculo de origem e o apontamento reverso quando é criada. Uma justificativa preexistente é recuperada sem esses atos. (`app/ponto/management/commands/processar_alertas_turno.py:392-426`)
- A agenda documentada mantém `reconciliar_grade` em sombra, embora exista caminho manual de emissão com `--apply`. (`app/docs/CRONS.md:48`, `app/ponto/management/commands/reconciliar_grade.py:250-254,488-531`)

Nenhuma escrita realizada. A leitura de `app/chamados/models.py:1204-1345` ultrapassou o limite solicitado sem aviso prévio.

## 18/12 16:38 · sessao a4d00ff699e4 · APP-MENSAGENS-MSG-0 · leitura · origem=Code

RESUMO: achado 3 | proximo: consolidar o escritor de envio, corrigir o vínculo por dia e ligar os formulários à cobrança viva | onde: app/ponto/views.py:1686

## 1. O QUE RESTA

**APP-MENSAGENS-MSG-0 continua aberta.** O escopo registrado ainda possui três entregas incompletas. A classificação é mão única por tocar `ponto/`. (`app/docs/BACKLOG.md:2693`, `CLAUDE.md:159-164`)

| Parte do escopo | Estado atual | O que resta |
|---|---|---|
| Função única de gravação, compartilhada pelo app e pela web | **Pela metade.** A seleção da cobrança já é compartilhada, mas existem dois escritores. | Consolidar criação, resposta, vínculo, travas e recusas numa única porta. (`app/ponto/services/justificativa.py:16-34`, `app/api/views.py:1973-1994`, `app/ponto/views.py:1686-1730`) |
| Ligação pelo `dia_do_fato`, com envelope `justificativa_colab` na ausência de cobrança | **Pela metade.** Ambos consultam o juiz do dia, mas somente a API cria o envelope. | Unificar as condições de ligação e ausência de cobrança. Garantir identidade do envelope por dia e consistência dos dois ponteiros. (`app/api/views.py:1948-1971`, `app/ponto/views.py:1657-1666`) |
| Ícones Justificar dos dois dashboards levando ao formulário com dias de cobrança viva | **Falta.** Ambos levam à abertura genérica de chamado. O formulário de justificativa oferece entradas de turnos abertos nas últimas 48 horas. | Ligar os dois ícones ao formulário e abastecê-lo com os dias das cobranças vivas. (`app/templates/core/dashboard_colaborador.html:97-107`, `app/templates/core/dashboard_colaborador_v2.html:82-85`, `app/ponto/views.py:1585-1609`, `app/templates/ponto/justificativa_form.html:17-33`) |

### Achados dentro da entrega

**A. Gravação integral da justificativa.** O app e a web já travam o colaborador, mas leem a justificativa pendente sem trava própria e executam `save()` integral. Os escritores normais de decisão do DP seguem a trava comum. Existem escritores de regularização e rejeição automática que possuem caminhos de escrita diferentes. (`app/api/views.py:1944-1945,1973-1981`, `app/ponto/views.py:1636-1637,1686-1712`, `app/ponto/services/justificativa.py:167-173,348-360`, `app/ponto/services/regularizacao.py:89-104`, `app/ponto/services/entrada_sincronizada.py:42-47`)

**B. Envelope reutilizável entre dias diferentes.** A API fornece a data dentro dos `defaults` de `ChamadoColaborador.abrir()`. A busca por envelope existente considera colaborador, categoria, módulo e estado vivo. Assim, uma justificativa de outro dia pode receber o envelope anterior, cujo ponteiro já está ocupado. (`app/api/views.py:1954-1969`, `app/chamados/models.py:1005-1024`)

**C. Sucesso com vínculo incompleto.** A API ignora o retorno de `apontar_justificativa()`. A porta de vínculo preserva o primeiro ponteiro. A web já trata parte dessa colisão com recusa e rollback. (`app/api/views.py:1991-1994`, `app/chamados/services/vinculos.py:81-90`, `app/ponto/views.py:1690-1692,1724-1730`)

Ocorrência desses defeitos em produção e dinheiro afetado [nao verificado].

---

## 2. CENSO DE ESCRITORES

O modelo admite os estados `pendente`, `aprovada` e `rejeitada`. Há unicidade de pendente por colaborador/dia e unicidade por colaborador/dia/batida de entrada. (`app/ponto/models.py:135-139,192-198`)

A ordem global das travas de atendimento é Colaborador → Disputa → Chamado → Pergunta, por meio de `PerguntaDisputa.trava_na_ordem()`. (`app/chamados/models.py:3239-3259`)

### 2.1 Envio pelo colaborador

| Escritor | Campos e filtro | Trava, chamado e auditoria |
|---|---|---|
| API `api_justificativas` | Busca pendente por colaborador/dia. Atualiza `tipo`, `descricao` e origem vazia. Cria com esses campos, colaborador, dia e status pendente. `save()` integral na atualização. | Atomic → Colaborador. Recusa desligado e ambiguidade. Liga cobrança por `dia_do_fato` ou abre envelope. Apontamento reverso sem conferir retorno. Sem auditoria explícita da J. (`app/api/views.py:1914-1994`) |
| Web `_abrir_justificativa_fluxo` | Busca pendente por colaborador/dia. Atualiza `tipo`, `descricao`, saída informada, entrada e origem conforme disponibilidade. Cria pendente. `save()` integral. | Atomic → Colaborador. Dia pela entrada selecionada ou data informada. Sem entrada exige cobrança com célula. Com entrada pode gravar sem chamado. Trata falha de apontamento com rollback. Sem auditoria explícita da J. (`app/ponto/views.py:1617-1736`) |
| Regularização de retorno `regularizar_turno_orfao` | `get_or_create` por colaborador/entrada/dia, sem filtro de status. Cria `esqueci_saida`, saída, descrição e pendente. Existente sem saída pode voltar a pendente, inclusive após decisão. | Valida turno antes do atomic. Sem trava explícita de Colaborador ou J nessa porta. Analisa chamados vivos de vários módulos do colaborador sem restringir ao dia. Não atribui origem à J. Auditoria `regul_retorno`, com ID da J e quantidades de ausências e chamados. (`app/ponto/services/regularizacao.py:47-153`) |
| Triagem `ramo_regularizar_saida` | `update_or_create` por colaborador/dia da jornada/entrada, sem filtro de status. Grava `tipo='esqueci'`, saída, descrição e pendente. | Trava implícita do `update_or_create`, sem trava comum explícita nessa função. Escala chamados vivos de entrada bloqueada do colaborador, sem filtro de dia. Envia push ao DP. Sem auditoria explícita da J. (`app/ponto/services/triagem_batida.py:225-301`) |

A regularização de retorno possui três entradas, web, API e API core, todas desembocando no mesmo serviço. (`app/ponto/views.py:3478-3489`, `app/api/views.py:2878-2890`, `app/api/views_core.py:1164-1176`)

Quando nasce um envelope pela porta de chamados, há trilha `nascimento_chamado`, com estado anterior, estado posterior, módulo e via de nascimento. A recusa de vínculo encerrado registra `nascimento_desligado_recusado`. (`app/chamados/models.py:1070-1072,1310-1322`, `app/chamados/services/trilha_reabertura.py:18-26`)

### 2.2 Decisão, lote e materialização do DP

| Escritor | Campos e filtro | Trava, chamado e auditoria |
|---|---|---|
| Aprovação avulsa `aprovar_justificativa_dp` | Somente pendente sob trava. Grava status aprovada, autor, instante e, quando aplicável, batida gerada. | Atomic → Colaborador → Disputas/Chamados → J. Invalida competência pelo `data_turno`, tenta encerrar origem e trata chamado de bloqueio mais recente. Auditoria `aprovar`, com status e autor, além de followup. (`app/ponto/services/justificativa.py:117-284`) |
| Aprovação em lote `aprovar_lote_justificativas` | Verifica pendente inicialmente e relê pendente sob trava. Grava status, autor, instante e batida gerada. | Atomic por item, mesma ordem da aprovação avulsa. Invalida o dia e encerra origem. Log técnico de falhas, sem `LogAuditoria` explícito da aprovação da J nesse corpo. (`app/ponto/views.py:1841-1934`) |
| Rejeição `rejeitar_justificativa_pendente` | Relê pendente pelo PK e dono. Grava rejeitada, autor, instante, motivo e atualização com `update_fields`. | Atomic → Colaborador → Disputas/Chamados → J. Já decidida retorna sem gravar. (`app/ponto/services/justificativa.py:327-360`) |
| Rejeição avulsa `rejeitar_justificativa_dp` | Usa a porta anterior. | Abre chamado de rejeição, contexto com dia, tipo, motivo e autor, e notifica. Sem `LogAuditoria` explícito da J nessa função. (`app/ponto/services/justificativa.py:451-511`) |
| Rejeição em lote | Deduplica IDs e chama a porta de rejeição pendente. | Trava por item pela porta compartilhada. Notificações depois do commit. Sem nascimento de chamado ou auditoria explícita da J nesse corpo. (`app/ponto/views.py:1936-1994`) |
| Materialização retroativa `materializar_saida_dp` | Relê J pelo PK, sem filtro inicial de pendente. Valida saída e entrada. Grava batida gerada, saída, status aprovada, autor e instante. | Atomic → Colaborador → Disputas/Chamados → J. Encerra origem e cascata relativa ao dia. Auditoria `mat_saida_retro`, com batida e chamados fechados. (`app/ponto/services/justificativa.py:514-600`) |

O Resolver da célula despacha para os escritores existentes de aprovação ou materialização. Seleciona a J por PK, colaborador, dia e tipo, verificando seu estado e a saída informada. (`app/ponto/services/veredito_celula.py:250-267,316-345`)

### 2.3 Cron, rejeições automáticas e signals

| Escritor | Campos e filtro | Trava, chamado e auditoria |
|---|---|---|
| Cron `processar_alertas_turno`, marco crítico | `get_or_create` por colaborador/dia, sem filtro status. Cria entrada, tipo `esqueci_saida`, descrição automática, pendente e origem. | Abre chamado crítico do dia do turno antes de criar a J. A criação da J não possui atomic conjunto ou trava comum explícita. Aponta chamado somente quando criou J. Saída técnica no stdout. (`app/ponto/management/commands/processar_alertas_turno.py:304-349,392-424`) |
| Rejeição automática `rejeitar_justificativas_dos_chamados` | Seleciona pendentes pela origem ou ponteiro reverso, excluindo a J em aprovação. Grava rejeitada e descrição. | Colaborador/Chamados → J por PK. Usa retenção das justificativas alheias e perguntas irmãs. Não abre novo chamado. (`app/ponto/services/justificativa.py:289-321,327-340,363-425`) |
| Reconciliador | Usa o escritor anterior quando o chamado é retratado. | Deixa ocorrência no chamado. (`app/chamados/reconciliador.py:563-608,649-670`) |
| Cartório, dois caminhos de fecho | Usa o mesmo escritor de rejeição em lote. | Fecho, rejeição e ocorrência ficam no atomic. Ocorrência `justificativa_rejeitada_no_fecho` identifica as J rejeitadas. (`app/ponto/services/cartorio.py:44-59,1127-1138,1848-1859`) |
| Triagem `_autoresolve_f2_f4` | Pela J apontada pelo chamado, se pendente, grava rejeitada e acrescenta descrição de auto-rejeição. | Busca cobrança pelo dia canônico. A escrita da J ocorre após a transição do chamado, sem trava de J explícita. Ocorrência `batida_resolveu`, sem auditoria explícita da J. (`app/ponto/services/triagem_batida.py:526-559,610-626`) |
| Sincronização offline `resolver_cobranca_da_entrada` | Pela J apontada, se pendente, grava rejeitada e acrescenta descrição de batida real. | Busca `batida_ausente` pelo dia da jornada e verifica marco aceso. Escreve J após a transição, sem trava explícita de J. Ocorrência `entrada_sincronizada_resolveu`. (`app/ponto/services/entrada_sincronizada.py:19-47`) |

O signal `post_save` de `Justificativa` provoca o rejulgamento do seu dia. Ele pode alcançar o cartório e suas rejeições já censadas. (`app/ponto/signals.py:197-205`)

O alertador de SLA consulta pendentes e seus prazos. O Admin de justificativas já herda `SoLeitura`, que impede criar, editar e excluir. (`app/ponto/management/commands/alertar_justificativas_sla.py:19-35`, `app/ponto/admin.py:18-22`, `app/core/admin.py:59-67`)

### 2.4 Escritas laterais e ferramentas

- Exclusão de batida pode anular `batida_entrada` ou `batida_gerada`, exclusão de usuário pode anular `aprovada_por` e exclusão de chamado pode anular `chamado_origem`, pelas FKs `SET_NULL`. (`app/ponto/models.py:144-148,165-183`, `app/ponto/registro_batida.py:423-449`)
- `zerar_dados_operacionais` exclui todas as justificativas, sem seleção por estado, dentro da operação de limpeza destinada a banco de ensaio. (`app/ponto/management/commands/zerar_dados_operacionais.py:24-31,77-96`)
- A ferramenta de mascaramento da sombra altera descrição, motivo de rejeição e campos geográficos da cópia, com atomic e atualização em lote. (`bin/sombra_regras_pessoais.py:77,112`, `bin/sombra_mascara_pessoal.py:10-20,35-66`)

**Conclusão do censo:** a trava comum já protege o conflito app × decisões normais do DP. A regularização e as rejeições automáticas demonstram por que o escritor de envio ainda precisa preservar campos de decisão e conferir o estado no momento da escrita. (`app/api/views.py:1944-1981`, `app/ponto/services/justificativa.py:167-173,348-360`, `app/ponto/services/regularizacao.py:89-104`, `app/ponto/services/entrada_sincronizada.py:42-47`)

---

## 3. CENSO DE LEITORES

### Semântica dos cinco campos

| Campo | Significado utilizado |
|---|---|
| `data_turno` | Data da jornada com inconsistência. É um `DateField`. (`app/ponto/models.py:149`) |
| `status` | Estado da solicitação perante o DP. (`app/ponto/models.py:135-139,164`) |
| `chamado_origem` | Chamado que originou a justificativa. FK opcional. (`app/ponto/models.py:178-183`) |
| `tipo` | Classificação da solicitação, consumida inclusive pelo juiz do prazo. (`app/ponto/models.py:120-151`, `app/ponto/catalogo/justificativas.py:18-39`) |
| `descricao` | Texto da justificativa, também alterado por auto-rejeições. (`app/ponto/models.py:159`, `app/ponto/services/triagem_batida.py:618-626`) |

`saida_informada` é um instante, com suporte explícito à passagem da meia-noite. (`app/ponto/models.py:153-157`)

### Leitores por função

| Leitor | Campos e interpretação |
|---|---|
| Envio app/web | `status`, `data_turno`, origem. A pendência pertence ao dia da jornada. A API recebe data ISO, a web pode derivá-la da entrada selecionada. (`app/api/views.py:1927-1938,1973-1990`, `app/ponto/views.py:1638-1723`) |
| Histórico do app | Tipo, dia, status e descrição. Janela temporal pelo instante `criado_em`. (`app/api/views.py:2058-2073`) |
| Fila e painel DP | Status para segregação, tipo para SLA, dia para ausência correspondente, origem para acompanhamento. Prazo calculado em dias civis desde o nascimento. (`app/ponto/views.py:1746-1825`, `app/ponto/catalogo/justificativas.py:18-39`) |
| Meu Atendimento | Status pendente, tipo, dia e descrição das justificativas recentes, ordenadas pelo nascimento. (`app/chamados/views.py:630-635`, `app/templates/chamados/meu_atendimento.html:87-105`) |
| Dashboards e situacional | Contagem de status pendente, global ou do colaborador, sem exigir um dia específico. (`app/core/views.py:200,240-243,1159-1174`, `app/colaboradores/services/situacional.py:125-128,195`) |
| Drawer de batida | Lê estado da justificativa formal pela batida vinculada. (`app/core/views.py:940-953,1016`) |
| Admin | Exibe tipo, dia, estado e nascimento, com filtros por tipo e estado. (`app/ponto/admin.py:18-22`) |
| Fechamento mensal | Seleciona justificativas aprovadas pelos dias da competência, sem restringir tipo. (`app/ponto/services/fechamento.py:897-901`) |
| Efeito de ausência e grade | Toda J aprovada contribui para a cobertura do dia previsto da jornada. (`app/ponto/services/efeito_ausencia.py:32-45`, `app/escala/utils.py:1318-1324,1384-1390`) |
| Espelho e cartório | Consomem datas justificadas e a marca de dispensa do dia. (`app/ponto/services/espelho.py:1104,1170-1174`, `app/ponto/services/cartorio.py:848-881`) |
| Painel da competência | Mostra dia, tipo e status dentro da janela de competência. A existência de pendentes produz aviso na aprovação do fechamento. (`app/ponto/views.py:1016-1031,1359-1377`) |
| Cron SLA | Pendente por status, prazo pelo tipo e nascimento. Imprime dia da jornada e tempo em aberto. (`app/ponto/management/commands/alertar_justificativas_sla.py:18-41`) |
| Signal e impressão dos insumos do cartório | `data_turno` identifica a célula a rejulgar. Nascimento, atualização e aprovação funcionam como instantes de fato novo. (`app/ponto/signals.py:197-205`, `app/ponto/services/cartorio.py:385-415`) |
| Guarda de fechamento do chamado | A J apontada pendente segura o fechamento. Uma J apontada aprovada satisfaz a premissa regularizada, sem nova comparação de dia ou tipo. (`app/chamados/models.py:168-174,1367-1373`) |
| Retenção e auto-rejeição | Status pendente, FK de origem ou ponteiro do chamado. A identidade aqui é o vínculo. (`app/ponto/services/justificativa.py:294-319`, `app/chamados/reconciliador.py:450-468`) |
| Vigia de justificativa posterior ao fecho | Compara o instante `criado_em` com `resolvido_em`. (`app/ponto/services/justificativa.py:428-447`) |
| Aprovação e materialização | Dia para competência, origem para fechamento, estado para decisão, entrada e saída como instantes. (`app/ponto/services/justificativa.py:169-242,514-596`) |
| Resolver da célula | PK, colaborador, dia da jornada, tipo `esqueci_saida` e status. (`app/ponto/services/veredito_celula.py:318-345`) |
| Bloqueio por turno órfão | Status pendente e saída informada associados à entrada da jornada. (`app/ponto/services/triagem_batida.py:208-218`, `app/ponto/utils_turno_orfao.py:49-59`) |
| Regularização e cron crítico | Identificam justificativa pelo colaborador/dia/entrada ou colaborador/dia. Seus lookups atuais dispensam filtro de estado. (`app/ponto/services/regularizacao.py:89-104`, `app/ponto/management/commands/processar_alertas_turno.py:392-414`) |
| Auto-rejeições por batida real | Status pendente e descrição da J apontada pelo chamado. (`app/ponto/services/triagem_batida.py:618-626`, `app/ponto/services/entrada_sincronizada.py:42-47`) |
| Followup | Usa origem e representação do tipo, aprovação ou motivo da rejeição. (`app/chamados/utils.py:2-21`) |
| Diagnóstico de extrato | Dias das aprovadas inseridos no período examinado pelo motor. (`app/relatorios/management/commands/diff_extrato_parcial.py:43-62`) |

### O ponto que merece proteção especial

O juiz `dia_do_fato` prioriza a célula, a data declarada pelo catálogo e `data_turno`. Na ausência deles, consulta batida, disputa e carimbos de instante. O último degrau pode produzir uma data de ocorrência ou recepção histórica. (`app/chamados/juizes.py:90-174`)

A escolha de uma origem errada pode fazer uma justificativa aprovada satisfazer a guarda de fechamento de uma cobrança de outro dia. O efeito possível decorre diretamente do leitor do ponteiro. Sua incidência em produção [nao verificado]. (`app/chamados/models.py:1367-1373`)

---

## 4. LEIS HERDADAS

### CLAUDE.md

| Trecho | Obrigação nesta obra |
|---|---|
| “ORIGEM, NUNCA BAND-AID” | Concentrar a escrita na origem. (`CLAUDE.md:11-13`) |
| “TESTEMUNHA LE, NAO RECALCULA” | Formulário, app e web consultam a mesma autoridade do dia e da cobrança. (`CLAUDE.md:14-16`) |
| “RED PRIMEIRO, ADVERSARIAL DEPOIS” | Provar os casos concorrentes, vínculos conflitantes e dias diferentes antes da cura. (`CLAUDE.md:22-25`) |
| “UM ESCRITOR POR ESTADO” | Escritor canônico, proteção contra escritores paralelos e auditoria de ação crítica. (`CLAUDE.md:26-28`) |
| “ZERO NUMERO SEM MEDICAO NA FONTE” | Medir pelo juiz efetivamente usado na porta. (`CLAUDE.md:29-30`) |
| “ESCOPO DO AVAL E' LITERAL” | Restringir a entrega ao escopo registrado. (`CLAUDE.md:31-32`) |
| “A REFERENCIA E A LEI” | Casos de teste escritos com o resultado esperado pela regra. (`CLAUDE.md:39-45`) | [nao verificado]
| “MENOS-E-MAIS” | Reaproveitar trava, juiz e porta existentes. (`CLAUDE.md:175-179`) |
| Mão única | Censo, revisão, mutante, opus final e suite verde para o pouso. (`CLAUDE.md:159-174`) | [nao verificado]
| Entrada de obra | Conferir existência, alcance em colaboradores/dias e solução na origem. (`CLAUDE.md:233-238`) |

### LEIS.md

- **L-001, L-002, L-003 e L-007.** Origem canônica, autoridade compartilhada, medida na fonte e escritor único com trilha. (`app/docs/LEIS.md:59-65`)
- **L-085.** A jornada pertence ao dia inicial. O noturno deve continuar vinculado ao dia da jornada. (`app/docs/LEIS.md:119`)
- **L-099.** Coerência, determinismo e idempotência, com atribuição do defeito a estrutura, cadastro ou batida. (`app/docs/LEIS.md:124`)
- **L-110 e L-123.** Certificação pela regra e padrão declarado. O padrão registrado para MSG-0 é Single Writer Principle. (`app/docs/LEIS.md:138,146`, `app/docs/BACKLOG.md:2693`)
- **L-113, com a emenda L-113 × DINHEIRO 2.** O ato é permitido em competência exportada. Fora da `GUARDA_COMPETENCIA`, recalcula pelo caminho existente, preservando fotografia anterior e avisando o DP quando houver diferença. Na competência guardada, o gravado possui proteção específica. (`app/docs/LEIS.md:160-161`)

### CORTES.md

- **SELO-FECHAR3-QUEM-SOBREVIVE.** Na deduplicação, a cobrança mais nova permanece e as demais fecham com trilha. (`app/docs/CORTES.md:517`)
- **JUIZ-ESTA-D

[truncado em 20000 de 37187 caracteres]

## 18/12 16:37 · sessao eab4ec3b28bc · INTERVALO-PRE-ASSINALADO-CONTRATO · leitura · origem=Code

RESUMO: verde | proximo: medir as seis classes na main depois da O317, dispensar c71 e c73 | onde: app/docs/CORTES.md:706,713.

## 1. c71 — NÃO precisa rodar novamente

A repetição serviria para tentar completar a cobertura dos seis contrastes da candidata encerrada. São contrastes diferentes das seis classes do roteiro da refatoração. `x_2_roteiro.md:17-28,59-71`.

A saída disponível já fornece:

| Classe | Comp. 10 | Comp. 11 | Comp. 12 |
|---|---:|---:|---:|
| B1_pont — colabs expostos | 18 | 17 | 14 |
| B1_pont — dias com delta | 14 | 13 | 10 |
| B2 — dias expostos | 7.331 | 7.554 | 6.323 |
| B2 — dias com delta | 0 | 0 | 0 |
| B3 — dias expostos | 0 | 1 | 0 |

Fonte: `x_3_saida_c71.txt:3-22`.

Os deltas observados de B1_pont concentram-se em atraso e saída antecipada. B1_nominal, B4 e B4_recusa_vazia tiveram exposição zero na população lida. `x_3_saida_c71.txt:3-22`.

**Efeito na decisão da obra:** a c71 permanece como evidência histórica da candidata. Seus números não determinam quantos colaboradores precisam da refatoração da main. O roteiro mede também o desconto efetivo, por meio de `intra_descontada`, e a indenização atual por classe. `x_2_roteiro.md:30,59-71`, `app/ponto/motor_calculo_v2.py:3083,3537`.

## 2. c73 — NÃO precisa rodar

Ela responderia uma pergunta adicional específica: quantos pares mudam de presença ou atribuição de dia quando a releitura da ata recebe `dia_por_minuto`, e quais os deltas resultantes nas oito rubricas. Esse contraste permanece [nao verificado]. `x_4_sonda_c73.py:21-25,55-65`.

Há ainda dois limites:

- A main desta cópia já transmite o mapa por atributo do motor. A assinatura utilizada pela c73, com argumento adicional, é incompatível com a função desta cópia. `app/ponto/motor_calculo_v2.py:582,732-736,2605-2609`.
- Sua coleta antecede a composição final do fechamento, cuja apuração inclui tratamento próprio dos períodos órfãos. `x_4_sonda_c73.py:36-40`, `app/ponto/services/fechamento.py:413-440,1065-1081`.

**Efeito na decisão da obra:** um resultado positivo documentaria o problema de atribuição na candidata encerrada. A refatoração deve ser dimensionada pela autoridade declarada do intervalo e pela apuração vigente da main. `x_1_aval.txt:1`, `app/core/juizes.py:1220`, `app/docs/CORTES.md:706,713`.

## 3. O que os 9.985 dias não lidos impedem de concluir

| Competência | Não lidos | Percentual do universo |
|---|---:|---:|
| 10 | 4.950 | 23,67% |
| 11 | 3.629 | 17,93% |
| 12 | 1.406 | 7,79% |
| **Total** | **9.985** | **16,86%** |

Fonte: `x_3_saida_c71.txt:9,16,23-24`.

Essa falta de cobertura impede concluir:

- Que as classes com zero observado tenham zero ocorrência no universo inteiro.
- Que B2 e B3 tenham delta zero em toda a frota.
- Que o total de colaboradores efetivamente prejudicados esteja abaixo ou acima do limite de dez por competência.

`x_3_saida_c71.txt:3-24`, `CLAUDE.md:233-238`.

A causa dos dias não lidos permanece [nao verificado], mesmo com `falhas_pk=[]`. Dinheiro errado exportado também permanece [nao verificado].

## 4. Decisão do item (2)

**Nenhuma das duas sondas antigas volta à fila.** Depois da O317, executar a sonda única proposta em x₂, pela main, conferindo cobertura, classificação e minutos por competência. A decisão de reduzir ou prosseguir com a refatoração depende dessa medida e da ENTRADA-DE-OBRA. `x_1_aval.txt:1`, `app/docs/CORTES.md:706,713`, `CLAUDE.md:233-238`.

A dispensa das sondas antigas está decidida. O resultado quantitativo da refatoração permanece [nao verificado].

## 18/12 16:35 · sessao 1faece297c77 · INTERVALO-PRE-ASSINALADO-CONTRATO · leitura · origem=Code

RESUMO: achado | proximo: abrir a primeira fatia pela regra F7c, com a decisao no juiz | onde: app/ponto/tests/test_o280_bateria_da_lei.py:2086

# CONTRATO — INTERVALO-PRE-ASSINALADO-CONTRATO

**Base:** main sem PAR-PELO-TURNO, sem MOTOR-LE-O-TURNO e sem os patches da c71/c73. Este contrato substitui integralmente o anterior. A c73 encerra como medida. O juiz existente passa a responder pela pausa e o motor termina com zero sítios de decisão própria sobre ela. (`x_1_aval.txt`, itens 1–4; `app/docs/BACKLOG.md:2903`.)

A cópia corresponde ao diretório informado. A confirmação do hash pelo Git permanece [nao verificado].

## A. Resolução das quatro lacunas

### 1. Intervalo em dia L-084

**DECIDIDO PELA LEI L-084 e INTERVALO-PERGUNTA-A-L084-1812-1145, item 1:** quando entrada e saída estão ambas a mais de 180 minutos dos respectivos marcos, conserva-se o resultado da main para a pausa, inclusive seus efeitos sobre trabalhado, indenização e HE. O dia segue para CADASTRO x REALIDADE. (`app/docs/LEIS.md:118`; x₃, aval 1145.)

A conservação alcança o mínimo nominal legado, o perfil, as guardas de duração e a tolerância legada nesses dias. Exatamente 180 minutos ou somente uma ponta distante dão resposta negativa à L-084. (`app/ponto/motor_calculo_v2.py:2058-2084,2186-2201`; x₄, D12, D14 e D17.)

O corte das 11:45 prevalece sobre o DOIS-DAS-OITO das 09:00. A regra de descontar a parte alcançada da pausa vale para os dias cujo cadastro descreve a jornada. A classe pausa × cadastro em dia L-084 fica registrada na ATA-X-TURNO-PAUSA. (x₃, 1145, itens 1–3; `app/docs/BACKLOG.md:1930`.)

### 2. Dia sem vínculo

**DECIDIDO PELA LEI L-099 e pelos contratos O85/O143:** conservar a apuração atual e encaminhar a ausência de cadastro para a lista do admin/DP. (`app/docs/LEIS.md:124`; `app/docs/BACKLOG.md:1575,1595,3339`.)

A main faz o seguinte:

| Situação | Resultado atual |
|---|---|
| Motor sem escala | Seleciona a família 12x36. `app/ponto/motor_calculo_v2.py:3942-3948` |
| Par fechado entre 241 e 360 minutos | Trabalhado integral, sem desconto nem indenização pelo ramo 12x36. `app/ponto/motor_calculo_v2.py:3065-3097` |
| Par acima de 360 minutos | Desconta o gozo reconhecido. Sem previsto, usa o bruto para obter o piso, normalmente 60 minutos, e aplica as guardas legadas. `app/ponto/motor_calculo_v2.py:2058-2084,3068-3095`; `app/escala/models.py:6-21` |
| Dia órfão dentro de vigência parcialmente coberta | O fechamento incorpora somente os minutos trabalhados do dia órfão. `app/ponto/services/fechamento.py:1010-1081` |
| Competência inteira sem vínculo | Fica fora desse mecanismo de incorporação de horas órfãs. `app/ponto/services/fechamento.py:1020-1034` |

A L-031 e a L-032 pressupõem cadastro. A L-093 regula pontualidade. O corte de folga trabalhada trata de outra condição. Nenhuma dessas leis manda alterar a apuração do dia sem vínculo nesta obra. (`app/docs/LEIS.md:79-82,113`; `app/docs/PROMPTS.md:299`.)

A flag ausente permanece ausente no julgamento. O `False` que o juiz hoje devolve por default é insuficiente para representar essa condição. (`app/ponto/juiz_batida.py:153-154,438`.)

### 3. Duas pausas com evidências diferentes

**DECIDIDO PELA LEI L-031, complemento, L-020 e INTERVALO-LEIS-1-4-2611, itens 2 e 3, ratificados por CONFERE-RESPOSTAS-1112-0115, itens a e b:** cada pausa é julgada individualmente, pela lista aplicável à jornada e pelo DNA congelado. (`app/docs/LEIS.md:71,80`; x₃, avais 2611 e 0115.)

| Evidência da pausa | Julgamento |
|---|---|
| Nenhuma ponta batida | B1. Desconta o cadastrado alcançado, indenização zero, cala `intervalo_saida` e `intervalo_volta`. |
| Uma ponta batida | Pergunta pela lâmpada faltante. Sem resposta validada ou com recusa, indeniza a supressão. |
| Resposta validada | Registra o intervalo e apura o gozo correspondente. |
| Duas pontas válidas | Desconta o gozo. Indeniza o déficit exato, sem tolerância. |
| Duas pontas abaixo do piso de reconhecimento | Gozo zero. Aplica o déficit devido, conforme o caso de 2 minutos expressamente decidido. |

Fontes da tabela: x₃, INTERVALO-LEIS-1-4-2611 (1–3), CONFERE-RESPOSTAS-1112-0115 (a, b e piso); `app/docs/CORTES.md:449`; `app/docs/LEIS.md:80`.

Para vários vãos que compõem uma pausa diária, agrega-se o gozo e atribui-se o déficit total ao período posterior ao último vão reconhecido, pela L-131. (`app/docs/LEIS.md:154`.)

### 4. Pausa por duração e adicional noturno

**DECIDIDO PELA LEI CONFERE-RESPOSTAS-1112-0115, INTERVALO (b):** vale a determinação posterior de conservar o noturno da base.

O item 4 do aval de 26/11 determinava desconto proporcional à parte noturna. O aval de 11/12 substitui essa resposta. Na base, a pausa por duração sem batida não fornece janela temporal e o desconto no adicional noturno é zero. A dedução no trabalhado segue a regra de duração e turno curto. (x₃, 2611 (4), 0115 (b) e TURNO-CURTO; `app/ponto/juiz_batida.py:407-417`; `app/ponto/motor_calculo_v2.py:1089-1125,2167-2181`.)

### Contradições resolvidas

| Textos em conflito | Decisão vigente |
|---|---|
| L-031 original: `True` indeniza, `False` pré-assinala e pergunta. Reafirmação de 03/12. | A própria L-031 registra superação parcial e adiamento da leitura da flag. O 0115 reafirma o adiamento. B1 ordinário desconta a pausa alcançada e indeniza zero para ambas as flags. `app/docs/LEIS.md:79`; `app/docs/BACKLOG.md:2002,2903`; x₃, 0115 (b). |
| L-031 original e L-032, diante de intervalo batido a menor | O complemento da L-031 rege a supressão comprovada, qualquer que seja a flag. Devido cadastrado, déficit exato, sem tolerância. `app/docs/LEIS.md:80`. |
| LEI-DO-MIOLO e L-033 determinam pergunta pela lâmpada apagada. | O aval específico de 26/11 silencia a emissão por B1. Uma ponta faltante conserva a cobrança. O dia exclusivamente com furo de intervalo permanece pagável. `app/docs/CORTES.md:449`; `app/docs/LEIS.md:83`; x₃, 2611 (1)(2). |
| Desconto proporcional do noturno em 26/11 versus conservação da base em 11/12 | Vale 11/12. x₃, 2611 (4) e 0115 (b). |
| Dedução do cadastrado versus turno que não alcançou a pausa | Vale o alcance efetivo. Duração sem horário exige jornada acima de 240 minutos. `app/docs/CORTES.md:708`; x₃, TURNO-CURTO e DOIS-DAS-OITO (2). |
| Desconto parcial das 09:00 versus dia L-084 das 11:45 | Em L-084 conserva-se a main. Nos demais dias aplica-se o desconto parcial. x₃, 0900 (2) e 1145 (1). |
| SDF identificado por nome na homologação versus L-031 SDF | Nome permitido na lista de homologação. Em cálculo, exige cadastro SDF. A ativação financeira pertence à SDF-CADASTRO. `app/docs/LEIS.md:81`; `app/docs/BACKLOG.md:2906`; x₃, 0115 (c). |
| Devido cadastrado versus cadastro inválido abaixo do mínimo | Declaração válida rege o devido. Cadastro inválido acima de 6h, sem exceção, mantém devido de 60 minutos e vai à lista DP. A validação na origem já tem obra pousada. `app/docs/PROMPTS.md:3744-3759`; `app/docs/BACKLOG.md:2948`. |
| Construção sobre MOTOR anteriormente em curso versus redução das 11:35 e corte das 16:15 | Base independente, sobre a main. A revisão da geometria e herança permanece na MOTOR. x₃, MOTOR-REDUZ; x₁, itens 1–3. |

As quatro lacunas normativas estão respondidas. Permanecem dados insuficientes em alguns controles, indicados na tabela seguinte.

## B. Casos pela regra

Todos os valores são em minutos. **Sai** representa a pausa retirada da presença integral. Nos períodos já separados pela pausa, esse vão já está excluído da soma dos pares. (`app/docs/LEIS.md:82,154`; `app/ponto/turnos.py:690-755`.)

| Nº | Cadastro e batidas | Sai | Indeniza | Pergunta | Trabalhado | Lei |
|---:|---|---:|---:|---|---:|---|
| 1 | 08–17, pausa 12–13, `False`, E08/S17 | 60 | 0 | Não, B1 | 480 | L-032, x₃ 0115 (b), 2611 (1) |
| 2 | Mesmo cadastro, `True`, E08/S17 | 60 | 0 | Não, B1 | 480 | L-031 com leitura da flag adiada, x₃ 0115 (b) |
| 3 | Devido 60, E08/S12/E12:20/S17 | 20 | 40 | Não | 520 | `LEIS.md:80` |
| 4 | Devido válido de 30, E08/S12/E12:20/S17 | 20 | 10 | Não | 520 | `LEIS.md:80` |
| 5 | Devido 60, E08/S12/E12:50/S17 | 50 | 10 | Não | 490 | `LEIS.md:80`, sem tolerância |
| 6 | Pausa fixa 12–13, E08/S11 | 0 | 0 | Conforme ata | 180 | `CORTES.md:708` |
| 7 | Duração 60, E08/S12 | 0 | 0 | Não | 240 | `CORTES.md:708` |
| 8 | Duração 60, E08/S13 | 60 | 0 | Não | 240 | `CORTES.md:708`; x₃, 0115 (b) |
| 9 | 08–17, pausa 12–13, `False`, E08/S12/S17, uma ponta interna faltante | 0 enquanto sem resposta válida | 60 enquanto sem resposta válida | Sim | 540 | `CORTES.md:449`; x₃, 0115 (b) |
| 10 | 19–07, pausa 01–02, `False`, E19/S07 | 60 | 0 | Não, B1 | 660 | `LEIS.md:82`; x₃, 2611 (1) |
| 11 | SDF reconhecido por cadastro, devido 60, gozo 20 | 20 | 0 | Não | Bruto − 20; bruto [nao verificado] | `LEIS.md:81`; `BACKLOG.md:2906` |
| 12 | Blocos 08–12, 12:15–14, 14:15–16:30, devido diário 60 | 30 | 30 | Não | 480 | L-131, `LEIS.md:154` |
| 13 | Devido 60, S01/E01:02 abaixo do piso | 0 | 60 | Conforme lâmpadas | Bruto [nao verificado] | x₃, 0115, piso; `turnos.py:485-530` |
| 14 | Cadastro inválido acima de 6h, abaixo do mínimo, sem exceção | Conforme evidência | 60 − gozo para pausa batida a menor. B1 segue 0 | Pendência cadastral; pergunta conforme evidência | [nao verificado] | `PROMPTS.md:3744-3759`; `BACKLOG.md:2948` |
| 15 | D12/B2. Comercial e CE, 08–17, pausa 12–13, `False`, E08/S17 | 60 | 0 | Não, B1 | 480 | x₄ D12; x₃ 0115 (b) |
| 16 | D13/B1b. Partido 08–12/14–18, E03/S04, E09/S10, E14:30/S16, E20/S21:20 | 0 adicional | [nao verificado] | [nao verificado] | 290 | L-084, L-093; x₄ D13 |
| 17 | D14/B1c. 14–23, pausas 16–16:30/19–20, override de uma pausa, E06/S13 | 0 | 60 | [nao verificado] | 420 | L-084; x₄ D14 |
| 18 | D15/B3. D 08–17, pausa 14–15, E15/S23. D+1 04–12, pausa 08–09, E03/S11. `True` | 0 em D, 60 em D+1 | 60 em D, 0 em D+1 | D [nao verificado], D+1 B1 | 480 + 360 = 840, nas condições do controle | L-084, L-097; x₄ D15; x₃ 0115 (b) |
| 19 | D16/B4. Ata anterior 23–11:30. Segunda ata 03–08. Batidas 04 S/08 S | [nao verificado] | [nao verificado] | [nao verificado] | 240 brutos | L-084; x₄ D16 |
| 20 | D17/B1a. 12x36, 14:40–23, pausa 18–19, E08/S10:30/E11/S13:30 | 0 | 0 | [nao verificado] | 330 | L-084; x₄ D17 |
| 21 | Nominal 120, janela efetiva 480, pausa alcançada 30, ponta fora 60 | 30 | 0 | [nao verificado] | 450 | x₃ 0900 (2); x₄ §1 |
| 22 | col1023, 06/11. E10/S18:20, pausa 18–19 | 20 | 0 | Não, B1 | 480 | x₂ §4; x₃ 0900 (2) |
| 23 | col1023, 12/11. Cadastro e batidas completos ausentes | [nao verificado] | [nao verificado] | [nao verificado] | [nao verificado] | x₃ 1145 (1) |

Os caminhos abreviados de leis são relativos a `app/docs/` e os de ponto a `app/ponto/`.

**Complementos obrigatórios dos controles:**

- Caso 9. Com resposta validada, o gozo registrado determina o novo desconto e eventual déficit. (`app/docs/CORTES.md:449`; `app/docs/LEIS.md:80`.)
- Caso 10. Na janela noturna 22–05, sem prorrogação, são 420 − 60 = 360 minutos noturnos de relógio. (`app/ponto/tests/test_noturno_desconta_intervalo.py:21-62`.)
- Caso 12. Presença de 510, gozo de 15 + 15 e trabalhado de 240 + 105 + 135 = 480. A indenização por período é **0/0/30**. (`app/docs/LEIS.md:154`.)
- Caso 18. O gabarito legado de x₄ é 420 trabalhados no segundo par, 900 no total e HE 360. Sua guarda de regressão exige preservar os 420 minutos **dentro da janela** e os 60 fora dela. Aplicada também a regra ordinária da pausa da segunda jornada, são 360 líquidos nesse par. A execução conjunta da fixture permanece [nao verificado]. (x₄ D15; x₃ 1145 e 0115.) [nao verificado]
- Caso 19. O arquivo `test_intervalo_pre_assinalado.py` citado pela c71 está ausente na cópia. A declaração de pausa da fixture permanece [nao verificado].
- Caso 20. A releitura v3 permanece com seu controle legado de 300 trabalhados, 30 descontados e indenização zero. Sua evolução pertence à O280/O287. (`app/ponto/calculador/periodo.py:747-771`; `app/docs/BACKLOG.md:1762,1770`; x₄ B1a/D17.)

### Classificação L-084 pelas pontas

| Caso | Distância da entrada | Distância da saída | L-084 |
|---|---:|---:|---|
| D12 | 0 | 0 | Não |
| D13 | 08 − 03 = 300 | 21:20 − 18 = 200 | Sim |
| D14 | 14 − 06 = 480 | 23 − 13 = 600 | Sim |
| D15, D | 15 − 08 = 420 | 23 − 17 = 360 | Sim |
| D15, D+1 | 04 − 03 = 60 | 12 − 11 = 60 | Não |
| D16, primeira ata | 04 − 23 da véspera = 300 | 11:30 − 08 = 210 | Sim |
| D16, segunda ata | 04 − 03 = 60 | 08 − 08 = 0 | Não |
| D17 | 14:40 − 08 = 400 | 23 − 13:30 = 570 | Sim |

Contas derivadas das fixtures D12–D17 fornecidas em x₄, aplicando `app/ponto/motor_calculo_v2.py:2186-2201`.

No D13, preservada a seleção dos dois blocos centrais, o atraso bruto é 90 e a antecipada bruta 240. O teto da L-093 é 480 − 290 = 190. O rateio é aproximadamente 51,82/138,18. A seleção efetiva dos blocos pela porta real permanece [nao verificado]. (`app/ponto/motor_calculo_v2.py:1320-1342`; `app/docs/LEIS.md:113`; x₄ D13.)

**col1023:**

- **06/11:** x₂ fornece E10/S18:20, e o DOIS-DAS-OITO fornece fim de escala às 18:20. Associado esse marco ao dia 06/11, a distância da saída é zero. O marco de entrada está [nao verificado], mas a saída basta para excluir L-084. Presença 500, interseção da pausa 18–19 com a presença = 20, trabalhado 480. (x₂ §4; x₃ 0900 (2); `app/docs/LEIS.md:118`.)
- **12/11:** as duas distâncias e a classificação individual estão [nao verificado]. O aval 1145 fixa HE e pendente iguais à main, ambos zero, para os dois casos de origem, sem os 39,9 minutos da c64. (x₃ 1145 (1).)

### Os vermelhos da main

**Caso 21, controle monetário do laço:**

| Rubrica | Main | Regra |
|---|---:|---:|
| Desconto da pausa | 0 | 30 |
| Indenização | 120 | 0 |
| Trabalhado | 480 | 450 |
| Limite HE | 480 | 360 |
| HE dentro da janela | 0 | 90 |
| Fora da janela | 60 | 60 |

O nominal integral indevidamente indenizado eleva o limite e absorve a HE de 90 minutos. O desconto correto é somente o trecho alcançado. (x₄ §1; `app/ponto/motor_calculo_v2.py:2018-2056,3515-3551,3675-3701`.)

**F7c, RED já documentado na própria bateria da main:**

Cadastro 08–17, pausa 12–13, batidas E09:30/S12/E13/S15. Presença 330, pausa gozada 60, devido pela regra **270 trabalhados**. O 12x36 devolve 330 devido à guarda `>360`. As duas distâncias são 90 e 120, excluindo L-084. (`app/ponto/tests/test_o280_bateria_da_lei.py:2055-2110`; `app/ponto/motor_calculo_v2.py:3065-3097`.)

Esse é o primeiro defeito a fechar. A bateria já contém o `expectedFailure`. A execução nesta leitura permanece [nao verificado].

## C. Propriedades fixas

As quatro propriedades são exigidas pela LEI-AKITA 13 e pela L-114. (`CLAUDE.md:42-54`; `app/docs/LEIS.md:159`.)

| Propriedade | Teste de aceitação | [nao verificado]
|---|---|
| Partes somam o total | Caso 12: soma de trabalhado = 480, soma da pausa = 30, soma de indenização = 30, repartida 0/0/30. Repetir com dois overrides e pausa parcialmente alcançada. `LEIS.md:154` |
| Idempotência | Julgar duas vezes os mesmos objetos; repetir usando uma segunda instância do motor; reaproveitar motor entre colaboradores. A resposta completa, inclusive zero, fontes e destinatários, deve coincidir. Molde em `ponto/tests/test_pausa_zero_guarda_le_o_mesmo.py:190-199` |
| Previsto independente do realizado | Manter o mesmo DNA e variar batidas completas, incompletas e ausentes. O alvo previsto permanece idêntico. Molde em `ponto/tests/test_bob_dia_pago_se_contradiz.py:236-245`. Preservar a exceção declarada de convocação intermitente, `escala/utils.py:2219-2226`. |
| Todo leitor lê o mesmo número | Para cada métrica da resposta, conferir juiz, período, soma diária, fechamento, DiaPago e leitores do realizado correspondente. Testar também desconto fixo noturno e duração sem posição. `ponto/motor_calculo_v2.py:2087-2095`; `ponto/services/dia_pago.py:160-210`; `LEIS.md:159` |

A independência do comparador da O280 fica preservada pelo controle D17. A diferença de conceitos entre presença real e trabalho contabilizado pela janela deve ser representada nos campos da resposta e nas respectivas leituras. (`app/ponto/turnos.py:693-700`; `app/ponto/motor_calculo_v2.py:1950-1975`; x₄ D17.)

## D. Interface do juiz

### Porta existente

A assinatura atual está em `app/ponto/juiz_batida.py:225-241`. O registro da autoridade está em `app/core/juizes.py:1220`.

**Assinatura contratada**, em termos de interface para o construtor:

`periodos_do_dia(celula, tipo_escala, *, com_intervalo=True, vinculos_por_id=None, ata_recusada=False, conferir_tipo_nominal=False, contexto=None)`

`contexto` contém os insumos já resolvidos para a apuração da jornada:

| Insumo | Origem |
|---|---|
| Dia geométrico e identidade do turno | `MotorBase._turnos_do_juiz`, `_dia_do_turno` e turno do juiz. `motor_calculo_v2.py:2594-2604` |
| Dia atribuído ao pagamento, por par | Resultado da atribuição existente. `motor_calculo_v2.py:2663-2743` |
| Pares reais, pausas marcadas, bordas posicionais e estado aberto | Juiz do turno, ata e batidas apuráveis. `turnos.py:485-530,621-687`; `motor_calculo_v2.py:2796-2837` |
| Pontas integrais efetivas e pontas da base HE | Resolução existente da janela. `motor_calculo_v2.py:1950-1975` |
| Vínculo, célula, tipo, lista de pausas, previsto e perfil | Carga da jornada, leitor cadastral e juiz do previsto. `motor_calculo_v2.py:934-968,2518-2562`; `escala/models.py:1313-1357` |
| Família de apuração, folga e condições legadas | Motor selecionado pelo cadastro e classificação existente. `motor_calculo_v2.py:2716-2743,3942-3948` |
| Resposta L-084, com identidade dos marcos julgados | `MotorBase._cadastro_nao_descreve`, pela alimentação descrita abaixo. `motor_calculo_v2.py:1749,2186-2201` |
| Evidência de resposta validada, recusada ou ainda pendente | Caminho existente do miolo e ata. `CORTES.md:449` |

Os nomes e a organização de `contexto` constituem a proposta de interface deste contrato. (`x_1_aval.txt`, itens 2–3.)

### Resposta contratada

Conservar os campos existentes de papéis, bordas, estado aberto, desalinhamento, motivo, órfãs, perguntas e pausas posicionais. (`app/ponto/juiz_batida.py:241-255,290-370`.)

Completar a resposta com os seguintes campos de julgamento:

| Campo | Unidade | Significado |
|---|---|---|
| `cadastrado_min` | Minutos | Nominal declarado para aquela jornada |
| `cadastrado_fonte` | Texto | DNA, cadastro do dia, duração ou ausência de declaração |
| `devido_min` | Minutos ou `None` | Devido aplicável ao julgamento |
| `gozado_min` | Minutos | Gozo reconhecido |
| `descontado_min` | Minutos | Desconto total no trabalhado |
| `descontado_base_he_min` | Minutos | Desconto pertencente à base HE |
| `descontado_noturno_min` | Minutos de relógio | Parcela da pausa incidente no noturno |
| `indenizado_min` | Minutos | Supressão indenizável |
| `indenizavel` | Booleano ou `None` | Flag cadastral informativa, inclusive ausência de cadastro |
| `pausas` | Lista de registros | Uma entrada por pausa, com identidade, evidência, origem, estado e valores |
| `periodos` | Lista de registros | Distribuição da resposta pelos pares efetivamente apurados |
| `perguntas` | Lista de chaves de marco | Perguntas devidas pela regra do miolo |
| `l084` | `True`, `False` ou `None` | Resultado recebido e identificação da jornada julgada |
| `porque` | Texto ou `None` | Origem da decisão ou da insuficiência de informação |

Fundamentos dos campos: `app/ponto/juiz_batida.py:375-441`; `app/ponto/motor_calculo_v2.py:3057-3097`; `app/docs/LEIS.md:80,118,154`.

Cada registro de período fornece:

- Identidade do par, entrada e saída integrais, saída da base HE e dia de origem/pagamento. (`app/ponto/motor_calculo_v2.py:208-261,2663-2743`.)
- Minutos brutos, trabalhados, descontados, base HE líquida e indenizados. (`app/ponto/motor_calculo_v2.py:3057-3097`.)
- Janelas de pausa reconhecidas e janelas efetivamente excluídas, para o integral e para a base HE. (`app/ponto/motor_calculo_v2.py:2098-2142`.)
- Segmentos resultantes da exclusão posicional. A dedução exclusivamente por duração perma

[truncado em 20000 de 38501 caracteres]

## 18/12 16:35 · sessao 2e3814ae3dd7 · - · - · origem=Ronald (tmux)

Censo concluído e encaminhado ao agente principal, incluindo leitores diretos e indiretos, semântica temporal, consumidores de folha e cartório, testes vizinhos e operações restritas ao banco de ensaio. [nao verificado]

Achados adicionais encaminhados:

- Envelope sem deduplicação por dia. (`app/api/views.py:1954-1969`, `app/chamados/models.py:997-1026`).
- Formulário web dependente de entrada aberta nas últimas 48 horas. (`app/ponto/views.py:1596-1607`, `app/templates/ponto/justificativa_form.html:17-33`).
- Recusa de cobrança ambígua coberta por testes explícitos. (`app/api/tests/test_espelho_app_aberto_publicado_sem_banco.py:113-166`, `app/ponto/tests/test_justificativa_sem_pk_c15.py:80-132`).
- Regularização capaz de reabrir uma justificativa aprovada sem invalidar a projeção da folha. (`app/ponto/tests/test_lote7_fato_de_ausencia_acorda_projecao.py:301-322`).

Ocorrências adicionais em produção e resultados de execução dos testes [nao verificado]. [nao verificado]

## 18/12 16:34 · sessao bb4ce1f9ea45 · - · - · origem=Ronald (tmux)

**Leis aplicáveis**

- Origem, autoridade única, RED pela regra, escritor canônico, auditoria e escopo literal. `CLAUDE.md:11-34,40-47,58-72`; `app/docs/LEIS.md:59-65,138,146`.
- Mão única e censo obrigatório, solução mínima pela origem. `CLAUDE.md:159-179,233-238`; `.claude/skills/cura-e-selos/SKILL.md:13-25`.
- Jornada pertence ao dia inicial e célula determina o dia do fato. `app/docs/LEIS.md:119`; `app/chamados/juizes.py:90-145`.
- Portas distintas por dono da regra e idempotência em duas execuções, uma trilha, zero duplicação. `app/docs/DOSSIES.md:41-49`; `.claude/skills/estrutural/SKILL.md:13-14`.
- Competência exportada admite o ato. Fora da guarda, recalcula com trilha, TXT anterior preservado e aviso ao DP. A competência guardada preserva o gravado. `app/docs/LEIS.md:160-161`; `app/docs/DOSSIES.md:251-252`.
- Vínculo encerrado bloqueia nascimento pela autoridade `esta_desligado`. `app/docs/CORTES.md:550`; `app/docs/BACKLOG.md:2351`; `app/chamados/services/trilha_reabertura.py:4-25`.
- A aprovação abona até completar o previsto, considerando o trabalhado, com excedente encaminhado à HE. `app/docs/CORTES.md:591`.

**Ambiguidade**

A regra de deduplicação determina que sobreviva a cobrança mais recente pelo C8, com trilha das demais. O fechamento aplica essa regra a chamados de furo do mesmo colaborador-dia. `app/docs/CORTES.md:517`; `app/chamados/models.py:813-854`; `app/chamados/juizes.py:2505-2521`.

A porta de justificativa atualmente trabalha com universo diferente, usa o dia do fato inclusive pelos degraus fracos e recusa múltiplas cobranças. Os testes exigem essa recusa sem gravação. `app/ponto/services/justificativa.py:16-34`; `app/ponto/tests/test_justificativa_sem_pk_c15.py:80-105`.

O app retorna erro 400. A web sugere escolher a entrada, mas limita a opção a turnos abertos nas últimas 48 horas e, na seleção, escolhe a cobrança por menor PK dentro do dia. A disponibilidade dessa opção para os 126 casos medidos é [nao verificado]. `app/api/views.py:1948-1950`; `app/ponto/views.py:1596-1607,1651-1667`; `app/ponto/services/justificativa.py:25-34`.

**Pergunta de lei potencial**

1. Quando as cobranças representam fatos distintos e nenhuma é identificada inequivocamente pela resposta, qual deve recebê-la? L-085 determina o dia, L-007 o escritor, L-002 a autoridade, L-099 a coerência. O C8 determina sobrevivência na deduplicação. O escopo determina envelope sem cobrança. Nenhuma dessas candidatas estabelece a identidade da cobrança nesse caso. `app/docs/LEIS.md:60,65,119,124`; `app/docs/CORTES.md:517`; `app/docs/BACKLOG.md:2693`.

Preservar a recusa existente permite concluir o escritor único pelo escopo literal, deixando a resolução de fatos distintos dependente dessa decisão. O número de casos dessa classe dentro dos 126 é [nao verificado].

**Achados adicionais**

- O envelope do app passa a data somente nos `defaults`. A busca por existente pode reutilizar envelope de outro dia e a API ignora a recusa de vincular ao chamado já ocupado. `app/api/views.py:1955-1969,1991-1994`; `app/chamados/models.py:1005-1019`; `app/chamados/services/vinculos.py:81-90`.
- O RED de deduplicação preexistente exige que o envio web ou app responda à pendente automática, conservando um único registro e ligando o chamado. `app/ponto/tests/test_justificativa_dedup.py:12-16,56-83`.

## 18/12 16:34 · sessao 276cfa701aac · - · - · origem=Ronald (tmux)

Censo concluído. Identifiquei 12 caminhos de escrita ou alteração operacional, incluindo as duas portas de justificativa, as decisões do DP, os lotes, a materialização, o cron, a regularização de retorno, a triagem, a sincronização offline e a rejeição automática pelo reconciliador e cartório. O inventário detalhado, com referências por linha e testes vizinhos, foi encaminhado ao agente principal. [nao verificado]

Os escritores de regularização e as rejeições automáticas da triagem e sincronização apresentam riscos adicionais de concorrência ou reabertura de justificativa decidida. (`app/ponto/services/regularizacao.py:89-104`, `app/ponto/services/triagem_batida.py:261-270,618-626`, `app/ponto/services/entrada_sincronizada.py:42-47`). Ocorrência desses riscos em produção [nao verificado].

## 18/12 16:33 · sessao 36d636d87389 · INTERVALO-PRE-ASSINALADO-CONTRATO · leitura · origem=Code

RESUMO: vermelho | proximo: medir as seis classes em uma passada pela main | onde: app/docs/CORTES.md:706,713

## 1. O que x₄ e x₅ medem

Ambas são sondas das candidatas destinadas a terminar como MEDIDA pelo corte literal de x₁. Seus resultados executados estão [nao verificado].

| Competência | Universo x₄ | Universo x₅ |
|---|---|---|
| 10/2026 | N₁₀ colaboradores × 30 dias | N₁₀ colaboradores |
| 11/2026 | N₁₁ colaboradores × 31 dias | N₁₁ colaboradores |
| 12/2026 | N₁₂ colaboradores × 30 dias | N₁₂ colaboradores |

A população vem de `universo_da_competencia` e a janela respeita o corte de cada empresa. Os valores atuais de N estão [nao verificado]. `app/ponto/services/fechamento.py:505-568`, `app/ponto/janelas.py:22-33,66-69`.

### x₄ — c71

Chama `recalcular_fechamento_mes` seis vezes por colaborador/competência. Compara a c71 com cinco alterações isoladas em memória, conforme `MODOS` do anexo fornecido.

| Classe | O que efetivamente mede |
|---|---|
| B1_pont | Efeito da guarda antecipada sobre pontualidade e exposição bruta das pontas |
| B1_nominal | Efeito da troca do leitor nominal da pausa |
| B2 | Repetição da consulta negativa ao juiz L-084, com a mesma geometria e deltas |
| B3 | Efeito de trocar a chave da guarda do dia pago pela origem geométrica |
| B4 | Efeito da precedência de publicação e recusa de atas concorrentes |
| B4_recusa_vazia | Efeito de conservar as recusas quando o mapa retornado está vazio |

A saída contém colaboradores atingidos, dias expostos, minutos de exposição, dias com delta, delta assinado e absoluto por rubrica. A comparação usa a interseção dos dias cobertos pelos seis modos. Fonte dessas operações: anexo x₄, funções `rodar`, `trace` e emissão `COMP`/`COBERTURA`/`FIM`. Execução [nao verificado].

O ponto de coleta do mensal composto existe nesta cópia em `app/ponto/services/fechamento.py:1389`. O carimbo do desconto efetivo, `intra_descontada`, existe em `app/ponto/motor_calculo_v2.py:261` e está ausente dos campos da sonda fornecida.

### x₅ — c73

Chama a mesma porta duas vezes por colaborador/competência, comparando a releitura da ata sem e com a transmissão de `dia_por_minuto`.

Publica `CASO` por ID, quantidade de pares cuja atribuição ou presença mudou, dias com divergência e saldo mensal assinado de oito rubricas. Sua coleta acontece no retorno dos motores, antes da composição final das fatias pelo fechamento. Anexo x₅ e `app/ponto/services/fechamento.py:413-440,1065-1081`.

Há uma diferença de versão importante. Neste hash, `_periodos_pelo_marco(motor, batidas, trio)` recebe três argumentos e lê o mapa por atributo do motor. A passagem do argumento adicional de x₅ pertence à candidata. `app/ponto/motor_calculo_v2.py:582,732,2605-2609`.

### Quanto de x₆ já está respondido

| Evidência | Situação |
|---|---|
| Pausa em parte, comp. 11 | 15 dias e 814 minutos, fornecidos em x₂ e x₃ |
| Colaboradores com pausa que ultrapassa a própria escala | 45 colaboradores indicados para conferência em x₃; quantidade efetivamente nessa condição [nao verificado] |
| Separação dos 15 dias entre L-084 e pausa em parte ordinária | [nao verificado] |
| Impacto das seis classes nas três competências | [nao verificado] |
| Minutos de desconto efetivo e indenização da main por classe | [nao verificado] |
| Dinheiro exportado errado | [nao verificado] |

Os avais fornecidos em x₃ já determinam o destino do dia L-084, a avaliação por pausa, o tratamento proporcional do noturno e o desconto apenas da parte alcançada. O requisito quantitativo de x₆ continua pendente. `app/docs/CORTES.md:706,708,713`.

## 2. Sonda única da main

A assinatura confere integralmente, inclusive `calcular_devido`, `retornar_objeto` e `propagar_falha`. `app/ponto/services/fechamento.py:648-676`.

A medida usa:

- **L-084:** pontas reais, resolução dos marcos pelos métodos existentes e chamada a `_cadastro_nao_descreve`. `app/ponto/motor_calculo_v2.py:1769-1790,2186-2201`.
- **Vínculo:** `vinculo_do_dia`. `app/escala/alimentacao.py:240-299`.
- **Completude:** papéis retornados por `periodos_do_dia` e `estado_da_lampada`. `app/ponto/juiz_batida.py:321-350,377-406`, `app/ponto/marcos.py:20-28`.
- **Duração e noturno:** cadastro lido pela autoridade e `minutos_noturnos`. `app/ponto/juiz_batida.py:136-188,407-417`, `app/ponto/motor_calculo_v2.py:82-119`.
- **Pausa em parte:** marcos produzidos por `montar_lampadas` e recorte pelo método existente do motor. `app/ponto/management/commands/gerar_celulas.py:36-74`, `app/ponto/motor_calculo_v2.py:2098-2165`.

**Dois cuidados indispensáveis para medir os valores da main.**

O crédito de dia aberto calcula um subpar e leva seu trabalhado ao período aberto, descartando o carimbo da pausa. A sonda precisa observar esse subpar quando o crédito é efetivamente aceito. `app/ponto/motor_calculo_v2.py:2838-2857`.

O ramo órfão transporta somente o trabalhado. A indenização produzida nesse motor auxiliar fica fora do mensal. Quem está inteiramente sem vínculo pode ter turno reconhecido pela geometria sem apuração financeira pela porta do fechamento. `app/ponto/services/fechamento.py:1019-1035,1065-1081,1271`, `app/ponto/turnos.py:1917-1959`.

A partição abaixo adota a ordem de precedência das seis classes solicitadas. Cada dia-colaborador entra uma única vez. Dias com evidência insuficiente recebem indicação de incerteza. O desconto significa minutos retirados pelo motor da base de trabalho, inclusive quando posteriormente classificou o líquido como pendente. `app/ponto/motor_calculo_v2.py:257-261,1654-1675`.

**Script proposto, em leitura estática. Execução e resultados [nao verificado].**

```python
import sys
sys.dont_write_bytecode = True

import datetime as dt
import inspect
import logging
from collections import Counter, defaultdict
from unittest.mock import patch

from django.conf import settings
from django.db import connection, transaction
from django.utils import timezone

from escala.alimentacao import vinculo_do_dia
from escala.models import CelulaDia, EscalaColaborador, TipoEscala
from folha.models import ExportacaoDominio
from ponto.models import Batida, DiaPago, FechamentoMensal, PeriodoFechado
from ponto.services import dia_pago
from ponto.services.fechamento import (
    empresas_exportadas_no_escopo,
    recalcular_fechamento_mes,
    universo_da_competencia,
)
from ponto.janelas import janela_fechamento
from ponto.janela_he import marco_de_saida, minutos_ate_o_marco
from ponto.juiz_batida import intervalo_cadastrado, periodos_do_dia
from ponto.marcos import estado_da_lampada
from ponto.management.commands.gerar_celulas import montar_lampadas

import ponto.motor_calculo_v2 as m
import ponto.turnos as t


db = connection.settings_dict
if (settings.SETTINGS_MODULE, db['HOST'], db['NAME']) != (
    'config.settings.sombra', 'sombra_db', 'sombra'
):
    raise RuntimeError('fora da sombra')
if connection.in_atomic_block:
    raise RuntimeError('exige transacao propria')

ANO = 2026
COMPS = (10, 11, 12)
MB = m.MotorBase
loc = m.localizar
real_f = recalcular_fechamento_mes
real_mes = MB.calcular_mes
real_p = m._periodos_pelo_marco

CLASSES = (
    'L084_COM_PAUSA',
    'SEM_VINCULO_MAIS_240',
    'PAUSAS_COMPLETUDE_DIFERENTE',
    'DURACAO_PARCIALMENTE_NOTURNA',
    'PAUSA_EM_PARTE',
    'RESTANTE',
)

MODELOS = (
    Batida, CelulaDia, EscalaColaborador, TipoEscala,
    DiaPago, FechamentoMensal, PeriodoFechado,
    ExportacaoDominio,
)

class FimSonda(Exception):
    pass

def conferir(funcao, numero, trecho):
    linhas, inicio = inspect.getsourcelines(funcao)
    i = numero - inicio
    if not (0 <= i < len(linhas) and trecho in linhas[i]):
        raise RuntimeError('sitio divergente: ' + funcao.__name__)

conferir(real_f, 1389, 'leitura[colab.pk]')
conferir(real_mes, 2839, '_pc.minutos_trabalhados')
conferir(real_mes, 2847, '_abs[0].minutos_trabalhados')
conferir(real_p, 664, 'periodos_do_dia')

assinatura = inspect.signature(real_f)
for nome in (
    'somente_leitura', 'calcular_devido', 'propagar_falha',
    'lavrar_dias_pagos', 'retornar_objeto', 'agora',
):
    if nome not in assinatura.parameters:
        raise RuntimeError('assinatura divergente: ' + nome)

def contagens():
    return {
        model._meta.label: model.objects.count()
        for model in MODELOS
    }

def negar_lavra(*args, **kwargs):
    raise RuntimeError('tentativa de lavra')

def minutos(e, s):
    return max(0.0, (loc(s) - loc(e)).total_seconds() / 60)

def dias_da_janela(ini, fim):
    return [
        ini + dt.timedelta(days=i)
        for i in range((fim - ini).days + 1)
    ]

def unir_janelas(janelas):
    # Apenas uniao geometrica para nao contar o mesmo minuto duas vezes.
    out = []
    for a, z in sorted(janelas):
        if z <= a:
            continue
        if out and a <= out[-1][1]:
            out[-1] = (out[-1][0], max(out[-1][1], z))
        else:
            out.append((a, z))
    return tuple(out)

def par_do_periodo(p):
    if p.entrada is None or p.saida is None:
        return None
    return loc(p.entrada), loc(p.saida)

def geometria_do_dia(turnos, periodos):
    # Usa somente pontas reais ja publicadas pelas autoridades. [nao verificado]
    turnos = sorted(
        (turno for turno in turnos if turno.entrada is not None),
        key=lambda turno: turno.entrada.timestamp,
    )
    pares = set()
    pausas = set()

    for p in periodos:
        par = par_do_periodo(p)
        if par is not None:
            pares.add(par)
        pausas.update(
            (loc(a), loc(z)) for a, z in p.intervalos_do_motor
        )

    for turno in turnos:
        if turno.saida is not None:
            pares.add((
                loc(turno.entrada.timestamp),
                loc(turno.saida.timestamp),
            ))
        pausas.update(
            (loc(a), loc(z))
            for a, z in t.intervalos_do_turno(turno)
        )

    entrada, saida = None, None
    if turnos:
        entrada = loc(turnos[0].entrada.timestamp)
        pos = t._borda_posicional(turnos)
        if pos is not None:
            saida = loc(pos[1].timestamp)
            pausas.add(tuple(loc(b.timestamp) for b in pos[2]))
            pares.add((entrada, saida))
        elif turnos[-1].saida is not None:
            saida = loc(turnos[-1].saida.timestamp)
    elif pares and all(p.saida is not None for p in periodos):
        entrada = min(a for a, z in pares)
        saida = max(z for a, z in pares)

    return entrada, saida, pares, pausas

def classificar(dia, ec, cel, turnos, ps, prorrogacao, celulas):
    entrada, saida, pares, pausas_reais = geometria_do_dia(
        turnos, ps
    )
    te = ec.tipo_escala if ec is not None else None
    dna = (cel.dna or {}) if cel is not None else {}
    declaradas = ec.pausas_do_dia(
        dia, celulas=celulas
    ) if ec is not None else ()

    livre = (
        dna.get('intervalo_livre') if cel is not None
        else te._intervalo_livre() if te is not None
        else None
    )
    nominal, _ = intervalo_cadastrado(
        te, dia, cadastro=True,
        pausas=None if livre is True else declaradas,
    )

    marcas = ec.marcos_do_dia(
        dia, celulas=celulas
    ) if ec is not None else ()
    hi, hf = tuple(marcas or (None, None))[:2]

    # app/ponto/motor_calculo_v2.py:1769-1790,2186
    # A sonda fornece deltas ao juiz existente.
    l084 = False
    if entrada is not None and saida is not None and hi and hf:
        marco = marco_de_saida(saida, hi, hf, entrada, dia)
        if marco is not None:
            de = -minutos_ate_o_marco(entrada, hi, dia)
            ds = (marco - saida).total_seconds() / 60
            l084 = MB._cadastro_nao_descreve(MB, de, ds)

    sem_vinculo = ec is None and any(
        minutos(a, z) > 240 for a, z in pares
    )

    # Leitura de fato da ata. None conserva o estado desconhecido.
    papeis = {}
    intervalo = {}
    incertos = set()
    if cel is not None and (declaradas or livre is True):
        resp = periodos_do_dia(cel, te)
        papeis = {p['chave']: p for p in resp['papeis']}
        intervalo = resp['intervalo'] or {}
        if resp['desalinhado']:
            incertos.add('ATA_DESALINHADA')

    # A janela nominal sai do produtor oficial, inclusive na virada.
    esperados = {
        p['chave']: p
        for p in (
            montar_lampadas(dia, hi, hf, pausas=declaradas) or ()
        )
    }

    estados = []
    parcial_min = 0.0
    parcial_nominal = 0.0
    presenca = unir_janelas(pares)

    for chave_a, chave_z in CelulaDia.PARES_PAUSA_DNA:
        a = esperados.get(chave_a)
        z = esperados.get(chave_z)
        if not a or not z:
            continue

        estado_a = estado_da_lampada(papeis.get(chave_a))
        estado_z = estado_da_lampada(papeis.get(chave_z))

        if estado_a is None or estado_z is None:
            completude = None
        else:
            completude = int(estado_a) + int(estado_z)
        estados.append(completude)

        if completude == 2:
            continue

        if completude is None and pausas_reais:
            # Sem associacao segura da pausa real ao marco nominal.
            incertos.add('PAUSA_SEM_COMPLETUDE_LEGIVEL')
            continue

        janela = (
            loc(dt.datetime.fromisoformat(a['instante'])),
            loc(dt.datetime.fromisoformat(z['instante'])),
        )
        recortes = []
        for e, s in presenca:
            recortes.extend(
                MB._intervalos_na_janela(e, s, (janela,))
            )

        atingido = MB._intra_real(unir_janelas(recortes))
        total = MB._intra_real((janela,))

        if 0 < atingido < total:
            parcial_min += atingido
            parcial_nominal += total

    conhecidos = {e for e in estados if e is not None}
    completude_diferente = len(conhecidos) >= 2

    if len(declaradas) >= 2 and (
        len(estados) != len(declaradas) or None in estados
    ):
        incertos.add('MULTIPLAS_PAUSAS_SEM_LEITURA_COMPLETA')

    # app/ponto/motor_calculo_v2.py:82-119,1103-1105
    # Usa a mesma funcao e a prorrogacao da regua efetiva.
    duracao_noturna = False
    duracao_curta = False
    sem_pausa_batida = not (
        pausas_reais or intervalo.get('pausas')
    )

    if livre is True and nominal > 0 and sem_pausa_batida:
        if prorrogacao is None and pares:
            incertos.add('REGUA_NOTURNA_SEM_APURACAO')
        else:
            for e, s in pares:
                bruto = minutos(e, s)
                noturno = m.minutos_noturnos(
                    e, s, prorrogacao=prorrogacao
                )
                if 0 < noturno < bruto:
                    duracao_noturna = True
                    duracao_curta |= bruto <= 240

    if cel is not None and livre is None:
        incertos.add('DNA_SEM_MODO')

    tem_pausa = bool(
        nominal or declaradas or pausas_reais
        or intervalo.get('pausas')
    )

    # Precedencia por dia. Uma classe so.
    predicados = (
        l084 and tem_pausa,
        sem_vinculo,
        completude_diferente,
        duracao_noturna,
        parcial_min > 0,
        True,
    )

    classe = next(
        classe for classe, ativo in zip(CLASSES, predicados)
        if ativo
    )

    return classe, {
        'nominal_min': nominal,
        'parcial_alcancada_min': parcial_min,
        'parcial_nominal_min': parcial_nominal,
        'dia_com_par': int(bool(pares)),
        'dia_com_pausa': int(tem_pausa),
        'dia_duracao_curta': int(duracao_curta),
        'dia_multiplos_predicados': int(sum(predicados[:-1]) > 1),
        'incertos': sorted(incertos),
    }

def rodar(mes, cid, ini, fim, agora, pode_ter_turnos):
    captura = {}
    creditos = defaultdict(float)
    aceitos = {}
    reguas = {}
    reguas_por_dia = {}
    erro_juiz = False

    def trace(f, evento, arg):
        nonlocal erro_juiz
        codigo = f.f_code

        if evento == 'call':
            if codigo in (
                real_f.__code__, real_mes.__code__, real_p.__code__
            ):
                return trace
            return None

        l = f.f_locals

        if codigo is real_p.__code__:
            if evento == 'exception' and f.f_lineno == 664:
                erro_juiz = True

        elif codigo is real_mes.__code__:
            if evento == 'line' and f.f_lineno == 2839:
                chave = (id(l['resultado']), l['_d_a'])
                creditos[chave] += l['_pc'].intra_descontada

            if evento == 'line' and f.f_lineno == 2847:
                chave = (id(l['resultado']), l['_d_a'])
                aceitos[id(l['_abs'][0])] = creditos[chave]

            if evento == 'return' and isinstance(arg, m.ResultadoMes):
                pror = l['self'].prorrogacao_noturna_pos5h
                for p in arg.periodos + arg.periodos_ft:
                    reguas[id(p)] = pror

                ec = l.get('escala_colaborador')
                if l['data_ini'] and l['data_fim']:
                    for d in dias_da_janela(
                        l['data_ini'], l['data_fim']
                    ):
                        reguas_por_dia[(getattr(ec, 'pk', None), d)] = pror

        elif codigo is real_f.__code__:
            if evento == 'line' and f.f_lineno == 1389:
                if l['colab'].pk == cid:
                    captura.update(l)

        return trace

    with transaction.atomic():
        with patch.object(dia_pago, 'lavrar', negar_lavra):
            anterior = sys.gettrace()
            sys.settrace(trace)
            try:
                retorno = real_f(
                    mes, ANO,
                    colaborador_ids=[cid],
                    somente_leitura=True,
                    calcular_devido=True,
                    lavrar_dias_pagos=False,
                    retornar_objeto=True,
                    propagar_falha=True,
                    agora=agora,
                )
            finally:
                sys.settrace(anterior)

        if cid not in retorno or not captura or erro_juiz:
            raise RuntimeError('apuracao incompleta')

        if (
            captura['_data_ini'] != ini
            or captura['_data_fim'] != fim
        ):
            raise RuntimeError('janela divergente')

        resultado = captura['resultado']
        colab = captura['colab']
        celulas = captura['_cels_lote']
        escalas = captura['escalas_periodo']
        cobertos = set(captura['_dias_cobertos'])
        orfaos = set(captura['_dias_orfaos'])
        dias = set(dias_da_janela(ini, fim))

        periodos_por_dia = defaultdict(list)
        valores = defaultdict(Counter)

        # Resultado composto efetivamente utilizado no mensal.
        periodos = resultado.periodos + resultado.periodos_ft
        if len({id(p) for p in periodos}) != len(periodos):
            raise RuntimeError('periodo repetido no composto')

        for p in periodos:
            d = resultado.dia_da_jornada[id(p)]
            if d not in dias:
                raise RuntimeError('dia fora da competencia')

            periodos_por_dia[d].append(p)
            valores[d]['descontado_main_min'] += (
                p.intra_descontada + aceitos.get(id(p), 0.0)
            )
            valores[d]['indenizado_main_min'] += (
                p.minutos_intrajornada_indenizada
            )

        # Reconciliacao com a rubrica mensal efetiva.
        indenizado = sum(
            v['indenizado_main_min'] for v in valores.values()
        )
        if abs(
            round(indenizado / 60, 2)
            - float(retorno[cid].horas_intra_indenizada or 0)
        ) > 1e-6:
            raise RuntimeError('indenizacao nao reconciliada')

        # O85: usa EXATAMENTE o recorte do escritor.
        # app/ponto/services/fechamento.py:1065-1081
        if orfaos:
            r_orfa = captura['_r_orfa']
            for p in r_orfa.periodos + r_orfa.periodos_ft:
                d = timezone.localtime(p.entrada).date()
                if d not in orfaos:
                    continu

[truncado em 20000 de 31985 caracteres]

## 18/12 16:30 · sessao cf581e441221 · DIA-DA-BATIDA-JUIZ-UNICO · construtor · origem=Code

F7 construída na cópia, com os sítios 03 e 04 tratados e a dívida registrada reduzida de **36 para 34 J**. [Registro da catraca](ponto/tests/test_contract_no_batida_date.py:418).

O [r.md](/home/ronald/wt-codex-dia-da-batida-juiz-unico-161445/app/r.md:1) contém os casos R1–R9, o censo de leitores, os efeitos sobre escritas, o custo estimado das consultas e os sete mutantes exigidos para a verificação.

Os sete patches passaram por `git apply --check`. [r.md:132](r.md:132).

Execução Django, RED-CERTO e certificação pelo Code e opus permanecem **[nao verificado]**, conforme o brief.

## 18/12 16:30 · sessao bc22334da1cb · UI-SETAS-CLASSE · construtor · origem=Code

RESUMO: achado | proximo: certificar RED-CERTO, mutantes e smoke | onde: app/folha/tests/test_fechamento_para_folha.py:245

## Cura

- **D1.** O menu do Retrato recebe o recorte inicial e lê os seletores atuais no clique. Em Todas as empresas, abre a Folha sem parâmetros. `app/templates/folha/retrato_folha.html:28-29` `app/templates/base.html:345-356`
- **D2.** Atalho e menu do Fechamento usam o mesmo manipulador de clique e o mesmo formulário. `app/templates/ponto/fechamento.html:4,54,88` `app/templates/base.html:345-356`
- **D3.** Ano válido fora da lista passa a integrar as opções do seletor. `app/folha/views.py:99-105`
- **D4.** A troca dos seletores esvazia a prévia imediatamente. `hx-sync` cancela a requisição anterior e `hx-include` delimita os campos transmitidos. O formulário da prévia da Folha fica separado do formulário principal. `app/templates/folha/exportar.html:23-25,54` `app/templates/folha/index.html:86-125`

## RED esperado na BASE

Cada teste abaixo pertence a `folha.tests.test_fechamento_para_folha`. [nao verificado]

| Teste | Motivo esperado do RED | [nao verificado]
|---|---|
| `test_retrato_menu_le_recorte_inicial_e_trocas_htmx` | Menu perde o recorte do Retrato. `:245` |
| `test_atalho_e_menu_do_fechamento_leem_a_mesma_empresa_no_clique` | Atalho conserva E após selecionar F. `:296` |
| `test_ano_fora_da_lista_chega_do_fechamento_sem_substituicao` | Ano 2023 substituído por 2026. `:312` |
| `test_previa_some_na_troca_e_resposta_atrasada_nao_reaparece` | Formulário antigo permanece e resposta atrasada pode substituir a atual. `:324` |
| `test_previa_e_raiox_enviam_uma_vez_cada_seletor_com_previa_elegivel` | Campos ocultos da prévia duplicam parâmetros. `:381` |

As expectativas antigas para 2023 e 2028 foram atualizadas conforme D3. As demais asserções existentes foram preservadas. `app/folha/tests/test_fechamento_para_folha.py:172-192`

## LEI-AKITA

- **Origem:** `_seletores_folha` e formulários das telas. `app/folha/views.py:88-113`
- **Testemunha:** formulário atual do Fechamento ou Retrato. `app/templates/ponto/fechamento.html:54` `app/templates/folha/retrato_folha.html:36`
- **RED:** `folha.tests.test_fechamento_para_folha`.
- **Quem mais lê:** prévia, Raio-X e formulário do TXT. `app/folha/views.py:341-360,465-471,610` `app/templates/folha/index.html:34-38,87-135`
- **Juízes novos:** 0.
- **Padrão:** fonte única, mediante leitura do formulário. `app/templates/base.html:349-354`

A porta POST e as verificações de permissão conservam o código da base. `app/folha/views.py:117-162,341-360,480-492`

## Smoke de clique

1. Casca `base.html`: abrir Fechamento pelo menu, selecionar E em 11/2026 e clicar Folha/Exportação. Conferir o trio. `app/templates/base.html:153,259`
2. No Retrato, trocar para F, aguardar HTMX, avançar competência e repetir o clique; selecionar Todas e conferir o destino padrão. `app/templates/folha/retrato_folha.html:28-48`
3. Na tela anterior, trocar E por F sem Filtrar e conferir atalho e menu; repetir em 12/2023. `app/templates/ponto/fechamento.html:38-88`
4. Em Folha e Exportar, atrasar a resposta da prévia, trocar cada seletor e conferir a remoção do formulário antigo, o descarte da resposta atrasada e os parâmetros únicos. `app/templates/folha/exportar.html:23-54` `app/templates/folha/index.html:86-125`
5. Casca `base_app.html`: conferir sua navegação própria e repetir as rotas com sessão autorizada. As quatro telas estendem diretamente `base.html`. `app/core/context_processors.py:195-210` `app/templates/base_app.html:84-95` `app/templates/folha/index.html:1` `app/templates/folha/exportar.html:1` `app/templates/folha/retrato_folha.html:1` `app/templates/ponto/fechamento.html:1`

## Verificação pendente

As sondas foram construídas sobre o Chromium e o HTMX 1.9.10 do smoke existente, com entrega controlada dos fragmentos das views e inspeção do POST no DOM. `app/core/tests/test_smoke_chromium.py:75-125` `app/folha/tests/test_fechamento_para_folha.py:65-134,324-379`

Execução Django, RED, morte dos mutantes, navegador e smoke nas duas cascas [nao verificado].

Os cinco diffs passaram em `git apply --check`. A sintaxe Python passou na análise AST e `git diff --check` passou. [nao verificado]

## Mutantes

### nome: s13_retrato_sem_recorte

Remove o recorte inicial e a vinculação do menu ao formulário do Retrato.

```diff
diff --git a/app/templates/folha/retrato_folha.html b/app/templates/folha/retrato_folha.html
--- a/app/templates/folha/retrato_folha.html
+++ b/app/templates/folha/retrato_folha.html
@@ -25,8 +25,6 @@
 
   FORA DO MENU (MUDA 1 do aval da etapa 1): chega por link direto.
 {% endcomment %}
-{% block menu_folha_recorte %}{% if empresa and not todas %}?empresa={{ empresa.pk }}&amp;mes={{ mes }}&amp;ano={{ ano }}{% endif %}{% endblock %}
-{% block menu_folha_form %}retrato-form{% endblock %}
 {% block content %}
 <div class="hx-view-full">
   <h1 class="hx-title">Retrato da folha</h1>
```

### nome: s13_atalho_parado

Desvincula o atalho do formulário atual.

```diff
diff --git a/app/templates/ponto/fechamento.html b/app/templates/ponto/fechamento.html
--- a/app/templates/ponto/fechamento.html
+++ b/app/templates/ponto/fechamento.html
@@ -85,7 +85,7 @@
         <div style="background:white;border:1px solid #e2e8f0;border-radius:8px;padding:6px 10px;">
           <div style="font-size:10px;color:var(--hx-slate-500);text-transform:uppercase;letter-spacing:.05em;margin-bottom:5px;">Atalhos</div>
           <div style="display:flex;gap:6px;align-items:center;flex-wrap:wrap;">
-            <a href="{% url 'folha:exportar' %}?empresa={{ empresa_id|default:'' }}&mes={{ mes }}&ano={{ ano }}" data-folha-form="fc-filtro-competencia" class="hx-stat hx-atalho-fx" style="text-decoration:none;display:inline-flex;align-items:center;border-radius:999px;background:white;border:1px solid #e2e8f0;color:#1e40af;">Folha / Exportar</a>
+            <a href="{% url 'folha:exportar' %}?empresa={{ empresa_id|default:'' }}&mes={{ mes }}&ano={{ ano }}" class="hx-stat hx-atalho-fx" style="text-decoration:none;display:inline-flex;align-items:center;border-radius:999px;background:white;border:1px solid #e2e8f0;color:#1e40af;">Folha / Exportar</a>
             {% if empresa_id %}<a href="{% url 'folha:raiox_export' %}?empresa={{ empresa_id }}&mes={{ mes }}&ano={{ ano }}" class="hx-stat hx-atalho-fx" style="text-decoration:none;display:inline-flex;align-items:center;border-radius:999px;background:white;border:1px solid #e2e8f0;color:#1e40af;">Raio-X da competencia</a>{% endif %}
             {% if empresa_id %}{# CATALOGO-RELATORIOS fatia 1 (censo 26/09, secao D1): o card "Quem cobrar" foi aposentado por CORTE (cobranca por EXCECAO, ranking de % sai) e esta pilula e a porta que o DP de fato usa -- 0 hits no card em 8 dias, mas a pilula esta na tela de Fechamento. Ela passa a levar para a AUDITORIA DE ESPELHOS da mesma empresa. O parametro MUDA DE NOME de proposito: `ranking_furos` lia `?empresa=`, `furos_espelho` le `?empresa_id=` (relatorios/views.py, `f_empresa = request.GET.get('empresa_id')`) -- manter `empresa=` mandaria o admin para a tela SEM empresa, que devolve lista vazia, e vazio por parametro errado e ausencia de sinal lida como sinal bom. O rotulo fica "Quem cobrar": e o nome da PERGUNTA do DP, nao preferencia. #}<a href="{% url 'relatorios:furos_espelho' %}?empresa_id={{ empresa_id }}" class="hx-stat hx-atalho-fx" style="text-decoration:none;display:inline-flex;align-items:center;border-radius:999px;background:white;border:1px solid #e2e8f0;color:#1e40af;">Quem cobrar</a>{% endif %}
             <form method="post" action="{% url 'ponto:reavaliar_vazios' %}" style="display:inline;"
```

### nome: s13_ano_trocado_calado

Restaura a substituição pelo ano corrente.

```diff
diff --git a/app/folha/views.py b/app/folha/views.py
--- a/app/folha/views.py
+++ b/app/folha/views.py
@@ -102,7 +102,7 @@
         mes = mes_ou(request.GET.get('mes'), agora.month)
         ano = ano_ou(request.GET.get('ano'), agora.year)
         if ano not in anos:
-            anos = sorted([*anos, ano])
+            ano = agora.year
     return {
         'empresas': empresas,
         'empresa_selecionada': empresa_selecionada,
```

### nome: s13_previa_antiga_fica

Remove a invalidação imediata e o cancelamento da requisição anterior.

```diff
diff --git a/app/templates/folha/exportar.html b/app/templates/folha/exportar.html
--- a/app/templates/folha/exportar.html
+++ b/app/templates/folha/exportar.html
@@ -21,8 +21,7 @@
 
   <div>
     <div class="card" style="padding:1.5rem;display:grid;gap:1rem;"
-         hx-include="#sel-empresa,#sel-mes,#sel-ano" hx-sync="#preview-box:replace"
-         hx-on:change="document.getElementById('preview-box').replaceChildren()">
+         hx-include="#sel-empresa,#sel-mes,#sel-ano">
       <div>
         <label>Empresa *</label>
         <select name="empresa" id="sel-empresa" required hx-get="{% url 'folha:preview_exportacao' %}" hx-target="#preview-box" hx-trigger="change{% if empresa_selecionada %}, load{% endif %}" class="w-full">
diff --git a/app/templates/folha/index.html b/app/templates/folha/index.html
--- a/app/templates/folha/index.html
+++ b/app/templates/folha/index.html
@@ -87,9 +87,7 @@
     <form method="post" action="{% url 'folha:gerar_txt' %}">
       {% csrf_token %}
 
-      <div style="display:grid;grid-template-columns:2fr 1fr 1fr auto;gap:10px;align-items:end;"
-           hx-sync="#preview-exportacao:replace"
-           hx-on:change="document.getElementById('preview-exportacao').replaceChildren()">
+      <div style="display:grid;grid-template-columns:2fr 1fr 1fr auto;gap:10px;align-items:end;">
         <div>
           <label style="font-size:11px;font-weight:600;color:#64748b;display:block;margin-bottom:4px;">Empresa *</label>
           <select name="empresa" id="sel-empresa" required style="width:100%;padding:7px 10px;border:1px solid #e2e8f0;border-radius:8px;font-size:13px;"
```

### nome: s13_campo_duplicado

Restaura a inclusão global por nome, alcançando também os campos ocultos.

```diff
diff --git a/app/templates/folha/exportar.html b/app/templates/folha/exportar.html
--- a/app/templates/folha/exportar.html
+++ b/app/templates/folha/exportar.html
@@ -21,7 +21,7 @@
 
   <div>
     <div class="card" style="padding:1.5rem;display:grid;gap:1rem;"
-         hx-include="#sel-empresa,#sel-mes,#sel-ano" hx-sync="#preview-box:replace"
+         hx-include="[name='empresa'],[name='mes'],[name='ano']" hx-sync="#preview-box:replace"
          hx-on:change="document.getElementById('preview-box').replaceChildren()">
       <div>
         <label>Empresa *</label>
@@ -51,7 +51,7 @@
         </div>
       </div>
     </div>
-    <button type="button" class="hx-btn" style="font-size:11px;padding:3px 10px;margin:6px 0;" hx-get="{% url 'folha:raiox_export' %}" hx-include="#sel-empresa,#sel-mes,#sel-ano" hx-target="#raiox-box" hx-swap="innerHTML">🔎 Raio-X da competência</button><div id="raiox-box"></div>
+    <button type="button" class="hx-btn" style="font-size:11px;padding:3px 10px;margin:6px 0;" hx-get="{% url 'folha:raiox_export' %}" hx-include="[name='empresa'],[name='mes'],[name='ano']" hx-target="#raiox-box" hx-swap="innerHTML">🔎 Raio-X da competência</button><div id="raiox-box"></div>
   <div id="preview-box" style="margin-top:1rem;">
       <div style="font-size:12px;color:#6b7280;padding:8px;">Selecione empresa, mes e ano para ver quem entra e quem fica de fora antes de gerar. Competência = mês em que o período de apuração FECHA (corte 21: 21/06→20/07 = competência 07). O TXT sai carimbado com este mês.</div>
     </div>
```

## 18/12 16:29 · sessao bdcf289e4069 · - · - · origem=Ronald (tmux)

### B — Casos e controles

Valores em minutos, condicionados a pares fechados nas janelas indicadas e à ausência de outra restrição geométrica.

| Nº | Sai | Indeniza | Pergunta | Trabalhado | Fundamento |
|---:|---:|---:|---|---:|---|
| 1 | 60 | 0 | Não, B1 | 480 | x₃, CONFERE (b), INTERVALO-LEIS (1) |
| 2 | 60 | 0 | Não, B1 | 480 | Mesmo fundamento, flag adiada |
| 3 | 20 | 40 | Não | 520 | LEIS.md:80 |
| 4 | 20 | 10 | Não | 520 | LEIS.md:80, declaração válida |
| 5 | 50 | 10 | Não | 490 | LEIS.md:80, sem tolerância |
| 6 | 0 | 0 | Conforme ata | 180 | CORTES.md:708 |
| 7 | 0 | 0 | Não | 240 | CORTES.md:708 |
| 8 | 60 | 0 | Não | 240 | CORTES.md:708 |
| 9 | 0 enquanto pendente | 60 enquanto sem resposta válida | Sim | 540 | x₃, CONFERE (b), CORTES.md:449. Resposta validada registra o intervalo |
| 10 | 60 | 0 | Não, B1 | 660 | x₃, CONFERE (b), L-032. Noturno 360 na janela 22–05, sem prorrogação |
| 11 | 20 | 0 | Não | Bruto−20 | LEIS.md:81. Cadastro SDF reconhecido é condição; existência real [nao verificado] |
| 12 | 30 | 30 | Não | 480 | LEIS.md:154, indenização 0/0/30 |
| 13 | 0 | 60 | Conforme ata | Bruto | x₃, CONFERE, piso. Marca subpiso difere de B1 sem marcas |
| 14 | Conforme evidência | 60−gozo se batida a menor | Pendência cadastral | [nao verificado] | PROMPTS.md:3744-3759. Sem batidas B1 segue desconto cadastral alcançado e I0 |

Controles x₄:

- **15 / D12:** 60 descontados, I0, B1 sem pergunta, T480. A classificação negativa da L-084 permanece reutilizável, inclusive exatamente 180 e somente uma ponta distante. LEIS.md:118, motor_calculo_v2.py:2186-2201.
- **16 / D13:** pontas 300/200, L-084 positiva. Bruto 290 nos quatro pares, desconto adicional zero nesses pares. Indenização pelos vãos [nao verificado]. Pontualidade rateada 51,82/138,18 se preservada a seleção de blocos da fixture. x₄ D13.
- **17 / D14:** pontas 480/600, L-084 positiva. Preserva legado 0/60/T420, HE0, pergunta [nao verificado]. x₄ D14.
- **18 / D15:** D tem pontas 420/360, L-084 positiva. D+1 tem 60/60, L-084 negativa. Segundo par conserva 420 dentro da janela e 60 fora. Os 420 trabalhados, 900 totais e HE360 são o controle legado x₄. Com julgamento da pré-assinalação da segunda jornada descrita, pausa 08–09 alcançada desconta 60 e o segundo par resulta em 360 líquidos, I0. A atribuição e HE integrais da fixture estão [nao verificado]. x₄ D15, x₃ CONFERE e 1145.
- **19 / D16:** primeira ata tem pontas 300/210, L-084 positiva. Segunda tem 60/0, negativa. Par 04–08, bruto 240. Cadastro da pausa, líquido e pergunta [nao verificado]. Arquivo da fixture da candidata ausente nesta cópia. x₄ D16.
- **20 / D17:** pontas 400/570, L-084 positiva. Preservar v2 T330, desconto0, I0. Releitura independente T300/desconto30/I0 permanece esmeril O280. x₄ D17; BACKLOG.md:1762,1770.
- **21:** vermelho quantitativo confirmado pelo anexo x₄ §1. Main desconta0, I120, T480, limite480 e HE0. Regra exige desconto30, I0, T450, limite360, HE90. 60 permanecem fora da janela. Horários completos, pergunta e classificação pelas pontas [nao verificado].

**col1023:** em 06/11, E10/S18:20 dá 500 brutos, pausa 18–19 alcançada em 20 minutos. O aval DOIS item 2 informa fim cadastral 18:20, logo a distância da ponta de saída é zero se esse é o cadastro do dia. A condição de duas pontas >180 é falsa, independentemente da entrada. Desconta20/I0/T480. Marco de entrada [nao verificado]. Para 12/11 não há horários suficientes para calcular nenhuma ponta. Ambos têm HE e pendente esperados iguais à main (0), por x₃ 1145 item 1. A classificação individual de 12/11 [nao verificado]. RELATO.md:6435,7722 contém somente registro agregado anterior de HE da competência.

### Testes pertinentes [nao verificado]

- `test_o280_bateria_da_lei.py:2086-2111` F7c está marcado `expectedFailure`. O mesmo dia descrito de 330 brutos com 60 gozados resulta em T330 no 12x36 e exige T270. O Comercial já exige T270 em :2055-2084. A guarda de 360 é a causa.
- `test_intervalo_universal.py:53-65` cobra I60 para True e False sem pausa batida. Inverte para I0 e desconto60 sob pré-assinalação válida.
- `test_intra_tolerancia.py:34-37` cobra I0 para gozo59. Inverte para I1.
- `test_noturno_desconta_intervalo.py:57-62` cobra 420 noturnos sem batida, quando pausa fixa alcançada deve descontar 60. O controle comercial :154-167 não declara pausa fixa e deve respeitar o aval que conserva a base da duração.
- `test_e3_metade_intervalo_cadastrado.py:156-180` selo de flag permanece porque adiada. :181-202 migra a prova do leitor nominal e piso para a autoridade.
- `test_juiz_batida.py:81-103` antigo caso de uma ponta exige nominal descontado; distinguir nominal diagnosticado do valor financeiro e testar tanto resposta validada quanto ausente/recusada.
- `test_intervalo_ausente.py:25-30` mede lâmpadas apagadas. Preservar diagnóstico físico e testar silêncio da cobrança B1.
- `test_intra_suprimida_art71.py:33-41` e `test_horas_trabalhadas.py:28-36` têm escala `None`, preservando o controle legado.
- `test_pausa_zero_guarda_le_o_mesmo.py:176-181` livre sem duração explícita; criar controle de duração positiva superior a 240, preservando caso de nominal ausente.
- `test_bob_dia_pago_se_contradiz.py:236-245` já exemplifica idempotência e independência do previsto. `test_pausa_zero_guarda_le_o_mesmo.py:190-199` exemplifica chamadas sucessivas nos mesmos objetos.

Execução dos testes e dados de frota [nao verificado]. Nenhum arquivo foi alterado. [nao verificado]

_4354 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
