# CODEX-ESTADO

> Ultima resposta processada: **12/12/2026 15:02** · publicado em **12/12/2026 15:05** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 12/12 15:02 · sessao 83a43b93afc8 · PERGUNTA-DUPLICATA-1110 · leitura · origem=Code

RESUMO: vermelho | proximo: medir D8, colabs, dias e pendentes do app | onde: app/chamados/services/fio.py:1626

## 1. Já faz?

**A D8 ainda falha na cópia.** `grupos_de_colisao()` encontra o par BATIDA COM/SEM e usa o fecho do fato, que consulta o juiz do dia do turno. `canonica_do_grupo()` prefere resposta e depois menor PK, então pode eleger a SEM. Mesmo quando a COM vence, `plano_de_retratacao()` põe a SEM em `sem_episodio_intocada`. A porta grava apenas as linhas em `retrata`. [fio.py:2447](/home/ronald/codex_ws/f6b306adc647f089622df62eaee818a5cba07670/app/chamados/services/fio.py:2447) [fio.py:1971](/home/ronald/codex_ws/f6b306adc647f089622df62eaee818a5cba07670/app/chamados/services/fio.py:1971) [fio.py:1553](/home/ronald/codex_ws/f6b306adc647f089622df62eaee818a5cba07670/app/chamados/services/fio.py:1553) [fio.py:1626](/home/ronald/codex_ws/f6b306adc647f089622df62eaee818a5cba07670/app/chamados/services/fio.py:1626) [fio.py:1842](/home/ronald/codex_ws/f6b306adc647f089622df62eaee818a5cba07670/app/chamados/services/fio.py:1842)

A E1 (`a8a692f55`) entregou a identidade e a porta. A E4d (`bd8973793`, re-pouso de 29/11) entregou o contrato de projeção. A RAZAO (`c45e9d33a`) classifica sobras e trata o turno aberto descontada a sobra. FIO-DUP trata a guarda do pai, e E4C-F5-82 elege a disputa do chamado. A preferência D8 segue pendente no eleitor e no plano. `app/docs/BACKLOG.md:2528`, `app/docs/BACKLOG.md:837`, `app/docs/RELATO.md:1753`, `app/docs/CORTES.md:659`, `app/chamados/models.py:731`, `app/docs/PROMPTS.md:3435`, `app/chamados/services/fio.py:1553`, `app/chamados/services/fio.py:1626`

A leitura é da cópia fornecida. Ela veio sem `.git`, então a confirmação independente do hash e da ancestralidade dos pousos fica [nao verificado].

## 2. Quanto afeta?

**Medido em 10/11, às 15:0x:** 486 grupos e 848 perguntas excedentes em disputas abertas. O `x_previo_2.md` atribui a medida à chave `(disputa_id, data_evento, motivo)`, citando `/tmp/par2.py:4` e `/tmp/par2.py:17`. O script original está [nao verificado]. O número atual de casos D8, os colabs e dias atingidos, a inflação dos contadores e dinheiro errado já exportado estão [nao verificado]. `x_backlog.txt:2671`, `app/docs/BACKLOG.md:2652`, `app/docs/PROMPTS.md:2052`, `CLAUDE.md:225`

**Menor sonda de leitura**, descrita para uma única transação `REPEATABLE READ READ ONLY`. Execução [nao verificado]. `app/docs/LEIS.md:61`, `app/chamados/services/fio.py:2447`

1. **Denominador.** Chamar `chamados.services.fio.grupos_de_colisao()` uma vez, sem argumentos. Contar grupos e `Σ(n−1)` para `n > 1`, no retorno inteiro e entre os membros com `disputa.fechada_em is None`. Aplicar o recorte de abertas depois do fecho. O agrupador exclui conversa e vias fora do fato, exige membro da chave no horizonte de **21/09/2026** e pode trazer vizinhos anteriores pelo fecho. `app/chamados/services/fio.py:1924`, `app/chamados/services/fio.py:2447`, `app/chamados/services/fio.py:2503`, `app/chamados/models.py:1931`, `app/chamados/models.py:2920`
2. **Classe D8.** Nos grupos BATIDA, usar o fecho retornado e exigir um único `batida_origem_id` distinto, dia válido por `dia_do_turno_da_linha(COM)` e prova positiva de que a SEM alcança esse mesmo dia pela ponte existente, `_dias_alcancados_sem_dia`. Dia gravado sozinho, batida retratada, origem sem dia, ponte ambígua e episódios distintos ficam fora. Contar **grupos provados, PKs SEM, colabs distintos, dias do turno e colab-dias distintos**. Sinalizar mérito com `merito_perdedor()` usando uma COM como referência. Para estimar o acervo elegível a escrita, usar `q_do_horizonte()` na SEM e os vetos do backfill por grupo para competência exportada ou indeterminada. `app/chamados/services/fio.py:1567`, `app/chamados/services/fio.py:2049`, `app/chamados/services/fio.py:2131`, `app/chamados/services/fio.py:2205`, `app/chamados/services/fio.py:2289`, `app/chamados/management/commands/backfill_decisoes_pergunta.py:275`, `app/chamados/management/commands/backfill_decisoes_pergunta.py:389`
3. **Contador e idade.** Por colab afetado, cruzar os PKs SEM com `consulta_do_app(colab, agora=t)['pendentes']`. A interseção mede quantas SEM entram **hoje** na contagem que alimenta o badge. O delta após a cura está [nao verificado]. Para idade, publicar dias desde o **fato** pelo juiz e tempo desde a **abertura da disputa**. Pelo O326, a idade exata da pergunta fica [nao verificado]. `app/chamados/services/pergunta_no_app.py:70`, `app/chamados/services/pergunta_no_app.py:112`, `app/chamados/services/pergunta_no_app.py:134`, `app/chamados/models.py:1930`, `app/docs/BACKLOG.md:1846`

## 3. Cabe na origem?

O nascimento já procura e reutiliza a canônica do fato. O episódio é inferido naquele ato, e o contexto da disputa pode mudar com a próxima batida. Uma validação cadastral, portanto, não resolve as duas linhas já gravadas. **Se a sonda der menos de 10 colabs e confirmar ausência de dinheiro errado já exportado, cabe uma lista simples ao DP com os pares provados.** `app/chamados/models.py:3441`, `app/chamados/models.py:3455`, `app/chamados/models.py:4231`, `CLAUDE.md:167`, `CLAUDE.md:225`

Para aplicar D8 automaticamente, o menor ponto é o par **eleição + plano** em `fio.py`, usando o fecho existente e o escritor `retratar_para_canonica()` → `retratar_duplicata()` → `carimbar_identidade()`. Uma linha só no escritor deixaria os leitores da eleição escolhendo a SEM e o plano barrando a saída. `app/chamados/services/fio.py:1553`, `app/chamados/services/fio.py:1591`, `app/chamados/services/fio.py:1821`, `app/chamados/services/fio.py:1861`, `app/chamados/models.py:3783`

## 4. Se a medida justificar a obra

**Origem e RED mínimo.** Persistir COM sem resposta e SEM respondida, com o mesmo fato provado. Pela porta real de acervo, exigir que a COM fique, que a SEM saia como `duplicata` com o PK da COM na trilha, que a resposta permaneça e que repetir o ato produza zero novas retratações. O teste atual já monta o fecho COM/SEM e espera `sem_episodio_intocada`. Controles do dossiê: duas SEM, dois episódios, motivo diferente e falta de prova ficam como estão. No caso respondido sem veredito, verificar a guarda O168 do pai, pois `sem_veredito_entre` deixa de contar uma linha materializada. Para mérito formal, provar também que a decisão segue efetiva no C6. `app/chamados/tests/test_e1_v15c.py:84`, `app/chamados/tests/test_e1_v9.py:232`, `app/chamados/services/fio.py:1852`, `app/chamados/management/commands/backfill_decisoes_pergunta.py:365`, `app/chamados/models.py:2067`, `app/ponto/supra_juiz.py:723`, `app/docs/BACKLOG.md:2652`, `app/docs/RELATO.md:2074`

**Censo fechado da decisão e da porta**, em código de produção. São **19 leituras e 4 delegações de escrita**. Os sítios estão abaixo.

| Arquivo | Sítios |
|---|---|
| `app/chamados/services/fio.py` | Leituras `:1285`, `:1296`, `:1842`, `:2355`, `:2679`, `:2682`. Escrita na datação, na porta e na migração `:1232`, `:1843`, `:2704`. |
| `app/chamados/models.py` e `app/chamados/services/declaracao_texto.py` | Nascimento pelo alias `_canonica` em `models.py:3455`. Reuso e seleção em `declaracao_texto.py:255`, `:277`. |
| `app/chamados/management/commands/backfill_decisoes_pergunta.py` | Leituras `:306`, `:320`, `:427`, `:430`, `:519`, `:542`, `:546`. Escrita e evento de acervo `:365`, `:366`. |
| `app/chamados/management/commands/dedup_perguntas_fato.py` | Leituras `:59`, `:77`, `:82`. O `--apply` encaminha ao backfill em `:105`. |

O único escritor de `VIA_DUPLICATA` é `retratar_duplicata`. A via irmã `VIA_MOTIVO_RETRATADO` é gravada por `remover_motivo`, com entradas pelos dois signals e pelo reconciliador CSF. Os leitores a conferir no RED são domínio e índices, C6 e sua face SQL, guarda do pai, tarefa e contador do app, e o ramo do cartório que reconhece todas duplicatas. `app/chamados/services/fio.py:1861`, `app/chamados/models.py:2494`, `app/colaboradores/signals.py:77`, `app/escala/signals.py:174`, `app/chamados/reconciliador.py:636`, `app/chamados/models.py:3253`, `app/chamados/models.py:4264`, `app/chamados/models.py:4091`, `app/chamados/juizes.py:1630`, `app/chamados/models.py:2067`, `app/chamados/services/tarefa_do_dia.py:274`, `app/chamados/services/pergunta_no_app.py:134`, `app/ponto/services/cartorio.py:1965`

**Arquivos candidatos e cruzamentos.** O núcleo mínimo é `services/fio.py` e o RED em `test_e1_v15c.py`. Para mérito, o ponto de efeito é `chamados/juizes.py` pelo C6. `chamados/models.py` entra se o RED da guarda ou da trilha exigir ajuste na porta. O `x_proximo.md` registra o cruzamento antigo em `models.py` com DIA e RAZAO. A cópia registra a DIA **c25 como pousada em 10/12, `1bed50241`**, em divergência com o enunciado, e deixa DIA-CHAO-S148-APP em linha própria. A DIA também tinha `chamados/juizes.py` no diff registrado. `cartorio.py`, motor, `turnos.py` e `fechamento.py` ficam fora do escopo candidato, portanto sem cruzamento proposto nesses arquivos com DIA, PAR, FOLHA ou PREVISTO-ZERADO. Diff das worktrees atuais [nao verificado]. `app/chamados/services/fio.py:1591`, `app/chamados/tests/test_e1_v15c.py:84`, `app/chamados/juizes.py:1613`, `app/chamados/models.py:3783`, `app/docs/RELATO.md:214`, `app/docs/RELATO.md:3284`, `app/docs/BACKLOG.md:1913`, `app/docs/BACKLOG.md:1914`, `app/docs/BACKLOG.md:2150`, `app/docs/BACKLOG.md:1521`, `app/docs/RELATO.md:33`

## 5. Pergunta de lei?

**Zero novas.** A pergunta antiga era como manter efetivo o mérito formal da SEM depois de sua saída. A D8 escolhe a linha que fica e exige trilha. O E1-V9 preserva o mérito vetando a retratação. O168 rege a resposta sem veredito, e L-130 define resposta. Cada uma deixava em aberto o efeito do mérito já decidido após a saída. O **DESENHO-SEIS-0312-1750 (4)** respondeu em 03/12 que a decisão administrativa segue efetiva pelo C6. Fazer o código cumprir esse efeito é definição técnica. `app/docs/BACKLOG.md:2652`, `app/chamados/services/fio.py:1567`, `app/docs/BACKLOG.md:1606`, `app/docs/LEIS.md:151`, `app/docs/PROMPTS.md:3028`, `app/docs/PROMPTS.md:3435`, `app/docs/RELATO.md:2074`

**MEDIR ANTES** | A D8 falha no código e a medida de 10/11 ainda não dá os colabs, dias e pendentes da classe exigidos para decidir a entrada. `app/chamados/services/fio.py:1626`, `app/docs/BACKLOG.md:2652`, `CLAUDE.md:225`

## 12/12 15:02 · sessao 1d82d8b3890d · NASCE-EM-ENTREGUE · leitura · origem=Code

RESUMO: achado | proximo: medir colabs e dias de limbo no repasse | onde: app/chamados/services/disputa_emissao.py:1181

**1. Já faz? Em parte.** A F1C4-3-EMISSORES, no ar desde 31/10, resolveu a via da célula. `perguntar_pela_celula` chama `limbo_vai_a_pauta` e envia à Pauta DP o dia com `trabalha=None`, motivo devido e TXT vigente. O trabalho confirmado segue pela emissão de pergunta. `app/docs/BACKLOG.md:1090` · `app/chamados/services/fabrica_da_celula.py:199–231`

A ATELA cobriu o ramo próprio de `batida_sem_par`. O cartório preserva a lavra na entregue, e o repasse exige o marco lavrado e veta esse ramo quando K6 confirma a entrega. O pouso em 11/12, `effbd15e4`, veio no enunciado. A confirmação pelo histórico Git fica [nao verificado]. `app/ponto/services/cartorio.py:1648–1655` · `app/chamados/services/disputa_emissao.py:1107–1126`

**O desvio ainda existe no código.** O cartório pode chamar `_abrir_chamado`, que repassa os órfãos antes da fábrica pós-lavra. No ramo `intervalo_ausente`, o repasse usa o dia e o marco do contexto e chega a `PerguntaDisputa.abrir` após as guardas de cobertura e dedup, sem consultar `limbo_vai_a_pauta`. Os ramos nominais de ata, batida-origem e fallback também contornam essa decisão. Uma pergunta gravada nessa ordem pode retirar o próprio motivo da lista da fábrica. `app/ponto/services/cartorio.py:1155–1174,2149–2155` · `app/ponto/management/commands/detectar_ausencias.py:799–818` · `app/chamados/services/disputa_emissao.py:841–866,1175–1298` · `app/chamados/services/fabrica_da_celula.py:145–157,207–218`

**2. Quanto afeta?**

| Data | O que foi medido |
|---|---|
| **17/11, 18h0x** | **1.845 de 13.909** perguntas de fato com trilha em 30 dias estavam em competência entregue **na consulta**. Dessas, 1.804 tinham ator `sistema:processar_cartorio`. `x_backlog.txt:2901` · `app/docs/BACKLOG.md:2878` |
| **06/12, 13h12, colheita** | **32 de 12.934** nasceram em competência entregue pela reconstrução da sonda. Foram 11 com guarda e 21 sem guarda, 20 de `usuarios` e 12 de `sistema:vigia_de_hora`. Uma conversa saiu da matriz. `app/docs/RELATO.md:500,542` · `x_proximo.md:1–2` · `sonda/anexos:4–15` |

A trilha grava dia, motivo e identificadores, e o ator informa o contexto da emissão. Quantos dos 32 eram limbo no ato, qual ramo os gravou, quantos colabs e dias distintos foram afetados e se houve dinheiro errado já exportado ficam [nao verificado]. A primeira medida usa o estado da entrega na consulta. A segunda cruza `criado_em` com `ExportacaoDominio.gerado_em` e a invalidação, usando a empresa e o corte disponíveis no cadastro. `app/chamados/models.py:3546–3564` · `app/core/observ.py:112–152` · `app/folha/models.py:75–102` · `x_previo_1.md:49–55`

**Menor sonda hoje.** Em `juliani`, fazer uma passagem de leitura pelos chamados vivos elegíveis ao repasse, com dia do fato nos últimos 30 dias. Usar o dia e o motivo do ramo, confirmar o motivo devido com `motivos_a_perguntar` e chamar **`limbo_vai_a_pauta(cel, [motivo], memo=...)`**, que usa `competencia_do_dia_entregue` e K6 reais. Contar **colabs distintos, pares colab-dia e triplas colab-dia-motivo**. Contar à parte as triplas com Pauta já registrada. Excluir conversas, declarações, `batida_sem_par` da ATELA, motivos já satisfeitos ou inexigíveis, sem adesão e dias cujo destino é CADASTRO ou lista do admin. Contabilizar separadamente casos sem dia, célula ou empresa recuperável. Isso mede o estoque elegível no retrato atual. A incidência no nascimento permanece [nao verificado] quando falta a ata daquele instante. `app/chamados/services/disputa_emissao.py:737–814,1107–1126,1175–1298` · `app/chamados/services/fabrica_da_celula.py:92–157,199–245,251–267` · `app/chamados/services/vigia_fio.py:839–861`

**3. Cabe na origem?** Para dia passado sem turno previsto, já cabe em CADASTRO, uma pendência por colaborador. Para limbo com motivo devido, a origem é a decisão de destino no repasse. Reusar ali `limbo_vai_a_pauta` e `pauta_dp_do_limbo_exportado` antes de abrir pai, pergunta ou push atende ao corte. Uma linha no INSERT chegaria depois da abertura do pai e atingiria também as declarações que usam a mesma porta. O aviso simples pode mostrar o destino já cumprido no retorno de `cobrar_dia`. `CLAUDE.md:167–171` · `app/docs/PROMPTS.md:2004` · `app/chamados/services/fabrica_da_celula.py:199–218,268–285,317–373` · `app/chamados/services/disputa_emissao.py:1138–1166,1334–1336` · `app/chamados/services/declaracao_texto.py:404,702` · `app/chamados/services/cobrar_dia.py:45–62`

**4. Se passar pela entrada da obra**

- **Origem e RED mínimo.** Exercitar o repasse real com órfão nominal de intervalo, célula de limbo, marco vencido e devido, TXT vigente da empresa e nenhuma pergunta anterior. Ao fim do ato, exigir uma Pauta DP com dia e motivo, zero pergunta e zero push de questionário pelo motivo. Repetir o ato e exigir uma única Pauta. Usar a mesma montagem em aberta e com `trabalha=True` como controles. A cópia tem esses controles na via da fábrica. A execução do RED pelo repasse fica [nao verificado]. `app/chamados/services/disputa_emissao.py:1175–1196,1334–1336` · `app/chamados/tests/test_f1c4_3_emissores.py:157–225`
- **Escritores da decisão.** A fábrica já encaminha pela porta `pautas.services.escrever`. O repasse tem complemento na disputa existente, intervalo, ata, batida-origem, fallback e a chamada final a `perguntar_entradas_pendentes`, que volta ao gerador genérico. Na porta de identidade há quatro chamadas de fato e três de conversa. Elas convergem em `_nascer`, cujo INSERT emite a trilha. As entradas diretas do gerador e as declarações precisam conservar o destino próprio de cada ato. `app/chamados/services/fabrica_da_celula.py:268–285` · `app/chamados/services/disputa_emissao.py:258–299,449–460,855,1084–1104,1175–1315,1416` · `app/chamados/services/declaracao_texto.py:404,702` · `app/chamados/services/acoes_disputa.py:272` · `app/chamados/models.py:3305–3354,3546–3564`
- **Leitores da decisão.** `motivos_que_o_evento_deixou` já reconhece a Pauta e seu dedup. `contador_fio_mudo` lê os motivos antes do desvio. `pergunta_no_app.retencao` pode devolver `fabrica_nao_rodou` e alimentar tanto o avulso quanto o fallback manual. A API e a tarefa do dia consomem a projeção da pergunta. A aba DP e a mensageria consomem a Pauta. A auditoria lê a trilha. `app/chamados/services/fabrica_da_celula.py:234–265` · `app/chamados/management/commands/disparar_perguntas_competencia.py:110–119,181–191` · `app/chamados/services/pergunta_no_app.py:164–196,274–294` · `app/chamados/services/cobrar_dia.py:45–53` · `app/api/views.py:989,2485` · `app/chamados/services/tarefa_do_dia.py:667–688` · `app/pautas/views.py:29–48` · `app/api/views_mensageria.py:1329–1345` · `app/core/views.py:701–727`
- **Arquivos e cruzamentos.** O recorte proposto toca `disputa_emissao.py`, `pergunta_no_app.py`, `disparar_perguntas_competencia.py` e o teste do repasse. `fabrica_da_celula.py` fornece as portas existentes. Entre os cruzamentos pedidos, `cartorio.py` e `chamados/juizes.py` são dependências da DIA-DA-BATIDA-JUIZ-UNICO, motor e `turnos.py` são dependências da PAR-PELO-TURNO, e `fechamento.py` é comum a FOLHA e PREVISTO-ZERADO. Esses arquivos ficam fora do recorte proposto. A interseção efetiva com diffs em voo está [nao verificado]. `app/chamados/services/disputa_emissao.py:1046–1062` · `app/chamados/services/fabrica_da_celula.py:223–285` · `app/docs/BACKLOG.md:1521,1913,2150,2719` · `app/docs/RELATO.md:33,1126,1592`

**5. Perguntas de lei em aberto: 0.** L-050/O44 dá a regra geral sem fronteira de exportação. F1C4-3-EMISSORES resolve o destino específico do limbo. L-061, L-088 e o corte da ATELA definem a fonte e a cobrança do sem-par. LEI-PASSADO-SEM-MARCOS resolve o cadastro. L-092 e L-113 × DINHEIRO 2 tratam do gravado, e RESPOSTAS-1711-1750 põe o nascimento fora da cerca B2. Identificar o ramo e contar pessoas e dias são questões de prova. `app/docs/LEIS.md:91,95,120,125,155–156` · `app/docs/PROMPTS.md:1719,1727,2004,2489,3578` · `app/chamados/services/fabrica_da_celula.py:210–231`

**MEDIR ANTES** — o repasse ainda contorna o destino do limbo, e os 32 nascimentos medidos não demonstram os colabs e dias afetados que a ENTRADA-DE-OBRA exige. `app/chamados/services/disputa_emissao.py:1175–1196` · `app/docs/RELATO.md:500` · `CLAUDE.md:225–230`

## 12/12 15:02 · sessao 8463e2db661c · DIA-DA-BATIDA-JUIZ-UNICO · construtor · origem=Code

Corrigi a fixture. O hash manual incluía a batida de adesão de 27/10, fora da janela de 19 a 21/11 usada pelo cartório. [r.md](/home/ronald/wt-codex-dia-da-batida-juiz-unico-175937/app/r.md:5)

O teste agora usa a impressão gravada pelo próprio cartório na primeira passada, que exige uma chamada a `classificar_dia`. A segunda usa a mesma célula e os mesmos insumos e exige `(pulados, julgadas) = (1, 0)` sem chamar o classificador. [Teste](/home/ronald/wt-codex-dia-da-batida-juiz-unico-175937/app/ponto/tests/test_dia_da_batida_resto35a8.py:733) [nao verificado]

O mutante 02 remove o pulo anterior à classificação. A falha esperada é em `assert_not_called()`. A sintaxe foi conferida por AST. Recorte, RED e morte do mutante [nao verificado]. [RED-CERTO](/home/ronald/wt-codex-dia-da-batida-juiz-unico-175937/app/r.md:9)

## 12/12 15:01 · sessao 90c4cf217c60 · - · - · origem=Ronald (tmux)

**A D8 ainda falha na cópia.** `canonica_do_grupo` dá preferência à respondida e desempata por PK. `plano_de_retratacao` impede a saída quando qualquer lado é BATIDA SEM episódio. Um teste já confirma que a SEM fica intocada mesmo dentro do fecho com a COM. A cura candidata é a eleição e o plano em `fio.py`, com prova positiva de pertencimento ao mesmo fato e dia válido do juiz. `app/chamados/services/fio.py:1553–1564`, `:1616–1629`, `:1971–1996`, `:2289–2300`, `app/chamados/tests/test_e1_v15c.py:75–88`.

**Censo da decisão e da porta confirmado em 23 sítios de produção, 19 consultas e 4 delegações de escrita.**

| Arquivo | Sítios |
|---|---|
| `app/chamados/services/fio.py` | Consulta `:1285`, `:1296`, `:1842`, `:2355`, `:2679`, `:2682`. Delega `:1232`, `:1843`, `:2704`. |
| `app/chamados/models.py` | Consulta `:3455` pelo alias `_canonica`. |
| `app/chamados/services/declaracao_texto.py` | Consulta `:255`, `:277`. |
| `app/chamados/management/commands/dedup_perguntas_fato.py` | Consulta `:59`, `:77`, `:82`. Apply encaminha ao backfill em `:105–106`. |
| `app/chamados/management/commands/backfill_decisoes_pergunta.py` | Consulta `:306`, `:320`, `:427`, `:430`, `:519`, `:542`, `:546`. Delega `:365`. |

`retratar_duplicata` é o ponto que carimba `VIA_DUPLICATA`, chama `carimbar_identidade` e põe a canônica em `recusa_motivo`. No acervo, há ainda o evento com a via anterior. A via irmã `VIA_MOTIVO_RETRATADO` tem um escritor `remover_motivo`, agora com **três** gatilhos: dois signals e o reconciliador CSF por ocorrência. `app/chamados/services/fio.py:1843–1864`, `app/chamados/models.py:3783–3816`, `:2428–2441`, `:2487–2497`, `app/chamados/management/commands/backfill_decisoes_pergunta.py:364–370`, `app/colaboradores/signals.py:77`, `app/escala/signals.py:174`, `app/chamados/reconciliador.py:636`.

C6 exclui a duplicata carimbada. O RED da SEM respondida deve preservar O168, pois `sem_veredito_entre` deixa de devolver a linha materializada e o gate do pai usa esse predicado. O cartório também lê a resposta composta antes de tratar um fio só de duplicatas. `app/chamados/juizes.py:1630`, `app/chamados/models.py:2067–2074`, `:731–746`, `app/ponto/supra_juiz.py:723–730`, `app/ponto/services/cartorio.py:1950–1966`.

**A pergunta de mérito do dossiê já foi respondida.** DESENHO-SEIS-0312-1750 item 4 manda o mérito administrativo continuar efetivo no C6 após a saída da SEM. O veto atual continua sendo evidência de implementação pendente. `app/docs/PROMPTS.md:3435`, `app/docs/RELATO.md:2074`, `app/chamados/services/fio.py:1567–1576`, `:1620–1627`.

**A cópia contradiz o dado de DIA ainda em voo.** Documenta pouso c25 em 10/12 no merge `1bed50241`, e a função do juiz consta na fonte. A sobreposição histórica com `models.py` está no relato. O diretório não tem metadados Git para conferir ancestralidade [nao verificado]. `app/docs/BACKLOG.md:1913`, `app/docs/RELATO.md:1222–1223`, `:3284`, `app/ponto/turnos.py:3079`.

**MEDIR ANTES.** O corte exige colaboradores e dias medidos. Os 486 grupos e 848 excedentes são do levantamento de 10/11, anterior à sonda pela classe elegível D8. `CLAUDE.md:225–230`, `app/docs/BACKLOG.md:2652`, `app/docs/PROMPTS.md:2052`.

## 12/12 15:01 · sessao 7a10e2bfc5cf · [nome]-NA-IMPRESSAO · leitura · origem=Code

RESUMO: achado | proximo: medir o resíduo pós-RAZAO | onde: app/ponto/services/cartorio.py:1656

### 1. Já faz?

**O casador faz D1. A impressão ainda não registra essa decisão.** A [nome]-NAO-DESFAZ-O-PAPEL pousou em 18/11. Quando a guarda antiga tiraria a batida do marco que lhe coube, `_protegida_da_guarda` preserva o casamento se a batida estiver a até 90 min do próprio marco e a mais de 15 min da dona do marco vizinho. A exceção roda no alinhamento por papel e na programação dinâmica. [app/docs/RELATO-ARQUIVO.md:48533] [app/escala/utils.py:515] [app/escala/utils.py:600] [app/escala/utils.py:679] [app/escala/regua_defesa.py:387] [app/escala/orfa_classe.py:16] [nao verificado]

**A RAZAO-DA-SOBRA, `c45e9d33a`, deu à passada ordinária um motivo para relavrar o estoque anterior à versão 5.** Desde a comp 11, `versao_para` entrega `5` pela janela da empresa e `impressao_insumos` inclui `regra:5`, inclusive em dias sem D1. Quando a diferença de versão rompe a igualdade do hash e a célula passa pelas demais guardas, `julgar_colab` usa a grade atual e a porta `carimbar` grava a nova impressão junto com a lavra. A convergência desse estoque em produção está [nao verificado]. [app/docs/RELATO.md:1753] [app/ponto/services/cartorio.py:161] [app/ponto/services/cartorio.py:284] [app/ponto/services/cartorio.py:528] [app/ponto/services/cartorio.py:1604] [app/ponto/services/cartorio.py:1651] [app/ponto/services/cartorio.py:2211]

**A lacuna permanece com a versão 5 fixa.** O cartório monta a grade, monta a ata e calcula a impressão sem o resultado D1. Se o carimbo já coincide e o dia passa pelas guardas anteriores, o ramo normal conta `pulados` e sai, salvo as exceções de ponta sem par. `razoes_orfas` descreve sobras. Um par preservado pode deixar zero órfãs, como no caso das 11:31. [app/ponto/services/cartorio.py:1365] [app/ponto/services/cartorio.py:1606] [app/ponto/services/cartorio.py:1631] [app/ponto/services/cartorio.py:1656] [app/escala/utils.py:1048] [app/escala/tests/test_cirineu_nao_desfaz_o_papel.py:29]

### 2. Quanto afeta?

A autópsia de **17/11** registrou **37 dias** na classe rajada/intervalo. A sombra de **18/11**, após a cura do casador, registrou **7 dias** nessa classe, de intervalo curto S→E. A medida é da classe histórica. Dias e colaboradores ainda pulados com ata ou veredito divergente após a RAZAO, e eventual dinheiro errado já exportado atribuível a esta lacuna, estão [nao verificado]. [app/docs/RELATO-ARQUIVO.md:44782] [app/docs/BACKLOG.md:2870]

**Menor sonda de leitura.** Em uma base e relógio fixos, chamar `ponto.services.cartorio.julgar_colab` com `apply_=False`, primeiro na passada ordinária e depois com `forcar=True` apenas para expor a proposta dos dias que a igualdade do hash pulou. Observar em memória `_protegida_da_guarda` no casamento efetivo de `_match_marcos`, o hash e o motivo da saída, a ata do ato e o retorno de `veredito_que_a_lavra_escreve`. Comparar com o gravado e aplicar `houve_fato_novo` desde `julgada_em`. Reportar separadamente dias que a passada ordinária já alcança, dias ainda pulados com diferença na ata D1 e, entre estes, divergências de veredito. O **0** é a meta do contador após convergência. [app/ponto/management/commands/processar_cartorio.py:25] [app/ponto/services/cartorio.py:383] [app/ponto/services/cartorio.py:1006] [app/ponto/services/cartorio.py:1642] [app/ponto/services/cartorio.py:1689] [app/ponto/services/cartorio.py:1785] [app/ponto/portas/celula.py:1139] [app/docs/BACKLOG.md:2868]

**Universo e unidade.** Empresas 2, 3 e 4, lote ordinário completo de `CelulaDia` com `data < hoje`, sem filtro de situação do colaborador. Manter a janela de batidas vizinhas do cartório. Contar uma vez por `(colaborador, data de início do turno)` e totalizar colaboradores distintos. No resíduo entram células já julgadas, sem fato novo, em competência aberta e `>= 2026-11` pela janela da empresa. Excluir células entregues ou fechadas, batidas retratadas, `nunca_bateu`, dias sem proteção D1 efetiva e o ensaio de pontas do intervalo livre. [app/config/crons.py:17] [app/config/crons.py:616] [app/ponto/management/commands/processar_cartorio.py:44] [app/ponto/services/cartorio.py:1352] [app/ponto/janelas.py:72] [app/folha/export.py:702] [app/escala/models.py:1847] [app/docs/LEIS.md:117] [app/ponto/turnos.py:3001] [app/ponto/services/cartorio.py:1425] [app/escala/utils.py:1798] [app/escala/utils.py:1849]

### 3. Cabe na origem?

**Cadastro não corrige esse carimbo.** D1 depende das batidas observadas e da ocupação dos marcos. A opção simples para resíduo abaixo de dez colaboradores, sem dinheiro errado já exportado, é a lista ao DP prevista na ENTRADA-DE-OBRA. Se a medida justificar obra, a menor mudança é expor os pares que o casador já preservou e acrescentar uma parte opcional ao hash existente, só no horizonte aprovado e só quando houver par. Uma linha em `carimbar` chega depois do `continue`. A parte opcional cabe em `impressao_insumos`, mas a grade ainda precisa entregar a decisão. [CLAUDE.md:167] [CLAUDE.md:225] [app/escala/utils.py:600] [app/escala/utils.py:698] [app/ponto/services/cartorio.py:484] [app/ponto/services/cartorio.py:1656] [app/ponto/services/cartorio.py:2211]

### 4. Se a medida justificar obra

- **Origem e RED mínimo.** A ausência está na chamada de `impressao_insumos` do ramo normal. Usar 11:31 em S11:00, com 12:23 dona de E12:00, e sem ponta sem par. Semear ata anterior ao D1 com hash válido **da versão 5**, congelar os demais insumos e chamar `julgar_colab` ordinário. Hoje o caso cai em `pulados`. Com a parte opcional, deve relavrar e acender o marco. A segunda passada deve pular. Controles mínimos são 11:29 sem D1, a mesma geometria abaixo do piso com impressão byte a byte e os cinco golden O219, sem novo bump. O RED está especificado, com execução [nao verificado]. [app/ponto/services/cartorio.py:1631] [app/ponto/services/cartorio.py:1656] [app/ponto/services/cartorio.py:2211] [app/escala/tests/test_cirineu_nao_desfaz_o_papel.py:29] [app/escala/tests/test_cirineu_nao_desfaz_o_papel.py:38] [app/ponto/tests/test_o219_versao_da_regra.py:100] [app/docs/BACKLOG.md:2868]
- **Censo do D1.** Uma definição e dois leitores diretos, papel e DP. Seis chamadas de produção de `_match_marcos` nesta cópia, quatro em `escala/utils.py` — consulta de marco, grade simples, ensaio de pontas e grade por turno —, uma no detector e uma na Zona 5 do motor. Preservar o contrato desses leitores. [app/escala/utils.py:515] [app/escala/utils.py:603] [app/escala/utils.py:686] [app/escala/utils.py:440] [app/escala/utils.py:818] [app/escala/utils.py:1798] [app/escala/utils.py:1849] [app/chamados/detector_anomalias.py:200] [app/ponto/motor_calculo_v2.py:3353]
- **Censo da impressão.** `impressao_insumos` produz o hash para dois leitores, `nunca_bateu` e ramo normal, que comparam e passam o valor a `carimbar`. A porta é o único gravador encontrado do hash calculado. `desfazer_julgamento_da_futura` lê para a trilha e limpa. Leitores externos encontrados são o snapshot O118, o snapshot de `celula_veredito_velho` e a foto de feriado do posto. `lavrar_status_competencia` lê indiretamente pela comparação de `julgar_colab`. A porta unitária e o comando ordinário já delegam ao mesmo serviço. [app/ponto/services/cartorio.py:500] [app/ponto/services/cartorio.py:1474] [app/ponto/services/cartorio.py:1541] [app/ponto/services/cartorio.py:1631] [app/ponto/services/cartorio.py:2211] [app/ponto/portas/celula.py:1340] [app/ponto/portas/celula.py:1358] [app/ponto/portas/celula.py:1374] [bin/snapshot_o118_col221.py:18] [app/ponto/management/commands/celula_veredito_velho.py:131] [app/colaboradores/services/feriado_do_posto.py:430] [app/ponto/management/commands/lavrar_status_competencia.py:56] [app/ponto/services/cartorio.py:2481] [app/ponto/management/commands/processar_cartorio.py:68]
- **Arquivos e cruzamentos.** O perímetro proposto é `app/escala/utils.py`, `app/ponto/services/cartorio.py` e um RED em `app/ponto/tests/`. `cartorio.py` é o cruzamento com a DIA. O BACKLOG da cópia registra **DIA c25 pousada em 10/12 às 15:54**, merge `1bed50241`. Revalidar o caso noturno nessa base. `chamados/juizes.py` fica fora do perímetro, assim como motor e `turnos.py` da PAR e `fechamento.py` da FOLHA e da PREVISTO-ZERADO. Ancestralidade Git do hash informado [nao verificado]. [app/escala/utils.py:1849] [app/ponto/services/cartorio.py:1631] [app/docs/BACKLOG.md:1913] [app/docs/RELATO.md:1232] [app/docs/RELATO.md:1256] [app/docs/RELATO.md:1126] [app/docs/BACKLOG.md:1521]

### 5. Perguntas de lei

**Zero abertas neste escopo.** A L-124 dá a regra da foto e o horizonte padrão. L-092 e L-113 tratam de exportada e fato novo. O piso específico do marcador vem do aval de **18/11 às 19:25**, que fixa `2026-11`, comp 10 FOTO e impressão byte a byte abaixo do piso. A baixa da simulação do item 1, exigida antes de construir, está [nao verificado]. [app/docs/LEIS.md:125] [app/docs/LEIS.md:145] [app/docs/LEIS.md:155] [app/docs/PROMPTS.md:2581]

O D1 das 18:00 foi substituído pelo corte das 19:50, que define o par protegido. A L-032 rege o intervalo cadastrado e a L-125 rege o fecho de cluster pela ata. A condição a imprimir vem do D1 corrigido. Como transportar o par até o hash é decisão técnica. [app/docs/CORTES.md:601] [app/docs/CORTES.md:609] [app/docs/LEIS.md:80] [app/docs/LEIS.md:146] [app/docs/BACKLOG.md:2868]

**MEDIR ANTES** | A versão 5 já aciona a relavratura elegível do estoque anterior. O resíduo que justificaria outra obra está [nao verificado]. [app/ponto/services/cartorio.py:161] [app/ponto/services/cartorio.py:1656] [CLAUDE.md:225]

## 12/12 15:01 · sessao dbcd530b4abb · - · - · origem=Ronald (tmux)

A sonda mínima chama `chamados.services.fio.grupos_de_colisao()` em uma transação de leitura. Conte grupos e `Σ(n−1)` no universo retornado e, depois do fecho, entre membros de disputas abertas. O agrupador exclui conversas e vias fora do fato, requer membro da chave no horizonte de 21/09/2026 e admite vizinhos que ficam fora da chave de índice. O agrupador mede colisão de identidade, enquanto C6 decide a vitalidade. `app/chamados/services/fio.py:1924`, `app/chamados/services/fio.py:2428`, `app/chamados/services/fio.py:2447`, `app/chamados/services/fio.py:2470`, `app/chamados/services/fio.py:2503`, `app/chamados/models.py:2920`, `app/chamados/services/pergunta_no_app.py:45`

Para medir D8, use `universo_do_grupo(pks)`, selecione fechos BATIDA COM/SEM com um único ID de episódio e confirme dia válido e comum via `dia_do_turno_da_linha`. A ausência de dia ou uma ponte ambígua fica fora da prova. Conte grupos provados e PKs SEM, sinalize mérito com `merito_perdedor(universo, uma_COM)` e preserve a distinção entre exposição e elegibilidade de escrita por horizonte e competência. Para o badge, interseccione os PKs SEM com `consulta_do_app(colab, agora=t)['pendentes']`, por colaborador afetado. É a contagem de linhas atualmente no badge, com impacto total pós-cura [nao verificado]. `app/chamados/services/fio.py:1567`, `app/chamados/services/fio.py:2049`, `app/chamados/services/fio.py:2131`, `app/chamados/services/fio.py:2428`, `app/chamados/management/commands/backfill_decisoes_pergunta.py:275`, `app/chamados/services/pergunta_no_app.py:70`, `app/chamados/services/pergunta_no_app.py:106`, `app/chamados/services/pergunta_no_app.py:133`

O registro de 10/11 às 15:0x é de **486 grupos e 848 excedentes em disputas abertas**. A chave histórica `(disputa_id, data_evento, motivo)` vem do dossiê raspado que cita `/tmp/par2.py:4`, fonte ausente da cópia [nao verificado]. A idade exata da pergunta segue [nao verificado] pelo O326. A sonda pode rotular separadamente idade do fato pelo juiz e idade da disputa pela abertura. Volume D8, idades e efeito atual dos contadores [nao verificado]. `app/docs/BACKLOG.md:2652`, `app/docs/PROMPTS.md:2052`, `app/docs/BACKLOG.md:1846`, `app/chamados/models.py:1930`, `app/chamados/services/fio.py:2131`

O `dry-run` de `dedup_perguntas_fato` tem corte padrão em 24/08/2026 e total principal limitado a `plano['retrata']`. A chamada direta preserva a classe D8 ainda intocada na medida. `app/chamados/management/commands/dedup_perguntas_fato.py:42`, `app/chamados/management/commands/dedup_perguntas_fato.py:82`

A questão de mérito do dossiê já foi respondida no DESENHO-SEIS-0312-1750 (4). O C6 deve preservar o efeito da decisão administrativa quando a SEM sai. O BACKLOG da cópia também marca DIA pousada no c25 de 10/12, commit `1bed50241`, em conflito com o enunciado. O bloqueio de `models.py` aparece no relato pactual de 08:00, correspondente ao anexo. Ancestralidade Git na cópia [nao verificado]. `app/docs/RELATO.md:2074`, `app/docs/PROMPTS.md:3435`, `app/docs/BACKLOG.md:1913`, `app/docs/RELATO.md:3284`

## 12/12 15:00 · sessao 0fcb12da2233 · - · - · origem=Ronald (tmux)

A D8 segue aberta na cópia. `canonica_do_grupo` elege por resposta e PK, e `plano_de_retratacao` mantém a SEM intocada nos dois sentidos. A porta existente já trava, grava `duplicata` e referencia o PK canônico. E1 e E4d forneceram a infraestrutura. A RAZÃO pousou em `c45e9d33a` e trata de classificação de sobras e turno aberto. `app/chamados/services/fio.py:1553`, `app/chamados/services/fio.py:1591`, `app/chamados/services/fio.py:1821`, `app/docs/BACKLOG.md:2528`, `app/docs/BACKLOG.md:837`, `app/docs/RELATO.md:1753`, `app/docs/CORTES.md:659`

Zero perguntas de lei abertas. O dossiê histórico ainda perguntava como preservar a efetividade de `admin_decidiu` com resposta na SEM. D8 determina qual linha sai, E1-V9 protege o mérito pela recusa, O168 protege resposta sem veredito e L-130 define resposta. O corte DESENHO-SEIS-0312-1750 (4) respondeu em 03/12. A decisão administrativa segue efetiva depois da saída da SEM pelo C6. O código ainda tem o veto anterior, então este caso requer RED de efeito efetivo, além do RED da resposta comum. `app/docs/BACKLOG.md:2652`, `app/chamados/services/fio.py:1567`, `app/docs/BACKLOG.md:1606`, `app/docs/LEIS.md:151`, `app/docs/PROMPTS.md:3435`, `app/docs/RELATO.md:2074`

MEDIR ANTES. A medida de 10/11 é 486 grupos e 848 excedentes de disputas abertas pelo agrupamento histórico. A regra viva exige colabs e dias medidos, e o encaminhamento de 06/12 prescreve começar pela medida. A sonda chama `grupos_de_colisao()`, separa BATIDA COM+SEM com um episódio provado pelo dia do turno e reporta grupos, excedentes SEM, colabs e colab-dias. `consulta_do_app(colab)` mede quais PKs SEM já compõem os pendentes do badge. A data do fato dá idade do fato, e o nascimento da pergunta permanece [nao verificado]. `app/docs/PROMPTS.md:2052`, `CLAUDE.md:225`, `app/docs/PROMPTS.md:3611`, `app/chamados/services/fio.py:2447`, `app/chamados/services/fio.py:1971`, `app/chamados/services/pergunta_no_app.py:64`, `app/chamados/services/pergunta_no_app.py:133`, `app/docs/BACKLOG.md:1846`

## 12/12 14:59 · sessao 975f5e3d588c · SAIDA-NOTURNA-NO-DIA-CERTO · verificador · origem=Code

RESUMO: bloqueia 4 | proximo: renovar a leitura sob trava, preservar o contrato do fecho e do lote e recortar ao D2 | onde: app/chamados/services/materializacao.py:2589

## Bloqueios

1. **A trava é retomada, mas a data pode vir da foto anterior.** O seletor consulta `_data_em_disputa`, que chama `data_do_fato_de`. Essa função guarda `_dfd_memo` na âncora. O plantador chama `refresh_from_db()` na mesma instância e roda o seletor de novo com o memo intacto. Em memória, mudei o dia do chamado de 28 para 29 entre as leituras. A releitura continuou liberando o plantio e só acusou `DATA_EM_DISPUTA` depois que removi o memo. A brecha também alcança a próxima iteração da validação após o commit da saída. `app/chamados/services/materializacao.py:176`, `app/chamados/services/materializacao.py:2406`, `app/chamados/services/materializacao.py:2588`, `app/chamados/services/fio.py:75`, `app/chamados/services/fio.py:94`, `app/chamados/services/validacao.py:770`.

2. **O veto de C7 mudou o contrato de chamadores que ainda tratam o ato como concluído.** `fechar` agora pode devolver `False` por colisão em qualquer fecho inteiro, inclusive no desligamento, antes de carimbar as mudas. O desligamento ignora o retorno e segue para os chamados. O comando `encerrar_perguntas_com_fato` soma uma fechada mesmo com esse `False`. `remover_motivo` também devolve `estado='fechada'` sem ler o retorno. A cauda do plantio foi corrigida e usa o booleano real. `app/chamados/models.py:2281`, `app/chamados/models.py:2296`, `app/colaboradores/services/desligamento.py:201`, `app/chamados/management/commands/encerrar_perguntas_com_fato.py:89`, `app/chamados/models.py:2514`, `app/chamados/services/materializacao.py:2318`.

3. **A separação do commit da saída retirou o rollback do item comum da classe A.** O `atomic` externo saiu para todos os itens. Contraexemplo por leitura: uma âncora comum é validada, o `atomic` interno termina e a consulta do lote granular falha antes do plantio. A validação já ficou gravada. No caminho anterior, o `atomic` do item ainda cobria a chamada inteira. O caso que exige preservar a saída antecipada tem a fronteira correta, mas a remoção foi mais ampla. `app/chamados/services/validacao.py:859`, `app/chamados/services/validacao.py:908`, `app/chamados/services/validacao.py:921`, `app/chamados/services/validacao.py:1247`, `app/chamados/services/materializacao.py:2634`.

4. **O diff executa devolução de validação além do D2.** O aval distingue carimbo D2 e reabertura da recusada D3. O lote granular e o passivo chamam a devolução em `COLISAO` sem terminal, inclusive em colisão diurna. A porta zera autor e instante da validação e grava `DEVOLUCAO`, conservando a resposta. `reabrir=False` evita reabrir a disputa inteira, mas a pergunta volta ao admin. O teste das 17h exige esse efeito. `app/docs/PROMPTS.md:2161`, `app/chamados/services/materializacao.py:2596`, `app/chamados/services/passivo_validado.py:626`, `app/chamados/services/validacao.py:313`, `app/chamados/services/validacao.py:330`, `app/chamados/tests/test_a27_recusa_com_dono.py:58`.

## Os quatro pontos do c24

| Ponto | Verificação na origem |
|---|---|
| Colisão sob a trava do plantio | **Parcial.** A chegada de uma E reutilizável na tomada da trava adia a S para o lote comum. O teste exige `validar → plantar saída`. Uma mudança do dia do chamado pode escapar pela leitura memorizada do bloqueio 1. `app/chamados/services/materializacao.py:2571`, `app/chamados/services/materializacao.py:2588`, `app/chamados/services/validacao.py:844`, `app/chamados/tests/test_carimbo_colisao_d2_sem_banco.py:866`. |
| Veto único de fecho | **Presente na porta.** Chamar `fechar` diretamente com D2 e irmã pronta deixa `fechada_em` vazio. Beco e cauda consultam o mesmo critério. Faltou ajustar o contrato dos chamadores do bloqueio 2. `app/chamados/models.py:2090`, `app/chamados/models.py:2281`, `app/chamados/services/becos.py:56`, `app/chamados/tests/test_carimbo_colisao_d2_sem_banco.py:1107`. |
| Rollback pelo lote selado | **Coberto para a colisão.** O teste passa pelo POST web, grava a ocorrência da âncora e injeta a exceção. Exige a mesma exceção, a S preservada e a ocorrência e a validação revertidas. O teste web usa transações em memória. Há prova Django para serviço direto e Fio. `app/chamados/views_cobrar.py:279`, `app/chamados/tests/test_carimbo_colisao_d2_sem_banco.py:849`, `app/chamados/tests/test_carimbo_colisao_d2_sem_banco.py:856`, `app/chamados/tests/test_a27_recusa_com_dono.py:562`. |
| Irmã preservada | **Coberta no cenário do RED.** Com irmã distante pronta e pai resolvido, o veto mantém a disputa aberta e o `Regularizar` ainda planta a irmã. O teste também chama o fecho direto. Para carimbo `data_hora`, a preservação depende de a colisão continuar detectável no espelho, pois C7 a recalcula. `app/chamados/services/materializacao.py:2467`, `app/chamados/services/materializacao.py:2474`, `app/chamados/tests/test_carimbo_colisao_d2_sem_banco.py:1105`, `app/chamados/tests/test_carimbo_colisao_d2_sem_banco.py:1116`, `app/chamados/tests/test_carimbo_colisao_d2_sem_banco.py:1162`. |

## Os 20 do c26 e os mutantes

- **1–6.** Ajustes de dublê. O teste C7/tranca isola a colisão com veto falso. Os cinco do mensal carregam o corpo real de `batida_reutilizavel`. **7.** Mudança de produção e prova mais forte. A classe volta a ser lida a cada aquisição da trava, e o A3 roda a ação real e exige zero carimbos, motivo específico e decisões intactas. `app/chamados/tests/test_e4b_c4v14_memoria.py:40`, `app/ponto/tests/test_razao_sobra_c15n_sem_banco.py:99`, `app/chamados/services/validacao.py:770`, `app/chamados/services/validacao.py:790`, `app/chamados/tests/test_f5_v5_guarda_sob_trava.py:752`.
- **8–10, 12–13.** Declaração de delegação ao S148, permissões pontuais no selo de vitalidade, contagem 87→88 por uma asserção adicional, vocabulário da recusa e captura de variáveis por iteração. **11.** Mudança de produção para releitura integral e decisão composta. **14–20.** Mudança nos dois consumidores da data, com os tetos e o registro por sítio preservados. `app/chamados/services/materializacao.py:2484`, `app/chamados/tests/test_contract_leitores_vitalidade.py:136`, `app/chamados/tests/test_e4_backfill_porta_c3.py:357`, `app/chamados/tests/test_e4c_f5_duble_conforme.py:32`, `app/chamados/services/validacao.py:79`, `app/chamados/tests/test_carimbo_colisao_d2_sem_banco.py:591`, `app/chamados/services/validacao.py:924`, `app/core/tests/test_medida_turno_do_par.py:531`, `app/ponto/tests/test_contract_no_batida_date.py:467`.
- **A inversão de `pode_fechar()` no A27** é sustentada pelo requisito de preservar a irmã. O outro teste A27 passa a executar C7 real, com `fio_vivo` dublado, para isolar o veto. `app/chamados/tests/test_a27_recusa_com_dono.py:539`, `app/chamados/tests/test_a27_recusa_com_dono.py:672`, `app/chamados/models.py:2089`.
- **m1/m2** têm asserções estruturais pertinentes à proibição de novos sítios de data civil. A morte nas catracas, por si, não prova a distinção véspera/próprio dia, que tem teste próprio com a mesma distância S148. **m3** tem asserção de negócio: a âncora que deixou a classe A jamais recebe o carimbo, mesmo transitório. **m4** tem asserção estrutural contra leitura crua, com a divergência efetiva entre ato e coluna fora dessa prova. A execução dos quatro patches originais fica [nao verificado]. `app/core/tests/test_medida_turno_do_par.py:532`, `app/ponto/tests/test_contract_no_batida_date.py:467`, `app/chamados/tests/test_carimbo_colisao_d2_sem_banco.py:831`, `app/chamados/tests/test_carimbo_colisao_d2_sem_banco.py:1170`, `app/chamados/tests/test_e4c_f5_selo_catraca.py:357`.
- **Mutante que sobreviveu.** Zerei `resposta_esperada` em memória após o plantio antecipado, deixando a próxima iteração aceitar um texto novo que ainda caiba na classe A. Os 47 testes D2 passaram com essa mutação. A candidata passou 58 testes sem banco nos módulos D2 e mensal. `app/chamados/services/validacao.py:796`, `app/chamados/services/validacao.py:801`, `app/chamados/services/validacao.py:852`, `app/chamados/tests/test_carimbo_colisao_d2_sem_banco.py:628`, `app/ponto/tests/test_razao_sobra_c15n_sem_banco.py:171`.

## Autoridades, escopo e leitores

- **Limites civis.** O helper gera meias-noites locais e a comparação só pergunta se o instante cai no intervalo de D+1, com fim exclusivo. Para a batida real, D vem do T1. Para a resposta `hora`, D vem de `data_evento` ou do contexto declarado, a mesma origem que monta o slot. Esse ramo não consulta diretamente a célula. A lâmpada da célula é a autoridade separada que autoriza gravar `fato_ocupado`. `app/ponto/turnos.py:2220`, `app/ponto/turnos.py:3079`, `app/chamados/services/materializacao.py:635`, `app/chamados/services/materializacao.py:710`, `app/chamados/services/materializacao.py:2432`, `app/chamados/models.py:3703`, `app/chamados/juizes.py:1039`.
- **Escopo e escrita.** Há um predicado novo de elegibilidade e preservação para C7, que delega a colisão ao S148. O `except BaseException` novo relança a falha técnica em todos os ramos do plantio. A lavra estrita também relança no ramo D2. Carimbo, validação e fecho passam pelos escritores existentes. Nenhum arquivo em `app/docs` aparece nos diffs fornecidos. A identidade do commit por Git fica [nao verificado]. `app/chamados/services/materializacao.py:2267`, `app/chamados/services/materializacao.py:2399`, `app/chamados/services/materializacao.py:2463`, `app/chamados/veredito_lavrado.py:274`, `app/chamados/models.py:3703`, `app/chamados/services/validacao.py:318`, `app/chamados/models.py:2340`.
- **Quem mais lê.** C7 alcança explicador, relatório, reconciliador, competência trancada, callback e Vigia do beco. O lote classe A também atende à tela e ao chat. Os chamadores com comportamento antigo incompatível com o novo retorno estão no bloqueio 2. `app/chamados/services/explicador.py:183`, `app/chamados/relatorios_disputa.py:26`, `app/chamados/reconciliador.py:1394`, `app/chamados/services/competencia_trancada.py:227`, `app/chamados/signals.py:251`, `app/chamados/management/commands/fechar_becos_disputa.py:39`, `app/chamados/views_cobrar.py:405`, `app/core/views_ia.py:181`.
- **Fila da base.** `fato_ocupado` antigo continua classificado como identidade e fora do censo de carimbos desfazíveis que Relavra e Vigia consultam. A proteção D2 na escrita não corrige o acervo. O fallback civil interno do T1 para batida sem turno reclamante também já existia. Com esse dia devolvido, o novo teste de D+1 não reconhece a batida como saída da véspera. `app/chamados/models.py:3038`, `app/chamados/services/relavra_via.py:171`, `app/chamados/services/vigia_fio.py:821`, `app/ponto/turnos.py:3080`, `app/ponto/turnos.py:3114`, `app/chamados/services/materializacao.py:2455`.

## Folha e competência exportada

**O diff pode mudar o insumo da folha.** A ordem nova permite gravar e comitar a S antes da E da âncora. A S passa por `registrar_batida` com o dia do turno e agenda o recálculo da competência no commit. O mensal lavra `FechamentoMensal` e `DiaPago`, e o exportador lê o mensal gravado. A competência exportada guardada passa pela guarda existente. Onde a relavra é admitida, o cálculo pode mudar o gravado e publicar a diferença. O passivo também tem a porta explícita de regeneração em exportada quando houve plantio. Nenhum valor, rubrica ou alteração efetiva de competência exportada foi demonstrado para os casos do anexo. `app/chamados/services/validacao.py:842`, `app/chamados/services/materializacao.py:1702`, `app/ponto/registro_batida.py:230`, `app/ponto/services/fechamento.py:2191`, `app/ponto/services/fechamento.py:1079`, `app/ponto/services/fechamento.py:1425`, `app/ponto/services/fechamento.py:1522`, `app/folha/export.py:825`, `app/chamados/services/passivo_validado.py:529`.

A volta intermediária `x_volta_c28.txt`, o laudo original `x_verif_c24_r.md`, a inteira de 20.010, o contador em produção e o desfecho de col999 e #56641 ficam [nao verificado].

## 12/12 14:55 · sessao 171da2417fd1 · RETRATO-CAI-NO-LINK · verificador · origem=Code

RESUMO: bloqueia 3 | proximo: documentar o RED da lavra, retirar o reverse redundante e cobrar o href integral da foto relida | onde: app/folha/tests/test_retrato_destinos_no_core.py:326

### 1. BLOQUEIOS do laudo da c2

| Bloqueio | Veredito na c3 |
|---|---|
| **1. RED da lavra real no core** | **Parcial.** O teste semeia a foto na mesma chave, limpa o URLconf da thread, confirma a retenção e a oferta da Central e chama o comando real. Depois cobra uma foto, avanço de `lavrado_em` e o endereço completo. O placar registra 31 testes verdes na candidata e 35 erros na base, em agregado. O traceback desse teste e a execução do RED antes da cura ficam [nao verificado]. É uma lacuna de prova do contrato, sem defeito de execução novo demonstrado. `app/folha/tests/test_retrato_destinos_no_core.py:24,56,59,75,85`, `x_brief.md:8`, `x_red_c3.txt:1–2`. |
| **2. Um único ponto de resolução** | **Aberto.** O C19 entrega o link, mas o template passa `p.href` a `next_para`, que tenta `reverse` sobre a URL pronta e captura `NoReverseMatch`. O trecho já estava na base. A origem é **FILA**, mas a exigência explícita de uma única resolução mantém o item como **BLOQUEIO de contrato**. `app/chamados/services/tarefa_do_dia.py:1154`, `app/templates/folha/_retrato_o_que_fazer.html:72`, `app/core/templatetags/nav_extras.py:91`, `x_brief.md:10`. |
| **3. Oito `href`s byte a byte** | **Parcial.** A c3 fechou a lacuna de renderizar o HTML da foto relida. A comparação ainda aceita diferenças de ordem e codificação da query e qualquer `contexto_volta` não vazio. O diff abre um caminho para bytes diferentes: a base gravava a URL pronta, enquanto a c3 aplica `urlencode` na ordem da consulta relida do `JSONField`. Se `data_fim` voltar antes de `data_ini`, por exemplo, o link muda e o teste passa. A ocorrência em produção fica [nao verificado]. `base:app/chamados/services/tarefa_do_dia.py:908`, `app/chamados/services/tarefa_do_dia.py:1162`, `app/folha/models.py:350`, `app/folha/tests/test_retrato_destinos_no_core.py:133,285,313`, `x_brief.md:14`. |

Nos trechos fornecidos da triagem, o motivo específico dos dois encaminhamentos fica [nao verificado]. O código sustenta a origem anterior do `next_para`. O placar sustenta a falha agregada na base e a morte dos sete mutantes reportados, sem atribuir cada falha ao teste ou à causa esperada. `x_triagem.txt:77,86,99,639,640,652`, `x_delta_c2_c3.patch:1`, `x_red_c3.txt:1–8`. [nao verificado]

### 2. O que o teste novo realmente exercita [nao verificado]

Ele grava e relê o `RetratoFolha`, passa os endereços relidos por `portas_da_linha` e renderiza o template real sob `config.urls`, com o resolver real. Os dublês cobrem `tenant_ask` e a autorização dos chamados. A view de produção entra por `portas_e_dias_da_linha` com colaborador, relógio e portão da tela. Assim, o teste novo deixaria passar regressões na autorização real, na disponibilidade da ação vigente, na projeção por dia e no conteúdo do envelope de volta. Ele detecta, por exemplo, a perda de `pergunta_id=81` ou a ausência de `contexto_volta`. `app/folha/tests/test_retrato_destinos_no_core.py:130,271,279,295,305,313`, `app/colaboradores/views.py:1043`, `app/folha/retrato_folha.py:1015,1037`, `app/folha/portas_retencao.py:247`.

### 3. Foto antiga e revert

- **Foto antiga com endereço emitido pela base, contendo `href` e `rota`.** O leitor de acervo aceita o registro e o formatador reaproveita o `href`. Na gaveta da view, os botões diários seguem a ação vigente. A lavra no core monta linhas novas e sobrescreve a foto da chave. A sonda usa os verbos gravados e a ação vigente e retorna antes de montar links. Se existir um endereço com `href` sem `rota`, a deduplicação do leitor do acervo cai em `KeyError: 'rota'`. O formato `tela/id` tem reconstrução própria. O JSON efetivamente gravado em produção fica [nao verificado]. `base:app/chamados/services/tarefa_do_dia.py:908`, `app/chamados/services/tarefa_do_dia.py:1099,1118,1154,1182`, `app/folha/portas_retencao.py:191,247,327`, `app/folha/retrato_folha.py:1037,1049`, `app/folha/management/commands/lavrar_retrato_folha.py:65,77`, `app/folha/management/commands/sondar_botoes_do_retrato.py:69`.
- **Foto nova após revert.** A base recebe `enderecos` como gravados e falha com `KeyError: 'href'` se deduplicar ou montar um desses botões diretamente. A gaveta diária pode funcionar quando reconstrói a ação vigente e não passa por um endereço agregado sem `href`. A próxima lavra revertida no core volta a tentar resolver `chamados` se houver a oferta da Central. Revert executado [nao verificado]. `app/chamados/services/tarefa_do_dia.py:908,1101`, `base:app/chamados/services/tarefa_do_dia.py:908,1157,1164`, `app/folha/retrato_folha.py:1037,1052`, `app/config/urls_core.py:4`.

### 4. Core e elos seguintes

Na lavra, o caminho `montar_linhas → fora_da_folha → publicacoes_dos_dias → destinos_das_datas → _publicar_endereco → update_or_create` ficou sem `reverse` de destino. Nos caminhos conferidos dos oito elos, não encontrei chamada ao formatador. O retido calado lê as linhas da foto, o vigia do fio consulta `dias_que_seguram` e o selo chama `medir` e `concluir`. Os `reverse` de férias e do modal da Central ficam na **FILA** da base, fora desses caminhos conferidos. A rodada dos oito elos com `exit 0` ou `2` e a cobertura transitiva de todos os ramos ficam [nao verificado]. `app/folha/retrato_folha.py:1220`, `app/folha/fora_da_folha.py:239,285`, `app/folha/portas_retencao.py:272`, `app/chamados/services/tarefa_do_dia.py:901,908,997`, `app/folha/management/commands/lavrar_retrato_folha.py:77`, `app/config/crons.py:1711,1718,1774,1812,1819,1825,1836,1846`, `app/folha/vigia_retido_calado.py:51,76`, `app/chamados/services/vigia_fio.py:584`, `app/relatorios/management/commands/selo_leitores_no_mesmo_numero.py:219`, `app/ponto/services/ausencia.py:73`, `x_brief.md:31–32`.

### 5. Retenção, valor, TXT e competência

O diff atua depois de `classificar_export`, na publicação dos destinos da foto e na leitura dos botões. O TXT usa os itens classificados e os eventos e valores do fechamento. A montagem usa `ano/mês` na linha e a view registra a exportação com o mesmo `mes/ano`. O efeito operacional possível é a retomada do selo que alimenta a porta do TXT, sem mudança na regra de retenção, no valor, no conteúdo ou na competência exportada. Efeito em produção [nao verificado]. `app/folha/fora_da_folha.py:150,208,239`, `app/folha/export.py:819,829,836`, `app/folha/views.py:133,187,237,249,266`, `app/config/crons.py:1846`, `app/folha/porta_export.py:1291,1462`.

## 12/12 14:53 · sessao 9eb14114aad6 · DIA-DA-BATIDA-JUIZ-UNICO · construtor · origem=Code

Entreguei as três correções da a21, o censo e a mensagem de commit em [r.md](/home/ronald/wt-codex-dia-da-batida-juiz-unico-175937/app/r.md:1). O cartório calcula a impressão antes de preservar a ata entregue, pula o supra quando a impressão nominal está em dia e omite o mapa ausente na chamada adiada. O piso de adesão segue lendo o dia devolvido pelo juiz. [cartorio.py](/home/ronald/wt-codex-dia-da-batida-juiz-unico-175937/app/ponto/services/cartorio.py:1647) · [adesao.py](/home/ronald/wt-codex-dia-da-batida-juiz-unico-175937/app/ponto/services/adesao.py:28) [nao verificado]

- O mutante 01 move a impressão para depois da saída por entrega. A lista vazia deve falhar no `assertEqual`. [Mutante 01](/home/ronald/wt-codex-dia-da-batida-juiz-unico-175937/app/mutantes_21/01-impressao-depois-da-entrega.patch:4) · [Teste](/home/ronald/wt-codex-dia-da-batida-juiz-unico-175937/app/ponto/tests/test_dia_da_batida_resto35a8.py:717) [nao verificado]
- O mutante 02 remove o pulo nominal. A chamada ao supra deve falhar no `assert_not_called`. [Mutante 02](/home/ronald/wt-codex-dia-da-batida-juiz-unico-175937/app/mutantes_21/02-sem-pulo-nominal.patch:4) · [Teste](/home/ronald/wt-codex-dia-da-batida-juiz-unico-175937/app/ponto/tests/test_dia_da_batida_resto35a8.py:744) [nao verificado]
- O mutante 03 volta a repassar `dias_por_pk=None`. A presença da chave deve falhar no `assertNotIn`. [Mutante 03](/home/ronald/wt-codex-dia-da-batida-juiz-unico-175937/app/mutantes_21/03-repassa-mapa-ausente.patch:4) · [Teste](/home/ronald/wt-codex-dia-da-batida-juiz-unico-175937/app/ponto/tests/test_dia_da_batida_resto35a8.py:763) [nao verificado]

A projeção é **Δ 0 consultas** no cenário com teto de **224**. A aplicação textual dos patches foi conferida. A execução do recorte, os REDs, a morte dos mutantes e a contagem SQL efetiva ficam **[nao verificado]**. O censo usa a entrega da a19 fornecida e as referências da cópia. [r.md](/home/ronald/wt-codex-dia-da-batida-juiz-unico-175937/app/r.md:23)

## 12/12 14:45 · sessao efafd2f5518a · LIMPEZA-3-DISCO-1212-1318 · construtor · origem=Code

RESUMO: verde | proximo: Code conferir suite, motivo do RED e mutantes, depois opus verificar | onde: bin/tests/test_retencao_copias.sh:128

O produtor `wt` faz a prova por cópia. O comando `--publicar-plano-wt` grava até 60 itens no RELATO fonte. A CLI e o timer exigem o mesmo bloco no commit anunciado pelo `origin` e reconferem cada item sob o `flock` da cópia. A baixa grava a ref de rescaldo antes de `git worktree remove` e tenta `git branch -d` após a remoção. `bin/retencao_disco.py:766`, `bin/retencao_disco.py:782`, `bin/retencao_disco.py:803`, `bin/retencao_disco.py:851`, `bin/retencao_disco.py:880`, `bin/retencao_disco.py:1068`

O selo passou nas etapas **a, b, c e d**, com apply apenas em fixtures temporárias e pushes para origins bare locais. Na base, o RED mostrou a ausência da interface do produtor. Com os mutantes abaixo, as asserções das regras falharam. As seções F, G e R do selo vigente também passaram em execução local. Produção, ganho em disco e certificação pelo Code e pelo opus [nao verificado]. `bin/tests/test_retencao_copias.sh:128`, `bin/tests/test_retencao_copias.sh:204`, `bin/tests/test_retencao_copias.sh:228`, `bin/tests/test_retencao_copias.sh:287`, `bin/tests/test_disco_estado.sh:408`, `bin/tests/test_disco_estado.sh:443`, `bin/tests/test_disco_estado.sh:594`

### r.md

- `retencao_disco.py` ficou com **457 linhas adicionadas**, 107 acima do alvo. O excedente cobre o alcance das falhas de projeção, a resolução de montagens e o transporte Git com prazo. O selo ficou com **312 linhas**, 62 acima do alvo, para executar a baixa das vizinhas e testar separadamente os estados de publicação. `bin/retencao_disco.py:513`, `bin/retencao_disco.py:545`, `bin/retencao_disco.py:681`, `bin/tests/test_retencao_copias.sh:128`, `bin/tests/test_retencao_copias.sh:228`, `bin/tests/test_retencao_copias.sh:312`
- Para o opus, manter as provas de teto e trava nas seções F e G. Na seção R, acrescentar um cenário com plano publicado num origin bare, uma baixa `wt` concluída e uma falha injetada antes do próximo item. Conferir a linha `remove-item` e os registros de `df` antes e depois. `bin/tests/test_disco_estado.sh:408`, `bin/tests/test_disco_estado.sh:443`, `bin/tests/test_disco_estado.sh:594`, `bin/retencao_disco.py:883`, `bin/retencao_disco.py:950`

### Mutantes

**a. Vetos por cópia.** A asserção que exige `FICA` com o motivo da cópia vetada falha em cada subcaso. `bin/tests/test_retencao_copias.sh:89`, `bin/tests/test_retencao_copias.sh:128`

```diff
--- a/bin/retencao_disco.py
+++ b/bin/retencao_disco.py
@@ -842,6 +842,6 @@
             try:
                 _wt_prazo(restante)
-                if (p in (principal, raiz) or branch == 'refs/heads/main' or p.name == 'wt-vigia-tmux-132928'
-                        or proibido(str(p)) or not WT_NOME.fullmatch(p.name) or p.resolve() != p or bloqueada
+                if (p in (principal, raiz) or branch == 'refs/heads/main' or False
+                        or not WT_NOME.fullmatch(p.name) or p.resolve() != p or bloqueada
                         or not sha or p in contem_copia):
                     raise WtConserva('guarda de caminho ou registro Git')
@@ -851,9 +851,9 @@
                 try:
                     try:
-                        fcntl.flock(fd, fcntl.LOCK_EX | fcntl.LOCK_NB)
+                        pass
                     except BlockingIOError as e:
                         raise WtConserva('flock da copia ocupado') from e
                     ino = os.fstat(fd)
-                    for marcador in ('.recusa', 'LEASE_PERDIDA'):
+                    for marcador in ('LEASE_PERDIDA',):
                         if _wt_marcador(p, marcador):
                             raise WtConserva(f'{marcador} na copia')
@@ -864,7 +864,5 @@
                     if provas is None or aplicar:
                         provas = _wt_provas(raiz, restante)
-                    _wt_trilha(p, nasceu, provas)
                     _wt_git(p, sha, branch, git, restante, comum)
-                    _wt_uso(p, restante, fd)
                     tam = int(_wt_cmd(restante, ['du', '-sxB1', '--', str(p)]).stdout.split()[0])
                     prova = hashlib.sha256(os.fsencode(repr((str(p), sha, branch, nascimento, ino.st_dev,
```

**a. Controle da própria trava.** A asserção que exige `SAIRIA` quando o único FD da cópia é o da inspeção falha. `bin/tests/test_retencao_copias.sh:186`

```diff
--- a/bin/retencao_disco.py
+++ b/bin/retencao_disco.py
@@ -742,6 +742,4 @@
                 raise WtConserva(f'uso vivo por cwd do pid {proc.name}')
             for fd in (proc / 'fd').iterdir():
-                if proc.name == str(os.getpid()) and fd.name == str(trava_fd):
-                    continue  # o descritor é a própria trava da inspeção
                 try:
                     alvo = os.readlink(fd).removesuffix(' (deleted)')
```

**b. Limpeza, ancestralidade e idade.** A asserção `FICA` falha para a cópia suja, com ignorado real, fora da `main` ou com exatamente 72 h. `bin/tests/test_retencao_copias.sh:89`, `bin/tests/test_retencao_copias.sh:204`

```diff
--- a/bin/retencao_disco.py
+++ b/bin/retencao_disco.py
@@ -659,12 +659,8 @@
     if estado.stdout.splitlines() != [str(p), comum, sha] or ref != branch:
         raise WtConserva('registro, HEAD ou branch divergente')
-    if git('merge-base', '--is-ancestor', sha, 'refs/heads/main', aceitos=(0, 1)).returncode:
-        raise WtConserva('HEAD fora da main')
     status = cmd('status', '--porcelain', '-z', '--ignored=matching', '--untracked-files=all',
                  '--ignore-submodules=none').stdout
     for linha in filter(None, status.split('\0')):
         _wt_prazo(restante)
-        if linha[:2] not in ('!!', '??') or not _wt_residuo(p, linha[3:]):
-            raise WtConserva('copia suja (ignorado real)' if linha.startswith('!! ') else 'copia suja')
 
 
@@ -860,6 +856,4 @@
                     nascimento = _wt_cmd(restante, ['stat', '-c', '%W %w', str(p)]).stdout.strip()
                     nasceu = int(nascimento.split()[0])
-                    if nasceu <= 0 or agora - nasceu <= 3 * D:
-                        raise WtConserva('idade sem prova de criacao ha mais de 72 h')
                     if provas is None or aplicar:
                         provas = _wt_provas(raiz, restante)
```

**c. Porta de publicação.** Falham as asserções de plano ausente, sem push, divergente e de baixa exclusiva do item idêntico. `bin/tests/test_retencao_copias.sh:252`, `bin/tests/test_retencao_copias.sh:263`, `bin/tests/test_retencao_copias.sh:272`, `bin/tests/test_retencao_copias.sh:281`

```diff
--- a/bin/retencao_disco.py
+++ b/bin/retencao_disco.py
@@ -823,7 +823,4 @@
         restante = lambda: saldo_total() - 2.2
     try:
-        plano = _wt_publicado(raiz, restante) if aplicar else set()
-        if aplicar and not plano:
-            return 'wt', acao, 0, 0
 
         def git(*a, **kw):
@@ -835,9 +832,6 @@
         comum = git('rev-parse', '--path-format=absolute', '--git-common-dir').stdout.strip()
         contem_copia = {pai for p, *_ in registros for pai in p.parents}
-        nomes = {nome for nome, _, _ in plano}
         provas = None
         for p, sha, branch, bloqueada in sorted(registros):
-            if aplicar and p.name not in nomes:
-                continue
             try:
                 _wt_prazo(restante)
@@ -872,6 +866,4 @@
                     item = p.name, tam, prova
                     if aplicar:
-                        if item not in plano:
-                            raise WtConserva('item divergente do plano publicado') [nao verificado]
                         st = p.stat(follow_symlinks=False)
                         if (st.st_dev, st.st_ino) != (ino.st_dev, ino.st_ino):
```

**d. Teto.** Falha a asserção `subprocesso ultrapassou o teto`. `bin/tests/test_retencao_copias.sh:304`

```diff
--- a/bin/retencao_disco.py
+++ b/bin/retencao_disco.py
@@ -513,5 +513,5 @@
 
 def _wt_cmd(restante, args, aceitos=(0,)):
-    saldo = _wt_prazo(restante)
+    saldo = 60
     try:
         # O timeout externo alcança o grupo, inclusive transportes filhos do Git.
```

## 12/12 14:45 · sessao b0f69f8041b7 · CRON-NAO-CABE-SOMBRA-87-MIN · verificador · origem=Code

RESUMO: vermelho | bloqueia 3 | proximo: devolver ao chat a divergencia dos prazos e a necessidade de corrigir medidor e placar antes do pouso | onde: bin/encadeado.sh:88

## 1. Grade de dinheiro, lavra, export e retrato

A tabela compara a base do diff com a c22. Os horários são diários, salvo indicação. `—` na coluna de argumentos indica que a grade não passa argumento próprio. Os comandos Django recebem `--schema=juliani` nos dois lados. `N` indica um disparo para cada empresa, na ordem **2, 3, 4**. Nas linhas de relógio, `depende` declara a ordem para os contratos e o placar. A espera por arquivo acontece nos elos. O crontab efetivamente instalado e o impacto em valores de folha ficam [nao verificado]. `app/config/crons.py:17–38,1958–1978,2020–2040`, `app/core/management/commands/pipeline_placar.py:14,128–134`, `bin/encadeado.sh:88–107`.

| Comando | Argumentos nos dois lados | `--apply` | Dependência nos dois lados | Base → c22 e mudança além do horário |
|---|---|---|---|---|
| `gerar_celulas` | — | Não | `lavrar_foto_folgas`, declarada | **05:50 → 05:50**. Célula criada pode disparar recálculo mensal. `app/config/crons.py:467–468,1235–1244`, `app/ponto/portas/celula.py:1066`. |
| `vigia_de_hora` | `--empresa N --apply` | Sim | Nenhuma declarada | **A cada 10 min → igual**, empresas no mesmo minuto. Julga pelo cartório e emite evento de prazo. `app/config/crons.py:401–404`, `app/ponto/services/vigia_de_hora.py:103–124,181–186`. |
| `consumir_eventos_celula` | — | Não | Lê o outbox, sem espera de arquivo | **A cada minuto → igual**. O consumidor pode aplicar decisão de HE. `app/config/crons.py:429–430`, `app/chamados/reconciliador.py:1609`, `app/ponto/services/ponta_pequena.py:86–105`, `app/ponto/portas/he.py:245–250,409–411`. |
| `pre_fechamento` | `--apply` | Sim | Nenhuma | **05:25 → 05:35**. A entrada muda só de hora. O comando grava pauta do DP. `app/config/crons.py:445–448`, `app/folha/management/commands/pre_fechamento.py:7–14,55–65`. |
| `lavrar_foto_folgas` | `--apply` | Sim | Nenhuma | **05:47 → 05:47**. A foto alimenta a geração de células. `app/config/crons.py:449–468`. |
| `termometro_regua` | `--avaliar --lavrar` | Não | `gerar_celulas`, declarada | **06:00 → 06:00**. `app/config/crons.py:468–470`. |
| `reconciliar_grade` | `--empresa 2,3,4` em uma chamada | Não | `gerar_celulas` e `termometro_regua`, declaradas | **06:20 → 06:19**. Só o horário. É a dependência declarada do cartório e do detector. `app/config/crons.py:502–504,657,672`. |
| `processar_cartorio` | `--empresa N --apply` | Sim | `reconciliar_grade`, declarada. Ao terminar, chama a corrente em cada empresa | **06:27/06:29/06:31 → 06:27/07:10/07:22**. Passo de 2 min vira `(0,43,55)`, com virada de hora. A chamada `--corrente processar_cartorio` permanece, mas a espera do primeiro elo muda. A lavra pode disparar recálculo. `app/config/crons.py:29–38,672,1606–1634,2029–2040`, `app/ponto/services/cartorio.py:2183–2213`, `app/ponto/portas/celula.py:1115–1134,1374–1394`. |
| `supra_juiz` | `--empresa N --executar` | Não, escreve com `--executar` | `processar_cartorio`, declarada | **06:54/06:56/06:58 → 07:31/07:34/07:35**. Passo de 2 min vira `(0,3,4)`, alterando o espaçamento. Continua a retratar cobranças pela porta. `app/config/crons.py:29,649`, `app/ponto/management/commands/supra_juiz.py:205–219`. |
| `supra_juiz` | `--empresa N --encerrada --alarme` | Não | `apurar_furos_diarios`, declarada | **07:25/07:27/07:29 → 08:11/08:14/08:15**. Mesmo ajuste de passo. Vigia da competência anterior. `app/config/crons.py:652`, `app/docs/CRONS.md:128–132`. |
| `supra_juiz` | `--empresa N --alarme` | Não | `apurar_furos_diarios`, declarada | **07:33/07:35/07:37 → 08:20/08:23/08:24**. Mesmo ajuste de passo. Vigia da competência corrente. `app/config/crons.py:656`, `app/docs/CRONS.md:133–135`. |
| `flip_automatico` | `--competencia --apply` | Sim | `detectar_par_relampago` e `processar_cartorio`, declaradas | **07:12 → 07:49**. Só o horário da entrada. A mudança de tipo pode disparar `recalcular_por_evento` e chegar a `recalcular_fechamento_mes`. `app/config/crons.py:757`, `app/ponto/management/commands/flip_automatico.py:64–91`, `app/ponto/services/flip_batida.py:49–54`, `app/ponto/registro_batida.py:254–262,358–373`, `app/ponto/services/fechamento.py:2188–2195`. |
| `detectar_par_relampago` | `--dias 2 --apply` | Sim | `reconciliar_grade`, declarada | **06:26 → 06:26**. A linha é contexto inalterado no diff. A escrita é do sinal para revisão. `app/config/crons.py:657`, `app/ponto/management/commands/detectar_par_relampago.py:244–278`. |

Também conferi as lavras fixas que mudam de hora. Em cada linha abaixo, comando, argumentos e dependência declarada valem na base e na c22. `--lavrar` está escrito onde é a flag usada. `app/config/crons.py:529–580,647,693–699`.

| Lavra | Argumentos | `--apply` | Dependência declarada | Base → c22 |
|---|---|---|---|---|
| `lavrar_fase_conflitante`, `lavrar_vigencia_sem_trilha`, `lavrar_vigencia_impossivel` | `--apply` | Sim | `reconciliar_vinculo` | **07:14/07:16/07:17 → 07:53/07:55/08:16**. `app/config/crons.py:541–546`. |
| `lavrar_teto_do_dia` | `--apply` | Sim | `supra_juiz` | **07:42 → 08:28**. `app/config/crons.py:555–563`. |
| `lavrar_jornada_lixo` | `--apply` | Sim | Nenhuma | **07:31 → 08:29**. `app/config/crons.py:574–580`. |
| `lavrar_previsto_cego` | `--apply` | Sim | `reconciliar_vinculo` | **07:33 → 08:30**. `app/config/crons.py:548–556`. |
| `lavrar_furo_sem_canal` | `--apply` | Sim | `processar_cartorio` | **07:36 → 08:31**. `app/config/crons.py:564–572`. |
| `detectar_vinculo_divergente` | `--lavrar` | Não | `detectar_par_relampago` | Segundas **06:52 → 07:36**. `app/config/crons.py:647`. |
| `censo_fase_12x36` | `--min-plantoes 6 --lavrar` | Não | `reconciliar_vinculo` | **07:38 → 08:33**. `app/config/crons.py:686–694`. |
| `esmeril_espelho` | `--apply` | Sim | `processar_cartorio` | **08:30 → 08:52**. `app/config/crons.py:695`. |

**Corrente por arquivo.** Nenhum elo tinha ou ganha horário próprio. Os comandos, argumentos de negócio e arquivos esperados permanecem. O quarto argumento **do wrapper** muda em todos os elos, de teto contado a partir do início da espera para `prazo_epoch` absoluto. O primeiro prazo na c22 é **07:28:27** (`07:22 + 87 s + 5 min`). Cada prazo seguinte soma a duração orçada do elo anterior. O wrapper só verifica o limite enquanto falta carimbo. As horas abaixo são **limites para a espera**, não horários de disparo. `app/config/crons.py:1641–1647,1973–2001`, `app/core/management/commands/crons.py:41–48`, `app/config/orcamento_cron.py:32–50`, `app/config/crons_duracao.json:10–124`, `bin/encadeado.sh:70–99` e lado removido no `x_diff_c22a.patch`.

| Comando do elo | Argumentos em ambos | `--apply` | Carimbo esperado em ambos | Base, espera relativa → c22, prazo |
|---|---|---|---|---|
| `apurar_furos_diarios` | — | Não | `processar_cartorio`, empresas 2/3/4 | **900 s → 07:28:27**. `app/config/crons.py:1641–1647`. |
| `disparar_perguntas_competencia` | `--comp-corrente --alarme` | Não | `apurar_furos_diarios` | **900 s → 07:29:48**. `app/config/crons.py:1658–1660`. |
| `reconciliar_perguntas_orfas` | `--alarme` | Não | `disparar_perguntas_competencia` | **900 s → 07:31:36**. `app/config/crons.py:1663–1664`. |
| `lavrar_deslogados` | `--apply` | Sim | `reconciliar_perguntas_orfas` | **900 s → 07:32:06**. `app/config/crons.py:1676–1678`. |
| `lavrar_he_pendente` | `--apply` | Sim | `lavrar_deslogados` | **1.800 s → 07:32:36**. `app/config/crons.py:1692–1694`. |
| `recusar_ponta_pequena` | `--alarme` | Não | `lavrar_he_pendente` | **900 s → 08:27:20**. `app/config/crons.py:1696–1707`. |
| `vigiar_txt_dominio` | `--alarme` | Não | `recusar_ponta_pequena` | **900 s → 08:29:04**. Compara o TXT vigente. `app/config/crons.py:1730–1732`, `app/folha/management/commands/vigiar_txt_dominio.py:8–10`. |
| `lavrar_retrato_folha` | `--apply` | Sim | `vigiar_txt_dominio` | **900 s → 08:30:00**. Grava o retrato da folha. `app/config/crons.py:1770–1772`, `app/folha/management/commands/lavrar_retrato_folha.py:65–81`. |
| `vigiar_pausa_export` | `--alarme` | Não | `lavrar_retrato_folha` | **900 s → 08:31:18**. `app/config/crons.py:1794–1796`. |
| `vigiar_retido_calado` | `--alarme` | Não | `vigiar_pausa_export` | **900 s → 08:31:48**. `app/config/crons.py:1801–1803`. |
| `vigiar_fio_morto` | `--alarme --alarme-passivo` | Não | `vigiar_pausa_export` | **900 s → 08:32:18**. `app/config/crons.py:1857–1859`. |
| `vigiar_carimbo_sem_registro` | `--alarme` | Não | `vigiar_fio_morto` | **900 s → 08:38:33**. `app/config/crons.py:1895–1897`. |
| `vigiar_ausencia_x_veredito` | `--alarme` | Não | `vigiar_carimbo_sem_registro` | **900 s → 08:39:45**. `app/config/crons.py:1902–1904`. |
| `vigia_pareador_celula` | `--alarme` | Não | `vigiar_ausencia_x_veredito` | **900 s → 08:40:15**. `app/config/crons.py:1908–1910`. |
| `lavrar_cxr_do_motor` | `--apply` | Sim | `vigia_pareador_celula` | **900 s → 08:40:45**. `app/config/crons.py:1919–1921`. |
| `selo_leitores_no_mesmo_numero` | `--rollout --origem cron` | Não, carimba sem a flag | `lavrar_cxr_do_motor` | **900 s → 08:58:18**. Carimba a porta do export. `app/config/crons.py:1922–1931`, `app/relatorios/management/commands/selo_leitores_no_mesmo_numero.py:83–86,343–351`. |

O recálculo avulso de competência e a emissão de novo TXT ficam por ato. Na grade, o recálculo pode nascer dos eventos acima. Os elos do export conferem o TXT, vigiam a porta e lavram a medição que a porta lê. `app/config/crons.py:1106–1110,1235–1244,1730–1732,1794–1796,1922–1931`.

## 2. Detector e conta da duração

- **Detector.** A chamada de negócio exata é `docker exec saas_core python manage.py tenant_command detectar_par_relampago --schema=juliani --dias 2 --apply`. Confere com o resultado pedido no aval. A remoção do `--retratar` já está na base exibida pelo diff, e o parser da c22 registra a retirada das opções do auto-retratador. O único dry do aval usa a mesma chamada sem `--apply`, e a contagem sai em `DRY: N candidato(s) a sinal`. Contagem real [nao verificado]. `cron_pousa_1212_1440.txt:1`, `app/config/crons.py:17–21,657,2020–2029`, `app/ponto/management/commands/detectar_par_relampago.py:214–228,274–278`.
- **Duração.** A fórmula continua **p95 da janela de sete dias × 1,5, arredondado e com piso de 30 s**. Mudam as amostras e o uso da medida: a grade instalada passa a filtrar a hora, a chave ganha empresa, o filtro aceita `exit 0/2`, o orçamento passa a usar cada disparo e a espera da corrente passa a usar prazo absoluto. A sombra passa a começar no piso **00:13**, com `--dump-agora`, e a medida verifica se cabe antes de **04:00**. `bin/crons_duracao.py:31–74,77–118`, `app/config/orcamento_cron.py:11–50,67–112`, `app/config/crons.py:224–242,284–305,384–388`.
- **Palavra anterior.** O orçamento por **nome + empresa** está no `POUSA-E-RESPONDE-0512-1045`. O `CRON-TETO-DA-GRADE-0612-0020` autorizou expressamente substituir os 900 s do primeiro elo por **disparo + maior passo + duração da última empresa + folga**. A virada da sombra está no `SOMBRA-DA-VIRADA-0412-0610`, e o dump próprio está na decisão registrada no RELATO. O uso do crontab instalado também aparece na entrega registrada. Um corte literal do Ronald aprovando a classificação específica por `exit 0/2` ou a fórmula de acumulação para cada elo posterior fica [nao verificado]. `app/docs/PROMPTS.md:3467,3527,3530–3531,3560`, `app/docs/RELATO.md:3221,8066`, `bin/crons_duracao.py:35–36`, `app/config/orcamento_cron.py:40–50`.

## 3. Bloqueios e resposta à conferência anterior

1. **O aval resolveu o horário do flip. Ainda há divergência de escopo na espera da corrente.** Os horários novos, inclusive o `07:12 → 07:49`, estão expressamente aceitos. Para os elos de folha e export, porém, a c22 muda quando a falta do mesmo arquivo impede a execução. Isso é uma mudança operacional da dependência, além da mudança de horário. O teto derivado já tinha aval anterior, mas o texto de 14:40 proíbe mudar a dependência de cron de dinheiro e não nomeia essa exceção. Pela L-004, a conferência volta ao chat para fechar esse ponto. `cron_pousa_1212_1440.txt:1`, `app/config/crons.py:757,1770–1772,1929–1931`, `bin/encadeado.sh:70–99`, `app/docs/PROMPTS.md:3560`, `app/docs/LEIS.md:62`, `CLAUDE.md:31–32`.
2. **O medidor ainda admite ensaio `FALHOU`.** A distinção do `check` foi corrigida para render falho `1` e diff encontrado `2`. A sombra, porém, pode gravar `FALHOU` e sair pelo `echo` final com `0`, que o medidor aceita. O filtro semanal também compara hora e minuto sem conferir o dia da semana. O aval novo não responde a esse ponto. É bug no caminho que esta obra muda, e a LEI-AKITA 6 manda curá-lo antes de fechar a fatia. Ocorrência no host [nao verificado]. `bin/crons.sh:18–23`, `bin/sombra.sh:526–539,583`, `bin/crons_duracao.py:35–36,92–101`, `app/config/crons.py:2464–2480`, `CLAUDE.md:9,24–25`.
3. **O falso alarme do placar continua e já existe na base.** O diff muda `esperados()` para usar o deslocamento por empresa. O lookup de dependência permanece: `detectar_intervalo_ausente/-` procura `processar_cartorio/-`, enquanto o calendário do cartório cria chaves `2`, `3` e `4`. A base já expandia as empresas e já tinha a mesma aresta e o mesmo lookup. As “91 entradas sem erro” registradas no `PROXIMO` não demonstram essa consulta, e a entrada das 14:02 manda a cura para a próxima árvore. O aval novo não resolve o achado. A LEI-AKITA 6 também se aplica aqui. Alarmes reais [nao verificado]. `app/core/management/commands/pipeline_placar.py:40–53,128–134`, `app/config/crons.py:534,672`, `x_diff_c22a.patch` (hunks de `esperados` e dessas duas entradas), `logs/CRON-NAO-CABE-SOMBRA-87-MIN/PROXIMO.md:2,30` (anexo), `CLAUDE.md:9,24–25`.

## 4. Rito e demais divergências

- **Inteira, integral, recibo e vez.** As condições do aval cabem no `PROXIMO`. O anexo registra a inteira c22 verde às 13:50. Integral dos três selos, laudo final com **EFEITO**, recibo `APROVA-DIFF` do diff que pousa e chegada da vez ficam [nao verificado]. Se a cura exigir remontagem, a certificação e o recibo precisam corresponder à nova árvore. A L-105 pede pouso próprio para instrumento, separado de produto. A L-126 atribui a execução em produção ao Code. `cron_pousa_1212_1440.txt:1`, `logs/CRON-NAO-CABE-SOMBRA-87-MIN/PROXIMO.md:2,19,27,29–30` (anexo), `app/docs/LEIS.md:131,133,147`, `.claude/skills/raias-e-pouso/SKILL.md:41–49`, `.claude/skills/codex-e-agentes/SKILL.md:28–34`.
- **Ordem compatível com o ato único.** Guardar `crontab -l` na pasta da obra antes da troca. Fazer **merge → commit → `bin/deploy.sh`** sem intercalar outra etapa. Com a árvore nova disponível ao render, fazer `install --seco`, o dry único com contagem no RELATO, `install` e `check`. O backup automático do `install` usa outro caminho. O `install` substitui o crontab inteiro e pode sair `0` mesmo se `crontab -` falhar, por isso o `check` verde é a confirmação prevista no rito. Prévia, backup, dry, instalação e check no host [nao verificado]. `cron_pousa_1212_1440.txt:1`, `logs/CRON-NAO-CABE-SOMBRA-87-MIN/PROXIMO.md:11,19,27` (anexo), `app/docs/LEIS.md:131,133`, `bin/crons.sh:18–30`.
- **CRON-15 e retroativo.** Retirar a marca com a cura é o que manda a trilha A. O `pre_fechamento` da c22 continua no relógio, portanto a árvore não entrega o disparo por carimbo da sombra descrito na trilha B. O `PROXIMO` registra **12/12 às 23:59** como prazo e põe **14/12 às 23:59** como pergunta separada. Prorrogação efetiva [nao verificado]. O retroativo de **27/11 a 10/12** fica fora da execução pelo novo aval. Registro atualizado no BACKLOG vivo e do aval no CORTES vivo [nao verificado]. `app/docs/PROMPTS.md:3530–3531,3560`, `app/config/crons.py:448`, `app/core/management/commands/crons.py:35–55`, `logs/CRON-NAO-CABE-SOMBRA-87-MIN/PROXIMO.md:8,19` (anexo), `cron_pousa_1212_1440.txt:1`.
- **Dois descompassos de documentação.** A L-083 ainda menciona **03:30** para o reload de segurança. A consulta de horários e a grade trazem **04:16**, e o ramo de reload agendado mantém a isenção do carimbo. A consulta também descreve `vigiar_retido_calado` como paralelo, enquanto o wrapper percorre os elos em série. Isso explica por que seus 30 s entram no orçamento antes de `vigiar_fio_morto`. `app/docs/LEIS.md:110` (cópia), `x_vivo.md`, trecho `LEIS.md:112`, `.claude/skills/crons-e-tabuleiro/SKILL.md:21–26`, `app/docs/CRONS.md:38,61–62`, `app/config/crons.py:360,1801–1803,1857–1859`, `bin/deploy.sh:132–145,231–235`, `bin/encadeado.sh:54–68`, `app/config/orcamento_cron.py:47–50`.

## 12/12 14:44 · sessao 9adbf127c463 · PAR-PELO-TURNO · verificador · origem=Code

RESUMO: bloqueia 3 | proximo: devolver o aval ao Ronald para acertar a lei citada, o alcance por competência e o adendo à matriz da PAR | onde: app/docs/PROMPTS.md:2852

### 1. O previsto se desconta uma vez por jornada

O corte **V3-HE-ANCORA de 31/10** dá a regra da conta: “HE = tempo trabalhado depois de cumprida a jornada do dia”. A **L-085** dá o dia que fornece o previsto: “A JORNADA PERTENCE AO DIA DE INICIO”, inclusive para DSR. Em dois pares que o juiz reconhece como uma jornada, a base elegível dos pares consome o mesmo previsto em ordem cronológica, uma vez. A L-024 dá a fonte do previsto e a L-097 governa quais minutos entram na base da HE. [app/docs/RELATO-ARQUIVO.md:48142] [app/docs/LEIS.md:75,115,117]

**Bloqueio 1 — a premissa do aval confere só como histórico do pareamento.** O V3 de 23/11 dizia “nenhum corte por duracao, so vao >= 11 h” e mantinha a apuração da HE. O V4 o substituiu inteiro, e o **V6 vigente** preserva o separador por classe e a pausa da ata. Portanto, vão menor que 11 h, sozinho, é insuficiente para provar jornada única. O desconto único vem do V3-HE-ANCORA aplicado à jornada julgada pela regra vigente. [he_12x36_1212_1440.txt:1] [app/docs/PROMPTS.md:2829,2839,2852] [app/docs/RELATO-ARQUIVO.md:48142] [nao verificado]

### 2. Onde a p37 recalcula 08, 09 e 10

| Caminho | O que o segura na p37 |
|---|---|
| **Botão, comando com `--apply` e recálculo por evento** de batida, célula, HE, folga aceita ou disputa | Chegam a `recalcular_fechamento_mes`. O veto exige **linha na `GUARDA_COMPETENCIA` e TXT vigente para a empresa**. Só há linha para **09/2026**. A **08 entregue** pode recalcular e gravar, com Pauta DP se os campos mudarem. A **10** saiu da guarda pela GUARDA-10-B. O corte registrou pagamento manual sem TXT à época. TXT vigente da 10 na data do aval [nao verificado]. [app/ponto/views.py:1276] [app/ponto/management/commands/recalcular_fechamento.py:121–132] [app/ponto/services/fechamento.py:39–52,624–635,839–844,1877–1889,1979–1985,2188–2206] [app/docs/BACKLOG.md:2135,2144] |
| **Portas de ato com veto próprio** | A revisão de batida pula competência exportada. A lavra mensal no ato E4B verifica a competência-alvo e barra a entregue ou trancada. O Plano de Folgas deriva o devido da guardada em memória e usa o escritor nas demais. Esses vetos pertencem a cada porta. [app/ponto/services/fechamento.py:2232–2249,2276–2299] [app/escala/folgas.py:834–849] |
| **REGEN e lavra diária** | `regenerar_em_exportada` passa o motivo à porta de célula, chama o mesmo escritor mensal e pede o retrato do `DiaPago`. O motivo abre a guarda própria da célula, mas o mensal e o retrato continuam sujeitos à guarda da 09. O comando `lavrar_dias_pagos` roda o motor quando a empresa está sem entrega e encaminha a entregue ao retrato do gravado. [app/ponto/portas/regen_exportada.py:264–283] [app/ponto/portas/celula.py:239–247] [app/ponto/services/fechamento.py:839–844] [app/ponto/services/dia_pago.py:488–500] [app/ponto/management/commands/lavrar_dias_pagos.py:106–132] |
| **Leituras online, espelho e TXT** | `fechamento_lido` e a geração de TXT pela tela chamam o mensal em memória. A leitura comum da 09 guardada devolve o gravado. O espelho também tem apuração direta por fatia, e `calcular_devido=True` permite medir a 09 em memória. O comando separado de regerar TXT parte do mensal gravado e só substitui o arquivo mediante ato. [app/ponto/services/fechamento.py:658–662,777–790,2114–2122] [app/ponto/services/espelho.py:1204–1224] [app/folha/views.py:181–188,264–269] [app/folha/management/commands/regerar_txt_dominio.py:90,118–129] [app/folha/export.py:823–828] |

**Bloqueio 2 — uma troca irrestrita no motor pode alcançar 08 e 10.** Numa jornada elegível, o novo valor pode aparecer na leitura online e chegar ao mensal e ao `DiaPago` quando um caminho de escrita recalcular. A guarda preserva a escrita mensal da 09 entregue. A redação “ABERTA (11 em diante)” mistura o estado de entrega por empresa com um horizonte de competência. “11+” por si só também alcançaria uma competência posteriormente entregue. Valor, rubricas e quantidade de linhas que mudariam [nao verificado]. [he_12x36_1212_1440.txt:1] [app/folha/export.py:661–679] [app/ponto/services/fechamento.py:976,1199–1204,1359,1380,1442] [app/docs/LEIS.md:156]

A **L-124** permite horizonte declarado no mecanismo existente, `cartorio.versao_para`, que consulta a competência pelo calendário da empresa. Ela preserva o rejulgamento de fato novo em qualquer competência. Um `if` por mês civil ou um veto geral a recalcular competência antiga dentro do motor contraria esse contrato. A p37 ainda precisa de um desenho de alcance para distinguir a aplicação da cura, o rejulgamento por fato novo e a medição do devido da 09. [app/docs/LEIS.md:145,155–156] [app/ponto/services/cartorio.py:162–166,284–303] [app/ponto/services/fechamento.py:658–662]

### 3. Encaixe na PAR

**Bloqueio 3 — o `!` cobre o motor, mas a fatia amplia a matriz vigente.** O contrato de 11/12 limita a PAR aos casos **7, 10 e 14** e protege os nove casos que já batiam. O PROXIMO separou o achado de HE/DSR, e o BACKLOG vivo exigiu `!` próprio para `ponto/motor_calculo_v2.py`. O aval nomeia esse `!` e pode registrar a PAR como dona por adendo explícito à matriz. A prova de impacto na 11, por colaborador e rubrica pela função real e publicada no RELATO, cabe nesse adendo. A certificação segue pela bateria da regra. [app/docs/PROMPTS.md:3755 no vivo anexado] [logs/PAR-PELO-TURNO/PROXIMO.md:28–31] [app/docs/BACKLOG.md:2424 no vivo anexado] [he_12x36_1212_1440.txt:1] [CLAUDE.md:119] [app/docs/LEIS.md:136,154]

O V6 preserva o separador, as batidas e as portas, e proíbe duplicar a noite ou tocar a exportada. O sítio do desconto por par está em `Motor12x36.calcular_periodo`, compartilhado também com Plantão e Intermitente. Uma edição geral nesse corpo precisa demonstrar que o efeito fica restrito ao ciclo 12×36 autorizado. Arquivos que um patch futuro efetivamente tocaria [nao verificado]. [app/docs/PROMPTS.md:2852] [app/ponto/motor_calculo_v2.py:3274–3293,3977–3980,3985–3995,4007–4016]

### 4. Pauta DP da 09

**Há rito escrito.** A L-092, no alcance preservado pela regra da guardada, manda levar os dois números ao DP. O comando `pauta_pago_x_devido_exportada` recebe lista fechada, mede em `dry` por padrão, exige reversão para escrever e confere o hash do gravado. Há precedente nominal para a 09. A Pauta DP com o gravado intacto é compatível com a lei. A contradição é usar “11 em diante” como veto geral ao rejulgamento de fatos antigos. [app/docs/LEIS.md:125,145,155–156] [app/docs/PROMPTS.md:2963] [app/pautas/management/commands/pauta_pago_x_devido_exportada.py:65–94,151–157,183–203,218–224]

**Na p37, o comando manual precisa de atenção antes de servir à 09.** Ele chama `somente_leitura=True` sem `calcular_devido=True`. Na guardada, em estado estável, isso compara o gravado com o próprio gravado. A leitura real do devido em memória já existe e é usada pelo Plano de Folgas. O anexo traz exposição de **11 colaboradores e 25 dias na 09** e **9 colaboradores e 12 dias na 11**. Lista nominal, diferença por rubrica e pagamento efetivo [nao verificado]. [app/pautas/management/commands/pauta_pago_x_devido_exportada.py:121–132] [app/ponto/services/fechamento.py:777–790] [app/escala/folgas.py:839–849] [logs/PAR-PELO-TURNO/PROXIMO.md:30–31] [he_12x36_1212_1440.txt:1]

### 5. Entrega ao construtor

O item 5 é condicionado à ausência de divergência. A conferência fica no aval e nas portas acima, antes do despacho de construção. A identificação da árvore como p37 vem do PROXIMO. Confirmação independente do hash via Git [nao verificado]. [he_12x36_1212_1440.txt:1] [logs/PAR-PELO-TURNO/PROXIMO.md:29]

## 12/12 14:40 · sessao da48bbc5b8d4 · INTERVALO-ABAIXO-DO-MINIMO-1112-0912 · leitura · origem=Code

RESUMO: vermelho | bloqueia 2 | proximo: CONTINUAR com a correção da fixture | onde: app/escala/tests/test_horarios_por_dia.py:68

**DECIDIDO PELA LEI L-110: CONTINUAR | contestável.** Os mesmos dois testes acionaram o LACO-SUITE em c28 e c29. Na c29, ambos chegaram à guarda do piso com 0 min no turno padrão de 9 h. O corte das 16:15 manda recusar esse cadastro sem indenização ou SDF. O aval das 12:25 manda a guarda consultar `intervalo_cadastrado`, como faz a cópia. A L-110 dá precedência à regra do cadastro sobre o comportamento anterior. (`x_falhas.txt:5`, `x_falhas.txt:13`, `CLAUDE.md:193`, `app/docs/LEIS.md:80`, `app/docs/LEIS.md:136`, `app/docs/CORTES.md:52`, `x_aval_1615.txt:1`, `x_aval_desenho_1225.txt:1`, `app/escala/models.py:633`)

### 1. O que deve salvar

- **09:00–18:00 com zero de pausa efetiva deve ser recusado**, dadas as condições do corte. A fixture chama `clean()` diretamente, com o modo padrão `fixo`. Nesse modo, sem janela, o juiz devolve zero. O código antigo pulava a guarda do padrão quando faltava a janela fixa e também pulava o piso de um HPD sem par de pausa. (`app/escala/tests/test_horarios_por_dia.py:65`, `app/escala/tests/test_horarios_por_dia.py:88`, `app/escala/models.py:104`, `app/escala/models.py:582`, `app/ponto/juiz_batida.py:147`, `app/escala/models.py:593` e `app/escala/models.py:615` no lado removido de `x_diff_base_c29.patch`)
- **Os mesmos campos omitidos em `save()` podem gravar com pausa de 60 min.** O modelo deriva o modo `duracao` antes de `full_clean()` quando falta um par fixo, e o campo de duração tem default de 60. Já `intervalo_duracao_min=0` nesse caminho chega à guarda como zero. (`app/escala/models.py:110`, `app/escala/models.py:804`, `app/ponto/juiz_batida.py:147`, `app/escala/tests/test_intervalo_piso_art71_cadastro.py:13`)

### 2. De quem é o vermelho

**Da fixture de validação do HPD.** O sábado 08:00–12:00 pode ficar sem pausa, e `None` é aceito como HPD vazio. Nos dois testes, a violação vem do turno padrão de 9 h usado nos demais dias. (`app/escala/tests/test_horarios_por_dia.py:88`, `app/escala/models.py:17`, `app/escala/models.py:619`, `app/escala/models.py:695`, `x_falhas.txt:17`)

| Porta | O que a cópia mostra |
|---|---|
| Admin | O objeto passa pelo `ModelForm` antes de `save_model`. O modo fixo sem janela encontra a guarda nessa validação. A escrita delega à mesma porta de cadastro. (`app/escala/admin.py:11`, `app/escala/services/cadastro_tipo.py:376`, `app/escala/models.py:347`) |
| Wizard e testes vizinhos | O wizard preserva o default ou o valor existente quando a duração vem vazia, grava `0` quando enviado e apresenta a `ValidationError`. Há testes que esperam salvar 09:00–18:00 sem **janela fixa**, com 60 min por duração. (`app/escala/services/cadastro_tipo.py:240`, `app/escala/services/cadastro_tipo.py:309`, `app/escala/views_wizard.py:108`, `app/escala/tests/test_cadastro_tipo_service.py:47`, `app/escala/tests/test_intervalo_modo_hpd.py:53`) |
| Importação e comando | A importação AEJ da interface responde 410. A sincronização externa via banco fica [nao verificado]. O comando de reclassificação chama `save(update_fields=['tipo_base'])`, que roda a guarda inteira e pode recusar uma escala com zero efetivo mesmo quando a mudança pedida é só de classificação. (`app/ponto/views.py:58`, `app/ponto/management/commands/diff_reclassificar_partido.py:255`, `app/escala/services/cadastro_tipo.py:136`, `app/escala/models.py:812`) |
| Edição de tipo existente | A edição volta a validar a pausa. O aval cita a escala 157, e o teste do quadro simula um cadastro legado de 0 min inserido por `bulk_create`. Os campos reais da 157 e a dependência operacional de editar mantendo zero ficam [nao verificado]. (`x_aval_1615.txt:1`, `app/escala/views_wizard.py:102`, `app/escala/services/cadastro_tipo.py:309`, `app/relatorios/tests/test_intervalo_piso_art71_cadastro.py:129`, `app/relatorios/tests/test_intervalo_piso_art71_cadastro.py:141`) |

A ressalva de **SDF** merece conferência no Opus final. O aviso da tela menciona SDF, mas a guarda do piso de 60 só dispensa pelo campo `intervalo_indenizavel`. Um SDF cadastrado como semanal, com jornada acima de 6 h e pausa zero no dia trabalhável, cai na recusa pela leitura do código. A ocorrência em produção fica [nao verificado]. (`x_aval_1615.txt:1`, `x_aval_desenho_1225.txt:1`, `app/docs/BACKLOG.md:1747`, `app/templates/escala/tipos_lista.html:35`, `app/escala/models.py:582`, `app/escala/models.py:844`)

### 3. Diff mínimo

Uma linha na fixture compartilhada, com o mesmo par 13:00–14:00 usado pela classe vizinha. Permanecem as chamadas a `clean()`, o sábado de 4 h sem pausa, o caso `None` e as quatro asserções de erro de forma. (`app/escala/tests/test_horarios_por_dia.py:27`, `app/escala/tests/test_horarios_por_dia.py:65`, `app/escala/tests/test_horarios_por_dia.py:71`, `app/escala/tests/test_horarios_por_dia.py:88`)

```diff
diff --git a/app/escala/tests/test_horarios_por_dia.py b/app/escala/tests/test_horarios_por_dia.py
--- a/app/escala/tests/test_horarios_por_dia.py
+++ b/app/escala/tests/test_horarios_por_dia.py
@@ -65,7 +65,8 @@ class ValidarHorariosPorDiaTest(TestCase):
     def _te(self, hpd):
         return TipoEscala(
             descricao='6x1', tipo_ciclo=TipoEscala.CICLO_6x1,
             hora_inicio=datetime.time(9, 0), hora_fim=datetime.time(18, 0),
+            hora_inicio_intervalo=datetime.time(13, 0), hora_fim_intervalo=datetime.time(14, 0),
             horarios_por_dia=hpd, codigo='AUTO')

     def test_dia_fora_de_0_6_barra(self):
```

### 4. Outra fixture fora do caminho da guarda

**Sim.** `MarcosDefLeHpdTest` monta em memória HPDs úteis de 09:00–18:00 sem pausa em modo fixo. Os testes consultam marcos e colunas, sem passar por `clean()` ou `save()`. O teste do juiz também monta deliberadamente um turno fixo de 9 h sem janela e verifica o retorno de zero, exercitando o leitor. Já `RG_DNA` grava 09:00–18:00 sem janela pelo caminho normal, com os 60 min do default. O anexo da c29 traz o total da suíte e os erros, portanto a execução individual desses vizinhos fica [nao verificado]. (`app/escala/tests/test_marcos_def_hpd.py:13`, `app/escala/tests/test_marcos_def_hpd.py:27`, `app/ponto/tests/test_o62_pausa_sem_marco_no_dia.py:207`, `app/ponto/tests/test_rg_dna.py:11`, `app/escala/models.py:110`, `x_falhas.txt:13`)

Diff proposto em leitura estática. O próximo passo é aplicar a linha, rodar a classe e depois a suíte, e colher o Opus final novo. Resultado pós-diff e confirmação Git do hash [nao verificado]. (`CLAUDE.md:194`, `x_aval_desenho_1225.txt:1`) [nao verificado]

## 12/12 14:33 · sessao 0fd1403190e6 · PREVISTO-ZERADO-SEM-GUARDA · verificador · origem=Code

RESUMO: verde | proximo: conferir a arvore integrada com a main antes do pouso | onde: app/ponto/services/fechamento.py:1953

### BLOQUEIO

- **Nenhum na c4 fornecida.** O achado da guarda fixa está fechado. O **`m4`** fixa `(9, 2026)` nos dois escritores e cai com **2 falhas**. Os dois testes novos põem outubro na guarda e exigem setembro invalidado e outubro intacto, incluindo `atualizado_em`. O anexo registra 72 testes verdes na c4 e 19.943 na volta inteira. `x_provas.txt:1` · `x_provas.txt:5` · `x_provas.txt:6` · `x_provas.txt:48` · `app/ponto/tests/test_previsto_zerado_sem_guarda.py:81` · `app/ponto/tests/test_previsto_zerado_sem_guarda.py:90`
- **Os dois escritores preservam todas as chaves da guarda.** `invalidar_previsto` exclui cada par exato `(mês, ano)` e zera `previsto_em` nas demais linhas elegíveis. `invalidar_fechamento` pula cada par guardado antes da contagem de `somente_leitura` e do update. Fora da guarda, zera `derivado_em`. Ambos avançam `atualizado_em` nas linhas que invalidam, inclusive em exportada sem chave na guarda. `app/ponto/services/fechamento.py:1953` · `app/ponto/services/fechamento.py:1997` · `app/ponto/tests/test_previsto_zerado_sem_guarda.py:68`
- **Main.** O anexo veio vazio e a cópia veio sem metadados Git. A cura se mantém se a integração preservar os dois filtros e os chamadores passarem por eles. O delta real da main, a árvore integrada e a existência de chamador novo que contorne os filtros ficam **[nao verificado]**. `app/ponto/services/fechamento.py:1957` · `app/ponto/services/fechamento.py:2000`
- **Escopo.** O diff deixa o gravado de 09/2026 fora dos dois updates, inclusive os carimbos. A mudança de produção apenas restringe as linhas elegíveis para invalidação. Nenhuma rubrica é escrita e nenhum motor é chamado pelo trecho alterado. Em produção, o estado efetivo da 09 fica **[nao verificado]**. `x_diff_base_c4.patch:1` · `app/ponto/services/fechamento.py:39` · `app/ponto/services/fechamento.py:1956` · `app/ponto/services/fechamento.py:2000`

### FILA

- **`aprovar` já existia na base.** A aprovação individual faz `save()` inteiro, que avança `atualizado_em` via `auto_now` e inclui `previsto_em` na gravação. O caminho de aprovação usa as travas da folha, sem veto de escrita pela guarda da competência. `x_diff_base_c4.patch:1` · `app/ponto/services/fechamento.py:1601` · `app/ponto/models.py:482` · `app/ponto/views.py:1529`
- **`reabrir_periodo` já existia na base.** A reabertura atualiza `atualizado_em` e muda para `aberto` os mensais `aprovado` da empresa e competência, sem consultar a guarda. `x_diff_base_c4.patch:1` · `app/ponto/services/fechamento.py:1754` · `app/ponto/views.py:1564`
- **A REGEN nominal também já existia na base.** `_repor_previsto_da_regen` grava os dois carimbos em 09/2026, empresa 2, para os dois colaboradores do corte. O helper exige o chamador autorizado, e a porta consulta e **exige** a guarda antes da escrita. `x_diff_base_c4.patch:1` · `app/ponto/services/fechamento.py:1624` · `app/ponto/services/fechamento.py:1638` · `app/ponto/portas/regen_exportada.py:156`

### OPUS FINAL

1. Conferir o diff da árvore integrada e procurar chamadores novos que gravem por fora das duas portas. `app/ponto/services/fechamento.py:1953` · `app/ponto/services/fechamento.py:1963`
2. Na integrada, repetir o `m4` e a suíte inteira. Exigir as duas falhas com a guarda fixa e a candidata verde. `x_provas.txt:5` · `x_provas.txt:6` · `app/ponto/tests/test_previsto_zerado_sem_guarda.py:81`
3. Confirmar que o diff de pouso conserva o veto da 09 e se limita aos carimbos das linhas elegíveis fora da guarda. `app/ponto/services/fechamento.py:39` · `app/ponto/services/fechamento.py:1960` · `app/ponto/services/fechamento.py:2009`

## 12/12 14:27 · sessao 65942687c7c6 · RETRATO-CAI-NO-LINK · construtor · origem=Code

RESUMO: bloqueia 1 | proximo: Code rodar a suíte e os dois mutantes no PostgreSQL de teste | onde: app/folha/tests/test_retrato_destinos_no_core.py:263

O teste novo grava a foto, relê o `JSONField`, confirma um destino estruturado para cada uma das oito ações e renderiza a gaveta sob `config.urls`. Compara os caminhos byte a byte e os pares da query em qualquer ordem. Os dois links da Central exigem `contexto_volta` preenchido. Usei o leitor da foto, com dublês para `tenant-ask` e a autorização do chamado. A alteração ficou só no arquivo de teste, com as asserções anteriores preservadas. `app/folha/tests/test_retrato_destinos_no_core.py:218–326`

Verifiquei a sintaxe e, com HTML sintético, confirmei que a asserção aceita a query reordenada e falha quando falta `pergunta_id` ou `contexto_volta`. A execução da suíte e dos mutantes fica [nao verificado]. A tentativa de carregar o renderizador local parou em `ModuleNotFoundError: django.conf`. `app/folha/tests/test_retrato_destinos_no_core.py:305–326`

**Comando para o Code**, a partir de `app/`. O recorte inclui o teste de calendário por turno. `app/folha/tests/test_retrato_portas_ferias_com_batida.py:86`

```bash
PYTHONDONTWRITEBYTECODE=1 python3 manage.py test --settings=config.settings.ci \
  folha.tests.test_retrato_destinos_no_core \
  folha.tests.test_os6_botao_do_dia_c2 \
  folha.tests.test_retrato_portas_ferias_com_batida
```

**Mutante 1.** Descarta `args`. O RED esperado é `NoReverseMatch` ao formatar `decidir_ausencia`, cuja rota exige `aid`. `app/chamados/services/tarefa_do_dia.py:1162`, `app/ponto/urls.py:72`

```diff
--- a/app/chamados/services/tarefa_do_dia.py
+++ b/app/chamados/services/tarefa_do_dia.py
@@ -1160,5 +1160,5 @@
     from django.urls import reverse
 
-    href = reverse(destino['rota'], args=destino.get('args', ()))
+    href = reverse(destino['rota'])
     consulta = destino.get('consulta')
     return href + '?' + urlencode(consulta) if consulta else href
```

**Mutante 2.** Descarta `consulta`. O RED esperado é a divergência nos links do HTML, incluindo a perda de `pergunta_id=81` em `validar`. `app/chamados/services/tarefa_do_dia.py:1163`, `app/folha/tests/test_retrato_destinos_no_core.py:130–131,326`

```diff
--- a/app/chamados/services/tarefa_do_dia.py
+++ b/app/chamados/services/tarefa_do_dia.py
@@ -1161,5 +1161,5 @@
 
     href = reverse(destino['rota'], args=destino.get('args', ()))
-    consulta = destino.get('consulta')
+    consulta = None
     return href + '?' + urlencode(consulta) if consulta else href
 
```

## 12/12 14:25 · sessao 0f783804963a · LIMPEZA-3-DISCO-1212-1318 · construtor · origem=Code

RESUMO: bloqueia 1 | proximo: ajustar o teto de linhas da c2 | onde: bin/retencao_disco.py:520

### r.md

Parei pelo limite de tamanho. A base tem 648 linhas, e avaliei as 220 como teto de linhas novas. Não encontrei um desenho que coubesse nesse teto com prova por cópia, confirmação remota e prazo efetivo nos subprocessos. A cópia ficou sem alterações. `bin/retencao_disco.py:520`, `bin/retencao_disco.py:648`.

**Ficou de fora**

- **Elegibilidade e uso vivo por cópia.** O leitor de vagas lista aberturas sem fecho das últimas 24 h. A projeção registra a worktree e o motivo, e o escritor pode gravar `.recusa` em um diretório canônico sob `logs/`. A prova ainda precisa cruzar essas fontes por cópia, conferir cwd, FD e argv sob o `flock` e tratar as montagens efetivas dos contêineres. `bin/codex_vagas_estado.py:19`, `bin/codex_vagas_estado.py:50`, `bin/codex_pergunta.sh:232`, `bin/codex_pergunta.sh:423`, `bin/codex_pergunta.sh:1115`, `bin/retencao_disco.py:126`, `bin/suite.sh:79`.
- **Plano publicado, remoção e tetos.** O escritor atômico e a trava do RELATO são reutilizáveis. Faltaram o bloco do seco explícito, a confirmação no commit anunciado pelo remoto, a reconferência sob a trava e a baixa com trilha por item. A passada atual verifica o relógio entre itens e ainda chama medições com limites próprios. `app/core/esteira_vigia.py:850`, `app/core/esteira_vigia.py:919`, `bin/relato.sh:262`, `bin/retencao_disco.py:486`, `bin/retencao_disco.py:548`, `bin/retencao_disco.py:581`.
- **Selo novo, RED e mutantes.** Não foram produzidos nem executados. O efeito da c2 sobre as 191 cópias do recorte está [nao verificado].

**Para o opus em `test_disco_estado.sh`**

Preservar F para os tetos dos produtores antigos e G para a trava compartilhada. Em R, preservar a falha intermediária do produtor antigo e acrescentar uma fixture de `wt` com plano publicado num origin bare local. Injetar a falha depois de uma baixa e exigir que o `finally` registre essa baixa com os dois `df`. `bin/tests/test_disco_estado.sh:408`, `bin/tests/test_disco_estado.sh:443`, `bin/tests/test_disco_estado.sh:603`, `bin/retencao_disco.py:584`.

## 12/12 14:24 · sessao 4fd6635d67ef · FOLHA-ONLINE-DEFASAGEM-DO-GRAVADO · verificador · origem=Code

RESUMO: bloqueia 1 | proximo: fechar o recibo MÃO ÚNICA da c86 e passar ao opus final | onde: x_provas.txt:27

Os oito arquivos da cópia batem com os blobs de destino do patch. A associação independente da cópia ao commit `3b8d7a492a6131ce950ed005c44ceb97f6adee39` fica [nao verificado]. `x_diff_c82_c86.patch:2`

## Quatro bloqueios do laudo anterior

| Bloqueio | Veredito |
|---|---|
| **1. Lavra comum esgotada deixa de reter a mesma foto** | **Superado pela decisão c85.** A O261-E-F1 exige `lavrar → E2 → reconciliar` no julgamento da batida que acende os marcos. O O-OUTBOX exige evento no mesmo `atomic` e consumo idempotente. L-060 exige vigia e alarme, L-061 manda ler a lâmpada e L-117 disciplina lacunas. Esses textos sustentam o diagnóstico pelo estoque de mortos. O veto causal da lavra comum era a exigência adicional abandonada pela c85. O teste da c86 exige baixa do despertar, fecho do chamado e alarme com a origem esgotada. `app/docs/PROMPTS.md:1691` · `app/docs/CORTES.md:502` · `app/docs/LEIS.md:94` · `app/docs/LEIS.md:95` · `app/docs/LEIS.md:138` · `app/ponto/tests/test_folha_online_defasagem.py:191` |
| **2. Recusa de admissão gera retenção de competência** | **Curado.** O E2 pula a pergunta recusada antes do carimbo. O teste distingue setembro admitido, com retenção K6, de setembro fora da unidade, com zero retenções. Reintroduzir o ramo derrubou o caso de negócio e o censo. `app/chamados/reconciliador.py:847` · `app/ponto/tests/test_os6_turno_aberto_saida.py:701` · `x_provas.txt:18` |
| **3. Segunda definição de evento pendente** | **Curado no código.** A seleção e a releitura sob trava usam `eventos_pendentes()`. Os PKs da releitura vêm dos eventos prontos do colaborador, das células selecionadas e do corte da rodada. A regra única fica no seletor, em linha com L-002. `app/chamados/reconciliador.py:1585` · `app/chamados/reconciliador.py:1798` · `app/docs/LEIS.md:60` |
| **4. Certificação MÃO ÚNICA** | **Aberto na prova.** O anexo registra 603 testes verdes no recorte e `VOLTA_VERDE` com 20.107 testes. Faltam no material fornecido o recibo vinculado à árvore e às labels efetivas, os REDs de negócio contra c42 e do JV3 por asserção, as medidas C8 e o censo da candidata [nao verificado]. `x_provas.txt:2` · `x_provas.txt:27` · `CLAUDE.md:160` · `app/docs/CORTES.md:638` · `app/ponto/tests/test_selo_chokepoint_escrita.py:218` · `app/ponto/tests/test_selo_chokepoint_escrita.py:254` |

## Efeito do diff c82 → c86

- **Retenção e fecho.** A escrita retirada é a trilha `pergunta_retida_competencia_entregue` provocada pela recusa de admissão. O lastro agora consulta a admissão antes de ler a ata. Assim, uma ata inválida fora da unidade deixa de abortar a entrega da outra célula, que pode efetivar seu carimbo, fecho e baixa naquela rodada. As portas de carimbo e fecho, o `agora` da baixa e a expiração dos eventos já baixados seguem pelos caminhos existentes. `x_diff_c82_c86.patch:1` · `app/chamados/reconciliador.py:847` · `app/chamados/reconciliador.py:2104` · `app/ponto/services/lastro.py:433` · `app/ponto/tests/test_folha_online_defasagem_c27_fila.py:540` · `app/chamados/reconciliador.py:1874` · `app/chamados/reconciliador.py:1769`
- **Gravado e exportada.** A fórmula de `publicacao` citada na entrega é da reversão da c84. Ela já vale no delta fornecido desde c82. O alcance financeiro do delta é indireto, pela entrega de uma unidade que agora consegue concluir e pelo escritor mensal existente. Uma exportada fora da guarda pode recalcular por esse caminho. Para empresa com entrega vigente na 09/2026, o escritor aplica a guarda. Variação de rubrica, gravado ou TXT em produção [nao verificado]. `x_diff_c82_c86.patch:1` · `app/ponto/portas/celula.py:1341` · `app/ponto/portas/celula.py:1245` · `app/chamados/reconciliador.py:2051` · `app/docs/LEIS.md:156` · `app/ponto/services/fechamento.py:39` · `app/ponto/services/fechamento.py:1142`

## FILA

- **`publicacao=True` legado.** A c86 lê o booleano gravado como publicação, inclusive para uma origem comum antiga indistinguível de frota. Uma origem da foto atual, sem baixa e no teto, fica no estoque morto e pode reter o próximo despertar da mesma foto. Uma foto superada aguarda a relavra válida do lote ou prova de baixa posterior e pode então baixar sem repetir o efeito antigo. Uma publicação válida pode baixar sem pedido mensal quando o ato não tocou dias ou quando `despachar=False`. Falha na entrega exigida impede a baixa da unidade. São caminhos herdados. Existência, quantidade e destino de linhas reais [nao verificado]. `app/chamados/reconciliador.py:94` · `app/chamados/reconciliador.py:1596` · `app/chamados/reconciliador.py:1824` · `app/chamados/reconciliador.py:1832` · `app/chamados/reconciliador.py:1860` · `app/chamados/reconciliador.py:1924` · `app/ponto/portas/celula.py:1215` · `app/ponto/portas/celula.py:1231` · `app/ponto/portas/celula.py:1254`

## Assertes e mutantes

- O C20 acrescenta `publicacao is False` e conserva identidade e fecho. O RED da lavra comum troca deliberadamente a expectativa de veto e diagnóstico causal por baixa sem débito, fecho, erro original intacto e alarme `2`. No OS6, a lista final ainda confere as células fabricadas com sucesso. A verificação do PK em **cada tentativa** saiu, inclusive na primeira tentativa que lança erro. `app/chamados/tests/test_c20_juiz3_outbox.py:300` · `app/ponto/tests/test_folha_online_defasagem.py:203` · `app/ponto/tests/test_os6_turno_aberto_saida.py:462` · `app/ponto/tests/test_os6_turno_aberto_saida.py:694`
- Caíram ata antes da admissão, M1–M3 e veto após a recusa. `mut_releitura_local` passou no primeiro recorte. `releitura_sob_trava_local` caiu na c86b, inclusive no teste do relógio. Esse teste substitui `eventos_pendentes` e confere a chamada com `travar=True`. A mordida contra retirar **só** o `select_for_update()` de dentro do seletor real fica [nao verificado]. `x_provas.txt:3` · `x_provas.txt:5` · `x_provas.txt:10` · `x_provas.txt:15` · `x_provas.txt:17` · `x_provas.txt:18` · `x_provas.txt:21` · `x_provas.txt:26` · `app/chamados/tests/test_os6_relogio_memoria.py:639` · `app/chamados/tests/test_os6_relogio_memoria.py:664` · `app/chamados/reconciliador.py:1591`

## Opus final antes do pouso [nao verificado]

1. Vincular inteira, labels, bateria L-114, REDs, mutantes e censo à candidata. `app/docs/CORTES.md:638` · `app/docs/LEIS.md:154`
2. Conferir C8 nos tetos 254 e 318 e a trava real na releitura, com ordem e isolamento por célula, alias e schema. `app/ponto/tests/test_selo_chokepoint_escrita.py:218` · `app/ponto/tests/test_selo_chokepoint_escrita.py:254` · `app/chamados/reconciliador.py:1791` · `app/chamados/reconciliador.py:1869`
3. Rastrear a obra inteira até o escritor mensal, incluindo recuperação de falha, pendências na reversão, hashes da 09 e Pauta DP por rubrica. Provas de produção [nao verificado]. `app/chamados/reconciliador.py:2051` · `app/ponto/services/fechamento.py:39` · `app/docs/CORTES.md:663`
4. Fechar o opus sobre a árvore candidata e conferir a suíte de pouso e o B3 no merge. `app/docs/RELATO.md:47` · `app/docs/CORTES.md:638`

## 12/12 14:22 · sessao 18b8bd61d837 · LIMPEZA-3-DISCO-1212-1318 · construtor · origem=Code

RESUMO: bloqueia 1 | proximo: compartilhar o flock da copia com o lancamento comum da pista | onde: bin/suite.sh:417

## r.md

A pista pode aceitar um job entre a última consulta de `estado` e a remoção da cópia. A rota comum grava `refs/pista/<sha>` e chama `pede` sem adquirir o `flock` da cópia. A trava `lanca.lock` só cobre o ramo ACORDA. Uma nova consulta dentro de `retencao_disco.py` ainda deixa essa janela. Fechá-la exige uma mudança fora dos dois arquivos autorizados. (`bin/suite.sh:417–429`, `bin/suite.sh:505–513`, `bin/suite.sh:633–637`, `bin/suite.sh:659–669`)

A prova de recusa também tem alcance por cópia. A projeção atual registra `wt`, `git_dir` e o motivo quando o fecho conclui. A trilha `ini/fim` traz obra, hash e PID, e o escritor aceita respostas em diretórios canônicos sob `logs/`. Um fecho inconclusivo conserva as cópias compatíveis com essa chamada. A cobertura do histórico legado está [nao verificado]. (`bin/codex_pergunta.sh:232–250`, `bin/codex_pergunta.sh:408–440`, `bin/codex_pergunta.sh:517–525`, `bin/codex_pergunta.sh:796–816`)

Parei antes de alterar o produtor. Ficaram pendentes o plano seco e a porta publicada, a baixa e sua trilha, os quatro grupos de RED e os diffs dos mutantes. A recuperação efetiva dos 14,4 GiB está [nao verificado]. (`bin/retencao_disco.py:520–587`, `bin/retencao_disco.py:628–644`)

**Para o opus.** No selo vigente, manter a prova dos tetos da seção F e do `rc 75` da seção G. Na prova de falha intermediária, usar um plano confirmado no `origin` bare da fixture, provocar a falha depois da porta de publicação e exigir que o `finally` registre `df` antes e depois, além de qualquer baixa já concluída. (`bin/tests/test_disco_estado.sh:408–440`, `bin/tests/test_disco_estado.sh:443–468`, `bin/tests/test_disco_estado.sh:603–616`)

## 12/12 14:18 · sessao 89e88bb5fe0f · RETRATO-CAI-NO-LINK · verificador · origem=Code

RESUMO: vermelho | bloqueia 3 | proximo: fechar a prova do RED, remover a segunda tentativa de reverse e testar o href renderizado | onde: app/core/templatetags/nav_extras.py:94

Os sete blobs dos arquivos alterados na cópia batem com os índices do diff fornecido. A cópia está sem metadados Git, então a identidade do commit inteiro fica [nao verificado]. O placar fornecido registra 26 testes verdes na candidata, falha na base e os quatro mutantes mortos. `x_diff_c2.patch:1`, `x_red_c2.txt:1–6`. [nao verificado]

## Contrato 1 a 8

| Item | Veredito | Código e teste | [nao verificado]
|---|---|---|
| 1. RED da lavra real no core | **Parcial · BLOQUEIO 1** | O teste limpa o URLconf da thread, semeia a foto na mesma chave, confirma a retenção e o cartão com formulário antes de chamar o comando real, e cobra um único registro, avanço de `lavrado_em` e o endereço completo. A c1 relata que escreveu o teste antes da cura, mas a tentativa parou no import. O placar posterior mostra 34 erros na base, sem identificar o traceback desse teste. A falha específica no `reverse` antes da cura fica [nao verificado]. `app/folha/tests/test_retrato_destinos_no_core.py:21,54,63,72,80,82`, `x_c1_r.md:9`, `x_red_c2.txt:1–2`. |
| 2. Publicação estruturada sem `href` | **Cumprido** | `_publicar_endereco` faz `args` virar lista, converte os valores de data e remove `href`. A lavra compara o endereço gravado inteiro. O teste de classe cobra ida e volta em JSON. `app/chamados/services/tarefa_do_dia.py:908–914`, `app/folha/tests/test_retrato_destinos_no_core.py:89,144–151`. |
| 3. Um único formatador | **Parcial · BLOQUEIO 2** | O C19 devolve o `href` antigo ou resolve `rota`, `args` e `consulta`. O teste do prefixo antigo e M2 cobrem a preferência pelo gravado. Na tela da Central, o template passa o `href` pronto a `next_para`, que ainda tenta `reverse` sobre ele e captura `NoReverseMatch`. Esse trecho já existia na base e deixa a exigência de um único ponto de resolução em aberto. `app/chamados/services/tarefa_do_dia.py:1154–1172`, `app/folha/tests/test_retrato_destinos_no_core.py:164`, `app/templates/folha/_retrato_o_que_fazer.html:71–78`, `app/core/templatetags/nav_extras.py:91–107`, `x_red_c2.txt:4`. |
| 4. Chave normalizada | **Cumprido** | A chave combina data civil, rota, args em texto e consulta em pares de texto ordenados. A exceção de férias dispensa a data civil para os dois tipos de calendário. Há teste de equivalência antigo/novo e distinção da consulta, mais o teste existente de um calendário por turno. A execução deste último fica [nao verificado]. `app/chamados/services/tarefa_do_dia.py:1175–1182`, `app/folha/tests/test_retrato_destinos_no_core.py:203–213`, `app/folha/tests/test_retrato_portas_ferias_com_batida.py:86`, `x_red_c2.txt:5`. |
| 5. Sonda no core com a projeção da gaveta | **Cumprido** | A sonda pede `somente_estados=True`. Uma chamada a `destinos_vigentes` alimenta os estados, e o retorno acontece antes dos botões. O teste confirma `com_botao` na gaveta e compara o placar da sonda no core. A sonda ainda classifica como `fora_do_leitor` as datas que a gaveta não devolveu. `app/folha/management/commands/sondar_botoes_do_retrato.py:69–77`, `app/folha/retrato_folha.py:1037–1059`, `app/folha/tests/test_retrato_destinos_no_core.py:94–119`, `x_red_c2.txt:6`. |
| 6. Três formas do acervo | **Cumprido** | Há um teste para `enderecos` com `href`, um para `destino` estruturado e um para `destinos` com `tela/id`. A terceira forma recupera a rota pela tabela do motivo. Outros formatos no banco ficam [nao verificado]. `app/chamados/services/tarefa_do_dia.py:1099–1127`, `app/folha/tests/test_retrato_destinos_no_core.py:164,177,191`. |
| 7. Oito `href`s byte a byte na tela | **Parcial · BLOQUEIO 3** | Os oito literais passam sob `config.urls` no dicionário do botão. O teste para em `portas_e_dias_da_linha`, antes do HTML e do `contexto_volta` dos botões da Central. Também monta o registro em memória, sem formatar os endereços relidos da foto. O teste anterior foi mantido e passou a cobrar `href` na apresentação. `app/folha/tests/test_retrato_destinos_no_core.py:125–135,227–241`, `app/templates/folha/_retrato_o_que_fazer.html:71–78`, `app/folha/tests/test_os6_botao_do_dia_c2.py:336–343`. |
| 8. Classe de destinos no core | **Cumprido** | O teste passa pelas oito ofertas de `_destino_publicado` e por todas as entradas distintas de `PORTAS_POR_MOTIVO` em `destino_antigo_da_retencao`. Cobra estrutura, JSON e ausência de `href`. Os dois produtores convergem no publicador sem resolução. `app/folha/tests/test_retrato_destinos_no_core.py:139–162`, `app/chamados/services/tarefa_do_dia.py:917–950,1067–1096`, `x_red_c2.txt:1,3`. |

## Escritores, leitores e efeito no acervo

| Campo | Quem escreve e quem lê |
|---|---|
| `rota` | O C19 nomeia a rota da Central e das demais ofertas. Para `tela/id`, o leitor a recupera em `PORTAS_POR_MOTIVO`. A publicação também copia a rota da Central para `acao.alvo`. A chave e o formatador leem a rota do endereço. `app/chamados/services/tarefa_do_dia.py:889–894,925–950,1095,1118–1125,1162,1182`, `app/folha/portas_retencao.py:43,304–306`. |
| `args` | Os produtores preenchem os argumentos e `_publicar_endereco` grava uma lista. A publicação lê o primeiro argumento para a referência `tela/id`, a autorização o usa para `chamado`, e a chave e o formatador leem a lista. `app/chamados/services/tarefa_do_dia.py:911,930–944,1071–1095,1130–1134,1162,1180`, `app/folha/portas_retencao.py:300–307`. |
| `consulta` | O C19 monta os parâmetros e o publicador converte os valores de data em texto. A disponibilidade e a autorização da Central leem a consulta. A publicação a copia para `acao.alvo`, a chave ordena seus pares e o formatador usa a ordem do dicionário para `urlencode`. `app/chamados/services/tarefa_do_dia.py:891–894,910,930–947,1039–1042,1130–1133,1163–1164,1181`, `app/folha/portas_retencao.py:302–306`. |
| `data` | O C19 grava a data civil do endereço e `publicacao_da_retencao` grava também a data do registro. O leitor usa a data do registro para reconstruir o legado. A chave e o botão leem a data do endereço, enquanto a gaveta e a sonda projetam os estados por data do acervo. `app/chamados/services/tarefa_do_dia.py:911–912,1103–1125,1167–1182`, `app/folha/portas_retencao.py:309–311`, `app/folha/retrato_folha.py:1038–1048`, `app/folha/management/commands/sondar_botoes_do_retrato.py:69–76`. |
| `href` | O escritor da foto grava `linhas` com os endereços estruturados. O acervo antigo ainda pode trazer `href` pronto. `link_do_endereco` entrega o `href` à gaveta e aos leitores da foto, `link_da_publicacao` o entrega também a `o_que_segura`, e o template o lê. `texto_das_portas_gravadas` usa somente os rótulos. `app/folha/retrato_folha.py:1052–1066,1263`, `app/folha/management/commands/lavrar_retrato_folha.py:77–79`, `app/chamados/services/tarefa_do_dia.py:1154–1172`, `app/folha/portas_retencao.py:317–340,365–372`, `app/folha/fora_da_folha.py:315–323`, `app/templates/folha/_retrato_o_que_fazer.html:71–78`. |

**A chave muda para o acervo antigo.** A base deduplicava por data e `href`. Agora, dois registros com a mesma rota, args e consulta, mas com prefixos de `href` diferentes, ficam com um botão: vence o primeiro registro autorizado. Um `enderecos` com `href`, mas sem `rota`, ainda passa pelo leitor e pelo formatador isolado, porém cai em `KeyError: 'rota'` ao deduplicar. O formato sem rota demonstrado no anexo é `tela/id`, que tem reconstrução. A existência de um `enderecos` com apenas `href` no banco fica [nao verificado]. `base:app/chamados/services/tarefa_do_dia.py:1164–1168`, `app/chamados/services/tarefa_do_dia.py:1101–1102,1118–1125,1154–1156,1175–1182`, `app/folha/portas_retencao.py:321–329`.

**Sob `config.urls`, os oito destinos vivos têm os mesmos `href`s de contexto.** A base e a candidata usam os mesmos nomes de rota, argumentos e `urlencode` para essas ofertas. O template acrescenta o contexto de volta aos links da Central. Na leitura de uma foto nova, há um caminho para bytes diferentes: se a ordem das chaves de `consulta` voltar diferente do `JSONField` em PostgreSQL, `urlencode` segue a ordem relida. Por exemplo, `data_fim` pode sair antes de `data_ini`, enquanto o `href` gravado na base fixava a ordem. O recorte não compara esse caminho, e a ocorrência no acervo fica [nao verificado]. `base:app/chamados/services/tarefa_do_dia.py:908–916`, `app/chamados/services/tarefa_do_dia.py:933–936,1162–1164`, `app/folha/models.py:350`, `app/config/settings/saas.py:85`, `app/folha/tests/test_retrato_destinos_no_core.py:125–135,231–241`, `app/templates/folha/_retrato_o_que_fazer.html:72–78`.

## Core, cadeia e exportação

- **Lavra no core.** O caminho conferido é `montar_linhas → fora_da_folha → publicacoes_dos_dias → destinos_das_datas → _publicar_endereco → update_or_create`. O `reverse` de destino saiu desse caminho. O `reverse` de `href_do_modal_fio` é chamado pela tag da Central. O de `ausencia.py:76` atende à origem e à recusa de alteração de férias. Nenhuma aresta para esses dois foi identificada na lavra conferida. `app/config/urls_core.py:4–7`, `app/folha/management/commands/lavrar_retrato_folha.py:65–79`, `app/folha/retrato_folha.py:1220`, `app/folha/fora_da_folha.py:238–240,284–287`, `app/folha/portas_retencao.py:272–283`, `app/chamados/services/tarefa_do_dia.py:901–914,1005–1009`, `app/chamados/templatetags/chamados_tags.py:18–21`, `app/ponto/services/ausencia.py:73–108`.
- **Oito elos posteriores.** `vigiar_pausa_export` sucede à lavra. Dele saem `vigiar_retido_calado` e a sequência `vigiar_fio_morto → vigiar_carimbo_sem_registro → vigiar_ausencia_x_veredito → vigia_pareador_celula → lavrar_cxr_do_motor → selo_leitores_no_mesmo_numero`. O retido calado lê a foto sem montar botões, e o selo chama `medir` e `concluir`. Nos caminhos conferidos não apareceu chamada ao formatador de destino. A execução transitiva dos oito elos e a rodada nova exigida com `exit 0` ou `2` ficam [nao verificado]. `app/config/crons.py:1711,1718,1774,1812,1819,1825,1836,1846`, `app/folha/vigia_retido_calado.py:41–53`, `app/relatorios/management/commands/selo_leitores_no_mesmo_numero.py:70–85`, `x_brief.md:31–32`.
- **Retenção, valor, TXT, export e competência exportada.** Pelo diff, a classificação já foi feita quando a publicação dos endereços começa. O TXT continua usando os itens de `classificar_export`, os valores do fechamento e a competência `ano/mês` para montar as linhas. A view serializa essas linhas e registra a exportação com o mesmo mês e ano. A competência da foto também continua vindo dos argumentos da lavra ou das janelas da empresa. Efeito medido em produção [nao verificado]. `app/folha/fora_da_folha.py:150–169,208–210,238–240`, `app/folha/export.py:817–848`, `app/folha/views.py:237,249–269`, `app/folha/management/commands/lavrar_retrato_folha.py:54–65`.

## Mutantes, FILA e reversão

- **Mutantes e isolamento.** Nenhum dos quatro aplicados sobreviveu. Por leitura, retirar o tratamento de férias da chave deve sobreviver **ao recorte de 26**: o teste que distingue duas datas civis do mesmo turno está fora dele. A execução desse mutante e o Ruff ficam [nao verificado]. Os testes novos de lavra e sonda usam o resolver real, congelam o relógio no método e limpam/restauram o URLconf da thread. O teste dos oito links dubla `tenant_ask`, a carga e a disponibilidade, mantendo o resolver real. O teste em memória migrado usa dublê de `reverse`. `x_red_c2.txt:1–6`, `app/folha/tests/test_retrato_portas_ferias_com_batida.py:86–96`, `app/chamados/tests/e3_fixtures.py:13`, `app/folha/tests/test_retrato_destinos_no_core.py:21–28,62,93,223–239`, `app/folha/tests/test_os6_botao_do_dia_c2.py:109,336–343`.
- **FILA da base.** Permanecem o `reverse` de férias em `ausencia.py`, o caminho literal `/chamados/painel/` na outra view da folha e o formato do modal da Central. Na gaveta, a releitura da tarefa vigente para os dias gravados também já existia. O diff reaproveita essa projeção e retorna antes da apresentação na sonda. A captura de `NoReverseMatch` de `next_para` está no BLOQUEIO 2 porque a exclusividade é explícita no contrato. `app/ponto/services/ausencia.py:73–82`, `app/folha/views.py:590`, `app/chamados/services/tarefa_do_dia.py:901–905`, `app/folha/portas_retencao.py:247–263`, `app/folha/retrato_folha.py:1037–1050`, `app/core/templatetags/nav_extras.py:94–97`.
- **Revert após gravar uma foto nova.** A foto continua com endereços sem `href`. A base os repassa como vieram, e a leitura que alcançar um desses endereços falha com `KeyError: 'href'` na chave ou na montagem direta do botão. A gaveta diária com contexto vivo pode continuar funcionando porque reconstrói o destino vigente. A próxima lavra revertida no core volta a alcançar o `reverse` de `chamados` antes de gravar, se houver a oferta da Central. Revert executado e efeito em produção [nao verificado]. `app/chamados/services/tarefa_do_dia.py:908–914,1101–1102`, `base:app/chamados/services/tarefa_do_dia.py:913,1157,1164–1168`, `app/folha/portas_retencao.py:247–263`, `app/folha/retrato_folha.py:1037–1059`, `app/folha/management/commands/lavrar_retrato_folha.py:65–79`.

_12772 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
